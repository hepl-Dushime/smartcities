# Nichoir Connecté Autonome (M5Stack TimerCAM) — Architecture & Rétrospective

## 1. Objectif et contrainte d'autonomie (6 mois)

Ce projet vise à concevoir un système de surveillance autonome pour nichoir basé sur une **M5Stack TimerCAM**, un capteur infrarouge **PIR SR-602**, une bascule **CD4013** et des transistors/MOSFETs pour la gestion de l'alimentation et de la signalisation, avec pour objectif d'atteindre **6 mois d'autonomie** sur batterie.

Pour tenir plusieurs mois sans recharge fréquente, l'architecture repose sur deux principes :
- Limiter au maximum la consommation hors phases utiles (stabilisation, capture et transmission).
- Éviter les fuites de courant et les déclenchements parasites liés à la logique matérielle ou aux délais réseau.

---

## 2. Pourquoi l'architecture a évolué

### Logique active basse du signal `AWAKE` et choix des transistors
Le signal `AWAKE` fonctionne en **logique active basse** : il est autour de **3,6 V au repos** et passe à **0 V** lors d'un réveil.
- Un transistor **NPN** (ex. `BC547`) ou un **MOSFET canal N** (ex. `IRLZ44N`) mal placé ou utilisé en inverseur avec tirage peut entraîner une LED allumée en continu pendant la veille ou un courant permanent dans une résistance de polarisation.
- Pour une LED de signalisation qui doit rester éteinte au repos et ne réagir qu'au réveil (`0 V`), une commande en **type P** (canal P / PNP) évite une consommation inutile pendant toute la phase de repos.

### Limites du CD4013 et alimentation du PIR
La bascule logique **CD4013** ne délivre qu'un courant limité (quelques milliampères, partagés sur le boîtier, sans multiplier la tension d'alimentation).
- Alimenter directement le PIR sur `Q1` risquerait de faire chuter la tension ou de perturber le cycle de contrôle.
- Piloter un **MOSFET** par la sortie logique permet de commuter l'alimentation du PIR proprement sans surcharger la bascule.

### Stabilisation (`warm-up`) et comportement du PIR SR-602
Le capteur **MH-SR602** possède une phase de démarrage/stabilisation à la mise sous tension, un temps de blocage fixe de 2 s et une durée de sortie haute par défaut de 2,5 s (modifiable via la résistance de délai CMS `0603`).
- Si l'électronique réagit trop tôt ou si un signal de sortie apparaît pendant la stabilisation, cela peut provoquer des déclenchements ou allumages indésirables.
- Le cycle prévoit donc une attente de stabilisation (`STAB_PIR_SECONDES`) avant de laisser la main au réveil par mouvement.

### Stratégie de veille : `light_sleep`, `powerOff()` et `timerSleep()`
Plutôt que de laisser le microcontrôleur en veille légère en permanence :
- **`esp_light_sleep_start()`** n'est utilisé que pendant la phase de stabilisation (`STAB_PIR_SECONDES`, 10 s max) après l'impulsion `PIN_SET`, puis le réveil par timer est désactivé (`esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_TIMER)`).
- **`TimerCAM.Power.powerOff()`** coupe ensuite l'alimentation de la carte jusqu'à l'arrivée du signal `AWAKE` issu du PIR.
- **`TimerCAM.Power.timerSleep(...)`** gère la pause périodique (`PAUSE_SECONDES`, 300 s soit 5 minutes) après la prise de photo et l'impulsion `PIN_RESET`.

### Compensation du temps Wi-Fi / MQTT
La connexion Wi-Fi et la publication MQTT prennent un temps variable selon la qualité du réseau et le broker.
- Sans compensation, ce temps s'ajoute à la stabilisation ou à l'intervalle de 5 minutes.
- La fonction `tempsCompenseSec()` soustrait la durée mesurée dans `envoyerMqtt()` à `STAB_PIR_SECONDES` et à `PAUSE_SECONDES`, tout en conservant un minimum de sécurité (`1 s` et `5 s`) si le réseau est lent ou indisponible.

### Persistance d'état et file de rattrapage MQTT
- La namespace `Preferences` `"nichoir"` conserve l'`etat` (`1` ou `2`) entre les réveils, avec `FORCER_ETAT` (`0`, `1` ou `2`) pour faciliter les tests.
- La namespace `Preferences` `"mqttlog"` numérote les messages (`seq`) et garde en mémoire les messages non transmis (`pend`, limité à 400 caractères) afin de les renvoyer dès qu'une connexion MQTT aboutit, avant d'éteindre la radio Wi-Fi (`WiFi.mode(WIFI_OFF)`).

---

## 3. Code source

```cpp
#include <M5TimerCAM.h>
#include <Preferences.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include "esp_sleep.h"

// ================= CONFIGURATION =================
#define PIN_SET           4    // -> SET1 (broche 6 CD4013)
#define PIN_RESET         13   // -> RESET1 (broche 4 CD4013)

#define DUREE_IMPULSION   500  // ms
#define STAB_PIR_SECONDES 10   // light sleep uniquement pendant la stabilisation (10s max)
#define PAUSE_SECONDES    300  // 300s = 5 minutes entre deux cycles

#define PRENDRE_PHOTO     true
#define ACTIVER_WIFI      true
#define TENTATIVES_WIFI   2
// 0 = normal | 1 ou 2 = force l'état au prochain démarrage (remettre 0 ensuite !)
#define FORCER_ETAT       0

const char* WIFI_SSID   = "electroProjectWifi";
const char* WIFI_PASS   = "B1MesureEnv";
const char* MQTT_BROKER = "broker.emqx.io";
const int   MQTT_PORT   = 1883;
const char* MQTT_TOPIC  = "Nichoirtest/CestMoiNelly";
// =================================================

Preferences prefs;
WiFiClient espClient;
PubSubClient mqtt(espClient);

void envoyerImpulsion(int pin) {
  pinMode(pin, OUTPUT);
  digitalWrite(pin, HIGH);
  delay(DUREE_IMPULSION);
  digitalWrite(pin, LOW);
}

unsigned long envoyerMqtt(const String& message) {
  unsigned long debutGlobal = millis();
  if (!ACTIVER_WIFI) return 0;

  Preferences lp;
  lp.begin("mqttlog", false);
  uint32_t seq = lp.getUInt("seq", 0) + 1;
  lp.putUInt("seq", seq);
  String pending = lp.getString("pend", "");

  unsigned long debutWifi = millis();
  bool wifiOk = false;
  for (uint8_t t = 0; t < TENTATIVES_WIFI && !wifiOk; t++) {
    WiFi.disconnect(true);
    delay(200);
    WiFi.mode(WIFI_STA);
    WiFi.begin(WIFI_SSID, WIFI_PASS);
    unsigned long d = millis();
    while (WiFi.status() != WL_CONNECTED && millis() - d < 8000) delay(200);
    wifiOk = (WiFi.status() == WL_CONNECTED);
  }
  unsigned long dureeWifi = millis() - debutWifi;

  String complet = "#" + String(seq) + " " + message +
                   " | wifi=" + String(dureeWifi) + "ms";
  bool envoye = false;

  if (wifiOk) {
    mqtt.setServer(MQTT_BROKER, MQTT_PORT);
    String clientId = "TimerCAM_Nichoir_" + String((uint32_t)ESP.getEfuseMac(), HEX);
    if (mqtt.connect(clientId.c_str())) {
      if (pending.length() > 0) {
        String ancien = "[RENVOI] " + pending;
        mqtt.publish(MQTT_TOPIC, ancien.c_str());
        mqtt.loop();
      }
      envoye = mqtt.publish(MQTT_TOPIC, complet.c_str());
      mqtt.loop();
      delay(200);
      mqtt.disconnect();
    }
  }

  if (envoye) {
    lp.putString("pend", "");
  } else {
    String garde = pending + (pending.length() ? " ;; " : "") + complet + " (non envoye)";
    if (garde.length() > 400) garde = garde.substring(garde.length() - 400);
    lp.putString("pend", garde);
  }
  lp.end();

  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);

  return millis() - debutGlobal;
}

uint32_t tempsCompenseSec(uint32_t cibleSec, unsigned long dureeMs, uint32_t minSec) {
  unsigned long dureeSecArrondi = (dureeMs + 500UL) / 1000UL;
  if (dureeSecArrondi >= cibleSec) return minSec;
  uint32_t restant = cibleSec - (uint32_t)dureeSecArrondi;
  return (restant < minSec) ? minSec : restant;
}

String infoBatterie() {
  int mv  = TimerCAM.Power.getBatteryVoltage();
  int pct = TimerCAM.Power.getBatteryLevel();
  return " | Bat: " + String(mv) + "mV (" + String(pct) + "%)";
}

bool prendrePhoto() {
  if (!PRENDRE_PHOTO) return false;
  TimerCAM.Camera.begin();
  delay(300);
  bool ok = TimerCAM.Camera.get();
  if (ok) {
    // ici : sauvegarder / envoyer l'image (TimerCAM.Camera.fb)
    delay(100);
    TimerCAM.Camera.free();
  }
  return ok;
}

void setup() {
  TimerCAM.begin(true);
  Serial.begin(115200);
  delay(100);

  pinMode(PIN_SET, OUTPUT);
  pinMode(PIN_RESET, OUTPUT);
  digitalWrite(PIN_SET, LOW);
  digitalWrite(PIN_RESET, LOW);

  prefs.begin("nichoir", false);
  if (FORCER_ETAT == 1 || FORCER_ETAT == 2) prefs.putInt("etat", FORCER_ETAT);
  int etat = prefs.getInt("etat", 1);

  if (etat == 1) {
    // --- ETAT 1 : réveil RTC -> SET (allume le PIR) ---
    TimerCAM.Rtc.disableIRQ();
    TimerCAM.Rtc.clearIRQ();

    TimerCAM.Power.setLed(255);
    envoyerImpulsion(PIN_SET);

    prefs.putInt("etat", 2);   // sauvegardé avant le WiFi
    prefs.end();

    unsigned long dureeMqttMs = envoyerMqtt(
        "[ETAT 1] SET envoye -> PIR ON -> stab " +
        String(STAB_PIR_SECONDES) + "s" + infoBatterie());
    TimerCAM.Power.setLed(0);

    // Light sleep compensé pendant la stabilisation (10s max au total)
    uint32_t stabRestante = tempsCompenseSec(STAB_PIR_SECONDES, dureeMqttMs, 1);
    esp_sleep_enable_timer_wakeup((uint64_t)stabRestante * 1000000ULL);
    esp_light_sleep_start();
    esp_sleep_disable_wakeup_source(ESP_SLEEP_WAKEUP_TIMER);

    // Extinction totale : seul AWAKE réveillera la carte
    TimerCAM.Rtc.disableIRQ();
    TimerCAM.Rtc.clearIRQ();
    TimerCAM.Power.powerOff();
  }
  else {
    // --- ETAT 2 : réveil AWAKE -> photo, RESET (coupe le PIR), pause RTC ---
    TimerCAM.Rtc.clearIRQ();

    TimerCAM.Power.setLed(255);
    bool photo = prendrePhoto();
    envoyerImpulsion(PIN_RESET);

    prefs.putInt("etat", 1);
    prefs.end();

    unsigned long dureeMqttMs = envoyerMqtt(
        String("[ETAT 2] Mouvement -> photo ") + (photo ? "OK" : "KO/off") +
        " -> RESET envoye -> pause RTC " + String(PAUSE_SECONDES) + "s" + infoBatterie());
    TimerCAM.Power.setLed(0);

    uint32_t pauseRestante = tempsCompenseSec(PAUSE_SECONDES, dureeMqttMs, 5);
    TimerCAM.Rtc.clearIRQ();
    TimerCAM.Power.timerSleep(pauseRestante);
  }
}

void loop() {
}
