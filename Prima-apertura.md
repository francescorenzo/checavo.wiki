# Prima apertura

CheCavo non è firmata da uno sviluppatore registrato. Per questo la prima volta Mac e Windows ti chiedono una conferma. Basta farlo una volta sola.

## Quale file scaricare

| Computer | File |
|---|---|
| Mac con chip Apple (M1, M2, M3, M4…) | `CheCavo-0.1.dmg` |
| PC Windows normale (Intel o AMD) | `CheCavo-0.1-Windows-x64.exe` |
| PC Windows con processore ARM (Snapdragon) | `CheCavo-0.1-Windows-ARM64.exe` ⚠️ mai provata |

Se non sai quale PC Windows hai, quasi certamente è il primo (x64). Per controllare: **Impostazioni › Sistema › Informazioni**, alla riga *Tipo di sistema*. Se c'è scritto «processore basato su ARM», ti serve la versione ARM.

## Mac

Servono **macOS 14** o successivo e un **chip Apple**. Sui Mac Intel l'app si apre, ma per ora non legge i cavi.

1. Apri il file `.dmg` e trascina **CheCavo** nella cartella **Applicazioni**.
2. Apri CheCavo: macOS la blocca e ti dice che non può verificarla.
3. Vai in **Impostazioni di Sistema › Privacy e sicurezza**.
4. Scorri in basso: trovi una riga su CheCavo con il pulsante **«Apri comunque»**. Premilo e conferma.

Su macOS 15 e successivi il vecchio trucco del clic destro › Apri non basta più: serve il passaggio da Privacy e sicurezza.

## Windows

1. Fai doppio clic sul file `.exe`. Non c'è niente da installare: l'app è tutta in quel file.
2. Se compare la schermata blu di **SmartScreen** («Windows ha protetto il PC»), premi **«Ulteriori informazioni»** e poi **«Esegui comunque»**.

Puoi tenere il file dove vuoi, anche sul Desktop o su una chiavetta.

## Vuoi controllare che il file sia integro?

Nella pagina di download c'è `SHA256SUMS.txt`, con l'impronta di ogni file. Se l'impronta del file che hai scaricato è uguale a quella scritta lì, il file non è stato rovinato o cambiato.

**Mac**: apri il Terminale nella cartella dei download e scrivi

```
shasum -a 256 CheCavo-0.1.dmg
```

**Windows**: apri PowerShell nella cartella dei download e scrivi

```
Get-FileHash .\CheCavo-0.1-Windows-x64.exe
```

Confronta il risultato con la riga dello stesso file in `SHA256SUMS.txt`. Su Windows le lettere escono in maiuscolo: va bene lo stesso.
