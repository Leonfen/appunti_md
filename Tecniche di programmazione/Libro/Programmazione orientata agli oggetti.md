# Principi, pattern e obiettivi
Come suggerisce il nome, i principlai "attori" nel paradigma orientato agli oggetti sono appunto gli "oggetti", i quali sono "istanze di una classe". 
Ogni classe presenta all'esterno una [[Visione]] concisa e coerente degli oggetti che sono istanze di questa classe, senza entrare troppo nei dettagli superflui o dare accesso agli altri ai meccanismi interni degli oggetti. 
La definizione di classe tipicamente specifica:
- Variabili di istanza, anche conosciute come membri dati, che l'oggetto contiene 
- Metodi, anche conosciute come "funzioni membro", che l'oggetto può quindi eseguire. 
## Obiettivi della programmazione orientata agli oggetti
Si noti che questa implementazione debba avere:
- Robustessa
- Adattabilità
- Riusabilità
### Robustezza
Per svikuppare un software corretto si dovrebbe, per ogni input previsto, produrre un output corretto. 
Si deve volere però anche che il software sia robusto, cioè capace di gestire input imprevisti che non sono esplicitamente definiti per la sua applicazione. 
Ad esempio, se un programma si aspetta un numero intero positivo, e riceve invece un numero intero negativo, allora il programma dovrebbe comunque in grado di riprendersi dall'errore. 
Ancora più importante, nelle applicazioni critiche per la vita, dove un errore del software può portare a lesioni o perdite di vita, un software non robusto potrebbe risultare letale. 
### Adattabilità
Le moderne applicazioni software, come i browser Web e i motori di ricerca Internet, tipicamente coinvolgono grandi programmi che vengono utilizzati per molti anni. di conseguenza, il software deve anche essere in grado di evolversi nel tempo in risposta anche a condizioni mutevoli del suo ambiente. 
Per questo, altro obiettivo importante del software di qualità è raggiungere l'adattabilità (anche chiamata evolvibilità). Collegato a questo concetto vi è anche la portabilità: capacità del software di funzionare con cambiamenti minimi su diverse piattaforme hardware e sistemi operativi (ad es. python è un linuaggio estremamente portabile).
### Riusabilità
Andando di pari passo con l'adattabilità c'è desiderio che il software sia riutilizzabile, ovvero lo stesso codice dovrebbe essere utilizzabile anche come componenti di diversi sistemi in varie applicazioni. Lo sviluppo di software di qualità può essere un'impresa costosa e il suo costo può essere in parte compensato se il software è progettato di modo da renderlo facilmente riutilizzabile nelle future applicazioni. 
## Principi della programmazione orientata a oggetti
Alcuni dei princpi più importanti approcci che sono intesi per facilitare gli obiettivi sono:
- Modulabilità
- Astrazione
- Incapsulazione
### Modulabilità
I moderni sistemi software tipicamente consistono in diverse componenti che devono interagire correttamente affinchè l'intero sistema funzioni correttamente. 
Mantenere quindi queste interazioni chiare richiede che questi diversi componenti siano anche ben oganizzati.
La modularità si riferisce a un principio organizzativo in cui i diversi componenti di un sistema software sono divisi in unità funzionali separate. 
Per fare un'analogia con il mondo reale, una casa o appartamento possono essere visti anche come composti da diversi unità che interagiscono
- Elettricità
- Riscaldamento
- Raffreddamento
- Idraulica
- Struttura
Piuttosto che considerare questi sistemi come un unico groviglio di fili, condotti, tubi e travi, l'architetto organizzato che progetta una casa o un appartamento li vedrà come moduli separati che interagiscono in modi ben definiti
Così facendo, la modularità per potare chiarezza di pensiero che fornisce un modo naturale di organizzare le funzioni in unità distinte e gestibili. 
Analogamente, l'utilizzo della modularità in un sistema software può anche foreni un potente quadro organizzativo che porta chiaraezza anche a un'implementazione. 
In Python un modulo non è che una collezione di funzioni e classi strettamente correlate che sono definite insieme in un singolo file di codice sorgente. 
Le librerie standard di Python includono, ad esempio, modulo math, che fornisce definizione per costanti e funzioni matematiche chiave, e il modulo os, che fornisce supporto per interagire col sistema operativo. 
L'uso della modularità aiuta a sostenere gli obiettivi elencati nella sezione 2.1.1. La robustezza aumenta notevolmente perché è più facile testare e individuare errori nei componenti separati prima che vengano integrati in un sistema software più ampio. Inoltre, i bug che persistono in un sistema completo potrebbero essere rintracciati fino a un particolare componente, che può essere corretto in relativa isolamento. La struttura imposta dalla modularità aiuta anche a abilitare il riutilizzo del software. Se i moduli software sono scritti in modo generale, i moduli possono essere riutilizzati quando sorge un'esigenza correlata in altri contesti. Questo è particolarmente rilevante nello studio delle strutture dati, che possono essere progettate con sufficiente astrazione e generalità da essere riutilizzate in molte applicazioni.
### Astrazione
L'idea di astrazione è quella di sintetizzare un sistema complicato nei suoi elementi più fondamentali. 
Tipicamente, descrivere le parti di un sistema comprota anche il loro norminare e spiegare la loro funzionalità. Applicare il paradigma dell'astrazione alla progettazione delel strutture dati dà origine anche ai tipid i dati astratti (ADT). 
Un ADT non è che un modello matematico di una struttura dati che specifica il tipo di dati memorizzato, le operazioni supportate su di essi e i tipi di parametri delle operazioni.
Un ADT specifica cosa fa ogni operazione, ma non come lo fa. Solitamente ci riferiamo all'insieme collettivo di comportamenti supportati da un ADT come la sua interfaccia pubblica. Come [[Linguaggio]] di programmazione, Python offre molta flessibilità riguardo alla specifica di un'interfaccia. Python ha una tradizione di trattare le astrazioni implicitamente utilizzando un meccanismo noto come duck typing. Come [[Linguaggio]] interpretato e a tipizzazione dinamica, non vi è alcun controllo dei tipi di dati "a tempo di compilazione" in Python, e nessun requisito formale per dichiarazioni di classi base astratte. Invece, i programmatori assumono che un oggetto supporti un insieme di comportamenti noti, con l'interprete che genera un errore in fase di esecuzione se tali assunzioni falliscono.
Più formalmente, Python supporta i tipi di dati astratti utilizzando un meccanismo noto come classe base astratta (ABC). Una classe base astratta non può essere istanziata (cioè non è possibile creare direttamente un'istanza di quella classe), ma definisce uno o più metodi comuni che tutte le implementazioni dell'astrazione devono avere. Un ABC è realizzato da una o più classi concrete che ereditano dalla classe base astratta fornendo implementazioni per quei metodi dichiarati dall'ABC. Il modulo abc di Python fornisce supporto formale per le ABC, anche se tralasciamo tali dichiarazioni per semplicità. Faremo uso di diverse classi base astratte esistenti provenienti dal modulo collections di Python, che include definizioni per diversi comuni ADT di strutture dati, e implementazioni concrete di alcune di quelle astrazioni.
Un altro principio importante del design orientato agli oggetti è l'incapsulamento. I diversi componenti di un sistema software non dovrebbero rivelare i dettagli interni delle rispettive implementazioni. Uno dei principali vantaggi dell'incapsulamento è che dà al programmatore la libertà di implementare i dettagli di un componente, senza preoccuparsi che altri programmatori scriveranno codice che dipende intricatamente da quelle decisioni interne. L'unico vincolo sul programmatore di un componente è mantenere l'interfaccia pubblica per il componente, poiché altri programmatori scriveranno codice che dipende da tale interfaccia. L'incapsulamento produce robustezza e adattabilità, poiché consente ai dettagli di implementazione di parti di un programma di cambiare senza influenzare negativamente altre parti, rendendo così più facile correggere errori o aggiungere nuove funzionalità con modifiche relativamente locali a un componente.
# Definizione di classe
Una classe serve come mezzo princpale per l'astrazione nella programmazione orientata agli oggetti. In python, ogni pezzo di dati è rappresentato come un'istanza di qualche calsse. Una classe fornisce fornisce un sistema di cmoportamenti sotto forma di funzioni membro (anche conosciute come metodi), con implementazioni comuni a tutte quante le istanze di quella classe. 
Una classe serve anche come schema per le sue istanze, determinando efficacemente il modo in cui le informazioni di stato per ciascuna istanza sono rappresentate sotto forma di attributi (anche noti come campi, variabili di istanza, o membri dati). 
## Esempio, classe Carta di Credito
Come primo esempio, si fornisce un'implementazione della classe "CreditCard". 
Le istanze definite dalla classe CreditCard forniscono un modello semplice per le carte di credito tradizionali. Hanno informazioni identificative su:
- Cliente
- Banca
- Numero di conto
- Limite di credito
- Saldo attuale
La classe limita allora le spese che farebbero sì che il saldo della carta superi il suo limite di spesa, ma non addebita invece interessi o pagamenti in ritardo. 
Notiamo come la costruzione inizia con la paroal chiave "class", seguita poi dal nome della classe, due punti e infine blocco indentato di codice che funge da corpo di classe. 
Il corpo include quindi tutte le definizioni per tutti i metodi della classe. 
Questi metodi sono definiti come "funzioni", ma con un parametro chiamato "self", che serve per identificare l'istanza particolare su cui un membro viene invocato. 
```
class CreditCard:
    """A consumer credit card."""

    def __init__(self, customer, bank, acnt, limit):
        """Create a new credit card instance.

        The initial balance is zero.

        customer -- the name of the customer (e.g., John Bowman)
        bank -- the name of the bank (e.g., California Savings)
        acnt -- the account identifier (e.g., 5391 0375 9387 5309)
        limit -- credit limit (measured in dollars)
        """
        self.customer = customer
        self.bank = bank
        self.account = acnt
        self.limit = limit
        self.balance = 0

    def get_customer(self):
        """Return name of the customer."""
        return self.customer

    def get_bank(self):
        """Return the bank's name."""
        return self.bank

    def get_account(self):
        """Return the card identifying number (typically stored as a string)."""
        return self.account

    def get_limit(self):
        """Return current credit limit."""
        return self.limit

    def get_balance(self):
        """Return current balance."""
        return self.balance

    def charge(self, price):
        """Charge given price to the card, assuming sufficient credit limit.

        Return True if charge was processed; False if charge was denied.
        """
        if price + self.balance > self.limit:  # if charge would exceed limit,
            return False  # cannot accept charge
        else:
            self.balance += price
            return True

    def make_payment(self, amount):
        """Process customer payment that reduces balance."""
        self.balance -= amount
```
