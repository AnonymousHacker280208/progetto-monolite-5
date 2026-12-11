# [ NODO TATTICO 01 // L'ENIGMA DELLE DUE DOGANE E LA SENTINELLA ]

Se qualcosa non risponde nelle Fasi 01 o 02, osserva l'architettura del traffico: su Linux convivono due livelli di controllo che non sempre obbediscono alle stesse regole.

### 1. Se `ssh operatore@monolite.local` non trova il nodo
Il protocollo mDNS (`.local`) a volte viene filtrato dai router domestici.
* **Ragionamento:** Devi risalire all'indirizzo IP numerico assegnato dal router al Monolite.
* **Manovra:** Entra nel pannello del router (spesso `192.168.1.1`), individua il dispositivo `monolite` e connettiti usando l'IP diretto (`ssh operatore@192.168.1.XX`).

### 2. Se ti sei chiuso fuori dopo aver attivato UFW
* **Cosa è successo:** Il firewall ha alzato gli scudi prima che la porta `22/tcp` fosse autorizzata (o prima di verificare la chiave Ed25519).
* **Manovra di recupero:** Nelle versioni moderne di Raspberry Pi OS non basta un file vuoto nella partizione di boot. Collega momentaneamente una tastiera e un monitor al Pi per digitare `sudo ufw allow 22/tcp`, oppure riscrivi l'immagine sulla MicroSD dal PC.

### 3. L'Illusione delle Due Dogane (Docker vs UFW) e la Sentinella Cieca
* **Perché Docker scavalca UFW:** Quando pubblichi una porta con `-p 8080:8000`, Docker manipola direttamente le regole profonde del kernel (`iptables`), aprendo un varco nella rete anche se UFW dice di bloccare tutto. Legando la porta a `-p 127.0.0.1:8080:8000`, sigilli il servizio dall'esterno e lo rendi raggiungibile solo tramite un **tunnel SSH cifrato**.
* **Perché la Sentinella vede una sola interfaccia (`eth0`):** Un container nasce dentro una bolla di rete isolata e non vede il Wi-Fi reale del Raspberry Pi. Se vuoi fargli osservare l'hardware vero dell'ospite, devi avviarlo passando il parametro `--network host` (ricordando che in quella modalità risponderà direttamente sulla porta 8000).
