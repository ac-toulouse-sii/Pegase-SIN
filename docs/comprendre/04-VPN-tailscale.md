# Comprendre : Tailscale et les VPN

## Le problème

Pour se connecter en SSH au Raspberry, l'ordinateur doit être sur **le même réseau** que lui. Depuis chez soi, impossible d'atteindre un Raspberry resté au lycée :

- il a une **adresse IP privée** (ex. `192.168.1.63`), qui n'existe qu'à l'intérieur de son réseau local ;
- la **box** ou le **routeur** ne laisse entrer aucune connexion venue de l'extérieur.

## La notion de port ouvert

Sur une box normale, à la maison, **aucun port n'est ouvert vers l'extérieur**. Les appareils peuvent sortir sur Internet (sites web, jeux en ligne) : la box laisse revenir les réponses aux demandes qu'ils ont faites. Mais personne, depuis Internet, ne peut **lancer** une connexion vers un appareil de la maison.

**Exemple avec Minecraft :** pour jouer sur le serveur d'un autre, pas de problème, c'est vous qui vous connectez. Mais pour héberger un serveur Minecraft chez vous et que vos amis s'y connectent depuis chez eux, il faut **ouvrir un port** sur la box (le port 25565) et le rediriger vers votre ordinateur. Votre machine devient alors visible depuis tout Internet, ce qui demande d'être prudent.

Tailscale permet d'atteindre le Raspberry **sans ouvrir aucun port**.

## Un VPN, c'est quoi ?

Un **VPN** (réseau privé virtuel) crée un **réseau privé** entre des appareils éloignés, en faisant passer leurs échanges **chiffrés** à travers Internet. Pour les appareils, tout se passe comme s'ils étaient branchés sur le même réseau local.

## Ce que fait Tailscale

1. On installe Tailscale sur chaque appareil (Raspberry, ordinateur, téléphone) et on se connecte avec **le même compte**.
2. Chaque appareil reçoit une **adresse fixe** en `100.x.x.x`, qui ne change pas, quel que soit le Wi-Fi utilisé.
3. Les appareils se parlent **directement**, de manière chiffrée, même s'ils sont derrière des box différentes.

On peut se connecter avec l'adresse ou directement avec le **nom** du Raspberry :

```bash
ssh <utilisateur>@100.64.12.34
ssh <utilisateur>@pegase-rasp-ia
```

Sans Tailscale, le nom fonctionne aussi, mais seulement sur le même réseau local, avec `.local` à la fin : `ssh <utilisateur>@pegase-rasp-ia.local`.

Pour donner accès au Raspberry à un camarade qui a son propre compte Tailscale, voir la fiche 07.

## Voir qui est connecté

```bash
tailscale status
```

Affiche la liste des appareils du réseau Tailscale, avec leur adresse `100.x.x.x` et leur état (connecté ou non).

## Limites

- Tailscale a besoin d'**Internet** des deux côtés. Quand le Raspberry crée le hotspot PEGASE sans câble Ethernet, il n'a pas Internet : Tailscale ne fonctionne pas.
- Certains réseaux filtrés, comme parfois le **Wi-Fi d'un lycée**, peuvent bloquer Tailscale. Dans ce cas, passer par le **partage de connexion** d'un téléphone.

## Sécurité

Le compte Tailscale donne accès à vos appareils : ne le partagez pas. Vous pouvez voir et retirer les appareils connectés depuis la console web de Tailscale.

## Pour aller plus loin

- [Réseau privé virtuel (Vikidia, très accessible)](https://fr.vikidia.org/wiki/R%C3%A9seau_priv%C3%A9_virtuel)
- [How Tailscale works (blog officiel, en anglais)](https://tailscale.com/blog/how-tailscale-works)
- [Installer Tailscale sous Linux (documentation officielle)](https://tailscale.com/kb/1031/install-linux)
