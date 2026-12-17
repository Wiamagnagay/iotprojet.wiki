# Mini-projet SEB – Surveillance cardiaque connectée

**Cours** : Systèmes Embarqués Biomédicaux – ISIS (INSA), 4e année
**Thème** : surveillance de personnes âgées

> Le cours se divise en deux parties, toutes deux documentées dans ce wiki :
> - **Partie 1 – Infrastructure IoT (TP1 à TP3)** : surveillance cardiaque connectée, décrite sur cette page.
> - **Partie 2 – TinyML** : [Pilulier connecté et fibrillation auriculaire](Partie-2-TinyML), avec deux IA Edge Impulse sur ESP32.

Notre prototype mesure le **pouls** et la **saturation en oxygène** d'une personne âgée. Il affiche les mesures en temps réel sur un **dashboard Node-RED** et déclenche une **alarme** (dashboard, LED, buzzer) quand le pouls sort de la plage normale. Un soignant acquitte l'alarme avec un bouton. Un ESP32 de **diagnostic**, relié en I2C, affiche l'état de fonctionnement du système.

<img src="images/photo_prototype.jpg" alt="Photo du prototype" width="420">

![Architecture du projet](images/architecture.png)

## Pages du wiki

### Partie 1 – Infrastructure IoT

| Page | Contenu |
|---|---|
| [Projet – Surveillance cardiaque](Projet-Surveillance-cardiaque) | **Page principale du projet** : aperçu, prérequis, composants, schémas, fonctionnement, code, tests |
| [TP1 – Configuration de l'ESP32](TP1-Configuration-ESP32) | Installation de l'ESP32 dans l'Arduino IDE, adresse MAC |
| [TP2 – MQTT et Node-RED](TP2-MQTT-et-Node-RED) | Raspberry Pi, Mosquitto, Node-RED, Dashboard 2.0, adresses IP |
| [TP3 – I2C, FreeRTOS et capteur cardiaque](TP3-I2C-FreeRTOS-et-capteur) | Logbook : liaison I2C, capteur cardiaque, FreeRTOS, MQTT, problèmes rencontrés |

### Partie 2 – TinyML (pilulier connecté et fibrillation auriculaire)

| Page | Contenu |
|---|---|
| **[Partie 2 – Accueil](Partie-2-TinyML)** | présentation, architecture, photos du montage, résultats en bref |
| **[TinyML – Pilulier cardiaque](TinyML-Pilulier-cardiaque)** | **le compte rendu** : cas d'usage, architecture et topics MQTT, données, Edge Impulse, performances, code et flow, limites |
| [Tutoriel – IA cardiaque](Tutoriel-IA-cardiaque) | entraînement de l'ESP32 n°1 (ECG, PhysioNet 2017 → Edge Impulse → ESP32) |
| [Tutoriel – IA du pilulier](Tutoriel-IA-pilulier) | entraînement de l'ESP32 n°2 (gestes MPU6050 → Edge Impulse → ESP32) |
| [Les 3 ESP32 et Node-RED](Les-3-ESP32-et-Node-RED) | programmes des 3 ESP32 et flow Node-RED |
| [Journal du projet](Journal-du-projet) | étapes, problèmes rencontrés et solutions |

Code de la partie 2 : dépôt [pilulier_fa_seb_complet](https://github.com/Wiamagnagay/pilulier_fa_seb_complet/tree/main/depot).

## Contenu du dépôt (partie 1)

Code source et flow Node-RED : dossier [`depot/`](https://github.com/Wiamagnagay/iotprojet/tree/main/depot) du dépôt.

```text
depot/code/
  esp32_principal/esp32_principal.ino      Nœud Principal (capteur + esclave I2C + MQTT, FreeRTOS)
  esp32_diagnostic/esp32_diagnostic.ino    Nœud de diagnostic (maître I2C, moniteur série)
  esp32_pilotage/esp32_pilotage.ino        Nœud de pilotage (LED, LED verte, buzzer, bouton)
  outils/diagnostic_capteur/               outil : trouve sur quelles broches répond le capteur
depot/node-red/
  flow_nodered_seb.json                    flow Node-RED (à importer)
depot/images/                              schémas, captures, photos
```

## Équipe

| Membre |
|---|
| Wiam Agnagay |
| Aya Fettah |
| Lucas Rodriguez |
