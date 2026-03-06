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

### 2.6 Schéma fonctionnel simplifié


### 2.7 Résultat attendu

Le résultat attendu est un système capable de fournir une vision exploitable du parcours patient à l’échelle des zones de l’établissement.

L’objectif n’est pas une géolocalisation fine au mètre près, mais une détection de présence par zone permettant :

- d’observer les déplacements ;
- de reconstituer les parcours ;
- de mesurer les temps de passage ;
- d’aider à l’optimisation des flux hospitaliers.

---

## 3. Hypothèses de travail

À partir des informations actuellement disponibles, les hypothèses de travail suivantes sont retenues.

### 3.1 Hypothèses générales

- Chaque patient porte une balise BLE diffusant un identifiant technique pseudonymisé.
- Les motes ESP32 sont fixes et associés à une zone physique déterminée.
- Le Sink est un ESP32 passerelle chargé de centraliser les données du réseau local.
- Les motes communiquent uniquement via **ESP-NOW**.
- Les motes n’ont pas d’accès Internet direct.
- Le Sink est le seul point de passage entre le réseau local ESP-NOW et la couche applicative.
- Les informations sont affichées sur un site web accessible aux professionnels de santé autorisés.

### 3.2 Hypothèses sur les rôles des nœuds

Deux grands types de nœuds sont distingués :

- **motes routeurs** : nœuds capables d’envoyer leurs propres données et de relayer celles d’autres nœuds ;
- **motes feuilles** : nœuds terminaux capables d’émettre leurs propres données mais dépendants d’un routeur pour atteindre le Sink.

Le Sink joue un rôle particulier :

- il reçoit les données des motes ;
- il transmet les données vers MQTT ou la couche de collecte ;
- il reçoit des commandes provenant du système applicatif ;
- il renvoie éventuellement des commandes vers les motes via ESP-NOW.

### 3.3 Hypothèses sur les données collectées

Les données manipulées par le système peuvent inclure :

- l’identifiant pseudonymisé de la balise BLE ;
- le RSSI de la détection BLE ;
- l’horodatage ;
- l’adresse MAC du nœud détecteur ;
- l’identifiant de la zone ;
- le nombre de sauts vers le Sink ;
- des mesures locales éventuelles, comme la température ou l’humidité.

### 3.4 Hypothèses sur le routage

Le projet prévoit un routage défini à l’avance à partir d’une matrice d’adresses MAC.

Chaque nœud connaît :

- sa propre adresse MAC ;
- l’adresse MAC du Sink ;
- le prochain saut vers le Sink ;
- son nombre de sauts dans la topologie.

Ce routage est considéré comme **statique** dans la première version du système.

### 3.5 Hypothèses sur l’exploitation des données

Les données centralisées sont exploitées sur un site web. Cette interface doit permettre :

- la consultation des événements reçus ;
- l’affichage de l’état des nœuds ;
- l’analyse des parcours ;
- la visualisation des mesures et événements ;
- l’exploitation des données en temps quasi réel ou différé.

---

## 4. Architecture générale du système

L’architecture du système repose sur une séparation en couches fonctionnelles.

### 4.1 Vue d’ensemble

### 4.2 Composants principaux

#### Balise BLE patient

La balise BLE est portée par le patient. Elle émet périodiquement un identifiant radio détectable par les motes ESP32 situés à proximité.

#### Mote ESP32

Le mote est un nœud fixe de terrain. Il peut assurer plusieurs fonctions :

- scan BLE ;
- acquisition de données locales ;
- émission de données via ESP-NOW ;
- relais de trames d’autres motes ;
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

Le site web constitue l’interface de consultation des données pour les professionnels de santé habilités.

Il doit permettre :

- d’afficher les événements remontés par les nœuds ;
- de consulter l’état des motes ;
- de visualiser les dernières positions connues par zone ;
- d’explorer les historiques ;
- d’exploiter les indicateurs de flux.

---

## 5. Topologie réseau proposée

La topologie observée dans les schémas et captures correspond à une architecture de type arbre à deux niveaux.

### 5.1 Schéma logique de topologie

### 5.2 Interprétation des rôles

- **Sink** : passerelle centrale
- **M0, M1, M2** : routeurs de premier niveau
- **M3, M4, M5, M6** : nœuds feuilles

### 5.3 Table logique des nœuds

| Nœud | Rôle | Next hop vers Sink | Nombre de sauts |
|------|------|--------------------|-----------------|
| Sink | Gateway | - | 0 |
| M0 | Router | Sink | 1 |
| M1 | Router | Sink | 1 |
| M2 | Router | Sink | 1 |
| M3 | Leaf | M0 | 2 |
| M4 | Leaf | M0 | 2 |
| M5 | Leaf | M1 | 2 |
| M6 | Leaf | M2 | 2 |

### 5.4 Avantages de cette topologie

- simplicité de compréhension ;
- déploiement progressif possible ;
- limitation du nombre de sauts ;
- meilleure lisibilité pour les tests.

### 5.5 Limites de cette topologie

- dépendance aux nœuds routeurs ;
- faible tolérance aux pannes dans une version strictement statique ;
- nécessité de reconfigurer le routage si un nœud change de position logique.

---

## 6. Rôles détaillés des composants

### 6.1 Mote

Le mote est un **ESP32 capteur / actionneur**.

#### Ce qu’il envoie

Les données envoyées au Sink, directement ou via d’autres motes, peuvent inclure :

- température ;
- humidité ;
- horodatage ;
- adresse MAC ;
- informations BLE détectées ;
- nombre de sauts.

#### Ce qu’il reçoit

Le mote peut recevoir depuis le Sink des commandes telles que :

- ON / OFF ;
- LED ;
- activation ou désactivation d’une fonction ;
- paramètres simples.

#### Ce qu’il ne fait pas

- pas de client MQTT ;
- pas d’accès Internet direct.

### 6.2 Sink

Le Sink est un **ESP32 passerelle**.

#### Ce qu’il reçoit

- les données des motes via ESP-NOW ;
- les commandes provenant du système applicatif via MQTT.

#### Ce qu’il envoie

- les données reçues vers MQTT ;
- les commandes vers les motes via ESP-NOW.

#### Schéma simplifié

<img width="1536" height="1024" alt="a23da6515a3e1cae3521b0b94a5d1f2d78c6f975a4cc62cd9467fd8ba158369c" src="https://github.com/user-attachments/assets/121a66ab-ff30-43ec-a274-5aa26c441714" />
