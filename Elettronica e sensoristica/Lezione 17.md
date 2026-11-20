# Circuiti di condizionamento: introduzione e principi di funzionamento
I circuiti di condizionamento sono fondamentali per migliorare l’efficienza e l’affidabilità dei sensori. In questa trattazione, partiremo con una panoramica sui circuiti di base, come quelli passivi, per poi approfondire concetti teorici e applicazioni pratiche. L’obiettivo iniziale sarà delineare un quadro generale fino a un punto di intervento specifico, utile per comprendere le potenzialità dei circuiti condizionatori.
## Circuiti passivi e sensori
I circuiti passivi rappresentano una delle tecnologie più utilizzate per adattare i segnali provenienti dai sensori. Questi circuiti svolgono un ruolo chiave nel trattamento dei segnali per ottimizzarne la qualità, ad esempio registrando e filtrando informazioni importanti. Nel contesto dell'elettronica e della sensoristica, questi componenti sono essenziali per garantire una lettura accurata dei dati.
Quando lavoriamo con i sensori, è spesso necessario integrare uno stadio di amplificazione o altre relazioni di adattamento per rendere il segnale più chiaro e compatibile con i successivi stadi di elaborazione. Per esempio, un sensore analogico può generare un segnale il cui valore dipende da una grandezza fisica specifica, come la temperatura o la luce. Questo segnale richiede un'accurata conversione e amplificazione per essere gestito correttamente.
## Amplificazione e conversione del segnale
Un esempio tipico di circuito di condizionamento è quello che utilizza una resistenza $R$ e una corrente $I$ costante, generando una tensione proporzionale $V = R \cdot I$. Questo segnale in tensione può poi essere ulteriormente elaborato per ottenere una rappresentazione utile in altri formati, come una corrente, attraverso processi di conversione appropriati.
Altre applicazioni includono circuiti che sfruttano parametri fisici come la luce o la temperatura per generare segnali. Ad esempio, una resistenza può essere progettata per variare con la temperatura, producendo un segnale di tensione che rappresenta questa relazione fisica. Questa tecnica è comune nei sensori termici o ottici.
### Filtraggio e condizionamento del segnale
Un’altra funzione critica dei circuiti di condizionamento è il filtraggio. Questo processo consente di isolare il segnale di interesse rimuovendo componenti indesiderate, come rumore o disturbi. Il circuito può includere filtri specifici per migliorare la qualità del segnale e renderlo adatto a ulteriori elaborazioni.
In alcuni casi, è necessario effettuar e una traslazione di livello del segnale, ad esempio, adattandolo a un intervallo operativo diverso. Se un sensore funziona tra 0 e 2 V, ma il circuito successivo richiede un intervallo tra 0 e 3 V, il condizionamento del segnale diventa fondamentale per garantire la compatibilità.
### Applicazioni avanzate e sfide tecnologiche
I circuiti di condizionamento trovano applicazione in numerosi settori, tra cui dispositivi elettronici sensibili e strumentazione avanzata. Tuttavia, una delle principali difficoltà è gestire segnali con ampiezze estremamente variabili o disturbi di elevata intensità. In questi casi, il circuito deve essere progettato per sopportare scariche elettriche o rumori di alta frequenza senza compromettere l'integrità del segnale utile.
Un'altra sfida è il design di filtri specifici che lascino passare solo le frequenze desiderate, migliorando la qualità del segnale senza introdurre ritardi o distorsioni significative.
## Introduzione ai circuiti di condizionamento
I circuiti di condizionamento permettono di adattare segnali per diverse applicazioni, con approcci semplici e complessi a seconda delle necessità. Un aspetto fondamentale è la relazione tra il segnale in ingresso e quello in uscita, che consente di definire parametri essenziali per la progettazione e il funzionamento del circuito.
### Segnali di ingresso ed uscita
Un circuito di condizionamento classico prevede un segnale in ingresso, che può essere una tensione o una corrente, e produce un segnale di uscita. La chiave per il funzionamento del circuito è determinare e controllare le relazioni tra ingresso e uscita.
Ad esempio, se l’ingresso è una sorgente di tensione, possiamo definire:
- **Tensione di ingresso** ($V_{in}$)
- **Corrente di ingresso** ($I_{in}$)
- **Tensione di uscita** ($V_{out}$)
- **Corrente di uscita** ($I_{out}$)
Le relazioni tra queste grandezze sono cruciali per la comprensione del comportamento del circuito.
### Definizione dei guadagni
#### Guadagno di tensione
Il guadagno di tensione ($A_v$) è definito come il rapporto fra la tensione di uscita e la tensione di ingresso. $$A_v = \frac{V_{out}}{V_{in}}$$
#### Guadagno di corrente
Il guadagno di corrente ($A_i$) è il rapporto fra la corrente di uscita e quella in ingresso: $$A_i = \frac{I_{out}}{I_{in}}$$
#### Guadagno di potenza
Il guadagno di potenza ($A_p$) è il prodotto dei guadagni di tensione e di corrente: $$A_p = A_v \cdot A_i$$
#### Esempio numerico
Supponiamo di avere i seguenti dati: 
- $V_{in} = 2V$, $I_{in} = 2 mA$
- $V_{out} = 3V$, $I_{out} = 5 mA$
Il guadagno di tensione sarà: $$A_v = \frac{V_{out}}{V_{in}} = \frac 3 2 = 1.5$$Il guadagno di corrente: $$A_i = \frac{I_{out}}{I_{in}} = \frac 5 2 = 2.5$$Il guadagno di potenza: $$A_p = A_v \cdot A_i = 1.5 \cdot 2.5 = 3.75$$
#### Relazioni e applicazioni
Comprendere il rapporto tra ingresso e uscita è essenziale per progettare circuiti efficienti. A seconda delle esigenze, possiamo utilizzare circuiti attivi (che includono amplificatori) o passivi (che si basano su componenti come resistenze e condensatori).
Ad esempio, un circuito può essere progettato per amplificare un segnale debole o per adattare una sorgente di potenza al carico desiderato. Se un segnale ha un guadagno combinato insufficiente, è possibile compensare aumentando singolarmente il guadagno di tensione o di corrente.
### Analisi dei segnali periodici
Quando si studiano segnali periodici, come il seno e il coseno, è fondamentale comprendere il loro comportamento e le relazioni matematiche che li definiscono. Un segnale sinusoidale può essere rappresentato genericamente come: $$f(t) = A \cdot \sin(\omega t + \phi)$$Dove:
- $A$ è l'ampiezza 
- $\omega$ la pulsazione (in radianti al secondo)
- $\phi$ la fase
Per esempio, un segnale sinusoidale $\sin(\omega t)$ rappresenta un'oscillazione armonica pura. E' importante notare che il seno e il coseno hanno un comportamento sfasato: il coseno inizia da 1 per $t = 0$, mentre il seno inizia da 0
### Proprietà del seno e del coseno
#### Sfasamento
Lo sfasamento tra seno e coseno è un elemento chiave nella loro analisi. La relazione fondamentale tra seno e coseno con uno sfasamento di $90°$ è: $$\sin(\omega t + \frac \pi 2) = \cos(\omega t)$$Analogamente: $$\cos(\omega t + \frac \pi 2) = -\sin(\omega t)$$Queste relazioni sono utilizzate frequentemente nei sistemi che richiedono conversioni tra rappresentazioni sinusoidali.
#### Somma e differenza degli angoli
Le identità trigonometriche fondamentali per la somma e la differenza degli angoli sono: $$\sin(A + B) = \sin(A)\cos(B) + \cos(A)\sin(B)$$$$\cos(A + B) = \cos(A)\cos(B) - \sin(A)\sin(B)$$Queste formule sono essenziali per decomporre o combinare segnali sinusoidali.
### Applicazioni dei segnali sinusoidali
#### Somma di segnali
Se si combinano due segnali sinusoidali, ad esempio $\sin(\omega t)$ e $\cos(\omega t)$, il risultato può essere rappresetato come un unico segnale di una certa ampiezza e fase. Questa combinazione è utile in ambiti come l'elaborazione del segnale o lacomunicazione
#### Analisi di comportamenti periodici
Ad esempio, un segnale $\sin(\omega t)$ varia fra -1 e 1, attraversando lo zero a intervalli regolari. Il coseno, invece, ha un massimo di corrispondenza di $t = 0$, risultando così complemenatre la seno. Questa complementarietà è alla base di molti sistemi di modulazione e analisi spettrale. 
#### Esempio numerico
Consideriamo due segnali sinusoidali con parametri noti:
- $f_1(t) = \sin(\omega t)$
- $f_2(t) = \cos(\omega t)$ 
Per determinare il comportamento combinato di questi segnali, utilizziamo le identità trigonometriche: $$f_1(t) + f_2(t) = \sin (\omega t) + \cos (\omega t)$$Se calcoliamo il valore istantaneo per $\omega t = \frac \pi 4$ otteniamo: $$f_1(\frac \pi 4) + f_2(\frac \pi 4) = \sin(\frac \pi 4) + \cos (\frac \pi 4) = \sqrt 2$$
### Comportamento di circuiti con carica e scarica
Un circuito elettrico può alternare tra stati di **corto circuito** e **circuito aperto**, a seconda delle sue caratteristiche. Ad esempio, un circuito inizialmente chiuso può comportarsi come aperto durante la scarica, ma tornare ad essere chiuso durante la carica. Questo comportamento dinamico è tipico di componenti sensibili, come i sensori, che reagiscono alle variazioni del carico elettrico.
In un circuito resistivo, la tensione attraverso una resistenza ($R$) è proporzionale alla corrente che vi scorre, secondo la legge di Ohm: $$V = I \cdot R$$La corrente è in afse con la tensione, ma l'ampiezza dipende dal valore resistivo
### Comportamento di circuiti con componenti reattivi
Quando entrano in gioco componenti reattivi come condensatori e induttori, il comportamento del circuito cambia. La relazione tra corrente e tensione in questi componenti non è in fase:
1. **Condensatori**: la corrente anticipa la tensione di $90°$. La relazione fondamentale è: $$I_C = C \cdot \frac{d V_C}{dt}$$Dove:
	1. $C$ è la capacità del condensatore
	2. $V_C$ è la tensione ai capi del condensatore
	Questo significa che, per una tensione sinusoidale $V_C(t) = V_m \sin(\omega t)$, la corrente sarà: $$I_C(t) = \omega CV_m\cos(\omega t) = \omega CV_m \sin (\omega t + \frac \pi 2)$$
2. **Induttori**: la tensione ai capi dell'induttore anticipa la corrente di $90°$. La relazione è: $$V_L = L \frac{dI_L}{dt}$$Dove: 
	1. $L$ è l'induttanza
	2. $I_L$ è la corrente nell'induttore
#### Sfasamenti fra tensione e corrente
Lo sfasamento tra tensione e corrente varia a seconda della natura del circuito:
- Nei **circuiti puramente resistivi**, tensione e corrente sono in fase ($0°$)
- Nei **circuiti capacitivi**, la corrente è in anticipo di $90°$ rispetto la tensione
- Nei **circuiti induttivi**, la corrente è in ritardo di $90°$ rispetto la tensione. 
Quando si combinano resistenze, condensatori e induttori, lo sfasamento complessivo dipende dalla combinazione di questi elementi. Ad esempio, un circuito RLC avrà uno sfasamento intermedio che dipende dalla frequenza del segnale.
#### Applicazioni e calcoli in esempio
##### Capacità di un condensatore
Per un condensatore alimentato con un segnale sinusoidale $V(t) = V_m \sin(\omega t)$, calcoliamo la corrente attraverso il condensatore con: $$I_C(t) = \omega C V_m\cos(\omega t)$$Se $V_m = 50V, \omega  = 1000 rad/s$ e $C = 50 \mu F$, allora: $$I_C(t) = 1000 \cdot 50 \cdot 10^{-6}\cdot 50\cos(\omega t) = 2.5\cos(\omega t)A $$
##### Induttore in un circuito AC
Per un induttore attraverso da una corrente $I_L(t) = I_ms\sin(\omega t)$, la tensione sarà: $$V_L(t) = L \frac{dI_L}{dt} = \omega LI_m\cos(\omega t)$$Se $I_m = 2A$, $\omega = 500 rad/s$ e $L = 20mH$, allora: $$V_L(t) = 500 \cdot 0.02 \cdot 2\cos(\omega t) = 20\cos(\omega t)V$$
#### Analisi dei circuiti con capacità e frequenza
In un circuito elettrico, la relazione tra tensione e corrente varia a seconda del tipo di componente utilizzato. Quando si considerano condensatori o induttori, le grandezze elettriche sono sfasate nel tempo, e questo sfasamento dipende dalla frequenza del segnale.
Ad esempio, nei condensatori, la corrente **anticipa** la tensione, mentre negli induttori avviene il contrario: la tensione **anticipa** la corrente.
#### Comportamento del condensatore
Un condensatore si comporta come un elemento reattivo, e la relazione tra la corrente e la tensione ai suoi capi è espressa da: $$I_C = C \frac{dV_C}{dt}$$Dove:
- $C$ è la capacità
- $V_C$ è la tensione ai capi del condensatore
Per una tensione sinusoidale $V_C(t) = V_m \sin(\omega t)$, la corrente diventa: $$I_C(t) = \omega CV_m\cos(\omega t) = \omega CV_m \sin(\omega t + \frac \pi 2)$$Questo implica che la corrente è **in anticipo** di $90°$ rispetto la tensione
#### Comportamento dell'induttore
Negli induttori, la relazione tra tensione e corrente è: $$V_L = L \frac{dI_L}{dt}$$Dove:
- $L$ è l'induttanza
- $I_L$ è la corrente dell'induttore
Per una corrente sinusoidale $I_L(t) = I_m \sin(\omega t)$, la tensione diventa: $$V_L(t) = \omega LI_m \cos(\omega t) = \omega LI_m \sin (\omega t + \frac \pi 2)$$In questo caso, la tensione è **in anticipo** di 90° rispetto la corrente
#### Reattanza e frequenza
La reattanza è la resistenza che un componente reattivo oppone al passaggio della corrente alternata e dipende dalla frequenza del segnale.
1. **Reattanza Capacitiva** $X_C$: $$X_C = \frac 1 {\omega C}$$Dove $\omega = 2\pi f$ è la pulsazione. Aumentando la frequenza, la reattanza capacitiva diminusice, permettendo anche un maggior flusso di corrente
2. **Reattanza induttiva** $X_L$: $$X_L = \omega L$$Aumentando la frequenza, la reattanza induttiva cresce, limitando il passaggio della corrente
#### Effetti combinati: circuiti RLC
Quando si combinano resistenze, condensatori e induttori in un circuito, il comportamento complessivo dipende dalla frequenza del segnale. La risposta del circuito può essere analizzata considerando l'impedenza totale: $$Z = R + j(X_L - X_C)$$Dove: 
- $R$ è la resistenza
- $X_L$ la reattanza induttiva
- $X_C$ è la reattanza capacitiva
#### Esempi di calcolo: condensatore con segnale sinusoidale
Consideriamo un condensatore di $C = 50 \mu F$ alimentato con una tensione sinusoidale $V(t) = 100 \sin(2\pi \cdot 50 t)$, dove la frequenza è $f = 50$Hz
La reattanza capacità sarà quindi: $$X_C = \frac 1{2\pi fC} = \frac 1{2\pi\cdot 50\cdot 50\cdot 10^{-6}}\approx 63.66 \Omega$$La corrente massima attraverso il condensatore è calcolata come: $$I_m = \frac{V_m}{X_C} = \frac{100}{63.66} \approx 1.57 A$$
#### Resistenza e reattanza
Nel contesto dei circuiti alternati (AC), la resistenza $R$ e la reattanza $X$ definiscono il comportamento del circuito rispetto al frequenza. Mentre la resistenza è indipendente dalla frequenza, la reattanza varia con essa. In particolare. 
- La **reattanza capacitiva** $X_C$ diminusice all'aumentare della frequenza
- La **reattanza induttiva** $X_L$ cresce con la frequenza
Questa relazione permette anche di progettare circuiti adattivi, dove l'impedenza totale cambia in base alla frequenza di lavoro. 
#### Calcolo della reattanza capacitiva
La reattanza capacitiva è definita come: $$X_C = \frac 1 {\omega C}$$Dove: 
- $\omega = 2 \pi f$  è la pulsazione angolare (rad/s)
- $C$ è la capacità (Farad)
#### Esempio di calcolo
Supponiamo di avere un condensatore con: 
- $C = 50 \mu F$
- $f = 100$Hz
La pulsazione angolare è: $$\omega = 2\pi \cdot 100 = 628.32 \text{ rad/s}$$La reattanza capacitiva diventa: $$X_C = \frac1{628.32 \cdot 50\cdot 10^{-6}}\approx 31.83\Omega$$Se la tensione applicata è $V(t) = 6\cos(\omega t)$, la corrente massima sarà: $$I_m = \frac{V_m}{X_c} = \frac 6 {31.83} \approx 0.188 A$$
#### Variazione della reattanza con la frequenza
Se la frequenza aumenta, ad esempio a $f = 500$Hz, la reattanza capacitiva diminusice: $$\omega = 2 \pi \cdot 500 = 3141.59 \text{rad/s}$$$$X_C = \frac 1 {3141.59 \cdot 50 \cdot 10^{-6}}\approx 6.37 \Omega$$La corrente massima ora sarà: $$I_m = \frac{V_m}{X_C} = \frac 6 {6.37} \approx 0.942$$Questo mostra che, all’aumentare della frequenza, la reattanza capacitiva si riduce, permettendo il passaggio di una corrente maggiore.
#### Reattanza induttiva
La reattanza induttiva è definita come: $$X_L = \omega L$$Dove:
- $L$ è l'induttanza (Henry)
#### Esempio di calcolo
Supponiamo di avere un induttore con:
- $L = 0.1$H, 
- $f = 100 Hz$ 
La pulsazione angolare è: $$\omega = 2 \pi \cdot 100 = 628.32 \text{rad/s}$$La reattanza induttiva diventa quindi: $$X_L = 628.32 \cdot 0.1 = 62.83\Omega$$Se la tensione applicata è $V(t) = 6\cos(\omega t)$, la corrente massima sarà: $$I_m = \frac{V_m}{X_L} = \frac{6}{62.83}\approx 0.0955A$$
##### Impedenza nei circuiti RLC
In un circuito RLC, l’impedenza totale è data da: $$Z = \sqrt{R^2 + (X_L - X_C)^2}$$
##### Esempio combinato
Supponiamo un circuito con:
- $R = 10 \Omega$
- $X_L = 62.83 \Omega$
- $X_C = 31.83 \Omega$
L'impedenza sarà: $$Z = \sqrt{10^2 + (62.83 - 31.83)^2} \approx32.57\Omega$$La corrente massima con $V_m = 6V$ sarà: $$I_m = \frac{V_m}{Z} = \frac 6 {32.57} \approx 0.184 A$$
## Introduzione all'impedenza nei circuiti AC
In un circuito in corrente alternata (AC), l'**impedenza** ($Z$) rappresenta l'opposizione totale al passaggio della corrente. L'impedenza tiene conto di: 
- **Resistenza** ($R$): componente che dissipa energia indipendentemente dalla frequenza
- **Reattanza** ($X$): componente che dipende dalla frequenza e comprende:
	- La **reattanza capacitiva** ($X_C$), che diminuisce con l'uamentare della frequenza
	- La **reattanza induttiva** ($X_L$), che cresce con l'aumentare della frequenza. 
L'impedenza complessiva è un numero complesso dato da: $$Z = R + jX$$Dove $j$ è l'unica immaginaria ($j^2 = -1$).
#### Resistenza nei circuiti AC
La resistenza $R$ è la parte reale dell'impedenza ed è indipendente dalla frequenza. In corrente alternata, la resistenza oppone lo stesso tipo di ostacolo che opporrebbe in corrente continua (DC). La corrente e la tensione rimangono **in fase**.
#### Impedenza: una vista complessa
L'impedenza totale di un circuito è: $$Z = R + j(X_L - X_C)$$
##### Modulo e fase dell'impedenza
Il modulo di $Z$ (l'ampiezza dell'impedenza) è dato da: $$|Z| = \sqrt{R^2 + (X_L - X_C)^2}$$La fase dell'impedenza, cioè lo sfasamento fra tensione e corrente, è data da: $$\theta = \arctan(\frac{X_L - X_C}{R})$$
#### Esempio di calcolo: impedenza in circuito RLC
Supponiamo un circuito RLC con: 
- Resistenza $R = 10 \Omega$
- Reattanza induttiva $X_L = 50 \Omega$
- Reattanza capacitiva $X_C = 30 \Omega$
##### Calcolo del modulo di impedenza
$$|Z| = \sqrt{R^2 + (X_L - X_C)^2} = \sqrt{10^2 + (50-30)^2} = \sqrt{100 + 400} \approx 22.36 \Omega$$
##### Calcolo della fase di impedenza
$$\theta = \arctan(\frac{X_L - X_C}{R}) = \arctan(\frac{50-30}{10}) = \arctan(2) \approx 63.43°$$
#### Comportamento del circuito con impedenza
##### Influenza sull'ampiezza
L'ampiezza della corrente nel circuito è determinata dalla relazione: $$I  = \frac V {|Z|}$$Dove $V$ è la tensione applicata. Una maggiore impedenza riduce l'ampiezza della corrente. 
##### Influenza sulla fase
L'angolo $\theta$ indica lo sfasamento fra la tensione e la corrente. In presenza di una reattanza induttiva predominante ($X_L > X_C$), la tensione anticipa la corrente. Se invece la reattanza capacitiva è predominante ($X_C > X_L$), la corrente anticipa la tensione. 
#### Impedenza in forma complessa
La notazione complessa è utile per rappresentare le relazioni tra tensione e corrente. Per esempio, la tensione può essere scritta come: $$V(t) = V_{p}e^{j \omega t}$$E la corrente come: $$I(t) = I_pe^{j(\omega t-\theta)}$$
### Concetto di impedenza
L'**impedenza** rappresenta l'opposizione al passaggio della corrente in un circuito elettrico in corrente alternata (AC). Essa combina resistenza ($R$) e la reattanza ($X$) ed è espressa come: $$Z = R + jX$$Dove:
- $R$ è la parte reale, corrispondente alla resistenza
- $jX$ è la parte immaginaria, corrispondente alla reattanza. 
L'impedenza determina sia l'**ampiezza** che la **fase** della tensione e della corrente in un circuito.
#### Guadagno in circuiti resistivi
In un circuito resistivo, il guadagno in tensione si calcola utilizzando il rapporto tra due resistenze. Ad esempio, se si dispone di un divisore di tensione costituito da due resistenze $R_1$ e $R_2$, il rapporto fra la tensione di uscita ($V_{out}$) e quella di ingresso ($V_{in}$) è: $$\frac{V_{out}}{V_{in}} = \frac{R_2}{R_1 + R_2}$$
##### Esempio
Se $R_1 = 1k\Omega$ e $R_2 = 2k \Omega$, il guadagno sarà: $$\frac{V_{out}}{V_{in}} = \frac 2 3$$
#### Impedenza nei circuiti AC
Nei circuiti AC, l'impedenza introduce dipendenza dalla frequenza. Questo significa che:
- Componenti reattivi, come condensatori e induttori, variano la loro reattanza in funzione della frequenza.
- L'impedenza totale è data dalla combinazione di resistenza e reattanza, il cui valore complessivo varia con la frequenza del segnale.
La relazione generale per l'impedenza complessiva è: $$Z = R + j(X_L - X_C)$$Dove: 
- $X_L = \omega L$ è la reattanza induttiva
- $X_C = \frac 1{\omega C}$ è la reattanza capacitiva
- $\omega = 2 \pi f$ è la pulsazione
#### Analisi armonica e filtri
##### Scomposizione di un segnale
Un segnale complesso può essere scomposto in una somma di segnali sinusoidali, chiamati **armoniche**. Queste armoniche sono multipli interi della frequenza fondamentale: $$f_n = n \cdot f_0$$Dove: 
- $f_0$ è la frequenza fondamentale
- $n$ è un numero intero positivo
#### Esempio
Un segnale periodico con $f_0 = 50Hz$ avrà armoniche a 100Hz, 150Hz, 200Hz e così via. 
#### Applicazione dei filtri
I filtri elettronici sono progettati per isolare una frequenza di interesse o per attenuare frequenze indesiderate:
- Un **filtro passa-basso** lascia passare le frequenze inferiori a una soglia.
- Un **filtro passa-alto** lascia passare le frequenze superiori a una soglia.
- Un **filtro passa-banda** lascia passare solo una banda specifica di frequenze.
##### Esempio di divisore di tensione con impedenze
Se un divisore di tensione è costituito da un condensatore ($C$) e una resistenza ($R$), la tensione di uscita sarà: $$\frac{V_{out}}{V_{in}} = \frac{Z_C}{R + Z_C}$$Dove: $$Z_C = \frac 1 {j \omega C}$$Supponendo: 
- $R = 1 k \Omega$
- $C = 1 \mu F$
- $f$ = 50 Hz 
La reattanza capacitiva sarà: $$X_C = \frac 1 {2 \pi \cdot 50 \cdot 10^{-6}} \approx 3183 \Omega$$La tensione di uscita sarà quindi: $$\frac{V_{out}}{V_{in}} = \frac{3183}{1000 + 3183} \approx 0.76$$L'impedenza e la scomposizione armonica dei segnali sono strumenti fondamentali per progettare e analizzare circuiti AC. La comprensione di questi concetti permette di:
- Ottimizzare la risposta di un circuito in frequenza.
- Isolare segnali di interesse mediante filtri.
- Analizzare segnali complessi e le loro armoniche.
# Filtraggio dei segnali
Nel trattamento dei segnali elettrici, un obiettivo fondamentale è **filtrare le componenti indesiderate** lasciando passare solo quelle di interesse. Questo processo è essenziale per migliorare la qualità del segnale e ridurre interferenze come il rumore di rete elettrica.
## Scomposizione e filtraggio
Un segnale complesso può essere scomposto in diverse frequenze. Utilizzando tecniche di filtraggio, possiamo:
1. Isolare le componenti di frequenza rilevanti.
2. Eliminare interferenze come il rumore.
Ad esempio, un segnale contaminato da rumore a 50Hz (tipico della rete elettrica) può essere ripulito filtrando questa frequenza specifica.
## Tipi di rumore e fonti di disturbo
### Rumore di rete
Il rumore a 50Hz proviene dalla rete elettrica e può influire su: 
- Prese elettriche
- Sistemi elettronici sensibili
Per eliminare questo rumore, è necessario un filtro che attenui specificamente la componente di 50Hz
### Rumore generato internamente
Oltre al rumore esterno, anche i dispositivi elettronici possono generare rumore a basse frequenze, dovuto a:
- Instabilità interne.
- Oscillazioni termiche.
Questo rumore può essere attenuato mediante filtri adatti.
### Tipologie di filtri elettronici
#### Filtro passa-basso
Un filtro **passa-basso** lascia passare le frequenze inferiori a una soglia definita ($f_c$) e attenua le frequenze più alte. La risposta ideale è: $$H(f) = \begin{cases*} 1 \quad \text{se } f\leq f_c \\ 0 \quad \text{se} f > f_c \end{cases*}$$
#### Filtro passa-alto
Un filtro **passa-alto** lascia passare le frequenze superiori a $f_c$ e attenua quelle più basse: $$H(f) = \begin{cases*} 0 \quad \text{se } f<f_c \\ 1 \quad \text{se } f \geq f_c \end{cases*}$$
#### Filtro passa-banda
Un filtro **passa-banda** lascia passare solo un intervallo specifico di frequenze, attenuando sia quelle inferiori sia quelle superiori a una banda definita ($f_1, f_2$: $$H(f) = \begin{cases*} 0 \quad \text{se } f_1 \leq f \leq f_2 \\ 1 \quad \text{altrimenti} \end{cases*}$$
#### Filtro elimina-banda
Un filtro **elimina-banda** fa l'opposto del passa-banda, attenuando un intervallo specifico di frequenze mentre lascia passare tutte le altre.
#### Considerazione sull'implementazione dei filtri
In un circuito reale, la risposta dei filtri non può essere un passaggio netto da 0 a 1 o viceversa. Esiste una transizione graduale fra le frequenze filtrate e quelle non filtrate, dovuta alle proprietà dei componenti elettronici. 
##### Guadagno dei filtri
Il guadagno ($G$) di un filtro definisce l'ampiezza relativa della frequenza trasmessa. Per un filtro ideale $$G(f) = \begin{cases*} 1 \quad \text{frequenze lasciate passare}\\ 0 \quad \text{frequenze attenuate} \end{cases*}$$Tuttavia, nei filtri reali, il guadagno varia gradualmente. 
#### Esempio pratico: filtraggio di un segnale contaminato
Supponiamo di avere un segnale con una componente a 50Hz e di volerla eliminare. Usiamo un filtro elimina-banda con: 
- Frequenza centrale $f_0 = 50Hz$
- Banda di attenuazione: $f_1 = 45Hz$, $f_2 = 55Hz$
Il filtro attenuerà tutte le frequenze fra 45 e 55Hz, lasciando passare le altre. La tensione di uscita sarà pulita e anche priva di disturbo della rete. 
### Filtri passivi ed attivi: caratteristiche e differenze
I **filtri elettronici** sono circuiti utilizzati per isolare specifiche componenti di frequenza di un segnale. Questi filtri possono essere classificati in due grandi categorie:
- **Filtri passivi**: composti da resistenze, induttori e condensatori, non necessitano di alimentazione esterna.
- **Filtri attivi**: utilizzano componenti come amplificatori operazionali e richiedono una fonte di alimentazione esterna.
#### Filtri passivi
##### Caratteristiche
I filtri passivi:
- Sono costituiti esclusivamente da componenti passivi come resistenze ($R$), induttori ($L$) e condensatori ($C$).
- Non necessitano di alimentazione esterna.
- Non forniscono guadagno (il guadagno massimo è pari a 1).
- Sono utili per **filtrare le componenti indesiderate** di un segnale, come rumore o armoniche non desiderate.
##### Limitazioni
- Non amplificano il segnale, il che li rende inadatti per applicazioni dove il segnale deve essere potenziato.
- Hanno una risposta limitata a frequenze molto basse o molto alte.
#### Filtri attivi
##### Caratteristiche
I filtri attivi:
- Includono componenti come amplificatori operazionali, che richiedono alimentazione esterna.
- Possono fornire un **guadagno maggiore di 1**, amplificando il segnale.
- Sono in grado di generare una risposta più flessibile e precisa rispetto ai filtri passivi.
##### Vantaggi
- Permettono di progettare circuiti con pendenze più elevate nei punti di taglio.
- Possono eliminare la necessità di induttori, semplificando il design e riducendo i costi.
#### Tipologie di filtri
##### Passa-basso
Un filtro **passa-basso** lascia passare le frequenze inferiori a una determinata soglia e attenua le frequenze superiori. È spesso utilizzato per ridurre il rumore ad alta frequenza.
##### Passa-alto
Un filtro **passa-alto** lascia passare le frequenze superiori a una determinata soglia e attenua quelle inferiori. È utile per eliminare il rumore a bassa frequenza, come quello della rete elettrica a 50Hz
##### Passa-banda
Un filtro **passa-banda** lascia passare solo le frequenze comprese tra due valori di soglia, attenuando sia quelle inferiori sia quelle superiori.
##### Elimina-banda
Un filtro **elimina-banda** attenua una specifica banda di frequenze, lasciando passare tutte le altre. È utile per eliminare rumori specifici, come armoniche indesiderate.
#### Confronto fra filtri passivi ed attivi
| **Caratteristica** | **Filtri Passivi**                  | **Filtri Attivi**                  |
| ------------------ | ----------------------------------- | ---------------------------------- |
| **Componenti**     | Resistenze, condensatori, induttori | Include amplificatori operazionali |
| **Alimentazione**  | Non necessaria                      | Necessaria                         |
| **Guadagno**       | Massimo 1                           | Può essere maggiore di 1           |
| **Applicazioni**   | Filtraggio di base                  | Filtraggio avanzato                |
#### Esempio pratico: uso di un filtro passivo
![[Pasted image 20241122231556.png]]