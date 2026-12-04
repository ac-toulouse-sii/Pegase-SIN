# Comprendre : Docker et les conteneurs

## Pourquoi Docker ?

- **Faire tourner plusieurs programmes** sans qu'ils se gênent, même s'ils ont besoin de versions différentes des mêmes bibliothèques.
- **Garder la machine propre** : on supprime un conteneur et il ne reste aucune trace sur le système.
- **Déployer partout** : le même projet se lance de la même façon sur n'importe quel Raspberry ou ordinateur.

## Le conteneur

Docker enferme un programme **avec tout ce dont il a besoin** dans une boîte isolée : le **conteneur**. Comme un conteneur maritime, il se transporte et s'utilise de la même façon partout.

Contrairement à une machine virtuelle, qui simule un ordinateur complet, un conteneur **partage le noyau Linux** de la machine. Il est donc très léger et démarre en quelques secondes.

| Mot | Ce que c'est |
|---|---|
| **Image** | Le modèle figé d'un système, téléchargé depuis Docker Hub (le magasin d'images) |
| **Conteneur** | Une image en train de tourner |

## Étape 1 : un premier conteneur, à la main

Lancer un mini système Linux **Alpine** et entrer dedans :

```bash
docker run -it --rm alpine sh
```

| Partie | Signification |
|---|---|
| `docker run` | Crée et lance un conteneur |
| `-it` | Mode interactif : on peut taper des commandes dedans |
| `--rm` | Le conteneur est supprimé quand on en sort |
| `alpine` | L'image utilisée (téléchargée automatiquement la première fois) |
| `sh` | La commande lancée dans le conteneur : un shell |

Une fois à l'intérieur, on explore comme sur n'importe quel Linux :

```bash
cat /etc/os-release     # quelle distribution ?
ls /                    # l'arborescence du conteneur
uname -r                # la version du noyau : la même que celle du Raspberry !
exit                    # sortir
```

Essayer d'autres distributions de la même façon :

```bash
docker run -it --rm debian bash
docker run -it --rm kalilinux/kali-rolling bash
```

### Avec ou sans `--rm` ?

**Sans `--rm`**, le conteneur arrêté reste sur la machine :

```bash
docker run -it --name test alpine sh    # --name donne un nom au conteneur
exit
docker ps                               # rien : aucun conteneur EN COURS
docker ps -a                            # "test" apparaît, avec l'état Exited (arrêté)
docker rm test                          # il faut le supprimer à la main
```

**Avec `--rm`**, il est supprimé automatiquement en sortant :

```bash
docker run -it --rm --name test alpine sh
exit
docker ps -a                            # "test" n'existe plus
```

Sans `--rm`, chaque essai laisse un conteneur arrêté : ils s'accumulent et prennent de la place.

### Voir ce qui existe et faire le ménage

| Commande | Ce qu'elle affiche ou fait |
|---|---|
| `docker ps` | Les conteneurs **en cours** d'exécution |
| `docker ps -a` | **Tous** les conteneurs, y compris arrêtés |
| `docker images` | Les images téléchargées |
| `docker rm <nom>` | Supprime un conteneur arrêté |
| `docker rmi <image>` | Supprime une image (ex. `docker rmi alpine debian`) |

Dans `docker ps`, la colonne **STATUS** indique l'état (`Up` = en marche, `Exited` = arrêté) et **NAMES** le nom du conteneur.

## Étape 2 : Dockerfile et Docker Compose, pour aller plus vite

C'est **le même principe**, mais automatisé pour le développeur.

**Le Dockerfile** est la **recette** d'une image personnalisée : on part d'une image existante et on y ajoute son programme.

```dockerfile
FROM python:3.12-slim              # image de départ
WORKDIR /app                       # dossier de travail
COPY requirements.txt .
RUN pip install -r requirements.txt   # installer les bibliothèques
COPY ia.py .
CMD ["python", "ia.py"]            # ce que le conteneur lance au démarrage
```

**Docker Compose** évite de taper de longues commandes `docker build` et `docker run` à chaque fois. Toutes les options sont écrites une fois pour toutes dans `docker-compose.yml`, et une seule commande lance tout.

### Exemple à recopier : un conteneur « Bonjour »

Un mini-projet pour tester, sans rapport avec PEGASE. Créer un dossier `bonjour` contenant trois fichiers.

`bonjour.py`, le programme :

```python
import time

compteur = 0

while True:
    compteur = compteur + 1

    message = "Bonjour depuis le conteneur ! Message numéro " + str(compteur)

    # flush=True : affiche le message tout de suite (sinon Docker le garde en attente)
    print(message, flush=True)

    # attendre 2 secondes avant le message suivant
    time.sleep(2)
```

`Dockerfile`, la recette :

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY bonjour.py .
CMD ["python", "bonjour.py"]
```

`docker-compose.yml`, le lancement :

```yaml
services:
  bonjour:
    build: .
    container_name: bonjour
```

Puis, dans le dossier `bonjour` :

```bash
docker compose up --build    # construit l'image et lance : les messages s'affichent (Ctrl+C pour arrêter)
docker compose up -d         # relance en arrière-plan
docker ps                    # "bonjour" est en marche
docker compose logs -f       # voir les messages (Ctrl+C pour quitter l'affichage)
docker compose down          # arrêter et supprimer le conteneur
```

Sans Compose, il aurait fallu taper l'équivalent à la main :

```bash
docker build -t bonjour .
docker run -d --name bonjour bonjour
```

C'est le même principe : Compose écrit ces commandes à votre place. Sur un projet avec cinq conteneurs comme PEGASE, la différence devient énorme.

## Étape 3 : dans le projet PEGASE

Chaque service tourne dans son propre conteneur. Ils échangent des fichiers dans le dossier partagé `data`, grâce au **volume** `./data:/data` (un dossier du Raspberry visible dans le conteneur).

| Conteneur | Rôle | Fichiers dans `data` |
|---|---|---|
| `ia` | Récupère une photo, lance YOLO, dessine les carrés | écrit `derniere-detection.json` et `annotee.jpg` |
| `tri` | Filtre les détections | écrit `buffer.jsonl` et `lcd.json` |
| `envoi` | Envoie les détections au serveur | lit `buffer.jsonl` |
| `lcd` | Affiche sur l'écran | lit `lcd.json` |
| `page` | Sert l'image annotée sur le port 5001 | lit `annotee.jpg` |

Si `lcd` plante, les autres continuent. Si on modifie `tri.py`, on ne reconstruit que le conteneur `tri`.

| Commande (dans le dossier du `docker-compose.yml`) | Ce qu'elle fait |
|---|---|
| `docker compose up -d --build` | Construit les images si besoin et lance tout en arrière-plan |
| `docker compose ps` | État des conteneurs |
| `docker compose logs -f ia` | Messages du conteneur `ia` en direct (Ctrl+C pour quitter) |
| `docker compose restart tri` | Redémarre un seul conteneur |
| `docker compose down` | Arrête et supprime les conteneurs (les fichiers de `data` restent) |

## Pour aller plus loin

- [What is Docker? (documentation officielle, en anglais)](https://docs.docker.com/get-started/docker-overview/)
- [Tutoriel Docker en français (IONOS)](https://www.ionos.com/fr-ch/digitalguide/serveur/configuration/tutoriel-docker-installation-et-premiers-pas/)
- [Images Docker officielles de Kali Linux](https://www.kali.org/docs/containers/official-kalilinux-docker-images/)
