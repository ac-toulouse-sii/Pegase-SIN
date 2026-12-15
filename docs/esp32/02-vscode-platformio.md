# 02 : Programmer l'ESP32 avec VS Code et PlatformIO

PlatformIO est une extension de VS Code qui remplace l'IDE Arduino : elle télécharge toute seule la carte, le compilateur et les bibliothèques indiqués dans `platformio.ini`.

Les étapes, dans l'ordre : installer PlatformIO, découvrir l'organisation d'un projet, télécharger le projet complet depuis GitHub, puis le téléverser sur la carte.

## 1. Avant de commencer (Windows surtout)

- **Câble USB-C de données** : certains câbles ne font que la charge. Si rien ne se passe au branchement, changer de câble.
- **Dossier du projet** : le placer dans un chemin court, sans espace ni accent (ex. `C:\pegase\esp32`). Éviter le Bureau, OneDrive et Documents s'il est synchronisé.
- **Nom d'utilisateur Windows avec accent ou espace** (ex. `C:\Users\Léo Dupont`) : PlatformIO peut échouer. Voir « En cas de problème ».

## 2. Installer VS Code et PlatformIO (une seule fois)

1. Installer VS Code : https://code.visualstudio.com (sous Windows, cocher « Ajouter à PATH »).
2. Ouvrir VS Code et cliquer sur l'icône **Extensions** (4 carrés, à gauche).
3. Chercher **PlatformIO IDE** et cliquer sur **Installer**.
4. Attendre la fin de l'installation : une notification s'affiche en bas à droite, cela prend plusieurs minutes. Ne pas fermer VS Code pendant ce temps.
5. Redémarrer VS Code quand il le demande.
6. Vérifier qu'une icône **tête de fourmi** apparaît dans la barre de gauche : PlatformIO est prêt.

Si la tête de fourmi n'apparaît pas, fermer complètement VS Code, le rouvrir et attendre encore quelques minutes.

## 3. Comprendre l'organisation d'un projet PlatformIO

Un projet PlatformIO est toujours rangé de la même façon. Voici à quoi ressemble un projet vide dans l'explorateur de VS Code :

```
mon_projet/
├── platformio.ini      ← la configuration du projet
├── src/
│   └── main.cpp        ← le programme
├── include/            ← fichiers .h (en-têtes)
├── lib/                ← bibliothèques propres au projet
├── test/               ← tests (pas utilisé ici)
└── .pio/               ← créé automatiquement à la compilation
```

| Élément | Rôle |
| --- | --- |
| `platformio.ini` | Indique la carte, la vitesse du port série et les bibliothèques à télécharger. C'est lui qui fait d'un dossier un projet PlatformIO. |
| `src/main.cpp` | Le programme. Il remplace le fichier `.ino` de l'IDE Arduino (on y retrouve `setup()` et `loop()`). |
| `include/` et `lib/` | Fichiers complémentaires du projet. Ils peuvent être vides. |
| `.pio/` | Fichiers compilés. Ne pas y toucher : on peut le supprimer, il se recrée tout seul. |

**À retenir** : le dossier à ouvrir dans VS Code est toujours celui qui contient directement `platformio.ini`.

## 4. Télécharger le projet complet depuis GitHub

Le projet de la caméra est déjà prêt sur GitHub, avec la même organisation que ci-dessus. Il suffit de le télécharger en entier.

1. Ouvrir l'adresse du dépôt GitHub donnée par le professeur : **[adresse du dépôt à compléter]**.
2. Cliquer sur le bouton vert **Code**, puis sur **Download ZIP**.
3. Ouvrir le dossier Téléchargements, faire un clic droit sur le fichier ZIP, puis **Extraire tout**. Ne pas travailler directement dans le ZIP.
4. Déplacer le dossier extrait dans un chemin court, sans espace ni accent, par exemple `C:\pegase\esp32`.
5. Vérifier que `platformio.ini` et `src/` sont **directement** dans ce dossier.

**Piège fréquent** : l'extraction crée parfois un dossier dans un dossier (`esp32-main\esp32-main\platformio.ini`). Dans ce cas, c'est le dossier du dessous qu'il faut garder et ouvrir.

Si Git est installé, on peut aussi récupérer le projet en ligne de commande : `git clone [adresse du dépôt]`.

## 5. Ouvrir le projet dans VS Code

1. **Fichier**, **Ouvrir le dossier**, choisir le dossier qui contient `platformio.ini` (pas le dossier au-dessus, pas `src/`).
2. Attendre que PlatformIO télécharge la carte, le framework Arduino et les bibliothèques. La première fois, c'est long : attendre que la barre du bas ne tourne plus.

> Ne pas modifier `platformio.ini` : la carte et la PSRAM y sont déjà configurées.

## 6. Brancher la carte

1. Brancher l'ESP32 en USB-C.
2. Vérifier qu'elle est reconnue :
    - **Windows** : ouvrir le Gestionnaire de périphériques, section **Ports (COM et LPT)** : une ligne « Périphérique série USB (COM5) » ou similaire apparaît au branchement ;
    - **Mac / Linux** : dans PlatformIO, ouvrir **Devices** : un port `/dev/cu.usbmodem…` ou `/dev/ttyACM0` apparaît.
3. Si plusieurs ports COM apparaissent, débrancher la carte : celui qui disparaît est le bon. Les ports Bluetooth et COM1 ne sont pas la carte.
4. Si rien n'apparaît : changer de câble, changer de port USB (éviter les hubs), puis essayer le mode téléchargement (voir « En cas de problème »).

## 7. À modifier avant de téléverser

- Le Wi-Fi (nom et mot de passe du réseau) : dans `main.cpp` pour le projet YOLO, dans
  `http_wifi.cpp` pour le projet Edge Impulse.
- Pour le code Edge Impulse uniquement : l'adresse du Raspberry dans `http.begin(...)`.

## 8. Compiler, téléverser, observer

Boutons de la barre bleue en bas de VS Code :

| Bouton | Rôle |
| --- | --- |
| Build (coche) | compiler le code |
| Upload (flèche) | envoyer le code sur l'ESP32 |
| Serial Monitor (prise) | afficher les messages de l'ESP32 (IP de la caméra, détections) |

1. **Fermer le Serial Monitor** s'il est ouvert (icône poubelle du terminal) : sinon le port est occupé et l'envoi échoue.
2. Cliquer sur **Upload** et attendre le message `SUCCESS`.
3. **Débrancher la carte, attendre 5 secondes, la rebrancher** : la caméra a besoin d'un vrai redémarrage.
4. Ouvrir le Serial Monitor, puis appuyer sur **RESET** pour afficher les premiers messages (dont l'adresse IP).

> Cette carte utilise l'USB intégré à l'ESP32-S3 : sous Windows, le numéro de port COM peut changer après un envoi. C'est normal.

## 9. En cas de problème

| Symptôme | Solution |
| --- | --- |
| L'envoi a marché une fois, puis plus jamais | Fermer le Serial Monitor. Puis mode téléchargement : maintenir **BOOT**, appuyer sur **RESET**, relâcher **BOOT**, relancer l'envoi. Après l'envoi, débrancher et rebrancher la carte. |
| Envoi impossible (« Failed to connect », « No serial data ») | Maintenir **BOOT**, appuyer sur **RESET**, relâcher **BOOT**, relancer l'envoi. Après l'envoi, débrancher et rebrancher la carte. |
| « The port is busy or doesn't exist », « Access denied » | Fermer le Serial Monitor, l'IDE Arduino ou tout autre logiciel qui utilise le port. Vérifier le numéro de port (il a pu changer), puis relancer. |
| Port COM absent (Windows) | Changer de câble ou de port USB. Débrancher puis rebrancher en maintenant **BOOT**. |
| Erreur 500 dans le navigateur | Débrancher la carte 5 secondes puis la rebrancher (la caméra est bloquée). Regarder le Serial Monitor pour lire le message d'erreur. |
| Erreurs à la compilation (fichiers introuvables, chemins coupés) | Déplacer le projet dans un chemin court, sans espace ni accent (ex. `C:\pegase\esp32`). |
| `platformio.ini` introuvable, boutons absents en bas | Le mauvais dossier est ouvert : ouvrir celui qui contient directement `platformio.ini` (voir partie 4, piège fréquent). |
| Nom d'utilisateur Windows avec accent | Créer la variable d'environnement Windows `PLATFORMIO_CORE_DIR` avec la valeur `C:\.platformio`, puis redémarrer VS Code (PlatformIO se réinstalle dans ce dossier). |
| Serial Monitor illisible (caractères étranges) | Vérifier que `monitor_speed` dans `platformio.ini` correspond au `Serial.begin(...)` du code. |
| Compilation bloquée par l'antivirus | Ajouter le dossier du projet et le dossier `.platformio` aux exceptions de l'antivirus. |

## Remarque : bibliothèques téléchargées depuis GitHub

Une bibliothèque indiquée par une adresse GitHub dans `lib_deps` (`https://github.com/...`) oblige PlatformIO à utiliser le programme Git. Sous Windows, s'il n'est pas installé, la compilation échoue. Solutions :

- retirer les bibliothèques inutiles de `platformio.ini` (c'était le cas de DFRobot_SHT3x, retirée du projet caméra) ;
- sinon, installer Git pour Windows (https://git-scm.com) et redémarrer VS Code.
