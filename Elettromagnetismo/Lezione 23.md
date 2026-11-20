	# Strumenti per analisi dei circuiti
Gli strumenti per l'analisi dei circuiti servono a semplificare e verificare il comportamento dei circuiti elettrici, collegandosi a concetti fondamentali studiati in precedenza, come gli originatori reali. Tra i teoremi principali per i circuiti lineari troviamo il **principio di sovrapposizione degli effetti (PSE)**, un concetto applicabile non solo ai circuiti elettrici ma a diversi fenomeni fisici che rispettano la linearità.
## Principio di sovrapposizione degli effetti
![[image-1398.png]]
Per i circuiti lineari, cioè circuiti composti da elementi passivi lineari e generatori, il principio di sovrapposizione degli effetti afferma che l'effetto complessivo di tutte le cause è uguale alla somma degli effetti causati singolarmente da ciascuna causa, considerando le altre spente.
Matematicamente, per un sistema lineare: $$\text{Se } x_1 \rightarrow y_1 \text{ e } x_2 \rightarrow y_2, \text{ allora } \alpha x_1 + \beta x_2 \rightarrow \alpha y_1 + \beta y_2$$
## Cause ed effetti nei circuiti
Nel contesto dei circuiti:
- **Cause**: Sono rappresentate dai generatori indipendenti.
- **Effetti**: Sono le grandezze elettriche, come tensioni e correnti nei rami del circuito.
Quando un circuito lineare contiene più generatori indipendenti, le grandezze elettriche si possono calcolare come somma lineare dei contributi di ciascun generatore considerato singolarmente, con tutti gli altri generatori spenti.
### Applicazioni del PSE
Il PSE è valido esclusivamente per circuiti lineari ed è utile per calcolare tensioni e correnti. Tuttavia, **non si applica alla potenza**, poiché questa è una grandezza non lineare. Ad esempio, la potenza: $$P = V \cdot I$$Non rispetta la linearità, quindi deve essere calcolata separatamente una volta determinate le tensioni e correnti
### Procedura per applicare il PSE
![[image-1399.png]]
1. **Spegni tutti i generatori indipendenti tranne uno**. Risolvi il circuito per quel singolo generatore.
2. **Registra le tensioni e correnti** determinate in questa configurazione.
3. Ripeti il processo per ciascun generatore indipendente, spegnendo ogni volta tutti gli altri.
4. **Somma i contributi** ottenuti da ciascun generatore per determinare le tensioni e correnti totali.
Questo metodo consente di suddividere un problema complesso in sottoproblemi più semplici, facilitando l'analisi.
### Esempio pratico
![[image-1400.png]]
Consideriamo un circuito con due generatori indipendenti. Applicando il principio di sovrapposizione degli effetti:
1. Spegniamo il generatore di corrente e analizziamo il circuito con il generatore di tensione attivo.
2. Successivamente, spegniamo il generatore di tensione e analizziamo il circuito con il generatore di corrente attivo.
3. Calcoliamo i contributi di tensione e corrente per ogni configurazione.
4. Sommiamo i contributi ottenuti per determinare il comportamento complessivo del circuito.
Questa procedura permette di suddividere il problema originale in due sottoproblemi, rendendo più agevole la soluzione.
### Analisi del caso con generatore di corrente
Consideriamo un circuito con un generatore di corrente. Quando il generatore di corrente è attivo, la situazione si semplifica notevolmente: il circuito può essere rappresentato da un'unica resistenza equivalente, calcolata come somma dei resistori in serie. La corrente può essere determinata tramite la formula: $$I = \frac V {R_{eq}}$$Dove $R_{eq}$ è la resistenza equivalente. 
Successivamente, possiamo calcolare la tensione e la corrente sui singoli resistori. Per esempio, per il resistore $R_2$, la tensione sarà data da: $$V_{R_2} = I \cdot R_2$$Questo rappresenta il contributo del generatore di corrente al comportamento del circuito. 
### Analisi del caso con generatore di tensione
Quando il generatore di tensione è spento, esso viene modellato come un cortocircuito, cioè la differenza di potenziale ai suoi capi è posta a zero ($V = 0$). In questa configurazione, possiamo analizzare il circuito come un partitore di corrente. 
Per il partitore di corrente, il contributo di ogni generatore è determinato separatamente, e i risultati vengono poi sommati. Questa procedura consente di ottenere sia la corrente che la tensione per ciascun elemento del circuito.
### Applicazione della sovrapposizione con generatori di diversa natura
Un aspetto importante del principio di sovrapposizione è che non impone restrizioni sul tipo di generatori utilizzati. Ad esempio:
- Un generatore potrebbe essere sinusoidale, descritto da: $$V_g(t) = \cos(\omega t + \phi)$$
- L'altro generatore potrebbe essere un'onda quadra. 
Anche in presenza di generatori di diversa natura o frequenza, il principio di sovrapposizione rimane valido. Si analizzano i contributi dei generatori separatamente, spegnendo ciascun generatore a turno, e si sommano i risultati finali.
### Semplificazioni con generatori reali
![[image-1401.png]]
Quando un circuito include generatori reali, questi possono essere modellati in modo equivalente. Ad esempio, due generatori reali con resistenze interne possono essere rappresentati da un unico generatore di corrente reale, con: $$I_g = \frac {V_g}{R_1}$$Dove $V_g$ è la tensione del generatore e $R_1$ la resistenza interna. 
### Esempio di sostituzione con generatore reale
Consideriamo un circuito in cui vogliamo calcolare le grandezze elettriche su $R_2$. . Supponiamo che i generatori possano essere rappresentati da un unico generatore reale di corrente. In questo caso:
1. Sostituiamo i generatori con un generatore reale equivalente, in cui la resistenza interna rimane invariata ($R_1$)
2. La corrente del generatore equivalente è data da: $$I_g = \frac {V_g} {R_1}$$
3. Analizziamo il circuito come un semplice partitore di corrente. 
Se il circuito include $R_2$, questa resistenza non può essere modificata perchè rappresenta l'elemento di interesse. In questo modo, la configurazione risulta equivalente a un singolo generatore di corrente accoppiato con resistore $R_2$
#### Partitore di corrente per il circuito equivalente
![[image-1402.png]]
Nel circuito equivalente, la corrente si distribuisce in base alle resistenze presenti, seguendo la legge del partitore di corrente. Per calcolare le correnti, possiamo utilizzare: $$I_{R_2} = \frac{R_1}{R_1 + R_2} \cdot I_g$$Dove $I_{R_2}$ è la corrente che attraversa $R_2$
### Semplificazione dei circuiti e principio di sovrapposizione
In circuiti complessi, possiamo semplificare l’analisi utilizzando tecniche come il **principio di sovrapposizione degli effetti** e la **sostituzione dei generatori**. Queste metodologie consentono di ridurre la complessità del circuito concentrandosi sugli elementi di interesse. Ad esempio, nel caso di un partitore di corrente, possiamo rappresentare una porzione del circuito in modo semplificato per calcolare le correnti o le tensioni desiderate.
#### Esempio di semplificazione con generatori reali
Consideriamo un circuito con due generatori. Se siamo interessati solo al comportamento di $R_1$ o $R_2$, possiamo sostituire gli altri elementi con un generatore reale equivalente. Questa sostituzione permette di rappresentare una rete complessa con un unico generatore e un resistore equivalente, semplificando i calcoli
Per esempio, al corrente su $R_1$ può essere calcolata come: $$I_{R_1} = \frac {V_g - V_{CR}} {R_1}$$Dove
- $V$ è la tensione del generatore
- $V_{CR}$ è la tensione ai capi del resistore equivalente. 
### Concetto di modellizzazione e semplificazione
La semplificazione è particolarmente utile in tutti i contesti dove vogliamo studiare solo una porzione del sistema. Possiamo eliminare o rappresentare in modo più semplice tutto ciò che non ci interessa, mantenendo le proprietà rilevanti per l'analisi.
Ad esempio, se paragoniamo un circuito elettrico a un modello biomeccanico, possiamo studiare il comportamento del braccio senza modellare dettagliatamente la spalla. In questo caso, la spalla può essere rappresentata da un modello equivalente, che fornisca informazioni utili al funzionamento complessivo ma senza dipendere dal tipo di braccio.
### Dualità nei circuiti: teorema di Thévenin e Teorema di Norton
Esistono due teoremi fondamentali per la semplificazione dei circuiti:
1. **Teorema di Thévenin**.
2. **Teorema di Norton**.
Entrambi permettono di sostituire una rete complessa con un modello equivalente più semplice.
#### Teorema di Thévenin
Il teorema di Thévenin afferma che **una porzione lineare di un circuito** può essere sostituita da:
- **Un generatore di tensione** $V_{th}$ (tensione di Thévenin)
- **Un resistore in serie** $R_{th}$ (resistenza di Thévenin)
La tensione di Thévenin $V_{th}$ è la tensione a vuoto ai terminali del circuito, mentre la resistenza di Thévenin $R_{th}$ è la resistenza equivalente vista dagli stessi terminali quando i generatori indipendenti sono spenti. 
Matematicamente, possiamo calcolare: $$V_{th} = V_{vuoto}, \quad R_{th} = R_{eq}$$
#### Teorema di Norton
Il teorema di Norton è duale rispetto a quello di Thévenin e afferma che **una porzione lineare di un circuito** può essere sostituita da:
- **Un generatore di corrente** $I_{no}$ (corrente di Norton)
- **Un resistore in parallelo** $R_{no}$ (resistenza di Norton)
La corrente di Norton $I_{no}$ è la corrente di cortocircuito ai terminali del circuito, mentre $R_{no}$ è la stessa resistenza equivalente calcolata nel teorema di Thévenin. 
#### Applicazione pratica dei teoremi
I teoremi di Thévenin e Norton trovano applicazione in molte situazioni ingegneristiche, poiché permettono di isolare e semplificare una parte del circuito senza perdere informazioni significative. Ad esempio:
- Se una sezione del circuito rappresenta "la spalla" (nella metafora biomeccanica), possiamo sostituirla con un generatore equivalente, indipendente dal "tipo di braccio" collegato.
- Questo rende l’analisi più generale e applicabile a molteplici scenari.
## Generatore reale di Thévenin: concetto ed applicazioni
![[image-1405.png]]
Il generatore reale di Thévenin è un modello equivalente che può rappresentare **qualsiasi circuito lineare complesso**, indipendentemente dalla quantità e disposizione degli elementi resistivi e attivi. Questo approccio consente di semplificare notevolmente l'analisi dei circuiti lineari, sostituendoli con un generatore di tensione ideale e una resistenza in serie.
### Sostituzione e perdita di informazioni
La sostituzione di una parte di un circuito con il generatore di Thévenin è molto potente, ma comporta una perdita di informazioni. In particolare, il dettaglio su ciò che accade all'interno della parte sostituita viene completamente eliminato. Pertanto, questa tecnica è utile solo quando l'analisi è focalizzata su una porzione specifica del circuito esterno alla parte sostituita.
Ad esempio, se il nostro obiettivo è studiare il "braccio" (in una metafora biomeccanica), possiamo rappresentare la "spalla" con un modello semplificato. Se invece siamo interessati al funzionamento interno della "spalla", non possiamo utilizzare questa tecnica.
#### Principio fondamentale: porta del circuito
Qualsiasi circuito lineare può essere sostituito da un generatore di Thévenin con due parametri fondamentali:
1. **La tensione di Thévenin** ($V_{th}$) è la tensione a vuoto misurata ai terminali della parte sostituita
2. **La resistenza di Thévenin** ($R_{th}$): la resistenza equivalente vista dai terminali del cirucito con tutti i generatori interni spenti
Questa rappresentazione è valida indipendentemente dal carico collegato, poichè i parametri $V_{th}$ e $R_{th}$ sono determinati a carico scollegato. 
#### Calcolo dei parametri di Thévenin
##### Tensione di Thévenin ($V_{th}$)
![[image-1406.png]]
Per calcolare $V_{th}$, si procede così: 
- Si scollega il carico del circuito. 
- Si misura la tensione a vuoto ai terminali
Matematicamente: $$V_{th} = V_{vuoto}$$
##### Resistenza di Thévenin ($R_{th}$)
![[image-1407.png]]
Per calcolare $R_{th}$
- Si scollega il carico
- Si spengono tutti i generatori interni. 
	- I generatori di tensione sono sostituiti da cortocircuiti
	- I generatori di corrente sono sostituiti da circuiti aperti
- Si misura la resistenza equivalente vista dai terminali. 
Matematicamente: $$R_{th} = R_{eq}$$
#### Retta di carico
![[image-1408.png]]
Un aspetto cruciale nella validazione del modello di Thévenin è il confronto della **retta di carico**. La retta di carico è una rappresentazione grafica che descrive come varia la tensione ai terminali del circuito in funzione della corrente fornita al carico.
Per dimostrare l’equivalenza tra un circuito generico e il suo modello di Thévenin:
1. Si verifica che entrambi abbiano la stessa retta di carico.
2. Se la retta di carico coincide, i due circuiti sono equivalenti.
La retta di carico per il generatore reale è data da: $$V = V_{th} - I \cdot R_{th}$$
##### Applicazioni del modello di Thévenin
Il modello di Thévenin è estremamente utile in molte applicazioni pratiche, tra cui:
- **Analisi semplificata di circuiti complessi:** Una volta ottenuto il modello equivalente, è possibile concentrarsi sull’interazione tra il generatore equivalente e il carico.
- **Progettazione di sistemi:** Permette di ottimizzare il carico per massimizzare o minimizzare determinate grandezze (ad esempio, la potenza trasferita).
- **Diagnosi dei circuiti:** Riduce la complessità dell’analisi, facilitando l’identificazione di problemi.
#### Resistenza di Thévenin: concetto fondamentale
La **resistenza di Thévenin** ($R_{th}$) è la resistenza equivalente vista dai terminali del circuito, calcolata quando tutti i generatori interni sono disattivati. Questa grandezza è definita come il rapporto tra la tensione ai terminali $V_{AB}$ e la corrente $I_{AB}$ $$R_{th} = \frac {V_{AB}} {I_{AB}}$$In termini pratici $R_{th}$ rappresenta la pendenza della **retta di carico** associata al circuito. Se il circuito originale è lineare, la retta di carico è determinata da due punti: la **tensione di Thévenin** $V_{th}$ e la **resistenza di Thévenin** ($R_{th}$)
#### Modello equivalente di Thévenin
Un circuito generico, per quanto complesso, può essere sostituito da un modello equivalente di Thévenin, composto da:
1. **Un generatore di tensione** $V_{th}$, pari alla tensione a vuoto ai terminali del circuito.
2. **Un resistore** $R_{th}$, pari alla resistenza equivalente vista dagli stessi terminali quando i generatori interni sono spenti. 
Questa sostituzione semplifica l'analisi dei circuiti, poiché permette di concentrarsi solo sugli elementi di interesse senza perdere di generalità.
#### Calcolo di $V_{th}$
![[image-1409.png]]
La **tensione di Thévenin** $V_{th}$​ è calcolata scollegando il carico dal circuito e misurando la tensione a vuoto ai terminali. Ad esempio, per un circuito con un generatore $V_g$​ e una resistenza $R_1$​, possiamo usare la legge di Kirchhoff delle tensioni (KVL) lungo una maglia: $$V_g - V_{th} - I_G R_1 = 0$$Da cui: $$V_{th} = V_g - I_g R_1$$Se invece applichiamo la **sovrapposizione degli effetti**, possiamo considerare:
1. Il contributo del generatore di tensione $V_g$, spegnendo il generatore di corrente. In questo caso, $V_{th} = V_g$
2. Il contributo del generatore di corrente $I_g$, spegnendo il generatore di tensione. In questo caso, $V_{th} = I_g R_1$
La somma dei deu contributi fornisce: $$V_{th} = V_g + I_g R_1$$
#### Calcolo di $R_{th}$
Per calcolare $R_{th}$
1. Si spengono tutti i generatori interni:
    - I generatori di tensione sono sostituiti da cortocircuiti.
    - I generatori di corrente sono sostituiti da circuiti aperti.
2. Si misura la resistenza equivalente vista dai terminali.
Ad esempio, in un circuito con un resistore $R_1$ e un generatore ideale di tensione, $R_{th}$ coincide con $R_1$
#### Applicazioni del modello di Thévenin
![[image-1410.png]]
Il modello di Thévenin consente di ridurre l’analisi di circuiti complessi a semplici operazioni. Vediamo un esempio pratico:
- Siamo interessati alla tensione e corrente su un resistore $R_2$​ collegato a una rete complessa.
- Sostituiamo l’intera rete con il suo equivalente di Thévenin ($V_{th}$​ e $R_{th}$​).
- Il circuito risultante è composto da $R_{th}$ e $R_2$​ in serie, con un generatore $V_{th}$​. Possiamo ora calcolare facilmente corrente e tensione su $R_2$​.
#### Altri approcci di analisi
Oltre al modello di Thévenin, possiamo utilizzare altre tecniche per risolvere i circuiti, come:ù
1. **Sovrapposizione degli effetti**:
    - Spegnendo un generatore alla volta, analizziamo i contributi individuali.
    - Sommiamo i risultati per ottenere la soluzione completa.
2. **Trasformazione in un generatore reale di corrente**:
    - Convertiamo il modello equivalente di Thévenin in un generatore reale di corrente con una resistenza in parallelo.
### Analisi del circuito con generatori reali e teorema di Norton
#### Calcolo della tensione e corrente nei circuiti
Consideriamo un circuito lineare con un generatore di tensione $V_g$, un resistore $R_1$ e un generatore di corrente $I_g$. La tensione complessiva ai capi del resistore $R_1$ può essere calcolata sommando i contributi di $V_g$ e $I_g R_1$. In particolare, la tensione è data da: $$V = I_g R_1 + V_g$$La corrente che attraversa il resistore $R_1$ moltiplicata per $R_1$ produce una caduta di tensione. Utilizzando questo principio, possiamo calcolare facilmente le tensioni e correnti in qualche ramo del circuito. 
#### Calcolo della resistenza equivalente
Per calcolare la resistenza equivalente $R_{eq}$ del circuito: 
- **Spegnere tutti i generatori**:
    - I generatori di tensione sono sostituiti da cortocircuiti.
    - I generatori di corrente sono sostituiti da circuiti aperti.
- **Determinare la resistenza vista dal generatore**. Ad esempio, se il generatore vede solo $R_1$, allora: $$R_{eq} = R_1$$
#### Teorema di Norton
![[image-1411.png]]
Il **teorema di Norton** afferma che **qualsiasi circuito lineare accessibile da due terminali** $A$ e $B$ può essere sostituito con un circuito equivalente formato da:
1. **Un generatore di corrente** $I_N$, pari alla corrente di cortocircuito tra i terminali $A$ e  $B$.
2. **Un resistore** $R_N$, pari alla resistenza equivalente vista dai terminali $A$ e $B$ quando tutti i generatori interni sono spenti. 
![[image-1412.png]]
Matematicamente la resistenza di Norton $R_N$ è identica a quella di Thévenin $R_{th}$, mentre la corrente di Norton $I_N$ è data da: $$I_N = \frac{V_{th}}{R_{th}}$$
#### Dualità fra Thévenin e Norton
Il teorema di Norton è il duale del teorema di Thévenin. Entrambi i teoremi permettono di rappresentare un circuito lineare in modo equivalente, ma con modelli diversi:
- **Thévenin**: utilizza un generatore di tensione in serie con un resistore.
- **Norton**: utilizza un generatore di corrente in parallelo con un resistore.
La trasformazione tra i due modelli è basata sull'equivalenza della potenza fornita dal circuito equivalente: $$V_{th} = I_N R_N, \quad R_{th} = R_N$$
#### Dimostrazione grafica del teorema di Norton
![[image-1413.png]]
Il comportamento del circuito è descritto dalla sua **retta di carico**, che rappresenta la relazione tra la tensione $V$ e la corrente $I$ ai terminali. La retta di carico passa attraverso due punti: 
- La **tensione a vuoto** ($V_{th}$)
- La **corrente di cortocircuito** ($I_N$)
La pendenza della retta è determinata dalla resistenza equivalente: $$R_{eq} = \frac{V_{th}}{I_N}$$Questa rappresentazione dimostra che il circuito lineare originale e il modello di Norton producono esattamente la stessa retta di carico, confermando l'equivalenza tra i due.
#### Applicazioni pratiche del Teorema di Norton
![[image-1414.png]]
Il modello di Norton è particolarmente utile quando si analizzano circuiti con carichi variabili. Ad esempio:
1. **Determinazione della corrente e tensione sul carico**:
    - Una volta sostituito il circuito originale con il modello di Norton, la corrente e la tensione sul carico possono essere calcolate facilmente.
2. **Ottimizzazione della potenza trasferita**:
    - La potenza massima è trasferita al carico quando la resistenza del carico è uguale alla resistenza di Norton ($R_L = R_N$)
#### Evoluzione e storia del Teorema di Norton
Il teorema di Norton e il teorema di Thévenin, sebbene strettamente correlati, sono stati sviluppati in momenti storici diversi. Il teorema di Norton fu introdotto circa **70 anni dopo** quello di Thévenin, mostrando come la scienza progredisca gradualmente, anche per concetti apparentemente semplici.
#### Sostituzione di circuiti lineari: Thévenin e Norton
![[image-1415.png]]
Qualsiasi **circuito lineare**, indipendentemente dalla complessità, può essere sostituito con un generatore equivalente. Tale generatore può essere:
- **Un generatore reale di corrente** (modello di Norton), o
- **Un generatore reale di tensione** (modello di Thévenin).
I parametri di questi modelli, ovvero il generatore ideale e la resistenza equivalente, possono essere determinati utilizzando tecniche specifiche come la misurazione della **tensione a vuoto** e della **corrente di cortocircuito**.
#### Calcolo della tensione e della corrente
Per determinare i parametri di Norton o Thévenin, si seguono i seguenti passi: 
1. **Misurare la tensione a vuoto** ($V_{th}$)
   Si scollega il carico del cirucito e si misura la tensione ai terminali aperti$$V_{th} = V_{vuoto}$$
2. **Misurare la corrente in cortocircuito** ($I_N$)
   Si scollega un cortocircuito ai terminali del circuito e si misura la corrente. $$I_N = \text{corrente in cortocircuito}$$
3. **Calcolare la resistenza equivalente** $R_{eq}$:
   La resistenza è data dal rapporto fra $V_{th}$ e $I_N$$$R_{eq} = \frac{V_{th}}{I_N}$$
#### Dualità fra Thévenin e Norton
I modelli di Thévenin e Norton sono **equivalenti** e interscambiabili, purché siano soddisfatte le seguenti condizioni:
- La resistenza equivalente di Thévenin ($R_{\text{th}}$​) è uguale a quella di Norton ($R_N$​): $R_{\text{th}} = R_N$​.
- La tensione a vuoto $V_{\text{th}}$​ e la corrente di cortocircuito $I_N$​ sono legate dalla relazione: $$V_{th} = I_NR_N$$
Questa equivalenza garantisce che ogni circuito lineare può essere rappresentato da uno dei due modelli, in base alle preferenze dell’utente o alla convenienza nella risoluzione del problema.
#### Rappresentazioni diverse, stessa equivalenza
Indipendentemente dalla scelta tra i modelli di Thévenin e Norton, i risultati ottenuti saranno equivalenti. Per un circuito lineare accessibile da due terminali, le seguenti rappresentazioni sono perfettamente intercambiabili:
- Modello di Thévenin ($V_{th}$, $R_{th}$)
- Modello di Norton ($I_N, R_N$)
- Parametri misurati direttamente ($V_{vuoto}$ e $I_{cortocircuito}$). 
La scelta del modello dipende dalla semplicità che si vuole ottenere nella rappresentazione o nei calcoli. 
### Dualità fra Thévenin e Norton
I modelli di **Thévenin** e **Norton** sono interscambiabili e si basano sul principio di equivalenza. Vediamo come ottenere i modelli equivalenti partendo da diverse configurazioni.
#### Da generatore reale di tensione a modello di Norton
Partendo da un generatore reale di tensione, possiamo calcolare la **corrente di cortocircuito** ($I_N$) applicando la legge di Ohm: $$I_N = \frac{V_g}{R_g}$$Dove: 
- $V_g$ è la tensione del generatore reale
- $R_g$ è la resistenza interna del generatore. 
#### Da generatore reale di corrente a modello di Thévenin
Partendo da un generatore reale di corrente, possiamo calcolare la **tensione a vuoto** ($V_{th}$): $$V_{th} = I_g R_g$$Dove: 
- $I_g$ è la corrente del generatore reale. 
- $R_g$ è la resistenza interna
Questa relazione evidenzia che i due modelli sono perfettamente equivalenti: un generatore reale di tensione può essere rappresentato come un generatore reale di corrente e viceversa.
#### Sovrapposizione degli effetti e principio di linearità
![[image-1416.png]]
La **sovrapposizione degli effetti** è uno dei principi fondamentali per l'analisi dei circuiti lineari. Questo principio si basa su:
- **Additività**: L'effetto totale è la somma degli effetti causati dai singoli generatori, considerati separatamente.
- **Omogeneità**: Una variazione proporzionale nelle cause produce una variazione proporzionale negli effetti.
In combinazione con i teoremi di Thévenin e Norton, la sovrapposizione degli effetti permette di sostituire qualsiasi porzione di un circuito con:
1. Un generatore reale di tensione ($V_{th}, R_{th}$). 
2. Un generatore reale di corrente ($I_N, R_N$)