# 02 : Programmer l'ESP32 avec VS Code et PlatformIO

PlatformIO est une extension de VS Code qui remplace l'IDE Arduino : elle télécharge
toute seule la carte, le compilateur et les bibliothèques indiqués dans `platformio.ini`.

## 1. Avant de commencer (Windows surtout)

- **Câble USB-C de données** : certains câbles ne font que la charge. Si rien ne se
  passe au branchement, changer de câble.
- **Dossier du projet** : le placer dans un chemin **court, sans espace ni accent**
  (ex. `C:\pegase\esp32`). Éviter le Bureau, OneDrive et `Documents` s'il est
  synchronisé.
- **Nom d'utilisateur Windows avec accent ou espace** (ex. `C:\Users\Léo Dupont`) :
  PlatformIO peut échouer. Voir « En cas de problème ».

## 2. Installation (une seule fois)

1. Installer **VS Code** : https://code.visualstudio.com (sous Windows, cocher
   « Ajouter à PATH »).
2. Ouvrir VS Code, cliquer sur l'icône **Extensions** (4 carrés, à gauche), chercher
   **PlatformIO IDE**, cliquer sur **Installer**.
3. Attendre la fin de l'installation (notification en bas à droite, plusieurs
   minutes), puis **redémarrer VS Code** quand il le demande.
4. Vérifier qu'une icône **tête de fourmi** apparaît dans la barre de gauche :
   PlatformIO est prêt.

## 3. Ouvrir le projet

1. **Fichier**, **Ouvrir le dossier**, choisir le dossier qui contient
   `platformio.ini` (pas le dossier au-dessus, pas `src/`).
2. Attendre que PlatformIO télécharge la carte, le framework Arduino et les
   bibliothèques. La première fois, c'est long : attendre que la barre du bas ne
   tourne plus.

Ne pas modifier `platformio.ini` : la carte et la PSRAM y sont déjà configurées.

## 4. Brancher la carte

1. Brancher l'ESP32 en USB-C.
2. Vérifier qu'elle est reconnue :
   - **Windows** : ouvrir le Gestionnaire de périphériques, section **Ports (COM et
     LPT)** : une ligne « Périphérique série USB (COM5) » ou similaire apparaît au
     branchement ;
   - **Mac / Linux** : dans PlatformIO, ouvrir **Devices** : un port
     `/dev/cu.usbmodem…` ou `/dev/ttyACM0` apparaît.
3. Si rien n'apparaît : changer de câble, changer de port USB (éviter les hubs), puis
   essayer le mode téléchargement (voir « En cas de problème »).

## 5. Compiler, téléverser, observer

Boutons de la barre bleue en bas de VS Code :

| Bouton | Rôle |
|---|---|
| Build (coche) | compiler le code |
| Upload (flèche) | envoyer le code sur l'ESP32 |
| Serial Monitor (prise) | afficher les messages de l'ESP32 (IP de la caméra, détections) |

Après l'envoi, ouvrir le **Serial Monitor**, puis appuyer sur **RESET** pour afficher
les premiers messages (dont l'adresse IP).

## 6. À modifier avant de téléverser

- Le **Wi-Fi** : `WiFi.begin(...)` (nom et mot de passe du réseau).
- Pour le code **Edge Impulse** uniquement : l'**adresse du Raspberry** dans
  `http.begin(...)`.

## 7. En cas de problème

| Symptôme | Solution |
|---|---|
| **Envoi impossible** (« Failed to connect », « No serial data ») | Maintenir **BOOT**, appuyer sur **RESET**, relâcher **BOOT**, relancer l'envoi. Après l'envoi, appuyer sur **RESET**. |
| **Port COM absent** (Windows) | Changer de câble ou de port USB. Débrancher puis rebrancher en maintenant **BOOT**. |
| **« Access denied » ou port occupé** | Fermer le Serial Monitor, l'IDE Arduino ou tout autre logiciel qui utilise le port, puis relancer. |
| **Erreurs à la compilation** (fichiers introuvables, chemins coupés) | Déplacer le projet dans un chemin court, sans espace ni accent (ex. `C:\pegase\esp32`). |
| **Nom d'utilisateur Windows avec accent** | Créer la variable d'environnement Windows `PLATFORMIO_CORE_DIR` avec la valeur `C:\.platformio`, puis redémarrer VS Code (PlatformIO se réinstalle dans ce dossier). |
| **Serial Monitor illisible** (caractères étranges) | Vérifier que `monitor_speed` dans `platformio.ini` correspond au `Serial.begin(...)` du code. |
| **Compilation bloquée par l'antivirus** | Ajouter le dossier du projet et le dossier `.platformio` aux exceptions de l'antivirus. |

## Remarque : bibliothèques téléchargées depuis GitHub

Une bibliothèque indiquée par une adresse GitHub dans `lib_deps` (`https://github.com/...`)
oblige PlatformIO à utiliser le programme **Git**. Sous Windows, s'il n'est pas installé,
la compilation échoue. Solutions :
- retirer les bibliothèques inutiles de `platformio.ini` (c'était le cas de
  `DFRobot_SHT3x`, retirée du projet caméra) ;
- sinon, installer Git pour Windows (https://git-scm.com) et redémarrer VS Code.
