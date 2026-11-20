# Regime sinusoidale permanente
Nel nostro percorso di studio sull'elettromagnetismo, abbiamo affrontato il comportamento dei circuiti in **regime sinusoidale permanente**. Questo tema, apparentemente banale, è cruciale per due motivi principali.
Da un lato, rappresenta il punto di partenza per comprendere la distribuzione dell'energia nei circuiti, fondamentale in ambito ingegneristico. Dall'altro, costituisce un primo approccio all'**analisi in frequenza**, una metodologia essenziale per applicazioni come l'elaborazione dei segnali. Per esempio, tecnologie avanzate come la risonanza magnetica nucleare sfruttano il dominio trasformato per effettuare operazioni complesse e ricostruire immagini. Questo concetto teorico, quindi, è rilevante in numerosi contesti applicativi.
## Analisi della potenza e del regime sinusoidale permanente
![[image-1444.png]]
L'analisi energetica di un circuito richiede di esaminare la **potenza** scambiata tra i suoi componenti. Questo concetto si basa sull'interazione tra **tensione** e **corrente**, senza la quale non si avrebbe scambio di energia. Consideriamo un sistema composto da un generatore e una rete lineare passiva, separati da un punto di analisi, ovvero il carico. In regime sinusoidale permanente, tensione e corrente sono descritte da grandezze sinusoidali a **frequenza fissa** (o pulsazione $\omega$).
Le variazioni nel comportamento del circuito sono determinate esclusivamente da **ampiezza** e **fase**, il che consente di sintetizzare il sistema usando il concetto di **fasore**. Per rappresentare la tensione $V$ e la corrente $I$, possiamo usare: $$V(t) = |V| \cdot \cos(\omega t + \phi_V), \quad I(t) = |I| \cdot \cos(\omega t + \phi_I)$$
## Potenza istantanea e ruolo dello sfasamento
La potenza istantanea, che rappresenta il prodotto tra tensione e corrente in un determinato istante, è una definizione universale valida per qualsiasi tipo di eccitazione e componente del circuito, sia lineare che non lineare: $$P(t) = V(t)\cdot I(t)$$Questa relazione deriva dalla definizione fondamentale delle grandezze elettriche:
- La **tensione** $V$ è il lavoro $J$ per unità di carica $C$
- La **corrente** $I$ è la carica $C$ trasferita per unità di tempo $s$. 
Combinando le definizioni, otteniamo: $$P = \frac {\text{Energia}} {\text{Tempo}}$$Che si misura in watt $W$. 
### Sfasamento fra tensione e corrente
Nel caso sinusoidale, tensione e corrente non sono sempre allineate, a meno che il carico sia puramente resistivo. Con componenti reattivi (induttori o condensatori), si introduce uno **sfasamento** tra le due grandezze. Questo fenomeno è fondamentale per descrivere gli scambi energetici nel circuito. In particolare:
- **Resistori**: Tensione e corrente sono in fase.
- **Induttori e condensatori**: Si verifica uno sfasamento, rispettivamente in ritardo o in anticipo, che influisce sulla natura degli scambi energetici.
### Calcolo della potenza per un carico generico
Consideriamo ora un carico generico, con tensione e corrente descritte rispettivamente da: $$V(t) = |V| \cdot \cos(\omega t + \phi_V), \quad I(t) = |I| \cdot \cos(\omega t + \phi_I)$$La potenza istantanea è calcolata moltiplicando le due espressioni: $$P(t) = V(t) \cdot I(t) = |V|\cdot |I| \cdot \cos(\omega t + \phi_V) \cdot \cos(\omega t + \phi_I)$$Applicando le identità trigonometriche, possiamo decomporre questa espressione per ottenere i contributi dovuti alla **potenza attiva** (effettiva) e alla **potenza reattiva** (oscillante).
### Analisi della potenza: comprensione del comportamento temporale
#### Moltiplicazione di coseni e interpretazione della potenza istantanea
![[image-1445.png]]
L'espressione iniziale per la **potenza istantanea** $P(t)$), ottenuta come prodotto tra due coseni, non è immediatamente comprensibile. La complessità deriva dal fatto che la fase può essere arbitraria, rendendo difficile prevedere la forma d'onda della potenza. Per semplificare, si utilizza una relazione fondamentale della trigonometria, spesso nota come **formula di Eulero o di Wiener**, che afferma: $$\cos(\alpha) \cdot \cos(\beta) = \frac{\cos(\alpha - \beta) + \cos(\alpha + \beta)} 2$$Applicando questa formula, possiamo decomporre il prodotto di due coseni in due termini distinti. Nel nostro caso, ponendo $alpha = \omega t + \phi_V$ e $\beta = \omega t + \phi_I$ otteniamo: $$P(t) = \frac{|V| \cdot |I|}{2}[\cos(\phi_V - \phi_I) + \cos(2\omega t + \phi_V + \phi_I)]$$Questa espressione consente di distinguere due componenti principali della potenza:
1. **Potenza Media**: Il primo termine, $\cos(\phi_V - \phi_I)$, dipende solo dallo **sfasamento** fra tensione e corrente
2. **Potenza Oscillante**: Il secondo termine, $\cos(2\omega t + \phi_V  + \phi_I)$, è una sinusoide con frequenza doppia rispetto a quella della tensione e della corrente
#### Potenza media e ruolo dello sfasamento
Il primo termine dell'espressione, proporzionale a $\cos(\phi_V - \phi_I)$, è una costante che non dipende dal tempo, quindi rappresenta la **potenza media** ($P_{media}$): $$P_{media} = \frac{|V| \cdot |I|} 2 \cos(\phi_V - \phi_I)$$
- Se tensione e corrente sono **perfettamente allineate** ($\phi_V = \phi_I$), il coseno vale 1 e la potenza media raggiunge il suo massimo
- Se sono sfasate di $\pm 90°$ ($\phi_V - \phi_I = \pm \frac \pi 2$), il coseno vale 0 e la potenza media è nulla. 
Questo termine riflette l'energia effettivamente trasferita dal generatore al carico. 
##### Potenza oscillante e fenomeno delle frequenze doppie
Il secondo termine, proporzionale a $\cos(2 \omega t + \phi_V + \phi_I)$, introduce un'**oscillazione** intorno al valore medio. Questa componente oscilla a una frequenza doppia rispetto a quella originale $2\omega$. 
La potenza complessiva $P(t)$ varia quindi nel tempo combinando il valore costante della potenza media con un'oscillazione sinusoidale. $$P(t) = P_{media} + \frac{|V| \cdot |I|}{2} \cos(2 \omega t + \phi_V + \phi_I)$$
##### Visualizzazione grafica e interpretazione 
Se rappresentiamo $P(t)$ su un grafico, osserviamo: 
- La **potenza media** come una linea costante che dipende dallo sfasamento tra tensione e corrente.
- Una **sinusoide oscillante** con ampiezza pari a $\frac {{|V|} \cdot {|I|}} 2$, che si sovrappone alla potenza media
Questa oscillazione può risultare negativa in alcune fasi temporali, a seconda dello sfasamento e dell'ampiezza, ma il contributo medio rimane positivo se esiste una componente attiva di trasferimento di energia.
#### Frequenza doppia della potenza
![[image-1446.png]]
Un aspetto fondamentale è che la frequenza della potenza oscillante è **doppia** rispetto a quella della tensione e della corrente. Ad esempio, se tensione e corrente oscillano a 50 Hz, la potenza varierà a 100 Hz. Questo effetto è una conseguenza diretta del prodotto di due sinusoidi a pari frequenza.
In sintesi:
- La **potenza media** rappresenta l'energia effettiva trasferita.
- La **potenza oscillante** riflette le variazioni periodiche, introdotte dallo sfasamento tra tensione e corrente, che non contribuiscono al trasferimento netto di energia.
### Analisi della non linearità e comportamento dei sistemi con potenza elevata
#### Operatori non lineari e generazione di armoniche
In un sistema non lineare, gli operatori come l'elevazione al quadrato non preservano la frequenza del segnale in ingresso. Per esempio, se consideriamo un resistore, la potenza è proporzionale al **quadrato della tensione** ($P = V^2 / R$). Questo comportamento genera **armoniche superiori**
Se un segnale sinusoidale a una certa frequenza $f$ viene elevata al quadrato, viene creata una componente a **frequenza doppia** ($2f$), ovvero la **seconda armonica**. Analogamente: 
- Elevando al **cubo** si genera la terza armonica, oltre ad altre frequenze combinate.
- Elevando a potenze superiori, si producono armoniche sempre più alte.
Questa proprietà distingue i sistemi non lineari dai circuiti lineari, che conservano la frequenza del segnale in ingresso, producendo sempre una sinusoide della stessa frequenza.
#### Comportamento della potenza istantanea in sistemi reali
Nei sistemi reali, come un'abitazione connessa alla rete elettrica, la potenza istantanea presenta una componente **non sinusoidale ideale**. Questo è dovuto alla presenza di:
1. **Termini costanti** che rappresentano la traslazione media.
2. **Oscillazioni** con frequenza doppia rispetto a quella del segnale di tensione e corrente.
Per esempio, se tensione e corrente oscillano a 50 Hz, la potenza varia a 100 Hz, con un periodo dimezzato rispetto al segnale originale.
##### Esempio pratico: consumo energetico domestico
Consideriamo un'abitazione connessa alla rete elettrica. La potenza totale consumata dipende da:
- Una tensione costante ($V = 220\sqrt 2$, in valore efficace). 
- Una corrente variabile in base agli apparecchi accesi
Il costo dell'energia è calcolato come il prodotto della **potenza media** per il tempo di utilizzo, integrata su tutto il periodo di riferimento, solitamente espresso in **chilowattora (kWh)**: $$E_{consumo} = \int_{t_0}^{t_1}P(t)dt$$Dove: 
- $P(t)$ è la potenza istantanea
- L'integrale è normalizzato dividendo per 3600 per convertire in kWh. 
#### Penalità per scambi energetici reattivi
![[image-1447.png]]
Se l'abitazione contiene carichi **reattivi** (ad esempio, un grande condensatore), l'energia viene scambiata continuamente con la rete senza essere effettivamente consumata. Questo fenomeno si traduce in una circolazione inutile di potenza, che genera **penalità** economiche.
In questi casi:
1. **Energia reattiva**: Il condensatore accumula energia dalla rete e poi la restituisce, senza che venga utilizzata.
2. **Impatto economico**: Sebbene il consumo netto sia nullo, la circolazione di potenza richiede risorse dalla rete, che applica una tariffa aggiuntiva.
#### Integrale della potenza oscillante
Quando si integra una sinusoide su un numero intero di cicli, l'area totale sotto la curva risulta nulla. Questo è vero anche per la componente oscillante della potenza, che ha una media pari a zero: $$\int _0 ^T \cos(2\omega t)dt = 0$$Dove $T$ è il periodo di un ciclo completo. Pertanto, quando si calcola il consumo totale di energia su lunghi periodi (ad esempio due mesi), la componente oscillante non contribuisce al valore netto. 
#### Potenza media e concetto di consumo energetico
##### Concetto di potenza media e integrale
![[image-1448.png]]
Il concetto di **potenza media** è strettamente legato all'integrale della potenza istantanea su un determinato intervallo di tempo. Matematicamente, l'integrale di una funzione rappresenta il prodotto del suo **valore medio** per la durata dell'intervallo di integrazione. Questo principio è universale e si applica a ogni segnale.
Definiamo un segnale come somma di due componenti:
1. **Valore medio**: La parte costante che determina il consumo netto di energia.
2. **Parte alternata**: Le oscillazioni attorno al valore medio.
Quando integriamo il segnale su un intervallo, solo il valore medio contribuisce al risultato finale, mentre le oscillazioni si annullano. La potenza media, in questo contesto, rappresenta anche la **potenza attiva**, cioè l'energia effettivamente utilizzata per svolgere lavoro, come accendere un forno, raffreddare con un frigorifero o illuminare una stanza.
#### Potenza reattiva e oscillazioni
Le oscillazioni della potenza istantanea, invece, non contribuiscono al consumo netto di energia, ma introducono inefficienze. Queste oscillazioni possono derivare da:
- **Elementi resistivi**, che seguono un andamento sinusoidale.
- **Elementi reattivi** (induttori e condensatori), che accumulano e rilasciano energia periodicamente.
Ad esempio:
- Nei resistori, tensione (V) e corrente (I) sono in fase, quindi il segnale di potenza è sempre positivo.
- Negli elementi reattivi, tensione e corrente sono sfasate, generando alternanza tra potenza positiva e negativa.
#### Relazione fra tensione, corrente e potenza
##### Esempio grafico di tensione e corrente
Se rappresentiamo graficamente tensione (V) e corrente (I), osserviamo che:
1. In generale, V e I non hanno la stessa ampiezza e possono essere **sfasati**.
2. La potenza ($P = V \cdot I$) è positiva quando tensione e corrente hanno lo stesso segno (entrambi positivi o negativi) e negativa quando hanno segni opposti.
Questo comportamento introduce intervalli in cui:
- La potenza è **positiva** (energia trasferita al carico).
- La potenza è **negativa** (energia restituita alla sorgente).
##### Caso del resistore
![[image-1449.png]]
Nel caso di un resistore, la relazione tra tensione e corrente è lineare: $$V = R \cdot I$$O, in termini di fasori: $$\mathbf{V = R \cdot I}$$Essendo tensione e corrente proporzionali, sono sempre in **fase**. Questo implica che 
- La potenza istantanea $P = V \cdot I$ è sempre **positiva**
- La potenza media rappresenta il massimo possibile consumo, senza oscillazioni negative. 
Matematicamente: $$P(t) = R \cdot I^2 (t)$$Essendo $I^2(t)$ sempre non negativo, anche $P(t) \geq 0$. La potenza media è data da: $$P_{media} = \frac 1 2 V_m \cdot I_m$$Dove $V_m$ e $I_m$ sono i valori massimi della tensione e della corrente. 
#### Confronto fra elementi resistivi e reattivi
- Nei **resistori**, la potenza è sempre positiva, con picchi massimi e una media che coincide con il valore massimo possibile.
- Negli **elementi reattivi**, lo sfasamento tra V e I genera oscillazioni tra potenza positiva e negativa. Queste oscillazioni non contribuiscono al consumo netto di energia, ma creano inefficienze.
#### Analisi della potenza nell'induttore e confronto col resistore
##### Potenza media e istantanea: caso del resistore
Nel caso di un **resistore**, la potenza istantanea in regime sinusoidale è sempre positiva o nulla. Questo accade perché tensione (V) e corrente (I) sono **sempre allineate**: $$P(t) = V(t) \cdot I(t)$$Dato che $V$ e $I$ sono proporzionali ($V = R \cdot I$), il prodotto non può mai risultare negativo. 
#### Analisi della potenza dell'induttore e confronto con il resistore
##### Potenza media e istantanea: il caso del resistore
Nel caso di un **resistore**, la potenza istantanea in regime sinusoidale è sempre positiva o nulla. Questo accade perché tensione ($V$) e corrente ($I$) sono **sempre allineate**: $$P(t) = V(t) \cdot I(t)$$Dato che $V$ e $I$ sono proporzionali ($V = R \cdot I$), il prodotto non può mai risultare negativo. La potenza istantanea oscilla fra zero e un massimo positivo, e la **potenza media** rappresenta il consumo netto di energia, convertita dal resistore in calore. 
##### Comportamento dell'induttore
![[image-1450.png]]
Un **induttore**, invece, ha un comportamento completamente diverso. La tensione ai suoi capi è proporzionale alla derivata della corrente: $$V(t) = L \frac{dI(t)}{dt}$$La derivata introduce uno **sfasamento di 90°** ($\frac \pi 2$) fra tensione e corrente, con la tensione che **anticipa** la corrente. Di conseguenza. 
1. In certi intervallo di tempo, $V$ e $I$ hanno lo stesso segno, rendendo la potenza istantanea positiva. 
2. In altri intervalli $V$ e $I$ hanno segni opposti, rendendo anche la potenza negativa. 
#### Potenza media nell'induttore
Quando tensione e corrente sono sfasate di $90°$, la **potenza media** è nulla. Questo si verifica perchè gli intervalli in cui la potenza è positiva e quelli in cui è negativa si bilanciano perfettamente. Graficamente:
- La potenza istantanea oscilla intorno a zero
- L'area sotto la curva di potenza positiva è uguale a quella sotto la curva di potenza negativa. 
In termini matematici: $$P_{media} = \frac 1 T \int_0 ^ T P(t)dt = 0$$
##### Accumulazione e rilascio di energia
L’induttore non consuma energia, ma la **accumula temporaneamente** sotto forma di campo magnetico per poi restituirla. L’energia immagazzinata è data da: $$E = \frac 1 2 LI^2$$
- Quando la potenza istantanea è positiva, l’induttore accumula energia.
- Quando la potenza diventa negativa, l’induttore restituisce l’energia accumulata.
Durante un ciclo completo, l’energia accumulata raggiunge un massimo quando $I$ è al suo picco, e torna a zero quando $I$ è nullo. 
##### Proprietà chiave dell'induttore
1. **Sfasamento**: la tensione anticipa la corrente di $\frac \pi 2 (90°)$, come mostrato dalla relazione in fasore: $$\mathbf V = j \omega L \mathbf I$$Dove la fase di $\mathbf V$ è $\frac \pi 2$ avanti rispetto a quella di $\mathbf I$
2. **Potenza istantanea**: Oscilla tra valori positivi e negativi, ma la sua media è sempre nulla.
3. **Funzione dell’induttore**: È un **elemento di accumulo temporaneo**, che immagazzina energia senza trasformarla in altre forme come fa un resistore (in calore). 
#### Applicazioni e importanza dello sfasamento
Lo sfasamento introdotto dall’induttore è cruciale in molte applicazioni, ad esempio nei **filtri** e in altri circuiti elettronici. Nei filtri, la relazione tra tensione e corrente e lo sfasamento determinano le frequenze che possono essere attenuate o amplificate.
In sintesi, l’induttore è un **buffer energetico** che non dissipa energia ma la scambia con il circuito, contribuendo al comportamento dinamico di sistemi oscillanti o di filtraggio.
#### Analisi della potenza nei condensatori e impedenze complesse
##### Comportamento del condensatore
![[image-1451.png]]
Il **condensatore** presenta un comportamento simile a quello dell’induttore, ma con una differenza fondamentale:
- Nel condensatore, la **corrente** è in **anticipo** di $\frac \pi 2$ rispetto alla tensione
- Questa inversione nei ruoli fra tensione e corrente cambia la fase relativa rispetto all'induttore, dove è la tensione ad anticipare la corrente. 
Analogamente all'induttore:
1. La **potenza media** è nulla.
2. La **potenza istantanea** è perfettamente bilanciata, con valori positivi e negativi che si annullano in un ciclo completo.
#### Sfasamento generico e potenza in elementi passivi
Quando si considera un carico generico composto da resistenze, condensatori e induttori:
- La **potenza istantanea** può essere prevalentemente positiva, ma includere intervalli negativi.
- Se tensione e corrente sono **esattamente opposte in fase**, il carico non è passivo ma attivo (un generatore), e la potenza complessiva può essere negativa, indicando che il generatore sta fornendo energia al sistema.
#### Impedenza complessa e sfasamento
![[image-1452.png]]
L’**impedenza** ($Z$) è un numero complesso che descrive la relazione fra tensione e corrente. Ha una fase definita come: $$\theta_Z = \theta_V - \theta_I$$Dove $\theta_V$ è la fase della tensione e $\theta_I$ quella della corrente. 
Quando si combinano più elementi passivi (resistenze, induttori e condensatori) in una rete, è possibile rappresentarli con un’**impedenza equivalente** complessa. Le proprietà dell’impedenza includono: 
1. **Modulo**: Rappresenta la resistenza totale al passaggio della corrente.
2. **Fase**: Determina lo sfasamento tra tensione e corrente, compreso tra $-\frac{\pi}{2}$​ e $\frac{\pi}{2}$​ per reti passive.
Se lo sfasamento supera questi limiti, il sistema include un elemento attivo, come un generatore.
##### Sintesi della potenza in regime sinusoidale
La moltiplicazione di segnali sinusoidali genera due componenti principali nella potenza:
1. **Componente costante**: Dipende dal coseno dello sfasamento tra tensione e corrente $\cos(\theta_V - \theta_I)$. Questo termine rappresenta la **potenza media** o **attiva**, che è l'energia effettivamente consumata. 
2. **Componente sinusoidale**: Oscilla a una frequenza doppia rispetto alla tensione e alla corrente. Questa rappresenta le oscillazioni della potenza istantanea e non contribuisce al consumo netto.
##### Potenza attiva, reattiva e fattore di potenza
![[image-1453.png]]
La **potenza attiva** ($P_{attiva}$) rappresenta l’energia effettivamente utilizzata per compiere lavoro, mentre la **potenza reattiva** $Q$ è legata agli scambi di energia fra i componenti reattivi. Il rapporto fra potenza attiva e potenza apparente ($S$) è definito dal **fattore di potenza** $\cos(\theta_Z)$: $$\cos(\theta_Z) = \frac{P_{attiva}}{S}$$
- $\cos(\theta_Z) = 1$: per un resistore (tensione e corrente in fase)
- $\cos(\theta_Z) = 0$: per un condensatore o un induttore (tensione e corrente sfasate di 90°)
- $0 < \cos(\theta_Z) < 1$: per una combinazione generica di elementi passivi. 
#### Accumulazione temporanea di energia
Sia i condensatori che gli induttori sono **elementi di accumulo temporaneo** di energia:
- L’induttore immagazzina energia in un campo magnetico.
- Il condensatore immagazzina energia in un campo elettrico.
Questi componenti non consumano energia, ma la immagazzinano e la rilasciano, contribuendo a sfasare tensione e corrente. Questa proprietà è fondamentale in molte applicazioni, come:
- **Filtri**: Per selezionare o attenuare specifiche frequenze.
- **Manipolazione del segnale**: Per modificare la fase o la forma dei segnali.
#### Potenza apparente, reattiva e fattore di potenza
![[image-1454.png]]
##### Comportamento degli elementi attivi
Gli **elementi attivi** (come i generatori) possono avere un **fattore di potenza** che assume valori qualsiasi tra $-1$ e $+1$. Un fattore di potenza negativo indica che l'elemento è attivo e sta fornendo energia al sistema, invece di assorbirla.
###### Definizione di potenza apparente
![[image-1455.png]]
La **potenza apparente** ($S$) si calcola come: $$S = \frac{|V_m| \cdot |I_m|} 2$$Dove:
- $|V_m|$ è l'ampiezza della tensione
- $|I_m|$ è l'ampiezza della corrente
La potenza apparente non è misurata in watt, ma in **volt-ampere** ($V \cdot A)$ poichè non rappresenta l'energia che compie lavoro. Piuttosto, corrisponde all'**ampiezza dell'oscillazione** della potenza. 
Anche se l’ampiezza della potenza apparente sembra indicare la quantità di energia scambiata, è importante notare che:
1. Non è rappresentativa della **potenza media** ($P$)
2. Elementi reattivi (induttori e condensatori) possono avere potenza apparente diversa da zero, pur avendo potenza media nulla. 
#### Caratterizzazione degli elementi reattivi
![[image-1456.png]]
Gli elementi reattivi (induttori e condensatori) introducono una componente di **oscillazione** nella potenza. Questa oscillazione è presente anche nei resistori, ma nei componenti reattivi non contribuisce al consumo netto di energia. Per analizzare il comportamento dei diversi elementi, si definiscono:
1. **Potenza istantanea** ($P(t)$): determinata da tensione e corrente in ogni istante
2. **Potenza media o attiva** ($P$): la componente costante che rappresenta il consumo netto di energia. 
3. **Potenza apparente** ($S$): la grandezza complessiva associata ad ampiezza delle oscillazioni. 
4. **Fattore di potenza** ($\cos \theta$): misura l'efficienza con cui la potenza apparente viene convertita in potenza attiva. 
5. **Potenza reattiva** ($Q$): descrive l'energia scambiata fra gli eleemnti reattivi e il circuito. 
#### Definizione della potenza reattiva
La **potenza reattiva** ($Q$) si definisce sfruttando relazioni trigonometriche tra tensione e corrente, ed è complementare alla potenza attiva. Quando tensione e corrente sono sfasate di $\pm \frac \pi 2$ (90°) . $Q$ raggiunge il massimo valore, mentre la potenza attiva $P$ è nulla. 
La potenza reattiva è legata al **seno dello sfasamento** tra tensione e corrente: $$Q = S \cdot \sin(\theta_V - \theta_I)$$Dove:
- $Q$ è massima per induttori e condensatori ($\theta_V - \theta_I = \pm \frac \pi 2$)
- $Q$ è nulla per i resistori ($\theta_V - \theta_I = 0$)
##### Analisi dei termini di potenza
![[image-1457.png]]
La potenza istantanea si può decomporre in due termini oscillanti, associati rispettivamente alla:
1. **Parte resistiva del carico** (con il coseno dello sfasamento).
2. **Parte reattiva del carico** (con il seno dello sfasamento).
Questi due termini oscillano con lo stesso argomento, ma sono **sfasati di 90°**: $$P(t) = P + Q \cdot \sin(\omega t + \phi)$$
- La componente resistiva è massima quando tensione e corrente sono in fase ($\theta_V - \theta_I = 0$)
- La componente reattiva è massima quando tensione e corrente sono sfasate di $\pm \frac \pi 2$
##### Fattore di potenza ed efficienza energetica
Il **fattore di potenza** ($\cos \theta$) misura l'efficienza energetica del sistema: $$\cos(\theta) = \frac P S$$Dove: 
- $\cos(\theta) = 1$: per i resistori, tutta la potenza apparente viene convertita in potenza attiva
- $\cos(\theta) = 0$: per gli elementi reattivi, la potenza media è nulla
- $0 < \cos(\theta) < 1$: per carichi generici composti da resistenze, induttori e condensatori. 
#### Analisi di potenza: attiva, reattiva, apparente e complessa
##### Componenti della potenza totale
La **potenza totale** in regime sinusoidale può essere suddivisa in tre componenti principali:
1. **Potenza attiva** ($P$): rappresenta l'energia effettivamente utilizza per compire lavoro. Si misura in watt ($W$) e corrisponde alla componente costante della potenza. 
2. **Potenza reattiva** ($Q$): descrive l'energia scambiata fra elementi reattivi e il circuito senza compire lavoro netto. Si misura in volt-ampere reattivi ($V AR$) 
3. **Potenza apparente** ($S$): E' la combinazione vettoriale di $P$ e $Q$, rappresenta il totale della potenza circolante nel sistema. Si misura in volt-ampere $V A$
Matematicamente: $$S = P + jQ$$
##### Relazione con la potenza reattiva
La **potenza reattiva** dipende dal seno dello sfasamento $\sin(\theta)$, fra tensione e corrente: $$Q = \frac{V_m I_m} 2 \sin(\theta)$$Dove:
- $V_m$ e $I_m$ sono le ampiezze di tensione e corrente. 
- $\theta = \phi_V - \phi_I$ è lo sfasamento fra tensione e corrente. 
La potenza reattiva non contribuisce al lavoro netto, ma genera perdite energetiche nel circuito a causa del passaggio di corrente nei cavi, specialmente in presenza di carichi induttivi o capacitivi.
#### Potenza apparente e fattore di potenza
La **potenza apparente** ($S$) è definita come: $$S = \frac{V_m I_m} 2$$Rappresenta la quantità totale di energia trasportata dal sistema, includendo sia $P$ che $Q$. 
Il **fattore di potenza** ($\cos(\theta)$) indica l'efficienza del sistema nel convertire la potenza apparente in potenza attiva: $$\cos(\theta) = \frac P S$$
- $\cos(\theta) = 1$: tutta la potenza è attiva (resistori)
- $\cos(\theta) = 0$: solo potenza reattiva (induttori o condensatori)
- $0 < \cos(\theta) < 1$: presenza combinata di potenza attiva e reattiva. 
#### Definizione della potenza complessa
![[image-1458.png]]
La **potenza complessa** ($S$) combina tutte le componenti in un'unica rappresentazione: $$\mathbf S = \frac{V \cdot I^*} 2$$Dove: 
- $\mathbf V$ e $\mathbf I$ sono i fasori di tensione e corrente. 
- $\mathbf I^*$ è il complesso coniugato del fasore di corrente. 
Espandendo questa relazione usando l'identità di Eulero, otteniamo: $$\mathbf S = P + jQ$$
- La parte reale $P$ rappresenta la **potenza attiva**
- La potenza immaginaria $Q$ rappresenta la **potenza reattiva**
##### Vantaggi della potenza complessa
La potenza complessa permette di calcolare tutte le componenti di potenza ($P, Q, S)$ in modo compatto, senza dover analizzare i segnali nel dominio del tempo. Questo semplifica enormemente i calcoli in regime sinusoidale
1. Una volta ottenuti i fasori di tensione e corrente, possiamo determinare direttamente $\mathbf S$
2. La potenza apparente è data dal modulo di $\mathbf S$: $$|S| = \sqrt{P^2 + Q^2}$$
3. Il fattore di potenza è determinato dell'angolo di fase: $$\cos(\theta) = \frac P {|S|}$$
#### Interpretazione grafica della potenza complessa
La potenza complessa può essere rappresentata in forma polare: $$\mathbf S = |S|e^{j\theta}$$Dove:
- $|S|$: rappresenta la potenza apparente
- $\theta$: E' lo sfasamento fra tensione e corrente
Questa rappresentazione sintetizza l’intero comportamento energetico del sistema.
#### Campi variabili e potenza nei dispositivi elettrici
Ogni volta che si utilizzano **campi variabili nel tempo**, come avviene in molti dispositivi diagnostici e terapeutici (ad esempio nella risonanza magnetica nucleare o in alcune terapie a base di campi magnetici), si generano due componenti fondamentali di potenza:
1. **Potenza attiva**: Energia effettivamente trasferita e utilizzata.
2. **Potenza reattiva**: Energia scambiata senza produrre lavoro netto.
Nei dispositivi biomedicali o diagnostici, come la **TAC** (tomografia assiale computerizzata), oltre alla gestione del segnale (signal processing), è fondamentale ridurre le dimensioni fisiche dei componenti. In passato, i magneti necessari erano enormi, mentre oggi la miniaturizzazione è una priorità assoluta. La potenza attiva influisce direttamente sui consumi e sulle dimensioni del dispositivo, poiché una maggiore potenza attiva richiede correnti più elevate e, quindi, un dimensionamento maggiore dei componenti.
##### Valore efficace e potenza complessa
![[image-1460.png]]
Nel contesto delle tensioni e correnti variabili, è importante distinguere tra:
- **Valore efficace**: La misura del segnale sinusoidale che produce lo stesso effetto di una corrente continua equivalente ($V_{eff}$). 
- **Valore di picco**: l'ampiezza massima del segnale
Ad esempio, la tensione standard di 220V corrisponde al valore efficace, non al valore di picco. 
##### Formula della potenza complessa
![[image-1459.png]]
La **potenza complessa** è un concetto chiave nel mondo dei fasori e dei circuiti simbolici. Si calcola come: $$\mathbf S = \frac 1 2 \cdot \mathbf {V \cdot I^*}$$Dove 
- $\mathbf V$ è il fasore della tensione
- $\mathbf I^*$ è il complesso coniugato del fasore della corrente. 
Se consideriamo la relazione tra tensione, corrente e impedenza ($\mathbf {V = Z \cdot I})$, possiamo riscrivere $\mathbf S$ come: $$\mathbf S = \frac 1 2 \cdot \mathbf {Z \cdot |I|^2}$$In questa formula:
- La potenza complessa dipende dall’impedenza $\mathbf Z$, che combina sia la resistenza $R$ che la reattanza $X$ del circuito. 
- $|\mathbf I^2|$ è il modulo al quadrato del fasore della corrente. 
Questa relazione è analoga a quella della potenza nei circuiti in corrente continua ($P = R \cdot I^2)$, ma nel dominio simbolico al resistenza è sostituita dall'impedenza e il quadrato è sostituito dal modulo al quadrato. 
![[image-1461.png]]
##### Impedenza e potenza complessa nel piano complesso
![[image-1462.png]]
La potenza complessa può essere rappresentata nel **piano complesso** e orientata in base all’impedenza del circuito:
- **Resistore**: L’impedenza è reale ($\mathbf{Z} = R$), quindi la potenza complessa è orientata lungo l’asse reale.
- **Induttore**: l'impedenza è immaginaria positiva ($\mathbf Z = j\omega L$), quindi la potenza complessa è orientata lungo l'asse immaginario positivo. 
- **Condensatore**: l'impedenza è immaginaria negativa ($\mathbf Z = -j/(\omega C)$), quindi la potenza complessa è orientata lungo l'asse immaginario negativo. 
Questa rappresentazione consente di determinare rapidamente la natura del carico (resistivo, induttivo, capacitivo) osservando l’orientamento della potenza complessa.