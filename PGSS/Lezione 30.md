# Gestione del ricovero e assegnazione dei posti medici
La gestione dei ricoveri ospedalieri richiede un'attenta pianificazione, soprattutto in relazione all'assegnazione dei posti letto. Questo processo implica l'abbinamento tra il profilo clinico del paziente e i requisiti strutturali e organizzativi della struttura ospedaliera, come le caratteristiche dei reparti e delle stanze. L'obiettivo è ottimizzare il "matching" tra domanda e offerta, garantendo al contempo un'efficace gestione delle risorse.
## Tre modalità di gestione
![[Pasted image 20250131124929.png]]
Esistono tre principali modalità per affrontare il problema:
1. **Gestione dell'Ammissione**: Prevede la gestione di una lista d'attesa per stabilire il momento migliore per ricoverare un paziente. Si tratta di eventi pianificabili (ammissioni elegibili), non legati a situazioni di emergenza.
2. **Assegnazione dei Posti Letto**: Si tratta di decidere dove ricoverare un paziente specifico, considerando le informazioni relative sia al paziente che alla struttura.
3. **Combinazione di Quando e Dove**: Una problematica più complessa che richiede approcci avanzati per gestire le incertezze.
In questa trattazione, ci concentreremo principalmente sul secondo problema, ovvero l'assegnazione specifica dei posti letto.
## Utilizzo di modelli matematici
Quando il contesto è ben definito e i dati sono completi (attività, flussi, processi, e informazioni disponibili), è possibile applicare modelli matematici per ottimizzare il processo. Questi modelli consentono di identificare la migliore configurazione possibile tra le opzioni disponibili, basandosi su criteri di ottimizzazione.
Al contrario, in situazioni caratterizzate da elevata incertezza, dove le attività non sono completamente programmabili, è necessario adottare metodologie che integrino l'analisi probabilistica degli eventi.
## Assegnazione dei posti letto
### Informazioni prerequisite
Nel caso specifico dell'assegnazione dei posti letto, si parte da un insieme di informazioni ben definite:
- **Lista d'attesa dei pazienti**: Include la data di ammissione e di dimissione previste.
- **Requisiti clinici del paziente**: Specifiche esigenze mediche che influenzano l'assegnazione.
- **Caratteristiche della struttura**: Capacità, configurazione dei reparti e tipologia delle stanze.
### Formulazione del problema
![[Pasted image 20250131130700.png]]
L'assegnazione dei posti letto può essere vista come un problema di ottimizzazione offline, dove si dispone già di una mappa completa dei ricoveri pianificati. Ogni paziente è rappresentato da un segmento temporale che definisce la durata del ricovero. L'obiettivo è incastrare tali segmenti nel modo più efficiente, rispettando le esigenze del paziente e le caratteristiche della struttura.
Matematicamente, il problema può essere espresso come segue: $$\min \sum_{i \in P} \sum_{j \in S} c_{ij}x_{ij}$$Dove:
- $P$ rappresenta l'insieme dei pazienti
- $S$ rappresenta l'insieme dei posti letto disponibili
- $c_{ij}$ è il costo associato all'assegnazione del paziente $i$ al posto $j$
- $x_{ij}$ è una variabile binaria che vale 1 se il paziente $i$ viene assegnato al posto $j$, 0 altrimenti
#### Vincoli
- Ogni paziente deve essere assegnato a un solo posto letto: $$\sum_{j \in S} x_{ij} = 1 \quad \forall i \in P$$
- Un posto letto può essere occupato da un solo paziente alla volta: $$\sum_{i \in P} x_{ij} \leq 1 \quad \forall j \in S$$
- La durata del ricovero deve rispettare la disponibilità temporale del posto letto: $$t_i \leq T_j \quad \forall i \in P, \forall j \in S$$
#### Complessità del problema combinatorio nell'assegnazione dei posti letto
Il problema dell'assegnazione dei posti letto si presenta particolarmente complesso dal punto di vista combinatorio. Questo accade poiché, a seconda delle condizioni cliniche del paziente e delle caratteristiche infrastrutturali della struttura di ricovero, non sempre è possibile trovare un incastro tra le due esigenze. Tale situazione configura un problema noto come "in ampio simile", in cui alcune combinazioni risultano incompatibili.
Per affrontare questa complessità, è fondamentale delineare in dettaglio i requisiti infrastrutturali della struttura ospedaliera e il modo in cui queste caratteristiche si intrecciano con le necessità cliniche dei pazienti.
#### Struttura dell'ospedale
In un tipico contesto ospedaliero, la struttura è organizzata in dipartimenti clinici, ciascuno dei quali include un insieme di specialità. Per esempio, il dipartimento di chirurgia generale può comprendere specialità come cardiologia, neurochirurgia, e chirurgia toracica.
##### Specialità cliniche e livello di competenza
Le specialità cliniche sono caratterizzate dal loro grado di esperienza e competenza, misurabile attraverso:
- Il numero di casi trattati in passato.
- La capacità di affrontare patologie specifiche.
Questo livello di competenza è un criterio fondamentale per l'assegnazione dei pazienti, in quanto si cerca di collocarli in reparti in grado di garantire un'elevata qualità del servizio. Specialità con livelli di esperienza più bassi sono penalizzate rispetto a quelle con maggiore competenza.
#### Caratteristiche delle stanze di ricovero
![[Pasted image 20250131130715.png]]
Ogni dipartimento dispone di un set unico di stanze, ciascuna caratterizzata da specifiche proprietà:
1. **Capacità**: Numero di posti letto disponibili.
2. **Infrastrutture e dispositivi**: Dotazioni come letti monitorizzati, accesso all'ossigeno, o altri dispositivi biomedicali appropriati per la specialità clinica.
3. **Politiche di Assegnazione**:
![[Pasted image 20250131130806.png]]
    - **Politiche legate all'età**: Alcune stanze sono riservate a pazienti geriatrici (over 75) o pediatrici (fino a 16 anni), in base alle necessità territoriali e alle direttive sanitarie.
    - **Politiche legate al genere**:
        - **Vincolanti**: Stanza riservata esclusivamente a pazienti di un unico genere (maschile o femminile).
        - **Dipendenti**: La scelta del paziente dipende dal genere di chi è già ricoverato nella stanza (es. una stanza con un paziente maschio accoglie solo altri maschi).
        - **Non vincolanti**: Stanza assegnabile indipendentemente dal genere.
#### Obiettivo dell'assegnazione
L'obiettivo del processo è garantire un'assegnazione coerente tra:
4. **Patologie del paziente**: Compatibilità con la specialità clinica.
5. **Livello di esperienza**: Collocare il paziente in reparti con competenze adeguate.
6. **Requisiti infrastrutturali**: Adattare l'assegnazione alle dotazioni specifiche delle stanze.
7. **Politiche di età e genere**: Rispettare i vincoli definiti per categorie specifiche
### Matching fra risorse e profilo clinico
![[Pasted image 20250131132359.png]]
L'assegnazione dei posti letto deve garantire una corrispondenza precisa tra le infrastrutture ospedaliere e il profilo clinico del paziente. Quest'ultimo include informazioni come età, genere, tipologia della patologia e necessità di dispositivi biomedicali. Queste esigenze possono essere classificate come obbligatorie, nel qual caso il paziente deve essere assegnato a una stanza specifica, oppure come preferenziali, consentendo una maggiore flessibilità nel processo decisionale.
Anche le preferenze legate alla tipologia di stanza, come singola, doppia o più ampia, devono essere considerate per ottimizzare la qualità del ricovero. Tuttavia, eventuali assegnazioni non appropriate comportano penalizzazioni, in quanto possono influire negativamente sull'efficienza operativa e sul benessere del paziente.
#### Vincoli sull'assegnazione
![[Pasted image 20250131132451.png]]
Una volta assegnato a una stanza, il paziente non può essere trasferito senza penalità. I trasferimenti sono infatti associati a inefficienze sia nei flussi di attività ospedaliera sia nell'esperienza del paziente, causando disagio e insoddisfazione. Questo rende essenziale una pianificazione iniziale accurata basata su una chiara comprensione delle risorse disponibili e delle esigenze dei pazienti.
#### Domanda e offerta: visione sistemica
Il problema di assegnazione si può astrarre come un confronto tra due mondi:
8. **Risorse**: L'infrastruttura ospedaliera, comprendente le stanze, le attrezzature e le politiche di utilizzo.
9. **Domanda**: Le necessità dei pazienti, definite dal loro profilo clinico e dalle preferenze di ricovero.
Questa relazione richiede una pianificazione che tenga conto di un orizzonte temporale definito, strutturato in giorni o settimane in base alle esigenze dell'ospedale.
##### Struttura delle risorse
Le risorse ospedaliere includono dipartimenti organizzati secondo specialità cliniche, ciascuna con specifici livelli di competenza nel trattare determinate patologie. Ogni specialità è inoltre collegata a stanze con caratteristiche definite:
- **Capacità ricettiva**: Stanza singola, doppia o di maggiore capienza.
- **Numero di letti disponibili**.
- **Dotazioni biomedicali**: Attrezzature necessarie per soddisfare le esigenze cliniche specifiche.
- **Politiche di utilizzo**: Vincoli legati al genere (es. maschile, femminile o misto) e all'età (es. geriatrici o pediatrici).
La configurazione delle risorse può essere adattata in base alle necessità dell'ospedale e del territorio che serve.
##### Profilo dei pazienti
Dal lato della domanda, i pazienti vengono classificati in base a:
- **Genere** e **specialità clinica**.
- **Durata prevista del ricovero**.
- **Preferenze sulla tipologia di stanza**, come singola, doppia o altre configurazioni.
Queste informazioni costituiscono la base per costruire un'assegnazione ottimale che massimizzi la soddisfazione del paziente e l'efficienza ospedaliera.
#### Obiettivo del matching
Il principale obiettivo del processo di assegnazione dei pazienti ai posti letto è realizzare il miglior "matching" possibile tra le caratteristiche del paziente e quelle delle infrastrutture ospedaliere. L'idea non è massimizzare il numero di ricoverati (l'insieme dei pazienti è già noto e definito), ma garantire una qualità elevata nell'assegnazione, rispettando le preferenze e le esigenze sia dei pazienti sia delle strutture.
Ogni paziente, descritto da un profilo clinico che include età, genere, patologia e necessità specifiche di dispositivi biomedicali, deve essere assegnato a una stanza con caratteristiche compatibili. Tuttavia, questa operazione può rivelarsi problematica quando non esiste un incastro adeguato, portando a situazioni inadmissibili.
#### Tipologie di vincoli
Le condizioni che governano l'assegnazione possono essere classificate in due categorie:
10. **Vincoli Forti (Hard Constraints)**: Condizioni che devono necessariamente essere soddisfatte. La violazione di questi vincoli non è consentita.
11. **Vincoli Flessibili (Soft Constraints)**: Condizioni che possono essere violate, ma con un costo di penalizzazione associato, che riflette il compromesso necessario per adattarsi a situazioni non ideali.
##### Vincoli forti
I vincoli forti includono le seguenti condizioni:
- Ogni paziente deve essere ricoverato e assegnato a un letto disponibile.
- I pazienti con necessità obbligatorie di dispositivi biomedicali devono essere collocati in stanze dotate di tali dispositivi. Ad esempio, un paziente che richiede un letto monitorizzato deve essere assegnato esattamente a una stanza con tale attrezzatura.
- L'assegnazione deve rispettare le politiche di età: è inammissibile collocare un bambino in un reparto geriatrico o un anziano in un reparto pediatrico.
- La politica di genere della stanza deve essere coerente con il genere del paziente.
- La capacità della stanza non può essere superata: una stanza con quattro posti letto può accogliere al massimo quattro pazienti.
##### Vincoli flessibili
I vincoli flessibili si riferiscono a situazioni in cui è possibile derogare a certe regole, accettando un costo di penalizzazione. Ad esempio:
- Un paziente può essere assegnato a una stanza la cui specialità clinica non corrisponde perfettamente al suo profilo. Questo può accadere per patologie comuni, come malattie cardiovascolari, in cui il paziente potrebbe essere collocato in medicina interna anziché in cardiologia.
- Le preferenze del paziente per la tipologia di stanza (singola, doppia, ecc.) possono essere violate se necessario.
### Funzione obiettivo e penalizzazioni
La funzione obiettivo del modello è progettata per minimizzare i costi di penalizzazione derivanti dalle violazioni dei vincoli flessibili, cercando al contempo di massimizzare la qualità complessiva del matching. Per esempio, ogni assegnazione non ideale (ad esempio, un paziente collocato in una stanza con una specialità non corrispondente) contribuisce con un costo specifico alla funzione obiettivo.
Matematicamente, il problema può essere espresso come: $$\min \sum_{i \in P}\sum_{j \in S}c_{ij}x_{ij}$$Dove:
- $P$: insieme dei pazienti
- $S$: insieme delle stanze
- $c_{ij}$: costo di penalizzazione per l'assegnazione non ottimale del paziente $i$ alla stanza $j$
- $x_{ij}$: variabile binaria che vale 1 se il paziente $i$ viene assegnato alla stanza $j$, 0 altrimenti. 
#### Vincoli e condizioni
Nel processo di assegnazione dei pazienti, è possibile violare alcuni vincoli flessibili (soft constraints), come:
- Non collocare un paziente in una stanza con dispositivi preferiti ma non obbligatori.
- Ricoverare un paziente in un dipartimento dove la specialità clinica associata alla sua patologia non ha un alto livello di competenza.
- Non rispettare le preferenze del paziente sulla tipologia di stanza, ad esempio assegnare a una stanza condivisa chi ha richiesto una stanza singola.
Queste violazioni sono accettabili solo se accompagnate da un costo di penalizzazione, il quale riflette il compromesso nel non soddisfare appieno le preferenze o i requisiti. Questa distinzione tra vincoli rigidi (hard constraints) e flessibili è essenziale per modulare la soluzione, garantendo l'ammissibilità complessiva del sistema.
### Struttura del modello
![[Pasted image 20250131133902.png]]
#### Variabili decisionali
La decisione fondamentale riguarda l'assegnazione di ciascun paziente a una specifica stanza. Questa è una decisione binaria, rappresentata come: $$x_{pr} = \begin{cases*} 1, \quad \text{se il paziente } p \text{ è assegnato alla stanza } r\\ 0 \quad \text{ altrimenti} \end{cases*}$$Dove: 
- $p$ appartiene all'insieme dei pazienti $P$
- $r$ appartiene all'insieme delle stanze $R$
Ogni paziente ha una durata di ricovero nota e il modello considera l’intervallo temporale, espresso in giorni, tra la data di ammissione e quella di dimissione.
#### Politiche di genere
Per gestire le politiche di genere dipendenti, vengono introdotte variabili specifiche per ciascun giorno del periodo di ricovero: $$F_{r,d} = \begin{cases*} 1, \quad \text{se almeno una paziente femmina è ricoverata nella stanza } r \text{ nel giorno } d\\ 0, \quad \text{altrimenti} \end{cases*}$$
$$M_{r, d} = \begin{cases*} 1, \quad \text{se almeno un paziente maschio è ricoverato nella stanza } r \text{ nel giorno } d \\ 0, \quad \text{altrimenti} \end{cases*}$$
Queste variabili permettono di gestire le assegnazioni in coerenza con le politiche di genere, ad esempio evitando di collocare pazienti di genere diverso nella stessa stanza se ciò viola le regole della struttura.
#### Funzione obiettivo
![[Pasted image 20250131134153.png]]
L’obiettivo è realizzare il miglior matching possibile, soddisfacendo i vincoli rigidi e minimizzando i costi di penalizzazione associati alle violazioni dei vincoli flessibili. La funzione obiettivo può essere espressa come: $$\min\Bigg(\sum_{p \in P}\sum_{r \in R}c_{pr}x_{pr} + \sum_{s \in S}w_sz_s\Bigg)$$Dove:
- $c_{pr}$: costo associato all'assegnazione del paziente $p$ alla stanza $r$
- $x_{pr}$: variabile binaria che indica se $p$ è assegnato a $r$
- $w_s$: costo di penalizzazione per la violazione del vincolo flessibile $s$
- $z_s$: variabile binaria che indica se il vincolo $s$ è stato violato. 
#### Gestione dei vincoli
##### Vincoli rigidi
- Ogni paziente deve essere ricoverato.
- I pazienti con esigenze obbligatorie devono essere collocati in stanze con i dispositivi richiesti.
- Le assegnazioni devono rispettare le politiche di età e di genere.
- La capacità della stanza non può essere superata.
##### Vincoli flessibili
12. Preferenze sui dispositivi non obbligatori.
13. Collocazione in dipartimenti con livelli non ottimali di competenza.
14. Violazione delle preferenze del paziente sulla tipologia di stanza.
#### Implementazione del modello
La direzione sanitaria dell’ospedale definisce i costi di penalizzazione $w_s$, per ciascun vincolo flessibile, in base alle priorità della struttura. Questo permette di calibrare la soluzione del modello in modo che risulti bilanciata tra il rispetto dei vincoli rigidi e la gestione delle preferenze non obbligatorie.
##### Funzione obiettivo e penalizzazioni
La funzione obiettivo del modello si basa sulla minimizzazione del costo totale associato alle violazioni dei vincoli flessibili (soft constraints). Questo costo viene calcolato sommando i costi di penalizzazione $W_r$ per ogni assegnazione tra pazienti e stanze, pesati in relazione alla durata del ricovero e alla variabile binaria di assegnamento $x_{pr}$. Matematicamente, la funzione obiettivo è formulata come segue: $$\min \sum_{p \in P}\sum_{r \in R}W_r \cdot T_p \cdot x_{pr}$$Dove: 
- $P$: insieme dei pazienti
- $R$: insieme delle stanze
- $W_r$: costo di penalizzazione per la violazione delle condizioni flessibili associate alla stanza $r$. 
- $T_p$: durata del ricovero del paziente $p$
- $x_{pr}$: variabile binaria che indica l'assegnazione del paziente $p$ alla stanza $r$. 
L’obiettivo del modello è trovare una configurazione di assegnazione che minimizzi il costo complessivo, rispettando tutti i vincoli rigidi (hard constraints).
##### Vincoli rigidi e gruppi di pazienti
![[Pasted image 20250131134817.png]]
###### Assegnazione unica
Ogni paziente deve essere assegnato a una e una sola stanza. Questa condizione garantisce che: $$\sum_{r \in R}x_{pr} = 1 \quad \forall p \in P$$
###### Classificazione dei pazienti
L'insieme dei pazienti $P$ è suddiviso in due sottogruppi:
- Pazienti con esigenze obbligatorie di dispositivi biomedicali ($P_1$): devono essere collocati in stanze equipaggiate con dispositivi richiesti
- Pazienti senza esigenze obbligatorie ($P_2$): possono essere collocati in qualsiasi stanza disponibile. 
Analogamente, le stanze $R$ sono classificate in:
- Stanze equipaggiate ($R_1$): dotate nei dispositivi richiesti. 
- Stanze generiche ($R_2$) non equipaggiate con dispositivi biomedicali specifici. 
###### Compatibilità fra paziente e stanza
Per i pazienti di $P_1$, l’assegnazione deve rispettare la corrispondenza tra i dispositivi richiesti e quelli disponibili nella stanza. Questo vincolo è definito utilizzando le seguenti variabili:
- $e_{pe}$: indica se il dispositivo $e$ è richiesto obbligatoriamente dal paziente $p$ (vale 1 se sì, 0 altrimenti)
- $r_{re}$: indica se la stanza $r$ è dotata del dispositivo $e$ (vale 1 se sì, 0 altrimenti)
Il vincolo si esprime come: $$x_{pr} \cdot e_{pe} \leq r_{re} \quad \forall p \in P_1, \forall r \in R_1, \forall e \in E$$Dove $E$ insieme dei dispositivi disponibili. 
Questo assicura che un paziente venga assegnato solo a una stanza in grado di soddisfare le sue esigenze obbligatorie. 
#### Mascheratura dei dispositivi
Per semplificare la gestione dei vincoli, vengono utilizzate "maschere" che classificano i dispositivi richiesti e quelli disponibili: 
- La maschera $e_{pe}$ definisce la richiesta specifica di dispositivi da parte di ciascun paziente. 
- La maschera $r_{re}$ definisce l'equipaggiamento disponibile in ciascuna stanza. 
Queste maschere consentono di rappresentare in modo compatto i vincoli e di calcolare rapidamente la compatibilità tra pazienti e stanze.
#### Implementazione e soluzione
Il modello viene risolto attribuendo valori binari alle variabili $x_{pr}$, garantendo:
15. L’assegnazione di ogni paziente a una stanza.
16. La minimizzazione del costo totale delle penalizzazioni.
17. Il rispetto delle corrispondenze tra richieste obbligatorie e dotazioni delle stanze.
### Compatibilità fra dispositivi e stanze
La relazione tra i dispositivi richiesti dai pazienti e quelli disponibili nelle stanze è definita attraverso due parametri: 
- $ME_{pe}$: indica se il paziente $p$ richiede il dispositivo $e$ (vale 1 se sì, 0 altrimenti)
- $EQ_{re}$: indica se la stanza $r$ è equipaggiata col dispositivo $e$ (vale 1 se sì, 0 altrimenti). 
Il vincolo di compatibilità può essere espresso come: $$x_{pr} \cdot ME_{pe} \leq EQ_{re} \quad \forall p \in P, \forall r \in R, \forall e \in E$$
Dove:
- $x_{pr}$: variabile binaria che indica se l'assegnazione del paziente $p$ alla stanza $r$
- $E$: insieme dei dispositivi disponibili. 
Questo vincolo garantisce che un paziente venga assegnato solo a una stanza in grado di soddisfare le sue necessità obbligatorie di dispositivi.
#### Politiche di età
Le politiche di età sono rappresentate dall’insieme $API$, API, che definisce le regole applicabili a ciascun dipartimento o stanza. Per ogni stanza $r$ r con una politica di età $j$, il parametro $API_{rj}$, assume valore 1 se la stanza $r$ segue la politica $j$, altrimenti 0. 
Allo stesso modo il parametro $AP_{pj}$ indica se il paziente $p$ soddisfa i requisiti della politica di età $j$. 
Il vincolo di coerenza si scrive: $$x_{pr} \cdot AP_{pj} \leq API_{rj} \quad \forall p \in P, \forall r \in R, \forall j \in API$$Questo garantisce che l'assegnamento di un paziente a una stanza sia coerente con la politica di età applicabile. 
#### Politiche di genere
Le politiche di genere sono definite attraverso il parametro $GP_r$, che caratterizza le stanze:
- $GP_r = 1$: la stanza è riservata ai maschi
- $GP_r = 2$: la stanza è riservata alle femmine
- $GP_r = 3$: politica di genere dipendente. 
##### Coerenza di genere
Se $GP_r = 1$: solo i maschi possono essere assegnati alla stanza $r$. Analogamente, se $GP_r = 2$, solo le femmine possono essere assegnate. Questo vincolo è espresso come: $$x_{pr} = 0, \quad \text{se il genere del paziente } p \text{ è incompatibile con } GP_r$$
##### Politica di genere dipendente
Per le stanze con $GP_r = 3$, l'assegnamento dipende dal genere dei pazienti già presenti. Due variabili binarie indicano la presenza di maschi o femmine nella stanza:
- $F_{r, d}$: vale 1 se almeno una femmina è presente nella stanza $r$ nel giorno $d$
- $M_{r, d}$:vale 1 se almeno un maschio è presente nella stanza $r$ nel giorno $d$. 
Il vincolo richiede che: $$F_{r, d} + M_{r, d} \leq 1, \quad \forall r \in R, \forall d$$Questo garantisce che una stanza segua una politica coerente di genere dipendente: o solo maschi o solo femmine in un dato giorno.
#### Vincolo di capacità
![[Pasted image 20250131140030.png]]
La capacità delle stanze è rappresentata dal parametro $KR_{rd}$, , che definisce il numero massimo di posti letto disponibili nella stanza $r$ nel giorno $d$. La somma degli assegnamenti non deve eccedere questa capacità: $$\sum_{p \in P}x_{pr} \leq KR_{rd} \quad \forall r \in R, \forall d$$Questo vincolo assicura che il numero di pazienti assegnati a una stanza non superi il numero di letti disponibili.
#### Formulazione del modello
La sommatoria degli assegnamenti per un determinato giorno nella stanza $R$ deve essere minore o uguale alla capacità della stanza. Questo vincolo, insieme agli altri precedentemente definiti, completa la formulazione matematica del modello. Tuttavia, la sua implementazione pratica richiede di considerare la complessità derivante dalle possibili istanze del problema, come il numero di pazienti e di stanze, e la struttura dell'ospedale.
#### Difficoltà computazionale
![[Pasted image 20250131140155.png]]
Sebbene la struttura del modello sembri semplice, la complessità cresce con il numero di pazienti, stanze e politiche da rispettare. In un ospedale di media grandezza con 286-470 posti letto, come considerato nelle istanze analizzate, il numero di pazienti può raggiungere valori elevati, fino a 500 in alcuni casi. Questa complessità richiede algoritmi specifici, spesso di tipo euristico, per risolvere il problema in tempi ragionevoli.
Le istanze del problema includono anche parametri come:
- **Numero di pazienti obbligati a utilizzare dispositivi biomedicali**.
- **Orizzonte temporale (in giorni)**, che influenza la durata dei ricoveri.
- **Presenza di politiche**:
    - Di genere dipendente.
    - Di genere ristretto.
    - Di età.
#### Esperimenti computazionali
##### Caratteristiche delle istanze
Le 13 istanze analizzate presentano un’ampia varietà di combinazioni, con orizzonti temporali e vincoli differenti. Le politiche applicate variano, con alcune istanze che includono vincoli più restrittivi e altre che permettono maggiore flessibilità. Questi fattori influenzano direttamente la difficoltà di soluzione.
##### Obiettivo
La funzione obiettivo minimizza il costo complessivo derivante dalla violazione dei vincoli flessibili, come:
18. Non rispettare le preferenze del paziente.
19. Assegnare un paziente a una stanza non equipaggiata con i dispositivi richiesti.
20. Violare politiche di età o di genere.
#### Analisi dei tempi di calcolo
![[Pasted image 20250131140307.png]]
Le istanze con maggiore carico computazionale (ad esempio, la 10, la 12 e la 13) richiedono tempi significativi per ridurre il valore della funzione obiettivo:
- Istanze 10 e 12: circa 2.000 secondi.
- Istanza 13: circa 1.000 secondi.
Per queste istanze, il valore della funzione obiettivo è stato ridotto significativamente durante il tempo di calcolo:
- Istanza 10: da 12.000 a 7.800.
- Istanza 12: da $2.34 \times 10^4$ a $2.28 \times 10^4$
Questi miglioramenti mostrano l'efficacia delle procedure euristiche, ma evidenziano anche i limiti nel raggiungere l'ottimo globale entro un tempo ragionevole.
#### Qualità delle soluzioni
Non sempre è possibile ottenere il valore ottimale globale della funzione obiettivo. In molti casi, il tempo di calcolo viene interrotto una volta raggiunto un valore soddisfacente, evitando tempi di esecuzione troppo lunghi. Questo approccio consente di ottenere soluzioni di buona qualità, accettabili per l'applicazione pratica.
# Ottimizzazione dell'assegnazione degli interventi chirurgici
## Struttura del problema
Un ospedale dispone di $M$ sale operative identiche, denotate come $S_1, S_2, \dots, S_M$. In queste sale devono essere eseguiti $N$ interventi chirurgici, rappresentati dall'insieme $I = \{1, 2, \dots, N\}$. Ogni intervento $i$ ha una durata $D_i$ e un tempo di avvio $T_i$ ed è eseguibile in qualsiasi sala operatoria. 
L'obiettivo è assegnare gli interventi alle sale in modo che non vi siano sovrapposizioni temporali nella stessa sala.
## Vincoli temporali
Per garantire che due interventi assegnati alla stessa sala non si sovrappongano, i loro intervalli di tempo devono essere disgiunti. Questo significa che, dati due interventi $i$ e $h$ assegnati alla stessa sala, devono essere soddisfatte una delle seguenti condizioni. 
21. L'intervento $i$ termina prima dell'inizio di $h$: $$T_i + D_i \leq T_h$$
22. L'intervento $h$ termina prima dell'inizio di $i$: $$T_h + D_h \leq T_i$$
Questi vincoli assicurano che, su un asse temporale, gli intervalli $[T_i, T_i + D_i]$ e $[T_h, T_h + D_h]$ siano separati. 
### Identificazione delle incompatibilità
Per ogni intervento $i$, si definisce un insieme di interventi successivi $S_i$ che sono potenzialmente incompatibili con $i$. Un intervento $h$ è considerato incompatibile con $i$ se gli intervalli temporali $[T_i, T_i + D_i]$ e $[T_h, T_h + D_h]$ si sovrappongono: $$[T_i, T_i + D_i] ∩ [T_h, T_h + D_h] \not = ∅$$Formalmente, per ogni $i \in \{1, \dots, N - 1\}$, si costruisce l'insieme $S_i$: $$S_i = \{h \in \{i + 1, \dots, N\}: T_i + D_i > T_h  \text{ e } T_h+D_h >T_i\}$$
### Risoluzione del problema
#### Assegnazione degli interventi
L’assegnamento degli interventi alle sale è governato da una variabile decisionale binaria: $$x_{ij} = \begin{cases*} 1 \quad \text{se l'intervento } i \text{ è assegnato alla sala } j \\ 0 \quad \text{altrimenti} \end{cases*}$$Ogni intervento deve essere assegnato a una sola sala: $$\sum_{j = 1}^M x_{ij} = 1, \quad \forall i \in I$$
Inoltre, non possono verificarsi sovrapposizioni temporali nella stessa sala: $$x_{ij} \cdot x_{hj} = 0, \quad \forall i, h \in I, i \not = h, \text{se } [T_i, T_i + D_i] ∩ [T_h, T_h + D_h] \not = ∅$$
#### Minimizzazione del makespan
Un obiettivo comune è minimizzare il **makespan**, ovvero il tempo totale necessario per completare tutti gli interventi: $$\min \max_{i  \in I}(T_i + D_i)$$Questo obiettivo garantisce un utilizzo efficiente delle sale operatorie. 
#### Esempio di applicazione
Supponiamo di avere:
- $M = 3$ sale operatorie
- $N = 5$ interventi con durate $D = \{2, 3, 1, 4, 2\}$ e tempi di avvio $T = \{8, 10, 12, 9 , 14\}$ 
Per ogni intervento: 
23. Si calcolano gli intervalli temporali.
24. Si verifica la sovrapposizione con gli altri interventi nello stesso giorno.
25. Si assegnano gli interventi alle sale rispettando i vincoli definiti.
#### Gestione delle sovrapposizioni
Per ogni intervento $i$, si analizzano gli istanti di avvio $T_i$ e la durata $D_i$ per identificare eventuali sovrapposizioni con latri interventi. Viene costruito un insieme $S_i$ contenente gli interventi potenzialmente in conflitto temporale con $i$. Questo insieme è determinato da vincoli temporali che abbiamo già visto. 
#### Obiettivo operativo
L’obiettivo principale è minimizzare il numero di sale operatorie utilizzate. Per farlo, occorre:
26. Assegnare ciascun intervento a una sola sala.
27. Evitare sovrapposizioni temporali tra interventi assegnati alla stessa sala.
Questi requisiti vengono tradotti in un modello di ottimizzazione che utilizza variabili decisionali binarie.
#### Variabili decisionali
Il modello include due tipi di variabili:
28. **Assegnamento intervento-sala**: $$x_{ij} = \begin{cases*} 1 \quad \text{se l'intervento } i \text{ è assegnato alla sala } j\\ 0 \quad \text{altrimenti} \end{cases*}$$
Dove: $i \in I$ (insieme agli interventi) e $j \in M$ (insieme delle sale operatorie)
29. **Utilizzo della sala** $$y_j = \begin{cases*} 1 \quad \text{se la sala } j \text{ è utilizzata}\\ 0 \quad \text{altrimenti}\end{cases*}$$
Dove: $j \in M$
#### Funzione obiettivo
L’obiettivo è minimizzare il numero totale di sale utilizzate: $$\min Z = \sum_{j \in M}y_j$$Questa funzione obiettivo minimizza la somma delle $y_j$, riducendo il numero di sale utilizzate. 
### Vincoli
#### Assegnamento unico
Ogni intervento deve essere assegnato a una sola sala: $$\sum_{j \in M}x_{ij} = 1, \quad \forall i \in I$$Questo garantisce che ogni intervento venga svolto in una sola sala. 
#### Attivazione della sala
Se un intervento $i$ è assegnato a una sala $j$, allora quella sala deve essere attivata: $$y_j \geq x_{ij} \quad \forall i \in I, \forall j \in M$$Questo vincolo collega l'assegnamento degli interventi all'attivazione delel sale. 
#### Sovrapposizioni temporali
Per due interventi $i$ e $h$ assegnati alla stessa sala, i loro intervalli di tempo devono essere disgiunti: $$x_{ij} + x_{hj} \leq 1 \quad \forall i, h \in I, i \not = h, \forall j \in M$$Questo vincolo previene conflitti temporali all'interno della stessa sala. 
#### Modello matematico completo
Il modello può essere riassunto come segue: $$\min Z = \sum_{j  \in M }y_j$$ Soggetto a: 
30. 
$$\sum_{j \in M} x_{ij} = 1, \quad \forall i \in I$$
31. $$y_j \geq x_{ij} \quad \forall i \in I, \forall j \in M$$
32. $$T_i + D_i \leq T_h \quad \text{oppure} \quad T_h + D_h \leq T_i \quad \forall i, h \in I, i \not = h$$
#### Esempio pratico
Supponiamo di avere:
- 3 sale operatorie ($M = \{1, 2, 3\}$)
- 5 interventi ($I = \{1,2,3,4,5\}$) con le seguenti durate $D$ e tempi di avvio $T$

| Intervento | Durata (DiD_iDi​) | Inizio ($T_i$​) |
| ---------- | ----------------- | --------------- |
| 1          | 2                 | 8               |
| 2          | 3                 | 10              |
| 3          | 1                 | 9               |
| 4          | 4                 | 12              |
| 5          | 2                 | 14              |

La soluzione ottimale assegnerà ciascun intervento a una sala, minimizzando il numero di sale utilizzate e rispettando i vincoli temporali.
##### Calcolo degli insiemi $S_i$
- $S_1 = \{2, 3\}$ (sovrapposizioni con interventi 2 e 3)
- $S_2 = \{1, 3\}$
- $S_3 = \{1, 2\}$
- $S_4 = \{\}$ (nessuna sovrapposizione)
Il modello assegnerà ciascun intervento a una sala in modo da evitare conflitti e minimizzare il numero di sale utilizzate.