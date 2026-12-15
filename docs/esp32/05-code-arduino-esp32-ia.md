# 05 : Programme ESP32 avec Edge Impulse (IA embarquée)

La caméra prend une photo, cherche une bouteille elle-même, puis prévient le Raspberry Pi si
elle en trouve une. Le programme fonctionne avec les deux capteurs, OV3660 et GC2145
(voir la [fiche 08](08-versions-camera.md)).

## Le trajet de l'image

| Étape | Taille |
|---|---|
| 1. Photo prise par la caméra | 640×480 |
| 2. Image réduite pour le modèle | **96×96** |
| 3. Résultat du modèle | un score entre 0 et 1 pour chaque objet |
| 4. Score de `Bouteille` supérieur à 0,60 | message envoyé au Raspberry |

Le modèle ne voit que l'image en 96×96 : un objet petit ou éloigné devient difficile à
reconnaître. Pour voir exactement ce qu'il reçoit, ouvrir `http://IP/ai`.

## Ce qu'on peut régler

| Réglage | Où | Effet |
|---|---|---|
| Wi-Fi | `WiFi.begin(...)` dans `http_wifi.cpp` | réseau de la caméra (`PEGASE` par défaut) |
| Adresse du Raspberry | `http.begin(...)` dans `http_wifi.cpp` | `10.42.0.1` en hotspot PEGASE, à changer sur un autre réseau |
| Seuil de détection | `0.60` dans `main.cpp` | plus haut : moins de fausses détections ; plus bas : moins d'oublis |
| Objet recherché | `"Bouteille"` dans `main.cpp` | doit être écrit comme dans Edge Impulse |

### Changer la taille de la photo

Les deux capteurs sont réglés en 640×480. Pour changer, modifier **la taille dans `main.cpp` et
celle du capteur dans `camera.cpp`**, avec les mêmes dimensions :

| Fichier | Ligne à modifier | Pour |
|---|---|---|
| `main.cpp` | `EI_CAMERA_RAW_FRAME_BUFFER_COLS 640` (largeur) et `..._ROWS 480` (hauteur) | les deux capteurs |
| `camera.cpp` | `s->set_framesize(s, FRAMESIZE_VGA);` | OV3660 |
| `camera.cpp` | `config.frame_size = FRAMESIZE_VGA;` (bloc « passage en RGB565 ») | GC2145 |

| Nom dans le code | Taille |
|---|---|
| `FRAMESIZE_QVGA` | 320×240 |
| `FRAMESIZE_VGA` | 640×480 |
| `FRAMESIZE_SVGA` | 800×600 |

Si les tailles sont différentes, l'image est fausse ou la carte plante. Une photo plus grande
ralentit la carte, surtout avec le GC2145, et n'apporte presque rien : le modèle la réduit
toujours en 96×96.

## Voir le résultat

| Adresse | Contenu |
|---|---|
| `http://IP/` | photo de la caméra |
| `http://IP/ai` | image 96×96 vue par le modèle |

Le moniteur série affiche l'adresse IP, les scores et « Bouteille détectée ».

## En cas de problème

| Symptôme | Solution |
|---|---|
| Bouteille mal reconnue | Regarder `/ai`, rapprocher l'objet, améliorer l'éclairage, puis ajuster le seuil. |
| Moins bon avec l'autre capteur | Ajouter des photos prises avec ce capteur dans Edge Impulse et réentraîner le modèle. |
| La carte se fige après une détection | Le Raspberry ne répond pas : vérifier son adresse et le réseau. |
| Erreur `0xffffffff` | PSRAM non activée : vérifier `platformio.ini` (fiche 08). |
| Avertissements « EI_PORTING_ARDUINO redefined » | Sans conséquence si la compilation finit par `SUCCESS`. |
