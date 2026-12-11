# [ NODO TATTICO 02 // UN FILE PUÒ ESSERE UN INTERO DISCO ]

Non hai bisogno di un secondo hard disk fisico per forgiare una cassaforte crittografica. Su Linux, **tutto è un file** — anche un intero dispositivo a blocchi.

### Come trasformare spazio vuoto in un disco cifrato
* **Ragionamento:** Se allochi un singolo file gigante (es. 65 GB) dentro la tua scheda da 128 GB, il kernel Linux può agganciarlo tramite un *loop device* virtuale e trattarlo esattamente come se fosse una chiavetta USB o un SSD appena collegato.
* **I 3 pilastri della sopravvivenza del Caveau:**
  1. **L'Header è sacro:** All'inizio del file cifrato risiede una minuscola intestazione (l'header LUKS2) che contiene le chiavi master cifrate dalla tua passphrase. Se un settore della MicroSD si rovina lì, il caveau muore. Esporta sempre una copia dell'header sul tuo PC (`luksHeaderBackup`).
  2. **La trappola del punto di mount:** Se il caveau è chiuso e un container prova a scrivere in `/mnt/caveau`, scriverà file *in chiaro* sulla MicroSD normale! Per questo i container non hanno il riavvio automatico e lo script `apri-caveau.sh` controlla prima con `mountpoint -q` che il volume cifrato sia aperto prima di avviare i servizi.
  3. **Mai spegnere a freddo:** Una MicroSD non perdona la mancanza improvvisa di corrente durante una scrittura. Usa sempre `sudo shutdown -h now`.
