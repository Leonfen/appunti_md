# Comunicazione
Per far funzionare il nostro sistema informativo, è essenziale comunicare con figure d'autorità, adulti e responsabili di modo da ottenere una visione generale del progetto. Tuttavia, è comunque fondamentale capire che questa visione generale non corrisponde necessariamente alla realizzazione pratica delle operazioni. 
## Analisi del contesto operativo
E' importante non limitarsi alla comunicazione con le figure di autorità, ma anche osservare direttamente il campo operativo per comprendere il funzionamento effettivo del sistema e identificare possibili miglioramenti. L'analisi dei documenti cartacei e delle leggi può essere utile per capire come sono fatte le cose e quali siano le regole da seguire. 
## Raccolta delle informazioni
Prima di entrare nelle fase di progettazione, è cruciale raccogliere tutte le informazioni disponibili sul sistema da realizzare. 
Questo processo deve essere completo e dettagliato per garantire una progettazione accurata
## Fase di progettazione: dati e applicazioni
La progettazione di un sistema informativo comprende due aspetti fondamentali:
- Progettazione dei dati
- Progettazione delle applicazioni
Entrambi sono cruciali e possono essere sviluppati in parallelo o successivamente. 
## Realizzazione e prototipazione
Nella fase di realizzazione, talvolta è utile craere un prototipo per testare rapidamente le idee. Se il prototipo ha successo, si procede con lo sviluppo del sistema completo. 
Questa fase può richiedere anche la modifica del design originale in base ai feedback e ai requisiti in evoluzione. 
## Sperimentazione e implementazione
Dopo la realizzazione, il sistema viene sperimentato per garantire che funzioni correttamente. Anche se la sperimentazione va bene, potrebbero emergere esigenze o richieste di cambiamenti da parte degli utenti o dei committenti, il che potrebbe richiedere ulteriori fasi di progettazione e sviluppo. 
## Concentrazione dei dati
Nei sistemi informativi, i dati svolgono un ruolo centrale. E' quindi essenziale concentrarsi anche sulla progettazione dei dati di modo che questi siano stabili nel tempo, per poi adattarsi alle esigenze future. 
## Fase di raccolta e analisi dei requisiti
Nella progettazione dei dati, la fase di raccolta e analisi dei requisiti è cruciale. E' necessario ottenere anche una chiara comprensione delle esigenze per procedere con la progettazione dei dati. 
## Metodologie di progettazione
Le metodologie di progettazione forniscono anche un quadro strutturato per affrontare le diverse fasi del processo. Consentono quindi la scelta fra alternative e offrono anche criteri per prendere decisioni informate. 
### Modelli di riferimento
Nell'ambito della comunicazione e della progettazione dei dati, si utilizzano modelli di riferimento, come il modello concettuale di iniziativa relazione e il modello logico di relazione, per facilitare la comunicazione e progettazione.
### Scelta della metodologia di progetto
La scelta di una metodologia di progetto deve tener conto della sua semplicità e agilità per adattarsi a diverse situazioni. 
Le metodologie dovrebbero essere semplici ed efficaci, e i modelli utilizzati dovrebbero soddisfare questi criteri. 
#### Fase di progettazione dei dati
La progettazione dei dati inizia con la fase concettuale. Durante questa fase, viene creato uno schema grafico che rappresenta in mood astratto le ralazioni fra i concetti chiave del progetto. Si concentra sulla definizione di ciò che è importante e sulle relazioni fra i concetti, senza preoccuparsi ancora della struttura fisica o dell'implementazione del software. 
##### Progettazione logica
La fase successiva è la progettazione logica, in cui si traducono i concetti astratti in una struttura dati concreta. Durante questa fase, si scelgono gli strumenti e i modelli necessari per rappresentare i dati in modo efficace. Questo passo è inoltre cruciale per definire la struttura dati che sarà utilizzata nell'applicazione
##### Progettazione fisica
Nella fase di progettazione fisica, si ottimizza l'organizzazione dei dati all'interno del database. In questa fase, si possono considerare aspetti come l'ottimizzazione delle query e l'uso degli indici per migliorare le prestazioni del sistema. 
##### Fasi del processo di progettazione
Le diverse fasi del processo di progettazione possono essere svolte da squadre con competenze diverse. Ad esempio, una squadra può anche occuparsi della progettazione concettuale, mentre un'altra può prendere il risultato di questa fase e procedere con la progettazione logica. Questo approccio consente una maggiore efficienza e specializzazione nelle diverse fasi del processo.
###### Modelli di progetto
I modelli di progetto svolgono un ruolo essenziale nel processo di progettazione dei dati. I modelli concettuali sono ad alto livello e indipendenti dalla struttura fisica. Ad esempio, il modello "digitale-versione" è utilizzato per rappresentare concetti in modo generico. I modelli logici, come quello relazionale, sono invece più specifici e definiscono la struttura dei dati che sarà utilizzata nell'applicazione. 
#### Entità e occorrenza
Nel contesto del modello di progettazione dei dati, una "entità" rappresenta una classe di oggetti con proprietà comuni e una presenza autonoma. Ad esempio, gli studenti, i corsi, gli attrezzamenti e le città sono tutti esempi di classi di oggetti che possono essere considerate "entità".
Ogni studente in una classe rappresenta una "occorrenza" dell'entità "studente", cioè un individuo specifico all'interno di quella specifica classe. 
Questo concetto è quindi molto importante per definire le relazioni fra gli oggetti. 
##### Relazioni
Le "relazioni" sono connessioni o legami fra le entità che forniscono significato all'interazione fra di esse. Ad esempio, la relazione "esame" esprime il fatto che uno studente, dopo aver frequentato un corso, svolge un esame. 
Altra relazione è dato dalla "frequenza", che indica quale studente frequenta quale corso. Le relazioni sono importanti proprio per descrivere come le entità interagiscano fra loro. 
##### Orientazione delle relazioni
La "orintazione" delle relazioni indica l'ordine in cui le entità partecipano a una relazione. Ad esempio, la relazione "esame" ha uno studente che svolge un esame per un corso. La relazione "preferenza" può essere orientata in modo che uno studente preferisca un corso specifico. L'orientazione delle relazioni è cruciale per comprendere come le informazioni sono memorizzate e recuperate nel sistema. 
##### Insiemi
Nel contesto matematico, un "insieme" è un gruppo di elementi che condividono una caratteristica comune. Nel modello di progettazione dei dati, gli insiemi rappresentano le classi di oggetti, ad esempio, un insieme di studenti o un insieme di corsi. Gli elementi all'interno di un insieme sono distinti l'uno dall'altro e condividono le stesse proprietà. Gli isniemi consentono di raggruppare oggetti simili e definire le loro relazioni. 
##### Modello E-R (Entità-Relazione)
Il modello entità-relazione (E-R) è una metodologia di progettazione dei dati che utilizza gli elementi sopra menzionati, come:
- Entità
- Occorrenze
- Relazioni
Il modello E-R è ampiamente utilizzato anche nella progettazione di basi di dati e consente di visualizzare in modo chiaro le entità coinvolte e le loro interazioni. 
###### Attributi
Gli "attributi" sono le caratteristiche delle entità e delle relazioni all'interno di un sistema. Ad esempio, per uno studente, gli attributi potrebbero includere:
- Matricola
- Cognome
- Nome
Gli attributi descrivono i dettagli specifici e le informazioni associate a un'entità o a una relazione. Gli attributi vengono anche rappresentati graficamente con un cerchietto e il nome dell'attributo. 
###### Attributi composti
Gli "attributi composti" sono attribuiti che possono essere suddivisi in sottoattributi con significati individuali. Ad esempio, un indirizzo può essere un attributo composto che include sottoattributi come:
- Numero civico
- Nome della via
- Città
- Altro
Questo consente quindi di organizzare le informazioni in modo strutturato e dettagliato. 
###### Cardinalità
La "cardinalità" rappresenta il numero di occorrenze o relazioni tra entità o tra entità e una relazione. Le cardinalità sono spesso rappresentate sopra le linee che collegano le entità alle relazioni. Le cardinalità indicano anche quante volte una determinata relazione può verificarsi tra le entità coinvolte. Comuni cardinalità includono:
- Zero o uno (0...1)
- Zero o molti (0...N)
- Uno e solo uno (1...1)
- 1 o molti (1..N)
Le cardinalità sono importanti per definire le regole di partecipazione nelle relazioni. 
###### Minimo e massimo
Spesso, le cardinalità vengono specificate con un "minimo" e un "massimo" per indicare i limiti superiori e infeirori del numero di occorrenze. Ad esempio "zero o uno" indica che possono essere presenti zero o una occorrenza, mentre "uno o molti" indica che deve essere presente almeno una occorrenza ma possono esservene molte. Questi aiutano a stabilire i requisiti di partecipazione e le restrizioni nelle relazioni. 
#### Cardinalità e opzionalità nella progettazione dei dati
##### Cardinalità
La **cardinalità** indica quanti oggetti o elementi possono essere associati a un altro oggetto o elemento in una relazione. Di solito, si esprime come una coppia di numeri (minimo-massimo), dove il **minimo** rappresenta il numero minimo di associazioni consentite, mentre il **massimo** rappresenta appunto il numero massimo
- **Uno a uno (1:1)**: significa che ogni elemento in una relazione è associato esattamente a uno e un solo elemento nell'altra entità. Ad esempio, un insegnante è associato a una sola classe e viceversa. 
- **Uno a molti (1:N)**: qui un elemento nell'entità A può essere associato a molti elementi nell'entità B, ma ogni elemento in B è associato solo a uno nell'entità A. Un esempio è un insegnante che insegna a diversi studenti. 
- **Molti a Molti (N:N)**: in questo caso, molti elementi in un'entità possono essere associati a molti elementi nell'altra. Ad esempio, uno studente può essere iscritto anche a molti corsi, e un corso può avere molti studenti.
##### Opzionalità 
L'**opzionalità** indica se una relazione o un attributo è facoltativo o obbligatorio. Spesso, vengono utilizzati "0" e "1" per rappresentare questa opzione. 
- **0**: indica che l'elemento o l'attributo è facoltativo, il che significa che non è richiesto. Ad esempio, un numero di telefono di un docente potrebbe essere opzionale. 
- **1**: indica che l'elemento o l'attributo è obbligatorio, il che significa che deve essere presente. Ad esempio, il nome di uno studente potrebbe essere obbligatorio. 
#### Esempi di cardinalità e opzionalità
Nell'ambito della progettazione dei dati, la combinazione di questi concetti può esssere applicata in vari modi. Vediamo alcuni esempi concreti:
1. **Studente e città di residenza**: la cardinalità è "uno a uno", perchè ogni studente risiede in una sola città
2. **Studente e città di nascita**: la cardinalità è "uno a uno" poichè ogni studente è nato in una sola città.
3. **Corso e docente**: in questo caso, la cardinalità potrebbe variare a seconda della situazione. Se c'è solo un docente per ogni corso, la cardinalità è "uno a uno". tuttavia, se un corso può essere insegnato da più docenti, la cardinalità diventa "uno a molti" (opzionalità 0 o 1). 
4. **Studente e preferenze di corso**: la cardinalità è qui "uno a molti", perchè uno studente può avere più preferenze di corso (opzionalità 0 o 1)
5. **Corso e scelta degli studenti**: si ha qui un esempio di cardinalità "molti a molti" poichè più studenti possono scegliere lo stesso corso e uno studente può anche scegliere più corsi (opzionalità 0 o 1)
### Notazione grafica
Nella progettazione dei dati, esistono diverse notazioni grafiche per rappresentare i diversi concetti. Una notazione comune, utilizza linee, cerchiette e etichette di modo da identificare le entità, relazioni e attributi. 
Altre notazioni possono utilizzare anche simboli diversi, come cerchi e frecce
### Altri esempi con studenti
**Identificatori per gli Studenti**
- **Matricola**: La matricola è un esempio di identificatore per gli studenti. Ogni studente ha una matricola unica che lo distingue dagli altri. Tuttavia, la matricola da sola potrebbe non essere sufficiente se si considerano diverse università.
**Identificatori per i Corsi**
- **Codice del Corso**: Per identificare i corsi, viene utilizzato un codice specifico. Questo codice consente di distinguere i corsi anche se hanno nomi simili.
**Identificatori Compositi**
- **Combinazione di Attributi**: In alcuni casi, può essere necessario utilizzare una combinazione di attributi per creare un identificatore. Ad esempio, si potrebbe usare la matricola dello studente in combinazione con il codice del corso per identificare in modo univoco la partecipazione di uno studente a un corso specifico.
**Identificatori per Università**
- **Identificatori Esterni**: In alcune situazioni, potrebbe essere necessario utilizzare identificatori esterni, come il codice fiscale in Italia, per identificare gli studenti. Questi identificatori sono noti a entità esterne, come il governo.
**Minimizzazione dell'Identificatore**
- **Minimizzazione di Raffiaume**: L'identificatore dovrebbe essere minimale, il che significa che dovrebbe essere composto dal minimo numero possibile di attributi. Questo garantisce che non vi siano ambiguità o sovrapposizioni nell'identificazione delle entità.
**Identificatori Interni ed Esterni**
- **Identificatori Interni**: Gli identificatori interni sono quelli utilizzati all'interno del database e non sono noti all'esterno.
- **Identificatori Esterni**: Gli identificatori esterni, come il codice fiscale, sono noti anche a entità al di fuori del database.