# Gamescope — external scripts

Two ways to install the Gamescope / Steam Big Picture session:

1. **Gaming section of the manager** (recommended): the script is built into the
   application and adapts to the detected desktop.
2. **External scripts** in `external_addons/`: standalone, editable, with no dependency
   on `ps5_manager.py`.

> **KDE Plasma: Gaming Mode removed.** The Gamescope session does not start
> reliably on KDE Plasma (black screen, Steam quitting at once): installation
> is no longer offered in the manager or in the 1-click setup, and the KDE
> scripts under `external_addons/` have been deleted. GNOME, Cinnamon and
> Budgie are still supported; uninstalling remains available in the manager.

## The 6 scripts

| File | Desktop |
|---|---|
| `gamescope_install_gnome.sh` | GNOME (GDM) |
| `gamescope_uninstall_gnome.sh` | GNOME |
| `gamescope_install_cinnamon.sh` | Cinnamon (LightDM) |
| `gamescope_uninstall_cinnamon.sh` | Cinnamon |
| `gamescope_install_budgie.sh` | Budgie (SDDM since Fedora 44, LightDM before) |
| `gamescope_uninstall_budgie.sh` | Budgie |

## Usage

```bash
# From a clone of the repository
# sudo bash external_addons/gamescope_install_budgie.sh

# Choose the account that will be auto-logged in
# sudo bash external_addons/gamescope_install_budgie.sh --user myaccount

# Add the session without switching to it automatically at boot
# sudo bash external_addons/gamescope_install_budgie.sh --no-autologin

# Back to the original desktop
# sudo bash external_addons/gamescope_uninstall_budgie.sh
```

Common options: `--user <account>`, `--no-autologin`. Without options the account is
derived from `SUDO_USER`.

## What the install sets up

| Item | Purpose |
|---|---|
| `/usr/bin/gamescope-session` | launches Gamescope + Steam Big Picture |
| `/usr/local/bin/switch-session` | switches desktop ↔ Gaming (`desktop` / `steam`) |
| `/usr/share/wayland-sessions/*.desktop` | “Gaming” session in the login screen |
| `/etc/sddm.conf.d/zz-ps5-manager-autologin.conf` (KDE) or the LightDM/GDM equivalent | auto-login into the Gaming session |
| polkit rule | `switch-session` usable without a password by the target account |
| systemd unit / drop-in | required graphical dependencies |

The script resolves the **actual** desktop session name at runtime (for instance
`budgie-desktop`, `budgie`, `ubuntu-budgie-desktop`), so the “desktop” switch back keeps
working even if the session id changed.

Steam may be the rpm package (`steam` command) **or** the
`com.valvesoftware.Steam` Flatpak — the Budgie case, where the rpm does not
install. The Gaming session picks whichever launcher is available;
`--mangoapp` is only used with the rpm, since a Flatpak filters `LD_PRELOAD`,
and only on request: `PS5_GAMING_MANGOAPP=1`. In Steam mode (`-e`) Gamescope
forces `no_display` into the MangoHud configuration, which makes MangoApp crash
in a loop (flicker, black screen) on several builds, so the overlay is off by
default.

A Flatpak needs a **D-Bus session bus**: on a TTY, logind creates
`/run/user/<uid>/bus` without exporting it, and the sandbox used to quit at
once (`Primary child shut down`). The session now exports it itself (falling
back to `dbus-run-session` when none exists) and logs the bus used as well as
Gamescope's full command line.

## Live log

Gamescope's output is mirrored **live** into
`/var/log/ps5-manager/gaming-session.log` (`tee` of the temporary file), so a
black screen stays diagnosable even when the session is killed. Before the
launch the log also records:

- the `script de session : PS5 Fedora Manager <version>` marker;
- `XDG_SESSION_TYPE`, `XDG_SESSION_ID`, `XDG_RUNTIME_DIR` and the active virtual
  terminal (`/sys/class/tty/tty0/active`);
- the Gamescope version and the processes holding `/dev/dri/card0`;
- `aucun processus Steam apres 45 s …` when Gamescope runs without Steam.

## Switching desktop ↔ Gaming without a password

SDDM is configured in `/etc/sddm.conf.d/zz-ps5-manager-autologin.conf` with
`Relogin=true`: as soon as the current session ends, SDDM logs the user back in
on the requested session, so **no login screen and no session choice**.
`switch-session` writes the target session, ends the current one and waits up to
12 s for it to reappear (`loginctl`, `user` class); it only restarts the display
manager as a last resort, and `session-switch.log` records which path was taken
(`auto-connexion` or `auto-connexion sans effet`).

Once the logind session appears, `switch-session` waits up to 20 s for a
`gamescope` process: `session-switch.log` says `gamescope actif` or
`aucun gamescope apres 20 s : voir gaming-session.log`, which separates a
switching problem from a Gaming session that dies at once.

To avoid a loop when the Gaming session fails immediately, three starts within
90 s return to the desktop (`3 demarrages en 90 s …` in `gaming-session.log`).

## KDE Plasma (Fedora 45) and Steam as an RPM

On KDE Plasma the Gaming session uses the **rpm package** `steam` (RPM Fusion
nonfree). The install script installs it when the command is missing: RPM
Fusion is enabled for the current Fedora release (`rpm -E %fedora`, 45
included), then `steam` and `steam-devices` are installed; the Flatpak is only a
fallback if that fails. SDDM autologin
(`/etc/sddm.conf.d/zz-ps5-manager-autologin.conf`) and the session name
(`plasma`) are resolved at runtime, so switching sessions and getting back to
the desktop need no extra configuration.

## HDR / DTM and driver compatibility

Gamescope only enables HDR — and its dynamic tone mapping (DTM) — when all three
conditions hold:

| Condition | Log trace |
|---|---|
| **amdgpu/RADV** driver (NVIDIA and Intel stay on SDR) | `pilote : amd, Mesa 25.x, sortie DP-1 2560x1440` |
| display advertising HDR in its **EDID** (CTA-861 block, extended tag `0x06`) | same |
| output not 4K/60 (10-bit exceeds the link bandwidth) | same |

The session then adds `--hdr-enabled --hdr-itm-enabled` and writes
`HDR/DTM : actif (…)`; otherwise it writes
`HDR/DTM : inactif (<reason>) : sortie SDR 8 bits` and starts Gamescope in 8-bit.
To force or disable HDR: `PS5_GAMING_HDR=1` or `PS5_GAMING_HDR=0` in the session
environment.

KDE's desktop HDR (System Settings > Display) is not handed over to Gamescope:
the session reads the EDID again. If the picture stays washed out in HDR,
restart with `PS5_GAMING_HDR=0`.

## Daily use

```bash
# Switch to the Gaming session (from the desktop)
$ switch-session steam
# or without privileges
$ sudo -n /usr/local/bin/switch-session steam

# Back to the desktop
$ switch-session desktop

# Auto-login: check the configuration
$ cat /etc/sddm.conf.d/zz-ps5-manager-autologin.conf
# cat /etc/lightdm/lightdm.conf

# Switch log
$ tail -f /var/log/ps5-manager/session-switch.log
```

## Uninstall

The `uninstall` script removes: the Wayland session, `gamescope-session`,
`switch-session`, the polkit rule, auto-login and the systemd drop-in. It **keeps**
the packages (`gamescope`, `steam`) and the Steam data.

```bash
# Check what is left
$ ls /usr/share/wayland-sessions/
$ which gamescope-session switch-session
```

## Diagnosis (before any fix)

`tools/diagnostic_gaming.sh` collects, **read-only**, everything needed to find
out why the Gaming session closes immediately — desktop and session variables,
the real display manager, installed sessions (`wayland-sessions` /
`xsessions`), the AccountsService `Session=`, SDDM / LightDM / GDM autologin,
the Gaming Mode files, `/dev/dri` access and groups, the presence of
`gamescope`, `steam` and a Flatpak Steam, the manager logs and the systemd
journal.

```bash
cd /opt/ps5-manager
sudo bash tools/diagnostic_gaming.sh | tee ~/diagnostic-gaming.txt
```

The file contains no password and no Steam data: it can be shared as is. It
changes nothing.

Read section 12 first: `gaming-session.log` tells which of the three cases
happened — `steam introuvable`, `aucun /dev/dri/card* lisible` or
`gamescope termine (code N)`.

## Troubleshooting

| Symptom | Hint |
|---|---|
| Black screen at boot | `journalctl -b -u gdm` (or `sddm`, `lightdm`) and `session-switch.log` |
| Cannot return to the desktop | desktop session not resolved: check `/usr/share/xsessions/` |
| The Gaming session drops straight back to the desktop | `gaming-session.log`: `steam introuvable` (Flatpak Steam), `aucun /dev/dri/card* lisible` (`video`/`render` groups), `Primary child shut down` (no D-Bus bus) or `gamescope termine (code N)` |
| Black screen then “affichage impossible” | Steam enabled HDR at 4K60: `HDR output enabled` followed by `Failed to prepare 1-layer flip` means the link has no 10-bit bandwidth. In Steam: *Settings > Display* → turn HDR off, then start Gaming Mode again |
| Flatpak Steam quits at once | the sandbox needs a D-Bus session bus: the session exports `unix:path=/run/user/<uid>/bus` (or falls back to `dbus-run-session`); check the `bus de session` line in the log |
| `HDR/DTM : inactif` while the display is HDR | HDR is only enabled on amdgpu, with an HDR EDID and outside 4K/60: check the `pilote :` line and the reason in brackets; `PS5_GAMING_HDR=1` forces a try |
| `launch: Primary child shut down!` then back to the desktop | a Steam instance is still running and swallows the launch: the session closes it before starting (`Steam tourne deja …`). Otherwise read the tail of `~/.steam/error.log`, which the session appends to the log, and the Big Picture retry (`-gamepadui`) that follows an exit within 15 s |
| Switching asks for the password and the session | SDDM must have `Relogin=true` in `/etc/sddm.conf.d/zz-ps5-manager-autologin.conf`: re-run the Gaming mode install, then check `session-switch.log` (`auto-connexion` or `redemarrage de sddm`) |
| Black screen and a log stopping at “lancement : gamescope …” | Gamescope's output is now mirrored live: start Gaming Mode again and re-read the log. Check `terminal actif :` (Gamescope must run on the session's terminal), `processus sur /dev/dri/card0 :` (no other process may hold the card) and `gamescope :` (build version) |
| `gamescope: unrecognized option` with HDR | the installed build rejects the HDR options: the log shows `HDR/DTM : desactive (…)` then a second `lancement : gamescope …` line without HDR — that is the intended 8-bit SDR fallback. The inverse tone mapping name is taken from `gamescope --help`; check the version with `gamescope --version` |
| Washed-out or white picture in HDR | the tone mapping does not match the display: restart with `PS5_GAMING_HDR=0` (SDR) and leave HDR off in Steam |
| Steam rpm missing on KDE Plasma | re-run the Gaming mode install (RPM Fusion + `steam`) or install Steam from the app store, then check `Steam rpm : …` in the log |
| `switch-session` asks for a password | polkit rule missing: re-run the install script |
| Steam does not start in Big Picture | run `steam -gamepadui` in a terminal to see the error |
| Two “Gaming” sessions | leftover script from another desktop: run the matching `uninstall` |
