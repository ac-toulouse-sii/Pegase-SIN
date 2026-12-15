# 03 : Firmware caméra (architecture YOLO)

Ce programme tourne sur la caméra et fournit les photos au Raspberry Pi, où `ia.py` fait la
détection YOLO. Il fonctionne avec les deux capteurs, OV3660 et GC2145
(voir la [fiche 08](08-versions-camera.md)).

- **Projet** : dossier `Camera-http-server`, à ouvrir avec PlatformIO (fiche 02).
- **Wi-Fi** : écrit en dur dans `main.cpp` (`PEGASE` / `PEGASE123456`).
- **`platformio.ini`** : ne pas le modifier.

## Mise en route

1. Ouvrir `Camera-http-server` dans VS Code, puis **Upload**.
2. Débrancher la carte 5 secondes, la rebrancher.
3. Ouvrir le **Serial Monitor**, appuyer sur **RESET**.
4. Vérifier `Camera detectee : …`, puis lire l'adresse IP.
5. Ouvrir `http://IP/capture` : une photo doit s'afficher.

## Adresses

| Adresse | Rôle |
|---|---|
| `http://IP/capture` | une photo, **utilisée par `ia.py`** |
| `http://IP:81/stream` | vidéo en direct (un seul client à la fois) |
| `http://IP/` | page de réglage |

## En cas de problème

| Symptôme | Solution |
|---|---|
| Erreur `0x106` sans « passage en RGB565 » | Ancien programme sur la carte : refaire **Upload**. |
| Erreur `0xffffffff` | PSRAM non activée : vérifier `platformio.ini` (fiche 08). |
| Pas d'adresse IP | Vérifier le nom et le mot de passe du Wi-Fi (**2,4 GHz** uniquement). |
| Rien dans le moniteur | Appuyer sur **RESET** après l'avoir ouvert. |
| Page inaccessible | Mettre le PC sur le même réseau que la caméra. |
| Photos lentes | Fermer la vidéo, rapprocher la carte, faire les tests de la fiche 08. |

## Sources

- Wiki DFRobot : https://wiki.dfrobot.com/dfr1154/
- Code d'origine, dossier « 5.3 CameraWebServer » : https://github.com/DFRobot/DFR1154_Examples
- Tutoriel PlatformIO : https://wiki.dfrobot.com/tutorial/22588
