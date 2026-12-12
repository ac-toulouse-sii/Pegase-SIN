# 08 : Qu'est-ce que YOLO ?

YOLO ("You Only Look Once") est un modèle d'intelligence artificielle de détection d'objets : à partir d'une image, il repère plusieurs objets en une seule passe, avec pour chacun sa position dans l'image, sa classe (ce que c'est) et un score de confiance (à quel point le modèle en est sûr).

Le modèle est pré-entraîné sur un très grand jeu d'images (80 classes d'objets courants : personne, chaise, bouteille, etc.). Il existe en plusieurs tailles, plus le modèle est gros, plus il est précis mais lent : PEGASE utilise la taille "small", un bon compromis vitesse/précision pour tourner sur un Raspberry Pi.

Dans PEGASE, YOLO analyse une photo de la caméra par seconde pour détecter les objets présents (fiche 10).

## Le modèle est déjà fourni

Le fichier du modèle est **déjà présent** dans PEGASE : **il ne faut pas le télécharger**, tout fonctionne directement.

Le téléchargement ne sert qu'à **mettre à jour** le modèle. L'intelligence artificielle évolue très vite : de nouvelles versions de YOLO sortent régulièrement, plus précises ou plus rapides. Mettre à jour permet d'en profiter, mais ce n'est pas nécessaire pour faire fonctionner le projet.

> Retélécharger le modèle sans raison prend du temps et de la place sur la carte SD, pour un résultat identique.

## Comment ça fonctionne en interne

* Pour une image de 640×640, le modèle produit 8400 propositions de détection en une seule passe
* La plupart sont inutiles (bruit, fond)
* Un seuil de confiance élimine les propositions faibles
* Une suppression des doublons fusionne les boîtes qui se chevauchent pour un même objet
* Résultat : quelques détections réelles par image

YOLO ne produit pas d'image : il ne renvoie que des nombres (position, classe, score). C'est le programme `ia.py` qui s'en sert pour dessiner les carrés verts sur la photo.
