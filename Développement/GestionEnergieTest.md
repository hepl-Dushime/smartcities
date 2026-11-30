# Firmware M5TimerCAM — Nichoir connecté (ultra basse consommation)

Ce programme pilote un **M5TimerCAM (ESP32)** avec coupure totale d'alimentation entre deux détections. Au repos, la caméra est physiquement éteinte ; elle est réveillée matériellement par un capteur PIR (SR602) via une bascule CD4013 et un MOSFET 2N7000 relié au bouton `USER_SWC` (S1).

## Dépendances (Arduino IDE)

- `M5TimerCAM` (M5Stack)
- `PubSubClient` (MQTT)
- `WiFi` et `Preferences` (intégrées au core ESP32)

## Configuration rapide

Les paramètres réseau et de temporisation se trouvent en haut du fichier :

| Constante | Rôle | Valeur par défaut |
| :--- | :--- | :--- |
| `RESET_CD4013_PIN` | Broche Grove envoyant le Reset à la bascule CD4013 | `13` (G13) |
| `WIFI_SSID` / `WIFI_PASSWORD` | Identifiants Wi-Fi | `electroProjectWifi` |
| `BROKER` | Adresse IP du serveur MQTT (port `1883`) | `192.168.2.47` |
| `TOPIC` | Topic d'envoi des photos | `nichoir/1/photo` |
| `TOPIC_BATTERIE` | Topic d'envoi du rapport batterie 24 h | `batterylevel` |
| `DELAI_CAPTURE_SEC` | Pause minimale entre deux photos | `300` s (5 min) |
| `DELAI_BATTERIE_SEC` | Durée avant réveil automatique pour l'état batterie | `86400` s (24 h) |

## Fonctionnement du code

Comme la caméra s'éteint complètement après chaque action, tout le cycle s'exécute une seule fois dans `setup()` (`loop()` n'est jamais atteint sur batterie) :

1. **Lecture de l'horloge RTC et de la mémoire flash**  
   `lireTimestampRTC()` récupère l'heure de l'horloge interne **BM8563** (toujours alimentée) et `Preferences` lit les derniers horodatages sauvegardés (`last_photo` et `last_bat`).

2. **Vérification de la pause de 5 minutes**  
   Si la dernière photo date de moins de `300 s`, le programme n'allume ni la caméra ni le Wi-Fi : il réarme directement la bascule et s'éteint (~0,3 s).

3. **Rapport de batterie quotidien (réveil 24 h)**  
   Si environ 24 h se sont écoulées depuis le dernier rapport, l'ESP32 se connecte au Wi-Fi/MQTT sans allumer la caméra et publie le pourcentage de batterie sur `batterylevel`.

4. **Capture photo et publication MQTT**  
   En cas de détection après la pause de 5 min :
   - Initialisation du capteur en JPEG (`QVGA`) et capture (3 essais max).
   - Connexion au Wi-Fi et au broker MQTT (avec timeouts de sécurité pour éviter de vider la batterie en cas de panne réseau).
   - Envoi sur `nichoir/1/photo` au format :
```text
NICH1
<niveau_batterie> %
<données_binaires_JPEG>
```
   - Sauvegarde de l'horodatage en mémoire flash si l'envoi réussit.

5. **Réarmement et extinction totale (`eteindreSysteme()`)**  
   - `rearmCD4013()` envoie une impulsion `HIGH` de `50 ms` sur `G13` pour remettre la sortie `Q1` de la CD4013 à `0 V` et relâcher le MOSFET.
   - Le Wi-Fi est coupé, puis `TimerCAM.Power.timerSleep(86400)` coupe totalement l'alimentation de l'ESP32 et programme le prochain réveil automatique dans 24 h.

## Débogage via le moniteur série

Le code intègre des logs détaillés à **115200 bauds** (`[ETAPE]`, `[BOUCLE]`, `[OK]`, `[ERREUR]`) permettant de suivre chaque phase (RTC, pause 5 min, capture, Wi-Fi, MQTT).

> **Note de test en USB :** Lorsque le câble USB est branché, `timerSleep()` ne peut pas couper l'alimentation 5 V. Le programme reste alors volontairement dans une boucle d'attente (`[BOUCLE ATTENTE USB]`). Débranchez l'USB pour tester l'extinction complète et le réveil par le PIR sur batterie / solaire.

## Code complet

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <M5TimerCAM.h>
#include <Preferences.h>
#include <time.h>

// G13 (fil jaune Grove) -> Broche 4 (RESET1) de la bascule CD4013
#define RESET_CD4013_PIN 13

const char* WIFI_SSID = "electroProjectWifi";
const char* WIFI_PASSWORD = "B1MesureEnv";
const char* TOPIC = "nichoir/1/photo";
const char* TOPIC_BATTERIE = "batterylevel";
const IPAddress BROKER(192, 168, 2, 47);

const uint32_t DELAI_CAPTURE_SEC = 300;        // 5 minutes
const uint32_t DELAI_BATTERIE_SEC = 86400;     // 24 heures
const uint32_t MARGE_REVEIL_24H_SEC = 86000;   // ~23h53

const unsigned long TIMEOUT_WIFI_MS = 10000UL;
const unsigned long TIMEOUT_MQTT_MS = 5000UL;

WiFiClient wifiClient;
PubSubClient mqtt(wifiClient);
Preferences prefs;

void rearmCD4013() {
  Serial.println("[CD4013] Envoi impulsion HIGH (50 ms) sur G13 pour relacher le MOSFET...");
  digitalWrite(RESET_CD4013_PIN, HIGH);
  delay(50);
  digitalWrite(RESET_CD4013_PIN, LOW);
  Serial.println("[CD4013] Impulsion terminee (G13 remis a LOW).");
}

void eteindreSysteme(const char* raison) {
  Serial.printf("\n[EXTINCTION] Raison : %s\n", raison);
  rearmCD4013();
  Serial.println("[WIFI] Coupure du Wi-Fi...");
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);
  Serial.printf("[SLEEP] Appel de TimerCAM.Power.timerSleep(%lu s)...\n",
                static_cast<unsigned long>(DELAI_BATTERIE_SEC));
  Serial.flush();
  TimerCAM.Power.timerSleep(DELAI_BATTERIE_SEC);

  // Cette boucle ne s'exécute que si le câble USB empêche l'extinction
  Serial.println("[INFO] Toujours allume (cable USB branche). Entree dans la boucle d'attente infinie.");
  while (true) {
    delay(5000);
    Serial.println("[BOUCLE ATTENTE USB] En attente de debranchement USB ou reset...");
  }
}

uint32_t lireTimestampRTC() {
  rtc_time_t t;
  rtc_date_t d;
  TimerCAM.Rtc.getTime(&t);
  TimerCAM.Rtc.getDate(&d);

  Serial.printf("[RTC] Date lue : %04d-%02d-%02d %02d:%02d:%02d\n",
                d.year, d.month, d.date, t.hours, t.minutes, t.seconds);

  if (d.year < 2024 || d.year > 2099) {
    Serial.println("[RTC] Date invalide -> Reinitialisation au 2026-01-01 00:00:00");
    d.year = 2026; d.month = 1; d.date = 1; d.weekDay = 4;
    t.hours = 0; t.minutes = 0; t.seconds = 0;
    TimerCAM.Rtc.setDate(&d);
    TimerCAM.Rtc.setTime(&t);
  }

  struct tm tmStruct = {};
  tmStruct.tm_year = d.year - 1900;
  tmStruct.tm_mon  = d.month - 1;
  tmStruct.tm_mday = d.date;
  tmStruct.tm_hour = t.hours;
  tmStruct.tm_min  = t.minutes;
  tmStruct.tm_sec  = t.seconds;
  return static_cast<uint32_t>(mktime(&tmStruct));
}

bool connecterReseau() {
  Serial.printf("[WIFI] Connexion au SSID '%s'...\n", WIFI_SSID);
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  unsigned long debut = millis();
  int essaiWiFi = 0;
  while (WiFi.status() != WL_CONNECTED) {
    if (millis() - debut >= TIMEOUT_WIFI_MS) {
      Serial.printf("\n[ERREUR WIFI] Timeout apres %lu ms (status=%d)\n",
                    TIMEOUT_WIFI_MS, WiFi.status());
      return false;
    }
    delay(250);
    essaiWiFi++;
    Serial.printf("[BOUCLE WIFI] Attente connexion... (%d)\n", essaiWiFi);
  }

  Serial.print("[OK WIFI] Connecte ! IP de la camera : ");
  Serial.println(WiFi.localIP());

  Serial.print("[MQTT] Tentative de connexion au broker ");
  Serial.print(BROKER);
  Serial.println(":1883...");
  mqtt.setServer(BROKER, 1883);

  debut = millis();
  int essaiMQTT = 0;
  while (!mqtt.connected()) {
    essaiMQTT++;
    Serial.printf("[BOUCLE MQTT] Essai #%d...\n", essaiMQTT);
    if (mqtt.connect("timercam-nichoir-1")) {
      Serial.println("[OK MQTT] Connecte au broker !");
      return true;
    }
    Serial.printf("[MQTT] Echec essai #%d, code retour = %d\n", essaiMQTT, mqtt.state());
    if (millis() - debut >= TIMEOUT_MQTT_MS) {
      Serial.printf("[ERREUR MQTT] Timeout apres %lu ms, dernier code = %d\n",
                    TIMEOUT_MQTT_MS, mqtt.state());
      return false;
    }
    delay(500);
  }
  return true;
}

bool envoyerBatterieSeule(int niveau, int tensionMv) {
  if (!mqtt.connected()) return false;
  char message[16];
  snprintf(message, sizeof(message), "%d %%", niveau);
  Serial.printf("[MQTT] Publication sur '%s' : '%s'\n", TOPIC_BATTERIE, message);
  if (!mqtt.publish(TOPIC_BATTERIE, message)) {
    Serial.println("[ERREUR MQTT] Echec publication batterie.");
    return false;
  }
  Serial.printf("[OK MQTT] Batterie publiee : %d%% (%.2f V)\n", niveau, tensionMv / 1000.0);
  return true;
}

bool envoyerPhotoAvecBatterie(const uint8_t* jpeg, size_t taille, int niveauCapture) {
  if (!mqtt.connected() || !jpeg || taille == 0) {
    Serial.println("[ERREUR MQTT] Impossible d'envoyer (non connecte ou photo vide).");
    return false;
  }
  char entete[32];
  const int longueur = snprintf(entete, sizeof(entete), "NICH1\n%d %%\n", niveauCapture);
  if (longueur <= 0 || static_cast<size_t>(longueur) >= sizeof(entete)) return false;

  Serial.printf("[MQTT] Debut publication photo (%u octets + %d entete) sur '%s'...\n",
                static_cast<unsigned>(taille), longueur, TOPIC);

  if (!mqtt.beginPublish(TOPIC, taille + longueur, false)) {
    Serial.println("[ERREUR MQTT] beginPublish a echoue.");
    wifiClient.stop();
    return false;
  }
  if (mqtt.write(reinterpret_cast<const uint8_t*>(entete), longueur) != static_cast<size_t>(longueur) ||
      mqtt.write(jpeg, taille) != taille) {
    Serial.println("[ERREUR MQTT] write a echoue.");
    wifiClient.stop();
    return false;
  }
  if (!mqtt.endPublish()) {
    Serial.println("[ERREUR MQTT] endPublish a echoue.");
    wifiClient.stop();
    return false;
  }
  Serial.println("[OK MQTT] Photo publiee avec succes !");
  return true;
}

void setup() {
  TimerCAM.begin(true);
  Serial.begin(115200);
  delay(200); // Laisse le temps au moniteur série de s'ouvrir

  Serial.println("\n========================================");
  Serial.println("[ETAPE 0] DEMARRAGE DU M5TIMERCAM");
  Serial.println("========================================");

  pinMode(RESET_CD4013_PIN, OUTPUT);
  digitalWrite(RESET_CD4013_PIN, LOW);
  TimerCAM.Power.setLed(0);

  Serial.println("[ETAPE 1] Lecture de l'horloge RTC et de la memoire flash...");
  const uint32_t maintenant = lireTimestampRTC();

  prefs.begin("nichoir", false);
  const uint32_t dernierePhoto = prefs.getUInt("last_photo", 0);
  const uint32_t dernierRapport = prefs.getUInt("last_bat", 0);

  Serial.printf("[FLASH] maintenant=%lu | last_photo=%lu | last_bat=%lu\n",
                static_cast<unsigned long>(maintenant),
                static_cast<unsigned long>(dernierePhoto),
                static_cast<unsigned long>(dernierRapport));

  // 1. Vérification pause 5 minutes
  Serial.println("[ETAPE 2] Verification de la pause de 5 minutes...");
  if (dernierePhoto != 0 && maintenant >= dernierePhoto &&
      (maintenant - dernierePhoto) < DELAI_CAPTURE_SEC) {
    Serial.printf("[DECISION] Pause active : seulement %lu s ecoulees (< %lu s).\n",
                  static_cast<unsigned long>(maintenant - dernierePhoto),
                  static_cast<unsigned long>(DELAI_CAPTURE_SEC));
    prefs.end();
    eteindreSysteme("Pause 5 minutes active");
  } else {
    Serial.println("[DECISION] Pause de 5 minutes OK (delai depasse ou premiere photo).");
  }

  // 2. Mesure batterie et vérification réveil 24h
  const int tensionMv = TimerCAM.Power.getBatteryVoltage();
  const int niveauBat = TimerCAM.Power.getBatteryLevel();
  Serial.printf("[BATTERIE] Niveau : %d%% | Tension : %.2f V\n", niveauBat, tensionMv / 1000.0);

  Serial.println("[ETAPE 3] Verification si c'est le reveil 24h...");
  const bool estReveil24h = (dernierRapport != 0 && maintenant >= dernierRapport &&
                             (maintenant - dernierRapport) >= MARGE_REVEIL_24H_SEC);

  if (estReveil24h) {
    Serial.println("[DECISION] Mode REVEIL 24H (batterie seule, sans camera).");
    if (connecterReseau()) {
      if (envoyerBatterieSeule(niveauBat, tensionMv)) {
        prefs.putUInt("last_bat", maintenant);
      }
      mqtt.loop();
      delay(100);
    }
    prefs.end();
    eteindreSysteme("Fin du rapport batterie 24h");
  }

  // 3. Mode détection oiseau -> Caméra + MQTT
  Serial.println("[DECISION] Mode DETECTION MOUVEMENT (photo + MQTT).");
  Serial.println("[ETAPE 4] Initialisation de la camera...");
  if (!TimerCAM.Camera.begin()) {
    Serial.println("[ERREUR CAMERA] TimerCAM.Camera.begin() a echoue !");
    prefs.end();
    eteindreSysteme("Erreur initialisation camera");
  }
  Serial.println("[OK CAMERA] Camera initialisee.");

  auto* capteur = TimerCAM.Camera.sensor;
  capteur->set_pixformat(capteur, PIXFORMAT_JPEG);
  capteur->set_framesize(capteur, FRAMESIZE_QVGA);
  Serial.println("[CAMERA] Stabilisation exposition (500 ms)...");
  delay(500);

  Serial.println("[ETAPE 5] Entree dans la boucle de capture (3 essais max)...");
  bool succesCapture = false;
  for (int essai = 1; essai <= 3; essai++) {
    Serial.printf("[BOUCLE CAPTURE] Essai %d/3...\n", essai);
    if (TimerCAM.Camera.get()) {
      succesCapture = true;
      Serial.printf("[OK CAPTURE] Photo prise (%u octets) !\n",
                    static_cast<unsigned>(TimerCAM.Camera.fb->len));
      break;
    }
    Serial.printf("[ERREUR CAPTURE] Echec essai %d/3.\n", essai);
    if (essai < 3) delay(300);
  }

  if (succesCapture) {
    Serial.println("[ETAPE 6] Connexion reseau (Wi-Fi + MQTT)...");
    if (connecterReseau()) {
      Serial.println("[ETAPE 7] Envoi de la photo...");
      TimerCAM.Power.setLed(255);
      const auto* photo = TimerCAM.Camera.fb;
      const bool envoyee = envoyerPhotoAvecBatterie(photo->buf, photo->len, niveauBat);
      TimerCAM.Camera.free();
      TimerCAM.Power.setLed(0);

      if (envoyee) {
        Serial.println("[FLASH] Sauvegarde de l'heure de la photo.");
        prefs.putUInt("last_photo", maintenant);
        prefs.putUInt("last_bat", maintenant);
      }
      mqtt.loop();
      delay(100);
    } else {
      Serial.println("[ANNULATION] Reseau indisponible : liberation de la photo sans envoi.");
      TimerCAM.Camera.free();
    }
  } else {
    Serial.println("[ERREUR] Aucune photo capturee apres 3 essais.");
  }

  prefs.end();
  eteindreSysteme("Fin normale du cycle");
}

void loop() {
  Serial.println("[BOUCLE LOOP] Ne devrait jamais s'afficher.");
  delay(5000);
}
```
