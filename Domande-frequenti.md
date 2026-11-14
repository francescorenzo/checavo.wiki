# Domande frequenti

**L'app dice «Cavo senza chip di identificazione». Il cavo è rotto?**
No. Molti cavi non hanno il chip (l'e-marker), soprattutto quelli da ricarica fino a 60 W. Senza chip il cavo regge al massimo 60 W, e per video e dati servono le prove con un monitor o un disco (vedi [[Le prove da fare]]).

**Perché su Windows il chip non si legge?**
Windows non passa alle app i dati del chip del cavo. CheCavo te lo dice in cima alla finestra e ti mostra quello che Windows vede davvero: i watt che entrano, un monitor collegato, la velocità di un dispositivo.

**Posso fidarmi di quello che dice il chip?**
Il chip ripete quello che ci ha scritto il produttore. Nei cavi buoni è corretto. Esistono però cavi economici con un chip che promette più di quanto i fili reggano. Per questo CheCavo distingue «dichiarato dal chip» da «provato adesso» (vedi [[Come leggere i risultati]]).

**Sapere cosa fa un cavo senza chip, senza provarlo?**
Il software non può: vede solo il chip, e i fili si scoprono provandoli. Se ti serve saperlo prima, esistono piccoli **tester per cavi USB-C** che controllano i fili uno per uno.

**Ho un Mac Intel. Funziona?**
L'app si apre, ma per ora non legge i cavi: serve un Mac con chip Apple.

**Ho un PC Windows con processore ARM (Snapdragon).**
C'è la versione ARM64, ma **non è mai stata provata su un PC ARM**: potrebbe non partire o dare letture sbagliate. Se la provi, raccontami com'è andata in una [segnalazione](https://github.com/francescorenzo/checavo/issues).

**L'app manda dati da qualche parte?**
No. Non usa la rete e legge soltanto: non cambia niente nel computer né nel cavo.

**Cosa copia «Copia dati grezzi»?**
I dati tecnici della porta e del cavo, **senza nomi, nomi del computer né numeri di serie**. Servono a me per capire un risultato strano.

**Su Windows «Copia dati grezzi» dice «Appunti occupati, riprova».**
Un altro programma stava usando gli appunti in quel momento. Aspetta un secondo e premi di nuovo.

**L'app è gratuita? Posso usare il codice?**
Sì, è gratuita, con licenza [MIT](https://github.com/francescorenzo/checavo/blob/main/LICENSE): puoi usarla, copiarla e modificarla, lasciando il testo della licenza. È data così com'è, senza garanzie.
