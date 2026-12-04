# Comprendre : Linux et les systèmes d'exploitation

## Un système d'exploitation, c'est quoi ?

C'est le logiciel qui fait le lien entre le **matériel** (processeur, mémoire, carte SD, Wi-Fi) et les **programmes** que l'on utilise. Il gère les fichiers, lance les programmes, partage la mémoire entre eux et contrôle qui a le droit de faire quoi.

Exemples : Windows, macOS, Android, iOS... et **Linux**.

## Linux, GNU/Linux, distribution

| Mot | Ce que c'est |
|---|---|
| **Noyau Linux** | Le cœur du système, qui pilote le matériel. Créé par Linus Torvalds en 1991, libre et gratuit. |
| **GNU/Linux** | Le noyau + tous les outils de base (terminal, commandes...). C'est ce qu'on appelle couramment « Linux ». |
| **Distribution** | Un système complet prêt à installer : noyau + logiciels + outil de mise à jour. Exemples : Debian, Ubuntu, Fedora, Kali Linux (spécialisée en cybersécurité). |
| **Raspberry Pi OS** | La distribution officielle du Raspberry Pi, basée sur **Debian**. |

Linux est partout : serveurs web, box Internet, téléviseurs, voitures... et le noyau d'Android est un noyau Linux.

## Pourquoi la version « Lite » ?

Raspberry Pi OS **Lite** n'a **pas d'interface graphique** : pas de bureau, pas de souris. On le pilote uniquement avec des **commandes** tapées dans un **terminal**, le plus souvent à distance depuis un ordinateur grâce à **SSH**.

Avantages : système plus léger, plus rapide, plus de mémoire disponible pour l'IA.

## Le vocabulaire du terminal

| Mot | Signification |
|---|---|
| **Terminal** | La fenêtre où l'on tape les commandes. |
| **Shell** | Le programme qui lit et exécute les commandes : `bash` et `zsh` sous Linux, PowerShell sous Windows. |
| **Invite (prompt)** | Le texte affiché avant la commande, ex. `leo@pegase:~ $`. |
| **SSH** | Connexion sécurisée à un terminal d'une autre machine via le réseau. |
| **Utilisateur / root** | Chaque personne a un compte. `root` est l'administrateur, qui a tous les droits. |

## L'arborescence des fichiers

Sous Linux, tout part de la racine `/` (pas de `C:` comme sous Windows).

Les principaux dossiers à la racine d'un système Debian (et donc de Raspberry Pi OS) :

| Dossier | Contenu |
|---|---|
| `/home/<utilisateur>` | Vos fichiers personnels (raccourci : `~`) |
| `/root` | Le dossier personnel de l'administrateur `root` |
| `/etc` | Les fichiers de configuration du système (réseau, utilisateurs, dépôts de logiciels...) |
| `/bin`, `/usr` | Les programmes et commandes (`ls`, `cp`, `python3`...) |
| `/boot` | Ce qu'il faut pour démarrer : le noyau Linux et la configuration du Raspberry |
| `/dev` | Les périphériques vus comme des fichiers (ex. `/dev/i2c-1` pour le bus de l'écran LCD) |
| `/tmp` | Les fichiers temporaires, effacés au redémarrage |
| `/var` | Les données qui changent souvent : journaux (`/var/log`), données de Docker (`/var/lib/docker`) |
| `/media`, `/mnt` | Les clés USB et disques branchés |

## Les commandes de base

| Commande | Rôle |
|---|---|
| `pwd` | Afficher le dossier où l'on se trouve |
| `ls` | Lister le contenu du dossier |
| `cd dossier` | Entrer dans un dossier (`cd ..` pour remonter) |
| `cat fichier` | Afficher le contenu d'un fichier |
| `nano fichier` | Modifier un fichier (Ctrl+O enregistrer, Ctrl+X quitter) |
| `mkdir`, `cp`, `mv`, `rm` | Créer un dossier, copier, déplacer, supprimer |

Astuce : la touche **Tab** complète les noms, la touche **haut** du clavier rappelle les commandes précédentes.

Pour maîtriser ces commandes en s'amusant, jouez à **GameShell** (fiche 02) : chaque mission se réussit en tapant de vraies commandes dans un terminal.

## Pour aller plus loin

- [Linux, qu'est-ce que c'est ? (Red Hat)](https://www.redhat.com/fr/topics/linux/what-is-linux)
- [GNU/Linux (Vikidia, très accessible)](https://fr.vikidia.org/wiki/GNU/Linux)
- [Qu'est-ce que GNU/Linux ? (Debian)](https://www.debian.org/releases/oldstable/i386/ch01s02.fr.html)
- [Documentation de Raspberry Pi OS](https://www.raspberrypi.com/documentation/computers/os.html)
