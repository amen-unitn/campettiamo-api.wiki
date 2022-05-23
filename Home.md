# Campettiamo Wiki

Il gruppo "AMEN", sviluppatore del progetto Campettiamo, è composto dai seguenti membri:
- [Alex Callegaro](https://github.com/ale-0x)
- [Mattia Franzin](https://github.com/Mattia2700)
- [Enrico Stradiotto](https://github.com/StradeUni)
- [Nicola Bernardi](https://github.com/nicolabernardi)

Il progetto si basa sulla realizzazione di un'applicazione per dispositivi mobili, con una possibile estensione su Web, allo scopo di poter permettere agli utenti di usufruire della possibilità di prenotare campetti da calcio o da basket (estendibile successivamente ad altre tipologie) disponibili in tutto il territorio, previa registrazione dei quest'ultimo da parte del gestore.

## Link utili

- [Sprint backlog spreadsheet](https://docs.google.com/spreadsheets/d/1eKJhsa2mp3K0lpDf-qzlvJEnrgqYFshNskYn6lXXNwQ/edit?usp=sharing)
- [UI repository](https://github.com/amen-unitn/campettiamo-app.git)
- [Progect Apiary]()
- [Progect Heroku]()

## Git branching strategy
Come strategia principale abbiamo seguito queste linee guida:
 - Se le aggiunte / modifiche del codice erano già state testate e considerate funzionanti, il commit poteva essere tranquillamente effettuato nel branch principale [`dev`](https://github.com/amen-unitn/campettiamo-api/tree/dev);
 - Se le aggiunte / modifiche del codice erano nuove oppure non si era sicuri dell'effettiva correttezza del lavoro fatto, lo si riportava in un branch separato. Questo in genere prendeva il nome del "creatore" seguito da note riguardanti le nuove funzionalità (i.e. `"autore/note"` oppure `"autore-note"`);
 - Periodicamente si controllava mediante il comando `"git fetch"` per essere sicuri di non fare un commit con codice obsoleto;

## Definition of Done
Dato lo scopo dello Sprint attuale e prossimo assegnato dai committenti del corso e che la fase di testing vero e proprio delle APIs si svolgera nel prossimo Sprint (Sprint #2), possiamo dire che la nostra definizione di **Done** è: 
> *"Il codice è testato e documentato da ogni componente del gruppo ed è pronto per l'utilizzo"*.

Per *"testato"* s'intende che è stato verificato che il codice funzioni ma che possono esserci possibili modifiche ed ottimizzazioni future

## Sprint #1