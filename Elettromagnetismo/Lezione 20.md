# Concetti fondamentali sui segnali
## Definizione di "segnale"
Un segnale rappresenta una grandezza fisica che varia nel tempo o nello spazio, ed è descritto matematicamente da una funzione. Mentre il termine "funzione" si limita all’ambito puramente matematico, il "segnale" ne estende il significato, includendo la sua interpretazione fisica. Questa distinzione consente di rappresentare la realtà fisica con maggiore chiarezza.
## Classificazione e presentazione dei segnali
Per comprendere i segnali, è necessario considerare due aspetti principali:
1. **Classificazione dei segnali**: Identificazione dei vari tipi di segnali (analogici o digitali) e del loro processo di generazione.
2. **Analisi dei segnali**: Studio delle loro caratteristiche e trasformazioni.
## Segnali analogici e digitali
Un segnale digitale non esiste in natura, ma è il risultato della conversione di un segnale analogico. Ad esempio, un cavo di alimentazione trasmette una tensione, che può essere convertita in formato digitale per ulteriori elaborazioni. Questo processo coinvolge diverse fasi, tra cui:
- **Quantizzazione**: Divisione dell’intervallo continuo di valori del segnale in un numero discreto di livelli. Ad esempio, un segnale con valori tra 0 e 100 può essere suddiviso in intervalli come 0-5, 6-10, e così via, riducendo la risoluzione ma semplificando l'elaborazione.
# Analisi del segnale
## Quantizzazione e immagini biomediche
La quantizzazione è particolarmente rilevante nell’analisi delle immagini biomediche. Supponiamo di analizzare un’immagine generata da segnali di radiofrequenza riflessi, come avviene con i dispositivi medici. L’intensità del segnale riflesso viene mappata su livelli di colore. Tuttavia, non è possibile rappresentare un numero infinito di valori con colori discreti. La quantizzazione suddivide il range continuo di intensità in intervalli specifici, sacrificando la precisione per ottenere una rappresentazione semplificata.
## Trasformate e analisi di frequenza
L’analisi dei segnali si basa principalmente sull’utilizzo di trasformate matematiche. Tra queste, la più importante è la **Trasformata di Fourier**, che consente di analizzare il segnale nel dominio delle frequenze. Questo approccio permette di identificare le componenti spettrali del segnale, offrendo una visione più dettagliata delle sue caratteristiche.
# Cosa è un segnale
Un segnale è un insieme di dati che veicolano informazioni. Queste informazioni possono riguardare vari aspetti, ad esempio:
- **Informazioni biometriche**, come la presenza di una lesione o alterazioni del DNA.
- Qualunque variabile fisica che varia nel tempo o nello spazio.
Un segnale può essere definito come la rappresentazione di una grandezza fisica variabile, che può essere analizzata in funzione di variabili indipendenti come tempo o spazio. In altre parole, una grandezza fisica che cambia nel tempo o nello spazio può essere considerata un segnale.
## Variabili indipendenti e dipendenti
- **Variabile indipendente**: Tempo o spazio, che rappresenta il contesto in cui avvengono le variazioni.
- **Variabile dipendente**: La grandezza fisica stessa, che può essere rappresentata come scalare o vettoriale.
## Esempi di segnali ed applicazioni
I segnali sono onnipresenti in diversi ambiti applicativi. Durante il corso, esploreremo esempi concreti attraverso esercitazioni pratiche. Tra questi, analizzeremo codici specifici e metodi di elaborazione, focalizzandoci su applicazioni reali. Inoltre, approfondiremo segnali come il **PCG** (fonocardiogramma), che identifica intervalli e caratteristiche mediche utilizzabili per l’analisi automatizzata tramite algoritmi, anziché affidarsi esclusivamente al giudizio clinico.
### Segnali biologici
Un esempio interessante è il DNA, in cui la sequenza può essere vista come una forma d’onda rappresentativa. Questi segnali mostrano variazioni che si possono analizzare matematicamente, anche se spesso in modo inconsapevole. Le similitudini tra forme di segnali, come il DNA e le onde ECG, dimostrano come diverse applicazioni condividano una base comune nell’elaborazione.
### Definizione matematica dei segnali
#### Caso del segnale ECG
Il segnale ECG (elettrocardiogramma) è un segnale elettrico che varia nel tempo e può essere rappresentato matematicamente come funzione. La variabile indipendente di riferimento è il **tempo**, mentre la variabile dipendente è il **potenziale elettrico**.
- **Asse delle ascisse (dominio)**: Rappresenta il tempo.
- **Asse delle ordinate (codominio)**: Rappresenta le variazioni del potenziale elettrico.
La funzione risultante è quindi una rappresentazione del potenziale elettrico in funzione del tempo: $f(t)$
#### Variabili continue e discrete
Le funzioni che rappresentano i segnali possono essere:
1. **Funzioni a valori reali di variabili continue**: Il tempo o lo spazio variano con continuità su un intervallo.
2. **Funzioni a valori reali di variabili discrete**: Il tempo o lo spazio assumono un insieme finito di valori, non variando con continuità.
La distinzione è fondamentale per comprendere il passaggio dalla teoria delle funzioni alla teoria dei segnali. Ad esempio:
- Un segnale continuo è rappresentato da funzioni di variabili indipendenti continue.
- Un segnale discreto è rappresentato da funzioni di variabili indipendenti discrete.
### Notazione e interpretazione 
#### Differenza fra variabili continue e discrete
In notazione matematica:
- Una funzione continua è indicata come $f(x)$, dove $x$ appartiene all'insieme dei numeri reali ($\mathbb R$)  
- Una funzione discreta è indicata come $f[k]$, dove $k$ appartiene all'insieme dei numeri interi $\mathbb Z$ 
##### Esempio di notazione
- $f(x)$: funzione continua con $x$ variabile reale
- $f[x]$: funzione discreta con $k$ variabile discreta
#### Rappresentazione nei processori
I processori non possono gestire segnali continui, in quanto richiedono rappresentazioni discrete. Pertanto, una funzione $f[k]$ descrive il segnale in modo discreto per l'elaborazione digitale
### Dimensioni del segnale: monodimensionale e bidimensionale
#### Definizione di dimensioni
I segnali possono essere descritti in base al numero di dimensioni:
- **Segnali monodimensionali**: Sono definiti da un unico indice intero, come $n$, che rappresenta, ad esempio, il tempo discreto
- **Segnali bidimensionali**: Sono definiti da due indici interi, $i$ e $j$, che possono rappresentare coordinate spaziali (es. $x$ e $y$). 
#### Segnali campionati e quantizzati
Un segnale campionato è una versione discretizzata di un segnale continuo. Questo processo, che avviene tramite strumenti reali come schede di acquisizione, converte un segnale analogico in un segnale digitale, rendendolo manipolabile da sistemi di elaborazione.
## Classificazione dei segnali
### Categorie principali
I segnali possono essere classificati in diverse categorie:
1. **Tempo continuo vs. Tempo discreto**: Basato sulla continuità della variabile indipendente.
2. **Analogico vs. Digitale**: In base alla rappresentazione dei valori del segnale.
3. **Periodico vs. Aperiodico**: Determinato dalla regolarità del segnale nel tempo.
4. **Segnale di energia vs. Segnale di potenza**: Basato sulla distribuzione dell’energia o potenza del segnale.
5. **Deterministico vs. Probabilistico**: Riguarda la prevedibilità del segnale.
### Combinazioni possibili
Le classi sopra elencate non sono mutuamente esclusive. Un segnale digitale, ad esempio, può essere anche periodico e di potenza. Incrociando queste caratteristiche, è possibile definire classi specifiche di segnali, utili nell’elaborazione algoritmica e nelle applicazioni di intelligenza artificiale.
### Processo di quantizzazione
#### Definizione
La quantizzazione è il processo mediante il quale un segnale analogico continuo viene trasformato in un segnale digitale discreto. In pratica, l’intervallo dei valori del segnale continuo viene suddiviso in livelli discreti, e ciascun valore analogico viene associato a un livello.
#### Esempio di quantizzazione
Consideriamo un segnale di tensione che varia tra $1V$ e $10V$: 
- Dopo la quantizzazione, i valori analogici vengono rappresentati da stringhe binarie.
	- Es. $2V$ potrebbe essere rappresentato come $000$
	- $5V$ potrebbe essere $001$
- La precisione della quantizzazione dipende dal numero di **bit** disponibili. Con più bit, l’intervallo associato a ciascun livello diventa più piccolo, aumentando la risoluzione.
#### Risoluzione e livello di quantizzazione
##### Numero di Bit e risoluzione
Il numero di bit utilizzati per rappresentare un segnale digitale influenza direttamente la risoluzione della quantizzazione:
- **Risoluzione più alta**: Con un numero maggiore di bit, il segnale può rappresentare valori più precisi.
- **Risoluzione più bassa**: Con meno bit, gli intervalli tra i livelli di quantizzazione diventano più ampi, riducendo la precisione.
##### Calcolo dei livelli
Il numero di livelli di quantizzazione è dato da $2^N$, dove $N$ è il numero di bit. Ad esempio: 
- Un convertitore ADC (Analog-to-Digital Converter) a 3 bit può rappresentare $2^3 = 8$ livelli. 
- Un ADC a 8 bit può rappresentare $2^8 = 256$ livelli
##### Importanza dei livelli di quantizzazione
Livelli di quantizzazione più numerosi permettono una rappresentazione digitale più fedele del segnale analogico originale. Tuttavia, richiedono anche più risorse computazionali per l’elaborazione.
##### Numeri di livelli e combinazione
All’aumentare del numero di bit, la distanza tra i livelli di quantizzazione diminuisce, migliorando così la risoluzione. Questo avviene perché con più bit abbiamo un numero maggiore di combinazioni, rendendo la rappresentazione digitale del segnale più dettagliata.
### Segnali analogici e digitali
#### Segnali campionati e quantizzati
Un segnale campionato è un segnale analogico discretizzato nel dominio del tempo, ma non ancora quantizzato nei valori. Dopo la quantizzazione, i valori continui del segnale vengono convertiti in livelli discreti (es. 0,1,0,1).
##### Esempi di segnali
- Un segnale con **2 livelli**: Esistono due valori distinti per rappresentare il segnale.
- Un segnale analogico continuo: Varia in modo continuo senza quantizzazione.
### Teorema del campionamento di Shannon
#### Definizione del teorema
Il **Teorema di Shannon** stabilisce la condizione necessaria per campionare correttamente un segnale continuo in modo che possa essere successivamente ricostruito senza perdita di informazione. La frequenza di campionamento ($F_c$) deve essere: $$F_c \geq 2F_{max}$$Dove $F_{max}$ è la massima frequenza contenuta nel segnale. 
#### Esempio pratico
Consideriamo una sinusoide con frequenza $F$: 
1. La frequenza del campionamento $F_c$ deve essere almeno il doppio della frequenza della sinusoide ($F_c = 2F$)
2. Se campioniamo a intervalli regolari ($\Delta T$), la relazione è: $$F_c = \frac 1{\Delta T}$$e $$F_c = 2F$$
Se la frequenza di campionamento è sufficientemente alta, è possibile ricostruire il segnale analogico originale partendo dai campioni discreti. In caso contrario, si verifica un fenomeno noto come **aliasing**, che rende impossibile la ricostruzione fedele del segnale.
#### Importanza della frequenza di campionamento
##### Scelta della frequenza
Non è possibile scegliere casualmente i campioni da un segnale continuo. È necessario che i campioni conservino il contenuto informativo essenziale. La scelta della frequenza di campionamento è cruciale per garantire che il segnale venga acquisito correttamente.
##### Esempio con MATLAB
Quando si lavora con strumenti come MATLAB, il valore di campionamento ($\Delta T$) corrisponde all’intervallo scelto tra due campioni consecutivi. Questo intervallo deve rispettare il teorema di Shannon per evitare perdite informative.
#### Conservazione del contenuto informativo: il campionamento
Il **teorema del campionamento** garantisce che possiamo ridurre un segnale continuo a un insieme minimo di campioni che conservano tutto il contenuto informativo del segnale. Ciò significa che, scegliendo il corretto intervallo di campionamento, non perdiamo informazioni significative.
Un segnale digitale a tempo discreto è definito su un dominio temporale discreto. La forma del segnale discreto segue quella continua (es. linea rossa nella rappresentazione), ma i valori sono presi solo in istanti specifici.
### Periodicità del segnale
#### Definizione di un segnale periodico
Un segnale si definisce **periodico** se esiste una costante positiva $T_0$ (detta periodo) tale che: $$f(t + T_0) = f(t) \quad \forall t$$Questa proprietà implica che il segnale si ripete ciclicamente, assumendo gli stessi valori a intervalli regolari.
#### Proprietà del segnale periodico
1. Il periodo è il più piccolo valore di ($T_0$) che soddisfa l'equazione detta
2. I segnali periodici mantengono la loro forma anche se traslati nel tempo.
3. Alcuni segnali possono essere generati tramite estensione periodica.
#### Trasformata di Fourier
Quando applichiamo la **Trasformata di Fourier** a un segnale, questa operazione lo trasforma in una rappresentazione periodica nello spazio delle frequenze. Questo rende possibile l’analisi spettrale del segnale.
#### Segnali periodici e aperiodici
La distinzione tra segnali periodici e aperiodici è fondamentale:
- **Segnali periodici**: Presentano una struttura regolare e ciclica.
- **Segnali aperiodici**: Non mostrano una ripetizione regolare e sono più comuni in molti ambiti applicativi, come l’analisi di dati biomedici.
#### Applicazioni nella biomedicina
La periodicità può essere associata a caratteristiche fisiologiche (es. ritmo cardiaco) o a patologie. L’analisi della periodicità consente di individuare anomalie nei segnali biomedici.
### Segnali deterministici e probabilistici
#### Segnali deterministici
Un segnale è **deterministico** se è completamente descrivibile tramite una funzione analitica nota. In altre parole:
- Ogni valore del segnale è prevedibile con certezza.
- La conoscenza dell’espressione matematica consente di prevedere l’andamento futuro del segnale.
**Esempi**:
- Segnali sinusoidali.
- Funzioni analitiche ben definite.
##### Proprietà
Grazie alla loro prevedibilità, i segnali deterministici sono ideali per studi teorici e simulazioni, poiché non presentano incertezze nei loro valori.
#### Segnali probabilistici
Un segnale è **probabilistico** se non è possibile descriverlo completamente con una funzione analitica deterministica. In questi casi:
- I valori del segnale sono modellati attraverso funzioni di probabilità.
- L’ampiezza del segnale non è prevedibile con precisione, ma si può stimare attraverso distribuzioni statistiche.
##### Applicazioni
I segnali probabilistici trovano largo impiego in ambiti come la modellazione di dati biomedici, dove è spesso impossibile ottenere descrizioni analitiche esatte. Questo approccio consente di ottenere modelli approssimativi utili per analisi e previsioni.
##### Segnali casuali e analisi probabilistica
I segnali casuali non possono essere previsti con certezza assoluta. Il loro comportamento è descritto in termini probabilistici, utilizzando variabili aleatorie per modellarne le caratteristiche. Questo approccio consente di stimare il comportamento medio del segnale, piuttosto che predire ogni valore specifico.
I valori di un segnale casuale non sono determinabili con precisione, ma possono essere stimati analizzando i valori medi. Questi segnali sono realizzazioni di processi stocastici, modellabili attraverso leggi probabilistiche.
##### Applicazioni dei modelli stocastici
I modelli probabilistici sono particolarmente utili in ambiti in cui non è possibile una descrizione analitica completa, come nei segnali biomedici. La modellazione probabilistica consente di rappresentare questi segnali in termini di medie, varianze e altre metriche statistiche.
### Norme e misure dei segnali
#### Concetto di norma
La norma è una misura matematica che quantifica la grandezza di un segnale. Un esempio semplice di norma è il valore assoluto, ma il concetto può essere generalizzato per misurare l’ampiezza, l’energia o la potenza di un segnale.
- **Norma e Valore Medio**: In molti casi, la norma può essere utilizzata come un indicatore della grandezza media del segnale su un intervallo specifico.
#### Energia del segnale
L’energia di un segnale è definita come l’area sottesa dalla curva del modulo quadro del segnale su tutto il tempo considerato. In termini matematici: $$E = \int_{-\infty}^{+\infty}|f(t)|^2dt$$L’energia rappresenta una misura globale del contenuto del segnale.
#### Potenza del segnale
La potenza di un segnale è definita come il valore medio dell’energia calcolata su un intervallo finito. In termini matematici: $$P = \lim_{T \rightarrow \infty}\frac1{2T}\int_{-T}^{+T}|f(t)|^2dt$$A differenza dell’energia, la potenza è una misura media che considera la densità di energia su un intervallo.
#### Segnali di energia vs. segnali di potenza
- **Segnali di Energia**: Hanno un valore finito di energia totale ma una potenza media nulla su un intervallo infinito. Sono tipici di segnali che esistono per un periodo limitato di tempo.
- **Segnali di Potenza**: Hanno energia infinita ma una potenza media finita, come i segnali periodici.
### Esempi ed applicazioni
#### Calcolo dell'energia e della potenza
Per un segnale reale:
1. **Energia**: Si calcola integrando il modulo quadro del segnale su tutto il tempo disponibile.
2. **Potenza**: Si calcola integrando il modulo quadro su un intervallo finito e poi dividendo per la durata dell’intervallo, prendendo infine il limite per un intervallo infinito.
#### Utilità pratica
Questi concetti sono fondamentali nell'analisi e nella progettazione di sistemi di elaborazione del segnale, sia in ambito teorico che applicativo, come per segnali biomedici e culturali.