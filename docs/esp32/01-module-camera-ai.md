# 01 : Module caméra IA (ESP32-S3 CAM AI, DFRobot)

## Rôle dans le projet

Ce module caméra sert dans les deux architectures :

- **IA sur le Raspberry Pi (YOLO)** : il fournit des photos au Pi (demandées par
  `ia.py` sur `/capture`, variable `URL_CAPTURE`) ;
- **IA sur l'ESP32 (Edge Impulse)** : il fait lui-même la détection et n'envoie au Pi
  que le résultat.

## Référence

Module ESP32-S3 CAM AI (DFR1154), DFRobot.

https://www.gotronic.fr/art-module-cam-ai-esp32-s3-47927.htm

## Caractéristiques principales

- Processeur ESP32-S3R8, Wi-Fi 2,4 GHz + Bluetooth 5
- Capteur caméra : **OV3660 ou GC2145 selon le lot** (voir ci-dessous), champ de vision 160°,
  sensibilité infrarouge 940 nm annoncée
- 16 Mo de Flash, 8 Mo de PSRAM
- Alimentation : USB-C (5 V) ou bornier à vis (5 à 12 V)

## Attention : deux versions de la caméra

La même référence (DFR1154) est livrée avec deux capteurs différents :

| | OV3660 | GC2145 |
|---|---|---|
| Repère | module acheté en juillet 2026 | nappe marquée `RHYX-M21-45`, commande d'octobre 2026 |
| JPEG fait par le capteur | oui | **non** |
| Qualité d'image constatée | meilleure | moins bonne |
| Temps pour une photo | 0,1 à 0,3 s | 0,5 à 0,6 s |

**Le même code fonctionne avec les deux** : il reconnaît le capteur au démarrage. Les broches
de la caméra sont identiques. Explications, tests et mesures : [08 : Les deux versions de la caméra](08-versions-camera.md).

## Liens

- Wiki DFRobot : https://wiki.dfrobot.com/dfr1154/
- Exemples de code DFRobot : https://github.com/DFRobot/DFR1154_Examples
