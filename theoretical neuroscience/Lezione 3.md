# Ruolo delle pompe ioniche
Un elemento fondamentale del modello è rappresentato dalle **pompe ioniche**, che creano una differenza di concentrazione tra l'interno e l'esterno della cellula. Da questa differenza deriva una tensione elettrica preferenziale, detta **potenziale di inversione** (*reversal potential*). 
Le pompe ioniche, quindi, agiscono come la "batteria" nei diagrammi di circuiti elettrici, fornendo questa tensione di riferimento. Oltre alle pompe, nella membrana cellulare si trovano i canali ionici, che possono aprirsi e chiudersi in base all'ambiente. 
## Equazioni del circuito elettrico
Per rappresentare matematicamente il sistema, si scrivono le **equazioni elettriche del cirucito equivalente**.
Sul lato sinistro dell'equazione troviamo la variazione di tensione, legata alla capacità della membrana, cioè la **corrente capacitiva**. 
A questa si sommano diverse componenti:
- La corrente attraverso i canali del sodio
- La corrente attraverso i canali del potassio
- Una corrente di "perdita" detta **leak current**
- La corrente dovuta a stimolazioni esterne. 
In forma generale, l'equazione della dinamica di membrana si scrive come: $$C_{m} \frac{dV}{dt} = I_{\text{Na}} + I_{K} + I_{L} + I_{\text{ext}}$$Dove:
- $C_{m}$ è la capacità della membrana
- $I_{Na}, I_{K}, I_{L}$ sono le correnti ioniche di sodio, potassio e perdita
- $I_{\text{ext}}$ rappresenta la corrente di stimolazione esterna. 
### Correnti e variabili di gating
La corrente di sodio dipende dal potenziale di inversione generato dalle pompe ioniche e da una **conduttanza massima**. 
Un aspetto cruciale è l'introduzione delle **variabili di gating**:
- **Variabile $m$**: tende verso un valore $m_{0}$ con una costante di tempo $\tau_{m}$. Controlla l'**attivazione** e quindi l'apertura del canale. 
- **Variabile** $h$: è associata all'**inattivazione** del canale. Quando il potenziale di membrana è molto alto, forza la chiusura del canale del sodio.
- **Variabile** $n$: controlla i canali del potassio. Anch'essa ha un profilo di attivazione che dipende dal potenziale, con una propria costante di tempo $\tau_{n}$. 
In generale, ciascuna variabile di gating evolve secondo un'equazione del tipo: $$\frac{dx}{dt} = \frac{x_{\infty}(V) - x}{\tau_{x}(V)}$$Dove $x \in \{ m, h, n \}$
### Numero di equazioni
Se contiamo le variabili e le rispettive equazioni, otteniamo:
- Un'equazione per la tensione di membrana $V$
- Un'equazione per $m$
- Una per $h$
- Una per $n$
In totale: **quattro equazioni accoppiate**. Questo sistema a quattro dimensioni è già piuttosto complesso. 
#### Generazione del potenziale d'azione
Con questo modello a quattro equazioni possiamo descrivere accuratamente la generazione dei **potenziali d'azione**, osservando che:
- Sono indotti da impulsi brevi di corrente
- Possono derivare da correnti a gradino
- Oppure da correnti a rampa
Il concetto di **"soglia"** non è un valore unico e intrinseco del neurone, bensì una proprietà emergente più complessa del modello. 
#### Differenti regimi dinamici
Modificando alcuni parametri del modello di Hodgkin-Huxley, come la tipologia delle correnti o i valori numerici, si può osservare un cambiamento nel comportamento dinamico:
- **Tipo 2**: quello classico del modello originale di Hodgkin-Huxley
- **Tipo 1**: un regime alternativo con dinamiche differenti. 
Le simulazioni numeriche permettono di visualizzare questi fenomeni. Tuttavia, possiamo **capire matematicamente** che cosa accade?
##### Riduzione della dimensionalità
Analizzare un sistema a quattro dimensioni non è semplice. Per questo motivo, sono stati sviluppati metodi per ridurre il modello a **due dimensioni**, senza perdere gli aspetti essenziali della dinamica neuronale. 
L'obiettivo è costruire un sistema semplificato che permetta di:
- Comprendere il comportamento di soglia
- Distinguere tra dinamica di tipo 1 e di tipo 2
- Spiegare perchè una corrente a rampa generi una risposta diversa da un impulso breve o da un gradino. 
##### Separazione delle scale temporali
Il primo passo nella riduzione del modello consiste nello sfruttare la **separazione delle scale temporali**. 
Consideriamo le variabili di gating del sodio ($m, h$) e del potassio ($n$):
- $m$ mostra una dinamica di attivazione molto rapida, con una costante di tempo $\tau_{m}$
- $h$ (inattivazione) e $n$ (attivazione del potassio) evolvono invece più lentamente. 
Questa differenza permette di trattare $m$ come una variabile "quasi istantanea" rispetto alle altre, riducendo così la complessità del sistema. 
##### Riduzione della dimensionalità: la variabile $m$
Un primo passo per semplificare il modello di Hodgkin-Huxley consiste nell'osservare che la variabile di gating $m$ (attivazione del sodio) evolve su una scala temporale molto più rapida rispetto alle altre. 
Infatti, la sua costante di tempo $\tau_{m}$ è molto più breve di quelle delle altri variabili. 
Questo implica che, ogni volta che si modifica il potenziale di membrana, $m$ segue quasi istantaneamente il suo valore stazionario $m_{\infty}(V)$
In termini matematici, mentre in generale l'evoluzione di $m$ è descritta da: $$\frac{dm}{dt} = \frac{m_{\infty}(V) - m}{\tau_{m}(V)}$$Nel caso in cui $\tau_{m}$ sia molto piccolo possiamo assumere l'approssimazione: $$m \approx m_{\infty}(V)$$Questa approssimazione riduce di una dimensione il sistema, poiché non occorre più integrare dinamicamente l'equazione di $m$. 
##### Dinamiche delle variabili $h$ e $n$
A differenza di $m$, le variabili $h$ (inattivazione del sodio) e $n$ (attivazione del potassio) possiedono costanti di tempo $\tau_{h}$ e $\tau_{n}$ più simili tra loro. 
Guardando le rispettive curve caratteristiche, notiamo che, pur non essendo identiche, presentano una certa **simmetria speculare**: se capovolgiamo graficamente la curva di $h$, essa risulta molto simile a quella di $n$. 
Questa suggerisce una relazione funzionale tra le due variabili: $$n(t) \approx 1 - h(t)$$
##### Evidenza dalle simulazioni numeriche
Le simulazioni del modello di Hodgkin-Huxley con stimoli di corrente (ad esempio a gradino o a impulso breve) confermano questa somiglianza:
- Durante lo sviluppo del potenziale d'azione $h$ (rosso) e $n$ (blu) seguono traiettorie molto simili
- L'andamento temporale mostra che, anche se non identiche, le due variabili sono fortemente correlate. 
Un'analisi più dettagliata consiste nel confrontare graficamente $n$ con $1 - h$: riportando sull'asse orizzontale i valori di $1 - h$ e sull'asse verticale i valori di $n$, si osserva che i punti cadono lungo una curva prossima alla diagonale. 
Il punto di riposo del neurone ($n_{\text{rest}}, h_{\text{rest}}$) corrisponde in questa rappresentazione a: $$(n_{\text{rest}}, 1 - h_{\text{rest}})$$
##### Costruzione di una nuova variabile combinata
Data la forte somiglianza tra $n$ e $1 - h$, possiamo introdurre una nuova variabile combinata, che rappresenta l'andamento comune delle due. 
Definiamo una nuova coordinata $w$, ottenuta proiettando lo stato del sistema lungo una direzione che passa per il punto di riposo ed è quasi parallela alla relazione $n \approx 1 - h$
In altre parole, costruiamo un nuovo asse con un **vettore unitario** orientato in questa direzione, e indichiamo la nuova variabile risultante con: $$w = f(n, h)$$
Questa trasformazione consente di sostituire due variabili ($n$ e $h$) con una sola variabile efficace $w$.
##### Verso un sistema bidimensionale
Combinando l'approssimazione $m \approx m_{\infty}(V)$ e la riduzione $(n, h) \to w$, otteniamo una descrizione semplificata del modello di Hodgkin-Huxley. 
Il sistema originale a quattro dimensioni ($V, m, h, n$) può essere così ridotto a un sistema bidimensionale. 
- Una variabile è la tensione di membrana $V$
- L'altra è la nuova variabile efficace $w$, che cattura la dinamica combinata di $n$ e $h$.
Questa riduzione conserva le caratteristiche essenziali della dinamica neuronale, ma semplifica enormemente l'analisi matematica, rendendo più comprensibile il comportamento di soglia, la distinzione tra dinamiche di tipo 1 e tipo 2, e la risposta a diversi stimoli. 
##### Cambio di sistema di coordinate
Il processo di riduzione della dimensionalità inizia con un semplice cambio di coordinate. 
Immaginiamo di avere inizialmente un sistema definito dalle variabili $n$ e $1 - h$. 
Possiamo **ruotare il sistema di coordinate**, introducendo due nuove variabili:.
- Una lungo la direzione principale, che chiamiamo $w$
- Una lungo la direzione perpendicolare, che chiamiamo $z$.
In questo modo, ogni punto del piano $(n, 1 - h)$ può essere descritto equivalmente da una coppia $(w, z)$
##### Proiezione delle variabili
Supponiamo di applicare uno stimolo esterno e ottenere un certo punto $(n, 1 - h)$. Invece di descriverlo direttamente con $n$ e $h$, possiamo proiettarlo nel nuovo sistema: 
- La proiezione sull'asse $w$ dà il valore di $w$
- La proiezione sull'asse $z$ dà il valore di $z$
Fin qui, non si è ridotta la dimensionalità: abbiamo semplicemente riformulato lo stesso sistema in un nuovo riferimento ruotato. 
##### La vera riduzione: eliminare $z$
L'osservazione cruciale è che, durante la dinamica del sistema, la variabile $w$ compie grandi escursioni, mentre $z$ oscilla solo leggermente attorno a valori piccoli. 
Per semplificare il modello, possiamo allora **trascurare la variabile $z$**, mantenendo solo $w$.
Questo passaggio rappresenta la riduzione effettiva: si elimina un grado di libertà inutile, conservando quello che cattura la dinamica più rilevante. 
##### Scelta dell'asse $w$
Come definire l'asse $w$?
Si vuole che:
1. L'asse passi per il punto di riposo del sistema ($n_{\text{rest}}, h_{\text{rest}}$)
2. Il modello resti coerente nello stato di equilibrio, cioè senza stimolazioni esterne.
Un modo semplice è imporre che la relazione tra $n$ e $h$ sia descritta da una retta: $$a n(t) = 1 - h(t)$$Dove $a$ è un parametro che regola la pendenza della retta. 
###### Determinazione della pendenza $a$
Per garantire che la relazione sia corretta al punto di riposo, imponiamo la condizione: $$a \, n_{\text{rest}} = 1 - h_{\text{rest}}$$Da cui segue: $$a = \frac{1 - h_{\text{rest}}}{n_{\text{rest}}}$$Così la nuova asse $w$ rispetta la condizione di equilibrio. 
###### Definizione della variabile $w$
Definiamo ora la variabile $w$ nel modo seguente: $$w(t) = 1 - h(t)$$Questa definizione ha il vantaggio di corrispondere direttamente alla variabile combinata che osserviamo sperimentalmente. 
Dato che $1 - h(t) \approx a \, n(t)$, possiamo scrivere: $$w(t) \approx a \, n(t)$$Inversamente:
- da $w(t) = 1 - h(t)$, otteniamo $h(t) = 1 - w(t)$
- da $w(t) \approx a \, n(t)$, otteniamo $n(t) \approx \frac{w(t)}{a}$
In questo modo, sia $n$ che $h$ possono essere espressi direttamente in funzione di $w$.
#### Preparazione alla riscrittura del modello
A questo punto, possiamo sostituire le espressioni $n$ e $h$ in termini di $w$ nelle equazioni originali di Hodgkin-Huxley. 
Il modello diventa quindi formulato solo in due variabili:
- Il potenziale di membrana $V$
- La nuova variabile ridotta $w$
Questa trasformazione è il passo fondamentale per ottenere un modello **bidimensionale** a partire dal sistema originario a quattro dimensioni. 
### Equazione del modello completo
Il punto di partenza è l'equazione generale del modello di Hodgkin-Huxley, che descrive la corrente capacitiva e le correnti ioniche: $$C \frac{dU}{dt} = I_{\text{Na}} + I_{K} + I_{L} + I_{\text{stim}}$$
Dove:
- $C$ è la capacità della membrana
- $I_{\text{Na}}$ è la corrente del sodio
- $I_{K}$ è la corrente del potassio
- $I_{L}$ è la corrente di perdita
- $I_{\text{stim}}$ è la corrente di stimolazione esterna.
#### Componenti della corrente
Le diverse correnti sono così descritte
1. **Corrente di perdita (leak)** $$I_{L} = g_{L}( U - E_{L})$$Con $g(L)$ conduttanza di perdita e $E_{L}$ potenziale di inversione per il leak
2. **Corrente del sodio** $$I_{\text{Na}} = \bar{g}_{\text{Na}} m^3h(U - E_{\text{Na}})$$Dove $\bar{g}_{\text{Na}}$ è la conduttanza massima del sodio, $m$ è la variabile di attivazione e $h$ quella di inattivazione
3. **Corrente del potassio** $$I_{\text{K}} = \bar{g}_{K} n^4 (U - E_{K})$$Dove $\bar{g}_{K}$ è la conduttanza massima del potassio e $n$ la variabile di attivazione del potassio. 
#### Prima semplificazione: dinamica rapida di $m$
Abbiamo già stabilito che la dinamica di $m$ è molto rapida. Pertanto possiamo approssimare $$m(t) \approx m_{\infty}(U)$$Cioè, $m$ assume istantaneamente il suo valore di equilibrio in funzione del potenziale $U$. La corrente di sodio diventa quindi: $$I_{\text{Na}} = \bar{g}_{\text{Na}}[m_{\infty}(U)]^3 h( U - E_{\text{Na}})$$
#### Seconda semplificazione: variabile ridotta $w$
Abbiamo anche visto che $h$ e $n$ possono essere sostituiti da una nuova variabile $w$:
- $h = 1 - w$ 
- $n = \frac{w}{a}$
Dove $a$ è un parametro di proporzionalità fissato al punto di equilibrio. 
Con questa trasformazione:
- La corrente del sodio diventa: $$I_{\text{Na}} = \bar{g}_{\text{Na}}[m_{\infty}(U)]^3 (1 - w) (U - E_{\text{Na}})$$
- La corrente del potassio diventa: $$I_{K} = \bar{g}_{K}\left( \frac{w}{a} \right)^4 (U - E_{K})$$
#### Riscrittura con costante di tempo $\tau$
Per semplificare ulteriormente l'equazione del potenziale, moltiplichiamo entrambi i membri per la resistenza di perdita $R_{L} = \frac{1}{g_{L}}$. In questo modo introduciamo una **costante di tempo**: $$\tau = C R_{L}$$Otteniamo quindi: $$\tau \frac{dU}{dt} = - (U - E_{L}) - R_{L} I_{\text{Na}} - R_{L}I_K + R_{L}I_{\text{stim}}$$Questa forma mette in evidenza che il lato sinistro dipende solo dal potenziale $U$ e dal tempo, mentre il lato destro è funzione di $U$ e della variabile ridotta $w$. 
##### Dinamica della variabile $w$
Occorre ora descrivere l'evoluzione temporale di $w$. Dato che $w$ è una combinazione di $n$ e $h$, la sua dinamica può essere approssimata con un'equazione del tipo: $$\frac{dw}{dt} = \frac{w_{\infty}(U) - w}{\tau_{w}(U)}$$Qui:
- $w_{\infty}(U)$ rappresenta un valore di equilibrio che dipende dal potenziale $U$ ottenuto come combinazione pesata dei valori stazionari di $n$ e $h$
- $\tau_{w}(U)$ è una costante di tempo efficace che dipende anch'essa dal potenziale, derivata da $\tau_{h}$ e $\tau_{n}$.
### Modello finale ridotto a due equazioni
Dopo tutte queste riduzioni, il sistema originale di Hodgkin-Huxley (quattro equazioni differenziali accoppiate) è stato compresso in **due sole equazioni**: 
1. **Equazione del potenziale di membrana**: $$\tau  \frac{dU}{dt} = - (U - E_{L}) - R_{L}\bar{g}_{\text{Na}}[m_{\infty}(U)]^3(1-w)(U - E_{\text{Na}}) - R_{L}\bar{g_{K}}\left( \frac{w}{a} \right)^4(U - E_{K}) + R_{L}I_{\text{stim}}$$
2. **Equazione della variabile ridotta $w$**: $$\frac{dw}{dt} = \frac{w_{\infty}(U) - w}{\tau_{w}(U)}$$
Il modello a due dimensioni ($U, w$) rappresenta una versione ridotta ma accurata del sistema di Hodgkin-Huxley.
Questa riduzione consente di:
- analizzare matematicamente le dinamiche neuronali,
- comprendere il comportamento di soglia,
- distinguere tra dinamiche di tipo 1 e tipo 2,
- studiare la risposta del neurone a diversi stimoli (impulsi brevi, correnti a gradino, correnti a rampa).
In questo modo, la complessità del modello originale viene mantenuta sotto controllo, pur conservando i meccanismi essenziali della generazione del potenziale d’azione.
### Riduzione del modello e introduzione della variabile $w$
Nella riduzione del modello di Hodgkin-Huxley, abbiamo seguito due passaggi fondamentali:
1. **Separazione delle scale temporali**: abbiamo eliminato la variabile $m$, considerandola una variabile "veloce"
2. **Introduzione della variabile $w$**: questa nuova variabile riassume in modo efficace il contributo delle variabili $n$ e $h$
Il risultato di questa riduzione è un **modello bidimensionale**, costituito da:
- Un'equazione per la dinamica del potenziale di membrana $U$
- Un'equazione per la nuova variabile $w$.
Entrambe le equazioni hanno la forma di funzioni complicate, rispettivamente $F(U, w)$ e $G(U, w)$.
#### Scelta del modello di FitzHugh-Nagumo
In linea teorica, potremmo utilizzare direttamente le funzioni $F$ e $G$ ottenuto passo dopo passo dalla riduzione del modello di Hodgkin-Huxley. Tuttavia, per semplificare la discussione e mantenere la chiarezza concettuale, scegliamo forme specifiche di $F$ e $G$.
Questo porta al **modello di FitzHugh-Nagumo**, una versione ridotta ma rappresentativa della dinamica eccitabile. 
La forma generale è: $$\tau  \frac{dU}{dt} = F (u, w) + RI$$Dove $RI$ rappresenta la corrente di stimolazione. 
Per il modello FitzHugh-Nagumo scegliamo: $$F(U, w) = U - \frac{1}{3}U^3 - w$$mentre per $w$: $$\frac{dw}{dt} = \frac{1}{\tau}G(U, w)$$con: $$G(U, w) = b_{0} + b_{1}U - w$$Ad esempio, poniamo $b_{0} = 2$ e $b_{1} = 2$
Il sistema dinamico finale è dunque: $$\begin{cases} \tau \frac{dU}{dt} = U - \frac{1}{3}U^3 - w + RI \\
\frac{dw}{dt} = \frac{1}{\tau} (b_{0} + b_{1}U - w)
\end{cases}$$
##### Analisi nel piano delle fasi
Poiché il sistema è bidimensionale, possiamo rappresentarlo graficamente nel **piano delle fasi**, ponendo:
- Asse orizzontale: variabile $U$ (potenziale di membrana)
- Asse verticale: variabile $w$
Il punto chiave è identificare il **nullcline**, cioè i luoghi geometrici in cui una  delle derivate è nulla. 
###### Nullcline di $U$
Poniamo quindi: $$\frac{dU}{dt} = 0$$
Dall'equazione di FitzHugh-Nagumo otteniamo: $$U - \frac{1}{3}U^3 - w + RI = 0$$Se consideriamo assente la corrente di stimolazione $RI = 0$: $$w = U - \frac{1}{3}U^3$$
Questa relazione definisce la **nullcline** di $U$:
- Se $U = 0$, allora $w = 0$
- Se $U = 1$, allora $w = 1 - \frac{1}{3} = \frac{2}{3}$
- La funzione ha altri zeri in corrispondenza di $U = \pm \sqrt{ 3 }$
Graficamente, la curva ha l'andamento di una **cubic curve a S**, che interseca l'asse in corrispondenza di $U = \{ 0, \pm \sqrt{ 3 } \}$
###### Nullcline di $w$
Poniamo ora: $$\frac{dw}{dt}$$
Dall'equazione otteniamo che: $$w = b_{0} + b_{1}U$$Si tratta in questo caso di una **retta**. Scegliendo come valori $b_{0} = 2$, $b_{1} = 2$:
- Se $u = 0$, allora $w = 2$
- Se $u = -1$, allora $w = 0$.
Quindi la retta passa per i punti $(0, 2)$ e $(-1, 0)$
##### Punti fissi del sistema
Un **punto fisso** di un sistema dinamico è un punto in cui non avviene alcun cambiamento, cioè: $$\frac{dU}{dt} = 0, \quad \frac{dw}{dt} = 0$$Graficamente, i punti fissi si ottengono come **intersezioni tra la nullcline di $U$ e la nullcline di $w$**
Questa rappresentazione nel piano delle fasi permette di:
- Visualizzare la dinamica
- Comprendere la stabilità dei punti fissi
- Studiare il comportamento eccitabile del sistema in risposta agli stimoli. 
#### Punti fissi e intersezione delle nullcline
Un primo risultato importante dell'analisi nel piano delle fasi riguarda i **punti fissi** del sistema. 
- Se $\frac{dU}{dt} = 0$, allora non vi è alcun cambiamento in $U$
- Se $\frac{dw}{dt} = 0$, allora non vi è alcun cambiamento in $w$
Il punto fisso corrisponde quindi al punto in cui le due curve si intersecano. In quel punto, il sistema non evolve: se la dinamica inizia esattamente lì, vi rimarrà per sempre. 
Tuttavia, da questa informazione **non possiamo ancora dedurre la stabilità del punto fisso**: sappiamo che esiste, ma non sappiamo se il sistema tende ad attrarvisi o ad allontanarsi. 
#### Utilità delle nullcline oltre i punti fissi
Le nullcline non servono solo a trovare i punti fissi, ma permettono di studiare la direzione del moto del sistema nel piano delle fasi.
Consideriamo un punto arbitrario, ad esempio ($u, w$) = ($0, 1$)
Calcoliamo le derivate in quel punto:
- Per $U = 0, w = 1$, otteniamo: $$\frac{dU}{dt} = 0 - \frac{1}{3} 0^3 - 1 = -1 < 0$$Quindi $u$ tende a diminuire
- Per $w$, usando $b_{0} = 2, b_{1} = 2$: $$\frac{dw}{dt} = \frac{1}{\tau}(2 + 2 \times 0 - 1) = \frac{1}{\tau}(1) > 0$$Quindi $w$ tende ad aumentare. 
Partendo quindi dal punto $(0, 1)$, la traiettoria si sposta verso **valori più bassi di $U$ e più alti di $w$**
#### Costruzione del campo vettoriale
Per comprendere la dinamica globale, possiamo costruire il **campo vettoriale** nel piano delle fasi. 
Ogni punto ($u, w$) viene associato a una freccia che indica la direzione del cambiamento, definita da: $$(\Delta U, \Delta w) = \Delta t \cdot \left( \frac{dU}{dt}, \frac{dw}{dt} \right)$$
##### Proprietà delle frecce sulle nullcline
###### Sulla nullcline di $U$
Per definizione: $$\frac{dU}{dt} = 0$$
Quindi, lungo tutta la nullcline di $U$, le frecce sono **verticali**: non c'è movimento in direzione orizzontale ($U$), ma solo in verticale $w$. 
- La direzione (verso alto o basso) dipende dal segno di $\frac{dw}{dt}$
- Se $\frac{dw}{dt} > 0$, le frecce puntano verso l'alto
- Se $\frac{dw}{dt} < 0$, puntano verso il basso
Ad esempio, al punto $(0, 1)$ abbiamo già calcolato che $\frac{dw}{dt} > 0$. Quindi lì le frecce sono verticali **verso l'alto**. 
###### Sulla nullcline di $w$
Analogamente, sulla nullcline di $w$: $$\frac{dw}{dt} = 0$$
In questo caso le frecce sono **orizzontali**: non c'è movimento verticale, ma solo orizzontale.
- Se $\frac{dU}{dt} > 0$, le frecce puntano a destra
- Se $\frac{dU}{dt} < 0$, le frecce puntano a sinistra.
Ad esempio, prendendo un punto sulla nullcline di $w$, il calcolo mostra che in certe regioni le frecce sono orizzontali **verso sinistra**, con modulo che diminuisce man mano che ci si avvicina alla nullcline di $U$
##### Transizione tra direzioni
Al di fuori delle nullcline, le frecce hanno in generale una componente sia verticale che orizzontale.
- Sulla nullcline di $U$, le frecce sono **puramente verticali**.
- Sulla nullcline di $w$, le frecce sono **puramente orizzontali**.
- In tutte le altre regioni, le frecce assumono direzioni oblique, con angoli intermedi che cambiano gradualmente.
Questo ci permette di **ricostruire qualitativamente il campo vettoriale** nel piano delle fasi, che rappresenta l’evoluzione del sistema nel tempo.
#### Direzioni di cambiamento nel piano delle fasi
Quando osserviamo il piano delle fasi, le frecce che rappresentano il campo vettoriale possono assumere una combinazione di componenti orizzontali e verticali. 
- In alcune regioni la direzione è una **combinazione tra destra e in basso**. 
- In altre, si ottiene una miscela di spostamenti orizzontali e verticali verso l'alto. 
E' importante notare che in questa fase non stiamo eseguendo calcoli analitici: ci limitiamo a osservare il grafico e a dedurre qualitativamente la direzione della dinamica. 
## Introduzione di un impulso di corrente
Finora abbiamo considerato la dinamica del sistema in assenza di corrente ($I = 0$). Ora supponiamo di applicare un **impulso di corrente molto breve**. 
Definiamo l'andamento della corrente come: $$I(t) = \begin{cases}
\begin{align}
I_{0} & \quad \text{per } t = 0 \, \text{ (impulso breve)} \\
0 & \quad \text{per tutti gli altri tempi}
\end{align}
\end{cases}$$
Questo impulso non è continuo, ma corrisponde a un trasferimento improvviso di carica nel sistema, come una **scarica istantanea**. 
### Effetto dell'impulso sul sistema
Il termine di corrente compare solo nell'equazione della variabile di membrana $U$ (il potenziale), non in quella della variabile $w$. 
Le equazioni generali sono: $$\begin{gather}
\frac{dU}{dt} = f(U, w) + I(t) \\
\frac{dw}{dt} = g(U, w)
\end{gather}$$Durante il brevissimo intervallo in cui agisce l'impulso:
- $\frac{dU}{dt}$ assume un valore molto elevato
- Di conseguenza, il potenziale $U$ subisce un **salto istantaneo**
- La variabile $w$, invece, non risente direttamente della corrente, poiché non compare nella sua equazione
Dal punto di vista elettrico, ricordiamo l'analogia con il circuito equivalente di Hodgkin-Huxley: l'impulso di corrente agisce principalmente sulla capacità di membrana, caricandola rapidamente. 
#### Salto di potenziale e nuova condizione iniziale
Immaginiamo che il sistema si trovi al potenziale di riposo (il punto fisso stabile). 
Applicando un impulso:
- La tensione subisce un salto $\Delta U$
- Dopo l'impulso, la corrente torna a zero
- Il nuovo punto ($u, w$) rappresenta la **nuova condizione iniziale** da cui il sistema evolve
Quindi, dopo il salto, la dinamica segue nuovamente le regole del sistema con corrente nulla ($I = 0$), ma a partire da una posizione differente nel piano delle fasi. 
#### Traiettoria dopo un impulso debole
Supponiamo che l'impulso causi un salto di ampiezza $\Delta U$.
- Dal nuovo punto iniziale, la direzione della freccia nel piano delle fasi ha una componente verso sinistra (diminuzione di $U$) e una componente verso il basso (aumento di $w$)
- La traiettoria attraversa prima in orizzontale la nullcline di $U$, poi scende verticalmente, fino a rientrare al punto fisso
In termini temporali, il potenziale di membrana $U(t)$:
- Subisce un salto positivo al momento dell'impulso
- Successivamente decresce, con un piccolo **undershoot** (scende al di sotto del valore di riposo)
- Infine, ritorna al potenziale di equilibrio. 
#### Traiettoria dopo un impulso più forte
Ora supponiamo di raddoppiare l'ampiezza della corrente. 
- Il salto iniziale sarà di **ampiezza $2\Delta U$**.
- La nuova condizione iniziale si trova più lontana dal punto fisso
Da quel punto:
- La freccia nel piano delle fasi ha una componente sia verso l'alto che verso destra
- La traiettoria si piega, attraversa la nullcline di $U$ e segue un percorso più complesso. 
A differenza del caso precedente, il potenziale di membrana non torna subito indietro:
- Inizia ad **aumentare ulteriormente** dopo il salto
- Questo rappresenta l'inizio di una dinamica che può portare a un comportamento più vicino a un **potenziale d'azione**. 
#### Fasi della dinamica del potenziale di membrana
Osservando l’andamento temporale del potenziale di membrana, possiamo distinguere diverse fasi caratteristiche:
- **Fase A**: è la fase iniziale di **ascesa rapida** del potenziale di membrana. Qui la tensione aumenta bruscamente in seguito a un ingresso di corrente sufficiente a innescare la depolarizzazione.
- **Fase B**: segue una fase relativamente **stazionaria**, in cui la tensione rimane quasi costante o cala leggermente.
- **Fase C**: si verifica la **discesa rapida** del potenziale, ossia la ripolarizzazione.
- **Undershoot**: dopo la discesa, la tensione scende al di sotto del valore di riposo, per poi lentamente ritornare al potenziale stazionario della membrana.
Questa sequenza di fasi rappresenta una descrizione semplificata della generazione di un **potenziale d’azione**
- Un impulso di corrente sufficientemente forte induce una depolarizzazione.
- La depolarizzazione iniziale porta a un **aumento rapido del potenziale** (fase A).
- Successivamente la curva si piega, superando la **nullcline di $U$**, e inizia la fase di discesa.
- Infine, il potenziale torna al valore di riposo, attraversando un’oscillazione transitoria (undershoot).
#### Dinamica con ingresso costante di corrente
Dopo aver analizzato l'effetto di un **impulso transitorio**, consideriamo ora un **ingresso costante di corrente** ($I \neq 0$). 
In questo caso:
- La **nullcline di $U$** subisce uno **spostamento verticale** rispetto alla situazione di corrente nulla
- Formalmente, ciò equivale a raggiungere una costante alla funzione che definisce la nullcline di $U$. 
Se indichiamo le due nullcline come: $$\begin{gather}
\dot{U} = f(U, w) + I \\
\dot{w} = g(U, w)
\end{gather}$$L'aggiunta di $I$ modifica solo la prima equazione, causando quindi lo spostamento della curva relativa a $\dot{U} = 0$.
##### Spostamento delle nullcline e punto fisso
Ricordiamo che il **punto fisso** del sistema è determinato dall'intersezione tra le **nullcline di** $U$ e la **nullcline di** $w$.
- In assenza di corrente ($I = 0$), le due curve si intersecano in un punto che rappresenta il potenziale di riposo. 
- Con una corrente costante, la nullcline di $U$ viene **traslata verso l'alto** o verso il basso, mofidicando la posizione del punto di intersezione. 
Di conseguenza:
- Il nuovo punto fisso può trovarsi in una posizione diversa, e la sua stabilità dipende dall'inclinazione locale delle due nullcline nel punto di incrocio. 
- Questo porta a scenari qualitativamente diversi di stabilità o instabilità del sistema. 
#### Analisi di stabilità
Per determinare la stabilità del nuovo punto fisso, occorre studiare la **linearizzazione locale** del sistema attorno all’intersezione delle nullcline.
In altre parole, bisogna calcolare la matrice Jacobiana: $$J(U^*, w^*) = \begin{bmatrix} \frac{\partial f}{\partial U} & \frac{\partial f}{\partial w} \\
\frac{\partial  g}{\partial U} & \frac{\partial g}{\partial w}
\end{bmatrix}_{(U^*, w^*)}$$Dove $(U^*, w^*)$ è il punto fisso
L’analisi degli **autovalori della Jacobiana** permette di stabilire se il punto è stabile (autovalori con parte reale negativa) o instabile (almeno un autovalore con parte reale positiva).
### Risposta del modello a un input impulsivo
Nella prima parte dell'analisi, abbiamo considerato la situazione in cui il sistema riceve un **input di tipo impulsivo** (pulse input). 
Quando viene applicato un impulso:
- Possiamo sempre utilizzare la **nullcline standard** calcolata per $I = 0$, cioè per assenza di stimolo costante. 
- L'effetto dell'impulso non è quello di modificare la nullcline, ma di cambiare il **punto di partenza** sulla traiettoria dinamica. 
In particolare
- Un impulso **debole** corrisponde a uno spostamento limitato lungo l'asse orizzontale delle variabili $U$
- Un impulso **più forte** determina invece uno spostamento più marcato
- Variando l'ampiezza dell'impulso, otteniamo una gamma di possibili traiettorie intermedie. 
Il sistema, tuttavia, possiede un **punto fisso stabile**: dopo una deviazione più o meno ampia (a seconda dell'ampiezza dell'impulso), la dinamica ritorna sempre verso il punto di equilibrio. 
#### Risposta del modello a un input costante
Un secondo scenario riguarda l'applicazione di una **corrente costante**. 
- In questo caso, la **nullcline di $U$** viene modificata: non cambia forma, ma viene **traslata verticalmente verso l'alto**. 
- La nullcline di $w$, invece, resta invariata. 
Formalmente, se il sistema ha la struttura: $$\dot{U} = f(U) - w + I, \quad \dot{w} = g(U, w)$$Allora l'effetto del termine costante $I$ è quello di alzare la curva definita da $\dot{U} = 0$. 
#### Perdita di stabilità del punto fisso
Dall'analisi di stabilità locale sappiamo che:
- Per valori bassi della corrente, il punto di intersezione delle due nullcline rimane **stabile**. 
- Aumentando la corrente costante, la nullcline di $U$ continua a spostarsi verso l'alto, fino a un punto in cui il **punto fisso perde stabilità**. 
Questo non avviene esattamente quando la nullcline diventa orizzontale, ma un po' più avanti, e dipende dalla scelta dei parametri (come la costante di tempo e altre proprietà del modello). 
Quando il punto fisso diventa instabile:
- La traiettoria non ritorna più all'equilibrio
- Il sistema viene "spinto via" dal punto fisso e inizia a generare un **moto ciclico**. 
#### Costruzione grafica della dinamica
Per comprendere meglio, possiamo rappresentare la situazione nel piano di fase $(U, w)$: 
1. La nullcline di $w$ rimane invariata. 
2. La nullcline di $U$ è traslata verso l'alto, con lo stesso minimo e massimo, ma più in alto rispetto al caso iniziale. 
3. Gli **assi delle frecce di flusso** ci permettono di capire l'andamento:
	1. Sulla nullcline di $w$, le frecce sono **verticali** (verso il basso o verso l'alto, a seconda della posizione)
	2. Sulla nullcline di $U$, le frecce sono **orizzontali**, invertendo direzione in prossimità dei punti di curvatura. 
Quando il punto fisso è instabile, partire da una condizione iniziale qualsiasi porta a un flusso che si allontana dall'equilibrio e inizia a descrivere un ciclo chiuso, cioè una traiettoria periodica. 
#### Comparsa delle oscillazioni
Dopo la perdita di stabilità, il sistema entra in una **dinamica oscillatoria autonoma**:
- Una volta avviato il ciclo, le traiettorie non si arrestano ma continuano a ripetersi indefinitamente. 
- Nel tempo, osservando la variabile di membrana $U(t)$, si vedono comparire oscillazioni con le diverse fasi già descritte:
	- **Fase A**: salita rapida del potenziale di membrana. 
	- **Fase B**: plateau temporaneo in cui il potenziale varia poco
	- **Fase C**: discesa del potenziale
	- **Fase D**: undershoot e ritorno verso la condizione di riposo. 
In altre parole, l'applicazione di una corrente cosatnte sopra una certa soglia trasforma il sistema da uno stato stabile (potenziale stazionario) a un **regime oscillatorio stabile**, corrispondente alla ripetuta generazione di **potenziali d'azione**. 
#### Repetitive firing e cicli limite
Dopo aver osservato la dinamica del sistema, notiamo che la traiettoria del potenziale di membrana non si ferma: diminuisce leggermente, poi cade rapidamente, quindi entra in una fase di crescita lenta (fase D) e infine ritorna al punto di partenza (fase A). Questo processo si ripete ciclicamente, dando luogo a un **firing ripetitivo**. 
Dal punto di vista matematico, questo comportamento corrisponde a un **ciclo limite**: una traiettoria chiusa nello spazio delle fasi che il sistema percorre indefinitamente. 
##### Come riconoscere un ciclo limite
Un dubbio naturale è: come possiamo essere sicuri che si tratti di un ciclo limite e non di una divergenza verso l'infinito?
In realtà, sapere soltanto che un punto fisso è instabile non basta: il sistema potrebbe, in principio, divergere indefinitamente. 
Tuttavia, esiste un teorema molto utile
- Se è possibile costruire una **regione delimitata (bounding box)** all’interno del piano delle fasi, tale che **lungo i bordi di questa regione tutte le frecce del campo vettoriale puntino verso l’interno**,
- e se all’interno di questa regione è presente un **unico punto fisso instabile**,
allora il sistema non può divergere all’infinito, non può fermarsi (perché fermarsi significherebbe avere un punto fisso stabile, che per ipotesi non c’è), né può attraversare se stesso (perché in ogni punto del piano esiste un’unica direzione di flusso).
La conseguenza inevitabile è che il sistema deve continuare a girare attorno al punto fisso instabile, ossia deve formare un **ciclo limite**.
###### Validità del risultato: 2D vs dimensioni superiori
Questo ragionamento vale rigorosamente nei **sistemi bidimensionali**.  
In dimensioni maggiori (3D, 4D, …), la situazione diventa più complessa:
- in tre dimensioni, ad esempio, possono esistere traiettorie intricate che si avvolgono, si disperdono e si ricompattano, dando luogo a dinamiche irregolari e non periodiche, chiamate **caos deterministico**.
- Per questo motivo, il teorema che garantisce l’esistenza di un ciclo limite in presenza di un unico punto fisso instabile e di una bounding box vale solo in due dimensioni.
##### Relazione con l'attività neuronale
Tradotto in termini neuroscientifici:
- Un **ciclo limite** corrisponde a una condizione di **firing ripetitivo del neurone**.
- Se il sistema si trova in una condizione di stabilità, il potenziale resta fermo sul punto fisso (nessuna scarica).
- Se invece il punto fisso perde stabilità, il sistema non può fermarsi e non può divergere: deve oscillare, ossia il neurone entra in uno stato di scariche regolari.
#### Effetto di più punti fissi
Se all’interno della bounding box sono presenti due punti fissi
- se **entrambi sono instabili**, il ciclo limite è ancora possibile;
- se invece uno è instabile e l’altro stabile, allora la traiettoria può partire dall’instabile e convergere verso lo stabile: in questo caso non avremmo più un ciclo limite, ma un comportamento transitorio verso l’equilibrio stabile.
#### Transizione verso il firing ripetitivo
Consideriamo ora l'effetto di una **corrente costante** $I_{0}$:
- Per valori bassi di $I_{0}$, il sistema si trova su un punto fisso stabile: nessun firing.
- Aumentando $I_{0}$, il punto fisso resta stabile fino a una soglia critica
- Superata tale soglia, il punto fisso diventa instabile e compare un ciclo limite: il neurone entra in firing ripetitivo. 
Questo significa che il comportamento è **bistabile**:
- O il sistema resta fermo (punto fisso stabile)
- Oppure oscilla indefinitamente (ciclo limite)
##### Frequenza di scarica e tipo di biforcazione
Una volta che il ciclo limite compare, la scarica del neurone ha una certa **frequenza di ripetizione**. 
Se indichiamo con $T$ il **periodo** di un ciclo, la frequenza è: $$f = \frac{1}{T}$$
Il grafico che rappresenta la frequenza in funzione della corrente costante $I_{0}$ mostra:
- per valori bassi di $I_{0}$, la frequenza è nulla (il neurone non scarica)
- superata la soglia, la frequenza salta a un valore finito e cresce con $I_{0}$
Questa transizione caratterizza un comportamento noto come **Tipo II**, in cui la frequenza di firing non cresce gradualmente da zero, ma compare bruscamente a un valore positivo non nullo.
#### Riduzione dei modelli e semplicità delle funzioni
Quando osserviamo un potenziale d'azione generato da un modello semplificato, possiamo notare che la risposta (il voltaggio) può sempre avvenire nello stesso intervallo temporale, ma con un'**ampiezza che progressivamente si riduce**. Questo rappresenta uno scenario possibile.  
Come si può passare però dalla funzione generale, derivata inizialmente, a questa rappresentazione semplificata. 
La risposta è che non si tratta di una deduzione diretta: non si deriva questa funzione dal modello completo di Hodgkin-Huxley, ma si sceglie deliberatamente una funzione più semplice, utile per costruire grafici comprensibili e intuitivi. 
## Modello di Morris-Lecar
Un esempio importante è il **modello di Morris-Lecar**, una variante semplificata ma più vicina al comportamento biologico del modello di Hodgkin-Huxley.
La differenza principale sta nella forma della funzione associata alla variabile di recupero $w$.
- Nei modelli precedenti, la **w-nullcline** (curva definita da $\frac{dw}{dt} = 0$) era una linea retta.
- Nel Morris-Lecar, invece, la funzione è più complessa e assume la forma: $$\frac{dw}{dt} = \frac{1}{2}\left[ 1 + \tanh\left( \frac{u - \theta}{d} \right) \right]$$
Dove $\theta$ e $d$ sono parametri che regolano la soglia e la pendenza della curva. 
La funzione per $u$ è anch'essa più articolata rispetto a FitzHugh-Nagumo, ma mantiene una struttura simile: $$\frac{du}{dt} = f(u, w)$$con $f(u, w)$ che ha un andamento non lineare, capace di generare nullcline di forma cubica (che salgono, scendono e risalgono).
### Configurazione delle nullcline e punti fissi
Tracciando il piano di fase:
- L'asse orizzontale rappresenta $u$ (potenziale di membrana)
- L'asse verticale rappresenta $w$ (variabile di recupero)
La **w-nullcline** assume una forma sigmoide (a "S schiacciata"), mentre la **u-nullcline** ha l'andamento a "N rovesciata" tipico dei modelli di eccitabilità
Questa configurazione porta a **tre punti di intersezione** tra le due curve, che corrispondono a tre **punti fissi** del sistema dinamico.
L'analisi qualitativa mostra:
- Un punto fisso **stabile** (attrattore), verso cui il sistema converge
- Un punto fisso di tipo **sella**: stabile in una direzione ma instabile nell'altra.
- Un punto fisso **instabile**, analogo a qello osservato in FitzHugh-Nagumo. 
#### Analisi della stabilità locale
Per chiarire il comportamento del sistema, si considera la direzione del campo vettoriale:
- Lungo la **w-nullcline**, i vettori sono verticali (verso il basso in alcuni tratti, verso l'alto in altri)
- Lungo la **u-nullcline**, i vettori sono orizzontali, invertendo la direzione a seconda della posizione relativa al punto fisso.
Questo permette di identificarne la natura dei punti fissi:
- Il primo è **stabile**
- Il secondo è una **sella**
- Il terzo è **instabile**, poiché la pendenza relativa delle nullcline è tale da respingere le traiettorie. 
#### Effetto di uno stimolo a impulso
Consideriamo ora cosa accade quando applichiamo un **breve impulso di corrente**
- Un piccolo impulso causa un salto del potenziale $u$, rappresentato come $\Delta u$.
  In questo caso, il sistema viene solo spostato temporaneamente, ma tende poi a ritornare verso il punto fisso stabile. 
- Se invece l'impulso è più grande (ad esempio, il doppio del precedente), il punto iniziale della traiettoria si colloca in una regione diversa del piano delle fasi. 
  In quest caso, la dinamica porta il sistema a seguire un percorso più complesso:
	- La traiettoria si muove orizzontalmente
	- Attraversa verticalmente la w-nullcline
	- Risale lungo la direzione del flusso
	- Si piega e comincia a girare attorno all'instabilità
Il modello di Morris-Lecar mostra quindi come, a seconda dell'intensità dello stimolo, un neurone possa:
- Tornare rapidamente al punto di equilibrio
- Oppure superare una soglia e innescare una dinamica complessa, che corrisponde all'inizio di potenziali d'azione. 
#### Traiettorie e punti di partenza nel piano delle fasi
Consideriamo una traiettoria che parte molto vicina a una direzione orizzontale. In questo caso, il sistema inizialmente si muove quasi orizzontalmente, poi si piega verso il basso, raggiunge un nuovo punto e prosegue lungo una dinamica che ricorda quella già osservata: la variabile $u$ (voltaggio) sale, poi scende, e infine si stabilizza avvicinandosi all'equilibrio. 
La differenza rispetto al modello di FitzHugh-Nagumo emerge quando riduciamo progressivamente l'**ampiezza dell'impulso di corrente**. Una riduzione dell'impulso significa che il punto di partenza della traiettoria si trova più vicino al punto fisso, ma sempre all'interno della stessa struttura dinamica. 
Possiamo quindi identificare diversi punti iniziali:
- **Primo punto di partenza**: produce un'escursione completa
- **Secondo punto di partenza**: leggermente anticipato, ma con la stessa forma di risposta
- **Terzo e quarto punto di partenza**: anch'essi generano lo stesso tipo di risposta, ma il quarto punto si trova molto vicino al punto sella.
#### Dinamica vicino al punto sella
Il **quarto punto di partenza** è particolarmente interessante: essendo vicino a un **punto fisso di tipo sella**, le frecce del campo vettoriale (che rappresentano la velocità del sistema) diventano molto piccole. Questo significa che il sistema evolve molto lentamente. 
- In questa condizione, il cambiamento principale riguarda il voltaggio $u$, che cresce con estrema lentezza.
- Una volta superata una certa soglia (a un livello più alto di $u$), il sistema riprende la traiettoria standard: salita rapida, discesa, e ritorno verso l'equilibrio. 
Questo spiega perché, riducendo l'ampiezza del segnale di ingresso, l'uscita non cambia in ampiezza, ma compare con un **ritardo crescente**
#### Tipi di comportamento con input impulsivi
In generale, esistono due possibili scenari per input a impulsi:
1. **Riduzione proporzionale della risposta**:  
    Se l’impulso diminuisce, anche la risposta (ampiezza del potenziale) si riduce. Questo è ciò che si osserva, ad esempio, nel modello di FitzHugh–Nagumo.
2. **Ritardo nella risposta, con ampiezza invariata**:  
    Se l’impulso diminuisce, l’ampiezza dell’uscita rimane costante, ma la scarica avviene sempre più tardi. Questo accade perché il sistema parte vicino a un punto sella e la dinamica iniziale è molto lenta.
Questo secondo comportamento è definito **tipo 1**.
#### Estensione al caso di corrente costante
Un discorso analogo vale anche quando l’ingresso non è un impulso, ma una **corrente costante**.
L’effetto di un input costante è quello di spostare la **u-nullcline** verticalmente verso l’alto. A un certo punto, le due nullcline non si intersecano più: ciò modifica la stabilità del sistema e lo porta a un regime oscillatorio.
In questo regime, la **frequenza delle oscillazioni** in funzione della corrente costante parte da zero: $$f(I) \to 0 \quad \text{quando} \quad I \to I^+$$
Dove $I_{c}$ è il valore critico della corrente oltre il quale il punto fisso diventa instabile e si forma un ciclo limite.
##### Dalla riduzione di Hodgkin-Huxley ai modelli bidimensionali
Il percorso di oggi parte dal **modello di Hodgkin–Huxley**, che descrive la dinamica di membrana in quattro dimensioni. Riducendo il modello a due dimensioni, si rende possibile uno studio qualitativo nel piano delle fasi.
Tuttavia, non si utilizza sempre la forma esatta del modello ridotto, ma spesso versioni più semplici, che permettono di capire i meccanismi fondamentali.
- Nel **modello di FitzHugh–Nagumo**, la relazione frequenza–corrente presenta un salto netto (comportamento **tipo 2**).
- Nel **modello di Morris–Lecar**, invece, la transizione è continua: la frequenza cresce dolcemente a partire da zero (comportamento **tipo 1**).