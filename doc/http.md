# Envoi HTTP (JSON)

En plus (ou à la place) de MQTT, le module peut envoyer toutes les données TIC en un seul `POST` JSON vers une URL HTTP.

## Configuration

Portail de configuration, champ **URL HTTP pour envoi JSON** (vide = désactivé). Exemple, webhook Home Assistant :

`http://192.168.1.2:8123/api/webhook/<id_du_webhook>`

- HTTP simple uniquement (pas de HTTPS : trop gourmand en RAM sur l'ESP-01) : une URL en `https://` désactive l'envoi. Sans `http://`, il est ajouté. Préférer une adresse IP (pas de résolution DNS).
- L'envoi ne bloque jamais la réception de la téléinfo : connexion limitée à 300 ms, la réponse du serveur est lue plus tard (abandonnée après 2 s). Après un échec de connexion, la période double à chaque tentative (10 s, 20 s, 40 s… 5 min max) et revient à la normale dès qu'une connexion réussit.
- MQTT et HTTP sont indépendants : serveur MQTT vide = MQTT désactivé, URL vide = HTTP désactivé.
- Période d'envoi : celle de « Délai entre envoi données », au minimum 10 s (y compris en temps réel). L'URL fait 79 caractères au maximum.

## Format

`Content-Type: application/json`. Une clé par label TIC ; les valeurs numériques sont envoyées sans guillemets (zéros de tête retirés), les autres en texte. Les identifiants `ADCO`, `ADSC` et `PRM` restent toujours du texte.

```json
{"id":"teleinfokit-xxxxxx","ADSC":"012345678901","SINSTS":1250,"EAST":12345678,"NGTF":"H PLEINE/CREUSE"}
```

Dans Home Assistant, un déclencheur webhook donne par exemple `{{ trigger.json.SINSTS }}`.
