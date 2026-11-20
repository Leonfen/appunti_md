# Algoritmo di forward chaining
![[image-101.png]]
Uno dei metodi di inferenza più utilizzati è il **forward chaining**. Questo algoritmo funziona in modo iterativo:
1. Si parte da una base di conoscenza contenente un insieme iniziale di fatti.
2. Si applicano le regole disponibili per dedurre nuovi fatti.
3. Il processo continua fino a quando non è più possibile aggiungere nuovi fatti.
A un certo punto, il sistema raggiunge una **convergenza**, ovvero una situazione in cui non emergono ulteriori deduzioni. Questo insieme finale di fatti rappresenta la massima conoscenza deducibile a partire dai dati iniziali.
# Algoritmo di Backward chaining
![[image-102.png]]
Un'altra tecnica importante è il **backward chaining**, che funziona in modo opposto rispetto al forward chaining. Invece di partire da fatti noti per dedurre nuove informazioni, questo metodo cerca di dimostrare una specifica affermazione, detta **query**.
Il funzionamento è il seguente:
1. Dato un fatto $B$ da verificare, controlliamo se è già presente nella base di conoscenza.
2. Se $B$ non è noto, cerchiamo una regola che lo implichi e verifichiamo se le premesse di tale regola sono soddisfatte.
3. Questo processo si ripete in modo ricorsivo fino a ottenere una risposta definitiva:
    - Se riusciamo a dimostrare $B$, allora è **deducibile**.
    - Se non troviamo alcuna catena logica che conduca a $B$, allora non è **deducibile**.
L'algoritmo termina quando la query è stata dimostrata o quando tutte le possibilità sono state esaurite senza successo.
![[image-103.png]]
## Caso particolare: la logica del primo ordine
Finora abbiamo lavorato con la logica proposizionale, ma in futuro introdurremo la **logica del primo ordine**, che permette di utilizzare variabili e quantificatori.
Estenderemo entrambi gli algoritmi (forward e backward chaining) per gestire questa logica più avanzata. In questo contesto, esiste un **terzo caso** che può emergere nel backward chaining, legato alla gestione delle variabili e alla generalizzazione delle regole. Tuttavia, con un'attenta formulazione dell'algoritmo, possiamo evitare questa complicazione e ottenere un processo di inferenza più efficiente.
## Esempio di applicazione dell'algoritmo di Backward chaining
Nell’analisi che segue, vedremo un esempio concreto dell’**algoritmo di Backward Chaining**, esaminando passo dopo passo come esso opera per verificare se un determinato fatto può essere dedotto dalla base di conoscenza.
### Impostazione del problema
Supponiamo di voler verificare se il fatto $Q$ è vero, data una base di conoscenza composta dalle regole $R_{1}, R_{4}$ e dai fatti $F_{1}, F_{2}$
All'inizio, inseriamo solo $Q$ nella **queue (coda di ricerca)** e cerchiamo una regola che possa implicare $Q$, ossia una regola in cui $Q$ sia presente nella parte destra.
### Prima iterazione: applicazione della regola $R_{1}$
Troviamo la regola $R_{1}$, che afferma: $$P_{1} \Rightarrow Q$$Ciò significa che se $P_{1}$ è vero, allora $Q$ è vero. Dato che vogliamo verificare $Q$, dobbiamo ora verificare la verità di $P_{1}$.
- Rimuoviamo $Q$ dalla queue
- Aggiungiamo $P_{1}$ alla queue, poiché non è ancora noto se sia vero o meno. 
### Seconda iterazione: verifica di $P_{1}$ con la regola $R_{2}$
Cerchiamo ora una regola che implichi $P_{1}$. La troviamo in $R_{2}$, che afferma: $$L, M \Rightarrow P_{1}$$Ciò significa che $P_{1}$ è vero se entrambi $L$ e $M$ sono veri. Poiché non sappiamo ancora se $L$ e $M$ siano veri, li aggiungiamo alla queue. 
- Rimuoviamo $P_{1}$ dalla queue
- Aggiungiamo $L$ e $M$ alla queue.
### Terza iterazione: verifica di $L$ con la regola $R_{4}$
Cerchiamo ora una regola che implichi $L$. Troviamo $R_{4}$, che afferma: $$A, B \Rightarrow L$$Se $A$ e $B$ sono veri, allora $L$ è vero. Tuttavia, sappiamo già che $A$ e $B$ appartengono alla base di conoscenza, quindi possiamo concludere che $L$ è effettivamente vero. 
- Rimuoviamo $L$ dalla queue. 
Ora ci rimane solo $M$ da verificare.
### Quarta iterazione: verifica di $M$ con la regola $R_{5}$
Cerchiamo una regola che implichi $M$. Troviamo $R_{5}$, che afferma: $$L, G \Rightarrow M$$
Ma abbiamo già verificato che $L$ è vero, quindi ora dobbiamo solo verificare se $G$ è vero. 
- Rimuoviamo $M$ dalla queue
- Aggiungiamo $G$ alla queue. 
Supponiamo che $G$ sia presente nella base di conoscenza, quindi possiamo confermare che anche $M$ è vero.
A questo punto, tutti i fatti necessari per dedurre $Q$ sono stati verificati, quindi l'algoritmo termina con una risposta **positiva** $Q$ **è deducibile dalla base di conoscenza**. 
### Ottimizzazione dell'algoritmo: evitare cicli inutili
Notiamo che in una delle iterazioni abbiamo verificato due volte $L$. Questo tipo di ripetizione può portare a cicli infiniti. Per evitarlo, possiamo modificare l'algoritmo aggiungendo un controllo che impedisca la reinserzione di un elemento già verificato nella queue.
Nella logica del primo ordine, la gestione delle variabili può portare a cicli ancora più complessi, che non sempre possono essere evitati facilmente. Tuttavia, per la logica proposizionale, possiamo risolvere il problema semplicemente registrando i fatti già verificati e impedendo di riesaminarli.
#### Ottimizzazione dell'algoritmo: evitare operazioni ridondanti
Nell'algoritmo che stiamo studiando, notiamo che in alcuni casi un fatto viene verificato più volte, come nel caso di $L$, che è stato esaminato due volte. Sebbene ciò non abbia causato problemi in questo esempio specifico, potrebbe portare a inefficienze in altri scenari.
Un modo per ottimizzare il processo è aggiungere un controllo che impedisca di estrarre lo stesso elemento dalla coda più di una volta. Se un fatto è già stato verificato, non è necessario riesaminarlo. Questa ottimizzazione può risultare fondamentale in sistemi complessi, dove evitare operazioni ridondanti aiuta a prevenire cicli infiniti.
### Caso applicativo: diagnosi medica basata su regole
![[image-104.png]]
Consideriamo ora un problema reale per applicare questi concetti: la gestione della diagnosi di un paziente attraverso un sistema basato su regole. La **base di conoscenza** contiene i seguenti fatti relativi a un paziente:
- $F_{1}$: il paziente ha la febbre
- $F_{2}$: il paziente ha la tosse
- $F_{3}$: gli esami mostrano un numero elevato di globuli bianchi
- $F_{4}$: il paziente ha subito un intervento chirurgico.
Le **regole** di inferenza sono le seguenti:
1. Se il paziente ha sia la febbre che la tosse, allora ha un’infezione. $$\text{Febbre } \land \text{ Tosse} \Rightarrow \text{Infezione}$$
2. Se il paziente ha un'infezione e un numero elevato di globuli bianchi, allora ha la malattia $X$: $$\text{Infezione } \land \text{ Globuli Bianchi Alti} \Rightarrow \text{ Malattia }X$$
3. Se il paziente ha la malattia $X$ ed è a rischio, allora necessita di un trattamento: $$\text{Malattia } X \land \text{Rischio} \Rightarrow \text{Trattamento Necessario}$$
4. Se il paziente ha un numero elevato di globuli bianchi a seguito di un intervento, allora è considerato a rischio. $$\text{Globuli bianchi alti} \land \text{Intervento} \Rightarrow \text{Rischio}$$
#### Domanda: il paziente ha malattia $X$?
Dato l'insieme di fatti iniziali $\{ F_{1}, F_{2}, F_{3}, F_{4} \}$, possiamo usare due strategie per rispondere alla domanda:
1. **Forward Chaining**: Partiamo dai fatti noti e applichiamo tutte le regole per dedurre nuovi fatti finché non otteniamo una risposta.
2. **Backward Chaining**: Partiamo dall'obiettivo (ovvero verificare se il paziente ha la malattia X) e cerchiamo di dimostrare la sua validità risalendo ai fatti noti.
#### Applicazione del forward chaining
Nel **Forward Chaining**, applichiamo le regole sistematicamente:
1. **Applicazione di R1**:
    - Febbre e Tosse sono veri ($F_{1}, F_{2}$), quindi possiamo inferire che il paziente ha un'infezione
2. **Applicazione di R2**:
    - Il paziente ha un'infezione e globuli bianchi alti ($F_{3}$​), quindi possiamo inferire che ha la malattia $X$.    
3. **Risultato**: La malattia $X$ è deducibile dalla base di conoscenza.
Tuttavia, il problema del Forward Chaining è che potrebbe produrre deduzioni superflue: se l'obiettivo è solo sapere se il paziente ha la malattia $X$, potremmo finire per dedurre anche altre informazioni inutili.
#### Applicazione del Backward chaining
Nel **Backward Chaining**, partiamo dall'obiettivo e risaliamo ai fatti noti:
1. **Verifica della malattia** $X$: 
	1. Secondo la regola $R_{2}$, $X$ è vero se il paziente ha un'infezione e globuli bianchi alti
2. **Verifica dell'infezione**:
	1. Secondo la regola $R_{1}$, il paziente ha un'infezione se ha febbre e tosse. 
3. **Verifica dei fatti di base**:
	1. Febbre ($F_{1}$) e Tosse ($F_{2}$) sono dati nella base di conoscenza, quindi possiamo confermare l'infezione
	2. Globuli bianchi alti ($F_{3}$) è anch'esso presente nella base di conoscenza.
Poiché tutte le condizioni per dedurre $X$ sono soddisfatte, possiamo concludere che **il paziente ha la malattia $X$**.
#### Qual è il metodo più efficiente
- **Forward Chaining** calcola tutto ciò che è deducibile, anche informazioni non necessarie. In problemi complessi, questo può essere poco efficiente.
- **Backward Chaining** è spesso più efficace quando vogliamo dimostrare un singolo fatto, evitando di calcolare inferenze inutili.
In questo caso, il **Backward Chaining** ha permesso di rispondere alla domanda senza dover elaborare tutti i possibili fatti deducibili, risultando più efficiente.
#### Applicazione delle regole per inferiore la malattia $X$
Dobbiamo determinare se un paziente ha la **malattia** $X$, partendo dai fatti presenti nella **base di conoscenza** e utilizzando le regole del sistema. 
La **regola 2** stabilisce che: $$\text{Infezione } \land \text{Globuli bianchi alti} \Rightarrow \text{Malattia} X$$Verifichiamo se possiamo applicare questa regola.
- Il fatto **"Globuli Bianchi Alti"** è già presente nella base di conoscenza.
- Il fatto **"Infezione"** non è esplicitamente presente.
Quindi, per confermare la malattia $X$, dobbiamo prima verificare se il paziente ha un'infezione. 
#### Deduciamo l'infezione
Per stabilire se il paziente ha un’infezione, consultiamo la **regola 1**: $$\text{Febbre} \land \text{Tosse} \Rightarrow \text{Infezione}$$Controlliamo i fatti disponibili:
- **Febbre** e **Tosse** sono presenti nella base di conoscenza.
- Quindi, possiamo dedurre che il paziente ha un’**infezione**.
Ora, avendo confermato che il paziente ha un’infezione e che i suoi globuli bianchi sono alti, possiamo applicare la **regola 2** e dedurre che il paziente ha la **malattia** $X$.
### Visualizzazione del processo di inferenza
Abbiamo dimostrato che la malattia $X$ è vera, partendo dai fatti iniziali e applicando le regole. Questo processo può essere rappresentato con un **diagramma di inferenza**, che mostra il percorso logico seguito dal modello.
Il diagramma offre una spiegazione della risposta ottenuta, dimostrando in modo chiaro come la conoscenza iniziale porta alla conclusione finale.
Ma possiamo ottenere più spiegazioni per lo stesso problema?
#### Machine learning e spiegazioni delle decisioni
Nella **logica simbolica**, la spiegazione di una conclusione si basa sulle regole definite nella base di conoscenza. Tuttavia, nel **machine learning**, le spiegazioni possono essere più complesse, specialmente nei modelli **black-box**.
In un sistema basato su regole, la trasparenza è massima: possiamo sempre risalire ai motivi di una decisione. In un modello di **machine learning**, invece, la spiegazione può essere generata automaticamente sulla base dei dati di addestramento.
Se utilizziamo un **modello di apprendimento supervisionato**, la risposta non è più basata su regole esplicite, ma su una funzione appresa dai dati. Questo può rendere difficile interpretare il motivo di una decisione.
Nei modelli più semplici (come alberi decisionali o regressioni lineari), è possibile estrarre spiegazioni. Nei modelli più complessi (come reti neurali profonde), le spiegazioni diventano meno comprensibili e richiedono tecniche specializzate.
#### Determinare se il paziente ha bisogno di trattamento
Ora rispondiamo alla domanda: il paziente deve ricevere un **trattamento**?
Consultiamo la **regola 3**, che stabilisce che se un paziente ha la **malattia** $X$ ed è considerato **a rischio**, allora deve ricevere un trattamento: $$\text{Malattia }X \land \text{Rischio} \Rightarrow \text{Trattamento necessario}$$Abbiamo già dimostrato che il paziente ha la **malattia** $X$. Ora dobbiamo verificare se è **a rischio**.
#### Determinare se il paziente è a rischio
Per stabilire se il paziente è a rischio, consultiamo la **regola 4**: $$\text{Globuli bianchi alti} \land \text{Intervento} \Rightarrow \text{Rischio}$$Verifichiamo i fatti:
- Il paziente ha **globuli bianchi alti**.
- Il paziente ha subito un **intervento**.
Quindi, possiamo dedurre che il paziente è **a rischio**.
Ora possiamo applicare la **regola 3** e concludere che il paziente ha **bisogno di trattamento**.
#### Backward vs Forward chaining: efficienza computazionale
Abbiamo utilizzato un approccio **Backward Chaining**, partendo dall'obiettivo (determinare se il paziente ha la malattia $X$ o necessita di trattamento) e risalendo ai fatti noti.
Se avessimo usato un **Forward Chaining**, avremmo dedotto tutti i possibili fatti derivabili dalla base di conoscenza, con un costo computazionale maggiore.
In problemi complessi, il **Backward Chaining** è spesso più efficiente perché evita di generare informazioni non necessarie.
### Struttura della coda (Queue)
Una **coda** è una struttura dati che segue la politica **FIFO** (_First In, First Out_), ovvero il primo elemento inserito è il primo a essere estratto.
Un esempio classico è quello di un **pila di piatti**:
- Il primo piatto inserito (alla base della pila) è l’ultimo che verrà rimosso.
- L’ultimo piatto aggiunto è il primo che verrà preso.
Nel caso di una **coda** in un algoritmo di ricerca, invece, l’elemento che viene estratto per primo è quello che è stato inserito per primo.
#### Gestione della coda nella ricerca
Immaginiamo di avere una coda che memorizza i nodi di un **albero**. Leggiamo gli elementi da sinistra a destra, seguendo questa regola:
- L'elemento più a sinistra è il primo che analizziamo.
- I nuovi elementi vengono aggiunti alla fine della coda.
- Quelli più a destra saranno gli ultimi a essere esaminati.
Se utilizziamo questa coda in un algoritmo di ricerca, possiamo ottenere due strategie differenti:
1. **Ricerca in Profondità (DFS - Depth First Search)**
    - Utilizza una **pila (stack)** invece di una coda.
    - Esplora il primo figlio di un nodo prima di passare ai successivi.
    - La visita procede in profondità, esplorando ogni ramo fino alla fine prima di tornare indietro.
2. **Ricerca in Ampiezza (BFS - Breadth First Search)**
    - Utilizza una **coda (queue)**.
    - Esplora tutti i nodi a una certa distanza dalla radice prima di passare a quelli successivi.
    - La visita procede livello per livello.
##### Esempio di ricerca in ampiezza (BFS)
In una BFS, la distanza dei nodi dalla **radice** segue un ordine crescente:
- Il nodo radice ha profondità 0.
- I figli della radice hanno profondità 1.
- I figli dei figli hanno profondità 2, e così via.
Questo significa che **prima visitiamo tutti i nodi a profondità 0, poi quelli a profondità 1, poi quelli a profondità 2**, e così via.
##### Esempio di ricerca in profondità (DFS)
In una DFS, la visita segue una logica diversa:
- Esploriamo prima il **figlio sinistro**.
- Poi il primo figlio del figlio sinistro.
- Procediamo così fino a raggiungere una foglia.
- Poi torniamo indietro ed esploriamo il prossimo ramo.
In pratica, visitiamo un intero ramo **prima** di passare agli altri.
##### Differenze tra DFS e BFS
La differenza tra le due strategie sta nel modo in cui i nodi vengono **inseriti nella lista di esplorazione**:
- La **BFS** segue un ordine **orizzontale**, livello per livello.
- La **DFS** segue un ordine **verticale**, scendendo lungo un ramo prima di passare a quello successivo.
Questa differenza diventa fondamentale quando si applicano questi algoritmi a problemi di **machine learning**, come la ricerca di soluzioni in un **grafo**, l'ottimizzazione di funzioni o l'esplorazione di alberi decisionali.
### Applicazione agli algoritmi di inferenza
Nella ricerca di informazioni all'interno di una **base di conoscenza**, utilizziamo regole per dedurre nuove informazioni.
Supponiamo di avere la **regola 5**: $$\text{Intervento Recente} \land \text{Globuli bianchi alti} \Rightarrow \text{Condizione critica}$$Se entrambi i fatti sono presenti nella base di conoscenza, possiamo dedurre che il paziente si trova in **condizione critica**.
Nel processo di inferenza, seguiamo questi passaggi:
1. Controlliamo la **base di conoscenza** per vedere se i fatti necessari sono già noti.
2. Se non lo sono, cerchiamo una **regola** che possa dedurli a partire da altri fatti.
3. Ripetiamo il processo fino a ottenere una risposta finale.
Questo metodo può essere implementato con due strategie:
- **Backward Chaining (Deduzione all’indietro)** → Partiamo dall'obiettivo e risaliamo alle cause.
- **Forward Chaining (Deduzione in avanti)** → Partiamo dai fatti noti e deduciamo nuove informazioni.
#### Esempio di inferenza con forward chaining
Se utilizziamo un **algoritmo di Forward Chaining**, potremmo ottenere anche altre deduzioni che non sono direttamente rilevanti alla nostra domanda.
Ad esempio, supponiamo di avere un nuovo fatto dedotto dal modello, chiamato **PF**. Se la nostra domanda riguarda solo una malattia specifica, l’informazione su **PF** potrebbe non essere utile.
Il **Backward Chaining**, invece, si focalizza solo sulla risposta richiesta, evitando di calcolare informazioni superflue.
### Caso di studio: controllo di una comunità
Un altro esempio di inferenza riguarda il controllo di una comunità. Supponiamo di voler verificare se una determinata condizione è vera.
Ci chiediamo:
- **"Esiste una regola che implica dolore al petto?"**
Se nessuna regola nella **base di conoscenza** può giustificare questo fatto, allora la nostra inferenza termina senza risultati.
In questo caso, la **coda (queue)** diventa **vuota**, e il nostro processo di deduzione non può andare oltre.
Abbiamo visto come le **code (queue)** e le **pile (stack)** siano strumenti fondamentali negli algoritmi di ricerca e di inferenza.
- La **BFS (Breadth First Search)** usa una **coda** e visita i nodi **livello per livello**.
- La **DFS (Depth First Search)** usa una **pila** e visita un **ramo alla volta**.
- Nei **sistemi esperti**, possiamo usare **Forward Chaining** (deduzione in avanti) o **Backward Chaining** (deduzione all’indietro).
- Il metodo scelto dipende dal problema: la **BFS** è utile per trovare il percorso più corto, mentre la **DFS** è utile in problemi di esplorazione profonda.
Questi concetti sono essenziali non solo nella **teoria dei grafi**, ma anche in ambiti come l'**intelligenza artificiale** e il **machine learning**.
### Definizione del problema nei processi di inferenza
Supponiamo di avere una **base di conoscenza** contenente informazioni su un paziente. Questo paziente arriva in ospedale e ci fornisce alcuni **sintomi iniziali**, come febbre e tosse. Inoltre, i risultati dei test mostrano che ha subito un intervento chirurgico di recente.
L'obiettivo del nostro sistema è **dedurre tutte le informazioni possibili** sulla condizione del paziente utilizzando le regole presenti nella base di conoscenza.
#### Prima iterazione: identificazione delle regole applicabili
Nel primo passo, il sistema analizza i **fatti iniziali**:
- Febbre
- Tosse
- Globuli bianchi elevati
- Intervento chirurgico recente
Ora, il sistema verifica **quali regole possono essere applicate** con le informazioni disponibili.
Se consideriamo un set di regole numerate (Regola 1, Regola 2, ecc.), controlliamo se possiamo applicare la **Regola 3** o la **Regola 4**:
- **Regola 3** → Non può essere utilizzata ancora.
- **Regola 4** → Non può essere applicata in questa iterazione.
Alla fine della prima iterazione, il sistema aggiorna i **fatti conosciuti** e passa alla successiva.
#### Seconda iterazione: aggiornamento della base di conoscenza
Durante la seconda iterazione, alcune informazioni diventano **disponibili** grazie all'uso di regole precedenti.
Se un nuovo fatto $M_{1}$​ è stato dedotto, aggiorniamo il nostro insieme di fatti: $$F_{2} = F_{1} \cup \{ M_{1} \}$$
Dove:
- $F_{1}$ rappresenta l'insieme dei fatti alla prima iterazione
- $M_{1}$ è un nuovo fatto derivato dall'applicazione di una regola. 
Adesso possiamo controllare se altre regole diventano applicabili.
#### Terza iterazione: applicazione di nuove regole
Nella terza iterazione, alcune nuove regole possono finalmente essere applicate. Ad esempio, se la **Regola 4** è ora utilizzabile, possiamo dedurre un nuovo fatto $M_{2}$
Aggiorniamo quindi la nostra base di conoscenza: $$F_{3} = F_{2} \cup \{ M_{2} \}$$A questo punto, il sistema verifica se ci sono ancora regole applicabili o se è necessario un ulteriore passo di inferenza.
#### Quarta iterazione: verifica delle condizioni di arresto
Alla quarta iterazione, controlliamo se esistono ancora regole che possiamo applicare. Se nessuna regola può essere utilizzata, il processo di inferenza si **ferma** e la base di conoscenza non viene più aggiornata: $$F_{4} = F_{3}$$Ciò significa che il sistema ha esaurito le possibilità di deduzione e ha raggiunto uno stato stabile.
#### Risultato finale
Al termine del processo, il nostro sistema ha raccolto tutte le informazioni possibili riguardo al paziente, basandosi sui **sintomi iniziali e sulle deduzioni effettuate attraverso le regole**.
Se il sistema è stato progettato per diagnosticare malattie, il risultato potrebbe essere:
- Il paziente ha una **malattia X**.
- Necessita di un **trattamento specifico**.
Questa deduzione si basa sulle **regole di inferenza** applicate nel tempo, con il continuo aggiornamento della **base di conoscenza**.
### Inferenza e organizzazione delle regole nei sistemi basati su logica
In questa analisi approfondiamo il funzionamento dell’inferenza in un sistema basato su regole logiche, esaminando come la **struttura delle regole** influenzi il percorso di deduzione. Studieremo un algoritmo di risoluzione, il concetto di backtracking e l’importanza dell’ordine delle regole nella logica dichiarativa.
#### Definizione del problema
Abbiamo una base di conoscenza composta da **fatti e regole logiche**. La nostra **query di interesse** è **P**, e vogliamo determinare se può essere derivata utilizzando le regole disponibili.
Un errore comune è cercare di dimostrare direttamente **C**, ma il nostro obiettivo è **P**, quindi la deduzione deve essere strutturata in modo corretto per evitare percorsi non validi.
Per procedere, dobbiamo identificare le **regole applicabili** e seguire una strategia di inferenza che ottimizzi il processo.
#### Esecuzione dell'algoritmo di inferenza
L’algoritmo inizia con una **prima scelta**, analizzando i fatti conosciuti e le regole disponibili.
1. Abbiamo **B** tra i fatti iniziali.
2. Identifichiamo le regole che coinvolgono **B** e le applichiamo una alla volta.
3. Controlliamo se **B** ci permette di derivare **A** o **C** attraverso regole specifiche.
Se una regola non è applicabile immediatamente, torniamo indietro e proviamo un altro percorso di deduzione.
##### Backtracking e scelta delle regole
Il sistema utilizza un meccanismo di **backtracking** quando un percorso non porta al risultato desiderato.
1. Se un insieme di regole non conduce alla conclusione corretta, si torna indietro.
2. Si tenta di applicare un'altra regola per ottenere il fatto necessario.
3. Questo processo continua fino a quando non si trova un percorso valido o si esauriscono le possibilità.
Ad esempio, se la **Regola 2** non è efficace, possiamo provare prima la **Regola 1**, verificando se un altro approccio può portare al risultato desiderato.
##### Struttura delle regole e ordine di esecuzione
Le regole della base di conoscenza sono strutturate nel seguente modo:
- **Regola R1:** Se $A$ è vero, allora $B$ è vero.
- **Regola R2:** Se $B$ è vero, allora $C$ è vero.
- **Regola R3:** Se $A$ è vero, allora $C$ è vero.
Se l'ordine delle regole viene modificato, il comportamento dell’algoritmo cambia. Per esempio:
- Se applichiamo prima **R3**, otteniamo immediatamente **C**.
- Se invece seguiamo il percorso **R1 → R2**, il processo è più lungo.
Il sistema logico segue un percorso di deduzione predefinito, ma può riorganizzare il proprio comportamento sulla base delle regole disponibili.
##### Esecuzione nel linguaggio Prolog
Per dimostrare questo concetto, possiamo utilizzare **Prolog**, un linguaggio di programmazione logica basato su inferenza e regole.
In Prolog, le regole sono scritte nella forma:
```prolog
c :- b.
b :- a.
a.
```
Questo significa che:
- **A è un fatto noto**.
- **B è vero se A è vero**.
- **C è vero se B è vero**.
Se interroghiamo il sistema con `?- c.`, Prolog seguirà la catena di deduzione:
1. **C è vero se B è vero**
2. **B è vero se A è vero**
3. **A è noto, quindi B è vero**
4. **B è vero, quindi C è vero**
Se invertiamo l’ordine delle regole, il percorso seguito può cambiare, influenzando le prestazioni del sistema.
##### Backtracking e percorsi alternativi
Se esistono più modi per ottenere un risultato, il sistema esplora tutte le possibilità:
1. **Percorso 1:** $A→B→C$.
2. **Percorso 2:** $A→C$ direttamente
3. **Percorso 3:** Se esistono più regole per derivare **B**, il sistema esplora ogni possibilità.
Quando il primo percorso non porta a una soluzione, il sistema torna indietro e prova un’altra strada.
Questo meccanismo è fondamentale nei **motori di inferenza basati su logica**, come quelli utilizzati nei sistemi esperti e nell’**intelligenza artificiale simbolica**.
#### Loop infiniti e strategie di risoluzione nei sistemi basati su logica
Nel contesto dei sistemi basati su regole logiche, è possibile generare un numero potenzialmente infinito di deduzioni, il che può portare a cicli infiniti se non si adottano strategie adeguate per gestirli. In questa analisi vedremo come si creano questi cicli, come influenzano il processo di inferenza e quali strategie adottare per evitarli.
#### Deduzioni infinite e struttura dei percorsi
Immaginiamo di voler trovare tutti i possibili percorsi che portano da **B** a **C** in un sistema di regole logiche. Il numero di percorsi è **potenzialmente infinito**, perché possiamo compiere un numero arbitrario di passaggi attraverso **A** prima di giungere a **C**.
Ad esempio, possiamo generare catene di deduzioni in cui:
- Il primo percorso porta direttamente a **C**.
- Il secondo include un passaggio intermedio in più attraverso **A**.
- Il terzo ha due cicli su **A**, e così via.
In generale, il percorso **n-esimo** avrà **n** ripetizioni del passaggio attraverso **A** prima di giungere a **C**.
Poiché queste deduzioni crescono in lunghezza, il sistema potrebbe impiegare sempre più tempo per generarle, pur rimanendo limitato a catene **finite** di inferenze. Tuttavia, il numero totale di percorsi è **infinito** in quanto è sempre possibile aggiungere ulteriori cicli intermedi.
#### Esempio di prodotto cartesiano e logica temporale
Un'analogia utile per visualizzare questo concetto è l'idea di un **prodotto cartesiano** tra insiemi di regole. Questa rappresentazione aiuta a comprendere come gli stati possibili del sistema si moltiplichino combinando diverse deduzioni.
Questo è particolarmente utile in contesti come la **logica temporale**, dove si analizzano sequenze di eventi con dipendenze cicliche. In tali situazioni, è fondamentale gestire i cicli per evitare loop infiniti nel ragionamento del sistema.
##### Problemi di Loop nei sistemi basati su regole
Un problema tipico nei sistemi basati su regole è la **presenza di cicli infiniti**. Questo accade quando una regola fa riferimento a se stessa direttamente o indirettamente, generando un **loop logico**.
Ad esempio, consideriamo il seguente insieme di regole:
```prolog
l :- p.
p :- l.
```
Qui, per provare **l**, il sistema deve dimostrare **p**, ma **p** dipende a sua volta da **l**, creando un ciclo senza fine.
#### Soluzioni per evitare i loop
Esistono diverse strategie per gestire questi problemi:
1. **Modificare l'ordine delle regole**
    - A volte, invertire l'ordine di applicazione delle regole può evitare loop indesiderati.
2. **Evitare dipendenze cicliche**
    - Ristrutturare le regole in modo che non si richiamino reciprocamente senza un criterio di arresto.
3. **Limitare il numero di iterazioni**
    - Imporre un limite massimo al numero di passi di inferenza può prevenire loop infiniti.
4. **Usare euristiche per la terminazione**
    - Algoritmi che riconoscono cicli e interrompono l’esecuzione quando viene rilevata una ripetizione.
#### Simulazione in prolog
Se scriviamo la base di conoscenza in **Prolog** e interroghiamo il sistema con `?- l.`, il programma entrerà in un loop infinito, perché continuerà a richiedere **p**, che a sua volta richiederà **l**, e così via.
Per risolvere questo problema, possiamo riorganizzare le regole in modo che non generino dipendenze circolari dirette.
Ad esempio, possiamo introdurre una regola condizionale che imponga un **criterio di arresto**, come nel caso di un numero massimo di iterazioni.
Abbiamo esaminato il problema dei **loop infiniti** nei sistemi basati su logica e come influenzano l'inferenza automatica.
I punti chiave sono:
- I sistemi logici possono generare **un numero infinito di deduzioni**.
- La presenza di **loop infiniti** può bloccare il processo di inferenza.
- Esistono strategie per **mitigare il problema**, come il controllo dell’ordine delle regole, l’uso di limiti iterativi e l’identificazione delle dipendenze cicliche.
Questi concetti sono fondamentali nel **machine learning simbolico**, nei **sistemi esperti** e nell’**intelligenza artificiale basata su logica**, dove una gestione efficace dei cicli è essenziale per garantire inferenze corrette ed efficienti. 