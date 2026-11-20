# Modello di descrizione del trasporto: approccio Euleriano e Lagrangiano
Nello studio dei fenomeni di trasporto, la scelta del modello di riferimento è fondamentale per caratterizzare adeguatamente l’evoluzione di una proprietà fisica. Esistono due approcci principali: il modello **Euleriano** e il modello **Lagrangiano**. La distinzione tra questi due approcci è essenziale per comprendere come descrivere il trasporto di una quantità, sia essa massa, energia o quantità di moto.
## Approccio Euleriano: controllo fisso nel tempo e nello spazio
L’approccio Euleriano si basa sull'analisi di un **volume di controllo fisso nello spazio**. In questo modello, si esamina come una proprietà fluisca attraverso il volume considerato, valutando il suo ingresso, la sua uscita e le trasformazioni interne che possono modificarne la concentrazione. Il focus è quindi sulla variazione della proprietà **all’interno di un volume fisso**, indipendentemente dalle particelle di fluido che lo attraversano.
## Approccio Lagrangiano: seguire la massa in movimento
Diversamente, nell’approccio Lagrangiano il riferimento non è un volume fisso nello spazio, ma una **massa di fluido identificabile**, che viene seguita nel suo movimento. In questo caso, si descrive il trasporto di una proprietà considerando come essa varia nel tempo **all’interno della stessa massa fluida**. Non si osserva quindi un flusso di proprietà che entra ed esce da un volume di controllo, ma piuttosto una variazione interna alla massa di riferimento, che può essere dovuta a trasformazioni chimiche o scambi energetici con l’ambiente.
Un esempio classico è il trasporto di energia: in un sistema chiuso, l’energia può variare per effetto di scambi molecolari o trasformazioni interne, senza che vi sia un flusso netto in ingresso o in uscita.
## Esempio di applicazione: accelerazione e trasporto di proprietà
Un caso interessante per comprendere la differenza tra i due approcci è l'analisi di un fluido in movimento all’interno di un condotto, ad esempio all’uscita di una pompa. Supponiamo che la parte terminale del condotto sia **convergente**, mentre la sezione precedente abbia un’area costante.
In questa configurazione, il problema fondamentale è determinare l’accelerazione del fluido. L’accelerazione è una delle proprietà di trasporto più rilevanti e può essere descritta in due modi:
- **Come variazione della velocità nel tempo** (derivata temporale della velocità).
- **Come variazione della velocità nello spazio** (derivata spaziale della velocità).
Nel caso in esame, la variazione della velocità avviene **principalmente nello spazio**, a causa della geometria del condotto che induce una variazione delle condizioni di flusso. Questo porta a una distinzione fondamentale nel trasporto delle proprietà, che può essere descritto mediante opportune equazioni.
### Derivata sostanziale e bilancio delle proprietà
Per formalizzare matematicamente il trasporto delle proprietà nel tempo e nello spazio, si introduce il concetto di **derivata sostanziale** (o derivata materiale). Questo strumento permette di descrivere la variazione di una proprietà per un elemento fluido in movimento, combinando due contributi: $$\frac{D\phi}{Dt} = \frac{\partial\phi}{\partial t} + \text{v} \cdot \nabla \phi$$Dove:
- $\frac{\partial\phi}{\partial t}$ rappresenta la variazione temporale della proprietà nel sistema di riferimento fisso (approccio Euleriano).
- $\text{v} \cdot \nabla \phi$ rappresenta la variazione della proprietà dovuta al movimento nello spazio
Questa espressione evidenzia il legame tra il punto di vista Euleriano e quello Lagrangiano: mentre il primo osserva le variazioni in un volume fisso, il secondo segue la proprietà lungo il movimento del fluido.
Se il flusso è **stazionario**, il primo termine si annulla, lasciando solo il contributo spaziale. Al contrario, se il flusso è **uniforme** (cioè la proprietà non varia nello spazio), il secondo termine è nullo. Questa distinzione è cruciale per comprendere il comportamento dei fenomeni di trasporto nei diversi sistemi fisici.
### Equazione di continuità: conservazione della massa
Un altro aspetto fondamentale dell’analisi dei fenomeni di trasporto è la **conservazione della massa**, descritta dall’**equazione di continuità**. Questa equazione rappresenta il principio di bilancio della materia, sia per un **sistema chiuso** che per un **sistema aperto**.
Nel caso più semplice di un sistema **unidimensionale e aperto**, l’equazione di continuità si esprime come: $$\frac{\partial\rho}{\partial t} + \nabla \cdot (\rho \text{v}) = 0$$Dove $\rho$ è la densità del fluido e $\text{v}$ è il campo di velocità
Questa equazione afferma che la variazione della densità in un volume di controllo è compensata dal flusso di massa che entra ed esce dal volume stesso. Nel caso di un fluido incomprimibile, la densità è costante e l’equazione si semplifica ulteriormente, riducendosi alla condizione di **divergenza nulla del campo di velocità**: $$\nabla \cdot \text{v} = 0$$Questa forma dell’equazione di continuità è essenziale per la modellizzazione dei flussi incomprimibili, come nel caso dell’acqua in movimento in un tubo o dell’aria a bassa velocità.
### Generalizzazione dell'equazione di continuità: dal caso semplice al caso generale
#### Caso semplice: flusso unidirezionale
Nel caso iniziale considerato, la semplicità del problema derivava dal fatto che le velocità con cui la materia entrava e usciva dal volume di controllo erano tutte allineate lungo una stessa direzione. Questo ha permesso di formulare l’equazione di continuità in una forma compatta e intuitiva, dove l’accumulo di massa all’interno del volume era semplicemente dato dalla differenza tra il flusso in ingresso e quello in uscita.
In questa prima formulazione, abbiamo assunto che il fluido fosse **incomprimibile**, il che ha permesso di semplificare l’equazione escludendo la variazione della densità. Inoltre, il flusso era **stazionario**, ossia indipendente dal tempo, e il trasferimento di materia avveniva solo attraverso due sezioni trasversali del dominio, ortogonali alla direzione del moto. Lungo il resto del dominio, ipotizzato come un tubo di flusso, la materia non poteva attraversare le pareti per definizione.
Tuttavia, queste ipotesi semplificative sono limitanti e non sempre rappresentano i fenomeni reali. Per questo motivo, è necessario espandere il modello per includere casi più generali.
#### Generalizzazione a caso non incomprimibile
Nel caso più generale, la densità del fluido può variare sia nello spazio che nel tempo. Per tenerne conto, il termine di accumulo nell’equazione di continuità viene espresso attraverso un **integrale di volume** della densità: $$\int_{V} \frac{\partial\rho}{\partial t}dV$$Dove $V$ rappresenta il volume di controllo. Questo volume può avere una forma qualsiasi: può essere un tubo di flusso, un volume regolare o irregolare, a seconda della situazione considerata.
Dopo aver introdotto questa formulazione più generale, il passo successivo è stato esplicitare il flusso di materia che entra ed esce dal volume di controllo.
#### Descrizione del flusso di materia
Per eliminare l’ipotesi iniziale secondo cui il flusso attraversava solo due superfici, abbiamo considerato un volume generico delimitato da una superficie di controllo arbitraria. Questa superficie è suddivisa in **zone di area finita**, attraverso cui la materia può fluire in ingresso o in uscita con una velocità qualsiasi.
Dal punto di vista matematico, per descrivere il flusso attraverso una superficie generica, è necessario proiettare la velocità sulla **normale alla superficie** nel punto considerato.
Per ottenere questa componente normale, associamo alla superficie un **vettore area** $\mathbf{dA}$, il cui modulo è pari all’area della superficie locale, mentre direzione e verso coincidono con quelli della normale alla superficie. Per convenzione, il **verso positivo** della normale è scelto in direzione **uscente** dal volume di controllo.
Il flusso di massa attraverso un elemento infinitesimo di superficie è quindi dato dal prodotto scalare tra il vettore velocità $\mathbf{v}$ e il vettore $\mathbf{dA}$: $$\dot{m} = \rho \mathbf{v} \cdot \mathbf{dA}$$Dove:
- $\rho$ è la densità del fluido
- $\mathbf{v}$ è il vettore velocità
- $\mathbf{dA}$ è il vettore area della superficie considerata.
Il flusso netto di massa attraverso l’intera superficie di controllo è ottenuto integrando su tutta la superficie $S$: $$\int_{S}\rho \mathbf{v} \cdot \mathbf{dA}$$Con questa formulazione, il flusso risulta **positivo** se la materia esce dal volume di controllo e **negativo** se la materia entra.
#### Significato della portata massica
Durante l’analisi, è stato sottolineato che il simbolo $\dot{m}$˙ (M punto) indica la **portata massica**, ovvero la quantità di massa che attraversa una superficie nell’unità di tempo. Anche se talvolta la notazione potrebbe suggerire una derivata, in questo contesto si riferisce semplicemente a un **flusso di massa per unità di tempo**.
Un'ulteriore estensione dell’analisi consente di applicare questa formulazione anche a superfici **non finite**, considerando il contributo di ogni elemento differenziale della superficie per descrivere in modo dettagliato la distribuzione del flusso attraverso l’intero contorno del volume di controllo.
Questa generalizzazione permette di affrontare scenari più realistici, nei quali il flusso può essere **non uniforme**, la densità può variare e la superficie di controllo può avere una geometria complessa.
##### Descrizione del flusso di materia attraverso un volume di controllo
Supponiamo che la velocità del fluido sia uniforme su una determinata area, ovvero che sia costante in tutti i punti della superficie attraverso cui il fluido entra o esce dal volume di controllo. In questo caso, il flusso di materia, indicato con $\dot{m}$, sarà uguale alla quantità di massa che attraversa l'area in un certo intervallo di tempo. 
La massa del fluido è determinata dalla densità $\rho$, che rappresenta la massa per unità di volume. Per ottenere il flusso di massa, dobbiamo moltiplicare la densità per una portata volumetrica, cioè per il volume di fluido che passa per unità di tempo.
La portata volumetrica si calcola come il prodotto della velocità del fluido $\mathbf{v}$ per l'area attraverso cui scorre.
Tuttavia, poiché la velocità è un vettore e l'area superficiale può avere una diversa orientazione rispetto al flusso, per determinare la quantità di fluido effettivamente trasferita, dobbiamo considerare solo la componente della velocità nella direzione normale alla superficie.
Questo si ottiene con il **prodotto scalare** tra il vettore velocità $\mathbf{v}$ e il suo vettore area superficiale $\mathbf{A}$: $$\dot{m} = \rho(\mathbf{v} \cdot \mathbf{A})$$Dove:
- $\rho$ è la densità del fluido
- $\mathbf{v}$ è il vettore velocità
- $\mathbf{A}$ è il vettore area superficiale, il cui modulo corrisponde all'area della superficie e la cui direzione è normale alla superficie stessa.
Se consideriamo più zone della superficie attraverso cui il fluido entra o esce, il flusso totale è dato dalla somma di tutti i contributi parziali. Questa formulazione ha il vantaggio di non richiedere segni espliciti per distinguere il flusso in entrata e in uscita:
- Se il fluido esce, l’angolo tra la velocità e la normale alla superficie è minore di 90°, quindi il coseno è positivo.
- Se il fluido entra, l’angolo è maggiore di 90°, e quindi il coseno è negativo.
In questo modo, il segno è naturalmente incorporato nel calcolo.
##### Generalizzazione con un'integrazione su tutta la superficie di controllo
Nel caso più generale, invece di considerare aree finite, possiamo suddividere la superficie in porzioni infinitesime $dA$, abbastanza piccole da poter assumere che la velocità sia costante in ciascuna di esse. Il flusso elementare di materia che attraversa un'area differenziale sarà: $$dM = \rho(\mathbf{v} \cdot d\mathbf{A})$$Integrando su tutta la superficie di controllo $S$, otteniamo il flusso netto di materia: $$\dot{m} = \int_{S}\rho(\mathbf{v} \cdot d\mathbf{A})$$Questa formulazione permette di calcolare il flusso di materia in qualsiasi situazione, anche nei casi più complessi in cui la superficie di controllo lascia passare materia in più punti.
#### Applicazioni all'equazione di continuità
L'equazione di bilancio della materia, nota anche come **equazione di continuità**, esprime il principio di conservazione della massa. Se il fluido è **incomprimibile**, ovvero la densità è costante, allora l’accumulo di massa all'interno del volume di controllo è nullo. In questo caso, il flusso in entrata è uguale a quello in uscita, e la continuità del fluido si riduce a una relazione tra velocità media e area della sezione trasversale: $$v_{1}A_{1} = v_{2}A_{2}$$Questo significa che, a parità di portata massica, se l'area della sezione aumenta, la velocità diminuisce, e viceversa.
Questa relazione è analoga a un principio noto in **idrostatica**, dove la variazione della superficie influisce sulla distribuzione delle forze e delle pressioni. Nel caso dei fluidi in movimento, possiamo sfruttare lo stesso principio per comprendere come la geometria di un condotto influenzi la velocità del flusso.
#### Equazione di Bernoulli e sue approssimazioni
Nel nostro percorso, **tralasceremo l'ottenimento formale delle equazioni di bilancio dell'energia**. Affrontarle in dettaglio amplierebbe eccessivamente il raggio d'azione di questo corso. Tuttavia, le utilizzeremo in modo pratico in un contesto specifico, che probabilmente avete già incontrato in precedenza, sia al liceo che in Fisica Tecnica.
Uno degli esempi più noti di bilancio energetico è **l'equazione di Bernoulli**. Non so come vi sia stata presentata, ma voglio richiamarla in modo intuitivo: essa rappresenta un caso particolare di bilancio dell’energia. **Attenzione, però**: non si tratta di un principio di conservazione dell’energia!
Bernoulli riguarda esclusivamente **l'energia meccanica**, ovvero quella capace di compiere lavoro. Tuttavia, in generale, **non esiste un principio di conservazione dell’energia meccanica**. Solo in determinate condizioni particolari, che analizzeremo a breve, l'energia totale di un sistema può essere ridotta all’energia meccanica.
##### Le condizioni per applicazioni di Bernoulli
L'equazione di Bernoulli viene spesso utilizzata in maniera impropria, senza verificare che le ipotesi sottostanti siano rispettate. Nel nostro corso, estenderemo questa equazione a un caso limite, introducendo approssimazioni. Questo ci consentirà di utilizzarla in maniera più generale, pur consapevoli che si tratta di una forma semplificata.
Ma perché studiamo questa equazione? Perché nella pratica ingegneristica viene spesso utilizzata per **analizzare il trasporto dei fluidi in condotti**. Ad esempio, per spostare un fluido da una quota inferiore a una superiore, è necessario fornirgli energia. Questo avviene applicando una **differenza di pressione**, che induce il movimento del fluido con una certa velocità all'interno del condotto.
Per il trasporto di un fluido in un sistema chiuso, entrano in gioco diversi fattori, tra cui:
- La resistenza che il fluido incontra nel suo moto.
- La necessità di vincere la **pressione idrostatica** esercitata dal peso del fluido stesso.
- L’uso di dispositivi come pompe per aumentare l’energia del fluido o turbine per estrarre energia da esso.
Tuttavia, per applicare **l’equazione di Bernoulli nella sua forma più semplice**, devono essere soddisfatte alcune **approssimazioni fondamentali**:
1. **Non devono esserci scambi di energia con l’esterno** → Il fluido non deve cedere né ricevere calore dall’ambiente circostante, quindi **la temperatura deve restare costante**.
2. **Non devono esserci scambi di lavoro** → L’unico lavoro ammesso è quello dovuto alla pressione che promuove il trasporto del fluido.
3. **Non deve esserci conversione di energia in altre forme** → Non devono essere presenti turbine o altri dispositivi che estraggano energia dal fluido.
Ad esempio, negli **impianti idroelettrici**, si sfrutta una differenza di quota per mettere in movimento l’acqua. Il fluido, scorrendo, colpisce le pale di una turbina, facendola ruotare e producendo energia elettrica attraverso un generatore. In questo caso, **l’equazione di Bernoulli non è applicabile in forma pura**, perché parte dell’energia del fluido viene convertita in energia meccanica per il generatore.
Se vogliamo usare Bernoulli, dobbiamo assicurarci che **lungo la tubazione non siano presenti elementi che estraggano o aggiungano energia al fluido**. Solo in tali condizioni possiamo applicare la relazione nella sua forma classica.
### Principio di Bernoulli e sue ipotesi
Per applicare correttamente l’equazione di Bernoulli, è necessario rispettare una serie di ipotesi fondamentali che semplificano il comportamento del fluido. Analizziamole una per una.
#### Ipotesi fondamentali per l'applicazione dell'equazione di Bernoulli
- **Assenza di pompe e sorgenti di energia**
    - Non devono esserci pompe o dispositivi che forniscono energia al fluido lungo il percorso. Il trasporto del fluido deve avvenire unicamente grazie alla differenza di pressione tra due sezioni.
- **Assenza di scambi di calore con l’ambiente**
    - Il fluido non deve scambiare calore con l’ambiente esterno. Questo implica che la temperatura rimane costante e il sistema può essere considerato _isotermico_.
- **Fluido ideale (assenza di viscosità)**
    - Il fluido è considerato _inviscido_, il che significa che non ci sono attriti né con le pareti del tubo né tra le diverse particelle del fluido. Questa ipotesi è fondamentale perché nella realtà i fluidi presentano resistenza dovuta alla viscosità, ma nel modello ideale questa viene trascurata.
- **Regime stazionario**
    - Le condizioni del fluido, come velocità e pressione, non devono variare nel tempo. In altre parole, il sistema deve essere in _equilibrio dinamico_, senza oscillazioni o variazioni temporali di portata.
- **Fluido incomprimibile**
    - La densità del fluido deve rimanere costante lungo tutto il tratto analizzato. Questo è tipico dei liquidi, mentre nei gas può essere necessario considerare compressibilità in determinate condizioni.
- **Applicazione lungo una linea di flusso**
    - L’equazione di Bernoulli è valida solo lungo una linea di corrente e non può essere applicata indiscriminatamente in tutto il fluido.
#### Energia meccanica e i suoi contributi
Nel contesto dell’equazione di Bernoulli, l’energia totale del fluido è composta da tre contributi principali: 
1. **Energia cinetica** $\left( \frac{1}{2} \rho v^2\right)$
	1. E' legata alla velocità del fluido. Maggiore è la velocità, maggiore è l'energia cinetica.
2. **Energia potenziale gravitazionale**: ($\rho g h$)
	1. Dipende dalla quota $h$ rispetto a un piano di riferimento. Questo termine tiene conto della forza gravitazionale.
3. **Energia di pressione** ($\frac{P}{\rho}$)
	1. Rappresenta l'energia immagazzinata sotto forma di pressione, che permette il movimento del fluido lungo il condotto.
Secondo il principio di conservazione dell’energia, la somma di questi tre contributi deve rimanere costante lungo una linea di flusso, purché le ipotesi di Bernoulli siano rispettate.
#### Interpretazione dell'equazione di Bernoulli
Se prendiamo due sezioni di un tubo e ipotizziamo che il fluido sia sottoposto a una pressione $P_{1}$ all'ingresso e $P_{2}$ all'uscita, possiamo immaginare il processo come una trasformazione dell'energia del fluido. La pressione iniziale fornisce un lavoro che spinge il fluido lungo il condotto. 
L'equazione di Bernoulli può quindi essere scritta nella forma: $$P_{1} + \frac{1}{2}\rho v_{1}^2 + \rho g h_{1} = P_{2}+\frac{1}{2}\rho v_{2}^2+\rho gh_{2}$$Questa equazione mostra come la pressione, la velocità e l’altezza siano collegate tra loro nel movimento del fluido. Se, per esempio, la velocità aumenta in un tratto ristretto del tubo, la pressione dovrà diminuire per mantenere costante l’energia totale.
#### Lavoro del fluido in movimento
##### Forze e lavoro sul fluido in uscita
Quando il fluido esce dal tubo, deve vincere la resistenza della pressione esercitata dall’ambiente esterno, che sarà generalmente diversa da quella presente all’interno del tubo, indicata come $P_{2}$. 
A questo punto, possiamo calcolare il lavoro netto che viene esercitato sul fluido contenuto nel tubo.
Per farlo, consideriamo un piccolo spostamento elementare del fluido che entra attraverso la sezione 1. Il lavoro esercitato sarà dato dalla forza $F_{1}$ moltiplicata per lo spostamento elementare $dx_{1}$, generato dall'azione della forza sul liquido all'ingresso. Tuttavia, per ottenere il lavoro netto effettivamente trasferito al fluido, bisogna sottrarre il lavoro necessario per vincere la resistenza in uscita, cioè la forza $F_{2}$ per lo spostamento $dx_{2}$.
##### Calcolo del lavoro netto
Utilizzando la definizione di pressione $P = \frac{F}{A}$, possiamo esprimere la forza esercitata in funzione della pressione e dell'area della sezione: $$F_{1} = P_{1} \cdot A_{1}, \quad F_{2} = P_{2} \cdot A_{2}$$Sostituendo nell'espressione del lavoro: $$L = P_{1}A_{1} dx_{1} - P_{2}A_{2}dx_{2}$$Poiché il volume elementare di fluido spostato è $dV = A_{1}dx_{1} = A_{2}dx_{2}$, il lavoro netto si può riscrivere come: $$L = P_{1}dV - P_{2}dV = (P_{1}-P_{2})dV$$Questo rappresenta il lavoro netto trasferito al fluido, che si trasforma nelle altre due forme di energia meccanica: energia cinetica ed energia potenziale.
##### Trasformazione del lavoro in energia meccanica
L’energia fornita al fluido si traduce in:
1. **Energia cinetica**, che aumenta o diminuisce in base alla variazione della velocità del fluido tra la sezione di ingresso e quella di uscita.
2. **Energia potenziale**, necessaria per sollevare il fluido a una quota piezometrica superiore.
Per contabilizzare questi due contributi, utilizziamo le equazioni già viste per l’energia cinetica e l’energia potenziale, moltiplicandole per la massa elementare di fluido su cui viene eseguito il lavoro.
##### Definizione della massa elementare
La massa elementare coinvolta nel processo è data da: $$dm = \rho dV$$Dove $\rho$ è la densità del fluido e $dV$ è il volume elementare. Sostituendo questa espressione, possiamo riformulare l'equazione in termini di densità e volume.
##### Conservazione della massa e del fluido
Nel processo di trasporto del fluido, oltre alla conservazione dell’energia, dobbiamo anche garantire la conservazione della materia. Essendo il fluido incomprimibile, la quantità di massa entrante nel sistema deve essere uguale a quella uscente.
La conservazione della massa si esprime come: $$\dot{m}_{\text{ingresso}}= \dot{m}_{\text{uscita}}$$Dove la portata massica $\dot{m}$ è data da: $$\dot{m} = \rho Q = \rho Av$$Questa equazione garantisce che la massa del sistema rimanga costante nel tempo. In altre parole, la quantità di fluido che entra nel tubo in un dato intervallo di tempo deve essere uguale alla quantità che esce.
##### Equazione finale della conservazione dell'energia
Ora possiamo combinare i contributi di pressione, energia cinetica ed energia potenziale per ottenere l’equazione di conservazione dell’energia meccanica: $$P + \frac{1}{2}\rho v^2 + \rho gh = \text{costante}$$Questa è la **famosa equazione di Bernoulli**, che descrive la relazione tra pressione, velocità e altezza in un fluido ideale in movimento.
#### Conservazione della portata nelle sezioni del fluido
Quando si considera la portata in una determinata sezione, bisogna tenere conto del volume di fluido che entra e di quello che esce in un determinato intervallo di tempo. Se il fluido è incomprimibile, la densità rimane costante e si ottiene che la portata volumetrica nelle due sezioni è la stessa. Pertanto, si ha: $$\dot{V_{1}} = \dot{V}_{2}$$da cui segue che il prodotto tra area della sezione e velocità è costante: $$A_{1}v_{1} =A_{2}v_{2}$$Questa è la **legge di continuità**, che descrive il principio di conservazione della massa per un fluido incomprimibile.
#### Variazione dell'energia cinetica e potenziale
L’energia meccanica totale di un elemento di fluido è data dalla somma dell’energia cinetica, dell’energia potenziale gravitazionale e dell’energia dovuta alla pressione. Quando il fluido si muove attraverso una variazione di sezione, la velocità e la quota possono cambiare, determinando variazioni nell’energia cinetica e potenziale.
La massa elementare $dm$ è data da: $$dm = \rho dV$$Dove $\rho$ è la densità del fluido e $dV$ è il volume elementare
L'energia cinetica elementare associata al fluido è: $$dE_{c} = \frac{1}{2}\rho dVv^2$$mentre l'energia potenziale gravitazionale è: $$dE_{p} = \rho g dVz$$Dove $g$ è l'accelerazione di gravità e $z$ la quota rispetto a un riferimento.
Se il fluido è incomprimibile, il volume elementare $dV$ rimane costante, ma la velocità e la quota possono variare, determinando una variazione complessiva dell'energia del sistema.
#### Lavoro delle forze di pressione
Il fluido è soggetto a forze di pressione che compiono un lavoro su di esso. Il lavoro elementare esercitato dalla pressione $P$ su un volume di fluido è dato da: $$dL = PdV$$Se consideriamo due sezioni, il lavoro compiuto dalle forze di pressione sarà: $$P_{1}dV - P_{2}dV$$
### Equazione di Bernoulli
Combinando il principio di conservazione dell’energia con le variazioni di energia cinetica e potenziale e il lavoro delle forze di pressione, si ottiene l’equazione di Bernoulli: $$P_{1} + \frac{1}{2}\rho v_{1}^2 + \rho g z_{1} = P_{2}+\frac{1}{2}\rho v_{2}^2+\rho gz_{2}$$Questa equazione afferma che, in un fluido in movimento senza attriti e in regime stazionario, la somma dell’energia di pressione, dell’energia cinetica e dell’energia potenziale rimane costante lungo una linea di flusso.
Se si divide ogni termine per il peso specifico $\gamma = \rho g$, si ottiene la **forma piezometrica** dell'equazione di Bernoulli: $$\frac{P}{\rho g}+\frac{v^2}{2g}+z=\text{costante}$$Dove ogni termine ha dimensioni di una lunghezza e rappresenta una quota energetica: 
- **Quota di pressione**: $\frac{P}{\rho g}$, esprime l'energia per unità di peso dovuta alla pressione.
- **Quota cinetica**: $\frac{v^2}{2g}$, rappresenta l'energia cinetica per unità di peso. 
- **Quota piezometrica**: $z$, è la quota geometrica relativa al riferimento scelto.
Questa espressione è utile per descrivere il comportamento del fluido in termini di **quote piezometriche**, facilitando l’analisi di problemi pratici di fluidodinamica.
#### Forme di energia nell'equazione di Bernoulli
L’equazione di Bernoulli descrive come l'energia di un fluido si conserva lungo una linea di flusso, esprimendola in diverse forme: pressione, energia cinetica ed energia potenziale. Queste tre componenti sono equivalenti tra loro e rappresentano un caso specifico della legge di conservazione dell'energia.
#### Interpretazione dell'equazione di Bernoulli in termini di pressione
Quando l’equazione di Bernoulli viene scritta in termini di pressione, afferma che la somma di tre grandezze rimane costante:
- **Pressione statica**: è la pressione che si misura applicando un piezometro alla superficie di un tubo attraversato da un fluido in movimento.
- **Pressione dinamica**: rappresenta l’effetto della velocità del fluido e si ottiene inserendo un tubo di Pitot al centro del flusso.
- **Pressione idrostatica**: è legata alla quota del fluido rispetto a un piano di riferimento.
##### Tubo di Pitot e misurazione della velocità
Il tubo di Pitot è un dispositivo che misura la pressione totale (o di ristagno) del fluido. Se si sottrae la pressione statica dalla pressione totale, si ottiene la pressione dinamica, la quale è direttamente proporzionale alla velocità del fluido. Questo principio è sfruttato in campo aeronautico: il tubo di Pitot installato sugli aerei misura la velocità dell’aereo rispetto all’aria.
##### Quote e interpretazione geometrica dell'equazione di Bernoulli
L’equazione di Bernoulli può essere scritta in termini di quote
- **Quota geodetica (z)**: rappresenta l’energia potenziale legata alla posizione del fluido.
- **Quota di pressione (P/ρg)**: indica il contributo dell’energia legato alla pressione del fluido.
- **Quota di velocità (v²/2g)**: rappresenta il contributo cinetico.  
    Queste grandezze si sommano per dare la quota totale del fluido.
#### Limiti di applicabilità dell'equazione di Bernoulli
L’equazione di Bernoulli è valida solo in determinate condizioni:
- **Flusso stazionario**: l’equazione non è applicabile se la portata varia nel tempo.
- **Fluido ideale**: l’equazione non tiene conto degli effetti viscosi, quindi è un’approssimazione utile solo in casi in cui le perdite di energia per attrito siano trascurabili.
- **Fluido incomprimibile**: l’equazione si applica solo a fluidi a densità costante, come i liquidi e i gas a bassa velocità.
#### Applicazioni dell'equazione di Bernoulli
L’equazione di Bernoulli è ampiamente utilizzata in ingegneria e fisica per analizzare il moto dei fluidi. Alcuni esempi pratici includono:
- Il funzionamento del tubo di Pitot negli aerei.
- Il calcolo della velocità dell'acqua in una condotta.
- La progettazione di sistemi di ventilazione e aerodinamica.
- Il principio di funzionamento delle pompe idrauliche e degli spruzzatori.
#### Condizioni per l'applicabilità dell'equazione di Bernoulli
L'equazione di Bernoulli può essere applicata in determinate condizioni che garantiscono la validità delle sue ipotesi di base. Uno dei casi più significativi è quello in cui il flusso non risente della presenza del tubo come ostacolo. Questo avviene quando il tubo è sufficientemente largo e si considerano le equazioni nella zona centrale del fluido, lontana dalle pareti del condotto.
Un parametro fondamentale per classificare il regime di flusso è il **numero di Reynolds**. Se questo valore supera la soglia di **4000**, il flusso viene considerato **turbolento**. In tale condizione, il profilo di velocità assume una forma approssimativamente piatta al centro del tubo, con una sottile zona vicino alle pareti in cui la velocità si riduce progressivamente fino a zero a causa della condizione di adesione del fluido alla parete del tubo.
#### Regime turbolento e incomprimibilità del fluido
L'equazione di Bernoulli è particolarmente utile quando il fluido si trova in **regime turbolento** e può essere trattato come **incomprimibile**. Sebbene in teoria possa essere applicata anche ai gas, ciò è valido solo quando il gas scorre a velocità tali da poter essere considerato incomprimibile. Ad esempio, negli aerei, l’aria viene trattata come un liquido a causa dell'elevato numero di Reynolds associato al movimento del velivolo.
Inoltre, affinché l’equazione di Bernoulli sia corretta, essa deve essere applicata lungo una **linea di flusso** e non devono esserci sorgenti o dissipatori di energia. Ciò significa che non deve esserci **lavoro esterno** esercitato sul fluido, come avviene nelle pompe o nelle turbine. Il **lavoro di camma**, ovvero il lavoro trasferito al fluido tramite strumenti meccanici, deve essere assente.
##### Importanza delle Camme nei sistemi meccanici
Le **camme** sono dispositivi meccanici che permettono di trasferire energia tra componenti diversi di un sistema. Nel caso dei motori, le camme presenti nell’**albero a camme** servono per controllare il movimento delle valvole, determinando i tempi di apertura e chiusura in base alla fase del ciclo del motore. L’equazione di Bernoulli non può essere utilizzata se vi è un significativo trasferimento di energia attraverso meccanismi come le camme.
##### Applicazione dell'equazione di Bernoulli: caso del rubinetto di un contenitore
L’equazione di Bernoulli trova ampia applicazione nello studio dei fluidi in movimento. Un classico esempio pratico consiste nel calcolare la velocità di uscita di un fluido da un recipiente, come nel caso di un **fusto di birra** con un rubinetto alla base.
Per determinare la velocità con cui il liquido esce dal rubinetto, si deve applicare l’equazione di Bernoulli tra la superficie libera del liquido all'interno del contenitore e l’uscita del rubinetto. Se si assume che il fluido sia **incomprimibile**, privo di attriti significativi e che la velocità della superficie del liquido sia trascurabile, la velocità di uscita $v$ è data dalla formula: $$v = \sqrt{ 2gh }$$Dove:
- $g$ è l'accelerazione gravitazionale
- $h$ è l'altezza del livello di liquido sopra il rubinetto.
Questa equazione, nota come **formula di Torricelli**, è un caso particolare dell’equazione di Bernoulli applicata a un fluido in caduta libera.
##### Importanza della scelta del piano di riferimento
Quando si utilizza l’equazione di Bernoulli, è fondamentale scegliere correttamente i **piani di riferimento** per l’analisi. Una scelta errata potrebbe portare a errori di calcolo o a risultati incoerenti. In molti problemi pratici, il livello del liquido nel recipiente viene assunto come quota di riferimento zero, semplificando così l’applicazione della formula.
##### Approccio alla risoluzione del problema
Il problema non fornisce direttamente i valori numerici, e c’è un motivo preciso per questo: è fondamentale imparare a risolvere il problema prima in forma simbolica e solo successivamente introdurre i valori numerici. Questo approccio aiuta a comprendere la struttura del problema senza farsi distrarre dai calcoli.
###### Fasi della risoluzione
1. **Identificare i dati disponibili**
    - Quali sono le grandezze note?
    - Qual è l’obiettivo della risoluzione?
2. **Definire le equazioni rilevanti**
    - Quali principi di conservazione si applicano?
    - Quali equazioni fisiche sono necessarie per descrivere il fenomeno?
3. **Scelta delle Sezioni di Riferimento**
    - È cruciale scegliere con attenzione le sezioni in cui applicare l’equazione di Bernoulli o altre equazioni di conservazione.
    - Le sezioni devono essere scelte in modo da conoscere il maggior numero possibile di variabili, così da ridurre le incognite.
###### Analisi dell'energia e delle variabili
- Le sezioni sono definite in base a quote diverse:
    - **y₁ e y₂**, che rappresentano le altezze del fluido in due punti distinti.
    - Ogni quota corrisponde a una misura dell’energia potenziale.
    - Sono presenti altre grandezze come la velocità e la pressione, che rappresentano rispettivamente l’energia cinetica e l’energia di pressione.
- Quando si sceglie una sezione:
    - La sezione 1 può essere il **pelo libero dell’acqua**, ovvero la superficie superiore del fluido nel contenitore.
    - Questa scelta è utile perché la pressione atmosferica sopra la superficie dell’acqua è nota e si assume costante (pari alla pressione atmosferica $P_{0}$​).
    - La quota $h$ può essere misurata empiricamente e fornisce direttamente l’energia potenziale.
- Applicando l’equazione di Bernoulli tra il pelo libero e l’uscita del fluido, si ottiene l’espressione della velocità con cui il fluido esce dal recipiente.
##### Aspetti chiave per applicazione dell'equazione di Bernoulli
- È necessario identificare correttamente le sezioni in cui applicare l’equazione per minimizzare le incognite.
- L’energia totale in ciascuna sezione comprende energia cinetica, energia potenziale gravitazionale ed energia dovuta alla pressione.
- Se l’uscita del fluido avviene in condizioni di pressione atmosferica, la pressione all’uscita è pari alla pressione atmosferica e quindi si può semplificare l’equazione.
##### Spiegazione del problema e scelta delle sezioni
Perché scegliamo la sezione 1?
- Perché la velocità è uguale a 0?
- Se osserviamo dall'alto, vediamo che si formano vortici risucchiati dal rubinetto.
- La dottoressa Palermo ha spiegato che si assume che la sezione sia molto più grande di quella del rubinetto.
- Questo implica che il fluido in alto si muove molto lentamente rispetto alla velocità con cui esce dal rubinetto.
- Quindi possiamo assumere $V_{1} = 0$
Passaggio alla seconda sezione:    
- Dobbiamo scegliere la sezione in cui calcolare la velocità.
- La sezione all'uscita è obbligata perché è quella in cui vogliamo determinare la velocità.
###### Applicazione dell'equazione di Bernoulli
L’equazione di Bernoulli afferma che la somma dell'energia potenziale, cinetica e di pressione in una sezione è uguale a quella di un'altra sezione: $$P_{1} + \frac{1}{2}\rho v_{1}^2 + \rho g h_{1} = P_{2}+\frac{1}{2}\rho v_{2}^2+\rho gh_{2}$$Sostituendo i valori noti:
- $V_{1} = 0$, quindi il termine cinetico iniziale si annulla
- Si sceglie la pressione atmosferica come riferimento, per cui $P_{2}$ è la pressione atmosferica.
Contiamo le equazioni e le incognite:
- Equazione di Bernoulli.
- Condizioni sulle pressioni: $P_{1}$ e $P_{2}$
- Condizioni sulle altezze $h_{1}$ e $h_{2}$
- Verifica delle incognite disponibili
###### Determinazione della velocità finale
- Se le pressioni si equivalgono, possiamo semplificare i termini.
- Isoliamo la velocità e applichiamo la radice quadrata: $$V_{2} = \sqrt{ 2g(h_{1}-h_{2}) }$$
- Questo è il risultato finale dell'applicazione della formula di torricelli.
### Equazione di Bernoulli per fluidi ideali
L'equazione di Bernoulli è valida per **fluidi ideali**, ovvero fluidi che non dissipano energia a causa dell'attrito viscoso. Tuttavia, possiamo modificare questa equazione in una **forma più generale**, applicabile anche ai fluidi reali, ovvero quei fluidi che dissipano energia per attrito.
In particolare, possiamo considerare il caso in cui i fluidi scambiano energia con l'ambiente circostante, sotto forma di:
1. **Lavoro compiuto sul fluido** (ad esempio, da una pompa);
2. **Energia persa per dissipazione** dovuta all'attrito viscoso tra le particelle del fluido stesso e le pareti del tubo in cui scorre.
Le ipotesi di validità dell'equazione di Bernoulli restano quelle di base del **principio di conservazione dell'energia**, ma con alcune modifiche per includere questi effetti.
#### Estensione dell'equazione di Bernoulli ai fluidi reali
Abbiamo visto che l'equazione di Bernoulli può essere ottenuta sia dalla trasmissione dell'energia attraverso lavoro meccanico e pressione, sia dalla **forma matematica del principio di conservazione dell'energia**. Quest'ultimo ci dice che, nel tempo, l'energia totale di un sistema **non varia**.
Se ci limitiamo ai primi tre termini, otteniamo l'equazione di Bernoulli per un fluido ideale. Tuttavia, nei fluidi reali, dobbiamo aggiungere
- **Lavoro meccanico aggiunto** al fluido, ad esempio tramite una pompa;
- **Energia dissipata** per effetto degli attriti viscosi all'interno del fluido.
Quando il fluido scorre in un tubo, le particelle di fluido a contatto con le pareti del tubo si muovono a velocità diverse rispetto a quelle al centro. Questo fenomeno genera attrito e causa una dissipazione di energia.
#### Modifica dell'equazione di bernoulli: introduzione di nuovi termini
L'equazione di Bernoulli classica esclude questi effetti, ma possiamo introdurli mediante **due termini aggiuntivi**: 
1. $\dot{W}$ - misura il **lavoro fatto dal fluido** sull’ambiente. Poiché rappresenta un’energia ceduta, deve essere **sottratta** all’energia meccanica totale del fluido.
2. $\dot{B}$ - Rappresenta le **perdite di energia per attrito viscoso per unità di massa**.
Per ottenere l'energia dissipata totale $\dot{E}$, dobbiamo moltiplicare il termine $\dot{B}$ per la portata massica del fluido. 
#### Equazione di Bernoulli per fluidi reali e ruolo delle perdite di energia
L'equazione di Bernoulli, quando estesa ai fluidi reali, tiene conto non solo dell'energia meccanica posseduta dal fluido, ma anche delle perdite dovute al lavoro compiuto sull'ambiente circostante e alla dissipazione viscosa. In questa forma, l'equazione può essere scritta con riferimento all'energia per unità di massa, unità di volume o unità di peso specifico, a seconda delle necessità dell'analisi.
Quando si considera un fluido che scorre all'interno di un tubo, la somma dei vari termini energetici cambia con l'aumento della portata massica. Se si rappresenta graficamente la quota di energia persa a causa degli attriti viscosi e del lavoro svolto dal fluido, si ottiene una curva chiamata **curva di perdita di energia in quota piezometrica**.
Questa curva è importante perché indica un limite alla portata ottenibile nel tubo per una data quantità di energia iniziale del fluido. Infatti, se si vuole utilizzare una pompa per facilitare il trasporto del liquido, essa dovrà fornire abbastanza energia per compensare tutte le perdite subite dal fluido durante lo scorrimento nel tubo.
#### Dissipazione energetica e regime turbolento
In condizioni di **moto turbolento**, le perdite di energia nel tubo sono proporzionali al **quadrato della velocità del fluido**. Poiché la portata aumenta linearmente con la velocità, la perdita di energia segue un andamento parabolico rispetto alla portata. Questo è un aspetto cruciale per la progettazione di impianti di trasporto di fluidi.
#### Ruolo delle pompe e curva caratteristica
Le pompe possono comportarsi in modi differenti a seconda del tipo:
- **Pompe volumetriche** → Forniscono una portata costante **indipendentemente** dalla resistenza idraulica opposta dal tubo.
- **Pompe centrifughe** → La portata dipende dall'energia dissipata nel tubo: quando la portata aumenta, la quantità di energia somministrata al fluido diminuisce.
Un esempio pratico si può osservare nei circuiti medici, come quelli per l'assistenza cardiaca. In questi sistemi, vengono spesso utilizzate **pompe centrifughe**, il cui comportamento dipende strettamente dalle resistenze presenti nel circuito.
Se nel tubo si introduce una **strozzatura** (ad esempio, chiudendo parzialmente un condotto), la resistenza idraulica aumenta e la dissipazione energetica cresce. In alcune pompe, ciò può ridurre significativamente la portata, rendendole inadatte a determinati utilizzi.
#### Determinazione della portata della pompa
Il funzionamento di una pompa in un circuito fissato si determina individuando il **punto di intersezione** tra la **curva caratteristica della pompa** e la **curva delle perdite di carico del tubo**. Questo punto indica la portata effettiva della pompa, ossia il bilanciamento tra l’energia che essa fornisce al fluido e quella dissipata a causa delle resistenze presenti nel circuito.
##### Funzionamento della pompa peristaltica
Un esempio di pompa è la **pompa peristaltica**, che opera attraverso un **rotore con due rulli (roller)**. Il fluido entra in un tubo flessibile che viene progressivamente schiacciato dai rulli contro una camma (parete fissa). Questo processo impedisce il riflusso e spinge il fluido verso l’uscita.
La **portata della pompa peristaltica** dipende da:
- Il **numero di giri del rotore**, che determina la velocità con cui il fluido viene trasportato
- La **distanza tra i roller**, che influenza il volume di fluido spostato a ogni rotazione
##### Caratteristiche della pompa volumetrica
Le pompe peristaltiche appartengono alla categoria delle **pompe volumetriche**, il cui principale vantaggio è la capacità di **mantenere una portata costante**, indipendentemente dalle perdite di carico del circuito. Tuttavia, queste pompe hanno un limite: non sono in grado di fornire elevate quantità di energia, e quindi non riescono a compensare resistenze molto alte.
##### Importanza del confronto tra curve caratteristiche
Quando si seleziona una pompa per un determinato circuito, è fondamentale **confrontare la curva caratteristica della pompa con la curva delle perdite di carico**. Ad esempio, mentre una pompa **volumetrica** mantiene la portata costante, una pompa **centrifuga** riduce la portata all'aumentare delle perdite di carico.
##### Equazione di Bernoulli nei fluidi reali
L’equazione di Bernoulli, nella sua forma classica, non considera gli effetti delle perdite di energia nei fluidi reali. Per tenerne conto, si introducono due termini aggiuntivi che rappresentano:
- **L’energia fornita dalla pompa** al fluido
- **L’energia dissipata** a causa degli attriti viscosi
A seconda di come si scrive l’equazione, questi termini possono essere espressi in diverse forme:
- **Energetica** → indica l’energia totale fornita o dissipata
- **Pressione** → misura la pressione generata dalla pompa o persa per attrito
- **Quota piezometrica** → rappresenta il livello di energia disponibile
##### Tipologie di perdite di energia nel circuito
Le perdite di energia nei tubi si suddividono in due categorie principali:
1. **Perdite distribuite** → causate dall'attrito tra il fluido e le pareti di un tubo **dritto**, influenzate da fattori come materiale, rugosità interna e diametro del tubo.
2. **Perdite concentrate** → derivanti da elementi che modificano il flusso, come **curve, gomiti, restringimenti, valvole e variazioni di sezione**.
##### Influenza del regime di moto sulle perdite di carico
L’entità delle perdite di energia dipende in modo significativo dal **regime di moto del fluido**, ossia dal comportamento del flusso all’interno del circuito. Il tipo di flusso (laminare o turbolento) influenza direttamente la resistenza che il fluido incontra nel suo avanzamento, modificando quindi le dissipazioni viscose e la portata effettiva della pompa.
##### Dipendenza delle perdite di carico dal regime di moto
Le perdite di carico in un circuito dipendono dal **regime di moto del fluido**. Se il fluido scorre in condizioni di **regime laminare**, le perdite saranno governate da un determinato comportamento, mentre se il regime è **turbolento**, esse dipenderanno dalla velocità con cui il fluido si muove.
Nel caso delle **perdite di carico distribuite**, queste sono influenzate da:
- **Diametro del tubo**: più è piccolo, maggiori saranno le perdite
- **Lunghezza del tubo**: all’aumentare della lunghezza, cresce la dissipazione di energia
- **Fattore di attrito**: dipende dalla rugosità della superficie interna del tubo
Le **perdite di carico concentrate**, invece, oltre a dipendere dal **regime di moto e dalla velocità del fluido**, sono fortemente influenzate dalla **geometria dei componenti del circuito**, come curve, valvole e restringimenti.
#### Stima delle perdite di carico distribuite
Le perdite di carico distribuite sono dovute principalmente all’**attrito viscoso** che il fluido subisce mentre scorre all’interno di un tubo a sezione costante. L’energia dissipata viene misurata in termini di **differenza di pressione** lungo il tubo e può essere espressa anche in termini di **quota piezometrica**.
In generale, le perdite distribuite sono **proporzionali** a:
- **Energia cinetica del fluido** $\rightarrow$ rappresentata da $\frac{1}{2}\rho v^2$
- **Lunghezza del tubo**
E sono **inversamente proporzionali** al diametro del tubo, il che significa che un tubo con diametro minore provoca maggiori perdite.
Quando si afferma che esiste una **proporzionalità diretta**, significa che esiste un **coefficiente di proporzionalità** tra la perdita di carico e l’energia cinetica del fluido moltiplicata per la geometria del tubo. Questo coefficiente prende il nome di **coefficiente di attrito di Darcy** (o **coefficiente di attrito di Fanning**).
#### Coefficiente di attrito: Darcy e Fanning
Il coefficiente di attrito di Darcy e quello di Fanning sono stati determinati sperimentalmente da due ricercatori distinti, che hanno sviluppato **diagrammi per la loro stima in funzione delle condizioni di flusso**. Tra i due coefficienti esiste una relazione importante: $$f_{\text{Darcy}} = 4 \cdot f_{\text{Fanning}}$$È fondamentale prestare attenzione a quale coefficiente si sta utilizzando nei calcoli, poiché la scelta incide direttamente sulla corretta stima delle perdite di carico.
Entrambi i coefficienti si definiscono come il **rapporto tra l’energia dissipata e il prodotto tra l’energia cinetica del fluido e la geometria del tubo**. Per la loro determinazione non è necessario eseguire calcoli complessi, in quanto esistono **abachi sperimentali**, come il **diagramma di Moody**, che forniscono direttamente il valore del coefficiente di attrito.
##### Utilizzo degli abachi per il calcolo del coefficiente di attrito
L’**abaco di Moody** permette di determinare il coefficiente di attrito in funzione del regime di moto e della rugosità del tubo. Per utilizzarlo, occorre seguire questi passi:
1. **Determinare il numero di Reynolds** del fluido che scorre nel tubo.
2. **Individuare il regime di moto**:
    - **Regime laminare** → il coefficiente di attrito segue la formula: $$f_{\text{Darcy}} = \frac{64}{\mathrm{Re}}$$$$f_{\text{Fanning}} = \frac{16}{\mathrm{Re}}$$
    - **Regime turbolento** → il coefficiente di attrito dipende anche dalla **rugosità relativa** del tubo.
3. **Trovare il coefficiente di attrito** nel diagramma:
    - Si entra nel grafico con il valore di **Reynolds**
    - Si interseca la curva corrispondente alla **rugosità relativa** del tubo
    - Il valore del coefficiente di attrito è dato dall’ordinata del punto di intersezione
#### Influenza della rugosità relativa nel regime turbolento
Quando il flusso è **turbolento**, la resistenza incontrata dal fluido è influenzata dalla **rugosità della parete interna del tubo**. Questa grandezza viene espressa come **rapporto tra la rugosità assoluta e il diametro del tubo**.
Per determinare il coefficiente di attrito in **regime turbolento**, si procede così:
- Si calcola il **numero di Reynolds**
- Si individua nel diagramma la curva corrispondente alla **rugosità relativa**
- Si traccia una retta verticale dal valore di Reynolds fino a intersecare la curva
- L’ordinata del punto di intersezione fornisce il valore del **coefficiente di attrito**
Queste informazioni sono fondamentali per progettare correttamente un circuito idraulico, ottimizzando le prestazioni della pompa e minimizzando le perdite di energia.
##### Utilizzo del fattore di attrito per la stima delle perdite di carico
Una volta determinato il **fattore di attrito**, lo si utilizza per calcolare le **perdite di carico** o l’**energia dissipata** nel sistema. Questo si fa moltiplicando il coefficiente di attrito per:
- **Energia cinetica del fluido**, rappresentata da $\frac{1}{2}\rho v^2$
- **La geometria del condotto**, che include lunghezza e diametro del tubo
Le perdite di carico possono essere espresse in termini di **differenza di pressione** o come **quota piezometrica persa**.
#### Applicazione nell'equazione di Bernoulli
Una volta calcolata la perdita di carico, è possibile inserirla nell’**equazione di Bernoulli estesa per i fluidi reali**, consentendo di correlare tra loro **pressione, velocità e quota** in qualsiasi sezione del tubo, sia in una **sezione di riferimento** che in una **sezione di uscita**.
##### Alternative agli abachi: relazioni analitiche
Oltre agli abachi sperimentali, esistono **relazioni analitiche** per il calcolo del coefficiente di attrito. In particolare, per alcune condizioni di flusso, è possibile utilizzare una formula proposta da **Prandtl e von Kármán**, mentre in un’**area intermedia** del regime turbolento esiste una relazione analitica formulata da **Blasius**: $$f_{\text{Fanning}} = 0.079 \mathrm{Re}^{-0.25}$$Tuttavia, questa relazione vale per il **coefficiente di attrito di Fanning**, che è **quattro volte più piccolo** rispetto al **coefficiente di attrito di Darcy**.
### Introduzione alle perdite di carico concentrate
Le **perdite di carico concentrate**, che approfondiremo successivamente, vengono trattate in modo simile alle perdite distribuite. Anch’esse possono essere **espresse in funzione dell’energia cinetica del fluido e della geometria del sistema**. Questi fenomeni influenzano notevolmente il comportamento del fluido nei circuiti idraulici e devono essere considerati attentamente nella progettazione.