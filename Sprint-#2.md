## Goal

Lo scopo di questo [`Sprint #2`](https://github.com/amen-unitn/campettiamo-api/releases/tag/sprint-2) è stato quello di implementare e testare tutte le funzionalità da noi introdotte.
È stato implementato il controllo dell'accesso a tutti i metodi alle sole tipologie di utenti autorizzate. Solo determinati utenti potranno avere accesso a funzionalità particolari come, per esempio, un `GESTORE` potrà creare un nuovo campo mentre un `UTENTE` no.

Abbiamo diviso in categorie il lavoro fatto e per ognuno di esse abbiamo specificato quale `User Story` riguarda.

- ### **Testing**
    - *CERCA CAMPO*
    - *PRENOTA CAMPO*
    - *INFORMAZIONI CAMPO*
    - *VISUALIZZA PRENOTAZIONI ATTIVE*
    - *VISUALIZZA PRENOTAZIONI PER CAMPO*
    - *ANNULLA PRENOTAZIONE*
    - *PAGAMENTO PRENOTAZIONE*
    - *GESTISCI CAMPO*
    - *GESTISCI ACCOUNT*
    - *REGISTRAZIONE*
    - *ACCESSO*
    - *RECUPERO CREDENZIALI*
    - *GESTISCI DISPONIBILITÀ*
- ### **UI (User Interface)**
    - *PRENOTA CAMPO*
    - *INFORMAZIONI CAMPO*
    - *VISUALIZZA PRENOTAZIONI ATTIVE*
    - *VISUALIZZA PRENOTAZIONI PER CAMPO*
    - ~~*PAGAMENTO PRENOTAZIONE*~~ (Integrato in `PRENOTA CAMPO`)
    - *GESTISCI CAMPO*
    - *GESTISCI ACCOUNT*
    - *REGISTRAZIONE*
    - *ACCESSO*
    - *RECUPERO CREDENZIALI*
    - *GESTISCI DISPONIBILITÀ*
- ### **APIs (Application Programming Interfaces)**
    - *ANNULLA PRENOTAZIONE*
    - *PAGAMENTO PRENOTAZIONE*
    - *GESTISCI CAMPO*
    - *GESTISCI ACCOUNT*
    - *REGISTRAZIONE*
    - *ACCESSO*
    - *RECUPERO CREDENZIALI*
    - *GESTISCI DISPONIBILITÀ*
    - ~~*CONFERMA PRENOTAZIONE*~~ (Rimosso)

Abbiamo impostato le [`GITHUB ACTIONS (CICD)`](https://github.com/amen-unitn/campettiamo-api/actions/workflows/node.js.yml) per eseguire i test automaticamente ad ogni commit.

## Sprint Planning

La strategia utilizzata è stata pressoché identica al precedente [`Sprint #1`](https://github.com/amen-unitn/campettiamo-api/wiki/Sprint-%231).
In questo sprint siamo riusciti a sistemare le difficoltà affrontate nella precedente run e siamo riusciti a mantenere aggiornato lo [`Sprint Backlog`](https://docs.google.com/spreadsheets/d/1eKJhsa2mp3K0lpDf-qzlvJEnrgqYFshNskYn6lXXNwQ/edit?usp=sharing).

## Test cases

[Spreadsheet dei test case](https://docs.google.com/spreadsheets/d/1eKJhsa2mp3K0lpDf-qzlvJEnrgqYFshNskYn6lXXNwQ/edit?usp=sharing)

## Sprint review

Analizzando, il giorno prima della deadline dello [`Sprint #2`](https://github.com/amen-unitn/campettiamo-api/releases/tag/sprint-2), che cosa è stato fatto, è emerso che:

- Siamo riusciti a completare tutto ciò che ci eravamo prefissati apparte alcuni particolari
- In `GESTISCI CAMPO` abbiamo notato che effettuare la modifica di uno slot risultava rischiosa, quindi abbiamo deciso che se si vuole modificare uno slot è neccessario eliminare quello esistente per poi procedere alla creazione di quello nuovo
- In `PRENOTA CAMPO` abbiamo deciso di integrare il pagamento della prenotazione come condizione neccessaria alla conferma della stessa. In questa release, in caso di cancellazione di una prenotazione, non è stato implementato il rimborso del credito. Questo ci ha portati a rimuovere dall'idea originale la funzione dell'eliminazione automatica delle prenotazioni non confermate
- Sempre in `PRENOTA CAMPO` abbiamo deciso di permettere di effettuare solo la prenotazione dell'intero campo. Questo differice dalla nostra idea iniziale di permettere la prenotazione del campo per persona o squadra
- Nel precedente [`Sprint #1`](https://github.com/amen-unitn/campettiamo-api/wiki/Sprint-%231) abbiamo implementato la funzione in `INFORMAZIONI CAMPO` che ci permetteva di ottenere l'immagine del campo, ottenuta dalle `API di Google Maps`. In questo [`Sprint #2`](https://github.com/amen-unitn/campettiamo-api/releases/tag/sprint-2) non siamo riusciti ad implementarlo nel lato `Front-End` dato che i metodi forniti da `React Native` non ce lo hanno permesso.

## Product backlog refinement

Abbiamo recuperato e ultimato le componenti delle user story non completate del precedente [`Sprint #1`](https://github.com/amen-unitn/campettiamo-api/wiki/Sprint-%231) e terminato la parte `Front-End` del nostro software.

Infine abbiamo integrato documentazione e testing per ogni user story completata.

## Sprint retrospective

### Cosa ha funzionato

- **suddivisione del lavoro**: dividere la user story in più fasi, scegliendo chi fa che cosa si è dimostrato assai utile e conveniente. Non ci sono stati momenti in cui qualcuno non sapeva che cosa fare, che sono una delle peggiori cause di perdita di tempo

- **strategia di branching**: il repository non ha avuto problemi di inconsistenza

- **meeting frequenti**: tenersi aggiornati sull'avanzamento dei lavori

- **planning**: siamo riusciti ad organizzarci meglio aiutandoci a vicenda per risolvere quelle lacune di competenze e conoscenza così da velocizzare lo svolgimento dello [`Sprint #2`](https://github.com/amen-unitn/campettiamo-api/releases/tag/sprint-2) ed allo stesso tempo apprendere nuove nozioni dai colleghi

- **aggiornamento dello sprint backlog**: siamo riusciti ad aggiornare lo [`Sprint Backlog`](https://docs.google.com/spreadsheets/d/1eKJhsa2mp3K0lpDf-qzlvJEnrgqYFshNskYn6lXXNwQ/edit?usp=sharing) più frequentemente rispetto al precedente [`Sprint #1`](https://github.com/amen-unitn/campettiamo-api/wiki/Sprint-%231) anche se non quotidianamente