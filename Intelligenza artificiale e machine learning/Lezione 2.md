# Introduzione all'intelligenza artificiale e al machine learning
## Panoramica sui sistemi di intelligenza artificiale
![[Pasted image 20250303175547.png]]
Durante il corso, abbiamo esaminato diversi approcci ai sistemi di Intelligenza Artificiale (AI), partendo da una panoramica generale fino ad analizzare più nel dettaglio le tecniche di apprendimento automatico. Abbiamo distinto inizialmente i sistemi basati su regole simboliche da quelli basati su modelli di apprendimento induttivo.
I sistemi simbolici, di cui avete già avuto esperienza, sono stati trattati in precedenza e rientrano in un’ampia categoria di approcci basati su conoscenze esplicite. Tuttavia, la parte principale di questo corso si concentra sui sistemi di **machine learning**, che costituiscono la seconda componente fondamentale dello studio dell’AI. L’obiettivo principale del machine learning è sviluppare modelli capaci di apprendere dai dati e generalizzare regole a partire da esempi concreti.
## Processo di apprendimento nei sistemi di machine learning
![[Pasted image 20250307110400.png]]
L’idea alla base del machine learning è quella di trasformare l’esperienza in competenza. In altre parole, il sistema impara a partire dai dati, acquisendo la capacità di generalizzare comportamenti e regole applicabili a nuovi contesti. Questo processo di apprendimento si basa sulla capacità di astrazione, caratteristica tipica dell’intelligenza umana[^1].
L’utilità del machine learning è particolarmente evidente in situazioni in cui è difficile definire esplicitamente delle regole precise per la risoluzione di un problema. Ad esempio, nel caso della rilevazione di masse tumorali in immagini mediche, è complesso stabilire un insieme rigido di regole che permetta di individuare correttamente le anomalie. In questi casi, i modelli di apprendimento automatico possono analizzare grandi quantità di dati e sviluppare autonomamente criteri di classificazione.
Un altro esempio riguarda la guida autonoma: definire manualmente tutte le regole necessarie affinché un’auto possa circolare in sicurezza è estremamente difficile. Invece, utilizzando algoritmi di machine learning, l’auto può imparare dai dati acquisiti durante la guida e migliorare progressivamente le proprie capacità di navigazione.
### I dati nel machine learning
Il machine learning si applica a una vasta gamma di tipologie di dati, che possono includere:
- **Dati strutturati** (numerici, categoriali)
- **Dati non strutturati** (immagini, testo, audio)
- **Serie temporali** (dati raccolti nel tempo, come le fluttuazioni di mercato)
Indipendentemente dalla tipologia, il machine learning si distingue per la sua capacità di estrarre informazioni significative dai dati e di produrre modelli più performanti rispetto ai metodi deduttivi classici.
### Elementi essenziali di un framework di apprendimento
![[Pasted image 20250307111411.png]]
Ogni sistema di machine learning si basa su alcuni elementi fondamentali:
1. **Input (Training Set)**  
    Il dataset di addestramento (_training set_) è composto dai dati su cui il modello verrà allenato. Questi dati possono includere immagini, testi o altri tipi di informazioni strutturate o non strutturate.
2. **Etichette (Labels)**  
    Le etichette rappresentano le risposte associate ai dati di addestramento. Ad esempio, nel caso della diagnosi di tumori, ogni immagine potrebbe essere accompagnata da un’etichetta che indica la presenza (1) o l’assenza (0) di una massa tumorale.
3. **Task di Apprendimento**  
    A seconda del problema affrontato, il machine learning può essere utilizzato per differenti tipologie di task:
    - **Classificazione Binaria**: Il modello distingue tra due classi (ad esempio, sano/malato).
    - **Classificazione Multiclasse**: Il modello classifica i dati in più categorie (ad esempio, diversi tipi di malattie).
    - **Regressione**: Il modello prevede un valore numerico continuo, come il prezzo di un immobile.
#### Esempio di applicazione: valutazione del prezzo di un'abitazione
Consideriamo un caso pratico in cui un'agenzia immobiliare voglia prevedere il prezzo di una casa sulla base delle caratteristiche degli immobili già presenti nel suo database.
- **Dati di input (Training Set)**:
    - Superficie dell’abitazione (in metri quadri)
    - Numero di stanze
    - Posizione geografica
- **Output desiderato**: Prezzo dell’abitazione in euro.
In questo caso, il problema rientra nel task di **regressione**, poiché l’output non è una classe discreta (come “economico” o “costoso”) ma un valore numerico continuo. Il modello apprenderà dai dati esistenti e sarà in grado di stimare il prezzo di nuove abitazioni in base alle loro caratteristiche.
L’algoritmo di apprendimento cercherà di individuare una funzione $f(x)$ che approssimi la relazione tra le caratteristiche della casa e il suo prezzo[^2]: $$\hat y = f(x)$$Dove:
- $x$ rappresenta l'insieme delle variabili indipendenti (es. metri quadri, numero di stanze)
- $\hat y$ è il valore stimato del prezzo dell'abitazione.
In generale, il machine learning si rivela particolarmente efficace in contesti in cui è possibile raccogliere grandi quantità di dati e in cui le relazioni tra le variabili non sono facilmente definibili tramite regole esplicite.
## Concetti fondamentali del machine learning: classificazione e regressione
### Tipologie di task nel machine learning
Nel machine learning, possiamo distinguere principalmente due tipi di task: **classificazione** e **regressione**.
- **Classificazione binaria**: suddivide i dati in due classi (ad esempio, "positivo" o "negativo", "sano" o "malato")[^3].
- **Classificazione multiclasse**: è una variante della classificazione binaria, ma prevede più di due categorie. Ad esempio, possiamo classificare immagini di frutta in “mele”, “banane” e “arance”[^4].
- **Regressione**: anziché classificare i dati in categorie discrete, predice un valore numerico continuo. Un esempio tipico è la previsione del prezzo di un immobile sulla base delle sue caratteristiche.
Questa distinzione concettuale tra classificazione e regressione è fondamentale perché influenza il tipo di algoritmo che utilizzeremo e il modo in cui valuteremo le prestazioni del modello.
### Funzione di regressione e classificazione
Una funzione di regressione è generalmente rappresentata da una linea che cerca di **minimizzare la distanza dai punti di dati**, cercando di trovare il miglior **iperpiano** che approssimi la relazione tra input e output.
Nella classificazione, invece, l’obiettivo è **dividere i gruppi di dati** in classi distinte. Qui, il modello non cerca di adattarsi perfettamente ai dati, ma di tracciare un confine decisionale che separi chiaramente le classi.
Il **modello di apprendimento (learner)** analizza il dataset e genera una regola che viene chiamata **predittore** o **ipotesi**. Successivamente, questo predittore viene utilizzato nella fase di inferenza, in cui il sistema elabora nuovi dati e fornisce una risposta basata su quanto appreso.
#### Fase di inferenza
Dopo l’addestramento del modello, si passa alla fase di **inferenza**, in cui il modello utilizza i dati di test (nuovi esempi non etichettati) per fare previsioni.
Il dataset di test è privo di etichette, poiché lo scopo dell’inferenza è proprio quello di prevedere l’output corretto. Le etichette generate dal modello sono il risultato della sua ipotesi e la qualità del modello dipende dalla correttezza di queste previsioni.
Nel framework del machine learning, possiamo pensare a un algoritmo di apprendimento come a un **meta-algoritmo**, il cui scopo è generare una funzione predittiva capace di risolvere il task su nuovi dati.
## Esempio pratico: classificazione della frutta
![[Pasted image 20250307114828.png]]
Immaginiamo di trovarci in un supermercato che deve decidere se acquistare o meno un determinato tipo di frutta. Per farlo, possiamo trattare ogni frutto come un dato e analizzarne alcune caratteristiche numeriche.
Supponiamo di voler classificare i frutti come **"buoni"** o **"cattivi"**, basandoci su attributi come:
- **Colore**
- **Consistenza**
Il nostro obiettivo è creare un **modello di classificazione** che, data l’osservazione di un nuovo frutto, sia in grado di prevederne la qualità.
### Struttura del training set
Il dataset di addestramento ($\mathbb D$) può essere rappresentato in termini matematici nel seguente modo: $$\mathbb D = \{(x_1,y_1), (x_2, y_2), \dots, (x_n, y_n)\}$$Dove:
- $x_i$ è il vettore degli attributi del frutto $i$ (es. colore e consistenza)[^5]
- $y_i$ è l'etichetta associata al frutto $i$, che indica se è buono ($y = 1$) o cattivo ($y = 0$)
Se consideriamo due caratteristiche per ogni frutto (colore e consistenza), il nostro vettore di input sarà: $$x_i = (x_{i1}, x_{i2})$$Dove:
- $x_{i1}$ rappresenta il colore del frutto $i$
- $x_{i2}$ rappresenta la consistenza del frutto $i$
L'algoritmo di machine learning utilizzerà questi dati per apprendere una funzione di decisione che gli permetterà di classificare nuovi frutti in base alle stesse caratteristiche.
Dopo aver definito il problema e le sue componenti, possiamo porci tre domande fondamentali che guideranno la nostra esplorazione del machine learning:
1. **Come possiamo rappresentare i dati in modo efficace per l’apprendimento automatico?**
2. **Quale algoritmo è più adatto per il nostro problema?**
3. **Come possiamo valutare la qualità delle nostre previsioni?**
Queste domande costituiscono la base su cui costruire una comprensione solida del machine learning e dei suoi strumenti principali.
### Influenza del training set e la valutazione dei modelli di machine learning
#### Tre domande fondamentali nel machine learning
![[Pasted image 20250307120808.png]]
Quando sviluppiamo un modello di machine learning, dobbiamo rispondere a tre domande fondamentali:
1. **In che modo il training set influenza l’output del modello?**  
    Il training set rappresenta l’esperienza del sistema e influisce direttamente sulle decisioni che il modello prenderà in futuro. È fondamentale capire in che misura la qualità e la quantità dei dati di addestramento determinano le prestazioni del modello.
2. **Come possiamo automatizzare il processo di apprendimento?**  
    Questa domanda riguarda il passaggio dagli esempi forniti nel training set alla costruzione di un predittore. Affronteremo questo tema nei prossimi approfondimenti, analizzando vari algoritmi di apprendimento automatico.
3. **Come possiamo valutare la qualità di un predittore?**  
    Un predittore generato dal nostro framework di machine learning può essere più o meno accurato. Dobbiamo quindi sviluppare metriche per determinare se il modello è efficace o meno.
L’ambito dello **statistical learning** si occupa principalmente delle prime e terze domande, mentre la seconda domanda viene affrontata attraverso lo studio di specifici algoritmi di apprendimento.
## Definizione formale del problema di apprendimento
### Dominio dei dati e generalizzazione
![[Pasted image 20250307121546.png]]
Nel machine learning, il nostro obiettivo è costruire un predittore che sia in grado di operare non solo sui dati di addestramento, ma su **qualsiasi dato appartenente al dominio considerato**.
- Nel caso della classificazione della frutta, il dominio dei dati comprende **tutti i frutti possibili** con le loro caratteristiche (colore, consistenza, etc.).
- Nel caso della previsione del prezzo delle case, il dominio dei dati include **tutte le abitazioni** caratterizzate da parametri come dimensione, numero di stanze, posizione geografica, ecc.
- Nel caso delle immagini mediche, il dominio include **tutte le immagini possibili** che possono essere analizzate dal modello.
Un modello efficace è in grado di generalizzare correttamente il proprio comportamento all’intero dominio dei dati, non solo agli esempi visti durante l’addestramento.
### Label Set e la tipologia di Task
Il label set varia a seconda del tipo di task:
- **Classificazione binaria**: le etichette assumono due valori, generalmente 0 e 1 (ad esempio, "buono" o "cattivo").
- **Classificazione multiclasse**: il numero di possibili etichette è pari al numero di classi da distinguere.
- **Regressione**: il label set appartiene a un sottoinsieme dei numeri reali, in quanto l’output è un valore continuo.
Nel machine learning, il compito del modello è associare ogni nuovo input a una corretta etichetta nel label set.
### Il predittore e la funzione di apprendimento
Una volta addestrato il modello, otteniamo una funzione predittiva $H$, che ha il compito di associare un inputo alla sua etichetta corrispondente.
- **Classificazione della frutta**: il predittore $H$ riceve in input i dati di un nuovo frutto e restituisce $H(x)$, che può essere 0 (frutto cattivo) o 1 (frutto buono).
- **Previsione del prezzo di una casa**: il predittore riceve i dati di una nuova casa e resistutisce un valore numerico $H(x)$ che rappresenta il prezzo stimato.
Formalmente, definiamo il predittore come: $$H: \lambda \rightarrow Y$$Dove:
- $X$ è il dominio dei dati (tutte le possibili caratteristiche degli oggetti analizzati)
- $Y$ è il label set (le possibili etichette o valori di output)
Indichiamo con $H_S$ l'ipotesi generata da un algoritmo di apprendimento addestrato su un training set $S$. Questo predittore viene poi utilizzato per fare inferenze su nuovi dati.
### Valutazione delle prestazioni di un modello
![[Pasted image 20250307122620.png]]
Un aspetto cruciale del machine learning è la **valutazione della qualità di un modello**. La domanda chiave è: **quanto bene il predittore generalizza sui nuovi dati?**
Il nostro obiettivo è misurare quanto accuratamente il modello fornisce le risposte corrette su tutto il dominio dei dati, e non solo sul training set.[^8]
#### Funzione obiettivo reale
Immaginiamo che esista una funzione ideale $f$, che rappresenta la **risposta corretta per ogni input** nel dominio. Tuttavia, questa funzione non è nota a priori e il nostro modello cerca di approssimarla il più possibile. 
Formalmente, possiamo definire la funzione reale[^6] di target come: $$f: X \rightarrow Y$$
L'obiettivo dell'algoritmo di apprendimento è trovare una funzione $H$ tale che: $$H(x) \approx f(x) \quad \forall x \in X$$Più $H(x)$ si avvicina a $f(x)$, migliore sarà il nostro modello.
### Stima dell'errore e rischio empirico nel machine learning
#### Il concetto di funzione ideale $f$
Nel contesto del machine learning, possiamo immaginare che esista una **funzione ideale $f$** che, dato un qualsiasi input, restituisce sempre la risposta corretta. Ad esempio: 
- Per la classificazione della frutta, $f$ dovrebbe essere in grado di dire con certezza se un frutto è **buono** o **cattivo**.
- Per la previsione del prezzo di una casa, $f$ dovrebbe restituire sempre il valore esatto di mercato dell'abitazione.
Tuttavia, nella realtà, questa funzione è **sconosciuta**. Se fosse nota, non avremmo bisogno di sviluppare algoritmi di apprendimento, poiché basterebbe utilizzarla direttamente per ottenere le risposte corrette.
Dato che $f$ è ignota, dobbiamo cercare di **approssimarla** con un modello $H$ appreso dai dati. L'obiettivo del machine learning è quindi trovare un predittore $H$ hce si discosti il meno possibile dalla funzione ideale $f$.
#### Errore di generalizzazione e rischio empirico
Un buon predittore è quello che ha **un errore di generalizzazione il più basso possibile**[^7]. L’errore di generalizzazione misura la capacità di $H$ di fare previsioni corrette su **tutto il dominio dei dati**, e non solo sugli esempi visti durante l'addestramento.
Purtroppo, non possiamo calcolare direttamente l’errore di generalizzazione, poiché la funzione $f$ è ignota. Quindi, dobbiamo stimare questo errore basandoci sui dati disponibili.
#### Definizione del rischio empirico 
![[Pasted image 20250307125820.png]]
Per valutare la qualità di un predittore, introduciamo il concetto di **rischio empirico**[^9] $R_S(H)$, che misura l'errore del modello sul training set: $$R_S(H) = \frac 1 m \sum_{i = 1}^m (H(x_i) \not = y_i)$$Dove:
- $m$ è la dimensione del training set $S$
- $x_i$ sono gli esempi del training set
- $y_i$ sono le etichette corrette
- $H(x_i)$ è la previsione del modello,
- ($H(x_i) \not = y_i$) è una funzione indicatrice che vale 1 se il modello ha sbagliato la previsione, 0 altrimenti.
In altre parole, il rischio empirico rappresenta la **percentuale di errori** commessi dal modello sui dati di addestramento[^10].
#### Utilizzo del rischio empirico per stimolare l'errore di generalizzazione
Poiché non possiamo calcolare direttamente l’errore di generalizzazione, **usiamo il rischio empirico come stima** di questo errore. Tuttavia, è importante sottolineare che:
- **Un rischio empirico basso non implica necessariamente una buona generalizzazione**. Un modello potrebbe adattarsi troppo ai dati di addestramento (**overfitting**) e performare male su nuovi dati.
- **Un rischio empirico nullo non significa che l’errore di generalizzazione sia nullo**. Ad esempio, un modello potrebbe memorizzare perfettamente i dati del training set senza aver imparato regole generali applicabili a nuovi dati.
Per questo motivo, il nostro obiettivo sarà **minimizzare il rischio empirico**, ma tenendo conto che in alcuni casi affidarsi solo a questo criterio può essere rischioso.
#### Esempio: classificazione della frutta e distribuzione dei dati
![[Pasted image 20250307131227.png]]
Immaginiamo di avere un dataset di frutta in cui ogni frutto è descritto da due caratteristiche normalizzate tra $0$ e $1$:
- **Colore**: tonalità della buccia
- **Consistenza**: morbidezza o durezza del frutto.
Supponiamo che la funzione $f$ sia tale che i **frutti buoni** siano contenuti all'interno di un rettangolo centrale, mentre quelli cattivi sono all'esterno.
#### Rappresentazione geometrica
Possiamo rappresentare i dati in un piano bidimensionale, dove ogni punto corrisponde a un frutto:
- I frutti con **consistenza troppo alta o troppo bassa** non sono buoni.
- I frutti con **colore troppo chiaro o troppo scuro** non sono buoni.
- I frutti che hanno valori intermedi per entrambe le caratteristiche sono considerati buoni.
Se definiamo il rettangolo centrale come avente un’**area pari a 0.5**, possiamo visualizzare questa distribuzione come segue:$$\text{Regione centrale} \Rightarrow \text{frutti buoni}$$$$\text{Regione esterna} \Rightarrow \text{frutti cattivi}$$Un modello di classificazione cercherà di **tracciare un confine decisionale** che separi il più possibile queste due classi, minimizzando il rischio empirico.
### Ottimizzazione delle ipotesi e limitazioni del rischio empirico
#### Definizione del problema
Abbiamo definito il nostro problema in un contesto geometrico rappresentando i dati su un piano bidimensionale con coordinate normalizzate tra 0 e 1. Supponiamo che i frutti **buoni** siano contenuti all'interno di un **quadrato centrale**, mentre quelli **cattivi** si trovino all'esterno.
#### Distribuzione dei dati
![[Pasted image 20250307131428.png]]
- L’**area del quadrato centrale** è pari a **0.5**.
- Di conseguenza, anche l’area della regione esterna è pari a **0.5**.
- L’algoritmo di apprendimento **non vede direttamente la distribuzione reale**, ma solo un sottoinsieme casuale dei dati, ovvero il training set.
Un modello di machine learning dovrà quindi costruire una funzione predittiva basandosi solo sugli esempi forniti, senza avere accesso alla distribuzione completa dei dati.
#### Ipotesi e errori del modello
![[Pasted image 20250307132104.png]]
Consideriamo ora il comportamento di un algoritmo di apprendimento.
Una possibile ipotesi potrebbe essere quella di **rispondere correttamente solo per i dati già visti nel training set** e assegnare un’etichetta casuale agli altri. Questa strategia, tuttavia, porta a risultati poco soddisfacenti, perché il modello non è in grado di generalizzare.
Un'altra ipotesi ancora più estrema sarebbe **predire sempre la stessa classe**, ad esempio classificare ogni frutto come "cattivo". In questo caso:
- **Errore empirico = 0**, perché il modello classifica perfettamente tutti i dati del training set.
- **Errore di generalizzazione = 0.5**, poiché il modello sbaglia la metà dei dati dell’intero dominio.
In altre parole, il modello si comporta come se **lanciasse una moneta per decidere la classificazione di un frutto**, il che significa che **non sta imparando nulla di utile**.
##### Interpretazione dell'errore empirico
$$R_S(H) = \frac 1 m \sum_{i = 1}^m (H(x_i) \not = y_i)$$Abbiamo visto che minimizzare il rischio empirico significa **scegliere l’ipotesi che commette meno errori sul training set**. Tuttavia, un modello con errore empirico nullo **non è necessariamente un buon modello**, perché potrebbe non generalizzare bene sui nuovi dati.
#### Limitazioni dell'approccio basato sul solo rischio empirico
Abbiamo visto che se ci affidiamo esclusivamente alla minimizzazione del rischio empirico, possiamo ottenere soluzioni inefficaci. Per esempio:
- Un modello che **memorizza perfettamente i dati del training set** (overfitting) potrebbe avere errore empirico nullo, ma errore di generalizzazione elevato.
- Un modello che **assegna casualmente le etichette** potrebbe avere un errore empirico basso, ma non fornire informazioni significative.
Per evitare questi problemi, dobbiamo **vincolare la scelta dell’ipotesi** all’interno di una **classe di funzioni ammissibili**, invece di scegliere qualsiasi ipotesi che minimizza il rischio empirico.
##### Vincolare la classe di ipotesi
![[Pasted image 20250307134247.png]]
Per migliorare la qualità del modello, non possiamo considerare **tutte le possibili ipotesi**, ma dobbiamo restringere la scelta a una classe più specifica.
- Invece di prendere una **qualsiasi funzione $H$** che minimizza il rischio empirico, scegliamo $H$ **da una specifica classe di funzioni** $\mathbb H$.
- Il nostro nuovo obiettivo diventerà quindi: $$H^* = \text {arg} \min R_s(H)$$
Dove $H^*$ è la migliore ipotesi all'interno della classe $\mathbb H$.
#### Esempio: ipotesi basate su rettangoli
Supponiamo di limitare la classe di ipotesi a funzioni che dividono il piano in rettangoli:
1. All’interno del rettangolo, il modello predice **"buono"**.
2. All’esterno del rettangolo, il modello predice **"cattivo"**.
Poiché sappiamo che la **vera regola** segue questa struttura, possiamo dire che la **classe di ipotesi scelta contiene la soluzione ideale**. Tuttavia, in un problema reale, non avremmo questa informazione, quindi la scelta della classe di ipotesi è una decisione critica.
#### Minimizzazione del rischio empirico e garanzie di generalizzazione
##### Scelta della migliore ipotesi
![[Pasted image 20250307141420.png]]
Immaginiamo di poter disegnare **diversi rettangoli** per separare i frutti buoni da quelli cattivi nel nostro dataset. Ogni rettangolo che contiene **tutti i frutti buoni noti** e esclude **tutti i frutti cattivi noti** è una possibile ipotesi che **minimizza il rischio empirico**.
Tuttavia, tra queste ipotesi, solo una è quella **ottimale anche in termini di errore di generalizzazione**, ovvero quella che si avvicina di più alla **vera funzione** $f$ che distingue correttamente tutti i frutti del dominio.
##### Problema della funzione ideale
Il problema principale è che **non conosciamo la funzione ideale** $f$, quindi non possiamo sapere in anticipo quale sia il rettangolo ottimale. Tuttavia, possiamo affermare che **qualsiasi rettangolo che minimizza il rischio empirico sarà comunque vicino alla soluzione ideale**.
Intuitivamente, anche se l’algoritmo non individua esattamente la funzione perfetta, un modello che **minimizza il rischio empirico senza allontanarsi troppo dalla soluzione ideale** avrà comunque buone capacità di generalizzazione.
##### Condizioni per garantire una buona generalizzazione
A questo punto, la domanda chiave è:  
**Quali proprietà deve avere un modello per garantire che generalizzi bene anche su dati mai visti?**
Abbiamo osservato che minimizzare il rischio empirico è un buon punto di partenza, ma non è sufficiente. Per garantire una buona generalizzazione, è necessario soddisfare alcune condizioni:
1. **Capacità di rappresentazione della classe di ipotesi**
    - La classe di ipotesi deve essere abbastanza **flessibile** da contenere una buona approssimazione della funzione ideale.
    - Se la classe di ipotesi è troppo **ristretta**, il modello potrebbe non essere in grado di rappresentare correttamente la realtà (**underfitting**).
2. **Controllo della complessità del modello**
    - Se la classe di ipotesi è troppo **complessa**, il modello rischia di adattarsi troppo ai dati di addestramento e perdere capacità di generalizzazione (**overfitting**).
    - Un buon compromesso è trovare una classe di ipotesi che sia **abbastanza espressiva**, ma che non sia eccessivamente dettagliata rispetto ai dati disponibili.
3. **Dimensione del dataset**
    - Maggiore è il numero di esempi nel training set, più il rischio empirico diventa una stima affidabile dell’errore di generalizzazione.
    - Con pochi dati, il modello potrebbe imparare **coincidenze casuali** invece di regole generali.
Dopo questa prima analisi, ci poniamo la domanda:  
**Quali strumenti matematici possiamo utilizzare per quantificare e controllare la capacità di generalizzazione di un modello?**
### Concetti chiave per la generalizzazione: accuratezza, confidenza e ipotesi di apprendimento
#### Due parametri fondamentali: accuratezza e confidenza
![[Pasted image 20250307211845.png]]
Quando valutiamo la qualità di un modello di machine learning, dobbiamo considerare due parametri fondamentali:
1. **Accuratezza** ($\epsilon$)
	1. Indica quanto **errore di generalizzazione** siamo disposti ad accettare
	2. Vogliamo che l'errore del modello sia **minore** o **uguale a $\epsilon$**
	3. Se impostiamo $\epsilon = 0.1$, significa che accettiamo che il modello possa sbagliare al massimo nel **10% dei casi**.
2. **Confidenza** ($1 - \delta$)
	1. Esprime con quale probabilità ci aspettiamo che il modello rispetti il limite di errore prefissato.
	2. Se scegliamo una **confidenza del 90%** ($1 - \delta = 0.9$), significa che se ripetiamo l'esperimento più volte, **9 volte su 10 il modello avrà un errore inferiore a $\epsilon$**
In termini probabilistici, vogliamo che: $$P(\text{errore di generalizzazione} \leq \epsilon) \geq 1 - \delta$$**Esempio**: se fissiamo $\epsilon = 0.1$ e $\delta = 0.1$, significa che nel **90% dei casi** ($1 - \delta = 0.9$) il nostro modello avrà un errore di **meno del 10%** sul dominio totale.
#### Problema dell'approssimazione e la probabilità di ottenere un buon predittore
Esistono due problemi principali nel machine learning:
- **Il problema dell’accuratezza**: riguarda la qualità del modello, ovvero quanto bene riesce a generalizzare.
- **Il problema della confidenza**: riguarda la probabilità con cui otteniamo un modello che soddisfa il vincolo di accuratezza.
Questi due problemi sono strettamente collegati: vogliamo trovare un predittore che sia **sufficientemente accurato** con **alta probabilità**.
Per formalizzare questo concetto, esiste un **teorema fondamentale**, che fornisce stime sulla relazione tra accuratezza, confidenza e dimensione del training set. Questo teorema stabilisce un **bound** per l’errore di generalizzazione, permettendoci di capire **quanti dati sono necessari** per ottenere un modello affidabile.
##### Condizioni per garantire un buon modello
Il teorema che stiamo per introdurre si basa su alcune ipotesi. Anche se non sono strettamente necessarie, se queste condizioni sono soddisfatte, possiamo ottenere garanzie matematiche sulla qualità del modello.
1. **Esistenza di una funzione ideale nella classe di ipotesi**
	1. Presupponiamo che **esista** almeno un'ipotesi $H^*$ nella classe di ipotesi scelta che ha **errore di generalizzazione nullo**
	2. In altre parole, ci assicuriamo che la classe di ipotesi sia abbastanza espressiva da contenere una soluzione perfetta
	3. Se scegliamo una classe di ipotesi troppo ristretta, potrebbe non esistere alcun $H^*$ con errore zero.
	Esempio:
	- Se scegliamo come classe di ipotesi i **rettangoli**, possiamo trovare un rettangolo che separa perfettamente i frutti buoni da quelli cattivi.
	- Se invece scegliessimo solo **linee orizzontali**, non potremmo mai ottenere un’ipotesi con errore zero, perché non potremmo separare correttamente i dati.
2. **Indipendenza dei dati (i.i.d.)**
	- Gli esempi nel training set devono essere **indipendenti** e **seguire la stessa distribuzione di probabilità**.
	- Questa condizione garantisce che il training set sia un campione rappresentativo dell’intero dominio.
**Cosa significa in pratica?**
- Se stiamo analizzando la qualità della frutta, ogni frutto viene campionato indipendentemente dagli altri.
- Se i dati non fossero indipendenti (ad esempio, se prendessimo solo frutti dallo stesso albero), il modello potrebbe imparare regole specifiche che non valgono in generale.
#### Dimensione del training set e garanzie di generalizzazione
##### L'indipendenza dei dati: una condizione ideale ma non sempre realistica
Abbiamo visto che un’ipotesi chiave nei modelli di machine learning è che i dati siano **indipendenti e identicamente distribuiti (i.i.d.)**. Tuttavia, nella pratica, questa condizione spesso non è del tutto vera.
Ad esempio:
- **Nel caso delle piante**: Se due piante crescono vicine, potrebbero influenzarsi a vicenda, rendendo difficile considerarle completamente indipendenti.
- **Nel caso delle case**: Il prezzo di un’abitazione può dipendere dal prezzo delle case circostanti, creando una correlazione tra gli esempi nel dataset.
Sebbene questa ipotesi non sia sempre perfettamente rispettata nel mondo reale, è una **semplificazione necessaria** per poter formulare garanzie matematiche sulla generalizzazione del modello.
##### La dimensione finita della classe di ipotesi
Un’altra ipotesi importante riguarda la **dimensione della classe di ipotesi** da cui scegliamo il nostro modello.
- Se la classe di ipotesi contiene **un numero finito di elementi**, possiamo controllare meglio la generalizzazione.
- Tuttavia, nella realtà, molte classi di ipotesi sono infinite. Ad esempio, se vogliamo rappresentare la separazione tra frutti buoni e cattivi con un rettangolo, ci sono **infiniti possibili rettangoli**.
Per affrontare questo problema, introduciamo una formula che determina **quanto deve essere grande il training set** affinché il nostro modello generalizzi bene.
#### Formula per la dimensione del training set
![[Pasted image 20250307213221.png]]
Il numero minimo di esempi $M$ necessario per garantire una buona generalizzazione è dato dalla formula: $$M \geq \frac{\log|\mathbb H| + \log \frac{1}{\delta}}{\epsilon}$$Dove:
- $|\mathbb H|$ è **dimensione della classe di ipotesi** (il numero di modelli possibili tra cui possiamo scegliere).
- $\delta$ è il livello di **confidenza** (probabilità di ottenere un buon modello).
- $\epsilon$ è l'**errore massimo tollerato** 
##### Interpretazione
Se vogliamo **ridurre l’errore (**$\epsilon$), dobbiamo **aumentare la dimensione del training set** ($M$)
Se vogliamo **aumentare la confidenza** $1 - \delta$, dobbiamo **avere più dati**.
Se la classe di ipotesi $\mathbb H$ è molto grande, sarà necessario **un numero maggiore di esempi per ottenere un buon modello**.
### Effetti della complessità del modello sulla dimensione del training set
![[Pasted image 20250307214110.png]]
#### 1. Più complessa è la classe di ipotesi, più dati sono necessari
Se scegliamo una classe di ipotesi molto ampia, il nostro modello avrà maggiore capacità di esprimere relazioni complesse tra i dati. Tuttavia, la formula mostra che **più grande è** $|\mathbb H|$, **più esempi sono necessari**.
Esempio:
- Se consideriamo solo **ipotesi basate su rette**, il numero di ipotesi è relativamente piccolo e richiediamo pochi dati.
- Se consideriamo **ipotesi basate su polinomi di grado elevato**, il numero di ipotesi cresce, e avremo bisogno di più dati per evitare l’overfitting.
#### 2. Maggiore accuratezza richiede più dati
Se vogliamo che il nostro modello abbia un errore molto basso ($\epsilon$ piccolo), dobbiamo aumentare la dimensione del dataset. Questo è intuitivo: **più vogliamo che il modello sia preciso, più esempi dobbiamo fornire**.
#### 3. Aumentare la confidenza richiede più dati.
Se vogliamo avere una confidenza molto alta ($\delta$ piccolo), dobbiamo aumentare il numero di esempi nel training set. In altre parole, se voglaimo ridurre il rischio di ottenere un modello poco accurato, dobbiamo raccogliere più dati.
#### Gestione della complessità della classe di ipotesi e il problema della non separabilità
##### Più dati consentono di utilizzare modelli più complessi
Abbiamo visto che un numero maggiore di esempi nel training set consente di gestire classi di ipotesi più ricche, ottenendo modelli più accurati con maggiore confidenza nelle previsioni.
Tuttavia, abbiamo anche introdotto il concetto di **classe di ipotesi finita**, affermando che nel nostro esempio la classe di ipotesi (insieme di rettangoli) era tecnicamente infinita.
##### Discretizzazione della classe di ipotesi
Nella teoria, possiamo disegnare un numero infinito di rettangoli nel piano. Tuttavia, in un computer, i numeri sono rappresentati con precisione finita, quindi il numero di rettangoli effettivamente **rappresentabili** è finito.
Questa discrepanza tra teoria e implementazione pratica permette di applicare i teoremi sulla generalizzazione anche a classi di ipotesi apparentemente infinite. In altre parole, un modello computazionale ha sempre una capacità finita, anche se nella teoria stiamo lavorando con un dominio continuo.
Tuttavia, l’**ipotesi di cardinalità finita della classe di ipotesi** può essere rimossa. Esistono estensioni dei teoremi di apprendimento che permettono di lavorare con **classi di ipotesi infinite**, anche se richiedono condizioni matematiche più complesse.
#### Importanza del vincolo sulla classe di ipotesi
Un punto fondamentale è che, indipendentemente dalla dimensione della classe di ipotesi, **dobbiamo sempre imporre un vincolo sulla sua complessità**.
- Se non limitiamo la classe di ipotesi, il rischio empirico può essere **minimizzato fino a zero**, ma senza garanzie di buona generalizzazione (**overfitting**).
- Il problema dell’overfitting non è legato al caso specifico dei rettangoli, ma è un problema generale di machine learning.
Dunque, **anche se possiamo rimuovere l’ipotesi di cardinalità finita della classe di ipotesi, non possiamo eliminare la necessità di imporre vincoli sulla complessità del modello**.
##### Problema della non separabilità dei dati
![[Pasted image 20250307214625.png]]
Fino a questo punto, abbiamo assunto che esistesse **un predittore perfetto** all’interno della nostra classe di ipotesi. Nel caso dei frutti, abbiamo supposto che:
- Un frutto con determinate caratteristiche (colore e consistenza) fosse sempre **buono** oppure **cattivo**.
Nella realtà, questa assunzione non è sempre valida. Possiamo facilmente immaginare situazioni in cui **due frutti con lo stesso colore e la stessa consistenza** appartengano a classi diverse (uno buono, l’altro cattivo).
###### Perchè accade questo?
- **Gli attributi utilizzati potrebbero non essere sufficienti** a distinguere correttamente le classi.
    - Ad esempio, se aggiungessimo altri fattori come il **tempo di maturazione**, potremmo ottenere una separazione più netta tra frutti buoni e cattivi.
- **Anche in teoria, alcuni dati potrebbero non essere separabili**.
    - Se due frutti hanno esattamente lo stesso colore e consistenza, ma uno è buono e l’altro no, **nessun algoritmo** potrà mai fornire una classificazione perfetta.
#### Nuova prospettiva: modelli probabilistici
Se i dati non sono perfettamente separabili, non possiamo più pensare alla classificazione come una **funzione deterministica**, che assegna sempre la stessa etichetta a un dato input.
Dobbiamo invece adottare una prospettiva **probabilistica**, in cui:
- Per ogni input $x$ (es. colore e consistenza di un frutto), esiste una probabilità $P(y|x)$ che il frutto sia **buono** o **cattivo**.
- Il nostro modello cerca di **stimare questa probabilità**, anziché fornire una risposta categorica.
Questa visione più realistica permette di modellare situazioni in cui non esiste una separazione netta tra classi.
### Il classificatore bayesiano e l'apprendimento agnostico
![[Pasted image 20250308004106.png]]
#### Il concetto di classificatore ottimo
Abbiamo visto che, in generale, **non esiste un classificatore con errore di generalizzazione nullo**. Tuttavia, possiamo definire un classificatore teorico che ha l’errore più basso possibile: il **classificatore bayesiano**.
L’idea alla base del classificatore bayesiano è semplice:
- Per ogni punto del dominio, esso assegna l’etichetta che ha la **probabilità più alta** di essere corretta.
- Se conoscessimo la distribuzione delle classi nel dominio, potremmo determinare **sempre** la classe più probabile per ogni dato in ingresso.
#### Esempio di classificazione probabilistica
![[Pasted image 20250308004158.png]]
Immaginiamo di avere un frutto con una certa tonalità di colore. Supponiamo che la probabilità che il frutto sia **buono** dipenda dal colore.
- Se per un certo valore di colore la probabilità che il frutto sia **buono** è maggiore della probabilità che sia **cattivo**, il classificatore bayesiano assegnerà l’etichetta **buono**.
- Se invece la probabilità che sia **cattivo** è maggiore, assegnerà l’etichetta **cattivo**.
Anche il classificatore bayesiano può **sbagliare**, perché ci possono essere frutti appartenenti alla classe meno probabile. Tuttavia, si può dimostrare che **nessun altro classificatore può fare meglio**, in termini di errore atteso.
#### Limitazioni del classificatore Bayesiano
Il problema principale è che **nella pratica non conosciamo la distribuzione reale delle classi**.
- Se conoscessimo la funzione che mappa i dati nelle classi con certezza, non avremmo bisogno di alcun algoritmo di apprendimento.
- Ma, poiché la distribuzione dei dati è **ignota**, dobbiamo approssimarla con un modello di apprendimento automatico.
Quindi, anche se il classificatore bayesiano rappresenta **il miglior modello teorico possibile**, nella realtà non possiamo costruirlo direttamente.
##### L'apprendimento PAC (Probably Approximately Correct) e l'apprendimento agnostico
Abbiamo visto in precedenza il concetto di **apprendimento PAC**, che garantisce che con una certa confidenza ($1 - \delta$) l'errore del modello sia inferiore a un valore $\epsilon$.
Questa formulazione assumeva che **esistesse una ipotesi perfetta all’interno della classe di ipotesi considerata**, ovvero una funzione in grado di separare perfettamente le classi.
Ma cosa succede se **non esiste un’ipotesi con errore zero**?
##### Apprendimento agnostico
![[Pasted image 20250308004216.png]]
L’**apprendimento agnostico** è una versione più generale del teorema PAC, in cui **non assumiamo l’esistenza di un’ipotesi perfetta**.
- Non cerchiamo più una funzione che **riduca l’errore a zero**, ma che si **avvicini il più possibile al miglior modello disponibile** nella classe di ipotesi considerata.
- In altre parole, **cerchiamo di minimizzare la distanza dal miglior classificatore possibile nella nostra classe di ipotesi**.
La nuova garanzia diventa: $$P(\text{errore di generalizzazione di }H_s \leq \min_{H \in \mathbb H} \text{errore di generalizzazione} + \epsilon) \geq 1 - \delta$$
###### Interpretazione
- Invece di garantire che il nostro modello abbia un errore inferiore a $\epsilon$ garantiamo che il suo errore **non sia superiore al minimo errore possibile all’interno della classe di ipotesi, più un margine** $\epsilon$ 
- In pratica, non possiamo più pretendere di ottenere un errore arbitrariamente basso: **possiamo solo cercare di avvicinarci al miglior modello disponibile** nella nostra classe di ipotesi.
##### Differenze tra apprendimento PAC e apprendimento agnostico
|**Aspetto**|**Apprendimento PAC**|**Apprendimento Agnostico**|
|---|---|---|
|**Ipotesi perfetta**|Si assume che esista una funzione perfetta nella classe di ipotesi.|Non si assume che esista un modello perfetto.|
|**Errore obiettivo**|Il modello può avvicinarsi a **errore zero**.|Il modello può avvicinarsi solo al **miglior errore possibile nella classe di ipotesi**.|
|**Condizioni**|Si assume una separazione netta tra le classi.|Si permette la sovrapposizione delle classi.|
#### Dalla realizzabilità all'apprendimento su classi infinite
![[Pasted image 20250308004226.png]]
##### Nuova interpretazione dell'errore di generalizzazione
Abbiamo visto che l’assunzione di **realizzabilità** non è più assoluta:
- Non cerchiamo più un’ipotesi con **errore di generalizzazione nullo**.
- Ora valutiamo **quanto il nostro modello si avvicina all’ipotesi migliore** all’interno della classe di ipotesi scelta.
Non misuriamo più **quanto il nostro modello si avvicina a un errore zero**, ma piuttosto **quanto si avvicina alla migliore soluzione possibile** per la classe di ipotesi che stiamo considerando.
##### Verso le classi di ipotesi infinite
Fino a questo punto, abbiamo lavorato con l’ipotesi che la classe di modelli fosse **finita**, ma nella realtà la maggior parte delle classi di ipotesi è **infinita**.
- Nei prossimi approfondimenti studieremo **classi di ipotesi reali**, cioè modelli effettivamente utilizzabili nella pratica.
- Analizzeremo come **passare dalla classe di ipotesi al miglior modello possibile** (il cuore dell’apprendimento automatico).
- Scopriremo che **tutte le classi di ipotesi che utilizziamo sono infinite** o **quasi infinite**.
##### Teorema PAC su classi infinite
Esiste una versione del teorema PAC che fornisce **garanzie di generalizzazione** anche nel caso di **classi di ipotesi infinite**. Se qualcuno di voi ha trovato strano che il teorema iniziale parlasse di classi finite, mentre nella pratica lavoriamo con classi infinite, sappiate che **esistono risultati matematici che garantiscono l’apprendimento anche in questi casi**.
Tuttavia, esistono classi di ipotesi **non apprendibili** (**unlearnable**) per cui non è possibile ottenere modelli affidabili, indipendentemente dalla quantità di dati.
##### Dalla classificazione alla regressione
Finora abbiamo parlato principalmente di **classificazione binaria**, ma possiamo estendere i concetti anche ad altri tipi di problemi, come la **classificazione multiclasse** e la **regressione**.
##### Classificazione multiclasse
Nella classificazione binaria, l’etichetta può assumere due valori ($0, 1$ o $-1, 1$). Nella **classificazione multiclasse**, invece, esistono **più categorie** e l’output del modello è un valore discreto che indica la classe di appartenenza.
Esempio:
- In un dataset di frutta, invece di classificare solo **"buono" o "cattivo"**, potremmo distinguere tra **"acerbo", "maturo" e "marcio"**.
In questo caso, il modello dovrà prevedere **una delle tre classi possibili** invece di una semplice decisione binaria.
### Regressione: un approccio differente
Nella **regressione**, invece di assegnare un’etichetta discreta, il modello prevede **un valore numerico continuo**.
**Esempio:**
- Supponiamo di voler prevedere il prezzo di una casa. Se il valore reale è **100.000 euro**, il modello potrebbe stimare **95.000 euro** o **110.000 euro**.
- Diversamente dalla classificazione, qui non esiste una "classe corretta", ma vogliamo **ridurre il più possibile l’errore tra la previsione e il valore reale**.
#### Come misurare l'Errore nella regressione?
Nella classificazione, misuriamo l’errore contando il numero di previsioni errate.
Nella regressione, invece, misuriamo **di quanto** il valore previsto è distante dal valore reale.
Un modo comune per quantificare questo errore è l’**errore quadratico medio (MSE - Mean Squared Error)**: $$\text{MSE} = \frac 1 m \sum_{i = 1}^m (y_i - \hat y_i)^2$$Dove:
- $y_i$ è il valore reale dell'esempio $i$
- $\hat y_i$ è il valore predetto dal modello
- $m$ è il numero totale di esempi nel dataset
L’**errore quadratico medio** penalizza di più gli errori grandi:
- Se predico **95.000 invece di 100.000**, l’errore sarà piccolo.
- Se predico **200.000 invece di 100.000**, l’errore sarà molto grande.
Questo criterio permette di dare più importanza agli errori più significativi.

[^1]: Si vuole generalizzare il più possibile un'esperienza per risolvere compiti sempre più variegati a diversi, aumentando esponenzialmente l'efficienza della macchina

[^2]: NB, la "x" rappresenta in questo caso una singola variabile indipendente, volendo mettere in relazioni più attributi si dovrebbe avere una funzione del tipo $\hat y$ (valore da stimare) = $f(x_{1}, x_{2}, \dots, x_{n})$

[^3]: La classificazione binaria viene indicato con una maschera binaria (0, 1), il cui bit ne rappresenta il valore della label.
	

[^4]: L'assegnazione di una maschera numerica intera a ogni label (label encoding) crea però una relazione ordinale fra i dati, creando un bias al valore più grande o piccolo a seconda dell'assegnazione. Questo viene risolto utilizzando la "one-hot encoding".

[^5]: Un vettore di attributi è tutta la serie di attributi che vengono utilizzati per la predizione della classe o del valore continuo

[^6]: Questa non è una funzione di approssimazione, ma la reale funzione che esprime con 100% di accuratezza e precisione la predizione di tutte le tuple

[^7]: Un modello di predizione accurato e preciso al 100% molte volte è indicatore di overfitting e/o con un bias nei dati; questo risulterà quindi fallace con dati diversi da quello di addestramento

[^8]: Nella diapositiva si vede la funzione $L_{D}(h) = \mathbb P[h(x) \not = f(x)]$, dove:
	1. $L_{D}(h)$ è l'errore di generalizzazione dell'ipotesi $h$, riferita al punto $x$
	2. $h(x)$ è la classe predetta dal modello costruito
	3. $f(x)$ è la vera etichetta dalla funzione reale
	4. $\mathbb P [h(x) \not = f(x)]$ è la probabilità che l'etichetta predetta dal modello sia diversa da quella reale

[^9]: Nella diapositiva si vede la funzione $L_{S}(h) = \frac{|\{x_{i} : h(x_{i} \not = y_{i})\}|}{m}$
	Dove:
	- $|x_{i}: h(x_{i} \not = y_{i})|$ è la cardinalità (il numero totale) dei punti del training set che non sono stati predetti correttamente.
	- $x_{i}: h(x_{i} \not = y_{i}) = \begin{cases} 1 \quad \text{se il valore non è stato predetto correttamente}\\ 0 \quad \text{altrimenti}\end{cases}$
	- $m$ è la totalità degli elementi nel training set

[^10]: NB. scrivere la funzione in questo modo, o come nella slide, dà lo stesso risultato: preferisco questa forma perchè più facile da scrivere in forma computazionale

[^11]: 

