## Guide d'installation pas à pas

Toute la documentation est dans `docs/`. Commencer par la fiche d'arrêt, puis suivre les fiches du Raspberry dans l'ordre.

### Général

1. [Architecture du projet](docs/01-architecture-du-projet.md)
2. [Alternative non développée : Teachable Machine](docs/02-alternative-ia.md)

### Raspberry Pi

0. [Arrêt du Raspberry Pi (à lire en premier)](docs/raspberry/00-arret-raspberry.md)
1. [Déploiement de Raspberry Pi OS avec Raspberry Pi Imager](docs/raspberry/01-raspberry-pi-imager.md)
2. [Mises à jour et utilitaires](docs/raspberry/02-mises-a-jour-utilitaires.md)
3. [Accès à distance avec Tailscale](docs/raspberry/03-tailscale.md)
4. [Installation de Docker](docs/raspberry/04-docker.md)
5. [Récupération du projet](docs/raspberry/05-recuperation-projet.md)
6. [Configuration (fichier .env)](docs/raspberry/06-configuration-env.md)
7. [Dockerfiles et dépendances](docs/raspberry/07-dockerfile-et-dependances.md)
8. [Qu'est-ce que YOLO ?](docs/raspberry/08-detection-yolo.md)
9. [Obtenir le modèle YOLO](docs/raspberry/09-yolo-ultralytics.md)
10. [Code Python, ia.py et tri.py](docs/raspberry/10-code-python-yolo.md)
11. [Code Python, réception des détections Edge Impulse](docs/raspberry/11-code-python-edge-impulse.md)
12. [Réseau et hotspot](docs/raspberry/12-reseau-et-hotspot.md)
13. [Commandes docker compose](docs/raspberry/13-commandes-docker-compose.md)
14. [Accès à l'image annotée YOLO](docs/raspberry/14-acces-image-annotee.md)

### ESP32

1. [Module caméra IA](docs/esp32/01-module-camera-ai.md)
2. [Programmer l'ESP32 avec VS Code et PlatformIO](docs/esp32/02-vscode-platformio.md)
3. [Accès depuis le navigateur](docs/esp32/02-acces-navigateur.md)
4. [Firmware ESP32-CAM, streaming vidéo (architecture YOLO)](docs/esp32/03-firmware-stream-yolo.md)
5. [Edge Impulse](docs/esp32/04-edge-impulse.md)
6. [Code Arduino, ESP32-S3 (Edge Impulse)](docs/esp32/05-code-arduino-esp32-ia.md)
7. [Accès aux images de la caméra](docs/esp32/06-acces-camera-esp32.md)

### Fiches méthodes : comprendre ce qu'on fait

1. [Linux et les systèmes d'exploitation](docs/comprendre/01-linux-sytem-OS.md)
2. [GameShell, apprendre le terminal en jouant](docs/comprendre/02-gameShell.md)
3. [Les mises à jour, APT et sudo](docs/comprendre/03-mises-a-jour-apt-sudo.md)
4. [Tailscale et les VPN](docs/comprendre/04-VPN-tailscale.md)
5. [Docker et les conteneurs](docs/comprendre/05-docker.md)
6. [Travailler sur le Raspberry avec VS Code (Remote SSH)](docs/comprendre/06-VScode-remote-ssh.md)
7. [Travailler à plusieurs sur un même Raspberry](docs/comprendre/07-travailler-a-plusieurs.md)
8. [Les droits sous Linux et la commande chmod](docs/comprendre/08-droits-linux-chmod.md)
9. [Le shell, le fichier .bashrc et zsh](docs/comprendre/09-shell-bashrc-VS-zshrc.md)
10. [Passer à zsh avec Oh My Zsh et Powerlevel10k](docs/comprendre/10-oh-my-zsh-Power-level-10k.md)
