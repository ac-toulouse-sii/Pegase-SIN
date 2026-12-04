# 07 : Travailler à plusieurs sur un même Raspberry

Le Raspberry reste chez un élève (le **propriétaire**). Les autres membres du groupe s'y connectent depuis chez eux, chacun avec **son propre compte**.

Il faut deux choses pour chaque camarade :

1. un **compte Linux** sur le Raspberry (pour se connecter en SSH) ;
2. un **accès Tailscale** au Raspberry (pour le joindre depuis chez lui, fiche 04).

## 1. Créer un compte Linux (fait par le propriétaire)

Sur le Raspberry :

```bash
sudo adduser prenom
```

Choisir un mot de passe, puis appuyer sur **Entrée** pour passer les autres questions (nom complet, téléphone...).

Donner au compte les mêmes droits que le propriétaire :

```bash
sudo usermod -aG sudo,docker,i2c prenom
```

| Groupe | Ce qu'il permet |
|---|---|
| `sudo` | Agir en administrateur (`sudo apt ...`) |
| `docker` | Utiliser Docker sans `sudo` |
| `i2c` | Accéder au bus de l'écran LCD |

Vérifier :

```bash
groups prenom
```

## 2. Partager le Raspberry avec Tailscale

**Le propriétaire :**

1. Ouvrir la console Tailscale : https://login.tailscale.com/admin/machines
2. Sur la ligne du Raspberry, cliquer sur les **trois points**, puis **Share**.
3. Entrer l'adresse mail du camarade, ou **copier le lien d'invitation** et le lui envoyer.

Le lien d'invitation donne accès au Raspberry : ne l'envoyez qu'à la bonne personne. Un lien non utilisé expire au bout de 30 jours.

**Le camarade :**

1. Installer Tailscale sur son ordinateur et créer **son propre compte** (https://tailscale.com/download).
2. Ouvrir le lien d'invitation et cliquer sur **Accept**.
3. Le Raspberry apparaît alors dans sa liste d'appareils, avec la même adresse `100.x.x.x`.

## 3. Se connecter

Chacun se connecte avec **son** compte :

```bash
ssh prenom@100.x.x.x
```

Ou dans VS Code avec Remote SSH (fiche 06), en tapant `prenom@100.x.x.x` : ici le nom d'utilisateur est **obligatoire**, puisque chacun a son propre compte.

Chaque compte a son propre dossier `/home/prenom`. Pour travailler sur le projet, chacun le clone dans son dossier (fiche d'installation 05).

## Attention avec Docker

Docker est **commun** à tous les comptes : `docker ps` affiche les conteneurs de tout le monde. Les conteneurs du projet portent des noms fixes (`ia`, `lcd`...) : **une seule personne à la fois** lance le projet avec `docker compose up`. Avant de le lancer, vérifier avec `docker ps` que personne ne l'a déjà démarré.

## Supprimer un compte (en fin de projet)

Sur le Raspberry :

```bash
sudo deluser --remove-home prenom
```

Et dans la console Tailscale, sur la ligne du Raspberry : **trois points**, puis retirer le partage.

## Pour aller plus loin

- [Partager une machine avec d'autres utilisateurs (Tailscale, en anglais)](https://tailscale.com/kb/1084/)
