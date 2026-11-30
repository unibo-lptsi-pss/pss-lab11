# Un generatore di immagini e testo

Implementare da zero l'applicazione TarantulaNebula.
Questa semplicissima applicazione richiede un parametro da linea di comando e, una volta eseguita,
copia i file `jwst-tarantula-nebula.jpg` e `tarantula-nebula.md` nella cartella di destinazione passata come primo argomento da linea di comando.

Esportare l'applicazione come jar (usando `./gradlew shadowJar`), e provarla lanciando il jar eseguibile.

L'applicazione deve funzionare usando IL SOLO JAR (senza file accessori).

## Esempio d'uso

`java -jar tarantula-nebula.jar ciao/pluto`
Crea la cartella `ciao/pluto` nella cartella corrente (se non esiste già),
e vi copia dentro i file `jwst-tarantula-nebula.jpg` e `tarantula-nebula.md`.

## Passi

1. verificare che sia stato fornito esattamente un parametro
2. creare un `File` che abbia come percorso il parametro fornito
3. se il file non esiste, crearlo come cartella (si consideri il metodo `File.mkdirs()`)
4. verificare che il file sia una cartella
5. leggere le risorse dal classpath
6. leggere queste risorse come `byte[]` (si consideri l'uso di `InputStream.readAllBytes()`)
7. scrivere i due `byte[]` come file nella cartella di destinazione (si consideri l'uso di `Files.write(Path, byte[])`)
