# Differenza fra segnali analogici, digitali, discreti e binari
Un **segnale analogico** è un segnale continuo che varia in modo proporzionale rispetto a una grandezza fisica, come il tempo o la distanza. Al contrario, un **segnale digitale** è discreto, rappresentato da valori distinti in forma numerica. I **segnali discreti** sono definiti solo in determinati istanti temporali, mentre i **segnali binari** possono assumere solo due valori (ad esempio, 0 e 1).
Elaborare segnali in formato digitale è spesso preferito per la precisione e l'affidabilità, poiché consente di rappresentare i dati in una forma meno sensibile al rumore.
## Rappresentazione in frequenza di un segnale
La rappresentazione in frequenza di un segnale è un aspetto fondamentale nello studio dei sistemi elettronici. Nella progettazione elettronica si analizzano architetture generali rappresentate con diagrammi a blocchi. Per rispondere a domande sulle architetture generali, è necessario comprendere questi diagrammi e applicarli correttamente.
## Sensori e caratteristiche associati
### Definizione e classificazione
I **sensori** sono dispositivi che rilevano grandezze fisiche trasformandole in segnali utilizzabili. Un **traduttore** è un elemento che converte un segnale da una forma all'altra, mentre un **attuatore** trasforma l'energia ricevuta in un'azione meccanica o elettrica. La **classificazione** dei sensori può essere effettuata in base al contatto (a contatto o senza contatto) o al principio di funzionamento.
### Catena sensore-elettronica-attuatore
La catena comprende il sensore, l'elettronica di controllo e l'attuatore. Per comprendere le caratteristiche di un sensore, occorre analizzare parametri come sensibilità, risoluzione, offset, linearità, accuratezza e precisione.
### Formule e applicazioni: partitore di tensione
#### Formula del partitore di tensione
Per interfacciare un sensore resistivo si utilizza il partitore di tensione. La tensione di uscita $V_{out}$ è data da: $$V_{out} = V_{in} \cdot \frac{R_x}{R_1 + R_x}$$Dove $V_{in}$ è la tensione di ingresso, $R_x$ è la resistenza variabile del sensore e $R_1$ è una resistenza fissa
#### Sensibilità del sistema
La **sensibilità** si ottiene derivando $V_{out}$ rispetto alla variabile $x$ che si intende misurare. Per calcolare la massima sensibilità, si deriva ulteriormente rispetto a $k = \frac 1 {R_0}$ (inverso della resistenza nominale del sensore) e si pone la derivata uguale a zero: $$\frac{\partial S}{\partial k} = 0 \Rightarrow k = \frac 1 x $$
#### Offset
L'**offset** è il valore dell'uscita quando l'ingresso è nullo. Si ottiene ponendo $x = 0$ nella formula di $V_{out}$
## ADC e DAC: convertitori analogico-digitale e digitale-analogico
### Parametri prestazionali
Abbiamo esaminato i parametri che caratterizzano un **ADC (Analog-to-Digital Converter)** e un **DAC (Digital-to-Analog Converter)**. Questi includono la risoluzione, che definisce il numero di livelli discreti rappresentabili, e il rapporto segnale-rumore, influenzato dal processo di quantizzazione.
### Formula di conversione ADC
La conversione da analogico a digitale avviene approssimando il valore analogico al livello discreto più vicino. La formula che esprime la conversione è data da: $$D = \text{floor} \bigg(\frac{V_{in} \cdot 2^n}{V_{ref}}\bigg)$$Dove $D$ è il valore digitale, $n$ il numero di bit del convertitore, $V_{in}$ il segnale di ingresso e $V_{ref}$ la tensione di riferimento. 
### Formula di conversione DAC
Il processo inverso per un **DAC** utilizza: $$V_{out} = \frac{D \cdot V_{ref}}{2^n}$$
### Applicazione e risorse future
Esempi ed esercizi sugli argomenti discussi saranno caricati in una cartella condivisa per consolidare i concetti. Tali risorse includeranno esercitazioni su sensibilità, offset e formule legate ai convertitori, disponibili prima delle vacanze natalizie.
### Caratteristica di un convertitore digitale-analogico (DAC)
Nella figura osservata, si nota la **curva caratteristica** di un convertitore digitale-analogico (DAC). Sull'asse $X$ sono riportati gli ingressi digitali, espressi in formato binario, come ad esempio 00, 01, 10, 11, mentre sull'asse $Y$ compaiono le uscite corrispondenti in formato analogico. Questo DAC è un convertitore a 2 bit con una tensione massima di uscita pari a 4 V. I valori analogici corrispondenti agli ingressi digitali sono 0.5, 1.5, 2.5, 3.5V. 
Questi valori rappresentano i **valori centrali degli intervalli di quantizzazione**, ad esempio 0.5V è il punto medio dell'intervallo fra 0 e 1 V. Tale scelta è fatta per **minimizzare il massimo errore di quantizzazione**, migliorando così la precisione del convertitore. 
#### Struttura e prestazioni dei convertitori ADC
Fino a questo punto, abbiamo analizzato i convertitori analogico-digitali (ADC) e digitali-analogici (DAC) senza approfondire il loro funzionamento strutturale. Oggi ci focalizzeremo sulle principali **architetture degli ADC**, ampiamente utilizzate in commercio.
##### Parametri prestazionali degli ADC
Gli ADC si distinguono in base a tre principali caratteristiche:
1. **Risoluzione**: determina il numero di bit con cui il segnale viene rappresentato.
2. **Velocità di conversione**: misura il tempo richiesto per completare un'operazione di conversione.
3. **Costo**: correlato direttamente alla risoluzione e alla velocità; prestazioni superiori implicano costi più elevati.
Esiste una relazione inversa tra **risoluzione** e **velocità**: maggiore è la risoluzione (più bit), maggiore sarà il tempo necessario per la conversione. Ad esempio, un convertitore a 8 bit può completare una conversione in pochi microsecondi, mentre un convertitore a 12 bit richiederà decine di microsecondi.
##### Prestazioni estreme
I convertitori ADC più veloci sono basati su strutture parallele, come gli **ADC flash**, capaci di campionare fino a 150 milioni di campioni al secondo. Questi convertitori sono utilizzati in applicazioni ad alte prestazioni, dove sono richieste velocità di conversione estremamente elevate.
### Tipologie di ADC: strutture a confronto
#### ADC a rampa (counter-based ADC)
Il primo tipo di ADC che si analizza è **ADC a rampa**. Si esamina quindi la struttura tramite uno schema a blocchi
##### Componenti principali
- **Contatore**: un dispositivo digitale che incrementa la propria uscita partendo da zero. Si tratta di un **contatore up** che avanza progressivamente fino a un valore massimo.
- **DAC (Convertitore Digitale-Analogico)**: converte il valore digitale generato dal contatore in un segnale analogico in uscita.
- **Comparatore**: un dispositivo analogico che confronta il segnale analogico del DAC con il segnale analogico d’ingresso.
##### Funzionamento
1. Il contatore inizia a contare da zero, generando un'uscita digitale crescente.
2. L'uscita digitale viene inviata al DAC, che la converte in un segnale analogico.
3. Il segnale analogico generato dal DAC viene confrontato con il segnale analogico d’ingresso tramite il comparatore.
4. Quando il segnale del DAC e quello d’ingresso coincidono, il contatore si arresta e il valore digitale corrente rappresenta l’uscita del convertitore.
#### Funzionamento del comparatore
Un **comparatore** è un dispositivo elettronico che produce in uscita un valore **alto** o **basso** (0 o 1) in base al confronto tra due segnali di ingresso. Se l'ingresso $U_1$ è maggiore di $U_2$, l'uscita sarà alta; altrimenti, sarà bassa (o viceversa, a seconda del circuito implementato). 
In pratica, il comparatore effettua un confronto tra due segnali di ingresso e indica quale dei due è maggiore. Nel caso del convertitore analogico-digitale (ADC), l'uscita del comparatore viene utilizzata come **segnale di stop** per il contatore.
#### Funzionamento dell'ADC a rampa
##### Schema operativo
L'ADC a rampa funziona sulla base di un contatore digitale, un convertitore digitale-analogico (DAC) e un comparatore. Ecco i passaggi principali:
1. **Azzeramento iniziale**: il contatore viene resettato a 0.
2. **Incremento progressivo**: il contatore inizia a incrementare il suo valore digitale a ogni ciclo.
3. **Conversione digitale-analogica**: l'uscita digitale del contatore viene inviata al DAC, che la converte in un segnale analogico.
4. **Confronto con il segnale d’ingresso**: il segnale analogico generato dal DAC viene confrontato con l’ingresso analogico tramite il comparatore.
5. **Arresto del conteggio**: quando il segnale del DAC diventa **uguale o maggiore** all'ingresso analogico, il comparatore emette un segnale di stop, fermando il contatore.
##### Dettaglio delle operazioni
Il valore digitale del contatore, quando il conteggio si arresta, rappresenta la **conversione digitale** del segnale analogico di ingresso. Questo valore è equivalente al segnale analogico d’ingresso convertito in una rappresentazione digitale.
Nel grafico della procedura:
- Il contatore parte da zero e incrementa il suo valore.
- Parallelamente, l’uscita del DAC aumenta progressivamente.
- Quando l’uscita del DAC raggiunge o supera il valore dell’ingresso analogico, il conteggio si arresta, indicando che la conversione è completata.
##### Analogia con la ricerca di un libro
Un'analogia utile per comprendere il funzionamento del convertitore è paragonarlo alla ricerca di una parola in un libro di 256 pagine (pari a $2^8$, un valore tipico di un ADC a 8 bit):
- Si parte dalla prima pagina e si sfoglia il libro pagina per pagina fino a trovare la parola desiderata.
- Se la parola si trova all'inizio del libro, la ricerca si conclude rapidamente; se invece è sull'ultima pagina, è necessario sfogliare tutte le pagine.
Questa analogia evidenzia la **semplicità** della struttura, ma anche i suoi **limiti di velocità**, poiché ogni ricerca deve partire dalla prima pagina.
### Vantaggi e limiti dell'ADC a rampa
#### Vantaggi
- **Semplicità strutturale**: è composto solo da tre elementi principali: il contatore, il DAC e il comparatore.
- **Costo contenuto**: grazie alla sua implementazione relativamente semplice.
#### Limiti
- **Lentezza**: ogni conversione richiede che il contatore venga azzerato e riparta da zero, con tempi di conversione dell’ordine di millisecondi (molto più lenti rispetto ai microsecondi di altre strutture).
- **Dipendenza dal contatore**: per ogni incremento del contatore, è necessario attendere che il DAC completi la conversione e che il comparatore effettui l’operazione di confronto, rallentando ulteriormente il processo.
## Introduzione all'ADC ad approssimazioni successive (SAR)
Il convertitore **ADC ad approssimazioni successive (SAR)** nasce per superare i limiti di velocità dell’ADC a conteggio. Pur condividendo la presenza di un comparatore e di un DAC per il confronto tra il segnale analogico d’ingresso e l’uscita del convertitore, il SAR sostituisce il contatore con una logica digitale ad approssimazioni successive. Questo permette di migliorare significativamente la velocità della conversione.
### Analogia con la ricerca in un libro
Per comprendere il funzionamento dell’ADC SAR, consideriamo l’analogia con la ricerca di una parola in un libro di 256 pagine ($2^8 = 256$):
- **ADC a conteggio**: si sfogliano le pagine una per una, partendo dalla prima, fino a trovare quella che contiene la parola desiderata. Nel peggiore dei casi, tutte le 256 pagine devono essere esaminate.
- **ADC SAR**: si parte dalla metà del libro, cioè dalla pagina 128, per determinare se la parola si trova nella prima metà (pagine 1-128) o nella seconda metà (pagine 129-256). Una volta individuata la metà corretta, si ripete il processo dimezzando ulteriormente il range, fino a isolare la pagina desiderata.
Questo approccio consente di ridurre drasticamente il numero di tentativi necessari: per 256 pagine servono al massimo $\log_2(256) = 8$ tentativi, rispetto ai 256 dell'ADC a conteggio. 
### Funzionamento dell'ADC SAR
L’ADC SAR segue il principio dell’approssimazione progressiva per identificare il valore digitale equivalente al segnale analogico in ingresso.
#### Schema operativo
- **Blocco di approssimazioni successive**:
    - È una logica digitale che genera iterativamente una sequenza di valori binari, a partire dal bit più significativo (MSB) fino al meno significativo (LSB).
- **DAC (Convertitore Digitale-Analogico)**:
    - Converte i valori binari generati dal blocco SAR in segnali analogici.
- **Comparatore**:
    - Confronta l’uscita analogica del DAC con il segnale analogico di ingresso.
##### Esempio con 3 bit
Supponiamo di avere un ADC SAR a 3 bit:
- Il blocco SAR inizia generando $100$, con il **bit più significativo (MSB)** impostato a 1 e gli altri bit a 0.
- Questo valore binario (100) viene convertito in analogico dal DAC. Se l’uscita analogica del DAC è **inferiore** al segnale analogico d’ingresso, il bit 1 viene mantenuto. Altrimenti, viene posto a 0.
- Il processo prosegue con il bit successivo. Ad esempio:
    - Dopo 100, il blocco SAR genera 110 o 101 a seconda del confronto precedente.
    - Questa sequenza continua fino al calcolo dell’ultimo bit (LSB), completando la conversione.
#### Confronto con ADC a conteggio
##### Velocità
- **ADC a conteggio**: richiede di esaminare ogni possibile valore binario, con un tempo di conversione direttamente proporzionale al valore dell’ingresso analogico.
- **ADC SAR**: riduce il range di ricerca a ogni ciclo, ottenendo tempi di conversione molto più rapidi.
##### Complessità
- L’ADC SAR è più complesso da implementare rispetto all’ADC a conteggio, poiché richiede una logica digitale avanzata per le approssimazioni successive. Tuttavia, questa complessità è giustificata dal miglioramento in termini di prestazioni.
### Vantaggi e limiti dell'ADC SAR
#### Vantaggi
- **Velocità**: tempi di conversione molto più rapidi rispetto all’ADC a conteggio, ideali per applicazioni in tempo reale.
- **Efficienza**: il numero di operazioni richieste cresce solo in modo logaritmico con il numero di bit, anziché linearmente
#### Limiti
- **Maggiore complessità circuitale**: rispetto all’ADC a conteggio, l’ADC SAR richiede una logica digitale più sofisticata.
- **Sensibilità ai segnali**: eventuali rumori o disturbi possono influire sul processo di approssimazione.
### Dettagli del processo ADC ad approssimazioni successive (SAR)
#### Funzionamento dei confronti bit per bit
Il funzionamento dell’ADC ad approssimazioni successive si basa sull’iterazione **bit per bit** per determinare il valore digitale equivalente al segnale analogico d’ingresso. Durante ogni passaggio:
1. **Primo bit (MSB)**: Viene inizialmente impostato il bit più significativo (MSB) a 111 e tutti gli altri a 000. Questo valore digitale viene convertito in analogico dal DAC e confrontato con il segnale analogico d’ingresso:
    - Se l’uscita del DAC è **minore** del segnale d’ingresso, il bit 111 viene mantenuto.
    - Se invece l’uscita del DAC è **maggiore**, il bit viene riportato a 000.
2. **Secondo bit**: Dopo il primo confronto, il secondo bit significativo viene impostato a 111, lasciando gli altri bit successivi a 000. Il processo di confronto si ripete per determinare se mantenere o resettare il bit.
3. **Bit meno significativo (LSB)**: Si procede fino al bit meno significativo (LSB), completando il processo di conversione con un numero di passaggi pari al numero di bit.
##### Analogia con la ricerca di un libro
Riprendendo l’analogia del libro con 256 pagine ($2^8 = 256$):
- Il primo confronto determina se la parola si trova nella prima metà (pagine 1-128) o nella seconda metà (pagine 129-256).
- Se la parola è nella seconda metà, questa viene ulteriormente suddivisa in due sottosezioni: pagine 129-192 e pagine 193-256.
- Il processo continua dimezzando il range fino a individuare la pagina esatta, con un numero massimo di $\log_2(256) = 8$ confronti. 
##### Numero di iterazioni
Per un ADC SAR, il numero di iterazioni richieste è sempre pari al **numero di bit**:
- Con un ADC a **3 bit**, servono 3 passaggi
- Con un ADC a 32 bit, il processo richiede 32 iterazioni. In confronto, un ADC a conteggio richiederebbe fino a $2^{32}$ tentativi nel caso peggiore
### Confronto con ADC a conteggio
#### Vantaggi del SAR
- **Velocità superiore**: L’ADC SAR riduce il tempo di conversione in modo significativo, completando la ricerca in un numero logaritmico di passaggi ($n$, pari al numero di bit), contro il massimo di $2^n$ dell’ADC a conteggio.
- **Scalabilità**: All’aumentare del numero di bit, il divario di velocità tra le due strutture cresce esponenzialmente, rendendo il SAR ancora più vantaggioso
#### Limiti del SAR
1. **Complessità circuitale**: Richiede un blocco logico per gestire l’approssimazione e un DAC rapido e accurato.
2. **Dipendenza dal comparatore e dal DAC**: Prestazioni e precisione dipendono dalla qualità di questi componenti.
##### Tempi di conversione
- Per un ADC a conteggio, i tempi di conversione sono nell’ordine di **millisecondi**, poiché ogni incremento del contatore richiede l’elaborazione di DAC e comparatore.
- Per un ADC SAR, i tempi si riducono a **centinaia di microsecondi** grazie alla riduzione del numero di passaggi necessari.
### Confronto fra ADC a conteggio e ADC ad approssimazioni successive
#### Vantaggi e svantaggi dell'ADC ad approssimazioni successive
L’ADC ad approssimazioni successive offre una velocità nettamente superiore rispetto all’ADC a conteggio, con una differenza di almeno un ordine di grandezza. Tuttavia, questa velocità è accompagnata da una **maggiore complessità implementativa**.
- **Blocco logico ad approssimazioni successive**: A differenza del semplice contatore incrementale dell’ADC a conteggio, questo blocco richiede funzionalità avanzate:
    - Gestione dei bit (impostazione e reset).
    - Ricezione dell’uscita dal comparatore.
    - Controllo progressivo del processo iterativo.
La complessità del blocco logico si traduce in un maggiore costo di progettazione e produzione.
#### Esempio pratico: ADC a 3 bit con range di 0-4V
##### Calcolo degli intervalli di quantizzazione
Consideriamo un ADC a 3 bit con un range di ingresso analogico compreso tra 0 e 4 V. Il numero di intervalli di quantizzazione è: $$2^n = 2^3 =8$$Ogni intervallo ha un'ampiezza pari a: $$\Delta V = \frac{V_{\max}}{2^n} = \frac 4 8 = 0.5V$$Gli **intervalli di quantizzazione sono**:
- 0-0.5V: uscita binaria 000
- 0.5-1V: uscita binaria 001
- 1-1.5V: uscita binaria 010
- 1.5-2V: uscita binaria 011
- 2-2.5V: uscita binaria 100
- 2.5-3V: uscita binaria 101
- 3-3.5V: uscita binaria 110
- 3.5-4V: uscita binaria 111
Supponiamo di voler convertire un segnale analogico di ingresso pari a **3.2 V**. Questo valore rientra nel **penultimo intervallo di quantizzazione** (3.0 – 3.5 V), per cui l’uscita binaria attesa è: $$\text{Uscita binaria} = 110$$
#### Caratteristiche dei DAC negli ADC a conteggio e SAR
##### Differenze nella scelta dei valori di uscita
I due tipi di ADC utilizzano DAC con diverse modalità di associazione tra ingressi binari e intervalli di quantizzazione:
1. **ADC a conteggio**:
    - Il DAC associa il valore binario all’estremo superiore dell’intervallo di quantizzazione.
    - Ad esempio, per 000, l'uscita è 0.5V; per 111, l'uscita è 4.0V
- **ADC** ad approssimazioni successive
	- Il ADC associa il valore binario all'estremo inferiore dell'intervallo di quantizzazione
	- Ad esempio, per 000, l'uscita è 0.0V; per 111, l'uscita è 3.5V
##### Implicazioni sull'architettura
Queste differenze sono cruciali per il corretto funzionamento delle due strutture. L’ADC SAR, in particolare, richiede che il DAC associ i valori binari agli estremi inferiori degli intervalli per garantire la coerenza durante il processo iterativo.
#### Confronto diretto fra le due strutture
##### Tempi di conversione
1. **ADC a conteggio**
	1. Richiede $2^n$ tentativi nel caso peggiore
	2. Per un ADC a 3 bit, servono 8 iterazioni
	3. Per un ADC a 32 bit, si arriva a $2^{32}$ iterazioni, rendendolo impraticabile per alte risoluzioni
2. **ADC SAR**:
	1. Richiede n iterazioni
	2. Per n = 3, sono sufficienti 3 passaggi
	3. Per n = 32, richiede esattamente 32 iterazioni. 
##### Complessità e costo
- L’ADC SAR ha una maggiore complessità circuitale rispetto all’ADC a conteggio, ma i benefici in termini di velocità giustificano il costo aggiuntivo, soprattutto per applicazioni ad alta risoluzione.
#### Funzionamento dell'ADC a conteggio: esempio pratico
##### Caratteristiche del DAC e associazioni
Nell’**ADC a conteggio**, il **DAC interno** associa l’ingresso binario all’**estremo superiore** dell’intervallo di quantizzazione. Per esempio:
- Un ingresso binario 000 corrisponde a un'uscita anlogica pari a 0.5V
- Un ingresso binario 110 corrisponde all'uscita analogica pari a 3.5V
#### Esempio: conversione di un valore analogico di 3.2V
L'obiettivo è convertire un segnale analogico di ingresso 3.2V in un valore binario utilizzando un **ADC a conteggio**. Partiamo con un **contatore a 3 bit**, e vediamo il processo iterativo step-by-step. 
##### Step 1: contatore azzerato (000)
- **Uscita del contatore**: 000 (0 in decimale)
- **Uscita del DAC**: 0.5V (estremo superiore dall'intervallo di quantizzazione)
- **Confronto del comparatore**: $$0.5 V < 3.2V$$
  Risultato: il valore del DAC non supera l'ingresso, quindi si incrementa il contatore. 
##### Step 2: incremento del contatore (001)
Si fa la stessa cosa, continua fino allo step 7, dove il contatore diventa magggiore
##### Step 7: incremento del contatore (110)
- **Uscita del contatore**: 110 (0 in decimale)
- **Uscita del DAC**: 3.5V
- **Confronto del comparatore**: $$3.5 V > 3.2V$$
  Risultato: il comparatore rivela che l'uscita del DAC ha superato l'ingresso. Il contatore si arresta. 
#### Risultato finale
Il valore binario risultante del processo è: $$\text{uscita digitale} = 110$$Questo corrisponde al penultimo intervallo di quantizzazione, associato a un segnale analogico compreso fra 3.0 e 3.5V. Il comparatore emette il segnale di stop, indicando che la conversione è completata. 
#### Confronto fra ADC ad approssimazioni successive (SAR) a ADC a conteggio
L’ADC ad approssimazioni successive segue un processo iterativo per determinare il valore digitale di un segnale analogico d’ingresso. Esso parte dal bit più significativo (MSB) e prosegue verso il meno significativo (LSB), riducendo progressivamente il range di ricerca.
Nel nostro esempio, il valore analogico da convertire è **3.2 V**, che corrisponde al valore binario 110. 
##### Esempio pratico: conversione di 3.2 V con SAR
###### Primo step: impostazioni del MSB
1. **Configurazione iniziale**: la logica SAR imposta il bit più significativo $B_2 = 1$ e gli altri bit $B_1$ e $B_0$ a 0, generando così la stringa 100. 
2. **Conversione del DAC**: per 100, il DAC produce anche un'uscita anlogica pari a 2.0V, che è la metà del range massimo del convertitore 4V. 
3. **Confronto con valore di ingresso**: $$3.2V > 2.0V$$
   Risultato: il bit $B_2$ viene confermato come 1, indicando che il valore si trova nella secconda metà del range. 
###### Secondo step: impostazione del bit intermedio
1. **Configurazione aggiornata**: ora il SAR imposta $B_1 = 1$ mantenendo $B_2 = 1$ e $B_0 = 0$, generando la stringa 110
2. **Conversione del DAC**: per 110, il DAC produce 3.0V 
3. **Confronto con valore di ingresso**: $$3.2V > 3.0V$$
   Risultato: il bit $B_1$ viene confermato come 1, restringendo ulteriormente il range.
###### Terzo step: impostazione del LSB
1. **Configurazione aggiornata**: ora il SAR imposta $B_0 = 1$, generando la stringa 111. 
2. **Conversione del DAC**: per 111, il DAC produce 3.5V
3. **Confronto con il valore d'ingresso** $$3.2V < 3.5V$$
   Risultato: il bit $B_0$ viene riportato a 0, completando così la conversione. 
##### Risultato finale
L'uscita digitale del SAR è: $$\text{Uscita binaria} = 110$$Questa è identica all’uscita ottenuta con l’ADC a conteggio, come giusto che sia. Tuttavia, il SAR ha completato la conversione in **3 step**, rispetto ai **7 step** necessari per l’ADC a conteggio.
#### Confronto delle prestazioni fra SAR e conteggio
##### Vantaggi del SAR
- **Velocità media superiore**: con $n$ bit, il SAR richiede esattamente $n$ iterazioni, mentre l'ADC a conteggio potrebbe richiederne fino a $2^n - 1$
- **Efficienza statistica**: per intervalli medi o superiori di quantizzazione, il SAR è generalmente più veloce
##### Eccezioni in cui il conteggio è più veloce
- Se il valore d’ingresso si trova nel **primo intervallo di quantizzazione**, l’ADC a conteggio richiede solo 1 step, mentre il SAR richiede comunque $n$ step.
- Se il valore d’ingresso si trova nel **secondo intervallo di quantizzazione**, il conteggio è ancora più veloce, con solo 2 step.
#### Analisi statistica della velocità
Consideriamo un ADC con **8 intervalli di quantizzazione** ($2^3$):
- **Caso 1**: Nei primi 2 intervalli, il conteggio è più veloce.
- **Caso 2**: Nel terzo intervallo, entrambi i metodi richiedono 3 step.
- **Caso 3**: Nei successivi 5 intervalli, il SAR è più veloce.
In media, il SAR è statisticamente più rapido per la maggior parte dei valori d’ingresso.
#### Funzionamento dell'ADC ad approssimazioni successive: esempio con 2.7V
Per chiarire ulteriormente il funzionamento dell’**ADC ad approssimazioni successive (SAR)**, analizziamo la conversione di un segnale analogico di ingresso pari a **2.7 V**. Come nell’esempio precedente:
- L’ADC è a **3 bit**, con un range di ingresso massimo di **4 V**.
- Gli **intervalli di quantizzazione** sono $2^3 = 8$, ognuno con un’ampiezza di $\Delta V = 0.5 \, \text{V}$.
##### Esempio pratico: conversione di 2.7V
###### Primo step: impostazione del MSB
- **Configurazione iniziale**: La logica SAR imposta il bit più significativo ($B_2 = 1$) e tutti gli altri bit ($B_1$ e $B_0$) a 0, generando la stringa 100.
- **Conversione del DAC**: Per 100, il DAC produce $2.0 \, \text{V}$, che è il valore intermedio del range.
- **Confronto**: $$2.7V > 2.0V$$Risultato: il bit $B_2$ viene confermato come 1
###### Secondo step: impostazione del bit intermedio
- **Configurazione aggiornata**: ora il SAR imposta $B_1 = 1$, mantenendo $B_2 = 1$ e $B_0 = 0$, generando la stringa 110
- **Conversione del DAC**: per 110, il DAC produce 3.0V
- **Confronto**: $$2.7V < 3.0V$$Risultato: il bit $B_1$ viene riportato a 0.
###### Terzo step: impostazione del LSB
- **Configurazione aggiornata**: ora il SAR imposta $B_0 = 1$, mantenendo $B_2 = 1$ e $B_1 = 0$, generando la stringa 101. 
- **Conversione del DAC**: Per 101, il DAC produce 2.5V
- **Confronto**: $$2.7V > 2.5V$$Risultato: il bit $B_0$ viene confermato 1. 
##### Risultato finale
L'uscita binaria del SAR è: $$\text{Uscita digitale} = 101$$Verificando sulla caratteristica ingresso-uscita, il valore 2.7V rientra nell'intervallo di quantizzazione $2.5V \leq V_{in} < 3.0V$, che corrisponde alla stringa 101. 
#### Confronto con ADC a conteggio
- **SAR**:
    - Ha completato la conversione in **3 step**.
- **ADC a Conteggio**:
    - Per convertire 2.7V richiede 6 step, un passo in meno rispetto al caso con 3.2V
#### Considerazioni sulle prestazioni
- **Velocità statistica del SAR**: Il SAR è mediamente più veloce rispetto all’ADC a conteggio, riducendo il numero di step necessari, specialmente per valori negli intervalli medi e superiori di quantizzazione.
- **Eccezioni di velocità**: Per valori di ingresso molto bassi (primi due intervalli di quantizzazione), l’ADC a conteggio potrebbe risultare più veloce.
- **Statistiche su 8 intervalli**:
    - Per i primi 2 intervalli: il conteggio è più veloce.
    - Per il terzo intervallo: entrambi richiedono lo stesso numero di step.
    - Per gli altri 5 intervalli: il SAR è più rapido.
### Convertitore ADC parallelo (flash)
Il **convertitore ADC parallelo**, noto anche come **flash ADC**, è il più veloce tra le strutture ADC grazie alla sua capacità di eseguire operazioni in parallelo. Mentre gli ADC a conteggio e ad approssimazioni successive effettuano i confronti in modo sequenziale, il flash ADC utilizza un **set di comparatori** che lavorano simultaneamente. Questa architettura consente una velocità di conversione estremamente elevata.
#### Struttura del Flash ADC
##### Comparatori in parallelo
Nel flash ADC, un gruppo di comparatori lavora parallelamente per confrontare il valore analogico di ingresso con **valori di soglia** predeterminati, ciascuno corrispondente a un intervallo di quantizzazione. Ogni comparatore produce un’uscita in base al confronto tra:
- Il valore analogico di ingresso.
- Una tensione di soglia ($V_{th}$) associata al rispettivo intervallo
##### Generazione delle soglie
Le tensioni di soglia sono generate da una rete di resistori collegati in serie alla tensione di riferimento ($V_{ref}$). Ai nodi intermedi della rete resistiva si ottengono anche differenti valori di tensione, che corrispondono così agli estremi superiori degli intervalli di quantizzazione. AD esempio: 
- Nodo 1: $V_{th1}$
- Nodo 2: $V_{th2}$
- Nodo 3: $V_{th3}$ e così via. 
Ogni nodo è collegato a un comparatore che confronta il valore analogico di ingresso con la rispettiva tensione di soglia.
#### Funzionamento del flash ADC
##### Processo di conversione
1. **Ingresso analogico**: Il valore analogico da convertire viene inviato simultaneamente a tutti i comparatori.
2. **Confronto parallelo**: Ogni comparatore confronta il valore di ingresso con la propria tensione di soglia (VthV_{\text{th}}Vth​).
3. **Produzione delle uscite**: Ogni comparatore produce un’uscita digitale (alta o bassa) in base al risultato del confronto.
4. **Blocco logico combinatorio**: Le uscite dei comparatori vengono elaborate da un blocco logico digitale per generare la parola binaria corrispondente al valore analogico di ingresso.
##### Esempio con un ADC a 2 bit
Consideriamo un flash ADC con un range di ingresso massimo di 4V e 2bit di risoluzione:
- Intervalli di quantizzazione $2^2 = 4$
- Ampiezza di ciascun intervallo: $$\Delta V = \frac{V_{ref}}{2^n} = \frac{4V} 4 = 1V$$
- Valori di soglia: $V_{th1} = 1V, V_{th2}, V_{th3} = 3V$
Un segnale di ingresso pari a 2.7V:
1. I comparatori relativi a $V_{th1}$ e $V_{th2}$ producono un'uscita alta (1)
2. Il comparatore relativo a $V_{th3}$ produce un'uscita bassa (0)
3. Il blocco logico elabora queste uscite per fornire la parola binaria corrispondente: 11 (decimale: 3)
#### Prestazioni del flash ADC
##### Vantaggi
1. **Velocità di conversione**:
	1. La conversione avviene in un unico step, perchè i comparatori lavorano simultaneamente
	2. Frequenze operative fino a $150 \text{Msamples/s}$, con tempi di conversione dell'ordine di 6.7 $\text{ns(1/150Mhz)}$
	3. Questo rappresenta una differenza di oltre due ordini di grandezza rispetto agli ADC a conteggio o SAR
2. **Ideale per applicazioni ad alta velocità**:
	1. Sistemi di acquisizione dati ad alta frequenza
	2. Radar, comunicazioni e oscilloscopi digitali 
##### Svantaggi
1. **Maggiore complessità**: 
	1. Richiede $2^n - 1$ comparatori per un ADC a $n$ bit. AD esempio, un ADC a 8 bit necessiterebbe di 255 cmoparatori
2. **Costo elevato**:
	1. La complessità della rete resistiva e del blocco logico incrementa il costo complessivo
3. **Consumo energetico**
	1. Lavorando in parallelo, i comparatori aumentano il consumo energetico rispetto le altre strutture. 
#### Confronto con altri ADC
| **Caratteristica**        | **Flash ADC** | **SAR ADC**           | **ADC a Conteggio** |
| ------------------------- | ------------- | --------------------- | ------------------- |
| **Velocità**              | Molto elevata | Moderata              | Bassa               |
| **Numero di comparatori** | $2^{n - 1}$   | 1                     | 1                   |
| **Costo**                 | Alto          | Moderato              | Basso               |
| **Consumo energetico**    | Elevato       | Moderato              | Basso               |
| **Applicazioni ideali**   | Alta velocità | Applicazioni generali | Applicazioni lente  |
#### ADC Flash a 2 bit: struttura e funzionamento
Un ADC a flash a 2 bit utilizza $2^n - 1$ comparatori, dove $n$ rappresenta il numero di bit. Per $n = 2$, questo implica 3 comparatori. La caratteristica distintiva di questa architettura è la capacità di eseguire conversioni in parallelo, garantendo la massima velocità di operazione. 
##### Caratteristica ingresso-uscita
Con un ADC a 2 bit e un range massimo di ingresso pari a 4V: 
- Numero di intervalli di quantizzazione: $2^2 = 4$
- Ampiezza di ciascun intervallo: $$\Delta V = \frac{V_{max}}{2^n} = \frac {4V} 4 = 1V$$
Gli intervalli sono i seguenti: 
1. 0 - 1V: uscita 00
2. 1 - 2V: uscita 01
3. 2 - 3V: uscita 10
4. 3 - 4V: uscita 11
#### Struttura dell'ADC flash
##### Comparatori a soglie
Il convertitore utilizza 3 comparatori per confrontare il valore di ingresso con le tensioni di soglia corrispondenti agli estremi superiori degli intervalli di quantizzazione:
- $V_{th1} = 1V$: prima soglia
- $V_{th2} = 2V$: seconda soglia
- $V_{th3} = 3V$: terza soglia
Ogni comparatore produce un'uscita binaria:
- 1, se il valore di ingresso è maggiore della soglia ($V_{in} > V_{th}$)
- 0, se il valore di ingresso è minore o uguale alla soglia ($V_{in} \leq V_{th}$)
Le uscite dei comparatori vengono combinate da un blocco logico per generare i bit di uscita $B_1$ e $B_0$
##### Determinazione dei bit di uscita
1. **Bit più significativo $B_1$**:
	1. $B_1 = 1$, se $V_{in} > 2V$ (valore centrale del range di ingresso)
	2. $B_1 = 0$, se $V_{in} \leq 2V$
	3. L'uscita dle secondo comparatore ($O_2$) fornisce direttamente $B_1$
2. **Bit meno significativo** ($B_0$)
	1. $B_0$ dipende sia dall'uscita del primo comparatore ($O_1$) che dal valore $B_1$
	2. $B_0$ è determinato dal blocco logico che combina le uscite dei comparatori in base alle soglie. 
##### Funzionamento dei comparatori
1. **Comparatore 1** ($O_1$):
	1. $O_1 = 1$, se $V_{in} > 1$V
	2. $O_1 = 0$, se $V_{in} \leq 1$V
2. **Comparatore 2** ($O_2$):
	1. $O_2 = 1$, se $V_{in} > 2$V
	2. $O_2 = 0$, se $V_{in} \leq 2$V
3. **Comparatore 3** ($O_3$):
	1. $O_3 = 1$, se $V_{in} > 3$V
	2. $O_3 = 0$, se $V_{in} \leq 3$V
##### Esempio pratico: conversione di un valore di ingresso
Supponiamo un valore di ingresso $V_{in} = 2.7$V. Vediamo come i comparatori e il blocco logico determinano l'uscita. 
1. **Uscite dei compratori**:
	1. $O_1 = 1(2.7 > 1)$
	2. $O_2 = 1(2.7 > 2)$
	3. $O_3 = 0(2.7 \leq 3)$
2. **Bit di uscita**:
	1. $B_1 = O_2 = 1$
	2. $B_0$ è determinato dal blocco logico in base a $O_1$ e $B_1$, risultando $B_0 = 0$
3. **Uscita binaria** $$\text{Uscita digitale } = 10$$
#### Considerazioni sulla complessità
1. **Numero di comparatori**
	1. Un ADC a $n$ bit richiede $2^n - 1$ comparatori. Ad esempio: 
		1. 2 bit: 3 comparatori
		2. 3 bit: 7 comparatori
		3. 8 bit: 255 comparatori
	2. La complessità cresce esponenzialmente al numero bit, aumentando i costi e il consumo energetico
2. **Velocità**: 
	1. Grazie al funzionamento parallelo, l'ADC flash converte il valore di ingresso in un unico ciclo, risultando estremamente veloce rispetto ad altre strutture. 
#### Approfondimento sul funzionamento dell'ADC flash a 2 bit
##### Determinazione dei bit di uscita ($B_1$ e $B_0$)
1. **Bit più significativo** ($B_1$):
	1. $B_1$ è determinato dall'uscita del **secondo comparatore** ($O_2$):
		1. $B_1 = 0$, se il valore di ingresso $V_{in}$ è **minore o uguale** a 2V (valore centrale del range di ingresso). 
		2. $B_1 = 1$, se $V_{in > 2V}$
2. **Bit meno significativo** ($B_0$): 
	1. $B_0$ è determinato in modo più complesso
		1. Se $B_1 = 0, B_0$ dipende dall'uscita del primo comparatore $O_1$:
			1. $B_0 = 1$, se $V_{in} > 1$V
			2. $B_0 = 0$, se $V_{in} \leq 1$V
		2. Se $B_1 = 1$, $B_0$ dipende dall'uscita del terzo comparatore ($O_3$)
			1. $B_0 = 1$, se $V_{in} > 3$V
			2. $B_0 = 0$, se $V_{in} \leq 3$V
#### Implementazione del blocco logico
Per combinare le uscite dei comparatori e determinare $B_0$, si utilizza un **multiplexer** (mux) digitale: 
- Il **segnale di selezione** è dato dall’uscita del secondo comparatore ($O_2$)
- Gli ingressi al Mux sono:
	- $O_1$, utilizzato se $B_1 = 0$ (cioè se $O_2 = 0$)
	- $O_3$, utilizzato se $B_1 = 1$ (cioè se $O_2 = 1$)
La logica del Mux garantisce che:
- $B_0 = O_1$, se $O_2 = 0$
- $B_0 = O_3$, se $O_2 = 1$
#### Complessità del flash ADC per più bit. 
1. **Numero di comparatori**
	1. Per un ADC a $n$ bit, sono necessari $2^n - 1$ comparatori
	2. Ad esempio:
		1. 2 bit: 3 comapratori
		2. 3 bit: 7 comparatori
		3. 4 bit: 15 comparatori
	3. L'aumento esponenziale del numero di comparatori rende la struttura più complessa e costosa
1. **Logica Combinatoria**:
    - Con l’aumentare dei bit, la logica combinatoria a valle diventa più articolata. Oltre ai multiplexer, possono essere necessarie ulteriori porte logiche per combinare le uscite dei comparatori e generare correttamente i bit di uscita.
#### Vantaggi del flash ADC
1. **Velocità Estrema**:
    - L’elaborazione parallela consente la conversione in un singolo ciclo.
    - Tempi di conversione dell’ordine di nanosecondi, ideali per segnali in tempo reale o frequenze elevate.
2. **Semplicità del Blocco Logico**:
    - Nonostante la complessità della struttura globale, le porte logiche e i multiplexer utilizzati sono elementi semplici, con velocità di propagazione molto elevate nelle moderne tecnologie elettroniche.
#### Svantaggi del Flash ADC
1. **Crescente Complessità**:
    - La necessità di $2^n - 1$ comparatori e di una logica combinatoria più articolata rende il flash ADC impraticabile per risoluzioni molto alte (es. $n>8$).
2. **Consumo Energetico**:
    - Lavorando in parallelo, il flash ADC consuma più energia rispetto alle altre architetture ADC.
3. **Costo Elevato**:
    - La complessità circuitale e il numero di componenti aumentano significativamente i costi.
# Conversione analogico digitale
La conversione analogico-digitale si basa su tre fasi principali:
1. **Campionamento**:
    - Il segnale analogico viene prelevato a intervalli regolari nel tempo.
2. **Quantizzazione**:
    - Il segnale campionato viene associato al valore discreto più vicino all’interno di un range predefinito.
3. **Digitalizzazione**:
    - I valori quantizzati vengono convertiti in un formato binario.
#### Operazione di Sample and Hold
- Durante il campionamento, il segnale analogico può cambiare rapidamente.
- Il circuito **Sample and Hold** blocca il valore del segnale per tutto il tempo necessario alla conversione, garantendo stabilità e precisione.
L’operazione di **sample and hold** (campionamento e mantenimento) è essenziale nei convertitori analogico-digitali per garantire che il segnale analogico di ingresso rimanga costante durante il processo di conversione. Senza questo meccanismo, un cambiamento del segnale durante la conversione comprometterebbe l’accuratezza del risultato.
##### Funzionamento
1. **Campionamento**: Il valore del segnale analogico viene acquisito in un istante specifico.
2. **Mantenimento**: Il valore campionato viene mantenuto costante per tutto il tempo necessario alla conversione, prevenendo variazioni del segnale.
##### Circuito di Sample and Hold
Il campionamento e il mantenimento vengono realizzati attraverso circuiti specializzati chiamati **circuiti di sample and hold**. Questi blocchi garantiscono la stabilità del segnale analogico durante la conversione, specialmente in ADC lenti come quelli a conteggio.
### Convertitori digitali-analogici (DAC)
I convertitori digitali-analogici (DAC) trasformano segnali digitali in segnali analogici. Come per gli ADC, esistono diverse tipologie di DAC che si differenziano per:
- **Risoluzione**: Numero di bit.
- **Velocità**: Tempo richiesto per la conversione.
#### Prestazioni dei DAC
- **Velocità di conversione**:
    - I DAC sono generalmente **più veloci** degli ADC equivalenti. Ad esempio, un DAC a 8 bit può operare in centinaia di microsecondi, mentre un ADC richiede millisecondi per la stessa risoluzione.
- **Impiego nei Sistemi ADC**:
    - Nei convertitori analogico-digitali come quelli a conteggio o ad approssimazioni successive, il DAC interno non rappresenta un collo di bottiglia, poiché la sua conversione è più rapida rispetto al processo ADC complessivo.
#### Range di prestazioni
- **DAC a 8 bit**: Tempi di conversione dell’ordine di centinaia di microsecondi.
- **DAC a 16 bit**: Tempi di conversione di qualche millisecondo.
- **DAC ad alte prestazioni**: Possono raggiungere conversioni nell’ordine di pochi nanosecondi, ma a costi significativamente più alti.
#### Strutture base dei DAC
1. **DAC con Resistori Pesi Binari**:
    - Utilizza una serie di resistori con valori proporzionali ai pesi binari dei bit.
    - Analizzeremo questa struttura nel dettaglio.
2. **DAC R-2R**:
    - Utilizza solo due valori di resistenza (RRR e 2R2R2R).
    - Fornisce maggiore uniformità nella fabbricazione rispetto ai resistori con pesi binari.
#### DAC con resistori pesi binari
##### Struttura
Un esempio di DAC con resistori pesi binari a 2 bit è costituito da:
1. **Linea di riferimento**: una tensione di riferimento negativa ($V_{ref}$)
2. **Resistori**: con valori proporzionali ai pesi binari dei bit ($R, 2R, 4R,$ ecc)
3. **Interruttori controllati**
	1. Ogni bit digitale controlla un interruttore
		1. **MSB** (most significant bit): controlla il resistore più grande
		2. **LSB** (least significant bit): controlla il resistore più piccolo. 
	2. Gli interruttori si accendono (ON) se il corrispondente bit è 1 e si spengono (OFF) se il bit è zero.
##### Funzionamento
1. La tensione di riferimento viene applicata ai resistori attraverso gli interruttori.
2. La somma delle correnti generate dai resistori produce un segnale analogico proporzionale al valore binario in ingresso.
##### Caratteristiche
La precisione dipende dalla capacità di fabbricare resistori con valori esatti, rendendo questa struttura meno adatta per altre risoluzioni. 
### DAC R-2R
1. **Resistori Uniformi**:
    - Utilizza solo due valori di resistenza: RRR e 2R2R2R.
    - Riduce i problemi di fabbricazione rispetto ai resistori pesi binari.
2. **Maggiore Efficienza**:
    - È più semplice da realizzare e offre una buona precisione anche per alte risoluzioni.
#### Confronto fra DAC e ADC
|**Caratteristica**|**DAC**|**ADC**|
|---|---|---|
|**Velocità**|Più veloce|Più lento|
|**Precisione**|Dipende dalla struttura|Dipende dalla struttura|
|**Costo**|Generalmente più basso|Generalmente più alto|
### Funzionamento del DAC con resistori e pesi binari
Il **DAC con resistori pesi binari** utilizza una rete di resistori con valori progressivamente raddoppiati, controllati da interruttori associati ai bit della parola binaria in ingresso. Questa configurazione permette di pesare i bit in modo proporzionale alla loro posizione nella parola binaria.
1. **Interruttori e resistori**:
	1. Ogni bit controlla un interruttore: ON/OFF
	2. Gli interruttori sono connessi in serie con resistori che presentano valori crescenti 
		1. **Bit più significativo**: resistenza pari a $R$
		2. **Bit successivo**: resistenza pari a $2R$
		3. **Bit meno significativo**: resistenza pari a $4R, 8R, \dots$
	3. La resistenza raddoppia procedendo dal bit più significativo, verso il bit meno significativo
2. **Peso dei bit**
	1. Il bit più significativo ha il peso massimo
	2. Ogni bit successivo ha un peso dimezzato rispetto al bit precedente. 
#### Esempio con una parola a 3 bit
Supponiamo di avere una parola binaria a 3 bit ($B_2, B_1, B_0$) e di voler calcolare i valori corrispondenti in decimale: 

| **Binario** | **Decimale** |
| ----------- | ------------ |
| 000         | 0            |
| 001         | 1            |
| 010         | 2            |
| 011         | 3            |
| 100         | 4            |
| 101         | 5            |
| 110         | 6            |
| 111         | 7            |
- Ogni bit della parola contribuisce al balore decimale in base alla sua posizione e al peso assegnato
	- $B_2$ pesa 4, $B_1$ pesa 2, $B_0$ pesa 1. 
	- Il peso dei bit si dimezza procedendo dal MSB verso il LSB
### Corrente generata dalla catena di resistori
#### Generazione della corrente
La rete di resistori produce correnti proporzionali ai bit attivi (1) della parola binaria in ingresso:
- La corrente totale $I$ è la somma delle correnti nei rami della rete resistiva: $$I = I_1 + I_2 + I_3 + \dots$$
- Ogni corrente $I_k$ è inversamente proporzionale al valore del resistore associato: $$I_k = \frac{V_{ref}}{R_k}, \quad R_k = R, 2R, 4R, \dots$$
#### Relazione fra peso dei bit e corrente
Il bit più significativo $B_2$ genera la corrente più alta $I_1$, essendo associato al resistore dal valore più basso $R$
Ogni bit successivo genera una corrente dimezzata rispetto al precedente: $$I_1 = 2I_2 = 4I_3 = \dots$$
Questa proporzionalità garantisce che il valore analogico generato dalla rete sia proporzionale alla parola binaria in ingresso. 
#### Conversione della corrente in tensione
1. **Blocco di amplificazione**
	1. La corrente totale $I$ prodotta dalla catena di resistori viene inviata a un **amplificatore operazionale** in configurazione **convertitore corrente-tensione**
	2. L'amplificatore utilizza una resistenza di feedback $R_f$ per produrre una tensione di uscita proporzionale alla corrente: $$V_{out} = -R_f \cdot I$$
2. **Funzione del convertitore**
	- La tensione di uscita è proporzionale al valore della parola binaria in ingresso.
    - Maggiore è la corrente totale, maggiore sarà la tensione di uscita.
#### Esempio pratico: parola binaria con MSB = 1
Supponiamo di avere un DAC con $N$ bit in cui:
- Solo il **bit più significativo** MSB è 1 ($100 \dots 0$). 
- Tutti gli altri bit sono $0$
1. **Stato degli interruttori**
	1. Solo l'interruttore associato a $MSB$ è chiuso
	2. Tutti gli altri interruttori sono aperti
2. **Corrente totale**:
	1. La corrente è generata solo dal resistore associato a MSB: $$I = \frac{V_{ref}}{R}$$
3. **Tensione di uscita**
	1. La tensione di uscita prodotta dall'amplificatore operazionale è: $$V_{out} = -R_f \cdot I = -R_f \cdot \frac{V_{ref}}{R}$$
#### Analisi di un DAC a peso binario con 2 bit
Un **DAC a peso binario con 2 bit** utilizza due interruttori controllati dai bit $B_1$ (bit più significativo) e $B_0$ (bit meno significativo), associati rispettivamente a resistori con valori $R$ e $2R$. La corrente generata da questa configurazione è proporzionale ai valori binari in ingresso e viene convertita in tensione da un amplificatore operazionale
#### Configurazione del circuito
1. **Componenti principali**
	1. Tensione di riferimento negativa ($-V_f$)
	2. Due interruttori ($S_1$ e $S_2$) controllati rispettivamente da $B_1$ e $B_0$
	3. Due resistori:
		1. $R_1 = R$ associato a $S_1$
		2. $R_2 = 2R$, associato a $S_2$
	4. Un amplificaotre operazione in configurazione convertitore corrente-tensione:
		1. Resistenza di feedback $R_f$
		2. Uscita $V_{out} = -R_f \cdot I_{tot}$ dove $I_{tot}$ è la corrente totale nel circuito. 
2. **Funzionamento**:
	1. Gli interruttori sono controllati dai bit:
		1. Se un bit è 1, l'interruttore è chiuso e consente quindi il passaggio di corrente
		2. Se un bit è 0, l'interruttore è aperto e impedisce il passaggio di corrente. 
	2. La corrente totale $I_{tot}$ è la somma delle correnti $I_1$ e $I_2$, provenienti rispettivamente dai rami controllati da $B_1$ e $B_0$
#### Tabella riassuntiva dei casi possibili
| B1  | B0  | Corrente Totale (Itot) | Tensione di Uscita (Vout)    |
| --- | --- | ---------------------- | ---------------------------- |
| 0   | 0   | 0                      | 0                            |
| 0   | 1   | $\frac{-V_f}  {2R}$    | $\frac{R_f \cdot V_f} {2R}$  |
| 1   | 0   | $\frac{-V_f} {R}$      | $\frac{R_f \cdot V_f} {R}$   |
| 1   | 1   | $\frac{-3V_f} {2R}$    | $\frac{3R_f \cdot V_f} {2R}$ |
##### Confronto fra i casi
Il bit più significativo ($B_1$) contribuisce con una corrente maggiore rispetto al bit meno significativo $B_0$, come evidenziato nella tabella
Quando entrambi i bit sono 1, le correnti si sommano, aumentando così la tensione di uscita proporzionalmente
#### Vantaggi e limiti del DAC a peso binario
##### Vantaggi
1. **Semplicità della struttura**:
    - Ogni bit del DAC ha un resistore dedicato.
    - La configurazione richiede pochi componenti aggiuntivi.
2. **Facile da implementare**:
    - La conversione della parola binaria in un segnale analogico è diretta grazie al peso dei resistori.
##### Limiti
**Sensibilità ai coefficienti di temperatura**:
- I resistori con valori diversi ($R, 2R, 4R, \dots$) reagiscono in modo differente alle variazioni di temperatura, causando squilibri nella rete resistiva
- A temperature diverse, i rapporti fra i valori dei resistori ($2R/R, 4R/2R, \dots$) possono variare, compromettendo la precisione del DAC
**Ampia gamma di valori resistivi richiesti**:
- Per un convertitore con $N$ bit, è necessario un resistore con valore massimo $2^{N-1}R$
- AD esempio, per $N = 8$, il valore massimo sarà di 128R, complicando la fabbricazione e bilanciamento della rete
**Effetti della temperatura**:
 - I circuiti elettronici lavorano in intervalli di temperatura diversi (ad esempio, $0 – 80^\circ\text{C}$ per uso commerciale o $25–125^\circ\text{C}$ in ambito militare o spaziale).
- A causa dei coefficienti di temperatura differenti, i resistori cambiano il loro valore in modo non uniforme, sbilanciando la rete.
##### Problemi pratici e soluzione con il DAC R - 2R
1. **Squilibrio dovuto alla temperatura**:
   I resistori $R, 2R, \dots, 2^{N - 1} R$ mostrano comportamenti diversi con l'aumento della temperatura, rendendo difficoltoso il mantenimento di rapporti resistivi precisi
2. **Soluzione con il DAC R - 2R**
	1. Utilizzando solo due valori di resistenza (R e 2R), si eliminano i problemi di squilibrio e si facilita la fabbricazione
	2. Il DAC R - 2R è più robusto alle variazioni di temperatura, poichè tutti i resistori appartengono alla stessa famiglia con coefficienti di temperatura simili. 
### DAC a catena di resistori R - 2R
Il **DAC a catena di resistori** $R - 2R$ appresenta un'alternativa al DAC a peso binario, progettata per superare i limiti legati alla variazione dei coefficienti di temperatura e alla complessità di realizzazione. Questa struttura utilizza esclusivamente due valori di resistenza: $R$ e $2R$, riducendo significativamente le differenze di comportamento dovute alle variazioni termiche. 
#### Struttura del DAC R - 2R
**Componenti principali**:
- Ogni bit della parola binaria di ingresso controlla uno **switch** (interruttore).
- Gli interruttori sono collegati in serie con resistori da $2R$
- I resistori $2R$ sono a loro volta collegati a una **catena resistiva** composta da resistori $R$, ad eccezione dell'ultimo resistore in basso (collegato a massa), che ha valore di $2R$
1. **Disposizione della rete resistiva**:
    - La catena di resistori $R−2R$ garantisce che la resistenza vista in ogni punto sia equivalente, semplificando i calcoli.
    - Ogni nodo del circuito vede una resistenza equivalente pari a $2R$, sia verso l'alto che verso il basso.
2. **Amplificatore operazionale**:
    - L'amplificatore è in configurazione **convertitore corrente-tensione**.
    - La corrente complessiva ($I_{\text{tot}}$​) viene convertita in una tensione di uscita ($V_{\text{out}}$​) proporzionale al valore binario in ingresso.
#### Funzionamento del circuito $R - 2R$
1. **Distribuzione delle correnti**:
    - Ogni interruttore, controllato da un bit della parola binaria di ingresso, contribuisce a generare una corrente proporzionale al suo peso binario.
    - La resistenza equivalente di $2R$ vista da ogni nodo garantisce che la corrente si divida equamente in due direzioni:
        - **Metà corrente** scorre verso l’amplificatore.
        - **Metà corrente** scorre verso i rami inferiori della rete resistiva.
2. **Peso dei bit**:
    
    - Il bit più significativo ($MSB$) contribuisce con la corrente più alta.
    - Ogni bit successivo contribuisce con una corrente dimezzata rispetto al bit sovrastante.
    - Questo garantisce una ponderazione binaria, dove: $$I_{MSB} = 2 \cdot I_{MSB-1}, \quad I_{MSB-1} = 2 \cdot I_{MSB-2}, \dots$$
3. **Esempio di divisione delle correnti**:
    - **Primo nodo**:
        - La corrente generata dal bit $MSB$ si divide equamente: metà verso l’amplificatore e metà verso la rete resistiva inferiore.
    - **Nodo successivo**:
        - La corrente derivata dal bit successivo ($MSB−1$) si aggiunge alla corrente proveniente dal nodo superiore, generando un contributo combinato.
#### Proprietà e vantaggi del circuito R - 2R
1. **Uniformità della rete resistiva**:
    - Tutti i resistori hanno valori $R$ o $2R$, eliminando la necessità di resistori con valori esponenzialmente crescenti come nel DAC a peso binario.
2. **Stabilità termica**:
    
    - La sensibilità alla temperatura è ridotta grazie all’utilizzo di resistori con valori simili, che presentano coefficienti di temperatura più uniformi.
3. **Semplicità di realizzazione**:
    
    - Rispetto al DAC a peso binario, il R−2RR-2RR−2R è più facile da produrre, richiedendo un numero ridotto di tipi di resistori.
4. **Precisione**:
    - La divisione uniforme delle correnti garantisce una ponderazione precisa dei bit, riducendo errori nella conversione.
#### Confronto col DAC a peso binario
| **Caratteristica**        | **DAC a Peso Binario**                  | **DAC $R-2R$**                    |
| ------------------------- | --------------------------------------- | --------------------------------- |
| **Valori di resistenza**  | Ampia gamma ($R, 2R, 4R, \dots$)        | Solo $R$ e $2R$                   |
| **Sensibilità termica**   | Alta (rapporti di resistenza instabili) | Bassa (rapporti costanti)         |
| **Realizzazione pratica** | Complessa, richiede precisione estrema  | Semplice, più robusta             |
| **Precisione**            | Limitata da variazioni termiche         | Alta, grazie alla rete bilanciata |
| **Costi**                 | Più elevati                             | Più contenuti                     |
#### Funzionamento del peso binario
- Nel **DAC a catena di resistori R−2R**, il peso binario dei bit della parola di ingresso segue lo stesso principio della struttura a peso binario tradizionale, ma è ottenuto tramite la disposizione dei resistori R e 2R.
- **Bit più significativo (MSB)**:
    - Ha il peso maggiore, determinando la corrente più alta che contribuisce alla tensione di uscita.
- **Bit meno significativi**:
    - Contribuiscono con correnti progressivamente dimezzate rispetto ai bit superiori, mantenendo la ponderazione binaria.
- Quando più interruttori (switch) sono attivi contemporaneamente (ossia più bit della parola binaria sono pari a 1), le correnti si sommano, generando una corrente totale in ingresso all’amplificatore operazionale.
##### Vantaggi della struttura R - 2R
1. **Uniformità dei resistori**:
    - Tutti i resistori hanno solo due valori (R e 2R).
    - Questo riduce drasticamente i problemi legati ai coefficienti di temperatura, garantendo che la rete resistiva mantenga rapporti di resistenza stabili anche con variazioni termiche.
2. **Resistenze equivalenti**:
    - Il resistore 2R può essere realizzato mettendo in serie due resistori R, permettendo l'uso di resistori identici in tutta la rete.
    - Questo assicura un comportamento omogeneo della rete resistiva rispetto alla temperatura.
3. **Insensibilità termica**:
    - Le variazioni di temperatura influiscono in maniera uniforme su tutti i resistori, eliminando il problema degli sbilanciamenti resistivi della struttura a peso binario.
##### Svantaggi della struttura R - 2R
1. **Numero di resistori più elevato**:
    - La struttura R−2R richiede più resistori rispetto alla struttura a peso binario.
    - Per un DAC a NNN bit:
        - **Struttura a peso binario**: N resistori.
        - **Struttura R−2R**: 2N−1 resistori.
    - Ad esempio, per un DAC a 3 bit:
        - **Peso binario**: 3 resistori.
        - **R−2R**: 7 resistori.
2. **Maggiore complessità**:
    - Il numero superiore di resistori aumenta la complessità complessiva del circuito.
##### Confronto fra le due strutture
| **Caratteristica**       | **Peso Binario**             | **R−2R**                    |
| ------------------------ | ---------------------------- | --------------------------- |
| **Numero di resistori**  | N                            | 2N−1                        |
| **Valori di resistenza** | Ampia gamma ($R, 2R, \dots$) | Solo R e 2R                 |
| **Stabilità termica**    | Sensibile alle variazioni    | Insensibile alle variazioni |
| **Complessità**          | Semplice                     | Maggiore                    |