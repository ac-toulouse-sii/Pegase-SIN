# 09 : Obtenir le modèle YOLO (yolo11s.onnx)

> ##  LES 4 MODÈLES SONT DÉJÀ FOURNIS
>
> **Les modèles `.onnx` sont déjà présents dans `rasp-IA-architecture/IA/`. Vous n'avez rien à faire pour lancer le projet.**
>
> Cette manipulation sert **uniquement** à récupérer le dernier modèle publié par Ultralytics. Elle est utile à connaître, mais **pas nécessaire**.

## Documentation officielle

https://docs.ultralytics.com/modes/export/

## 1. Installer Ultralytics (dans un environnement virtuel)

```bash
python3 -m venv yolo-export
source yolo-export/bin/activate
pip install ultralytics
```

## 2. Exporter le modèle en ONNX

```bash
python3 -c "from ultralytics import YOLO; YOLO('yolo11s.pt').export(format='onnx')"
```

Cette commande télécharge automatiquement `yolo11s.pt` (le modèle pré-entraîné sur le jeu de données COCO) s'il n'est pas déjà présent, puis génère `yolo11s.onnx` dans le dossier courant.

Copiez ensuite le fichier dans `rasp-IA-architecture/IA/`.

## 3. Nettoyer

```bash
deactivate
rm -rf yolo-export
```

## Les différentes tailles disponibles

| Modèle | Taille | Vitesse | Précision |
|---|---|---|---|
| `yolo11n.pt` | nano | la plus rapide | la moins précise |
| `yolo11s.pt` | small | rapide | correcte (**utilisé dans ce projet**) |
| `yolo11m.pt` | medium | moyenne | bonne |
| `yolo11l.pt` | large | lente | très bonne |
| `yolo11x.pt` | extra-large | la plus lente | la plus précise |

Pour changer de taille, remplacez `yolo11s.pt` par la variante voulue dans la commande d'export.

## Utiliser un autre fichier exporté

Une fois le fichier `.onnx` copié dans `rasp-IA-architecture/IA/`, mettez à jour le nom du fichier chargé dans `ia.py` si vous changez de taille :

```python
session = ort.InferenceSession("yolo11s.onnx")
```
