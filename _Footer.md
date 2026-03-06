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

```text
[Balise BLE patient]
        ↓
[ESP32 Mote de zone]
        ↓
[Relais éventuel ESP-NOW]
        ↓
[ESP32 Sink]
        ↓
[Collecte / stockage / site web]
        ↓
[Professionnel de santé]