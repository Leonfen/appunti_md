# Introduzione ai fluidi e alle loro proprietà
## Definizione di fluido
In questa trattazione ci concentreremo principalmente sui fluidi, fatta eccezione per i casi in cui si considerano interfacce con materiali porosi. Quando parliamo di fluidi, ci riferiamo a una fase della materia che può essere liquida o gassosa, escludendo quindi la fase solida.
La differenza principale tra solidi, liquidi e gas risiede nella loro capacità di adattarsi al volume e alla forma del contenitore in cui si trovano. I solidi mantengono una forma e un volume propri, i liquidi mantengono un volume definito ma assumono la forma del contenitore, mentre i gas occupano interamente il volume disponibile e si disperdono se non confinati.
Un'altra differenza significativa tra liquidi e gas è la mobilità delle loro molecole. Nei gas, le molecole si muovono molto più liberamente rispetto ai liquidi, e questa maggiore mobilità si traduce in una maggiore distanza media tra le particelle. Questo fenomeno è legato alle forze di coesione tra le molecole, che risultano molto più deboli nei gas rispetto ai liquidi.
## Comportamento meccanico dei solidi e dei fluidi

Se si applica una forza su un solido o su un liquido, entrambi si oppongono a questa sollecitazione, ma lo fanno in modi diversi. Un solido, infatti, si deforma fino a un certo limite oltre il quale non può più cambiare forma, mentre un liquido continua a deformarsi indefinitamente sotto l'azione della forza applicata.
Nei solidi, la resistenza alla deformazione dipende dal tipo di materiale e dalle sue proprietà elastiche. Nei liquidi, invece, la risposta alla forza esterna dipende dalla velocità con cui viene applicata la deformazione. Questo concetto porta alla definizione di un parametro adimensionale chiamato **numero di Deborah**, che misura la resistenza opposta da un fluido a una sollecitazione meccanica.
### Il numero di Deborah e la risposta dei fluidi alle sollecitazioni
Il numero di Deborah ($De$) si definisce come il rapporto tra due tempi caratteristici: $$De = \frac {t_r}{t_a}$$Dove:
- $t_r$ è il tempo di risposta del materiale alla sollecitazione
- $t_a$ è il tempo di applicazione della sollecitazione.
Se il tempo di risposta del materiale è molto inferiore al tempo di sollecitazione ($De \ll 1$), il materiale si comporta come un fluido, rispondendo in modo continuo alla sollecitazione 
Un esempio pratico di questo principio si può osservare negli sport acquatici. Se una persona entra in acqua lentamente, il fluido non oppone una resistenza significativa. Tuttavia, se qualcuno cade in acqua ad alta velocità, come accade nei casi di atleti che praticano sci d'acqua a velocità elevate, l'impatto con la superficie può risultare simile a quello con un corpo solido. Questo accade perché il tempo di risposta dell'acqua è maggiore rispetto al tempo di impatto, impedendo al fluido di deformarsi rapidamente per assorbire l'urto.
### Caratteristiche distintive dei fluidi
Un aspetto fondamentale dei fluidi è che essi rispondono alle sollecitazioni in modo proporzionale alla velocità di deformazione. Questo comportamento li distingue nettamente dai solidi, che invece rispondono in base alla quantità di deformazione accumulata.
Inoltre, i fluidi continuano a deformarsi sotto l'azione di una sollecitazione costante, a differenza dei solidi che raggiungono una configurazione di equilibrio dopo una certa deformazione.
## Modello del mezzo continuo: validità e limiti

Nel trattare i fenomeni di trasporto nei fluidi e nei solidi, li considereremo come **mezzi continui**, ovvero sistemi descritti come se fossero omogenei in ogni loro punto. Questo approccio implica che la materia venga trattata come un continuum uniforme, ignorando la sua struttura molecolare.
Sebbene nella realtà ogni materiale sia composto da atomi e molecole separate da spazi vuoti, il modello del mezzo continuo semplifica l'analisi e permette di descrivere il comportamento macroscopico dei fluidi attraverso equazioni matematiche più gestibili.
### Descrizione continua vs. discreta
Nella realtà, i materiali non sono omogenei su scala microscopica: in alcuni punti troviamo molecole di un certo tipo, in altri punti molecole di un altro tipo. Tuttavia, l'approccio del **mezzo continuo** ci permette di descrivere i fenomeni fisici utilizzando funzioni continue e gli strumenti matematici del calcolo differenziale.
La questione fondamentale è: **quanto è approssimata questa descrizione?** E in quali condizioni possiamo considerarla una rappresentazione realistica del comportamento dei fluidi? La validità di questo approccio dipende dal **rapporto tra la scala della nostra descrizione e la struttura discreta della materia**.
### Le equazioni di bilancio e il volume di controllo
Per descrivere i fenomeni di trasporto nei fluidi, formuliamo delle equazioni di bilancio. Queste equazioni vengono scritte dopo aver identificato un **volume di controllo**, che può essere:
- **Finito**, utilizzato per descrizioni macroscopiche;
- **Infinitesimale**, utilizzato per analisi differenziali e descrizioni locali.
Il volume di controllo è generalmente indicato con $\Delta V$ se è un volume finito, mentre per un volume infinitesimo si utilizza il simbolo $dV$. La scelta della dimensione di questo volume è fondamentale per poter applicare il modello del mezzo continuo in modo rigoroso.
#### Quanto deve essere piccolo il volume di controllo?

Affinché il modello del mezzo continuo sia valido, il volume di controllo scelto deve essere sufficientemente grande da includere un **numero statisticamente significativo di molecole**. Se il numero di molecole fosse troppo basso, le fluttuazioni microscopiche renderebbero la descrizione continua poco rappresentativa.
Quindi, la domanda centrale diventa: **quanto deve essere piccolo il volume di controllo affinché possiamo considerare il fluido un mezzo continuo?**
La risposta dipende dal **movimento molecolare** e dalle **dimensioni caratteristiche delle interazioni tra le molecole**. Ogni sistema, liquido o gassoso, è caratterizzato da due lunghezze fondamentali:
1. **Distanza intermolecolare media** ($R$): la distanza tipica tra i centri delle molecole.
2. **Cammino libero medio** ($\lambda$): la distanza media percorsa da una molecola prima di subire una collisione con un'altra molecola.
#### Scelta della lunghezza caratteristica nei liquidi e nei gas
A seconda dello stato di aggregazione della materia, una di queste due grandezze sarà più rappresentativa:
- Nei **liquidi**, le molecole sono vicine tra loro e interagiscono fortemente. La grandezza più rilevante è quindi la **distanza intermolecolare $R$**.
- Nei **gas**, le interazioni sono più deboli e le molecole percorrono distanze maggiori prima di collidere. In questo caso, il parametro più importante è il **cammino libero medio $\lambda$**.
#### Condizione per l'applicabilità del mezzo continuo
Affinché il fluido possa essere considerato un continuo, il **volume di controllo** deve essere molto più grande della lunghezza caratteristica dominante del sistema: $$V_{\text{controllo}} \gg R \quad \text{per i liquidi}$$ $$V_{\text{controllo}} \gg \lambda \quad \text{per i gas}$$Se questa condizione è soddisfatta, possiamo trascurare i dettagli microscopici e descrivere il fluido come se fosse uniformemente distribuito nello spazio.
##### Ordini di grandezza e considerazioni finali
Nei liquidi, la distanza intermolecolare è dell'ordine di **nanometri** ($10^{-9}$ m), mentre nei gas il cammino libero medio può variare da pochi nanometri fino a **micrometri** ($10^-6$ m), a seconda delle condizioni di temperatura e pressione.
L'approccio del mezzo continuo funziona bene **quando il volume di controllo è sufficientemente grande rispetto a queste grandezze caratteristiche**, garantendo che le proprietà macroscopiche misurate siano rappresentative del comportamento collettivo delle molecole.
### Validità del modello del mezzo continuo e considerazioni sulle proprietà dei fluidi
#### Lunghezze caratteristiche e applicabilità del modello continuo
Per poter trattare un fluido come un mezzo continuo, la dimensione dei volumi di controllo deve essere molto più grande delle lunghezze caratteristiche delle interazioni molecolari. Nel caso dei liquidi, ad esempio, per acqua e fluidi organici si stima che la distanza intermolecolare media sia di circa **0,4 nanometri**.
Affinché il modello continuo sia valido, la dimensione del volume di controllo deve essere almeno un ordine di grandezza superiore a questa lunghezza caratteristica. In altre parole, deve essere almeno **10 volte maggiore**, quindi superiore a **4 nanometri**.
Nel caso dei gas, la lunghezza caratteristica più rilevante è il **cammino libero medio** ($\lambda$), ossia la distanza media che una molecola percorre tra due collisioni successive. Questo valore dipende dalla temperatura, dalla pressione e dalla dimensione delle molecole. Per un gas a temperatura ambiente ($25°C$) e pressione atmosferica ($1 \text{ atm}$), il cammino libero medio è stimato intorno a 0.1 **micrometri** (100 nanometri)
Poiché la dimensione del volume di controllo deve essere almeno **dieci volte maggiore** del cammino libero medio per garantire l’applicabilità del modello continuo, ne deriva che nel caso dei gas i volumi di controllo devono avere una lunghezza caratteristica **maggiore di 1 micrometro**.
#### Validità dell'approccio continuo nei sistemi biologici

Nella maggior parte delle applicazioni ingegneristiche e biologiche, le scale di riferimento sono superiori ai limiti stabiliti sopra. Infatti, i sistemi con cui lavoriamo più frequentemente hanno dimensioni caratteristiche **nell’ordine dei micrometri o superiori**, come nel caso delle cellule. Ciò rende generalmente valida l’assunzione di **mezzo continuo** nella descrizione dei fenomeni di trasporto.
Tuttavia, se si applica la meccanica del continuo a sistemi più piccoli, si introduce un’approssimazione che può portare a errori significativi. È quindi fondamentale essere consapevoli delle limitazioni di questo modello e valutare caso per caso la sua applicabilità.
#### Dinamica dei fluidi nei condotti: effetto no-slip
Quando un fluido scorre all’interno di un tubo, si verifica un fenomeno noto come **condizione di no-slip**:
- Le particelle di fluido **immediatamente a contatto con la parete** del tubo aderiscono alla superficie e sono **ferme** rispetto a essa.
- Le particelle **al centro del condotto**, se il diametro è sufficientemente grande, risentono meno della presenza della parete e si muovono con la velocità massima.
- Le particelle di fluido **intermedie** assumono velocità determinate dall’equilibrio tra la resistenza della parete e l'effetto di trascinamento dovuto allo strato fluido in movimento.
Questa distribuzione della velocità all’interno del fluido dipende dalle proprietà del fluido stesso e in particolare da una **proprietà di trasporto** che analizzeremo in seguito: la **viscosità**.
Un caso particolare si verifica con materiali idrofobici. Ad esempio, **se l’acqua scorre all’interno di un tubo di teflon**, la condizione di no-slip può non essere valida, poiché l’acqua tende a non aderire alla superficie. Tuttavia, nella maggior parte dei casi, si assume che il fluido aderisca alle pareti del condotto.
#### Fluidi ideali e fluidi reali

Per semplificare lo studio della fluidodinamica, si introduce il concetto di **fluido ideale**, un modello teorico che presenta le seguenti caratteristiche:
- Non oppone resistenza al moto (viscosità nulla).
- Non presenta tensione superficiale.
- Non disperde energia durante il movimento.
Ovviamente, **i fluidi ideali non esistono nella realtà**, ma rappresentano un'utile approssimazione per comprendere i principi fondamentali del moto dei fluidi.
I **fluidi reali**, invece, sono quelli che incontriamo nella pratica e sono caratterizzati da:
- **Viscosità**, che introduce una resistenza al movimento e influenza la distribuzione della velocità nel fluido.
- **Tensione superficiale**, che dipende dalle forze di coesione tra le molecole del fluido e dall’interazione con l’ambiente circostante.
L’analisi dei fluidi reali tiene conto di questi effetti e introduce apposite equazioni per descriverne il comportamento in maniera più accurata.
### Comprimibilità, regimi di flusso e deformazioni nei fluidi
#### Comprimibilità dei fluidi
I fluidi possono essere classificati in **comprimibili** e **incomprimibili** a seconda della loro capacità di variare il volume in risposta a variazioni di pressione. In generale:
- I **liquidi** sono considerati **incomprimibili** perché le loro molecole sono molto vicine tra loro e le variazioni di volume dovute alla pressione sono trascurabili.
- I **gas**, invece, sono **comprimibili**, poiché la distanza tra le molecole è molto maggiore e il loro volume può variare sensibilmente con la pressione.
#### Il caso dell'acqua e del teflon: implicazioni sul regime di flusso
Un caso particolare riguarda l’acqua a contatto con superfici idrofobiche come il **teflon**. Normalmente, nei fluidi a contatto con una parete solida si assume la **condizione di no-slip**, ovvero che il fluido aderisca alla superficie e abbia velocità nulla rispetto ad essa. Tuttavia, nel caso del teflon, l’acqua tende a non aderire perfettamente, alterando il profilo di velocità.
Se la superficie fosse perfettamente pulita e priva di contaminanti, il flusso potrebbe avvicinarsi a un **regime turbolento** piuttosto che laminare. Tuttavia, nella pratica, le superfici dei condotti possono essere contaminate da residui di grasso o altre sostanze che modificano le condizioni al contorno.
Questa proprietà viene sfruttata in alcune applicazioni industriali per **ridurre le perdite di carico** nei condotti. Tuttavia, è importante notare che le **perdite di carico totali** non dipendono solo dall’attrito tra fluido e pareti, ma anche da altri fattori come:
- **Perdite concentrate**, che dipendono da brusche variazioni di sezione o ostacoli nel flusso.
- **Effetti inerziali**, legati alla quantità di moto del fluido.
#### Deformazione nei fluidi: concetti base

Per analizzare la risposta meccanica di un fluido a una sollecitazione, consideriamo un **elemento di fluido** di forma parallelepipeda, con dimensioni $\Delta x, \Delta y, \Delta z$ lungo gli assi coordinati.
Un modo semplice per generare una deformazione nel fluido è applicare una forza tangenziale su una superficie, ad esempio facendo scorrere una lastra sopra il fluido. A causa della viscosità, il fluido **adiacente alla lastra si muove con la stessa velocità della lastra**, mentre il fluido più lontano rimane quasi fermo.
Se osserviamo un punto del fluido all'interno di questo parallelepipedo, vediamo che si **sposta di una distanza** $x$ rispetto a un punto sottostante rimasto fermo. Questo spostamento provoca una **deformazione tangenziale** nel fluido, che può essere misrata tramite un angolo $\phi$  , definito come l'inclinazione del lato deformato del parallelelpipedo.
##### Definizione della deformazione e della velocità di deformazione
L'angolo $\phi$ può essere stimato come il rapporto tra lo spostamento orizzontale $x$ e la distanza $y$ dal punto fermo: $$\phi \approx \frac x y$$Poiché l'angolo è piccolo, possiamo approssimarlo senza ricorrere a funzioni trigonometriche. 
Tuttavia, nei fluidi la **grandezza più significativa non è la deformazione in sé, ma la velocità con cui essa avviene**. Per ottenere la **velocità di deformazione**, dobbiamo calcolare la variazione dell'angolo $\phi$ nel tempo: $$\dot \phi = \frac {d \phi}{dt} = \frac 1 y \frac{dx}{dt}$$Questa quantità rappresenta la **velocità di deformazione angolare** ed è un parametro fondamentale nella descrizione del comportamento viscoso dei fluidi.
#### Relazione tra sforzo di taglio e velocità di deformazione
Nei fluidi reali, la resistenza alla deformazione è proporzionale alla velocità con cui essa avviene. Questo porta alla definizione della **legge di Newton per i fluidi viscosi**, che esprime la relazione tra lo **sforzo di taglio** $\tau$ e la **velocità di deformazione**: $$\tau = \mu \dot \phi$$Dove:
- $\tau$ è lo **sforzo di taglio** (forza per unità di area).
- $\mu$ è la **viscosità dinamica** del fluido.
- $\dot \phi$ è la **velocità di deformazione angolare**
Questa relazione è valida per i **fluidi newtoniani**, ovvero quelli in cui la viscosità $\mu$ rimane costante indipendentemente dalla velocità di deformazione.
### Gradiente di velocità e derivate parziali nei fluidi
#### Perchè usare l'angolo di deformazione $\phi$ e non lo spostamento $x$
Nella descrizione della deformazione nei fluidi, conviene riferirsi all'**angolo di deformazione** $\phi$ piuttosto che allo spostamento $x$. Questo perchè:
- Lo spostamento $x$ **dipende dalla distanza dal fondo del fluido**
- L'angolo $\phi$, invece, è lo **stesso per tutti i punti del fluido** nella stessa condizione.
Conoscendo $\phi$, possiamo sempre ricavare la deformazione lungo uno degli assi coordinati e determinare la **velocità di deformazione**, che si definisce come la deformazione divisa per il tempo necessario a raggiungere il nuovo stato.
#### Definizione della velocità di deformazione
Se consideriamo un fluido in moto, possiamo esprimere la velocità di deformazione come: $$\frac x y$$Poiché la velocità di deformazione dipende anche dal tempo impiegato per raggiungere questa nuova configurazione, possiamo riscriverla come: $$\frac x t \cdot \frac 1 y$$Dove
- $x/t$ rappresenta la **velocità del fluido lungo l'asse $x$**
- $1/y$ rappresenta **l'inverso della distanza dal fondo**
Questa grandezza misura la variazione della velocità lungo la direzione $y$, ossia **il gradiente di velocità**.
#### Gradiente di velocità e derivata parziale
Il gradiente di velocità si esprime matematicamente come la derivata parziale della velocità $u$ rispetto la coordinata $y$: $$\frac{\partial u}{\partial y}$$Questa quantità rappresenta **quanto la velocità varia lungo la direzione $y$.**
Analogamente, se il fluido presenta variazioni di velocità lungo le altre direzioni, possiamo definire le derivate parziali della velocità rispetto a $x$ e $z$: $$\frac{\partial u}{\partial x}, \quad \frac{\partial u}{\partial z}$$
##### Derivata parziale vs. differenze finite
Quando si studiano variazioni di grandezze fisiche, si possono usare due tipi di operatori: 
- **Delta** ($\Delta$), che indica una variazione **finita** di una grandezza su un intervallo definito
- **Derivata** ($d$ o $\partial$), che misura la variazione **infinitesima** della grandezza.
Ad esempio, la variazione della velocità su una distanza finita può essere espressa come: $$\Delta u = \frac {\Delta u}{\Delta y}$$Mentre, se consideriamo variazioni infinitesime, utilizziamo la derivata parziale: $$\frac{\partial u}{\partial y}$$L’uso della derivata parziale indica che la velocità varia in funzione **di più variabili contemporaneamente** (ad esempio, posizione e tempo), mentre una derivata totale ($d$) si usa quando la grandezza varia solo rispetto a una singola variabile indipendente.
#### Sistemi di riferimento e coordinate
Nel descrivere i fenomeni fluidodinamici, possiamo scegliere diversi sistemi di coordinate:
1. **Coordinate cartesiane** ($x,y,z$), più intuitive per descrivere flussi in canali o geometrie rettangolari.
2. **Coordinate cilindriche** ($r, \theta, z$), utili per flussi in tubi o condotti circolari.
3. **Coordinate sferiche**, adatte per flussi intorno a sfere o corpi simmetrici.
Nel nostro caso, useremo prevalentemente coordinate **cartesiane o cilindriche**, con particolare attenzione ai sistemi **monodimensionali**, dove il moto viene analizzato lungo una singola direzione dominante.
#### Sforzo di taglio, gradiente di velocità e viscosità nei fluidi
##### Relazione tra sforzo di taglio e gradiente di velocità
Lo **sforzo di taglio** ($\tau$) è la componente parallela di una forza applicata su una superficie fluida. Questo valore è direttamente proporzionale al **gradiente di velocità**, ovvero alla variazione della velocità lungo una certa direzione.
Se rappresentiamo in un **diagramma** il gradiente di velocità in funzione dello sforzo di taglio, osserviamo che per fluidi come l’acqua, la relazione è **lineare**. Questo significa che il fluido risponde in maniera proporzionale alla sollecitazione applicata.
La costante di proporzionalità tra sforzo di taglio e gradiente di velocità rappresenta la **resistenza del fluido alla deformazione**. Maggiore è questa resistenza, maggiore sarà la forza necessaria per ottenere una certa variazione di velocità nel fluido.
##### Definizione di fluido newtoniano

Un fluido che segue una relazione lineare tra **sforzo di taglio** e **gradiente di velocità** è detto **fluido newtoniano**. L’equazione che lo descrive è: $$\tau = \mu \frac{\partial u}{\partial y}$$Dove:
- $\tau$ è lo sforzo di taglio ($N/m^2$)
- $\mu$ è la **viscosità dinamica** ($Pa \cdot s$)
- $\frac{\partial u}{\partial y}$ è il **gradiente di velocità** lungo la direzione y.
L’acqua è un fluido newtoniano, così come molti altri liquidi di uso comune. Tuttavia, esistono fluidi **non newtoniani** per i quali questa relazione non è lineare.
##### Viscosità e trasporto di quantità di moto
La **viscosità** è una **proprietà di trasporto** che misura la capacità di un fluido di **trasferire quantità di moto** tra strati a velocità diverse. In altre parole, è la proprietà che determina la resistenza del fluido alla deformazione.
Nei fluidi viscosi, la quantità di moto viene trasferita dagli strati che si muovono più velocemente a quelli più lenti. Questo effetto è responsabile della **trasmissione dell'energia meccanica** all'interno del fluido.
Se il profilo di velocità nel fluido è **lineare**, il gradiente di velocità è costante lungo la direzione della deformazione. Se invece il profilo è **parabolico**, il gradiente di velocità varia punto per punto e si calcola come **derivata della velocità rispetto alla posizione**.
##### Interpretazione geometrica del gradiente di velocità
Il **gradiente di velocità** è matematicamente espresso come **derivata parziale** della velocità rispetto alla coordinata spaziale: $$\frac{\partial u}{\partial y}$$Geometricamente, questa derivata rappresenta il **coefficiente angolare della tangente** al profilo di velocità in un dato punto.
Se il profilo di velocità è una retta, la derivata è costante. Se invece il profilo è curvo (ad esempio parabolico), la derivata cambia da punto a punto, indicando che il gradiente di velocità non è uniforme.
##### Dimensioni della velocità
Per determinare le **dimensioni fisiche** della viscosità, partiamo dall’equazione costitutiva dei fluidi newtoniani: $$\tau = \mu \frac{\partial u}{\partial y}$$Poiché lo **sforzo di taglio** $\tau$ ha le stesse dimensioni della **pressione** ($N/m^2$ o $Pa$), e il **gradiente di velocità** ha dimensioni $s^{-1}$, possiamo ricavare da questo le dimensioni della viscosità: $$\mu = \frac{\tau}{\frac{\partial u}{\partial y}} = \frac{N/m^2}{s^{-1}} = Pa \cdot s$$
### Viscosità, temperatura e fluidi non newtoniani
#### Relazione tra sforzo di taglio e gradiente di velocità
Abbiamo visto che il **gradiente di velocità** rappresenta la variazione della velocità nello spazio. Essendo la velocità una grandezza con dimensioni **lunghezza/tempo** (m/s), il gradiente di velocità avrà dimensioni: $$\frac{\text{Lunghezza}}{\text{tempo}} \times \frac 1 {\text{lunghezza}} = s^{-1}$$Questo valore è direttamente proporzionale allo **sforzo di taglio**, secondo la legge dei fluidi newtoniani: $$\tau = \mu \frac{\partial u}{\partial y}$$Dove $\mu$ è la viscosità **dinamica**
#### Unità di misura della viscosità
Nel **Sistema Internazionale (SI)**, la viscosità dinamica si misura in **Pascal per secondo** ($Pa \cdot s$), che equivale a: $$1 Pa \cdot s = 1 \frac{kg}{m \cdot s}$$Tuttavia, in letteratura si usa spesso un'altra unità chiamata **Poise** ($cP$) a temperatura ambiente.
### Dipendenza della viscosità dalla temperatura e dalla pressione
La **viscosità** è una proprietà del materiale, ma varia con la temperatura e, in alcuni casi, con la pressione.
- **Nei liquidi**, la viscosità **diminuisce con l’aumento della temperatura**. Questo perché un aumento della temperatura fornisce maggiore energia cinetica alle molecole, riducendo le forze di coesione e rendendo il fluido più scorrevole.
- **Nei gas**, la viscosità **aumenta con la temperatura**. In questo caso, l’energia cinetica delle molecole aumenta, e poiché i gas hanno un **cammino libero medio** molto più grande rispetto ai liquidi, le molecole si muovono più rapidamente e trasferiscono più quantità di moto, aumentando la viscosità.
La variazione della viscosità con la temperatura può essere descritta tramite correlazioni empiriche, che permettono di stimarla in diversi fluidi.
## Fluidi non newtoniani e viscosità variabile
Non tutti i fluidi si comportano come i fluidi newtoniani. Se si eseguono esperimenti per misurare la relazione tra sforzo di taglio e velocità di deformazione, si possono trovare comportamenti **non lineari**.
In questi casi, **la viscosità non è più una costante**, ma dipende essa stessa dalla velocità di deformazione ($\dot \gamma$): $$\tau = \mu_{\text{eff}} \dot \gamma$$Dove $\mu_{\text{eff}}$ è una **viscosità apparente**, che cambia in base alla velocità di deformazione.
### Classificazione dei fluidi non newtoniani
A seconda della variazione della viscosità con lo sforzo applicato, possiamo distinguere diversi tipi di fluidi non newtoniani:
1. **Fluidi pseudoplastici** (o **shear-thinning**)
    - La viscosità **diminuisce** all’aumentare della velocità di deformazione.
    - Esempio: vernici, sangue, soluzioni polimeriche.
2. **Fluidi dilatanti** (o **shear-thickening**)
    - La viscosità **aumenta** con l’aumentare della velocità di deformazione.
    - Esempio: impasti di amido e acqua, alcune sospensioni granulari.
3. **Fluidi viscoplastici**
    - Presentano una **soglia di sforzo** al di sotto della quale non scorrono.
    - Esempio: dentifricio, ketchup, fanghi industriali
Per descrivere matematicamente questi comportamenti, si utilizza spesso la **Legge di Potenza**: $$\tau = k \dot \gamma^n$$Dove:
- $k$ è la **costante di viscosità del fluido**
- $n$ è **l'esponente reologico**.
	- Se $n < 1$, il fluido è **pseudoplastico**
	- Se $n > 1$, il fluido è **dilatante**
	- Se $n = 1$, il fluido è **newtoniano**.
### Viscosità apparente e legge di potenza nei fluidi non newtoniani
#### Viscosità apparente e dipendenza del gradiente di velocità
Se consideriamo la **viscosità** come il coefficiente di proporzionalità tra **sforzo di taglio** ($\tau$) e **gradiente di velocità** ($\dot \gamma$), otteniamo una **viscosità apparente** che, a differenza della viscosità nei fluidi newtoniani, **dipende dal gradiente di velocità**.
Questa dipendenza fa sì che la viscosità **non sia più una proprietà intrinseca del fluido**, ma vari in funzione delle **condizioni di lavoro**. In particolare, possiamo distinguere due casi: 
1. A $n > 1$, la viscosità apparente **aumenta** con il gradiente di velocità (fluidi dilatanti).
2. A $n < 1$, 1. la viscosità apparente **diminuisce** con il gradiente di velocità (fluidi pseudoplastici).
Se rappresentiamo in un **diagramma** la viscosità apparente in funzione del gradiente di velocità, noteremo che per alcuni fluidi essa cresce all’aumentare della velocità di deformazione, mentre per altri diminuisce.
#### La legge di potenza nei fluidi non newtoniani
Nei fluidi newtoniani, la relazione tra sforzo di taglio e gradiente di velocità è **lineare**: $$\tau = \mu \dot \gamma$$Dove $\mu$ è la **viscosità dinamica**, costante per ogni valore del gradiente di velocità.
Tuttavia, nei **fluidi non newtoniani**, questa relazione non è più lineare e può essere descritta mediante una **legge di potenza**: $$\tau = k \dot \gamma^n$$Dove:
- $k$ è la **costante di viscosità del fluido**
- $n$ è **l'esponente reologico**.
	- Se $n < 1$, il fluido è **pseudoplastico** (la viscosità apparente diminuisce con l'aumento del gradiente di velocità)
	- Se $n > 1$, il fluido è **dilatante** (la viscosità apparente aumenta con l'aumento del gradiente di velocità)
	- Se $n = 1$, il fluido è **newtoniano**.
Questa legge permette di descrivere il comportamento non lineare dei fluidi con una formula semplice e ampiamente utilizzata in ingegneria e reologia.
##### Riarrangiamento della legge di potenza per confronto con newton
![[image-384.png]]
Se vogliamo esprimere la legge di potenza in una forma simile alla **legge di Newton**, possiamo riscrivere la relazione nel modo seguente: $$\tau = k \dot \gamma ^n = (k \dot \gamma ^{n - 1})\dot \gamma$$Ora possiamo interpretare la quantità tra parentesi come una **viscosità apparente**: $$\mu_{\text{app}} = k \dot \gamma^{n-1}$$Quindi la relazione diventa:$$\tau = \mu_{app} \dot \gamma$$In questo modo, otteniamo un’espressione simile alla **legge di Newton per i fluidi newtoniani**, ma con una viscosità che **varia con il gradiente di velocità**.
#### Interpretazione geometrica e grafica
Se rappresentiamo **lo sforzo di taglio in funzione del gradiente di velocità**:
- Per un **fluido newtoniano**, la relazione è **una retta** con pendenza costante pari alla viscosità.
- Per un **fluido pseudoplastico** ($n < 1$), la curva è **concava verso il basso**: la viscosità diminuisce all'aumentare di $\dot \gamma$.
- Per un **fluido dilatante** ($n > 1$), la curva è **concava verso l'alto**: la viscosità aumenta con $\dot \gamma$
Se invece rappresentiamo **la viscosità apparente in funzione del gradiente di velocità**:
- Nei **fluidi newtoniani**, la viscosità è **costante** e indipendente da $\dot \gamma$​.
- Nei **fluidi non newtoniani**, la viscosità **diminuisce** nei fluidi pseudoplastici e **aumenta** nei fluidi dilatanti.
### Fluidi non newtoniani e sforzo di resa
![[image-385.png]]
#### Fluidi dilatanti e pseudoplastici
La variazione della **viscosità apparente** con la velocità di deformazione dipende dal segno dell’esponente $n$ nella **legge di potenza** ($\tau = k \dot \gamma^n$)
- Se $n > 1$, la **viscosità apparente aumenta** con il gradiente di velocità. Questo è il caso dei **fluidi dilatanti**, come le sospensioni di amido o alcune soluzioni concentrate di polimeri.
- Se $n < 1$, la **viscosità apparente diminuisce** con il gradiente di velocità. Questi fluidi sono detti **pseudoplastici** e comprendono materiali come fanghi, soluzioni polimeriche, polpa di carta e gomme. In questi fluidi, all’aumentare dello sforzo applicato, la resistenza al moto diminuisce.
#### Sforzo di resa nei fluidi plastici
![[image-386.png]]
Oltre ai fluidi dilatanti e pseudoplastici, esistono materiali che **non iniziano a fluire immediatamente** quando si applica una forza. In questi casi, è necessario superare un **sforzo minimo** affinché il materiale inizi a scorrere. Questo valore è chiamato **sforzo di resa (yield stress)**.
Un esempio comune è il **dentifricio**: quando si preme il tubetto, inizialmente la pasta non esce fino a quando non si applica una forza sufficiente a vincere lo sforzo di resa del materiale.
Questi fluidi possono poi comportarsi in due modi:
1. Dopo aver superato lo sforzo di resa, il fluido **scorre come un fluido newtoniano**. Esempi: gelatine, dentifrici.
2. Dopo aver superato lo sforzo di resa, il fluido **non si comporta in modo newtoniano**, ma la sua viscosità continua a dipendere dal gradiente di velocità. Questi fluidi sono detti **fluidi viscoplastici** e comprendono il sangue e altre sostanze biologiche.
#### Fluidi viscoplastici e applicazioni
I fluidi che combinano **sforzo di resa** e **comportamento non newtoniano** sono molto comuni in natura e in applicazioni industriali. Il **sangue**, ad esempio, presenta entrambi questi comportamenti: sotto certe condizioni può essere considerato newtoniano, ma in altre situazioni manifesta uno sforzo di resa e una dipendenza della viscosità dalla velocità di deformazione.
Altri esempi includono:
- **Fanghi industriali**, usati in perforazioni petrolifere.
- **Vernici e inchiostri**, che devono rimanere fermi ma scorrere facilmente quando applicati.
- **Cosmetici e alimenti**, come il ketchup o le creme per il corpo, che necessitano di una certa resistenza al flusso quando sono fermi, ma devono diventare scorrevoli quando applicati.
#### Tensione superficiale e forze di coesione
Un concetto correlato è la **tensione superficiale**, che determina se un materiale preferisce rimanere unito a se stesso o interagire con un altro materiale.
- Se le molecole preferiscono stare con se stesse, il fluido tende a formare **gocce sferiche** per minimizzare l’energia superficiale.
- Questo spiega, ad esempio, perché **le gocce d’acqua non sono quadrate**, ma tendono ad assumere una forma sferica, in quanto le forze di coesione cercano di minimizzare la superficie esposta.
#### Forze di coesione e adesione nei fluidi
Le molecole all'interno di un fluido tendono a essere attratte reciprocamente, generando **forze di coesione** che bilanciano la distribuzione delle particelle. Questo effetto è uniforme **all’interno del fluido**, ma cambia **alla superficie**, dove le molecole sono esposte a un ambiente differente.
Questa differenza di forze genera la **tensione superficiale**, che spiega perché le gocce di liquido assumono una forma sferica: la tensione superficiale tende a ridurre al minimo l’area della superficie esposta.
L'attrazione tra il fluido e una superficie solida determina invece le **forze di adesione**, che possono causare fenomeni come la **bagnabilità** o la **formazione di menischi** nei capillari.
#### Applicazioni della tensione superficiale: ossigenazione del sangue e dialisi
Un esempio pratico di tensione superficiale si trova nei **dispositivi per l’ossigenazione del sangue**, dove si cerca di massimizzare il trasferimento di ossigeno.
In passato, l'ossigenazione del sangue avveniva facendo passare bolle di aria all'interno di un cilindro pieno di sangue. Questo metodo sfruttava la creazione di **microbolle**, che grazie al loro **alto rapporto superficie/volume** aumentavano notevolmente l’efficienza dello scambio gassoso.
Tuttavia, l’uso di bolle d’aria all’interno del sangue presentava **problemi clinici**:
1. **Il sangue contiene proteine con caratteristiche anfipatiche**, come l’**albumina**, che tendono ad accumularsi all’interfaccia tra aria e liquido. Questo può portare alla **formazione di schiuma** indesiderata.
2. **Le bolle d’aria nel sangue possono causare embolie**, per cui nei circuiti di dialisi e perfusione cardiopolmonare vengono introdotti sistemi di **trappole per bolle (bubble traps)**, che rimuovono eventuali bolle prima che il sangue venga reintrodotto nel paziente.
#### Proteine all'interfaccia aria-liquido
Le proteine nel sangue, come l’**albumina**, sono composte da catene polipeptidiche con segmenti **idrofobici** e **idrofili**. Questa caratteristica influisce sul loro comportamento in soluzione:
- **In un ambiente acquoso**, le proteine tendono a ripiegarsi in modo da **nascondere le parti idrofobiche all'interno** e lasciare esposti i gruppi idrofili.
- **Quando vengono a contatto con un'interfaccia aria-liquido**, le proteine possono **ristrutturarsi** per minimizzare l'energia superficiale, formando strati che stabilizzano la schiuma o modificano la tensione superficiale del liquido.
Un esempio comune di questo fenomeno si osserva nella preparazione dello **zabaione**, dove l'aria incorporata durante la sbattitura si stabilizza grazie alle proteine dell’uovo.