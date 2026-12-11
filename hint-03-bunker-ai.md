# [ NODO TATTICO 03 // PARADOSSO DEL RIAVVIO E SIGILLO NEURALE ]

### 1. "Ho riavviato il Monolite e Cloud/AI risultano spenti!"
* **Ragionamento:** Non è un guasto, è la prova che la fortezza funziona. Al riavvio il file-contenitore LUKS2 è sigillato: i container non hanno avvio automatico proprio per impedirgli di partire a caveau chiuso.
* **Manovra:** Lancia lo script dedicato `~/apri-caveau.sh` che decifra il volume, lo monta su `/mnt/caveau` e accende i motori Docker solo quando la cassaforte è aperta.

### 2. Il Protocollo "Rifornimento e Sigillo" dell'AI
* **Ragionamento:** Un container completamente isolato (`--internal`) non può scaricare i modelli neurali da Internet, ma un container connesso a Internet non garantisce la privacy assoluta.
* **Manovra in due tempi:**
  1. **Fase Rifornimento:** Avvia `ollama` e `open-webui` collegati sia alla rete interna `rete-ai` sia alla rete esterna `bridge`, e scarica il modello (`qwen2.5:3b`).
  2. **Fase Sigillo:** Scollega fisicamente il cavo virtuale verso l'esterno con `docker network disconnect bridge ollama` e `docker network disconnect bridge open-webui`. Da quel momento i due container parlano *solo* tra loro e con il proxy HTTPS Caddy.

### 3. Dominio interno `monolite.lan` e Lucchetto HTTPS
* **Manovra:** Il protocollo `.local` fa conflitto con mDNS. Usa `.lan` creando una **Riscrittura DNS** in AdGuard Home (`monolite.lan` -> IP del Pi). Per eliminare l'avviso di sicurezza del browser, estrai il certificato `root.crt` generato da Caddy e installalo tra le autorità attendibili del tuo PC.
