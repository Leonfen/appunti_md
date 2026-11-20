# Sistemi deduttivi e logica proposizionale
Abbiamo iniziato il nostro percorso affrontando il tema dei **sistemi deduttivi** e delle **regole logiche**, costruendo un **modello formale** utile a descrivere sistemi noti come **basi di conoscenza** (_knowledge base_). Per rappresentare i fatti e le regole contenuti all’interno di queste basi, abbiamo adottato un **linguaggio formale**, appartenente al sistema della **logica proposizionale**.
## Algoritmi di inferenza e deduzione
In questo contesto, abbiamo analizzato due **algoritmi di inferenza**, ovvero metodi formali per dedurre nuove informazioni a partire da quelle già presenti nella base di conoscenza. Lo scopo di questi algoritmi è quello di produrre **nuovi enunciati logicamente derivabili**, mantenendo la coerenza e la validità logica del sistema.
## Limiti della logica proposizionale
![[image-106.png]]
Fin da subito abbiamo osservato alcuni **limiti** della logica proposizionale. In particolare, questo modello non è in grado di esprimere determinati tipi di enunciati. A titolo di esempio, consideriamo le seguenti frasi:
- "2 è un numero pari"
- "Se piove, allora le strade sono bagnate"
Questi sono esempi di proposizioni che **possono essere rappresentate** in logica proposizionale. Tuttavia, altri tipi di frasi **non sono rappresentabili**. Un caso esemplare è il seguente:
- "x + 1 = 2"
Questa espressione **non può essere valutata come vera o falsa** senza conoscere il valore specifico della variabile $x$. Di conseguenza, la logica proposizionale risulta inadeguata per gestire espressioni contenenti **variabili** o per rappresentare **enunciati generali o parametrici**.
# Introduzione alla variabili e al dominio
![[image-107.png]]
Per superare questa limitazione, si introduce un’estensione più potente della logica: la **logica del primo ordine** (o **logica predicativa**), che permette di trattare le **variabili** e gli **individui** appartenenti a un determinato **dominio**. Questo dominio può rappresentare, ad esempio, una popolazione o una classe di oggetti, come tutti gli studenti del terzo anno.
Nel nuovo linguaggio formale introdotto, distinguiamo diversi elementi:
![[image-108.png]]
- **Costanti**: Rappresentano individui specifici nel dominio (es. nomi propri come _Marco_, _Anna_, oppure numeri di matricola).
- **Variabili**: Indicano individui generici e vengono rappresentate da lettere (es. $x, y, z$).
- **Predicati**: Rappresentano proprietà o relazioni che possono essere vere o false, applicate a costanti o variabili.
- **Funzioni**: Mappano elementi del dominio su altri elementi del dominio (es. la funzione _padre di_).
## Differenze tra proposizioni e predicati
A differenza delle **proposizioni** della logica proposizionale, i **predicati** nella logica del primo ordine sono più flessibili: 
- Applicati a **costanti**, descrivono **fatti specifici**
  Es. $\text{Studente(Marco)} \rightarrow$ "Marco è uno studente"
- Applicati a **variabili**, permettono di esprimere **proprietà generiche**. 
  Es. $\text{Studente}(x) \rightarrow$ "x è uno studente"
## Esempio di valutazione dipendente da variabili
Prendiamo la proposizione: $$x + 1 = 2$$Questa non ha un valore di verità assoluto, poiché **dipende dal valore della variabile** $x$. Se $x = 1$, l’enunciato è vero; altrimenti è falso. Questo tipo di proposizioni è esprimibile solo nella logica del primo ordine grazie all’introduzione delle **variabili**.
### Le funzioni nella logica del primo ordine
Le **funzioni** si differenziano dai predicati in quanto **non restituiscono un valore di verità**, ma **trasformano elementi del dominio in altri elementi dello stesso dominio**.
Per esempio, consideriamo la funzione: $$\text{Padre}(x)$$Qui, dato un individuo $x$, la funzione restituisce un altro individuo, ovvero il padre di $x$. In contrasto, un predicato come: $$\text{Fratello}(x, y)$$restituisce un valore booleano (vero o falso), e serve a valutare se $x$ e $y$ sono fratelli
### Funzioni e predicati: come rappresentare relazioni
Consideriamo la relazione “padre di”. Se abbiamo un insieme di individui, come per esempio i membri di una famiglia, e sappiamo che ogni figlia ha un padre ben definito, allora possiamo rappresentare la relazione **padre** come una **funzione**. In termini formali: $$\text{Padre}(x) = y$$Dove $x$ rappresenta la figlia e $y$ è l'individuo che ne è il padre.
### Elementi mantenuti dalla logica proposizionale
Nel passaggio dalla logica proposizionale alla **logica del primo ordine**, alcuni elementi vengono **mantenuti** inalterati. Tra questi vi sono i **connettivi logici**, che restano gli stessi sia in sintassi che in semantica:
- $\land$ (and)
- $\lor$ (or)
- $\lnot$ (not)
Questi connettivi servono a unire più frasi logiche, che nel caso della logica del primo ordine sono **predicati** applicati a variabili o costanti, piuttosto che semplici proposizioni atomiche.
### Quantificatori: estensione della logica del primo ordine
Un’aggiunta fondamentale della logica del primo ordine sono i **quantificatori**. I più importanti sono:
- **Quantificatore universale**: $\forall$ (per ogni)
- **Quantificatore esistenziale**: $\exists$ (esiste almeno uno)
Questi simboli permettono di formulare **enunciati generali** o **particolari** sui membri del dominio.
#### Utilità dei quantificatori
Il quantificatore **universale** $\forall$ serve per esprimere che **una certa proprietà vale per tutti gli elementi del dominio**, o per tutti gli elementi che soddisfano una determinata condizione.
Esempio: $$\forall x \, P(x)$$Significa: "per ogni $x$, vale la proprietà $P(x)$"
Il quantificatore **esistenziale** $\exists$ indica che **esiste almeno un elemento nel dominio** che soddisfa una certa proprietà. 
Esempio: $$\exists x \, P(x)$$Significa: "esiste almeno un $x$ tale che $P(x)$ è vero".
#### Relazione tra quantificatori: leggi di De Morgan
Anche nella logica del primo ordine esistono **regole formali** che descrivono la relazione tra quantificatori e negazioni, analoghe alle **leggi di De Morgan** che già conosciamo dalla logica proposizionale. In particolare: $$\forall x \, P(x) = \lnot \exists x \, \lnot P(x)$$Questa espressione significa che "per ogni $x$ vale $P(x)$" è logicamente equivalente a dire "non esiste un $x$ per cui non vale $P(x)$".
#### Analisi sintattica e semantica dell'espressione
Consideriamo l'enunciato: $$\forall x \, P(x)$$Dal punto di vista **sintattico**, questa formula è composta da: 
- Il **quantificatore** $\forall$
- Una **variabile** $x$
- Un **predicato** $P(x)$, che rappresenta una proprietà o condizione
In questo contesto, è importante distinguere tra predicati e funzioni: 
- Un **predicato** come $P(x)$ restituisce un valore di verità: vero o falso
- Una **funzione** come $f(x)$ restituisce **un altro elemento del dominio**, non un valore booleano. 
##### Equivalenze logiche: esempio esplicativo
Riprendiamo l’esempio: $$\forall x \, P(x) = \lnot \exists x \, \lnot P(x)$$Qui stiamo affermando che dire "tutti gli $x$ soddisfano la proprietà $P$" equivale a dire "non esiste alcun $x$ per il quale $P(x)$ è falso". 
Queste **equivalenze** sono fondamentali per manipolare correttamente le formule nei processi di **inferenza logica** e saranno approfondite con **esempi pratici** nei moduli successivi. 
## Definire il dominio della logica del primo ordine
![[image-109.png]]
Per poter modellare logicamente situazioni nel contesto di machine learning o sistemi intelligenti, dobbiamo prima individuare **quali siano gli elementi del dominio**. In questo caso, immaginiamo di lavorare nel contesto di un **corso di laurea in Medicina**, dove i soggetti coinvolti sono:
- **Gli esami** (es. _Anatomia_, _Biochimica_, _Intelligenza Artificiale_)
- **Gli studenti** iscritti al corso
Il nostro **dominio** sarà quindi l’insieme di tutti gli esami e di tutti gli studenti del corso. A partire da qui, possiamo costruire un linguaggio formale per descrivere proprietà e relazioni tra questi elementi.
### Costanti: nomi propri del dominio
Abbiamo bisogno di un insieme di **costanti**, che nel nostro linguaggio rappresentano i **nomi propri** degli elementi del dominio. Esempi:
- Costanti per gli **esami**: `"anatomia"`, `"biomateriali"`, `"intelligenza_artificiale"`
- Costanti per gli **studenti**: nomi e cognomi oppure identificatori univoci come le **matricole**
Nel contesto computazionale, ad esempio in un sistema implementato in **Python**, queste costanti saranno rappresentate come **stringhe**. Ciò rende semplice l'identificazione e la gestione di ciascun elemento del dominio all'interno del linguaggio formale.
### I predicati: descrivere proprietà e relazioni
I **predicati** sono espressioni logiche che possono essere vere o false a seconda degli elementi del dominio a cui vengono applicate. Ad esempio, possiamo definire:
- $\text{Esame}(x)$: vero se $x$ è un esame
- $\text{Studente}(x)$: vero se $x$ è uno studente
- $\text{Bocciato}(x)$: vero se $x$ è stato bocciato
Questi predicati sono fondamentali per disambiguare il significato delle nostre affermazioni logiche. Se, ad esempio, scrivessimo: $$\forall x \, \text{Bocciato}(x)$$saremmo in realtà affermando che **ogni elemento del dominio** — quindi sia gli studenti sia gli esami — è stato bocciato. Questo non ha senso, perché **non si può bocciare un esame**, ma solo uno studente.
### Uso dei predicati per specificare il sottoinsieme del dominio
Per esprimere correttamente un’affermazione come “ogni studente è stato bocciato”, dobbiamo restringere l’ambito del quantificatore utilizzando un **predicato filtrante**: $$\forall x (\text{Studente}(x) \rightarrow \text{Bocciato}(x))$$Oppure, in forma equivalente: $$\forall x((\text{Studente}(x)) \land \text{Bocciato}(x))$$In questo modo, specifichiamo che la proprietà $\text{Bocciato}(x)$ si applica solo agli $x$ che soddisfano anche $\text{Studente}(x)$. In questo modo evitiamo errori semantici come affermare che un **esame** possa essere bocciato.
#### Arietà di un predicato
Ogni predicato possiede una proprietà chiamata **arietà**, indicata tra parentesi dopo il nome del predicato. L’arietà rappresenta **il numero di argomenti** che il predicato richiede, ovvero **quanti elementi del dominio** devono essere forniti per poter valutare il predicato.
Esempi: 
- $\text{Studente}(x)$: arietà 1 (monadico)
- $\text{Supera}(x, y)$: arietà 2 (diadico), dove $x$ è uno studente e $y$ un esame. 
In notazione formale, possiamo scrivere: $$\text{Supera}(x, y) = \text{"Lo studente x ha superato l'esame y"}$$Questa distinzione è importante nel disegno dei sistemi logici e nella loro implementazione computazionale, poiché influisce sulla **semantica** e sulla **valutazione delle espressioni logiche**.
In sintesi, per costruire un linguaggio logico coerente e utile in ambito machine learning o AI simbolica:
1. Si definisce **il dominio** degli oggetti di interesse (es. studenti ed esami).
2. Si individuano **costanti** per riferirsi a individui specifici.
3. Si costruiscono **predicati** per descrivere proprietà e relazioni.
4. Si usano **quantificatori** per esprimere affermazioni generali o esistenziali.
5. Si definisce con precisione l’**arietà** dei predicati per evitare ambiguità.
Questo sistema permette di formulare conoscenze complesse in modo preciso e strutturato, base fondamentale per applicazioni logiche nell’ambito dell’apprendimento automatico.
##### Predicati di arietà 1 e aria binaria
Nel nostro linguaggio formale, i predicati come `Studente` e `Esame` sono predicati **unari** (arietà 1), poiché si applicano a **un solo elemento del dominio**. Ad esempio: $$Studente(x)$$è vero se $x$ è uno studente. Allo stesso modo: $$Esame(x)$$è vero se $x$ è un esame
Ora possiamo passare a predicati con **arietà superiore**, come nel caso del predicato `AumentaVoto`.
##### Esempio di predicato binario: `AumentaVoto`
Supponiamo di voler esprimere la relazione **“il voto di uno studente in un certo esame aumenta”**. In questo caso, il predicato `AumentaVoto` deve essere **binario**, perché coinvolge **due elementi del dominio**: uno studente e un esame. $$AumentaVoto(x, y)$$Dove:
- $x$ rappresenta lo studente
- $y$ rappresenta l'esame
La formula è **vera** se, nel contesto definito, il voto dello studente $x$ nell'esame $y$ è aumentato
###### Validità sintattica vs validità semantica
Nel nostro linguaggio, è possibile costruire frasi **sintatticamente corrette**, ma **semanticamente prive di significato**. Ad esempio: $$AumentaVoto(x) \land Studente(x)$$è una formula formalmente corretta, ma **semanticamente errata**, poiché `AumentaVoto` richiede **due argomenti**, non uno. Questo tipo di errore emerge solo **in fase di interpretazione semantica** e deve essere evitato nella costruzione di formule.
### Primo esempio di formula: tutti gli studenti hanno migliorato il voto in intelligenza artificiale
![[image-110.png]]
Frase in linguaggio naturale:
> "Il voto di tutti gli studenti nell’esame di Intelligenza Artificiale è aumentato"

Traduzione nel linguaggio logico: $$\forall x \, (Studente(x) \rightarrow AumentaVoto(x, \text{"intelligenza\_artificiale"}))$$
**Spiegazione della formula**:
- Usiamo il quantificatore universale $\forall x$ per riferirci a **tutti gli studenti**
- Applichiamo il predicato `Studente(x)` come filtro per restringere il dominio
- Applichiamo il predicato binario `AumentaVoto(x, "intelligenza_artificiale")`, dove `"intelligenza_artificiale"` è una **costante** che rappresenta l'esame.
### Seconda frase: ogni studente ha migliorato almeno un esame
Frase in linguaggio naturale:
> "Ogni studente ha aumentato il voto in almeno un esame"

Traduzione nel linguaggio logico: $$\forall x(Studente(x) \rightarrow \exists y (Esame(y) \land AumentaVoto(x, y)))$$**Spiegazione della formula**
- Per ogni $x$, se $x$ è uno studente, allora esiste almeno un $y$ (esame) tale che il voto dello studente $x$ è aumentato in $y$
- Questo utilizza sia un **quantificatore universale** ($\forall x$) che un **quantificatore esistenziale** ($\exists y$).
#### Confronto fra le due frasi
Domanda: **Qual è la relazione logica tra le due frasi precedenti?**
- La **prima formula** afferma che **tutti gli studenti** hanno aumentato il voto nello **stesso esame specifico** (Intelligenza Artificiale).
- La **seconda formula** afferma che **ogni studente** ha aumentato il voto in **almeno un esame qualsiasi**.
È evidente che: $$\forall x \, (Studente(x) \rightarrow AumentaVoto(x, \text{"intelligenza\_artificiale"})) \Rightarrow \forall x \, (Studente(x) \rightarrow \exists y \, (Esame(y) \land AumentaVoto(x, y)))$$In altre parole, **la prima implica la seconda**, ma **non vale il contrario**. Se ogni studente ha migliorato in un esame qualunque, non possiamo concludere che tutti lo abbiano fatto **nello stesso esame**.
Per costruire correttamente frasi nel linguaggio logico formale, dobbiamo seguire alcune regole:
- **Ogni quantificatore** deve essere seguito da una **variabile**.
- I **predicati** devono essere applicati a un numero corretto di **argomenti** (coerente con la loro arietà).
- Gli **argomenti** dei predicati possono essere:
    - **Costanti** (nomi propri come `"intelligenza_artificiale"`)
    - **Variabili** (nomi generici come $x$, $y$)
La valutazione finale della formula è **booleana**: ogni predicato restituisce **vero** o **falso**, in base alla sua interpretazione semantica.
#### Relazione logica tra le due frasi: implicazione
Consideriamo due formule logiche che rappresentano due scenari:
1. Ogni studente ha migliorato il voto in **un qualche esame**.
2. Ogni studente ha migliorato il voto **nello stesso esame**, per esempio _Intelligenza Artificiale_.
È importante capire che: $$\forall x(Studente(x) \rightarrow \exists y (Esame(y) \land AumentaVoto(x, y)))$$non implica: $$\forall x \, (Studente(x) \rightarrow AumentaVoto(x, \text{"intelligenza\_artificiale"}))$$Infatti, il primo enunciato può essere vero anche se gli studenti migliorano il proprio voto in **esami differenti** (es. uno in Informatica, un altro in Statistica), mentre il secondo impone che **tutti** abbiano migliorato in _Intelligenza Artificiale_. Dunque: $$\forall x \, (Studente(x) \rightarrow AumentaVoto(x, \text{"intelligenza\_artificiale"})) \Rightarrow \forall x \, (Studente(x) \rightarrow \exists y \, (Esame(y) \land AumentaVoto(x, y)))$$ma **non vale il contrario**.
#### Inversione dell'ordine dei quantificatori
La **struttura dei quantificatori** è fondamentale per determinare il significato semantico delle frasi. Le seguenti due formule: 
1. $\forall x \exists y P(x, y)$
2. $\exists y \forall x P(x, y)$
non sono equivalenti. La prima significa “**ogni studente** ha almeno **un esame** in cui migliora il voto”; la seconda significa “**esiste un esame** in cui **tutti** migliorano il voto”.
#### Modellare la causalità con un'implicazione
Consideriamo ora la frase:
> “Se la difficoltà di un esame aumenta e tutti gli studenti migliorano il loro voto in quell’esame, allora qualcuno ha copiato”.

##### Definizione dei predicati
Per esprimere questa frase, definiamo: 
- $AumentaDifficoltà(x)$: vero se la difficoltà dell'esame $x$ è aumentata
- $Studente(y)$: vero se $y$ è uno studente
- $AumentaVoto(y, x)$: vero se lo studente $y$ ha migliorato il voto nell'esame $x$
- $Copia(y, x)$: vero se lo studente $y$ ha copiato nell'esame $x$
##### Formula logica
$$\forall x (Esame(x) \land AumentaDifficoltà(x) \land[\forall y (Studente(y) \rightarrow AumentaVoto(y, x))] \rightarrow \exists z (Studente(z) \land Copia(z, x))$$
**Interpretazione**:
- Se per ogni esame $x$, la sua difficoltà è aumentata e **tutti gli studenti** hanno migliorato il voto in quell'esame.
- allora **esiste almeno uno studente** che ha copiato.
#### Gestione delle variabili: rinomina e ambiguità
Nella formulazione delle frasi logiche, è importante evitare **riutilizzo ambiguo** di variabili. Se in una stessa formula esistono più riferimenti a individui diversi, **dobbiamo usare variabili distinte**. Ad esempio, se $x$ rappresenta l'esame e $y$ lo studente, non possiamo poi riutilizzare $x$ per rappresentare anche lo studente in un'altra parte della formula. In quel caso, useremo ad esempio $z$ o $t$.
## Dominio dei numeri: funzioni e logica
![[image-111.png]]
Ora vogliamo affrontare una frase che la logica proposizionale **non riesce ad esprimere**, ma che invece la logica del primo ordine può gestire.
### Esempio di funzione
Domanda:
> "$x + 1 = 2$" è vera?

Questa frase ha senso solo se **il valore di** $x$ **è specificato**. In logica del primo ordine, possiamo esprimere questo tipo di proposizione nel **dominio die numeri naturali**, ovvero: $$\mathbb N = \{ 0, 1, 2, 3, \dots \}$$Possiamo esprimere, ad esempio: $$\exists x \in \mathbb N  \quad \text{tale che } x + 1 = 2$$oppure, più formalmente: $$\exists x(x + 1 = 2)$$Questa è un’affermazione vera, perché esiste almeno un valore di $x$, precisamente $x = 1$, per cui la proposizione è soddisfatta.
Abbiamo visto che il linguaggio del primo ordine:
- Permette di **modellare la causalità** (tramite l’implicazione)
- Distingue tra **quantificatori universali** ed **esistenziali**
- Usa **predicati di arietà variabile**
- Gestisce **variabili e costanti** come elementi logici distinti
- Consente la **definizione e valutazione di funzioni matematiche** nel dominio dei numeri
Questo linguaggio è fondamentale per descrivere fenomeni che coinvolgono **relazioni tra elementi**, come in molti casi pratici del **machine learning simbolico**, ad esempio per modellare knowledge graphs, inferenze logiche o spiegazioni causali.
### Dominio e predicati numerici: parità e successore
Per esprimere proprietà aritmetiche in logica del primo ordine, dobbiamo prima **definire il dominio**. In questo caso, scegliamo come dominio l’insieme dei **numeri naturali**: $$\mathbb N = \{ 0, 1, 2, 3, \dots \}$$
#### Predicato di parità
Introduciamo il predicato: $$Pari(n)$$che restituisce **vero** se $n \in \mathbb N$ è un numero pari. Ad esempio: $$Pari(2) = true, \quad Pari(3) = false$$
#### Funzioni: il concetto di successore
Per modellare la **funzione successore**, definiamo: $$Succ(n) = n + 1$$La funzione `Succ` prende un numero naturale in input e restituisce il **successivo**. Alternativamente, potremmo rappresentare il concetto di successore come un **predicato binario**: $$Successore(n, m) \Rightarrow m = n + 1$$ma nel nostro esempio utilizzeremo la **forma funzionale**, che è più diretta quando dobbiamo comporre altre espressioni logiche.
#### Applicazione di funzioni e predicati: formula composita
Ora vogliamo esprimere la seguente frase:
> "Il successore di ogni numero pari è dispari"

In notazione logica: $$\forall n(Pari(n) \rightarrow Dispari(Succ(n)))$$Qui, `Dispari` è un secondo predicato che restituisce **vero** se un numero non è pari. Potremmo anche definirlo come: $$Dispari(n) \equiv \neg Pari(n)$$Questa formula mostra chiaramente l'interazione tra:
- Variabili
- Funzioni
- Predicati
- Connettivi logici
#### Composizione di funzioni e applicazione a predicati
In questo esempio: $$Dispari(Succ(n))$$abbiamo prima applicato la **funzione** `Succ` alla variabile $n$, ottenendo un nuovo elemento del dominio. A questo risultato abbiamo poi **applicato un predicato**, mostrando che i predicati possono essere applicati anche a **valori derivati da funzioni** e non solo a costanti o variabili "pure".
### Uguaglianza come predicato
Quando in logica matematica usiamo simboli come “=” (uguale), spesso li interpretiamo informalmente. Ma nel **linguaggio logico formale**, anche l'uguaglianza è rappresentata tramite un **predicato binario**: $$Uguale(x, y)$$che restituisce `true` se $x = y$. Ad esempio: $$Uguale(Quadrato(3), 9)$$In matematica scriviamo questa espressione in forma compatta: $$Quadrato(3) = 9$$ma questa rappresentazione è una **notazione abbreviata** della formula logica precedente.
##### Formalizzazione del quadrato
Definiamo la funzione: $$Quadrato(x) = x^2$$È una funzione che prende in input un numero $x$ e restituisce il suo quadrato.
Supponiamo di voler esprimere la frase: 
> **"Il quadrato di $x$ è uguale a $x - 1$"**

Nel linguaggio logico formale scriveremo: $$Uguale(Quadrato(x), x-1)$$oppure, per dire che **non esiste** un numero reale per cui ciò accade: $$\neg \exists x \in \mathbb R \, Uguale(Quadrato(x), x - 1)$$In forma compatta, in matematica, scriveremmo semplicemente: $$\forall x \in \mathbb R \, , \quad x^2 \not = x - 1$$ma in logica formale, ogni elemento deve essere espresso in termini di **funzioni, predicati e quantificatori**.
Quindi, possiamo dire che:
1. In logica del primo ordine, **l'uguaglianza è un predicato binario**, non un simbolo primitivo. 
2. Le **funzioni** restituiscono elementi del dominio, che possono poi essere argomenti di predicati.
3. I **predicati** possono ricevere come input:
    - **Costanti** (es. `3`)
    - **Variabili** (es. `x`)
    - **Valori restituiti da funzioni** (es. `Quadrato(x)`)
4. Le **notazioni compatte** della matematica sono abbreviazioni di strutture logiche ben più dettagliate nel linguaggio formale.
## Da linguaggio naturale al linguaggio logico
In matematica, quando ci imbattiamo in espressioni del tipo: $$\forall x (\text{Quadrato(x) = y})$$stiamo utilizzando in modo compatto notazioni che, nel linguaggio logico formale, richiederebbero l’introduzione esplicita di **funzioni, predicati e costrutti sintattici precisi**. Per esempio:
- `Quadrato(x)` rappresenta una **funzione** che associa a ogni numero il suo quadrato
- L'uguaglianza (=) è in realtà un **predicato binario** chiamato `Uguale(x, y)`
Questo tipo di precisione è fondamentale quando si modellano problemi reali — come il gioco del **Sudoku** — attraverso il **linguaggio del primo ordine**.
In matematica, è comune scrivere proposizioni in forma compatta, come: $$\forall x \quad f(x) = y$$Ma nel linguaggio logico del primo ordine, ogni componente deve essere espressa **esplicitamente**: i simboli di uguaglianza, le funzioni, i predicati e i quantificatori vanno formalizzati. Quello che in matematica appare come un'unica proposizione scritta in linea, nella logica formale si articola in elementi distinti, ciascuno con **una semantica rigorosa**.
### Applicazione della logica ai problemi di vincolo: caso del sudoku
![[image-112.png]]
Consideriamo un classico problema che richiede la gestione di vincoli logici, come un **Sudoku 4x4**. Per modellare logicamente questo problema, dobbiamo prima **definire il dominio**: 
- **Righe**: $R = \{ 1, 2, 3, 4 \}$
- **Colonne**: $C = \{ 1, 2, 3, 4 \}$
- **Valori possibili**: $V = \{ 1, 2, 3, 4 \}$
#### Predicato: `Contenuto(r, c, v)`
Definiamo un **predicato ternario**: $$Contenuto(r, c, v)$$Questo predicato è vero se e solo se, **nella cella della riga** $r$ e **colonna** $c$, si trova il **valore** $v$.
#### Esempi: 
- $Contenuto(1, 1, 3)$: la cella in posizione (1, 1) contiene il numero 3
- $Contenuto(2, 4, 1)$: la cella in posizione (2, 4) contiene il numero 1.
#### Vincoli del sudoku e logica del primo ordine
![[image-113.png]]
##### Unicità nella riga
Per ogni riga $r$, colonna $c$, valore $v$, se $v$ è contenuto nella cella ($r, c$), allora **non deve apparire in un'altra colonna nella stessa riga:**$$\forall r, c, v \quad (Contenuto(r, c, v) \rightarrow \forall c'(c \not = c' \rightarrow \neg Contenu to(r, c', v)))$$
##### Unicità nella colonna
Analogamente, un valore non può apparire **due volte nella stessa colonna**: $$\forall r, c, v \quad (Contenuto(r, c, v) \rightarrow \forall r'(r \not = r' \rightarrow \neg Contenuto(r', c, v)))$$
##### Unicità nel quadrato
![[image-114.png]]
Nel Sudoku, ogni quadrato (2x2 nel caso 4x4) deve contenere ogni valore **una sola volta**. Per esprimere ciò, introduciamo un **predicato ausiliario**: $$Quadrato(r, c, r', c')$$Che è vero se le celle ($r, c$) e $(r', c')$ **appartengono allo stesso quadrato**.
Possiamo così scrivere il vincolo: $$\forall r, c, v \quad (Contenuto(r, c, v) \rightarrow \forall r', c'(Quadrato(r, c, r', c') \land(r \not = r' \lor c \not = c') \rightarrow Contenuto(r', c', v)))$$
#### Uguaglianza e diversità come predicati
In logica formale, anche il simbolo di **uguaglianza** è un predicato binario: $$Uguale(x, y)$$restituisce `true` se $x = y$. Il suo opposto è la **negazione**, usata per esprimere la diversità: $$Diverso(x, y) \equiv \neg Uguale(x, y)$$Questo approccio ci permette di gestire espressioni come $x \not = y$ in modo formale, anizché come pura notazione. 
#### Osservazione: compattezza vs. espressività
Nella logica proposizionale, esprimere i vincoli di un Sudoku richiederebbe la scrittura esplicita di **una proposizione per ogni combinazione** di riga, colonna e valore. In un Sudoku 4x4: $$4 \times 4\times 4 = 64 \text{ proposizioni distinte}$$Con la **logica del primo ordine**, possiamo esprimere **tutte queste relazioni** con **una singola formula generalizzata** usando **quantificatori** e **predicati**. Questo è uno dei motivi principali per cui la logica del primo ordine è preferita per modellare **problemi generali con regole ripetitive**, come accade spesso nel machine learning simbolico e nei sistemi di ragionamento automatico.
#### Vincoli logici nel quadrato: diversità delle celle
Nel contesto di problemi logici come il Sudoku o il reasoning simbolico, un vincolo fondamentale riguarda il fatto che **due celle distinte non possono contenere lo stesso valore**, se appartengono alla stessa regione (es. riga, colonna, quadrato).
Supponiamo di avere due celle:
- $(R, C)$
- $(R', C')$
Vogliamo affermare che **non devono contenere lo stesso valore** $v$ se appartengono alla **stessa regione**, ma sono **celle diverse**. La condizione di diversità tra celle si esprime così: $$R \not = R' \lor C \not = C'$$Questa espressione impedisce di confrontare una cella con sé stessa. 
Il vincolo completo è: $$Contenuto(R, C, v) \land Contenuto(R', C', v) \rightarrow (R \not = R' \lor C \not = C')$$oppure, in forma negativa: $$(R = R' \land C = C') \rightarrow \neg(Contenuto(R, C, v) \land Contenuto(R', C', v))$$
#### Uguale e diverso come predicati
Nel linguaggio formale, anche l’uguaglianza tra due elementi è modellata da un **predicato binario**: $$Uguale(x, y)$$che restituisce `true` se $x = y$. Di conseguenza, la **diversità** si esprime con: $$Diverso(x, y) \equiv \neg Uguale(x, y)$$Questa distinzione è importante perché in logica formale ogni relazione deve essere **esplicitamente modellata** tramite predicati e non si possono utilizzare direttamente simboli come $=$ o $\not =$ senza una semantica assegnata.
#### Ottimizzazione espressiva con la logica del primo ordine
Un aspetto cruciale è che, rispetto alla logica proposizionale, la logica del primo ordine **riduce significativamente il numero di proposizioni** necessarie per modellare un problema.
Ad esempio, per un Sudoku 4×4, la logica proposizionale richiederebbe $4 \times 4 \times 4 = 64$ proposizioni **solo per specificare i contenuti delle celle**. Invece, usando **quantificatori** e predicati generalizzati, possiamo esprimere **l’intero sistema di vincoli** in **poche formule logiche**.
## Ontologie e rappresentazioni gerarchiche
![[image-115.png]]
Nel machine learning simbolico, e in particolare nella **representazione della conoscenza**, uno strumento fondamentale è l’**ontologia**. Un’ontologia definisce **classi di entità**, **relazioni tra concetti**, e talvolta **proprietà semantiche**.
### Esempio: ontologia degli esseri viventi
Immaginiamo una gerarchia dove al vertice c'è il concetto generico **"Organismo vivente"**, e i nodi figli sono:
- **Animale**
- **Pianta**
Ogni categoria può essere ulteriormente suddivisa: ad esempio, sotto "Animale" possiamo avere "Mammifero", "Pesce", "Uccello", ecc.
Questa struttura può essere modellata come un **grafo diretto aciclico (DAG)**, che è **quasi un albero**, ma ammette **nodi con più di un genitore**.
#### Predicato di appartenenza: `IsA`
![[image-116.png]]
Per esprimere l'appartenenza di un'entità a una classe (o concetto), si utilizza il predicato: $$IsA(x, y)$$Che significa **x è un'istanza di y**
Esempio: $$IsA(gatto, mammifero) \quad e \quad IsA(mammifero, animale)$$Tramite **regole di transitività**, possiamo dedurre che: $$IsA(gatto, animale)$$
### Gene Ontologies (GO)
![[image-117.png]]
Un caso pratico e molto usato nel contesto biologico è quello delle **Gene Ontologies**. Si tratta di ontologie che rappresentano:
- **Funzioni molecolari**
- **Componenti cellulari**
- **Processi biologici**
Queste strutture sono spesso utilizzate per rappresentare **conoscenza biologica strutturata**, e sono organizzate in gerarchie simili a quelle viste sopra.
Ogni elemento può appartenere a **più categorie**, e le relazioni tra concetti possono essere
- **"is_a"**: relazione gerarchica
- **"part_of"**: relazione strutturale
- **"regulates"**: relazione funzionale
### Formalizzazione di relazioni ontologiche
Ad esempio, in una Gene Ontology potremmo avere: 
- $\text{IsA(ATP\_sintasi, enzima)}$
- $\text{PartOf(enzima, mitocondrio)}$
- $\mathrm{Re}gulates(trascrizione, espressione\_{genica})$
Ogni predicato può essere modellato in logica del primo ordine e utilizzato in **motori inferenziali** per dedurre nuove conoscenze.
Le **ontologie** forniscono un modello formale per organizzare concetti, proprietà e relazioni tra entità. Quando combinate con la **logica del primo ordine**, diventano strumenti potenti per:
- **Inferenze automatiche**
- **Costruzione di basi di conoscenza**
- **Verifica di vincoli semantici**
- **Apprendimento strutturato**
Tali approcci sono sempre più rilevanti in ambiti come il **reasoning ontologico**, il **semantic web**, la **bioinformatica**, e i **sistemi esperti intelligenti**.
#### Relazioni semantiche in ontologie: tipologie di connessioni
All'interno di un'ontologia, è possibile esprimere diverse **tipologie di connessioni** tra concetti. In particolare, in contesti come la **Gene Ontology**, queste connessioni assumono significato formale e possono essere modellate con predicati logici. Alcuni esempi includono:
- **Parte-di (part-of)**: un'entità è parte di un sistema più ampio.
- **Regola (regulates)**: un'entità molecolare regola un processo o un'altra entità.
- **Is-a**: una relazione gerarchica che rappresenta una generalizzazione ("X è un tipo di Y").
Queste relazioni possono essere rappresentate in **logica del primo ordine**, rendendo possibile l'inferenza automatica.
#### Tipi di entità e relazioni predicative
![[image-120.png]]
Nel dominio biologico, l'ontologia spesso include tre principali categorie:
- **Funzioni molecolari**
- **Componenti cellulari**
- **Processi biologici**
Ogni tipo può essere modellato tramite **predicati unari** o **binari**, ad esempio:
- $\text{IsA(x, y)}$: "x è un tipo di y"
- $\text{PartOf(x, y)}$: "x è parte di y"
- $\mathrm{Re}gulates(trascrizione, espressione\_{genica})$: "x regola y"
![[image-118.png]]
Nel modello ontologico, una cellula può contenere un mitocondrio che, a sua volta, può essere categorizzato sia come **organoide** sia come **componente del citoplasma**. Questo comporta che un nodo come "mitocondrio" possa avere **più genitori**, e quindi la struttura ontologica sia un **grafo diretto aciclico (DAG)**, e non un albero.
![[image-119.png]]![[image-121.png]]
#### Inferenze con regole logiche: la transitività
Un aspetto centrale della logica applicata alle ontologie è la possibilità di **derivare conoscenza implicita** attraverso regole generali.
##### Esempio: transitività della relazione `ParteDi`
Supponiamo di conoscere: 
- $ParteDi(A, B)$
- $ParteDi(B, C)$
Allora, possiamo inferire: $$ParteDi(A, C)$$Formalmente, possiamo scrivere: $$\forall x, y, z \quad (ParteDi(x, y) \land ParteDi(y, z) \rightarrow ParteDi(x, z))$$Questo tipo di inferenza è fondamentale nella costruzione di **sistemi basati su logica**, in quanto consente di **espandere la base di conoscenza** anche a partire da un set limitato di fatti espliciti.
![[image-122.png]]
## Ragionamento deduttivo e machine learning simbolico
Il motivo per cui si ricorre alla logica del primo ordine nel **machine learning simbolico** è proprio la possibilità di **costruire modelli espressivi** che siano:
- Formalmente interpretabili
- Adatti alla rappresentazione di concetti complessi
- Estensibili tramite regole inferenziali
A differenza della **logica proposizionale**, che richiede una proposizione distinta per ogni fatto possibile, la logica del primo ordine ci permette di **generalizzare i vincoli** e trattare **classi di entità**.
### Adattamento degli algoritmi di risoluzione
Per sfruttare appieno la logica del primo ordine, è necessario **estendere anche gli algoritmi inferenziali**, come:
- **Forward chaining** (ragionamento in avanti)
- **Backward chaining** (ragionamento all'indietro)
Questi algoritmi dovranno essere **modificati** per operare sul nuovo linguaggio, ora arricchito da predicati binari, quantificatori e regole generali.
### Esercitazione: modellare gerarchie e inferenze
Un esercizio utile per fissare questi concetti può consistere nel modellare una semplice gerarchia come:
- $\text{IsA(lupo, mammifero)}$
- $\text{IsA(mammifero, animale)}$
E poi dedurre che: $$\text{IsA(lupo, animale)}$$Questi strumenti sono fondamentali per lo sviluppo di **basi di conoscenza strutturate**, tipiche dell’intelligenza artificiale simbolica. La **formalizzazione semantica** delle relazioni tra concetti permette:
- **Inferenza logica automatica**
- **Spiegabilità dei risultati**
- **Adattabilità a domini complessi**, come la biologia, la medicina, la robotica e il web semantico.
Il prossimo passo sarà implementare questi strumenti per costruire **sistemi intelligenti** capaci di ragionare su basi ontologiche.