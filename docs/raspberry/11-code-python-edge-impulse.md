# 11 : Réception des détections, code Python (esp32-IA-architecture)

Dans cette architecture, l'IA tourne sur l'ESP32. Le Raspberry **reçoit** les détections, les **affiche** sur l'écran LCD et les **envoie** au serveur. Trois programmes Python s'en chargent, chacun dans son conteneur Docker.

## `reception.py` : recevoir les détections

C'est un petit serveur web écrit avec **Flask** (une bibliothèque Python pour créer des serveurs web), qui écoute sur le **port 5000**.

- Il attend les messages de l'ESP32 à l'adresse `/detection` (une **route**). Chaque message est un JSON du type `{"objet": "bouteille", "score": 0.85}`.
- **Anti-doublon** : si le même objet arrive moins d'1 seconde après le précédent, il est ignoré.
- Chaque détection retenue est ajoutée au fichier `data/buffer.jsonl`, une **file d'attente** des détections à envoyer au serveur.
- Il met à jour `data/lcd.json` pour l'écran : dernier objet, score, adresse de l'émetteur et compteur par type d'objet.
- Il répond toujours `OK` à l'ESP32, même quand une détection est ignorée.

Remarque : comme `reception.py` tourne dans Docker, l'adresse de l'émetteur affichée est celle de Docker (`172.x.x.x`), et non celle de l'ESP32.

## `envoi.py` : envoyer au serveur (code commun aux deux architectures)

- Il lit les trois valeurs du fichier `.env` (fiche 06) : `PEGASE_API_URL`, `PEGASE_API_TOKEN` et `PEGASE_GROUPE`. S'il en manque une, il s'arrête avec un message d'erreur.
- Il lit `data/buffer.jsonl` ligne par ligne et envoie chaque détection au serveur (requête **POST**), avec le jeton dans l'en-tête `Authorization: Bearer`.
- Si le serveur répond **201** (« créé »), la détection est retirée de la file d'attente.
- Sinon (serveur injoignable, pas d'Internet...), elle reste dans la file et sera renvoyée au passage suivant, environ une fois par seconde. Aucune détection n'est perdue.

## `lcd.py` : afficher sur l'écran (code commun aux deux architectures)

- Il pilote l'écran Grove LCD RGB par le bus **I2C**, avec deux adresses : `0x3E` pour le texte et `0x62` pour la couleur du rétroéclairage.
- Au démarrage, il affiche l'adresse IP du Raspberry.
- Ensuite, il lit `data/lcd.json` et alterne entre deux affichages : la dernière détection, puis les compteurs par type d'objet.
