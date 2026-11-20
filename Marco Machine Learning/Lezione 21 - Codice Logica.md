Lezione 21 - 16.04.2025
##### CODICE LOGICA
```python
#installiamo il pacchetto experta
import experta

'''Il caso che vofliamo esemplificare è quello dell'agente Smith, che era formato come segue:
- F1: Possiede('Corea','M')Possiede('Corea','M')
- F2: Missile('M')Missile('M')
- F3: Statunitense('Smith')Statunitense('Smith')
- F4: Nemici('Corea','USA')Nemici('Corea','USA')
- R1: Statunitense(x), Arma(y), Vende(x,y,z), Pericolosa(z)⇒Criminale(x)Statunitense(x),Arma(y),Vende(x,y,z),Pericolosa(z)⇒Criminale(x)
- R2: Missile(x), Possiede('Corea',x)⇒Vende('Smith',x,'Corea')Missile(x),  Possiede('Corea',x)⇒Vende('Smith',x,'Corea')
- R3: Missile(x)⇒Arma(x)Missile(x)⇒Arma(x)
- R4: Nemici(x,'USA')⇒Pericolosa(x)'''

#DEFINIAMO LA CLASSE DEI FATTI 
class Possiede(Fact):  # Per ogni singolo predicato, ne si descrive il nome
    Field(str, mandatory=True)  # Per ogni singolo predicato, ne si dichiarono qui gli argomenti; la prima è il tipo dell'argomento, il secondo è se questo deve essere presente necessariamente o meno
    Field(str, mandatory=True)  
  
class Missile(Fact):  
    Field(str, mandatory=True)  
  
class Statunitense(Fact):  
    Field(str, mandatory=True)  
  
class Nemici(Fact):  
    Field(str, mandatory=True)  
    Field(str, mandatory=True)  
  
class Arma(Fact):  
    Field(str, mandatory=True)  
  
class Vende(Fact):  
    Field(str, mandatory=True)  
    Field(str, mandatory=True)  
    Field(str, mandatory=True)  
  
class Pericolosa(Fact):  
    Field(str, mandatory=True)  
  
class Criminale(Fact):  
    Field(str, mandatory=True)  

#STABILIAMO I FATTI DELLA KB
class CasoSmith(KnowledgeEngine):  
    @DefFacts()  
    def _initial_facts(self):  
        yield Possiede('Corea', 'M')  
        yield Missile('M')  
        yield Statunitense('Smith')  
        yield Nemici('Corea', 'USA')  

#DEFINIAMO ORA LE REGOLE DELLA KB  
    @Rule(Statunitense(MATCH.x), Arma(MATCH.y), Vende(MATCH.x, MATCH.y, MATCH.z), Pericolosa(MATCH.z), salience=1)  #salience all'iterno di una regola ci da la priorità di quella regola, cioé quella che per primo nell'algoritmo di FC vogliamo sia controllata. Se non lo esplicitiamo la priorità sarà data first-in first-out.
    def criminal(self, x):  
        self.declare(Criminale(x))  #esplicitiamo una funzione all'interno della quale dchiarerò un nuovo fatto. In pratica se le premesse sono verificate dichiarero Criminale(x) che entrerà nelle KB
  
    @Rule(Missile(MATCH.x), Possiede('Corea', MATCH.x), salience=2)  
    def vende(self, x):  
        self.declare(Vende('Smith', x, 'Corea'))  #come vediamo qui abbiamo dopo il declere delle costanti oltre che una variabile x. Tutte le rule funzionano di base allo stesso modo.
  
    @Rule(Missile(MATCH.x), salience=3)  
    def arma(self, x):  
        self.declare(Arma(x))  
  
    @Rule(Nemici(MATCH.x, 'USA'), salience=4)  
    def pericolosa(self, x):  
        self.declare(Pericolosa(x))

#INIZIAMO IL FORWARD CHAINING
sm = CasoSmith()  #si inizializza
sm.reset()  #si resetta le precedenti istruzioni
sm.run()  #si fa paerire l'algoritmo
sm.facts  #si stampa la lista dei fatti dedotti
```
In stampa la list dei fatti che otteniamo è:
```
FactList([(0, InitialFact()),  
(1, Possiede('Corea', 'M')),  
(2, Missile('M')),  
(3, Statunitense('Smith')),  
(4, Nemici('Corea', 'USA')),  
(5, Pericolosa('Corea')),  
(6, Arma('M')),  
(7, Vende('Smith', 'M', 'Corea')),  
(8, Criminale('Smith'))])
```
Facciamo ora un esempio concreto per chiarire come funziona la deduzione automatica su una base di conoscenza. Il problema è il seguente: **data una rete di collegamenti tra nodi**, vogliamo dedurre l’esistenza di percorsi indiretti tra di essi. 
Poniamo di avere un grafo con tre nodi: A, B, C. Definiamo il predicato link(x, y) che è vero se esiste un cammino da x a y. Definiamo anche path(x, y) quando c'è un collegamento diretto tra x e y. Quindi con la regola "link(x,y)$\implies$path(x,y)" catturo solo i cammini di lunghezza 1, ovvero tutti i collegamenti che sono collegamenti diretti. Per tutti gli altri dobbiamo operare in **maniera ricorsiva** diremo: link(x,z), path(z,y)$\implies$path(x,y): usiamo path(z,y) perché dobbiamo dire che se esiste un collegamento **da x a z** e un percorso **da z a y** allora esiste un percorso **da x a y**, di cammino superiore a 1. 

Il prof ci fa importare che è importante notare l'ordine delle regole: se mettiamo la regola link(x,y)$\implies$path(x,y) dopo la regola link(x,z), path(z,y)$\implies$path(x,y) l'algoritmo andrà in eterno loop finendo per tentare di definire a ogni momento la regola path(x,y) partendo da path(z,y).

Vediamo ora in codice:
```python
'''Predicati:

- Link(A,B)=TrueLink(A,B)=True se esiste un arco da A a B
- Path(A,B)=TruePath(A,B)=True se esiste un cammino da A a B'''

#DEFINIAMO link e path
class Link(Fact):  
    Field(str, mandatory=True)  
    Field(str, mandatory=True)  
  
  
class Path(Fact):  
    Field(str, mandatory=True)  
    Field(str, mandatory=True)

'''Knowledge Base:A→B→C'''
class GraphPath(KnowledgeEngine):  
    @DefFacts()  
    def initial_facts(self):  
        yield Link('A', 'B')  
        yield Link('B', 'C')  
  
    @Rule(  
        Link(MATCH.x, MATCH.y), salience=1  
    )  
    def base(self, x, y):  
        self.declare(Path(x, y))  
  
    @Rule(  
        Link(MATCH.x, MATCH.z),  
        Path(MATCH.z, MATCH.y), salience=2  
    )  
    def ind(self, x, y):  
        self.declare(Path(x, y)) 
```
(il prof aggiunge un esempio di codice ricorsivo relativo al fattoriale. Serve solo a scopo illustrativo di come funziona un algoritmo ricorsivo, pertanto lo tralascio)
##### CONGETTURA DI COLLATZ
La **congettura di Collatz**, nota anche come **problema 3x + 1**, è un affascinante enigma matematico formulato nel 1937 dal matematico tedesco Lothar Collatz. La congettura riguarda una semplice procedura applicata a un numero intero positivo:

1. Se il numero è pari, viene diviso per 2.
    
2. Se il numero è dispari, viene moltiplicato per 3 e aumentato di 1.
    
3. Si ripete il processo con il nuovo numero ottenuto.
    

L'ipotesi di Collatz afferma che, indipendentemente dal numero iniziale scelto, la sequenza finirà sempre per raggiungere il valore **1**, da cui entrerà in un ciclo infinito tra 1, 4 e 2.
```python
 '''Collatz(i,n,r)=TrueCollatz(i,n,r)=True se la successione che parte da n all'i-esima iterazione ha valore r. Vogliamo verificare hce alla fine della nostra base di conoscenza dopo tot iterazioni vogliamo arrivare a r=1'''
 class Collatz(Fact):  
    Field(int, mandatory=True)  
    Field(int, mandatory=True)  
    Field(int, mandatory=True)  
  
  
class CollatzEngine(KnowledgeEngine):  
    @DefFacts()  
    def set_start(self, start):  
        yield Collatz(0, start, start)  
  
    @Rule(  
        Collatz(MATCH.i, MATCH.start, MATCH.result),  
        TEST(lambda result: result % 2 == 0),  #labda ci serve per vedere su risultato che il resto della divisione sia 0
        TEST(lambda result: result > 1)  
    )  #questa regola dice che se vale collatz di i, n, r e in più n è pari, allora all'iterazione 1 partendo da n avrò n/2 senza resto.
    def collatz_even(self, i, start, result):  #se si verifica la regola applichiamo...
        self.declare(Collatz(i+1, start, int(result/2)))  
  
    @Rule(  
        Collatz(MATCH.i, MATCH.start, MATCH.result),  
        TEST(lambda result: result % 2 != 0),  #resto diverso da 0
        TEST(lambda result: result > 1)  
    )  #in questa refola bbiamo la stessa cosa di su ma per i numeri dispari
    def collatz_odd(self, i, start, result):  #anche qua, se si verifica la regol applichiamo...
        self.declare(Collatz(i + 1, start, 1+result*3))  
  
    @Rule(  
        Collatz(MATCH.i, MATCH.start, MATCH.result),  
        TEST(lambda result: result == 1)  #questa ci serve per verificare che quando il risultato è guale a 1 andiamo a stampare il messaffio sotto
    )  
    def print_last1(self, i, start):  
        print("L'elemento in posizione {i} della successione di Collatz che parte da {s} è 1".format(i=i, s=start))

#OPERIAMO IL COLLATZ ENGINE
f = CollatzEngine()  
  
f.reset(start=7)  
f.run()
```

PROGETTO
![|0x0](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd-kMBNg8dGygckY2_uaxO5iX9D5cCY1YsMK2vnQ_cJu8YEpDQoGZTJSvZ9b9MA9I_bxXwSRxsnj7D_DVTZocNslRJVKHkveT6Zcoh5to6iS-2RQsVVQA5_8S-QQtbGFjZi8pOuNdIQY7eXcyaQbg?key=Mm-oXCxg8xGqaM6hZ45ViHcO)
Questo modello rappresenta la base concettuale per lo sviluppo della seconda parte del progetto di gruppo. E' richiesto di costruire una knowledge base che rappresenti in modo esplicito la relazione tra malattie e sintomi a partire dalle domande poste al LLM.  
L’obiettivo è realizzare una rappresentazione logica fondata su predicati, i principali dei quali saranno Malattia(m) e Sintomo(s).

A fianco di questa struttura, viene presentata una simulazione completa, che include:
- una serie di fatti, ossia condizioni osservate nel paziente;
- un insieme di regole inferenziali per determinare la diagnosi;
- una regola dedicata alla stampa del risultato, che consente di comunicare l'esito diagnostico in modo leggibile.

Questo schema costituisce la base iniziale, che dovrà successivamente essere estesa e rielaborata, anche sotto forma di codice eseguibile, sfruttando linguaggi come Python e librerie di inferenza logica.

Un caso particolarmente interessante è quello in cui due malattie condividono sintomi molto simili.  
In scenari reali o simulati, quando un paziente manifesta questi sintomi sovrapposti, è difficile determinare con certezza se si tratti di una malattia o dell'altra.
Questo è un punto chiave: se i sintomi sono condivisi, le regole logiche devono attivarsi per entrambe le malattie, permettendo così al sistema di:
- segnalare la possibilità di diagnosi multiple;
- eventualmente suggerire approfondimenti clinici o ulteriori sintomi discriminanti.

Per queste ragioni nel costruire la logica inferenziale si suggerisce fortemente di utilizzare il meccanismo di forward chaining.  
Questo approccio è adatto per esplorare tutte le deduzioni possibili a partire da un insieme di dati iniziali (i sintomi del paziente) ed è particolarmente efficace in sistemi in cui le diagnosi devono emergere da condizioni note.

Al contrario, il backward chaining (partire da una malattia e cercare di verificarla tramite i sintomi) non è indicato per questo tipo di modello, a meno che non venga completamente riformulato.  
Infatti, per adattare il backward chaining, occorrerebbe trasformare la malattia in un'entità binaria da verificare una per volta, perdendo la potenzialità del ragionamento su diagnosi multiple parallele.
Il prof in effetti sconsiglia di usare backward chaining, ma non lo esclude. E' difficile implementarlo ma credo si possa fare.

<span style="color:rgb(0, 176, 240)">
(Le lezioni 22 del 23/04 e la lezione 23 del 24/04 non sono presenti perché figurano nel file esercizi)</span> 
