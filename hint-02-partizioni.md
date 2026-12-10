# [ NODO TATTICO 02 // ANATOMIA DEL DISCO E PARTIZIONI ]

Quando cloni la MicroSD da 128 GB su un SSD NVMe da 1 TB, il sistema operativo occupa solo i primi ~128 GB (partizioni `nvme0n1p1` per il boot e `nvme0n1p2` per il sistema). I restanti ~870 GB sono **spazio non allocato**.

### Come creare la partizione `nvme0n1p3` prima di cifrarla con LUKS2
Non puoi cifrare lo spazio vuoto finché non gli assegni una "cornice" (una partizione).
* **Come ragionare:** Devi dire alla tabella delle partizioni del disco di creare una terza area (`p3`) usando tutto lo spazio libero rimanente.
* **Manovra guidata con `cfdisk` (interfaccia visuale da terminale):**
  1. Lancia `sudo cfdisk /dev/nvme0n1`
  2. Usa le frecce della tastiera per selezionare la riga verde **`Free space`** in basso.
  3. Seleziona **`[ New ]`** in basso e premi Invio per accettare tutta la dimensione proposta.
  4. Seleziona **`[ Write ]`**, scrivi `yes` e premi Invio per salvare la modifica.
  5. Seleziona **`[ Quit ]`**.
* **Verifica:** Lancia `lsblk`. Ora vedrai comparire **`nvme0n1p3`** pronta per essere sigillata con `cryptsetup luksFormat`!
