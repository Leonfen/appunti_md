# Modello di pianificazione rigida dei servizi sanitari
Il modello analizzato precedentemente, definito come "modello di parte," si basa sull'organizzazione di un calendario settimanale fisso per ogni paziente, che viene ripetuto identicamente nelle settimane successive. In pratica, il programma delle sedute della prima settimana del ciclo viene replicato, senza modifiche, per tutte le altre settimane del ciclo. Questo approccio offre il vantaggio di semplificare la gestione del calendario e garantire ai pazienti una pianificazione chiara per tutto il periodo di trattamento. Tuttavia, introduce una certa rigidità, poiché riserva slot specifici e inamovibili per i pazienti già in ciclo, riducendo così la flessibilità per inserire nuovi pazienti nelle settimane successive.
Questa rigidità può causare difficoltà quando si tratta di pianificare le sedute dei nuovi pazienti, poiché gli slot disponibili sono limitati e non sempre idonei a soddisfare le esigenze di chi deve iniziare il ciclo. Tuttavia, questa modalità risulta apprezzata sia dai pazienti, che conoscono in anticipo il proprio calendario per l'intero ciclo (che può durare 4, 5, o 6 settimane), sia dal personale medico, che ha una visione chiara dell'impatto del carico di lavoro sulla struttura.
## Modello esteso per una maggiore flessibilità
Per migliorare l'efficienza del sistema e aumentare la capacità di trattare più pazienti, si può introdurre un modello di programmazione più flessibile, denominato "modello esteso." In questo modello, ogni settimana del ciclo viene riesaminato e adattato il calendario settimanale di ciascun paziente, incluso chi ha già iniziato il ciclo. La principale differenza rispetto al modello base è che, anziché mantenere le "crocette" fisse sul calendario, che riservano specifici slot ai pazienti in trattamento, ogni settimana viene aggiornato l'orario di ogni paziente, rendendo possibile uno spostamento dei loro slot.
Questo adattamento permette al sistema di massimizzare il numero di pazienti trattati settimanalmente, incrementando così l’efficienza complessiva. Tuttavia, l'aggiornamento costante del calendario richiede una chiara distinzione tra pazienti "nuovi" e "vecchi" (cioè quelli che hanno già avviato il ciclo).
### Gestione dei pazienti nuovi e vecchi
![[Pasted image 20250128231634.png]]
Ogni inizio settimana viene quindi definito un calendario che prevede due gruppi di pazienti:
- **Pazienti Nuovi ($J$)**: coloro che si trovano nella lista d’attesa e devono iniziare un nuovo ciclo.
- **Pazienti Vecchi ($I$)**: coloro che hanno già avviato il ciclo nelle settimane precedenti e che erano precedentemente identificati con le crocette nel modello base.
Per i pazienti nuovi, non è garantito che tutti possano iniziare il ciclo, poiché la capacità settimanale è limitata. Pertanto, alcuni pazienti appartenenti all’insieme $C$ verranno inseriti nel calendario della settimana, mentre altri potrebbero rimanere in lista d'attesa
#### Pianificazione delle sedute dei pazienti vecchi
Per i pazienti vecchi, il modello esteso richiede un certo grado di adattamento: anche se vengono aggiornati e spostati, bisogna assicurare che ricevano tutte le sedute prescritte. Ogni paziente vecchio, pur subendo spostamenti settimanali, mantiene intatto il numero di sedute previste per il ciclo, in modo da non interrompere il trattamento avviato.
Questa modalità mira a ottimizzare la gestione del calendario, migliorando le performance del sistema e permettendo di trattare un numero maggiore di pazienti senza compromettere la continuità del trattamento per chi ha già avviato il ciclo.
### Inserimento e riprogrammazione dei pazienti in trattamento
I pazienti che hanno già avviato il ciclo di trattamento devono necessariamente essere inseriti nel calendario settimanale, ma senza rispettare la posizione assegnata nella loro prima settimana. In questo nuovo modello, essi verranno risistemati in slot diversi per ogni settimana, mantenendo comunque la continuità delle sedute terapeutiche. Questa riprogrammazione consente di ottimizzare l’allocazione degli slot, aumentando la flessibilità del sistema rispetto alla rigidità del modello base.
#### Decisioni di pianificazione per i pazienti nuovi e vecchi
![[Pasted image 20250128231925.png]]
Nel modello esteso, le decisioni previste dal modello base rimangono valide: è necessario stabilire quali pazienti nuovi ($J$) della lista d'attesa inizieranno la loro prima seduta, che è composta da due slot consecutivi, e come verranno organizzate le sedute settimanali. Tuttavia, si aggiunge ora una nuova decisione riguardante la sistemazione degli slot per i pazienti vecchi, ossia quelli che hanno già avviato il ciclo e necessitano di una riprogrammazione settimanale.
Questa decisione è definita come "binaria": per ciascun paziente vecchio si deve determinare esattamente in quale slot giornaliero verrà posizionato, rappresentato dagli indici $K$ (giorno) e $U$ (slot del giorno) nel calendario. Se il paziente $I$ viene assegnato allo slot del giorno $K$ e slot $U$, la variabile decisionale sarà impostata a 1, e a 0 altrimenti. Non è più presente la matrice con le crocette utilizzata nel modello base, quindi il sistema ne risulta anche più flessibile. 
#### Modifica dei vincoli per il modello esteso
![[Pasted image 20250128232609.png]]
Nonostante la struttura generale del modello base resti valida, l’introduzione della nuova variabile decisionale $FDI$ richiede l'aggiunta di ulteriori vincoli. Ad esempio, ogni paziente vecchio può avere al massimo una seduta al giorno, il che implica anche la somma delle variabili $P$ su tutti gli slot di una giornata $K$ per il paziente specifico deve essere al massimo pari a 1. Questa restrizione garantisce anche che le sedute siano programmate in giorni consecutivi, rispettando così le necessità terapeutiche settimanali. 
Se, ad esempio, un paziente deve effettuare quattro sedute settimanali in un orizzonte di cinque giorni, non potrà iniziare oltre martedì per riuscire a completare tutte le sedute entro venerdì.
#### Assegnazione delle sedute e calcolo della variabile $P$
Quando si riposiziona il paziente vecchio all’interno del calendario settimanale, la variabile $P$ deve assumere valore 1 negli slot necessari per garantire il completamento delle sedute prescritte. La variabile $P$ deve quindi rispettare il vincoli di somma: la somma di tutte le variabili $P$ deve essere pari al numero di sedute settimanali richieste dal paziente. In altre parole, sul calendario complessivo, rappresentato dalle righe $K$ (giorni) e sulle colonne $W$ (slot), la variabile $P$ deve avere esattamente tanti valori pari a 1 quanti sono le sedute pianificate per il paziente. 
Questo vincolo si traduce matematicamente nella seguente condizione:$$\sum_{K,W}P_{I,K,W} = \text{numero di sedute settimanali assegnate al paziente}$$In questo modo, il modello assicura che ogni paziente vecchio mantenga il numero totale di sedute necessarie per il ciclo, ottimizzando al contempo l’utilizzo degli slot disponibili e permettendo una maggiore flessibilità nella gestione delle risorse del sistema.
#### Vincoli di occupazione delle celle nel modello esteso
Nel modello esteso, ogni cella del calendario settimanale può ospitare al massimo una specifica attività, eliminando la rigida matrice "Schette" del modello base. Questo significa che ora, in ogni cella del calendario, si possono verificare solo tre possibili situazioni:
- La cella è occupata da un paziente nuovo che sta iniziando il ciclo.
- La cella ospita un paziente nuovo che sta effettuando una delle sedute successive.
- La cella è destinata a un paziente vecchio, già in trattamento.
Questa limitazione è formalizzata attraverso un vincolo, per cui la somma delle variabili binarie $Y, R$ e $P$, che indicano rispettivamente le condizioni sopra elencate, non può superare il valore di 1 per ciascuna cella, quindi: $$Y + R + P \leq 1$$Ciò garantisce che in ogni cella vi sia al massimo una seduta, preservando così l'organizzazione ottimale del calendario. 
### Funzione obiettivo: massimizzazione del trattamento in base alla priorità clinica
L’obiettivo del modello esteso è massimizzare il numero di pazienti trattati, ponderati in base alla loro priorità clinica. Questo approccio consente di ottimizzare le risorse a disposizione, assegnando priorità ai pazienti che necessitano maggiormente delle sedute, in un’ottica di efficienza e qualità del servizio sanitario.
#### Struttura del calendario settimanale
La struttura del calendario settimanale dipende dalle caratteristiche operative del reparto di radioterapia. In particolare, l’orizzonte temporale settimanale, che si estende da lunedì a sabato, e la durata degli slot temporali all'interno di ciascun giorno devono essere definiti in base alla disponibilità e all'organizzazione del personale. La durata degli slot è determinata da diversi fattori:
- **Orario di apertura e chiusura del reparto**: ad esempio, inizio attività al mattino e termine alla sera.
- **Eventuali pause**: come ad esempio una pausa pranzo.
- **Durata media di una seduta**: comprensiva dei tempi di preparazione del paziente sia in entrata che in uscita.
Definire la durata temporale dello slot è fondamentale per strutturare un calendario realistico e funzionale. Una durata fissa degli slot semplifica il problema e permette una gestione operativa più fluida, anche se non tiene conto delle variabilità specifiche della durata delle sedute che potrebbero derivare da condizioni particolari dei pazienti, come ad esempio il tipo di tumore o la sede del trattamento.
#### Pianificazione manuale del calendario
![[Pasted image 20250128233617.png]]
Tradizionalmente, la gestione del calendario settimanale del reparto avviene tramite strumenti cartacei. Il responsabile del reparto, come il caposala, consulta il calendario settimanale per organizzare le sedute dei pazienti. Accanto al calendario c’è la lista d'attesa, che indica i pazienti in attesa di iniziare il trattamento. Ogni inizio settimana, il responsabile ha quindi a disposizione un “cruscotto” operativo, che gli permette di programmare le sedute in modo ordinato.
#### Scenari sperimentali per l'ottimizzazione del modello
Infine, per validare l’efficacia del modello, vengono eseguiti degli esperimenti basati su dati reali, raccolti dal reparto di radioterapia dell’azienda ospedaliera di Cosenza. Questi scenari sperimentali consentono di testare e ottimizzare il modello in un contesto reale, migliorando la gestione della lista d'attesa e la distribuzione delle sedute, con l'obiettivo di fornire il massimo beneficio ai pazienti in termini di continuità e priorità clinica.
##### Definizione di scenari sperimentali
![[Pasted image 20250128233928.png]]
Come accade spesso nell’analisi dei problemi di test, possiamo definire degli scenari sperimentali per simulare diverse configurazioni applicative. In questo contesto, si considerano tre scenari possibili che rappresentano vari modi di organizzare il calendario settimanale e di gestire la lista d’attesa dei pazienti, tenendo in particolare considerazione la presenza dei pazienti "vecchi" (già in ciclo) e gli slot occupati da questi ultimi. Gli slot bloccati dai pazienti vecchi sono rappresentati graficamente come celle con crocette, indicando che sono riservati e non possono essere utilizzati per nuovi pazienti.
##### Struttura del calendario e parametri di pianificazione
Per l’orizzonte settimanale, si considerano sei giorni lavorativi (lunedì-sabato), con ogni giorno diviso in dieci slot temporali, per un totale di 60 slot settimanali. I pazienti in ciclo sono divisi in due categorie:
- **Pazienti Vecchi (RTPL)**: già in trattamento, con una media di cinque sedute settimanali. Sono identificati con le notazioni $P_1, P_2, \dots, P_6$,e si suppone che abbiamo priorità clinica uniforme per semplicità
- **Pazienti Nuovi (Lista $J$)**: cinque pazienti in lista d'attesa, anch'essi con cinque sedute settimanali
Questa organizzazione dei parametri consente una gestione flessibile del calendario, offrendo la possibilità di variare il numero di sedute settimanali o la priorità clinica per ogni paziente, con l’obiettivo di adattarsi alle necessità del reparto di radioterapia
###### Esempio di scenario sperimentale e allocazione delle celle
![[Pasted image 20250128234059.png]]
In uno scenario di esempio, le celle disponibili (quelle vuote) rappresentano gli slot non ancora assegnati e quindi potenzialmente utilizzabili per i nuovi pazienti. In questo caso, si osserva che:
- Le celle già occupate sono indicate da crocette, che impediscono di schedulare nuove sedute in quegli slot.
- Il modello organizza le sedute dei pazienti nuovi ($P_1, P_2, P_3$) in base alla disponibilità degli slot rimanenti, schedulando tre dei cinque pazienti della lista d'attesa. 
![[Pasted image 20250128234237.png]]
Nel dettaglio: 
- **Paziente $P_1$**: inizia il ciclo il lunedì, occupando i primi due slot.
- **Paziente $P_2$**: inizia il ciclo il lunedì, negli slot 6 e 7.
- **Paziente $P_3$**: inizia il ciclo lunedì, negli slot 9 e 10.
Gli slot 4 e 5 di tutte le giornate da lunedì a venerdì risultano già bloccati per i pazienti vecchi, limitando le opzioni di inserimento per i nuovi pazienti. Inoltre, molti slot rimangono inutilizzati, in particolare il terzo slot di ogni giorno e diversi slot di sabato. Questo esempio illustra l’importanza di una pianificazione efficiente per sfruttare al massimo gli slot disponibili, pur rispettando i vincoli di continuità e priorità clinica.
###### Effetto della modifica degli slot sul modello base
![[Pasted image 20250128234336.png]]
Modificando leggermente la posizione degli slot bloccati, è possibile migliorare l'efficienza del calendario. Ad esempio, se spostiamo le colonne 4 e 5 di un’unità, occupando gli slot di sabato, riusciamo a liberare lo slot 4 del lunedì per programmare la prima seduta del paziente $P_4$. Questo piccolo cambiamento permette di ottimizzare l'allocazione degli slot, incrementendo l'occupazione complessiva del calendario rispetto lo scneario precedente
###### Allocazione degli slot nel secondo scenario
In un ulteriore scenario, modifichiamo nuovamente la posizione delle celle bloccate, tornando alla configurazione originaria per alcuni slot specifici (come gli slot 1, 6 e 8). In questo caso, riusciamo a schedulare tre pazienti tra i cinque presenti in lista d’attesa. Viene programmato il paziente $P_5$, che ha quattro sedute settimanali da completare, distinguendosi dagli altri pazienti $P_1, P_2, P_3$ con cinque sedute settimanali. 
La nuova condifugrazione permette quindi di allocare le sedute in modo più efficiente
- **Paziente $P_2$**: inizia il lunedì nello slot 1, prosegue il martedì nello slot 7 e continua nello stesso slot nei giorni successivi.
-  **Paziente $P_2$**: inizia martedì e continua fino a sabato, rispettando le cinque sedute necessarie.
-  **Paziente $P_2$**: con quattro sedute, inizia mercoledì e conclude sabato.
Questi scenari mostrano come la struttura delle celle occupate condizioni in modo significativo le prestazioni del modello. Anche con piccoli spostamenti degli slot bloccati, la capacità di inserire nuovi pazienti cambia, dimostrando la sensibilità del modello alla disponibilità di slot.
#### Analisi dell'influenza delle celle occupate
La presenza di celle bloccate dai pazienti in ciclo da settimane precedenti influisce notevolmente sulle prestazioni del modello base. Sebbene gli scenari analizzati siano relativamente semplici, consentono di osservare come le celle riservate ai pazienti vecchi limitino la capacità di programmazione del sistema. Questo effetto dimostra la sensibilità del modello alla configurazione del calendario settimanale, dove la disponibilità di slot influenza la possibilità di soddisfare le richieste dei nuovi pazienti.
Per semplicità, è stato utilizzato un campione ridotto di pazienti, ma in un reparto di radioterapia come quello di Cosenza, con una capacità settimanale media, le liste d’attesa potrebbero includere alcune decine di pazienti. I reparti di riferimento per il territorio sono principalmente a Cosenza e nelle province limitrofe, come Catanzaro e Reggio Calabria, che coprono le esigenze dell’intera regione.
![[Pasted image 20250128234459.png]]
##### Modello esteso: eliminazione delle celle bloccate
Nel modello esteso, i vincoli che bloccano il calendario settimanale per i pazienti vecchi scompaiono. Questo significa che, a differenza del modello base, non esiste più una rigidità nel posizionamento delle celle bloccate per i pazienti in ciclo. Di conseguenza, i tre scenari sopra descritti diventano equivalenti, poiché i pazienti vecchi non occupano slot fissi e possono essere spostati settimana per settimana.
Nel nuovo schema:
- I pazienti nella lista $J$, indicati con le notazioni $P$, sono i pazienti nuovi
- I pazienti vecchi sono rappresentati da numeri semplici
Questa flessibilità permette una maggiore capacità di adattamento del calendario, massimizzando l’efficienza del sistema nel gestire nuovi pazienti senza essere limitati dalle celle già occupate.
##### Gestione dei pazienti vecchi ed ottimizzazione degli slot
![[Pasted image 20250128234659.png]]
Nel modello base, vi sono sei pazienti vecchi che devono continuare a seguire le proprie sedute settimanali, per cui occupano slot specifici nel calendario. In questa configurazione, gli slot bloccati per i pazienti vecchi possono essere spostati, permettendo di inserire nuovi pazienti evidenziati in colore. Così facendo, è possibile schedulare quattro dei cinque nuovi pazienti ($P_1, P_2, P_3, P_4$), ottimizzando l'utilizzo degli slot disponibili senza sovraccarico del sistema. 
Anche con questo aumento di pazienti schedulati, il sabato resta parzialmente libero, poiché è preferibile non iniziare nuovi cicli durante il fine settimana. Questa configurazione dimostra un’efficienza maggiore in termini di massimizzazione del numero di pazienti trattati: in totale vengono trattati dieci pazienti su undici disponibili, con sei pazienti vecchi e quattro nuovi.
#### Influenza della priorità clinica nella scelta dei pazienti
![[Pasted image 20250128234715.png]]
Modificando la priorità clinica per alcuni pazienti, è possibile variare la selezione dei pazienti da inserire. Ad esempio, assegnando una priorità clinica maggiore al paziente $P_5$ rispetto al paziente $P_2$, il sistema privilegerà $P_5$ rispetto $P_2$ nella pianificazione delle sedute. Questo dimostra acnhe come la modifica delle priorità influenzi la scelta dei pazienti, pur mantenendo invariato il numero complessivo di pazienti trattati. 
#### Configurazione del calendario settimanale nei reparti di radioterapia
Generalmente, la struttura del calendario settimanale nei reparti di radioterapia è abbastanza uniforme, con giorni lavorativi che variano da lunedì a sabato o domenica. Tuttavia, vi possono essere variazioni nel numero di slot disponibili per ogni giornata. Per esempio, il calendario settimanale qui esemplificato mantiene una struttura degli slot e delle celle disponibili che potrebbe essere comune a molti reparti.
In reparti con liste d’attesa più ampie (20-30 pazienti), ognuno con caratteristiche specifiche di sedute e priorità, la pianificazione manuale tramite un'agenda cartacea diventa inefficiente. In questo caso, l’utilizzo di un sistema di supporto decisionale automatizzato è essenziale. Tale sistema, basandosi su una lista d’attesa complessa, può massimizzare il numero di pazienti trattati e ottimizzare l’utilizzo degli slot disponibili.
#### Vantaggi del modello esteso per una maggiore complessità della lista d'attesa
L’analisi di scenari sperimentali più semplici ha permesso di comprendere il funzionamento del modello, ma in contesti reali i reparti possono affrontare liste d’attesa di decine di pazienti, con grande variabilità sia nel numero di sedute necessarie sia nelle priorità cliniche. In tali contesti, il modello esteso consente di definire il pattern ottimale per massimizzare le sedute e garantire il pieno utilizzo del calendario.
Con questa flessibilità, il modello permette di adattare la pianificazione alle esigenze del reparto, mantenendo alta l’efficienza nella gestione delle risorse e garantendo un trattamento tempestivo per un maggior numero di pazienti.
# Introduzione alla pianificazione delle attività analitiche del laboratorio
Il laboratorio dispone di due linee analitiche identiche, denominate L1 e L2, ciascuna operativa su due turni giornalieri di 8 ore. Ogni campione di ematologia richiede 0,4 ore di lavorazione, mentre un campione di allergologia necessita di 0,6 ore. Per ogni campione analizzato, il laboratorio sostiene dei costi ma riceve anche un rimborso dalla direzione generale: i costi sono di 1 euro per ematologia e 1,5 euro per allergologia, mentre i rimborsi sono rispettivamente di 6 euro per ematologia e 8 euro per allergologia.
Questa struttura di costi e rimborsi permette di generare un margine netto positivo per ciascun campione, il che rende il progetto economicamente sostenibile. Il laboratorio ha a disposizione un budget annuale di 12.000 euro per coprire i costi di lavorazione.
## Costi fissi di setup per attivazione delle linee analitiche
Attivare le linee analitiche per le due tipologie di analisi comporta dei costi fissi di setup. Attivare il processo per i campioni di ematologia richiede un costo fisso di 150 euro, mentre per l'allergologia il costo di setup è di 200 euro. Questi costi vengono sostenuti solo al momento dell’attivazione e rappresentano una spesa iniziale che si aggiunge ai costi variabili di lavorazione per ogni campione.
## Vincoli operativi nel numero di campioni
Durante la settimana, il laboratorio può processare un numero massimo di campioni pari a 500 per l’ematologia e a 450 per l’allergologia. Questi limiti impongono una soglia operativa che deve essere considerata nella pianificazione delle attività analitiche per non superare la capacità massima settimanale.
## Definizione del modello di ottimizzazione per la pianificazione settimanale
L’obiettivo del laboratorio è massimizzare il profitto settimanale attraverso un modello di ottimizzazione che consenta di determinare il numero ottimale di campioni da analizzare per ciascuna tipologia, ematologia e allergologia. La pianificazione settimanale dovrà stabilire, giorno per giorno, la quantità di campioni da processare in ciascuna linea analitica, tenendo conto dei vincoli di tempo e di budget.
Il modello di ottimizzazione si basa su diversi elementi:
- **Capacità giornaliera delle linee analitiche**: le due linee sono disponibili per 16 ore complessive al giorno (2 turni da 8 ore ciascuno).
- **Tempo di lavorazione per campione**: un campione di ematologia richiede 0,4 ore, mentre uno di allergologia ne richiede 0,6.
- **Costi e rimborsi**: il laboratorio deve sostenere i costi di lavorazione e ottiene rimborsi per ciascun campione analizzato.
- **Costi fissi di attivazione**: per attivare le linee, si devono pagare costi fissi iniziali rispettivamente di 150 euro per ematologia e 200 euro per allergologia.
#### Obiettivo del modello: massimizzazione del profitto settimanale
Considerando le risorse disponibili, il modello dovrà determinare il numero ottimale di campioni di ciascun tipo (ematologia e allergologia) da processare settimanalmente. L’obiettivo è ottenere il massimo profitto possibile, ovvero la differenza tra il rimborso ottenuto per i campioni analizzati e i costi di lavorazione, tenendo conto anche dei costi fissi di setup e dei limiti di capacità settimanale.
Il modello di ottimizzazione rappresenta uno strumento di supporto decisionale essenziale per garantire un utilizzo efficiente delle risorse del laboratorio, in particolare quando il volume di pazienti e le esigenze di analisi sono elevate e variabili. Il sistema consente di pianificare con precisione le attività settimanali e di massimizzare il profitto attraverso una gestione ottimizzata dei campioni.
### Definizione delle quantità di campioni da analizzare
Per la pianificazione settimanale, è necessario stabilire la quantità di campioni biologici da analizzare nelle due categorie: ematologia e allergologia. Definiamo queste quantità con le variabili decisionali:
- $x_e$: numero di campioni di ematologia da analizzare
- $x_a$: numero di campioni di allergologia da analizzare
Entrambe le variabili devono essere non negative ($x_e, x_a \geq 0)$ e, poiché si tratta di campioni, devono essere numeri interi. 
#### Considerazione dei costi fissi di setup
Il laboratorio sostiene un costo di setup una tantum ogni volta che attiva una linea analitica per ciascun tipo di analisi. Questo costo, necessario per avviare i macchinari, è di:
- 150 euro per l’ematologia
- 200 euro per l’allergologia
Poiché i costi di setup sono sostenuti solo se le linee vengono attivate, introdurremo variabili binarie per modellare questa decisione:
- $y_e$: variabile binaria per l'attivazione delle linea di ematologia (1 se attivata, 0 altrimenti)
- $y_a$: variabile binaria per l'attivazione della linea di allergologia (1 se attiva, 0 altrimenti)
#### Formulazione della funzione obiettivo: massimizzare il profitto
L’obiettivo del laboratorio è massimizzare il profitto netto settimanale, calcolato come la differenza tra i ricavi derivati dall'analisi dei campioni e i costi totali (costi di lavorazione e costi di setup). La funzione obiettivo $Z$ è quindi definita come $$Z = (6x_e + 8x_a)-(x_e+1.5x_a)-(150y_e+200y_a)$$Dove: 
- 6 e 8 sono i rimborsi unitari per campione di ematologia e allergologia, rispettivamente
- 1 e 1.5 sono i costi unitari di lavorazione per campione di ematologia e allergologia, rispettivamente
- 150 e 200 sono i costi fissi di setup per l'attivazione delle linee di ematologia e allergologia.
#### Vincoli del modello
1. **Disponibilità di Tempo sulle Linee Analitiche**: Le due linee sono operative per un totale di 16 ore giornaliere (2 turni da 8 ore ciascuno) e questo tempo totale di disponibilità settimanale impone vincoli sulla quantità di campioni processabili.
	- **Tempo per campione**:
	    - Ogni campione di ematologia richiede 0,4 ore.
	    - Ogni campione di allergologia richiede 0,6 ore.
	- **Vincolo di tempo**:$$0.4x_e + 0.6x_a \leq \text{monte ore settimanale disponibile}$$
2. **Vincolo sul Numero Massimo di Campioni**: Vi è un limite massimo al numero di campioni processabili settimanalmente per ciascuna analisi:
	- Fino a **500 campioni** di ematologia.
	- Fino a **450 campioni** di allergologia.
	- **Vincolo sul numero di campioni**:$$x_e \leq 500$$$$x_a \leq 450$$
3. **Attivazione Condizionata dai Costi di Setup**: I costi di setup vengono applicati solo se le linee per una specifica analisi vengono attivate. Questo implica che i campioni di ciascun tipo possono essere analizzati solo se la corrispondente variabile binaria di attivazione è attiva ($y_e = 1$ o $y_a = 1$).
	- **Condizione di attivazione**:$$x_e \gt 0 \Rightarrow y_e = 1$$$$x_a \gt 0 \Rightarrow y_a = 1$$
#### Struttura del modello
 Riassumendo, il modello di ottimizzazione per il laboratorio può essere formulato come segue:
- **Funzione obiettivo**: Massimizzare il profitto $Z$: $$Z = (6x_e + 8x_a)-(x_e+1.5x_a)-(150y_e+200y_a)$$
- **Vincoli**: 
	1. Disponibilità di tempo: $0.4x_e + 0.6x_a \leq \text{monte ore settimanale}$
	2. Numero massimo di campioni: $x_e \leq 500, x_a \leq 450$ 
	3. Condizioni di attivazione: $x_e \gt 0 \Rightarrow y_e = 1; x_a \gt 0 \Rightarrow y_a = 0$ 
Questo modello di ottimizzazione consentirà al laboratorio di pianificare efficientemente le attività settimanali, bilanciando la disponibilità delle linee, i costi e i rimborsi per massimizzare il profitto netto.
#### Strutturazione delle variabili decisionali e definizione dei vincoli
Abbiamo definito le variabili decisionali $x_e$ e $x_a$ come il numero di campioni di ematologia e allergologia da analizzare settimanalmente. Ora, per costruire anche il modello completo, identifichiamo le condizioni e le limitazioni necessarie, che comprendono: 
1. La disponibilità di tempo per le linee analitiche
2. Budget settimanale disponibile per i costi operativi
3. Numero massimo di campioni processabili per ciascun tipo di analisi
Questo schema logico, chiaro e sistematico, ci consente di sviluppare il modello di ottimizzazione e rappresentare tutte le fasi necessarie alla pianificazione
### Calcolo del monte ore complessivo per le linee analitiche
Il laboratorio dispone di due linee analitiche, ognuna operativa su due turni giornalieri di 8 ore, per 7 giorni alla settimana. Pertanto, il totale delle ore settimanali disponibili per le due linee è calcolato come: $$\text{Ore settimanali} = 7 \times 2 \times 8 \times 2 = 224 \text{ ore}$$Questa è la capacità settimanale massima, che rappresenta il limite di tempo disponibile per le attività di analisi.
#### Vincolo di tempo per le linee analitiche
Per ogni campione analizzato, vi è un consumo di tempo specifico:
- **0,4 ore per campione** di ematologia.
- **0,6 ore per campione** di allergologia.
Il vincolo di tempo totale per le due linee analitiche diventa quindi:$$0.4x_e + 0.6x_a \leq 224$$
#### Calcolo del budget settimanale disponibile
Il laboratorio dispone di un budget annuale di 12.000 euro per coprire i costi operativi. Distribuendo equamente questo importo sulle 52 settimane dell'anno, otteniamo il budget settimanale disponibile: $$\text{Budget settimanale} = \frac{12000}{52} \approx 230.77 \text{ euro}$$
#### Vincolo di budget per costi operativi
Ogni campione processato comporta un costo:
- **1 euro per campione** di ematologia.
- **1,5 euro per campione** di allergologia.
Il vincolo di budget diventa quindi: $$x_e + 1.5x_a \leq 230.77$$
#### Vincolo sul numero massimo di campioni
Infine, vi sono limiti settimanali sul numero massimo di campioni processabili per ciascun tipo di analisi:
- **Ematologia**: fino a **500 campioni**.
- **Allergologia**: fino a **350 campioni**.
Questi vincoli sono espressi come: $$x_e \leq 500$$$$x_a \leq 350$$
### Riepilogo del modello di ottimizzazione
Abbiamo quindi il seguente modello di ottimizzazione: 
- **Funzione obiettivo**: Massimizzare il profitto netto $Z$ $$Z = (6x_e + 8x_a)-(x_e+1.5x_a)-(150y_e+200y_a)$$
- **Vincoli**
	1. Vincolo di tempo: $$0.4x_e + 0.6x_a \leq 224$$
	2. Vincolo di budget settimanale $$x_e + 1.5x_a \leq 230.77$$
	3. Vincolo massimo sui campioni $$x_e \leq 500, x_a \leq 350$$
- **Condizioni aggiuntive**:
	- Le variabili $x_e$ e $x_a$ devono essere non negativi e intere
	- $y_e$ e $y_a$ sono variabili binarie che indicano l'attivazione delle linee analitiche
#### Introduzione delle variabili binarie per attivazione delle linee analitiche
È utile aggiungere ulteriori dettagli al modello, simili a quelli utilizzati per la gestione delle emergenze territoriali, per rappresentare in modo corretto i vincoli che entrano in gioco solo quando le linee analitiche vengono effettivamente attivate. Pertanto, inseriamo le variabili binarie $y_e$ e $y_a$ che attivano le linee per ematologia e allergologia
##### Interpretazione delle variabili binarie
Le variabili $y_e$ e $y_a$ indicano se le linee analitiche vengono attivate (1) o meno (0). Questi parametri devono essere inclusi nei vincoli di limitazione per i campioni. 
- $y_e = 1$ implica che la linea di ematologia è attiva, consentendo di processare campioni di ematologia.
- $y_a = 1$ implica che la linea di allergologia è attiva, permettendo il trattamento dei campioni di allergologia.
##### Vincoli aggiuntivi per attivazione delle linee
Se una linea non viene attivata ($y_e = 0$ o $y_a = 0$), il numero di campioni $x_e$ o $x_a$deve essere pari a 0, poichè non è possibile analizzare campioni senza attivare le rispettive linee. Questi vincoli si esprimono come: $$x_e \leq 500y_e$$$$x_a \leq 350y_a$$Questo garantisce che i campioni vengano processati solo se le linee sono effettivamente attivate, evitando l’uso improprio delle risorse.
