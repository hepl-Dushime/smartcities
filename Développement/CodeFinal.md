# Nichoir Connecté Autonome (M5TimerCAM + MQTT)

Système de surveillance autonome pour nichoir basé sur un **M5TimerCAM (ESP32)** avec coupure matérielle complète de l'alimentation entre les détections (bascule **CD4013** + MOSFET **2N7000** + capteur PIR **SR602**) pour atteindre plusieurs mois d'autonomie sur batterie LiPo 3,7 V.

---

## Fonctionnalités

- **Zéro consommation en veille profonde matérielle :** la caméra est physiquement coupée entre deux mouvements (consommation résiduelle uniquement due au PIR SR602 et à la bascule CD4013).
- **Capture ultra-rapide avant Wi-Fi :** prise de photo immédiate dès le réveil pour capturer l'oiseau avant l'établissement de la connexion réseau.
- **Anti-spam intégré :** délai minimal de **5 minutes** entre deux envois de photo (mémorisé via l'horloge RTC et la mémoire flash NVS).
- **Suivi batterie et réveil périodique :** mesure stabilisée au démarrage et publication quotidienne du niveau de batterie via MQTT.
- **Portail captif Wi-Fi (`Nichoir-Config`) :** configuration initiale simple depuis un smartphone ou un PC sans recompiler le code, plus mise à jour à distance via topic MQTT.
- **Indicateur visuel :** LED témoin sur **G4** allumée pendant la capture et l'envoi de la photo.

---

## Matériel requis

- **M5Stack TimerCAM** (ESP32 + capteur OV3660 + RTC BM8563)
- **Batterie LiPo 3,7 V**
- **Capteur de mouvement PIR SR602**
- **Bascule D CMOS CD4013** (boîtier DIP-14)
- **Transistor MOSFET canal N 2N7000** (boîtier TO-92)
- **1 × Résistance 10 kΩ** (pull-down sur `RESET1` de la CD4013)
- **1 × Résistance 470 Ω** (limitation de courant pour la LED témoin)
- **1 × LED standard** (témoin de prise de photo)

---

## Schéma de câblage complet

### 1. Alimentation générale
| Composant de départ | Broche / Fil | Relié à | Rôle |
| :--- | :--- | :--- | :--- |
| Batterie LiPo 3,7 V | `(+) Rouge` | Rail `(+)` | Alimentation permanente 3,7 V |
| Batterie LiPo 3,7 V | `(-) Noir` | Rail `(-) GND` | Masse commune |

### 2. Capteur PIR (SR602)
| Broche du PIR | Couleur typique | Reliée à | Rôle |
| :--- | :--- | :--- | :--- |
| `(+) VCC` | Rouge / Marron | Rail `(+)` | Alimentation 3,7 V |
| `(-) GND` | Noir / Bleu | Rail `(-) GND` | Masse commune |
| `OUT` | Jaune / Blanc | **CD4013 Broche 3 (`CLK1`)** | Front montant lors d'un mouvement |

### 3. Bascule CD4013 (DIP-14)
> **Repérage :** encoche vers le haut — broche `1` en haut à gauche, `7` en bas à gauche, `8` en bas à droite, `14` en haut à droite.

| Broche | Nom | Reliée à | Rôle |
| :--- | :--- | :--- | :--- |
| **1** | `Q1` | **2N7000 Gate (G)** | Pilote la grille du MOSFET |
| **2** | `Q̄1` | *Libre* | Non utilisée |
| **3** | `CLK1` | **PIR `OUT`** | Horloge de déclenchement |
| **4** | `RESET1` | **Grove Jaune (`G13`)** + **Résistance 10 kΩ vers `GND`** | Extinction envoyée par l'ESP32 |
| **5** | `DATA1` | Rail `(+)` | Force l'état haut (`1`) au front montant |
| **6** | `SET1` | Rail `(-) GND` | Désactivé |
| **7** | `VSS` | Rail `(-) GND` | Masse de la puce |
| **8–11** | `RESET2`, `DATA2`, `SET2`, `CLK2` | Rail `(-) GND` | Neutralisation de la 2e bascule |
| **12–13** | `Q2`, `Q̄2` | *Libre* | Non utilisées |
| **14** | `VDD` | Rail `(+)` | Alimentation 3,7 V de la puce |

### 4. Transistor MOSFET 2N7000 (TO-92)
> **Repérage :** face plate vers soi, pattes vers le bas — de gauche à droite : **Source (S)**, **Gate (G)**, **Drain (D)**.

| Patte | Nom | Reliée à | Rôle |
| :--- | :--- | :--- | :--- |
| Gauche | **Source (S)** | Rail `(-) GND` | Référence masse |
| Milieu | **Gate (G)** | **CD4013 Broche 1 (`Q1`)** | Commande d'ouverture/fermeture |
| Droite | **Drain (D)** | **Soudure bouton `S1` (`USER_SWC`)** | Simule l'appui d'allumage |

### 5. M5TimerCAM (Port Grove & LED)
| Connexion | Fil / Broche | Relié à | Rôle |
| :--- | :--- | :--- | :--- |
| Bouton `S1` | `USER_SWC` | **2N7000 Drain (D)** | Maintien / réveil matériel |
| Port Grove | `Noir (GND)` | Rail `(-) GND` | Masse commune |
| Port Grove | `Rouge (5V)` | **ISOLÉ / NON BRANCHÉ** | Évite tout conflit d'alimentation |
| Port Grove | `Blanc (G4)` | **Résistance 470 Ω** → **LED (+)** → `GND` | LED témoin de capture/envoi |
| Port Grove | `Jaune (G13)` | **CD4013 Broche 4 (`RESET1`)** | Impulsion d'extinction |

---

## Bibliothèques Arduino requises

Installez les bibliothèques suivantes depuis le gestionnaire de bibliothèques Arduino (ou PlatformIO) :
- `M5TimerCAM`
- `PubSubClient`
- `ArduinoJson` (v7+)

---

## Topics MQTT

| Topic | Direction | Description |
| :--- | :--- | :--- |
| `nichoir/1/photo` | Publication | En-tête `NICH1\n<batterie> %\n` suivi du flux binaire JPEG |
| `batterylevel` | Publication | Niveau de batterie en pourcentage (`XX %`) |
| `nichoir/1/config/set` | Souscription | Mise à jour JSON de la configuration Wi-Fi / broker |
| `nichoir/1/config/ack/<id>` | Publication | Accusé de réception (`recu` puis `applique`) |

---

## Configuration initiale (Portail Captif)

1. Au premier démarrage (ou si aucune configuration n'est enregistrée), le M5TimerCAM crée un point d'accès Wi-Fi :
   - **SSID :** `Nichoir-Config`
   - **Mot de passe :** `Configurer123`
2. Connectez-vous à ce réseau puis ouvrez **`http://192.168.4.1/`**.
3. Renseignez votre réseau Wi-Fi, l'adresse IPv4 du broker MQTT (ex. Raspberry Pi) et le port (`1883` par défaut), puis validez.

---

## Code source (`nichoir_timercam.ino`)

```cpp
#include <WiFi.h>
#include <DNSServer.h>
#include <WebServer.h>
#include <Preferences.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <M5TimerCAM.h>
#include <ctype.h>
#include <time.h>

// GPIO 13 commande RESET1 de la CD4013.
// Le PIR déclenche la bascule qui alimente le TimerCAM.
constexpr uint8_t RESET_CD4013_PIN = 13;
constexpr uint8_t LED_PHOTO_PIN = 4; // Fil blanc G4 du port Grove + résistance 470 Ω vers GND

const char* AP_SSID = "Nichoir-Config";
const char* AP_PASSWORD = "Configurer123";

const char* TOPIC_PHOTO = "nichoir/1/photo";
const char* TOPIC_BATTERIE = "batterylevel";
const char* TOPIC_CONFIG = "nichoir/1/config/set";

constexpr uint32_t DELAI_PHOTO_SEC = 5UL * 60;    // 5 min anti-spam entre deux photos
constexpr uint32_t DELAI_BATTERIE_SEC = 24UL * 60 * 60;
constexpr uint32_t FENETRE_GALERIE_MS = 5000;     // 5 s avant extinction
constexpr uint32_t TIMEOUT_RESEAU_MS = 30000;     // 30 s max avant extinction si Wi-Fi/MQTT HS
constexpr uint32_t INTERVALLE_MQTT_MS = 1000;     // 1 s entre deux essais MQTT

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
<input name="broker" placeholder="192.168.2.34" required>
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
  digitalWrite(LED_PHOTO_PIN, LOW);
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
  digitalWrite(LED_PHOTO_PIN, LOW);
  libererPhotoSiPresente();

  uint32_t maintenant = lireHeureRTC();
  if (!maintenant) {
    Serial.println("RTC illisible. Caméra maintenue sous tension.");
    delay(1000);
    return;
  }

  uint32_t prochain = maintenant + 60;
  if (derniereBatterie && derniereBatterie <= maintenant &&
      maintenant - derniereBatterie < DELAI_BATTERIE_SEC) {
    prochain = derniereBatterie + DELAI_BATTERIE_SEC;
  }

  time_t minuteReveil = ((prochain + 59UL) / 60UL) * 60UL;
  struct tm reveil;
  gmtime_r(&minuteReveil, &reveil);

  mqtt.disconnect();
  WiFi.disconnect(true);
  TimerCAM.Power.setLed(0);

  TimerCAM.Rtc.disableIRQ();
  TimerCAM.Rtc.setAlarmIRQ(rtc_time_t(reveil.tm_hour, reveil.tm_min, 0));

  Serial.printf("Extinction. Alarme RTC à %02d:%02d.\n",
                reveil.tm_hour, reveil.tm_min);
  Serial.flush();

  digitalWrite(RESET_CD4013_PIN, HIGH);
  delay(50);
  digitalWrite(RESET_CD4013_PIN, LOW);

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

  digitalWrite(LED_PHOTO_PIN, HIGH);
  for (int essai = 1; essai <= 3; essai++) {
    if (TimerCAM.Camera.get()) {
      photoEnMemoire = true;
      heureCapturePhoto = lireHeureRTC();
      memoriserDate("last_photo", dernierePhoto, heureCapturePhoto);
      Serial.printf("Photo capturée avant Wi-Fi (%u octets).\n",
                    static_cast<unsigned>(TimerCAM.Camera.fb->len));
      digitalWrite(LED_PHOTO_PIN, LOW);
      return;
    }
    Serial.printf("Échec de capture %d/3.\n", essai);
    if (essai < 3) delay(200);
  }
  digitalWrite(LED_PHOTO_PIN, LOW);
}

void traiterReveil() {
  if (photoEnMemoire) {
    TimerCAM.Power.setLed(255);
    digitalWrite(LED_PHOTO_PIN, HIGH);
    const auto* photo = TimerCAM.Camera.fb;
    size_t taille = photo->len;
    bool envoyee = envoyerJPEG(photo->buf, taille, niveauBatterieInitial);
    libererPhotoSiPresente();
    digitalWrite(LED_PHOTO_PIN, LOW);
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

  digitalWrite(LED_PHOTO_PIN, LOW);
  pinMode(LED_PHOTO_PIN, OUTPUT);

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

  // Capture immédiate au réveil (avant de lancer le Wi-Fi) si le délai est écoulé.
  uint32_t maintenant = lireHeureRTC();
  bool photoRecente = dernierePhoto && maintenant >= dernierePhoto &&
                      maintenant - dernierePhoto < DELAI_PHOTO_SEC;
  if (!reveilRTC && !photoRecente) {
    capturerPhotoAvantWifi();
  } else if (photoRecente && !reveilRTC) {
    Serial.println("Photo ignorée : délai anti-spam en cours.");
  }

  serveur.on("/", HTTP_GET, afficherPortail);
  serveur.on("/enregistrer", HTTP_POST, enregistrerDepuisPortail);
  serveur.onNotFound([]() {
    serveur.sendHeader("Location", "[http://192.168.4.1/](http://192.168.4.1/)");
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
```
