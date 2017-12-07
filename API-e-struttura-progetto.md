## Documentazione
Link per acccedere alla documentazione costruita su Apiary: https://unitnhelpbot.docs.apiary.io/#

## API e strumenti utilizzati:
Questo è un elenco delle API e degli strumenti che verranno utilizzati nella realizzazione del progetto:
  - Google Maps API - https://developers.google.com/maps/
  - [NOT USED] Facebook API - https://developers.facebook.com/
  - Telegram API - https://core.telegram.org/api
  - [NOT USED] API.AI - https://dialogflow.com/
  - Node JS - https://nodejs.org/it/
  - Heroku - https://www.heroku.com/
  - ZenHub - https://www.zenhub.com/ link al nostro progetto: https://app.zenhub.com/workspace/o/tiamilani/progettoingegneriadelsoftware2/boards?repos=106597592
  - [NOT USED] MongoDB - https://www.mongodb.com/
  - MySQL
  - Jest - https://facebook.github.io/jest/


## Struttura del progetto:
Il progetto (bot Telegram / UI) verrà diviso in sezioni, in ognuna delle quali sarà possibile effettuare delle azioni a richiesta.

### API di Telegram:
- Le API di Telegram verranno utilizzate per la chat con il bot, in maniera da poter effettuare differenti richieste a seconda delle necessità dell'utente.

### Trasporti:
### I percorsi non vengono calcolati tramite Google Maps, ma attraverso il database ricostruito dai CSV di Trentino Trasporti Esercizio.

- API utilizzate:
  - Google Maps Directions API: fornisce un metodo per il calcolo di un percorso tra due posizioni; include anche la possibilità di scegliere il mezzo utilizzato per lo spostamento (auto, mezzi pubblici, a piedi ...).
  - Google Maps Distance Matrix API: fornisce un metodo per il calcolo di un percorso tra più posizioni.
  - Google Maps Geolocation API: fornisce un metodo per la geolocalizzazione del dispositivo (basandosi su GPS, WIFI e celle telefoniche circostanti).
- Grazie alle API fornite da Google Maps sarà possibile ricavare la posizione dell'utente, della fermata di bus/treno più vicina e il percorso ottimale per raggiungere tale posizione.

### Luoghi utili:
- API utilizzate:
  - Google Maps Places API: fornisce dei metodi per ottenere i luoghi e le relative informazioni (indirizzo, orari...).
- Grazie alle API fornite da Google Maps sarà possibile ricavare la posizione dell'utente, dei vari luoghi utili agli studenti (biblioteche, mense, copisterie ...).

### Eventi:
### Sezione non più implementata

- API utilizzate:
  - Le stesse API di Google Maps utilizzate in TRASPORTI.
  - Facebook Places Graph API: fornisce un metodo per ottenere i vari eventi (manifestazioni, convegni, incontri, feste ...) organizzati nella zona limitrofa rispetto alla posizione dell'utente.
- Grazie alle API fornite da Google Maps e Facebook sarà possibile per l'utente visualizzare gli eventi nella zona di Trento e visualizzare il percorso migliore per raggiungere tale evento.

### Mensa:
- API utilizzate:
  - Le stesse API di Google Maps utilizzate in LUOGHI UTILI.
- Grazie alle API fornite da Google Maps sarà possibile ricavare la posizione dell'utente e delle mense dell'Opera Universitaria nella zona di Trento.
