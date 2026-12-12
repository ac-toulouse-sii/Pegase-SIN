# 03 : Firmware caméra streaming (architecture YOLO)

## Rôle

Ce firmware tourne sur la caméra et diffuse le flux vidéo utilisé par le Raspberry Pi
pour la détection YOLO (`rasp-IA-architecture`, script `ia.py`).

Projet : dossier `Camera-http-server`, à ouvrir dans VS Code avec PlatformIO
(voir la fiche 02).

## Origine

Exemple standard **CameraWebServer** fourni par Espressif, quasiment pas modifié,
adapté à la carte DFRobot ESP32-S3 CAM AI (DFR1154).

## Configuration (`platformio.ini`)

- Carte : `dfrobot_firebeetle2_esp32s3`.
- Port USB natif utilisé comme port série (moniteur série et envoi par USB-C).
- Aucune bibliothèque à télécharger : le projet n'utilise que le framework Arduino.

Ne pas modifier `platformio.ini`.

## Identifiants Wi-Fi

Codés en dur dans `initWiFi()` : `PEGASE` / `PEGASE123456`.
Pour un autre réseau, modifier ces deux valeurs avant de téléverser.

## Mise en route

1. Ouvrir le dossier `Camera-http-server` dans VS Code.
2. Compiler (**Build**), puis téléverser (**Upload**).
3. Ouvrir le **Serial Monitor**, puis appuyer sur **RESET**.
4. Lire l'adresse IP affichée.
5. Ouvrir `http://IP/` dans un navigateur connecté au même réseau.
6. Régler la résolution sur **SVGA (800x600)** (voir la fiche 06).

## Routes du serveur HTTP

| Route | Rôle |
|---|---|
| `/` | page de contrôle de la caméra (réglage de la résolution) |
| `/capture` | capture une image unique en JPEG |
| `:81/stream` | flux vidéo MJPEG continu (un seul client à la fois) |

## Vérifier que tout fonctionne

La compilation réussie (« SUCCESS ») ne suffit pas : vérifier aussi, dans le moniteur
série, après un appui sur **RESET** :
- aucun message « Camera init failed » ;
- une adresse IP s'affiche ;
- la carte ne redémarre pas en boucle.

## En cas de problème

| Symptôme | Cause probable et solution |
|---|---|
| « Camera init failed » | Broches de la caméra incorrectes ou PSRAM non détectée : vérifier que le code correspond bien à la carte DFR1154. |
| Rien dans le moniteur série | Vérifier la vitesse (`monitor_speed = 115200`) et appuyer sur **RESET** après avoir ouvert le moniteur. |
| Pas d'adresse IP | Vérifier le nom et le mot de passe du Wi-Fi. L'ESP32 ne voit que les réseaux en **2,4 GHz**. |
| La page ne s'ouvre pas | Vérifier que le PC est sur le même réseau. Fermer les autres onglets ouverts sur le flux (un seul client à la fois). |
| Image trop petite pour YOLO | Refaire le réglage **SVGA (800x600)** : il est perdu à chaque redémarrage de la caméra. |

## Sources

- Wiki DFRobot de la carte (DFR1154) : https://wiki.dfrobot.com/dfr1154/
- Exemple CameraWebServer : https://wiki.dfrobot.com/dfr1154/docs/21376
  (code source : dépôt GitHub DFR1154_Examples, dossier « 5.3 CameraWebServer »)
- Tutoriel PlatformIO DFRobot : https://wiki.dfrobot.com/tutorial/22588

Modification par rapport à l'exemple DFRobot : le Wi-Fi n'est pas demandé dans le
moniteur série, il est écrit en dur dans `initWiFi()` (`PEGASE` / `PEGASE123456`).
