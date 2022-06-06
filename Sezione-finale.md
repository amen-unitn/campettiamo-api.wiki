# Diagramma infrastrutturale deploy finale

# CI/CD
Abbiamo predisposto una github action che viene eseguita ad ogni push sul branch dev. In questa action vengono eseguiti tutti i test definiti per le API nel file test.js, tramite il modulo supertest/jest. L'action ha successo o fallisce in base alla riuscita dei test.
Su Heroku abbiamo impostato il deploy automatico dal branch dev qualora la github action abbia successo.

# Stack tecnologico utilizzato
Per realizzare questo progetto, il motore di database scelto è stato Neo4j. E' stata creata un'istanza del servizio web gratuito offerto (Neo4J Aura - Free plan), in modo da non doverlo installare su heroku / vps.
In aggiunta a questo, sono stati utilizzati i seguenti servizi:
- API Google Maps (per mappe su applicazione mobile, ottenimento foto dei campi in base alla posizione, traduzione di indirizzi in posizioni geografiche
- API Paypal e Braintree per la gestione dei pagamenti
- API Twilio Sendgrid per l'invio di email per il recupero password

# Conclusioni

