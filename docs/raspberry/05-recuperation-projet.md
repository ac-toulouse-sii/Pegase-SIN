# 05 : Récupération du projet

Le projet est stocké sur **GitHub**, un site qui héberge du code. On va en faire une copie sur le Raspberry avec **git** (installé à la fiche 02). Cette copie s'appelle un **clone**.

## Se déplacer dans les dossiers (rappel)

| Commande | Effet |
|---|---|
| `pwd` | Affiche le dossier où l'on se trouve |
| `ls` | Liste le contenu du dossier |
| `cd nom-du-dossier` | **Entre** dans un dossier |
| `cd ..` | **Sort** du dossier (remonte d'un niveau) |
| `cd ~` ou `cd` | Revient au dossier personnel, d'où que l'on soit |

## Trouver l'adresse du dépôt

L'adresse du projet est :

```
https://github.com/ac-toulouse-sii/Pegase-SIN.git
```

Pour la retrouver soi-même : ouvrir la page du projet sur GitHub, cliquer sur le bouton vert **Code**, onglet **HTTPS**, puis copier l'adresse affichée.

## Cloner le dépôt

```bash
cd ~
git clone https://github.com/ac-toulouse-sii/Pegase-SIN.git
cd Pegase-SIN
```

`git clone` crée un dossier **`Pegase-SIN`** qui contient tout le projet. La dernière commande entre dedans.

## Vérifier le contenu

```bash
tree -L 1
```

```
.
├── Camera-http-server
├── docs
├── EdgeImpule-esp32-Pegase
├── esp32-IA-architecture
├── rasp-IA-architecture
└── README.md
```

| Élément | Ce qu'il contient | Où ça tourne |
|---|---|---|
| `docs` | Les fiches d'aide, comme celle-ci | À lire |
| `README.md` | La présentation du projet (le texte affiché en page d'accueil sur GitHub) | À lire |
| `EdgeImpule-esp32-Pegase` | Le code de l'ESP32 qui fait lui-même la détection (modèle Edge Impulse) | Sur l'**ESP32**, téléversé depuis VS Code |
| `Camera-http-server` | Le code de l'ESP32 qui sert seulement de caméra (photos et flux vidéo) | Sur l'**ESP32**, téléversé depuis VS Code |
| `esp32-IA-architecture` | Les programmes qui reçoivent les détections de l'ESP32 et les envoient au serveur | Sur le **Raspberry**, avec Docker |
| `rasp-IA-architecture` | Les programmes qui récupèrent les photos et font la détection avec YOLO | Sur le **Raspberry**, avec Docker |

Le projet propose deux architectures :

- **Architecture 1, IA sur l'ESP32** : `EdgeImpule-esp32-Pegase` dans l'ESP32, plus `esp32-IA-architecture` sur le Raspberry.
- **Architecture 2, IA sur le Raspberry** : `Camera-http-server` dans l'ESP32, plus `rasp-IA-architecture` sur le Raspberry.

## Pourquoi GitHub, VS Code et le terminal n'affichent pas la même chose ?

- **GitHub** affiche le `README.md` mis en forme (titres, images) sous la liste des fichiers.
- **Les fichiers cachés** : un nom qui commence par un point (`.gitignore`, `.env.exemple`) est **caché**. VS Code les montre, mais `ls` et `tree` non. Pour les voir dans le terminal :

```bash
ls -a
tree -a -L 1
```

- **Le dossier `.git`** n'apparaît que dans la copie locale : c'est là que git range l'historique du projet. Il ne faut pas y toucher.

Le contenu est bien le même : seule la manière de l'afficher change.
