Ora se vogliamo dividere più nello specifico, le singole sezioni da un punto di vista pratico saranno così composte:

### Trasporti:
- Tabella oraria di autobus e treni
- La possibilità di ottenere la fermata più vicina alla propria posizione
- L’ora di arrivo del prossimo autobus
- Utilizzando le informazioni ottenute da google maps si potrà mostrare il percorso ottimo utilizzando i mezzi pubblici per raggiungere un determinato posto

### How to:	
- Informazioni tasse
- Informazioni presenti nella sezione futuro studente del sito
- Informazioni open day
- Informazioni iscrizioni e rinnovi

### Luoghi utili:	
- L’utente selezionando un determinato pulsante potrà decidere di visualizzare la lista di determinati luoghi di trento, questi saranno principalmente biblioteche, sedi universitarie, mense, copisterie e studentati (ma probabilmente ne verranno aggiunti anche altri)

### Scadenze:	
### Non più implementata la sezione di scadenza specifica per complessità di gestione troppo elevata con il database
- Qui in base alla selezione dell’utente verranno mostrate le scadenze relative a  bandi come quello dell’opera universitaria per la presentazione dei documenti riguardanti la borsa di studio ed il posto alloggio, oppure le scadenze presenti nei bandi Erasmus ed Erasmus+ definiti dall'università 
- Un utente inoltre potrà impostare delle proprie scadenze

### Documenti:	
### Non più implementata per lasciare spazio ad altre sezioni
- Qui, sempre in base alla selezione dell’utente, verranno inviati direttamente i file pdf del bando che si desidera leggere

### Avvisi:
- Un semplice bottone per la scelta della facoltà che mostrerà gli avvisi del giorno presenti nei tabelloni di quella facoltà

### Mensa:
### Non è più possibile implementare la parte relativa alle telecamere per motivi di copyright
- Mostrare le mense più vicine
- Mostrare attraverso le telecamere (ove possibile) la situazione aggiornata della coda

### Eventi:
### Non più implementata per lasciare spazio ad altre sezioni
- Eventi organizzati dall’università
- Eventi presenti su Facebook ed organizzati a Trento

# Complessità

Ad ogni macro area è stato assegnato un peso in complessità definito da noi che svilupperemo ogni sezione.

### Trasporti (10)
Peso elevato causato dal calcolo delle rotte attraverso Google Maps, all'ottenimento di informazioni attraverso Google Maps e dai file csv di Trentino Trasporti; si cercherà di aggiornare settimanalmente i dati nel bot in maniera automatica

### How to (4)
Peso basso dovuto alla facile implementazione, non eccessivamente basso per tenere conto di possibili problemi di presentazione delle informazioni

### Luoghi utili (6)
Peso leggermente elevato in quanto bisognerà superare un primo scoglio del dover imparare ad usare le api fornite da Google Maps per ottenere la lista e le informazioni sui luoghi, ma dopo averlo fatto per la prima categoria, il lavoro diventerà meccanico per gli altri luoghi.

### Scadenze (5)
Peso medio per le stesse motivazioni di How to, l’inserimento delle informazioni qui potrebbe essere più complesso a causa del fatto che l’utente potrebbe inserire delle proprie scadenze

### Documenti (4)
Come per l’How to l’implementazione a prima vista sembra semplice, ma bisogna tenere conto di possibili problemi che si potrebbero presentare

### Avvisi (7)
Come per i luoghi utili qui si tratta di superare un primo scoglio che sarà la visualizzazione degli avvisi, ma dopo averlo fatto per una facoltà si potranno utilizzare le conoscenze acquisite per poter operare nelle altre facoltà

### Mensa (4)
Come per How to e Documenti

### Eventi (7)
Come per i luoghi utili bisognerà passare più tempo a capire come ottenere le prime informazioni, dopo di che avendo imparato il procedimento sarà più semplice