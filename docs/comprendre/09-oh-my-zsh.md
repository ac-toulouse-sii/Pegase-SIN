# 09 : Passer à zsh avec Oh My Zsh

Un terminal plus agréable : invite en couleur, branche git affichée, suggestions de commandes. Ce changement ne concerne que **votre compte**.

Pour comprendre ce que l'on modifie, voir la fiche 08.

## 1. Installer zsh et Oh My Zsh

```bash
sudo apt update
sudo apt install -y zsh git curl
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/install.sh)"
```

À la question « Do you want to change your default shell to zsh? », répondre **Y** puis taper son mot de passe.

Se déconnecter (`exit`) et se reconnecter en SSH. Vérifier :

```bash
echo $SHELL    # doit afficher /usr/bin/zsh
```

## 2. Choisir un thème

```bash
nano ~/.zshrc
```

Modifier la ligne `ZSH_THEME="robbyrussell"`, par exemple :

```bash
ZSH_THEME="ys"
```

Enregistrer (Ctrl+O, Entrée), quitter (Ctrl+X), puis recharger :

```bash
source ~/.zshrc
```

Thèmes simples qui s'affichent bien partout : `robbyrussell`, `ys`, `bira`, `af-magic`.

## 3. Ajouter deux plugins utiles

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

Dans `~/.zshrc`, remplacer la ligne `plugins=(git)` par :

```bash
plugins=(git docker python zsh-autosuggestions zsh-syntax-highlighting)
```

Puis `source ~/.zshrc`.

| Plugin | Ce qu'il fait |
|---|---|
| `git` | Affiche la branche dans l'invite, ajoute des raccourcis (`gst` = `git status`) |
| `docker` | Complète les commandes Docker avec Tab |
| `python` | Raccourcis pour Python |
| `zsh-autosuggestions` | Propose en gris une commande déjà tapée : **flèche droite** pour l'accepter |
| `zsh-syntax-highlighting` | Commande en **vert** si elle existe, en **rouge** sinon |

## Revenir à bash

```bash
chsh -s /bin/bash      # bash redevient le shell par défaut (à la prochaine connexion)
uninstall_oh_my_zsh    # supprime Oh My Zsh
```

## Problèmes courants

| Problème | Solution |
|---|---|
| Toujours en bash après l'installation | Se déconnecter complètement, puis se reconnecter en SSH |
| Des carrés ou des `?` dans l'invite | Le thème utilise des symboles absents de la police du terminal : choisir un thème de la liste ci-dessus |
| Un plugin ne marche pas | Vérifier son nom dans `plugins=(...)` et que son dossier existe dans `~/.oh-my-zsh/custom/plugins/` |

## Liens

- [Oh My Zsh (site officiel)](https://ohmyz.sh/)
- [Liste des thèmes (wiki Oh My Zsh)](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes)
- [Liste des plugins (wiki Oh My Zsh)](https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins)
