# Esercizio 1: Chi non ha mai letto un libro non può essere considerato un intellettuale
## Dominio e predicati
Nel contesto della logica, dobbiamo prima definire il dominio di riferimento. In questo caso, possiamo includere sia persone che copie di libri, dato che intendiamo discutere di entrambe le entità. Si considerano quindi come elementi del dominio individui (persone) e oggetti (libri).
Procediamo ora con la definizione dei predicati:
- **`intellettuale(X)`**: È un predicato unario. `intellettuale(X)` è vero se e solo se X è un intellettuale.
- **`libro(X)`**: Anche questo è un predicato unario. `libro(X)` è vero se e solo se X è un libro.
- **`leggere(X, Y)`**: Predicato binario. `leggere(X, Y)` è vero se e solo se il soggetto X ha letto l’oggetto Y.
## Considerazioni sulle funzioni e costanti
Nel caso in esame, non è necessario introdurre funzioni o costanti specifiche. L’esercizio si concentra sui predicati e sui quantificatori.
## Traduzione logica di una frase naturale
La frase da tradurre è:  
**"Chi non ha mai letto un libro non può essere considerato un intellettuale."**
Una possibile riformulazione in linguaggio naturale per facilitarne la traduzione logica è:  
**"Per essere considerato un intellettuale, si deve aver letto almeno un libro."**
La forma logica diventa quindi: $$\forall x \left( intellettuale(x) \rightarrow \exists y \left( libro(y) \land leggere(x, y) \right) \right)$$Questa formula afferma che per ogni individuo $x$, se $x$ è un intellettuale, allora esiste almeno un oggetto $y$ tale che $y$ è un libro e $x$ ha letto $y$
### Correttezza sintattica e semantica
È importante distinguere tra correttezza **sintattica** e **semantica** nell’uso dei predicati e delle variabili.
Per esempio:
- Scrivere `leggere(y, x)` è sintatticamente corretto (poiché sono due variabili), ma semanticamente cambia il significato. In questo caso si afferma che è il libro (y) ad aver letto l’intellettuale (x), il che è assurdo.
- Invece, `leggere(x, y)` è sia sintatticamente che semanticamente corretto per esprimere che una persona ha letto un libro.
### Uso delle variabili nelle definizioni
Nel definire predicati o scrivere formule, è lecito riutilizzare le stesse lettere per indicare variabili in contesti diversi, purché all’interno della stessa espressione ogni variabile mantenga un significato coerente.
L’analogia fatta con Python è utile: così come in una funzione si possono usare variabili locali come `x` e `y`, che possono poi essere riutilizzate in altre funzioni senza conflitti, lo stesso vale per le variabili nella logica.
### Riferimento ai sistemi logici (es. Prolog)
Nei sistemi come **Prolog**, utilizzati per la **backward chaining**, le regole e i fatti possono riutilizzare variabili. Tuttavia, internamente, Prolog rinomina automaticamente le variabili per garantire l’univocità, assegnando loro nomi come `_G123`.
Questo comportamento evidenzia un problema formale nella gestione delle variabili: per evitare ambiguità, ogni variabile deve avere un’identità unica nel sistema di calcolo.
### Riformulazione logica della frase: De Morgan e quantificatori
Abbiamo riformulato una frase utilizzando le **leggi di De Morgan** per i quantificatori. Un modo alternativo di esprimere il concetto è il seguente:  
**"Se una persona non ha letto alcun libro, allora non può essere considerata un intellettuale."**
Formalmente, possiamo scriverla così: $$\forall x \left( \neg \exists y \left( libro(y) \land leggere(x, y) \right) \rightarrow \neg intellettuale(x) \right)$$Questa formula afferma che, per ogni individuo $x$, se non esiste alcun $y$ tale che $y$ è un libro e $x$ ha letto $y$, allora $x$ non è un intellettuale
#### Confronto tra due espressioni logiche equivalenti
Entrambe le versioni della frase – quella formulata in modo positivo e quella negativa – sono logicamente equivalenti. La prima versione, più naturale, recitava: $$\forall x \left( intellettuale(x) \rightarrow \exists y \left( libro(y) \land leggere(x, y) \right) \right)$$Applicando le **leggi di De Morgan**, si può arrivare alla seconda forma. È importante esercitarsi nella riformulazione perché le frasi espresse in linguaggio naturale non sono sempre facilmente traducibili in logica formale. Saperle riformulare è essenziale per esprimere correttamente il significato.
# Esercizio: verifica da parte di revisori
> "Chiunque non sia stato verificato da almeno due revisori indipendenti non può essere accettato per la conferenza."

Prima di affrontare la traduzione, è utile stabilire il **dominio** e i **predicati**.
## Definizione del dominio
Nel dominio consideriamo:
- **Persone**: ad esempio, i ricercatori.
- **Cose**: in particolare, conferenze. Possiamo includerle nella categoria generale “cose”, anche se potremmo chiamarle "eventi" se volessimo essere più precisi.
L’importante è che il dominio contenga tutte le entità necessarie. Non è fondamentale essere formalmente rigorosi nella scelta dei nomi, basta che siano chiari e funzionali.
## Definizione dei predicati
Proponiamo ora i predicati necessari per rappresentare logicamente la frase.
### Predicati unari
- `persona(x)`: vero se $x$ è una persona
- `ricercatore(x)` vero se $x$ è un ricercatore
- `conferenza(x)` vero se $x$ è una conferenza
- `revisore(x)` vero se $x$ è un revisore
### Predicati binari/ternari
- `verificato_da(x, y)`: $x$ è stato verificato da $y$
- `indipendenti(y_1, y_2)`: $y_{1}$ e $y_{2}$ sono revisori indipendenti
- `accettato(x, c)`: $x$ è stato accettato per la conferenza $c$
## Analisi semantica della frase
La parola **"chiunque"** implica un **quantificatore universale** e fa riferimento chiaramente a persone. Dato che il dominio comprende sia persone che oggetti, è utile includere un predicato come `persona(x)` per disambiguare.
Tradotta in forma logica:
> "Ogni persona che non è stata verificata da almeno due revisori indipendenti, non può essere accettata a una conferenza."

Una possibile rappresentazione logica potrebbe essere: $$\forall x \left( persona(x) \land \neg \exists y_1 \exists y_2 \left( revisore(y_1) \land revisore(y_2) \land indipendenti(y_1, y_2) \land verificato\_da(x, y_1) \land verificato\_da(x, y_2) \right) \rightarrow \forall c \left( conferenza(c) \rightarrow \neg accettato(x, c) \right) \right)$$Questa formula dice che se una persona non è stata verificata da almeno due revisori indipendenti, allora non può essere accettata a nessuna conferenza.
### Predicato "persona"
Nel contesto della modellazione logica, può avere senso introdurre un **predicato unario** `persona(x)` che ci permette di specificare se un certo elemento $x$ del dominio è una persona. Questo è particolarmente utile quando il dominio include sia persone che oggetti generici (come eventi, conferenze, ecc.). In questo modo, espressioni come “chiunque” possono essere formalizzate con maggiore precisione, assicurandoci di riferirci soltanto a persone.
### Unità e aria dei predicati
Dopo aver stabilito i predicati unari necessari (come `persona(x)`), si passa a identificare i predicati che richiedono più argomenti:
- `verificato_da(x, y)`: binario, indica che la persona $x$ è stata verificata dal revisore $y$.
- `accettato(x, y)`: binario, indica che la persona $x$ è stata accettata alla conferenza $y$.
Sebbene nel contesto specifico venga menzionata una sola conferenza, si decide di mantenere la struttura **binaria** del predicato `accettato`, per consentire generalizzazioni future. La conferenza sarà identificata da una **costante**, ad esempio `conf`.
### Modellazione della frase iniziale
La frase da modellare è la seguente:
> "Chiunque non sia stato verificato da almeno due revisori indipendenti non può essere accettato per la conferenza."

La prima decisione è di trattare la **conferenza come una costante**: `conf`.
Quindi, la frase può essere riscritta informalmente come: 
> "Per ogni persona $x$, se $x$ è stata accettata alla conferenza `conf`, allora esistono almeno due revisori distinti che hanno verificato $x$"

#### Uso di revisori indipendenti
Il concetto di "indipendenti" viene interpretato come "diversi tra loro". Quindi, i due revisori $y_{1}$ e $y_{2}$ devono essere:
- Entrambi revisori
- Distinti l'uno dall'altro
- Aver verificato entrambi la stessa persona $x$
#### Formalizzazione logica della frase
La frase può ora essere formalizzata come segue: $$\forall x \left( persona(x) \land accettato(x, conf) \rightarrow \exists y_1 \exists y_2 \left( revisore(y_1) \land revisore(y_2) \land y_1 \neq y_2 \land verificato\_da(x, y_1) \land verificato\_da(x, y_2) \right) \right)$$
#### Considerazioni nell'uso della costante `conf`
Nel modello attuale si fa riferimento a una sola conferenza specifica, rappresentata dalla costante `conf`. Si chiarisce che, anche se la proprietà `conferenza(conf)` potrebbe sembrare utile per specificare che `conf` è effettivamente una conferenza, è ridondante perché già implicito nell’uso della costante. Tuttavia, questa informazione potrà essere utile in una successiva generalizzazione, in cui si vorrà esprimere che la proprietà vale **per ogni conferenza**.
Il prossimo step consisterà nel **generalizzare la formula** in modo da renderla valida **per qualunque conferenza**, non solo per la costante `conf`. In tal caso, sarà necessario rendere il predicato `accettato(x, y)` pienamente binario e introdurre un nuovo quantificatore universale anche per la conferenza.
#### Definizione della semantica dei predicati
Iniziamo formalizzando la **semantica dei predicati** utilizzati. Alcuni, come `persona`, `revisore` e `conferenza`, sono predicati unari il cui significato è intuitivo e possiamo darlo per scontato. Per gli altri, specifichiamo meglio.
- **`accettato(x, y)`**: È vero se la persona $x$ è stata accettata alla conferenza $y$, falso altrimenti.
- **`verifica(x, y)`**: Inizialmente si intende che $x$ verifica $y$, cioè $x$ è un revisore che verifica $y$. È importante notare che l'ordine è significativo, perché il predicato non è **simmetrico**: `verifica(x, y)` non implica `verifica(y, x)`.
Questa distinzione è fondamentale in predicati non simmetrici come `padre(x, y)`, che differisce da `padre(y, x)`, a differenza di predicati simmetrici come `fratello(x, y)`.
##### Importanza nell'ordine negli argomenti dei predicati
Nel formalizzare predicati binari non simmetrici, è essenziale prestare attenzione all’**ordine degli argomenti**. Questo vale per `verifica(x, y)` così come per predicati come `padre(x, y)`. Per esempio: $$padre(x, y) \neq padre(y, x)$$Nel nostro caso, abbiamo deciso di utilizzare `verifica(y, x)`, dove $y$ è il revisore e $x$ è la persona verificata.
#### Requisito di revisori distinti
Quando si specifica che una persona deve essere verificata da **due revisori indipendenti**, è necessario **esplicitare che i revisori sono diversi**. Per questo motivo, si introducono due variabili distinte $y$ e $y'$ e si aggiunge la condizione $y \neq y'$.
In logica del primo ordine, **non esiste un costrutto diretto per esprimere il conteggio**, quindi per rappresentare "almeno due" revisori si devono introdurre due variabili e una disuguaglianza tra loro.
Se volessimo estendere il concetto a "tre revisori distinti", dovremmo introdurre una terza variabile $y''$ e scrivere: $$y'' \neq y \land y'' \neq y'$$Questa è una **limitazione strutturale** della logica del primo ordine, che rende complesso esprimere vincoli di cardinalità.
### Generalizzazione della formula su tutte le conferenze
In precedenza, si considerava una singola conferenza costante (`conf`). Ora vogliamo generalizzare la frase:
> "Qualsiasi persona che sia stata accettata a una conferenza deve essere stata verificata da almeno due revisori distinti."

In questo caso, è necessario introdurre una **variabile per la conferenza**, ad esempio $z$, e specificare che $z$ è una conferenza. Senza questa precisazione, $z$ potrebbe riferirsi a qualsiasi elemento del dominio.
Quindi si aggiunge il predicato `conferenza(z)` nella premessa.
### Formula generalizzata 
La formula diventa: $$\forall x \forall z \left( persona(x) \land conferenza(z) \land accettato(x, z) \rightarrow \exists y \exists y' \left( revisore(y) \land revisore(y') \land y \neq y' \land verifica(y, x) \land verifica(y', x) \right) \right)$$Tuttavia, in questa formulazione, **non stiamo specificando la conferenza nella verifica**. Il rischio è che una persona sia verificata in una conferenza, ma accettata in un’altra.
### Predicato terziario `verifica(y, x, z)`
Per rendere la formulazione **più precisa**, si propone di estendere `verifica` a un **predicato ternario**, che include anche la conferenza:
- `verifica(y, x, z)`: indica che il revisore $y$ ha verificato la persona $x$ in relazione alla conferenza $z$
La nuova formulazione diventa: $$\forall x \forall z \left( persona(x) \land conferenza(z) \land accettato(x, z) \rightarrow \exists y \exists y' \left( revisore(y) \land revisore(y') \land y \neq y' \land verifica(y, x, z) \land verifica(y', x, z) \right) \right)$$In questo modo, ci assicuriamo che **la verifica e l'accettazione avvengano nella stessa conferenza**.
### Estensione del predicato `verifica` a tre argomenti
Abbiamo introdotto una modifica al predicato `verifica`, estendendolo da arietà 2 ad arietà 3. Il nuovo predicato sarà: $\text{verifica}(x, y, z)$
Dove:
- $x$ è il revisore
- $y$ è la persona verificata
- $z$ è la conferenza per cui viene effettuata la verifica. 
La semantica è la seguente:
> Il predicato è vero se $x$ ha verificato $y$ per la conferenza $z$; falso altrimenti. 

Questa estensione ci consente di distinguere tra verifiche effettuate in contesti diversi. Ad esempio, un revisore può aver verificato un autore per una conferenza, ma non per un'altra. $$\text{verifica}(y, x, c_{1}) = \text{true}, \quad \text{verifica}(y, x, c_{2}) = \text{false}$$Questo dettaglio è fondamentale per evitare di assumere erroneamente che una verifica sia valida universalmente.
# Esercizio: stallo negli scacchi
## Definizione informale
Uno **stallo** si verifica in una partita a scacchi quando un giocatore **non è sotto scacco**, ma **non ha mosse legali** disponibili.
## Costruzione del dominio
Nel nostro dominio consideriamo:
- `giocatore(x)`: predicato unario, vero se $x$ è un giocatore
- `scacco(x)`: vero se il giocatore $x$ è sotto scacco
- `stallo(x)`: vero se il giocare $x$ è in stallo
- `mossa_legale(x, y)`: predicato binario, vero se il giocatore $x$ può eseguire la mossa $y$.
### Strategie di formalizzazione
Per formalizzare correttamente la definizione, iniziamo considerando la **negazione** della condizione di stallo:
> Un giocatore **non è in stallo** se **è sotto scacco** oppure **ha almeno una mossa legale disponibile**.

Applicando le leggi di De Morgan, possiamo quindi scrivere: $$\forall x \left( \text{giocatore}(x) \rightarrow \left( \neg \text{stallo}(x) \rightarrow \left( \text{scacco}(x) \lor \exists y\; \text{mossa legale}(x, y) \right) \right) \right)$$
In parole:
- Per ogni giocare $x$, se $x$ **non è in stallo**, allora o $x$ è sotto scacco oppure $x$ ha almeno una mossa legale da poter eseguire. 
Questa formulazione è logicamente equivalente all'affermazione iniziale, ma più adatta per l'uso in logica formale e nei modelli computazionali.
#### Interpretazione dei predicati: `giocatore, stallo` e `scacco`
##### Predicato `giocatore`
Il predicato `giocatore(x)` è vero se $x$ è una persona che partecipa a un gioco. Tuttavia, per essere precisi rispetto al dominio di riferimento (gli scacchi), è meglio restringere l'ambito a `scacchista(x)`: $$\text{scacchista}(x) = \begin{cases} true \quad \text{se x è un giocatore di scacchi} \\ false \quad \text{altrimenti}
\end{cases}$$Infatti, se utilizzassimo solo `giocatore(x)`, la regola dello stallo risulterebbe applicabile anche ad altri giochi, come la dama, che pur prevedono uno stallo con regole differenti.
##### Interpretazione del predicato `stallo(x)`
Il predicato `stallo(x)` è vero se il giocatore $x$ si trova nella **condizione di stallo**, secondo le regole del gioco degli scacchi. Non ha bisogno di ulteriori parametri, poiché descrive una **condizione globale** del giocatore all’interno della partita. $$\text{stallo}(x) = \text{true} \iff x \text{ è in stallo}$$
##### Interpretazione del predicato `scacco(x)`
Analogamente, il predicato `scacco(x)` è vero se il giocatore $x$ è sotto scacco: $$\text{scacco(x)} = \text{true} \iff x \text{ è sotto scacco}$$
#### Formalizzazione: quando un giocatore non è in stallo
Per chiarire quando **non** si verifica uno stallo, usiamo una formulazione logica basata su De Morgan:
> Un giocatore **non è in stallo** se **è sotto scacco** oppure **ha almeno una mossa legale disponibile**.

Questa relazione può essere espressa come segue: $$\forall x (\text{scacchista}(x) \rightarrow (\neg \text{stallo}(x) \rightarrow (\text{scacco}(x) \lor \exists y \; \text{mossa legale}(x, y))))$$Dove:
- $x$ è un giocatore di scacchi
- $y$ è una mossa
- `mossa legale(x, y)` è vera se $x$ può effettuare la mossa $y$
#### Chiarimenti sui predicati di mossa
Abbiamo chiarito che:
- $y$ rappresenta una mossa nel gioco
- il predicato `mossa_legale(x, y)` è vero se il giocatore $x$ può eseguire la mossa $y$
Non abbiamo bisogno di un predicato unario per "mossa" o "movimento" in questa formalizzazione, poiché l'informazione è già inclusa nel predicato binario.
# Inferenza del fattore D
L'esercizio 4, presente nel foglio degli esercizi, propone una **base di conoscenza** (knowledge base) divisa tra **fatti** (a sinistra) e **regole** (a destra). La domanda che ci poniamo è:
> È possibile dedurre il fatto $D$ a partire dalla base di conoscenza.
## Scegliere l'algoritmo: backward vs forward chaining
Quando ci viene chiesto di verificare se un singolo fatto può essere dedotto, l’algoritmo più adatto è il **backward chaining**. Questo metodo è particolarmente efficace nelle interrogazioni puntuali (query), perché parte dall’obiettivo da dimostrare e risale agli elementi necessari.
Al contrario, l’**algoritmo di forward chaining** parte dai fatti noti e deduce tutto ciò che è possibile. Sebbene anche questo approccio possa portarci alla risposta, è meno efficiente: rischia infatti di generare molte deduzioni irrilevanti per il nostro obiettivo.
Conclusione: in questo esercizio conviene procedere con **backward chaining**.
## Esecuzione del backward chaining
### Inizializzazione della query
Si parte inizializzando la **query** con il fatto da dimostrare, ovvero $D$. Iniziamo dunque con: $$Q = [D]$$Costruiamo ora l'albero delle deduzioni. La prima cosa da fare è verificare se esistono regole che implicano $D$.
### Applicazione della regola 2
La **regola 2** ha $D$ come conseguente. Supponiamo abbia questa forma: $$A \land B \land C \rightarrow D$$Quindi, per dedurre $D$, dobbiamo verificare se $A, B$ e $C$ sono veri. Aggiorniamo quindi la query con questi elementi: $$Q = [C, B, A]$$L’ordine in cui inseriamo gli elementi segue una convenzione tipo **stack (pila)**, dove il primo elemento a essere estratto è quello a sinistra. Tuttavia, tra $B$ e $C$, l'ordine non è rilevante perché sono inseriti simultaneamente
### Estrazione e deduzione: verifica di `B`
Estraiamo ora il primo elemento dalla query: $B$. Cerchiamo regole che permettano di dedurre $B$.
#### Applicazione della regola 1
La **regola 1** implica $B$ e ha come premessa $A$: $$A \rightarrow B$$Aggiorniamo la query: rimuoviamo $B$ e aggiungiamo $A$ (da sinistra), ottenendo: $$Q = [C, A, A]$$Ora estraiamo $A$ e cerchiamo una regola che lo implichi, oppure verifichiamo se $A$ è tra i fatti
##### Nessuna regola o fatto per $A$
Scopriamo che:
- $A$ **non** è presente nei fatti,
- **nessuna regola** ha $A$ come conseguente.
Non possiamo quindi dedurre $A$ in questo ramo.
##### Backtracking: torniamo a `B`
Poiché il percorso $A \rightarrow B \rightarrow D$ non è andato a buon fine, torniamo indietro. Ritorniamo a $B$ per esplorare **altre regole** che potrebbero implicarlo. In particolare, verifichiamo la **regola 4**, che implica $B$ a partire da un fatto $F$: $$F \rightarrow B$$Se $F$ è presente tra i fatti, possiamo allora dedurre $B$ per questa via alternativa
##### Verifica della deduzione
Nel caso in cui **non ci fosse la regola 4**, allora il fallimento nella deduzione di $B$ ci indicherebbe già l'impossibilità di dedurre $D$. Infatti dalla regola: $$A \land B \land C \rightarrow D$$Se anche **uno solo** dei tre fatti $A, B$ e $C$ non è deducibile, allora $D$ non può essere dedotto. In questo caso, la mancanza di deducibilità di $B$ è già sufficiente per fermare la procedura, senza nemmeno controllare $C$.
#### Deduzione tramite backward chaining: aggionramento della query
Riprendiamo il processo di deduzione per verificare se il fatto $d$ può essere dedotto a partire dalla base di conoscenza, utilizzando l'algoritmo di **backward chaining**
Avevamo lasciato la nostra query $Q$ con gli elementi $F$ e $C$. Estraiamo quindi $F$ dalla query e ci chiediamo: esiste una regola che implichi $F$? La **regola 5**, la cui premessa richiede $G$ e $H$.
Aggiorniamo quindi la query $Q$ con $G, H$ e $C$. L'elemento successivo da estrarre è $G$, e verifichiamo che esiste la **regola 7**, che collega $G$ a $J$. Procedendo, $G$ viene rimosso da $Q$ e sostituito con $J$.
Scopriamo poi che $J$ è un fatto noto nella base di conoscenza. Lo rimuoviamo da $Q$, che ora contiene soltanto $H$ e $C$.
##### Deduzione di H e C
Analizziamo il nuovo elemento in cima alla query: $H$. Possiamo dedurre $H$ utilizzando la **regola 6**, che ha come premessa $I$. Fortunatamente, $I$ è presente come fatto noto nella base (fatto 3). Dedotto $H$, lo rimuoviamo dalla query, che ora contiene solo $C$.
Infine, ci chiediamo se $C$ è deducibile. Utilizziamo la **regola 3**, che ci permette di dedurre $C$ partendo da $E$, il quale è anch'esso un fatto noto (fatto 2).
Abbiamo quindi costruito un percorso che, partendo dal fatto $D$, ci ha permesso di dedurre tutti gli elementi necessari a verificarlo tramite backward chaining. Possiamo concludere che: $$D \text{ è deducibile dalla base di conoscenza.}$$
##### Considerazione su diramazioni alternative
Abbiamo anche esplorato un’altra possibile diramazione a partire da $B$, ma quella strada non ha portato a una deduzione completa. Tuttavia, grazie alla diramazione tramite $F$, siamo riusciti a dedurre $D$.
Se la **regola 3** non fosse esistita, non avremmo potuto dedurre $C$, e di conseguenza $D$ non sarebbe stato deducibile. Ci saremmo accorti di questo solo dopo aver esplorato completamente la struttura dell'albero di deduzione, senza trovare un modo per derivare $C$.
# Secondo esercizio: deduzione con forward chaining
Nel secondo esercizio si utilizza l’algoritmo di **forward chaining**, che ha l’obiettivo di dedurre tutta la conoscenza possibile a partire dai fatti noti nella base di conoscenza.
In particolare, la domanda è: è possibile dedurre il fatto $B$, e se sì, **in quanti modi diversi**?
In questo caso, sappiamo che $B$ può essere dedotto in **più di un modo**, cioè ci sono diversi percorsi logici nell’albero di deduzione che portano a $B$. Questa situazione è analoga al comportamento del sistema **Prolog**, dove il tasto “Next” permette di esplorare alternative per una stessa query.
Probabilmente ci sono **due vie principali** per arrivare a $B$, usando **la regola 1 e la regola 2**. Tuttavia, livelli successivi dell’albero potrebbero rivelare ulteriori alternative, anche se in questo esercizio pare che solo queste due vie siano effettivamente presenti, poiché non ci sono altre regole con la stessa conclusione.
## Esecuzione della forward chaining
Vediamo ora il funzionamento della forward chaining passo per passo.
All’inizio, i **fatti noti** sono: $$F_{0} = \{ J, E \}$$Verifichiamo quali regole possiamo applicare in base a questi fatti
- $R_{7}$ ha come premessa $J$, e produce $G$
- $R_{3}$ ha come premessa $E$, e produce $C$
- $R_{6}$ ha come premessa $I$, ma $I$ non è ancora noto
Quindi, dall'interazione 0 otteniamo nuovi fatti: $$F_1 = F_0 \cup \{G, C\} = \{J, E, G, C\}$$
### Iterazione 1
Nel nostro caso, durante l’**iterazione 1**, l’unica regola applicabile è **R5**, che afferma: $$G \land H \Rightarrow F$$Poichè $G$ e $H$ sono presenti tra i fatti noti, possiamo applicare R5 per dedurre $F$.
Aggiorniamo quindi l'insieme dei fatti noti, passando da $F_{1}$ a $$F_{2} = F_{1} \cap \{ F \}$$
### Iterazione 2
Proseguiamo con l’**iterazione 2**. Ora possiamo applicare la **regola R4**, che consente di dedurre $B$ a partire da $F$. Come regola generale, in ogni iterazione usiamo **solo** i fatti ottenuti **nell’iterazione precedente**. Se una regola potesse essere applicata usando solo fatti delle iterazioni precedenti, avremmo potuto utilizzarla prima.
Applicando R4, otteniamo: $$F_{3} = F_{2} \cap \{ B \}$$
### Iterazione 3
Durante l’**iterazione 3**, possiamo applicare la **regola R2**, che consente di dedurre $D$ a partire da $B$.
Aggiorniamo così l'insieme dei fatti a: $$F_{4} = F_{3} \cap \{ D \}$$
### Iterazione 4
A questo punto, passiamo all’**iterazione 4**. Tuttavia, non ci sono più regole che possiamo applicare, poiché tutte quelle disponibili sono già state usate o non sono più applicabili con i fatti attuali.
Quindi: $$F_{5} = F_{4}$$Poiché l’insieme dei fatti non si aggiorna più, abbiamo raggiunto il **criterio di convergenza** dell’algoritmo di forward chaining.
I fatti dedotti al termine del processo sono costituiti da:
- I **fatti iniziali**, presenti nella base di conoscenza all’inizio
- I **nuovi fatti**, dedotti progressivamente a ogni iterazione
Tra questi, possiamo confermare che il fatto $D$ è stato dedotto con successo. Quindi, la risposta alla domanda iniziale è positiva: