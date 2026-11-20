Si era messo medici con codice, nome, cognome, specializzazione. 
Si è quindi garantito di inserire ulteriori indirizzi email e anche contatti; fra cui almeno qualcosa. 
Si è quindi limitata a un campo note, con descriione quindi di qualsiasi genere. 
Si potrebbe mettere una nota col numero di telefono, maternità o qualsiasi altra informazione utile. 
Quaso si potrbebe fare meglio con una sefconda soluzione. 
Invece di inserire le note, si può immaginare di introdurre un'entità dedicata agi contatti che il medico ha. 
Si può quindi introdurre un'altra entità definita "contatto". 
Gli attirubit possono essere gli stessi che abbiamo quadnor egistriamo un nuovo numero sul telefono. 
Notiamo che si hanno modellazioni e aggiunta di campi. 
Per tipo di contatto si itnende indirizzo email, pec, cellulare numero di casa o simili. .
Tutto si può mettere come attributo definito "tipo". 
Il dominio di attributo sarà quindi dato da cellulare, numero di casa, pec e altro con anche quello che potrebbe uscire al futuro. 
Altro attirbuo importante è il valore, o il contatot in sè; il numero di cellulare appunto. 
con questo sistema si è già sistemato. 
La rigidità quindi che si ha nel medico, non si ha nel contatto; avendo quindi due relazioni. 
Il medico può avere quindi diversi contatti, che sottostanno alal relazione "raggiungibilità". 
Il medico può quindi avere 0 o tanti contatti, mentre, il contatto è unico per il medico. 
In questo modo si può modellare l'esatto numero di contatti. 
Per identificativo del contatto si potrebbe benissimo mettere un ID, così da distinguere un contatto dall'altro. 
Si ptorebbe anche pensare di mettere anche il tipo, che però risulterebbe restirttivo. 
Infatti, se un medico ha 3 cellulari potrebbe volere dare 3 diversi numeri. 
Per evitare quindi di prendere tutti gli attirubit dlel'entità, è meglio creare una seconda entità e linkare la prima con una relazione così da memorizzare tanti qcontatti quanti si vogliono. 
Lo schema si può quindi benissimo modificare in un altro e viceversa. 
Altra soluzione al problema è chiedere al medico di fornire almeno 1 contatto obbligatoriamente. 
Altro esercizio
Ogni sede ha un indirizzo ha una sede dove si trova il sito e il numero del telefono. 
La sede con indirizzo.
Ogni sede ci interessa diverse informazioni; sappiamo inotlre che nome della cità più indirizzo identifica il tutto. 
DObbiamo quindi modellare la sede dello studio medico come fosse un'entità. 
Si deve quindi introdurre inizialmente l'entità sede
Per ogni medico viene nominato almeno un sostituto, con ogni medioc identificato da un codice fiscale. 
Si deve anche introdurr enome e cognome dei medici
In ogni sede lavorano diversi medici
Si deve quindi identificare il sostituto del medico, che, anche a sua volta, però, è un medico. 
Abbiamo quindi a che fare con una relazione che si può deinifre come "sostituzione" che descrive come un medico può andare anche a sostituire un altro medico. 
Quando il medicco svolge il ruolo di sostituto. 
Un medico, però, può anche essre sostituito da più persone. 
Quindi ci sono più medici che pososno svolgere tale compito avendo allora uan distribuzione di 1 a N. 
Il paziente 

---
# Gestione delle informazioni in studio dentistico
Si veda qui la creazione di un database utile per la creazione di uno studio dentistico, dove dobbiamo introdurre diverse entità e attributi chiave. 
## Entità "sede" e attributi
La sede ha attributi chiave come:
- Indirizzo
- Città
Questi, insieme, identificano univocamentae una sede, costituendo appunto un identificatore. 
Oltre a questi altri attributi importanti sono:
- Numero di telefono
- Sito web
- Messaggio
## Entità Medico e attributi
Ogni sede ospita diversi medici, e, per ciascun medico, dobbiamo tenere traccia di specifiche informazioni:
- Nome
- Cognome
- Email
- Numero di telefono
- Specializzazione
### Identificazione univoca del medico
E' importante notare che ogni medico ha anche un "codice fiscale" che lo identifica in modo univoco, e lavora esclusivamente presso una sede. Pertanto, possiamo stabilire una relazione uno a uno fra i medici e le sedi
### Gestione dei sostituti
Inoltre, per ogni medico, è necessario anche nominare almeno un "sostituto". Questo sostituto può essere un altro medico all'interno dello stesso studio. Quindi, c'è una relazione di tipo "amicizia" fra i due medici. 
## Entità "sostituzione" fra i medici
L'entità "sostituzione" descrive la possibilità di un medico di sostituire un altro medico. Qui si stabilisce che ogni medico può sostituire un solo collega, mentre un medico può essere sostituito da più colleghi. Questo crea allora una relazione uno a uno fra i medici sostituiti e quelli che effettuano la sostituzione. 
## Gestione dei pazienti
Si passa ora ai pazienti, che possono prenotare visite in base alla disponibilità di specialisti nella sede medica. Ogni paziente è registrato anche con un "codice di rispetto", il quale funge da identificatore univoco. 
### Attributi dei pazienti
Il principale attributo di interesse per i pazienti è il "codice fiscale", che risulta essere un identificativo. 
Oltre a questo, possiamo anche includere altre informazioni come il nome e il cognome. 
## Gestione delle visite e delle fatture
Per ogni visita effettuata da un paziente, registriamo anche un "numero di prenotazione" come identificatore. Le visite ricordiamo essere sempre associate a un medico specifico, con ogni visita preposta ad avere una "data" e "un'ora di inizio". 
Si tiene inoltre traccia del paziente che ha effettuato la visita. 
### Gestione delle fatture
Le fatture sono un elemento chiave nella gestione delle visite. Ogni fattura è identificata anche da un "numero di fattura" e ha una "data di fatturazione". Poichè non è possibile avere due fatture con lo stesso numero nello stesso giorno, il numero di fattura diventa un identificatore. Questo vincolo è espresso anche mediante la relazione fra le visite e le fatture. 
### Chiarezza nell'identificazione
E' importante notare che, per evitare la duplicazione delle informazioni, è fondamentale non ripetere i dati relativi ai medici più volta nel modello. Invece, utilizziamo l'identificatore per fare riferimento ai medici in modo univoco. 
#### Utilizzo degli identificatori
Gli identificatori sono fondamentali per distinguere in modo univoco le diverse entità all'interno del modello. Possiamo inoltre identificare le entità con attributi specifici, come:
- "Codice fiscale", per i medici
- "Numero di prenotazione" per le visite
## Relazioni fra le entità
Le relazioni fra le entità giocano un ruolo cruciale nella modellazione dei dati. Ad esempio, la relazione fra i medici e sostituti è uno a uno, il che significa che un medico può sostituire un solo collega, ma essere sostituito da più colleghi. 
## Considerazioni sugli identificatori delle fatture
Nel caso delle fatture, ci sono diverse opzioni per gli identificatori. Il "numero di prenotazione" della visita può essere usato anche come identificatore esterno, ma possiamo anche utilizzare un identificatore interno composto da attributi specifici della fattura. 
## Identificatori dei pazienti
Per quanto rigurda l'identificatore dei pazienti, il "codice fiscale" è un attributo chiave oltre che un identificatore esterno
## Sottolineatura della chiarezza
E' importante notare che gli identificatori siano chiari e univoci per evitare ambiguità nei dati. Ad esempio, al breve descrizione della rpestazione può essere attribuita alla visita o alla fattura, ma va scelta con attenzione per mantenere la chiarezza. 
## Fattura come legame fra paziente, visita e medico
La fattura funge da elemento chiave per collegare paziente, visita e medico. Anche se alcuni dettagli, come medico e paziente, potrebbero sembrare sottintesi, è fondamentale considerare la possibilità di avere diversi intestatari per le fatture. 
### Identificatore della fattura basato sulla visita
Infine, dobbiamo anche considerare l'identificatore della fattura. 
Qeusto, oltre a utilizzare il "numero di prenotazione" della visita come identificatore esterno, possiamo anche correlare direttamente la fattura alla visita per identificarla in modo univoco. 
### Cardinalità uno a molti
Le relazioni possono essere di diversi tipi, ma una delle più comuni è la cardinalità "uno a molti". Questo significa che da un lato della relazione, ad esempio un medico, può corrispondere un numero massimo di "N" elementi dall'altro lato, come i pazienti. Questo tipo di relazione è utile quando un medico può avere diversi pazienti, ma ogni paziente è associato a un solo medico.
### Cardinalità uno a uno
Le relazioni del tipo "uno a uno" sono meno comuni ma hanno le loro applicazioni. Ad esempio, possiamo avere una relazione "uno a uno" tra una visita medica e la sua fatturazione. Ogni visita ha una sola fattura associata, e viceversa.
#### Uso delle relazioni uno a uno
Se vogliamo separare concetti correlati ma distinti, come la visita e la sua fatturazione, possiamo utilizzare relazioni "uno a uno". Questo ci consente di gestire in modo indipendente ciascun aspetto senza creare confusione nei dati.
### Sequenza di eventi: prenotazione e visita
Si inizia quindi analizzando la sequenza di eventi che coinvolge prenotazioni e visite. E' allora importanet notare che una prenotazione precede sempre una visita. Per una prenotazione dobbiamo quindi memorizzare:
- Codice alfanumerico
- Data
- Orario dell'appuntamento
- Medico coinvolto
Possiamo quindi identificare una prenotazione utilizzando il suo codice alfanumerico
#### Visite e relazione con le prenotazioni
Le visite sono strettamente legate alle prenotazioni, poichè ogni visita è risultato di una prenotazione. Ogni visita è associata anche a una sola prenotazione, il che rende la prenotazione l'identificatore principale per la visita. Tuttavia, è anche importante notare che una prenotazione può anche risultare in molte visite, ad esempio, se un paziente deve effettuare più visite mediche durante la stessa prenotazione
#### Attributi essenziali per le visite
Nel contesto delle visite, è fondamentale registrare la data e l'orario effettivo della visita, poichè possono variare rispetto alla data e all'orario inizialmente preniotati. Inoltre, dovremmo anche considerare informazioni relative al medico che ha condotto la visita, e dettagli sull'osservazione del paziente durante l'incontro medico
#### Gestione delle cardinalità delle relazioni
Un aspetto importante nella progettazione di un modello di dati è la gestione delle cardinalità delle relazioni. Ad esempio, nel caso delle prenotazioni, un paziente può anche effettuare più prenotazioni, quindi la cardinalità da paziente a prenotazione è "zero a molti". D'altra parte, un medico può anche condurre diverse visite, quindi la cardinalità da medico a visita è "uno a molti".
# Modello di artisti
Si è in questo esempio asaminata una situazione in cui gli artisti possono esssere sostituiti da altri artisti durante le esibizioni
## Relazione di sostituzione fra gli artisti
Durante la sostituzione di un artista, è importante definire una relazione di sostituzione che collega un artista a un altro artista, che poi lo sostituirà. 
La cardinalità è, in questo caso, "uno a molti", poichè ogni artista deve avere almeno un sostituto, ma potrebbe essere sostituito da più artisti. 
### Importanza degli identificatori
Gli identificatori sono cruciali nella progettazione del modello di dati, in quanto consentono anche di identificare univocamente le entità all'interno del sistema. Ad esempio, una visita è anche identificata dalla prenotazione associata, mentre un'artista può anche essere identificato dal suo sostituto. La scleta degli identificaotri dipende dalel specifiche esigenze del sistema, oltre che dalle relazioni fra le entità coinvolte. 
## Correlazione fra luogo e data
Altra questione da affrontare è la correlazione fra luoghi e date. 
Inizialmente, potrebbe sembrare che la data sia direttamente correlata al luogo, ma questa si riferisce all'evento e non al luogo stesso. 
Per questo è essenziale distinguere i luogih e le date degli eventi
### Identificazione del luogo
Per identificare un luogo, è ragionevole utilizzare semplicemente un nome o un indirizzo singificativo. Questo permette anche un modo chiaro così da distinguere fra diversi luoghi all'interno del modello. 
### Disponibilità come relazione fra luogo e data
Per gestire la disponibilità dei luoghi per gli eventi, è possibile creare anche una relazione "disponibilità, che colelga fra loro il luogo e la data dell'evento. 
Ogni singola disponibilità è anche caratterizzata dalla specifica data in cui essa risulta valida. Questa relazione può rappresentar eanche l'idea che un luogo è disponibile in deterimnata data. 
#### Cardinalità delle disponibilità
Si noti che in un data speicfica, un luogo può ospitare al massimo tre spettacoli. La cardinalità da considerare in uqesto contesto è "Zero a tre" per ogni data e luogo. 
Questo significa che in una data data, il luogo può ospitare da zero a tre eventi. 
Tuttiva, l'indtificatore univoco per la disponibilità dovrebbe garantire l'integrità dei dati, quindi è importante che la cardinalità sia gestite correttamente. 
##### Risoluzione dei problemi di cardinalità autonoma
Si veda anche un prolbema di cardinalità errata, dove si era erroneamente utilizzato un "uno a tre". Questo però è stato identificato come errore, perchè la disponibilità dovrebbe invece essere rappresentata come "zero a tre". 
### Ottimizzazione dello schema per le prenotazioni mediche
#### Identificazione dello schema
Si ha uno schema che collega medici e prenotazioni, ma non gestisce la limitazione di 5 pazienti al giorno per ciascun medico
##### Introduzione massimale di 5 pazienti al giorno
L'obiettivo è garantire che ogni medico possa ricevere al massimo 5 pazienti in un giorno specifico
##### Ottimizzazione dello schema
Per ottimizzare lo schema, si può anche introdurre una nuova entità chiamata come "Giornata lavorativa" o "turno", che collega:
- Medico
- Data
- Prenotazioni effettuate
###### Nuova entità nella "giornata di lavoro"
La nuova entità "giornata di lavoro" può contenere diverse informazioni chaive come:
- Medico: identificativo del medico durante la giornata di lavoro
- Data: data specifica della giornata di lavoro
- Numero di pazienti: numero di pazienti prenotati per la giornata di lavoro
##### Modifiche alle prenotazioni
Le prenotazioni dovrebbero quindi essere collegate non solo al medico, ma anche a una data specifica. Inoltre, il numero di prenotazioni per giornata di lavoro deve essere limitato anche a 5 per ciascun medico. Ciò significa che, in una giornata di lavoro, il medico può al massimo ricevere 5 pazienti. 
##### Esempio di utilizzo dello schema ottimizzato
Supponiamo che un dottore abbia una giornata di lavoro il 10 ottobre 2023. In questa giornata, possono essere effettuate al massimo 5 prenotazioni. Ogni prenotazione è collegata sia al medico (Dottor Smith) che alal data (10 ottobre 2023). 
In questo modo, garantiamo anche che il dottor Smith non riceva più di 5 pazienti il 10 ottobre 2023. 
##### Vantaggi dell'ottimizzazione
Questo approccio ottimizzato fornisce una gestione più precisa delle prenotazioni mediche, garantendo che il limite di 5 pazienti al giorno per medico sia rispettato. Inoltre semplifica il controllo e la registrazione delle prenotazioni in base alle date e ai medici coinvolti. 
L'ottimizzazione di questo schema, con itroduzione delle nuove entità dette "giornate di lavoro" consente una gestione efficiente delle prenotazioni, garantendo al contempo il rispetto del limite di pazienti per medico. 
