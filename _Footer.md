Système de suivi du parcours patient par réseau de capteurs sans fil

Statut : Brouillon de travailType de document : Wiki technique d’architecturePublic visé : équipe projet, encadrants, professionnels de santé, équipe techniquePérimètre : suivi du parcours patient par balises BLE, motes ESP32, Sink ESP32 et visualisation sur site web sécurisé

1. Objet du document

Cette page wiki présente l’architecture technique du système de suivi du parcours patient par réseau de capteurs sans fil.

L’objectif de cette documentation est de décrire de manière claire et exploitable :

le besoin métier couvert par le système ;

le périmètre fonctionnel retenu ;

les composants techniques mis en œuvre ;

les flux de données entre les nœuds, la passerelle et l’interface de visualisation ;

les principales contraintes techniques, organisationnelles et réglementaires.

Le système vise à permettre le suivi des déplacements des patients à l’intérieur de l’établissement, à partir de balises Bluetooth Low Energy (BLE) détectées par des nœuds fixes ESP32, avec une centralisation des données via un Sink puis une consultation sur un site web accessible aux professionnels de santé autorisés.

1.1 Finalité du document

Cette documentation a pour finalité de servir de référence commune pour :

la compréhension globale du projet ;

la justification des choix d’architecture ;

la préparation des phases de développement et de test ;

l’intégration du système dans un support de type wiki technique.

1.2 Périmètre couvert

Cette première partie couvre :

le contexte du projet ;

les objectifs recherchés ;

la description générale du système attendu.

Les parties suivantes détailleront ensuite l’architecture réseau, les flux, les messages, les contraintes de sécurité, les tests et les limites.

1.3 Utilisateurs concernés

Les utilisateurs indirects et directs du système sont les suivants :

patients : porteurs de balises BLE ;

professionnels de santé : consultation des informations de suivi sur un site web sécurisé ;

équipe technique : déploiement, supervision et maintenance des nœuds ESP32, du Sink et de la chaîne de collecte ;

responsables organisationnels : exploitation des données de parcours pour l’analyse des flux.

2. Contexte et objectifs du projet

Dans le cadre de l’amélioration de la qualité des soins et de l’optimisation des flux patients, l’établissement souhaite mettre en place un système capable de suivre, en temps quasi réel ou en différé, le parcours des patients au sein de l’hôpital.

Le principe retenu repose sur une infrastructure légère et distribuée :

les patients portent une balise BLE ;

des nœuds fixes ESP32, appelés motes, détectent ces balises ;

les motes échangent leurs données via ESP-NOW ;

un Sink ESP32 centralise les informations ;

les données sont ensuite publiées vers un système de supervision ;

l’affichage est réalisé sur un site web accessible aux professionnels de santé habilités.

2.1 Enjeu métier

Le système doit permettre de mieux comprendre le cheminement des patients entre différentes zones de l’établissement, par exemple :

service d’accueil ;

salle d’attente ;

unité de soins ;

plateau technique ;

zone de consultation.

L’exploitation de ces informations doit aider à :

visualiser le parcours d’un patient pseudonymisé ;

mesurer les temps de passage dans une zone ;

repérer les zones de congestion ;

produire des indicateurs utiles à l’amélioration de l’organisation.

2.2 Objectifs du projet

Les objectifs techniques et fonctionnels identifiés à ce stade sont les suivants :

Objectifs fonctionnels

suivre les déplacements des patients dans l’hôpital ;

reconstituer un parcours par succession de zones détectées ;

fournir des données exploitables en consultation web ;

permettre une exploitation en quasi temps réel et en analyse différée.

Objectifs techniques

utiliser des ESP32 comme nœuds de détection et de relais ;

détecter des balises BLE portées par les patients ;

transmettre les données entre nœuds via ESP-NOW ;

centraliser les données via un Sink ;

publier les événements vers une couche logicielle d’exploitation ;

afficher les données sur un site web sécurisé destiné aux professionnels de santé.

2.3 Contraintes de conception

Le système doit être conçu en tenant compte des contraintes suivantes :

non-intrusivité : le dispositif patient doit être léger et simple à porter ;

fiabilité : le système doit rester exploitable sur de longues périodes ;

scalabilité : ajout possible de nouveaux nœuds sans refonte complète ;

confidentialité : pas d’identité patient directement exposée dans les échanges techniques ;

sécurité : accès contrôlé aux données côté visualisation ;

compatibilité terrain : fonctionnement en environnement hospitalier avec obstacles, cloisons et mobilité humaine.

2.4 Description générale du système attendu

Le système attendu repose sur quatre couches principales.

a. Couche patient

Chaque patient est associé à une balise BLE qui diffuse périodiquement un identifiant technique pseudonymisé.

b. Couche terrain

Des motes ESP32 fixes sont répartis dans les différentes zones de l’hôpital. Ils assurent :

la détection BLE ;

la collecte de mesures locales éventuelles ;

le relais des données d’autres nœuds.

c. Couche passerelle

Un ESP32 Sink agit comme passerelle locale. Il reçoit les données des motes via ESP-NOW et les transmet vers le système d’exploitation des données.

d. Couche applicative

Les données centralisées sont exploitées dans une application de consultation accessible via un site web, réservé aux professionnels de santé autorisés.

