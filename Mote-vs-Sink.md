MOTE= Un ESP32 capteur / actionneur

Ce qu’il ENVOIE (ESP-NOW → Sink) :
* Température
* Humidité
* Horodatage
* Son adresse MAC (automatiquement)

Ce qu’il REÇOIT (ESP-NOW ← Sink) :
* Des commandes (ON / OFF, LED, etc.)

Ce qu’il NE FAIT PAS :
* ❌ Pas de MQTT
* ❌ Pas d’accès Internet

***

SINK: Un ESP32 passerelle (gateway)

Ce qu’il REÇOIT :
* Les données des motes (ESP-NOW)
* Les commandes depuis MQTT

Ce qu’il ENVOIE :
* Les données vers MQTT
* Les commandes vers les motes (ESP-NOW)

***
Schéma:
M <-> S <-> MQTT