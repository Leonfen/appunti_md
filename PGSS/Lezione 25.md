# Dettaglio della formulazione nazionale
## Gestione dell'ammissione e delle risorse
La gestione dell'ammissione dei pazienti al regime di ricovero ospedaliero deve tenere conto della disponibilità dei servizi clinici. Questa disponibilità è tipicamente definita a livello tattico dalla direzione sanitaria, che stabilisce la capacità dei servizi. Analogamente a quanto fatto per altri problemi decisionali, anche nel caso del "week hospital" l'attenzione si concentra sulla gestione e allocazione delle risorse, con particolare riferimento ai posti letto.
L'ammissione e la dimissione dei pazienti sono regolate dalla durata del ricovero, che viene misurata in blocchi temporali. Questi blocchi rappresentano l'unità di misura con cui si pianifica l'occupazione del posto letto. Convenzionalmente, una giornata è suddivisa in due blocchi temporali: mattina e pomeriggio. Tale struttura schematica del problema richiede una serie di decisioni interconnesse.
## Decisioni sull'ammissione
La prima decisione riguarda quale paziente estrarre dalla lista d’attesa e in quale blocco temporale ammetterlo. Questa scelta dipende dalla composizione della lista d’attesa e dalla disponibilità dei blocchi temporali. Una volta stabilita l’ammissione, è necessario definire quando il paziente utilizzerà i servizi clinici, specificando il tipo di servizio, lo slot temporale e il blocco temporale associato.
La prescrizione dei servizi clinici viene determinata durante la visita di base (baseline), momento in cui il paziente viene considerato idoneo al ricovero e inserito nella lista d’attesa. Infine, si stabilisce la durata del ricovero, che definisce l’occupazione continuativa del posto letto. È essenziale che i blocchi temporali occupati siano consecutivi, evitando interruzioni.
## Obiettivi di efficacia ed efficienza
L'obiettivo complessivo è ottimizzare l’efficacia e l’efficienza del sistema sanitario. L’efficacia si misura nel garantire tempi di attesa ridotti e una qualità adeguata del servizio, ad esempio gestendo opportunamente la lista d’attesa per evitare permanenze prolungate. L’efficienza, invece, consiste nell’utilizzo ottimale delle risorse, massimizzando l’occupazione dei posti letto disponibili.
La funzione obiettivo può essere formalizzata come la massimizzazione del numero di pazienti ammessi, pesati con uno score che integra diversi fattori:
- Priorità clinica.
- Permanenza nella lista d’attesa.
- Durata massima di permanenza, che varia in base alla specialità clinica.
## Struttura e articolazioni del problema
![[Pasted image 20250130122001.png]]
La struttura decisionale è articolata in **10 blocchi principali**, raggruppati in 4 macro-gruppi:
1. **Modalità di ammissione**: Decisioni relative alla scelta e al momento dell’ammissione.
2. **Modalità di erogazione dei servizi clinici**: Determinazione dei servizi e dei tempi di fruizione.
3. **Occupazione del posto letto**: Pianificazione relativa alla disponibilità, ammissione, fruizione dei servizi clinici e durata del ricovero.
4. **Vincoli specifici**: Inclusi i tempi minimi di ricovero stabiliti dal medico specialista.
Nel caso dell'occupazione del posto letto, si identificano sottogruppi che tengono conto:
- Della disponibilità effettiva dei posti letto.
- Della fruizione dei servizi clinici durante il ricovero.
- Del rispetto della durata minima richiesta per il ricovero.
Questi vincoli garantiscono un uso coerente ed efficace delle risorse ospedaliere, migliorando al contempo la qualità del servizio offerto ai pazienti.
![[Pasted image 20250130122553.png]]
### Regole di ammissione dei pazienti
Ogni paziente può essere ammesso una sola volta all'interno della settimana corrente, definita come l'orizzonte temporale di pianificazione. Questa regola impedisce che un paziente venga ammesso, dimesso e poi nuovamente ammesso nella stessa settimana, garantendo coerenza e continuità nella pianificazione.
Per ogni paziente, ciascun servizio clinico prescritto può essere erogato al massimo una volta durante l’orizzonte temporale. Si presuppone che la prescrizione sia appropriata e che il servizio clinico venga fruito in modo adeguato, evitando la necessità di ripetizioni. Ciò è coerente con un criterio di efficienza volto a ottimizzare l’utilizzo delle risorse.
### Limitazioni nell'accesso ai servizi clinici
Un paziente può essere sottoposto al massimo a un solo servizio clinico nello slot $K$ del blocco $B$. Questa condizione, analoga a quella osservata nel problema della radioterapia, implica che il paziente non possa fruire contemporaneamente di più servizi clinici nello stesso momento. Tuttavia, la capacità del servizio clinico $I$ disponibile nello slot $K$ del blocco $B$ può consentire di trattare anche più pazienti contemporaneamente, a seconda del limite massimo fissato. 
### Efficienza nell'utilizzo dei servizi
Garantire l’ammissione di un paziente in un determinato blocco temporale implica che durante tale periodo il paziente debba fruire di almeno un servizio clinico. Questa regola mira a evitare tempi morti, ad esempio evitando ricoveri in blocchi temporali inutili, come ammettere un paziente il lunedì mattina quando il primo servizio clinico prescritto sarà disponibile solo il martedì pomeriggio. Il paziente sarà quindi ammesso direttamente nel blocco temporale in cui può iniziare a beneficiare del servizio clinico, riducendo inefficienze.
### Fruizione completa dei servizi prescritti
I pazienti possono essere ammessi solo se è possibile garantire la fruizione di tutti i servizi clinici prescritti nell’orizzonte temporale corrente. Non è consentito suddividere la fruizione dei servizi tra settimane diverse, trattando solo una parte dei servizi prescritti e rimandando i rimanenti.
### Occupazione del posto letto
L'occupazione del posto letto deve essere continua e non può iniziare prima del blocco di ammissione del paziente. Questa regola garantisce coerenza tra la decisione di ammissione e quella relativa all’occupazione del posto letto. Inoltre, il numero massimo di pazienti che possono essere ammessi in un reparto è limitato dal numero di posti letto disponibili.
#### Limitazioni sull'occupazione die posti letto
In ogni blocco temporale, il numero massimo di pazienti ricoverati corrisponde al numero di posti letto effettivamente disponibili. È frequente che un paziente occupi un posto letto anche senza fruire di servizi medici in determinati blocchi temporali, garantendo comunque la continuità del ricovero. Questo significa che il posto letto resta occupato anche nei periodi in cui non vengono erogati servizi clinici.
### Durata minima del ricovero
La durata del ricovero è stabilita dalla prescrizione effettuata durante la visita di base, che definisce un periodo minimo richiesto dal medico specialista. Tale requisito deve essere rispettato: la lunghezza del ricovero ($LOS$, lenght of stay) non può essere inferiore a quanto prescritto, e il posto letto viene occupato in modo continuo per tutta la durata del ricovero. 
### Struttura dei vincoli e complessità del modello
I vincoli del modello sono articolati, ma la loro implementazione non richiede necessariamente metodi di soluzione particolarmente sofisticati. Nonostante il modello sia complesso, rappresenta un benchmark efficace nell’organizzazione combinatoria. È stato dimostrato che soluzioni sufficientemente accurate possono essere ottenute con strumenti di ottimizzazione standard.
### Studio Pilota presso la reumatologia dei Careggi
![[Pasted image 20250130125705.png]]
Un esempio concreto di applicazione del modello è stato realizzato presso la divisione di reumatologia del Careggi a Firenze, tra il 2009 e il 2010. Durante questo periodo, il modello è stato utilizzato sperimentalmente per gestire le attività della divisione, focalizzata in particolare sulle malattie autoimmuni, come:
- **Sclerosi sistemica**.
- **Artrite reumatoide**.
- **Artrite psoriasica**.
- **Spondilite anchilosante**.
La reumatologia del Careggi, uno dei principali centri clinici a livello nazionale, si distingue per la gestione diagnostica e terapeutica di pazienti affetti da patologie complesse. Nel 2009, ad esempio, sono state effettuate circa 5.400 visite specialistiche ambulatoriali, prevalentemente in regime outpatient.
## Applicazione del modello Week Hospital
Il regime di **Quick Hospital** è stato implementato per gestire pazienti affetti da malattie croniche complesse, come la sclerosi sistemica, che coinvolgono molteplici organi e apparati. Questa patologia richiede una gestione clinica strutturata, con indagini diagnostiche e monitoraggi periodici. Il Quick Hospital ha permesso di pianificare il ricovero periodico dei pazienti in base a un orizzonte temporale definito, ottimizzando l’utilizzo delle risorse ospedaliere.
### Mancanza di linee guida consolidate
A differenza di altri ambiti come la cardiologia o l'oncologia, la reumatologia non dispone di linee guida internazionali consolidate e validate. Questo rappresenta una sfida per la standardizzazione delle pratiche cliniche e richiede approcci flessibili e personalizzati per la gestione dei pazienti.
### Migliori pratiche cliniche e casistiche
![[Pasted image 20250130125941.png]]
La gestione dei pazienti si basa sulle migliori pratiche cliniche, consolidate attraverso l'esperienza e le casistiche trattate nei principali centri sanitari. Per il setting sperimentale, il medico specialista prescrive un insieme di servizi clinici personalizzati per ciascun paziente, selezionandoli da un set complessivo definito come il **“pacchetto di servizi”**. Questo pacchetto comprende prestazioni cliniche e sanitarie, quali:
- Raggi X.
- Risonanza magnetica.
- Biopsia.
- Ecografia.
- Ecocolordoppler.
- Analisi ematochimiche.
- Test genetici.
- Test di diffusione polmonare.
- Scintigrafia ossea.
- Ecocardiogramma.
- Manometria esofagea.
Nel caso specifico della reumatologia, l'enfasi era rivolta principalmente a un **Quick Hospital di natura diagnostica**, utilizzato per un assessment complessivo delle condizioni cliniche dei pazienti.
### Risorse disponibili per il quick hospital
La direzione sanitaria aveva dedicato quattro posti letto esclusivamente al Quick Hospital del reparto di reumatologia. Per quanto riguarda la capacità dei servizi clinici, ogni servizio disponibile poteva trattare fino a due pazienti in parallelo nello stesso slot temporale. Inoltre, il ricovero minimo previsto per i pazienti era di due blocchi temporali (mattina e pomeriggio), corrispondenti a una giornata completa.
La disponibilità di sette servizi clinici era stata definita a livello tattico dalla direzione sanitaria, con pianificazioni temporali su base settimanale, mensile o annuale. Questo approccio, simile a un **master surgical schedule**, stabiliva i blocchi e gli slot temporali disponibili per i servizi clinici, condivisi tra tutte le unità operative dell'ospedale.
#### Condivisione delle risorse cliniche
I servizi clinici e le apparecchiature diagnostiche, come TAC, raggi X e risonanza magnetica, non erano riservati esclusivamente al Quick Hospital. Questi dispositivi erano gestiti come risorse condivise tra tutti i reparti dell'ospedale, seguendo la pianificazione definita dalla direzione sanitaria.
#### Timetable della disponibilità dei servizi
![[Pasted image 20250130130811.png]]
La disponibilità dei servizi clinici era strutturata in uno specifico **timetable** settimanale. Ad esempio, durante lo slot 5 del lunedì mattina erano disponibili fino a sei servizi clinici contemporaneamente. Tuttavia, andando avanti nella settimana, il numero di servizi disponibili diminuiva progressivamente. Questa struttura influenzava significativamente le possibilità di ammissione dei pazienti al Quick Hospital, poiché la disponibilità prefissata dei servizi doveva essere compatibile con le prescrizioni effettuate per ciascun paziente.
#### Ottimizzazione dell'ammissione dei pazienti
Per massimizzare il numero di pazienti ammessi, era necessario creare un **matching ottimale** tra le prescrizioni dei servizi clinici richiesti dai pazienti e la disponibilità definita dalla direzione sanitaria. Questo accoppiamento mirava a garantire l’utilizzo efficiente delle risorse, rispettando le esigenze cliniche di ogni paziente e il piano operativo dell’ospedale.
#### Impatto della modifica del calendario
![[Pasted image 20250130131150.png]]
Anche lievi modifiche al calendario dei servizi clinici possono generare differenze significative nell’occupazione dei posti letto e nella schedulazione dei pazienti. Il processo decisionale, infatti, è dinamico e si evolve nel tempo. L'orizzonte temporale di pianificazione è settimanale e, considerando settimane consecutive, si osserva un sistema in continua evoluzione.
All'inizio della settimana 1, il responsabile del sistema (ad esempio il caposala) dispone di una lista d’attesa composta da pazienti non ancora ammessi. Data la disponibilità di quattro posti letto, è possibile ricoverare un certo numero di pazienti. In passato, un approccio non coordinato portava a ricoverare i pazienti il lunedì mattina e dimetterli il venerdì, mantenendo i letti occupati per l’intera settimana. Durante questa prima settimana, però, nuovi pazienti potrebbero essere inseriti nella lista d’attesa, creando una nuova situazione per la settimana successiva.
Così, all'inizio della seconda settimana, la lista d’attesa sarà costituita sia da pazienti non schedulati nella settimana precedente, sia da nuovi ingressi. Questo processo si ripete ciclicamente, generando una lista in costante aggiornamento.
### Scenari applicativi e articolazione della lista d'attesa
![[Pasted image 20250130131201.png]]
Sono stati analizzati tre casi studio per valutare diverse strutture della lista d’attesa. Nel primo scenario, ad esempio, la lista d’attesa iniziale comprende 20 pazienti, ciascuno associato a una priorità clinica definita da uno score. Lo score, rappresentato da $\omega_\pi$, integra:
- **Priorità clinica** (più alto è il valore, maggiore è la priorità).
- **Durata della permanenza in lista d’attesa** (dal momento della visita di base alla data corrente).
- **Massima durata della permanenza consentita** (relativa alla specifica specialità).
Questa formula empirica consente di classificare i pazienti in base alle loro esigenze e alla criticità.
#### Variabilità dei servizi prescritti 
La lista d’attesa mostra una notevole variabilità nei servizi clinici prescritti. Ad esempio:
- I pazienti 7, 8 e 9 necessitano di soli **2 servizi clinici**.
- I pazienti 14 e 15 hanno un numero elevato di prescrizioni, fino a **9 servizi clinici**.
Questa variabilità influisce sulla complessità della pianificazione e richiede un’attenta gestione per garantire il miglior utilizzo delle risorse disponibili.
#### Schedulazione dei pazienti e matching dei servizi
![[Pasted image 20250130131435.png]]
L'obiettivo della pianificazione è trovare un incastro ottimale tra la disponibilità dei servizi clinici e i servizi prescritti ai pazienti. Per esempio:
- Il paziente 6 viene ricoverato il martedì mattina e rimane fino al mercoledì mattina, utilizzando i servizi necessari.
- I pazienti 4 e 5, nonostante un numero elevato di prescrizioni, beneficiano di una schedulazione favorevole, che consente di completare tutti i servizi clinici nella stessa giornata.
- Anche il paziente 7 riesce a svolgere tutte le prestazioni previste all’interno di un’unica giornata.
Queste situazioni sono particolarmente gradite dai pazienti, soprattutto quando si tratta di pacchetti diagnostici ambulatoriali, poiché riducono la necessità di visite ripetute in ospedale.
#### Vantaggi dell'ottimizzazione
La capacità di completare i servizi prescritti in un unico giorno rappresenta un importante vantaggio operativo e clinico. Questo approccio migliora l’efficienza del sistema, riduce i disagi per i pazienti e facilita la gestione delle risorse ospedaliere. Inoltre, consente di massimizzare il numero di pazienti ammessi e trattati in base alla disponibilità dei servizi.
#### Ottimizzazione dei ricoveri per ridurre accessi multipli
L’obiettivo primario del modello è ridurre gli accessi ripetuti e frequenti dei pazienti alla struttura, che sia ospedale o poliambulatorio specialistico. Ciò consente di gestire i pazienti in modo efficiente, ottimizzando la fruizione dei servizi clinici prescritti. Per dimostrare l’efficacia del modello, viene analizzata la dinamica del ricovero e della lista d’attesa su due settimane consecutive.
##### Prima e seconda settimana: evoluzione della lista d'attesa
![[Pasted image 20250130131523.png]]
All'inizio della prima settimana, la lista d’attesa è composta da 20 pazienti. Di questi, 8 vengono ricoverati durante la settimana, mentre gli altri 12 restano in lista. Contemporaneamente, 11 nuovi pazienti vengono aggiunti, portando a una lista iniziale di **23 pazienti** nella seconda settimana.
- **Paziente 1**: in lista da 46 giorni (massima permanenza).
- Variabilità nei servizi prescritti: ad esempio, alcuni pazienti necessitano di 2 servizi clinici, altri fino a 9.
Il modello seleziona nuovamente 8 pazienti per il ricovero nella seconda settimana, garantendo una piena occupazione dei posti letto per la maggior parte del periodo, con poche eccezioni. Ad esempio:
- **Martedì pomeriggio** e **venerdì mattina**: due posti letto rimangono liberi.
- In tutti gli altri blocchi temporali, i quattro posti letto sono completamente occupati.
  ![[Pasted image 20250130131607.png]]
##### Variazione della durata minima del ricovero
![[Pasted image 20250130131619.png]]
Nel secondo caso di studio, si introduce una nuova variabile: la **durata minima di ricovero** non è più fissa (due blocchi), ma varia a seconda delle esigenze cliniche.
- Alcuni pazienti richiedono solo un blocco temporale di ricovero (ad esempio, una mattinata).
- Questo approccio dimostra la flessibilità del modello, adattabile anche a contesti di **day hospital**, come applicato in strutture regionali come Catanzaro o altri presidi.
Con questa configurazione, vengono ricoverati **10 pazienti** sui 20 della lista d’attesa, utilizzando i quattro posti letto disponibili. La piena occupazione si verifica quasi costantemente, ad eccezione di:
- **Giovedì mattina**: un posto letto rimane libero.
- **Giovedì pomeriggio e venerdì mattina**: tre posti letto occupati.
  ![[Pasted image 20250130131833.png]]
#### Gestione della lista d'attesa per la settimana successiva
![[Pasted image 20250130131859.png]]
Alla fine della seconda settimana, rimangono in lista 10 pazienti non ancora ricoverati. Inoltre, 11 nuovi pazienti vengono inseriti, portando la lista iniziale per la terza settimana a **21 pazienti**. La nuova lista d’attesa deve essere rischedulata per ottimizzare i ricoveri, tenendo conto della disponibilità dei servizi e delle esigenze dei pazienti.
##### Confronto fra ricoveri inefficienti e modello ottimizzato
![[Pasted image 20250130131919.png]]
Senza considerare le condizioni di ottimizzazione, un paziente che necessitava di soli 3 servizi clinici poteva rimanere ricoverato per l’intera settimana. Questo comportava un utilizzo inefficiente dei blocchi temporali. Il modello, invece:
- Adatta la durata del ricovero alle reali necessità cliniche.
- Riduce i giorni di ricovero per i pazienti con prescrizioni leggere.
- Ottimizza l’occupazione dei posti letto, mantenendola alta senza sprechi.
#### Analisi dell'occupazione dei posti letto
Nel modello analizzato, la schedulazione dei pazienti evidenzia alcune dinamiche legate alla disponibilità di posti letto e servizi clinici. Ad esempio, nella configurazione della seconda settimana:
- **Lunedì mattina**: tutti e quattro i posti letto risultano occupati.
- **Martedì pomeriggio**: rimane libero un posto letto.
- **Mercoledì mattina**: il paziente 19 viene ricoverato, portando nuovamente all’occupazione completa dei quattro posti letto.
- **Giovedì mattina**: un solo posto letto rimane libero.
- **Giovedì pomeriggio e venerdì mattina**: la disponibilità ridotta di specifici servizi clinici limita ulteriormente l’occupazione, con solo tre posti letto occupati.
Questo dimostra come la disponibilità dei servizi influisca in modo significativo sull’occupazione dei posti letto. Nei blocchi temporali con una disponibilità limitata di servizi, i posti letto rimangono inevitabilmente inutilizzati.
#### Impatto della capacità dei servizi clinici
![[Pasted image 20250130133739.png]]
Una modifica alla capacità di alcuni servizi clinici può alterare sensibilmente la soluzione ottenuta. Nel caso esaminato:
- Tre servizi clinici (3, 7 e 8) vedono la loro capacità aumentata di 1 o 2 unità.
- Con questa configurazione, vengono schedulati 9 pazienti nella seconda settimana, contro i 10 pazienti ricoverati in altre configurazioni.
- L'occupazione dei posti letto risulta più bilanciata: giovedì e venerdì vengono occupati tre posti letto, migliorando l’utilizzo complessivo delle risorse rispetto ai casi precedenti.
Questa analisi sottolinea l'importanza della flessibilità nella pianificazione delle risorse, mostrando come piccoli cambiamenti nella capacità dei servizi possano influire significativamente sull’allocazione dei pazienti.
#### Rigidezza del timetable e possibili soluzioni
La disponibilità dei servizi clinici, definita dalla direzione sanitaria, è strutturata in un **timetable fisso**, che rappresenta un vincolo rigido per il modello. Questo impatta direttamente sulla soluzione ottenibile, limitando la possibilità di ottimizzare completamente il sistema.  
Un approccio per superare questa rigidità potrebbe essere l’integrazione dei livelli tattico e operativo nello stesso modello, come fatto per la gestione delle sale operatorie. Tuttavia, questa soluzione presenta delle criticità:
- **Condivisione delle risorse**: i servizi clinici sono condivisi tra tutti i reparti dell’ospedale, rendendo complessa una riorganizzazione settimanale del calendario.
- **Compromessi di efficienza**: modificare il timetable per migliorare le prestazioni di una specifica unità potrebbe penalizzare altre aree operative dell’ospedale.
#### Applicazione del modello in contesti reali
![[Pasted image 20250130133856.png]]
Questo approccio sistematico è stato proposto in diverse strutture ospedaliere italiane nei primi anni 2000, principalmente per la gestione del **ricovero post-operatorio** in regime di **week hospital**. Il modello si è dimostrato efficace nel migliorare l’efficienza dei ricoveri brevi, ottimizzando l’uso delle risorse disponibili e riducendo i tempi di degenza dei pazienti.
##### Innovazione della gestione del ricovero
Prima dell’introduzione di modelli quantitativi e sistematici, la pianificazione del ricovero non aveva mai beneficiato di un approccio strutturato che integrasse dati e processi. Il modello proposto rappresenta uno dei primi esempi in letteratura, segnando un passo significativo nella gestione ospedaliera.
##### Benefici per i pazienti
Un sistema pianificato fornisce ai pazienti uno scenario chiaro e trasparente. Salvo emergenze o situazioni imprevedibili, il paziente conosce in anticipo:
- La **durata prevista del ricovero**.
- Il calendario dettagliato dei servizi clinici di cui usufruirà.
Questo livello di trasparenza migliora l’esperienza del paziente, riducendo incertezza e ansia.
##### Benefici per operatori sanitari
Medici, infermieri e manager sanitari ottengono una visione completa delle attività:
- **Operatori sanitari**: Dispongono di un calendario ben definito delle attività, facilitando l’organizzazione delle cure.
- **Strutture erogatrici**: I reparti e le unità che forniscono servizi clinici possono pianificare i flussi settimanali, migliorando la gestione delle risorse.
- **Direzione sanitaria**: Il modello consente un monitoraggio sistematico delle attività, supportando il controllo delle prestazioni e facilitando l’identificazione di inefficienze o criticità.
##### Monitoraggio e controllo
![[Pasted image 20250130133950.png]]
Grazie alla chiarezza del sistema, i manager sanitari possono svolgere un’attività di auditing e valutazione delle prestazioni. Ciò consente:
- L’individuazione e la risoluzione di eventuali problemi.
- L’implementazione di interventi mirati per ottimizzare i processi e migliorare l’efficienza complessiva.
# Pianificazione strategica per la localizzazione dei poliambulatori
## Importanza della medicina di prossimità
L'**istituzionalizzazione dei servizi sanitari territoriali** rappresenta un tema cruciale per garantire la medicina di prossimità, ossia l'erogazione di servizi sanitari vicino ai pazienti. Spesso, nelle aziende sanitarie locali (ASL) o provinciali, non è stato sviluppato un approccio strategico per adattare i servizi alle specificità territoriali.
Un esempio concreto riguarda l'ASF di Cosenza, che intende attivare **5 poliambulatori specialistici** in un territorio con richieste di prestazioni provenienti da **500 medici di base**. Questo progetto mira a costruire un modello organizzativo a rete, ottimizzando la localizzazione dei poliambulatori e il loro utilizzo.
## Analisi dei dati e costi stimati
### Costi di attivazione e gestione
- **Costi di attivazione**: Sono i costi per la localizzazione dei poliambulatori nei siti selezionati, stimati in migliaia di euro per ciascun sito.
- **Costi di gestione**: Ogni richiesta di prestazione specialistica proveniente da un medico di base comporta un costo stimato di 25 euro.
### Capacità di servizio dei poliambulatori
Ogni poliambulatorio attivato ha una capacità limitata di gestire le richieste di prestazioni provenienti da un massimo di **25 medici di base**. Questo valore rappresenta:
- La **capacità di servizio** del poliambulatorio.
- Il **dimensionamento della domanda** potenziale proveniente dai medici di base.
### Vincoli di assegnazione
Per ottimizzare l’efficienza del sistema, si stabiliscono i seguenti vincoli:
1. **Esclusività del poliambulatorio**: Ogni medico di base può essere assegnato a un solo poliambulatorio.
2. **Limitazioni di capacità**: Le richieste dei medici assegnati a un poliambulatorio non possono superare la capacità di servizio stimata per quel sito.
### Obiettivo del modello
L’obiettivo è **minimizzare i costi totali** di attivazione e gestione, soddisfacendo i vincoli sopra indicati. Questo implica due principali decisioni:
1. **Localizzazione dei poliambulatori**: Scelta dei siti dove attivare i poliambulatori.
2. **Assegnazione dei medici di base**: Allocazione di ciascun medico di base a un poliambulatorio specifico.
## Formalizzazione del modello
Per implementare il modello di ottimizzazione, vengono definiti i seguenti insiemi e parametri:
- $I$: insieme dei poliambulatori potenziali (ad esempio, da 1 a 5)
- $J$: insieme dei medici di base (da 1 a 500)
- $C_i$: costo di attivazione del poliambulatorio $i$
- $G_{ij}$: costo di gestione per soddisfare una richiesta del medico $j$ tramite poliambulatorio $i$
- $S_i$: capacità del servizio di poliambulatorio $i$ (numero massimo di medici assegnabili)
Le variabili decisionali includono:
- $x_i$: variabile binaria, uguale a 1 se il poliambulatorio $i$ viene attivato, 0 altrimenti
- $y_{ij}$: variabile binaria, uguale a 1 se il medico $j$ è assegnato al poliambulatorio $i$, 0 altrimenti. 
## Vincoli del modello
### Esclusività dell'assegnazione
$$\sum_{i \in I}y_{ij} = 1 \quad \forall j \in J$$Ogni medico deve essere assegnato a un solo poliambulatorio. 
### Capacità dei poliambulatori:
$$\sum_{j \in J}y_{ij} \leq S_i \cdot x_i \quad \forall i \in I$$
Il numero di medici assegnati non può superare la capacità del poliambulatorio attivato. 
### Attivazione condizionale
$$y_{ij} \leq x_i \quad \forall i \in I, \forall j \in J$$Un medico può essere assegnato a un poliambulatorio solo se quest’ultimo è attivo.
## Funzione obiettivo
Minimizzare i costi totali, dati dalla somma dei costi di attivazione e di gestione: $$\min \sum_{i \in I}C_i \cdot x_i + \sum_{i \in I}\sum_{j \in J} G_{ij} \cdot y_{ij}$$
## Variabili decisionali
### Localizzazione dei poliambulatori
La decisione di localizzazione viene rappresentata da una variabile binaria: $$Y_i = \begin{cases*} 1 \quad \text{se il poliambulatorio è localizzato nel sito } i \\ 0 \quad \text{altrimenti} \end{cases*}$$
### Allocazione dei medici di base
L’assegnazione di un medico di base $j$ a un poliambulatorio $i$ è rappresentato da una variabile binaria con due indici: $$X_{ij} = \begin{cases*} 1 \quad \text{se il medico di base } j \text{ è assegnato al poliambulatorio } i \\ 0 \quad \text{altrimenti} \end{cases*}$$
## Funzione obiettivo: minimizzazione dei costi totali
L'obiettivo è minimizzare i costi totali $Z$, dati dalla somma dei costi di localizzazione e dei costi di gestione: $$Z = \sum_{i = 1}^5 C_i \cdot Y_i + 0.025 \cdot \sum_{i = 1}^5 \sum_{j = 1}^{500}G_{ij} \cdot X_{ij}$$Dove: 
- $C_i$: costo di attivazione del poliambulatorio nel sito $i$ (in migliaia di euro)
- $G_{ij}$: costo di gestione per soddisfare una richiesta del medico $j$ tramite il poliambulatorio $i$ (25 euro, convertiti in migliaia di euro come 0.025)
## Vincoli
### Esclusività di assegnazione
Ogni medico di base può essere assegnato a un solo poliambulatorio:$$\sum_{i = 1}^5 X_{ij} = 1 \quad \forall j \in \{1, \dots, 500\}$$
### Attivazione condizionale
Un medico di base può essere assegnato a un poliambulatorio solo se quest’ultimo è attivo: $$X_{ij} \leq Y_i \quad \forall i \in \{1, \dots, 5\}, \forall j \in \{1, \dots, 500\}$$
### Capacità di servizio
Ogni poliambulatorio può soddisfare richieste al massimo pari alla sua capacità di servizio $S_i$: $$\sum_{j = 1}^{500} X_{ij} \leq S_i \quad \forall i \in \{1, \dots, 5\}$$Le capacità stimate die poliambulatori sono:
- $S_1 \leq 120$
- $S_2 \leq 130$
- $S_3 \leq 115$
- $S_4 \leq 180$
- $S_5 \leq 95$
## Struttura del modello
Questo modello integra le decisioni di localizzazione e di allocazione per ottimizzare il sistema sanitario territoriale. I passaggi principali includono:
1. **Definizione del numero di poliambulatori attivabili**: Massimo 5 poliambulatori in altrettanti siti potenziali.
2. **Assegnazione ottimale dei medici di base**: Ogni medico viene associato a un unico poliambulatorio, rispettando i vincoli di capacità.
3. **Minimizzazione dei costi totali**: L’ottimizzazione bilancia i costi di localizzazione con quelli di gestione.
#### Definizione delle capacità
Ogni poliambulatorio ha una capacità massima che rappresenta il numero massimo di medici di medicina generale (MMG) che può essere assegnato:
- Poliambulatorio 1: massimo **120 medici**.
- Poliambulatorio 2: massimo **130 medici**.
- Poliambulatorio 3: massimo **115 medici**.
- Poliambulatorio 4: massimo **180 medici**.
- Poliambulatorio 5: massimo **95 medici**.
I vincoli relativi alla capacità possono essere espressi come:$$\sum_j X_{1j} \leq 120, \sum_j X_{2j} \leq 130, \sum_j X_{3j} \leq 115, \sum_j X_{4j} \leq 180, \sum_j X_{5j} \leq 95$$Questi vincoli indicano il massimo numero di medici di base che ogni poliambulatorio può gestire.
#### Integrazione dei vincoli e capacità di localizzazione
Per rendere il modello più compatto e leggibile, è possibile integrare i vincoli di capacità con quelli di localizzazione. Questo approccio lega la capacità di servizio alla localizzazione effettiva del poliambulatorio.
Se un poliambulatorio non è attivo ($Y_i = 0$), la sua capacità massima non si applica. In caso contrario ($Y_i = 1$), il vincolo di capacità diventa operaetivo. I vincoli integrati assumono la forma:$$\sum_j X_{1j} \leq 120 \cdot Y_1, \sum_j X_{2j} \leq 130 \cdot Y_2, \sum_j X_{3j} \leq 115 \cdot Y_3, \sum_j X_{4j} \leq 180 \cdot Y_4, \sum_j X_{5j} \leq 95 \cdot Y_5$$
##### Vantaggi dell'integrazione
- **Compattezza del modello**: Elimina vincoli separati per la localizzazione e la capacità, riducendo la complessità.
- **Chiarezza concettuale**: Rende immediato il significato del vincolo, legando esplicitamente la capacità di servizio all’attivazione del sito.
- **Condizioni operative**: Se un poliambulatorio non viene attivato ($Y_i = 0$), il vincolo di capacità viene automaticamente annullato
#### Vincolo di assegnazione unica
Ogni medico di base può essere assegnato a un solo poliambulatorio. Questo vincolo, già discusso in precedenza, è espresso come: $$\sum_i X_{ij} = 1 \quad \forall j$$
##### Interpretazione del modello
Con l’integrazione dei vincoli, il modello garantisce che:
1. I poliambulatori operino entro i limiti delle loro capacità solo se attivati.
2. Ogni medico di base sia assegnato a un unico poliambulatorio attivo.
###### Esempio: poliambulatorio 1
Se $Y_1 = 1$, il poliambolatoria 1 è attivo e può gestire fino a 120 medici. Se $Y_1 = 0$, nessun medico viene assegnato al poliambulatorio, poichè il vincolo si annulla. 

