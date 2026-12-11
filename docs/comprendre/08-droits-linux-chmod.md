# Comprendre : les droits sous Linux et la commande chmod

## Le problème

Sur le Raspberry, Léo essaie d'entrer dans le dossier de Rémi :

```bash
cd /home/remi
```

```
cd: permission denied: remi
```

Sous Linux, chaque fichier et chaque dossier a des **droits** qui disent **qui** peut faire **quoi**.

## Lire les droits avec `ls -l`

```bash
ls -la /home
```

```
drwxr-xr-x  5 root   root   4096 Dec  8 17:38 .
drwxr-xr-x 18 root   root   4096 Dec  1 05:13 ..
drwx------  5 leo    leo    4096 Dec  8 19:24 leo
drwx------  2 remi   remi   4096 Dec  8 18:08 remi
drwx------ 10 victor victor 4096 Dec  8 17:54 victor
```

Découpage de la ligne de Victor :

| `d` | `rwx` | `---` | `---` | `10` | `victor` | `victor` | `4096` | `Dec  8 17:54` | `victor` |
|---|---|---|---|---|---|---|---|---|---|
| type | droits du **propriétaire** | droits du **groupe** | droits des **autres** | nombre de liens | propriétaire | groupe | taille | dernière modification | nom |

Le type : `d` pour un dossier (*directory*), `-` pour un fichier.

Lecture : Victor a tous les droits sur son dossier, son groupe et tous les autres n'en ont **aucun**. Léo n'est ni Victor, ni dans le groupe `victor` : il fait partie des « autres », d'où le `permission denied`.

Les lignes `.` (le dossier `/home` lui-même) et `..` (le dossier parent `/`) appartiennent à `root` et sont en `rwxr-xr-x` : tout le monde peut y entrer et lire, seul `root` peut modifier.

## Les trois droits : r, w, x

Leur sens change un peu entre un fichier et un dossier :

| Droit | Sur un fichier | Sur un dossier |
|---|---|---|
| `r` (*read*) | lire le contenu | voir la liste des fichiers (`ls`) |
| `w` (*write*) | modifier le contenu | créer, renommer, supprimer des fichiers dedans |
| `x` (*execute*) | lancer le fichier comme un programme | **entrer** dans le dossier (`cd`) |
| `-` | droit absent | droit absent |

Piège classique : un dossier en `r--` sans `x` montre les noms des fichiers, mais on ne peut ni y entrer ni les ouvrir.

## Les droits en chiffres

Chaque droit vaut un nombre. On additionne pour chaque catégorie :

| Droit | Valeur |
|---|---|
| `r` | 4 |
| `w` | 2 |
| `x` | 1 |

Exemple : `rwx` = 4 + 2 + 1 = **7**, `r-x` = 4 + 0 + 1 = **5**, `---` = **0**.

Trois chiffres = propriétaire, groupe, autres :

| Code | Lettres | Usage courant |
|---|---|---|
| `700` | `rwx------` | dossier privé (dossiers perso par défaut) |
| `755` | `rwxr-xr-x` | dossier ou programme que tout le monde peut lire, seul le propriétaire modifie |
| `644` | `rw-r--r--` | fichier lisible par tous, modifiable par le propriétaire |
| `600` | `rw-------` | fichier privé (clés SSH, historique) |
| `770` | `rwxrwx---` | dossier de travail partagé avec un groupe, fermé aux autres |
| `660` | `rw-rw----` | fichier partagé : le groupe peut aussi le modifier, les autres n'ont rien |

## La commande chmod

`chmod` (*change mode*) modifie les droits. Seuls le **propriétaire** et `root` (avec `sudo`) peuvent le faire.

Les droits sont enregistrés sur le fichier ou le dossier lui-même : une seule commande suffit, elle s'applique à tout le monde.

Pour changer un dossier **et tout son contenu** : option `-R` (récursif). À utiliser avec prudence : elle change aussi les fichiers privés comme `~/.ssh`.

## Expérience sur le Raspberry

Léo est connecté, il a le droit `sudo`. Il teste différents droits sur le dossier de Victor.

### État de base : 700

Sur Raspberry Pi OS, chaque dossier personnel est créé en `700` :

```
drwx------  5 leo    leo    4096 Dec  9 08:50 leo
drwx------  2 remi   remi   4096 Dec  8 18:08 remi
drwx------ 10 victor victor 4096 Dec  8 22:45 victor
```

Seul le propriétaire peut entrer. Léo est dans les « autres » (`---`) :

```bash
cd /home/victor
```

```
cd: permission denied: victor
```

### Changer les droits du dossier d'un autre

```bash
chmod 755 /home/victor
```

```
chmod: changing permissions of 'victor': Operation not permitted
```

Léo n'est pas le propriétaire : il ne peut pas changer les droits. Avec `sudo`, il agit en `root` et la commande passe.

### 755 : on peut regarder, pas toucher

```bash
sudo chmod 755 /home/victor
```

```
drwxr-xr-x 10 victor victor 4096 Dec  8 22:45 victor
```

Les autres ont `r-x` :

```bash
cd /home/victor
ls
```

```
gameshell-save.sh  gameshell.sh  gameshell.sh.1  Pegase-SIN
```

```bash
touch HACKED.txt
```

```
touch: cannot touch 'HACKED.txt': Permission denied
```

Léo peut entrer et lire, mais pas créer de fichier : il lui manque le `w`.

### 707 : la solution « à l'arrache »

Pour pouvoir travailler chez Victor, la tentation est d'ouvrir son dossier en grand :

```bash
sudo chmod 707 /home/victor
```

```
drwx---rwx 10 victor victor 4096 Dec  8 22:45 victor
```

Ça marche : les autres ont maintenant `rwx`, et Léo peut créer un fichier chez Victor.

```bash
touch /home/victor/HACKED.txt
ls -la /home/victor
```

```
-rw-rw-r--  1 leo    leo         0 Dec  8 22:45 HACKED.txt
-rw-r--r--  1 victor victor   3523 Dec  1 05:06 .bashrc
drwxrwxr-x  9 victor victor   4096 Dec  7 08:36 Pegase-SIN
drwx------  2 victor victor   4096 Dec  1 05:14 .ssh
```

**Mais il ne faut pas le faire.** Le dernier chiffre ne concerne pas que Léo : il s'applique à **tous les autres comptes** du Raspberry, y compris ceux créés plus tard. Avec le `w` sur le dossier, n'importe qui peut :

- **supprimer** les fichiers rangés dans le dossier de Victor, même s'ils appartiennent à Victor ;
- **renommer ou déplacer** ses dossiers, comme `Pegase-SIN` ;
- remplacer son `.bashrc` par un autre, qui s'exécutera à sa prochaine connexion ;
- renommer son dossier `.ssh`, ce qui casse ses connexions par clé.

Et c'est incohérent : avec `707`, le groupe (`---`) a moins de droits que n'importe quel inconnu (`rwx`).

### Revenir à l'état de base

```bash
sudo rm /home/victor/HACKED.txt
sudo chmod 700 /home/victor
```

### La bonne méthode : un groupe

Plutôt que d'ouvrir un dossier à tout le monde, on crée un **groupe** (`profs`) qui réunit seulement les membres du projet, et un **dossier commun** qui appartient à ce groupe. Les droits d'écriture sont donnés au groupe (chiffre du milieu), jamais aux autres (dernier chiffre).

| Besoin | Solution |
|---|---|
| Lire chez quelqu'un | `755` sur son dossier |
| Travailler à plusieurs | un groupe + un dossier commun (section suivante) |
| Agir ponctuellement en administrateur | `sudo` |

**À retenir :** ne jamais mettre `7`, `6`, `3` ou `2` en dernier chiffre sur un dossier : ce serait donner le droit d'écriture à tout le monde.

## Exemple : un dossier partagé pour les trois

Léo, Rémi et Victor veulent un dossier `GROUPE-STI2D` où chacun peut créer et modifier des fichiers, et où personne d'autre ne peut entrer. Toutes les sorties ci-dessous viennent du Raspberry.

### 1. Créer le dossier

```bash
cd /home
mkdir GROUPE-STI2D
```

```
mkdir: cannot create directory 'GROUPE-STI2D': Permission denied
```

`/home` appartient à `root` en `755` : Léo fait partie des « autres » (`r-x`), il n'a pas le `w`. Il passe par `sudo` :

```bash
sudo mkdir GROUPE-STI2D
ls -la
```

```
drwxr-xr-x  2 root   root   4096 Dec  9 09:25 GROUPE-STI2D
```

### 2. Créer un groupe et lui donner le dossier : chown

```bash
sudo groupadd profs
sudo chown leo:profs GROUPE-STI2D
ls -la
```

```
drwxr-xr-x  2 leo    profs  4096 Dec  9 09:25 GROUPE-STI2D
```

`chown` (*change owner*) change **qui** : le propriétaire devient `leo`, le groupe devient `profs`. Il ne change **pas les droits** : le dossier est toujours en `755`.

`chown` ne touche que le dossier lui-même, **pas son contenu**. Pour changer aussi tout ce qu'il contient, il faut l'option `-R`.

| Commande | Effet |
|---|---|
| `sudo chown victor fichier` | Victor devient propriétaire |
| `sudo chown leo:profs dossier` | propriétaire `leo` **et** groupe `profs`, pour le dossier seul |
| `sudo chown -R leo:profs dossier` | pareil, pour le dossier **et tout son contenu** |
| `chgrp profs fichier` | seulement le groupe |

### 3. Mettre les trois comptes dans le groupe

```bash
sudo usermod -aG profs leo
sudo usermod -aG profs remi
sudo usermod -aG profs victor
```

`-G` donne des groupes à l'utilisateur, `-a` les **ajoute** à ceux qu'il a déjà. Sans le `-a`, il perdrait ses autres groupes (`sudo`, `docker`, `i2c`...).

```bash
groups
```

```
leo sudo users docker i2c
```

`profs` n'apparaît pas : un nouveau groupe n'est pris en compte qu'à la **prochaine connexion**. Chacun se déconnecte (`exit`) et se reconnecte. `groups leo` montre la liste enregistrée, même avant la reconnexion.

Pour retirer quelqu'un du groupe :

```bash
sudo gpasswd -d victor profs
```

### 4. Premier fichier : dans le mauvais groupe

```bash
cd GROUPE-STI2D
touch file1.test
ls -la
```

```
drwxr-xr-x 2 leo  profs 4096 Dec  9 09:46 .
-rw-rw-r-- 1 leo  leo      0 Dec  9 09:46 file1.test
```

Le fichier a pris le groupe **personnel** de Léo (`leo`), pas celui du dossier. Rémi et Victor seraient des « autres » pour ce fichier. On le corrige à la main :

```bash
chgrp profs file1.test
```

```
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:46 file1.test
```

Avant la reconnexion, cette commande répond `Operation not permitted` : on ne peut donner un fichier qu'à un groupe dont on fait partie.

### 5. Le 2 devant : les fichiers prennent le groupe du dossier

```bash
chmod 2750 .
touch file2.test
ls -la
```

```
drwxr-s--- 2 leo  profs 4096 Dec  9 09:53 .
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:46 file1.test
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:53 file2.test
```

`file2.test` est créé **directement** dans le groupe `profs`, sans `chgrp`.

Le premier des quatre chiffres est une **option spéciale**. Le `2` (*setgid*) sur un dossier veut dire : tout ce qui est créé ici prend le groupe du dossier. Avec trois chiffres seulement (`770`), ce premier chiffre vaut `0` : pas d'option.

| Premier chiffre | Nouveau fichier créé par Victor |
|---|---|
| `0` (`0770` ou `770`) | groupe `victor` : les autres membres ne peuvent pas le modifier |
| `2` (`2770`) | groupe `profs` : tout le groupe peut le modifier |

Dans `ls -l`, le `2` s'affiche sous la forme d'un **`s`** à la place du `x` du groupe : `drwxr-`**`s`**`---`.

Mais il reste un problème : le groupe a `r-s`, **pas de `w`**. Rémi et Victor ne peuvent pas créer de fichiers.

### 6. 2770 : le groupe peut écrire, les autres n'ont rien

```bash
chmod 2770 .
touch file3.test
ls -la
```

```
drwxrws--- 2 leo  profs 4096 Dec  9 09:55 .
drwxr-xr-x 6 root root  4096 Dec  9 09:25 ..
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:46 file1.test
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:53 file2.test
-rw-rw-r-- 1 leo  profs    0 Dec  9 09:55 file3.test
```

```bash
nano file3.test
cat file3.test
```

```
Tout le groupe peut désormais écrire ici
les fichiers appartiennent à leur créateur, mais au groupe profs
```

Léo ne fait cette commande qu'**une seule fois** : les droits sont enregistrés sur le dossier et valent pour les trois membres. Chacun doit seulement s'être reconnecté (étape 3).

Les trois étapes comparées :

| Code | Affichage | Groupe `profs` | Autres | Nouveaux fichiers |
|---|---|---|---|---|
| `750` | `drwxr-x---` | entrer, lire | rien | groupe du créateur |
| `2750` | `drwxr-s---` | entrer, lire | rien | groupe `profs` |
| `2770` | `drwxrws---` | **entrer, lire, créer, supprimer** | rien | groupe `profs` |

### 7. Tester avec le compte de Victor

`sudo -u victor` lance une commande **en tant que Victor** :

```bash
sudo -u victor touch victor.test
ls -la
```

```
-rw-rw-r-- 1 leo    profs 0 Dec  9 09:55 file3.test
-rw-rw-r-- 1 victor profs 0 Dec  9 10:21 victor.test
```

Victor peut créer des fichiers dans le dossier.

### 8. Propriétaire et groupe : chacun son rôle

Chaque fichier a **deux** noms dans `ls -l`. Le `2` n'en change qu'un :

```
-rw-rw-r-- 1 victor profs 0 Dec  9 10:21 victor.test
             │      │
             │      └── groupe : profs (choisi par le 2 du dossier)
             └───────── propriétaire : victor (celui qui a créé le fichier)
```

| | Qui le décide | Exemple |
|---|---|---|
| **Propriétaire** | toujours celui qui crée le fichier | `victor` |
| **Groupe** sans le `2` | le groupe personnel du créateur | `victor` |
| **Groupe** avec le `2` | le groupe du dossier | `profs` |

Le propriétaire dit **qui a créé** le fichier. Le groupe dit **qui d'autre peut y toucher**.

### 9. Ce qu'il faut savoir en plus

- **Le `s` reste sur le dossier.** Les fichiers reçoivent le groupe `profs`, pas l'option : `file3.test` n'a pas de `s`, c'est normal. Les **sous-dossiers** créés dedans héritent du `s`.
- **Les fichiers sont créés en `664`** (`rw-rw-r--`) : sur Raspberry Pi OS, le groupe peut directement modifier les fichiers des autres. Le réglage qui décide de ces droits par défaut s'appelle le `umask` (commande `umask`, qui affiche `002`).
- **Le `r` des autres sur les fichiers ne sert à rien ici.** Les fichiers sont en `664`, donc lisibles par les autres en théorie. Mais avec `2770`, les autres ne peuvent pas entrer dans le dossier : ils n'atteignent jamais les fichiers.
- **Avec `2770`, chaque membre peut supprimer les fichiers des autres.** Pour l'empêcher, on ajoute le *sticky bit* (valeur `1`) : `chmod 3770 .` (2 + 1 = 3). Chacun peut toujours modifier les fichiers du groupe, mais ne peut supprimer que les siens. L'affichage devient `drwxrws--T`.
- **Retirer le 2 d'un dossier :** `chmod g-s dossier`. En chiffres, il faut écrire `chmod 00770` (deux zéros) : un simple `chmod 770` garde le `2` sur un dossier.

## Pour aller plus loin

- [chmod : Change access permissions (manuel officiel GNU coreutils, en anglais)](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html)
- [File permissions (manuel officiel GNU coreutils, en anglais)](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html)
- [Page de manuel de chmod (Debian)](https://manpages.debian.org/trixie/coreutils/chmod.1.en.html)
- [Les droits d'accès (wiki Ubuntu francophone)](https://doc.ubuntu-fr.org/droits)

## Au cas où : partager un dossier qui existe déjà

Un dossier déplacé dans `GROUPE-STI2D` (par exemple `Pegase-SIN`) garde son ancien groupe. On corrige tout son contenu d'un coup :

```bash
sudo chgrp -R profs Pegase-SIN
sudo find Pegase-SIN -type d -exec chmod 2770 {} +
sudo find Pegase-SIN -type f -exec chmod 660 {} +
```

`-type d` : les dossiers, `-type f` : les fichiers. On évite `chmod -R 2770`, qui rendrait tous les fichiers exécutables.

Attention : `660` retire aussi le `x` des scripts (`.sh`, `.py` lancés directement). Pour eux, il faut remettre `chmod 770 script.sh`.
