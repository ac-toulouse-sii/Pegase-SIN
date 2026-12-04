# 10 : Code Python, `ia.py` et `tri.py` (rasp-IA-architecture)

Dans cette architecture, l'ESP32 sert seulement de caméra. Le Raspberry récupère les photos, fait la détection avec YOLO, puis trie les résultats. Deux programmes Python s'en chargent, chacun dans son conteneur Docker.

## `ia.py` : détecter les objets

Toutes les secondes :

1. il demande **une photo** à la caméra ESP32 (adresse `http://IP_CAMERA/capture`) ;
2. il lance le modèle **YOLO** (`yolo11s.onnx`) sur la photo ;
3. il garde les objets détectés avec une confiance d'au moins **0,5** (50 %) et supprime les doublons (plusieurs carrés sur le même objet) ;
4. il écrit la liste des objets dans `data/derniere-detection.json` ;
5. il enregistre la photo avec les **carrés verts** autour des objets dans `data/annotee.jpg`, visible dans le navigateur (fiche 14).

**Pourquoi une photo par seconde, et pas le flux vidéo ?** Le Raspberry met environ une seconde à analyser une image. Avec le flux vidéo, les images s'accumuleraient : il analyserait des images de plus en plus anciennes, chaufferait et finirait par décrocher.

### Réglages en haut de `ia.py`

| Réglage | Rôle | À modifier ? |
|---|---|---|
| `IP_ESP32` | Adresse de la caméra | **Oui**, selon votre réseau |
| `PERIODE` | Temps entre deux analyses (1 seconde) | Si le Raspberry chauffe |
| `SEUIL_CONFIANCE` | Confiance minimale pour garder un objet (0,5) | Pour tester |
| `CLASSES_CIBLES` | Objets à garder, ex. `{"bottle"}` (`None` = tous) | Pour ne détecter que les bouteilles |

Avant de lancer, régler la caméra en **SVGA (800x600)** depuis son interface web : sinon l'image est trop petite pour YOLO.

## `tri.py` : trier les détections

Toutes les 0,1 seconde, il lit `data/derniere-detection.json` et ne garde que les détections :

- avec une confiance d'au moins **0,7** (70 %) ;
- d'un type d'objet autorisé ;
- dont le carré est assez grand (les objets minuscules sont souvent des erreurs).

Il ignore aussi le même objet revu moins d'1 seconde après (**anti-doublon**). Les détections retenues sont ajoutées à `data/buffer.jsonl`, la file d'attente lue par `envoi.py` (fiche 11), et le fichier `data/lcd.json` de l'écran est mis à jour.

## Les deux seuils

`ia.py` garde les objets à partir de **0,5**, et ils apparaissent tous sur l'image annotée. `tri.py` ne transmet au serveur que ceux à partir de **0,7**. Un objet à 0,6 est donc **visible sur l'image, mais pas envoyé** : c'est normal.
