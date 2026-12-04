# Comprendre : les mises à jour, APT et sudo

## Paquets et dépôts

Sous Linux, on n'installe pas un logiciel en téléchargeant un fichier sur un site web. On passe par un **gestionnaire de paquets**. C'est le même principe que le magasin d'applications d'un téléphone, qui installe les applications et les met à jour.

| Mot | Ce que c'est |
|---|---|
| **Paquet** | Un logiciel prêt à installer (ex. `git`, `tree`, `btop`). |
| **Dépôt** | Un serveur sur Internet qui contient des milliers de paquets vérifiés. La liste des dépôts utilisés est dans `/etc/apt/sources.list` et `/etc/apt/sources.list.d/`. |
| **APT** | Le gestionnaire de paquets de Debian et de Raspberry Pi OS. On l'utilise avec la commande `apt`. |

## sudo : agir en administrateur

Installer un logiciel ou modifier le système touche à des fichiers protégés. Un utilisateur normal n'a pas le droit de le faire.

`sudo` (« superuser do ») exécute **une seule commande** avec les droits de l'administrateur (`root`). Le mot de passe est demandé, puis gardé en mémoire quelques minutes.

```bash
apt update          # refusé : droits insuffisants
sudo apt update     # accepté
```

C'est une protection : on ne devient administrateur que lorsque c'est nécessaire, et en le demandant explicitement.

## Les commandes APT

| Commande | Ce qu'elle fait | Analogie |
|---|---|---|
| `sudo apt update` | Télécharge la **liste** des paquets disponibles et de leurs versions. N'installe rien. | Récupérer le nouveau catalogue |
| `sudo apt upgrade` | Installe les nouvelles versions des paquets déjà présents. | Commander ce qui a changé dans le catalogue |
| `sudo apt install <paquet>` | Installe un nouveau logiciel. | Commander un nouvel article |
| `sudo apt remove <paquet>` | Désinstalle un logiciel. | Rendre un article |
| `sudo apt autoremove` | Supprime les paquets installés automatiquement et devenus inutiles. | Ranger ce qui ne sert plus |
| `sudo apt autoclean` | Supprime du disque les fichiers d'installation téléchargés devenus obsolètes. | Jeter les vieux cartons d'emballage |

On fait **toujours `update` avant** `upgrade` ou `install` : sinon APT travaille avec un vieux catalogue.

L'option **`-y`** répond « oui » automatiquement aux questions de confirmation.

## Pourquoi redémarrer ?

Si la mise à jour contient un nouveau **noyau** Linux, il n'est utilisé qu'après un redémarrage (`sudo reboot`).

## Les utilitaires de la fiche d'installation 02

| Paquet | Utilité dans le projet |
|---|---|
| `git` | Télécharger le projet depuis GitHub et suivre ses modifications |
| `tree` | Afficher les dossiers sous forme d'arbre |
| `btop` | Surveiller le processeur, la mémoire, la température |
| `i2c-tools` | Vérifier que l'écran LCD est détecté sur le bus I2C |
| `net-tools` | Afficher les adresses IP (`ifconfig`) |
| `zsh` | Un shell plus confortable que `bash` |

## Pour aller plus loin

- [Mettre à jour Raspberry Pi OS (documentation officielle)](https://www.raspberrypi.com/documentation/computers/os.html)
- [La commande apt-get (wiki Ubuntu francophone)](https://doc.ubuntu-fr.org/apt-get)
- [La commande sudo (wiki Ubuntu francophone)](https://doc.ubuntu-fr.org/sudo)
- [Guide d'APT, chapitre apt-get (Debian)](https://www.debian.org/doc/manuals/apt-guide/ch2.fr.html)
