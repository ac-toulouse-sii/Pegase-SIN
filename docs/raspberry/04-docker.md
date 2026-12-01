# 04 : Installation de Docker

Docker permet de faire tourner les différents services du projet (détection IA, tri, envoi, affichage LCD) chacun dans son propre conteneur, isolé des autres.

Doc officielle : https://docs.docker.com/engine/install/debian/

## Installer Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
exit
```

Reconnectez-vous en SSH, puis vérifiez :

```bash
docker compose version
docker run --rm hello-world
```

## En cas d'erreur

Si vous aviez déjà installé `docker.io`, supprimez-le puis relancez l'installation :

```bash
sudo apt remove -y docker.io docker-compose docker-buildx
```
