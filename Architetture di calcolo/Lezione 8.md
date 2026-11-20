# Definizioni chiave in architetture di calcolo
![[Pasted image 20240108175036.png]]
Nel campo di architetture di calcolo, è fondamentale comprendere alcune definizioni chiave per identificare e rappresentare le funzioni booleane. Tra queste definizioni, due delle più importanti sono:
- Prima forma canonica
- Seconda forma canonica
Qeuste due rappresentazioni consentono di esprimere una funzione booleana di N variabili in modi differenti, ma equivalente
![[Pasted image 20240108175743.png]]
## Prima forma canonica
![[Pasted image 20240108180055.png]]
La prima forma canonica rappresenta una funzione booleana come una somma di prodotti. Per ottenere quindi questa forma, si esegue la "OR" (somma) di tutte le possibili combinazioni delle variabili e, succcessivamente, si moltiplicano questi risultati ottenendo quindi i "prodotti di somma". 
Questa rappresentazione, anche se astratta, è fondamentale per identificare le configurazioni che soffisfano la definizione della funzione. 
## Seconda forma canonica
![[Pasted image 20240108181621.png]]
La seconda forma canonica rapppresenta una funzione booleana come un prodotto di termini di somma. In questa rappresentazione, si moltiplicano le variabili coinvolte così da ottenere i "mintermini". I mintermini sono infatti i termini della somma dei prodotti; e quindi seconda forma canonica. 
Inoltre la prima forma caonica implica invece l'utilizzo di "maxtermini", cioè somme di termini ottenute da prodotti di somma. 
![[Pasted image 20240108181757.png]]
### Mintermini e Maxtermini
Per chiarire i concetti, si immagini di avere tre variabili: x, y e z. 
Se prendiamo una riga specifica, e moltiplichiamo fra loro le variabili in essa sommandole otteremo un mintermine. In contrasto, il maxtermine sarà la somma fra queste variabili e le combinazione fr aloro associate, moltiplicate fra di loro
## Importanza delle due forme canoniche
Le due forme canoniche sono fondamentali poichè consentono di rappresentare la stessa funzione booleana in modi equivalenti. La scleta fra prima e seconda forma canonica dipende infatti dalla prevalenza di "1" o "0" nei dati, con la seconda forma preferibile quando si ha prevalenza di "1" e la prima forma preferibile quando c'è una prevalenza di "0". 
E' importante notare che avere due rappresentazioni diverse di una funzione implica la presenza di espressioni equivalenti. Nei casi pratici, la scelta fra le due forme dipenderà dalla situazione specifica e dai requisiti del cirucito o della funzione in questione. 
# Multiplexer nelle architetture di calcolo
![[Pasted image 20240108182226.png]]
Il multiplexer, spesso abbreviato come MUX, è un componente chiave nelle architetture di calcolo digitali. La sua funzione principale è quella di selezionare uno dei vari ingressi in base a un segnale di controllo.
## Rappresentazione dei segnali
![[Pasted image 20240108182524.png]]
I sengali binari "0" e "1" sono fondamentali, in quanto rappresentano logicamente lo stato di "off" e "on". Ad esempio, quando "A" è uguale a "0", l'uscità sarà data dal segnale i0, e quando A è "1", l'uscita sarà invece dettata da i1. 
Questo concetto è fondamentale per la compnresione dell'unità di elaboraizone
## Estensione a ingressi multipli
![[Pasted image 20240108182628.png]]
La chiave per capire appieno il concetto di Multiplexer è applicare il concetto ad ingressi multipli. Se, ad esempio, abbiamo 1024 ingressi, il segnale di controollo A rappresenterà un numero inario cheva da 0 a 1023. 
Quindi, il valore di A è direttament ecorrelato a quale degli ingressi deve essere selezionato. Ad esempio, se A è 1023, l'ultimo ingresso sarà collegato all'uscita. 
Se A è invece 0, il primo ingresso sarà selezionato, e così via per gli altri valori intermedi. 
## Multiplexer come interruttore rotativo
Un modo utile per visualizzare il multiplexer è considerato cmoe un tipo di "interruttore rotativo" o "deviatore". E' come se potessiamo allora girare una manodopera per collegare un ingresso a un'iscta in base al valore dei segnali di controllo A. 
Questa rappresentazione aiuta a comprendere meglio il suo funzionamento.
## Numero di segnali di controllo
Il numero di segnali di controllo necessari per determinare quale ingresso deve essere selezionato è calcolato utilizzando il logaritmo in base 2 del numero totale di ingressi. 
Ad esempio, avendo 8 ingressi, serviranno 3 segnali di controllo (2^3 = 8). 
Tuttavia, è importante notare che il numeor di sengali di controllo deve essere sempre arrotondato all'intero superiore del logaritmo in base 2, garantendo che il Multiplexer possa selezionare tutti gli ingressi. 
## Rappresentazione binaria
Il valore dei segnali di controllo A rappresenta un numero binario, il cui valore determina l'ingresso da seleizionare. 
Ad esempio, se A è "01" in binario, l'uscta sarà collegata all'ingresso i1. 
Questo principio rende il Multiplexer uno strumento potente per selezionare ingressi in base a segnali di controllo. 
## Semplificazione dell'espressione booleana in una tabella di verità di un multiplexer
Nella progettazione dei circuiti logici, dobbiamo spesso semplificare le espressioni booleane così da ridurre il numero di termini e letterali, semplificando anche l'implementazione fisica del circuito. 
### Determinazione dell'espressione booleana iniziale
Si inizia considerando la tabella di verità di un multiplexer con due ingressi e un segnale di controllo A. Si deve qui scrivere l'operazione booleana corrispondente. 
#### Fasi di creazione dell'espressione
1. **Valutazione degli ingressi**: si consideri qui ogni possibile combinazione di ingressi e determiniamo allora l'uscita corrispondente in base al segnale di controllo A. Ad esempio, se A è 0, l'uscita è uguale all'ingresso I0, mentre se A è 1, l'uscita sarà uguale all'ingresso I1. 
2. **Scrittura dei termini**: si scrivino qui i termini corrispondenti all'uscita 1. In altre parole, evidenziamo le righe in cui l'uscita è 1. Questi termini costituiscono il primo passo per scrivere l'espressione booleana. 
3. **Costruzione dell'espressione**: utilizzando i termini trovati al passo precedente, creiamo anche l'espressione booleana. Ogni termine rappresenta una combinazione di variabili, con le variabili negate o non negate in base alla tabella di verità. 
#### Semplificazione dell'espressione
Una volta ottenuta l'espressione booleana, possiamo semplificarla per ridurre i numeri di termini e letterali. Usiamo le proprietà dell'algebra booleana per semplificare manualmente l'espressione
##### Metodo di semplificazione
- **Mettiamo in evidenza i termini comuni**: notiamo che alcuni termini condividono variabili identiche, come "A-negato", "I0-negato", "I1", etc. Possiamo qui mettere in evidenza le parti comuni, così da semplificare l'espressione
- **Utilizziamo proprietà dell'algebra booleana**: sfruttiamo il fatto che un avariabile "or" con la sua negazione sarà sempre uguale a 1. Ad esempio, l1 or not l1 è esempre 1. 
- **Semplificazione finale**: semplificando l'espressione, otteniamo un'espressione più compatta e leggibile. Inoltre, riducendo anche il numero di termini e letterali, semplifichiamo anche l'implementazione fisica del circuito. 
NB, l'obiettivo della semplificazione è rednere l'espressione booleana il più efficiente possibile per il circuito logico corrispondente. 
## Progettazione di un circuito logico a due livelli
### Creazione di un circuito a due livelli
1. **Valutazione dei livelli**: il circuito a due livelli comprende due strati principali di prote logiche: primo e secondo livello
2. **Progettazione del primo livello**: il primo livello contiene prote logiche, solitamente porte "AND" o "OR", in parallelo. 
   Ogni porta logica riceve in input variabili o i loro complementi, come specificato nell'espressione booleana. Le porte logiche del primo livello possono funzionare in parallelo. 
3. **Progettazione del secondo livello**: il secondo livello contiene porte logiche "OR". Ogni porta del secondo livello riceve in input gli output delle porte logiche del primo livello. Le porte del secondo livello combinano gli output del primo livello per ottenere poi l'output finale. 
### Rappresentazione delle connessioni
- **Connettori a pallino**: per rappresentare l'unione di due fili senza un contatto elettrico diretto si può utilizzare un pallino (in alternativo, un disegno che indica un salto da un filo all'altro). 
  Questo simbolo indica che i due fili non sono collegati elettricamente ma condividono lo stesso valore di segnale. 
### Semplificazione delle espressioni
La semplificazione delle espressioni booleane è fondamentale per ridurre il numero di termini e letterali nel circuito. Utilizzanod proprietà dell'algebra booleana, è possibile semplificare l'espressione in modo che il circuito finale sia più efficiente
#### Verifica del funzionamento del circuito
Per verificare il funzionamento del circuito, è possibile alimentarlo con tutti i possibili valori delle variabili e confrontare l'output del circuito con i risultati preveristi dalla tabella di verità corrispondente. La verifica dell'output del circuito per diverse combinazioni di ingressi è essenziale per garantire la correttezza del circuito. 
NB, si fa riferimento alla progettazione di un circuito a due livelli che andrà a utilizzare diverse combinazioni di ingressi. Il processo di progettazione e verifica ricordiamo essere fondamentale per garantire che un circuito funzioni correttamente in base all'espressione booleana specificata. 
#### Progettazione del multiplexer a 8 bie:
Immaginiamo di voler realizzare un multiplexer a 8 vie, con 8 ingressi, 3 segnali di controllo e un'unica uscita. Il circuito è progettato per instradare uno dei segnali di ingresso all'uscita in base ai segnali di controllo. 
1. **Creazione dei segnali di controllo**: si inizia creando le versioni dirette e negate dei segnali di controllo A, B e C.
2. **Configurazione delle linee di ingresso**: ogni porta logica di tipo AND nel primo stadio del circuito riceve quattro ingressi: Il segnale di input e i tre segnali di controllo. 
3. **Collegamenti fra porte logiche**: per realizzare il multiplexer, colleghiamo le linee di ingresso alle prote logiche nel primo stadio, utilizzando i segnali di controllo come selezionatori. In questo modo, solo una delle porte logiche è attiva a un dato momento, instradando l'input appropriato verso il secondo stadio
4. **Porte logiche OR nel secondo stadio**: nel secondo stadio, abbiamo una porta logica OR. Questa porta OR riceve in ingresso gli output delle porte AND attive nel primo stadio. Quando uno dei segnali di controllo corrispondenti è attivo, l'uscita di una delle porte AND sarà 1, mentre le altre saranno 0. La porta OR combina questi segnali di uscita e determina l'uscita finale del multiplexer. 
#### Funzionamento del multiplexer
Quando i segnali di controllo A, B e C sono 0, il multiplexer instrada il segnale di ingresso D0 all'uscita. 
Variando però i segnali di controllo, è possibile selezionare uno qualsiasi degli otto sengali di ingresso e instradarlo all'uscita. 
#### Relay nei computer antichi
Nei computer antichi, quando le porte logiche non erano ampiamente utilizzate, i multiplexer venivano realizzati con relay. I relay sono interruttori controllati da elettromagneti. Tuttavia, avevano alcune limitazioni, tra cui:
- Dimensioni
- Lentezza
- Fragilità
Nel caso di molti relay, i computer sarebbero stati rumorosi e lenti
I circuiti moderni, invece, basati su porte logiche, superano questi problemi aumentando velocità, affidabilità e compattezza. 
Questo dimostra come sia possibile realizzare funzioni complesse tramite la combinazione di porte logiche, e come questo abbia contribuito allo sviluppo all'informatica moderna. 
##### Similarità nella commutazione telefonica e del multiplexer
Vediamo come la commutazione telefonica e i multiplexer siano abbastanza simili, dove le risorse vengno condivise che devono essere allocate in modo efficiente per la comunicazione. 
###### Commutazione telefonica tradizionale
Nel sistema telefonico tradizionale, le due città (come Milano e Roma), sono collegate da un'unica linea telefonica. Tuttavia, entrambe le città ospitano numerosi utenti con telefoni. Inizialmente, le connessioni richiedevano cablaggi fisici tra telefoni, rendendo il sistema non scalabile. 
###### Ruolo delle centraliniste
Per collegare due telefoni, venivano utilizzate le centraliniste. Le centraliniste ricevevano le richieste di chiamata e fisicamente collegavano i fili dei due telefoni, creando un circuito temporaneo. 
Questo sistema era efficace solo per un numero limitato di utenti, ma non era scalabile per connettere tutti i telefoni in città o tra città diverse. 
###### Introduzione dei multiplexer
Per superare le limitazioni, sono satte introdotte le centrali telefoniche. Ogni casa è infatti collegata a una centrale locale, e la centralina è inoltre gestita da operatori pazienti. 
Quando un utente desiderava effettuare una chiamata, l'operatore riceveva la rchiesta e stabiliva la connessione con il destinatario. 
Se il destinatorio era nella stessa città, la connessione era semplice. Ma se il destinatario si trovava altrove, l'operatore doveva instradare la chiamata attraverso il sistema telefonico. 
###### Utilizzo dei Multiplexer
L'uso dei multiplexer è evidente in questo scenario. I multiplexer servono infatti a instradare le comunicazioni su un numero limitato di linee. Un multiplexer in questa situazione avrebbe anche una serie di input da molte case, con un numero limitato di linee disponibili per il trasferimento dei dati. 
Il multiplexer selezionerebbe infatti quale input dovrebbe essere collegato alla linea in base a segnali di controllo. 
###### Applicazioni attuali dei multiplexer
Anche nei moderni sistemi di comunicazione, i multiplexer sono ampiamente utilizzati. Ad esempio, nei computer e nei dispositivi di rete, i multiplexer sono responsabili della condivisione delle risorse di comunicazione, consentendo l'efficace trasmissione di dati da una fonte a una destinazione attraverso una linea condivisa. 
###### Sistemi scalabili
L'introduzione delle centrali telefoniche, con operatori che gestiscono i multiplexer, ha reso il sistema telefonico scalabile, consentendo alle città di connettersi con un numero elevato di utenti senza la necessità di cablaggi fisici diretti fra di loro. Questo concetto di instradamento condiviso, gestito da multiplexer, ha portato a sistemi di comunicazione scalabili e affidabili. 
##### Automazione delle telecomunicazioni
Il sistema telefonico tradizionale richiedeva l'intervento umano nelle centrali telefoniche per stabilire le connessioni fra chiamate, il che poteva richiedere molto tempo a causa dell'affollamento delle linee e delle richieste multiple. 
##### Ruolo dei multiplexer
I multiplexer sono stati introdotti per automatizzare le connessioni delle chiamate, riducendo la necessità di operatori umani. Questi dispositivi permettevano di instradare il traffico su di un numero limitato di linee condivise. 
##### Trasformazione da segnali analogici a segnali digitali
Fino agli anni '90, le telefonate erano trasmesse come segnali analogici, ma successivamente sono stati convertiti in sequenze di bit. Questo cambiamento ha reso più efficiente l'utlizzo di multiplexer poichè tutto è diventato binario. 
### Decoder e ruolo chiave
![[Pasted image 20240108185148.png]]
Altro componente importante nelle architetture di calcolo è il decoder. Questo componente prende in ingresso un numero binario e seleziona una delle sue uscite in base a quel valore. ciò risulta essenziale per l'automazione, in quanto consente di trasformare un valore numerico in una posizione specifica.
![[Pasted image 20240108185237.png]]
#### Funzione del decoder
Un decoder ha N ingressi e 2^N uscite. Ogni ingresso è infatti interpretato come numero binario, e l'uscita selezinoata corrisponde a quel numero binario. Il decoder può quindi essere abilitato o disabilitato utilizzando un sengale di enable, consentendo un controllo sull'uscita. 
#### Tabella di verità del decoder
![[Pasted image 20240108185524.png]]
Una tabella di verità definisce il comportamento del decoder. Gli output sono abilitato solo quando il segnale di enable è attivo (spesso in caso di enable negativo). Le variabili d'ingresso determinano quale uscita è selezionata, e ogni volta può essere rappresentata come un'equazione booleana basata su queste variabili. 
#### Scrittura delle espressioni del decoder
Per scrivere le espressioni booleane, è necessario identificare le righe in cui un dato output è 1 e ottenere i valori corrispondenti delle variabili. Le espressioni booleane per ciascuna delle uscite del decoder sono generate in questo modo. 
Decoder e multiplexer svolgono un ruolo fondamentale nelle architetture di calcolo, consentendo l'automazione e l'ottimizzazione delle comunicazioni e dell'allocazione delle risorse. La trasformazione dai segnali analogici a quelli digitali ha ulteriormente migliorato l'efficienza di tali componenti.
#### Funzione del decoder
Il decoder è quindi una componente fondamentale delle architetture di calcolo. Questo prende un valore di input e seleziona un'unica uscita in base al valore dell'input. La funzione del decoder è inoltre quella di convertire un numero binario in ingresso in una rappresentazione basata sulla posizione
##### Codifica posizionale
La codifica posizionale è un metodo per rappresentare valori numerici in cui ogni posizione ha un valore diverso. Il decoder, in questo caso, assegna un valore binario specifico all'input, con 1 in un sola posizione e 0 in tutte le altre. 
#### Tabelle di verità del decoder
La tabella di verità del decoder mostra solo le combinazioni di input valide. Le righe con più di un "1" o tutte "0" sono ignorate poichè rappresentano condizioni non verificabili. Le righe valide generano un'unica diagonale di "1". 
##### Esempi di codifica posizionale
Nell'esempio, in caso abilitassimo solo la posizione "0", l'output rappresenterà il numero "0". 
Se abilitiamo solo la posizione "1", l'output rappresenterà il numero "1". Questo processo continua inoltre per tutte le posizioni valide
##### Combinazioni di output
Non tutte le combinazioni di output sono spente perchè alcune posizioni possono essere attivate simultaneamente. Ad esempio, se attiviamo le posizioni "1" e "2", otterremo una rappresentazione binaria del numero "3". 
##### Encoder e numero di uscite
![[Pasted image 20240108190004.png]]
Il numero di uscite di un decoder è approssimato al logaritmo in base 2 del numero di ingressi. Ad esempio, con 10 ingressi, avremo 4 uscite. Tuttavia, se il numero di ingressi è inferiore al massimo rappresentabile, allcune di queste non saranno utilizzate
##### Codifica posizioanle
Il decoder assegna valori binari alle posizioni di input, con 1 in una sola posizione e 0 in tutte le altre. Le combinazioni valide rappresentano i numeri da 0 a 9. 
##### Ridondanza
La ridondanza è al replicazione di componenti all'interno di un sistema. Nel contesto delle espressioni logiche, l'irridondanza si riferisce a termini inutili o non essenziali
#### Implicante e implicato
![[Pasted image 20240108190045.png]]
Gli implicanti sono termini prodotto che non possono essere ridotti ulteriromente senza perdere il valore del termine. Gli implicati sono somme di variabili che valgono 0 in configurazioni specifiche. Implicanti e implicati possono essere primi se non possono essere ulteriormente ridotti. 
##### Espressione minima
Un'espressione minima è sia una somma di prodotti che un prodotto di somme, priva di ridondanza, con il minor numero di termini possibili, ciascuno contenente il minor numero possibile di variabili letterali. 
![[Pasted image 20240108190134.png]]