# [ NODO TATTICO 03 // PARADOSSI DEL CAVEAU E ISOLAMENTO AI ]

### 1. "Ho riavviato il Raspberry Pi e il mio Cloud/AI sembra sparito!"
* **Come ragionare:** Non hai perso nessun dato! È la prova che la crittografia **LUKS2** sta funzionando. Al riavvio, il disco cifrato è chiuso a chiave: Docker non trova i file dentro `/mnt/caveau` e avvia cartelle vuote.
* **La manovra corretta dopo ogni riavvio:**
  1. Ferma momentaneamente i container: `docker stop caveau-cloud open-webui`
  2. Sblocca e monta il disco cifrato:
     `sudo cryptsetup open /dev/nvme0n1p3 caveau && sudo mount /dev/mapper/caveau /mnt/caveau`
  3. Riavvia i container: `docker start caveau-cloud open-webui`

### 2. "Open WebUI si apre in HTTPS, ma non vede i modelli di Ollama!"
* **Come ragionare:** Hai messo `open-webui` dentro una rete isolata (`--network rete-ai`) per impedirgli di uscire su Internet. Di conseguenza, non riesce a raggiungere facilmente Ollama che gira sul sistema principale (l'host).
* **Manovra:** Assicurati che Ollama sia in ascolto anche sull'interfaccia virtuale di Docker (`172.17.0.1`), aggiungendo `Environment="OLLAMA_HOST=0.0.0.0:11434"` nel file di override di systemd di Ollama (tranquillo: il firewall UFW blocca comunque la porta `11434` dall'esterno della rete!).
