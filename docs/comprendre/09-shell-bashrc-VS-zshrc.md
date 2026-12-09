# Comprendre : le shell, le fichier .bashrc et zsh

## Le shell, rappel

Le **shell** est le programme qui lit les commandes tapées dans le terminal et les exécute (fiche 01). Sous Linux, les deux plus courants sont :

| Shell | Ce que c'est |
|---|---|
| **bash** | Le shell par défaut de Debian et de Raspberry Pi OS. Présent sur presque tous les Linux. |
| **zsh** | Un shell compatible avec la plupart des commandes de bash, plus confortable : meilleure complétion avec Tab, corrections, thèmes. C'est le shell par défaut de macOS. |

Savoir quel shell on utilise :

```bash
echo $0        # le shell en cours : -bash ou -zsh
echo $SHELL    # le shell par défaut du compte
```

## Les fichiers de configuration (« rc »)

À chaque ouverture d'un terminal, le shell lit d'abord un **fichier de configuration** placé dans le dossier personnel. Il y trouve les réglages de l'utilisateur : l'invite (prompt), les raccourcis de commandes, les dossiers où chercher les programmes...

« rc » veut dire *run commands* : les commandes à exécuter au démarrage.

| Fichier | Lu par | Quand |
|---|---|---|
| `~/.bashrc` | bash | à chaque ouverture d'un terminal |
| `~/.profile` | bash | une fois, à la connexion (SSH par exemple) |
| `~/.zshrc` | zsh | à chaque ouverture d'un terminal |
| `/etc/bash.bashrc` | bash | pour **tous** les utilisateurs, avant `~/.bashrc` |

Le point au début du nom rend le fichier **caché** : `ls` ne l'affiche pas, il faut `ls -a`.

**Chaque compte a ses propres fichiers.** Modifier son `~/.bashrc` ne change rien pour les autres utilisateurs du Raspberry (fiche 07), ni pour `root`.

**zsh ne lit pas `~/.bashrc`.** Quand on passe de bash à zsh, il faut recopier ses réglages dans `~/.zshrc`.

## Ce qu'on met dans un fichier rc

| Réglage | Exemple | Effet |
|---|---|---|
| **Alias** | `alias ll='ls -lah'` | `ll` devient un raccourci de `ls -lah` |
| **Variable PATH** | `export PATH="$HOME/.local/bin:$PATH"` | Ajoute un dossier où le shell cherche les programmes |

Après une modification, on recharge le fichier sans se déconnecter :

```bash
source ~/.bashrc    # avec bash
source ~/.zshrc     # avec zsh
```

## Oh My Zsh

**Oh My Zsh** n'est pas un nouveau shell : c'est un ensemble de réglages tout prêts pour zsh. Il s'installe dans `~/.oh-my-zsh` et remplace `~/.zshrc` par un fichier déjà rempli. Il apporte :

- des **thèmes** : des invites en couleur qui affichent par exemple la branche git ;
- des **plugins** : des alias et une complétion améliorée pour git, Docker, Python...

Tout se règle dans `~/.zshrc`, avec deux lignes : `ZSH_THEME="..."` et `plugins=(...)`.

La mise en place est décrite dans la fiche 10.

## Pour aller plus loin

- [Bash Startup Files : les fichiers lus au démarrage (manuel officiel GNU Bash, en anglais)](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
- [Startup/Shutdown Files (documentation officielle de zsh, en anglais)](https://zsh.sourceforge.io/Doc/Release/Files.html)
- [Oh My Zsh (site officiel)](https://ohmyz.sh/) et [son wiki sur GitHub](https://github.com/ohmyzsh/ohmyzsh/wiki)
- [Bash (wiki Ubuntu francophone)](https://doc.ubuntu-fr.org/bash)
- [Zsh (wiki Ubuntu francophone)](https://doc.ubuntu-fr.org/zsh)
