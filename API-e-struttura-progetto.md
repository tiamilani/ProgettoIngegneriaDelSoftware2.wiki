## Documentazione
Link per acccedere alla documentazione costruita su Apiary: https://unitnhelpbot.docs.apiary.io/#

## API e strumenti utilizzati:
Questo è un elenco delle API e degli strumenti che verranno utilizzati nella realizzazione del progetto:
  - Google Maps API - https://developers.google.com/maps/
  -  F̶a̶c̶e̶b̶o̶o̶k̶ ̶A̶P̶I̶ - https://developers.facebook.com/
  - Telegram API - https://core.telegram.org/api
  -  A̶P̶I̶.̶A̶I̶ - https://dialogflow.com/
  - Node JS - https://nodejs.org/it/
  - Heroku - https://www.heroku.com/
  - ZenHub - https://www.zenhub.com/ link al nostro progetto: https://app.zenhub.com/workspace/o/tiamilani/progettoingegneriadelsoftware2/boards?repos=106597592
  - MongoDB - https://www.mongodb.com/


## Struttura del progetto:
Il progetto (bot Telegram / UI) verrà diviso in sezioni, in ognuna delle quali sarà possibile effettuare delle azioni a richiesta.

### API di Telegram:
- Le API di Telegram verranno utilizzate per la chat con il bot, in maniera da poter effettuare differenti richieste a seconda delle necessità dell'utente.

### Trasporti:
I percorsi non vengono calcolati tramite google maps ma attraverso il database ricostruito dai csv di trentino trasporti

- API utilizzate:
  - Google Maps Directions API: fornisce un metodo per il calcolo di un percorso tra due posizioni; include anche la possibilità di scegliere il mezzo utilizzato per lo spostamento (auto, mezzi pubblici, a piedi ...).
  - Google Maps Distance Matrix API: fornisce un metodo per il calcolo di un percorso tra più posizioni.
  - Google Maps Geolocation API: fornisce un metodo per la geolocalizzazione del dispositivo (basandosi su GPS, WIFI e celle telefoniche circostanti).
- Grazie alle API fornite da Google Maps sarà possibile ricavare la posizione dell'utente, della fermata di bus/treno più vicina e il percorso ottimale per raggiungere tale posizione.

### Luoghi utili:
- API utilizzate:
  - Le stesse utilizzate in TRASPORTI.
- Grazie alle API fornite da Google Maps sarà possibile ricavare la posizione dell'utente, dei vari luoghi utili agli studenti (biblioteche, mense, copisterie ...) e il percorso ottimale per raggiungere tale posizione.

### Eventi:
### Sezione non più implementata

- API utilizzate:
  - Le stesse API di Google Maps utilizzate in TRASPORTI.
  - Facebook Places Graph API: fornisce un metodo per ottenere i vari eventi (manifestazioni, convegni, incontri, feste ...) organizzati nella zona limitrofa rispetto alla posizione dell'utente.
- Grazie alle API fornite da Google Maps e Facebook sarà possibile per l'utente visualizzare gli eventi nella zona di Trento e visualizzare il percorso migliore per raggiungere tale evento.

### Mensa:
- API utilizzate:
  - Le stesse API di Google Maps utilizzate in TRASPORTI.
- Grazie alle API fornite da Google Maps sarà possibile ottenere il percorso migliore per raggiungere le mense dell'opera universitaria nella zona di Trento.
