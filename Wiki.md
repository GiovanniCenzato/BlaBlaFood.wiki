# Introduzione
## Membri
* Andreatta Giulia - Giunsky
* Bragante Andrea - bragg13
* Cenzato Giovanni - GiovanniCenzato
* Gheda Roberto - r-gheda

## Project Idea
BlaBlaFood è un'applicazione che fornisce un metodo alternativo per consumare un pasto e conoscere persone.
Il nostro progetto si basa sulla progettazione di una web app dove è possibile condividere dei post con la community dove viene proposto un pranzo o una cena, da consumare a casa del ‘cuoco’ o da asporto.

## Links
[GitHub](https://github.com/GiovanniCenzato/BlaBlaFood.git)

[Apiary](https://blablafood.docs.apiary.io/)

[Milestone #4](https://docs.google.com/document/d/1VOvWqTBlN6zifJI0sLAhX8TiAcLS_A--9tDKTukR9as/edit?usp=sharing)

[Backlog](https://docs.google.com/spreadsheets/d/1Mkq0kpk8K_n4UIf7wJa3c3Z0arZav3nGYQzsjbVTN8w/edit?usp=sharing)

[Test Cases Sprint#1](https://docs.google.com/spreadsheets/d/1wODDeM7mbLsy9Z-n6Ed5Z5yjNu7sR0SOnQPboryhhIk/edit?usp=sharing)

[Heroku](https://blablafoodis2.herokuapp.com/)

# Sezione Generale
## Organizzazione repo
Abbiamo deciso di creare un'unica repository che contenesse front-end e back-end, in quanto suddividere queste in due repository a se stanti non ci avrebbe portato particolari benefici. Nel momento in cui la web app risulterà piu ingombrate valuteremo la suddivisione della repo. Quando il progetto  Nella Repository sono presenti due cartelle: ‘app’ e ‘public’.
In ‘app’ ci sono i file che compongono il back end e troviamo al suo interno altre due cartelle: ‘api’, contenente le api della web app, e ‘models’, contenente i file javascript che rappresentano i modelli che verranno in seguito caricati sul database.
Invece all’interno della cartella ‘public’ sono presenti i  file html che servono da front end.

## Strategia di branching
La strategia che abbiamo deciso di adottare è la Feature branch in quanto ogni componente viene sviluppata in un branch a parte, ossia le diverse User Story hanno dei branch a sé stanti perché saranno delle feature implementabili. Al completamento dello sviluppo delle diverse User Story verrà effettuato il merge con il main branch.

## Link al product backlog
[Milestone #4](https://docs.google.com/document/d/1VOvWqTBlN6zifJI0sLAhX8TiAcLS_A--9tDKTukR9as/edit?usp=sharing) 

## Definizione di Done
Un determinato lavoro si intende completato quando: 
1. il codice è conforme alle linee guida del progetto
1. esso viene accuratamente commentato, documentato e testato
1. il testing deve essere effettuato da almeno due persone del team
1. devono essere sottoposti il maggior numero di test cases, diversificati tra loro
1. i test devono essere superati
1. accettazione del product owner
1. il tutto deve essere inviato al suo ramo specifico
1. deve avvenire l’unione al ramo master
1. check finale per garantire correttezza dell’inserimento dell'elaborato


# Sezione Sprint #1

## Goal
Durante questo Sprint il nostro goal è presentare un’applicativo web funzionante, con relativa documentazione, che comprenda le funzionalità più importanti. In particolare il sistema di gestione degli utenti (quindi la creazione di un account e i meccanismi di login/logout) e degli annunci, per garantire l’utilizzo base dell’app. Quest’ultimo obiettivo comprende la possibilità di pubblicare un annuncio, di rispondervi e di vedere quelli disponibili. 
Le user story che vogliamo portare a termine sono le prime 8 in ordine di importanza (elenco ordinato presente nella Milestone#4).  


## Sprint Planning
Durante il meeting per la pianificazione dello sprint abbiamo analizzato i dettagli di ogni singola User Story cercando di capire come realizzarla e stimando assieme l’effort di ognuna, in termine di story points. Inizialmente abbiamo pianificato le ore di lavoro che avremmo avuto a disposizione durante lo Sprint, poi abbiamo dato una definizione di ‘Done’ e ‘Sprint Goal’ in modo tale da specificare come e cosa vogliamo portare a termine alla fine di questo Sprint. Dopo aver discusso e chiarito tutti i nostri dubbi abbiamo steso il documento [Backlog](https://docs.google.com/spreadsheets/d/1Mkq0kpk8K_n4UIf7wJa3c3Z0arZav3nGYQzsjbVTN8w/edit?usp=sharing) dove si può visionare la tabella di Product Backlog completa, lo Sprint Backlog e la Burndown Chart.

## Test cases
Link al documento contenente i test cases per lo Sprint#1: [Test Cases](https://docs.google.com/spreadsheets/d/1wODDeM7mbLsy9Z-n6Ed5Z5yjNu7sR0SOnQPboryhhIk/edit?usp=sharing)

## Sprint review
Il prototipo su cui abbiamo lavorato possiede tutte le features descritte nel goal di questo sprint. Siamo riusciti a valutare in modo accurato il lavoro richiesto e non abbiamo avanzato tempo per lavorare su altri task. La demo che abbiamo realizzato sa così rispecchiare, sia da un punto tecnico che grafico, l'uso complessivo della nostra web app inteso nel backlog.
Prevediamo che le user stories mancanti saranno un’estensione di ciò che abbiamo già prodotto e finalizzeranno il progetto in maniera totale.

## Product BackLog refinement
Il backlog non ha subito grandi modifiche durante questo sprint in quanto è stato analizzato approfonditamente nella parte iniziale. Infatti le user stories su cui abbiamo ancora alcuni dubbi rappresentano parti meno essenziali della web app, su di cui ci concentreremo durante il secondo sprint.
Gli aspetti su cui abbiamo più discusso sono di natura grafica come il fatto di unire in un’unica pagina i form di accesso e registrazione utente e altre piccole accortezze come i campi da richiedere durante la compilazione del form per la creazione dell’annuncio.

## Sprint Retrospective
Durante lo sviluppo del progetto abbiamo separato il carico di lavoro in modo tale che due di noi si concentrassero maggiormente nei task di back end, mentre gli altri due in quelli di front end. Questa spartizione però non è stata netta, in quanto uno degli obiettivi del progetto è aiutare tutti i membri del gruppo ad espandere le proprie conoscenze anche al di fuori della propria specializzazione. 
Per rendere il nostro lavoro più veloce ed efficiente sarebbe stato utile organizzarci meglio nell'ordine in cui sviluppare certe features, infatti a volte è capitato di non poter passare immediatamente alla fase di testing perchè parte delle task non erano ancora funzionanti.
In generale siamo riusciti a collaborare in maniera efficace tenendoci in contatto quotidianamente, attraverso la piattaforma Telegram per dubbi veloci e con Discord per fare dei brevi Daily Scrum mattutini così da capire cosa era stato svolto il giorno precedente e come pianificare l’odierno.

# Sezione Sprint #2

## Goal
L'obiettivo da noi prefissato durante il secondo sprint è quello di portare a termine le User Story prestabilite all'inizio del progetto. Quindi vogliamo rendere possibile modificare il proprio account e gli annunci relativi ad esso, sarà essenziale l'implementazione di una modalità per l'acquisto dei pasti. Infine implementeremo la possibilità di recensire gli utenti in base all'esperienza fornita, in maniera tale da avere un sistema di LevelUp del profilo e poter visualizzare i feedback ricevuti. Le user story che vogliamo portare a termine sono dalla numero 9 alla 16 in ordine di importanza (elenco ordinato presente nella Milestone#4). Inoltre, in aggiunta ai testing che saranno effettuati sulle User Story dello Sprint#2, saranno completati i Test Cases delle User Story appartenenti allo Sprint#1.

## Sprint Planning
La pianificazione di questo Sprint è avvenuta online in quanto risultava difficoltoso un incontro frontale tra tutti noi. Attraverso alcune ricerche siamo venuti a conoscenza di una tecnica chiamata Story Mapping, ossia un metodo efficace per visualizzare in maniera chiara ogni componente del product backlog, abbiamo così deciso di realizzarla per affrontare al meglio questo secondo Sprint. In seguito abbiamo verificato che tutte le User Story scelte in precedenza risultassero adatte e esaustive, avendo un riscontro positivo, così abbiamo ricalcolato le ore di lavoro che avremmo avuto a disposizione e abbiamo esteso il documento di [BackLog](https://docs.google.com/spreadsheets/d/1Mkq0kpk8K_n4UIf7wJa3c3Z0arZav3nGYQzsjbVTN8w/edit?usp=sharing) inserendo la sezione relativa allo Sprint#2. L'esperienza ottenuta in seguito allo Sprint#1 ci ha aiutato a suddivere il lavoro più velocemente, soprattutto grazie al fatto di aver prefissato in precedenza la definizione di 'Done'. 

## User Stories

![image](https://user-images.githubusercontent.com/33253698/172481483-093dece3-ff2e-4299-b640-e9c66981f2b4.png)
![image](https://user-images.githubusercontent.com/33253698/172481509-2221d826-dbde-4195-9476-49d4ac2b892a.png)


## Test cases
Link al documento contenente i test cases relativi allo Sprint#2, ossia espansione dei test cases dello Sprint#1 : [Test Cases](https://docs.google.com/spreadsheets/d/1ibpbQ8pTp4-JbH0tQnFGFXxjbX8zhCF06jXRFf5MqDs/edit?usp=sharing)

## Sprint review
La realizzazione dei task del secondo sprint non è stata totale in quanto abbiamo stimato erroneamente del tempo da impiegare.
Infatti, l'implementazione delle nuove user stories e la fase di testing hanno preso più tempo del previsto, trovandosi a dover scegliere a cosa dare la precedenza e cosa rimandare ad un futuro sprint.
Per questo motivo, abbiamo deciso di rimandare l'implementazione di "Modifica dell'annuncio", "Sistema di pagamento" e "Filtri di ricerca avanzati".
"Modifica dell'annuncio" e "Filtri di ricerca avanzati" richiedevano un'implementazione più raffinata della gestione delle date, degli orari, delle location e del modo in cui vengono cercati gli annunci nel database, che sarebbe costato più ore di quante previste e quindi sarebbe stato per noi proibitivo.
Per quanto riguarda il "Sistema di pagamento", ci siamo trovati a fare i conti con una logica della webapp che ci metteva in difficoltà: la necessità di una conferma per la prenotazione, feature che trovavamo necessaria, rendeva difficile inserire un sistema per pagare senza l'implementazione di un qualche sistema di notifica. In particolare, nel momento in cui un utente si prenota deve attendere la conferma dell'utente per essere effettivamente prenotato, quindi ci chiedevamo dove inserire il pagamento. Le alternative a cui abbiamo pensato sono:

- Far pagare l'utente nel momento in cui si prenota attraverso PayPal. Il servizio è semplice da implementare e consente il rimborso, ma non ci sembrava una buona idea fare dei pagamenti in anticipo senza la certezza di avere il piatto richiesto.

- Far pagare l'utente una volta confermato il posto. Sarebbe stato utile un sistema di notifica che avvisasse l'utente dell'avvenuta conferma e che lo invitasse dunque a pagare per il piatto, ma anche così abbiamo ritenuto che una prenotazione in tre passaggi (first attempt, conferma, pagamento) risultasse troppo verbosa per un'app che ha tra gli scopi la semplicità di utilizzo.

Abbiamo deciso quindi di dare precedenza allo sviluppo delle altre user stories per non rimanere bloccati e di rimandare al prossimo sprint quest'implementazione, poichè al momento attuale gli utenti possono comunque dare un prezzo al loro annuncio e scambiarsi soldi in contanti.
  
Per quanto riguarda invece "Filtri di ricerca avanzati", ci siamo accorti che lavorare con le date e gli indirizzi è più complesso del previsto, e allo stesso modo ci risultava difficile implementare le due cose senza lasciare indietro altro. Al momento, gli utenti possono visualizzare sulla mappa gli annunci vicini a loro, e verificarne la data direttamente dalla pagina principale, quindi con un piccolo sforzo in più di quanto sarebbe stato con un filtro di ricerca apposito, ma comunque sono visualizzabili tutte le informazioni degli annunci.

Infine, per quanto riguarda "Modifica dell'annuncio", era una delle ultime user stories rimaste da completare, ma a causa di un'erronea estimate dei task non abbiamo avuto il tempo di implementarla. Al momento, se un utente si accorge di aver fatto un errore nell'annuncio può comunque evitare di confermare le persone che lo prenotano. È una soluzione "toppa" indubbiamente e non mantenibile nel lungo termine, ma per il momento non intacca le funzionalità dell'applicazione. 

## Product BackLog refinement
Un possibile terzo sprint comporterebbe la rivisitazione delle user stories che, per mancanza di tempo, non siamo ancora riusciti a implementare. La sezione precedente contiene una sintesi dei motivi di questo ritardo. 
Il sistema di pagamento, in particolare, è un aspetto che ha bisogno di una riflessione più profonda prima di essere implementato. Infatti ancora prima di inserire il meccanismo di pagamento nella web app, bisognerebbe considerare le piattaforme e servizi più efficaci che garantiscano i seguenti vantaggi:
* sicurezza, per evitare truffe o accrediti imprevisti
* chiarezza, per sapere chi sono i beneficiari del pagamento
* semplicità
* velocità

Un passaggio importante di questo progetto sarebbe il porting della web application ad un'applicazione per smartphone. Dal punto di vista dell'utente finale risulterebbe comodo l'utilizzo di questo servizio attraverso un'app fruibile dal telefono.
Tale processo richiederebbe un tempo maggiore ed un team piu specializzato in programmazione mobile.

## Sprint Retrospective
Durante questo secondo Sprint è accaduto spesso che le attività richiedessero più tempo del previsto, come per esempio: lo sviluppo delle UI, il mal funzionamento dei collegamenti tra pagine e i testing delle api. La documentazione inoltre ha richiesto una particolare attenzione nel rispettare il modello discusso a lezione.

Tuttavia in questo Sprint abbiamo approfondito le nostre competenze e messo in pratica quelle apprese durante quello precedente. Abbiamo comunicato in maniera piu efficace, in modo tale da rendere piu snella la suddivisione del lavoro e dei task. Dopo il primo sprint abbiamo capito come approcciarci ai diversi task, i punti di forza di ogni componente del gruppo e abbiamo cercato di sfruttare queste due cose al meglio.

# Sezione Finale

## Diagramma infrastrutturale del deploy
![photo_2022-06-07_11-05-56](https://user-images.githubusercontent.com/104999932/172363137-22fe3e75-acc7-46be-b410-6de255fffdaf.jpg)
L'infrastruttura utilizzata è relativamente semplice: il browser si interfaccia con la parte di frontend, che dialoga a sua volta attraverso REST con le API, che a loro volta si interfacciano con il database MongoDB.
Per la parte di continous integration abbiamo utilizzato github actions, ma purtroppo abbiamo riscontrato dei problemi nel funzionamento.

## Conclusioni
Nonostante le difficoltà e la quantità di tempo necessario per implementarlo, il progetto ci ha coinvolto molto positivamente, soprattutto perche per alcuni componenti del gruppo questa è stata la prima esperienza di sviluppo frontend e backend di una webapp. Tutto il processo di produzione ha messo in evidenza quante siano le conoscenze necessarie a presentare un prodotto funzionante per un possibile cliente, come la configurazione di un database, l'implementazione di APIs, lo sviluppo dell'interfaccia grafica, la programmazione in javascript, gli incontri scrum e la documentazione tecnica. Questi sono solo alcuni esempi di ciò che abbiamo messo in pratica durante queste quattro settimane. Possiamo affermare che questa esperienza ci ha fatto davvero capire cosa significa lavorare in un team e ci aiuterà sicuramente in futuro ad affrontare in maniera più metodica ciò che il mercato del lavoro avrà da offrire.