# Caricamento del drive
```python
from google.colab import drive
drive.mount('/content/drive')
import os
os.chdir("/content/drive/MyDrive/Esercitazioni_AIML")
```
# Importazione delle librerie
```python
!pip install experta
!pip install --upgrade frozendict
from experta import *
```
## Inferenza logica
### Caso smith
#### Fatti e regole
$$\begin{align}
F1: & Possiede(\text{'Corea'},\text{'M'}) \\
F2: & Missile(\text{'M'}) \\
F3: & Statunitense(\text{'Smith'}) \\
F4: & Nemici(\text{'Corea'},\text{'USA'}) \\
R1: & Statunitense(x),Arma(y),Vende(x,y,z),Pericolosa(z)\Rightarrow Criminale(x) \\
R2: & Missile(x),Possiede(\text{'Corea'},x)\Rightarrow Vende(\text{'Smith'},x,\text{'Corea'}) \\
R3: & Missile(x)\Rightarrow Arma(x) \\
R4: & Nemici(x,\text{'USA'})\Rightarrow Pericolosa(x) \\
\end{align}$$
#### Codice experta
```python
# Si dichiarano in questa sezione tutti i diversi predicati della base di conoscenza: ognuno di questi deve avere tanti "field" tanti quanti sono gli argomenti del predicato
class Possiede(Fact): 
    Field(str, mandatory=True) # Come primo argomento si deve dichiarare il "tipo" dell'arietà, nel secondo si deve invece chiarire se questo deve essere obbligatoriamente presente 
    Field(str, mandatory=True)

class Missile(Fact):
    Field(str, mandatory=True)

class Statunitense(Fact):
    Field(str, mandatory=True)

class Nemici(Fact):
    Field(str, mandatory=True)
    Field(str, mandatory=True)

class Arma(Fact):
    Field(str, mandatory=True)

class Vende(Fact):
    Field(str, mandatory=True)
    Field(str, mandatory=True)
    Field(str, mandatory=True)

class Pericolosa(Fact):
    Field(str, mandatory=True)

class Criminale(Fact):
    Field(str, mandatory=True)
    
class CasoSmith(KnowledgeEngine): # Questa è l'intera base di conoscenza, si dichiarano in questa sezione le regole e i fatti iniziali della base di conoscenza 
    @DefFacts()
    def _initial_facts(self): # Qui si dichiarano i fatti iniziali: NB; il tipo e il nome deve essere concorde alla classe dapprima descritta nella sezione "predicati"
        yield Possiede('Corea', 'M')
        yield Missile('M')
        yield Statunitense('Smith')
        yield Nemici('Corea', 'USA')
        
    @Rule(Statunitense(MATCH.x), Arma(MATCH.y), Vende(MATCH.x, MATCH.y, MATCH.z), Pericolosa(MATCH.z), salience=1) # Si dichiarano qui le regole; la funzione "match" dichiara che la variabile deve essere uguale per ogni singolo predicato qui contenuto, mentre "salience" indica l'importanza della regola su tutte le altre 
    def criminal(self, x):
        self.declare(Criminale(x))
    @Rule(Missile(MATCH.x), Possiede('Corea', MATCH.x), salience=2)
    def vende(self, x):
        self.declare(Vende('Smith', x, 'Corea'))
    @Rule(Missile(MATCH.x), salience=3)
    def arma(self, x):
        self.declare(Arma(x))
    @Rule(Nemici(MATCH.x, 'USA'), salience=4)
    def pericolosa(self, x):
        self.declare(Pericolosa(x))
```
##### Predicati
```python
class Possiede(Fact): 
	Field(str, mandatory=True) 
	Field(str, mandatory=True) 
```
Nella prima parte vengono definiti i predicati (fatti) che costituiscono la base della conoscenza
Ogni classe derivata da `Fact` rappresenta un predicato logico con specifici campi (`Field`). I parametri di `Field` specificano:
1. Il tipo di dato atteso (in questo caso sono tutti `str`)
2. Se il campo è obbligatorio (`mandatory=True`)
I **predicati** definiti in questo caso sono:
- `Possiede(entità, oggetto)`: un'entità possiede un oggetto
- `Missile(nome)`: definisce che un oggetto è un missile
- `Statunitense(persona)`: definisce che una persona è statunitense
- `Nemici(nazione1, nazione2)`: definisce che due nazioni sono nemiche
- `Arma(oggetto)`: definisce che un oggetto è un'arma
- `Vende(venditore, oggetto, acquirente)`: definisce una transazione di vendita
- `Pericolosa(entità)`: definisce che un'entità è pericolosa
- `Criminale(persona)`: definisce che una persona è un criminale
##### Knowledge model
La classe `CasoSmith` estende `KnowledgeEngine` per implementare il motore inferenziale:
###### Fatti iniziali
Il sistema parte con i **fatti iniziali** definiti da decoratore `@DefFacts()`:
```python
@DefFacts()
def *initial*facts(self):
    yield Possiede('Corea', 'M')  # La Corea possiede M
    yield Missile('M')            # M è un missile
    yield Statunitense('Smith')   # Smith è statunitense
    yield Nemici('Corea', 'USA')  # Corea e USA sono nemici
```
###### Regole
Le regole sono definite con il decoratore `@Rule` e specificano l'inferenza logica: quando le condizioni combaciano si crea un nuovo risultato:
1. **Regola criminal** (priorità 1): 
   ```python
   @Rule(Statunitense(MATCH.x), Arma(MATCH.y), Vende(MATCH.x, MATCH.y, MATCH.z), Pericolosa(MATCH.z), salience=1)
   def criminal(self, x):
		self.declare(Criminale(x))
	```
	La regola ci dice che se una persona x è statunitense, vende un'arma y a un'entità z pericolosa, allora x è un criminale
2. **Regola vende** (priorità 2):
   ```python
   @Rule(Missile(MATCH.x), Possiede('Corea', MATCH.x), salience=2)
   def vende(self, x):
	   self.declare(Vende('Smith', x, 'Corea'))
	```
	Se la Corea possiede un missile `x`, allora Smith ha venduto `x` alla Corea.
3. **Regola arma** (priorità 3):
   ```python
    @Rule(Missile(MATCH.x), salience=3)
	def arma(self, x):
    self.declare(Arma(x))
    ```
4. **Regola pericolosità** (priorità 4)
   ```python
   @Rule(Nemici(MATCH.x, 'USA'), salience=4)
	def pericolosa(self, x):
	    self.declare(Pericolosa(x))
	```
##### Meccanismo di inferenza
Il parametro `salience` determina la priorità di esecuzione delle regole (maggiore è il valore, maggiore è la priorità).
L'operatore `MATCH.x` fa sì che la variabile `x` debba avere lo stesso valore in tutti i predicati in cui appare all'interno di una stessa regola.
### Sequenza di esecuzione
Dato l'ordine di priorità delle regole e i fatti iniziali, l'esecuzione procederebbe così:
1. Si parte con i fatti: Corea possiede M, M è un missile, Smith è statunitense, Corea e USA sono nemici
2. La regola "pericolosa" scatta (priorità 4): deduce che la Corea è pericolosa
3. La regola "arma" scatta (priorità 3): deduce che M è un'arma
4. La regola "vende" scatta (priorità 2): deduce che Smith ha venduto M alla Corea
5. La regola "criminal" scatta (priorità 1): deduce che Smith è un criminale
La conclusione del sistema è che Smith è un criminale perché, essendo statunitense, ha venduto un'arma (un missile) a un'entità pericolosa (la Corea, in quanto nemica degli USA).

> **NB, salterò direttamente alla congettura di Collatz avendo questa delle funzioni in logica di primo ordine; gli altri sono identici a quest'ultimo**.
## Congettura di Collatz
### Spiegazione
Si consideri il seguente processo iterativo:
1. Si prenda un intero positivo $n$ e si ponga $a_0=n$.
2. Se $a_i=1$, l'algoritmo termina.
3. Se $a_i$ è pari, si divida per due; altrimenti si moltiplichi per $3$ e si aggiunga $1$.
4. Il risultato del punto 3 costituirà il termine successivo $a_{i+1}$, da cui ripartire con il punto 2
Esempio $n=6$:
$$\begin{align}
a_0 = & 6 \\ a_1=& \frac62=3 \\ a_2= & 3*3+1=10 \\ a_3= &\frac{10}{2}=5 \\ a_4= &5*3+1=16 \\ a_5= &\frac{16}{2}=8 \\ a_6= &\frac82=4 \\ a_7= &\frac42 \\ a_8= &\frac22=1
\end{align}$$

La congettura di Collatz dice che tale processo giunge sempre a termine, ossia che ad un certo punto, qualsiasi sia $n$, la successione $a_i$ converga ad $1$.
### Predicati
$Collatz(i,n,r) = \mathtt{True}$ se la successione che parte da $n$ all'$i$-esima iterazione ha valore $r$.
### Codice
#### Definizione del fatto
```python
class Collatz(Fact):
    Field(int, mandatory=True)  # Indice della sequenza
    Field(int, mandatory=True)  # Valore iniziale (numero di partenza)
    Field(int, mandatory=True)  # Valore corrente
```
Il fatto `Collatz` rappresenta uno stato della sequenza con tre campi interi obbligatori:
1. Un contatore che tiene traccia della posizione nella sequenza
2. Il valore di partenza (che rimane costante)
3. Il valore corrente della sequenza
#### Motore inferenziale
##### Fatto iniziale
```python
@DefFacts()
def set_start(self, start):
    yield Collatz(0, start, start)
```
Questo metodo inizializza la sequenza creando il fatto iniziale `Collatz(0, start, start)` dove:
- 0 è l'indice iniziale
- `start` è il valore di partenza (passato come parametro)
- `start` è anche il valore corrente iniziale
##### Regola per numeri pari
```python
@Rule(
    Collatz(MATCH.i, MATCH.start, MATCH.result),
    TEST(lambda result: result % 2 == 0),
    TEST(lambda result: result > 1)
)
def collatz_even(self, i, start, result):
    self.declare(Collatz(i+1, start, int(result/2)))
```
Questa regola si attiva quando:
1. Esiste un fatto `Collatz` con indice `i`, valore iniziale `start` e valore corrente `result`
2. Il valore corrente `result` è pari (`result % 2 == 0`)
3. Il valore corrente `result` è maggiore di 1 (non abbiamo ancora raggiunto la fine)
L'azione della regola è dichiarare un nuovo fatto `Collatz` dove:
- L'indice viene incrementato (`i+1`)
- Il valore iniziale rimane lo stesso (`start`)
- Il nuovo valore corrente è `result/2` (secondo la regola di Collatz per numeri pari)
##### Regola per numeri dispari
```python
@Rule(
    Collatz(MATCH.i, MATCH.start, MATCH.result),
    TEST(lambda result: result % 2 != 0),
    TEST(lambda result: result > 1)
)
def collatz_odd(self, i, start, result):
    self.declare(Collatz(i + 1, start, 1+result*3))
```
Questa regola si attiva quando:
1. Esiste un fatto `Collatz` con indice `i`, valore iniziale `start` e valore corrente `result`
2. Il valore corrente `result` è dispari (`result % 2 != 0`)
3. Il valore corrente `result` è maggiore di 1 (non abbiamo ancora raggiunto la fine)
L'azione della regola è dichiarare un nuovo fatto `Collatz` dove:
- L'indice viene incrementato (`i+1`)
- Il valore iniziale rimane lo stesso (`start`)
- Il nuovo valore corrente è `3*result+1` (secondo la regola di Collatz per numeri dispari)
##### Regola di terminazione
```python
@Rule(
    Collatz(MATCH.i, MATCH.start, MATCH.result),
    TEST(lambda result: result == 1)
)
def print_last1(self, i, start):
    print("L'elemento in posizione {i} della successione di Collatz che parte da {s} è 1".format(i=i, s=start))
```
Questa regola si attiva quando:
1. Esiste un fatto `Collatz` con indice `i`, valore iniziale `start` e valore corrente `result`
2. Il valore corrente `result` è esattamente 1 (abbiamo raggiunto il caso base)
L'azione della regola è stampare un messaggio che indica la posizione nella sequenza in cui è stato raggiunto il valore 1, confermando che la congettura di Collatz è verificata per il numero iniziale `start`.
### Iterazione del processo
Quando si esegue questo codice con un dato numero iniziale:
1. Viene creato il fatto iniziale `Collatz(0, start, start)`
2. Il motore di inferenza verifica continuamente le regole applicabili
3. In base al valore corrente (pari o dispari), verrà applicata la regola corrispondente
4. Ogni applicazione di regola produce un nuovo fatto che rappresenta il passo successivo della sequenza
5. Il processo continua finché non si raggiunge il valore 1
6. Quando si raggiunge 1, viene stampato un messaggio che indica quanti passi sono stati necessari
Ad esempio, con il numero iniziale 6, la sequenza sarebbe:
- 6 (pari) → 3 (dispari) → 10 (pari) → 5 (dispari) → 16 (pari) → 8 (pari) → 4 (pari) → 2 (pari) → 1