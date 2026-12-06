# kali-setup.sh

Frische Kali-VM einrichten (Skript-Ausgaben und Kommentare auf Englisch), modular und idempotent (kann beliebig oft laufen).

```bash
chmod +x kali-setup.sh
sudo ./kali-setup.sh                                   # alles
sudo ./kali-setup.sh --only vm                         # nur VM-Fixes
sudo ./kali-setup.sh --skip pimp,guide                 # ohne pimpmykali und Guide-Extras
```

Einstellungen stehen im **CONFIG-Block** oben im Skript, keine Umgebungsvariablen nötig:

| Variable | Bedeutung |
|---|---|
| `DOUBLEAGENT_REPO` | Git-URL deines DoubleAgent-Repos (privat: SSH-URL) |
| `GITHUB_TOKEN` | optional, hebt das GitHub-API-Limit an |
| `BURP_HOST` / `BURP_PORT` | Burp-Listener für FoxyProxy und CA-Download |
| `VBOX_MODE` | `apt` (Kali-Pakete) oder `iso` (Guest-Additions-CD) |
| `INSTALL_C2` | `1` installiert Sliver + Havoc |
| `OPT` / `LOG` | Tool-Ordner und Logdatei |

Log: `/var/log/kali-setup.log`. Danach rebooten und Snapshot "Clean - <Datum>" anlegen.

## Module

| Modul | Was passiert |
|---|---|
| `base` | full-upgrade, Build-Tools, Header, pipx, Go, tmux, SecLists, rockyou entpacken |
| `vm` | erkennt VMware / VirtualBox / KVM und richtet Gasttools ein, inkl. Fixes (siehe unten) |
| `pimp` | klont pimpmykali nach `/opt/pimpmykali`, läuft mit `--autonoroot` |
| `tools` | Toolkit in `/opt` (Struktur siehe unten) |
| `links` | Symlinks in `/opt` auf oft gebrauchte Ordner aus `/usr/share` (siehe unten) |
| `guide` | Tools aus dem Reference Guide V4, die Kali nicht von Haus aus hat |
| `doubleagent` | klont `DOUBLEAGENT_REPO` (aus dem CONFIG-Block) nach `/opt/DoubleAgent` und führt `scripts/install-linux.sh` aus |
| `firefox` | policies.json: FoxyProxy installieren, Burp-CA importieren, Telemetrie aus |
| `extras` | `newbox`, `addhost`, `timesync-dc`, Aliases, tmux, Bildschirmsperre aus |

## /opt Struktur

```
/opt/privesc/linux     linpeas.sh, pspy32/64, les.sh, lse, cdk
/opt/privesc/windows   winPEAS*, PrintSpoofer, GodPotato, JuicyPotatoNG, RunasCs, Ghostpack (Rubeus, Seatbelt, Certify...), mimikatz, nc.exe, PowerSploit, nishang
/opt/pivot             ligolo-ng Agents (Linux/Win), chisel (Linux/Win)
/opt/ad                SharpHound, kerbrute, username-anarchy, ntlm_theft
/opt/web               jwt_tool, SSTImap, graphw00f
/opt/wordlists         seclists + rockyou
```

## Links in /opt (Modul `links`)

```
/opt/webshells          -> /usr/share/webshells
/opt/laudanum           -> /usr/share/laudanum
/opt/nishang            -> /usr/share/nishang
/opt/windows-resources  -> /usr/share/windows-resources
/opt/windows-binaries   -> /usr/share/windows-resources/binaries
/opt/mimikatz           -> /usr/share/windows-resources/mimikatz
/opt/powersploit        -> /usr/share/windows-resources/powersploit
/opt/peass              -> /usr/share/peass
/opt/wordlists-kali     -> /usr/share/wordlists
/opt/SecLists           -> /usr/share/seclists
/opt/hashcat-rules      -> /usr/share/hashcat/rules
/opt/john               -> /usr/share/john
/opt/exploitdb          -> /usr/share/exploitdb
/opt/nmap-scripts       -> /usr/share/nmap/scripts
/opt/msf-modules        -> /usr/share/metasploit-framework/modules
/opt/responder          -> /usr/share/responder
```

Fehlt ein Ziel, wird der Link übersprungen und im Log vermerkt.

`serve-priv` startet direkt einen HTTP-Server in `/opt/privesc`.

## VM-Fixes

**VMware: Mauszeiger unsichtbar, Icons fehlen**
- Ursache: Hardware-Cursor-Bug im `vmwgfx`-Treiber (Kernel 6.16 bis 6.17.11) bzw. VMware Workstation 25.x.
- Skript schreibt `/etc/X11/xorg.conf.d/20-swcursor.conf` (Software-Cursor), installiert Cursor/Icon-Themes neu, baut Icon-Caches neu, setzt `xrandr --auto` beim Login.
- Wenn es weiter spinnt: in VMware die 3D-Beschleunigung ausschalten und Kernel aktualisieren.

**VirtualBox: Guest Additions gehen nicht**
- Häufigste Ursachen: Kali-Paket und ISO-Additions gemischt installiert, Extension Pack hat andere Version als VirtualBox, Clipboard/DnD in den VM-Einstellungen aus, falscher Grafikcontroller.
- Skript räumt Mischinstallationen auf, installiert eine Variante sauber, setzt Gruppe `vboxsf`, startet die VBoxClient-Dienste beim Login.
- Host-Seite selbst prüfen: VMSVGA (bei Bugs VBoxSVGA), 128 MB VRAM, Clipboard + DnD bidirektional, Extension Pack exakt gleiche Version.

## Firefox

- FoxyProxy wird per Policy zwangsinstalliert. Das Burp-Profil wird per `3rdparty`-Policy mitgegeben; falls FoxyProxy das nicht übernimmt: Optionen > Import > `~/foxyproxy-burp.json`.
- Burp-CA: wird automatisch geholt, wenn Burp beim Lauf schon offen ist. Sonst Burp starten und `sudo burp-cert` ausführen.
- Kontrolle: `about:policies` in Firefox.

## Helfer

`kalihelp` listet alle Helfer, Aliases und Ordner auf (`kalihelp serve` filtert).

```bash
newbox htb Vintage 10.129.1.2   # Ordner + notes.md + /etc/hosts-Eintrag vintage.htb
addhost 10.129.1.2 dc01.vintage.htb vintage.htb
addhost --clean                 # alle Einträge von addhost entfernen
timesync-dc 10.129.1.2          # Uhr an DC angleichen (Kerberos Clock Skew)
timesync-dc --restore
myip / tun0 / serve / listen 4444 / rev / cdb
```
