# Teorema del campionamento di Nyquist
Il **teorema del campionamento di Nyquist** stabilisce una condizione fondamentale affinché il processo di campionamento di un segnale sia privo di perdita di informazioni. Secondo questo teorema, è necessario utilizzare una frequenza di campionamento ($f_c$) almeno pari al doppio della frequenza massima ($f_{\max}$) presente nel seganle, nota anche come **frequenza di Nyquist** ($2 \cdot f_{\max}$). Un segnale, rappresentabile nel dominio della frequenza attraverso il suo spettro, è costituito da componenti armoniche, ciascuna caratterizzata da una specifica ampiezza e frequenza. La $f_{max}$ rappresenta la frequenza dell’armonica più elevata presente nel segnale. Rispettando questa condizione, è possibile ricostruire fedelmente il segnale originale a partire dai campioni ottenuti durante il processo di campionamento.
Un esempio comune riguarda il campionamento di un segnale sinusoidale. Quando si utilizza una frequenza di campionamento pari almeno a $2 \cdot f_{\sin}$ (dove $f_{\sin}$ è la frequenza del segnale sinusoidale), il segnale ricostruito risulta identico a quello originale. Tuttavia, se la frequenza di campionamento è inferiore a quella richiesta dal teorema, la ricostruzione diventa impossibile, e si osservano errori irreparabili.
## Processo di filtraggio
Prima del campionamento, si applica comunemente un filtro passa-basso per eliminare le componenti indesiderate del segnale, come rumore o interferenze, che tipicamente si trovano a frequenze superiori alla banda di interesse del segnale stesso. Idealmente, un filtro passa-basso dovrebbe attenuare completamente tutte le frequenze oltre una determinata frequenza di taglio. Tuttavia, nella pratica, il comportamento dei filtri reali non è perfettamente ideale: la funzione di trasferimento mostra un’attenuazione graduale piuttosto che un taglio netto.
Per compensare le imperfezioni del filtro, si introduce un **margine di sicurezza** nella scelta della frequenza di campionamento. Piuttosto che utilizzare esattamente $2 \cdot f_{\max}$, si incrementa questa frequenza di un fattore compreso fra il 20% e il 30%. La frequenza di campionamento diventa quindi: $$f_c = 2 \cdot f_{max} \cdot 1.2$$Dove 1.2 rappresenta l'incremento del 20%, garantendo che eventuali componenti residue oltre la frequenza di taglio non compromettano la fedeltà del campionamento. 
## La quantizzazione
Una volta prelevati i campioni del segnale, questi risultano ancora in formato analogico, rappresentando valori continui. Per procedere, è necessario convertire questi campioni in formato digitale attraverso un processo chiamato **quantizzazione**. Questo consiste nel rappresentare ogni valore analogico mediante un numero finito di livelli discreti, utilizzando un determinato numero di bit.
A differenza del campionamento, la quantizzazione è un processo intrinsecamente soggetto a perdita di informazione, poiché i valori analogici continui vengono approssimati al livello digitale più vicino. La precisione della quantizzazione dipende dal numero di bit scelti: più bit vengono utilizzati, maggiore sarà la fedeltà della rappresentazione digitale rispetto al segnale analogico originale.
### Quantizzazione e numero di bit
Il numero di bit ($N$) utilizzato in un convertitore digitale rappresenta la quantità di livelli discreti a cui possiamo associare i valori di un segnale analogico. In un sistema digitale, non è possibile rappresentare tutti i valori continui di un segnale analogico; al contrario, questi vengono mappati su un insieme finito di livelli discreti. Questa limitazione introduce un **errore di quantizzazione**, ovvero una perdita di informazione dovuta alla discrepanza tra il valore originale e quello rappresentato.
L’entità dell’errore di quantizzazione è inversamente proporzionale al numero di bit utilizzati: più bit significano un numero maggiore di livelli di quantizzazione e una rappresentazione più precisa. Tuttavia, un numero maggiore di bit comporta un aumento della complessità computazionale, del consumo energetico e del tempo di conversione. Questo crea la necessità di trovare un compromesso tra precisione e risorse impiegate.
### Struttura del convertitore e parametri di merito
Un **convertitore analogico-digitale (ADC)** può essere considerato inizialmente come una "scatola nera" che riceve in ingresso un valore analogico e restituisce una stringa di bit di lunghezza $N$. Ad esempio, i bit di output possono variare da $b_0$ a $b_{N - 1}$. I due principali parametri di merito di un convertitore sono
#### Risoluzione
La risoluzione di un ADC è determinata dal numero di bit utilizzati nel processo di conversione. Essa corrisponde al numero di livelli di quantizzazione, che è pari a $2^N$. Ad esempio
- Con 2 bit, si ottengono $2^2 = 4$ livelli di quantizzazione ($00, 01, 10, 11$)
- Con 3 bit, i livelli aumentano a $2^3 = 8$. 
La risoluzione del convertitore può essere definita matematicamente come: $$\text{Risoluzione} = \frac{V_{max}-V_{min}}{2^N}$$Dove:
- $V_{max}$ e $V_{min}$ rappresentano il range di valori analogici che il convertitore può accettare in ingresso
- $2^N$ è il numero di livelli di quantizzazione
Un numero maggiore di bit $N$ riduce la dimensione dell'intervallo discreto, migliorando la precisione del convertitore e diminuendo l'errore di quantizzazione
#### Tempo di conversione
Il tempo di conversione è il tempo richiesto dal convertitore per trasformare un valore analogico in una stringa di bit. Questo parametro dipende dalla struttura interna del convertitore e, in generale, aumenta con il numero di bit utilizzati. Convertitori più complessi tendono ad avere tempi di conversione più elevati, ma offrono una maggiore precisione. È interessante notare che, in media, la conversione digitale-analogica (DAC) è più veloce rispetto alla conversione analogico-digitale (ADC).
### Esempio di conversione e arrotondamento
La conversione da un valore analogico a uno digitale avviene tramite un’operazione di arrotondamento, tipicamente implementata con la funzione **floor**. Questa funzione assegna il valore analogico al livello di quantizzazione più vicino al di sotto del valore stesso. Ad esempio, utilizzando MATLAB o software simili, la funzione floor permette di calcolare la rappresentazione digitale a partire dal valore analogico.
#### Operazione di arrotondamento (floor)
Nel processo di conversione analogico-digitale, il valore analogico in ingresso ($V_{in}$) viene arrotondato verso il basso utilizzando l'operazione **floor**, ovvero la funzione di arrotondamento per difetto. Questa funzione converte un numero decimale al più vicino intero inferiore. Ad esempio:
- 3.2 viene arrotondato a 3
- 3.8 viene arrotondato sempre a 3. 
Il risultato intero ottenuto tramite il **floor** viene successivamente convertito in formato digitale, rappresentato da una stringa di bit ($b_{N - 1}, b_{N - 2}, \dots, b_0$). Questo processo verrà esemplificato con due convertitori, uno a 2 bit e uno a 3. 
##### Caso 1: convertitore a 2 bit
Un convertitore a **2 bit** può rappresentare $2^2 = 4$ livelli di quantizzazione. 
Consideriamo un range di ingresso analogico compreso fra $V_{\min} = 0V$ e $V_{\max} = 4V$. Gli intervalli di quantizzazione vengono determinati suddividendo il range in 4 intervalli di ampiezza uguali. Gli intervalli risultano:
- Da 0V a 1V
- Da 1V a 2V
- Da 2V a 3V
- Da 3V a 4V
A ciascun intervallo corrisponde anche un'uscita binaria: 
- $[0, 1)\rightarrow 00$ 
- $[1,2)\rightarrow 01$ 
- $[2,3)\rightarrow 10$ 
- $[3,4)\rightarrow 11$ 
La **risoluzione** del convertitore si calcola come: $$\Delta V = \frac{V_{\max}-V_{\min}}{2^N} = \frac{4 - 0} 4 = 1V$$La funzione di trasferimento risultante è una curva a gradini che associa ciascun valore analogico di ingresso all'uscita binaria corrispondente.
##### Caso 2: convertitore a 3 bit
Un convertitore a **3 bit** dispone di $2^3 = 8$ livelli di quantizzazione. Utilizzando lo stesso range di ingresso ($V_{min} = 0V, V_{max} = 4V$), ma suddividiamo il range in 8 intervalli di ampiezza identica, allora il $\Delta V = 0.5V$. 
L'aumento del numero di bit da 2 a 3 migliora la risoluzione, dimezzando così l'ampiezza dell'intervallo di quantizzazione e raddoppiando la precisione. 
##### Caso 3: convertitore a 3 bit con range duplicato
Consideriamo lo stesso convertitore a 3 bit, ma con un range di ingresso esteso da $V_{\min} = 0$ a $V_{\max} = 8V$. In questo caso, gli intervalli di quantizzazione aumentano in ampiezza: $$\Delta V = \frac{V_{max}-V_{\min}}{2^N} = 1V$$Questo valore di risoluzione equivale a quello del convertitore a 2 bit con range da 0 a 4V. Tuttavia, visto il maggior numero di livelli, il convertitore può rappresentare un range di valori analogici più ampio con lo stesso livello di risoluzione. 
### Risoluzione e range di ingresso
La **risoluzione** di un convertitore digitale dipende sia dal numero di bit $N$ che dal range di ingresso. A parità di bit:
- Se il range di ingresso aumenta, la risoluzione peggiora
- Se il range di ingresso diminuisce, la risoluzione migliora
Questa relazione dimostra come ampliare il range di ingresso comporti una maggiore perdita di precisione nella rappresentazione digitale del segnale analogico.
#### Caso 1: conversione a 2 bit con range $0-4V$
##### Calcolo per $V_{in} = 2.2V$
La risoluzione del convertitore è $\Delta V = 1V$. Applichiamo quindi il calcolo: $$\text{Floor}\bigg(\frac {V_{in}}{\Delta V}\bigg) = \text{Floor}\bigg(\frac {2.2}{1}\bigg) = \text{Floor}(2.2) = 2$$L'uscita binaria corrispondente è 10. 
##### Calcolo per $V_{in} = 2.8V$
Applicando lo stesso procedimento, $\text{Floor}(2.8) = 2$ Anche in questo caso, l'uscita binaria sarà 10. 
##### Osservazione
Il convertitore non distingue i due valori analogici 2.2V e 2.8V, poichè si trovano nello stesso intervallo di quantizzazione $[2,3)$V. 
#### Caso 2: convertitore a 3 bit con range $0-4$V
##### Calcolo per $V_{in} = 2.2$V
La risoluzione del convertitore è $\Delta V = 0.5$V. Procedendo col calcolo $$\text{Floor}(4.4) = 4$$L'uscita binaria corrispondente sarà quindi 100
##### Calcolo per $V_{in} = 2.8$V
Procediamo sempre allo stesso modo, con valore $\text{Floor}(5.6) = 5$ . La cui uscita binaria corrispondente è 101.
##### Osservazione
A differenza del convertitore a 2 bit, il convertitore a 3 bit distingue i due valori analogici, poiché appartengono a intervalli di quantizzazione differenti ($[2, 2.5)$ per 2.2V e $[2.5, 3$) per 2.8V)
#### Risoluzione e specifiche di progettazione
Supponiamo di dover progettare un convertitore digitale con un range di ingresso da 0V a 4V e una specifica risoluzione desiderata. La relazione fra risoluzione ($\Delta V$) e numero di bit ($N$) è data da $$\Delta V = \frac{V_{\max} - V_{\min}}{2^N}$$Dato un range fissato, il numero di bit necessario per soddisfare una risoluzione specifica può essere calcolato invertendo la formula: $$N = [log_2\bigg(\frac{V_{\max} - V_{\min}}{2^N}\bigg)]$$Questo consente di determinare il numero minimo di bit per rispettare i requisiti di precisione imposti dal sistema. 
#### Calcolo del numero di bit per una risoluzione specifica
Supponiamo di voler progettare un convertitore con una risoluzione di **3.5 millivolt** ($\Delta V = 3.5mV$). Questo significa che il convertitore deve essere in grado di distinugere due valori analogici che differiscono almeno di 3.5mV. Gli intervalli di quantizzazione, quindi, avranno un'empiezza pari a 3.5mV. 
##### Relazione fra risoluzione e numero di bit
La risoluzione di un convertitore digitale è data dalla formula: $$\Delta V 
=\frac{V_{\max} - V_{\min}}{2^N}$$Dove:
- $V_{\max}$ e $V_{\min}$ sono rispettivamente il valore massimo e minimo del range di ingresso
- $2^N$ rappresenta il numero di livelli di quantizzazione 
- $N$ è il numero di bit. 
Per determinare il numero di bit necessario, risolviamo l'equazione per $N$: $$2^N = \frac{V_{\max} - V_{\min}}{2^N}$$
##### Calcolo dei parametri
Dato: 
- $V_{\max} - V_{\min} = 4 = 4000$mV
- $\Delta V = 3.5$mV
Sostituiamo nella formula: $$N = \log_2(\frac {4000}{3.5})$$Calcoliamo $N = \log_2(1142.86)$, uguale approssimativamente a 10.16
##### Arrotondamento
Poichè $N$ deve essere un numero intero (non possiamo avere frazioni di bit), si applica l'arrotondamento per eccesso al valore calcolato: $$N = ⌈10.16⌉ = 11$$Pertanto, il convertitore richiede 11 bit per garantire una risoluzione di 3.5mV
#### Conseguenze della scelta del numero di bit
- Se scegliessimo **10 bit** anziché 11, la risoluzione effettiva sarebbe: $$\Delta V = \frac{V_{\max} - V_{\min}}{2^{10}} = \frac{4000}{1024} \approx 3.91mV$$
Questo valore è maggiore di 3.5mV, il che significa che il convertitore non siddisferebbe la specifica di risoluzione richiesta. 
Avendo però 11 bit, la risoluzione migliora diventano 1.95mV, inferiore quindi a 3.5mV e soddisfando quindi le specifiche. 
### Errore di quantizzazione nei processi di conversione
L'errore di quantizzazione si manifesta quando un valore analogico, convertito in digitale tramite un **ADC** (Analog-to-Digital Converter) e successivamente riportato in formato analogico da un **DAC** (Digital-to-Analog Converter), differisce dal valore originale. Questa differenza è introdotta dal processo di quantizzazione, che mappa un valore analogico continuo su un numero finito di livelli discreti.
#### Definizione dell'errore di quantizzazione
L'errore di quantizzazione $E_q$ è definito come: $$E_q = V_{output} - V_{input}$$Dove:
- $V_{output}$ è il valore analogico prodotto dal DAC
- $V_{input}$ è il valore analogico originale fornito dall'ADC
Un errore si verifica ogni volta che il valore analogico ricostruito dal DAC differisce dal valore originale fornito dall'ADC
#### Funzionamento di ADC e DAC
1. **Conversione Analogico-Digitale (ADC)**: L'ADC riceve un segnale analogico in ingresso e lo converte in una stringa di bit ($b_0, b_1, \dots, b_{N - 1}$). 
2. **Conversione Digitale-Analogica (DAC)**: Il DAC riceve una stringa di bit e assegna un valore analogico corrispondente. Per minimizzare l'errore di quantizzazione, il DAC associa a ogni stringa binaria il **valore centrale** dell'intervallo di quantizzazione utilizzato durante la conversione ADC.
#### Esempio pratico: convertitore a 2 bit
##### Parametri del convertitore
- Range di ingresso: 0 - 4V
- Risoluzione: $$\Delta V = \frac{V_{\max} - V_{\min}}{2^N} = \frac{4-0}{4} = 1V$$
- Intervalli di quantizzazione
	- $[0, 1)$
	- $[1, 2)$
	- $[2, 3)$
	- $[3, 4)$
##### Valori centrali degli intervalli
Per minimizzare l'errore, il DAC associa i seguenti valori centrali alle stringhe binarie:
- 00: 0.5V
- 01: 1.5V
- 10: 2.5V
- 11: 3.5V
#### Calcolo dell'errore di quantizzazione
##### Caso 1: ingresso $V_{input} = 2.1V$
- **Output ADC**: $V_{\text{input}} = 2.1$​ è compreso nell'intervallo $[2, 3)$, quindi l'uscita dell'ADC è 10.
- **Output DAC**: Il DAC associa alla stringa 10 il valore centrale dell'intervallo $[2, 3)$, ovvero $2.5 V$.
- **Errore di Quantizzazione**: $$E_q = V_{\text{output}  } - V_{\text{input}} = 2.5 - 2.1 = 0.4V$$
##### Caso 2: ingresso $V_{input} = 2.9V$
- **Output ADC**: $V_{\text{input}} = 2.9$​ è compreso nell'intervallo $[2, 3)$, quindi l'uscita dell'ADC è 10.
- **Output DAC**: Il DAC associa alla stringa 10 il valore centrale dell'intervallo $[2, 3)$, ovvero $2.5 V$.
- **Errore di Quantizzazione**: $$E_q = V_{\text{output}  } - V_{\text{input}} = 2.5 - 2.9 = -0.4V$$
#### Considerazioni sull'errore
1. **Simmetria**: L’errore di quantizzazione è generalmente simmetrico rispetto al valore centrale di ciascun intervallo, e il suo valore massimo assoluto è pari a: $$E_{q, max}± \frac{\Delta V}2$$
2. **Riduzione dell'Errore**: Aumentare il numero di bit del convertitore riduce la risoluzione $\Delta V$, e, di conseguenza, l'errore di quantizzazione
#### Assegnazione dei valori nel DAC e impatto sull'errore di quantizzazione
Il **Digital-to-Analog Converter (DAC)** associa a ogni stringa binaria un valore analogico in uscita. L'approccio standard è quello di assegnare il valore centrale dell'intervallo di quantizzazione corrispondente, per minimizzare l'errore massimo di quantizzazione. Tuttavia, è possibile assegnare uno degli estremi dell'intervallo, una scelta che influisce significativamente sull'entità dell'errore di quantizzazione.
##### Assegnazione del valore centrale
Assegnando il valore centrale dell’intervallo, il DAC minimizza l'errore massimo di quantizzazione. Supponiamo di avere un convertitore a **2 bit** con:
- $V_{\min} = 0V$
- $V_{\max} = 4V$
- $\Delta V = \frac{V_{\max} - V_{\min}}{2^N} = 1V$
Gli intervalli di quantizzazione sono: 
1. $[0, 1)$
2. $[1, 2)$
3. $[2, 3)$
4. $[3, 4)$
Ai valori centrali degli intervalli vengono associati: 
- 0.5V per 00
- 1.5V per 01
- 2.5V per 10
- 3.5V per 11
##### Errore di quantizzazione con valore centrale
Consideriamo due valori analogici in ingresso al **ADC**: 
1. $V_{in} = 2.1V$
	1. $V_{in} \in [2,3)$, quindi l'ADC genera la stringa 10
	2. Il DAC associa 2.5V
	3. Errore di quantizzazione: $$E_q = V_{out} - V_{in} = 2.5 - 2.1 = 0.4V$$
2. $V_{in} = 2.9V$:
	1. $V_{in} \in [2, 3)$, quindi ADC genera la stessa stringa 10
	2. Il DAC associa 2.5V
	3. Errore di quantizzazione: $$E_q = V_{out} - V_{in} = 2.5 - 2.9 = -0.4V$$
In valore assoluto, gli errori sono identici (0.4V)
#### Assegnazione di un estremo all'intervallo
Se il DAC assegna uno degli estremi dell’intervallo di quantizzazione (ad esempio, il valore inferiore), cambiano sia gli errori che l'errore massimo: 
- 0V per 00
- 1V per 01
- 2V per 10
- 3V per 11. 
##### Errore di quantizzazione con estremo inferiore
1. $V_{in} = 2.1V$
	1. L'ADC genera 10, e il DAC associa 2V
	2. Errore di quantizzazione: $$E_q = 2 - 2.1 = -0.1V$$
2. $V_{in} = 2.9V$
	1. L'ADC genera ancora 10, e il DAC associa 2V
	2. Errore di quantizzazione: $$E_q = 2 - 2.9 = -0.9V$$
L'errore massimo è cresciuto rispetto al caso in cui si utilizzi il valore centrale

#### Errore massimo di quantizzazione
1. **Valore Centrale**: L'errore massimo si verifica quando il valore analogico di ingresso è vicino agli estremi dell'intervallo. L'errore massimo è pari a: $$E_{q, max} = ± \frac{\Delta V}2$$
2. **Estremo dell'intervallo**: l'errore massimo è pari all'intera ampiezza dell'intervallo $$E_{q, max} ± \Delta V$$
#### Strategie per ridurre l'errore di quantizzazione
L'**errore di quantizzazione** è massimo quando il valore analogico di ingresso all'ADC corrisponde a uno degli estremi dell'intervallo di quantizzazione. Minimizzare questo errore è fondamentale per migliorare la precisione di un convertitore e dipende da diverse strategie legate alla risoluzione del convertitore stesso.
#### Errore massimo e risoluzione
L'errore massimo di quantizzazione ($E_{q, max}$) è dato da: $$E_{q, max} = ± \frac{\Delta V}{2}$$Dove: 
- $\Delta V$ è l'ampiezza dell'intervallo di quantizzazione 
- $\Delta V = \frac{V_{\max} - V_{\min}}{2^N}$, con $N$ numero di bit
L'errore massimo si verifica quando il valore analogico di ingresso si trova esattamente agli estremi dell'intervallo di quantizzazione. 
#### Migliorare la risoluzione del convertitore
Per ridurre l'errore di quantizzazione, è necessario migliorare la risoluzione del convertitore, che si può ottenere: 
1. **Aumentando il numero di bit ($N$)**
	1. Un numero maggiore di bit riduce $\Delta V$, migliorando la precisione e diminuendo l'errore
	2. Tuttavia, questa scelta implica anche una maggiore complessità strutturale del convertitore, tempi di risposta più lunghi e maggiore consumo energetico
2. **Riducendo il range di ingresso** ($V_{\max} - V_{\min}$)
	1. Riducendo il range di ingresso, si ottiene una risoluzione più alta a parità di numero di bit
	2. Questa strategia è utile anche negli strumenti di misura, dove riducendo il fondo scala aumenta anche la precisione. 
#### Impatto dell'aumento del numero di bit
Se si aumenta il numero di bit:
- L’intervallo di quantizzazione $\Delta V$ diventa più piccolo.
- La precisione migliora, riducendo l’errore di quantizzazione.
- Tuttavia, aumenta la complessità del sistema:
    - Più bit richiedono una maggiore occupazione di memoria fisica e più energia per il funzionamento.
    - I tempi di risposta del convertitore aumentano, rendendo il sistema meno adatto ad applicazioni ad alta velocità.
#### Scelte progettuali ed applicazioni
La scelta del numero di bit e della precisione del convertitore dipende dall'applicazione:
- **Applicazioni non critiche**:  
  Ad esempio, nel controllo della temperatura di una stanza, si può utilizzare un convertitore a bassa precisione (es. 8 bit) per ridurre i costi e il consumo energetico.
- **Applicazioni critiche**:  
  Nel monitoraggio di parametri vitali in ambito medico, la precisione è prioritaria. Si opta per convertitori ad alta risoluzione (es. 32 o 64 bit) a scapito del consumo energetico.
#### Errore di quantizzazione e calcolo dell'uscita del DAC
L'errore di quantizzazione è massimo quando la tensione analogica di ingresso all'ADC coincide con uno degli estremi di un intervallo di quantizzazione. La strategia per minimizzare tale errore prevede di associare il valore centrale di ciascun intervallo al corrispondente codice binario. Vediamo come si calcola l'uscita analogica del **DAC** utilizzando questa scelta.
#### Formula generale per il calcolo dell'uscita del DAC
L'uscita analogica ($V_{out}$) del DAC è calcolata come: $$V_{out} = \sum_{i = 0}^{N - 1}b_i \cdot 2^i \cdot \Delta V + \frac{\Delta V} 2$$Dove: 
- $b_i$ è il valore del bit-$i$-esimo della stringa binaria (0 e 1)
- $2^i$ è il peso del bit $i-esimo$
- $\Delta V$ è la risoluzione (ampiezza dell'intervallo di quantizzazione)
- $\frac{\Delta V} 2$ è il valore centrale dell'intervallo
##### Tabella Riassuntiva

| Stringa Binaria | Valore Analogico ($V_{\text{out}}$​) | Intervallo di Quantizzazione | Valore Centrale   |
| --------------- | ------------------------------------ | ---------------------------- | ----------------- |
| $00$            | $0.5 \, \text{V}$                    | $[0, 1)$                     | $0.5 \, \text{V}$ |
| $01$            | $1.5 \, \text{V}$                    | $[1, 2)$                     | $1.5 \, \text{V}$ |
| $10$            | $2.5 \, \text{V}$                    | $[2, 3)$                     | $2.5 \, \text{V}$ |
| $11$            | $3.5 \, \text{V}$                    | $[3, 4)$                     | $3.5 \, \text{V}$ |
La formula del DAC assegna il valore centrale dell'intervallo di quantizzazione a ogni stringa binaria, minimizzando così l'errore massimo di quantizzazione. 
L'errore massimo di quantizzazione è: $$E_{q, max} = ± \frac{\Delta V}{2} = ± 0.5V$$L'uscita del DAC segue una curva a gradini, che rappresenta la tensione analogica in funzione ad ingresso binario. 
##### Conclusioni sul processo di conversione e considerazioni su ADC e DAC
###### Associazione dei valori analogici
Alla stringa binaria 10 viene associato 2.5V, il valore centrale del terzo intervallo di quantizzazione
Alla stringa binaria 11 viene associato 3.5V, il valore centralde ll'ultimo intervallo
###### Comportamento della conversione
La funzione di trasferimento del **ADC** mostra un andamento a gradini, che rappresenta la discrezione introdotta dalla quantizzazione.
La funzione di uscita del **DAC**, invece, è una linea spezzata che ricostruisce un segnale analogico basato sui valori centrali degli interv
##### ADC e DAC a parità di risoluzione
Nei sistemi elettronici che richiedono sia un **ADC** che un **DAC**, è comune utilizzare convertitori con lo stesso numero di bit. Ad esempio:
- Se il **ADC** ha una risoluzione di 8 bit, anche il **DAC** avrà una risoluzione di 8 bit.
- Questa scelta garantisce coerenza nella precisione della conversione, sia in ingresso che in uscita.