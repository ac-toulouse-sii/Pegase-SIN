# 06 : Travailler sur le Raspberry avec VS Code (Remote SSH)

## À quoi ça sert ?

Avec l'extension **Remote SSH**, VS Code s'ouvre sur votre ordinateur, mais **travaille directement dans le Raspberry** :

- vous voyez et modifiez les fichiers du Raspberry comme s'ils étaient sur votre ordinateur ;
- le terminal de VS Code est celui du Raspberry ;
- plus besoin de `nano` pour modifier un fichier.

## Avant de commencer

La connexion SSH doit déjà marcher dans un terminal (fiche d'installation 01) :

```bash
ssh <utilisateur>@<adresse-ip>
```

Si cette commande ne fonctionne pas, VS Code ne fonctionnera pas non plus.

## 1. Installer VS Code et l'extension

1. Installer **VS Code** sur votre ordinateur : https://code.visualstudio.com
2. Dans VS Code, ouvrir l'onglet **Extensions** (Ctrl+Maj+X).
3. Chercher **Remote - SSH** (éditeur : Microsoft) et cliquer sur **Installer**.

## 2. Se connecter au Raspberry

1. Ouvrir la palette de commandes : **Ctrl+Maj+P** (sur Mac : Cmd+Maj+P).
2. Taper et choisir **Remote-SSH: Connect to Host...**
3. Taper simplement **l'adresse IP** du Raspberry, puis **Entrée** (exemple : `100.64.12.34`).

   Le Raspberry a **deux adresses IP** :

   | Adresse | Exemple | Quand l'utiliser | La trouver (sur le Raspberry) |
   |---|---|---|---|
   | **Tailscale** | `100.64.12.34` | **Partout** : à la maison, au lycée, à distance | `tailscale status` |
   | **Locale** | `192.168.1.63` | Seulement sur **le même réseau** que le Raspberry (même box, même Wi-Fi) | `hostname -I` |

   Dans le doute, prenez l'adresse **Tailscale** : elle fonctionne dans tous les cas.
4. Si VS Code demande le système, choisir **Linux**, puis taper le mot de passe du Raspberry.

Si votre nom d'utilisateur sur le Raspberry n'est pas le même que sur votre ordinateur, ajoutez-le devant l'adresse : `leo@100.64.12.34`.

La première fois, VS Code installe un petit programme sur le Raspberry : cela prend une à deux minutes, et le Raspberry doit avoir **Internet**.

En bas à gauche, l'indicateur vert **SSH: 100.64.12.34** (l'adresse du Raspberry) confirme que vous êtes connecté. Les fois suivantes, le Raspberry apparaît directement dans la liste de **Remote-SSH: Connect to Host...**

## 3. Ouvrir le projet

1. **Fichier**, **Ouvrir le dossier...**
2. Choisir `/home/<utilisateur>/Pegase-SIN`, puis **OK**.

Les fichiers du projet apparaissent à gauche. Pour ouvrir le terminal du Raspberry : **Terminal**, **Nouveau terminal**.

## 4. Installer les extensions utiles

Une fois connecté, les extensions s'installent **sur le Raspberry** : dans l'onglet Extensions, le bouton s'appelle **Install in SSH: ...**

Les extensions de base, toutes éditées par **Microsoft** :

| Extension | Utilité |
|---|---|
| **Python** | Couleurs du code, lancement des programmes `.py` |
| **Pylance** | Aide à la saisie et détection des erreurs pendant que l'on tape (installée avec Python) |
| **Python Debugger** | Exécuter un programme pas à pas pour trouver une erreur (installée avec Python) |
| **French Language Pack** | VS Code en français (à installer sur l'ordinateur, pas sur le Raspberry) |

La coloration des parenthèses et des accolades par paire est déjà intégrée à VS Code : rien à installer.

## 5. Se déconnecter

Cliquer sur l'indicateur vert en bas à gauche, puis **Close Remote Connection**.

## Problèmes courants

| Problème | Solution |
|---|---|
| La connexion échoue | Vérifier l'adresse IP, et la tester d'abord dans un terminal : `ssh <utilisateur>@<adresse-ip>` |
| Mot de passe refusé | Vérifier le nom d'utilisateur choisi dans Raspberry Pi Imager |
| Erreur après une réinstallation du Raspberry | Dans un terminal de l'ordinateur : `ssh-keygen -R <adresse-ip>`, puis réessayer |
| Bloqué à l'installation du serveur | Le Raspberry n'a pas Internet (par exemple en hotspot PEGASE) |

## Pour aller plus loin

- [Remote Development using SSH (documentation officielle, en anglais)](https://code.visualstudio.com/docs/remote/ssh)
- [Coding on Raspberry Pi remotely with VS Code (blog Raspberry Pi, en anglais)](https://www.raspberrypi.com/news/coding-on-raspberry-pi-remotely-with-visual-studio-code/)
