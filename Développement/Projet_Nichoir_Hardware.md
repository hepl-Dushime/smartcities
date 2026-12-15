# 🔌 Documentation Matérielle (Hardware) — Nichoir Connecté M5Stack TimerCAM

Ce document détaille l'architecture électronique, le câblage, la nomenclature des composants (BOM) et le rôle de chaque étage du circuit du nichoir connecté, basé sur le schéma `Projet_Nichoir.drawio.png`.

---

## 📋 Table des matières

1. [Vue d'ensemble du circuit](#-vue-densemble-du-circuit)
2. [Nomenclature des composants (BOM)](#-nomenclature-des-composants-bom)
3. [Détail des étages électroniques](#-détail-des-étages-électroniques)
4. [Tableaux de câblage complets](#-tableaux-de-câblage-complets)
5. [Chronologie électrique d'un cycle complet](#-chronologie-électrique-dun-cycle-complet)
6. [Points de vigilance et conseils de montage](#-points-de-vigilance-et-conseils-de-montage)

---

## 🧩 Vue d'ensemble du circuit

Le circuit repose sur une **M5Stack TimerCAM** associée à une logique de commande externe permettant de minimiser la consommation au repos et de gérer proprement les signaux de réveil et d'affichage :

* **Bascule D bistable (`CD4013`)** : sert de mémoire d'état matérielle (`Q1`) pilotée par `GPIO 4` (`SET1`) et `GPIO 13` (`RESET1`).
* **Capteur infrarouge passif (`PIR SR602`)** : détecte les mouvements et envoie un signal de sortie (`OUT`).
* **MOSFET canal N (`2N7000`)** : interface le signal `OUT` du PIR vers l'entrée `AWAKE` de la TimerCAM avec inversion logique et résistance de rappel à la masse (`1 MΩ`).
* **MOSFET de puissance logique (`IRLZ44N` — étage PIR)** : commute la masse (`GND`) du capteur PIR selon la sortie `Q1` du `CD4013`.
* **MOSFET de puissance logique (`IRLZ44N` — étage LED)** : allume une LED externe (via une résistance de `50 Ω` sur le rail `+5V`) lors de l'impulsion `RESET` (capture/mouvement).

---

## 📦 Nomenclature des composants (BOM)

| Référence / Composant | Quantité | Rôle principal dans le montage |
| :--- | :---: | :--- |
| **M5Stack TimerCAM** | 1 | Contrôleur principal (ESP32), caméra, RTC, gestion alimentation (`+`, `-`, `AWAKE`, `GPIO 4`, `GPIO 13`). |
| **CD4013** | 1 | Double bascule D CMOS ; seule la bascule 1 (`Set1`, `Reset1`, `Clock1`, `D1`, `Q1`) est utilisée. |
| **PIR SR602** | 1 | Capteur de mouvement infrarouge (`+`, `-`, `OUT`). |
| **2N7000** | 1 | Transistor MOSFET canal N petit signal (adaptation/inversion logique vers `AWAKE`). |
| **IRLZ44N** | 2 | Transistors MOSFET canal N à logique de commande compatible niveau logique (commutation masse PIR et LED). |
| **Résistance `1 MΩ`** | 2 | Résistances de tirage / polarisation vers la masse (`Masse` / `GND`). |
| **Résistance `50 Ω`** | 1 | Résistance de limitation de courant en série avec la LED sur `+5V`. |
| **LED** | 1 | Indicateur visuel déclenché lors de l'impulsion `RESET` (mouvement capté). |

---

## 🔍 Détail des étages électroniques

### 1. M5Stack TimerCAM & Bascule bistable `CD4013`
La bascule 1 du `CD4013` est configurée de manière à être commandée directement par les impulsions `SET` et `RESET` envoyées par la TimerCAM :

* **`GPIO 4 -> Set`** : commande l'entrée `Set1` (broche 6 du CD4013) pour faire passer la sortie `Q1` à l'état haut.
* **`GPIO 13 -> Reset`** : commande l'entrée `Reset1` (broche 4 du CD4013) pour faire passer la sortie `Q1` à l'état bas.
* **`Clock1 -> GND`** et **`D1 -> GND`** : entrées d'horloge et de donnée de la bascule 1 reliées à la masse (`GND`).
* **`Clock,Reset2,Set2,D2`** et **`VSS`** : reliés à la masse (`GND`) / référence commune selon le schéma.
* **`Br14 : VDD (+)`** : alimentation positive (`VDD`) du circuit intégré `CD4013`.
* **`Q1 (Sortie)`** : sortie logique de la bascule 1 utilisée pour piloter l'activation du PIR.

### 2. Capteur `PIR SR602` et étage de commutation `IRLZ44N` (masse PIR)
Pour activer le capteur PIR lorsque `SET1` et la sortie `Q1` sont actifs, la mise à la masse du PIR est contrôlée par un `IRLZ44N` :

* **Capteur `PIR SR602`** : dispose des broches `+`, `-` et `OUT`.
* **`IRLZ44N` (étage PIR)** :
  * **`Gate`** : reliée à la commande liée à `SET1` / sortie `Q1` (permet de relier le PIR à la masse quand on veut l'activer avec `SET1` et `Q1`).
  * **`Drain GND du PIR`** : relié à la masse du capteur PIR (`-`).
  * **`Source -> GND général`** : reliée à la masse générale (`GND`).

### 3. Interface de réveil `2N7000` vers `AWAKE`
Le transistor `2N7000` assure l'interface entre le signal du capteur et l'entrée `AWAKE` de la TimerCAM :

* **Rôle indiqué sur le schéma** : *"Permet d'inverser le signal logique et évite de réveiller inutilement la timercam"*.
* **`Gate`** : reçoit le signal de commande / capteur (associé à une résistance de **`1 MΩ`** vers la **`Masse`**).
* **`Source`** : reliée à la référence / masse (`-`).
* **`Drain -> Awake`** : reliée à l'entrée `AWAKE` de la TimerCAM.

### 4. Étage d'indication lumineuse `IRLZ44N` + LED + `50 Ω`
Un second `IRLZ44N` commande une LED externe lors d'une impulsion `RESET` :

* **Rôle indiqué sur le schéma** : *"Permet d'allumer la LED quand on envoie une impulsion de RESET donc quand un mouvement a été capté"*.
* **`IRLZ44N` (étage LED)** :
  * **`GATE -> RESET`** : reliée au signal `RESET` (avec une résistance de **`1 MΩ`** vers la **`Masse`**).
  * **`Drain --> GND LED`** : reliée au retour de la LED (`Drain IRLZ44N LED`).
  * **`Source --> GND General`** : reliée à la masse générale (`GND`).
* **Branche LED** : alimentée depuis **`+5V`** à travers une résistance de **`50 Ohm`**, puis vers la LED et le `Drain IRLZ44N LED`.

---

## 🔗 Tableaux de câblage complets

### Connexions M5Stack TimerCAM
| Signal / Broche TimerCAM | Connexion sur le schéma |
| :--- | :--- |
| **`+`** | Alimentation positive (`+`) |
| **`-`** | Masse (`GND`) |
| **`AWAKE`** | `Drain -> Awake` du MOSFET `2N7000` |
| **`GPIO 4`** | `GPIO 4 -> Set` (`Set1` du `CD4013`) |
| **`GPIO 13`** | `GPIO 13 -> Reset` (`Reset1` du `CD4013`) |

### Connexions CD4013
| Broche / Entrée / Sortie | Connexion sur le schéma |
| :--- | :--- |
| **`Br14 : VDD (+)`** | Alimentation positive (`+`) |
| **`Q1 (Sortie)`** | Sortie logique de la bascule 1 (commande / activation PIR) |
| **`GPIO 4 -> Set`** | `GPIO 4` de la TimerCAM |
| **`GPIO 13 -> Reset`** | `GPIO 13` de la TimerCAM |
| **`Clock1 -> GND`** | Masse (`GND`) |
| **`D1 -> GND`** | Masse (`GND`) |
| **`Clock,Reset2,Set2,D2`** | Masse (`GND`) |
| **`VSS`** | Masse (`GND`) |

### Connexions MOSFETs & Résistances
| Composant | Broche / Extrémité | Connexion sur le schéma |
| :--- | :--- | :--- |
| **2N7000** | `Gate` | Signal d'entrée + résistance `1 MΩ` (`Gate` -> `1M Ohm` -> `Masse`) |
| **2N7000** | `Source` | Masse (`-`) |
| **2N7000** | `Drain -> Awake` | Broche `AWAKE` de la TimerCAM |
| **IRLZ44N (PIR)** | `Gate` | Commande liée à `SET1` et sortie `Q1` |
| **IRLZ44N (PIR)** | `Drain GND du PIR` | Masse du capteur `PIR SR602` (`-`) |
| **IRLZ44N (PIR)** | `Source -> GND général` | Masse générale (`GND`) |
| **IRLZ44N (LED)** | `GATE -> RESET` | Signal `RESET` + résistance `1 MΩ` (`Gate` -> `1M Ohm` -> `Masse`) |
| **IRLZ44N (LED)** | `Drain --> GND LED` | Côté cathode/retour de la LED (`Drain IRLZ44N LED`) |
| **IRLZ44N (LED)** | `Source --> GND General` | Masse générale (`GND`) |
| **Résistance `50 Ω`** | Extrémité 1 | Rail `+5V` |
| **Résistance `50 Ω`** | Extrémité 2 | Anode/entrée de la LED |

---

## ⏱️ Chronologie électrique d'un cycle complet

1. **Activation du PIR (`SET`)** : la TimerCAM envoie une impulsion sur `GPIO 4` (`Set`). La sortie `Q1` du `CD4013` passe à l'état actif et l'`IRLZ44N` associé relie la masse du `PIR SR602` à la masse générale, permettant au capteur de fonctionner.
2. **Détection de mouvement (`AWAKE`)** : lorsqu'un mouvement est détecté, le signal passe par l'étage `2N7000` (avec inversion logique et rappel `1 MΩ` à la masse) vers `AWAKE` afin de réveiller la TimerCAM.
3. **Coupure et signalisation (`RESET`)** : lors de l'envoi de l'impulsion `RESET` (`GPIO 13`), la bascule est remise à zéro et l'`IRLZ44N` dédié à la LED conduit, allumant la LED via la résistance de `50 Ω` sur le `+5V` pour indiquer qu'un mouvement a été capté.

---

## ⚠️ Points de vigilance et conseils de montage

* **Masse commune (`GND`)** : assurez-vous que toutes les masses (`GND` TimerCAM, `VSS` / broches à la masse du `CD4013`, `Masse` des résistances `1 MΩ`, `Source` des MOSFETs et référence de l'alimentation `+5V`) sont bien reliées ensemble.
* **Résistances `1 MΩ` sur les grilles (`Gate`)** : elles évitent que les grilles des MOSFETs restent flottantes lorsque la commande est inactive, limitant ainsi les déclenchements parasites.
* **Courant de la LED (`50 Ω` sur `+5V`)** : vérifiez la chute de tension directe ($V_f$) de votre LED afin de confirmer que le courant dans la résistance de `50 Ω` reste dans la plage nominale de la LED et de la sortie du MOSFET.
* **Niveaux de tension (`+5V` vs logique ESP32)** : vérifiez la compatibilité des tensions d'alimentation (`VDD` du `CD4013`, `+5V` de la branche LED, alimentation du `PIR SR602` et entrées de la TimerCAM) avant la mise sous tension finale.

<img width="752" height="1052" alt="Projet_Nichoir drawio" src="https://github.com/user-attachments/assets/06a325e3-1758-42eb-b60a-8d57a03af983" />
