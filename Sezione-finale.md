# Diagramma infrastrutturale deploy finale
![image](https://user-images.githubusercontent.com/36733534/172198226-482e8726-0e94-4c80-a7ae-56ad6c96592f.png)

# Stack tecnologico utilizzato
Per realizzare questo progetto, il motore di database scelto è stato [`Neo4j`](https://neo4j.com/). E' stata creata un'istanza del servizio web gratuito offerto (Neo4J Aura - Free plan), in modo da non doverlo installare su [`Heroku`](https://campettiamo.herokuapp.com/) / `vps`, ove il server nodejs è in esecuzione.
In aggiunta a questo, sono stati utilizzati i seguenti servizi:
- `API Google Maps` (per mappe su applicazione mobile, ottenimento foto dei campi in base alla posizione, traduzione di indirizzi in posizioni geografiche
- `API Paypal` e `Braintree` per la gestione dei pagamenti
- `API Twilio Sendgrid` per l'invio di email per il recupero password

# CI/CD
Abbiamo predisposto una [`github action`](https://github.com/amen-unitn/campettiamo-api/actions/workflows/node.js.yml) che viene eseguita ad ogni push sul branch [`dev`](https://github.com/amen-unitn/campettiamo-api/tree/dev). In questa action vengono eseguiti tutti i test definiti per le API nel file [`test.js`](https://github.com/amen-unitn/campettiamo-api/blob/dev/test.js), tramite il modulo `supertest/jest`. L'action ha successo o fallisce in base alla riuscita dei test.
Su [`Heroku`](https://campettiamo.herokuapp.com/) abbiamo impostato il deploy automatico dal branch [`dev`](https://github.com/amen-unitn/campettiamo-api/tree/dev) qualora la [`github action`](https://github.com/amen-unitn/campettiamo-api/actions/workflows/node.js.yml) abbia successo.

# Conclusioni
Questo progetto ci ha insegnato l'importanza del lavorare in gruppo. In particolare abbiamo potuto sperimentare concretamente come una pianificazione puntuale del lavoro sia essenziale per la buona riuscita di un progetto. Abbiamo apprezzato la flessibilità offerta dalla metodologia Agile: anche operando delle modifiche al backlog in corso d'opera - come succede nelle situazioni reali, ove difficilmente il committente/cliente approva sempre tutto - si riesce ad avanzare nello sviluppo, senza ricadute su quanto già implementato e testato.