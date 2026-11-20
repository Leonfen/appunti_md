# Differenze fra circuiti passivi ed attivi
Nella scorsa lezione, abbiamo analizzato come i circuiti **attivi**, a differenza di quelli **passivi**, utilizzano una sorgente esterna di alimentazione. Questa caratteristica consente loro di amplificare segnali molto piccoli provenienti, ad esempio, da sensori o altre sorgenti. L'amplificazione è essenziale, poiché molti circuiti richiedono livelli di segnale specifici per funzionare correttamente.
Gli amplificatori, così denominati per la loro funzione primaria, sono componenti caratterizzati da parametri specifici come il **guadagno in tensione**, in corrente e in potenza. È importante ricordare che nei circuiti **passivi**, formati solo da componenti come resistenze e induttanze, il guadagno di potenza è sempre minore o uguale a 1, poiché non hanno una sorgente di alimentazione esterna.
## Sorgenti, carichi e sistemi in cascata
In un sistema elettronico generico, possiamo individuare diverse sorgenti e carichi che si possono ulteriormente suddividere in sottosistemi. Ogni sottosistema funge da sorgente per il sottosistema successivo, creando una struttura a cascata.
- **Sorgente**: Un circuito o dispositivo che genera un segnale di interesse, come un sensore di temperatura o di luminosità.
- **Carico**: Un trasduttore o un circuito di uscita che utilizza il segnale generato per eseguire un'azione o elaborare ulteriormente i dati.
### Amplificatori ideali: caratteristiche e modelli
In un amplificatore **ideale**, il segnale di uscita è influenzato esclusivamente dal segnale di ingresso e dal guadagno. Questo implica che il comportamento dell’amplificatore non sia condizionato:
1. Dal **carico**, grazie a una resistenza di uscita $R_O = 0$
2. Dalla sorgente di ingresso, garantendo una resistenza di ingresso $R_I \rightarrow \infty$ 
In realtà, gli amplificatori reali non possiedono queste caratteristiche ideali. Tuttavia, possiamo modellare il comportamento del circuito introducendo alcune semplificazioni:
- La resistenza di ingresso $R_I$ deve essere molto alta, preferibilmente prossima ad infinito. 
- La resistenza di uscita $R_O$ deve essere molto bassa, teoricamente pari a zero. 
### Modello di amplificatore con generatore di tensione controllato
Per rappresentare un amplificatore reale, utilizziamo un modello composto da:
1. **Resistenza di ingresso** $R_I$: rappresenta l'impedenza vista all'ingresso del circuito e dovrebbe essere alta. 
2. **Generatore di tensione controllato in tensione**: la tensione generata è proporzionale alla tensione in ingresso. 
3. **Resistenza di uscita $R_O$**: deve essere molto bassa per minimizzare l'influenza sul carico collegato. 
Il guadagno $A_V$, espresso come il rapporto fra tensione di uscita e di ingresso, può essere scritto come: $$A_V = \frac{V_{out}}{V_{in}}$$Dove:
- $V_{out}$: tensione in uscita
- $V_{in}$ tensione in ingresso. 
In pratica, le caratteristiche ideali non sono mai completamente raggiunte. Le resistenze di ingresso e uscita saranno finite e non rispettivamente infinite o nulle. Tuttavia, attraverso il design e la configurazione, possiamo avvicinarci a questi valori ottimali per massimizzare le prestazioni del circuito.
### Trasferimento di potenza e matching del carico
In un sistema reale, dove la resistenza di uscita $R_O$ dell'amplificatore non è paria  zero, il trasferimento massimo di potenza al carico $R_L$ si ottiene quando $R_L$ è uguale a $R_O$. Questa tecnica di ottimizzazione del carico, nota come **matching**, è essenziale per garantire il massimo rendimento energetico. 
### Amplificatori e funzioni di filtraggio
Oltre alla funzione principale di amplificazione, gli amplificatori possono anche svolgere il ruolo di **filtri attivi**. Idealmente, il guadagno di un amplificatore dovrebbe essere costante su tutte le frequenze. Tuttavia, in realtà, questo non avviene a causa degli effetti di componenti parassite, come capacità e induttanze, che influenzano il comportamento del circuito.
Per caratterizzare la frequenza oltre la quale il guadagno comincia a diminuire, si utilizza il concetto di **frequenza di taglio**. Questa è definita come il punto in cui il guadagno scende al valore $\frac 1 {\sqrt 2}$ del guadagno nominale. Generalmente, gli amplificatori agiscono come **filtri passa-basso**, mantenendo il guadagno nominale fino alla frequenza di taglio, oltre la quale il guadagno diminuisce progressivamente. 
### Effetti dell'accoppiamento capacitivo
Il comportamento di un amplificatore può variare in base alla presenza di accoppiamenti capacitivi:
1. **Senza accoppiamento capacitivo**: Il segnale di ingresso è collegato direttamente all’amplificatore, preservando tutte le frequenze.
2. **Con accoppiamento capacitivo**: Inserendo una capacità tra il segnale di ingresso e l’amplificatore, le basse frequenze vengono attenuate. Questo comporta:
    - Una riduzione del guadagno alle basse frequenze.
    - Un guadagno nominale alle frequenze intermedie.
    - Una successiva attenuazione alle alte frequenze.
In sintesi, l’accoppiamento capacitivo trasforma il comportamento del circuito in un **filtro passa-banda**.
#### Amplificatori differenziali e soppressione del rumore
Gli **amplificatori differenziali** sono particolarmente utili per eliminare il rumore comune che può influenzare entrambi i terminali di ingresso. Questo tipo di amplificazione si basa sulla differenza tra due segnali di ingresso, eliminando i contributi comuni come il rumore.
Per esempio, se i segnali di ingresso sono: $$V_a = V_s + V_{\text{rumore}}, \quad V_b = V_r + V_{\text{rumore}}$$La differenza fra i segnali è: $$\Delta V = V_a - V_b = (V_s + V_{\text{rumore}}) - (V_r + V_{\text{rumore}})$$Il termine $V_{\text{rumore}}$ si annulla, lasciando solo la differenza $V_s - V_r$, che rappresenta il segnale utile. Questo approccio rende gli amplificatori differenziali ideali per ambienti rumorosi. 
#### Amplificatori operazionali: componente versatile
Gli **amplificatori operazionali** (op-amp) sono tra i componenti più versatili e utilizzati in elettronica. Essi consentono di eseguire operazioni matematiche, come somma, sottrazione e integrazione, sui segnali elettrici. Questi componenti sono disponibili in diversi formati, inclusi package **SMT (Surface Mount Technology)** per applicazioni mobili o tradizionali con pin da saldare.
Gli amplificatori operazionali possono essere forniti come unità singole o multiple (doppie, quadruple, ecc.), a seconda delle necessità progettuali. La loro ampia diffusione li rende essenziali in molte applicazioni elettroniche.
#### Utilizzo efficiente dello spazio nei chip
Quando dobbiamo amplificare o manipolare segnali, possiamo scegliere chip con configurazioni diverse per ottimizzare lo spazio. Ad esempio, un singolo amplificatore in un package occupa più spazio rispetto a un chip che contiene più amplificatori (due, quattro, o sei), poiché questi condividono connessioni comuni, come la massa. Questa condivisione riduce lo spreco di spazio e rende i design più compatti ed efficienti.
#### Amplificatori operazionali: principi di funzionamento
Un **amplificatore operazionale** (op-amp) amplifica la differenza tra i due terminali di ingresso: $V_+$ (non invertente) e $V_-$ (invertente). Nel modello ideale: 
- Il guadagno $A_V$ è infinitio
- La resistenza di ingresso è infinita
- La resistenza di uscita è zero. 
In pratica, queste condizioni non sono mai completamente rispettate, ma costituiscono una base teorica per comprendere il funzionamento del componente. 
#### Configurazione base: non invertente ed invertente
Gli amplificatori operazionali possono essere configurati in due modi principali: 
##### Configurazione non invertente
- Il segnale di ingresso è applicato al terminale $V_+$, mentre $V_-$ è collegato attraverso una rete di retroazione
- Questa configurazione amplifica il segnale senza invertire la fase
- La retroazione serve a stabilire il guadagno, che è dato dalla formula: $$A_V = 1 + \frac{R_1}{R_2}$$Dove:
	- $R_1$ e $R_2$ sono le resistenze della rete di retroazione
##### Configurazione invertente 
- Il segnale di ingresso è applicato al terminale $V_-$, mentre $V_+$ è collegato a massa
- Questa configurazione amplifica il segnale invertendone la fase di 180°
- Anche in questo caso, il guadagno è determinato dalla rete di retroazione e segue la relazione: $$A_V = -\frac{R_1}{R_2}$$
#### Condizione del nodo virtuale
Un concetto fondamentale negli op-amp è il **nodo virtuale**, che si verifica quando i due ingressi ($V_+$ e $V_-$) sono idealmente allo stesso potenziale elettrico, pur non essendo fisicamente collegati. La condizione è garantita dal guadagno elevato dell'op-amp e dalla retroazione negativa. Essa è essenziale per il corretto funzionamento del circuito e per determinare il comportamento del segnale amplificato. 
#### Stabilità del guadagno
Il guadagno di un op-amp è determinato dalle resistenze della rete di retroazione. Per garantire stabilità e precisione:
1. Si scelgono resistenze con valori stabili e indipendenti da fattori esterni come temperatura o tensione.
2. La configurazione può essere adattata in base all’applicazione, modulando il rapporto $R_1/R_2$
### Retroazione e controllo dell'uscita
La retroazione è il meccanismo che collega l'uscita al terminale di ingresso invertente. Questo processo permette di:
- Controllare il guadagno.
- Stabilizzare il segnale di uscita.
- Migliorare la linearità del circuito.
Nel caso della configurazione invertente, la retroazione è applicata direttamente sul terminale negativo, mentre nella configurazione non invertente collega l'uscita al terminale invertente.
#### Concetto di retroazione e configurazioni invertente e non invertente
Un circuito con retroazione collega l'uscita all'ingresso (in genere il terminale invertente $V_-$), consentendo un controllo preciso del guadagno. Nella configurazione **invertente**, sia il seganel di ingresso sia la rete di retroazione sono connessi al terminale $V_-$, mentre $V_+$ è collegato a massa o a un potenziale fisso. Il guadagno per questa configurazione è dato dalla formula: $$A_V = - \frac{R_1}{R_2}$$Il segnale di uscita è quindi sfasato di $180°$ rispetto al segnale di ingresso. 
Nella configurazione **non invertente**, invece, il segnale di ingresso è applicato al terminale $V_+$, e la rete di retroazione è connessa al terminale $V_-$. Il guadagno è dato da $$A_V = 1 + \frac {R_1} {R_2}$$In questo caso, il segnale di uscita è in fase col segnale di ingresso. 
#### Analisi del nodo virtuale e calcolo della corrente
Un concetto chiave per comprendere gli amplificatori operazionali è il **corto circuito virtuale**, che impone che $V_+ = V_-$. Questo significa che, pur non essendo fisicamente collegati, i due ingressi sono allo stesso potenziale.
Nel circuito analizzato, supponiamo: 
- Un potenziale di 6V al nodo di ingresso
- Un potenziale di 2V al nodo di retroazione
Possiamo calcolare la corrente attraverso una resistenza $R = 20k\Omega$ utilizzando la legge di Ohm: $$I = \frac{V_1 - V_2}{R} = \frac{6-2}{20 \times 10^3} = 2 \times 10^{-4}A = 0.2mA$$
#### Corrente dell'Op-amp ideale
Assumendo che l'amplificatore operazionale sia ideale:
- La **resistenza di ingresso** è infinita, quindi la corrente che entra nei terminali $V_+$ e $V_-$ è nulla
- Tutta la corrente calcolata sopra deve fluire attraverso la resistenza di retroazione $R_f = 40k\Omega$
La tensione al nodo di retroazione ($V_{out}$) può essere calcoalta come segue: $$I = \frac{V_{-} - V_{out}}{R_f}$$Sapendo che $I = 0.2mA$ e $V_- = 2V$, risolviamo per $V_{out}$: $$0.2 \times 10^{-3} = \frac{2-V_{out}}{40\times 10^3}$$$$V_{out} = 2 - (0.2 \times 40) = -6mV$$Questo risultato conferma che il segnale in uscita è invertito e ha un guadagno negativo
##### Guadagno e risultati del circuito
In questo esempio, il guadagno del circuito è pari a $A_V = -1$, poichè il segnale in ingresso è di 6V e quello di uscita è -6V. Sebbene il guadagno sia unitario in valore assoluto, l'inversione della fase è caratteristica della configurazione invertente. 
#### Applicazioni degli amplificatori operazionali
Gli amplificatori operazionali possono essere configurati per diverse applicazioni pratiche, tra cui:
1. **Buffer**: Circuiti con guadagno unitario ($A_V = 1$) che isolano il carico dall'ingresso. 
2. **Amplificatori sommatore**: Combinano più segnali di ingresso con un guadagno specifico.
2. **Amplificatori sottrattori**: Calcolano la differenza tra due segnali di ingresso.
3. **Raddrizzatori di precisione**: Convertono segnali AC in DC.
4. **Convertitori tensione-corrente**: Trasformano una tensione di ingresso in una corrente proporzionale.
## Funzioni di isolamento e adattamento dei circuiti
Gli amplificatori operazionali consentono operazioni fondamentali sui segnali, come amplificazione, conversione e isolamento. In questo contesto, la configurazione **buffer** gioca un ruolo cruciale, permettendo di trasferire un segnale senza modificarne l'ampiezza ($A_V = 1$) e senza introdurre sfasamenti di fase. Questa configurazione è utile per isolare un circuito sorgente da quello di carico, evitando influenze reciproche.
### Buffer: funzione e vantaggi
Un **buffer** è utilizzato per trasferire un segnale senza alterarlo. Supponiamo di avere un partitore di tensione con una resistenza che varia in funzione della temperatura. Il partitore produce un segnale proporzionale alla temperatura, che potrebbe essere influenzato negativamente dal circuito di carico. L'inserimento di un buffer tra il sensore e il carico:
1. Isola il circuito sorgente dal circuito di carico.
2. Mantiene invariata la tensione generata dal partitore.
3. Preserva la funzione del segnale (ad esempio, la relazione tra tensione e temperatura).
In sostanza, il buffer garantisce che il segnale sia utilizzabile senza influenzare le caratteristiche del sensore.
### Conversione corrente-tensione
Un'altra applicazione comune degli amplificatori operazionali è la conversione di un segnale di **corrente** in un segnale di **tensione**. Questo si ottiene sfruttando il concetto di corto virtuale tra $V_+$ e $V_-$, insieme all'ipotesi di resistenza di ingresso infinita. 
La corrente di ingresso, $I$, attraversa una resistenza $R$ collegata al terminale invertente ($V_-$). La relazione fra tensione e corrente è data da: $$V_{out} = -I \cdot R$$Questa configurazione consente di modulare il segnale di uscita semplicemente variando il valore della resistenza $R$. La tensione risultante è proporzionale alla corrente di ingresso, con un fattore di proporzionalità controllabile. 
#### Analisi del corto virtuale e leggi fondamentali
Per comprendere meglio il funzionamento dei circuiti con amplificatori operazionali, è importante considerare:
1. **Corto virtuale**: fra i terminali $V_+$ e $V_-$, la tensione è identica grazie al guadagno elevato dell'amplificatore. 
2. **Resistenza di ingresso infinita**: nessuna corrente entra nei terminali $V_+$ e $V_-$. 
3. **Applicazione della legge di Ohm**: la corrente che attraversa la resistenza collegata al terminale invertente determina la tensione di uscita. $$I = \frac{V_- - V_{out}}{R}$$Sapendo che $V_-$ è uguale a $V_+$ (ad esempio, 0V se il terminale non invertente è collegato a massa), possiamo calcolare $V_{out}$
#### Esempio di circuito convertitore
Consideriamo un segnale di corrente $I$ in ingresso che attraversa una resistenza $R = 10k\Omega$. Se $I = 0.1mA$: $$V_{out} = - I \cdot R = -(0.1 \times 10^{-3}) \cdot 10\times 10^3 = -1V$$Questa configurazione consente di ottenere un segnale di tensione proporzionale alla corrente di ingresso. 
#### Somma e sottrazione dei segnali
Gli amplificatori operazionali possono anche essere configurati per eseguire operazioni matematiche sui segnali, come somma e sottrazione.
1. **Sommatore**: Combina più segnali di ingresso con un guadagno specifico per ciascun ingresso.
2. **Sottrattore**: Calcola la differenza tra due segnali. Questa configurazione sfrutta il corto virtuale e la retroazione negativa per ottenere la relazione: $$V_{out} = (V_1 - V_2) \cdot \frac{R_2}{R_1}$$
Il circuito buffer e il convertitore corrente-tensione sono strumenti versatili per isolare i segnali e adattarli alle esigenze dei circuiti di carico. La comprensione delle basi teoriche, come il corto virtuale e le leggi di Ohm, è essenziale per progettare circuiti efficaci. Inoltre, configurazioni come somma e sottrazione ampliano ulteriormente le possibilità applicative degli amplificatori operazionali.
#### Analisi del circuito, guadagno e differenza dei segnali
Un amplificatore operazionale configurato con retroazione permette di analizzare e manipolare i segnali in modo preciso. Il circuito descritto si basa su alcune ipotesi fondamentali che derivano dal comportamento ideale degli op-amp:
- **Coto virtuale**: la tensione ai terminali $V_+$ e $V_-$ è uguale
- **Resistenza di ingresso infinita**: nessuna corrente entra nei terminali $V_+$ e $V_-$
- **Retroazione**: la corrente attraversa esclusivamente i componenti della rete di retorazione
#### Determinazione della tensione ai terminali
Per calcolare la tensione $V_+$ e $V_-$, consideriamo il partitore di tensione formato da $R_1$ e $R_2$ con un ingresso $V_1$. La tensione al nodo $V_+$ è: $$V_+ = V_1 \cdot \frac{R_2}{R_1 + R_2}$$Dato che $V_+ = V_-$ (grazie al corto virtuale), la stessa relazione vale anche per $V_-$
#### Calcolo della corrente
La corrente che attraversa $R_3$ può essere calcolata considerando la differenza di potenziale fra $V_2$ e $V_-$ $$I_{R_3} = \frac{V_2 - V_-}{R_3}$$Sostituendo $V_- = V_1 \cdot \frac{R_2}{R_1 + R_2}$, otteniamo: $$I_{R_3} = \frac{V_2 - V_1 \cdot \frac{R_2}{R_1 + R_2}}{R_3}$$Questa corrente attraversa anche $R_4$, poichè non vi è alcuna corrente che entra nel terminale invertente dell'op-amp. La relazione per $V_{out}$ è quindi: $$I_{R_3} = \frac{V_- - V_{out}}{R_4}$$
##### Relazione fra tensione di ingresso e uscita
Eguagliando le due espressioni per la corrente: $$\frac{V_2 - V_1 \cdot \frac{R_2}{R_1 + R_2}}{R_3} =  \frac{V_- - V_{out}}{R_4}$$Sostituendo $V_- = V_1 \cdot \frac{R_2}{R_1 + R_2}$, otteniamo: $$\frac{V_2 - V_1 \cdot \frac{R_2}{R_1 + R_2}}{R_3} =  \frac{V_1 \cdot \frac{R_2}{R_1 + R_2} - V_{out}}{R_4}$$Da questa equazione, possiamo ricavare $V_{out}$ in funzione di $V_1$, $V_2$ e delle resistenze. 
#### Ottimizzazione: condizioni per la semplificazione
Per semplificare il calcolo, possiamo assumere che $R_3 = R_4$ e $R_1 = R_2$. Con queste condizioni, l'espressione per $V_{out}$ diventa: $$V_{out} = \frac{R_2}{R_1} \cdot (V_1 - V_2)$$Questa formula mostra che l'uscita è proporzionale alla differenza fra i due ingressi ($V_1$ e $V_2$), con un guadagno determinato dal rapporto $\frac{R_2}{R_1}$
Il circuito descritto è un **amplificatore sottrattore**, che calcola la differenza tra due segnali di ingresso ($V_1$ e $V_2$) e lo amplifica con un guadagno configurabile tramite le resistenze $R_1$ e $R_2$. Scegliendo opportunamente i valori delle resistenze, possiamo adattare il guadagno alle esigenze speicfiche di applicazione. Questa configurazione è molto utilizzata per elaborare segnali in sistemi elettronici. 
### Amplificatore operazionale: sommatore invertente
Il **sommatore invertente** è un’applicazione dell’amplificatore operazionale che permette di sommare più segnali di ingresso, ciascuno pesato da un fattore determinato dalla propria resistenza. La configurazione si basa sulle seguenti caratteristiche:
1. **Corto virtuale**: La tensione ai terminali $V_+$ e $V_-$ è uguale. Poichè $V_+$ è connesso a massa (0 V), anche $V_-$ è 0V. 
2. **Resistenza di ingresso infinita**: Nessuna corrente entra nei terminali $V_+$ e $V_-$. Tutta la corrente fluisce attraverso le resistenze verso il nodo di retroazione.
#### Struttura del sommatore
La configurazione del circuito prevede:
- Più ingressi $V_1, V_2, V_3$, ciascuno connesso attraverso una resistenza ($R_2, R_3, R_4$) al terminale invertente $V_-$. 
- Il terminale non invertente $V_+$ connesso a massa
- Una resistenza $R_1$ nella rete di retroazione. 
#### Calcolo delle correnti
Applicando la legge di Ohm per ciascun ingresso, le correnti sono: $$\begin{align*}
I_1 &= \frac{V_1 - V - V_1}{R_2} = \frac{V_1}{R_2} \quad \text{(poiché } V = 0 \text{)} \\
I_2 &= \frac{V_2 - V - V_2}{R_3} = \frac{V_2}{R_3} \\
I_3 &= \frac{V_3 - V - V_3}{R_4} = \frac{V_3}{R_4}
\end{align*}$$
La somma delle correnti in ingresso nel nodo $V_-$ deve essere uguale alla corrente attraverso $R_1$ $$I = I_1 + I_2 + I_3$$
#### Relazione fra corrente e tensione di uscita
La corrente attraverso $R_1$ è: $$I = \frac{V - V_{out} - V_{out}}{R_1} = \frac{-V_{out}}{R_1} \quad \text{(poiché } V = 0 \text{)}$$Eguagliando la somma delle correnti: $$\frac{-V_{out}}{R_1} = \frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}$$Da cui: $$V_{out} = -\left(\frac{R_1}{R_2}V_1 + \frac{R_1}{R_3}V_2 + \frac{R_1}{R_4}V_3\right)$$
#### Caso con resistenze uguali
Se $R_1 = R_2 = R_3 = R_4 = R$, l'equazione si semplifica: $$V_{out} = -(V_1 + V_2 + V_3)$$In questo caso, l'uscita è la somma algebrica (negativa) dei segnali in ingresso. 
##### Personalizzazione dei pesi
Utilizzando resistenze diverse ($R_2, R_3, R_4$), è possibile attribuire pesi differenti ai segnali di ingresso. Ad esempio, un segnale con una resistenza più bassa contribuirà maggiormente all’uscita rispetto a un segnale con una resistenza più alta.
La formula generica diventa: $$V_{out} = -R_1 (\frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4})$$
##### Sommatore non invertente (accenno)
In una configurazione **non invertente**, i segnali vengono sommati mantenendo la fase originale, senza inversione. Questo tipo di circuito sarà trattato successivamente.
#### Amplificatore sommatore non invertente
Il **sommatore non invertente** è una configurazione dell’amplificatore operazionale che permette di sommare segnali di ingresso mantenendo la loro fase originale, senza inversione. Questa applicazione sfrutta il comportamento ideale degli op-amp e consente di regolare il guadagno tramite il dimensionamento delle resistenze.
#### Configurazione del circuito
Il terminale **non invertente** ($V_+$) è connesso ai segnali di ingresso $V_1, V_2, V_3$ tramite un partitore residuo costituito da $R_2, R_3, R_4$. 
Il terminale **invertente** $V_-$ è collegato alla rete di retroazione con resistenza $R_5$
L'uscita $V_{out}$ è collegata alla rete di retroazione e determina il guadagno complessivo. 
## Relazioni fondamentali
### Tensione al nodo non invertente ($V_+$)
La tensione $V_+$ è data dalla somma pesata dei segnali di ingresso attraverso il partitore resistivo. $$V_+ = \left(\frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}\right) \bigg/ \left(\frac{1}{R_2} + \frac{1}{R_3} + \frac{1}{R_4}\right)$$Questa formula rappresenta un media pesata delle tensioni di ingresso, dove i pesi sono determinati dagli inversi delle resistenze. 
### Corrente nel nodo invertente
Poiché la corrente nei terminali $V_+$ e $V_-$ è nulla (resistenza di ingresso infinita), tutta la corrente passa attraverso $R_5$. Applicando la legge di Ohm: $$I_{R_5} = \frac{V_+ - V_{out}}{R_5}$$
#### Calcolo della tensione di uscita
Eguagliando le correnti e utilizzando la relazione per $V_+$, otteniamo: $$\frac{V_+ - V_{out}}{R_5} = \frac{\frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}}{\frac{1}{R_2} + \frac{1}{R_3} + \frac{1}{R_4}}$$Risolvendo per $V_{out}$: $$V_{out} = V_+ \cdot \bigg( 1 + \frac{R_5}{R_1}\bigg)$$Dove il guadagno dipende dalla rete di retroazione, in particolare dal rapporto $\frac{R_5}{R_1}$
##### Semplificazioni con resistenze uguali
SE $R_2 = R_3 = R_4 = R$, l'espressione per $V_+$ si semplifica: $$V_+ = \frac{V_1 + V_2 + V_3}{3}$$Se, inoltre, $R_1 = R_5 = R$, il guadagno complessivo diventa: $$V_{out} = \frac{V_1 + V_2 + V_3}{3} \cdot 2 = \frac 2 3 (V_1 + V_2 + V_3)$$Questa configurazione è utile per sommare segnali con pesi uguali
#### Pesatura dei segnali
Utilizzando resistenze differenti ($R_2, R_3, R_4$), è possibile attribuire pesi diversi ai segnali di ingresso. Ad esempio, se vogliamo dare più importanza al segnale $V_1$, possiamo scegliere $R_2 < R_3, R_4$. La tensione di uscita sarà proporzionale a: $$V_{out} \propto \frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}$$
#### Considerazioni sul parallelo delle resistenze
Per semplificare il circuito, è spesso utile calcolare la resistenza equivalente del parallelo: $$R_{eq} = \frac{1}{\frac 1 {R_2} + \frac 1 {R_3} + \frac 1 {R_4}}$$Se $R_2 = R_3 = R_4 = R$, allora: $$R_{eq} = \frac R 3$$Questa resistenza equivalente può essere utilizzata per calcolare direttamente il guadagno e la tensione di uscita. 
#### Amplificatore sommatore: analisi del circuito e calcoli
Il circuito analizzato è un **amplificatore sommatore**, una configurazione in cui i segnali di ingresso vengono sommati e pesati in base ai valori delle resistenze di ingresso. La connessione al terminale invertente ($V_-$) indica che il segnale di uscita sarà invertito rispetto alla somma ponderata dei segnali di ingresso. 
#### Configurazioni del circuito
I segnali di ingresso $V_1, V_2, V_3$ sono collegati al terminale invertente $V_-$ tramite resistenze $R_2, R_3, R_4$
Il terminale non invertente $V_+$ è collegato a massa 0V
Una resistenza di retroazione $R_1$ collega il terminale $V_-$ all'uscita $V_0$
Le ipotesi fondamentali per l'op-amp ideale sono: 
1. **Corto virtuale**: $V_+ = V_-$, con $V_+ = 0V$ (massa)
2. **Resistenza di ingresso infinita**: nessuna corrente entra nei terminali $V_+$ e $V_-$
#### Equazioni di corrente
Per ogni ramo di ingresso, la corrente è calcolata usando la legge di Ohm: $$I_1 = \frac{V_1 - V_-}{R_2} = \frac{V_1}{R_2}, \quad I_2 = \frac{V_2 - V_-}{R_3} = \frac{V_2}{R_3}, \quad I_3 = \frac{V_3 - V_-}{R_4} = \frac{V_3}{R_4}$$La corrente totale $I_{tot}$ al nodo $V_-$ è la somma delle correnti in ingresso $$I_{tot} = I_1 + I_2 + I_3$$Poichè la corrente non entra nel terminale invertente, $I_{tot}$ scorre attraverso la resistenza di retroazione $R_1$: $$I_{tot} = (V - V_0) / R₁$$
#### Calcolo della tensione di uscita
Sapendo che $V_- = 0V$ (massa virtuale), possiamo scrivere $$-\frac{V_0}{R_1} = \frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}$$Moltiplicando per entrambi i membri per $R_1$, otteniamo: $$V_0 = -R_1 \left(\frac{V_1}{R_2} + \frac{V_2}{R_3} + \frac{V_3}{R_4}\right)$$
#### Caso con resistenze uguali
Se tutte le resistenze di ingresso sono uguali ($R_2 = R_3 = R_4 = R$), la formula si semplifica: $$V_0 = - \frac{R_1}{R}(V_1 + V_2 + V_3)$$In questo caso, il guadagno totale del circuito è $$\frac{R_1}{R}$$
#### Pesatura dei segnali
Utilizzando resistenze differenti ($R_2, R_3, R_4$) è possibile attribuire specifici pesi a segnali di ingresso. Ad esempio: 
- $V_1$ sarà pesato di più se $R_2$  è più piccolo
- La somma risultante sarà influenzata dalla scelta delle resistenze. 
#### Esempio numerico
Consideriamo: 
- $V_1 = 1.5V$, $V_2 = 1.2V$, $V_3 = 0.75V$
- $R_2 = 20k\Omega, R_3 = 10k\Omega, R_4 = 6k\Omega$
- $R_1 = 15k\Omega$
Le correnti di ingresso sono: $$I_1 = \frac{V_1}{R_2} = \frac{1.5}{20 \times 10^3} = 75 \, \mu\text{A},
$$$$I_2 = \frac{V_2}{R_3} = \frac{1.2}{10 \times 10^3} = 120 \, \mu\text{A},
$$
$$I_3 = \frac{V_3}{R_4} = \frac{0.75}{6 \times 10^3} = 125 \, \mu\text{A}.
$$
La corrente totale è: $$I_{\text{tot}} = I_1 + I_2 + I_3 = 75 + 120 + 125 = 320 \, \mu\text{A}.
$$La tensione di uscita è: $$V_0 = -R_1 \cdot I_{\text{tot}} = -15 \times 10^3 \cdot 320 \times 10^{-6} = -4.8 \, \text{V}.
$$
#### Analisi del circuito: corrente e tensione di uscita
Questo circuito analizza la corrente e la tensione di uscita di un amplificatore operazionale in presenza di una rete di retroazione. Si basa sulle proprietà ideali dell’op-amp e applica le leggi di Kirchhoff e Ohm per determinare le grandezze elettriche.
#### Applicazione della legge di Kirchhoff
Al nodo considerato: $$I_{uscita} = I_1 - I$$Dove: 
- $I_{uscita}$ è la corrente in uscita
- $I_1$ è la corrente in ingresso. 
#### Corrente attraverso la resistenza di retroazione
La tensione di uscita $V_{out}$ è funzione della corrente $I$ e della resistenza di retroazione $R$. La corrente $I$ è data da: $$I = \frac{V - V_{\text{out}}}{R}.
$$Supponendo $R = 8k\Omega$ e una corrente di $I = 475 \mu A$ $$V_{\text{out}} = -I \cdot R = -(475 \times 10^{-6}) \cdot (8 \times 10^{3}).
$$Calcolando: $$V_{\text{out}} = -3.8 \, \text{V}.
$$
#### Tensione di uscita e funzione dei segnali di ingresso
La tensione di uscita è una funzione della somma delle tensioni di ingresso ponderate dalle resistenze di ingresso:$$V_{\text{out}} = -R \cdot \left( \frac{V_1}{R_1} + \frac{V_2}{R_2} + \frac{V_3}{R_3} \right).
$$Se i valori delle resistenze di ingresso sono uguali, la somma si semplifica: $$V_{\text{out}} = -R \cdot \left( V_1 + V_2 + V_3 \right).
$$
#### Proprietà ideali e non ideali dell'Op-Amp
##### Guadagno
Gli op-amp ideali hanno un guadagno infinito. Nei dispositivi reali, il guadagno è elevato ma finito, tipicamente compreso tra: $$10^5(100dB) \space e \space 10^8(160dB)$$
##### Resistenza di ingresso
La resistenza di ingresso è elevata e può variare da $100k\Omega$ a diversi $M\Omega$, influenzata dalla tecnologia del dispositivo
##### Resistenza di uscita
La resistenza di uscita non è zero, ma è dell’ordine di qualche decina di ohm e varia leggermente tra i dispositivi.
#### Alimentazione e configurazioni
Gli op-amp possono essere alimentati con:
1. **Alimentazione duale**: Tensioni simmetriche come $\pm 15 \, \text{V}$ o $\pm 12 \, \text{V}$.
2. **Alimentazione singola**: Da $4\text{V}$ a $30 \, \text{V}$, utilizzata in applicazioni portatili o a bassa potenza.
# Conversione Analogico-digitale
Il nuovo argomento che affrontiamo riguarda l'**acquisizione e conversione dei dati**, con particolare attenzione ai **convertitori analogico-digitali (ADC)** e **digitali-analogici (DAC)**. Questo tema rappresenta il collegamento fondamentale tra il mondo fisico e i sistemi digitali, consentendo l’elaborazione elettronica dei segnali analogici.
## Richiami su segnali analogici e digitali
Un segnale può essere:
- **Analogico**: Funzione continua del tempo che può assumere qualsiasi valore in un dato intervallo. Può rappresentare grandezze fisiche (es. temperatura) o elettriche (es. tensione o corrente).
- **Digitale**: Funzione discreta del tempo che assume un numero finito di valori, rappresentati da livelli separati da intervalli vuoti.
Nell'insieme dei segnali digitali troviamo i **segnali binari**, che possono assumere solo due valori: **bit0** e **bit1**.
### Differenze di rappresentazione:
- **Segnale analogico**: Una curva continua, come mostrato nella figura in alto a destra.
- **Segnale digitale**: Funzione a gradini, con livelli discreti rappresentati nel tempo.
## Perchè convertire in digitale
La conversione da analogico a digitale è fondamentale per sfruttare i vantaggi del mondo digitale:
1. **Maggiore immunità al rumore**: I segnali digitali sono meno influenzati da interferenze.
2. **Semplicità di elaborazione, trasmissione e archiviazione**: Operazioni più efficienti sia in termini di risorse che di costo energetico.
3. **Flessibilità del dominio digitale**: Maggiore facilità nel modificare, analizzare e memorizzare i segnali.
Tuttavia, per convertire un segnale analogico proveniente da un sensore in digitale, è necessario un **convertitore analogico-digitale (ADC)**, che funge da interfaccia.
### Processo di conversione analogico digitale
Un ADC trasforma un segnale analogico in uno digitale rappresentato da un numero finito di **bit**:
- **Numero di bit**: Determina la risoluzione della conversione. Più bit significa una rappresentazione più precisa.
- Esempio: Il valore digitale $010$ è una rappresentazione a 3 bit.
Nella maggior parte delle architetture elettroniche:
- Il convertitore ADC si trova a valle del **blocco di condizionamento del segnale**, che amplifica e filtra il segnale analogico.
- In uscita, produce un segnale digitale, cioè una versione discreta del segnale analogico originale.
### Vantaggi e svantaggi della digitalizzazione
#### Vantaggi
1. **Efficienza energetica** e computazionale.
2. **Migliore immunità al rumore** durante l’elaborazione e la trasmissione.
3. **Facilità di archiviazione** e manipolazione dei dati.
#### Svantaggi
1. **Perdita di informazioni**: La digitalizzazione introduce errori di quantizzazione.
2. **Costo computazionale**: Richiede hardware dedicato per la conversione e l’elaborazione.
3. **Limitazioni di risoluzione**: Dipende dal numero di bit disponibili.
## Conversione analogico-digitale e digitalizzazione
La conversione analogico-digitale è un processo fondamentale che consente di elaborare segnali analogici in formato digitale, con vantaggi in termini di elaborazione, trasmissione e archiviazione. Tuttavia, presenta alcune limitazioni legate alla perdita di informazioni e all’aggiunta di componenti al sistema.
### Svantaggi della digitalizzazione
#### Necessità di componenti aggiuntivi
Per trasformare un segnale analogico in digitale e viceversa, sono necessari due componenti principali:
1. **ADC (Analog-to-Digital Converter)**: Converte il segnale analogico in digitale.
2. **DAC (Digital-to-Analog Converter)**: Riconverte il segnale digitale in analogico.
Questi componenti aggiuntivi aumentano la complessità e il costo del sistema.
#### Perdita di informazioni
La digitalizzazione non è un processo senza perdite. Un segnale analogico può assumere tutti i valori all’interno di un intervallo continuo, mentre un segnale digitale è limitato a un insieme discreto di valori. Questa discrepanza introduce inevitabilmente una **perdita di informazione**, che è intrinseca al processo.
### Processi di conversione analogico digitale
La digitalizzazione avviene tipicamente in due fasi:
1. **Campionamento**: Discretizzazione del segnale nel dominio del tempo.
2. **Quantizzazione**: Discretizzazione del segnale nel dominio dell’ampiezza.
#### Campionamento
Il **campionamento** consiste nel prelevare valori del segnale analogico a intervalli regolari nel tempo, creando una rappresentazione discreta temporale del segnale.  
Questo processo non introduce perdita di informazione **se la frequenza di campionamento è sufficientemente alta** (come specificato dal **teorema del campionamento di Nyquist**).
**Esempio**:
- Un segnale analogico con andamento continuo viene campionato a intervalli regolari di tempo $T$, ottenendo un insieme di valori discreti $T_1, T_2, \dots, T_n$
#### Quantizzazione
La **quantizzazione** converte i valori analogici campionati in rappresentazioni digitali tramite una discretizzazione dell’ampiezza. Questo processo è caratterizzato da **perdita di informazione**, che introduce l’**errore di quantizzazione**.
##### Errore di quantizzazione
- È inversamente proporzionale al numero di bit utilizzati per rappresentare ciascun campione.
- Più bit significano maggiore precisione, ma anche maggiore utilizzo di risorse.
##### Esempio
Un valore campionato $V_{\text{camp}}$ viene arrotondato al valore discreto più vicino, rappresentato da una sequenza binaria di $n$-bit, come 010 (3-bit)
### Considerazioni sui bit di rappresentazione
L’aumento del numero di bit migliora la precisione ma comporta:
1. **Maggiore consumo di energia**.
2. **Aumento dello spazio occupato dai circuiti elettronici**.
3. **Incremento dei costi economici**.
Esiste quindi un compromesso tra la precisione della quantizzazione e i costi associati.
### Campionamento: frequenza e accuratezza
La fase di campionamento è cruciale nel processo di conversione analogico-digitale (ADC). Consiste nel prelevare campioni del segnale analogico a intervalli regolari di tempo per rappresentarne l’andamento temporale in forma discreta.
#### Impatto del numero di bit nella digitalizzazione
Per migliorare la qualità della digitalizzazione, possiamo aumentare il numero di bit usati per rappresentare i campioni digitali. Tuttavia, questo comporta:
1. **Maggiore occupazione di area** nei circuiti elettronici.
2. **Maggiori risorse di calcolo** e consumo energetico.
3. **Incremento dei costi** dei componenti.
#### ADC e DAC: lavoro congiunto
In un sistema elettronico, i **convertitori ADC e DAC** sono spesso utilizzati insieme:
- L’ADC converte il segnale analogico in digitale per l’elaborazione.
- Il DAC riconverte il segnale digitale in analogico per l’output, come nel caso di un attuatore.
#### Processo di campionamento
Il **campionamento** si basa sull’acquisizione di valori discreti del segnale analogico a intervalli temporali regolari. Questo permette di tracciare la variabilità del segnale nel tempo.
##### Frequenza di campionamento
La scelta della frequenza di campionamento è fondamentale:
1. **Segnali a variazione lenta**: Richiedono una frequenza di campionamento bassa.
2. **Segnali a variazione rapida**: Necessitano di una frequenza di campionamento più alta per catturarne correttamente le caratteristiche.
**Esempio di un segnale sinusoidale**: Un segnale con un periodo $T$ e una frequenza $F$ è rappresentato come: $$T = \frac{1}{F}.
$$Se la frequenza di campionamento è pari alla frequenza del segnale, ovvero: $$F_s = F$$I campioni saranno presi in corrispondenza di ogni periodo. Tuttavia, con solo due campioni per ciclo, è difficile ricostruire accuratamente il segnale originale. 
##### Aumento della frequenza di campionamento
Se l'interno di un periodo $T$ vengono prelevati più campioni, la ricostruzione del segnale originale diventa più accurata: maggiore frequenza di campionamento $F_s \rightarrow$ migliore rappresentazione temporale del segnale. 
#### Frequenza di campionamento corretta
Per determinare la frequenza di campionamento ottimale, dobbiamo considerare:
1. **Segnale sinusoidale**: È semplice da rappresentare in frequenza, essendo caratterizzato da una sola componente spettrale.
2. **Segnali reali**: Contengono molteplici componenti in frequenza. La frequenza di campionamento deve essere sufficiente a rappresentare la **componente spettrale più alta** del segnale.
##### Teorema di Nyquist
Il teorema di Nyquist-Shannon stabilisce che: $$F_s \geq 2F_{\text{max}},
$$Dove $F_{\max}$ è la massima frequenza presente nel segnale. Questa condizione garantisce che il segnale possa essere ricostruito accuratamente dopo la conversione. 
#### Teorema del campionamento e frequenza di Nyquist
Il processo di campionamento permette di trasformare un segnale analogico in una sequenza di valori discreti nel tempo. La scelta della frequenza di campionamento è fondamentale per garantire che il segnale originale possa essere correttamente ricostruito. Questo aspetto è regolato dal **teorema del campionamento di Nyquist**, che fornisce le condizioni necessarie per evitare perdite di informazione.
#### Frequenza di campionamento e caso peggiore
Un segnale analogico può essere rappresentato nel dominio della frequenza come una somma delle sue componenti frequenziali. La componente a **frequenza massima** rappresenta il caso peggiore, poiché determina la variazione più rapida del segnale nel tempo.
##### Regola fondamentale
La frequenza di campionamento deve essere almeno il doppio della frequenza massima del segnale $$F_s \geq 2 \cdot F_{\max}$$Dove:
- $F_s$ è la frequenza di campionamento
- $F_{\max}$ è la frequenza più alta del segnale. 
Seguendo questa regola:
1. La frequenza di campionamento scelta sarà adeguata per tutte le componenti a frequenza inferiore
2. Eviteremo **perdite di informazione** durante il campionamento. 
##### Frequenza minima di campionamento
La frequenza minima necessaria al campionamento, pari a $2 \cdot F_{\max}$ è chiamata **frequenza di Nyquist**. 
Se questa condizione è soddisfatta: 
- Il campionamento è un **processo senza perdita di informazione**
- Il segnale originale può essere ricostruito esattamente dai campioni digitalizzati
#### Esempio di campionamento segnale sinusoidali
##### Descrizione del segnale
Un segnale sinusoidale, con periodo $T$ e frequenza $F$, viene campionato utilizzando una frequenza di campionamento $F_s$: $$T = \frac 1 F, \quad F_s > 2\cdot F$$
##### Condizioni di campionamento
###### Campionamento con $F_s > 2 \cdot F$
- La frequenza di campionamento è maggiore della frequenza di Nyquist.
- Il segnale ricostruito dai campioni è identico al segnale originale.
- Nell’immagine di esempio, il segnale originale e quello ricostruito non sono distinguibili, poiché sono sovrapposti.
###### Campionamento con $F_s = F$
- Un solo campione per ciclo non è sufficiente per ricostruire il segnale.
- Il segnale ricostruito differisce significativamente dal segnale originale.
##### Importanza della frequenza di campionamento
Se il segnale è campionato con una frequenza sufficiente (maggiore della frequenza di Nyquist), la ricostruzione del segnale analogico di partenza, successiva alla digitalizzazione, sarà esatta.
#### Campionamento corretto e effetto di aliasing
Il campionamento è un passaggio cruciale nella conversione analogico-digitale, ma se la frequenza di campionamento non rispetta le condizioni definite dal **teorema del campionamento di Nyquist**, possono verificarsi errori significativi, noti come **aliasing**.
#### Caso di campionamento corretto
Nell’immagine **B**, viene mostrato un esempio di campionamento effettuato con una **frequenza maggiore della frequenza di Nyquist**:
- **Frequenza di campionamento** ($F_s$): almeno pari al doppio della frequenza massima del segnale ($2 \cdot F_{\max}$)
- Risultato: Il segnale originale e il segnale ricostruito (a partire dai campioni digitalizzati) sono **indistinguibili**.
Questo dimostra che il campionamento corretto consente di ricostruire fedelmente il segnale originale senza perdita di informazione. 
#### Caso di campionamento errato
Nell’immagine **C**, il campionamento viene effettuato con una frequenza **minore di quella di Nyquist**:
- Campioni insufficienti portano a una ricostruzione inaccurata.
- Il segnale ricostruito appare **distorto** e ha una frequenza apparente più bassa rispetto al segnale originale.
Questo fenomeno è noto come **aliasing**:
- L'aliasing introduce segnali falsi che sembrano essere generati da frequenze più basse.
- Il segnale risultante non rappresenta correttamente il segnale di partenza, comportando una perdita di informazione critica.
#### Prevenzione dell'Aliasing
Per evitare l'aliasing
1. **Rispetto del teorema di Nyquist**:
   La frequenza di campionamento $F_s$ deve essere almeno: $$F_s \geq 2 \cdot F_{\text{max}}$$Dove $F_{\max}$ è la frequenza massima **effettiva** del segnale, non solo quella di interesse per l'applicazione
2. **Filtraggio del segnale**
   Prima del campionamento, è necessario utilizzare un **filtro passa-basso** per eliminare i disturbi e le componenti frequenziali indesiderate. 
#### Esempio: campionamento di un segnale ECG
Consideriamo un segnale ECG, caratterizzato da componenti frequenziali comprese tra **0 Hz e 250 Hz**:
- Frequenza di Nyquist: $$F_s = 2 \cdot F_{\text{max}} = 2 \cdot 250 \, \text{Hz} = 500 \, \text{Hz}.$$
- Per campionare correttamente un segnale ECG, la frequenza di campionamento deve essere **almeno 500Hz**
##### Presenza di rumore e disturbi
- I segnali indesiderati, come il rumore, possono contenere componenti a frequenze più alte di quelle utili.
- Se il segnale viene campionato senza filtraggio, il rumore può influenzare negativamente la frequenza di campionamento scelta.
#### Filtraggio con filtro passa-basso
Per eliminare le componenti frequenziali indesiderate:
- Si utilizza un **filtro passa-basso** con una banda passante limitata alla frequenza massima del segnale di interesse ($F_{\max} = 250 \text{Hz}$
- Il filtro deve avere una funzione di trasferimento che:
    - **Permetta il passaggio** delle frequenze utili.
    - **Attenui significativamente** le frequenze superiori.
Un esempio ideale di funzione di trasferimento per un filtro passa-basso
- Guadagno massimo (1) fino a 250 Hz.
- Attenuazione totale per frequenze superiori a 250 Hz.
#### Filtraggio e campionamento: margini di sicurezza ed applicazioni
Nel processo di digitalizzazione di un segnale analogico, il filtraggio e il campionamento sono strettamente connessi. I filtri anti-aliasing e la scelta accurata della frequenza di campionamento garantiscono la fedeltà del segnale ricostruito. Vediamo come queste tecniche vengono applicate.
#### Filtri passa-basso e funzioni di trasferimento
##### Funzione di trasferimento ideale
Un **filtro passa-basso ideale** permette il passaggio delle frequenze fino a un limite prefissato, attenuando completamente le frequenze superiori.  
Ad esempio, per un segnale con componenti significative fino a **250 Hz**, il filtro:
- **Trasmette senza alterazioni** le frequenze da 0 Hz 250Hz.
- **Taglia completamente** le frequenze superiori a 250Hz.
Questo tipo di filtro è noto come **filtro anti-aliasing**, essenziale per eliminare disturbi e rumori ad alta frequenza prima del campionamento.
##### Funzione di trasferimento reale
Nella pratica, i filtri reali non hanno un comportamento ideale:
- Le componenti vicine alla frequenza limite non vengono completamente eliminate.
- Esiste una transizione graduale tra la banda passante e quella attenuata.
#### Frequenza di campionamento e margine di sicurezza
##### Teorema di campionamento di Nyquist
Per evitare aliasing, la frequenza di campionamento ($F_s$) deve essere almeno pari al doppio della frequenza massima del segnale ($F_{\max}$): $$F_s \geq 2 \cdot F_{\max}$$
##### Margine di sicurezza
A causa dell’imperfezione dei filtri, si utilizza una frequenza di campionamento superiore alla minima definita dal teorema di Nyquist: $$F_s = (1 + \text{margine}) \cdot 2 \cdot F_{\max}$$Tipicamente, il margine è del 20-30%
#### Esempio: campionamento di segnali audio
##### Proprietà del segnale audio
I segnali vocali hanno componenti frequenziali fino a **10 kHz**, ma le frequenze superiori a **3.4 kHz** non sono essenziali per l’intelligibilità del parlato. Perntanto la banda considerata sarà da 0Hz a 3.4kHz
##### Frequenza di Nyquist
Secondo il teorema di Nyquist, la frequenza minima di campionamento è: $$F_s = 2 \cdot 3.4kHz = 6.8kHz$$
##### Frequenza con margine di sicurezza
Per tenere conto del filtraggio imperfetto, si utilizza una frequenza leggermente superiore: $$F_s = 6.8kHz + 20\% = 8kHz$$Questo garantisce che eventuali componenti residue fino a circa 3.8kHz non introducano errori significativi nel segnale campionato. 
#### Generalizzazione per altri segnali (Esempio ECG)
**Bande Frequenziali Tipiche**
I segnali ECG contengono componenti frequenziali tra 0Hz e 250Hz.
**Frequenza di Campionamento**
Con un margine del **20%**, la frequenza di campionamento minima è:
$$F_s = 2 \cdot 250 \, \text{Hz} \cdot 1.2 = 600 \, \text{Hz}$$
#### Campionamento e quantizzazione: processo e perdita di informazione
Il processo di digitalizzazione di un segnale analogico si divide in due fasi principali: **campionamento** e **quantizzazione**. Entrambi i passaggi giocano un ruolo cruciale nella rappresentazione digitale del segnale, ma solo la quantizzazione introduce una perdita di informazione.
##### Campionamento: definizione e condizioni
Il **campionamento** consiste nel misurare il valore di un segnale analogico a intervalli regolari di tempo. La frequenza di campionamento è determinata dal **teorema del campionamento di Nyquist**, che stabilisce che: $$F_s \geq 2 \cdot F_{\max}$$Dove $F_{\max}$ è la frequenza massima presente nel segnale
##### Margine di sicurezza
Per tenere conto dell’imperfezione del filtraggio:
- La frequenza di campionamento viene incrementata di un **20-30%** rispetto al minimo definito dal teorema di Nyquist.
- Esempio: per un segnale con componenti fino a 250Hz, la frequenza minima secondo Nyquist è 500Hz. Con il margine di sicurezza: $$F_s = 600Hz$$
##### Campionamento lossless
Se rispettate le condizioni del teorema di Nyquist, il campionamento è un processo **senza perdita di informazione**.
### Quantizzazione: processo ed errore
La **quantizzazione** converte ciascun campione analogico in un valore digitale discreto rappresentato da un numero finito di bit.  
Questo processo introduce **perdita di informazione**, detta **errore di quantizzazione**, poiché un segnale analogico continuo viene rappresentato con valori discreti. 
#### Numero di livelli
Il numero di livelli discreti disponibili dipende dal numero di bit $n$ utilizzati: 
$$\text{Livelli di quantizzazione = } 2^n$$
#### Esempio di quantizzazione con 2 bit
##### Descrizione del segnale
Consideriamo un segnale analogico che varia fra 0V e 4V. Con $n = 2$, abbiamo $2^2 = 4$ livelli discreti $$\text{Livelli digitali} = 00,01,10,11$$Nel formato analogico, questi livelli corrispondono a valori discreti: $$0,1,2,3V$$
##### Assegnazione dei livelli
Dividiamo l'intervallo 0V-4V in quattro sottointervalli uguali: 
- $[0,1)$V: assegnato al livello 00
- $[1,2)$V: assegnato al livello 01
- $[2,3)$V: assegnato al livello 10
- $[3,4)$V: assegnato al livello 11
##### Caso senza perdita
Se il campione analogico ha un valore esattamente pari a $0,1,2,3$V, non c'è perdita di informazione
##### Caso con perdita: errore di quantizzazione
Consideriamo un campione analogico pari a 1.5V:
- Questo valore appartiene all'intervallo $[1, 2)$V
- A livello digitale, viene assegnato il valore 01, che corrisponde a 1V
### Errore di quantizzazione
$$\text{Errore} = 1.5V - 1 = 0.5V$$
#### Riduzione dell'errore di quantizzazione
Per ridurre l’errore di quantizzazione:
1. **Aumentare il numero di bit $n$**:
    - Più bit → Maggiore numero di livelli discreti → Minore errore.
2. **Incrementare la risoluzione del segnale**:
    - Ogni livello rappresenta un intervallo più piccolo del segnale analogico.
##### Migliorare la risoluzione
Aumentare il numero di bit aumenta i livelli di discretizzazione, riducendo l'errore di quantizzazione. Con $n = 3$ bit: $$\text{Livelli di discretizzazione} = 2^3 = 8$$Questo migliora la risoluzione, ma richiede maggiore capacità di calcolo e risorse hardware
#### Ricostruzione del segnale analogico
Dopo l'elaborazione digitale, il segnale deve essere ricostruito in formato analogico per l'uso nel mondo reale. Questo processo introduce alcune complicazioni.
##### Componenti frequenziali indesiderate
La rappresentazione digitale del segnale come funzione a gradini genera **componenti ad alta frequenza** nel dominio delle frequenze. Queste componenti:
- **Non esistono** nel segnale analogico originale.
- Derivano dalle brusche transizioni tra i livelli discreti.
Queste componenti devono essere eliminate per evitare errori nella ricostruzione.
### Filtraggio passa-basso per la ricostruzione
Per eliminare le componenti indesiderate ad alta frequenza:
1. **Utilizzo di un filtro passa-basso**:
    - Il filtro attenua le alte frequenze generate dalla rappresentazione digitale.
    - La banda passante è impostata per preservare le frequenze utili del segnale originale.
2. **Filtro di Ricostruzione**:
    - Questo filtro è essenziale per supportare la conversione da digitale ad analogico.
    - È simile al filtro anti-aliasing utilizzato prima del campionamento, ma agisce nella fase finale per "ripulire" il segnale ricostruito.
#### Confronto fra filtri anti-alias e filtri di ricostruzion
|**Caratteristica**|**Filtro Anti-Alias**|**Filtro di Ricostruzione**|
|---|---|---|
|**Scopo**|Rimuovere componenti indesiderate prima del campionamento.|Eliminare alte frequenze introdotte dalla digitalizzazione.|
|**Fase del Processo**|Prima del campionamento.|Dopo la conversione digitale-analogica.|
|**Componenti Rimosse**|Frequenze superiori alla banda utile del segnale.|Frequenze generate dalle transizioni digitali.|
Il processo di acquisizione e digitalizzazione dei dati richiede attenzioni particolari sia nel **filtraggio pre-campionamento** che nel **filtraggio post-ricostruzione**, oltre alla scelta accurata di parametri come la **frequenza di campionamento** e il **numero di bit** utilizzati per la rappresentazione digitale.
### Ruolo dei filtri passa-basso
1. **Filtraggio Pre-Campionamento**:  
    Serve a eliminare le componenti indesiderate e i disturbi a frequenze elevate presenti nel segnale di partenza.  
    Questo filtro garantisce che il segnale in ingresso al campionatore non contenga frequenze superiori alla banda passante definita.
2. **Filtraggio Post-Ricostruzione**:  
    Rimuove le componenti ad alta frequenza introdotte durante la digitalizzazione, legate alle brusche transizioni tra livelli discreti.  
    Questo secondo filtro è noto come **filtro di ricostruzione**, fondamentale per restituire un segnale analogico pulito.

Sebbene entrambi siano **filtri passa-basso**, operano su bande di frequenza differenti in base alla loro funzione specifica.
### Parametri fondamentali per la digitalizzazione
#### Frequenza di campionamento
La frequenza di campionamento deve rispettare il **teorema di Nyquist** per evitare la perdita di informazione.
- La frequenza deve essere almeno il doppio della massima frequenza presente nel segnale.
- Nelle applicazioni reali, si aggiunge un **margine di sicurezza** (20-30%) per compensare l'imperfezione dei filtri reali.
#### Numero di bit
Il numero di bit influenza direttamente la risoluzione del segnale digitale:
- Un numero maggiore di bit riduce l'errore di quantizzazione e migliora la fedeltà rispetto al segnale originale.
- Tuttavia, un aumento del numero di bit comporta un costo più alto in termini di:
    - **Risorse hardware.**
    - **Consumo energetico.**
    - **Complessità di calcolo.**
#### Adattamento alle applicazioni
Il numero di bit e la risoluzione dipendono dalle esigenze dell’applicazione.
1. **Applicazioni con bassa criticità**:
    - Es. controllo della temperatura in un termostato.
    - Una digitalizzazione a bassa risoluzione (es. 8 bit) può essere sufficiente, riducendo i costi energetici e di implementazione.
2. **Applicazioni ad alta criticità**:
    - Es. centraline satellitari o monitoraggio di parametri vitali in ambito medico.
    - Richiedono un’elevata precisione e quindi un numero di bit maggiore (es. 32 bit).
    - La sicurezza e l’accuratezza superano i vincoli economici e di risorse hardware.
#### Importanza della criticità
La criticità dell’applicazione guida le scelte progettuali:
- **Progetti medici e aerospaziali**: la precisione e l’affidabilità sono prioritarie.
- **Progetti di consumo quotidiano**: la semplicità e il risparmio energetico sono più rilevanti.