# Circuiti sequenziali e memoria
![[Pasted image 20240115000900.png]]
Si veda come i circuiti sequenziali sono componenti fondamentali poichè sono in grado di effettuare calcoli che dipendono non solo dagli input, ma anche dallo stato interno del circuito, ovvero dalla memoria. 
Vi è quidni bisogno di componenti essenziali così da costituire componenti di memoria essenziali anche per la realizzazione di circuiti sequenziali
## Costruzione di un componenti di memoria
![[Pasted image 20240115001257.png]]
Per memorizzare le informazioni in un circuito, tuilizziamo un elemento noto come "latch". Questo cirucito è quindi composto da due porte NOR, ciascuna composta a sua volta da due input. 
I due input osno inoltre etichettati come "S" (set) e "R" (reset). 
I due terminali, insieme a una retrazionae, consentono al latch di immagazzinare un bit di informazione. Il latch ha inotlre due output: "Q" e "¬Q" (l'inverso di Q). Da un punto di vista esterno, questo componente appare come una "scatola nera" con due input e due output. 
### Funzionamento del latch
![[Pasted image 20240115001532.png]]
Interessante caratteristica del latch è che, se si impostano sia "S" che "R" a 0, si possono ottenere due risultati possibili sull'output "Q": 0 e 1. 
Questo avviene perchè il comportamento del latch segue la tabella di verità di una prota NOR. 
Si restituisce quindi 1 solo quando entrambi gli input sono 0 e qualsiasi combinazione diversa restituirà 0. La coppia di input 0, 0 è fondamentalmente un input "neutro" che mantiene lo stato precedente del latch.
Il concetto di stato di memoria è quindi cruciale quando si tratta di circuiti sequenziali in cui il risultato dipende sia dagli input attuali che dallo stato precedente del circuito. 
### Memorizzazione e conservazione dello stato del Latch
![[Pasted image 20240115001840.png]]
I latch sono in grado di memorizzare uno stato, ma come possiamo mantenerlo? Se applichiamo la coppia di input "0, 0" lo stato corrente verrà mantenuto. In altre parole, se un bit è stato memorizzato come "1" e applichiamo "0, 0" il valore rimarrà comunque "1". Lo stesso vale anche se il bit memorizzato è uguale a "0". 
### Impostazione e azzeramento del latch
Per impostare un valore "1" nel latch, dobbiamo invece applicare la combinazione "S = 1, R = 0". Invece, per azzerare il valore e memorizzare "0" applichiamo "S = 0, R = 1". Questo approccio è estremamente intuitivo, in quanto "S" sta per "set" (imposta) e "R" sta per "reset" (azzeramento)
#### Evitare la combinazione "S = 1, R = 1"
Una combinazione da evitare è "S = 1, R = 1". Questo è un caso "proibito" poichè può portare a uno stato instabile. La propagazione dei valori nei circuiti potrebbe infatti non avviene contemporaneamente, portano quindi a risultati imprevedibili e non desiderati. 
#### Gestione di multipli di bit
Quando è necessario memorizzare più di un bit, dobbiamo allora utilizzare un arriay di latch, ciascuno con i propri segnali di "S" e "R". Questo consente anche di memorizzare array di bit e gestire la loro conservazione e modifica in modo indipendente. La gestione di più bit è inoltre fondamentale per costruire ciruciti sequenziali complessi. 
#### Registri come array di latch
Un registro, essenzialmente, è un array di latch, ognuno in grado di memorizzare un bit di informazione. I latch, come discusso in precedenza, possono mantenere uno stato specifico, che può essere un "1" o uno "0", e sono fondamentali per la creazione di registri
#### Sincronizzazione dei segnali S e R
I segnali "S" e "R" nei latch svolgono il doppio compito di memorizzare i valori e gestire il tempo. Tuttavia, è fondamenatle che questi segnali fluttuino nel tempo, in quanto devono esser stabili per un certo periodo affinchè il registro funzioni correttamente. I valori di "S" e "R" sono prodotti da circuiti combinatori, il cui ritardo dipende dalla complessità delle porte e dai parametri di fabbricazione. 
##### Segnale di abilitazione (clock)
![[Pasted image 20240115002501.png]]
Per evitare che i valori fluttuanti di "S" e "R" influenzino i registri prima che diventino stabili, si utilizza un segnale di abilitazione chiamato "clock" o "glock". 
Questo segnale è un orologio che genera impulsi a gradino con valori "0" o "1" in ogni istante di tempo. Il registro legge anche valori di "S" e "R" solo quando il segnale "clock" è alto (1) e non li legge quando invece è basso (0). 
###### Forma d'onda del clock
La forma d'onda del "clock" può variare, ma comunemente è una forma d'onda a gradini. In un periodo di "clock", è possibile identificare un sottoperiodo in cui il segnale è alto (1) e un sottoperiodo in cui il segnale è besso (0). La durata di ciascun sottoperiodo può variare e deve essere definita in modo da garantire che i valori di "S" e "R" siano stabili quando vengono letti dal registro. 
##### Sincronizzazione del registro
L'idea fondamentale è che i valori di "S" e "R" siano stabili durante il periodo in cui il "clock" è alto e non cambiano invece quando il "clock" è absso. Questa loro sincronizzazione è essenziale per garantire che il registro funzioni correttamente e non registri valori instabili o incoerenti. 
### Creazione e sincronizzazione del D latch
![[Pasted image 20240115002736.png]]
Si veda come il D latch sia un comportamento essenziale nell'architettura di calciolo, trasformando infatti un segnale di ingresso "D" in due segnali di controllo, "S" e "R", mantenendo la sincronizzazione attraverso il segnale di "clock". 
#### D latch: ruolo nel processo
Il D latch è un tipo di latch che trasforma il segnale di ingresso "D" in due segnali, "S" e "R", che determinano lo stato del registro. In sostanza, il D latch è il passo chiave nella creazione di un registro
#### Sincronizzazione tramite segnale clock
Per garantire che il D latch funzioni correttamente, è necessario sincronizzarlo col segnale di "clock". Il "clock" è una forma d'onda periodica che oscilla tra "0" e "1". Quando il "clock" è "0", il D latch mantiene lo stato precedente. Tuttavia, quando il "clock" è "1", il D latch legge il valore di "D e lo converte in segnali "S" e "R". 
#### Creazione di S e R da D
![[Pasted image 20240115003720.png]]
La creazione di "S" e "R" da "D" avvinee attraverso l'utilizzo di due porte "AND". Il segnale "D" è direttamente collegato a una porta, mentre il suo negato (rappresentanto dal pallino al di sopra della porta) è collegato a un'altra porta. Entrambe queste porte ricevono quindi il sengale di "clock". 
Quando il "clock" è però a "0", entrambe le porte resituiranno "0" indipendentemente da "D". Tuttavia, quando il "clock" è "1", l'uscita delle porte dipenderà da "D". 
- Se D è 0, avremo S uguale a 0 e R uguale a 0
- Se D è 1, otteremo S uguale a 1 e R uguale a 0
Questo processo consente quindi di impostare S e R in modo coerente, garantendo che il D latch registri i valori in base al segnale D solo quando il clock è in stato 1.
#### Gestione del setup time e hold time
![[Pasted image 20240115004101.png]]
La sincronizzazione tra il segnale "D" e il "clock" richiede attenzione. E' fondamenatle che il segnale "D" diventi "1" poco prima che il "clock" passi a "1" e rimanga "1" per un po' dopo che il "clock" è ternoato a 0. 
Questo fenomeno è noto come "setup time" e il "hold time" e garantisce che la transizione di D in S e R sia stabile e corretta. 
La corretta sincronizzazione è vitale per il funzionamento affidabile del D latch e di conseguenza del registro. 
### Sincronizzazione e gestione dei ritardi nell'architettura del clock
Il corretto funzionamento dei ciruciti sequenziali richiede un'attenta pianificazione e un uso strategico dell'orologio per evitare problemi come il fenomeno del glitch. 
#### Sincronizzazione fra il clock e il valore memorizzato
La sincronizzazione fra il segnale "clock" e il valore memorizzato è cruciale. Il setup time (tempo di impostazione) e l'hold time (tempo di mantenimento) devono essere adeguati in modo che il periodo in cui il "clock" è alto sia completamente coperto. Tuttavia, è anche fondamentale abbassare il sengale prima che il periodo successivo inizi, latrimenti il valore "D" potrebbe ssere nuovamente letto dal circuito interno.
#### Relazione fra il clock e il valore memorizzato
![[Pasted image 20240115005058.png]]
Il circuito del latch ha un ritardo di propagazione, quindi tra il momento in cui il "clock" diventa 1 e il momento in cui la variabile "Q" diventa 1, si verifica un piccolo ritardo. Ciò implica che i cambiamenti nei segnali non sono istantanei, ma richiedono un certo tempo per diventare stabili. 
#### Fenomeno di glitch e sua prevenzione
Il fenomeno del glitch è un porblema che si verifica a causa di variazioni simultanee di due valori di input in un circuito. Questo può causare temporaneamente un output errato. Per evitare il glitch, è essenziale sincronizzare correttamente i cambiamenti nei valori di input e output. 
#### Approcci level-triggered ed edge triggered
![[Pasted image 20240115005546.png]]
Esistono due approcci princiapli per sincronizzare i cambiamenti nei circuiti sequenziali:
- Level-triggered, qui il "clock" si trova in uno stato (alto o basso)e rappresenta il punto di trigger per le operazioni
- Edge-triggered, i cambiamenti qui presenti avvengono durante il fronte di salita o discesa del "clock". 
E' quindi possibile utilizzare sia il rising-edge-triggered che il falling-edge-triggered, a seconda del contesto e dei requisiti. 
#### Durata dei fronti
I fronti di salita e discesa non sono istantanei ma hanno una certa durata. Per evitare quindi i problemi di glitch, è possibile considerare l'intervallo molto breve in cui i valori sono stabili come valido. Questo approccio garantisce che i segnali scorretti non interferiscano con i segnali corretti durante la transizione. 
### Frequenza del clock e sincronizzazione nei circuiti sequenziali
Si veda come il concetto di frequenza del clock e la sua importanza nei circuiti sequenziali, insieme all'uso della retroazione (feedback) in tali circuiti. 
#### Frequenza del clock: convertire il periodo in frequenza
![[Pasted image 20240115005859.png]]
La frequenza di clock è essenziale per il corretto funzionamento dei circuiti sequenziali. La frequenza è l'inverso del periodo e si esprimere in hertz (Hz), megahertz (MHz) o gigahertz (GHz). 
Ad esempio, se il periodo del clock è di 10 nanosecondi, la frequenza è 100 megahertz. E' importante comprendere come convertire il periodo in frequenza per la progettazione dei circuiti. 
#### Sincronizzazione edge-triggered e level-triggered
![[Pasted image 20240115010107.png]]
Nella sincronizzazione dei ciruciti sequenziali, venogno utilizzati approcci edge-triggered e level-triggered. L'edge-triggered fa riferimento ai fronti di salita e discesa del clock, in cui i cambiamenti avvengono rapidamente. Nel level-triggered, il riferimento è il livello atlo o basso del clock. La scelta dell'approccio dipende dalle esigenze del circuito.
#### Componenti dei ciruiciti sequenziali
![[Pasted image 20240115010302.png]]
I circuiti sequenziali includono a un componente di memorizzazione, come flip-flop o registri, che memorizza lo stato. Questo stato è elaborato da un circuito combinatorio che produce un output. L'output torna come input al componente di memorizzazione, creando un ciclo di retroazione. 
#### Retroazione dei dispositivi quotidiani
La retroazione è un concetto ampiamente utilizzato nei dispositivi quotidiani. Un esempio è un riscaldatore elettrico dell'acqua. Un circuito decide quando accendere o spegnere la resistenza per riscaldare l'acqua. La retroazione è il meccanismo attraverso il quale questo circuito decide se accendere o spegnere la resistenza. La retroazione è quindi essenziale per il controllo e la gestione efficace dei dispotivi. 
#### Sincronizzazione e retroazione
La sincronizzazione è cruciale nei circuiti di controllo, che spesso includono cicli di retroazione. In un esempio di riscaldatore dell'acqua, il circuito si ferma quando l'acqua raggiunge la temperatura desiderata e si riaccende invece quando la temperatura scende al di sotto di una soglia. 
Questo processo è inoltre guidato da un sensore di temperatoura e implica anche un ciclo continuo. 
#### Elementi di memoria e retroazione
I circuiti di controllo richiedono elementi di memoria per memorizzare informazioni importanti come le soglie di temperatura. Questi elementi di memoria contribuiscono all'intelligenza del circuito. L'output del circuito di elaborazione, basato su valore memorizzato, viene utilizzato per aggiornare lo stato del circuito. E' quindi un ciclo costante di retroazione.
#### Sincronizzazione con il clock
Il corretto funzionamento di un circuito di controllo dipende dal tempo durante il quale il clock rimane abilitato. Un clock abilitato per troppo tempo potrebbe anche consentire il riingresso di dati nel circuito prima che venga completato il calcolo. E' quindi essenziale utilizzare un clock con impulsi brevi. 
#### Generatore di impulsi
![[Pasted image 20240115010600.png]]
Un generatore di impulsi è un componente chiave per generare impulsi di clock brevi. 
E' costituito quidni da porte logiche, come la porta AND, che riceve ingressi e un ritardo attraverso una prota NOT. 
Quando un valore cambia istantaneamente (ad esempio, a), il segnale c cambia allo stesso tempo. 
Tuttavia, il segnale b non diventa instantaneamente l'opposto di a ma subisce anche un piccolo ritardo. Questo processo genera impulsi di clock brevi, ideali per la sincronizzazione dei circuiti di controllo. 
La generazione di impulsi è un aspetto fondamentale nella sincronizzazione dei circuiti. Un impulso è un segnale che cambia valore in un breve intervallo di tempo. Per generare impulsi brevi, usiamo un generatore di impulsi, che è composto da porte logiche, come la porta AND, e una porta NOT con un ritardo. Quando un valore cambia istantaneamente, i segnali correlati cambiano contemporaneamente. Tuttavia, quando un valore cambia con un piccolo ritardo, altri segnali possono cambiare in momenti diversi.
#### Funzionamento di un Flip-flop
![[Pasted image 20240115010846.png]]
Un flip-flop è un componente chiave nell'architettura dei circuiti e può essere considerato come una forma di memoria. Ne esistono diversi tipi, ma in questo contesto, ci concentriamo su un tipo di flip-flop che funziona con la metodologia dell'edge trigger, specificamente il rising trigger. Quando viene attivato da un impulso sul fronte di salita del clock, il flip-flop memorizza un valore in un momento preciso. Questo valore viene utilizzato nel circuito combinatorio.
##### Utilizzo del flip-flop e del generatore di impulsi
Il flip-flop è utilizzato all'interno del componente denominato "state element". Il clock generato dal generatore di impulsi viene utilizzato per abilitare il flip-flop e l'operazione di memorizzazione. Poiché l'impulso è molto breve, quando il circuito combinatorio calcola il nuovo valore di stato e lo memorizza nel flip-flop, il clock si abbassa rapidamente. Questo impedisce al circuito combinatorio di calcolare un nuovo valore fino al prossimo periodo. L'uso di impulsi brevi garantisce che il flip-flop venga scritto solo una volta per periodo, consentendo un corretto funzionamento del circuito.
![[Pasted image 20240118000314.png]]
![[Pasted image 20240118000549.png]]