# Pianificazione dell'assistenza domiciliare per pazienti con scompenso cardiaco cronico
Un responsabile sanitario di un centro assistenziale deve pianificare e gestire l'assistenza domiciliare per pazienti anziani affetti da scompenso cardiaco cronico. In particolare, si tratta di gestire l'assistenza domiciliare integrata, che viene organizzata per monitorare alcune patologie croniche, come lo scompenso cardiaco. Questo tipo di assistenza prevede un piano di monitoraggio continuo di parametri vitali, indispensabili per la gestione della condizione clinica del paziente.
## Monitoraggio dei parametri vitali
I parametri vitali tipicamente monitorati includono:
- Pressione arteriosa
- Frequenza cardiaca
- Frequenza respiratoria
- Saturazione di ossigeno
- Temperatura corporea
Questi parametri possono essere misurati facilmente utilizzando dispositivi ormai diffusi. Il piano di monitoraggio prevede che personale specializzato, spesso un'équipe infermieristica, si rechi periodicamente a casa del paziente per effettuare tali misurazioni. Di recente, alcuni di questi monitoraggi possono essere eseguiti anche attraverso strumenti di telemedicina, riducendo il numero di visite fisiche necessarie.
## Requisiti del programma di assistenza
Per garantire l'efficacia del programma di cura, è necessario monitorare almeno 60 pazienti femmine ogni settimana. Il costo operativo stimato per il monitoraggio di un paziente varia a seconda dell’orario:
- **1,50 €** se il monitoraggio viene effettuato al mattino
- **1,70 €** se effettuato nel pomeriggio
## Disponibilità dei pazienti
Il piano di monitoraggio deve anche tener conto delle preferenze e della disponibilità dei pazienti:
- **60% delle pazienti femmine** preferisce essere monitorato al mattino, mentre il **40%** nel pomeriggio.
- **35% dei pazienti maschi** preferisce il monitoraggio al mattino, mentre il **65%** nel pomeriggio.
## Disponibilità del personale e vincoli operativi
Un altro vincolo da rispettare è la disponibilità del personale specializzato: almeno il 50% dell'attività complessiva di monitoraggio settimanale deve essere effettuata al mattino. Questo significa che metà dei monitoraggi deve essere pianificata nelle ore mattutine per rispettare i vincoli di disponibilità del personale.
## Modello di ottimizzazione
L’obiettivo del modello di ottimizzazione è pianificare l'attività di monitoraggio settimanale in modo da garantire un controllo efficace dei costi operativi. La pianificazione riguarda l’organizzazione delle visite dell'équipe infermieristica presso l’abitazione del paziente, tenendo conto delle seguenti variabili:
- Quando avviene la seduta di monitoraggio (mattina o pomeriggio)
- Se il paziente è femmina o maschio
L'unità di misura dell'attività di monitoraggio è la seduta stessa, e i costi sono calcolati in base all’orario in cui si svolge (mattina o pomeriggio). I vincoli operativi impongono che metà dell’attività complessiva si svolga al mattino, per garantire la disponibilità del personale.
### Vincoli e preferenze dei pazienti
Il piano di ottimizzazione deve tener conto sia dei vincoli, sia delle preferenze dei pazienti. Per esempio, i monitoraggi delle femmine e dei maschi devono rispettare le percentuali di disponibilità per mattina e pomeriggio. Questo significa che il **60% delle femmine** deve essere monitorato al mattino, mentre il **40%** al pomeriggio; per i maschi, il **35%** al mattino e il **65%** al pomeriggio. Anche se tali preferenze non costituiscono vincoli rigidi, rappresentano un modello da seguire per offrire un servizio personalizzato e conforme alle esigenze dei pazienti.
In sintesi, il modello di ottimizzazione deve garantire:
- Il rispetto delle preferenze di orario dei pazienti
- Il rispetto dei vincoli relativi alla disponibilità del personale
- L'efficienza dei costi operativi, ottimizzando la distribuzione delle attività tra mattina e pomeriggio.
### Formulazione matematica del problema
La formulazione matematica del problema può essere espressa attraverso una funzione obiettivo che minimizza i costi operativi totali:$$Minimizza: \ \ \ \ Z = 1.50x_{mattina} + 1.70x_{pomeriggio}$$Soggetta a questi vincoli:$$x_{femmina, mattina} + x_{femmina, pomeriggio} \geq  60 \ (numero \ minimo \ di \ pazienti \ femmine \ monitorate \ a \ settimana)$$$$x_{femmina, mattina} \geq 0.6(x_{femmina, mattina} + x_{femmina, pomeriggio}) \ \ \ \text{preferenza per il monitoraggio mattutino delle femmine}$$$$x_{maschio, mattina} \geq 0.35(x_{maschio, mattina} + x_{maschio, pomeriggio}) \ \ \ \text{preferenza per il monitoraggio mattutino dei maschi}$$$$x_{mattina} \geq 0.5 \cdot (x_{mattina} + x_{pomeriggio}) \quad (\text{almeno il 50\% dei monitoraggi deve essere fatto al mattino})$$In questo modo, è possibile ottenere un piano di monitoraggio settimanale che rispetti i vincoli, ottimizzando al contempo i costi operativi.
### Pianificazione e decisioni operative per l'attività di monitoraggio
Dopo aver considerato le variabili e le preferenze espresse, le decisioni per pianificare l'attività di monitoraggio possono essere articolate in modo più strutturato, tenendo conto delle relazioni tra la disponibilità dei pazienti e le loro preferenze. Le decisioni possono essere sintetizzate così:
- **Pazienti monitorati al mattino**
- **Pazienti monitorati al pomeriggio**
- **Pazienti femmine monitorati**
- **Pazienti maschi monitorati**
Attraverso questa suddivisione, si collegano queste quattro entità rispettando i requisiti precedentemente definiti, assumendo che il vincolo sulle preferenze dei pazienti sia da rispettare.
#### Definizioni delle variabili:
Passando alle variabili, possiamo definire: 
- $Y_m$: numero di pazienti monitorati al mattino
- $Y_p$: numero di pazienti monitorati al pomeriggio
- $X_f$: numero di pazienti femmine monitorati
- $X_m$: numero di pazienti maschi monitorati
Queste variabili rappresentano il numero di sedute di monitoraggio, che devono essere non negative ($X_f, X_m, Y_m, Y_p \geq  0$) .
#### Funzioni obiettivo: minimizzazione dei costi totali
L’obiettivo principale è minimizzare i costi totali di monitoraggio. I costi unitari dipendono dall’orario di esecuzione del monitoraggio, e la funzione obiettivo può essere espressa come:$$\text{Minimizza}: Z = 1.50Y_m + 1.70Y_p$$Dove $Y_m$ rappresenta le sedute mattutine e $Y_p$ quelle pomeridiane. 
#### Vincoli del modello
Il modello deve rispettare i seguenti vincoli:
1. **Numero minimo di sedute per le femmine**:  
    Almeno 60 sedute devono essere destinate a pazienti femmine:$$X_f \geq 60$$
2. **Numero minimo di sedute per i maschi**:  
	Almeno 40 sedute devono essere destinate a pazienti maschi:$$X_m \geq 40$$
3. **Ripartizione delle sedute tra mattina e pomeriggio**:
    Almeno il 50% delle sedute complessive deve essere effettuato al mattino:$$Y_m \geq \frac12(Y_m + Y_p)$$
4. **Preferenze orarie delle femmine**:
    Il 60% delle sedute per le femmine deve essere effettuato al mattino, mentre il restante 40% al pomeriggio: $$Y_{f, m} = 0.6X_f, \space Y_{f, p} = 0.4 X_f$$
5. **Preferenze orarie dei maschi**:
    Il 35% delle sedute per i maschi deve essere effettuato al mattino e il 65% al pomeriggio:$$Y_{m, m} = 0.35X_m, \space Y_{m, p} = 0.65 X_m$$
#### Relazione fra mattina, pomeriggio e generi
Le sedute totali effettuate al mattino e al pomeriggio devono rispettare la seguente relazione:
- **Mattina**:  
    Le sedute totali al mattino sono date dalla somma delle sedute femminili e maschili: $$Y_m = Y_{f, m} + Y_{m, m}$$
    
- **Pomeriggio**:  
   Le sedute totali al pomeriggio sono la somma delle sedute femminili e maschili al pomeriggio: $$Y_p = Y_{f, p} + Y_{m, p}$$
# Modello di programmazione lineare per la produzione di farmaci
Adesso passiamo a un altro esempio pratico: la formulazione di un modello di programmazione lineare per la produzione di due farmaci, A e B. Il problema è simile a uno già affrontato, e consiste nel massimizzare il profitto derivante dalla vendita di questi farmaci, tenendo conto delle capacità produttive e dei costi.
## Definizione del problema
- **Capacità delle linee di produzione**:
    - La prima linea ha una capacità di al più 48 ore settimanali, con un costo di **5 € per ora di lavoro**.
    - La seconda linea ha un costo di **6 € per ora di lavoro**.
- **Tempo richiesto per produrre un'unità**:
    - Il farmaco A richiede **2 ore** sulla prima linea e **3 ore** sulla seconda.
    - Il farmaco B richiede **4 ore** sulla prima linea e **2 ore** sulla seconda.
- **Prezzo di vendita**:
    - Il farmaco A viene venduto a **34 €** per unità.
    - Il farmaco B viene venduto a **44 €** per unità.
### Variabili di decisione
Definiamo le seguenti variabili:
- $x_A$: numero di unità di farmaco $A$ prodotte
- $x_B$: numero di unità di farmaco $B$ prodotte
## Funzione obiettivo: massimizzazione del profitto
L'obiettivo è massimizzare il profitto, che è dato dalla differenza tra il ricavo dalla vendita e il costo di produzione. La funzione obiettivo sarà quindi: $$\text{Massimizza}: Z = 34x_A + 44x_B \space - \text{costi operativi}$$
### Vincoli
1. **Capacità della prima linea**:$$2x_A+4x_B \leq 48$$
2. **Capacità della seconda linea**:$$3x_A+2x_B \leq 48$$ 
Questa formulazione rappresenta il classico problema di gestione della produzione con l’obiettivo di massimizzare il profitto rispettando i vincoli di capacità e costi.
### Decisioni di produzione e massimizzazione del profitto
L'obiettivo del problema è determinare le quantità di farmaco A e farmaco B da produrre e vendere per massimizzare il profitto. Questo profitto deriva dalla produzione e successiva vendita dei farmaci, considerando i costi di produzione e il prezzo di vendita unitario. Tutte le informazioni necessarie per descrivere il problema, come i prezzi di vendita e i costi di produzione, sono già disponibili.
#### Definizione delle decisioni
Le variabili decisionali principali sono le quantità di farmaco A e farmaco B da produrre e vendere. Definiamo quindi le seguenti variabili:
- $x_A$: quantità di farmaco A prodotto e venduto
- $x_B$: quantità di farmaco B prodotto e venduto
Il compito è decidere quanto produrre di ciascun farmaco tenendo conto delle risorse disponibili e del processo produttivo.
#### Confronto con problemi precedenti
In un problema precedente, avevamo considerato tre farmaci (A, B, C) e la distribuzione delle ore di lavoro tra due linee di produzione. La differenza con l'attuale problema è che, qui, ci concentriamo esclusivamente su due farmaci, e l'obiettivo non è più solo minimizzare i costi, ma massimizzare il profitto.
#### Struttura del processo di produzione
Il processo di produzione coinvolge due linee di produzione (L1 e L2). A differenza del problema precedente, in cui le linee di produzione erano parallele, qui si assume che le due linee siano integrate in un flusso continuo. Questo significa che per produrre un'unità di farmaco A o farmaco B, entrambe le linee di produzione devono essere coinvolte.
### Funzione obiettivo: massimizzazione del profitto
La funzione obiettivo consiste nel massimizzare il profitto, che si ottiene sottraendo i costi di produzione dal ricavo della vendita dei farmaci. Se i prezzi di vendita sono $P_A = 34 \text{euro}$ per il farmaco A e $P_B = 44$ euro per l farmaco B, e i costi di produzione dipendono dalle ore impiegate sulle linee di produzione, la funzione obiettivo può quindi essere espressa come: $$\text{Massimizza}: \space Z = 34x_A+44x_B \space - \text{costi operativi} $$
#### Vincoli del modello
I vincoli principali riguardano la capacità oraria delle linee di produzione:

1. **Capacità della linea L1**:  
    La linea L1 può lavorare fino a 60 ore settimanali. La produzione di un'unità di farmaco A richiede 2 ore su L1, mentre la produzione di un'unità di farmaco B richiede 4 ore. Il vincolo diventa:$$2x_A + 4x_B \leq 60$$
2. **Capacità della linea L2**:  
   La linea L2 può lavorare fino a 48 ore settimanali. La produzione di un'unità di farmaco A richiede 3 ore su L2, mentre la produzione di un'unità di farmaco B richiede 2 ore. Il vincolo diventa:$$3x_A + 2x_B \leq 48$$
#### Quantità prodotte su entrambe le linee
Anche se il problema attuale non richiede necessariamente una distinzione tra le quantità prodotte sulle due linee, possiamo comunque esprimere la produzione totale di ciascun farmaco come somma delle unità prodotte su L1 e L2: $$x_A = x_{A1} + x_{A2}, \space \space \space x_B = x_{B1} + x_{B2}$$Tuttavia, la formulazione complessiva si basa sulla considerazione che la produzione avviene simultaneamente su entrambe le linee, rispettando i limiti orari di ciascuna.
#### Determinazione della funzione obiettivo e vincoli
Una volta determinati i vincoli, possiamo formulare il problema completo. La funzione obiettivo rappresenta il ricavo netto, e i vincoli definiscono i limiti della capacità produttiva. Il problema si risolve massimizzando il profitto con le risorse limitate dalle capacità orarie di L1 e L2.
#### Processo di produzione per farmaci A e B
Nel processo di produzione descritto, per completare la produzione di una singola unità di farmaco B, sono necessarie 2 ore sulla linea L2, e allo stesso tempo la produzione coinvolge entrambe le linee di produzione. Questo differenzia il problema attuale da quello precedente, in cui il processo poteva essere completato su una singola linea. Qui, invece, è necessario l'ausilio di entrambe le linee, rendendo l'integrazione tra le due fondamentale per il completamento del ciclo produttivo.
#### Assunzione del coinvolgimento fra le due linee
La produzione di farmaci A e B richiede l'integrazione delle linee di produzione, con ciascuna linea che contribuisce a una parte del processo. Questo comporta che la quantità totale di A e B prodotta deve essere calcolata come somma della produzione effettuata su entrambe le linee.
Definiamo le variabili: 
- $x_A$: quantità totale di farmaco A prodotta e venduta
- $x_B$: quantità totale di farmaco B prodotta e venduta
Possiamo poi introdurre le variabili che indicano le quantità prodotte su ciascuna linea::
- $x_{A1}, x_{A2}$: quantità di A prodotta rispettivamente su L1 e L2
- $x_{B1}, x_{B2}$: quantità di B prodotta su L1 e L2. 
#### Funzione obiettivo: massimizzazione del profillo
L'obiettivo è massimizzare il profitto netto, che è dato dalla differenza tra il ricavo delle vendite e i costi di produzione. I prezzi di vendita sono $P_A = 34$ euro per il farmaco A e $P_B = 44$ euro per il farmaco B. Il ricavo totale sarà quindi: $$\text{Ricavo} = 34x_A + 44x_B$$I costi di produzione dipendono dal tempo impiegato su ciascuna linea. Il costo orario per la linea L1 è di 5 euro, mentre per L2 è di 6 euro. Per produrre un'unità di A, servono 2 ore su L1 e 3 ore su L2. Per produrre un'unità di B, servono 4 ore su L1 e 2 ore su L2. I costi di produzione saranno:$$\text {Costo su L1} = 5(2x_A+4x_B)$$$$\text{Costo su L2} = 6(3x_A + 2x_B)$$La funzione obiettivo da massimizzare sarà quindi$$\text{Massimizza}: \space Z = 34x_A + 44x_B -  5(2x_A+4x_B) - 6(3x_A + 2x_B)$$
#### Vincoli del modello
I vincoli principali sono relativi alla capacità oraria delle linee di produzione:
1. **Capacità della linea L1**: La linea L1 può lavorare al massimo 60 ore settimanali. Il vincolo si esprime come:$$2x_A + 4x_B \leq 60$$
2. **Capacità della linea L2**: La linea L2 può lavorare al massimo 48 ore settimanali. Il vincolo sarà:$$3x_A + 2x_B \leq 48$$
# Problema articolato: produzione di farmaci con componenti chimici
In un problema più complesso, una casa farmaceutica deve lanciare un nuovo farmaco omeopatico. Il processo di produzione è suddiviso in due fasi, chiamate fase A e fase B. Durante queste fasi vengono utilizzate due componenti chimici di base, C1 e C2.
- **Fase A**: consente di convertire 1 unità di C1 e 2 unità di C2 in 3 ml di farmaco.
- **Fase B**: consente di convertire 2 unità di C1 e 3 unità di C2 in 5 ml di farmaco.
## Descrizione del processo di produzione
Il processo è caratterizzato da un ingresso (componenti chimici C1 e C2) e un'uscita (il farmaco prodotto). Ogni fase di produzione utilizza una combinazione di questi componenti per ottenere una quantità definita di prodotto finito.
Questo tipo di problema può essere modellato come un sistema di equazioni che rappresentano il bilancio tra le quantità in ingresso (componenti chimici) e le quantità in uscita (farmaco prodotto). Per esempio, una possibile relazione tra l’ingresso di C1 e C2 e la quantità di farmaco prodotto può essere formulata come:$$\text{Farmaco prodotto (ml)} = f(C1, C2)$$
### Processo di produzione e vendita del farmaco: fasi A e B
Nella produzione del farmaco, il processo si articola in due fasi principali:
- **Fase A**: Richiede 1 unità di componente chimico C1 e 2 unità di C2. Il risultato di questa fase è una quantità di farmaco prodotto.
- **Fase B**: Richiede 2 unità di componente chimico C1 e 3 unità di C2, e produce 5 ml di farmaco.
#### Relazioni ingresso ed uscita
Questo tipo di produzione può essere interpretato come un processo in cui le materie prime (C1 e C2) vengono inserite in un "sistema", che le elabora e le trasforma in un prodotto finale (il farmaco). Ogni fase ha una relazione tra ciò che entra (le materie prime) e ciò che esce (il farmaco).
### Costi delle materie prime
L'azienda spende rispettivamente 3 euro per ogni unità di componente C1 e 2 euro per ogni unità di componente C2. Quindi, i componenti chimici C1 e C2 rappresentano le materie prime necessarie alla produzione del farmaco. Tuttavia, ci sono delle limitazioni:
- **Massimo 20 unità di C1** possono essere acquistate ogni settimana.
- **Massimo 35 unità di C2** possono essere acquistate ogni settimana.
Questi limiti impongono un vincolo sulle risorse disponibili per la produzione, influenzando la quantità massima di farmaco che l'azienda può produrre in un dato orizzonte temporale (una settimana).
### Strategia di marketing: pubblicità televisiva
Per incentivare le vendite del farmaco, l'azienda ha deciso di avviare una campagna pubblicitaria televisiva. Il costo per ogni minuto di pubblicità è di **15 euro**. L'azienda ha stimato che, per ogni minuto di campagna pubblicitaria, si ottiene un **incremento di vendite pari a 8 ml** di farmaco. Tuttavia, la campagna pubblicitaria può durare al massimo 30 minuti a settimana.
### Politica di massimizzazione del profitto
L'obiettivo dell'azienda è massimizzare il profitto complessivo. Il profitto si ottiene dalla differenza tra ricavi e costi. Vediamo come calcolare entrambi.
- **Ricavi**: Ogni millilitro di farmaco venduto genera un ricavo di 5 euro. Quindi, il ricavo totale può essere espresso come:$$\text{Ricavo} = 5Q$$Dove Q rappresenta la quantità totale di farmaco venduta in ml. 
- **Costi**: I costi complessivi includono sia il costo delle materie prime, sia il costo della pubblicità. Questi costi possono essere suddivisi come segue:
	- **Costi delle materie prime**: L'azienda spende 3 euro per ogni unità di C1 e 2 euro per ogni unità di C2.
	- **Costi della pubblicità**: L'azienda spende 15 euro per ogni minuto di pubblicità.
Il costo totale delle materie prime sarà quindi: $$\text{Costo materie prime } = 3C_1+2C_2$$e il costo della pubblicità sarà: $$\text{Costo pubblicità} = 15t$$dove $t$ è il numero di minuti di pubblicità utilizzati (con $t \leq 30$)
### Funzione obiettivo
La funzione obiettivo è massimizzare il profitto, che si ottiene sottraendo i costi totali dai ricavi totali
Inserendo quindi le espressioni dei ricavi e dei costi, possiamo ottenere:$$\text{Profitto} = 5Q - (3C_1 + 2C_2 + 15t)$$
#### Vincoli 
I vincoli del problema sono dati dalle quantità massime di materie prime che possono essere acquistate ogni settimana:$$C_1 \leq 20, \space \space \space C_2 \leq 35$$
#### Interpretazione del modello
La strategia ottimale dell'azienda prevede di trovare il mix migliore di produzione e pubblicità per massimizzare il profitto, rispettando i vincoli di disponibilità delle materie prime e dei limiti pubblicitari. Ogni minuto di pubblicità aumenta le vendite di 8 ml, quindi il numero totale di ml venduti può essere espresso come: $$Q = 8t$$Dove $t$ è il tempo di pubblicità utilizzato. Assumendo una relazione lineare tra il tempo di pubblicità e l'incremento di vendite, ogni minuto aggiuntivo di pubblicità produce un incremento di 8 ml di farmaco venduto.
### Politica di produzione e pubblicità
La strategia da intraprendere per massimizzare il profitto si basa su due decisioni principali:
1. **Quantità di farmaco da produrre e vendere**: determinata dalla realizzazione delle fasi di produzione.
2. **Numero di minuti di pubblicità da utilizzare**: in quanto ogni minuto di pubblicità incrementa le vendite.
#### Decisioni di produzione e pubblicità
Definiamo quindi le variabili decisionali: 
- $x_p$: numero di minuti di pubblicità, che può essere un valore continuo (non necessariamente intero)
- $x_A$: numero di fasi di produzione di A
- $x_B$: numero di fasi di produzione di B
Ogni minuto di pubblicità costa 15 euro e genera un incremento delle vendite di 8 ml per minuto. Quindi, il costo legato alla pubblicità è:$$\text{Costo Pubblicità} = 15x_p$$Il ricavo generato dalla pubblicità, basato sull'incremento delle vendite di 8 ml per minuto e sul prezzo di 5 euro per ml di farmaco venduto, sarà:$$\text{Ricavo pubblicità} = 40x_p$$
#### Processo di produzione: fasi A e B
Le fasi di produzione sono caratterizzate dall'uso dei componenti chimici C1 e C2. Ogni fase consuma una quantità specifica di componenti e produce una determinata quantità di farmaco. La relazione è proporzionale: se si attiva una fase più volte, si consumano più risorse e si produce più farmaco.
- **Fase A**: Consuma 1 unità di C1 e 2 unità di C2, producendo 3 ml di farmaco.
- **Fase B**: Consuma 2 unità di C1 e 3 unità di C2, producendo 5 ml di farmaco.
Le decisioni relative a quante volte attivare le fasi A e B determinano la quantità totale di farmaco prodotto.
#### Vincoli di utilizzo dei componenti chimici
L'azienda ha a disposizione un massimo di:
- **20 unità di C1** settimanalmente.
- **35 unità di C2** settimanalmente.
Questi vincoli devono essere rispettati nel processo di produzione.
Per C1, il consumo settimanale è dato da:$$C_1: \space x_A +2x_b \leq 20$$
Per C2, il consumo settimanale è: $$C_2: \space \space 2x_A +3x_B \leq 35$$
#### Funzione obiettivo: massimizzazione del profitto
La funzione obiettivo del problema è massimizzare il profitto, che è dato dalla differenza tra i ricavi e i costi.
- **Ricavi**: Il ricavo proviene dalla vendita del farmaco e dall'incremento di vendite generato dalla pubblicità. Per ogni fase A attivata, si producono 3 ml di farmaco, mentre per ogni fase B si producono 5 ml. Inoltre, per ogni minuto di pubblicità si vendono ulteriori 8 ml di farmaco. Il ricavo totale sarà quindi:$$\text{Ricavi} = 5(3x_A+5x_B+8x_P)$$
- **Costi**: I costi sono legati all'acquisto dei componenti chimici e al costo della pubblicità. Il componente C1 costa 3 euro per unità e C2 costa 2 euro per unità. I costi totali saranno:$$\text{Costi} = 3(x_A +2x_B)+ 2(2x_A + 3x_B) + 15x_P$$
##### Fuznione obiettivo espressa:
La funzione obiettivo da massimizzare sarà quindi: $$\text{Profitto} = 5(3x_A+5x_B+8x_P) - [3(x_A +2x_B)+ 2(2x_A + 3x_B) + 15x_P]$$Che si riduce in $$\text {Profitto} = 8x_A + 13x_B + 25x_P$$
##### Vincoli finali
1. **Vincolo di C1**: $$x_A + 2x_B \leq 20$$
2. **Vincolo di C2**: $$2x_A + 3x_B \leq 35$$
3. **Vincolo sulla pubblicità**: $$x_P \leq 30$$
4. **Non negatività**: $$x_A, x_B, x_P \geq 0$$e, dato che le fasi A e B devono essere intere, anche le variabili derivanti lo devono essere. 
# Produzione di farmaci in reparti R1 e R2
L'azienda produce due tipi di farmaci chemioterapici per pazienti oncologici, utilizzando due reparti di produzione, **R1** e **R2**. La capacità produttiva giornaliera di ciascun reparto varia a seconda che il reparto sia utilizzato per produrre farmaco **A** o farmaco **B**.
- **Reparto R1**:
    - Se dedicato esclusivamente alla produzione di farmaco **A**, produce fino a **400 unità** al giorno.
    - Se dedicato esclusivamente alla produzione di farmaco **B**, produce fino a **800 unità** al giorno.
- **Reparto R2**:
    - Se dedicato esclusivamente alla produzione di farmaco **A**, produce fino a **1500 unità** al giorno.
    - Se dedicato esclusivamente alla produzione di farmaco **B**, produce fino a **1200 unità** al giorno
L'obiettivo dell'azienda è garantire la produzione di almeno **100 unità** giornaliere di farmaco **A**.
## Definizione delle variabili decisionali
Le variabili decisionali principali sono le quantità di farmaco **A** e **B** prodotte e vendute:
- $x_A$: quantità di farmaco A prodotta
- $x_B$: quantità di farmaco B prodotta
## Funzione obiettivo: massimizzazione del profitto
Il profitto è dato da $$\text{Profitto} = 3x_A + 5x_B$$dove 3 euro è il profitto per ogni unità di farmaco A venduta, e 5 euro per ogni unità di farmaco B venduta
### Vincoli di capacità dei reparti
I vincoli relativi alla capacità produttiva dei reparti sono i seguenti:
- **Reparto R1**:
    - Se il reparto è utilizzato esclusivamente per **A**:$$x_A \leq 400$$
    - Se è utilizzato esclusivamente per B:$$x_B \leq 800$$
- **Reparto R2**:
	- Se il reparto è utilizzato esclusivamente per **A**:$$x_A\leq 1500$$
	- Se è utilizzato esclusivamente B: $$x_B\leq 1200$$
In aggiunta, il reparto deve garantire la produzione di almeno 100 unità di farmaco **A**:$$x_A \geq 100$$
#### Riflessione sulla capacità produttiva del reparto
La "torta" utilizzata come metafora rappresenta la **capacità produttiva complessiva** del reparto, che può essere suddivisa tra la produzione dei due farmaci, **A** e **B**. Pensiamo alla capacità totale come una torta che viene distribuita tra la produzione di A e di B. Ci sono due estremi:
1. Se il reparto produce **solo A**, la torta è interamente dedicata a **400 unità di A**.
2. Se il reparto produce **solo B**, la torta è interamente dedicata a **800 unità di B**
#### Capacità produttiva del reparto R1
La "torta" rappresenta la **capacità produttiva del reparto R1**. Se il reparto è completamente dedicato alla produzione di A, produce al massimo 400 unità. Se invece è interamente dedicato a B, produce 800 unità. Tuttavia, esistono situazioni **intermedie** in cui il reparto produce **sia A che B**.
Questa relazione si può esprimere così:$$x_A + x_B \leq 800$$
dove $x_A$ rappresenta le unità di A prodotte, e $x_B$ rappresenta le unità di B prodotte. Se $x_B = 0$, allora $x_A$ può arrivare fino a 400. Se invece $x_A = 0$, $x_B$ può arrivare fino a 800. 
#### Situazioni intermedie
Le quantità prodotte di A e B possono variare tra questi due estremi. Esistono quindi casi intermedi in cui il reparto produce sia **A che B**, ma sempre rispettando il vincolo della capacità totale del reparto. Se $x_B = 0$, allora $x_A$ può essere massimo 400, ma se entrambi i farmaci sono prodotti, la somma delle loro produzioni non può superare le 800 unità totali. 
In formule, possiamo dire che $$x_A + x_B \leq 800$$
#### Estensione al reparto R2
Lo stesso ragionamento si applica al **reparto R2**, che ha una capacità produttiva diversa:
- Se il reparto produce solo **A**, può produrre fino a **1500 unità**.
- Se produce solo **B**, può produrre fino a **1200 unità**.
Anche in questo caso, possiamo esprimere il vincolo di capacità con la seguente relazione: $$x_A + x_B \leq 1500$$In situazioni intermedie, il reparto può produrre combinazioni di A e B, ma senza superare il limite totale di capacità.
#### Funzione obiettivo e vincoli
Il compito dell'azienda è quindi massimizzare il profitto prodotto dalla vendita di A e B, rispettando i vincoli di capacità nei reparti. La funzione obiettivo sarà: $$\text{Profitto} = 3x_A + 5x_B$$con i vincoli relativi ai reparti: $$x_A + x_B \leq 800 \text{(Reparto R1)}$$$$x_A + x_B \leq 1500 \text{(Reparto R2)}$$E la condizione aggiuntiva che deve essere prodotta almeno 100 unità di A:
$$x_A \geq 100$$
