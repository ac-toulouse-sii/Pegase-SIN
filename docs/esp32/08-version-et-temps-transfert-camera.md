# 08 : Les deux versions de la caméra (OV3660 et GC2145)

La carte DFR1154 est vendue avec deux capteurs différents, sous la même référence. **Le même
programme fonctionne avec les deux** : il reconnaît le capteur au démarrage.

| | OV3660 | GC2145 |
|---|---|---|
| Repère | nappe **orange**, marquée `OV3660` | nappe **noire**, marquée `RHYX-M21-45` |
| Définition maximale | 2048×1536 | 1600×1200 |
| Compression JPEG | par la caméra | par l'ESP32, donc plus lent |
| Taille des photos, YOLO | 800×600 | 640×480 |
| Taille des photos, Edge Impulse | 640×480 | 640×480 |
| Temps pour une photo | **0,1 à 0,3 s** | **0,5 à 0,6 s** |
| Image | bonne | bonne, un peu plus contrastée |

Avec le GC2145, le moniteur série affiche « passage en RGB565 » : c'est normal. La PSRAM doit
être activée dans `platformio.ini` (`-DBOARD_HAS_PSRAM` et `memory_type = qio_opi`), sinon la
caméra ne démarre pas (erreur `0xffffffff`).

## Tester la vitesse dans le terminal

Remplacer `IP` par l'adresse de la caméra. Fermer la vidéo, arrêter `ia.py` et attendre
30 secondes après le démarrage : les premières photos sont plus lentes.

### Le Wi-Fi

```bash
ping -c 20 IP        # Linux, Raspberry
ping -n 20 IP        # Windows
```

Moyenne sous 50 ms : bon. Au-dessus de 150 ms : mauvais, rapprocher la carte.

### Le temps d'une photo

```bash
curl -s -o photo.jpg -w "debut %{time_starttransfer} s | total %{time_total} s\n" http://IP/capture
```

- `debut` : prendre et compresser la photo
- `total` : temps complet, avec l'envoi par le Wi-Fi

Refaire la mesure 5 fois. Sous Windows (PowerShell), écrire `curl.exe` au lieu de `curl`. Pour
Edge Impulse, utiliser `http://IP/` au lieu de `http://IP/capture`.

### La taille de la photo

```bash
file photo.jpg       # Linux, Raspberry
```

Sous Windows : clic droit sur `photo.jpg`, **Propriétés**, onglet **Détails**.

## Liens

- Wiki DFRobot : https://wiki.dfrobot.com/dfr1154/
- Code DFRobot : https://github.com/DFRobot/DFR1154_Examples
