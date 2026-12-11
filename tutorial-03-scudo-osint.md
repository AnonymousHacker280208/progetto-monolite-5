# Tutorial Fase 03: Scudo DNS (AdGuard Home) e OSINT

## 1. Bloccare l'IP del Raspberry Pi sul Router
Prima di tutto, entra nella pagina di amministrazione del tuo router di casa (es. `192.168.1.1`), cerca la sezione **DHCP / Prenotazione IP** e assegna un IP fisso al Raspberry Pi (es. `192.168.1.50`). Se l'IP cambiasse, tutta la rete perderebbe il DNS.

## 2. Controllare la porta 53 e avviare AdGuard Home
Verifica che nessun altro programma stia già usando la porta DNS `53`:
```bash
sudo ss -tulpn | grep :53
```
*(Se il comando non restituisce nulla, la porta è libera).*

Avvia **AdGuard Home** pubblicando la porta di configurazione `3000` solo in locale (`127.0.0.1`) per sicurezza, mentre la porta `53` resta aperta sulla rete locale:
```bash
mkdir -p ~/adguard/work ~/adguard/conf
docker run -d --name adguardhome --restart unless-stopped \
  -v ~/adguard/work:/opt/adguardhome/work \
  -v ~/adguard/conf:/opt/adguardhome/conf \
  -p 53:53/tcp -p 53:53/udp -p 127.0.0.1:3000:3000/tcp \
  adguard/adguardhome
```
Apri un tunnel SSH dal tuo PC (`ssh -L 3000:127.0.0.1:3000 operatore@192.168.1.50`) e vai su `http://localhost:3000`.
* **Attenzione nel wizard:** Quando ti chiede su quale porta mettere l'interfaccia web di amministrazione, **cambia `80` in `3000`** (altrimenti non riuscirai più ad aprirla perché abbiamo mappato solo la 3000!).
* Una volta dentro AdGuard, vai su **Impostazioni -> Impostazioni generali** e imposta la conservazione del **Registro query a 24 ore** (così non usuri la MicroSD con milioni di scritture).

## 3. Ricognizione OSINT con Sherlock (compilato per ARM64)
Le immagini Docker vecchie su Internet spesso non funzionano sul Raspberry Pi 5 (architettura ARM64). Cloniamo quindi il codice ufficiale e compiliamolo noi:
```bash
git clone https://github.com ~/sherlock
cd ~/sherlock
docker build -t mio-sherlock .
docker run --rm -it mio-sherlock <tuo_nickname>
```

### Se vedi altro / Risoluzione problemi
* **La porta 53 è occupata da `systemd-resolved`:** Disattiva lo stub listener modificando `/etc/systemd/resolved.conf` (`DNSStubListener=no`) e riavvia il servizio.
* **La pubblicità sul telefono non sparisce:** Nelle impostazioni Wi-Fi/Rete del telefono, disattiva temporaneamente il **"DNS Privato"** (che altrimenti scavalca il DNS di casa) e disattiva/riattiva il Wi-Fi per svuotare la cache.
