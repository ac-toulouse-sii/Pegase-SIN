# 06 : Configuration (fichier .env)

## C'est quoi, un fichier `.env` ?

Le Raspberry envoie les détections de l'IA à un **serveur sur Internet**. Pour que le serveur les accepte, le Raspberry doit connaître :

- **l'adresse** du serveur ;
- **un code secret**, appelé **jeton** (*token* en anglais) ;
- **le nom du groupe**, pour savoir qui envoie.

Le jeton fonctionne comme un **badge d'accès** : sans lui, le serveur refuse d'ouvrir la porte. Ce n'est ni le mot de passe du Raspberry, ni celui de Tailscale.

Ces informations sont rangées dans un petit fichier texte appelé **`.env`**. On ne les écrit pas directement dans le code, pour que le code puisse être partagé sur GitHub **sans révéler le jeton**.

| Fichier | Rôle | Sur GitHub ? |
|---|---|---|
| `.env.exemple` | Le **modèle**, avec de fausses valeurs | Oui |
| `.env` | **Votre** copie, avec les vraies valeurs | **Non, jamais** |

## Ce qu'il faut faire

À faire dans **les deux** dossiers : `rasp-IA-architecture` et `esp32-IA-architecture`.

1. Copier le modèle :

```bash
cd ~/Pegase-SIN/rasp-IA-architecture
cp .env.exemple .env
```

2. Ouvrir la copie pour la remplir :

```bash
nano .env
```

3. Remplir les valeurs : l'adresse et le jeton sont **donnés par le professeur**, le nom du groupe est **choisi par vous** :

```dotenv
PEGASE_API_URL=adresse_du_serveur
PEGASE_API_TOKEN=jeton
PEGASE_GROUPE=nom_de_votre_groupe
```

Pas de guillemets, pas d'espace autour du `=`.

4. Enregistrer et quitter : **Ctrl+O**, **Entrée**, puis **Ctrl+X**.

5. Recommencer dans l'autre dossier :

```bash
cd ../esp32-IA-architecture
cp .env.exemple .env
nano .env
```

## Les variables

| Variable | Ce qu'elle contient | Qui la fournit ? |
|---|---|---|
| `PEGASE_API_URL` | L'adresse du serveur qui reçoit les détections | Le professeur |
| `PEGASE_API_TOKEN` | Le jeton, le badge qui autorise l'envoi | Le professeur |
| `PEGASE_GROUPE` | Le nom de votre groupe, affiché avec vos détections | Vous |

**Le nom du groupe n'est pas lié au jeton.** Vous pouvez le choisir librement et le changer quand vous voulez. Mais gardez **toujours le même** pendant tout le projet : le serveur trie les détections par nom de groupe, et un nom qui change éparpille vos résultats.

## Ce qui est envoyé au serveur

À chaque détection, le Raspberry envoie un petit message au serveur. Deux mots à connaître :

- **POST** : la façon d'**envoyer** des données à un serveur (à l'inverse, ouvrir une page web, c'est **lire**).
- **JSON** : un format de texte pour ranger des données sous la forme `"nom": valeur`.

Exemple de message envoyé :

```json
{
  "groupe": "sey",
  "unite": "bottle",
  "valeur": 0.87
}
```

`groupe` vient de votre fichier `.env`. `unite` (l'objet détecté) et `valeur` (la confiance de l'IA, entre 0 et 1) sont remplis automatiquement par l'IA. Vous n'avez rien à écrire.

## Sécurité

- Le jeton donne le droit d'écrire sur le serveur : **ne le partagez pas**.
- Le fichier `.env` est listé dans `.gitignore` : git l'ignore et ne l'envoie jamais sur GitHub.
- Si un jeton se retrouve par erreur sur GitHub, prévenez le professeur pour qu'il en crée un nouveau.
