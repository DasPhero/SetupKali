# Handbuch & Architekturkonzept: Zero-Trust Remote Kali Server

Nachschlagewerk und Setup-Guide, um einen dedizierten Kali-Server (Bare-Metal, Mini-PC, Homelab-Host oder Headless-VM) als hochverfügbaren, isolierten Pentest-Server zu betreiben. Der Arbeits- oder Windows-Rechner bleibt komplett sauber, KI-Agenten (Claude / Gemini) steuern den Server sicher per SSH fern, und es gibt kein VirtualBox-Gast-Erweiterungs-Gefummel mehr vor jedem Engagement.

> **Automatisierung:** Die komplette Server-Einrichtung aus Kapitel 4 ist als Profil `--profile server` direkt in [kali-setup.sh](../kali-setup.sh) integriert (`docker`, `remote`, `firewall`, `tailscale` plus alle Standard-Pentest-Module).

---

## 1. Voraussetzungen (Checkliste)

### Zielsystem & Vorbereitung

- **Dedizierter Kali-Host / Server:** Empfohlen mindestens 16 GB RAM und eine SSD (ab 256 GB), idealerweise per LAN-Kabel angebunden.
- **Installation:** Kali Linux 64-bit Installer (Bare-Metal per USB-Stick oder als Server-VM); im Installer **XFCE** als Desktop wählen und **SSH-Server** aktivieren.
- **Headless-Betrieb:** Sobald SSH und Tailscale laufen, werden Monitor und Tastatur nicht mehr benötigt.

### Software & Accounts (kostenlos)

- **Tailscale-Account:** Für das private Geräte-Netzwerk (Anmeldung z. B. über Google, Microsoft oder GitHub unter [tailscale.com](https://tailscale.com)).
- **Auf dem Client (z. B. Windows / macOS / Linux):**
  - Eingebauter OpenSSH-Client (in Windows 10/11, macOS und Linux vorinstalliert).
  - Node.js (optional, falls MCP-Server für Claude Desktop / Gemini genutzt werden).
  - Ein KI-Agent (z. B. Claude Desktop, Claude Code, Gemini CLI oder ein Editor wie VS Code / Cursor / Zed).

---

## 2. Fernzugriff über Tailscale (auch hinter DS-Lite / CGNAT)

### Das Problem bei privaten Internetanschlüssen (DS-Lite / CGNAT)

Viele Kabel- und Glasfaseranschlüsse nutzen Dual-Stack Lite (DS-Lite) oder Carrier-Grade NAT (CGNAT):

- **IPv4:** Mehrere Kunden teilen sich eine öffentliche IPv4-Adresse. Klassisches Port-Forwarding im Router auf IPv4 funktioniert dann nicht, weil eingehende Anfragen bereits beim Provider blockiert werden.
- **IPv6:** Jedes Gerät im Heimnetz erhält in der Regel eine eigene, öffentlich erreichbare IPv6-Adresse.

### Was macht Tailscale (und warum löst es das Problem)?

Tailscale ist ein auf WireGuard basierendes „Zero-Config Mesh-VPN". Statt im Router Ports ins Internet zu öffnen, passiert Folgendes:

1. **Kein offener Port nötig:** Auf dem Kali-Server und dem Client läuft im Hintergrund der Tailscale-Dienst. Beide halten eine ausgehende Verbindung zu den Koordinations-Servern von Tailscale.
2. **Direktverbindung (IPv6 / NAT Traversal):** Sobald du dich von unterwegs verbindest, tauschen Client und Server ihre Adressdaten aus. Bei vorhandener IPv6-Konnektivität baut Tailscale automatisch einen direkten, Ende-zu-Ende-verschlüsselten WireGuard-Tunnel auf (Punkt-zu-Punkt, ohne Geschwindigkeitsverlust).
3. **Fallback über NAT-Hole-Punching / DERP-Relays:** Selbst in restriktiven Netzen oder ohne IPv6 nutzt Tailscale „UDP Hole Punching", um CGNAT zu durchdringen. Blockiert eine strenge Firewall selbst das, leitet Tailscale den verschlüsselten Traffic über Relay-Server (DERP) weiter.
4. **Feste interne IP:** Der Server bekommt im Tailscale-Netz eine feste IP im Format `100.x.y.z`, die sich nie ändert – unabhängig von wechselnden öffentlichen IPs.

---

## 3. Sonderfall: Zugriff von einem verwalteten Arbeitsrechner (nur SSH-Client & Browser)

Auf einem streng verwalteten Firmen-Laptop hast du oft keine Admin-Rechte und darfst weder Tailscale noch einen VPN-Client installieren, hast aber das normale Terminal (`ssh`) und einen Browser.

Drei Wege – sortiert nach Einfachheit:

### Weg A: Direkt per IPv6 über den Router (ohne Zusatzsoftware)

Wenn der Anschluss eine echte öffentliche IPv6-Adresse bietet, kannst du SSH (auf einem hohen, unauffälligen Port wie `54322`) per IPv6 freigeben – **aber nur mit SSH-Key-Authentifizierung (Passwort-Login strikt deaktiviert!).**

1. Im Router eine IPv6-Freigabe für den Kali-Server auf Port `54322` (TCP) einrichten.
2. Vom Client verbinden:

   ```bash
   ssh -p 54322 kali@<IPv6-des-Servers>
   ```

**Haken:** Funktioniert nur, wenn das Netzwerk, in dem der Client gerade hängt (z. B. Homeoffice-WLAN oder Handy-Hotspot), ebenfalls IPv6 unterstützt. Reine IPv4-Firmennetze können keine IPv6-Adressen ansprechen.

### Weg B: Portable „Tailscale SSH" im Browser (null Installation auf dem Client)

Tailscale bringt eine **Tailscale Web-SSH Console** mit.

Wenn auf dem Kali-Server Tailscale mit dem Flag `--ssh` gestartet wurde (macht das `tailscale`-Modul automatisch), kannst du im Browser `login.tailscale.com` öffnen, beim Server auf „SSH…" klicken, und es öffnet sich direkt im Browser-Tab ein vollwertiges Linux-Terminal. Keinerlei Rechte oder Installation auf dem Client nötig.

### Weg C: Natives `ssh` + grafischer Desktop im Browser ohne Admin-Rechte

> **Was Weg C löst:** Weg A und Weg B geben dir nur ein **Text-Terminal**. Sobald du grafische Tools brauchst – Burp Suite, BloodHound, einen isolierten Browser – holt dir Weg C den **kompletten grafischen Kali-Desktop in einen Browser-Tab**, ohne dass auf dem Client irgendetwas installiert werden muss und ohne dass im Netz mehr sichtbar ist als eine einzelne SSH-Verbindung.

**Die Idee in einem Satz:** Auf dem Kali-Server läuft ein Web-Desktop (KasmVNC) auf Port `8444`, der von außen per UFW gesperrt ist. Per **SSH-Port-Forwarding** („Tunnel") leitest du diesen Port durch die bestehende SSH-Verbindung auf deinen Client, sodass er dort unter `localhost:8444` erreichbar ist.

**Schritt für Schritt:**

1. **Voraussetzung:** Du hast eine SSH-Verbindung zum Server (z. B. über Weg A per IPv6 oder über einen Hotspot). KasmVNC ist installiert (Modul `remote`) und lauscht dort auf Port `8444`.

2. Im Terminal des Clients (keine Admin-Rechte nötig):

   ```bash
   ssh -L 8444:localhost:8444 kali@<IP-oder-IPv6-des-Servers>
   ```

   **Was der Befehl macht, Teil für Teil:**
   - `-L` = **L**ocal Port Forwarding: baut einen Tunnel auf.
   - `8444:` (das erste) = der Port **auf deinem Client**, der lokal geöffnet wird.
   - `localhost:8444` = das Ziel **aus Sicht des Kali-Servers** (`localhost` ist der Server selbst, Port `8444` der KasmVNC-Web-Desktop).
   - Gelesen also: „Alles, was auf meinem Client an Port `8444` ankommt, schiebe verschlüsselt durch SSH und liefere es auf dem Kali-Server an dessen eigenen Port `8444` aus."

3. Solange dieses SSH-Fenster **offen bleibt**, steht der Tunnel. Jetzt im Browser öffnen:

   ```
   https://localhost:8444
   ```

4. Du hast im Browser-Tab deinen kompletten grafischen Kali-Desktop inkl. Burp Suite, isoliertem Browser, Zwischenablage und Datei-Upload/Download – ohne fremde Software auf dem Client.

**Warum das sauber und sicher ist:**
- Nach außen entsteht nur **eine einzige ausgehende SSH-Verbindung** (kein RDP, kein VPN-Client, keine Installation).
- Der GUI-Port `8444` ist per UFW im `zerotrust`-Modus **nur lokal bzw. über Tailscale** erreichbar – von außen oder im LAN kommt niemand direkt dran.
- Schließt du das SSH-Fenster, ist der Tunnel sofort beendet.

> **Hinweis:** `localhost:8444` auf dem Client ist nur aktiv, **während** das SSH-Fenster offen ist. Schließt du es versehentlich, lädt der Browser-Tab ins Leere – dann einfach den `ssh -L …`-Befehl erneut starten.

---

## 4. Installation des Kali-Servers

Installiere Kali Linux (64-bit Installer) mit **XFCE** und aktiviertem **SSH-Server**. Danach einmal einloggen und das Setup starten.

### 4.1 Empfohlen: Automatisch mit `kali-setup.sh --profile server`

Im **CONFIG-Block** von [kali-setup.sh](../kali-setup.sh) bei Bedarf anpassen (`LAN_SUBNET`, `FIREWALL_MODE`, `KASM_VER`, `INSTALL_EXEGOL`, `UFW_ALLOW_TUN0`), dann starten:

```bash
chmod +x kali-setup.sh
sudo ./kali-setup.sh --profile server
```

Das `server`-Profil führt folgende Module in sinnvoller Reihenfolge aus:
`base` → `pimp` → `docker` → `tools` → `links` → `guide` → `doubleagent` → `firefox` → `remote` → `firewall` → `extras` → `tailscale`

- **Einzelne Server-Module nachziehen:** `sudo ./kali-setup.sh --only docker,remote,firewall,tailscale`
- **Ohne pimpmykali:** `sudo ./kali-setup.sh --profile server --skip pimp`
- **Warum `tailscale` ganz am Ende läuft:** So laufen alle langen APT-/Tool-Installationen komplett unbeaufsichtigt durch, und erst zum Schluss pausiert das Skript für den interaktiven Tailscale-Browser-Login.

**Nach dem Durchlauf (einmalig):**
1. **Einmal ab-/anmelden oder neu starten** (damit die `docker`-Gruppe greift), danach testen: `docker run --rm hello-world && docker compose version`
2. **Als normaler User einmalig `vncserver` starten:** Fragt nach User/Passwort für die KasmVNC-Weboberfläche (lauscht auf `:8444`).
3. **Headless betreiben:** KEINEN lokalen User an der physischen Konsole/Monitor eingeloggt lassen, sonst bleibt Windows-RDP (XRDP) schwarz!
4. **Tailscale-IP notieren:** `tailscale ip -4`
5. **Client-SSH-Key & KI-Agenten einrichten** (Kapitel 5).

---

### 4.2 Was die einzelnen Server-Module im Detail tun (Referenz)

#### Modul `remote`: XRDP (für RDP) und KasmVNC (für Browser-GUI)

- Installiert `openssh-server`, `xrdp`, `xorgxrdp`, `dbus-x11`, richtet `~/.xsession` mit `xfce4-session` ein, fügt `xrdp` zur Gruppe `ssl-cert` hinzu und aktiviert `xrdp` + `ssh`.
- Lädt das KasmVNC-`.deb`-Paket für Kali (konfigurierbar über `KASM_VER`, mit automatischem Fallback auf das neueste GitHub-Release) herunter, installiert es und fügt deinen User zur Gruppe `ssl-cert` hinzu.

> **Falls ein bestimmtes KasmVNC-Release 404 wirft:** Die Paket-Namen variieren pro Release (mal `kali_kali-rolling`, mal `bookworm`). Setze `KASM_VER="latest"` im CONFIG-Block oder prüfe [github.com/kasmtech/KasmVNC/releases](https://github.com/kasmtech/KasmVNC/releases).

#### Modul `docker`: Offizielles Docker CE + Compose v2 + Exegol

> **Warum nicht `docker.io` aus dem Kali-Repo?** Das funktioniert zwar, ist aber oft älter und bringt **kein** modernes `docker compose` (v2) mit. `mod_docker` nutzt das offizielle Docker-CE-Repo (gepinnt auf Debian `bookworm`, da Docker kein eigenes `kali-rolling`-Repo anbietet) – aktueller Daemon plus Compose- und Buildx-Plugin aus einer Hand.

- **Achtung pimpmykali-Reihenfolge:** Pimpmykali installiert standardmäßig `docker.io` aus dem Kali-Repo. Im `server`-Profil läuft `pimp` deshalb bewusst **vor** `docker`, sodass `mod_docker` vorhandenes `docker.io` sauber entfernt und durch `docker-ce` ersetzt. Führe nach `mod_docker` nicht nachträglich den Docker-Fix in pimpmykali aus (Paketkonflikt!).
- **Merksätze zu Docker Compose v2:**
  - Der Befehl heißt `docker compose` (mit Leerzeichen), **nicht** mehr `docker-compose` (v1, veraltet).
  - Ein Projekt pro Ordner: `compose.yaml` bzw. `docker-compose.yml` hineinlegen, dann `docker compose up -d` / `docker compose down` / `docker compose ps` / `docker compose logs -f`.
- **Exegol (`INSTALL_EXEGOL=1`):** Wird automatisch per `pipx` installiert und gibt dir pro Projekt einen sauberen, isolierten Pentest-Container:

  ```bash
  exegol install            # Basis-Image laden
  exegol start htb full     # Container "htb" aus dem Full-Image starten
  ```

#### Modul `firewall`: UFW – „Zero Trust" oder „Minimal"

Damit niemand aus dem lokalen Netz oder über eine versehentliche Router-Freigabe an die GUI-Ports (`3389` für RDP, `8444` für KasmVNC) herankommt:

- `default deny incoming`, `default allow outgoing`
- **SSH-Fallback aus dem LAN (`LAN_SUBNET` → Port `22/tcp`):** Damit du dich nie aussperrst, selbst wenn Tailscale offline ist.
- **Tailscale-Interface (`tailscale0`) komplett erlaubt.**
- **`FIREWALL_MODE="zerotrust"` (Standard):** GUI-Ports `3389` und `8444` sind im LAN **gesperrt** – Zugriff nur über Tailscale-IP oder SSH-Tunnel.
- **`FIREWALL_MODE="minimal"`:** Öffnet zusätzlich `3389` und `8444` für `LAN_SUBNET` (bequemer im LAN, weniger dicht).
- **`UFW_ALLOW_TUN0=1` (optional, Standard `0`):** Erlaubt eingehende Verbindungen über `tun0` (z. B. für Reverse Shells oder HTTP-Server bei HTB/THM/OpenVPN-Engagements). Alternativ manuell bei Bedarf: `sudo ufw allow in on tun0`.

> **Hinweis zu Docker & UFW:** Docker schreibt eigene iptables-Regeln und umgeht UFW, wenn du Container-Ports mit `-p 0.0.0.0:PORT:...` veröffentlichst. Binde Container-Ports immer an `127.0.0.1` (z. B. `-p 127.0.0.1:8080:80`) und erreiche sie per SSH-Tunnel oder Tailscale – dann bleibt nichts ungewollt im LAN offen.

#### Modul `tailscale`: WireGuard Mesh-VPN + Web-SSH

Installiert Tailscale über das offizielle Installationsskript und startet `sudo tailscale up --ssh` (interaktiver Login im Browser, aktiviert gleichzeitig die Tailscale Web-SSH Console).

---

## 5. KI-Agenten (Claude & Gemini) vom Client aus per SSH einbinden

Der KI-Agent läuft direkt auf dem Client (z. B. Windows-Host), die Pentest-Tools (`nmap`, `ffuf`, `sqlmap`, `impacket` etc.) liegen isoliert auf dem Kali-Server. Wir bauen eine sichere SSH-Brücke.

**Vorteil:** Der Agent läuft komfortabel auf dem eigenen Rechner, führt aber jeden echten Scan- oder Exploit-Befehl remote über SSH auf dem Kali-Server aus. Der Client bleibt komplett sauber.

### Schritt 5.1: Passwortlosen SSH-Key zwischen Client und Kali-Server einrichten

Auf dem Windows-Client (in der PowerShell; unter macOS/Linux analog mit `ssh-copy-id`):

```powershell
# Erstellt einen modernen Ed25519 SSH-Key (bei den Fragen 3x Enter für kein Passwort)
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_kali_server

# Öffentlichen Schlüssel auf den Kali-Server kopieren (100.x.y.z = Tailscale-IP)
type $env:USERPROFILE\.ssh\id_kali_server.pub | ssh kali@100.x.y.z "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**SSH-Alias anlegen:** Datei `~/.ssh/config` (Windows: `C:\Users\<Benutzername>\.ssh\config`) öffnen/erstellen und einfügen:

```sshconfig
Host kali-server
    HostName 100.x.y.z
    User kali
    IdentityFile ~/.ssh/id_kali_server
    ServerAliveInterval 60
    StrictHostKeyChecking accept-new
```

**Testen:** `ssh kali-server "whoami && id"`. Kommt sofort `kali` ohne Passwortabfrage, steht die Brücke.

### Schritt 5.2: KI-Agenten mit dem Kali-Server verbinden (3 Varianten)

#### Variante A: Über MCP – für Claude Desktop, Cursor, Windsurf & Gemini-Clients

Node.js vorausgesetzt (`node -v` prüfen). Konfigurationsdatei des Agenten öffnen (bei Claude Desktop unter Windows: `%APPDATA%\Claude\claude_desktop_config.json`) und SSH-MCP-Server ergänzen:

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
        "--key=C:/Users/<Benutzername>/.ssh/id_kali_server"
      ]
    }
  }
}
```

> Im JSON-Pfad normale Schrägstriche `/` statt Backslashes `\` verwenden.

**Nutzung im Pentest:** „Führe über `kali-server` einen Nmap-Scan (`nmap -sC -sV 10.10.11.24`) im Ordner `~/engagements/htb` aus, lies den Output und schlag mir die nächsten Web-Enumeration-Schritte vor."

#### Variante B: Lokaler CLI-Agent (Claude Code / Gemini CLI / Aider) nutzt natives `ssh`

Kein MCP-Plugin nötig. Da der Host-Name `kali-server` in der SSH-Config liegt, ruft der Agent direkt `ssh` auf. Anweisung für den Agenten (z. B. in einer `CLAUDE.md` / `GEMINI.md` im Arbeitsordner):

```markdown
# Pentest-Umgebung Regeln
1. Führe NIEMALS Sicherheits-Scans oder Exploits lokal auf diesem Client aus.
2. Die komplette Kali-Linux-Pentest-Umgebung ist über den passwortlosen SSH-Host `kali-server` erreichbar.
3. Um Befehle auf Kali auszuführen, nutze immer das Muster:
   `ssh kali-server "cd ~/engagements/aktuelles_projekt && <befehl>"`
4. Frage immer um Bestätigung, bevor du aktive Exploits oder Brute-Force-Tools startest.
```

#### Variante C: Editor Remote-SSH (VS Code / Cursor / Zed)

Editor über die eingebaute Remote-SSH-Erweiterung mit Host `kali-server` verbinden, Ordner `/home/kali/engagements` öffnen. Der Agent läuft mit Oberfläche auf dem Client, aber Terminal und Dateisystem-Zugriff liegen auf dem Kali-Server.

### Schritt 5.3: Goldene OPSEC-Regeln für KI-Agenten im Pentest

- **Human-in-the-Loop (Bestätigungspflicht):** Den Agenten auf echten Kundennetzwerken niemals in den blinden „Auto-Approve/YOLO"-Modus schalten. Ein halluzinierter `rm -rf`-Befehl oder ein aggressiver sqlmap-/DoS-Scan kann Systeme lahmlegen. Jeden Befehl kurz prüfen, bevor du auf Allow/Run klickst.
- **Kundendaten schützen (`.claudeignore` / `.aiignore`):** Erbeutete Klartext-Passwörter, `ntds.dit`-Dumps oder private Schlüssel auf dem Kali-Server in den Unterordner `loot_sensitive/` legen (wird von `newbox` automatisch mit angelegt) und dem Agenten per Regel/Ignore-Datei verbieten, daraus zu lesen, damit keine sensiblen Kundendaten in Cloud-APIs wandern.
- **Lange Scans über tmux entkoppeln:** Lange Scans (z. B. `nmap -p-`, `feroxbuster`) reißen bei einem normalen MCP-/SSH-Aufruf oft nach ~2 Minuten per Timeout ab. Den Agenten anweisen, sie im Hintergrund laufen zu lassen und in eine Logdatei zu schreiben:

  ```bash
  ssh kali-server "tmux new-session -d -s scan1 'nmap -p- -oN ~/engagements/htb/nmap_full.txt 10.10.11.24'"
  ```

  Fortschritt prüfen: `ssh kali-server "cat ~/engagements/htb/nmap_full.txt"`.

---

## 6. Täglicher Workflow (Spickzettel)

Sobald der Server headless läuft (**wichtig: keinen Benutzer lokal an der physischen Konsole eingeloggt lassen, sonst bleibt RDP schwarz!**):

### Szenario 1: Vom eigenen Rechner / Laptop (voller Komfort + KI-Agent)

Auf dem Client ist Tailscale installiert und aktiv.

- **Mit KI-Agent arbeiten:** Agent lokal öffnen (Claude / Gemini). Durch den SSH-Key aus Kapitel 5 steuert er den Server über `ssh kali-server` oder MCP automatisch im Hintergrund.
- **Manuelles Terminal (90 % der Zeit):** Terminal öffnen und direkt in eine dauerhafte tmux-Sitzung:

  ```bash
  ssh -t kali-server "tmux new -A -s pentest"
  ```

- **Grafisch (Burp Suite, Browser, BloodHound) + Datei-Sharing:**
  1. Remotedesktop-Client (z. B. `mstsc.exe` unter Windows) öffnen.
  2. Tailscale-IP `100.x.y.z` eingeben.
  3. Unter **Optionen → Lokale Ressourcen** die Zwischenablage aktivieren und unter **Weitere → Laufwerke** nur einen speziellen Austausch-Ordner/USB-Partition wählen (nicht die ganze Systemplatte!).
  4. Profil als `Kali-Server.rdp` speichern.
  5. Geteilte Dateien liegen auf dem Kali-Server sofort unter `~/thinclient_drives/`.

### Szenario 2: Vom gesperrten Arbeitsrechner (nur SSH-Client & Browser)

Auf dem Arbeitsrechner darf nichts installiert werden.

**Weg 1: Über den Browser (Tailscale Web-Console)**
1. Im Browser `https://login.tailscale.com/admin/machines` öffnen.
2. Neben dem Kali-Server auf **SSH** klicken.
3. Terminal-Fenster öffnet sich direkt im Browser – ganz ohne lokale Tools.

**Weg 2: Nativer SSH-Client + Browser-GUI (= Weg C aus Kapitel 3)**
1. Terminal starten und SSH-Tunnel für den Web-Desktop aufbauen:

   ```bash
   ssh -L 8444:localhost:8444 kali@<IP-oder-IPv6-des-Servers>
   ```

2. In dieser SSH-Sitzung einmal `vncserver` eingeben, falls der KasmVNC-Desktop noch nicht läuft.
3. Im Browser `https://localhost:8444` aufrufen.
4. Kompletter grafischer Kali-Desktop im Browser-Tab – inkl. Burp Suite, isoliertem Browser, Zwischenablage und Datei-Upload/Download.

---

## 7. Sicherheits-Check: Warum der Client geschützt bleibt

- **Komplette Code-Isolation:** Öffnest du in Burp Suite oder im Kali-Browser eine kompromittierte Webseite, oder kompiliert und startet der KI-Agent einen Exploit, läuft dieser Prozess zu 100 % auf dem Kali-Server. Der Client empfängt über RDP/KasmVNC nur einen Videostream aus Pixeln bzw. über SSH reinen Text-Output.
- **Netzwerk-Isolation:** Ein OpenVPN/WireGuard-Profil für ein Kunden-Engagement oder HackTheBox startest du auf dem Kali-Server. Das Zielnetz sieht nur den Server und kann niemals in das lokale Client-System scannen.
- **Keine kaputten VM-Updates mehr:** Kein VirtualBox/Hypervisor-Treiber zwischen Host-Updates und Linux-Kernel – Client und Server können jederzeit unabhängig aktualisiert werden.

---

## Anhang: Schnell-Referenz Docker & Exegol

| Zweck | Befehl |
|---|---|
| Version/Setup prüfen | `docker run --rm hello-world` · `docker compose version` |
| Container im Projektordner starten | `docker compose up -d` |
| Stoppen + aufräumen | `docker compose down` |
| Laufende Container (Projekt) | `docker compose ps` |
| Logs verfolgen | `docker compose logs -f` |
| Alle laufenden Container systemweit | `docker ps` |
| Image laden | `docker pull <image>` |
| Aufräumen (ungenutzte Daten) | `docker system prune` |
| Exegol-Container starten | `exegol start <name> full` |
