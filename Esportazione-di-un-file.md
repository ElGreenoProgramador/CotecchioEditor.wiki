Il file creato può essere trattato in diversi modi:
* Può essere salvato direttamente in file .bin per poi essere riaperto dal programma
* Può essere esportato in file XLS (Excel) per una formattazione manuale su un foglio di lavoro
* Può essere stampato basando la formattazione del testo su quella del file Excel
* Può essere esportata la lista dei giocatori con un minimo di 20 partite per una graduatoria selettiva

Per salvare il file, si clicca sul pulsante File -> Save

![](https://i.imgur.com/3TgGa1T.png)
> Nota: il file può essere salvato solo se viene effettuata una modifica alle schede. Metodi di salvataggio possono essere cambiati nel corso dello sviluppo del programma.

Se si salva per la prima volta il file, si mostrerà una finestra per mostrare all'utente la directory in cui è stato salvato il file (di default è la stessa directory in cui è presente l'eseguibile). Se non è presente il file creato nella directory dell'eseguibile, allora verrà creato un nuovo file.

Se nel caso il file presente nella stessa directory dell'eseguibile, verrà chiesto se sovrascrivere o meno il file presente. Se non si sceglie di sovrascrivere, verrà aperta una finestra di dialogo per determinare la locazione del file.

> Nota: momentaneamente per il periodo di sviluppo corrente, il programma non memorizza la posizione del file recente. Il file verrà salvato nella stessa directory dell'eseguibile se assente.
***
E' possibile esportare i dati in un file XLS, premendo il pulsante in File -> Export... -> Export as MSExcel.

![](https://i.imgur.com/OG7bN0H.png)
Così facendo verrà chiesto se salvare o meno il file. Se si decide di salvare o di esportare senza salvare, verrà aperta una finestra di dialogo per esportare il file:

![](https://i.imgur.com/m3jZRpn.png)
***
E' possibile stampare i risultati, premendo il pulsante in File -> Print

![](https://i.imgur.com/ceR6u88.png)
> Nota: verrà aperto il programma predefinito per la lettura dei file XLS e verrà avviata la stampa dal programma.
> Nota: questa funzione è al momento in fase di test
***
E' possibile selezionare la lista di giocatori con un minimo di 20 partite per poter essere stampata o esportata in XLS, dal pulsante File -> Export... -> Export Top Players

![](https://i.imgur.com/fGeTV9c.png)

Il programma riconoscerà i giocatori idonei e ordinerà la lista in base alla Media del giocatore
Sarà richiesto se esportare la lista o stamparla:

![](https://i.imgur.com/gkmfY73.png)

