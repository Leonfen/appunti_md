![[image-1352.png]]![[image-1353.png]]![[image-1355.png]]
# Resistori in parallelo
![[image-1357.png]]
Quando i resistori sono collegati in parallelo, la corrente si divide tra i rami paralleli. Due elementi si considerano in parallelo quando sono collegati agli stessi due nodi e quindi condividono la stessa differenza di potenziale.
L'analogia tra resistori in parallelo e resistori in serie è utile per comprendere il comportamento del circuito:
- Resistori in serie formano un **partitore di tensione**.
- Resistori in parallelo formano un **partitore di corrente**.
## Partitore di tensione
![[image-1356.png]]
Il circuito base di un partitore di tensione comprende un generatore di tensione $V_g$ e due resistori $R_1$ e $R_2$. La legge di Ohm e la legge di Kirchhoff delle tensioni (KVL) permettono di determinare le tensioni ai capi dei resistori. Le formule risultanti sono quindi: $$V_1 = V_g \cdot \frac{R_1}{R_1 + R_2}$$$$V_2 = V_g \cdot \frac{R_2}{R_1 + R_2}$$In termini di conduttanze ($G = 1/R$), le stesse formule diventano: $$V_1 = V_g \cdot \frac{G_2}{G_1 + G_2}$$$$V_2 = V_g \cdot \frac{G_1}{G_1 + G_2}$$
## Partitore di corrente
Il partitore di corrente è il "duale" del partitore di tensione. Qui, si scambiano corrente e tensione, e si usano conduttanze invece di resistenze. Applicando la legge di Kirchhoff delle correnti (KCL) ad un nodo, si ottiene: $$I_1 = I_g \cdot \frac{G_1}{G_1 + G_2}$$$$I_2 = I_g \cdot \frac{G_2}{G_1 + G_2}$$La corrente tende a fluire maggiormente dove la resistenza è minore, seguendo il principio di minimizzazione dell'energia. 
## Casi limite
![[image-1358.png]]
### Cortocircuito
Quando $R_2 = 0$ (cortocircuito), la tensione $V_2 = 0$. La tensione $V_1$ coinciderà invece con quella del generatore, quindi $$V_1 = V_g$$
### Circuito aperto
Quando $R_2 \rightarrow \infty$ (circuito aperto), la corrente attraverso $R_2$ è nulla. La tensione ai capi di $R_2$ si avvicina a quella del generatore: $$V_2 = V_g$$Mentre la tensione ai capi di $R_1$ diventa nulla: $$V_1 = 0$$Quando la resistenza di $R_2$ tende all'infinito quindi, il rapporto $\frac{R_2}{R_1 + R_2}$ si avvicina a 1. Questo accade perchè l'influenza di $R_1$ diventa trascurabile rispetto invece a $R_2$. Ad esempio: 
Per $R_2 = 1000\Omega$ e $R_1 = 100\Omega$: $$\frac{R_2}{R_1 + R_2} = \frac{100000}{100100} \approx 0.99$$Quindi, man mano che $R_2 \rightarrow \infty$ il valore del rapporto tende a 1. In questo caso, la tensione ai capi di $R_2(V_2)$ coincide con la tensione del generatore: $$V_2 = V_g$$La tensione ai capi di $R_1$, invece, diventa nulla: $$V_1 = V_g \cdot \frac{R_2}{R_1 + R_2} \rightarrow 0$$Questo avviene perchè, in un circuito aperto, non vi è corrente attraverso $R_1$, e quindi non si verifica una caduta di potenziale. 
#### Modello della fonte di tensione
Un circuito aperto rappresenta il comportamento di una sorgente di tensione con un resistore interno. Quando non vi è carico collegato, la tensione misurata ai terminali è uguale alla tensione del generatore. Quando viene collegato un carico, la tensione ai terminali diminuisce a causa della caduta di tensione nel resistore interno.
### Caso duale: circuito con cortocircuito
Nel caso di un cortocircuito ($R_2 = 0$), la resistenza del ramo è nulla, corrispondendo quindi a una conduttanza infinita. In questa configurazione, tutta la corrente fornita dal generatore ($I_g$) scorre attraverso il ramo in cortocircuito: $$I_2 = I_g$$Tutti gli altri rami in parallelo diventano ininfluenti, poiché il cortocircuito offre il percorso di minima resistenza.
Le formule del partitore di corrente confermano questa osservazione: $$I_2 = I_g \cdot \frac{G_2}{G_1 + G_2}$$Quando $G_2 \rightarrow \infty$, $I_2 \rightarrow I_g$, indicando che tutta la corrente scorre attraverso il ramo cortocircuitato. 
## Elementi equivalenti in serie e parallelo
### Resistori in serie
Quando più resistori sono collegati in serie, la resistenza totale equivalente è la somma delle singole resistenze: $$R_{eq} = R_1 + R_2 + \dots + R_n$$
### Condensatori in serie
![[image-1359.png]]
Per i condensatori collegati in serie, la capacità equivalente segue una regola analoga alla conduttanza: $$\frac 1 {C_{eq}} = \frac 1 {C_1} + \frac 1 {C_2} + \dots + \frac 1 {C_n}$$Questo comportamento deriva dalla topologia circuitale e applicazione delle leggi di Kirchhoff. 
#### Capacità equivalente in serie
![[image-1361.png]]
Quando più condensatori sono collegati in serie, possiamo calcolare la capacità equivalente utilizzando le leggi di Kirchhoff. Consideriamo un circuito con $n$ condensatori in serie attraversati dalla stessa corrente $I(t)$, poichè appartengono alla stessa maglia. 
La relazione costitutiva per ogni condensatore è: $$V_i = \frac 1 {C_i} \int_{-\infty}^t I(\tau)d\tau$$Dove $V_i$ è la tensione ai capi del condensatore $C_i$
Applicando la legge di Kirchhoff delle tensioni (KVL) all'anello, otteniamo: $$V_g = \sum_{i = 1}^n V_i$$Sostituendo le relazioni costitutiva: $$V_g = \int_{-\infty}^t I(\tau)d\tau \cdot \bigg(\frac1{C_1} + \frac1{C_2} + \dots \frac1{C_n} \bigg)$$Da qui, possiamo definire la capacità equivalente anche come: $$\frac1{C_{eq}} = \sum_{i = 1}^n \frac1{C_i}$$Questo implica che la capacità equivalente di condensatori in serie è data dalla somma dei reciproci delle singole capacità. In generale, la capacità equivalente è **minore della capacità più piccola** tra quelle presenti.
### Resistenze in parallelo
![[image-1363.png]]
Quando due resistori $R_1$ e $R_2$ sono collegati in parallelo, la resistenza equivalente si calcola usando: $$\frac 1 {R_{eq}} = \frac 1 {R_1} + \frac1 {R_2}$$Esempio:
- Per $R_1 = 1\Omega$ e $R_2 = 10\Omega$: $$\frac{1}{R_{eq}} = 1 + \frac 1 {10} = \frac{11}{10}$$La resistenza equivalente è **minore del valore più piccolo tra i due resistori**.
Se i resistori hanno lo stesso valore ($R_1 = R_2 = R$), allora: $$R_{eq} =  \frac R 2$$Ad esempio, due resistori da $4 \Omega$ in parallelo hanno una resistenza equivalente di $2\Omega$. Al contrario, se collegati in serie, la resistenza equivalente diventa: $$R_{eq} = R_1 + R_2$$
#### Proprietà generali delle resistenze in parallelo
1. La resistenza equivalente è **sempre minore** della resistenza più piccola tra i resistori.
2. Se i resistori hanno lo stesso valore, la resistenza equivalente è **la metà** del valore di uno di essi.
3. In applicazioni pratiche, se un resistore di un valore specifico non è disponibile, è possibile ottenerne uno equivalente collegando in parallelo due resistori di valore maggiore.
Ad esempio, per sostituire un resistore da $10\Omega$, si possono utilizzare due resistori da $20\Omega$ in parallelo: $$\frac {1}{R_{eq}} = \frac 1 {20} + \frac 1 {20} = \frac 1 {10}$$
### Condensatori in serie
![[image-1364.png]]
Quando i condensatori sono collegati in serie, la capacità equivalente è data dalla somma dei reciproci delle singole capacità: $$\frac 1 {C_{eq}} = \frac 1 {C_1} + \frac 1 {C_2} + \dots + \frac 1 {C_n}$$Questo implica che la capacità equivalente è **sempre minore** della capacità più piccola fra i condensatori collegati
Dal punto di vista fisico:
- Collegare condensatori in serie **riduce la capacità totale**, il che significa che il sistema può accumulare meno carica rispetto a un singolo condensatore.
- Questa configurazione non è scelta per accumulare energia, ma per altre necessità circuitali, come aumentare la tensione di lavoro complessiva.
Un’analogia con serbatoi d’acqua aiuta a comprendere il fenomeno: se i serbatoi sono collegati in serie, il flusso d’acqua totale è limitato dal più piccolo dei serbatoi, senza aumentare la capacità complessiva del sistema.
#### Distribuzione della carica nei condensatori in serie
Indipendentemente dai valori delle capacità, **la carica accumulata su ciascun condensatore è la stessa**. Questo deriva dal fatto che non ci può essere accumulo netto di cariche nel circuito: $$Q = C_1 \cdot V_1 = C_2 \cdot V_2$$Di conseguenza, la tensione ai capi di ogni condensatore è inversamente proporzionale alla sua capacità: $$V_1 = \frac Q {C_1} \quad V_2 = \frac Q {C_2}$$La tensione complessiva applicata al circuito si distribuisce tra i condensatori secondo la loro capacità, come in un **partitore di tensione capacitivo**: $$V_{tot} = V_1 + V_2 + \dots + V_n$$
#### Energia accumulata nei condensatori in serie
L’energia totale accumulata nei condensatori è: $$E_{tot} = \frac 1 2C_1 V_1^2+\frac 1 2C_2 V_2^2+\dots$$Sostituendo $V_i = \frac Q {C_i}$, si nota che il sistema minimizza l'energia immagazzinata, garantendo che le cariche siano uguali sulle armature. 
### Condensatori in parallelo
![[image-1365.png]]
Quando i condensatori sono collegati in parallelo, la capacità equivalente è la somma delle singole capacità: $$C_{eq} = C_1 + C_2 + \dots + C_n$$Dal punto di vista fisico:
- Collegare condensatori in parallelo **aumenta la capacità totale**, permettendo al sistema di accumulare più carica.
- Questo perché ciascun condensatore offre una superficie di accumulo aggiuntiva.
Un’analogia con i serbatoi d’acqua aiuta a comprendere il fenomeno: se i serbatoi sono collegati in parallelo, la capacità totale aumenta poiché ogni serbatoio contribuisce alla capacità complessiva del sistema.
#### Distribuzione della carica nei condensatori in parallelo
Nei condensatori in parallelo, la tensione ai capi di ogni condensatore è la stessa ($V = V_{tot}$), ma la carica accumulata su ciascun condensatore dipende dalla sua capacità: $$Q = C_i \cdot V$$La carica totale accumulata è la somma delle cariche su ogni condensatore: $$Q_{tot} = Q_1 + Q_2 + \dots + Q_n = (C_1 + C_2 + \dots + C_n)\cdot V$$
### Confronto fra serie e parallelo
- **Serie**: La capacità equivalente è minore della capacità più piccola del gruppo. Ideale per distribuire la tensione tra condensatori.
- **Parallelo**: La capacità equivalente è maggiore della somma delle singole capacità. Ideale per accumulare più energia.
### Analisi dei condensatori in parallelo dal punto di vista fisico
Quando più condensatori sono collegati in parallelo a un generatore di tensione, la carica totale accumulata è data dalla somma delle cariche sui singoli condensatori: $$Q_{tot} = Q_1 + Q_2 + \dots + Q_n$$Con la relazione costitutiva dei condensatori ($Q = C \cdot V$), possiamo scrivere: $$Q_{tot} = (C_1 + C_2 + \dots + C_n) \cdot V_g$$Questo dimostra che **la capacità equivalente in parallelo è la somma delle singole capacità**: $$C_{eq} = C_1 + C_2 + \dots + C_n$$Dal punto di vista fisico:
- Ogni condensatore in parallelo si comporta in modo indipendente, accumulando carica proporzionalmente alla propria capacità.
- Collegando condensatori in parallelo, possiamo aumentare la capacità totale e quindi la quantità di energia immagazzinata.
#### Esempio pratico
Se un condensatore con una certa capacità non è disponibile, è possibile combinare più condensatori in parallelo per ottenere il valore desiderato. Ad esempio, se abbiamo bisogno di una capacità $C_{req} = 10 \mu F$, possiamo combinare due condensatori da $5 \mu F$ in parallelo. 
#### Corrente nei condensatori in parallelo
Applicando la legge di Kirchhoff delle correnti (KCL) a un nodo del circuito: $$I_g = I_1 + I_2 + \dots + I_n$$Usando la relazione costitutiva del condensatore, $I = C \cdot \frac{dV}{dt}$, possiamo scrivere: $$I_g = C_1 \cdot \frac{dV}{dt} + C_2 \cdot \frac {dV}{dt} + \dots$$Fattorizzando: $$I_g = (C_1 + C_2 + \dots + C_n)\cdot \frac{dV}{dt}$$Questo conferma che il comportamento di $n$ condensatori in parallelo equivale a un singolo condensatore di capacità $C_{eq} = C_1 + C_2 + \dots + C_n$
### Induttori in serie
![[image-1366.png]]
Gli induttori, essendo duali dei condensatori, accumulano energia in forma di campo magnetico. La relazione costitutiva per un induttore è: $$V = L \cdot \frac{dI}{dt}$$Quando gli induttori sono collegati in serie, la tensione totale ai loro capi è: $$V_g = V_1 + V_2 + \dots + V_n$$Sostituendo le relazioni costitutive: $$V_g = L_1 \cdot \frac{dI}{dt} + L_2 \cdot \frac{dI}{dt} + \dots$$Fattorizzando: $$V_g = (L_1 + L_2 + \dots + L_n)\cdot \frac{dI}{dt}$$Da qui si deduce che **l’induttanza equivalente in serie è la somma delle singole induttanze**: $$L_{eq} = L_1 + L_2 + \dots + L_n$$Dal punto di vista fisico gli induttori in serie si comportano come una singola induttanza maggiore, accumulando energia magnetica proporzionale alla somma delle induttanze. 
### Induttori in parallelo
![[image-1367.png]]
Quando gli induttori sono collegati in parallelo, la corrente totale è: $$I_g = I_1 + I_2 + \dots + I_n$$Usando la relazione costitutiva possiamo scrivere: $$I_g = \frac 1 {L_1}\int V dt + \frac1{L_2}\int Vdt + \dots$$Fattorizzando: $$\frac 1 {L_{eq}} = \frac 1 {L_1} + \frac1{L_2} + \dots$$Questo mostra che **gli induttori in parallelo seguono la stessa regola dei condensatori in serie**
#### Induttanza equivalente in parallelo
Quando $N$ induttori sono collegati in parallelo, l'induttanza equivalente è calcolata sommando i reciproci delle singole induttanze: $$\frac 1 {L_{eq}} = \frac 1 {L_1} + \frac1{L_2} + \dots + \frac 1 {L_N}$$Questo comportamento riflette il fatto che, collegando induttori in parallelo, la corrente si ripartisce tra i diversi percorsi, riducendo il contributo di ogni induttore al campo magnetico totale.
Dal punto di vista fisico:
- L'induttore immagazzina energia sotto forma di campo magnetico proporzionale alla corrente che lo attraversa.
- Collegare induttori in parallelo riduce l'energia immagazzinata per ciascun induttore, poiché la corrente totale si divide tra i vari percorsi.
##### Confronto con i condensatori
Questo comportamento è analogo a quello dei condensatori in serie, dove la carica totale si distribuisce su più condensatori, riducendo la capacità equivalente. Allo stesso modo, negli induttori in parallelo, il campo magnetico totale è distribuito tra i singoli elementi, riducendo l'induttanza equivalente.
#### Induttanza equivalente in serie
Quando $N$ induttori sono collegati in serie, l'induttanza equivalente è data dalla somma delle singole induttanze: $$L_{eq} = L_1 + L_2 + \dots + L_n$$Dal punto di vista fisico:
- La corrente che attraversa tutti gli induttori in serie è la stessa.
- Collegare induttori in serie equivale ad aumentare il numero di spire del sistema, aumentando così il flusso magnetico totale.
### Ricapitolazione dei comportamenti degli elementi passivi
![[image-1368.png]]
- **Serie**:
    - Resistenza ($R$) e Induttanza ($L$): Si sommano.
    - Conduttanza ($G$) e Capacità ($C$): Si sommano i reciproci.
- **Parallelo**:
    - Resistenza ($R$) e Induttanza ($L$): Si sommano i reciproci.
    - Conduttanza ($G$) e Capacità ($C$): Si sommano.
### Equivalenza esterna dei circuiti
![[image-1369.png]]
Un concetto chiave dell'analisi circuitale è l'**equivalenza esterna**, che stabilisce quando una configurazione di più elementi può essere sostituita da un singolo elemento equivalente senza alterare il comportamento del circuito. L'equivalenza esterna si verifica quando:
1. Il rapporto tra tensione e corrente ai terminali rimane invariato.
2. Il comportamento del circuito rispetto a segnali esterni è identico.
#### Esempio pratico
Se un induttore con un certo valore non è disponibile, è possibile sostituirlo con più induttori in parallelo (per ottenere un valore più basso) o in serie (per ottenere un valore più alto), preservando l'equivalenza esterna. Ad esempio:![[Pasted image 20241204140927.png]]
### Equivalenza esterna nei circuiti
![[image-1370.png]]
Due circuiti, o parti di essi, si definiscono **equivalenti esternamente** se non modificano la relazione tensione-corrente ai terminali. Questo significa che, dal punto di vista di un osservatore esterno, i due circuiti possono essere intercambiati senza alterare il comportamento del sistema.
L'equivalenza esterna si applica sia agli **elementi passivi** (resistori, condensatori, induttori) sia agli **elementi attivi** (generatori, amplificatori) e può essere estesa a porzioni intere di un circuito. Questo concetto è fondamentale nell'analisi dei circuiti per semplificare configurazioni complesse.
#### Esempio di reti resistive equivalenti
Consideriamo due reti resistive che, nonostante le loro configurazioni diverse, risultano equivalenti dal punto di vista esterno. Ciò implica che entrambe possono essere rappresentate da una singola resistenza equivalente con lo stesso valore.
##### Prima rete resistiva (sinistra)
La rete è composta da quattro resistori con valori $1\Omega$ e $2\Omega$. Per calcolare la resistenza equivalente: 
- I due resistori da $2\Omega$ sono in parallelo. La resistenza equivalente di due resistori identici in parallelo è meta del valore di uno: $$R_{eq} = \frac {2 \Omega} 2$$
- Ora i resistori risultanti ($1\Omega, 1\Omega$, e un altro $2\Omega$) sono in serie. La resistenza equivalente complessiva è: $$R_{tot} = 1\Omega + 1\Omega + 2\Omega$$
##### Seconda rete resistiva (destra)
La rete è composta da tre resistori con valori $3\Omega, 5\Omega, 8\Omega$. Per calcolare la resistenza equivalente:
- I resistori $3\Omega$ e $5\Omega$ sono in serie: $$3\Omega + 5\Omega = 8\Omega$$
- Questo valore è in parallelo con un altro resistore da $8\Omega$: $$R_{tot} = \frac 1 {\frac 1 8 + \frac 1 8} = 4\Omega$$
In entrambi i casi, la resistenza equivalente ai terminali rimane $4\Omega$, rendendo le due reti equivalenti. 
### Concetto di equivalenza esterna in generale
Il concetto di equivalenza esterna è applicabile non solo a singoli elementi, ma anche a intere porzioni di circuito. Ad esempio:
- Una configurazione complessa di resistori può essere sostituita da una singola resistenza equivalente.
- Analogamente, combinazioni di condensatori o induttori possono essere rappresentate da valori equivalenti di capacità o induttanza.
Dal punto di vista **circuitale**, questa sostituzione non altera il comportamento del circuito. Tuttavia, dal punto di vista **fisico**, la differenza esiste: un unico componente è sostituito da una rete equivalente composta da più elementi.
#### Applicazioni pratiche
Se un componente specifico non è disponibile, può essere sostituito con una combinazione di elementi equivalenti:
- **Per ottenere un valore maggiore**: Si collegano elementi in serie (per resistenze o induttanze).
- **Per ottenere un valore minore**: Si collegano elementi in parallelo.
Questo principio di sostituzione è essenziale per la progettazione e la riparazione di circuiti.
### Serie e parallelo di elementi circuitali: elementi passivi ed attivi
#### Serie e parallelo di elementi passivi
Nel caso degli elementi passivi, come resistori, condensatori e induttori, possiamo combinare configurazioni in serie e parallelo utilizzando il concetto di **impedenza equivalente**. Questo principio è valido nel dominio del tempo, ma diventa particolarmente utile nel dominio della frequenza, dove gli elementi passivi possono essere analizzati come impedenze complesse.
Esempio:
- **Resistori in serie o parallelo**: La resistenza equivalente segue regole additive in serie e regole reciproche in parallelo.
- **Condensatori e induttori**: La capacità o l'induttanza si somma in parallelo o in serie rispettivamente, come analizzato nei casi precedenti.
#### Generatori di tensione in serie 
![[image-1371.png]]
I generatori di tensione ideali possono essere combinati in serie. Quando ciò accade:
- La **tensione totale** risultante è la somma algebrica delle tensioni dei singoli generatori: $$V_{tot} = V_1 + V_2 + \dots + V_n$$Questa somma tiene conto del segno delle tensioni, come illustrato nell’esempio delle scale: se una rampa sale e l’altra scende, il dislivello totale sarà la somma algebrica.
**Esempio pratico**: consideriamo due generatori in serie: 
1. Il promo genera $V_1 = 5V$
2. Il secondo genera $V_2 = -3V$
La tensione risultante sarà: $$V_{tot} = V_1 + V_2 = 5-3 = 2V$$Questo comportamento è analogo a mettere due pile in serie: la tensione ai terminali è la somma algebrica delle singole tensioni.
#### Generatori di corrente in parallelo
![[image-1372.png]]
I generatori di corrente ideali possono essere combinati in parallelo. In questo caso:
- La **corrente totale** è la somma algebrica delle correnti fornite dai singoli generatori: $$I_{tot} = I_1 + I_2 + \dots + I_n$$Utilizzando la legge di Kirchhoff delle correnti (KCL) al nodo comune, si ottiene: $$I_{tot} = I_1 - I_2 + I_3$$
**Esempio pratico**: consideriamo tre generatori di corrente in parallelo
1. Il primo fornisce $I_1 = 3A$
2. Il secondo assorbe $I_2 = -2A$
3. Il terzo fornisce $I_3 = 4A$
La corrente totale sarà: $$I_{tot} = I_1 + I_2 + I_3 = 5A$$Questo comportamento è analogo a tanti rubinetti che alimentano un unico tubo, dove il flusso totale è la somma algebrica dei singoli flussi.
#### Casi limite: serie e parallelo con generatori ideali
##### Generatore di tensione in parallelo
Mettere generatori di tensione ideali in parallelo non ha senso, poiché ogni generatore imporrebbe una tensione diversa ai terminali, generando un conflitto fisico non risolvibile. Questo scenario richiede l’introduzione di **generatori reali**, che includono una resistenza interna.
##### Generatori di corrente in serie
Analogamente, mettere generatori di corrente ideali in serie può creare conflitti, a meno che le correnti siano identiche. Anche qui, è necessario considerare generatori reali per rappresentare accuratamente questi casi.
## Generatori reali 
I generatori reali sono un’estensione del modello ideale e includono una resistenza interna per rappresentare meglio i comportamenti pratici:
- **Generatore di tensione reale**: Un generatore ideale di tensione con una resistenza interna in serie.
- **Generatore di corrente reale**: Un generatore ideale di corrente con una resistenza interna in parallelo.
Questi modelli consentono di analizzare configurazioni in serie e parallelo che coinvolgono generatori, superando i limiti dei modelli ideali.
### Problema del generatore ideale
Un generatore ideale di tensione è definito come un dispositivo che mantiene costante il valore della sua tensione ai terminali, indipendentemente dalla corrente che attraversa il circuito. Tuttavia, questo modello presenta **limitazioni fisiche e matematiche** che emergono in configurazioni semplici, come due generatori in parallelo.
1. **Assurdo matematico nel parallelo di due generatori ideali**
   Consideriamo due generatori ideali con tensioni $V_1$ e $V_2$ collegate in parallelo. 
   Se $V_1 \not = V_2$, allora i nodi condivisi dai generatori devono avere simultaneamente due valori di tensione differenti, il che è matematicamente impossibile: $$V_1 \not = V_2 \quad \Rightarrow \quad \text{Assurdo: } 1.5V \not = 1.4V$$Questo dimostra che il modello del generatore ideale non è adatto a rappresentare sistemi fisici reali in configurazioni parallele. 
2. **Capacità infinita di erogare potenza**
   Un generatore ideale può fornire potenza infinita in caso di cortocircuito. Consideriamo un generatore ideale con tensione $V_g$ collegano a un resistore $R$ di carico: $$I = \frac{V_g}{R} \quad P = V_g \cdot I = \frac{V_g^2}{R}$$Se $R \rightarrow 0$ (cortocircuito), la potenza erogata dal generatore tende a infinito. Nessun dispositivo fisico è in grado di erogare potenza infinita, rendendo il modello del generatore ideale non realistico. 
### Generatore reale
![[image-1375.png]]![[image-1376.png]]
Per superare le limitazioni dei generatori ideali, si introduce il **generatore reale**, un modello più accurato che include una **resistenza interna**. Questo modello rappresenta dispositivi fisici come batterie e generatori in modo più fedele.
1. **Struttura del Generatore Reale di Tensione** Un generatore reale di tensione è composto da:
	1. Un generatore ideale di tensione $V_g$
	2. Una resistenza interna $R_s$, in serie al generatore. 
	Questo modello è in grado di risolvere il problema del parallelo
	- La resistenza interna limita la corrente scambiata fra i generatori. 
	- Non vi è conflitto matematico, anche se $V_{g1} \not = V_{g2}$
2. **Proprietà del generatore reale**
	1. La corrente erogata è limitata dalla resistenza interna
	2. La potenza erogata è finita, anche in caso di cortocircuito: $$I = \frac {V_g}{R_s}, \quad P = \frac{V_g ^ 2}{R_s}$$
	3. Permette di modellare scenari reali, come batterie in parallelo, senza generare paradossi matematici
##### Esempio pratico: batterie in parallelo
Quando due batterie con tensioni leggermente diverse ($V_{g1} \not = V_{g2}$) sono collegate in parallelo, il modello del generatore reale rappresenta sicuramente il comportamento: 
- Le resistenze interne limitano le correnti circolanti tra le batterie.
- Anche se una batteria si scarica più rapidamente, il sistema rimane stabile e privo di conflitti.
#### Evoluzione dei modelli circuitali
L'introduzione del generatore reale segue un principio fondamentale della scienza: **i modelli devono adattarsi ai casi reali**. Quando un modello non riesce a descrivere correttamente un fenomeno, viene modificato o ampliato per includere nuovi elementi.
1. **Modello Iniziale**: Generatore ideale, adatto per casi semplici.
2. **Modello Raffinato**: Generatore reale, adatto per casi complessi come il parallelo di generatori o carichi pesanti.
Questo approccio iterativo garantisce un'analisi più accurata e predittiva dei sistemi fisici
### Modello del generatore reale di tensione: analisi e proprietà
![[image-1377.png]]
#### Limitazione della potenza massima
Il modello del generatore reale di tensione risolve il problema della **potenza infinita** associata ai generatori ideali. La presenza di una **resistenza interna** ($R_g$) limita la corrente massima erogabile, anche in caso di cortocircuito. 
1. **Corrente massima in cortocircuito**
   Quando il carico esterno ($R_L$) tende a zero ($R_L \rightarrow 0$), la corrente massima erogata è: $$I_{max} = \frac {V_g}{R_g}$$
   Dove:
   - $V_g$: tensione del generatore
   - $R_g$: resistenza interna del generatore 
   Anche se il carico è un cortocircuito, il generatore reale eroga una corrente finita, detta **corrente di cortocircuito**. Questo rende il modello più realistico rispetto al generatore ideale.
#### Caduta di tensione interna
![[image-1378.png]]
La resistenza interna causa una **caduta di tensione** all’interno del generatore, riducendo la tensione effettiva disponibile ai terminali del carico.
1. **Partitore di Tensione**  
    Quando un generatore reale di tensione alimenta un carico $R_L$​, il circuito può essere visto come un partitore di tensione:$$V_L = V_g \cdot \frac{R_L}{R_g + R_L}$$Dove: 
    - $V_L$: tensione ai capi del carico
    - $R_g$: resistenza interna al generatore
    - $R_L$: resistenza del carico
    **Osservazioni**:
    - $R_g > 0$: la resistenza interna non può essere nulla, altrimenti il generatore tornerebbe a comportarsi come generatore ideale
    - $V_L < V_g$: la tensione ai capi del carico è sempre minore di quella del generatore. 
- **Effetto della caduta di tensione**
  Quando si collega un carico a una batteria, la tensione misurata ai terminali del generatore è inferiore rispetto alla tensione a vuoto. Questo fenomeno è causato dalla caduta di tensione interna.
#### Analisi energetica del generatore ideale
L'energia generata e dissipata nel circuito può essere analizzata in termini di potenza.
1. **Potenza generata dal generatore**
   La potenza totale generata è: $$P_{gen} = V_g \cdot I = \frac{V_g ^2}{R_g + R_L}$$
2. **Potenza assorbita dal carico**
   La potenza trasferita al carico è: $$P_{load} = I \cdot R_L = \frac{V_g^2 \cdot R_L}{(R_g + R_L)^2}$$
3. **Potenza dissipata nella resistenza interna**
   La potenza dissipata nella resistenza interna del generatore è: $$P_{Rg} = I^2 \cdot R = \frac{V_g^2 \cdot R_g}{(R_g + R_L)^2}$$
4. **Bilancio energetico** 
   La potenza generata è distribuita fra carico e resistenza interna $$P_{gen} = P_{load} + P_{Rg}$$
#### Efficienza del generatore reale
L'efficienza di un generatore reale può essere calcolata come il rapporto tra la potenza trasferita al carico e la potenza totale generata: $$\eta = \frac{P_{load}}{P_{gen}} = \frac{R_L}{R_g + R_L}$$
**Osservazioni**
- L’efficienza aumenta con l’aumentare di $R_L$ rispetto a $R_g$.
- Per massimizzare l’efficienza, la resistenza interna $R_g$​ deve essere piccola rispetto al carico $R_L$