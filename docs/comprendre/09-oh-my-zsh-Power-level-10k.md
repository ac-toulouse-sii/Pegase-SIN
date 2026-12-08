# 09 : Passer à zsh avec Oh My Zsh et Powerlevel10k

Un terminal plus agréable : invite en couleur, branche git affichée, suggestions de commandes. Ce changement ne concerne que **votre compte**.

Pour comprendre ce que l'on modifie, voir la fiche 08.

## 1. Installer Oh My Zsh

`zsh`, `git` et `curl` sont déjà installés (fiche d'installation 02). Sur le Raspberry :

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

À la question « Do you want to change your default shell to zsh? », répondre **Y** puis taper son mot de passe.

## 2. Installer la police sur votre ordinateur

Le thème Powerlevel10k utilise des symboles (flèches, logo git...) absents des polices normales. Sans la bonne police, ils s'affichent en carrés.

Cette étape se fait **sur votre ordinateur**, pas sur le Raspberry :

1. Télécharger et installer les 4 fichiers **MesloLGS NF** (Regular, Bold, Italic, Bold Italic) : https://github.com/romkatv/powerlevel10k#meslo-nerd-font-patched-for-powerlevel10k
2. Choisir cette police dans le terminal :

| Terminal | Où régler la police |
|---|---|
| **Terminal Windows** | Paramètres, profil utilisé, Apparence, Police : `MesloLGS NF` |
| **Terminal macOS** | Réglages, Profils, Texte, Police : `MesloLGS NF` |
| **VS Code** (fiche 06) | Paramètres, chercher `terminal font family`, taper `MesloLGS NF` |

## 3. Installer Powerlevel10k et les plugins

Sur le Raspberry :

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/.oh-my-zsh/custom/themes/powerlevel10k
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

Ouvrir la configuration :

```bash
nano ~/.zshrc
```

Modifier ces deux lignes :

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
plugins=(git docker zsh-autosuggestions zsh-syntax-highlighting)
```

Enregistrer (Ctrl+O, Entrée), quitter (Ctrl+X), puis recharger :

```bash
source ~/.zshrc
```

| Plugin | Ce qu'il fait |
|---|---|
| `git` | Raccourcis git (`gst` = `git status`) |
| `docker` | Complète les commandes Docker avec Tab |
| `zsh-autosuggestions` | Propose en gris une commande déjà tapée : **flèche droite** pour l'accepter |
| `zsh-syntax-highlighting` | Commande en **vert** si elle existe, en **rouge** sinon |

## 4. Configurer l'apparence

Au premier rechargement, l'assistant de Powerlevel10k se lance. Il pose des questions (« Voyez-vous ce symbole ? », style, couleurs...) : on répond en tapant la lettre proposée.

Pour le relancer et changer de style à tout moment :

```bash
p10k configure
```

## Revenir à bash

```bash
chsh -s /bin/bash      # bash redevient le shell par défaut (à la prochaine connexion)
uninstall_oh_my_zsh    # supprime Oh My Zsh
```

## Problèmes courants

| Problème | Solution |
|---|---|
| Toujours en bash après l'installation | Se déconnecter (`exit`), puis se reconnecter en SSH |
| Des carrés ou des `?` dans l'invite | La police MesloLGS NF n'est pas choisie dans le terminal (étape 2) |
| L'assistant ne se lance pas | Taper `p10k configure` |
| Un plugin ne marche pas | Vérifier son nom dans `plugins=(...)` et que son dossier existe dans `~/.oh-my-zsh/custom/plugins/` |

## Liens

- [Oh My Zsh (site officiel)](https://ohmyz.sh/)
- [Powerlevel10k (GitHub)](https://github.com/romkatv/powerlevel10k)
- [Liste des plugins (wiki Oh My Zsh)](https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins)
