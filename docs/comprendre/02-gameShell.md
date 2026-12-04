# 02 : GameShell, apprendre le terminal en jouant

Un jeu en français dont chaque mission se réussit en tapant de vraies commandes (`cd`, `ls`, `mv`...). Idéal pour s'entraîner sur la fiche 01.

## Installer et jouer

```bash
sudo apt install gettext man-db procps psmisc nano tree ncal x11-apps wget
wget https://github.com/phyver/GameShell/releases/download/latest/gameshell.sh
bash gameshell.sh
```

Quitter : **Ctrl+D**. Reprendre la partie : `bash gameshell-save.sh`.

## Désinstaller

```bash
rm -f gameshell.sh gameshell-save.sh
sudo apt remove -y x11-apps ncal gettext
sudo apt autoremove -y
```

Les autres outils (`nano`, `tree`, `wget`, `man`...) sont gardés : ils servent ailleurs dans le projet ou au système.

## Lien

[GameShell sur GitHub](https://github.com/phyver/GameShell)

