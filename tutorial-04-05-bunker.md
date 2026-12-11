# Tutorial Fasi 04 & 05: Il Caveau Cifrato e l'AI Locale Offline

## Fase 04: Creare un Disco Cifrato dentro un File (LUKS2)

Senza un secondo disco fisico, possiamo creare un file da 65 GB sulla MicroSD e trattarlo come un intero hard disk cifrato con algoritmo militare AES-256.

### 1. Creazione e Cifratura del Contenitore
```bash
sudo apt install cryptsetup -y
sudo truncate -s 65G /opt/caveau.img
sudo cryptsetup luksFormat --type luks2 --cipher aes-xts-plain64 --key-size 512 /opt/caveau.img
```
* **Fai subito il backup dell'header crittografico:** Se quel piccolo settore si corrompe, i dati sono persi per sempre. Salvalo e copialo sul tuo PC:
  ```bash
  sudo cryptsetup luksHeaderBackup /opt/caveau.img --header-backup-file ~/header_caveau.bak
  ```

### 2. Formattazione e Protezione del Punto di Mount
Apri il caveau, formattalo e monta la cartella. Per evitare di avviare per errore i container quando il volume cifrato è chiuso, useremo lo script `apri-caveau.sh` (nel cheatsheet) che verifica con `mountpoint -q` che il disco sia effettivamente montato prima di accendere i servizi:
```bash
sudo cryptsetup open /opt/caveau.img caveau
sudo mkfs.ext4 /dev/mapper/caveau
sudo mkdir -p /mnt/caveau
sudo mount /dev/mapper/caveau /mnt/caveau
sudo chown -R operatore:operatore /mnt/caveau
```

### 3. Avvio del Cloud (FileBrowser) senza riavvio automatico
Avvia **FileBrowser** dentro `/mnt/caveau` **senza** `--restart unless-stopped` (usa lo script `apri-caveau.sh` nel cheatsheet per sbloccare e avviare tutto con un solo comando dopo ogni riavvio). Appena accedi la prima volta (`admin` / `admin`), cambia subito la password dalle impostazioni!

---

## Fase 05: AI Locale Isolata e Cifrata in HTTPS

Per far dialogare l'interfaccia web (**Open WebUI**), il motore AI (**Ollama**) e il proxy HTTPS (**Caddy**) senza far uscire un singolo byte verso Internet, li mettiamo tutti nella stessa rete Docker (`rete-ai`) e poi stacchiamo il ponte esterno.

### 1. Rifornimento (con Internet attivo)
Avvia i tre container collegati alla rete `rete-ai` (tutti i volumi puntano dentro `/mnt/caveau/`), poi scarica il modello AI leggero da **3 miliardi di parametri** (veloce e fluido sugli 8 GB di RAM senza saturare la SD):
```bash
docker exec -it ollama ollama pull qwen2.5:3b
```
*(Nota: l'estrazione dell'immagine di Open WebUI su MicroSD richiede 5-8 minuti, attendi con pazienza. Se poi vuoi provare una sfida avanzata, puoi scaricare `qwen2.5:7b`, ma sarà più lento).*

### 2. Il Sigillo (Taglio di Internet)
Una volta scaricato il modello, recidi il collegamento esterno dei container AI:
```bash
docker network disconnect bridge ollama
docker network disconnect bridge open-webui
```
Configura su **AdGuard Home** (Filtri -> Riscritture DNS) il dominio `monolite.lan` puntato all'IP del Raspberry Pi, e installa sul tuo PC il certificato radice di Caddy (`monolite_root.crt`) per navigare su `https://monolite.lan` senza avvisi del browser.

### Se vedi altro / Risoluzione problemi
* **`apri-caveau.sh` restituisce `[ERRORE] Caveau non montato`:** Significa che hai sbagliato la passphrase di LUKS2; rilancia lo script e ridigitala con attenzione.
* **Test di isolamento:** Non usare `ping` dentro i container (spesso non è installato). Usa il comando `curl` dentro Open WebUI indicato nel `cheatsheet.txt` per verificare che la rete esterna dia errore di connessione.
