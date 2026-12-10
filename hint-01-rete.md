# [ NODO TATTICO 01 // RAGIONAMENTO DI RETE E FIREWALL ]

Se sei bloccato nelle Fasi 01 o 02, non cercare errori complessi: il 90% dei problemi di un sistemista sta nella **visibilità di rete** o nelle **porte bloccate**.

### 1. Se `ssh operatore@raspberrypi.local` non trova il nodo
Il protocollo mDNS (`.local`) a volte viene bloccato da alcuni router domestici.
* **Come ragionare:** Devi scoprire l'indirizzo IP numerico assegnato dal router al Raspberry Pi.
* **Manovra:** Dal tuo PC, scansiona la rete locale oppure entra nella pagina web del tuo router (solitamente `192.168.1.1`) e guarda l'elenco dei dispositivi connessi. Usa poi `ssh operatore@192.168.1.XX`.

### 2. Se hai perso la connessione SSH dopo aver attivato UFW
* **Cosa è successo:** Hai attivato il firewall prima di autorizzare la porta `22/tcp`.
* **Manovra di recupero:** Spegni il Pi, inserisci la MicroSD nel PC, crea un file vuoto chiamato `ssh` nella partizione di boot, oppure collega momentaneamente una tastiera e un monitor per digitare `sudo ufw allow 22/tcp`.

### 3. Se il container Docker gira, ma il browser non apre `http://IP:8080`
* **Come ragionare:** Il traffico passa attraverso due dogane: prima il firewall del sistema operativo (**UFW**), poi il portiere del container (**Docker `-p`**).
* **Manovra:** Verifica con `docker ps` che il container sia `Up` e che ci sia scritto `0.0.0.0:8080->8000/tcp`. Poi controlla con `sudo ufw status` di aver aperto esplicitamente la porta `8080/tcp`.
