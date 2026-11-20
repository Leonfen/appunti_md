# Recap su logica proposizionale
Abbiamo iniziato questa sezione del corso introducendo il **linguaggio della logica proposizionale**, uno strumento che consente di formalizzare frasi del linguaggio naturale in modo tale da poterne analizzare i valori di verità. In questo ambito, abbiamo studiato due algoritmi fondamentali per il ragionamento automatico, entrambi mirati a derivare nuove informazioni da una **base di conoscenza**:
- **Forward Chaining** (catena in avanti)
- **Backward Chaining** (catena all'indietro)
Questi algoritmi si distinguono per la direzione e la modalità con cui applicano le regole logiche per dedurre nuova conoscenza a partire dai fatti noti.
## Limitazioni della logica proposizionale e passaggio alla logica del primo ordine
Successivamente, abbiamo osservato che la logica proposizionale presenta limitazioni espressive: non è adatta a rappresentare relazioni complesse tra oggetti, né a gestire entità variabili. Per superare tali limiti, abbiamo introdotto la **logica del primo ordine** (o logica predicativa).
Questa nuova forma logica amplia il linguaggio proposizionale introducendo:
- **Variabili**
- **Quantificatori** (esistenziale e universale)
- **Funzioni e predicati**
Con la logica del primo ordine, possiamo modellare situazioni più articolate e generali. Ad esempio, possiamo rappresentare conoscenza del tipo: $$\forall x(\text{Umano}(x) \to \text{Mortale}(x))$$che indica che _tutti gli esseri umani sono mortali_.
## Algoritmi di inferenza nella logica del primo ordine
Anche nella logica del primo ordine è possibile applicare meccanismi di inferenza simili a quelli della logica proposizionale. In particolare, abbiamo studiato un’estensione dell’**algoritmo di Forward Chaining**, il cui obiettivo è applicare regole in maniera iterativa per derivare nuovi fatti finché non si può più progredire. Questo processo interattivo viene ripetuto finché non si esauriscono tutte le regole applicabili.
### Algoritmo di Backward chaining
Oggi ci concentriamo sull’**algoritmo di Backward Chaining**, una tecnica di inferenza che, come già visto nella logica proposizionale, ha lo scopo di **rispondere a una specifica query**, anziché dedurre tutta la conoscenza possibile. La differenza chiave rispetto al Forward Chaining è l’approccio orientato all’obiettivo.
Nel contesto della logica proposizionale, una query era spesso un semplice simbolo, come: $P$.
e si cercava di verificare se tale proposizione poteva essere dedotta dalla base di conoscenza. Nel caso della logica del primo ordine, la query assume una forma più espressiva, ad esempio: $Criminale(x)$; dove chiediamo: _quali sono tutte le x per cui vale il predicato Criminale?_
#### Gestione delle query nella logica del primo ordine
Le query, in questo contesto, possono assumere due forme:
1. **Applicate a costanti** – ad esempio: $\text{Criminale(John)}$ 
   In questo caso, stiamo verificando se _John_ è un criminale.
2. **Applicate a variabili**: ad esempio: $$\text{Criminale(x)}$$Qui vogliamo ottenere tutti i valori di _x_ per cui la proposizione è vera, cioè tutte le persone che risultano criminali.
#### Esecuzione dell'algoritmo: strategie
L’algoritmo di Backward Chaining agisce decomponendo la query in sotto-obiettivi e verificando, uno per uno, se essi sono deducibili dalla base di conoscenza. In pratica:
1. Si prende il primo elemento della query.
2. Si verifica se esiste una **regola nella base di conoscenza** in cui l’obiettivo desiderato (_b_) compare nella parte destra (conclusione) dell’implicazione: $$\text{Premessa} \rightarrow b$$
3. Se tale regola esiste, si tenta di dimostrare la premessa
Il processo continua ricorsivamente finché non si trova una dimostrazione valida o si esauriscono tutte le possibilità.
Nell’esempio affrontato in precedenza, relativo al criminale che fornisce armi a uno stato ostile, è possibile porre alla base di conoscenza domande complesse, come:
> "Chi è un criminale secondo i fatti noti?"

La logica del primo ordine consente di trattare questo tipo di domande tramite predicati generali e regole che collegano tra loro informazioni relazionali. Questo approccio consente di generare risposte più articolate e complete.
### Struttura delle regole nel ragionamento logico
Nel contesto della logica del primo ordine applicata al **machine learning simbolico**, le regole che utilizziamo assumono la forma: $$A_{1}, A_{2}, \dots, A_{n} \Rightarrow B$$Questa espressione significa che, se tutte le premesse $A_{1}, A_{2}, \dots, A_{n}$ sono vere, allora possiamo dedurre la verità della conclusione $B$. A differenza di regole più generali, ci concentriamo su quelle in cui la parte destra della regola contiene **soltanto un singolo predicato**, per semplificare l’inferenza.
#### Differenze chiave rispetto la logica proposizionale
Una delle principali differenze rispetto alla logica proposizionale è che le premesse $A_{1}, \dots, A_{n}$ **non sono proposizioni atomiche**, ma **predicati** che possono contenere **variabili**. Questo introduce la necessità di gestire tali variabili tramite un meccanismo di **unificazione**.
Unificazione significa che, per verificare la validità di una premessa, dobbiamo trovare una **sostituzione coerente** delle variabili con costanti o termini, in modo che l'intera regola risulti consistente.
#### Esempio di regola con variabili
Supponiamo di avere una regola nella base di conoscenza del tipo: $$A_{1}(x), A_{2}(x) \Rightarrow B(x)$$e vogliamo dimostrare la verità di: $$B(k)$$Dove $k$ è una costante specifica. In tal caso, dobbiamo verificare se è possibile sostituire $x$ con $k$ in modo che anche $A_{1}(k)$ e $A_{2}(k)$ risultino vere nella base di conoscenza. Oppure, se non esiste un fatto corrispondente, dobbiamo cercare **un’altra regola che implichi $A_{1}(x)$** e tentare di dimostrarla ricorsivamente.
##### Coerenza della sostituzione: unificazione
La verifica della correttezza della sostituzione è centrale: se nella regola compaiono più occorrenze della stessa variabile, la **sostituzione deve essere uniforme**. Ad esempio, se sia $A_{1}$ che $A_{2}$ dipendono da $x$, allora $x$ deve essere sostituito dalla **stessa costante o termine** in entrambe le premesse per garantire coerenza.
Questo principio è fondamentale nel **Backward Chaining** applicato alla logica del primo ordine, così come lo era nella **Forward Chaining**, ma qui la presenza delle variabili aggiunge complessità nella verifica delle regole.
##### Verifica delle condizioni: cosa succede in pratica
Nel momento in cui dobbiamo verificare la validità di un predicato come $B(k)$, possono accadere tra situazioni: 
1. **Esiste una regola** nella forma: $$A_{1}(x), A_{2}(x) \Rightarrow B(x)$$e **una sostituzione coerente** di $x$ con $k$ rende vere anche le premesse, portando quindi alla deduzione di $B(k)$
2. **Esiste un fatto** già presente nella base di conoscenza che corrisponde a $B(k)$, quindi possiamo affermarlo direttamente
3. **Non esiste un fatto né una regola applicabile**: in questo caso, la regola corrente non può essere usata per dedurre $B(k)$, ma non significa che $B(k)$ sia indeducibile in assoluto - dobbiamo cercare un'altra regola o un'altra catena di deduzioni
#### Meccanismo ricorsivo della Backward Chain
Il processo ricorsivo del **Backward Chaining** si svolge nel seguente modo:
1. Si prende la query (es. $B(k)$) e si cerca una la implichi
2. Si spostano i predicati a sinistra nella coda delle query da verificare (stack o coda)
3. Si applica unificazione per verificare le condizioni
4. Se non si riesce a verificare una delle premesse, la regola viene scartata e si cerca un'altra regola con la stessa conclusione
5. Il processo continua finché non si verifica la query o si esauriscono le regole disponibili.
#### Caso di studio: esempio della quarta lezione
Nella quarta lezione abbiamo formalizzato un esempio tratto dal contesto geopolitico:
> “Un cittadino statunitense non può vendere armi a una nazione ostile.”

Abbiamo rappresentato la base di conoscenza con fatti come
- Fatti su chi possiede armi
- Fatti su chi è cittadino di quale nazione
- Fatti su quali nazioni sono ostili
e regole che definiscono **quando un individuo è considerato criminale** in base a certe condizioni.
Abbiamo poi applicato l’inferenza attraverso **Forward Chaining**, deducendo tutti i fatti possibili. Oggi, invece, l’obiettivo è usare la **Backward Chaining** per rispondere a una **query specifica**, come ad esempio:
> “Chi è un criminale?”

e dimostrare come questa tecnica sia in grado di risalire logicamente ai fatti necessari per rispondere alla domanda, utilizzando regole e unificazioni per ottenere risultati coerenti e significativi.
#### Obiettivo dell'inferenza: dedurre che Smith è un criminale
Durante l’attività di deduzione dei fatti nella lezione, ci siamo concentrati su un obiettivo specifico: dimostrare, **a partire da una base di conoscenza**, che l’individuo “Smith” possa essere considerato un **criminale**. Questo è un classico esempio di **inferenza a ritroso (backward chaining)** applicata al machine learning simbolico.
Nella lezione precedente avevamo utilizzato un approccio basato su **forward chaining**, dove il sistema deduceva tutto ciò che era possibile dalla base di conoscenza, e poi si verificava se il fatto di nostro interesse compariva tra quelli dedotti.
##### Differenze tra forward e backward chaining
Con il **backward chaining**, invece, si parte **dal fatto che vogliamo dimostrare**, ad esempio: $$\text{Criminale(Smith)}$$e si cerca, attraverso le regole logiche, di stabilire se questo fatto possa essere inferito dalla base di conoscenza.
In termini computazionali, inseriamo questo obiettivo in una **coda delle query** (detta anche "PILI", ovvero pila delle inferenze da verificare), e iniziamo il processo di verifica logica a ritroso.
##### Applicazione della prima regola
Analizzando la base di conoscenza, troviamo che **esiste una regola**, che chiameremo **Regola 1**, la quale ha nella parte destra il predicato `Criminale(X)`. Quindi, la forma della regola sarà: $$\text{Statunitense(X), Arma(Y)}, \text{Vende(X, Y), Pericoloso(Y)} \Rightarrow \text{Criminale(X)}$$Per usare questa regola per dimostrare che `Criminale(Smith)` è vero, dobbiamo **sostituire la variabile** $X$ con la costante `Smith`, ottenendo le seguenti premesse: $$\text{Statunitense(Smith), \quad Arma(Y), \quad Vende(Smith, Y), \quad Pericoloso(Y)}$$Queste premesse vengono ora **inserite nella coda delle query** da dimostrare, e ciascuna sarà verificata a sua volta.
###### Verifica della premessa: statunitense (Smith)
Per verificare $\text{Statunitense(Smith)}$, possiamo:
1. Cercare se il fatto è presente nella base di conoscenza.
2. Oppure, cercare se esiste una regola che lo implichi.
Nel nostro caso, il fatto è **esplicitamente presente**, quindi questa premessa è **soddisfatta** e può essere **rimossa dalla coda**.
###### Verifica delle premesse con variabili: Arma(Y)
La successiva premessa è $\text{Arma(Y)}$. Qui non abbiamo una costante, ma una **variabile**. Per verificarla, abbiamo due possibilità. 
- Se esiste un fatto nella base di conoscenza che soddisfa $\text{Arma(Y)}$, ad esempio $\text{Arma}(\text{Missile})$, possiamo usare **unificazione** per sostituire $Y = Missile$
- In caso contrario, dobbiamo cercare una **regola** che implichi $\text{Arma}(Y)$
Nel nostro caso, nella base di conoscenza è presente un fatto: $$\text{Arma(Missile)}$$Quindi la premessa è **verificabile con la sostituzione** $\text{Y = Missile}$, e possiamo proseguire con le altre premesse, ora tutte in funzione di $Y = \text{Missile}$
###### Gestione delle variabili con nome identici
Una difficoltà tecnica che si presenta è la **gestione dei nomi delle variabili**. È possibile che variabili con lo stesso nome siano usate in più regole o contesti diversi. Idealmente, ogni variabile dovrebbe avere un **nome univoco**, per evitare ambiguità.
Tuttavia, nei sistemi automatici di inferenza, quando viene caricata una regola, le variabili vengono **rinominate internamente** in modo automatico. Questo permette agli utenti di scrivere più regole usando la stessa notazione per le variabili, ma il sistema le considera come **entità distinte**.
###### Proseguimento dell'esecuzione: vende(Smith, Y)
La prossima premessa è: $$\text{Vende(Smith, Missile)}$$Dopo la sostituzione $Y = Missile$. Anche in questo caso possiamo cercare
- Un fatto diretto nella base di conoscenza.
- Oppure una regola che implichi questo predicato.
Supponiamo che il fatto sia **presente**. La premessa è verificata e possiamo proseguire.
##### Ultima premessa: pericoloso (missile)
L'ultima premessa da verificare è: $$\text{Pericoloso(Missile)}$$
Ancora una volta, ci chiediamo se:
- Esiste un fatto corrispondente.
- Oppure esiste una regola che implica questo predicato.
Poniamo che anche questo fatto sia presente nella base di conoscenza
A questo punto, **tutte le premesse della regola 1 sono soddisfatte**, e possiamo **dedurre**: $$\text{Criminale(Smith)}$$
##### Sostituzioni e unificazione: missile come costante
Nel processo di inferenza, ci troviamo di fronte a una premessa del tipo $$\text{Arma}(Y)$$La base di conoscenza include il **fatto 2**: $$\text{Missile(N)}$$Grazie all’unificazione, possiamo applicare la sostituzione $Y := N$, ossia assegnare a $Y$ il valore $N$. Questo ci permette di trasformare la premessa $\text{Arma(Y)}$ in: $$\text{Arma(N)}$$La logica ci impone che **tutte le occorrenze della variabile** $Y$ all'interno delle premesse della stessa regola devono essere sostituite coerentemente. Dunque, tutte le altre condizioni che contengono $Y$ (come $\text{Vende(Smith, Y)}, \text{Pericoloso(Y)}$) vengono trasformate simultaneamente: $$\text{Vende(Smith, N), \quad Pericoloso(N)}$$
##### Validazione dei fatti con variabili sostituite
Dopo questa sostituzione, dobbiamo proseguire verificando se i nuovi predicati risultanti siano supportati da fatti o regole nella base di conoscenza. Per esempio, ora stiamo cercando di verificare: $$\text{Vende}(Smith, N)$$**Attenzione**: Non stiamo cercando genericamente se _Smith vende qualcosa_; vogliamo sapere **se Smith vende esattamente** $N$. Se nella base di conoscenza esiste solo un fatto come $\text{Vende(Smith, Y)}$, senza ulteriori specificazioni, **non possiamo utilizzarlo** direttamente per inferire $\text{Vende(Smith, N)}$
#### Uso della regola 2: Possesso di missili
Per avanzare, osserviamo che la **regola R2** afferma: $$\text{Missile(X), \quad Possiede(Z, X)} \Rightarrow \text{Arma(X)}$$Ora, per applicare questa regola al nostro caso, dobbiamo effettuare le seguenti **sostituzioni** coerenti: 
- $X:= N$ (dato che stiamo cercando di inferire $\text{Arma(N)}$)
- $Z:= Corea$ (supponendo che corea sia il possessore secondo la base di conoscenza.)
Così, le premesse della regola diventano: $$\text{Missile(N), Possiede(Corea, N)}$$
##### Verifica delle nuove premesse: ridondanza e specificità
###### Missile (N)
Questo fatto è **già presente** nella base di conoscenza, quindi lo consideriamo **verificato**. Tuttavia, si pone una questione interessante: **se un fatto è stato già verificato prima, va riesaminato?**
La risposta dipende dal **contesto della sostituzione**. Se il fatto è lo **stesso identico**, con la **stessa costante**, allora possiamo evitarne la riesecuzione. Se però la struttura è simile ma la costante è diversa o la sostituzione è nuova, dobbiamo procedere con una nuova verifica. In questo caso, avendo già verificato $\text{Missile(N)}$, non è necessario rifarlo.
###### Possiede(Corea, N)
Anche questo fatto è presente nella base di conoscenza. Quindi **entrambe le premesse** della regola R2 sono soddisfatte.
#### Applicazione della regola: inferenza di Arma(N)
Poiché entrambe le premesse sono verificate, possiamo concludere che: $\text{Arma(N)}$ è vera. Questa nuova informazione viene ora propagata nelle ulteriori inferenze, dove ancora ci resta da verificare: $Pericoloso(N)$ Questa è l’**ultima premessa** rimanente della regola iniziale (quella che conduce a $Criminale(Smith)$. Ma ora, causa delle sostituzioni precedenti, $N$ è stato associato a una **costante specifica**, ad esempio $Corea$, e quindi l’ultima verifica diventa: $$Pericoloso(Corea)$$
#### Verifica finale: E' la Corea pericolosa?
L’ultima domanda è se, nella nostra base di conoscenza, esiste il fatto: $$Pericoloso(Corea)$$Se sì, allora **tutte le premesse** della regola originaria sono soddisfatte, e possiamo concludere che: $$Criminale(Smith)$$è una conseguenza valida, dedotta correttamente tramite **backward chaining**, unificazione e verifica delle regole.
##### Applicazione della regola 4 con sostituzioni specifiche
Nel nostro processo di inferenza, identifichiamo la **regola 4** come applicabile alla situazione corrente. Questa regola ha come conclusione il predicato: $$Pericoloso(X)$$Supponiamo che tramite la nostra inferenza precedente abbiamo bisogno di dimostrare: $$Pericoloso(Corea)$$Allora, per applicare correttamente la regola 4, dobbiamo effettuare la sostituzione: $$X:= Corea$$A questo punto, la premessa della regola diventa: $Nemico(Stati Uniti, Corea)$
Questa premessa è effettivamente soddisfatta grazie al **fatto 4** nella base di conoscenza. Quindi possiamo concludere: $$Pericoloso(Corea)$$
#### Conclusione dell'inferenza: Criminale(Smith)
Grazie all'applicazione della regola 4 e alla verifica di tutte le premesse associate, possiamo dire che tutte le condizioni per dedurre: $$Criminale(Smith)$$sono state soddisfatte. L’intero percorso deduttivo, a partire dalla query iniziale, si è concluso con successo.
#### Vantaggio delle sostituzioni coerenti
Un punto importante da osservare è che, avendo **sostituito correttamente** la variabile $Z$ con on `Corea` nel predicato $Pericoloso(Z)$, abbiamo **evitato di esplorare altre strade deduttive inutili**.
Se nella base di conoscenza fosse stato presente anche il fatto: $$Pericoloso(Russia)$$e non avessimo ancora effettuato la sostituzione di $Z:= Corea$, ci saremmo trovati di fronte a due possibili percorsi. 
1. Sostituire $Z:= Russia$ e utilizzare il fatto $Pericoloso(Russia)$
2. Sostituire $Z:=Corea$ e continuare con il percorso previsto
Tuttavia, il primo percorso sarebbe stato **incompatibile con le altre sostituzioni** già effettuate (come $X:= Corea$ o $Y:= N$) perché avrebbe generato una **collisione semantica** tra variabili.
Solo il secondo percorso è coerente con le sostituzioni precedenti, e dunque è quello valido.
##### Importanza della coerenza tra sostituzioni
Questa osservazione è cruciale: se nel processo deduttivo si applicano sostituzioni incoerenti tra le variabili della stessa regola, l’intera deduzione fallisce. È per questo motivo che è stato fondamentale **applicare correttamente la sostituzione** $Z:=Corea$ in tutti i predicati coinvolti dalla regola. 
Così, predicati apparentemente compatibili (come $Pericoloso(Russia)$) vengono **scartati**, perché non possono essere unificati con le restanti parti della regola.
##### Differenze tra foward e backward chaining
Un’altra considerazione interessante riguarda le **differenze operative tra l’algoritmo di forward chaining e quello di backward chaining**.
Nel **forward chaining**, l’algoritmo deduce **tutti i fatti possibili** partendo dalla base di conoscenza, senza considerare se siano rilevanti per la query iniziale. Questo può portare all'inferenza di **fatti inutili**, come ad esempio: $$Nemico(Italia, StatiUniti) \Rightarrow Nemico(Italia, Corea)$$Se un fatto come questo non è necessario per dimostrare $Criminale(Smith)$, comunque verrebbe calcolato e memorizzato, consumando risorse computazionali.
Nel nostro esempio, questo tipo di deduzione **non è utile**, ma sarebbe comunque eseguita dall’algoritmo di forward chaining.
#### Backward chaining: maggiore efficienza
Al contrario, l’algoritmo di **backward chaining** lavora in modo più mirato: esplora **solo** quei percorsi che sono necessari per rispondere alla query. Nel nostro caso, poiché $Nemico(Italia, Corea)$ **non contribuisce alla deduzione di $Criminale(Smith)$**, questo ramo non viene mai esplorato.
Questa caratteristica rende il backward chaining **più efficiente**, soprattutto in contesti dove la base di conoscenza è ampia ma solo una piccola parte è rilevante per la deduzione.
#### Rappresentazione delle basi di conoscenza e inferenza logica
Un elemento centrale nei sistemi di **machine learning simbolico** è la capacità di rappresentare formalmente una **base di conoscenza**, ovvero un insieme strutturato di fatti e regole. Questa rappresentazione è progettata per poter essere elaborata da un **algoritmo di inferenza**, che consente di dedurre nuove informazioni.
In questo contesto, il linguaggio adottato per descrivere le basi di conoscenza è molto simile a quello della **logica del primo ordine**, con predicati, variabili, costanti e regole implicative.
## Linguaggio di rappresentazione: convenzioni sintattiche
Sebbene lo studio formale del linguaggio non sia richiesto per il progetto, è utile conoscerne le convenzioni principali, soprattutto in vista dell'utilizzo di librerie come **`pyke`**, **`experta`** o ambienti Prolog-based, che verranno trattati nella prossima lezione.
Nel nostro esempio abbiamo ricostruito la stessa base di conoscenza utilizzata nei precedenti esercizi, rispettando alcune **convenzioni sintattiche**:
1. **Ordine delle Regole**: a differenza della scrittura tradizionale (premesse ⇒ conclusione), qui le **regole sono scritte al contrario**, con la **conclusione all’inizio**, seguita da `:-` (due punti e trattino) e poi le premesse. Ad esempio: ```
   criminale(S) :- statunitense(S), arma(Y), vende(S, Y), pericoloso(Y).```
2. **Costanti e Variabili**:
    - Le **costanti** sono scritte in **minuscolo** (es. `corea`, `missile`, `smith`).
    - Le **variabili** iniziano con **maiuscola** (es. `X`, `Y`, `Z`).
3. **Predicati**: sono funzioni logiche come `statunitense`, `possiede`, `pericoloso`, che ricevono argomenti tra parentesi.
### Interrogazione della base di conoscenza
Per eseguire un'inferenza, formuliamo una **query** su un predicato. Nel nostro caso: $$\text{criminale(S)}$$vogliamo sapere se, sulla base delle informazioni e regole presenti, è possibile inferire che `Smith` sia un criminale. Questa query è data in input al sistema, che risponde `true` o `false`, a seconda che il fatto sia deducibile o meno.
La libreria o ambiente di inferenza registra e mostra tutti i **passaggi intermedi** dell’algoritmo (backward chaining, in questo caso), permettendoci di osservare in dettaglio il funzionamento logico.
#### Esecuzione dell'inferenza: passaggi dell'algoritmo
Vediamo ora un esempio concreto: il sistema elabora la query `criminale(S)`.
**Ricerca della regola**:
```prolog
criminale(S) :- statunitense(S), arma(Y), vende(S, Y), pericoloso(Y).
```
**Verifica delle premesse**:
Il sistema esamina le premesse della regola:
- `statunitense(S)`
- `arma(Y)`
- `vende(S, Y)`
- `pericoloso(Y)`
Procede a verificare una per una, utilizzando fatti presenti nella base di conoscenza o applicando ulteriori regole.
#### Dettagli sull'unificazione delle variabili
Durante la verifica, il sistema assegna **nomi interni** alle variabili per evitare conflitti. Ad esempio:
- La variabile `Y` della regola viene rinominata internamente in `Y_2646` per distinguersi da altre `Y`.
- In seguito, viene trovata la **regola 3** per `arma(Y)`, che ha una struttura come:
```prolog
arma(X) :- missile(X), possiede(corea, X).
```
Qui, il sistema unifica $X:=M$, dove `M` è il nome della costante `missile`.
#### Esecuzione del ramo deduttivo
Il sistema verifica:
1. `missile(M)`  
    → Presente come fatto nella base di conoscenza
2. `possiede(corea, M)`  
    → Presente anch’esso come fatto
Quindi la regola è soddisfatta e possiamo concludere: $$\text{Arma(M)}$$Tale informazione torna utile per soddisfare una delle premesse della regola 1.
#### Verifica finale della query
Il sistema continua a verificare:
- `vende(S, M)`
- `pericoloso(M)`
Applica regole o recupera i fatti finché tutte le condizioni della regola 1 risultano **soddisfatte**. A quel punto, l’intera regola è attivata, e il fatto `criminale(S)` viene dedotto.
Il sistema restituisce quindi: $\top$; cioè `smith` è deducibile come "criminale".
#### Vantaggi dell'inferenza visuale e passo-passo
La visualizzazione dettagliata dell’esecuzione permette di:
- **Analizzare ogni sostituzione** di variabili (es. `X := M`, `Y := N`)
- **Verificare coerenza tra rami di inferenza**
- **Osservare quali fatti o regole sono stati utilizzati**
Questa modalità rende l’approccio **spiegabile**, ideale nei contesti in cui la tracciabilità dell’inferenza è essenziale, come nella **diagnostica medica**, **giustificazione delle decisioni automatiche**, e **motori esperti**.
#### Interrogare il sistema: criminale(x)
Nel contesto del machine learning simbolico, è frequente interrogare una base di conoscenza per determinare se un certo predicato sia deducibile. Supponiamo di porre la seguente query: $$\text{criminale(X)}$$Il sistema risponde in maniera affermativa e restituisce la sostituzione: $$X = S$$Dove `S` rappresenta, ad esempio, l'individuo "smith". In termini logici, questo significa che: $$\text{criminale(S)}$$è deducibile dalla base di conoscenza e che la **regola associata** può essere soddisfatta con la sostituzione della variabile $X$ col valore $S$.
#### Unificazione del processo deduttivo
Nel processo di backward chaining, il sistema genera una variabile di query (ad es. `X`) e cerca una regola il cui **conseguente** (parte destra) corrisponda a `criminale(X)`. Individuata la regola corretta, procede a sostituire tutte le variabili coerentemente.
Supponiamo che la regola sia: $$\text{criminale(x)} \Leftarrow \text{statunitense(X), arma(Y), vende(X, Y), pericoloso(Y)}$$Il sistema applica: $$X:=S$$e questa sostituzione si propaga anche nelle premesse, ottenendo: $$\text{statunitense(S), arma(Y), vende(S, Y), pericoloso(Y)}$$Da qui in poi il processo continua esattamente come in precedenza, utilizzando la sostituzione nota per le variabili coinvolte. La differenza rispetto alla query iniziale `criminale(S)` è che ora la sostituzione è generata durante l’inferenza, non è già presente nella query.
##### Visualizzazione interattiva dell'inferenza
Il sistema di inferenza non solo risponde alla query, ma consente anche di **visualizzare passo passo** ogni passaggio dell’algoritmo:
- quali regole sono state applicate
- quali predicati sono stati verificati
- quali sostituzioni sono state effettuate
Questa funzionalità è estremamente utile per comprendere il comportamento dell’algoritmo di backward chaining e analizzare in dettaglio anche esempi complessi, come quelli affrontati in lezioni precedenti.
##### Forma ammissibile delle regole
Abbiamo anche discusso un vincolo importante: **le regole devono avere esattamente un predicato nella parte destra**. Sono quindi **escluse** regole con:
- **nessuna conclusione** (es. $A \Rightarrow \emptyset$)
- **più di una conclusione** (es. $A \Rightarrow B_1 \lor B_2$​)
Tali strutture complicano l’inferenza logica, poiché obbligano l’algoritmo ad esplorare **percorsi alternativi e paralleli**, come
1. universo in cui solo $B_{1}$ è vero
2. universo in cui solo $B_{2}$​ è vero
3. universo in cui entrambi sono veri
Questo implica la creazione di **rami di inferenza multipli** che devono essere gestiti e valutati per consistenza. Il problema è che se anche uno solo di questi percorsi porta a contraddizioni nella base di conoscenza, il sistema non ha strumenti per "tornare indietro" e scegliere l’alternativa giusta, almeno nell’algoritmo di **forward chaining**.
## Backward chaining: migliore gestione delle ambiguità
Al contrario, il **backward chaining** è in grado di gestire in modo più efficiente alcune situazioni ambigue. Può, in alcuni casi, evitare percorsi inconsistenti e giungere comunque a una deduzione valida, anche se la base di conoscenza contiene regole "non ammissibili" nella logica classica.
Vedremo in seguito esempi dove il backward chaining riesce a completare correttamente l’inferenza anche con strutture più complesse.
### Esempio avanzato: antonio e la laurea
![[image-1038.png]]
Consideriamo un esempio con struttura più articolata. Supponiamo che vogliamo dimostrare: $$\text{laurea(antonio, luglio)}$$
#### Fatti nella base di conoscenza
- Antonio è candidato alla laurea a luglio.
- Antonio ha ricevuto un voto per l’esame di bioinformatica.
- Lo studente può **accettare o rifiutare** il voto.
Una regola può essere: $$accetta(\text{antonio, bioinformatica}) \lor \text{rifiuta(antonio, bioinformatica)}$$Questa è una regola **disgiuntiva**, quindi formalmente non ammessa nella nostra logica base. Tuttavia, in alcune condizioni, può essere trattata tramite una gestione più avanzata.
In effetti, regole di questo tipo implicano che **almeno una tra le opzioni** sia vera, ma il sistema non è in grado di sapere quale senza ulteriori informazioni.
#### Contesto: simulazione di un motore logico con regole deduttive
In questo esempio esploriamo un **sistema simbolico basato su regole**, tipico nei sistemi esperti o nei modelli di machine learning simbolico. Il nostro obiettivo è valutare se uno studente, Antonio, può laurearsi nella sessione di luglio. Costruiamo una base di conoscenza fatta di **fatti** e **regole**, e applichiamo inferenze successive.
#### Le regole del sistema
Ecco le regole che strutturano il comportamento logico del sistema:
1. **R1**: Se ad Antonio è stato dato un voto per l’esame `E`, allora può decidere se accettarlo o rifiutarlo: $$\text{voto(Antonio, E)} \Rightarrow \text{accetta(antonio, E)} \land \text{rifiuta(antonio, E)}$$
2. **R2**: Se Antonio rifiuta un voto, dovrà rifare l'esame nella prossima sessione: $$\text{rifiuta(antonio, E)} \Rightarrow \text{prossima sessione(antonio, E)}$$
3. **R3**: Se Antonio ha accettato i voti in tutti e tre gli esami richiesti, allora può richiedere la tesi: $$\text{accetta(antonio, bioinformatica)} \land \text{accetta(Antonio, IA)} \land \text{accetta(antonio, ML)} \Rightarrow \text{richiede tesi(antonio)}$$
4. **R4**: Se Antonio ha richiesto la tesi **ed è candidato alla laurea di luglio**, allora si laurea: $$\text{richiede tesi(antonio)} \land \text{cacndidato(antonio, luglio)} \Rightarrow \text{laurea(antonio)}$$
5. **R5 (Regola di Contraddizione)**: Se Antonio è candidato a luglio **ma** deve sostenere un esame nella prossima sessione, si verifica una contraddizione: $$\text{candidato(antonio, luglio)} \land \text{prossima sessione(antonio, E)} \Rightarrow ⊥$$
#### Fatti iniziali
Partiamo con i seguenti **fatti** noti:
- $candidato(antonio,luglio)$
- $voto(antonio,ML)$
Supponiamo che il sistema consideri solo il voto di `ML` (machine learning) inizialmente.
#### Iterazione 1: applicazione della prima regola (R1)
Verifichiamo se possiamo applicare la regola R1:
- Premessa: $voto(antonio,ML)$
- Conclusione: $accetta(antonio, ML) \lor rifiuta(antonio, ML)$
Decidiamo di dedurre: $$\text{rifiuta(antonio, ML)}$$e lo inseriamo nella base di conoscenza. Il sistema sceglie un ramo arbitrario (qui, il rifiuto).
### Iterazione 2: applicazione della seconda regola (R2)
Ora possiamo applicare la regola R2:
- Premessa: $rifiuta(antonio,ML)$
- Conclusione: $prossima\_sessione(antonio, ML)$
Deduciamo: $$\text{prossima sessione}(antonio, ML)$$
### Iterazione 3: applicazione della regola di contraddizione (R5)
A questo punto, abbiamo:
- $candidato(antonio,luglio)$
- $prossima\_sessione(antonio, ML)$
Queste due informazioni attivano la **regola R5**, che implica una **contraddizione logica**:
$$candidato(antonio, luglio) \land prossima\_sessione(antonio, ML) \Rightarrow \bot$$
Il sistema deduce che il percorso attuale porta a un'incoerenza logica. 
#### Osservazione critica: possibilità alternative
Dal punto di vista logico, una **deduzione alternativa** sarebbe stata possibile. Se avessimo scelto di dedurre:
$$accetta(antonio,ML)$$
anziché $rifiuta(antonio,ML)$, il predicato $$prossima\_sessione(antonio, ML)$$ **non sarebbe stato dedotto**, e quindi la contraddizione non si sarebbe mai verificata.
Inoltre, accettando i voti di tutti e tre gli esami (inclusi `bioinfo` e `IA`), avremmo potuto attivare la regola R3 e concludere: $$richiede_tesi(antonio)⇒laurea(antonio)$$
quindi Antonio **avrebbe potuto laurearsi**.
#### Limite del sistema: gestione delle scelte disgiuntive
Il comportamento del sistema mette in evidenza un punto critico: la **gestione delle disgiunzioni**. Poiché la regola R1 prevede un'alternativa (accettare o rifiutare), il sistema fa una scelta arbitraria.
Tuttavia, nel **forward chaining**, una volta fatta una scelta, **non è previsto un meccanismo di backtracking** per esplorare l’alternativa se il percorso attuale porta a contraddizioni.
Questo evidenzia un limite strutturale del metodo, che può portare a **escludere deduzioni corrette** solo perché è stata fatta una scelta iniziale non favorevole.
#### Contraddizione logica nel processo deduttivo
Nel nostro precedente scenario logico, abbiamo osservato che, scegliendo di far **rifiutare ad Antonio il voto** ricevuto per un esame, siamo giunti a una **contraddizione logica**. Questo dimostra che l’algoritmo non è riuscito a esplorare **tutti i percorsi possibili** e si è fermato su un ramo non favorevole.
Questo esempio evidenzia una **limitazione dell’approccio forward chaining**: una volta intrapreso un percorso (es. `rifiuta`), l’algoritmo non è progettato per tornare indietro e valutare alternative (es. `accetta`) qualora si manifesti un conflitto logico.
#### Obiettivo: verificare se antonio può laurearsi
Il nostro obiettivo resta quello di determinare se Antonio può **laurearsi nella sessione di luglio**. Per questo, cambiamo approccio: invece di usare il forward chaining, dove partiamo dai fatti e generiamo deduzioni, **utilizziamo il backward chaining**, che parte dalla **query finale** e cerca di risalire alle condizioni necessarie per verificarla.
Poniamo quindi la **query iniziale**: $$\text{laurea(Antonio)}$$
#### Vantaggio del Backward chaining: costruzione del goal
Nel backward chaining, partiamo dal fatto che vogliamo verificare, e **risaliamo logicamente** alle condizioni che devono essere vere affinché la deduzione sia possibile. Questo consente una gestione più flessibile delle regole disgiuntive, come quella in cui uno studente può **accettare o rifiutare** un voto.
##### Passaggi logici: 
1. **Query**: laurea(antonio)
2. **Regola coinvolta**: $laurea(X)⇐candidato(X,luglio)∧richiedetesi(X)$
3. Sostituendo $X:=antonio$, si richiede:
    - $candidato(antonio,luglio)$
    - $richiedetesi(antonio)$
Il fatto $candidato(antonio,luglio)$ è presente nella base di conoscenza. Rimane da verificare: $$\text{richiede tesi}(antonio)$$
#### Risalendo ai voti accettati
Per verificare $richiede_tesi(antonio)$, si usa la regola:
$$richiede_tesi(X)⇐accetta(X,bioinfo)∧accetta(X,IA)∧accetta(X,ML)$$
Applicando $X:=antonio$, si ottiene che Antonio deve aver accettato tutti e tre i voti:
A questo punto, il sistema verifica se i seguenti fatti sono noti o deducibili:
- $accetta(antonio,bioinfo)$
- $accetta(antonio,IA)$
- $accetta(antonio,ML)$
Supponiamo che nella base di conoscenza sia presente: $$\text{voto(antonio, ML)}$$Tramite backward chaining, si può applicare la regola: $$\text{voto(X, E)} \Rightarrow \text{accetta(X, E)} \lor \text{rifiuta(X, E)}$$e scegliere l’alternativa **"accetta"** anziché "rifiuta". Questo evita la deduzione del fatto: $$\text{prossima sessione}(antonio, E)$$che era causa di contraddizione nella deduzione precedente.
#### Evitare la contraddizione con una scelta consapevole
Scegliendo di accettare il voto per l’esame di Machine Learning (ML), non si attiva la regola: $$\text{rifiuta(X, E)} \Rightarrow \text{prossima sessione}(X, E)$$e quindi la seguente regola di **contraddizione**: $$\text{candidato(antonio, luglio)} \land \text{prossima sessione}(antonio, E) \Rightarrow \bot$$non si verifica. L’intero percorso rimane **coerente**, e la deduzione finale è: $$\text{laurea(antonio)}$$
##### Problema delle regole disgiuntive
Questo esempio dimostra anche **perché si evitano regole con disgiunzioni (**$\lor$) **nella parte destra**, ad esempio: $$\text{voto(antonio, E)} \Rightarrow \text{accetta(antonio, E)} \lor \text{rifiuta(antonio, E)}$$Queste regole costringono l’algoritmo a prendere **una decisione** senza sapere quale porta al successo. Il **forward chaining**, in particolare, non è in grado di gestire bene questi casi: se fa la scelta sbagliata (rifiutare), può portare a un fallimento, anche se esiste una strada corretta.