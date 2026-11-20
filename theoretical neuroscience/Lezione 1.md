# Corrente a Gradino: descrizione del problema
Consideriamo un circuito costituito da:
- Condensatore $C$
- Resistore $R$
- Batteria dalla tensione $E = U_{\text{rest}}$
Applichiamo quindi una corrente a gradino, definita: $$I(t) = \begin{cases} 0 \quad \text{per } t < 0 \\ I_{0} \quad \text{per } t \geq 0 \end{cases}$$Dunque:
- Per $t < 0$, non circola alcuna corrente
- Per $t \geq 0$, la corrente assume un valore costante $I_{0}$
## Stato iniziale: potenziale a riposo
Prima dell'applicazione della corrente ($t < 0$), il sistema si trova in equilibrio:
- Non c'è corrente in ingresso
- Il condensatore è già carico in base alla tensione della batteria
- La tensione ai capi del circuito è quindi: $$U(0^-) = U_{\text{rest}}$$
## Stato finale: potenziale dopo un lungo tempo
Quando la corrente costante $I_{0}$ viene applicata e lascia agire per un tempo sufficientemente lungo, il condensatore si carica fino a raggiungere un nuovo equilibrio. 
In questo stato stazionario:
- Tutta la corrente fluisce attraverso il resistore
- Il potenziale finale è: $$U_{\infty} = U_{\text{rest}} + RI_{0}$$
## Evoluzione temporale: transitorio
Il comportamento del potenziale nel tempo non è immediato ma presenta un andamento esponenziale tipico dei circuiti lineari del primo ordine: $$U(t) = U_{\infty} - (U_{\infty} - U_{\text{rest}})e^{-t/\tau}$$Dove: $$\tau = RC$$
è la costante di tempo del circuito. 
Il significato fisico è:
- Inizialmente ($t = 0$) la tensione è $U_{\text{rest}}$
- Successivamente la tensione cresce in modo esponenziale fino a stabilizzarsi su $U_{\infty}$
## Soluzione generale senza integrazione diretta
Punto importante è che:
- Le equazioni differenziali lineari come questa presentano **sempre** una componente esponenziale
- Conoscendo quindi le condizioni iniziali e finali, è possibile ricostruire la soluzione senza dover integrare direttamente ogni volta: $$U(t) = U_{\text{iniziale}} + (U_{\text{finale}} - U_{\text{iniziale}})(1 - e^{-t/\tau})$$Nel nostro caso: $$U(t) = U_{\text{rest}} + RI_{0}(1 - e^{-t/\tau})$$
# Corrente a impulso
Il passo successivo (esercizio 1.3) introduce una corrente che:
- E' nulla per $t < 0$
- Salta a un valore costante $I_{0}$ per un intervallo $\Delta t$
- Ritorna a zero dopo il tempo $\Delta t$
Questo tipo di corrente genera una risposta composta:
1. Fase di carica del condensatore durante l'impulso
2. Fase di scarica, quando la corrente ritorna a zero

L'analisi segue lo stesso principio:
1. Identificazione delle condizioni iniziali e finali di ciascun intervallo
2. Collegamento dei due stati tramite una funzione esponenziale con costante di tempo $\tau = RC$
## Definizione
La corrente applicata è: $$I(t) = \begin{align}
\begin{cases}   0  & t<0\\ I_{0} & 0\leq t < \Delta t \\ 0 & t \geq \Delta t
\end{cases} \end{align}$$
Il circuito considerato è sempre costituito da:
- Resistore $R$
- Condensatore $C$
- Sorgente con tensione a riposo $U_{\text{rest}}$
## Equazione del circuito
La relazione tensione corrente per un circuito RC è: $$C \frac{dU}{dt} + \frac{U-U_{\text{rest}}}{R} = I(t)$$Dove:
- $U(t)$ è la tensione ai capi del condensatore.
### Fase 1: $0 \leq t < \Delta t$ (corrente costante $I_{0}$)
L'equazione differenziale diventa: $$C \frac{dU}{dt} + \frac{U-U_{\text{rest}}}{R} = I_{0}$$Ovvero: $$\frac{dU}{dt} + \frac{1}{\tau}(U-U_{\text{rest}}) = \frac{I_{0}}{C}$$
#### Soluzione
La soluzione generale: $$U(t) = Ae^{-t/\tau} + U_{\text{particolare}}$$Con $U_{\text{particolare}}$ costante, tale che: $$\frac{1}{\tau}(U_{\text{particolare}} - U_{\text{rest}}) = \frac{I_{0}}{C}$$Quindi: $$U_{\text{particolare}} = U_{\text{rest}} + RI_{0}$$A condizione iniziale $t = 0$: $$U(0) = U_{\text{rest}}$$Porta a: $$A = U(0) - U_{\text{particolare}} = U_{\text{rest}} - (U_{\text{rest}} - RI_{0}) = -RI_{0}$$Dunque: $$U(t) = U_{\text{rest}} + RI_{0}(1 - e^{-t/\tau}) \quad \text{per } 0 \leq t < \Delta t$$
### Fase 2: $t \geq \Delta t$ (corrente nulla)
Quanto $t \geq \Delta t$, la corrente torna a zero: $$I(t) = 0$$L'equazione diventa: $$\frac{dU}{dt} + \frac{1}{\tau}(U - U_{\text{rest}}) = 0$$Che ha come soluzione generale: $$U(t) = Be^{-t/\tau} + U_{\text{rest}}$$
#### Condizione di continuità
La tensione è continua in $t = \Delta t$: $$U(\Delta t^-) = U(\Delta t+)$$Dal ramo precedente, quindi: $$U(\Delta t^-) = U_{\text{rest}} + RI_{0}(1-e^{-\Delta t/\tau})$$Quindi: $$Be^{-\Delta t/\tau} + U_{\text{rest}} = U_{\text{rest}} + RI_{0}(1-e^{-\Delta t/\tau})$$Da cui: $$B = RI_{0}(1 - e^{-\Delta t/\tau})e^{\Delta t/\tau}$$E quindi: $$B = RI_{0}(e^{\Delta t/\tau} - 1)$$
#### Soluzione per $t \geq \Delta t$
$$U(t) = U_{\text{rest}} + RI_{0}(1-e^{-\Delta t/\tau})e^{-\frac{(t-\Delta t)}{\tau}} 
 \quad \text{per } t \geq \Delta t$$
### Soluzione complessiva
$$U(t) = \begin{align} \begin{cases} U_{\text{rest}} + RI_{0}(1 - e^{-t/\tau}) & \text{per } 0 \leq t < \Delta t \\ U_{\text{rest}} + RI_{0}(1-e^{-\Delta t/\tau})e^{-\frac{(t-\Delta t)}{\tau}} & \text{per } t \geq \Delta t \end{cases} \end{align}$$
## Risposta del circuito ad un impulso breve
Quando si applica un impulso di corrente, l'andamento iniziale della tensione è simile al caso della corrente a gradino: la tensione ai capi del condensatore aumenta. Tuttavia, se l'impulso è di durata finita, dopo un tempo $\Delta t$ l'andamento cambia. 
In generale, per circuito lineari come quello RC, la dipendenza temporale della risposta segue un **andamento esponenziale**: $$U(t) \sim e^{-t/\tau} $$Dove $\tau = RC$ è la costante di tempo del circuito. 
Dopo l'impulso, la tensione ritorna verso il valore di equilibrio con un decadimento esponenziale. 
### Impulsi con stessa carica, ma durata diversa
Consideriamo ora un trucco concettuale: manteniamo costante l'**area sotto l'impulso** (che rappresenta la carica totale iniettata), ma riduciamo progressivamente la sua durata. Se dimezziamo la durata $\Delta t$ e raddoppia l'ampiezza, la carica totale: $$Q = \int I(t) dt$$resta invariata.
Fisicamente:
- Un impulso più alto ma più corto immette la stessa carica in un tempo minore
- All'inizio, il condensatore è scarico (a parte la carica associata al potenziale di riposo).
- Un impulso più intenso carica il condensatore più velocemente, aumentando la **pendenza iniziale** della curva di tensione. 
Ripetendo il processo:
- Se raddoppiamo nuovamente l'ampiezza e dimezziamo la durata, il condensatore si carica ancora più rapidamente
- L'altezza finale raggiunta dopo impulso resta però sempre legata alla quantità di carica complessiva iniettata, non alla durata dell'impulso. 
#### Limite di un impulso istantaneo
Se riduciamo la durata $\Delta t \to 0$ e aumentiamo proporzionalmente l'ampiezza in modo da mantenere costante la carica totale $Q$, l'impulso diventa **istantaneo**.
In questo caso:
- Durante l'impulso non vi è tempo sufficiente per la dispersione di carica attraverso il resistore
- L'intera carica si accumula immediatamente sul condensatore.
L'incremento istantaneo della tensione è: $$\Delta U = \frac{Q}{C}$$Dove:
- $Q$ è la carica iniettata
- $C$ è la capacità del condensatore
##### Verifica matematica con la soluzione per corrente a gradino
Prendiamo la soluzione già nota per un impulso rettangolare: $$I(t) = \frac{Q}{\Delta t} \quad \text{per } 0 \leq t < \Delta t$$La soluzione della tensione per un gradino di corrente è: $$U(t) = U_{\text{rest}} + RI(t) (1 - e^{-t/\tau})$$Valutando la soluzione a tempo $t = \Delta t$: $$U(\Delta t) = U_{\text{rest}} + R \frac{Q}{\Delta t} (1 - e^{\Delta t/\tau})$$
##### Espansione per $\Delta t \to 0$
Per impulsi molto brevi ($\Delta t \ll \tau$) possiamo usare lo sviluppo di Taylor: $$e^{-x} \approx 1 - x \quad \text{per } x \ll 1$$Applicando: $$1 - e^{-\Delta t /\tau} \approx \frac{\Delta t}{\tau}$$Si ottiene: $$U(\Delta t) = U_{\text{rest}} + R \frac{Q}{\Delta t} \cdot \frac{\Delta t}{\tau} = U_{\text{rest}} + \frac{Q}{C}$$Poiché: $$\tau = RC$$Quindi il salto istantaneo: $$\Delta U = \frac{Q}{C}$$ è coerente con l'analisi fisica intuitiva. 
#### Interpretazione in neuroscienze computazionali
Nel contesto delle neuroscienze teoriche:
- Un impulso di corrente può rappresentare l'iniezione sinaptica di carica in un modello di neurone
- Un impulso istantaneo (o **delta di Dirac**) produce un salto immediato del potenziale di membrana proporzionale alla carica sinaptica trasferita: $$\Delta V_{m} = \frac{Q}{C_{m}}$$Dove $C_{m}$ è la capacità di membrana del neurone
Questo concetto è fondamentale nei modelli di neuroni **a integro-e-soglia** (leaky integrate-and-fire) e più in generale nella simulazione delle dinamiche di rete.
### Dal limite matematico al modello di impulso istantaneo
Possiamo immaginare un impulso di corrente che diventa progressivamente più breve e intenso. In laboratorio non si arriva mai al limite matematico di un impulso infinitamente corto, ma si possono usare impulsi di durata molto breve, purché questa sia significativamente inferiore alla costante di tempo $\tau = RC$.
Se la durata dell'impulso $\Delta t \ll \tau$, l'effetto sul potenziale di membrana è equivalente a un salto istantaneo.
Dal punto di vista matematico, il limite di un impulso molto breve con carica costante viene rappresentato tramite la **delta di Dirac**: $$I(t) = Q \delta (t)$$Dove:
- $Q$ è la carica totale iniettata
- $\delta(t)$ è la funzione delta, che rappresenta un impulso infinitamente stretto e di area unitaria. 
Fisicamente, questo formalismo è un'abbreviazione per indicare l'iniezione di una carica $Q$ in un tempo molto breve.
#### Risposta del sistema ad un impulso Delta
Consideriamo l'equazione differenziale del circuito: $$C \frac{dU}{dt} + \frac{U - U_{\text{rest}}}{R} = I(t)$$Con un impulso delta: $$I(t) = Q \delta(t)$$La soluzione è: 
- Un salto istantaneo della tensione al tempo dell'impulso: $$\Delta U = \frac{Q}{C}$$
- Seguito da un decadimento esponenziale: $$U(t) = U_{\text{rest}} + \frac{Q}{C} e^{-t/\tau}, \quad t\geq 0$$Dove: $$\tau = RC$$
E' la costante di tempo del sistema
### Linearità e sovrapposizione di soluzioni
Una proprietà fondamentale delle equazioni differenziali lineari è la **linearità**: se si conosce la soluzione per un impulso unitario, è possibile ottenere la soluzione per impulsi di ampiezza diversa semplicemente scalando il risultato. 
Ad esempio:
- Un impulso doppio in ampiezza produce un salto doppio
- Due impulsi separati nel tempo producono una risposta che è la somma delle due risposte individuali. 
#### Risposta a una serie di impulsi
Supponiamo di avere molti impulsi, ciascuno con ampiezza diversa $I(t')$ e applicati in tempi distinti $t'$
Ciascun impulso produce un salto immediato e un successivo decadimento esponenziale: $$e^{-(t-t')/\tau}, \quad t > t'$$Aggiungendo linearmente tutte le risposte, otteniamo: $$U(t) = U_{\text{rest}} + \frac{1}{C} \int^t_{-\infty} I(t') e^{-(t-t')/\tau}dt'$$Questa è la **soluzione generale** per un qualsiasi input di corrente $I(t)$.
#### Cambiamento di variabile per la risoluzione analitica
Un metodo matematico più rigoroso consiste nel trasformare l'equazione originale introducendo una variabile: $$v(t) = U(t) - U_{\text{rest}}$$In questo modo, il problema viene ricondotto a una forma più semplice: $$C \frac{dv}{dt} + \frac{v}{R} = I(t)$$Che ammette la soluzione: $$v(t) = \frac{1}{C} \int_{-\infty}^t I(t')e^{-(t-t')/\tau}dt'$$E quindi: $$U(t) = U_{\text{rest}} + v(t)$$
#### Interpretazione in neuroscienze computazionali
Nel contesto delle neuroscienze teoriche:
- Gli impulsi di corrente rappresentano eventi sinaptici
- La risposta del potenziale di membrana a singolo impulsi sinaptico può essere trattata come un salto immediato, seguito da un decadimento esponenziale dovuto alla dispersione attraverso le conduttanze di membrana
- Una sequenza di impulsi, come quelli generati da una raffica di spike presinaptici, può essere trattata come la somma lineare di singoli contributi: $$V_{m}(t) = V_{\text{rest}} + \frac{1}{C_{m}} \int^t_{-\infty}I_{\text{syn}}(t)e^{-t(t-t')/\tau_{m}}dt'$$Dove:
	- $C_{m}$ è la capacità di membrana
	- $\tau_{m}$ è la costante di tempo del neurone
Questo approccio è alla base dei modelli di neurone **integro-e-soglia** (leaky integrate-and-fire), molto utilizzati nella modellazione computazionale di reti neurali.
## Soluzioni di equazioni differenziali lineari e convoluzione
Un approccio comune per risolvere le equazioni differenziali lineari consiste nel calcolare dapprima la **soluzione libera** (ad esempio, per un singolo impulso di corrente) e successivamente estendere la soluzione a correnti arbitrarie tramite **sovrapposizione**. 
Questo metodo si basa sulla **linearità** dell'equazione, che consente di costruire la risposta generale sommando le risposte individuali degli impulsi. 
Questa linearità semplice enormemente il problema
- Conoscendo la risposta a un impulso unitario, è possibile ricavare la risposta a qualsiasi corrente $I(t)$
- La risposta finale si ottiene come **convoluzione** tra la corrente applicata e la risposta elementare del sistema.

Il risultato generale è sempre caratterizzato da un termine esponenziale, elemento tipico delle equazioni differenziali lineari di primo ordine. Una volta memorizzata la struttura di base, è possibile affrontare varie tipologie di ingressi:
- Corrente a gradino che fornisce la soluzione del problema 1.2
- Corrente a impulso di durata finita, che fornisce la soluzione al problema 1.3
## Dalla membrana passiva al modello integrate-and-fire
Finora abbiamo trattato la **membrana passiva**, il cui comportamento è descritto da un’equazione differenziale lineare. La soluzione generale ottenuta rappresenta la somma di decadimenti esponenziali, ciascuno associato ad un impulso di corrente in ingresso.
Nel passo successivo, si introduce una **soglia di attivazione**: quando il potenziale supera questa soglia, il neurone emette uno spike. Questa estensione porta al modello **Integrate-and-Fire (IF)**, uno dei modelli di neurone più diffusi in neuroscienza computazionale.
Già a questo punto del corso si arriva quindi a un modello di neurone biologicamente significativo ma matematicamente trattabile, utile per comprendere fenomeni di codifica neurale.
### Modello integrate-and-fire
Il modello **integrate-and-Fire** rappresenta un approccio semplificato ma estremamente utilizzato per descrivere la dinamica di un neurone:
- Si parte da un'equazione differenziale lineare che descrive l'integrazione della corrente sinaptica: $$C_{m} \frac{dU}{dt} + \frac{U-U_{rest}}{R_{m}} = I(t)$$
- Gli impulsi sinaptici vengono sommati: $$U(t) = U_{\text{rest}} + \frac{1}{C_{m}} \int^t_{-\infty} I(t') e^{-(t-t')/\tau_{m}}dt'$$
- Quando il potenziale di membrana $U(t)$ raggiunge una **soglia** prestabilita, il neurone genera uno **spike**:
	- La forma precisa dello spike non viene modellata
	- Il potenziale viene riportato istantaneamente a un valore di reset, poronto per integrare nuovi input
Questo modello, pur nella sua semplicità, cattura aspetti fondamentali della codifica neurale ed è alla base di molte simulazioni di reti neuronali. 
#### Modello integrate-and-fire con soglia e reset

Il modello di base parte dall’analogia con un **circuito RC** descritto da un’equazione differenziale lineare: $$C_{m} \frac{dU}{dt} + \frac{U-U_{rest}}{R_{m}} = I(t)$$Ogni impulso di corrente carica il condensatore, modificando il potenziale di membrana $U(t)$. L'elemento caratterizzante di questo modello è l'introduzione di una **soglia**:
- Se il potenziale rimane al di sotto della soglia, il sistema si comporta come un semplice circuito RC con decadimento esponenziale
- Quando il potenziale raggiunge la soglia prefissata $\theta$, viene generato un **potenziale d'azione** (spike).
Dopo l’emissione dello spike, il potenziale viene **resettato** a un valore prestabilito (spesso al potenziale di riposo) e l’integrazione ricomincia, pronta a ricevere nuovi impulsi.
#### Dinamica con corrente costante
Analizziamo la risposta a una corrente costante $I_{0}$:
1. **Corrente insufficiente**
   Se il valore di soglia $\theta$ è alto o la corrente $I_{0}$ è troppo debole, il potenziale non raggiunge mai la soglia. In questo caso, il sistema si comporta come un circuito passivo e non si osservano gli spike.
2. **Corrente sufficiente**
   Se la corrente è abbastanza grande, il potenziale raggiunge la soglia, viene generato uno spike e il potenziale viene resettato. Successivamente, la corrente costante continua a caricare il sistema nello stesso modo, portando a un nuovo superamento della soglia, e così via. 
Questo comportamento porta a una **scarica regolare** (*repetitive firing*), con un periodo $T$ costante tra uno spike e l'altro. 
##### Relazione frequenza corrente
Un’osservazione fondamentale è che esiste una **corrente minima** $I_{\text{min}}$ necessaria per produrre scariche ripetitive:
Quando la corrente è al di sopra di questa soglia
- La frequenza di scarica aumenta all'aumentare della corrente applicata
- Il periodo tra due spike consecutivi diminuisce: $$f(I) = \frac{1}{T(I)}$$
Questa relazione, che descrive come la frequenza di scarica dipende dalla corrente, è nota come **funzione di guadagno** (_frequency-current relation_, o **f-I curve**).
### Esercizio proposto
1. Determinare la **corrente minima** $I_{\text{min}}$ necessaria affinché il potenziale raggiunga la soglia e il neurone entri nel regime di scarica regolare
2. Calcolare il **periodo di scarica** $T(I)$ per correnti superiori a $I_{\text{min}}$, utilizzando la soluzione della corrente a gradino vista nelle esercitazioni precedenti: $$U(t) = U_{\text{rest}} + RI_{0}(1 - e^{-t/\tau})$$
#### Frequenza di scarica e corrente di ingresso
Nell'esercizio precedente è stata richiesta la **frequenza di scarica** (o firing rate) del neurone modello come funzione della **corrente di ingresso**. 
La frequenza di scarica $f$ è definita come: $$f = \frac{1}{T}$$Dove $T$ è il periodo fra due spike consecutivi. 

##### Metodo di calcolo
Per calcolare $T$, si utilizza la soluzione della risposta a una **corrente a gradino**: $$U(t) = U_{\text{rest}} + RI_{0}(1 - e^{-t/\tau})$$con $\tau = RC$
Ogni volta che il potenziale raggiunge la soglia $\theta$, viene generato uno spike e il potenziale viene riportato a un valore di reset, da cui inizia una nuova integrazione. 
Poiché ogni ciclo di integrazione è identico, il tempo $T$ necessario per passare dal valore di reset al raggiungimento della soglia è definito dall'equazione: $$\theta = U_{\text{rest}} + RI_{0}(1 - e^{-T/\tau})$$Da cui si ricava: $$e^{-T/\tau} = 1 - \frac{\theta - U_{\text{rest}}}{RI_{0}}$$E quindi: $$T = -\tau \ln \left( 1 - \frac{\theta - U_{\text{rest}}}{RI_{0}} \right)$$Infine, la frequenza di scarica risulta: $$f(I_{0}) = \frac{1}{T} = \frac{1}{-\tau \ln\left( 1 - \frac{\theta-U_{rest}}{RI_{0}} \right)}$$
##### Corrente minima
Se la corrente è troppo debole ($I_{0} < I_{min}$), il potenziale non raggiunge mai la soglia: $$I_{min} = \frac{\theta - U_{\text{rest}}}{R}$$Vicino alla soglia, il tempo necessario per raggiungerla diverge ($T \to \infty$), quindi la frequenza di scarica tende a zero: $$f \to 0 \quad \text{ per } \quad I_{0} \to I^+_{\min}$$
Questa caratteristica genera una **discontinuità** (o "spigolo") nella curva frequenza-corrente (curva f-I).
## Dal modello Leaky Integrate-and-Fire a modelli più generali
Il modello appena descritto è estremamente semplice
- Integra gli input
- Applica una soglia 
- Genera spike senza descrivere la loro forma
Tuttavia, è utile confrontarlo con modelli più complessi che descrivono i neuroni biologici reali con maggiore precisione.
In questa fase vengono introdotti **modelli Integrate-and-Fire generalizzati**, che includono termini aggiuntivi o dinamiche più elaborate, per migliorare l'aderenza ai dati sperimentali. 
### Analisi grafica della dinamica
Un metodo utile per analizzare l'equazione differenziale di membrana è il **diagramma fase-pendenza**, che rappresenta: 
- Sull'asse orizzontale, il potenziale $U$
- Sull'asse verticale, la sua derivata $\frac{dU}{dt}$
Nel caso di corrente nulla ($I = 0$), l'equazione diventa: $$C \frac{dU}{dt} = -\frac{U-U_{\text{rest}}}{R}$$Ossia: $$\frac{dU}{dt} = - \frac{1}{\tau}(U-U_{\text{rest}})$$Questa relazione è lineare e può essere rappresentata come una retta che attraversa il punto di equilibrio $U = U_{\text{rest}}$
Dal grafico si deduce:
- Se $U > U_{\text{rest}}$, la derivata è negativa e il potenziale decresce verso il riposo
- Se $U < U_{\text{rest}}$, la derivata è positiva e il potenziale aumenta verso il riposo. 
Questo conferma che $U_{\text{rest}}$ è un **punto di equilibrio stabile**. 
### Dinamica del potenziale di membrana e analisi grafica
Quando si applica un impulso di corrente molto breve, il potenziale di membrana subisce un salto verso l'alto rispetto al valore di riposo $U_{\text{rest}}$, per poi decadere lentamente di nuovo verso quest'ultimo. 
Se il potenziale è inizialmente **inferiore** al valore di riposo, la dinamica tende a spingerlo verso l'alto fino a tornare all'equilibrio. 
Questa caratteristica è evidente analizzando la derivata del potenziale: $$\frac{dU}{dt} = f(U)$$
Se la derivata è positiva $(f(U)> 0)$, il potenziale aumenta; se è negativa $(f(U) < 0)$, il potenziale diminuisce. 
Nel caso del modello lineare classico: $$\frac{dU}{dt} = -\frac{1}{\tau}(U - U_{\text{rest}})$$Si ottiene un **punto di equilibrio stabile** in $U = U_{\text{rest}}$, verso cui la dinamica converge sia dall'alto che dal basso. 
### Introduzione della soglia e del reset
Nel modello Integrate-and-Fire viene introdotta una **soglia di attivazione $\theta$**. Il comportamento è il seguente:
- Finché $U < \theta$, il sistema evolve secondo la dinamica di membrana
- Quando $U = \theta$, viene generato uno spike
- Subito dopo lo spike, il potenziale è **resettato** a un valore prestabilito, e l'integrazione ricomincia
### Corrente costante e spostamento della dinamica
Applicando una corrente costante positiva $I > 0$, l'equazione differenziale diventa: $$\frac{dU}{dt} = - \frac{1}{\theta}(U - U_{\text{rest}}) + \frac{I}{C}$$L'effetto di un termine costante è **spostare verso l'alto** la curva $\frac{dU}{dt}$ in funzione di $U$.
Con questa modifica, la derivata è sempre positiva, quindi il potenziale cresce inevitabilmente fino a raggiungere la soglia $\theta$, generando spike periodici seguiti da reset. 
### Dalla dinamica lineare a modelli non lineari
L'analisi grafica illustrata funzione non solo per sistemi lineari, ma anche per sistemi **non lineari**. 
Nel modello classico (Leaky Integrate-and-Fire) il termine di membrana è lineare: $$f(U) = -\frac{1}{\tau}(U - U_{\text{rest}})$$Si può però sostituire questa funzione con una dinamica più complessa: $$\frac{dU}{dt} = f(U) + I$$Dove $f(U)$ può avere una forma non lineare, modificando le proprietà dinamiche del sistema.
### Punti fissi stabili e instabili
Nel caso di un modello non lineare, la funzione $f(U)$ può avere:
- **Punto fisso stabile**, verso cui il potenziale converge (analogo a $U_{\text{rest}}$)
- **Punto fisso instabile**, oltre il quale il potenziale tende ad allontanarsi spontaneamente fino alla soglia $\theta$.
Quando viene applicata una corrente costante, la funzione $f(U)$ viene traslata verso l'alto e la traiettoria dinamica porta inevitabilmente verso la soglia e quindi al reset. 
### Modelli non lineari di tipo integrate-and-fire
#### Modello quadratico integrate-and-fire
Una delle varianti più note è il **modello Quadratico Integrate-and-Fire (QIF)**, dove: $$\frac{dU}{dt} = a(U - U_{c})^2 + I$$con $U_{c}$ punto di riferimento della dinamica e $a$ parametro di curvatura. In questo modello:
- Per potenziali inferiori al punto instabile, la dinamica converge verso il punto stabile (potenziale di riposo)
- Oltre al punto instabile, il potenziale cresce spontaneamente fino a raggiungere la soglia. 
#### Modello esponenziale integrate-and-fire
Un'altra variante è l'**Exponential integrate-and-fire (EIF)**, che mantiene un comportamento quasi lineare per valori di potenziale bassi, ma presenta un'esplosione rapida (quasi verticale) quando il potenziale si avvicina alla soglia: $$\frac{dU}{dt} = -\frac{1}{\tau}(U - U_{\text{rest}}) + \Delta_{T}\exp\left( \frac{U - \theta_{T}}{\Delta_{T}} \right) + \frac{I}{C}$$Dove $\Delta_{T}$ e $\theta_{T}$ controllano la ripidità e la posizione della crescita esponenziale:
- $\Delta_{T}$ determina la rapidità dell'esplosione del potenziale vicino alla soglia intrinseca
- $\theta_{T}$ definisce la posizione di questa transizione rapida. 
Per valori di potenziale inferiori, il modello si comporta quasi come un modello lineare classico; è solo vicino alla soglia che la componente esponenziale provoca un'accelerazione brusca verso lo spike. 
##### Risposta a una corrente costante
Come per il modello lineare, applicare una **corrente costante positiva** provoca uno spostamento verso l'alto della curva: $$\frac{dU}{dt} = f(U)$$Il risultato è un regime in cui il potenziale di membrana cresce inevitabilmente fino a raggiungere la soglia di rilevamento, generando spike periodici seguiti da reset. 
##### Analisi grafica della dinamica
L'analisi del modello EIF può essere fatta osservando il grafico ($U, \frac{dU}{dt}$):
- Per potenziali inferiori a un certo punto critico, la derivata è positiva ma limitata, portando a un lento aumento verso la soglia
- Superato un punto **intrinseco di soglia** (definito dalla dinamica stessa del modello), il potenziale aumenta spontaneamente senza ulteriore input. 
Questo punto critico è diverso dalla **soglia di rilevamento** (linea verticale in una simulazione numerica), che è un valore arbitrario scelto per arrestare l'integrazione e generare un evento di spike. 
In altre parole
- La **soglia di rilevamento** è un parametro numerico
- La **soglia intrinseca** è una proprietà dinamica del sistema. 
##### Soglia e punti fissi
Nel modello EIF, così come in altri modelli non lineari, esiste un **punto fisso instabile**: 
- Per potenziali al di sotto di tale punto, il sistema torna verso l'equilibrio
- Per potenziali superiori, l'evoluzione del potenziale accelera verso l'alto fino allo spike
Questa dinamica implica che un breve impulso di corrente:
- Se insufficiente, lascia il sistema sotto la soglia intrinseca e il potenziale torna al valore di riposo
- Se sufficientemente forte, porta oltre la soglia intrinseca, innescando l'ascesa verso lo spike. 
##### Corrente costante e inizio della scarica ripetitiva
Con una corrente positiva, la curva $\frac{dU}{dt}$ si sposta verso l'alto. 
Esiste un valore minimo della corrente per cui l'intera curva si trova **al di sopra dell'asse orizzontale**: in questo regime il potenziale cresce costantemente, si raggiunge la soglia di rilevamento, si genera uno spike, e l'intero processo di ripete. 
Il **punto critico** che determina l'inizio della scarica ripetitiva è quello in cui la curva tangente l'asse orizzontale:
- Se la corrente è inferiore, esiste un equilibrio stabile e il neurone non scarica spontaneamente. 
- Se la corrente è superiore, il potenziale aumenta spontaneamente, entrando in un regime di scarica periodica. 
##### Soglia non unica
Questa analisi mostra un aspetto importante dei modelli neurali non lineari: **la soglia di scarica non è un valore unico e fisso**. 
Può dipendere:
- Da **condizioni iniziali** (come un impulso singolo)
- Da **corrente iniettata in modo costante**
- da **struttura non lineare** della dinamica di membrana. 
Questo rende l'EIF e i modelli affini strumenti più realistici per rappresentare il comportamento dei neuroni biologici, nei quali la soglia di attivazione non è un numero statico, ma un fenomeno dinamico. 
#### Soglia intrinseca e dipendenza dallo stimolo
La **soglia di attivazione** di un neurone non è un valore fisso e universale, ma può variare in funzione del tipo di stimolo applicato. 
Ad esempio:
- Con una corrente impulsiva breve, la soglia osservata è diversa da quella ottenuta applicando una corrente costante
- Anche l'utilizzo di uno stimolo a rampa può modificare il valore di soglia. 
Nel modello **Leaky Integrate-and-Fire** (LIF) classico, la soglia di attivazione coincide con la soglia artificiale di rilevamento utilizzata nell'algoritmo di simulazione: quando il potenziale di membrana $U$ raggiunge questo valore, viene generato uno spike e il potenziale viene riportato al valore di reset. 
Nei modelli **non lineari**, invece, è possibile distinguere tra:
1. **Soglia intrinseca**, determinata dalla dinamica stessa del modello e dipendente dal tipo di stimolo. 
2. **Soglia artificiale di rilevamento**, scelta come parametro numerico del simulatore. 
Questa differenza rende i modelli non lineari più generali e biologicamente realistici rispetto al modello LIF. 
#### Diversi modelli non lineari
Si sono visti diversi modelli non lineari, come:
- **Modello quadratico**
- **Modello esponenziale**
- Altri, come un **modello cubico**
La domanda è capire quali fra questi è il migliroe. 
Per questo, è necessario confrontare dati sperimentali reali
### Cosa significa "buon modello"
Un modello deve essere in grado  di **predire accuratamente la risposta in un neurone reale**
Il criterio non riguarda solo la media delle scariche, ma la capacità di riprodurre ogni **singolo spike** per un dato stimolo. 
#### Procedura di validazione
1. Si applica una corrente complessa e variabile nel tempo ad un neurone reale
2. Si registra la risposta del neurone (sequenza di spike)
3. Si applica lo stesso stimolo al modello scelto
4. Si confrontano i due output spike-by-spike
Se il modello produce una sequenza di spike molto simile a quella reale, allora viene considerato adeguato
#### Come determinare la funzione dinamica $f(U)$
Per costruire un modello realistico, è fondamentale conoscere una funzione dinamica non lineare: $$f(U) = \frac{dU}{dt} - \frac{I(t)}{C}$$Questa funzione descrive come varia il potenziale in assenza del contributo diretto della corrente iniettata. 
##### Metodo sperimentale
- Si inietta una corrente nota $I(t)$ in un neurone reale utilizzando un elettrodo
- Si registra simultaneamente il potenziale di membrana $U(t)$ con un secondo elettrodo
- Si calcola la derivata temporale: $$\frac{dU}{dt} \approx \frac{U(t + \Delta t) - U(t)}{\Delta t}$$
- Si sottrae il contributo della corrente iniettata: $$f(U) = \frac{dU}{dt} - \frac{I(t)}{C}$$
- Infine, si rappresenta $f(U)$ come funzione del potenziale $U$, ottenendo una stima empirica della dinamica intrinseca della membrana
##### Applicazione pratica
Presso laboratori specializzati, come quello di EPFL, viene effettuata questa procedura sperimentale
1. Un elettrodo inietta una corrente variabile nel tempo
2. Un secondo elettrodo registra il potenziale della cellula
3. Si calcola la derivata temporale del potenziale ($\frac{dU}{dt}$)
4. Si sottrae il contributo della corrente iniettata
5. Si ottiene la curva sperimentale che rappresenta la funzione $f(U)$
Questa funzione è fondamentale per costruire modelli non lineari che riproducano fedelmente le proprietà dinamiche osservate nei neuroni biologici. 
#### Estrazione della dinamica intrinseca del neurone
L'analisi dei dati sperimentali mostra che la relazione tra corrente e potenziale di membrana presenta una certa variabilità (rumore biologico)
Tuttavia, mediando i dati sperimentali si ottiene una curva regolare che, sorprendentemente, può essere descritta molto bene da un modello costituito da una componente **lineare** più una rapida **crescita esponenziale**: $$f(U) = a(U - U_{\text{rest}}) + b\exp\left( \frac{U - \theta }{\Delta} \right)$$Questa funzione permette di identificare:
- **Il punto di riposo** (intersezione con l'asse orizzontale), che rappresenta il potenziale a cui il neurone tende in assenza di stimoli. 
- **La soglia di spike per input impulsivi**, corrispondente a un secondo punto di intersezione
- **La soglia per input a corrente costante**, anche detta *rheobase*, identificabile come il minimo locale della curva. 
#### Procedura sperimentale e modelllistica
Il processo per ottenere questa funzione si basa su una collaborazione sperimentale: 
- Gli sperimentatori iniettano un **segnale di corrente noto** nel neurone e registrano simultaneamente il **potenziale di membrana**.
- I dati vengono inviati per l'analisi computazionale
- Si ricostruisce graficamente la funzione $f(U)$ a partire dalla derivata temporale del potenziale: $$f(U) = \frac{dU}{dt} - \frac{I(t)}{C}$$
- I dati così ottenuti mostrano che un modello con componente lineare più esponenziale fornisce un'ottima approssimazione della dinamica intrinseca. 
#### Validazione del modello
Una volta calibrato il modello sui primi 20 secondi di dati, è possibile testarlo su nuovi stimoli:
- Lo stesso modello, senza alcuna modifica, è in grado di **prevedere l'attività del neurone** nei successivi 50 secondi di stimolazione
- Il confronto tra la risposta del modello (in rosso) e la risposta reale del neurone (in nero) mostra un'elevata somiglianza, confermando la validità dell'approccio. 
Aspetto interessante emerso è che lo stesso stimolo, quando ripetuto più volte, non produce sempre la stessa sequenza di spike nel neurone reale. Ciò riflette l'intrinseca **variabilità stocastica** dell'attività neuronale. Pertanto, il modello non deve necessariamente prevedere ogni singolo spike, ma di riprodurre la dinamica con un'**affidabilità paragonabile a quella del neurone stesso** (circa il 90% di coerenza tra prove ripetute). 
##### Significato per la modellistica neurale
Il modello discusso, basato su
- Proprietà passive della membrana (dinamica lineare)
- Una soglia artificiale per la generazione di spike
- Un termine non lineare esponenziale per la fase di attivazione rapida
Risulta essere **sufficiente per descrivere il comportamento di un neurone** sottoposto a iniezioni di corrente complesse e variabili nel tempo. 
Questo è notevole, poiché dimostra che modelli relativamente semplici possono avere **potere predittivo elevato**, con un grado di precisione limitato solo dalla variabilità biologica intrinseca. 
