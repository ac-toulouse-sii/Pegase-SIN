# 13 : Commandes docker compose

## Se placer dans le bon dossier

Les commandes `docker compose` se lancent **depuis le dossier qui contient le `docker-compose.yml`** de l'architecture choisie, sinon Docker ne le trouve pas :

    cd ~/Pegase-SIN/rasp-IA-architecture      # architecture 2 : IA sur le Raspberry
    cd ~/Pegase-SIN/esp32-IA-architecture     # architecture 1 : IA sur l'ESP32

**Une seule architecture à la fois** : les deux utilisent le même écran LCD. Avant d'en lancer une, arrêter l'autre avec `docker compose down` dans son dossier.

## Démarrer

    docker compose up --build

Les messages des programmes s'affichent dans le terminal. **Ctrl+C** pour tout arrêter.

Pour lancer en arrière-plan et garder la main sur le terminal :

    docker compose up -d --build

## Surveiller

| Commande | Ce qu'elle fait |
|---|---|
| `docker compose ps` | État des conteneurs (`Up` = en marche) |
| `docker compose logs -f` | Messages de tous les conteneurs en direct (Ctrl+C pour quitter l'affichage) |
| `docker compose logs -f ia` | Messages d'un seul conteneur, ici `ia` |

## Arrêter et relancer

| Commande | Ce qu'elle fait |
|---|---|
| `docker compose down` | Arrête et supprime les conteneurs (les fichiers de `data` restent) |
| `docker compose restart lcd` | Redémarre un seul conteneur, ici `lcd` |
| `docker compose up -d --build` | Après une modification du code : reconstruit et relance ce qui a changé |

## Libérer de l'espace disque

Après plusieurs constructions, les anciennes images s'accumulent
