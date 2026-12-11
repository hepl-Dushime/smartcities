#include <WiFi.h>
#include <DNSServer.h>
#include <WebServer.h>
#include <Preferences.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <M5TimerCAM.h>
#include <ctype.h>
#include <time.h>

// Adapte ces deux GPIO selon le port Grove branché sur SET1 (broche 6) et RESET1 (broche 4)
// Évite GPIO 12 (utilisé en interne par la RTC sur le M5TimerCAM).
constexpr uint8_t SET_CD4013_PIN = 13;    // Impulsion HIGH -> Q1 = 1 -> alimente le PIR
constexpr uint8_t RESET_CD4013_PIN = 4;   // Impulsion HIGH -> Q1 = 0 -> coupe le PIR (si libre)
constexpr bool PILOTER_LED_GPIO4 = false; // Passe à true seulement si tu n'utilises pas GPIO 4 pour RESET1 ni le 2N7000

const char* AP_SSID = "Nichoir-Config";
const char* AP_PASSWORD = "Configurer123";

const char* TOPIC_PHOTO = "nichoir/1/photo";
const char* TOPIC_BATTERIE = "batterylevel";
const char* TOPIC_CONFIG = "nichoir/1/config/set";

constexpr uint32_t DELAI_PHOTO_SEC = 5UL * 60;          // 5 min entre deux photos
constexpr uint32_t INTERVALLE_REVEIL_RTC_SEC = 5UL * 60; // Réveil RTC toutes les 5 min
constexpr uint32_t DELAI_BATTERIE_SEC = 24UL * 60 * 60; // Batterie 1x / jour
constexpr uint32_t FENETRE_GALERIE_MS = 5000;           // 5 s avant extinction
constexpr uint32_t TIMEOUT_RESEAU_MS = 30000;           // 30 s max avant extinction si Wi-Fi/MQTT HS
constexpr uint32_t INTERVALLE_MQTT_MS = 1000;           // 1 s entre deux essais MQTT

WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);
WebServer serveur(80);
DNSServer dns;
Preferences prefs;

// Ces paramètres peuvent changer depuis le portail ou depuis la galerie.
String wifiSSID;
String wifiPassword;
IPAddress broker;
uint16_t portMQTT = 1883;

bool portailActif = false;
bool changementDemande = false;
bool premiereTentativeMQTT = true;
bool traitementEffectue = false;
bool reveilRTC = false;
bool pirAutoriseAuRepos = true;

bool photoEnMemoire = false;
uint32_t heureCapturePhoto = 0;
int niveauBatterieInitial = 0;

String topicConfirmation;
uint32_t debutConnexion = 0;
uint32_t derniereTentativeMQTT = 0;
uint32_t debutFenetreGalerie = 0;
uint32_t dateEnregistrementWeb = 0;
uint32_t dernierePhoto = 0;
uint32_t derniereBatterie = 0;


// ---------- Commande de la bascule CD4013 (alimentation PIR) ----------

void impulserBroche(uint8_t broche, uint16_t dureeMs = 50) {
  digitalWrite(broche, HIGH);
  delay(dureeMs);
  digitalWrite(broche, LOW);
}

void couperPIR() {
  // Coupe l'alimentation du PIR (Q1 -> 0) pendant la fenêtre anti-spam de 5 min
  impulserBroche(RESET_CD4013_PIN, 50);
  pirAutoriseAuRepos = false;
}

void activerPIR() {
  // Alimente le PIR (Q1 -> 1) pour qu'il puisse réveiller l'ESP32 via AWAKE
  impulserBroche(SET_CD4013_PIN, 50);
  pirAutoriseAuRepos = true;
}


// ---------- Mesure batterie stable ----------

int mesurerBatterieStable() {
  long somme = 0;
  for (int i = 0; i < 5; i++) {
    somme += TimerCAM.Power.getBatteryLevel();
    delay(10);
  }
  return static_cast<int>(somme / 5);
}


// ---------- Configuration enregistrée ----------

bool motDePasseValide(const String& mdp) {
  if (mdp.isEmpty()) return true;
  if (mdp.length() >= 8 && mdp.length() <= 63) return true;
  if (mdp.length() != 64) return false;

  for (size_t i = 0; i < mdp.length(); i++) {
    if (!isxdigit(static_cast<unsigned char>(mdp[i]))) return false;
  }
  return true;
}

bool parametresValides(const String& ssid, const String& mdp,
                       const String& adresse, long port, IPAddress& ip) {
  return !ssid.isEmpty() && ssid.length() <= 32 &&
         motDePasseValide(mdp) &&
         port >= 1 && port <= 65535 &&
         ip.fromString(adresse) &&
         ip != IPAddress(0, 0, 0, 0) &&
         ip != IPAddress(255, 255, 255, 255);
}

bool chargerConfiguration() {
  String adresse;
  long port;

  if (prefs.isKey("config_v2")) {
    JsonDocument doc;
    if (deserializeJson(doc, prefs.getString("config_v2", ""))) {
      return false;
    }
    wifiSSID = doc["ssid"] | "";
    wifiPassword = doc["password"] | "";
    adresse = doc["broker"] | "";
    port = doc["port"] | 0;
  } else {
    if (!prefs.getBool("complete", false)) return false;
    wifiSSID = prefs.getString("ssid", "");
    wifiPassword = prefs.getString("password", "");
    adresse = prefs.getString("broker", "");
    port = prefs.getUShort("port", 1883);
  }

  if (!parametresValides(wifiSSID, wifiPassword, adresse, port, broker)) {
    return false;
  }
  portMQTT = static_cast<uint16_t>(port);
  return true;
}

bool enregistrerConfiguration(const String& ssid, const String& mdp,
                              const IPAddress& ip, uint16_t port) {
  JsonDocument doc;
  doc["ssid"] = ssid;
  doc["password"] = mdp;
  doc["broker"] = ip.toString();
  doc["port"] = port;

  String texte;
  if (!serializeJson(doc, texte)) return false;
  if (prefs.putString("config_v2", texte) != texte.length()) return false;

  wifiSSID = ssid;
  wifiPassword = mdp;
  broker = ip;
  portMQTT = port;
  return true;
}


// ---------- Portail de première installation ----------

void libererPhotoSiPresente() {
  if (photoEnMemoire) {
    TimerCAM.Camera.free();
    photoEnMemoire = false;
  }
}

void afficherPortail() {
  serveur.sendHeader("Cache-Control", "no-store");
  serveur.send(200, "text/html; charset=utf-8", R"HTML(
<!doctype html>
<html lang="fr">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Configuration du nichoir</title>
<style>
body{font:17px system-ui;max-width:30em;margin:2em auto;padding:1em}
label{display:block;margin:1em 0}
input,button{box-sizing:border-box;width:100%;padding:.7em;font:inherit}
</style>
<h1>Configuration du nichoir</h1>
<form method="post" action="/enregistrer">
<label>Nom du Wi-Fi
<input name="ssid" maxlength="32" required>
</label>
<label>Mot de passe Wi-Fi (vide pour un réseau ouvert)
<input name="password" type="password" maxlength="64">
</label>
<label>Adresse IPv4 du Raspberry Pi
<input name="broker" placeholder="192.168.2.44" required>
</label>
<label>Port MQTT
<input name="port" type="number" min="1" max="65535" value="1883" required>
</label>
<button>Enregistrer et connecter</button>
</form>
</html>
)HTML");
}

void enregistrerDepuisPortail() {
  String ssid = serveur.arg("ssid");
  String mdp = serveur.arg("password");
  String adresse = serveur.arg("broker");
  String textePort = serveur.arg("port");
  adresse.trim();

  bool portNumerique = textePort.length() > 0 && textePort.length() <= 5;
  for (size_t i = 0; i < textePort.length(); i++) {
    if (!isdigit(static_cast<unsigned char>(textePort[i]))) portNumerique = false;
  }

  IPAddress ip;
  long port = portNumerique ? textePort.toInt() : 0;
  if (!parametresValides(ssid, mdp, adresse, port, ip)) {
    serveur.send(400, "text/plain; charset=utf-8",
                 "Vérifiez le SSID, le mot de passe, l'adresse IPv4 et le port.");
    return;
  }
  if (!enregistrerConfiguration(ssid, mdp, ip, port)) {
    serveur.send(500, "text/plain; charset=utf-8", "Échec de sauvegarde.");
    return;
  }

  serveur.send(200, "text/plain; charset=utf-8",
               "Configuration enregistrée. Le TimerCAM va rejoindre votre Wi-Fi.");
  dateEnregistrementWeb = millis();
  changementDemande = true;
}

void ouvrirPortail() {
  if (PILOTER_LED_GPIO4) digitalWrite(4, LOW);
  libererPhotoSiPresente();
  mqtt.disconnect();
  wifiClient.stop();
  WiFi.setAutoReconnect(false);
  WiFi.disconnect();
  WiFi.mode(WIFI_AP);

  if (!WiFi.softAP(AP_SSID, AP_PASSWORD)) {
    Serial.println("Échec du point d'accès. Nouvelle tentative dans 2 s.");
    delay(2000);
    return;
  }

  dns.start(53, "*", WiFi.softAPIP());
  serveur.begin();
  portailActif = true;
  changementDemande = false;
  topicConfirmation = "";

  Serial.print("Connectez-vous à Nichoir-Config puis ouvrez http://");
  Serial.println(WiFi.softAPIP());
}


// ---------- Wi-Fi et MQTT ----------

void demarrerConnexion() {
  if (portailActif) {
    dns.stop();
    serveur.stop();
    WiFi.softAPdisconnect(true);
    portailActif = false;
  }

  mqtt.disconnect();
  wifiClient.stop();
  WiFi.disconnect();
  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  mqtt.setServer(broker, portMQTT);
  WiFi.begin(wifiSSID.c_str(), wifiPassword.c_str());

  debutConnexion = millis();
  premiereTentativeMQTT = true;
  changementDemande = false;

  Serial.printf("Connexion au Wi-Fi %s, broker %s:%u\n",
                wifiSSID.c_str(), broker.toString().c_str(), portMQTT);
}

void recevoirConfiguration(char* topic, byte* contenu, unsigned int taille) {
  if (strcmp(topic, TOPIC_CONFIG) != 0 || changementDemande || taille > 768) {
    return;
  }

  JsonDocument doc;
  if (deserializeJson(doc, contenu, taille)) return;

  String id = doc["id"] | "";
  String ssid = doc["ssid"] | "";
  String mdp = doc["password"] | "";
  String adresse = doc["broker"] | "";
  long port = doc["port"] | 0;

  if (id.length() != 32) return;
  for (size_t i = 0; i < id.length(); i++) {
    if (!isxdigit(static_cast<unsigned char>(id[i]))) return;
  }

  IPAddress ip;
  if (!parametresValides(ssid, mdp, adresse, port, ip)) return;
  if (!enregistrerConfiguration(ssid, mdp, ip, port)) return;

  topicConfirmation = "nichoir/1/config/ack/" + id;
  mqtt.publish(topicConfirmation.c_str(), "recu", false);
  changementDemande = true;
}

bool connexionPrete() {
  if (WiFi.status() != WL_CONNECTED) return false;

  if (!mqtt.connected()) {
    uint32_t maintenant = millis();
    if (!premiereTentativeMQTT &&
        maintenant - derniereTentativeMQTT < INTERVALLE_MQTT_MS) {
      return false;
    }

    premiereTentativeMQTT = false;
    derniereTentativeMQTT = maintenant;
    if (!mqtt.connect("timercam-nichoir-1")) {
      Serial.printf("Connexion MQTT impossible, code %d\n", mqtt.state());
      return false;
    }

    wifiClient.setNoDelay(true);

    if (!mqtt.subscribe(TOPIC_CONFIG)) {
      wifiClient.stop();
      return false;
    }

    debutFenetreGalerie = millis();
    Serial.println("MQTT connecté. Configuration depuis la galerie disponible.");
  }

  return mqtt.loop();
}


// ---------- Horloge RTC et extinction ----------

uint32_t lireHeureRTC() {
  rtc_datetime_t dateHeure;
  if (!TimerCAM.Rtc.getDateTime(&dateHeure)) return 0;
  if (dateHeure.date.year < 2024 || dateHeure.date.year > 2099 ||
      dateHeure.date.month < 1 || dateHeure.date.month > 12 ||
      dateHeure.date.date < 1 || dateHeure.date.date > 31 ||
      dateHeure.time.hours < 0 || dateHeure.time.hours > 23 ||
      dateHeure.time.minutes < 0 || dateHeure.time.minutes > 59 ||
      dateHeure.time.seconds < 0 || dateHeure.time.seconds > 59) {
    return 0;
  }

  struct tm date = dateHeure.get_tm();
  time_t secondes = mktime(&date);
  return secondes > 0 ? static_cast<uint32_t>(secondes) : 0;
}

void memoriserDate(const char* cle, uint32_t& ancienne, uint32_t nouvelle) {
  if (!nouvelle) return;
  ancienne = nouvelle;
  if (!prefs.putUInt(cle, nouvelle)) {
    Serial.printf("Échec de mémorisation de %s en flash.\n", cle);
  }
}

void eteindreSysteme() {
  if (PILOTER_LED_GPIO4) digitalWrite(4, LOW);
  libererPhotoSiPresente();

  uint32_t maintenant = lireHeureRTC();
  if (!maintenant) {
    Serial.println("RTC illisible. Caméra maintenue sous tension.");
    delay(1000);
    return;
  }

  // Prochain réveil RTC toutes les 5 minutes (300 s)
  uint32_t prochain = maintenant + INTERVALLE_REVEIL_RTC_SEC;
  time_t instantReveil = ((prochain + INTERVALLE_REVEIL_RTC_SEC - 1UL) /
                          INTERVALLE_REVEIL_RTC_SEC) * INTERVALLE_REVEIL_RTC_SEC;
  struct tm reveil;
  gmtime_r(&instantReveil, &reveil);

  // Si les 5 minutes anti-spam après la dernière photo sont écoulées, on réactive le PIR
  // pour qu'un mouvement puisse déclencher la broche AWAKE pendant la veille.
  bool photoEncoreEnCooldown = dernierePhoto && instantReveil > dernierePhoto &&
                               (instantReveil - dernierePhoto) < DELAI_PHOTO_SEC;
  if (pirAutoriseAuRepos && !photoEncoreEnCooldown) {
    activerPIR();
  } else {
    couperPIR();
  }

  mqtt.disconnect();
  WiFi.disconnect(true);
  TimerCAM.Power.setLed(0);

  TimerCAM.Rtc.disableIRQ();
  TimerCAM.Rtc.setAlarmIRQ(rtc_time_t(reveil.tm_hour, reveil.tm_min, reveil.tm_sec));

  Serial.printf("Extinction (PIR %s). Prochain réveil RTC à %02d:%02d:%02d ou sur pin AWAKE.\n",
                (!pirAutoriseAuRepos || photoEncoreEnCooldown) ? "COUPÉ" : "ACTIF",
                reveil.tm_hour, reveil.tm_min, reveil.tm_sec);
  Serial.flush();

  TimerCAM.Power.powerOff();
}


// ---------- Batterie et photo ----------

bool envoyerBatterie(int niveau) {
  char texte[16];
  snprintf(texte, sizeof(texte), "%d %%", niveau);
  return mqtt.publish(TOPIC_BATTERIE, texte, false);
}

bool envoyerJPEG(const uint8_t* jpeg, size_t taille, int batterie) {
  if (!jpeg || !taille || !mqtt.connected()) return false;

  char entete[32];
  int longueur = snprintf(entete, sizeof(entete), "NICH1\n%d %%\n", batterie);
  if (longueur <= 0 || static_cast<size_t>(longueur) >= sizeof(entete)) {
    return false;
  }

  size_t n = static_cast<size_t>(longueur);
  if (!mqtt.beginPublish(TOPIC_PHOTO, taille + n, false) ||
      mqtt.write(reinterpret_cast<const uint8_t*>(entete), n) != n) {
    wifiClient.stop();
    return false;
  }

  // Envoi par blocs de 1024 octets pour éviter les lenteurs/blocages TCP.
  constexpr size_t TAILLE_BLOC = 1024;
  size_t envoyes = 0;
  while (envoyes < taille) {
    size_t aEnvoyer = (taille - envoyes > TAILLE_BLOC) ? TAILLE_BLOC : (taille - envoyes);
    if (mqtt.write(jpeg + envoyes, aEnvoyer) != aEnvoyer) {
      wifiClient.stop();
      return false;
    }
    envoyes += aEnvoyer;
  }

  if (!mqtt.endPublish()) {
    wifiClient.stop();
    return false;
  }
  return true;
}

void capturerPhotoAvantWifi() {
  if (!TimerCAM.Camera.begin()) {
    Serial.println("Échec d'initialisation de la caméra.");
    return;
  }

  auto* capteur = TimerCAM.Camera.sensor;
  capteur->set_pixformat(capteur, PIXFORMAT_JPEG);
  capteur->set_framesize(capteur, FRAMESIZE_QVGA);
  delay(300); // Stabilisation exposition

  for (int essai = 1; essai <= 3; essai++) {
    if (TimerCAM.Camera.get()) {
      photoEnMemoire = true;
      heureCapturePhoto = lireHeureRTC();
      memoriserDate("last_photo", dernierePhoto, heureCapturePhoto);
      // Coupe le PIR immédiatement après capture pour démarrer les 5 min anti-spam
      couperPIR();
      Serial.printf("Photo capturée avant Wi-Fi (%u octets). PIR coupé.\n",
                    static_cast<unsigned>(TimerCAM.Camera.fb->len));
      return;
    }
    Serial.printf("Échec de capture %d/3.\n", essai);
    if (essai < 3) delay(200);
  }
}

void traiterReveil() {
  if (photoEnMemoire) {
    TimerCAM.Power.setLed(0);
    const auto* photo = TimerCAM.Camera.fb;
    size_t taille = photo->len;
    bool envoyee = envoyerJPEG(photo->buf, taille, niveauBatterieInitial);
    libererPhotoSiPresente();
    TimerCAM.Power.setLed(0);

    if (envoyee) {
      memoriserDate("last_bat", derniereBatterie, heureCapturePhoto);
      Serial.printf("Photo publiée : %u octets, batterie %d %%.\n",
                    static_cast<unsigned>(taille), niveauBatterieInitial);
      return;
    }
    Serial.println("Photo capturée, mais publication MQTT en échec.");
  }

  uint32_t maintenant = lireHeureRTC();
  bool batterieDue = !derniereBatterie || maintenant < derniereBatterie ||
                     maintenant - derniereBatterie >= DELAI_BATTERIE_SEC;
  if (batterieDue && mqtt.connected()) {
    if (envoyerBatterie(niveauBatterieInitial)) {
      memoriserDate("last_bat", derniereBatterie, maintenant);
      Serial.printf("Batterie publiée : %d %%.\n", niveauBatterieInitial);
    }
  }
}


// ---------- Programme principal ----------

void setup() {
  TimerCAM.begin(true);
  Serial.begin(115200);

  if (PILOTER_LED_GPIO4) {
    digitalWrite(4, LOW);
    pinMode(4, OUTPUT);
  }

  digitalWrite(SET_CD4013_PIN, LOW);
  pinMode(SET_CD4013_PIN, OUTPUT);

  digitalWrite(RESET_CD4013_PIN, LOW);
  pinMode(RESET_CD4013_PIN, OUTPUT);

  TimerCAM.Power.setLed(0);

  // Mesure de la batterie au repos (avant caméra et Wi-Fi) pour éviter les chutes de tension.
  niveauBatterieInitial = mesurerBatterieStable();
  Serial.printf("Batterie mesurée au démarrage : %d %%\n", niveauBatterieInitial);

  // Lire la cause du réveil avant de nettoyer les indicateurs du RTC.
  reveilRTC = TimerCAM.Rtc.getIRQstatus();
  TimerCAM.Rtc.disableIRQ();

  setenv("TZ", "UTC0", 1);
  tzset();

  if (!prefs.begin("nichoir", false)) {
    Serial.println("Mémoire des préférences indisponible. Redémarrage.");
    delay(2000);
    ESP.restart();
    return;
  }

  if (TimerCAM.Rtc.getVoltLow() || !lireHeureRTC()) {
    TimerCAM.Rtc.setDate(rtc_date_t(2026, 1, 1, 4));
    TimerCAM.Rtc.setTime(rtc_time_t(0, 0, 0));
    prefs.remove("last_photo");
    prefs.remove("last_bat");
    reveilRTC = false;
  }

  dernierePhoto = prefs.getUInt("last_photo", 0);
  derniereBatterie = prefs.getUInt("last_bat", 0);

  // Vérifie si la fenêtre anti-spam de 5 min est encore active
  uint32_t maintenant = lireHeureRTC();
  bool photoRecente = dernierePhoto && maintenant >= dernierePhoto &&
                      maintenant - dernierePhoto < DELAI_PHOTO_SEC;

  if (photoRecente) {
    couperPIR();
    pirAutoriseAuRepos = false;
    Serial.println("Fenêtre anti-spam active : PIR coupé (Q1 = 0).");
  } else {
    pirAutoriseAuRepos = true;
  }

  // Capture uniquement si pas en délai anti-spam (que ce soit un réveil AWAKE ou RTC)
  if (!photoRecente) {
    capturerPhotoAvantWifi();
  } else {
    Serial.println("Photo ignorée : délai de 5 min en cours.");
  }

  serveur.on("/", HTTP_GET, afficherPortail);
  serveur.on("/enregistrer", HTTP_POST, enregistrerDepuisPortail);
  serveur.onNotFound([]() {
    serveur.sendHeader("Location", "http://192.168.4.1/");
    serveur.send(302, "text/plain", "");
  });

  mqtt.setBufferSize(1024);
  mqtt.setSocketTimeout(3);
  mqtt.setCallback(recevoirConfiguration);

  if (chargerConfiguration()) {
    demarrerConnexion();
  } else {
    debutConnexion = millis() - TIMEOUT_RESEAU_MS;
    ouvrirPortail();
  }
}

void loop() {
  if (portailActif) {
    dns.processNextRequest();
    serveur.handleClient();
    if (changementDemande && millis() - dateEnregistrementWeb >= 1500) {
      demarrerConnexion();
    }
    delay(2);
    return;
  }

  if (!connexionPrete()) {
    if (millis() - debutConnexion >= TIMEOUT_RESEAU_MS) {
      Serial.println("Connexion impossible. Extinction pour économiser la batterie.");
      eteindreSysteme();
    }
    delay(10);
    return;
  }

  debutConnexion = millis();

  if (changementDemande) {
    demarrerConnexion();
    return;
  }

  if (!topicConfirmation.isEmpty() &&
      mqtt.publish(topicConfirmation.c_str(), "applique", false)) {
    topicConfirmation = "";
  }

  if (!traitementEffectue) {
    traitementEffectue = true;
    traiterReveil();
  }

  if (millis() - debutFenetreGalerie >= FENETRE_GALERIE_MS) {
    eteindreSysteme();
  }

  delay(5);
}
