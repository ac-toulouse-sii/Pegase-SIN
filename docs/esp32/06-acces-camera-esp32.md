# 06 : Accès aux images de la caméra ESP32

Remplacer `IP` par l'adresse de la caméra (voir en bas de la fiche).

## Architecture ESP32 + IA (Edge Impulse)

| Adresse | Contenu |
|---|---|
| `http://IP/` | photo en direct |
| `http://IP/ai` | image envoyée au modèle Edge Impulse |

Ces adresses fonctionnent avec les deux capteurs. La réponse peut être un peu lente : la carte
répond entre deux analyses du modèle.

## Architecture Raspberry + YOLO (caméra CameraWebServer)

| Adresse | Contenu |
|---|---|
| `http://IP/` | interface de réglage de la caméra |
| `http://IP/capture` | une photo (utilisée par `ia.py`) |
| `http://IP:81/stream` | flux vidéo (un seul client à la fois) |

### Résolution

Elle est réglée automatiquement au démarrage, il n'y a rien à faire avant de lancer YOLO :

| Capteur | Résolution | Menu **Resolution** de la page |
|---|---|---|
| OV3660 | 800×600 (SVGA) | fonctionne, réglage perdu au redémarrage |
| GC2145 | 640×480 (VGA) | sans effet : se change dans le code |

> Avec le GC2145, la page affiche « Toggle OV2640 settings » : c'est normal. C'est la page par
> défaut, et plusieurs réglages n'ont pas d'effet sur ce capteur.

Fermer la page du flux vidéo pendant que `ia.py` tourne : elle ralentit les captures.

## Trouver l'IP de la caméra

- Moniteur série : ouvrir le moniteur, appuyer sur **RESET**, lire la ligne `IP address:`.
- Depuis le Raspberry en hotspot PEGASE :
  ```bash
  ip neigh show dev wlan0
  ```

Tests de vitesse et de Wi-Fi : [08 : Les deux versions de la caméra](08-versions-camera.md).
