# Sauvegardes de la version stable

Une copie de restauration est conservée ici avant chaque modification de la
version stable, dans `backup/stable/v<version>/` : le numéro est celui de
`version.txt` au moment de la copie.

```bash
./tools/backup_stable.sh          # crée backup/stable/v<version>/
```

Contenu : uniquement les fichiers réels de la version stable, ceux qu'il faut
pour restaurer l'application — `ps5_manager.py`, `version.txt`, `install.sh`,
`ps5-manager.desktop`, `icon.png` et le dossier `icons/`. Ni `beta/`, ni `doc/`,
ni les notes de version.

Restauration :

```bash
cp -a backup/stable/v0.15.17/. /opt/ps5-manager/
```

| Sauvegarde | Contenu |
|---|---|
| `v0.15.16` | dernière version avant la page d'accueil « PS5 Fedora Manager » |
| `v0.15.17` | version 0.15.17 avant le déplacement de « Langue de l'interface » |
| `v0.15.18` | version 0.15.18 avant la correction du mode Gamescope sous Budgie |
| `v0.15.19` | version 0.15.19 avant la réparation de la fenêtre « Système » |
| `v0.15.20` | version 0.15.20 avant la prise en charge de Steam en Flatpak |
| `v0.15.21` | version 0.15.21 avant le bus D-Bus du Flatpak et le garde-fou écran noir |
| `v0.15.22` | version 0.15.22 avant la session Gaming KDE Plasma (Steam rpm, HDR/DTM) et l'option GNOME de la Logithèque |
| `v0.15.23` | version 0.15.23 avant le repli SDR quand Gamescope refuse une option HDR |
| `v0.15.24` | version 0.15.24 avant le journal en direct de Gamescope et MangoApp sur demande |
| `v0.15.25` | version 0.15.25 avant l'auto-connexion SDDM (`Relogin=true`) et le garde-fou anti-boucle |
| `v0.15.26` | version 0.15.26 avant la fermeture d'un Steam existant et la relance en Big Picture |
| `v0.15.27` | version 0.15.27 avant la vérification de Gamescope dans `session-switch.log` |
| `v0.15.28` | version 0.15.28 avant le retrait du mode Gaming sous KDE Plasma |
| `v0.15.29` | version 0.15.29 avant les droits de `/etc/forgejo` à l'installation 1 clic de Forgejo |
| `v0.15.30` | version 0.15.30 avant la réparation des droits `newuidmap`/`newgidmap` de l'installation Open WebUI |
