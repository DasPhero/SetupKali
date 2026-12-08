# kali-setup.sh

Set up a fresh Kali VM **or** dedicated Kali server (headless / remote) in one go. Modular and idempotent (safe to re-run as often as needed).

```bash
chmod +x kali-setup.sh
sudo ./kali-setup.sh                                      # default profile: vm
sudo ./kali-setup.sh --profile server                     # dedicated / headless Kali server
sudo ./kali-setup.sh --only vm                            # VM fixes only
sudo ./kali-setup.sh --only docker,remote,firewall,tailscale
sudo ./kali-setup.sh --profile server --skip pimp,guide   # server without pimpmykali and guide extras
./kali-setup.sh --list                                    # list profiles and modules
```

## Profiles

| Profile | Modules | Use Case |
|---|---|---|
| `vm` *(default)* | `base vm pimp tools links guide doubleagent firefox extras` | Standard Kali VM (VMware / VirtualBox / KVM) |
| `server` | `base pimp docker tools links guide doubleagent firefox remote firewall extras tailscale` | Dedicated / headless remote Kali server (bare-metal, homelab, cloud/VPS) |
| `all` | all modules including `vm` and server modules | Full installation |

## Configuration

All settings live in the **CONFIG block** at the top of [kali-setup.sh](kali-setup.sh) — no environment variables required:

| Variable | Description |
|---|---|
| `DEFAULT_PROFILE` | Default profile when `--profile` is omitted: `vm`, `server`, or `all` |
| `DOUBLEAGENT_REPO` | Git URL of your DoubleAgent repo (private repo: SSH URL) |
| `GITHUB_TOKEN` | Optional; raises the GitHub API limit from 60 to 5000 requests/h |
| `BURP_HOST` / `BURP_PORT` | Burp listener for the FoxyProxy profile and CA download |
| `CAIDO_SERVICE` | `1` installs & auto-starts `caido.service` (`systemd`) on boot |
| `CAIDO_PORT` | Listening port for Caido CLI (default: `8081`, avoids clashing with Burp on `8080`) |
| `CAIDO_BIND` | `127.0.0.1` (localhost + SSH port-forwarding only) or `0.0.0.0` (also Tailscale / VM / router port-forwarding) |
| `VBOX_MODE` | `apt` (Kali packages) or `iso` (Guest Additions CD) |
| `INSTALL_C2` | `1` installs Sliver + Havoc |
| `INSTALL_EXEGOL` | `1` installs Exegol via `pipx` in the `docker` module |
| `KASM_VER` | KasmVNC release version (e.g. `1.5.0`) or `latest` to auto-detect |
| `LAN_SUBNET` | Local network subnet for SSH fallback in UFW (default: `192.168.0.0/16`) |
| `FIREWALL_MODE` | `zerotrust` (GUI only via Tailscale/SSH tunnel) or `minimal` (RDP/KasmVNC also open on LAN) |
| `UFW_ALLOW_TUN0` | `1` allows incoming traffic on `tun0` (reverse shells / HTTP servers over pentest VPNs) |
| `OPT` / `LOG` | Base tool directory and log file |

Log file: `/var/log/kali-setup.log`. On VMs, reboot afterwards and take a `Clean - <Date>` snapshot.

## Modules

| Module | Profile | What it does |
|---|---|---|
| `base` | `vm`, `server` | full-upgrade, build tools, kernel headers, pipx, Go, tmux, SecLists, unpack rockyou |
| `vm` | `vm` | detects VMware / VirtualBox / KVM and installs guest tools + fixes (see below) |
| `pimp` | `vm`, `server` | clones pimpmykali to `/opt/pimpmykali`, runs with `--autonoroot` |
| `docker` | `server` | official Docker CE repo (Debian `bookworm`), Compose v2, Buildx, removes `docker.io` conflicts, optional Exegol |
| `tools` | `vm`, `server` | `/opt` toolkit + curated pentest tools incl. `caido-cli` / `caido` + auto-start `caido.service` (layout below) |
| `links` | `vm`, `server` | symlinks in `/opt` to frequently used folders under `/usr/share` (list below) |
| `guide` | `vm`, `server` | tools from Reference Guide V4 & recon/web extras (`naabu`, `dnsx`, `katana`, …) |
| `doubleagent` | `vm`, `server` | clones `DOUBLEAGENT_REPO` to `/opt/DoubleAgent` and runs `scripts/install-linux.sh` |
| `firefox` | `vm`, `server` | `policies.json`: force-install FoxyProxy, import Burp CA, disable telemetry |
| `remote` | `server` | `openssh-server`, XRDP (`mstsc.exe`, `~/.xsession` → XFCE), and KasmVNC (browser GUI on `:8444`) |
| `firewall` | `server` | UFW Zero-Trust (`tailscale0` + LAN SSH fallback) or `minimal` (GUI also open on LAN) |
| `extras` | `vm`, `server` | `newbox` (incl. `loot_sensitive`), `addhost`, `timesync-dc`, `caido-serve`, `kalihelp`, aliases (`ts0`/`myip`), tmux, disable screen lock |
| `tailscale` | `server` | installs Tailscale and runs `tailscale up --ssh` (WireGuard mesh + Web-SSH console) |

## Remote / Headless Kali Server

For dedicated Kali servers (bare-metal, mini-PC, homelab host, or headless VM — including behind NAT / DS-Lite / CGNAT), controlled remotely from a client (including AI agents such as Claude/Gemini over SSH/MCP) or from a locked-down work laptop (SSH tunnel + KasmVNC in the browser):

- **Full Handbook & Architecture Guide:** [docs/remote-server.md](docs/remote-server.md)
  - Remote access via Tailscale (including behind DS-Lite / CGNAT)
  - Access from locked-down work machines without admin rights (IPv6 SSH, Tailscale Web-SSH, `ssh -L 8444:localhost:8444` + KasmVNC)
  - Connecting AI agents (Claude Desktop / Claude Code / Gemini CLI / Remote-SSH) via SSH key & `ssh-mcp` + OPSEC rules (`loot_sensitive/`, `tmux`)
  - Daily workflow (RDP, `~/thinclient_drives/`, KasmVNC) & Docker/Exegol quick reference

**Important notes after running `--profile server`:**
1. **Re-login or reboot** so the `docker` group takes effect (`docker run --rm hello-world`).
2. **Initialize KasmVNC once:** run `vncserver` as your normal user (sets the web UI password, port `8444`).
3. **Headless XRDP rule:** do not leave a local user logged in on the physical console (otherwise RDP shows a black screen).
4. **Docker vs. UFW & pimpmykali:** always bind published container ports to `127.0.0.1` (`-p 127.0.0.1:8080:80`), as Docker bypasses UFW for `0.0.0.0` bindings. Do not run pimpmykali's `docker.io` fix after `docker` (in the `server` profile, `pimp` intentionally runs before `docker`).

## /opt Layout

```
/opt/privesc/linux     linpeas.sh, pspy32/64, les.sh, lse, cdk
/opt/privesc/windows   winPEAS*, PrintSpoofer, GodPotato, JuicyPotatoNG, RunasCs, Ghostpack (Rubeus, Seatbelt, Certify...), mimikatz, nc.exe, PowerSploit, nishang
/opt/pivot             ligolo-ng agents (Linux/Win), chisel (Linux/Win)
/opt/ad                SharpHound, kerbrute, username-anarchy, ntlm_theft
/opt/web               jwt_tool, SSTImap, graphw00f
/opt/wordlists         seclists + rockyou
```

## Links in /opt (module `links`)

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

If a target path does not exist, the symlink is skipped and logged.

`serve-priv` starts an HTTP server directly in `/opt/privesc`.

## VM Fixes

**VMware: invisible mouse cursor, missing icons**
- Cause: hardware cursor bug in the `vmwgfx` driver (kernels 6.16 to 6.17.11) or VMware Workstation 25.x.
- The script writes `/etc/X11/xorg.conf.d/20-swcursor.conf` (software cursor), reinstalls cursor/icon themes, rebuilds icon caches, and runs `xrandr --auto` on login.
- If issues persist: disable 3D acceleration in VMware settings and update the kernel.

**VirtualBox: Guest Additions not working**
- Most common causes: mixed Kali packages and ISO Guest Additions, Extension Pack version mismatch with VirtualBox, Clipboard/DnD disabled in VM settings, wrong graphics controller.
- The script cleans up mixed installations, installs one variant cleanly, adds the user to `vboxsf`, and starts the `VBoxClient` services on login.
- Check host-side settings: VMSVGA (or VBoxSVGA on bugs), 128 MB VRAM, bidirectional Clipboard + DnD, Extension Pack matching the exact VirtualBox version.

## Caido (Client/Server Web Proxy)

When `CAIDO_SERVICE=1` (default), `mod_tools` installs `caido-cli` and enables a `systemd` unit (`caido.service`) running as your normal user on `CAIDO_BIND:CAIDO_PORT` (default `127.0.0.1:8081`, auto-started on boot):

- **Localhost (on the Kali box):** open `http://127.0.0.1:8081` in a browser or Caido Desktop.
- **From another PC via SSH port-forwarding (works with `CAIDO_BIND="127.0.0.1"`):**
  ```bash
  ssh -L 8081:127.0.0.1:8081 kali-server
  ```
  Then open `http://127.0.0.1:8081` locally (browser or Caido Desktop).
- **Direct via Tailscale or VM/router port-forwarding:** set `CAIDO_BIND="0.0.0.0"` in the CONFIG block and re-run `sudo ./kali-setup.sh --only tools` (on `--profile server`, UFW `zerotrust` still restricts it to Tailscale + localhost).
- **Service management:** `sudo systemctl status|restart|stop caido` · `journalctl -u caido -f`.

## Firefox

- FoxyProxy is force-installed via enterprise policy. The Burp profile is provided via `3rdparty` policy; if FoxyProxy does not pick it up automatically: Options > Import > `~/foxyproxy-burp.json`.
- Burp CA: fetched automatically if Burp is already running during setup. Otherwise start Burp and run `sudo burp-cert`.
- Verify via `about:policies` in Firefox.

## Helpers

`kalihelp` lists all helpers, aliases, remote-server/Docker commands, and folders (`kalihelp serve` filters the output).

```bash
newbox htb Vintage 10.129.1.2   # folder (+ loot_sensitive/) + notes.md + /etc/hosts entry vintage.htb
addhost 10.129.1.2 dc01.vintage.htb vintage.htb
addhost --clean                 # remove all entries added by addhost
timesync-dc 10.129.1.2          # sync clock to DC (Kerberos clock skew)
timesync-dc --restore
caido-serve [port]              # start headless Caido server on 127.0.0.1 (or --ts for Tailscale IP)
myip / tun0 / ts0 / serve / listen 4444 / rev / cdb
```
