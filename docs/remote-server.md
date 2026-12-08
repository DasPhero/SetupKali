# Handbook & Architecture Guide: Zero-Trust Remote Kali Server

Reference handbook and setup guide for running a dedicated Kali server (bare-metal, mini-PC, homelab host, or headless VM) as an always-available, isolated pentest server. Your client machine stays 100% clean, AI agents (Claude / Gemini) control the server securely over SSH, and you eliminate VirtualBox Guest Additions breakage before every engagement.

> **Automation:** The complete server setup from Chapter 4 is built directly into [kali-setup.sh](../kali-setup.sh) via `--profile server` (`docker`, `remote`, `firewall`, `tailscale`, plus all standard pentest modules).

---

## 1. Prerequisites (Checklist)

### Target Host & Preparation

- **Dedicated Kali host / server:** Recommended minimum 16 GB RAM and a 256 GB+ SSD, ideally connected over Ethernet.
- **Installation:** Kali Linux 64-bit installer (bare-metal USB or server VM); select **XFCE** as the desktop environment and enable the **SSH server** during installation.
- **Headless operation:** Once SSH and Tailscale are running, monitor and keyboard are no longer required.

### Software & Accounts (free)

- **Tailscale account:** For your private mesh network (sign in via Google, Microsoft, or GitHub at [tailscale.com](https://tailscale.com)).
- **On the client (Windows / macOS / Linux):**
  - Built-in OpenSSH client (pre-installed on Windows 10/11, macOS, and Linux).
  - Node.js (optional, if using MCP servers for Claude Desktop / Gemini).
  - An AI agent (e.g. Claude Desktop, Claude Code, Gemini CLI, or an editor like VS Code / Cursor / Zed).

---

## 2. Remote Access via Tailscale (Including Behind DS-Lite / CGNAT)

### The Residential ISP Problem (DS-Lite / CGNAT)

Many cable and fiber connections use Dual-Stack Lite (DS-Lite) or Carrier-Grade NAT (CGNAT):

- **IPv4:** Multiple subscribers share a single public IPv4 address. Traditional router port forwarding over IPv4 does not work because incoming packets are dropped at the ISP.
- **IPv6:** Each device on the local network typically receives its own globally routable public IPv6 address.

### How Tailscale Solves This

Tailscale is a WireGuard-based zero-config mesh VPN. Instead of exposing ports on your router to the public internet:

1. **No open inbound ports required:** The Tailscale daemon runs in the background on both the Kali server and your client, maintaining outbound connections to Tailscale's coordination servers.
2. **Direct peer-to-peer connection (IPv6 / NAT traversal):** When you connect remotely, client and server exchange endpoint information. When IPv6 connectivity is available, Tailscale automatically establishes a direct, end-to-end encrypted WireGuard tunnel (point-to-point, full speed).
3. **NAT hole punching & DERP relay fallback:** Even on restrictive networks or IPv4-only hotel Wi-Fi, Tailscale uses UDP hole punching to traverse CGNAT. If a strict firewall blocks direct UDP entirely, Tailscale relays the encrypted traffic through its DERP servers so connectivity still works.
4. **Stable private IP:** The server receives a permanent Tailscale IP in the `100.x.y.z` range that never changes, regardless of ISP IP rotations.

---

## 3. Special Case: Access from a Locked-Down Work Machine (SSH Client & Browser Only)

On a strictly managed corporate laptop, you often have no admin privileges and cannot install Tailscale or a VPN client, but you do have the built-in terminal (`ssh`) and a web browser.

Three options, ordered by simplicity:

### Option A: Direct IPv6 SSH Through the Router (No Extra Software)

If your connection provides a public IPv6 address, you can expose SSH (on a high, non-standard port such as `54322`) over IPv6 — **strictly with SSH key authentication only (password login disabled!).**

1. In your router, add an IPv6 firewall rule allowing TCP port `54322` to the Kali server.
2. Connect from the client:

   ```bash
   ssh -p 54322 kali@<server-ipv6-address>
   ```

**Caveat:** Only works when the client's current network (e.g. home Wi-Fi or mobile hotspot) also supports IPv6. IPv4-only corporate networks cannot reach IPv6 addresses.

### Option B: Portable Tailscale Web-SSH in the Browser (Zero Client Installation)

Tailscale includes a **Tailscale Web-SSH Console**.

When Tailscale on the Kali server was started with `--ssh` (done automatically by the `tailscale` module), simply open `login.tailscale.com` in your browser, click **SSH…** next to the server, and a full Linux terminal opens right in the browser tab — no privileges or local software required.

### Option C: Native `ssh` + Browser GUI Without Admin Rights

> **What Option C solves:** Options A and B only give you a **text terminal**. Whenever you need graphical tools — Burp Suite, BloodHound, or an isolated browser — Option C brings the **entire graphical Kali desktop into a browser tab** without installing anything on the client and with only a single standard SSH connection visible on the network.

**The idea in one sentence:** The Kali server runs a web desktop (KasmVNC) on port `8444`, blocked from external access by UFW. Using **SSH local port forwarding** (a tunnel), you forward that port through your SSH session so it appears on your client at `localhost:8444`.

**Step by step:**

1. **Prerequisite:** You have an SSH connection to the server (e.g. via Option A over IPv6 or a mobile hotspot). KasmVNC is installed (module `remote`) and listening on port `8444`.

2. In your client terminal (no admin rights needed):

   ```bash
   ssh -L 8444:localhost:8444 kali@<server-ip-or-ipv6>
   ```

   **Breakdown of the command:**
   - `-L` = **L**ocal port forwarding (creates the tunnel).
   - `8444:` (first) = the local port opened **on your client**.
   - `localhost:8444` = the destination **from the Kali server's perspective** (`localhost` is the server itself; port `8444` is KasmVNC).
   - In plain English: "Take everything sent to port `8444` on my client, tunnel it encrypted through SSH, and deliver it to port `8444` on the Kali server."

3. Keep that SSH window **open** so the tunnel stays alive, then open in your browser:

   ```
   https://localhost:8444
   ```

4. You now have a full graphical Kali desktop in a browser tab — including Burp Suite, isolated browser, clipboard sharing, and file upload/download — without running any third-party software on the client.

**Why this is clean and secure:**
- On the wire, there is only **one outbound SSH connection** (no RDP, no VPN client, no installation).
- In `zerotrust` mode, port `8444` is blocked by UFW externally and on the LAN — reachable only via Tailscale or an authenticated SSH tunnel.
- Closing the SSH terminal immediately tears down the tunnel.

> **Note:** `localhost:8444` only works **while** the SSH session remains open. If you close it accidentally, simply re-run the `ssh -L …` command.

---

## 4. Installing the Kali Server

Install Kali Linux (64-bit installer) with **XFCE** and the **SSH server** enabled. Log in once and run the setup script.

### 4.1 Recommended: Automated Setup with `kali-setup.sh --profile server`

Adjust the **CONFIG block** in [kali-setup.sh](../kali-setup.sh) if needed (`LAN_SUBNET`, `FIREWALL_MODE`, `KASM_VER`, `INSTALL_EXEGOL`, `UFW_ALLOW_TUN0`), then run:

```bash
chmod +x kali-setup.sh
sudo ./kali-setup.sh --profile server
```

The `server` profile executes modules in this order:
`base` → `pimp` → `docker` → `tools` → `links` → `guide` → `doubleagent` → `firefox` → `remote` → `firewall` → `extras` → `tailscale`

- **Run only server-specific modules:** `sudo ./kali-setup.sh --only docker,remote,firewall,tailscale`
- **Skip pimpmykali:** `sudo ./kali-setup.sh --profile server --skip pimp`
- **Why `tailscale` runs last:** All lengthy APT and tool installations run completely unattended first; only at the very end does the script pause for the interactive Tailscale browser login.

**One-time post-install steps:**
1. **Log out/in or reboot** so the `docker` group applies, then verify: `docker run --rm hello-world && docker compose version`
2. **Run `vncserver` once as your normal user:** prompts for KasmVNC web UI credentials (listens on `:8444`).
3. **Headless rule:** Do NOT leave a local user logged in on the physical console/monitor, or XRDP will show a black screen.
4. **Note your Tailscale IP:** `tailscale ip -4`
5. **Configure client SSH key & AI agent bridge** (Chapter 5).

---

### 4.2 Module Reference (What Each Server Module Does)

#### Module `remote`: XRDP (for RDP) & KasmVNC (for Browser GUI)

- Installs `openssh-server`, `xrdp`, `xorgxrdp`, `dbus-x11`, writes `xfce4-session` to `~/.xsession`, adds `xrdp` to `ssl-cert`, and enables `xrdp` + `ssh`.
- Downloads the KasmVNC `.deb` package for Kali (configurable via `KASM_VER`, with automatic fallback to the latest GitHub release), installs it, and adds your user to `ssl-cert`.

> **If a pinned KasmVNC release returns 404:** Asset filenames vary across releases (`kali_kali-rolling` vs. `bookworm`). Set `KASM_VER="latest"` in the CONFIG block or check [github.com/kasmtech/KasmVNC/releases](https://github.com/kasmtech/KasmVNC/releases).

#### Module `docker`: Official Docker CE + Compose v2 + Exegol

> **Why not `docker.io` from the Kali repo?** It is often older and does not include modern `docker compose` (v2). `mod_docker` installs from the official Docker CE repository (pinned to Debian `bookworm`, since Docker does not publish a `kali-rolling` repo) — giving you a current daemon plus the Compose and Buildx plugins.

- **pimpmykali ordering:** pimpmykali installs Kali's `docker.io`. In the `server` profile, `pimp` intentionally runs **before** `docker` so `mod_docker` cleanly removes `docker.io` and installs `docker-ce`. Do not run pimpmykali's Docker fix afterwards (package conflict).
- **Docker Compose v2 basics:**
  - The command is `docker compose` (space), **not** legacy `docker-compose` (hyphen, v1).
  - One project per directory: place `compose.yaml` or `docker-compose.yml` inside, then use `docker compose up -d`, `docker compose down`, `docker compose ps`, `docker compose logs -f`.
- **Exegol (`INSTALL_EXEGOL=1`):** Installed automatically via `pipx` to give you clean, isolated per-engagement containers:

  ```bash
  exegol install            # pull base image
  exegol start htb full     # start container "htb" using the full image
  ```

#### Module `firewall`: UFW — Zero-Trust or Minimal

Prevents LAN hosts or accidental router rules from reaching GUI ports (`3389` for RDP, `8444` for KasmVNC):

- `default deny incoming`, `default allow outgoing`
- **LAN SSH fallback (`LAN_SUBNET` → port `22/tcp`):** Ensures you are never locked out even if Tailscale is down.
- **Tailscale interface (`tailscale0`) fully allowed.**
- **`FIREWALL_MODE="zerotrust"` (default):** GUI ports `3389` and `8444` are **blocked on the LAN** — access only over Tailscale or an SSH tunnel.
- **`FIREWALL_MODE="minimal"`:** Also opens `3389` and `8444` for `LAN_SUBNET` (more convenient on trusted LANs, less strict).
- **`UFW_ALLOW_TUN0=1` (optional, default `0`):** Allows incoming connections on `tun0` (e.g. for reverse shells or HTTP servers during HTB/THM/OpenVPN engagements). Alternatively allow manually when needed: `sudo ufw allow in on tun0`.

> **Docker & UFW caveat:** Docker writes its own iptables rules and bypasses UFW when container ports are published on `0.0.0.0` (`-p 8080:80`). Always bind published ports to `127.0.0.1` (`-p 127.0.0.1:8080:80`) and reach them via SSH tunnel or Tailscale so nothing is exposed unintentionally on the LAN.

#### Module `tailscale`: WireGuard Mesh VPN + Web-SSH

Installs Tailscale using the official installer script and runs `sudo tailscale up --ssh` (interactive browser login; also enables the Tailscale Web-SSH Console).

---

## 5. Connecting AI Agents (Claude & Gemini) from Your Client Over SSH

The AI agent runs locally on your client (e.g. Windows/macOS/Linux host), while all pentest tools (`nmap`, `ffuf`, `sqlmap`, `impacket`, etc.) remain isolated on the Kali server behind a dedicated SSH bridge.

**Benefit:** You work comfortably from your daily machine while every real scan or exploit executes remotely on the Kali server. Your client stays completely clean.

### Step 5.1: Set Up a Passwordless SSH Key

On a Windows client (PowerShell; on macOS/Linux use `ssh-keygen` + `ssh-copy-id` analogously):

```powershell
# Create a modern Ed25519 SSH key (press Enter 3x for no passphrase)
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_kali_server

# Copy the public key to the Kali server (100.x.y.z = Tailscale IP)
type $env:USERPROFILE\.ssh\id_kali_server.pub | ssh kali@100.x.y.z "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Add an SSH host alias:** Open or create `~/.ssh/config` (Windows: `C:\Users\<YourUsername>\.ssh\config`) and add:

```sshconfig
Host kali-server
    HostName 100.x.y.z
    User kali
    IdentityFile ~/.ssh/id_kali_server
    ServerAliveInterval 60
    StrictHostKeyChecking accept-new
```

**Test:** Run `ssh kali-server "whoami && id"`. If it immediately returns `kali` without prompting for a password, the bridge is ready.

### Step 5.2: Connect AI Agents to the Kali Server (3 Approaches)

#### Approach A: Via MCP — Claude Desktop, Cursor, Windsurf & Gemini Clients

Requires Node.js on the client (`node -v`). Open your client's MCP config (for Claude Desktop on Windows: `%APPDATA%\Claude\claude_desktop_config.json`) and add the SSH MCP server:

```json
{
  "mcpServers": {
    "kali-server": {
      "command": "npx",
      "args": [
        "-y",
        "ssh-mcp",
        "--host=100.x.y.z",
        "--user=kali",
        "--key=C:/Users/<YourUsername>/.ssh/id_kali_server"
      ]
    }
  }
}
```

> Use forward slashes `/` instead of backslashes `\` in JSON file paths.

**Example prompt:** "Using `kali-server`, run `nmap -sC -sV 10.10.11.24` inside `~/engagements/htb`, read the output, and suggest the next web enumeration steps."

#### Approach B: Local CLI Agents (Claude Code / Gemini CLI / Aider) via Native `ssh`

No MCP plugin required. Because `kali-server` is defined in your SSH config, the agent can invoke `ssh` directly. Add rules in `CLAUDE.md` / `GEMINI.md` in your local workspace:

```markdown
# Pentest Environment Rules
1. NEVER run security scans or exploits locally on this client machine.
2. The full Kali Linux pentest environment is reachable over passwordless SSH as `kali-server`.
3. To execute commands on Kali, always use:
   `ssh kali-server "cd ~/engagements/current_project && <command>"`
4. Always ask for confirmation before running active exploits or brute-force tools.
```

#### Approach C: Editor Remote-SSH (VS Code / Cursor / Zed)

Connect your editor's built-in Remote-SSH extension to `kali-server` and open `/home/kali/engagements`. The UI runs locally while terminal execution and filesystem access happen directly on the Kali server.

### Step 5.3: Golden OPSEC Rules for AI Agents on Engagements

- **Human-in-the-loop approval:** Never run an agent in blind auto-approve/YOLO mode on real client networks. A hallucinated `rm -rf` or aggressive `sqlmap`/DoS scan can cause real outages. Review every command before approving it.
- **Protect sensitive client data (`.claudeignore` / `.aiignore`):** Place captured plaintext credentials, `ntds.dit` dumps, or private keys in `loot_sensitive/` (created automatically by `newbox`) and block AI agents from reading it via ignore files/rules so sensitive client data is never sent to cloud APIs.
- **Decouple long scans with `tmux`:** Long-running scans (`nmap -p-`, `feroxbuster`) often hit MCP/SSH command timeouts (~2 minutes). Instruct the agent to run them in a detached `tmux` session and log to disk:

  ```bash
  ssh kali-server "tmux new-session -d -s scan1 'nmap -p- -oN ~/engagements/htb/nmap_full.txt 10.10.11.24'"
  ```

  Check progress with: `ssh kali-server "cat ~/engagements/htb/nmap_full.txt"`.

---

## 6. Daily Workflow (Cheatsheet)

Once the server is running headless (**important: do not leave a user logged in on the physical console, or RDP will stay black!**):

### Scenario 1: From Your Own Machine / Laptop (Full Comfort + AI Agent)

Tailscale is installed and active on your client.

- **AI agent workflow:** Open your local agent (Claude / Gemini). Using the SSH setup from Chapter 5, it executes commands on the server via `ssh kali-server` or MCP.
- **Manual terminal (90% of the time):** Open your terminal and attach to a persistent `tmux` session:

  ```bash
  ssh -t kali-server "tmux new -A -s pentest"
  ```

- **GUI (Burp Suite, browser, BloodHound) + file sharing:**
  1. Open your RDP client (e.g. `mstsc.exe` on Windows).
  2. Connect to Tailscale IP `100.x.y.z`.
  3. Under **Show Options → Local Resources**, enable Clipboard and under **More → Drives**, share only a dedicated exchange folder/partition (never your entire system drive!).
  4. Save the connection profile as `Kali-Server.rdp`.
  5. Shared files appear immediately on the Kali server under `~/thinclient_drives/`.

- **Caido (Client/Server Web Proxy — auto-started via `caido.service`, no RDP/VNC required!):**
  `mod_tools` installs `caido-cli` and enables `caido.service` to start automatically on boot (`CAIDO_PORT`, default `8081`; `CAIDO_BIND`, default `127.0.0.1`).
  - **Via SSH port-forwarding (default `CAIDO_BIND="127.0.0.1"`):**
    ```bash
    ssh -L 8081:127.0.0.1:8081 kali-server
    ```
    Then open `http://127.0.0.1:8081` in your local browser or **Caido Desktop**.
  - **Direct over Tailscale (or VM/router port-forwarding):**
    Set `CAIDO_BIND="0.0.0.0"` in the CONFIG block of `kali-setup.sh` and re-run `sudo ./kali-setup.sh --only tools` (UFW in `zerotrust` mode still blocks LAN access and allows only `tailscale0` + loopback). Then open `http://<tailscale-ip>:8081` directly in your browser or **Caido Desktop**.
  - **Check status / logs:** `sudo systemctl status caido` · `journalctl -u caido -f`

### Scenario 2: From a Locked-Down Work Machine (SSH Client & Browser Only)

Nothing can be installed on the work machine.

**Method 1: Browser-only (Tailscale Web-Console)**
1. Open `https://login.tailscale.com/admin/machines` in your browser.
2. Click **SSH** next to the Kali server.
3. A terminal opens directly in the browser tab — zero local tools required.

**Method 2: Native SSH Client + Browser GUI (= Option C from Chapter 3)**
1. Open a terminal and start the SSH tunnel for the web desktop (and Caido on `8081`, which is already running via `caido.service`):

   ```bash
   ssh -L 8444:localhost:8444 -L 8081:127.0.0.1:8081 kali@<server-ip-or-ipv6>
   ```

2. In that SSH session, run `vncserver` if KasmVNC is not already running (`https://localhost:8444`). Caido is already available at `http://127.0.0.1:8081`.
3. Full graphical Kali desktop and/or native Caido web UI right inside your browser tabs — zero local installations.

---

## 7. Security Summary: Why Your Client Stays Protected

- **Full execution isolation:** Opening a compromised website in Burp Suite or the Kali browser, or compiling and running an exploit, executes 100% on the Kali server. Your client only receives pixels over RDP/KasmVNC or text output over SSH.
- **Network isolation:** Client/HTB OpenVPN or WireGuard tunnels run strictly on the Kali server. Target networks only ever see the Kali server and cannot reach your local client.
- **No broken VM updates:** No VirtualBox/hypervisor guest drivers sitting between host OS updates and the Linux kernel — client and server update independently.

---

## Appendix: Docker & Exegol Quick Reference

| Purpose | Command |
|---|---|
| Verify installation | `docker run --rm hello-world` · `docker compose version` |
| Start project containers | `docker compose up -d` |
| Stop & remove project containers | `docker compose down` |
| List project containers | `docker compose ps` |
| Follow project logs | `docker compose logs -f` |
| List all running containers | `docker ps` |
| Pull an image | `docker pull <image>` |
| Clean up unused data | `docker system prune` |
| Start an Exegol container | `exegol start <name> full` |
