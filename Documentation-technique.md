# Système de suivi du parcours patient par réseau de capteurs sans fil

## 1. Objet du document

Cette page présente la documentation technique du système de suivi du parcours patient par réseau de capteurs sans fil.

L’objectif de ce document est de décrire de manière claire et structurée :

- le contexte du projet ;
- les objectifs fonctionnels et techniques ;
- le principe général de fonctionnement du système ;
- le périmètre de la solution mise en œuvre.

Cette documentation est destinée à servir de référence pour l’équipe projet, les encadrants, l’équipe technique et les professionnels de santé concernés par l’exploitation de la solution.

### 1.1 Finalité du système

Le système a pour finalité de permettre le suivi du parcours patient au sein de l’établissement hospitalier, à partir d’un réseau de nœuds sans fil capables de détecter des balises Bluetooth Low Energy (BLE) portées par les patients.

Les informations collectées doivent permettre :

- de suivre les déplacements des patients entre différentes zones ;
- d’analyser les temps de passage dans les services ;
- d’identifier les zones de congestion ou de ralentissement ;
- de produire des données exploitables pour l’amélioration des flux de prise en charge.

### 1.2 Principe général

Le système repose sur les éléments suivants :

- des **balises BLE** portées par les patients ;
- des **motes ESP32** fixes déployés dans les différentes zones ;
- un **Sink ESP32** jouant le rôle de passerelle ;
- une chaîne de collecte et de centralisation des données ;
- une **interface web** accessible aux professionnels de santé autorisés.

Les motes détectent les balises BLE présentes à proximité, échangent les informations via **ESP-NOW**, puis les transmettent au Sink. Le Sink centralise les données et les envoie vers le système applicatif pour affichage et exploitation.

### 1.3 Public concerné

Cette documentation concerne les acteurs suivants :

- **patients** : porteurs des balises BLE ;
- **professionnels de santé** : utilisateurs de l’interface web de consultation ;
- **équipe technique** : déploiement, configuration, maintenance et supervision ;
- **responsables organisationnels** : analyse des données de flux et d’activité.

### 1.4 Périmètre de cette première partie

Cette première partie couvre :

- l’objet du document ;
- le contexte du projet ;
- les objectifs recherchés ;
- la description générale du système attendu.

Les sections suivantes du wiki détailleront l’architecture, les flux de données, les choix techniques, les limites, la sécurité et les tests.

---

## 2. Contexte et objectifs du projet

Dans le cadre de l’amélioration de la qualité des soins et de l’optimisation des flux patients, l’établissement souhaite mettre en place un système capable de suivre le parcours des patients en temps quasi réel ou en différé à l’intérieur de l’hôpital.

L’objectif est de disposer d’un outil d’observation et d’analyse du cheminement des patients entre les différentes zones de prise en charge, tout en respectant les contraintes propres au milieu hospitalier : sécurité, confidentialité, non-intrusivité et robustesse.

### 2.1 Contexte du besoin

Le suivi du parcours patient constitue un enjeu important pour :

- améliorer l’organisation des flux ;
- mieux comprendre les temps d’attente et les temps de passage ;
- repérer les points de congestion ;
- produire des indicateurs d’aide à la décision.

Dans ce projet, le patient porte une balise BLE émettant un identifiant technique pseudonymisé. Les nœuds fixes ESP32 installés dans les zones de l’hôpital détectent ces émissions et remontent les informations jusqu’à une passerelle centrale.

Les données sont ensuite consultables sur un site web dédié, réservé aux professionnels de santé autorisés.

### 2.2 Objectifs fonctionnels

Le système doit permettre :

- le suivi des déplacements des patients au sein de l’établissement ;
- la reconstitution d’un parcours par succession de zones détectées ;
- l’analyse des temps de passage dans les services ou zones ;
- l’identification des zones de congestion ou de ralentissement ;
- la génération de données exploitables pour l’optimisation des flux ;
- une exploitation en quasi temps réel ou en différé.

### 2.3 Objectifs techniques

D’un point de vue technique, le système doit reposer sur :

- des microcontrôleurs **ESP32** ;
- la détection de balises **BLE** ;
- des échanges inter-nœuds via **ESP-NOW** ;
- un **Sink ESP32** servant de passerelle ;
- une centralisation des données vers une couche applicative ;
- un affichage sur un **site web sécurisé** pour les professionnels de santé.

Les motes ne disposent pas d’accès Internet direct et ne publient pas eux-mêmes en MQTT. Le Sink assure le rôle d’intermédiaire entre le réseau local ESP-NOW et le système applicatif.

### 2.4 Contraintes du projet

Le système doit respecter plusieurs contraintes de conception.

#### Non-intrusivité

Le dispositif porté par le patient doit être léger, portable et simple à utiliser, sans gêner la prise en charge.

#### Fiabilité

Le système doit fonctionner de manière stable dans la durée, avec une capacité d’exploitation régulière en environnement réel.

#### Scalabilité

L’architecture doit permettre l’ajout de nouveaux nœuds sans refonte complète du réseau.

#### Confidentialité

Les données techniques transmises dans le système ne doivent pas exposer directement l’identité du patient. Les identifiants manipulés doivent être pseudonymisés.

#### Sécurité

L’accès à l’interface de visualisation doit être réservé aux professionnels de santé autorisés, avec un contrôle d’accès adapté.

#### Compatibilité avec l’environnement hospitalier

Le système doit rester exploitable malgré les contraintes radio d’un établissement de santé : murs, cloisons, mobilier, circulation des personnes et interférences.

### 2.5 Description générale du système attendu

Le système attendu se compose de quatre couches principales.

#### Couche patient

Chaque patient est associé à une balise BLE diffusant périodiquement un identifiant pseudonymisé.

#### Couche terrain

Les motes ESP32 fixes sont installés dans différentes zones de l’hôpital. Ils assurent :

- la détection des balises BLE ;
- la collecte éventuelle de mesures locales ;
- le relais des données entre nœuds.

#### Couche passerelle

Le Sink ESP32 reçoit les messages envoyés par les motes via ESP-NOW. Il centralise ces données et les transmet au système applicatif.

#### Couche applicative

Les données collectées sont stockées, exploitées et affichées via un site web accessible aux professionnels de santé habilités.
<img width="1178" height="779" alt="image" src="https://github.com/user-attachments/assets/c341ad18-d386-46a3-9783-1945a0f86f3f" />
<img width="1126" height="737" alt="image" src="https://github.com/user-attachments/assets/67c69971-bba9-4099-8e6e-b65af4298954" />


# Système de suivi du parcours patient par zones — Wiki technique

---

## 2.7 Résultat attendu

Le résultat attendu est un système capable de fournir une vision exploitable du parcours patient à l'échelle des zones de l'établissement.

L'objectif n'est pas une géolocalisation fine au mètre près, mais une détection de présence par zone permettant :

- d'observer les déplacements ;
- de reconstituer les parcours ;
- de mesurer les temps de passage ;
- d'aider à l'optimisation des flux hospitaliers.

---

## 3. Hypothèses de travail

À partir des informations actuellement disponibles, les hypothèses de travail suivantes sont retenues.

### 3.1 Hypothèses générales

- Chaque patient porte une balise BLE diffusant un identifiant technique pseudonymisé.
- Les motes ESP32 sont fixes et associés à une zone physique déterminée.
- Le Sink est un ESP32 passerelle chargé de centraliser les données du réseau local.
- Les motes communiquent uniquement via **ESP-NOW**.
- Les motes n'ont pas d'accès Internet direct.
- Le Sink est le seul point de passage entre le réseau local ESP-NOW et la couche applicative.
- Les informations sont affichées sur un site web accessible aux professionnels de santé autorisés.

### 3.2 Hypothèses sur les rôles des nœuds

Deux grands types de nœuds sont distingués :

- **motes routeurs** : nœuds capables d'envoyer leurs propres données et de relayer celles d'autres nœuds ;
- **motes feuilles** : nœuds terminaux capables d'émettre leurs propres données mais dépendants d'un routeur pour atteindre le Sink.

Le Sink joue un rôle particulier :

- il reçoit les données des motes ;
- il transmet les données vers MQTT ou la couche de collecte ;
- il reçoit des commandes provenant du système applicatif ;
- il renvoie éventuellement des commandes vers les motes via ESP-NOW.

### 3.3 Hypothèses sur les données collectées

Les données manipulées par le système peuvent inclure :

- l'identifiant pseudonymisé de la balise BLE ;
- le RSSI de la détection BLE ;
- l'horodatage ;
- l'adresse MAC du nœud détecteur ;
- l'identifiant de la zone ;
- le nombre de sauts vers le Sink ;
- des mesures locales éventuelles, comme la température ou l'humidité.

### 3.4 Hypothèses sur le routage

Le projet prévoit un routage défini à l'avance à partir d'une matrice d'adresses MAC.

Chaque nœud connaît :

- sa propre adresse MAC ;
- l'adresse MAC du Sink ;
- le prochain saut vers le Sink ;
- son nombre de sauts dans la topologie.

Ce routage est considéré comme **statique** dans la première version du système.

### 3.5 Hypothèses sur l'exploitation des données

Les données centralisées sont exploitées sur un site web. Cette interface doit permettre :

- la consultation des événements reçus ;
- l'affichage de l'état des nœuds ;
- l'analyse des parcours ;
- la visualisation des mesures et événements ;
- l'exploitation des données en temps quasi réel ou différé.

---

## 4. Architecture générale du système

L'architecture du système repose sur une séparation en couches fonctionnelles.

### 4.1 Vue d'ensemble

```
[Balise BLE patient]
        |
        v
[ESP32 Mote de zone] --ESP-NOW--> [ESP32 relai éventuel] --ESP-NOW--> [ESP32 Sink]
                                                                             |
                                                                             v
                                                                          [MQTT]
                                                                             |
                                                                             v
                                              [Collecte / Base de données / Site web]
```

### 4.2 Composants principaux

#### Balise BLE patient

La balise BLE est portée par le patient. Elle émet périodiquement un identifiant radio détectable par les motes ESP32 situés à proximité.

#### Mote ESP32

Le mote est un nœud fixe de terrain. Il peut assurer plusieurs fonctions :

- scan BLE ;
- acquisition de données locales ;
- émission de données via ESP-NOW ;
- relais de trames d'autres motes ;
- réception de commandes depuis le Sink.

#### Sink ESP32

Le Sink est une passerelle locale entre le réseau ESP-NOW et le système central. Il :

- reçoit les trames des motes ;
- traduit les données dans un format exploitable par le système applicatif ;
- publie les données vers MQTT ;
- reçoit des commandes applicatives ;
- renvoie des commandes vers les motes via ESP-NOW.

#### Système central

Le système central comprend :

- le broker MQTT ou équivalent ;
- le service de collecte ;
- la base de données ;
- le site web de visualisation.

### 4.3 Rôle du site web

Le site web constitue l'interface de consultation des données pour les professionnels de santé habilités.

Il doit permettre :

- d'afficher les événements remontés par les nœuds ;
- de consulter l'état des motes ;
- de visualiser les dernières positions connues par zone ;
- d'explorer les historiques ;
- d'exploiter les indicateurs de flux.

---
## 5. Architecture matérielle
L’infrastructure matérielle est composée des éléments suivants :

**Balises BLE**
* portées par les patients
* diffusion d’un identifiant pseudonymisé
* faible consommation énergétique

**Nœuds ESP32 (motes)**
* scan BLE
* communication ESP-NOW
* collecte de données environnementales

**Sink ESP32**
* passerelle entre le réseau WSN et le serveur
* publication des données vers MQTT

**Serveur applicatif**
* stockage des données
* analyse des parcours
* interface web pour les professionnels de santé

### 5.1 Implantation logique des nœuds

L'implantation des nœuds doit suivre la logique des zones de prise en charge de l'établissement.

Chaque mote ESP32 est associé à une zone physique identifiable, par exemple :

- hall d'accueil ;
- salle d'attente ;
- couloir ;
- service de consultation ;
- zone d'examen ;
- zone d'hospitalisation.

Le positionnement des motes doit viser :

- une couverture radio suffisante des zones à observer ;
- une limitation des zones d'ombre ;
- une bonne stabilité de réception BLE ;
- une continuité de remontée ESP-NOW jusqu'au Sink.

Le déploiement physique devra être validé sur site, en tenant compte :

- des murs et cloisons ;
- du mobilier ;
- des flux de circulation ;
- des sources potentielles d'interférences radio.

## 6. Topologie réseau proposée

La topologie observée dans les schémas et captures correspond à une architecture de type arbre à deux niveaux.

### 6.1 Schéma logique de topologie

```
             Sink (S)
           /    |     \
         M0     M1     M2
        /  \     |      \
      M3   M4    M5      M6
```

### 6.2 Interprétation des rôles

- **Sink** : passerelle centrale
- **M0, M1, M2** : routeurs de premier niveau
- **M3, M4, M5, M6** : nœuds feuilles

### 6.3 Table logique des nœuds

| Nœud | Rôle    | Next hop vers Sink | Nombre de sauts |
|------|---------|-------------------|-----------------|
| Sink | Gateway | —                 | 0               |
| M0   | Router  | Sink              | 1               |
| M1   | Router  | Sink              | 1               |
| M2   | Router  | Sink              | 1               |
| M3   | Leaf    | M0                | 2               |
| M4   | Leaf    | M0                | 2               |
| M5   | Leaf    | M1                | 2               |
| M6   | Leaf    | M2                | 2               |

### 6.4 Avantages de cette topologie

- simplicité de compréhension ;
- déploiement progressif possible ;
- limitation du nombre de sauts ;
- meilleure lisibilité pour les tests.

### 6.5 Limites de cette topologie

- dépendance aux nœuds routeurs ;
- faible tolérance aux pannes dans une version strictement statique ;
- nécessité de reconfigurer le routage si un nœud change de position logique.

---

## 7. Rôles détaillés des composants

### 7.1 Mote

Le mote est un ESP32 capteur / actionneur.

**Ce qu'il envoie**

Les données envoyées au Sink, directement ou via d'autres motes, peuvent inclure :

- température ;
- humidité ;
- horodatage ;
- adresse MAC ;
- informations BLE détectées ;
- nombre de sauts.

**Ce qu'il reçoit**

Le mote peut recevoir depuis le Sink des commandes telles que :

- ON / OFF ;
- LED ;
- activation ou désactivation d'une fonction ;
- paramètres simples.

**Ce qu'il ne fait pas**

- pas de client MQTT ;
- pas d'accès Internet direct.

### 7.2 Sink

Le Sink est un ESP32 passerelle.

**Ce qu'il reçoit**

- les données des motes via ESP-NOW ;
- les commandes provenant du système applicatif via MQTT.

**Ce qu'il envoie**

- les données reçues vers MQTT ;
- les commandes vers les motes via ESP-NOW.

**Schéma simplifié**

```
Mote <-> Sink <-> MQTT
```
---

## 8. Scénarios de fonctionnement identifiés

### 8.1 Séance 1

```
MQTT <- Sink <-> M1 <-> M2
```

Dans cette configuration :

- M1 communique avec le Sink ;
- M2 communique via M1 ;
- le Sink publie ensuite les données vers MQTT.

### 8.2 Séance 2

```
M1 <-> M2 <-> Sink <-> MQTT
```

Dans cette configuration :

- M1 dépend de M2 pour atteindre le Sink ;
- M2 joue le rôle de relais ;
- le Sink centralise puis publie vers MQTT.

### 8.3 Besoin principal à réaliser

Le besoin technique à mettre en œuvre est le suivant :

1. Faire transiter les données selon un chemin prédéfini à l'avance à partir d'une matrice d'adresses MAC, par exemple :

```
Mote -> Mote -> Sink
```

puis plus généralement :

```
Mote -> Mote -> ... -> Mote -> Sink
```

2. Fusionner les fonctions BLE + mote dans un même ESP32.
3. Mettre en place un affichage graphique sur PC ou site web avec base de données.
4. Définir un protocole de test de portée BLE et ESP-NOW.

---

## 9. Flux de données

Le système comporte plusieurs flux distincts.

### 9.1 Flux de détection BLE

```
Balise BLE patient
   -> publicité BLE
Mote ESP32
   -> scan BLE
   -> création d'un événement de détection
   -> envoi ESP-NOW
Routeur(s) intermédiaire(s)
   -> relais
Sink
   -> publication MQTT
Système central
   -> stockage
   -> affichage web
```

### 9.2 Flux de télémétrie locale

```
Capteur local sur mote
   -> mesure température / humidité
   -> ajout timestamp + MAC
   -> envoi ESP-NOW
Sink
   -> réception
   -> publication MQTT
Base de données
   -> stockage
Interface web
   -> visualisation
```

### 9.3 Flux descendant de commande

```
Interface applicative
   -> commande
MQTT
   -> Sink
Sink
   -> conversion en trame ESP-NOW
Mote cible
   -> exécution de la commande
```

### 9.4 Flux de supervision

```
Mote
   -> état / heartbeat / horodatage
Sink
   -> transfert
Système central
   -> supervision de disponibilité
```

---

## 10. Routage statique par matrice MAC

Le système repose sur un routage défini à l'avance à partir d'une table de correspondance entre adresses MAC et prochain saut.

### 10.1 Principe

Chaque nœud possède localement une configuration indiquant :

- son adresse MAC ;
- son rôle ;
- l'adresse MAC du prochain saut vers le Sink ;
- le nombre de sauts estimé ;
- éventuellement la liste de ses enfants.

### 10.2 Exemple de structure logique

```
- ma_mac
- role
- next_hop_mac
- sink_mac
- hop_count
- child_list
```

### 10.3 Avantages

- configuration simple ;
- comportement prévisible ;
- facilité de validation pendant la phase prototype ;
- bonne lisibilité pour les démonstrations et les essais.

### 10.4 Inconvénients

- faible souplesse en cas de perte d'un routeur ;
- nécessité de mettre à jour la matrice si la topologie change ;
- absence d'adaptation dynamique aux variations radio.

### 10.5 Recommandations minimales

Pour sécuriser le fonctionnement, il est recommandé d'ajouter :

- un identifiant unique de message ;
- un compteur de sauts ;
- un TTL pour éviter les boucles ;
- un mécanisme d'acquittement minimal ;
- un filtrage des doublons.

---

## 11. Structure des messages

Deux grandes familles de messages sont nécessaires.

### 11.1 Message de télémétrie mote

```json
{
  "type": "sensor",
  "src_mac": "ec:62:60:5b:35:08",
  "next_hop_mac": "ec:62:60:11:97:a0",
  "timestamp": 1261058,
  "temperature": 22.4,
  "humidity": 60.5,
  "hops": 2,
  "msg_id": "sensor_0001"
}
```

### 11.2 Message de détection BLE

```json
{
  "type": "ble_detect",
  "src_mac": "08:f9:e0:00:e2:60",
  "next_hop_mac": "24:dc:c3:14:37:98",
  "timestamp": 120056,
  "beacon_id": "tag_patient_pseudo",
  "scanner_mac": "08:f9:e0:00:e2:60",
  "rssi": -51,
  "zone_id": "zone_attente",
  "hops": 1,
  "msg_id": "ble_0001"
}
```

### 11.3 Message MQTT

```json
{
  "event_type": "ble_detect",
  "beacon_id": "tag_patient_pseudo",
  "scanner_mac": "c4:de:e2:b1:3e:c8",
  "zone_id": "service_a_couloir_1",
  "rssi": -51,
  "timestamp_device": 120056,
  "timestamp_gateway": "2025-08-13T10:15:32Z",
  "hops": 1
}
```

### 11.4 Topic MQTT possible

```
hospital/patient_tracking/<zone_id>/<node_mac>
```

---

## 12. Fusion BLE + mote

L'un des objectifs du projet est d'intégrer sur un même ESP32 :

- la fonction de capteur / actionneur ;
- la fonction de détection BLE ;
- la fonction de relais ESP-NOW.

### 12.1 Principe de fusion

Chaque mote peut :

- scanner les balises BLE à proximité ;
- collecter des mesures locales ;
- encapsuler ces données dans des messages homogènes ;
- transmettre ces messages via ESP-NOW vers le Sink.

### 12.2 Intérêt

Cette fusion permet :

- de réduire le nombre d'équipements ;
- de simplifier l'infrastructure matérielle ;
- d'avoir un nœud unique par zone ;
- de centraliser la logique embarquée.

### 12.3 Points d'attention

La coexistence entre BLE et Wi-Fi / ESP-NOW sur ESP32 doit être validée expérimentalement.

Les risques à surveiller sont :

- pertes de paquets ;
- latence accrue ;
- conflits d'accès radio ;
- surcharge mémoire ;
- instabilité sur longue durée.

### 12.4 Validation nécessaire

Il faudra tester :

- la fréquence optimale de scan BLE ;
- l'impact sur la transmission ESP-NOW ;
- le comportement en fonctionnement prolongé ;
- la qualité de réception dans les zones hospitalières réelles.

---

## 13. Collecte, base de données et affichage

### 13.1 Chaîne de collecte

```
ESP32 mote -> ESP-NOW -> Sink -> MQTT -> service de collecte -> base de données -> site web
```

### 13.2 Données à enregistrer

**Détections BLE**

- identifiant pseudonymisé de balise ;
- nœud détecteur ;
- zone ;
- RSSI ;
- horodatage côté nœud ;
- horodatage côté Sink ou serveur ;
- nombre de sauts.

**Télémétrie des motes**

- adresse MAC du mote ;
- température ;
- humidité ;
- horodatage ;
- nombre de sauts ;
- état du nœud.

### 13.3 Exemple de tables logiques

**Table `ble_detections`**

| Champ              | Description                          |
|--------------------|--------------------------------------|
| id                 | Identifiant unique                   |
| beacon_id_pseudo   | Identifiant pseudonymisé de la balise|
| scanner_mac        | MAC du mote détecteur                |
| zone_id            | Identifiant de la zone               |
| rssi               | Niveau de signal BLE                 |
| timestamp_device   | Horodatage côté mote                 |
| timestamp_server   | Horodatage côté serveur              |
| hops               | Nombre de sauts                      |
| session_id         | Identifiant de session               |

**Table `sensor_measurements`**

| Champ            | Description                 |
|------------------|-----------------------------|
| id               | Identifiant unique          |
| node_mac         | Adresse MAC du mote         |
| temperature      | Température mesurée         |
| humidity         | Humidité mesurée            |
| timestamp_device | Horodatage côté mote        |
| timestamp_server | Horodatage côté serveur     |
| hops             | Nombre de sauts             |

**Table `node_status`**

| Champ      | Description                 |
|------------|-----------------------------|
| id         | Identifiant unique          |
| node_mac   | Adresse MAC du nœud         |
| role       | Rôle du nœud                |
| last_seen  | Dernière activité           |
| hop_count  | Nombre de sauts             |
| parent_mac | MAC du nœud parent          |
| status     | État du nœud                |

### 13.4 Affichage attendu sur le site web

Le site web doit permettre :

- l'affichage de la liste des nœuds ;
- la visualisation de la topologie ;
- l'affichage des dernières détections ;
- la consultation des données par patient pseudonymisé ;
- la consultation des données par zone ;
- la visualisation de graphiques temporels ;
- l'analyse des temps de passage.

---

## 14. Visualisations recommandées

### 14.1 Visualisations en temps quasi réel

- dernière zone détectée pour une balise ;
- dernier nœud actif ;
- événements reçus récemment ;
- disponibilité des motes.

### 14.2 Visualisations historiques

- chronologie du parcours d'un patient pseudonymisé ;
- temps passé par zone ;
- nombre de passages par service ;
- occupation ou fréquentation estimée par zone.

### 14.3 Visualisations techniques

- RSSI par zone ;
- nombre de sauts ;
- fréquence des messages ;
- pertes estimées ;
- temps de latence.

---

## 15. Choix techniques retenus

### 15.1 Choix de l'ESP32

L'ESP32 est retenu car il permet :

- l'intégration de BLE ;
- l'usage d'ESP-NOW ;
- un coût modéré ;
- une large disponibilité ;
- un prototypage rapide.

### 15.2 Choix d'ESP-NOW

ESP-NOW est utilisé pour :

- sa faible latence ;
- sa simplicité d'échange entre ESP32 ;
- l'absence de besoin d'infrastructure Wi-Fi classique entre les motes ;
- son adaptation aux échanges locaux courts.

### 15.3 Choix du Sink comme passerelle unique

Le Sink centralise :

- les flux montants ;
- les commandes descendantes ;
- la conversion vers MQTT.

Ce choix simplifie l'architecture et clarifie les responsabilités.

### 15.4 Choix d'un site web de consultation

Le site web permet :

- un accès simple par navigateur ;
- une séparation entre terrain et exploitation ;
- une consultation adaptée aux professionnels de santé ;
- une intégration avec une base de données et des graphiques.

### 15.5 Choix du routage statique en première phase

Le routage statique est adapté à une première version car il permet :

- une mise en œuvre plus simple ;
- une meilleure maîtrise des chemins ;
- des tests plus lisibles ;
- une validation progressive avant une éventuelle évolution dynamique.

---

## 16. Limites identifiées

### 16.1 Limites du BLE pour la localisation

Le BLE ne permet pas à lui seul une géolocalisation précise au mètre.

Le RSSI peut varier selon :

- les murs et cloisons ;
- le mobilier ;
- la présence humaine ;
- l'orientation de la balise ;
- les interférences radio.

La solution doit donc être considérée comme un système de **détection de présence par zone**, et non comme un système de géolocalisation fine.

### 16.2 Limites du routage statique

Le routage statique présente plusieurs limites :

- dépendance aux routeurs intermédiaires ;
- reconfiguration manuelle si la topologie change ;
- absence d'adaptation automatique en cas de panne ou de variation radio.

### 16.3 Limites de coexistence radio

L'usage simultané de BLE et ESP-NOW sur le même ESP32 peut entraîner :

- des collisions radio ;
- des délais supplémentaires ;
- des pertes de messages ;
- une consommation plus élevée.

### 16.4 Limites de robustesse 24/7

Le fonctionnement continu impose :

- un watchdog ;
- une reprise sur incident ;
- une supervision de santé ;
- des tests de stabilité sur longue durée ;
- une stratégie de maintenance.

### 16.5 Limites de tolérance aux pannes

Dans sa version actuelle, l'architecture reste partiellement dépendante :

- du bon fonctionnement du Sink ;
- de la disponibilité des routeurs intermédiaires ;
- de la stabilité des liaisons radio entre nœuds.

En cas de panne d'un routeur ou du Sink, une partie des données peut ne plus remonter correctement vers la couche applicative.

La solution n'intègre pas encore, dans cette première version :

- de bascule automatique vers un autre chemin ;
- de redondance complète du Sink ;
- de mécanisme de re-routage dynamique ;
- de reprise transparente après perte d'un nœud critique.

Cette limite devra être prise en compte dans les phases ultérieures d'amélioration du système.

---

## 17. Sécurité et confidentialité

### 17.1 Principes généraux

Le système doit respecter les principes suivants :

- minimisation des données ;
- pseudonymisation des identifiants patients ;
- contrôle d'accès au site web ;
- séparation entre identité civile et identifiant technique ;
- sécurisation des échanges applicatifs.

### 17.2 Mesures recommandées

- ne jamais diffuser d'identité nominative dans les messages BLE ;
- utiliser des identifiants techniques pseudonymisés ;
- journaliser les accès au site web ;
- protéger l'accès au broker MQTT ;
- utiliser un chiffrement côté infrastructure IP lorsque possible ;
- segmenter le réseau technique.

### 17.3 Point de vigilance

La conformité réglementaire complète nécessite une validation institutionnelle, notamment sur les aspects :

- gouvernance des données ;
- durée de conservation ;
- habilitations d'accès ;
- conformité aux exigences internes de l'établissement.

---

## 18. Protocole de test et de validation

### 18.1 Tests de portée ESP-NOW

Les tests doivent mesurer :

- la portée maximale en visibilité directe ;
- la portée en présence de murs ou de portes ;
- le taux de réussite de transmission ;
- la latence selon le nombre de sauts ;
- la stabilité de la liaison.

### 18.2 Tests de portée BLE

Les tests doivent mesurer :

- le RSSI selon la distance ;
- la variabilité du RSSI ;
- l'impact du port de la balise par une personne ;
- l'effet des obstacles ;
- la fréquence de détection.

### 18.3 Tests de coexistence BLE + ESP-NOW

Les tests doivent vérifier :

- le taux de perte ;
- le temps moyen de transmission ;
- la stabilité lors de scans BLE répétés ;
- l'impact sur les ressources système ;
- la stabilité sur plusieurs heures ou jours.

### 18.4 Tests fonctionnels

Les scénarios de validation doivent inclure :

- déplacement d'une balise d'une zone à une autre ;
- plusieurs balises détectées en parallèle ;
- remontée multi-sauts ;
- perte d'un nœud routeur ;
- reprise après redémarrage ;
- commande descendante depuis le système central.

### 18.5 Tests de supervision

Il faut vérifier :

- la remontée correcte des états des motes ;
- l'affichage sur le site web ;
- la cohérence entre données reçues et données stockées ;
- la continuité de la chaîne de collecte.

---

## 19. Schémas d'architecture et de flux

### 19.1 Schéma global

```
          +----------------------+
          |  Balises BLE patient |
          +----------+-----------+
                     |
                     v
      +-----------------------------------+
      | ESP32 Motes de zone               |
      | - scan BLE                        |
      | - capteurs locaux                 |
      | - relais ESP-NOW                  |
      +----------------+------------------+
                       |
                 ESP-NOW multi-sauts
                       |
                       v
              +------------------+
              |  ESP32 Sink      |
              |  Gateway locale  |
              +--------+---------+
                       |
                      MQTT
                       |
                       v
      +-----------------------------------+
      | Collecte / Base / Site web        |
      +-----------------------------------+
```

### 19.2 Schéma de remontée BLE

```
[Tag BLE] -> [Mote scanner] -> [Routeur intermédiaire] -> [Sink] -> [MQTT] -> [Base] -> [Site web]
```

### 19.3 Schéma de commande descendante

```
[Site web / application] -> [MQTT] -> [Sink] -> [Mote cible] -> [Action locale]
```

### 18.4 Schéma de topologie

```
             Sink
           /   |   \
         M0    M1   M2
        / \     |    \
      M3  M4    M5    M6
```

---

## 20. Plan d'évolution proposé

### 20.1 Phase 1 — Prototype

- mise en place du Sink ;
- déploiement de quelques motes ;
- routage statique ;
- détection BLE ;
- publication MQTT ;
- affichage simple.

### 20.2 Phase 2 — Validation terrain

- tests de portée ;
- calibration des zones ;
- intégration base de données ;
- tableaux de bord ;
- validation des parcours patients.

### 20.3 Phase 3 — Renforcement

- amélioration de la sécurité ;
- supervision avancée ;
- mécanismes de tolérance aux pannes ;
- gestion de maintenance ;
- amélioration de l'interface de consultation.

### 20.4 Phase 4 — Exploitation et maintenance

Cette phase vise à préparer une exploitation plus durable du système.

Elle peut inclure :

- la formalisation d'une procédure de maintenance ;
- la mise à jour logicielle des nœuds ;
- l'amélioration de la tolérance aux pannes ;
- la documentation d'exploitation pour l'équipe technique ;
- la préparation d'un support technique en cas d'incident.

L'objectif est de faire évoluer le prototype vers une solution plus stable, maintenable et exploitable en environnement réel.

---

## 21. Conclusion

L'architecture proposée, fondée sur BLE + ESP32 + ESP-NOW + Sink + site web, constitue une solution cohérente pour un système de suivi du parcours patient par zones.

Elle permet :

- une détection locale des balises ;
- une centralisation progressive des données ;
- une exploitation applicative sur interface web ;
- une analyse des flux de circulation au sein de l'établissement.

Les points principaux à consolider pour la suite sont :

- la coexistence BLE et ESP-NOW ;
- la robustesse du multi-sauts ;
- la stabilité 24/7 ;
- la qualification en environnement hospitalier réel ;
- la sécurisation complète de la chaîne de traitement.

---

## 22. Questions ouvertes

Les points suivants restent à préciser dans les prochaines versions du wiki :

1. Le suivi attendu doit-il rester limité à une logique de zones, ou viser une localisation plus fine ?
2. Le modèle exact des balises patient est-il déjà choisi ?
3. Le Sink publie-t-il vers MQTT en Wi-Fi ou via un autre mécanisme ?
4. Quelle base de données sera retenue pour l'exploitation ?
5. Quelle technologie sera retenue pour le site web ?
6. Faut-il prévoir un Sink de secours ?
7. Le routage restera-t-il statique ou évoluera-t-il vers un routage adaptatif ?
8. Quels indicateurs devront être affichés en priorité pour les professionnels de santé ?
