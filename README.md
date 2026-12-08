# kali-setup.sh

Frische Kali-VM **oder** dedizierten Kali-Server (Headless / Remote) in einem Durchgang einrichten (Skript-Ausgaben und Kommentare auf Englisch), modular und idempotent (kann beliebig oft laufen).

```bash
chmod +x kali-setup.sh
sudo ./kali-setup.sh                                      # Standard-Profil: vm
sudo ./kali-setup.sh --profile server                     # dedizierter / Headless Kali-Server
sudo ./kali-setup.sh --only vm                            # nur VM-Fixes
sudo ./kali-setup.sh --only docker,remote,firewall,tailscale
sudo ./kali-setup.sh --profile server --skip pimp,guide   # Server ohne pimpmykali und Guide-Extras
./kali-setup.sh --list                                    # Profile und Module anzeigen
```

## Profile

| Profil | Module | Einsatz |
|---|---|---|
| `vm` *(Standard)* | `base vm pimp tools links guide doubleagent firefox extras` | Klassische Kali-VM (VMware / VirtualBox / KVM) |
| `server` | `base pimp docker tools links guide doubleagent firefox remote firewall extras tailscale` | Dedizierter / Headless Remote Kali-Server (Bare-Metal, Homelab, Cloud/VPS) |
| `all` | alle Module inkl. `vm` und Server-Modulen | Vollausstattung |

## Konfiguration

Einstellungen stehen im **CONFIG-Block** oben in [kali-setup.sh](kali-setup.sh), keine Umgebungsvariablen nötig:

| Variable | Bedeutung |
|---|---|
| `DEFAULT_PROFILE` | Standardprofil ohne `--profile`: `vm`, `server` oder `all` |
| `DOUBLEAGENT_REPO` | Git-URL deines DoubleAgent-Repos (privat: SSH-URL) |
| `GITHUB_TOKEN` | optional, hebt das GitHub-API-Limit an |
| `BURP_HOST` / `BURP_PORT` | Burp-Listener für FoxyProxy und CA-Download |
| `VBOX_MODE` | `apt` (Kali-Pakete) oder `iso` (Guest-Additions-CD) |
| `INSTALL_C2` | `1` installiert Sliver + Havoc |
| `INSTALL_EXEGOL` | `1` installiert Exegol per `pipx` im Modul `docker` |
| `KASM_VER` | KasmVNC-Version (z. B. `1.5.0`) oder `latest` für automatische Erkennung |
| `LAN_SUBNET` | Lokales Netzwerk-Subnetz für SSH-Fallback in UFW (Standard: `192.168.0.0/16`) |
| `FIREWALL_MODE` | `zerotrust` (GUI nur via Tailscale/SSH-Tunnel) oder `minimal` (RDP/KasmVNC auch im LAN) |
| `UFW_ALLOW_TUN0` | `1` erlaubt eingehenden Traffic auf `tun0` (Reverse Shells / HTTP-Server im Pentest-VPN) |
| `OPT` / `LOG` | Tool-Ordner und Logdatei |

Log: `/var/log/kali-setup.log`. Bei VMs danach rebooten und Snapshot `Clean - <Datum>` anlegen.

## Module

| Modul | Profil | Was passiert |
|---|---|---|
| `base` | `vm`, `server` | full-upgrade, Build-Tools, Header, pipx, Go, tmux, SecLists, rockyou entpacken |
| `vm` | `vm` | erkennt VMware / VirtualBox / KVM und richtet Gasttools ein, inkl. Fixes (siehe unten) |
| `pimp` | `vm`, `server` | klont pimpmykali nach `/opt/pimpmykali`, läuft mit `--autonoroot` |
| `docker` | `server` | offizielles Docker-CE-Repo (Debian `bookworm`), Compose v2, Buildx, entfernt `docker.io`-Konflikte, optional Exegol |
| `tools` | `vm`, `server` | Toolkit in `/opt` + kuratierte Pentest-Tools (Struktur siehe unten) |
| `links` | `vm`, `server` | Symlinks in `/opt` auf oft gebrauchte Ordner aus `/usr/share` (siehe unten) |
| `guide` | `vm`, `server` | Tools aus dem Reference Guide V4 & Recon/Web-Extras (`naabu`, `dnsx`, `katana`, …) |
| `doubleagent` | `vm`, `server` | klont `DOUBLEAGENT_REPO` nach `/opt/DoubleAgent` und führt `scripts/install-linux.sh` aus |
| `firefox` | `vm`, `server` | policies.json: FoxyProxy installieren, Burp-CA importieren, Telemetrie aus |
| `remote` | `server` | `openssh-server`, XRDP (`mstsc.exe`, `~/.xsession` → XFCE) und KasmVNC (Browser-GUI auf `:8444`) |
| `firewall` | `server` | UFW Zero-Trust (`tailscale0` + LAN-SSH-Fallback) oder `minimal` (GUI auch im LAN) |
| `extras` | `vm`, `server` | `newbox` (inkl. `loot_sensitive`), `addhost`, `timesync-dc`, `kalihelp`, Aliases (`ts0`/`myip`), tmux, Bildschirmsperre aus |
| `tailscale` | `server` | installiert Tailscale und startet `tailscale up --ssh` (WireGuard-Mesh + Web-SSH-Konsole) |

## Remote / Headless Kali-Server

Für dedizierte Kali-Server (Bare-Metal, Mini-PC, Homelab-Host oder Headless-VM – auch hinter NAT / DS-Lite / CGNAT), die remote von einem Client (inkl. KI-Agenten wie Claude/Gemini über SSH/MCP) oder von einem verwalteten Arbeitsrechner (SSH-Tunnel + KasmVNC im Browser) gesteuert werden:

- **Komplettes Handbuch & Architekturkonzept:** [docs/remote-server.md](docs/remote-server.md)
  - Fernzugriff über Tailscale (auch hinter DS-Lite / CGNAT)
  - Zugriff von verwalteten Arbeitsrechnern ohne Admin-Rechte (IPv6-SSH, Tailscale Web-SSH, `ssh -L 8444:localhost:8444` + KasmVNC)
  - KI-Agenten (Claude Desktop / Claude Code / Gemini CLI / Remote-SSH) per SSH-Key & `ssh-mcp` anbinden + OPSEC-Regeln (`loot_sensitive/`, `tmux`)
  - Täglicher Workflow (RDP, `~/thinclient_drives/`, KasmVNC) & Docker/Exegol-Schnellreferenz

**Wichtige Hinweise nach `--profile server`:**
1. **Neu einloggen / rebooten**, damit die `docker`-Gruppe greift (`docker run --rm hello-world`).
2. **KasmVNC einmalig einrichten:** Als normaler User `vncserver` starten (setzt Web-Passwort, Port `8444`).
3. **Headless-Regel für XRDP:** Keinen lokalen Benutzer an der physischen Konsole eingeloggt lassen (sonst bleibt RDP schwarz).
4. **Docker vs. UFW & pimpmykali:** Container-Ports immer an `127.0.0.1` binden (`-p 127.0.0.1:8080:80`), da Docker UFW für `0.0.0.0`-Bindings umgeht. Nach `docker` nicht nachträglich pimpmykalis `docker.io`-Fix ausführen (im `server`-Profil läuft `pimp` deshalb bewusst vor `docker`).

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

`kalihelp` listet alle Helfer, Aliases, Remote-Server-/Docker-Kommandos und Ordner auf (`kalihelp serve` filtert).

```bash
newbox htb Vintage 10.129.1.2   # Ordner (+ loot_sensitive/) + notes.md + /etc/hosts-Eintrag vintage.htb
addhost 10.129.1.2 dc01.vintage.htb vintage.htb
addhost --clean                 # alle Einträge von addhost entfernen
timesync-dc 10.129.1.2          # Uhr an DC angleichen (Kerberos Clock Skew)
timesync-dc --restore
myip / tun0 / ts0 / serve / listen 4444 / rev / cdb
```
