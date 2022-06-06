## Repository Organization
Abbiamo deciso di suddividere il progetto `Campettiamo` in due repository, uno per la parte di [`Back-End`](https://github.com/amen-unitn/campettiamo-api) e l'altro per il [`Front-End`](https://github.com/amen-unitn/campettiamo-app).

### [Campettiamo APIs (Back-End)](https://github.com/amen-unitn/campettiamo-api)
- [`.github/workflows`](https://github.com/amen-unitn/campettiamo-api/tree/dev/.github/workflows): Contiene le configurazioni della [`GitHub Action`](https://github.com/amen-unitn/campettiamo-api/actions/workflows/node.js.yml)
- [`.env`](https://github.com/amen-unitn/campettiamo-api/blob/dev/.env): Contiene alcune variabili globali usate dalle funzioni
- [`api.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/api.js): Contiente tutte le APIs principali del nostro progetto
- [`auth.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/auth.js): Contiene le funzioni adibite all'autenticazione degli utenti
- [`db-models.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/db-model.js): Contiene le funzioni su cui si basano le APIs sopra specificate
- [`email.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/email.js): Contiene la funzione di supporto utilizzata per inviare le mail per il recupero password
- [`main.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/main.js): Contiene la funzione per l'avvio del server
- [`package-lock.json`](https://github.com/amen-unitn/campettiamo-api/blob/dev/package-lock.json) e [`Package.json`](https://github.com/amen-unitn/campettiamo-api/blob/dev/package.json): Contengono i riferimenti alle dipendences
- [`paypal.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/paypal.js): Contiene le funzioni che si interfacciano alle APIs di Paypal
- [`slot.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/slot.js): Contiene una classe di supporto per gli slot
- [`test.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/test.js): Contiene tutti i test usati dalla [`GitHub Action`](https://github.com/amen-unitn/campettiamo-api/actions/workflows/node.js.yml)

### [Campettiamo APP (Front-End)](https://github.com/amen-unitn/campettiamo-app)
In questo repository si trova la parte `Front-End` della nostra applicazione di cui verrà fornito il file `.apk`.

## Git branching strategy
Come strategia principale abbiamo seguito queste linee guida:
 - Se le aggiunte / modifiche del codice erano già state testate e considerate funzionanti, il commit poteva essere tranquillamente effettuato nel branch principale [`dev`](https://github.com/amen-unitn/campettiamo-api/tree/dev);
 - Se le aggiunte / modifiche del codice erano nuove oppure non si era sicuri dell'effettiva correttezza del lavoro fatto, lo si riportava in un branch separato. Questo in genere prendeva il nome del "creatore" seguito da note riguardanti le nuove funzionalità (i.e. `"autore/note"` oppure `"autore-note"`) o informazioni sul tipo di modifica (i.e. `"feature/note"`);
 - Periodicamente si controllava mediante il comando `"git fetch"` per essere sicuri di non fare un commit con codice obsoleto;

## Product Backlog
Nel [Product Backlog](https://docs.google.com/spreadsheets/d/1eKJhsa2mp3K0lpDf-qzlvJEnrgqYFshNskYn6lXXNwQ/edit?usp=sharing) è presente sia il `Product Backlog` che lo `Sprint Backlog`

## Definition of Done
Dato lo scopo dello Sprint attuale e prossimo assegnato dai committenti del corso e che la fase di testing vero e proprio delle APIs si svolgera nel prossimo Sprint (Sprint #2), possiamo dire che la nostra definizione di **Done** è: 
> *"Il codice è testato e documentato da ogni componente del gruppo ed è pronto per l'utilizzo"*.

Per *"testato"* s'intende che è stato verificato che il codice funzioni, superando i test cases, ma che possono esserci modifiche ed ottimizzazioni future, dovute a fattori che non siano un funzionamento errato

## Definition of Almost Done
La nostra definizione di **Almost Done** è: 
> *"Il codice è documentato da ogni componente del gruppo, è stato testato in maniera semplice, veloce, non strutturata e prima dell'utilizzo da parte dell'utente finale/committente dev'essere testato in maniera più intensiva."*.