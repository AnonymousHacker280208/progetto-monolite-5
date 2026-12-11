# Fase 00: Addestramento Base (Leggi qui se parti da zero)

Benvenuto! Prima di toccare il Raspberry Pi, ecco 4 concetti fondamentali che ti serviranno per tutto il percorso. Non serve essere esperti di informatica: basta capire la logica.

### 1. Cos'è il Terminale e cosa fa `sudo`
Sul Raspberry Pi non userai il mouse: scriverai comandi testuali.
* **Il terminale** è la finestra nera (o bianca) sul tuo PC da cui invii comandi. Su Windows usa **PowerShell** o **Terminale**; su Mac o Linux usa **Terminale**.
* **`sudo`** (SuperUser Do) messo davanti a un comando significa *"esegui come amministratore"*. Linux ti protegge dagli errori: senza `sudo` non puoi modificare file di sistema.

### 2. Cos'è un indirizzo IP e cos'è una Porta
* **Indirizzo IP (es. `192.168.1.50`):** È l'indirizzo civico del Raspberry Pi dentro la rete Wi-Fi di casa tua.
* **Porta (es. `:22`, `:8080`, `:3000`):** È l'interno del palazzo. Su un singolo Raspberry Pi girano tanti programmi diversi contemporaneamente; la porta serve a bussare al programma giusto.

### 3. Regola d'oro per la scheda MicroSD
Tutto il sistema operativo vive sulla scheda MicroSD da 128 GB.
* **Non staccare mai la spina all'improvviso** mentre il Pi è acceso: potresti corrompere i file. Per spegnerlo usa sempre il comando: `sudo shutdown -h now` e attendi che il LED verde smetta di lampeggiare.
* **Niente panico se sbagli:** Non puoi rompere l'hardware scrivendo un comando sbagliato. Se incasini tutto, ti basta rimettere la MicroSD nel PC e riscriverla da capo con *Raspberry Pi Imager*.

### Se vedi altro / Problemi comuni
* **Su Windows `ssh` non viene riconosciuto:** Assicurati di usare Windows 10 o 11 aggiornato, oppure installa *PuTTY* / *Windows Terminal* dal Microsoft Store.
