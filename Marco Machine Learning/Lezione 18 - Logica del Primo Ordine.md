Lezione 18 - 08.04.2025
##### LOGICA DEL PRIMO ORDINE (FOL)

Fin da subito abbiamo osservato alcuni **limiti** della logica proposizionale. In particolare, questo modello non è in grado di esprimere determinati tipi di enunciati. Un caso esemplare è il seguente: "x + 1 = 2". Questa espressione **non può essere valutata come vera o falsa** senza conoscere il valore specifico della variabile $x$. Di conseguenza, la logica proposizionale risulta inadeguata.
Per risolvere queste limitazioni introduciamo la logica del primo ordine.

Vogliamo costruire un nuovo sistema logico formale che ci permetta di rappresentare un linguaggio più ricco: 
- Trattare oggetti specifici, intesi come individui che popolano il nostro dominio di interesse
- Esprimere proprietà degli oggetti del dominio e relazioni fra essi
- Enunciare asserti generali che riguardino tutti gli oggetto del dominio oppure solamente alcuni di essi
Passando alla sintassi: dato un dominio $\mathcal{D}$ che rappresenta gli oggetti del dominio, questi possono essere manipolati tramite:
- Un insieme $\mathcal{C}$ di simboli costanti, che rappresentano gli elementi presi in considerazione nel dominio
- Un insieme $\mathcal V$ di simboli variabili, denominate con x, y, z, ...
- Un insieme di $\mathcal P$ di predicati, ovvero "proposizioni più flessibili" che possono essere applicati a variabili o costanti, ad esempio: Studente(Marco) -> "Marco è uno studente", Studente(x) -> "x è uno studente"; dove Marco è una costante, x una variabile e Studente un predicato
- Un insieme $\mathcal F$ di simboli di funzione, che si differenziano dai predicati perché non restituiscono un valore di vero o falso ma un altro elemento del dominio, ad esempio: Padre(x) restituisce "il padre di x"
- i simboli connettivali logici già visti: $\wedge, \vee, \neg, \implies, \equiv$
- i simboli dei quantificatori: $\forall$ "per ogni", $\exists$ "esiste almeno un..."
Le leggi di de Morgan si applicano anche per quantificatori:
- ∀x P(x) ≡ ¬∃x ¬P(x), significa che affermare che una proprietà vale per tutti gli elementi è equivalente a negare che esista almeno un elemento per cui la proprietà non vale.
- ∃x P(x) ≡ ¬∀x ¬P(x), indica che affermare che esiste almeno un elemento per cui una proprietà vale è equivalente a negare che la proprietà non valga per tutti gli elementi.
- ∀x ¬P(x) ≡ ¬∃x P(x), la negazione di "tutti gli elementi non soddisfano una proprietà" è equivalente a "esiste almeno un elemento che soddisfa la proprietà".
- ∃x ¬P(x) ≡ ¬∀x P(x), la negazione di "esiste almeno un elemento che non soddisfa una proprietà" è equivalente a "tutti gli elementi soddisfano la proprietà".

In logica del primo ordine diremmo che abbiamo un dominio $\mathcal D$ che contiene esami, ovvero $\mathcal C$={AI, Biomateriali, Anatomia, Bioinformatica, ...}; studenti, ovvero le variabili x; e una lista di predicati $\mathcal P$={Esame, Studente, AumVoto, DimDiff, ...} definiti come:

Esame(x):= $\begin{cases} \top   \quad \text{se }x \text{ è un esame} \\ \bot \quad \text{altrimenti}\end{cases}$

Studente(x):= $\begin{cases} \top \quad \text{se }x \text{ è uno studente}  \\ \bot \quad \text{altrimenti}\end{cases}$

AumVoto(x, e):= $\begin{cases} \top \quad \text{se aumenta il voto di }x \text{ nell'esame } e \\ \bot \quad \text{altrimenti}\end{cases}$

DimDiff(e):= $\begin{cases} \top \quad \text{se la difficoltà di }e \text{ diminuisce}  \\ \bot \quad \text{altrimenti}\end{cases}$

Con il penultimo predicato possiamo introdurre il concetto di **arietà di un predicato**, ovvero a quanti elementi del dominio viene applicato un predicato, in questo caso sono tutti predicati ad arietà 1 tranne AumVoto. 

Esempi di frasi da scrivere: 
1. Il voto di tutti gli studenti nell'esame di AI aumenta: $\forall x(Studenti(x)\wedge AumVoto(x,\text{"AI"}))$, dove x è una variabile e "AI" è una costante
2. Ogni studente aumenta il voto in almeno un esame: $\forall x, \exists y(Studenti(x)\wedge AumVoto(x,y))$ in questo caso usiamo due connettivi per due variabili. Constatiamo che la prima frase implichi questa, dato che se è vera la prima è sicuramente vera la seconda.
3. Esiste un esame in cui il voto di ogni studenti aumenta: $\exists y, \forall x (Studenti(x)\wedge AumVoto(x,y))$ quindi basta invertire i due quantificatori rispetto alla frase precedente. 
4. Se la difficoltà di un esame aumenta e tutti gli studenti aumentano il proprio voto, allora qualcuno ha copiato in quell'esame: $[\forall e(Esame(e) \wedge \neg DimDiff(e))\wedge(\forall x(Studenti(x))\wedge AumVoto(x,e))] \implies \exists x'(Copia(x', e))$ qui si noti che per la seconda proposizione dobbiamo distinguere gli studenti x in generale dal gruppo che invece copia, che chiameremo con un altra variabile x'.
5. "il successore di ogni numero naturale pari è un numero dispari": $\mathcal{D}=[\mathbb{N}=\{1,2,3,4 \dots\},Pari, Dispari,Succ]$ con Succ (successore) definito come $Succ(n)=n+1$. 
   Quindi avremo: $\forall n(Pari(n))\implies Dispari(Succ(n))$. Abbiamo detto che i predicati si possono applicare a variabili del dominio ma ora vediamo che si possono applicare anche a funzioni, come Succ(n). 
   Per formalità dovremmo definire nella funzione Succ(n) che cosa significa "=" e per farlo dobbiamo usare un altra funzione: Uguale(x,y)=$\begin{cases} \top \quad \text{se x=y} \\ \bot \quad \text{altrimenti} \end{cases}$   quindi riscriveremo "Succ(n)$\wedge$Uguale(n,n+1)". (<span style="color:rgb(0, 176, 240)">Tutto questo è bene o male una pippa mentale del prof che ipotizza un caso in cui l'algoritmo non abbia definito il concetto di uguaglianza</span>)
(Le altre frasi saranno svolte nel file degli esercizi)

Per confrontare la migliore versatilità della logica di primo ordine rispetto a quella classica riprendiamo l'esempio del sudoku:
![[Pasted image 20250412142324.png]]
Nella [[Lezione 15 - Algoritmi Deduttivi]] avevamo visto come per risolvere un sudoku con le regole di logica viste finora bisognasse scrivere tante preposizioni quante righe e quante colonne. Impostiamo il problema secondo dei criteri di logica di primo ordine per provare a risolverlo:
- $\mathcal D$={righe, colonne, valori, ...}
- $\mathcal P$={Contenuto, Quadrato, ...}
  Contenuto(r, c, v)=$\begin{cases} \top \quad \text{se la cella (r,c) contiene il valore v} \\ \bot \quad \text{altrimenti} \end{cases}$
  Quadrato(r, c, r', c'):=$\begin{cases} \top \quad \text{se le celle (r,c) e (r ′ , c ′ ) si trovano nello stesso quadrato 2 × 2} \\ \bot \quad \text{altrimenti}\end{cases}$
Nella KB avremo quindi le regole:
1. $\forall r, \forall c, \forall v, Contenuto(r,c,v) \implies \forall r'(r'\ne r \wedge \neg Contenuto(r',c,v))$, ovvero per ogni riga uno stesso valore non può esserci più di una volta 
2.  $\forall r, \forall c, \forall v, Contenuto(r,c,v) \implies \forall c'(c'\ne c \wedge \neg Contenuto(r,c',v))$, ovvero per ogni colonna uno stesso valore non può esserci più di una volta
3. $\forall r, \forall c, \forall v, \forall r', \forall c',$ $Contenuto(r,c,v) \wedge ((r,c)\ne(r',c'))\wedge Quadrato(r,c,r',c')\implies \neg Contenuto(r',c',v)$, ovvero per ogni quadrato uno stesso valore non può ripetersi
Usando queste regole della KB andiamo a risolvere il sudoku con un algoritmo di backtracking, procedendo casella per casella. Come si vede la risoluzione rispetto alla logica di base è molto più semplice.
Piccola nota: anche qui dobbiamo definire il concetto di disuguale $\neq$ con l'espressione $\neg Uguale(x,y)$, usando il predicato introdotto prima.
##### ONTOLOGIE
![[Pasted image 20250412152457.png]]
Le ontologie possono essere espresse da un grado diretto in una struttura ad albero, con dei nodi padre e diversi nodi figli. Formalmente definiamo un'ontologia come una rappresentazione formale ed esplicita di un dominio, espressa come un grafo diretto aciclico. 
Un'otologia può essere descritta tramite FOL definendo dei predicati unitari (come nell'esempio Animal, DomesticAnimal, ...) rappresentanti le categorie e delle costanti ("Dog, "Cat", ...). Le costanti sono istanze delle classi e a connetterli ci sarà un predicato binario che esprime l'appartenenza a una classe, che chiamiamo "IsA", definito come: IsA(x,y)-> "x è  un istanza di y". Esempio: $IsA(gatto, mammifero) \quad e \quad IsA(mammifero, animale)$. Tramite **regole di transitività**, possiamo dedurre che: $IsA(gatto, animale)$ ricostruendo per intero l'albero.

Un caso pratico e molto usato nel contesto biologico è quello delle **Gene Ontologies**.Ogni elemento di GO corrisponde a un nodo di un grafo che rappresenta uno dei seguenti elementi:
- **Molecular Function** (**MF**): attività elementari di un prodotto genico a livello molecolare, come ’catalisi’ o ’trasporto’.
- **Cellular Component** (**CC**): le parti di una cellula o del suo ambiente extracellulare 
- **Biological Process** (**BP**): eventi molecolari complessi che riguardano il funzionamento di cellule, tessuti, organi e organismi.
Ogni istanza ha degli **elementi fondamentali** che la identificano: ID, etichetta (MF, CC, BP) e una descrizione testuale.
La gene ontology può essere descritta secondo un modello di logica del Primo Ordine in questo modo: data una istanza x variabile, definiamo i predicati $\mathcal{P}$={BioProc, MolFunc, CelComp, IsA, PartOf, Regulates, . . .} i primi tre saranno predicati unitari del tipo:
BioProc(x)$=\begin{cases} \top \quad \text{se x è una BP} \\ \bot \quad \text{altrimenti}\end{cases}$
gli altri tre sono invece predicati binari del tipo:
Regulates(x,y)$=\begin{cases} \top \quad \text{se x è regolato da y} \\ \bot \quad \text{altrimenti}\end{cases}$
![[Pasted image 20250412154851.png]]
Come vediamo un nodo può essere connesso a più di un nodo figlio e può anche avere più di un nodo genitore, ad esempio il nodo ’mitocondrio’ ha due nodi genitori perché è un ’organello’ ed è parte del ’citoplasma’.