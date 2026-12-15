# 07 : Accès depuis le navigateur

Le PC ou le téléphone doit être connecté au **même réseau** que le Raspberry et la caméra.

## Adresses

| Ce qu'on veut voir | Adresse |
|---|---|
| **Modèle Edge Impulse** : photo en direct | `http://IP_CAMERA/` |
| **Modèle Edge Impulse** : image vue par le modèle | `http://IP_CAMERA/ai` |
| **Modèle YOLO** : réglages de la caméra | `http://IP_CAMERA/` |
| **Modèle YOLO** : une photo | `http://IP_CAMERA/capture` |
| **Modèle YOLO** : flux vidéo | `http://IP_CAMERA:81/stream` |
| **Modèle YOLO** : image annotée | `http://IP_RASPBERRY:5001` |

## Trouver les adresses

| | Hotspot PEGASE | Réseau domestique (exemple) | Où la lire |
|---|---|---|---|
| Box | aucune | `192.168.0.1` ou `192.168.1.1` | réglages Wi-Fi du PC (« passerelle » ou « routeur ») |
| Raspberry | `10.42.0.1` | `192.168.0.25` | `hostname -I` sur le Raspberry |
| Caméra | `10.42.0.xxx` | `192.168.0.42` | moniteur série, appuyer sur **RESET**, lire la ligne `IP` |

Sur un réseau domestique, les trois premiers nombres sont en général les mêmes pour tous les
appareils (ici `192.168.0`), seul le dernier change. `192.168.0.1` est le plus souvent la box,
**pas la caméra**.

Avec les adresses de l'exemple :

| Ce qu'on veut voir | Adresse |
|---|---|
| Photo, modèle YOLO | `http://192.168.0.42/capture` |
| Photo, modèle Edge Impulse | `http://192.168.0.42/` |
| Image annotée par YOLO | `http://192.168.0.25:5001` |

En changeant de réseau, modifier aussi :

- le **Wi-Fi** dans le programme de la caméra ;
- modèle YOLO : l'adresse de la caméra, `IP_ESP32` dans `ia.py` ;
- modèle Edge Impulse : l'adresse du Raspberry, `http.begin(...)` dans `http_wifi.cpp`.

Depuis le Raspberry en hotspot, liste des appareils connectés :
```bash
ip neigh show dev wlan0
```

## Ça ne s'affiche pas

- Mauvais réseau : vérifier le Wi-Fi du PC.
- Flux vidéo bloqué : un seul client à la fois, fermer les autres onglets.
- Caméra qui vient de démarrer : attendre environ 30 secondes, les premières photos sont lentes.
- Page ou photo lente : faire les tests de la fiche [08 : Les deux versions de la caméra](08-versions-camera.md).

Détails : [06 : Accès aux images de la caméra](06-acces-camera-esp32.md) et [Accès à l'image annotée](../raspberry/14-acces-image-annotee.md)






