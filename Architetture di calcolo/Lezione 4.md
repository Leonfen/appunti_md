# GPU
![[Pasted image 20231003161544.png]]
![[Pasted image 20231003161549.png]]
## Tecnologie di collegamento
![[Pasted image 20231003161558.png]]
La prima tecnologie cruciale dal punto di vista del colelgamento è dettata dall'HP-GUI, formato di collegamento che era in grado di trasportare dati visivi e audio su pienidini separati. Questo sistema utilizzava quindi i piedini come canali di connessione, anche se questo metodo creava problemi con la dispersione del segnale. 
## Introduzione all'HDMI
![[Pasted image 20231003161605.png]]
E' stata successivamente introdotto l'HDMI, utilizzata principalmente nelle ultime televisioni. 
L'HDMI ha quindi particolarità di consentire il trasporto dati di immagini e audio su un unico collegamento, semplificando così la connessione. 
## Ruolo delle schede grafiche
Le schede grafiche svolgono un ruolo fondamentale nell'elaborazione delle immagini, soprattutto in contesti come:
- Esami biologici
- Calcoli magnetici
- Altri strumenti che hanno bisogno di richiedere una potenza di calcolo elevata
In passato, la CPU gestiva tutte queste operazioni, adesso però è un'altra componente a gestire le operazioni grafiche: la GPU. 
### Necessità di GPU dedicate
Con il progressivo aumento della complessità dei programmi, la CPU passava sempre più tempo a gestire i calcoli grafici, comportando allora un collo di bottiglia. Per risolvere allora il problema, sono state introdotte le "GPU dedicate", conosciute anche col nome di "Graphical Processing Unit" (GPU), che sono in grado di eseguire operazioni grafiche in modo più efficiente rispetto alla CPU. 
#### Interazione fra CPU e GPU
La CPU e la GPU collaborano per gestire le operazioni di calcolo, ma utilizzano linguaggi macchina diversi. La GPU è infatti specializzata nell'elaborazione grafica, e, per questo, utilizza un linguaggio proprio. 
#### Librerie per GPU
![[Pasted image 20231003161612.png]]
Per sfruttuare a meglio la capacità della GPU, è necessario utilizzare librerie specifiche come OpenGL e DirectX. 
Queste librerie sono indipendenti dalla scheda grafica, il che significa quindi di sviluppare programmi con accelerazione grafica. 
#### Utilizzio delel GPU oltre la grafica
![[Pasted image 20231003161626.png]]
Le moderne GPU vengono utilizzate per scopi diversi dalla grafica. Ad esempio, alcune persone le impiegano per il mining di criptovalute come i Bitcoin, in quanto le GPU sono in grado di eseguire rapidamente le operazioni richieste. 
#### Applicazioni del Deep Learning
Le GPU sono essenziali nel campo del deep learning, in quanto offrono prestazioni superiori rispetto alle CPU per l'addestramento dlle reti nueorni. 
Questo è particolramente importante nei sistemi di deep learning basai su reti neurani profondi. 
#### Limitazioni delle GPU
Le GPU possono presentare limitazioni in termine di prestazioni e capcità di dissipazione del calore, a seconda dell'applicazione. 
E' molto importante considerare anche queste limitazioni quandos i progetta un sistema, soprattutto se basato su GPU. 
#### Utilizzo delle GPU e linguaggi specifici
Installando un progrmama su una macchina dotata di GPU, è possibile sfruttarne appieno la potenza. Esistono linguaggi specifici come CUDA che consentono di eseguire algoritmi non grafici sulla GPU. Ad esempio, è possibile eseguire operazioni di calcolo intensivo, come l'evaporazione su matrici, a una velocità molto maggiore rispetto alla CPU. 
# Algebra di Boole
![[Pasted image 20231003161739.png]]
L'algebra di boole è un tipo di algebra in cui le variabili possono assumere solo valori binari, ovvero 0 o 1. Quest'algebra è molto importante perchè le sue funzioni sono isomorfe ai circuiti digitali, il che significa che è possibile rappresentare un circuito digitale attraverso espressione booleana e viceversa. 
## Variabili in input e variabili in output
![[Pasted image 20231003161747.png]]
Importante caratteristica dell'algebra di Boole è che le variabili in input possono assumere solo valori binari (0 o 1). Il numero totale di possibili combinaizoni di valori di input è 2 elevato alla potenza del numero di variabili in input. 
### Esempio pratico
Per esemplificare, supponiamo di avere una funzione con tre diverse variabili in input (x, y, z); ciascuna di qeuste può solo assumere valori binari. 
Possiamo quindi rappresentare tutte le possibili combinazioni di valori di input in una tabella e associare ad ogni combinazione il corrispondente valore di output. 
#### Esempio con funzione F
Prendendo ad esempio una "funzione F" si restituisce il valore 1 quando almeno due delle variabili in input (x, y e z) hanno valore 1. 
In altre parole, F = 1 quando c'è una combinazione di almeno due 1 fra le tre variabili da prima considerate
## Operatori di base
![[Pasted image 20231003161757.png]]
L'algebra di Boole si basa quindi su tre operatori di base:
- AND
- OR
- NOT
Questi vengono quindi utilizzati per manipolare le variabili in input e ottenere anche i risultati desiderati. 
### Rappresentazione grafica degli operatori
Gli operatori booleani, come "NOT", "AND", "OR", possono essere rappresentati graficamente attraverso simboli specifici. 
Il simbolo "NOT" è un arco con un punto in alto ("N"), per "OR" è un simbolo a forma di "V rovesciata", mentre per "AND" è un simbolo a forma di "V", in posizione normale. 
### Descrizione degli operatori di base
**NOT**: L'operatore NOT è un operatore unario, il che significa che riceve un'unica variabile in input restituendo una singola variabile in uscita. 
La tabella di verità di NOT contiene quindi due righe, una per ciascun possibile valore di input. In generale, NOT inverte il valore di input, restituendo 0 se l'input è 1 e viceversa. 
**OR**: L'operatore OR è un operatore binario, il che significa che riceve due variabili di input restituendone una sola di output. 
La tabella di verità di "OR" elenca tutte le possibili combinazioni di valori di input e restituisce 1 se almeno una delle variabili di input è 1, altrimenti restituisce 0. 
**AND**: L'operatore "AND" è anche'sso un operatore binario che riceve due variabili di input restituendone una in uscita. La tabella di verità "AND" elenca tutte le possibili combinazioni di valori di input e restituisce 1 solo se entrambe le variabili di input sono 1, altrimenti restituirà sempre 0. 
### Operatori NAND e NOR
![[Pasted image 20231003161809.png]]
Gli operatori NAND e NOR sono anch'essi operatori binari. La differenza principale rispetto agli operatori di basi è che restituiscono il risultato opposto a AND e OR. 
Ad esempio, NAND restituisce 0 solo se entrambi le variabili siano uguali a 1, altrimenti restituisce sempre 1. 
NOR, al contrario, restituisce 1 solo se entrambe le variabili in input sono 0, altrimenti restituisce 0. 
### Importanza degli operatori di base
![[Pasted image 20231003161817.png]]
Le funzioni AND, OR e NOT sono fondamentali perchè qualsiasi funzione booleana, anche complessa, può essere espressa attraverso la combinazione di queste funzioni. Questo significa che qualsiasi circuito logico può essere costruito con il singolo utilizzo di AND, OR e NOT. 
Inoltre, è possibile semplificare anche le espressioni booleane utilizzando le proprietà di queste stesse funzioni. 
#### Semplificazione delle espressioni
![[Pasted image 20231003161834.png]]
La conoscenza della proprietà dell'algebra di Boole permette quindi la semplificazione delle espressioni algebriche booleane in forme più concise e leggibili. 
##### Semplificazione delle tabelle di verità
![[Pasted image 20231003161841.png]]
Per semplificare ulteriromente la rappresentazione delle tabelle di verità, possiamo adottare un metodo che ci permetta di concentrarci solo sui valori di input che producono un output uguale a 1. Questo è particolarmente utile anche quando abbiamo un grande numero di variabili in input. 
Supponiamo di avere una funzione che restituisce 1 solo in alcune combinazioni di valori di input. Ad esempio, si consideri una qualsiasi tabella di verità dove v (il risultato) assume il valore di 1 quando x, y e z hanno i seguenti valori:
- x = 0, y = 1, z = 1
- x = 1, y = 0, z = 1
- x = 1, y = 1, z = 0
- x = 1, y = 1, z = 1
Anche se non si comprende subito la regola esatta, possiamo dire che la funzione restituisce 1 in 4 sole righe (su 8 totali essendo 3 le variabili). 
Possiamo quindi dire che la rappresentazione della funzione affermando che questa restitusice 1 solo nelle 4 combinazioni sopracitate e 0 in tutte le altre. 
Questo metodo di rappresentazione è molto utiel soprattutto con molte variabili in input, visto che ci consente di concentrarci solo sui casi in cui la funzione restituisce 1, semplificando così la rappresentazione della tabella di verità, riducendo l'occupazione di spazio
![[Pasted image 20231003161850.png]]
##### Numeri binari e rappresentazione ordinata. 
Per semplificare ulteriormente la rappresentazione delle tabelle di verità, possiamo anche adottare un approccio basato sulla rappresentazione ordinata dei numeri binari. Questo significa quindi assegnare valori alle variabili in input in modo ordinato, partendo da 0 e aumentando man mano. 
Ad esempio, se abbiamo 3 variabili in input, possiamo assegnare loro valori in base alla rappresentazione binaria. 
- x = 0, y = 0, z = 0 (000 in binario)
- x = 0, y = 0, z = 1 (001 in binario)
- x = 0, y = 1, z = 0 (010 in binario)
- x = 0, y = 1, z = 1 (011 in binario)
- x = 1, y = 0, z = 0 (100 in binario)
- x = 1, y = 0, z = 1 (101 in binario)
- x = 1, y = 1, z = 0 (110 in binario)
- x = 1, y = 1, z = 1 (111 in binario)
In questo modo si ottiene una rappresentazione ordinata delle combinazioni di valori di input. 
L'approccio semplifica la rappresentazioen della tabella di verità perchè non si devono esplicare i valori delle variabili per ciascuna combinaizone; ma, sapendo il loro ordinamento, possiamo scrivere tutto in modo sistematico. 
Questa semplificazione delle tabelle di verità è importante perchè ci consente di:
- Ridurre dimensioni dei circuiti elettronici
- Risparmiare sui costi di produzione
- Diminuire il consumo di energia
- Ridurre l'occupazione di spazio
- Dissipare meno calore
Questa semplificazione si estende anche alla semplificazcione delle espressioni booleane, rendendo quindi i circuiti più efficiente e facili da progettare. 
#### Rappresentazione compatta e prima forma canonica
La rappresentazione compatta delle tabelle di verità è utile poichè da essa è anche possibile derivare automaticamente un circuito elettronico. Questo tipo di rappresentazione è anche noto come "prima forma canonica". 
Per esempio, se abbiamo una tabella di verità come quella dapprima descritta, possiamo derivare l'espressione booleana corrispondente in modo meccanico. Iniziamo quindi dalla riga in cui v assume il valore di 1. 
Prendiamo poi questi valori e li scriviamo come espressione booleana. 
Nella rappresentazione della prima forma canonica, la negazione (NOT) viene indicata con un trattino sopra la variabile, la congiunzione (AND) viene indicata semplicemente mettendo insieme le variabili, e la disgiunzione (OR) viene rappresentata dalla scrittura "più" tra i termini. 
Ad esempio, consideriamo la riga in cui v = 1:
- x = 0, y = 1, z = 1
- x = 1, y = 0, z = 1
- x = 1, y = 1, z = 0
- x = 1, y = 1, z = 1
Scriviamo quindi l'espressione booleana utilizzando i singoli sopra definiti, tali per cui il valore finale della funzione output risulti 1:
x (AND) y (AND) z (OR) (NOT x) (AND) y (AND) z (OR) x (AND) (NOT y) (AND) z (OR) x (AND) y (AND) z
L'operazione di negazione (NOT) è rappresentata da un trattino al di sopra della variabile, ad esempio (NOT x) significa che x è negato. 
L'operazione di congiunzione (AND) è implicita quando le variabili sono scritte insieme, e l'operazione di disgiunzione (OR) è rappresentata dalla scrittura "più" tra i termini. 
Quindi, l'espressione booleana che rappresenta questa riga specifica della tabella di verità può essere ridotta in:
xyz + (NOT x)yz + x*(NOT y)z +xyz
Si noti come la prima forma canonica rappresenti in modo completo la funzione booleana corrispondente alla tabella di verità, senza alcun tipo di semplificazione. 
##### Semplificazione dell'espressione booleana
E' possibile inoltre semplificare l'espressione booleana ottenuta utilizzando anche alcune regole di algebra booleana così da ridurre al minimo il numero di termini e miglioarre l'efficienza del circuito elettronico risultante. La semplificazione è importante per ridurre i costi di produzione, il consumo di energia e anche l'occupazione di spazio. 
In questa rappresentazione, è importante notare che l'operaione OR compare solo quando ci sono almeno due termini, poichè OR ha un senso solo con almeno due input diversi da 0. Se ci fosse solo una riga con v = 1, avremmo solo un termine nell'espressione booleana. 
Questa rappresentazione compatta e la prima forma canonica sono fondamentali per la progettazione dei circuiti digitali, poichè consentono di passare dalle specifiche funzionali di un circuito alla sua implementazione dettagliata utilizzando solo porte logiche come:
- AND
- OR
- NOT
##### Vari metodi di semplificazione
Per semplificare ulteriromente le espressioni booleane e trovare la forma più ridotta ed efficiente, possiamo utilizzare anche alcuni metodi automatici e algoritmi. L'obiettivo è quindi ridurre al minimo il numero di operatori logici (AND, OR, NOT) utilizzati anche nell'espressione mantenendo la stessa funzionalità. 
In realtà esistono vari criteri utili alla semplificazione, ma il più comune è ridurre il numero complessivo di operativi logici. Ad esempio, possiamo cercare di minimizzare il numero di porte logiche (AND, OR, NOT) utilizzate. 
###### Esempio di semplificazione
![[Pasted image 20231003161916.png]]
Supponiamo di avere un'equazione booleana complessa, come quella già vista precedentemente:
(xyz) + ((NOT x)yz) + (x(NOT y)z) + (xyz)
L'obiettivo è semplificare l'espressione in modo che utilizzi il minor numero possibile di operatore logici, ma che sia ancora equivalente alla funzione originale. 
Un modo per semplificare l'espressione è utilizzare la proprietà distributiva dell'AND rispetto all'OR (e viceversa). 
Possiamo notare che ogni termine nell'espressione contiene la parte "(xyz)" comune. Quindi, possiamo estrarre questa parte comune:
(x_y_z) * [1 + (NOT x) + (NOT y) + (NOT z)]
Ora, dobbiamo semplificare ulteriromente l'espressione fra parantesi quadre "[1 + (NOT x) + (NOT y) + (NOT z)]".
Possiamo notare che questa espressione è semper uguale a 1, indipendentemente dai valori di x, y e z, poichè contiene l'OR di 1 con tutte le negazioni di x, y e z. Quindi, possiamo semplificare tutto come:
(x_y_z) * 1
Infine, moltiplicare qualsiasi valore per 1 non cambia il valore, quindi possiamo semplificare ulteirormente a:
xyz
Ora abbiamo semplificato l'espressione iniziale a una più semplice ed efficiente, utilizzando solo gli operatori logici necessari per rappresentare la funzione booleana desiderata. 
###### Criteri di semplificazione
Esistono vari criteri per la semplificazione delle espressioni booleane, tra cui:
1. Riduzione del numero complessivo di operatori logici (AND, OR, NOT)
2. Riduzione del numero di porte logiche (AND, OR, NOT) diverse utilizzate
3. Minimizzare del numero di literal (variabili o negazinoi) nell'espressione
4. Utilizzo di proprietà e regole dell'algebra booleana per semplificare l'espressione
In pratica, la semplificazione delle espressioni booleane può essere anche effettuata manualmente, o utilizzando software specializzato progettato proprio per tale scopo. La semplificazione è quindi un passaggio critico nella progettazione di circuiti digitali, poichè contribuisce anche a ridurne i costi di produzione, consumo di energia e occupazione dello spazio. 
##### Proprietà dell'algebra di Boole
![[Pasted image 20231003161929.png]]
Le proprietà dell'algebra di Boole sono regole che ci consentono di semplificare ed eseguire operazioni su espressioni booleane in modo efficace. Qeuste proprietà sono molto simili a quelle dell'algebra standard, ma sono specifiche per l'algebra booleana.
###### 1. Legge dell'identità:
- A AND 1 = A
- A OR 0 = A
Queste leggi ci dicono che l'AND fra una variabile e 1 o l'OR tra una variabile e 0 restituiranno sempre il valore della variabile stessa, indipendentemente dal valore della variabile stessa. 
###### 2. Legge dell'assorbimento
- A AND (A OR B) = A
- A OR (A AND B) = A
Queste leggi ci dicono che se una variabile è combinata con se stessa tramite un'operazione AND o OR con un'altra variabile, il risultato sarà sempre uguale alla variabile stessa. 
###### 3. Legge dell'inverso
- A AND (NOT A) = 0
- A OR (NO A) = 1
Queste leggi ci dicono che l'AND fra una variabile e la sua negazione (NOT A) ci restituirà sempre 0, mentre l'OR tra una variabile e la sua negazione restituirà sempre 1
###### 4. Proprietà commutativa
- A AND B = B AND A
- A OR B = B OR A
Queste proprietà ci dicono che l'ordine degli operandi non influisce sul risultato delle operazioni AND e OR
###### 5. Proprietà associativa
![[Pasted image 20231003161941.png]]
- (A AND B) AND C = A AND (B AND C)
- (A OR B) OR C = A OR (B OR C)
Queste proprietà ci dicono che l'associazione delle operazioni AND e OR cambia il risultato finale
###### 6. Legge distributiva
![[Pasted image 20231003161948.png]]
- A AND (B OR C) = (A AND B) OR (A AND C)
- A OR (B AND C) = (A OR B) AND (A OR C)
Queste legig ci permettono di distribuire l'operazione di AND o OR su più variabili. 
Combinando queste diverse leggi con le regole di semplificazioni saremo quindi in grado di ottimizzare le epsressioni booleane oltre che progettare circuiti più efficienti. 
#### Legge di De Morgan
![[Pasted image 20231003161955.png]]
La legge di De morgan è una legge fondamentale dell'algebra di Boole e ci permette di riscrivere un'espressione contenente operatori AND e NOT in un'espressione equivalente contenente operatori AND e NOT in un'espressione equivalente contenente operatori OR e NOT, o viceversa. La leggedi De Morgan può essere formulata quindi in due modi:
##### 1. Prima forma di De Morgan
- NOT (A AND B) = (NOT A) OR (NOT B)
La negazione di una congiunzione (AND) è equivalente alla disgiunzione (OR) delle negazioni delle singole variabili. 
##### 2. Seconda forma di De Morgan
- NOT (A OR B) = (NOT A) AND (NOT B)
La negazione di una disgiunzione (OR) è equivalente alla congiunzione (AND) delle negazioni delle singole variabili. 
