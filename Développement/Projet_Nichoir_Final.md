# 🪺 Nichoir Connecté autonome — Firmware M5Stack TimerCAM

Ce dépôt contient le code source embarqué (Arduino / C++ pour ESP32) d'un **nichoir connecté autonome sur batterie**. Le système repose sur une **machine à états ultra-basse consommation** pilotée par un capteur de mouvement **PIR**, une bascule bistable matérielle (**CD4013**) et l'horloge temps réel (**RTC BM8563**) intégrée à la carte **M5Stack TimerCAM**.

Lorsqu'un mouvement est détecté, la caméra capture une photo JPEG (QVGA), relève le niveau de batterie, transmet l'image et les journaux d'exécution via **MQTT**, puis coupe l'alimentation du capteur PIR pour entrer en veille profonde pendant une période de temporisation définie.

---

## 📋 Table des matières

1. [Architecture matérielle et principe de fonctionnement](#-architecture-matérielle-et-principe-de-fonctionnement)
2. [Machine à états (Cycle de vie)](#-machine-à-états-cycle-de-vie)
3. [Brochage (Pinout)](#-brochage-pinout)
4. [Dépendances logicielles](#-dépendances-logicielles)
5. [Configuration et constantes](#-configuration-et-constantes)
6. [Communication MQTT & Format des données](#-communication-mqtt--format-des-données)
7. [Configuration dynamique (Portail Captif & OTA MQTT)](#-configuration-dynamique-portail-captif--ota-mqtt)
8. [Mécanismes de résilience et d'économie d'énergie](#-mécanismes-de-résilience-et-déconomie-dénergie)
9. [Détail des fonctions du code](#-détail-des-fonctions-du-code)
10. [Code source complet](#-code-source-complet)

---

## ⚙️ Architecture matérielle et principe de fonctionnement

La M5Stack TimerCAM est alimentée par une batterie LiPo et gère son propre rail d'alimentation via un circuit de maintien interne (`HOLD` / `WAKE`). Pour éviter que le capteur PIR ne consomme de l'énergie inutilement pendant les phases de repos (après une capture), son alimentation est pilotée par une **bascule D matérielle (CD4013)** montée en mémoire 1 bit :

* **Impulsion `SET` (GPIO 4)** : Active la sortie `Q` de la bascule CD4013, alimentant le capteur PIR.
* **Impulsion `RESET` (GPIO 13)** : Désactive la sortie `Q`, coupant totalement l'alimentation du capteur PIR.
* **Signal du PIR (`AWAKE`)** : Lorsque le PIR est actif et détecte un oiseau, il déclenche le réveil matériel externe (`WAKE`) de la TimerCAM.
* **Horloge RTC (`BM8563`)** : Permet de réveiller la TimerCAM après une durée précise (`PAUSE_SECONDES`) lorsque le PIR est éteint.

---

## 🔄 Machine à états (Cycle de vie)

L'état courant est sauvegardé de manière non volatile dans la mémoire flash (**NVS** via la bibliothèque `Preferences`, espace de noms `"nichoir"`, clé `"etat"`) afin de survivre aux coupures d'alimentation complètes (`powerOff()`).

```text
                       [ Démarrage / Réveil ]
                                 │
                        Lecture NVS ("etat")
                         ┌───────┴───────┐
                         ▼               ▼
                 ┌──────────────┐ ┌──────────────┐
                 │    ÉTAT 1    │ │    ÉTAT 2    │
                 │ (Réveil RTC) │ │(Réveil PIR)  │
                 └───────┬──────┘ └───────┬──────┘
                         │                │
         1. Impulsion SET (PIR ON)        │ 1. Capture photo JPEG (QVGA)
         2. Sauvegarde etat = 2           │ 2. Impulsion RESET (PIR OFF)
         3. Log MQTT + Batterie           │ 3. Sauvegarde etat = 1
         4. Light Sleep compensé (10s)    │ 4. Envoi Photo + Log MQTT
         5. Extinction totale (powerOff)  │ 5. Deep Sleep RTC (300s)
                         │                │
                         ▼                ▼
             [ Attente mouvement PIR ] [ Temporisation 5 min ]
                         │                │
                         └──► (Mouvement) ┴──► (Fin timer RTC)
```

### Détail des deux états

| État | Déclencheur du réveil | Actions effectuées | Mode de veille final |
| :--- | :--- | :--- | :--- |
| **État 1** | Fin de la temporisation **RTC** (ou premier démarrage) | 1. Désactive les interruptions RTC.<br>2. Envoie une impulsion haute de 500 ms sur `PIN_SET` (allume le PIR).<br>3. Enregistre `etat = 2` en NVS.<br>4. Publie un message de diagnostic + tension batterie sur MQTT.<br>5. Effectue un `light_sleep` compensé pour laisser le capteur PIR se stabiliser (10 s max au total). | **`TimerCAM.Power.powerOff()`**<br>Extinction complète de la carte. Seul un front montant sur la broche `WAKE` (mouvement PIR) peut la réveiller. |
| **État 2** | Détection de mouvement par le **PIR** (`WAKE`) | 1. Initialise la caméra et capture une image JPEG (`QVGA`).<br>2. Envoie une impulsion haute de 500 ms sur `PIN_RESET` (éteint le PIR).<br>3. Enregistre `etat = 1` en NVS.<br>4. Publie le log et l'image JPEG par blocs de 1024 octets sur MQTT.<br>5. Libère le buffer mémoire de la caméra. | **`TimerCAM.Power.timerSleep(pauseRestante)`**<br>Mise en veille profonde pilotée par le timer RTC pendant `PAUSE_SECONDES` (compensé du temps Wi-Fi). |

> **Note importante :** L'état suivant est toujours enregistré en flash **avant** l'initialisation du Wi-Fi. Ainsi, même en cas de chute de tension critique ou de plantage réseau pendant la transmission, la machine à états reste cohérente au redémarrage suivant.

---

## 🔌 Brochage (Pinout)

| Broche M5TimerCAM | Constante dans le code | Connexion matérielle | Rôle |
| :--- | :--- | :--- | :--- |
| **GPIO 4** | `PIN_SET` | Broche 6 (`SET1`) du **CD4013** | Impulsion `HIGH` (500 ms) pour activer l'alimentation du PIR. |
| **GPIO 13** | `PIN_RESET` | Broche 4 (`RESET1`) du **CD4013** | Impulsion `HIGH` (500 ms) pour couper l'alimentation du PIR. |
| **GPIO 33 / WAKE** | *(Géré par `M5TimerCAM.h`)* | Sortie signal du capteur **PIR** | Réveille matériellement l'ESP32 lorsque le système est en `powerOff()`. |

---

## 📦 Dépendances logicielles

Ce projet est conçu pour être compilé avec l'**IDE Arduino** ou **PlatformIO** (cible : `M5TimerCAM` / `ESP32`).

### Bibliothèques requises
* **`M5TimerCAM`** : Gestion de la caméra OV3660, du RTC BM8563, de la LED d'état et de l'alimentation.
* **`PubSubClient`** (Nick O'Leary) : Client MQTT avec support d'envoi par flux (`beginPublish` / `write` / `endPublish`).
* **`ArduinoJson`** (Benoit Blanchon — v7+) : Sérialisation et désérialisation de la configuration en NVS et via MQTT.
* **Bibliothèques natives ESP32** : `WiFi.h`, `Preferences.h`, `WebServer.h`, `DNSServer.h`, `esp_sleep.h`.

---

## 🛠️ Configuration et constantes

Les paramètres principaux sont regroupés en tête de fichier :

```cpp
// Broches de contrôle de la bascule CD4013
#define PIN_SET             4     // -> SET1 (broche 6 CD4013)
#define PIN_RESET           13    // -> RESET1 (broche 4 CD4013)

// Temporisations
#define DUREE_IMPULSION     500   // Durée de l'impulsion SET/RESET (en ms)
#define STAB_PIR_SECONDES   10    // Durée totale allouée à la stabilisation du PIR (en s)
#define PAUSE_SECONDES      300   // Temps de repos entre deux détections (300 s = 5 min)

// Options fonctionnelles et réseau
#define PRENDRE_PHOTO       true  // Active ou désactive la capture caméra
#define ACTIVER_WIFI        true  // Active ou désactive les communications réseau
#define TENTATIVES_WIFI     2     // Nombre d'essais de connexion Wi-Fi par cycle
#define TIMEOUT_WIFI_MS     8000  // Timeout maximal par tentative Wi-Fi / MQTT (en ms)
#define INTERVALLE_MQTT_MS  1000  // Délai entre deux tentatives de connexion au broker
#define FENETRE_CONFIG_MS   3000  // Temps d'écoute post-envoi pour recevoir une config MQTT (en ms)

// Débogage : 0 = fonctionnement normal | 1 ou 2 = force l'état au boot
#define FORCER_ETAT         0
```

### Identifiants par défaut (Fallback)
Si aucune configuration personnalisée n'est trouvée dans la mémoire NVS (`nichoir_cfg` / `config_v2`), le programme utilise les valeurs par défaut définies par les constantes :
* `WIFI_SSID_DEFAUT` / `WIFI_PASS_DEFAUT`
* `MQTT_BROKER_DEFAUT` / `MQTT_PORT_DEFAUT`

---

## 📡 Communication MQTT & Format des données

À chaque cycle, le client génère un identifiant unique basé sur son adresse MAC eFuse : `TimerCAM_Nichoir_<MAC_HEX>`.

### 1. Topic de journalisation (`MQTT_TOPIC_LOG` = `"Nichoirtest/CestMoiNelly"`)
Publie une chaîne de caractères contenant un numéro de séquence persistant (`#seq`), l'état courant, la latence Wi-Fi et l'état de la batterie :
* **Exemple État 1 :**
  `#42 [ETAT 1] SET envoye -> PIR ON -> stab 10s | Bat: 4120mV (94%) | wifi=1240ms`
* **Exemple État 2 :**
  `#43 [ETAT 2] Mouvement -> photo OK -> RESET envoye -> pause RTC 300s | Bat: 4110mV (93%) | wifi=1180ms`

### 2. Topic d'envoi d'image (`MQTT_TOPIC_PHOTO` = `"nichoir/1/photo"`)
Pour éviter d'allouer un second tampon RAM pour encodage Base64, l'image binaire JPEG est transmise en streaming par morceaux (`TAILLE_BLOC = 1024` octets), précédée d'un **en-tête ASCII de 3 lignes** :

```text
NICH1\n
93 %\n
<données binaires brutes du fichier JPEG...>
```
* **Ligne 1** : Identifiant du nichoir (`NICH1`).
* **Ligne 2** : Pourcentage de charge de la batterie au moment de la capture (`<pct> %`).
* **Suite du payload** : Octets bruts (`uint8_t*`) de l'image JPEG capturée en résolution `FRAMESIZE_QVGA` (320×240).

### 3. Topic de configuration à distance (`MQTT_TOPIC_CONFIG` = `"nichoir/1/config/set"`)
Après l'envoi de ses données, la carte maintient la connexion MQTT ouverte pendant `FENETRE_CONFIG_MS` (3 secondes) afin d'écouter d'éventuelles mises à jour de configuration (voir section suivante).

---

## 🌐 Configuration dynamique (Portail Captif & OTA MQTT)

Le code intègre deux mécanismes complets de gestion et de validation des paramètres réseau (stockés en JSON dans le namespace NVS `nichoir_cfg` sous la clé `config_v2`).

### A. Mise à jour à distance via MQTT
Un serveur tiers (ex. Node-RED, Home Assistant ou script Python sur Raspberry Pi) peut reconfigurer le nichoir en publiant un message JSON sur `nichoir/1/config/set` :

```json
{
  "id": "0123456789abcdef0123456789abcdef",
  "ssid": "NouveauWiFi",
  "password": "NouveauMotDePasse",
  "broker": "192.168.2.44",
  "port": 1883
}
```
* **`id`** : Identifiant hexadécimal obligatoire de **32 caractères**.
* **Validation** : Le firmware vérifie la validité du SSID (1–32 car.), du mot de passe (vide, 8–63 car. ASCII, ou 64 car. hexadécimaux PSK), de l'IPv4/nom d'hôte et du port (1–65535).
* **Double acquittement** :
  1. Dès réception et écriture en flash, le nichoir publie `"recu"` sur `nichoir/1/config/ack/<id>`.
  2. Juste avant de couper le Wi-Fi, il publie `"applique"` sur le même topic.

### B. Portail Captif Wi-Fi (`ouvrirPortailEtAttendre()`)
Le code embarque un serveur HTTP (`WebServer` sur le port 80) et un serveur DNS (`DNSServer` sur le port 53) créant un point d'accès nommé **`Nichoir-Config`** (mot de passe : `Configurer123`, IP : `192.168.4.1`).
* Toutes les requêtes HTTP inconnues sont redirigées (`HTTP 302`) vers la page d'accueil `/`.
* L'interface HTML permet de saisir le SSID, le mot de passe, l'IP/hôte du broker et le port via un formulaire `POST` vers `/enregistrer`.
*(Note : La fonction `ouvrirPortailEtAttendre()` est prête à l'emploi dans le code source pour être appelée sur appui bouton ou après un certain nombre d'échecs de connexion Wi-Fi).*

---

## 🛡️ Mécanismes de résilience et d'économie d'énergie

1. **Compensation dynamique du temps de veille (`tempsCompenseSec`)** :
   La connexion Wi-Fi et l'envoi d'une photo peuvent prendre entre 1 et 8 secondes. Pour garantir une cadence régulière (ex. exactement 300 s de pause ou 10 s de stabilisation PIR), le code soustrait la durée d'exécution réseau (`dureeMqttMs`) au temps de sommeil cible, tout en imposant un plancher de sécurité (`minSec`, ex. 1 s pour la stabilisation ou 5 s pour le deep sleep).
2. **Mise en mémoire tampon des logs non envoyés (`mqttlog` / `pend`)** :
   Si le réseau Wi-Fi ou le broker MQTT est injoignable lors d'un réveil, le message de log est sauvegardé en flash (jusqu'à 400 caractères maximum). Dès la connexion rétablie au cycle suivant, les logs en attente sont automatiquement republiés avec le préfixe `[RENVOI]`.
3. **Gestion propre de la mémoire et des périphériques** :
   * Utilisation de `espClient.setNoDelay(true)` (désactivation de l'algorithme de Nagle) pour accélérer l'envoi des paquets TCP.
   * Libération systématique du frame buffer caméra (`TimerCAM.Camera.free()`) après envoi.
   * Arrêt propre de la pile TCP/IP et du modem radio (`WiFi.disconnect(true)` + `WiFi.mode(WIFI_OFF)`) avant chaque entrée en sommeil.

---

## 📚 Détail des fonctions du code

| Fonction | Rôle principal |
| :--- | :--- |
| `motDePasseValide()` / `brokerValide()` / `parametresValides()` | Valident strictement les paramètres réseau (longueur SSID, format WPA2/PSK, validité IPv4 ou nom de domaine RFC, plage de ports). |
| `enregistrerConfiguration()` / `chargerConfiguration()` | Sérialisent et désérialisent la configuration JSON dans la partition NVS `nichoir_cfg`. |
| `afficherPortail()` / `enregistrerDepuisPortail()` / `ouvrirPortailEtAttendre()` | Gèrent le point d'accès Wi-Fi, la redirection DNS captive et le formulaire web de configuration. |
| `recevoirConfigurationMqtt()` | Callback MQTT traitant les trames JSON entrantes sur `nichoir/1/config/set` et gérant les acquittements. |
| `connecterWifiEtMqtt()` / `couperReseauProprement()` | Gèrent les tentatives de connexion Wi-Fi en mode `WIFI_STA`, la connexion au broker MQTT et l'extinction propre des interfaces réseau. |
| `envoyerJpegMqtt()` | Envoie l'en-tête `NICH1` et le flux binaire JPEG par blocs de 1024 octets sur le topic photo. |
| `envoyerMqtt()` | Orchestre la connexion réseau, le renvoi des logs en attente (`pend`), la publication du log courant, l'envoi de la photo et la fenêtre d'écoute de 3 secondes. |
| `envoyerImpulsion()` | Génère une impulsion logique `HIGH` de 500 ms sur `PIN_SET` ou `PIN_RESET` pour commander la bascule CD4013. |
| `prendrePhoto()` / `libererPhoto()` | Configurent le capteur OV3660 en `PIXFORMAT_JPEG` (`FRAMESIZE_QVGA`), capturent l'image et libèrent la mémoire PSRAM. |
| `tempsCompenseSec()` | Calcule la durée de veille restante après déduction du temps passé en communication réseau. |
| `infoBatterie()` | Lit la tension (en mV) et le pourcentage de batterie via le circuit de gestion d'alimentation de la TimerCAM. |

---

## 💻 Code source complet

```cpp
#include <M5TimerCAM.h>
#include <Preferences.h>
#include <WiFi.h>
#include <DNSServer.h>
#include <WebServer.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <ctype.h>
#include "esp_sleep.h"

// ================= CONFIGURATION =================
#define PIN_SET             4     // -> SET1 (broche 6 CD4013)
#define PIN_RESET           13    // -> RESET1 (broche 4 CD4013)

#define DUREE_IMPULSION     500   // ms
#define STAB_PIR_SECONDES   10    // light sleep uniquement pendant la stabilisation (10s max)
#define PAUSE_SECONDES      300    // 300s = 5 minutes entre deux cycles

#define PRENDRE_PHOTO       true
#define ACTIVER_WIFI        true
#define TENTATIVES_WIFI     2
#define TIMEOUT_WIFI_MS     8000
#define INTERVALLE_MQTT_MS  1000
#define FENETRE_CONFIG_MS   3000
// 0 = normal | 1 ou 2 = force l'état au prochain démarrage (remettre 0 ensuite !)
#define FORCER_ETAT         0

const char* AP_SSID         = "Nichoir-Config";
const char* AP_PASSWORD     = "Configurer123";

const char* WIFI_SSID_DEFAUT   = "electroProjectWifi";
const char* WIFI_PASS_DEFAUT   = "B1MesureEnv";
const char* MQTT_BROKER_DEFAUT = "192.168.2.44"; // Remplacer par l'IP du Raspberry Pi si besoin
const uint16_t MQTT_PORT_DEFAUT = 1883;

const char* MQTT_TOPIC_LOG     = "Nichoirtest/CestMoiNelly";
const char* MQTT_TOPIC_PHOTO   = "nichoir/1/photo";
const char* MQTT_TOPIC_CONFIG  = "nichoir/1/config/set";
// =================================================

Preferences prefs;
WiFiClient espClient;
PubSubClient mqtt(espClient);
WebServer serveur(80);
DNSServer dns;

String wifiSSID = WIFI_SSID_DEFAUT;
String wifiPassword = WIFI_PASS_DEFAUT;
IPAddress mqttBrokerIP;
String mqttBrokerHost = MQTT_BROKER_DEFAUT;
bool mqttBrokerEstIP = false;
uint16_t mqttPort = MQTT_PORT_DEFAUT;

volatile bool portailActif = false;
volatile bool changementDemande = false;
unsigned long dateEnregistrementWeb = 0;
String topicConfirmationConfig = "";


// ---------- Utilitaires configuration & validation ----------

bool motDePasseValide(const String& mdp) {
  if (mdp.isEmpty()) return true;
  if (mdp.length() >= 8 && mdp.length() <= 63) return true;
  if (mdp.length() != 64) return false;

  for (size_t i = 0; i < mdp.length(); i++) {
    if (!isxdigit(static_cast<unsigned char>(mdp[i]))) return false;
  }
  return true;
}

bool brokerValide(const String& adresse, IPAddress& ipSortie, bool& estIP) {
  String s = adresse;
  s.trim();
  if (s.isEmpty() || s.length() > 128) return false;

  IPAddress ip;
  if (ip.fromString(s)) {
    if (ip == IPAddress(0, 0, 0, 0) || ip == IPAddress(255, 255, 255, 255)) {
      return false;
    }
    ipSortie = ip;
    estIP = true;
    return true;
  }

  for (size_t i = 0; i < s.length(); i++) {
    char c = s[i];
    bool ok = isalnum(static_cast<unsigned char>(c)) || c == '.' || c == '-';
    if (!ok) return false;
  }
  mqttBrokerHost = s;
  estIP = false;
  return true;
}

bool parametresValides(const String& ssid, const String& mdp,
                       const String& adresse, long port,
                       IPAddress& ipSortie, bool& estIP) {
  return !ssid.isEmpty() && ssid.length() <= 32 &&
         motDePasseValide(mdp) &&
         port >= 1 && port <= 65535 &&
         brokerValide(adresse, ipSortie, estIP);
}

void appliquerConfigurationEnMemoire(const String& ssid, const String& mdp,
                                     const String& adresse, uint16_t port,
                                     const IPAddress& ip, bool estIP) {
  wifiSSID = ssid;
  wifiPassword = mdp;
  mqttPort = port;
  mqttBrokerIP = ip;
  mqttBrokerEstIP = estIP;
  String propre = adresse;
  propre.trim();
  mqttBrokerHost = propre;
}

bool enregistrerConfiguration(const String& ssid, const String& mdp,
                              const String& adresse, uint16_t port,
                              const IPAddress& ip, bool estIP) {
  JsonDocument doc;
  doc["ssid"] = ssid;
  doc["password"] = mdp;
  doc["broker"] = estIP ? ip.toString() : adresse;
  doc["port"] = port;

  String texte;
  if (!serializeJson(doc, texte)) return false;

  Preferences cfgPrefs;
  if (!cfgPrefs.begin("nichoir_cfg", false)) return false;
  size_t ecrits = cfgPrefs.putString("config_v2", texte);
  cfgPrefs.end();

  if (ecrits != texte.length()) return false;

  appliquerConfigurationEnMemoire(ssid, mdp, adresse, port, ip, estIP);
  return true;
}

bool chargerConfiguration() {
  Preferences cfgPrefs;
  if (!cfgPrefs.begin("nichoir_cfg", true)) return false;

  String adresse;
  long port = MQTT_PORT_DEFAUT;
  String ssid = WIFI_SSID_DEFAUT;
  String mdp = WIFI_PASS_DEFAUT;

  bool aConfig = false;
  if (cfgPrefs.isKey("config_v2")) {
    JsonDocument doc;
    if (!deserializeJson(doc, cfgPrefs.getString("config_v2", ""))) {
      ssid = doc["ssid"] | WIFI_SSID_DEFAUT;
      mdp = doc["password"] | WIFI_PASS_DEFAUT;
      adresse = doc["broker"] | MQTT_BROKER_DEFAUT;
      port = doc["port"] | MQTT_PORT_DEFAUT;
      aConfig = true;
    }
  }
  cfgPrefs.end();

  if (!aConfig) return false;

  IPAddress ip;
  bool estIP = false;
  if (!parametresValides(ssid, mdp, adresse, port, ip, estIP)) return false;

  appliquerConfigurationEnMemoire(ssid, mdp, adresse, static_cast<uint16_t>(port), ip, estIP);
  return true;
}


// ---------- Portail captif de configuration ----------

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
<label>Adresse IPv4 ou hôte du broker MQTT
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
  bool estIP = false;
  long port = portNumerique ? textePort.toInt() : 0;

  if (!parametresValides(ssid, mdp, adresse, port, ip, estIP)) {
    serveur.send(400, "text/plain; charset=utf-8",
                 "Vérifiez le SSID, le mot de passe, l'adresse du broker et le port.");
    return;
  }
  if (!enregistrerConfiguration(ssid, mdp, adresse, static_cast<uint16_t>(port), ip, estIP)) {
    serveur.send(500, "text/plain; charset=utf-8", "Échec de sauvegarde.");
    return;
  }

  serveur.send(200, "text/plain; charset=utf-8",
               "Configuration enregistrée. Le TimerCAM va rejoindre votre Wi-Fi.");
  dateEnregistrementWeb = millis();
  changementDemande = true;
}

void fermerPortailSiActif() {
  if (!portailActif) return;
  dns.stop();
  serveur.stop();
  WiFi.softAPdisconnect(true);
  portailActif = false;
}

void ouvrirPortailEtAttendre() {
  mqtt.disconnect();
  espClient.stop();
  WiFi.setAutoReconnect(false);
  WiFi.disconnect(true);
  WiFi.mode(WIFI_AP);

  if (!WiFi.softAP(AP_SSID, AP_PASSWORD)) {
    Serial.println("Échec du point d'accès. Nouvelle tentative dans 2 s.");
    delay(2000);
    return;
  }

  serveur.on("/", HTTP_GET, afficherPortail);
  serveur.on("/enregistrer", HTTP_POST, enregistrerDepuisPortail);
  serveur.onNotFound([]() {
    serveur.sendHeader("Location", "[http://192.168.4.1/](http://192.168.4.1/)");
    serveur.send(302, "text/plain", "");
  });

  dns.start(53, "*", WiFi.softAPIP());
  serveur.begin();
  portailActif = true;
  changementDemande = false;

  Serial.print("Connectez-vous à ");
  Serial.print(AP_SSID);
  Serial.print(" puis ouvrez http://");
  Serial.println(WiFi.softAPIP());

  while (portailActif) {
    dns.processNextRequest();
    serveur.handleClient();
    if (changementDemande && millis() - dateEnregistrementWeb >= 1500) {
      fermerPortailSiActif();
      changementDemande = false;
      break;
    }
    delay(2);
  }
}


// ---------- Réception config MQTT & connexion ----------

void recevoirConfigurationMqtt(char* topic, byte* contenu, unsigned int taille) {
  if (strcmp(topic, MQTT_TOPIC_CONFIG) != 0 || changementDemande || taille > 768) {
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
  bool estIP = false;
  if (!parametresValides(ssid, mdp, adresse, port, ip, estIP)) return;
  if (!enregistrerConfiguration(ssid, mdp, adresse, static_cast<uint16_t>(port), ip, estIP)) {
    return;
  }

  topicConfirmationConfig = "nichoir/1/config/ack/" + id;
  mqtt.publish(topicConfirmationConfig.c_str(), "recu", false);
  mqtt.loop();
  changementDemande = true;
}

bool connecterWifiEtMqtt(const String& clientId) {
  fermerPortailSiActif();

  if (mqttBrokerEstIP) {
    mqtt.setServer(mqttBrokerIP, mqttPort);
    Serial.printf("[MQTT] Cible IP: %s:%u\n", mqttBrokerIP.toString().c_str(), mqttPort);
  } else {
    mqtt.setServer(mqttBrokerHost.c_str(), mqttPort);
    Serial.printf("[MQTT] Cible hôte: %s:%u\n", mqttBrokerHost.c_str(), mqttPort);
  }
  mqtt.setBufferSize(1024);
  mqtt.setSocketTimeout(5);
  mqtt.setCallback(recevoirConfigurationMqtt);

  bool wifiOk = false;
  for (uint8_t t = 0; t < TENTATIVES_WIFI && !wifiOk; t++) {
    WiFi.disconnect(true);
    delay(200);
    WiFi.mode(WIFI_STA);
    WiFi.setAutoReconnect(true);
    WiFi.begin(wifiSSID.c_str(), wifiPassword.c_str());

    unsigned long d = millis();
    while (WiFi.status() != WL_CONNECTED && millis() - d < TIMEOUT_WIFI_MS) {
      delay(200);
    }
    wifiOk = (WiFi.status() == WL_CONNECTED);
  }

  if (!wifiOk) {
    Serial.println("[WiFi] Echec de connexion");
    return false;
  }
  Serial.printf("[WiFi] Connecte (%s)\n", WiFi.localIP().toString().c_str());

  unsigned long debutMqtt = millis();
  unsigned long derniereTentative = 0;
  bool premiereTentative = true;

  while (!mqtt.connected() && (millis() - debutMqtt < TIMEOUT_WIFI_MS)) {
    unsigned long maintenant = millis();
    if (premiereTentative || maintenant - derniereTentative >= INTERVALLE_MQTT_MS) {
      premiereTentative = false;
      derniereTentative = maintenant;
      if (mqtt.connect(clientId.c_str())) {
        espClient.setNoDelay(true);
        mqtt.subscribe(MQTT_TOPIC_CONFIG);
        mqtt.loop();
        Serial.println("[MQTT] Connecte");
        return true;
      }
      Serial.printf("[MQTT] Essai echoue (etat=%d)\n", mqtt.state());
    }
    delay(50);
  }

  return mqtt.connected();
}

void couperReseauProprement() {
  fermerPortailSiActif();
  if (mqtt.connected()) {
    mqtt.loop();
    delay(200);
    mqtt.disconnect();
  }
  espClient.stop();
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);
}


// ---------- Envoi JPEG par blocs & logs MQTT ----------

bool envoyerJpegMqtt(const uint8_t* jpeg, size_t taille, int batteriePct) {
  if (!jpeg || !taille || !mqtt.connected()) {
    Serial.printf("[PHOTO] Annulee (jpeg=%p, taille=%u, mqtt=%d)\n",
                  jpeg, (unsigned)taille, mqtt.connected());
    return false;
  }

  char entete[32];
  int longueur = snprintf(entete, sizeof(entete), "NICH1\n%d %%\n", batteriePct);
  if (longueur <= 0 || static_cast<size_t>(longueur) >= sizeof(entete)) {
    return false;
  }

  size_t n = static_cast<size_t>(longueur);
  if (!mqtt.beginPublish(MQTT_TOPIC_PHOTO, taille + n, false) ||
      mqtt.write(reinterpret_cast<const uint8_t*>(entete), n) != n) {
    Serial.println("[PHOTO] Echec beginPublish / entete");
    espClient.stop();
    return false;
  }

  constexpr size_t TAILLE_BLOC = 1024;
  size_t envoyes = 0;
  while (envoyes < taille) {
    size_t aEnvoyer = (taille - envoyes > TAILLE_BLOC) ? TAILLE_BLOC : (taille - envoyes);
    if (mqtt.write(jpeg + envoyes, aEnvoyer) != aEnvoyer) {
      Serial.printf("[PHOTO] Echec ecriture bloc a %u/%u\n", (unsigned)envoyes, (unsigned)taille);
      espClient.stop();
      return false;
    }
    envoyes += aEnvoyer;
    mqtt.loop();
  }

  if (!mqtt.endPublish()) {
    Serial.println("[PHOTO] Echec endPublish");
    espClient.stop();
    return false;
  }
  mqtt.loop();
  Serial.printf("[PHOTO] Publiee sur %s (%u octets)\n", MQTT_TOPIC_PHOTO, (unsigned)taille);
  return true;
}

void envoyerImpulsion(int pin) {
  pinMode(pin, OUTPUT);
  digitalWrite(pin, HIGH);
  delay(DUREE_IMPULSION);
  digitalWrite(pin, LOW);
}

unsigned long envoyerMqtt(const String& message,
                          const uint8_t* jpeg = nullptr,
                          size_t tailleJpeg = 0,
                          int batteriePct = -1) {
  unsigned long debutGlobal = millis();
  if (!ACTIVER_WIFI) return 0;

  Preferences lp;
  lp.begin("mqttlog", false);
  uint32_t seq = lp.getUInt("seq", 0) + 1;
  lp.putUInt("seq", seq);
  String pending = lp.getString("pend", "");

  unsigned long debutWifi = millis();
  String clientId = "TimerCAM_Nichoir_" + String((uint32_t)ESP.getEfuseMac(), HEX);
  bool connecte = connecterWifiEtMqtt(clientId);
  unsigned long dureeWifi = millis() - debutWifi;

  String complet = "#" + String(seq) + " " + message +
                   " | wifi=" + String(dureeWifi) + "ms";
  bool envoye = false;
  bool photoEnvoyee = false;

  if (connecte && mqtt.connected()) {
    if (pending.length() > 0) {
      String ancien = "[RENVOI] " + pending;
      mqtt.publish(MQTT_TOPIC_LOG, ancien.c_str());
      mqtt.loop();
    }

    envoye = mqtt.publish(MQTT_TOPIC_LOG, complet.c_str());
    mqtt.loop();

    if (jpeg != nullptr && tailleJpeg > 0) {
      photoEnvoyee = envoyerJpegMqtt(jpeg, tailleJpeg, batteriePct);
    }

    unsigned long fenetre = millis();
    while (millis() - fenetre < FENETRE_CONFIG_MS) {
      mqtt.loop();
      if (!topicConfirmationConfig.isEmpty()) {
        mqtt.publish(topicConfirmationConfig.c_str(), "applique", false);
        mqtt.loop();
        topicConfirmationConfig = "";
      }
      delay(20);
    }
  }

  if (envoye || photoEnvoyee) {
    lp.putString("pend", "");
  } else {
    String garde = pending + (pending.length() ? " ;; " : "") + complet + " (non envoye)";
    if (garde.length() > 400) garde = garde.substring(garde.length() - 400);
    lp.putString("pend", garde);
  }
  lp.end();

  couperReseauProprement();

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

bool prendrePhoto(const uint8_t** bufOut = nullptr, size_t* lenOut = nullptr) {
  if (bufOut) *bufOut = nullptr;
  if (lenOut) *lenOut = 0;
  if (!PRENDRE_PHOTO) return false;

  if (!TimerCAM.Camera.begin()) {
    Serial.println("[CAM] Echec Camera.begin()");
    return false;
  }
  auto* capteur = TimerCAM.Camera.sensor;
  if (capteur) {
    capteur->set_pixformat(capteur, PIXFORMAT_JPEG);
    capteur->set_framesize(capteur, FRAMESIZE_QVGA);
  }
  delay(300);

  bool ok = TimerCAM.Camera.get();
  if (ok && TimerCAM.Camera.fb && TimerCAM.Camera.fb->len > 0) {
    if (bufOut) *bufOut = TimerCAM.Camera.fb->buf;
    if (lenOut) *lenOut = TimerCAM.Camera.fb->len;
    Serial.printf("[CAM] Capture OK (%u octets)\n", (unsigned)TimerCAM.Camera.fb->len);
    return true;
  }

  Serial.println("[CAM] Echec Camera.get()");
  if (TimerCAM.Camera.fb) {
    TimerCAM.Camera.free();
  }
  return false;
}

void libererPhoto() {
  if (TimerCAM.Camera.fb) {
    TimerCAM.Camera.free();
  }
}

void setup() {
  TimerCAM.begin(true);
  Serial.begin(115200);
  delay(100);

  pinMode(PIN_SET, OUTPUT);
  pinMode(PIN_RESET, OUTPUT);
  digitalWrite(PIN_SET, LOW);
  digitalWrite(PIN_RESET, LOW);

  if (!chargerConfiguration()) {
    IPAddress ipDefaut;
    bool estIPDefaut = false;
    brokerValide(MQTT_BROKER_DEFAUT, ipDefaut, estIPDefaut);
    appliquerConfigurationEnMemoire(WIFI_SSID_DEFAUT, WIFI_PASS_DEFAUT,
                                    MQTT_BROKER_DEFAUT, MQTT_PORT_DEFAUT,
                                    ipDefaut, estIPDefaut);
  }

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
    int pctBat = TimerCAM.Power.getBatteryLevel();
    const uint8_t* jpegBuf = nullptr;
    size_t jpegLen = 0;
    bool photo = prendrePhoto(&jpegBuf, &jpegLen);
    envoyerImpulsion(PIN_RESET);

    prefs.putInt("etat", 1);
    prefs.end();

    unsigned long dureeMqttMs = envoyerMqtt(
        String("[ETAT 2] Mouvement -> photo ") + (photo ? "OK" : "KO/off") +
        " -> RESET envoye -> pause RTC " + String(PAUSE_SECONDES) + "s" + infoBatterie(),
        photo ? jpegBuf : nullptr,
        photo ? jpegLen : 0,
        pctBat);
    libererPhoto();
    TimerCAM.Power.setLed(0);

    uint32_t pauseRestante = tempsCompenseSec(PAUSE_SECONDES, dureeMqttMs, 5);
    TimerCAM.Rtc.clearIRQ();
    TimerCAM.Power.timerSleep(pauseRestante);
  }
}

void loop() {
}
```
