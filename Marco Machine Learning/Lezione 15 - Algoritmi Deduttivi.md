Lezione 15 - 01.04.2025
##### ALGORITMI DEDUTTIVI
(primi 20 min di lezione)

La **base di conoscenza** (**KB**) in questi algoritmi è una serie di proposizioni assunte vere in maniera assiomatica. Queste proposizioni sono usate per fare previsioni. L'obbiettivo è creare un **inferenza logica**: passare da dei fatti noti a dei fatti deducibili. Dovremo quindi scrivere le proposizioni in un linguaggio formale gestibile dall'algoritmo. 
L'algoritmo è un agente che utilizza strumenti di deduzione logica espandendo la base di conoscenza attraverso due metodi:
- **Backward Chaining** (programmazione Logica)
- **Forward Chaining** (sistemi a Regole di Produzione)
Come siamo sicuri che le informazioni della KB siano veritiere? La risposta dipende dal modello utilizzato:

1. **Closed World Assumption (CWA) – Assunzione del mondo chiuso**
    - In questo approccio, si assume che qualsiasi proposizione che non è esplicitamente presente nella base di conoscenza sia falsa.
    - È l'approccio che utilizzeremo nel nostro modello.
2. **Open World Assumption (OWA) – Assunzione del mondo aperto**
    - Qui, una proposizione viene considerata vera a meno che non esista una regola nella base di conoscenza che affermi il contrario.
    - Questo approccio è comune nei sistemi di ragionamento giuridico o scientifico.
Un esempio chiaro dell'approccio OWA è il principio della presunzione d’innocenza: si assume che un imputato sia innocente fino a prova contraria. In altre parole, se non abbiamo evidenza della colpevolezza, allora la persona è innocente.
Nel nostro modello, adotteremo invece un approccio più rigido: tutto ciò che non è esplicitamente contenuto nella base di conoscenza sarà considerato falso. Questo ci aiuta a creare un sistema più deterministico e facilmente gestibile

Prendiamo un esempio su cui applicare un algoritmo deduttivo: il sudoku
![[Pasted image 20250406172540.png]]
Possiamo figurare 2 obbiettivi: produrre quanta più conoscenza possibile (in questo caso trovare i numeri mancanti in quante più caselle possibili) oppure rispondere a query specifiche (esempio di query: qual è il numero che va in alto a destra?).
##### LOGICA PROPOSIZIONALE 

l primo modello di linguaggio formale che affronteremo è la **logica proposizionale**. 
Le proposizioni corrispondono in filosofia agli enunciati dichiarativi, cioè quelli in cui sussiste una enunciazione vera o falsa. In alcuni enunciati è chiara la divisione: "1+1=2" è vero "Roma è la capitale della Francia" è falso. Diverso è con proposizioni indeterminate tipo "che ora è?", che non rispecchia questa divisione manichea, o "1+x=2" che è vero solo in certe condizioni.
Dobbiamo stabilire quindi delle regole di logica semplici, con un espressività limitata e utili come base di partenza per proposizioni più complesse. Dobbiamo fondamentalmente limitare il campo. 

SINTASSI
- COSTANTI LOGICHE: Vero (T o $\top$), Falso (F o $\bot$)
- SIMBOLI PROPOSIZIONALI: P, Q... che rappresentano le proposizioni (sono come i nomi delle variabili in algebra)
- OPERATORI LOGICI: $\wedge, \vee, \neg, \implies, \equiv$ o anche $\iff$
  (Per chi non ha fatto architetture sarebbero rispettivamente gli operatori di: AND (o et), OR (o vel), NOT (o non), IMPLIES (o hic), EQUIVALANCE . Incollo una tabella sulla funzionalità di ciascuno)

| P   | Q   | P ∧ Q | P ∨ Q | ¬P  | P → Q | P ↔ Q |
| --- | --- | ----- | ----- | --- | ----- | ----- |
| V   | V   | V     | V     | F   | V     | V     |
| V   | F   | F     | V     | F   | F     | F     |
| F   | V   | F     | V     | V   | V     | F     |
| F   | F   | F     | F     | V   | V     | V     |
Date le proposizioni P e Q la combinazione dei loro stati di T o F varia il significato degli operatori logici, secondo la tavola della verità che vediamo su.
Esempi di uso degli operatori:
- **Negazione (¬P)** → "Non piove"
- **Coniugazione (P ∧ Q)** → "Piove e fa freddo"
- **Disgiunzione (P ∨ Q)** → "Piove o fa freddo"
- **Implica (P → Q)** → "Se piove, allora fa freddo"
- **Doppia implicazione (P $\iff$ Q)** → "Piove se e solo se fa freddo"

Una formula ben formata segue le regole sintattiche della logica proposizionale. Ecco alcune regole fondamentali:
- Ogni simbolo proposizionale è una formula ben formata.
- Se **P** e **Q** sono formule ben formate, allora lo sono anche **(P ∧ Q), (P ∨ Q), (¬P), (P → Q), (P ↔ Q)**.
- Gli operatori binari (∧, ∨, →, ↔) devono sempre connettere due proposizioni.
- L'operatore **NOT (¬)** deve sempre precedere una singola proposizione.

Dopo aver definito i fatti e le regole, il passo successivo è capire **come generare nuova conoscenza** a partire da essi. L'inferenza avviene utilizzando regole logiche per dedurre nuove proposizioni.
Esempio di inferenza:  
Se abbiamo:
1. $P \Rightarrow Q$ (Se P è vero, allora Q è vero)
2. $P$ è vero, quindi, possiamo dedurre che $Q$ sia vero.
Questa è la base del **modus ponens**, un principio fondamentale della logica proposizionale, che formalmente si esprime come: $((P \implies Q)\wedge P) \implies Q$

Un caso particolare è la **tautologia**, ovvero un affermazione che è vera in maniera autoevidente, ovvero che si dimostra sempre vera in ogni colonna della tabella di verità. 
Esempi: $P \vee \neg P, (P \implies Q) \vee (Q \implies P)$

Una formula invece sempre falsa è detta **insoddisfacibile** o **contraddittoria**.
Esempi: $P \wedge \neg P, \neg(P \implies Q) \vee \neg(Q \implies P)$

Vediamo alcune proprietà dell'equivalenza logica:
- se vale $P \equiv Q$ allora in una qualsiasi proposizione R che li contiene possiamo andare a sostituire P con Q in ogni momento. 
- vale la proprietà riflessiva: $P\equiv P$
- vale la proprietà di simmetria: $(P \equiv Q) \equiv(Q \equiv P)$
- vale la proprietà transitiva:$(P \equiv Q) \wedge(Q \equiv R) \implies  P\equiv R$

Le proprietà di AND e OR sono:
![[Pasted image 20250406193326.png]]
Le proprietà della negazione sono invece:
![[Pasted image 20250406193559.png]]
Passiamo ora al connettivo dell'implicazione, che può essere scritto tramite gli altri connettivi come segue: $(P \implies Q) \equiv(\neg P \vee Q)$
Il primo temine dell'equivalenza è sempre vero eccetto quando P è vero e Q è falso, il secondo termine facendo la tabella della verità otteniamo lo stesso risultato. 

Anche l'equivalenza può essere espressa in funzione degli operatori AND, OR e NOT:
$$
(P \equiv Q)\equiv(P \implies Q) \wedge(Q \implies P)\equiv (\neg P \vee Q) \wedge(\neg Q\vee P)
$$
Come possiamo intuire i connettivi che abbiamo introdotto sono **sovrabbondanti**, in altre parole alcuni degli operatori che abbiamo visto possono essere riscritti in funzioni di AND e NOT (OR come vediamo è anch'esso riscrivibile). 
Infatti possiamo considerare un **sottoinsieme funzionamento completo**, ovvero un sottoinsiemi di operatori che genera l'interro insieme dei connettivi, anche solo l'insieme di $\{\wedge,\neg\}$:
- $P \vee Q \equiv \neg(\neg P \wedge \neg Q)$
- $(P \implies Q) \equiv \neg( P \wedge \neg Q)$
- $(P \equiv Q) \equiv \neg(P \wedge \neg Q)\wedge \neg(\neg P \wedge Q)$
  (se non siete convinti fatevi le tavole della verità per esercizio)

Nella pratica esiste anche il connettivo NAND, definito come $P \\quad NAND \quad Q \equiv \neg(P \wedge Q)$, che da solo **è funzionalmente completo**:
- $\neg P \equiv P \quad NADN \quad P$
- $P \wedge Q \equiv (P \quad NAND \quad Q)\quad NAND \quad (Q \quad NAND \quad P)$

Spesso è utile semplificare, mediante l’uso di tautologie, formule complicate fino a portarle in una forma più semplice, in cui compaiono solo alcuni connettivi. Dei modi per rappresentare formule logiche in forme standardizzate, utili per semplificare la manipolazione e l'analisi logica, sono **Forme Normali Congiuntive** (CNF) e le **Forme Normali Disgiuntive** (DNF). Vediamo une esempio ciascuna: 

> I: La CNF è una **congiunzione di disgiunzioni**. Ogni espressione è una serie di clausole disgiuntive unite da "∧" (e). Un esempio:
  (P∨Q∨¬R)∧(¬P∨R)∧Q(P ∨ Q ∨ ¬R) ∧ (¬P ∨ R) ∧ Q
  Qui abbiamo tre clausole:
1. P∨Q∨¬RP ∨ Q ∨ ¬R
2. ¬P∨R¬P ∨ R
3. QQ
> Ogni clausola rappresenta una disgiunzione di proposizioni, ma tutte sono unite dalla congiunzione ∧. Un esempio in cui l'abbiamo usata e quando abbiamo asserito che $(P \equiv Q)\equiv (\neg P \vee Q) \wedge(\neg Q\vee P)$ dove il secondo termine è in CNF.

>II: La DNF è una **disgiunzione di congiunzioni**. Ogni espressione è una serie di clausole congiuntive unite da "∨" (o). Un esempio:
  (P∧¬Q)∨(¬P∧R)∨¬R(P ∧ ¬Q) ∨ (¬P ∧ R) ∨ ¬R
  Qui abbiamo tre clausole:
1. P∧¬QP ∧ ¬Q
2. ¬P∧R¬P ∧ R
3. ¬R¬R
>Ogni clausola rappresenta una congiunzione di proposizioni, ma tutte sono unite dalla disgiunzione ∨.