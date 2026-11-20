# Struttura degli esercizi sulla rappresentazione
Gli esercizi prevedono due fasi principali:
1. **Definizione del linguaggio logico**:  
    In questa fase, dovrete specificare:
    - **Dominio**
    - **Predicati**
    - **Costanti** (se necessarie)
    - **Funzioni** (se necessarie)  
      Questi elementi servono per descrivere formalmente il contesto dell’enunciato dato.
2. **Traduzione dell'enunciato**:  
    Una volta definito il linguaggio, si procede alla rappresentazione dell’enunciato nella logica del primo ordine.
# Primo esercizio: traduzione di una frase semplice
Cominciamo con il primo esercizio. L’enunciato è:
> “Tutti i cani sono animali”

Lo utilizzeremo per comprendere gli elementi fondamentali della rappresentazione logica.
## Dominio
Il **dominio** potrebbe essere l’insieme di tutti gli esseri viventi, o più specificamente, di tutti gli esseri menzionati nel contesto.
## Predicati
Possiamo introdurre i seguenti predicati: 
- $\text{Cane}(x)$: "x è un cane"
- $\text{Animale}(x)$: "x è un animale"
## Formula logica in linguaggio del primo ordine
La frase si traduce nel seguente modo: $$\forall x\ (\text{Cane}(x) \implies \text{Animale(x)})$$Ovvero: "Per ogni x, se x è un cane, allora x è un animale"
### Concetto di dominio nel contesto della rappresentazione della conoscenza
Nel contesto del _machine learning_, quando ci riferiamo al "dominio", intendiamo un insieme di oggetti reali su cui vogliamo ragionare o effettuare inferenze. Si tratta dell’insieme che raccoglie tutti gli elementi rilevanti per il problema che stiamo modellando. Sebbene in ambito matematico si tenda a formalizzare ogni cosa, la descrizione del dominio può essere anche informale, purché sia chiaro di quali entità si sta parlando.
Ad esempio, per modellare la frase:
> "Tutti i cani sono animali"

potremmo chiederci quale dominio sarebbe più adatto. Una possibile scelta potrebbe essere **"tutti gli esseri viventi"**, in modo da includere sia i cani sia gli altri animali. Questo approccio permette una maggiore flessibilità e rende utile l’introduzione del predicato `Animale(x)`. Se invece scegliessimo come dominio direttamente l’insieme degli animali, il predicato `Animale(x)` diventerebbe sempre vero e quindi ridondante, riducendone l'utilità informativa.
### Predicati e loro arietà
Nel rappresentare conoscenza in logica del primo ordine, un concetto chiave è quello di **predicato**, che possiamo considerare come una funzione che ritorna vero o falso in base al valore degli argomenti.
Nel nostro esempio, sono sufficienti due predicati unari: 
- $\text{Cane}(x)$: "x è un cane"
- $\text{Animale}(x)$: "x è un animale"
Entrambi sono **predicati unari**, cioè accettano un solo argomento
#### Semantica dei predicati
Dopo aver introdotto la sintassi, dobbiamo specificare la **semantica**, ovvero cosa significano questi predicati. In altre parole, dobbiamo chiarire quando ciascun predicato è vero.
Per esempio:
- $\text{Animale}(x) = \top$ se e solo se $x$ è un animale
- $\text{Cane}(x) = \bot$ se e solo se $x$ è un cane
Questa fase è analoga a ciò che accade in programmazione: prima si dichiara la funzione, poi si definisce il comportamento concreto. Analogamente, nel nostro linguaggio logico, dichiariamo i predicati e ne specifichiamo il significato.
#### Considerazioni sul linguaggio e sull'interpretazione
È importante fare una distinzione tra il **nome del predicato** nel linguaggio formale e il **concetto** che rappresenta nel linguaggio naturale.
Quando scriviamo: $$\text{Animale}(x)$$il termine `Animale` è una **scelta arbitraria**. Potremmo anche chiamare questo predicato `A1(x)` o `SpecieX(x)`; ciò che conta è che la sua semantica, cioè il suo significato, sia chiara e coerente con l’interpretazione scelta.
Per motivi di leggibilità e comprensione immediata, però, è buona prassi utilizzare nomi che riflettano il significato naturale del concetto rappresentato.
#### Esempio: formalizzazione della frase
La frase "Tutti i cani sono animali" può essere formalizzata come segue: $$\forall x\ (Cane(x) \rightarrow Animale(x))$$Questo significa: "Per ogni elemento $x$, se $x$ è un cane, allora $x$ è anche un animale"
#### Uso delle costanti
Nel nostro esempio, non abbiamo bisogno di costanti. Le **costanti** sono nomi propri che rappresentano oggetti specifici nel dominio. Sarebbero necessarie se volessimo rappresentare una frase come:
> "Bobby è un cane, quindi è un animale."

In quel caso, dovremmo introdurre una costante $\text{Bobby}$, e potremmo rappresentare la frase nel seguente modo: $$Cane(\text{Bobby}) \rightarrow Animale(\text{Bobby})$$
E' quindi buona pratica:
1. **Definire chiaramente il dominio**, preferibilmente in modo informale ma preciso.
2. **Utilizzare predicati ben nominati** per facilitare la comprensione.
3. **Dichiarare sia la sintassi che la semantica** di ogni predicato.
4. **Usare costanti solo quando necessario**.
5. **Non confondere linguaggio formale e linguaggio naturale**: la scelta del nome dei predicati è convenzionale, ma il significato deve essere esplicitato chiaramente.
### Funzioni e predicati nel linguaggio logico
Nel contesto della logica utilizzata nel _machine learning_ per rappresentare la conoscenza, è fondamentale distinguere tra **funzioni** e **predicati**.
Le **funzioni** sono operatori che **prendono uno o più elementi del dominio e restituiscono un altro elemento del dominio**. In pratica, mettono in relazione entità all’interno dello stesso insieme. Ad esempio, una funzione potrebbe rappresentare l'operazione di ottenere il padre di una persona: `padre(x)` restituisce un altro individuo.
I **predicati**, invece, sono operatori che **prendono elementi del dominio e restituiscono un valore di verità** (vero o falso). Servono a valutare proprietà o relazioni. Un esempio di predicato unario è `Cane(x)` che verifica se $x$ è un cane; un esempio di predicato binario potrebbe essere `Maggiore(x, y)` che valute se $x > y$
#### Semplificare l'uso di funzioni
Anche se le funzioni non sono sempre indispensabili, in alcuni casi il loro utilizzo è **più naturale** e **semplifica l’espressione logica**. Tuttavia, qualsiasi costrutto espresso tramite funzioni può essere, in linea di principio, riformulato usando solo predicati.
Nel nostro esempio, non c'è necessità di utilizzare né **costanti** né **funzioni**. Di conseguenza, possiamo definire: $$\begin{gather} C = \emptyset \\ F = \emptyset \end{gather}$$Dove $C$ è l'insieme delle costanti e $F$ l'insieme delle funzioni. 
### Scrittura della frase: tutti i cani sono animali
Ora che abbiamo chiarito gli elementi del nostro linguaggio logico, possiamo passare alla scrittura della frase in forma formale. Supponiamo che qualcuno proponga un predicato non definito, come `Esteriolzie(x)`: in questo caso, la proposta è invalida perché non è un predicato specificato.
Quindi, la frase corretta è: $$\forall x\ (Cane(x) \rightarrow Animale(x))$$Si tratta di un’espressione molto semplice e riflette una logica **ontologica**: “un cane è un tipo di animale”. È importante evitare errori comuni come l’uso dell’operatore `and` al posto dell’implicazione. Per esempio: $$\forall x\ (Cane(x) \land Animale(x))$$indicherebbe erroneamente che **tutti gli elementi del dominio sono sia cani sia animali**, che è un significato del tutto diverso.
# Secondo esempio: capitale di uno stato
Vediamo ora un secondo esempio, pensato come esercizio di riscaldamento:
> "Esiste una città che è la capitale di uno Stato"

## Scelta del dominio
La frase è piuttosto generica, quindi serve riflettere attentamente su quale debba essere il dominio.
- **"Città"** è troppo restrittivo, poiché la frase fa riferimento anche agli Stati.
- Una proposta migliore è **"luoghi"**: abbastanza generico da includere città e Stati.
- Un’alternativa è **"enti geografici"**, che copre città, Stati, continenti, ecc.
Un'altra possibilità consiste nel **unire due domini** separati: uno per le città e uno per gli Stati. In questo caso il dominio sarà: $$D = \{ \text{Città} \cup \text{Stati} \}$$Questa scelta consente di rappresentare relazioni tra elementi appartenenti a classi differenti.
## Formalizzazione logica della frase
Per rappresentare formalmente la proposizione "Esiste una città che è la capitale di uno Stato", possiamo introdurre i seguenti predicati: 
- $\text{Città}(x)$: "x è una città"
- $\text{Stato}(y)$: "y è uno stato"
- $\text{Capitale}(x, y)$: "x è la capitale di y"
- La proposizione si può quindi esprimere come: $$\exists x\ \exists y\ (Città(x) \land Stato(y) \land Capitale(x, y))$$Questa formula afferma che **esistono due entità**, $x$ e $y$, tali che $x$ è una città, $y$ è uno Stato, e $x$ è la capitale di $y$.
### Nota ontologica
A differenza del primo esempio (ontologico), in cui una categoria era una sottoclasse di un’altra (cane → animale), qui la relazione `Capitale(x, y)` **non implica una relazione ontologica** tra `x` e `y`, ma piuttosto una relazione **funzionale e spaziale** tra due entità diverse.
### Definizione estesa del dominio
Nel contesto della rappresentazione della conoscenza per il _machine learning_, è importante selezionare un **dominio** che sia sufficientemente ampio da includere tutte le entità rilevanti per il problema che si vuole modellare. Nel nostro caso, l’obiettivo è rappresentare la frase:
> "Esiste una città che è la capitale di uno Stato"

Per questa frase, il dominio **deve** contenere almeno le **città** e gli **Stati**. Tuttavia, può essere esteso anche a **continenti**, o persino a **pianeti**, se si prevede di esprimere frasi più generali in futuro. L’importante è che, qualunque sia la scelta, gli elementi essenziali (città e Stati) siano sempre presenti.
### Caratteristiche del dominio e utilità dei predicati
Il dominio può essere definito in maniera **informale**. Non è necessario specificarlo con rigore matematico, ma deve essere sufficientemente chiaro da comprendere quali entità vi appartengano. Per esempio, si può usare un insieme chiamato "luoghi", purché sia chiaro che include città e Stati.
Una considerazione importante riguarda l’utilità dei **predicati**. Se il dominio è composto solo da animali, allora un predicato come `Animale(x)` sarebbe **inutile**, perché risulterebbe **sempre vero**. Questo principio vale anche per altri predicati, come `Città(x)` se il dominio è composto solo da città.
Pertanto, è **ragionevole** utilizzare predicati come `Città(x)` e `Stato(x)` solo se il dominio include **diverse tipologie di entità**, altrimenti si rischia la ridondanza.
#### Dominio "Mondo" e considerazioni semantiche
Un’alternativa proposta è usare un dominio molto generale, come “mondo”, che includa qualsiasi tipo di entità: città, Stati, oggetti geografici, ecc. Questo approccio è valido in linea teorica, ma può risultare **troppo generico**, poiché include entità irrilevanti per il problema. È quindi preferibile selezionare un dominio che sia **sufficientemente ampio ma focalizzato**.
#### Predicati e arietà (Arity)
I predicati necessari per la frase analizzata sono:
- $\text{Città}(x)$: predicato unario, vero se $x$ è una città
- $\text{Stato}(x)$: predicato unario, verso se $x$ è uno stato
- $\text{Capitale}(x, y)$: predicato binario, verso se $x$ è la capitale di $y$
Le interpretazioni di questi predicati sono analoghe a quelle viste precedentemente per `Cane(x)` e `Animale(x)`: $$\begin{gather} 
\text{Città}(x) =\text{true} \text{ se } x \text{ è una città, false altrimenti} \\
\text{Stato}(x) = \text{true} \text{ se } x \text{ è uno Stato, false altrimenti} \\
\text{Capitale}(x, y) = \text{true} \text{ se } x \text{ è la capitale di } y, \text{ false altrimenti} \end{gather}$$
#### Predicati di relazione e necessità contestuale
Non è necessario introdurre un predicato per rappresentare la **relazione di appartenenza** tra una città e uno Stato (es. "città che appartiene a uno Stato"), a meno che la frase da rappresentare non lo richieda esplicitamente. Nel nostro caso, il predicato `Capitale(x, y)` è sufficiente per esprimere la relazione desiderata.
#### Considerazioni sul campionamento del dominio
Quando si definisce un dominio misto (ad esempio contenente sia `Roma` che `Italia`), è essenziale poter distinguere i due tipi di entità. Se si campiona casualmente un elemento, potrebbe essere necessario sapere se esso rappresenta una città o uno Stato. È per questo che i predicati `Città(x)` e `Stato(x)` sono utili: permettono di identificare il tipo di ciascun elemento.
#### Formalizzazione della frase
Ora possiamo esprimere formalmente la frase:
> "Esiste una città che è la capitale di uno Stato"

Utilizzando i predicati definiti sopra, la rappresentazione logica è la seguente: $$\exists x \exists y\ (\text{Città}(x) \land \text{Stato}(y) \land \text{Capitale}(x, y))$$Questa formula afferma che **esistono due elementi**, $x$ e $y$, tali che $x$ è una città, $y$ è uno stato, e $x$ è la capitale di $y$.
### Distinzioni tra frasi simili e riformulazione logica
Nel passaggio da **linguaggio naturale** a **logica del primo ordine**, è fondamentale prestare attenzione al significato preciso delle frasi. Consideriamo due proposizioni apparentemente simili ma semanticamente distinte:
1. **Frase 1**:
   "Esiste una città che è la capitale di uno Stato"  
   Formalmente, questa affermazione implica l’esistenza di **una città** e di **uno Stato** tali che la città è la capitale di quello Stato.
   La traduzione in logica del primo ordine è: $$\exists x\, \exists y\, (\text{Città}(x) \land \text{Stato}(y) \land \text{Capitale}(x, y))$$In questa formula, è importante esplicitare **entrambi i quantificatori** esistenziali, uno per ciascuna variabile. 
2. **Frase 2 (Proposta dallo studente)**:
   Per ogni Stato esiste una città che è capitale di quello Stato"
   Questa è una frase generalizzata, che può essere riformulata logicamente come: $$\forall y\, (\text{Stato}(y) \rightarrow \exists x\, (\text{Città}(x) \land \text{Capitale}(x, y)))$$In questo caso, si sta dicendo che **ogni Stato** ha **almeno una capitale**.
### Tecniche di riformulazione per la formalizzazione
Un passaggio utile nella traduzione di frasi in logica è **riformulare la frase in modo condizionale**, ad esempio: 
> "Se $y$ è uno Stato, allora esiste una città $x$ tale che $x$ è la capitale di $y$"

Questo suggerisce direttamente l'uso di un'implicazione, facilitando la costruzione della formula logica
### Costanti: un caso concreto
Supponiamo ora di voler rappresentare la frase:
> "L’Italia ha una capitale"

Questa affermazione introduce un elemento **concreto e specifico** nel dominio: "Italia". Per farlo, dobbiamo introdurre una **costante**, che rappresenti direttamente lo Stato Italia. Le costanti sono usate per riferirsi a **entità specifiche** nel dominio.
Una convenzione utile (ispirata dalla sintassi dei linguaggi di programmazione come Python) è rappresentare le costanti come **stringhe racchiuse fra apici**, ad esempio: $$\text{"Italia"}$$La formalizzazione logica diventa: $$\exists x\, (\text{Città}(x) \land \text{Capitale}(x, \text{"Italia"}))$$Questa formula afferma che **esiste almeno una città che è la capitale dell’Italia**.
### Chiarezza semantica e predicati impliciti
Una possibile osservazione riguarda l’assenza esplicita dell'affermazione: $$\text{Stato}(\text{"Italia"})$$Tecnicamente, nella rappresentazione completa, questa informazione andrebbe inclusa. Tuttavia, nel contesto interpretativo dato, il fatto che "Italia" sia uno Stato può essere **inteso implicitamente**, poiché il predicato `Capitale(x, y)` presuppone che `y` sia uno Stato. 
Quindi, mentre la versione estesa della frase sarebbe: $$\text{Stato}(\text{"Italia"}) \land \exists x\, (\text{Città}(x) \land \text{Capitale}(x, \text{"Italia"}))$$omettendo `Stato("Italia")` non costituisce un errore grave, ma solo una **semplificazione ragionevole** se l’interpretazione semantica lo permette.
#### Riepilogo delle frasi formalizzate
**Esistenza di una capitale**: $$\exists x\, \exists y\, (\text{Città}(x) \land \text{Stato}(y) \land \text{Capitale}(x, y))$$
**Ogni stato ha una capitale**: $$\forall y\, (\text{Stato}(y) \rightarrow \exists x\, (\text{Città}(x) \land \text{Capitale}(x, y)))$$
**L'Italia ha una capitale**
$$\exists x\, (\text{Città}(x) \land \text{Capitale}(x, \text{Italia}))$$o, in forma estesa: $$\text{Stato}(\text{Italia}) \land \exists x\, (\text{Città}(x) \land \text{Capitale}(x, \text{Italia}))$$
## Esiste uno stato di cui Roma è capitale
Un esercizio che potete svolgere autonomamente, partendo dallo stesso contesto già affrontato, consiste nel rappresentare logicamente la frase:
> "Esiste uno Stato di cui Roma è la capitale"

### Costante "Roma"
Nel linguaggio logico, **"Roma"** sarà rappresentata da una **costante**. Le costanti sono usate per rappresentare **nomi propri** all’interno del dominio. Per convenzione, possiamo rappresentare le costanti come **stringhe racchiuse tra apici**.
### Predicato binario e asimmetria
Il predicato `Capitale(x, y)` è **binario** (richiede due argomenti) e **non simmetrico**. Questo significa che: $$\text{Capitale}(x, y) \neq \text{Capitale}(y, x)$$Dire che "Roma è capitale dell’Italia" non equivale logicamente a dire "L’Italia è capitale di Roma". Questo è importante perché in alcuni predicati (es. `Amici(x, y)`) la simmetria può essere assunta: $$\text{Amici}(x, y) \rightarrow \text{Amici}(y, x)$$Nel nostro caso, l’ordine degli argomenti in `Capitale(x, y)` è **semantico**, e va rispettato.
#### Formalizzazione
La frase:
> "Esiste uno Stato di cui Roma è la capitale"

viene espressa in logica del primo ordine come: $$\exists y\, (\text{Stato}(y) \land \text{Capitale}(Roma, y))$$
# Esercizio: ogni persona ha due genitori distinti
Questo esercizio è più complesso e introduce il concetto di **relazione multipla**. La frase da modellare è:

> "Ogni persona ha due genitori distinti"
### Dominio
Il dominio può essere:
- **Persone** oppure, per maggiore generalità:
- **Esseri viventi**
Il secondo approccio permette maggiore flessibilità nei futuri sviluppi logici, anche se in questo esercizio il concetto di persona è centrale.
### Predicati
Definiamo i seguenti predicati:
- $\text{Persona}(x)$: predicato unario: vero se $x$ è una persona
- $\text{Genitore}(x, y)$: predicato binario, vero se $x$ è genitore di $y$.
L'interpretazione del predicato `Genitore(x, y)` è la seguente: $$\text{Genitore}(x, y) = \text{true} \text{ se } x \text{ è genitore di } y, \text{ altrimenti false}$$
#### Struttura della frase
Il passo successivo è riformulare la frase in modo che si avvicini alla sintassi della logica del primo ordine. La frase può essere interpretata come: 
> "Per ogni persona $x$, esistono due individui distinti $y$ e $z$, tali che $y$ è genitore di $x$, $z$ è genitore di $x$, e $y \neq z$".
> 

#### Formalizzazione
$$\forall x\, (\text{Persona}(x) \rightarrow \exists y\, \exists z\, (\text{Genitore}(y, x) \land \text{Genitore}(z, x) \land y \neq z))$$Questa formula afferma che ogni persona ha **almeno due genitori distinti**. Si noti che non si impone che i genitori siano di sesso diverso o con altri vincoli – ci si limita alla distinzione identitaria $y \neq z$
È importante sottolineare che **non esiste una sola formalizzazione corretta** per questo tipo di frasi. In logica del primo ordine, molte frasi possono essere rappresentate **in modi diversi**, variando:
- i **predicati utilizzati**
- la **struttura dei quantificatori**
- l’**ordine degli argomenti**
Ciò che conta è che la **semantica** sia mantenuta coerente.
### Unicità delle variabili: praticità e formalità
Nella formalizzazione logica — specialmente in ambienti computazionali come _Prolog_ — è buona norma utilizzare **nomi di variabili univoci all’interno di ciascuna regola**.
Anche se può sembrare ripetitivo usare variabili con lo stesso nome (ad esempio `x`) in diverse regole o proposizioni, i motori logici come _Prolog_ **rinominano automaticamente le variabili internamente**, garantendo l’unicità. Questo è uno dei motivi per cui, dal punto di vista sintattico, è accettabile riutilizzare gli stessi nomi.
Tuttavia, per chiarezza e leggibilità, è **consigliato scegliere nomi coerenti e parlanti**, ad esempio:
- usare `p` per indicare persone,
- usare `s` per indicare stati,
- o ancora `c` per città.
### Esempio: due genitori distinti
Riprendiamo l’esercizio sulla frase:
> “Ogni persona ha due genitori distinti”

La formalizzazione iniziale vista era: $$\forall x\, (\text{Persona}(x) \rightarrow \exists y\, \exists z\, (\text{Genitore}(y, x) \land \text{Genitore}(z, x) \land y \neq z))$$Questa formula include un confronto di **disuguaglianza** tra due variabili. Ma come si definisce formalmente la disuguaglianza in logica del primo ordine?
#### Predicato di uguaglianza
In logica, l’uguaglianza è rappresentata da un **predicato binario**: $$\text{Uguale}(x, y)$$Questo predicato è **vero** se e solo se $x$ e $y$ sono lo **stesso elemento del dominio**, altrimenti è falso. 
Sebbene formalmente andrebbe **dichiarato** come qualsiasi altro predicato, l’uguaglianza è considerata **intrinseca** alla logica del primo ordine: è **implicita** e quindi può essere utilizzata senza definizione esplicita.
Quindi, anziché scrivere: $\neg \text{Uguale}(x, y)$possiamo usare la notazione simbolica: $$x \neq y$$E, analogamente, per l'uguaglianza: $x = y$.
#### Considerazioni su sintassi e semantica
Quando definiamo **la semantica di un predicato** (ossia il suo significato), **non è necessario utilizzare le stesse variabili** che useremo nella formula. Il ruolo delle variabili è solo quello di **placeholder**.
Questa è un’analogia forte con la programmazione: in un linguaggio come Python, si può definire una funzione `def f(a, b):` anche se in un’altra funzione simile si usano `x` e `y` come nomi. Ciò che conta è la **coerenza interna**.
Quindi, nella semantica possiamo scrivere: $$\text{Uguale}(u, v) = \text{true} \iff u = v$$e poi nella formula vera e propria usare altre variabili: $x \neq z$
#### Uso della disuguaglianza senza dichiarazione
Per motivi di comodità e chiarezza, nei contesti didattici e anche durante un esame, **non è necessario dichiarare formalmente il predicato di uguaglianza o disuguaglianza**, a meno che non sia richiesto esplicitamente. Si assume che tali predicati siano **universali** e condividano la stessa semantica in ogni dominio.
È perfettamente accettabile scrivere: $$x \neq y$$senza dover introdurre il predicato `Uguale(x, y)`
##### Ogni persona ha due genitori distinti
La versione finale e formalmente corretta della frase è: $$\forall p\, (\text{Persona}(p) \rightarrow \exists g_1\, \exists g_2\, (\text{Genitore}(g_1, p) \land \text{Genitore}(g_2, p) \land g_1 \neq g_2))$$Dove:
- $p$: persona
- $g_{1}, g_{2}$: genitori distinti di $p$
Questa struttura è utile per rappresentare **conoscenze strutturali** in sistemi di _machine learning_ simbolico, come knowledge graph, ontologie, o motori di inferenza.
#### Variabili e quantificatori: principi formali
In logica del primo ordine, ogni **variabile** utilizzata in una formula **deve essere introdotta da un quantificatore**, altrimenti la formula non ha significato ben definito. I due quantificatori fondamentali sono:
- ∀: **universale** (“per ogni”)
- ∃: **esistenziale** (“esiste”)
Ad esempio, nella formula: $$\text{Genitore}(z, y)$$se non viene precedentemente dichiarato $\exists z$, non sappiamo se $z$ rappresenta un elemento qualunque o se esiste almeno un tale elemento. È quindi fondamentale esplicitare: $$\exists z\, (\text{Genitore}(z, y))$$Ogni **nuova variabile** introdotta va dunque legata a un **quantificatore**, in base alla struttura logica desiderata (esistenziale o universale).
# Esercizio: ogni persona conosce tutte le altre
Consideriamo la frase:
> "Ogni persona in questa stanza conosce tutte le altre persone"

Questa può essere riformulata come: 
> "Per ogni persona $x$, per ogni persona $z$, $x$ conosce $z$"

Ma attenzione: questa formulazione implica anche che ogni persona conosce sé stessa. Se vogliamo escludere l'autoconoscenza, possiamo usare una condizione di disuguaglianza.
## Predicati
- $\text{Persona}(x)$: vero se $x$ è una persona
- $\text{Conosce}(x, z)$: vero se $x$ conosce $z$
### Formalizzazione (inclusiva)
$$\forall x\, (\text{Persona}(x) \rightarrow \forall z\, (\text{Persona}(z) \rightarrow \text{Conosce}(x, z)))$$
### Formalizzazione (esclusione di se stessi)
$$\forall x\, (\text{Persona}(x) \rightarrow \forall z\, (\text{Persona}(z) \land x \neq z \rightarrow \text{Conosce}(x, z)))$$
# Esercizio 4: se due persone sono amiche, allora condividono un interesse
Consideriamo ora la frase:
> "Se due persone sono amici, allora condividono almeno un interesse"

Questa frase introduce un dominio **esteso**, che include:
- Persone
- Interessi
## Dominio e predicati
Definiamo il dominio come un insieme che comprende **entità umane** e **interessi generici** (attività, passioni, materie, ecc.).
### Predicati unari
- $\text{Persona}(x)$: vero se $x$ è una persona
- $\text{Interesse}(y)$: vero s $y$ è un interesse
**Predicati binari**: 
- $\text{Amici}(x, z)$: vero se $x$ e $z$ sono amici
- $\text{HaInteresse}(x, y)$ vero se $x$ ha interesse $y$
> Nota: il predicato `Amici(x, z)` è **simmetrico**, mentre `HaInteresse(x, y)` no.
### Formalizzazione della frase
La frase può essere riformulata logicamente come: 
> "Per ogni coppia di persone $x$ e $z$, se sono amici, allora esiste un interesse $y$ tale che sia $x$ che $z$ hanno quell'interesse"
#### Formula logica del primo ordine
$$\forall x\, \forall z\, \left( (\text{Persona}(x) \land \text{Persona}(z) \land \text{Amici}(x, z)) \rightarrow \exists y\, (\text{Interesse}(y) \land \text{HaInteresse}(x, y) \land \text{HaInteresse}(z, y)) \right)$$
### Considerazioni sul predicato di interesse
Durante la costruzione del modello, è stato osservato che:
- Non è conveniente rappresentare l’interesse come **funzione** $\text{Interesse}(x) = y$, perché una persona può avere **più di un interesse**.
- È più flessibile e corretto rappresentarlo come **predicato binario** $\text{HaInteresse}$.
- Serve inoltre un predicato unario $\text{Interesse}(y)$ per garantire che $y$ rappresenti effettivamente un interesse valido nel dominio.
### Uso coerente delle variabili
Quando si definiscono i **predicati** e le **formule**, è accettabile riutilizzare le variabili $x, y$ ecc. purché ci sia **coerenza interna**
Nella **semantica** dei predicati (cioè nel loro significato), possiamo usare variabili qualsiasi: $$\text{HaInteresse}(u, v) = \text{true} \text{ se } u \text{ ha l’interesse } v$$Nella **formulazione logica**, invece, le variabili devono essere ben strutturate e correttamente quantificate.
#### Gestione dei predicati e strategie di modellazione
Nel rappresentare frasi complesse in logica del primo ordine, non è sempre necessario definire un predicato per ogni termine del linguaggio naturale. Ad esempio, nella frase:
> "Se due persone sono amici, allora condividono almeno un interesse"

si potrebbe pensare di introdurre un predicato `CondividonoInteresse(x, y)`. Tuttavia, è **più efficiente e preciso** esprimere il concetto di condivisione attraverso l'uso congiunto di predicati esistenti:
- $\text{HaInteresse}(x, z)$: "x ha interesse z"
- $\text{HaInteresse}(y, z)$: "y ha interesse z"
La **condivisione** emerge logicamente dall’intersezione di questi due predicati, senza dover introdurre un costrutto nuovo e ridondante.
#### Costruzione della frase: strategia consigliata
Durante la scrittura di una formula logica, è utile iniziare direttamente dalla **frase da modellare**, individuando prima i **predicati essenziali**. Man mano che si sviluppa la formalizzazione, si può decidere se sono necessari ulteriori predicati o costrutti.
Nel caso in esame, i predicati fondamentali sono:
- $\text{Persona}(x)$
- $\text{Amici}(x, y)$
- $\text{Interesse}(z)$
- $\text{HaInteresse}(x, z)$
#### Formalizzazione logica della frase
Frase in linguaggio naturale:
> "Se due persone sono amici, allora condividono almeno un interesse"

Interpretazione logica corretta:
> "Per ogni coppia di persone $x$ e $y$, se sono amici, allora esiste almeno un interesse $z$ che entrambi condividono"

##### Formula in logica del primo ordine
$$\forall x\, \forall y\, \left( (\text{Persona}(x) \land \text{Persona}(y) \land \text{Amici}(x, y)) \rightarrow \exists z\, (\text{Interesse}(z) \land \text{HaInteresse}(x, z) \land \text{HaInteresse}(y, z)) \right)$$
##### Simmetria e autoconoscenza: serve specificare $x \neq y$
Un punto interessante riguarda la **possibile simmetria del predicato `Amici(x, y)`**, e il fatto che una persona possa essere considerata "amica di sé stessa".
Dal punto di vista formale, se non specifichiamo diversamente, è **ammissibile** che la relazione `Amici(x, x)` sia vera. In questo caso, la formula logica considererebbe anche le **coppie del tipo $x=y$**, dove una persona è amica di sé stessa e condivide interessi con sé stessa.
Questo non è logicamente errato. Infatti, anche in questo caso la parte destra dell’implicazione: $$\exists z\, (\text{Interesse}(z) \land \text{HaInteresse}(x, z) \land \text{HaInteresse}(x, z))$$è vera, perché ogni persona condivide **almeno un interesse con sé stessa**. Quindi **l’implicazione è rispettata**.
Tuttavia, se **si vuole escludere** esplicitamente i casi in cui $x=y$, si può aggiungere una condizione: $$\forall x\, \forall y\, \left( (\text{Persona}(x) \land \text{Persona}(y) \land x \neq y \land \text{Amici}(x, y)) \rightarrow \exists z\, (\text{Interesse}(z) \land \text{HaInteresse}(x, z) \land \text{HaInteresse}(y, z)) \right)$$Entrambe le versioni sono logicamente valide, ma **trasmettono interpretazioni leggermente diverse**.
#### Simboli e semantica: formalismo e significato
Nel costruire formule logiche, è importante ricordare che **i simboli sono puramente sintattici**. Il significato, o **semantica**, dei predicati è definito da noi. Ad esempio: $$\text{HaInteresse}(x, z)$$è solo una struttura finché non ne specifichiamo il significato:
> “$x$ ha interesse per $z$”  
> Vero se $z$ appartiene all’insieme degli interessi di $x$

Questo chiarisce perché **aggiungere o non aggiungere $x \neq y$** cambia il significato della frase nel dominio d’interpretazione, ma **non altera la correttezza logica** della formula.
#### Esempio: sostituzione con costanti
Supponiamo di sostituire $x$ e $y$ con la stessa costante, ad esempio `"Luca"`.
##### Formula senza $x \neq y$ 
$$\text{Amici}(Luca, Luca) \rightarrow \exists z\, (\text{Interesse}(z) \land \text{HaInteresse}(Luca, z) \land \text{HaInteresse}("Luca", z))$$La parte destra è vera se `"Luca"` ha almeno un interesse, quindi l’intera implicazione è **vera**.
##### Formula con $x \neq y$
$$(Luca \neq Luca) \land \text{Amici}(Luca, Luca)$$Qui $\text{Luca} \neq \text{Luca}$ è **falsa**, quindi l'intera congiunzione a sinistra è falsa, rendendo l’implicazione **trivialmente vera** (falso implica qualsiasi cosa = vero), ma **semanticamente** il caso è **escluso** dal ragionamento.
#### Ambiguità nella sostituzione delle variabili nel dominio
Nel contesto della logica del primo ordine, quando si formalizza una proposizione usando variabili, è importante considerare che **ogni combinazione possibile** di elementi del dominio può essere utilizzata come sostituzione. In particolare, anche **sostituire due variabili con lo stesso elemento** è una possibilità legittima.
Per esempio, se $x$ e $y$ rappresentano due persone, e si sostituiscono entrambi con `"Luca"`, l'espressione sarà comunque formalmente valida, anche se non semanticamente rilevante nel contesto specifico.
Tuttavia, in molti esercizi pratici, **il focus è sulle combinazioni distinte**, e i casi in cui $x = y$ sono **trascurabili o irrilevanti**. L'obiettivo è garantire che il modello catturi correttamente il comportamento per i casi significativi (cioè $x \neq y$)
# Esercizio: due persone amano lo stesso genere musicale
## Frase in linguaggio naturale
> "Esistono due persone che amano lo stesso genere musicale"
## Dominio
Il dominio deve contenere almeno due categorie di entità:
- Persone
- Generi musicali
## Predicati
- $\text{Persona}(x)$: predicato unario, vero se $x$ è una persona
- $\text{GenereMusicale}(y)$: predicato unario, vero se $y$ è un genere musicale
- $\text{Ama}(x, y)$: predicato binario, vero se la persona $x$ ama il genere musicale $y$
## Formula logica
$$\exists x\, \exists x'\, \exists y\, \left(
  \text{Persona}(x) \land
  \text{Persona}(x') \land
  \text{GenereMusicale}(y) \land
  \text{Ama}(x, y) \land
  \text{Ama}(x', y) \land
  x \neq x'
\right)
$$Questa formula afferma che **esistono due persone distinte** che amano **lo stesso genere musicale**.
## Estensione: tre persone amano lo stesso genere
### Frase
> "Esistono tre persone che amano lo stesso genere musicale"

Per esprimerlo correttamente, bisogna introdurre una nuova variabile $x''$ e assicurarsi che **tutte le persone siano distinte tra loro**
### Formula logica
$$\exists x\, \exists x'\, \exists x''\, \exists y\, \left(
  \text{Persona}(x) \land
  \text{Persona}(x') \land
  \text{Persona}(x'') \land
  \text{GenereMusicale}(y) \land
  \text{Ama}(x, y) \land
  \text{Ama}(x', y) \land
  \text{Ama}(x'', y) \land
  x \neq x' \land x \neq x'' \land x' \neq x''
\right)
$$
### Limite della logica del primo ordine: contare entità distinte
Questo esercizio evidenzia una **limitazione strutturale** della logica del primo ordine: la **mancanza di un costrutto diretto per esprimere cardinalità** (cioè il numero di elementi distinti che soddisfano una proprietà).
Infatti, per dire che **$n$ persone diverse** condividono un certo interesse, occorre:
- Introdurre $n$ variabili distinte
- Verificare che tutte le variabili siano **mutuamente diverse**
- Confrontare ogni nuova variabile con tutte le precedenti usando $\neq$
#### Complessità del numero di diseguaglianze
Il numero di confronti richiesti cresce **in modo quadratico**: $$\text{Numero di confronti} = \frac{n(n-1)}{2}$$Questo rende la rappresentazione poco scalabile per cardinalità elevate.