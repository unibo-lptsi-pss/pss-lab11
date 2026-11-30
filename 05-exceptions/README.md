# Palestra sulle eccezioni

### Controllare la correttezza degli argomenti e lanciare RuntimeException

Nel costruttore `ServiceBehindUnstableNetwork(double, int)`,
aggiungere un controllo che la probabilità sia compresa tra 0 (incluso) e 1 (escluso).
Se il controllo fallisce, deve essere lanciata una `IllegalArgumentException` con un messaggio appropriato.

### Catturare eccezioni esistenti

Implementare i metodi `UseArithmeticService.retrySendOnNetworkError`
e `UseArithmeticService.retryReceiveOnNetworkError`
come descritto nel codice sorgente.

### Progettare nuove eccezioni

Creare una `NetworkException extends IOException` con due costruttori.
Il costruttore 0-ario deve creare un'eccezione il cui messaggio sia "Network error: no response".
Il costruttore 1-ario deve prendere in input una String, e creare il messaggio "Network error while sending message: <message>"

Modificare `ServiceBehindUnstableNetwork.accessTheNetwork()`
in modo che lanci la nuova eccezione.
Si noti che i blocchi che catturavano `IOException` continuano a funzionare.

### Controllare la correttezza degli argomenti e preservare lo stacktrace quando si rilancia

Modificare `ServiceBehindUnstableNetwork.sendData` in modo che,
invece di stampare, lanci una IllegalArgumentException con lo stesso messaggio.
L'eccezione deve essere lanciata se il nome dell'operatore non è tra le parole chiave accettate,
o se la stringa fornita non rappresenta un numero valido.

**Nota:** la nuova eccezione lanciata deve *preservare* lo stacktrace della
`NumberFormatException` originale (che deve essere impostata come causa dell'eccezione).

### Usare le eccezioni per segnalare uno stato eccezionale

Rimuovere tutte le `println` da `ArithmeticService`: quando il sistema entra in uno stato inconsistente,
deve essere lanciata una `IllegalStateException` con lo stesso messaggio della stampa.
Ricordarsi di preservare lo stacktrace delle eccezioni che ne sono la causa, se presenti.

### Usare `finally` per eseguire codice anche dopo il `return`

Modificare `ArithmeticService.process()`:
in ogni caso, quando il flusso di controllo esce dal metodo,
deve essere eseguito `commandQueue.clear()`.

Suggerimento: usare `finally` in modo appropriato.
