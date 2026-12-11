# Tutorial Fasi 01 & 02: Primo Avvio, Sicurezza SSH e Docker

## Fase 01: Accensione senza monitor (Headless) e Chiavi SSH

### 1. Scrivere la MicroSD
1. Inserisci la MicroSD da 128 GB nel lettore USB e collegalo al PC.
2. Scarica e apri **Raspberry Pi Imager** sul tuo computer.
3. Scegli Dispositivo: **Raspberry Pi 5**.
4. Scegli Sistema Operativo: **Raspberry Pi OS (other)** -> **Raspberry Pi OS Lite (64-bit)**. *(La versione Lite non ha grafica: risparmia RAM preziosa).*
5. Clicca su **Avanti** -> **Modifica impostazioni**:
   * **Imposta hostname:** `monolite` (così lo raggiungerai come `monolite.local`).
   * **Imposta nome utente e password:** Utente `operatore`, scegli una password provvisoria.
   * **Configura LAN wireless:** Inserisci nome e password del tuo Wi-Fi di casa e imposta Paese su `IT`.
   * Nella scheda **Servizi**, spunta **Abilita SSH** -> **Usa autenticazione con password**.
6. Avvia la scrittura. Al termine, monta il dissipatore attivo sul Pi 5, inserisci la MicroSD e collega l'alimentatore da 27W. Attendi 60 secondi.

### 2. Connessione e Chiavi Crittografiche Ed25519
Le password possono essere indovinate; le chiavi crittografiche no.
1. Dal terminale del tuo PC, genera la tua chiave personale:
   ```bash
   ssh-keygen -t ed25519 -C "operatore@monolite"
   ```
   *(Premi Invio a tutte le domande per salvare nel percorso predefinito).*
2. Copia la chiave pubblica sul Raspberry Pi (ti chiederà la password impostata prima):
   ```bash
   ssh-copy-id operatore@monolite.local
   ```
3. **Test fondamentale:** Apri una **seconda finestra del terminale** sul PC e digita:
   ```bash
   ssh operatore@monolite.local
   ```
   Se entri *senza* che ti venga chiesta la password, la chiave funziona! Ora puoi disattivare per sempre le password:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
   Cerca la riga `#PasswordAuthentication yes`, togli il `#` e cambiala in `PasswordAuthentication no`. Salva con `Ctrl+O`, `Invio`, esci con `Ctrl+X`, poi riavvia SSH:
   ```bash
   sudo systemctl restart ssh
   ```

### 3. Attivare il Firewall UFW e limitare i log su SD
Aggiorna il sistema, attiva il firewall e riduci le scritture inutili dei log per preservare la MicroSD:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
```

---

## Fase 02: Docker e il Micro-Servizio "Sentinella"

### 1. Installare Docker e limitare i log
```bash
sudo apt install docker.io -y
sudo usermod -aG docker \$USER
```
*(Imposta anche un limite ai log di Docker creando `/etc/docker/daemon.json` come indicato nel cheatsheet, poi digita `exit` e rientra in SSH).*

### 2. Scrivere la Sentinella in Python puro
L'immagine `python:3.11-slim` è così leggera che non contiene comandi di sistema come `uptime` o `ip`. Useremo quindi **Python puro** leggendo direttamente i file del kernel Linux (`/proc/uptime` e `/sys/class/net`):
```bash
mkdir -p ~/sentinella && cd ~/sentinella
```
Crea `monitor.py` e `Dockerfile` copiando il blocco della Fase 02 dal `cheatsheet.txt`, poi compila e avvia:
```bash
docker build -t mia-sentinella .
docker run -d -p 127.0.0.1:8080:8000 --name nodo-sentinella mia-sentinella
```
*Nota importante:* Avviando con `-p 127.0.0.1:8080:8000`, la porta è visibile solo internamente al Pi (perché Docker altrimenti bypasserebbe il firewall UFW!). Per vederla dal tuo PC, usa un **tunnel SSH** dal terminale del tuo computer:
```bash
ssh -L 8080:127.0.0.1:8080 operatore@monolite.local
```
Ora apri sul tuo PC `http://localhost:8080`.

### Se vedi altro / Risoluzione problemi
* **`monolite.local` non risponde:** Entra nella pagina del tuo router (`192.168.1.1`), guarda l'IP assegnato a `monolite` e usa quello al posto di `monolite.local`.
* **Vedi una sola interfaccia di rete (`eth0`) nella Sentinella:** È normale! Un container isolato vede solo la propria scheda di rete virtuale (vedi il *Nodo Tattico 01* per capire come fargli vedere quelle reali dell'host).
