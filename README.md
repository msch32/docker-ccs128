# Code Composer Studio 12.8.1 auf Arch Linux (Docker)

Code Composer Studio (CCS) ist für Linux verfügbar, ältere Versionen wie **12.8.1** benötigen jedoch veraltete Pakete sowie 32-Bit-Bibliotheken und stoßen auf modernen Rolling-Release-Systemen wie Arch Linux schnell auf Abhängigkeits- und Laufzeitkonflikte.

Um diese Probleme zu umgehen und parallel eine native/neuere CCS-Installation betreiben zu können, läuft CCS 12.8.1 in einem isolierten **Ubuntu 22.04 LTS Docker-Container** mit X11-Weiterleitung, Persistent Storage und USB-Durchleitung für Hardware-Debugger (z. B. MSP430 LaunchPad).

---

## Voraussetzungen auf dem Arch-Linux-Host

1. **Docker installieren und aktivieren:**
   ```bash
   sudo pacman -S docker
   sudo systemctl enable --now docker
   ```

2. **Benutzer zur `docker`-Gruppe hinzufügen** (verhindert `permission denied` bei `/var/run/docker.sock`):
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```
   *(Alternativ einmal ab- und wieder anmelden.)*

---

## Installation

### 1. Repository klonen
Klone das Repository an einen passenden Ort auf deinem System, z. B. `~/docker`:
```bash
mkdir -p ~/docker
cd ~/docker
git clone https://github.com/msch32/docker-ccs128.git
cd docker-ccs128
```

### 2. TI-Installer herunterladen und entpacken
Lade das Installationsarchiv von Texas Instruments herunter ([direkte Downloadseite](https://dr-download.ti.com/software-development/ide-configuration-compiler-or-debugger/MD-J1VdearkvK/12.8.1/CCS12.8.1.00005_linux-x64.tar.gz)) und entpacke es in **denselben Ordner**, in dem auch `Dockerfile` und `run-ccs.sh` liegen:
```bash
tar -xzf ~/Downloads/CCS12.8.1.00005_linux-x64.tar.gz
```
Der Ordner ist im Container standardmäßig unter `/installer_folder` gemappt, sodass direkt vom Container aus auf das Installationsskript zugegriffen werden kann.

### 3. Docker-Image bauen
Baue das Image vor dem ersten Start (bei Änderungen am `Dockerfile` ggf. mit `--no-cache`):
```bash
docker build -t ccs-ubuntu2204 .
```

### 4. Container starten und CCS installieren
Starte den Container über das Run-Skript:
```bash
./run-ccs.sh
```

Wechsle im Container in den gemappten Installer-Ordner und starte das Setup:
```bash
cd /installer_folder
./ccs_setup_12.8.1.00005.run
```

> **WICHTIG – Installationspfad nicht unter `/root/...` lassen:**  
> Der vorgeschlagene Default-Installationspfad `/root/ti/...` liegt im flüchtigen Container-Dateisystem und wird nach dem Beenden des Containers gelöscht. Ändere den Installationspfad im Installer stattdessen auf einen Pfad unter **`/home/ti/...`**, zum Beispiel:
> ```text
> /home/ti/ccs12.8
> ```
> Da `run-ccs.sh` das Host-Verzeichnis `~/ccs_container_data` nach `/home/ti` im Container mappt (und bei Bedarf automatisch anlegt), bleiben Installation, Workspace und Konfiguration dauerhaft auf dem Arch-Host erhalten.

---

## Verwendung

### CCS GUI starten
Nach Abschluss der Installation startest du den Container wie gewohnt mit `./run-ccs.sh` und rufst CCS in der Container-Kommandozeile auf:
```bash
/home/ti/ccs12.8/ccs/eclipse/ccstudio &
```
*(Falls du bei der Installation einen anderen Unterordner gewählt hast, z. B. `/home/ti/ccs1281/ccs/eclipse/ccstudio`, passe den Pfad entsprechend an.)*

### Workspace & externe Projekte importieren
* **Empfohlener Workspace im Container:** `/home/ti/ccs12.8/workspace`
* **Entsprechender Ordner auf dem Arch-Host:** `~/ccs_container_data/ccs12.8/workspace`
* **Externe Projekte importieren:** 
  1. Lege den Projektordner auf dem Host in `~/ccs_container_data/ccs12.8/workspace` ab.
  2. Öffne in CCS **File → Import → Code Composer Studio → CCS Projects**.
  3. Wähle `/home/ti/ccs12.8/workspace/<projektordner>` aus, aktiviere **Copy projects into workspace** und klicke auf **Finish**.

---

## Debugging mit GDB (MSP430)

Für das Debuggen mit GDB stehen zwei Wege zur Verfügung:

### Option 1: Integrierter GUI-Debugger in CCS
1. Projekt über das **Hammer-Symbol** bauen.
2. MSP430 LaunchPad bzw. Debugger per USB verbinden.
3. Über den **Debug-Button (grüner Käfer)** die Debug-Sitzung starten – CCS startet den internen GDB-Agenten automatisch und flasht das Binary auf das Target.

### Option 2: CLI-Workflow mit `mspdebug` und `msp430-elf-gdb`
1. **Terminal 1 (im Container) – GDB-Server starten** (z. B. für `rf2500` / eZ-FET LaunchPad):
   ```bash
   mspdebug rf2500
   ```
   *(Der GDB-Stub lauscht standardmäßig auf `localhost:2000`.)*

2. **Terminal 2 (im Container) – GDB-Client starten:**
   ```bash
   cd /home/ti/ccs12.8/workspace/<projektordner>
   msp430-elf-gdb <programm>.out
   ```

3. **In GDB verbinden und flashen:**
   ```gdb
   (gdb) target remote localhost:2000
   (gdb) load
   (gdb) break main
   (gdb) continue
   ```

---

## Häufige Fehler & Lösungen

* **JxBrowser / `java.lang.ExceptionInInitializerError` (`MissingDependencyException: libnss3`, `libgbm.so.1`, `libdrm.so.2`, ...):**  
  CCS nutzt für den Startbildschirm einen eingebetteten Chromium-Browser. Stelle sicher, dass `libnss3`, `libnspr4`, `libgbm1`, `libdrm2`, `libsmime3`, `libnssutil3` und `libasound2` im `Dockerfile` installiert werden (ohne veraltete Suffixe wie `libasound2t64`), und baue das Image neu:
  ```bash
  docker build --no-cache -t ccs-ubuntu2204 .
  ```

* **`MSP430: Error initializing emulator: Interface Communication error`:**  
  1. Prüfe zuerst auf dem **Arch-Host** mit `lsusb`, ob der Texas-Instruments-Debugger erkannt wird.
  2. Prüfe danach im **Container** ebenfalls mit `lsusb`, ob das Gerät durchgereicht wird.
  3. Stelle sicher, dass `run-ccs.sh` mit `--privileged` und `--device=/dev/bus/usb` gestartet wird.

---

## Modifikation

* **Zusätzliche Pakete:** Ergänze benötigte Tools (z. B. `tmux`, `gdb-msp430`, `mspdebug`, `gcc-msp430`) direkt im `Dockerfile` und baue das Image mit `docker build -t ccs-ubuntu2204 .` neu.
* **Pfade & Mounts anpassen:** Host-Verzeichnisse (`~/ccs_container_data`), X11-Freigabe oder USB-Optionen lassen sich in `run-ccs.sh` anpassen.