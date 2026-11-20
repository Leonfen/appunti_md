# I motori elettrici
I motori elettrici sono dispositivi che convertono un segnale elettrico in movimento meccanico, producendo uno spostamento. Si suddividono in tre categorie principali in base al tipo di alimentazione utilizzata:
- **Motori AC (corrente alternata)**
- **Motori DC (corrente continua)**
- **Motori passo-passo (stepper)**
La classificazione si basa principalmente sulla sorgente di alimentazione del motore, che determina le loro caratteristiche operative.
## Motori AC: potenza elevata con minor precisione
### Alimenti e applicazioni
I motori AC sono alimentati da segnali di corrente alternata e vengono tipicamente utilizzati in sistemi che richiedono elevata potenza. Sono l'opzione preferita quando si tratta di applicazioni ad alto consumo energetico, come macchinari industriali.
### Limiti operativi
Nonostante la loro capacità di gestire grandi potenze, i motori AC sono meno adatti in applicazioni che richiedono un controllo preciso del movimento o della velocità. Per il loro controllo, si utilizzano tecniche di **switching**, basate sull’accensione e spegnimento alternato del segnale con una certa frequenza. La durata delle fasi "on" e "off" determina sia l’eccitazione del motore che il suo movimento.
## Motori DC: precisione e controllo elevato
### Caratteristiche e vantaggi
I motori DC funzionano con una tensione di corrente continua e sono ideali per applicazioni che richiedono precisione. Rispetto ai motori AC, questi motori:
- Operano a potenze più basse.
- Offrono un controllo più accurato del movimento e della velocità.
### Proprietà principali
Una proprietà cruciale dei motori DC è la velocità, misurata in giri al secondo (o giri al minuto). Le loro velocità possono variare notevolmente, da pochi giri al giorno fino a decine di migliaia di giri al minuto, in base alle applicazioni.
### Motori DC a magneti permanenti
Questa è la tipologia più diffusa di motori DC, grazie alla loro caratteristica di **linearità**:
- Esiste una relazione pressoché lineare tra la tensione applicata e la velocità sviluppata dal motore.
- Allo stesso modo, la corrente è direttamente proporzionale alla coppia del motore.
Questa linearità li rende ideali per applicazioni che richiedono un controllo preciso e prevedibile.
## Motori passo passo: movimenti discreti e controllabilità
### Modalità di funzionamento
A differenza dei motori AC e DC, che producono un movimento continuo, i motori passo-passo si muovono per scatti discreti, simili al movimento di una rotella che ruota a passi.
### Controllo della velocità 
La velocità di rotazione di un motore passo-passo dipende non solo dall’ampiezza della tensione applicata, ma anche dalla forma d'onda del segnale di ingresso. Possono essere utilizzate diverse forme d'onda, come:
- Onde sinusoidali
- Onde quadre
- Onde triangolari
### Applicazioni e vantaggi
I motori passo-passo offrono caratteristiche quali:
- Elevata controllabilità, simile ai motori DC.
- Dimensioni compatte e costi ridotti.
- Ampia gamma di velocità operative, da molto basse a elevate.
Queste proprietà li rendono ideali per applicazioni a basso costo, come stampanti 3D o dispositivi medici. Tuttavia, è fondamentale progettare attentamente il segnale di ingresso, che spesso deve essere un’onda quadra per garantire un funzionamento ottimale.
## Differenze fra i diversi motori
I motori elettrici offrono soluzioni diverse a seconda delle esigenze applicative.
- I motori **AC** sono la scelta migliore per applicazioni ad alta potenza, ma presentano limitazioni in termini di precisione.
- I motori **DC**, e in particolare quelli a magneti permanenti, offrono precisione e linearità, ma sono meno adatti a gestire elevate potenze.
- I motori **passo-passo** uniscono versatilità, controllo e convenienza economica, rendendoli ideali per applicazioni che richiedono movimenti discreti e controllati.
# Effetti della distorsione sulle onde di ingresso
Quando un’onda quadra utilizzata per alimentare un attuatore presenta disturbi che distorcono il segnale, tale distorsione può causare malfunzionamenti significativi nell'attuatore stesso. È quindi essenziale garantire che il segnale di ingresso sia il più pulito possibile, minimizzando ogni tipo di distorsione. Questa dipendenza dalla qualità della forma d'onda rappresenta uno svantaggio, poiché richiede un controllo accurato del segnale elettrico.
# Attuatori acustici: altoparlanti e diffusori sonori
## Struttura e funzionamento
Gli attuatori acustici, noti anche come altoparlanti o diffusori acustici, sono dispositivi che trasformano segnali elettrici in onde sonore. La loro struttura è relativamente semplice:
- **Magnete permanente fisso**: Fornisce il campo magnetico.
- **Bobina mobile**: Collegata a un diaframma, riceve il segnale di corrente.
- **Diaframma**: Produce onde sonore muovendosi in risposta al movimento della bobina.
Quando alla bobina mobile viene applicata una corrente, questa si muove rispetto al magnete permanente. Il movimento della bobina genera il movimento del diaframma, che a sua volta produce onde sonore.
## Differenze di potenza
Gli altoparlanti si differenziano principalmente per la potenza di alimentazione:
- **Bassa potenza (pochi watt)**: Utilizzati in ambito domestico.
- **Alta potenza (centinaia o migliaia di watt)**: Impiegati in eventi musicali o concerti per la diffusione sonora su larga scala.
## Altoparlanti con materiali piezoelettrici
Quando sono necessarie frequenze molto elevate, la struttura tradizionale basata su magneti permanenti e bobine mobili viene sostituita con materiali piezoelettrici.
### Principio di funzionamento
I materiali piezoelettrici si deformano in risposta a segnali elettrici, generando il movimento del diaframma e quindi onde sonore. Questo tipo di attuatore è ideale per realizzare altoparlanti ottimizzati per frequenze elevate.
## Classificazione degli altoparlanti per frequenza
Gli altoparlanti vengono progettati per funzionare in specifici intervalli di frequenza:
- **Subwoofer**: Frequenze inferiori a 150 Hz, utilizzati per bassi profondi.
- **Woofer**: Frequenze da 150 Hz a 2 kHz, comuni in sistemi audio domestici o per automobili.
- **Midrange e Tweeter**: Frequenze superiori a 2 kHz, fino a 18 kHz, per gestire suoni medi e acuti.
# Attuatori di varie tipologie ed applicazioni
Oltre agli attuatori di suono, esistono altre tipologie di attuatori:
- **Attuatori di spostamento e movimento**: Comprendono motori e solenoidi.
- **Attuatori termici**: Come i riscaldatori resistivi, che trasformano energia elettrica in calore.
Ogni attuatore richiede un segnale elettrico opportunamente gestito, che varia in termini di corrente e potenza a seconda del tipo di dispositivo e della sua applicazione.
# Circuiti di interfacciamento per gli attuatori
Per far funzionare correttamente un attuatore, è necessario un circuito di interfacciamento che:
- Consenta di regolare la potenza di alimentazione.
- Adatti il segnale di ingresso alle caratteristiche operative dell’attuatore.
## Semplice carico resistivo
Quando un attuatore può essere rappresentato elettricamente come un carico resistivo (ad esempio un semplice resistore), l’interfacciamento diventa relativamente semplice e può sfruttare un partitore di tensione.
## Altri componenti elettrici
In casi più complessi, dove sono coinvolti induttanze e condensatori, l'analisi del circuito richiede una modellazione più avanzata. Tuttavia, per motivi di tempo, non si approfondiranno questi aspetti nell'analisi attuale.
## Rappresentazione circuitale degli attuatori
### Caratteristiche generali
La maggior parte degli attuatori, come i motori, non può essere rappresentata elettricamente come un semplice carico resistivo. Essi richiedono l’integrazione di ulteriori componenti circuitali, come induttori e condensatori, poiché il loro comportamento elettrico include proprietà di induttanza e capacità, distinguendoli dai carichi puramente resistivi come i riscaldatori.
Per questi attuatori è necessario progettare circuiti che gestiscano segnali **AC (corrente alternata)**, includendo componenti specifici come induttori e condensatori.
## LED: esempio di dispositivi non lineari
### Principio di funzionamento
I LED rappresentano una categoria particolare di attuatori. Si tratta di dispositivi **non lineari**, che non possono essere rappresentati come semplici combinazioni di resistenze, induttanze o capacità.
Nella loro implementazione base, un LED viene pilotato da un circuito che collega:
- Una batteria per l’alimentazione.
- Un resistore in serie al LED per controllare la corrente.
- Il LED stesso, polarizzato direttamente con il terminale positivo collegato all’anodo.
### Controllo della corrente col potenziometro
Un potenziometro può essere aggiunto al circuito per variare la resistenza in serie, fornendo un controllo preciso della corrente che attraversa il LED. Questo permette di:
- Regolare l’intensità luminosa.
- Accendere e spegnere il LED.
- Modulare la luminosità in base alla resistenza impostata sul potenziometro.
Il potenziometro utilizzato, ad esempio, potrebbe avere un range di resistenza da $0 \Omega$ a $100k\Omega$ 
# Attuatori resistivi: riscaldatori e altri
## Relazione fra potenza, tensione e corrente
Quando l’attuatore è di tipo resistivo, come un riscaldatore, la potenza dissipata può essere calcolata usando le seguenti equazioni: 
1. $P = V \cdot I$
   Dove $V$ è la tensione e $I$ la corrente. 
2. Usando la legge di Ohm ($V = R \cdot I$), possiamo esprimere la potenza come: $P = R \cdot I^2$
3. Alternativamente, sostituendo $I = \frac V R$ in $P = V \cdot I$, allora: $$P = \frac{V^2}R$$
Queste formule sono equivalenti e descrivono la potenza dissipata dal resistore in termini di tensione, corrente e resistenza.
### Controllo della potenza dissipata
#### Regolazione della potenza negli attuatori resistivi
Per attuatori resistivi come i riscaldatori, il controllo della potenza dissipata è essenziale per regolare la quantità di calore emesso. L'obiettivo è garantire che la potenza sia adeguata alle esigenze specifiche dell'applicazione.
La tecnica più utilizzata per gestire la potenza è la **modalità switching**, basata sull’alternanza tra stati di accensione (**on**) e spegnimento (**off**):
- **Modalità Off**: Il circuito è aperto, non scorre corrente e non viene dissipata alcuna potenza.
- **Modalità On**: Il circuito è chiuso, scorre corrente e viene dissipata potenza, generando calore.
#### Controllo meccanico del calore
Un semplice interruttore meccanico può essere utilizzato per gestire manualmente lo stato **on/off** del circuito. Questa tecnica consente di controllare:
- L'accensione o lo spegnimento dell'attuatore.
- La quantità di calore emesso, regolando la potenza complessiva dissipata.
#### Modalità Switching: on/off automatico
La modalità **switching** può essere gestita manualmente, ma anche in modo automatico tramite un sistema di controllo elettronico. Questo approccio permette di regolare la potenza modulando il rapporto tra il tempo in cui l'attuatore è acceso (**on**) e spento (**off**) all'interno di un periodo predefinito.
##### Duty Cycle e periodo
Per descrivere la frazione di tempo in cui un dispositivo è attivo rispetto al periodo totale, si utilizza il parametro chiamato **duty cycle** ($D$). Questo è definito come: $$D = \frac{T_{on}}{T_{tot}}$$Dove $T_{on}$ è il tempo in cui l'attuatore è acceso e $T_{tot}$ è il periodo totale ($T_{tot} = T_{on} + T_{off}$). 
Alcuni esempi: 
- **Duty Cycle 50%**: L'attuatore è acceso per metà del periodo e spento per l’altra metà.
- **Duty Cycle 10%**: L'attuatore è acceso solo per il 10% del periodo, mentre è spento per il restante 90%
###### Regolazione della potenza col duty cycle
La potenza media trasferita al dispositivo è direttamente proporzionale al duty cycle. Piuttosto che modificare l’ampiezza del segnale di tensione, si controlla il duty cycle per gestire la potenza dissipata. Questa tecnica è particolarmente utile in applicazioni con riscaldatori resistivi o altri attuatori resistivi.
### Esempio pratico: riscaldatore resistivo
#### Dati del problema
Un riscaldatore elettrico funzionante con un’alimentazione alternata di:
- Tensione: $250V$
- Frequenza: $50$Hz
  Produce una macchina massima di 1KW. Il riscaldatore ha un'efficienza di conversione del 100%, il che significa che $1000W$ di potenza dissipata corrispondono a $1000W$
#### Calcolo della resistenza del riscaldatore
La potenza dissipata da un riscaldatore resistivo si calcola come: $$P = \frac{V^2}R$$Dove: 
- $P$ potenza dissipata (1000W)
- $V$: tensione di alimentazione (250V)
- $R$: resistenza del riscaldatore (da calcolare). 
Sostituendo i valori: $$R = \frac{V^2} P = \frac{250^2}{1000} = 62.5\Omega$$Quindi, per generare $1000W$ di calore, il riscaldatore deve avere una resistenza pari a $62.5\Omega$
##### Controllo della potenza emette con la tensione
Una volta nota la resistenza del riscaldatore, il calore prodotto può essere controllato regolando la tensione applicata. La tensione funge da "manopola" per gestire la potenza dissipata e, quindi, la quantità di calore emesso dal dispositivo.
##### Tecnica Switching e regolazione automatica
Il controllo della potenza può essere ottimizzato applicando una forma d’onda di commutazione con frequenze elevate. L'elemento chiave è il **duty cycle**, che permette di modulare la frazione di tempo in cui il riscaldatore è acceso senza variare l'ampiezza della tensione.
Questa tecnica offre un controllo preciso ed efficiente della potenza dissipata, rendendola ideale per applicazioni in cui è necessario regolare il calore emesso da un dispositivo resistivo.
#### Partitore resistivo
Per controllare la tensione che cade su un riscaldatore resistivo, si può utilizzare un **partitore di tensione** composto da:
- Una sorgente di alimentazione ($V = 250V$, $50$Hz). 
- La resistenza del riscaldatore ($R_H = 62.5\Omega$)
- Una resistore di controllo variabile ($R_C$)
##### Principio di funzionamento
La tensione sul riscaldatore ($V_H$ ) è determinata dalla relazione: $$V_H = \frac{R_H}{R_C + R_H}\cdot V$$Variando $R_C$, è possibile modificare anche la tensione $V_H$ e, di conseguenza, la potenza dissipata dal riscaldatore, e quindi il calore prodotto. 
##### Caso $R_C = 0$
Quando $R_C = 0$, tutta la tensione di alimentazione cade sul riscaldatore: $$V_H = V = 250V$$La potenza dissipata dal riscaldatore è: $$P_H = \frac{V^2}{R_H} = \frac{250^2}{62.5} = 1000W$$In questo scenario, il riscaldatore produce 1000W di calore, corrispondenti al valore massimo calcolato in precedenza. 
##### Obiettivo: ridurre la potenza a 500W
Per ridurre la potenza dissipata a 500W, è necessario calcolare la tensione $V_H$ corrispondente: $$P_H = \frac{V_H^2}{R_H} \quad \Rightarrow \quad V_H^2 = P_H \cdot R_H$$Calcolando: $$V_H = \sqrt{P_H \cdot R_H} = \sqrt{500 \cdot 62.5} = \sqrt{31250} \approx 176.8V$$
##### Determinazione di $R_C$
###### Relazione fra $R_C$ e $V_H$
La tensione $V_H$ sul riscaldatore è data da: $$V_H = \frac{R_H}{R_C + R_H}\cdot V$$Manipolando algebricamente, otteniamo: $$R_C + R_H = \frac{R_H\cdot V}{V_H}$$$$R_C = \frac{R_H \cdot V}{V_H} - R_H$$
###### Calcolo di $R_C$
Sostituendo i valori: $$R_C = \frac{62.5 \cdot 250}{176.8}-62.5$$$$R_C = \frac{15625}{176.8}-62.5 \approx 88.3 - 62.5 =25.8\Omega$$
##### Risultati finali
1. **Tensione sul riscaldatore**: $V_H \approx 176.8V$
2. **Resistenza del resistore di controllo**: $R_C \approx 25.8\Omega$
#### Calcolo di $R_C$: resistenza di controllo varaibile
Per determinare $R_C$, partiamo dalla relazione derivata dal partitore resistivo: $$R_C = \frac{R_H \cdot V}{V_H}-R_H$$Dove:
- $R_H = 62.5 \Omega$ (resistenza del riscaldatore)
- $V = 250V$ (tensione di alimentaizone)
- $V_H = 176.8V$ (tensione necessaria per dissipare 500W)
##### Sostituzione dei valori
Inserendo i valori: $$R_C = \frac{62.5 \cdot 250}{176.8}-62.5$$Calcolando $$R_C \approx 25.88 \Omega$$
##### Interpretazione del risultato
Per ottenere una potenza dissipata di $500W$, $R_C$ deve essere pari a circa $25.9\Omega$ Questo dimostra che: 
- Con $R_C = 0$: la potenza dissipata è massima ($1000W$)
- Aumentando $R_C$: la potenza dissipata si riduce
#### Regolazione del calore emesso
La resistenza $R_C$ può essere regolata tramite: 
- **Controllo analogico**: Con un potenziometro lineare o circolare, che varia la resistenza in modo continuo tra un valore minimo e massimo.
- **Controllo discreto**: In dispositivi come le stufette elettriche, la regolazione del calore è spesso suddivisa in livelli, con $R_C$ che assume valori predefiniti per ottenere specifiche potenze dissipate
#### Conservazione della potenza e bilancio energetico
La potenza di ingresso deve sempre uguagliare la somma delle potenze dissipate nei resistori: $$P_{ingresso} = P_H + P_{R_C}$$Dove: 
- $P_H$ è la potenza dissipata dal riscaldatore (500W)
- $P_{R_C}$ è la potenza dissipata dalla resistenza di controllo $R_C$
#### Calcolo della potenza dissipata su $R_C$
La potenza dissipata su $R_C$ si calcola tramite la legge di Kirchhoff e la relazione del partitore resistivo. LA tensione su $R_C$ è: $$V_{R_C} = V - V_H$$Sostituendo: $$V_{R_C} = 250 - 176.8 = 73.2V$$
La potenza dissipata è: $$P_{R_C} = \frac{V_{R_C}^2}{R_C}$$Sostituendo i valori: $$P_{R_C} = \frac{73.2^2}{25.88} \approx 207W$$
#### Applicazioni pratiche
Il potenziometro o la resistenza variabile nel circuito consente di regolare la potenza dissipata dal riscaldatore resistivo. Questa regolazione può avvenire in modo continuo o discreto, come nei comuni elettrodomestici. L'implementazione di un partitore resistivo semplice rende il sistema efficace per il controllo del calore prodotto.
## Controllo della potenza tramite commutazione con MOSFET
### Tecnica di controllo a commutazione
A differenza del controllo tramite partitore resistivo, la tecnica di controllo a commutazione utilizza uno **switch elettronico** al posto di una resistenza variabile. Lo switch viene realizzato tipicamente con un **transistor**, spesso un MOSFET, che consente di alternare tra stati di accensione (**on**) e spegnimento (**off**) in base a un segnale di controllo.
### MOSFET: componente chiave dello switch
#### Struttura del MOSFET
Un MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor) è un dispositivo elettronico a tre terminali:
- **Gate (G)**: Terminale di controllo.
- **Source (S)**: Terminale di ingresso.
- **Drain (D)**: Terminale di uscita.
La corrente che scorre tra il drain e il source (IDSI_{DS}IDS​) è controllata dalla tensione applicata al gate ($V_G$)
#### Comportamento del MOSFET
1. **Stato Off**:  
   Quando $V_G$ è minore della tensione di soglia ($V_{th}$), non scorre corrente fra il drain e il source ($I_{DS} = 0$). Il dispositivo è equivalente a un circuito aperto. $$V_G < V_{th} \Rightarrow I_{DS} = 0$$
2. **Stato Off**:  
   Quando il $V_G$ è maggiore di $V_{th}$, il MOSFET permette il passaggio della corrente fra il drain e il source ($I_{DS} \not = 0$), comportandosi come un interruttore chiuso. $$V_G > V_{th} \Rightarrow I_{DS} \not = 0$$
## Gestione della potenza con commutazione 
### Principio di funzionamento
Il controllo della potenza avviene gestendo i tempi di accensione ($T_{on}$) e spegnimento ($T_{off}$) dello switch, determinando così la corrente media che attraversa il riscaldatore: 
- Quando lo switch è **chiuso (On)**, il circuito è percorso da corrente e il riscaldatore dissipa potenza.
- Quando lo switch è **aperto (Off)**, il circuito è interrotto, non scorre corrente, e il riscaldatore non dissipa potenza.
### Duty Cycle e controllo della potenza
Il calore prodotto dal riscaldatore dipende dal **duty cycle** ($D$), definito come: $$D = \frac{T_{on}}{T_{tot}}$$Dove $T_{tot}$ è il periodo totale ($T_{tot} = T_{on} + T_{off}$) del segnale di controllo: 
Esempi:
- **Duty Cycle 0%**: Lo switch è sempre aperto, nessuna corrente scorre nel circuito, e la potenza dissipata è $0W$
- **Duty Cycle 100%**: Lo switch è sempre chiuso, la potenza dissipata è massima.
### Esempio di applicazione
#### Condizioni del circuito
Un riscaldatore alimentato da una tensione alternata di $250V$ e con una resistenza di $62.5\Omega$ deve dissipare una potenza regolabile tramite la tecnica di commutazione. 
#### Controllo del Duty Cycle
- Se il **duty cycle è 50%**, lo switch alterna stati di accensione e spegnimento per metà del periodo. La potenza media dissipata sarà la metà della potenza massima.
- Se il **duty cycle è 25%**, il riscaldatore dissipa solo un quarto della potenza massima.
#### Requisiti di progetto
- **Velocità dello Switch**:  
    La frequenza di commutazione dello switch deve essere significativamente maggiore rispetto alla velocità di risposta termica del riscaldatore, garantendo che il riscaldatore "percepisca" solo la potenza media dissipata.
- **Segnale di Controllo**:  
    La tensione applicata al gate del MOSFET determina lo stato dello switch:
	- $V_G > V_{th}$: Switch chiuso (ON)
	- $V_G < V_{th}$: Switch aperto (OFF)
La tecnica di controllo a commutazione con MOSFET consente una regolazione efficace ed efficiente della potenza dissipata dal riscaldatore, utilizzando il **duty cycle** del segnale di controllo per determinare la potenza media trasferita. Rispetto al controllo tramite resistenza variabile, questo approccio riduce le perdite energetiche, poiché lo switch (MOSFET) dissipa potenza trascurabile nei suoi stati di funzionamento.
#### Regolazione della potenza col Duty Cycle
##### Definizione di Duty Cycle
Il **duty cycle** rappresenta la frazione di tempo in cui uno switch elettronico è in stato di accensione (**on**) rispetto al periodo totale di funzionamento. È definito matematicamente come: $$D = \frac{T_{on}}{T_{tot}}$$Dove:
- $T_{on}$ è il tempo in cui lo switch è acceso
- $T_{tot}$ è il periodo totale del segnale
##### Esempi pratici
1. **Duty Cycle 25%**
	1. $T_{on} = 25\%T_{tot}$: lo switch è acceso per un quarto dle periodo. 
	2. Il riscaldatore dissipa un quarto della potenza massima: $$P_{diss} = D \cdot P_{max} = 0.25 \cdot 1000 = 250W$$
2. **Duty Cycle 50%**
	1. $T_{on} = 50\%T_{tot}$: lo switch è acceso per metà del periodo. 
	2. Il riscaldatore dissipa metà della potenza massima: $$P_{diss} = D \cdot P_{max} = 0.50 \cdot 1000 = 500W$$
### Tecnica di controllo a commutazione
#### Principio di funzionamento
Questa tecnica consente di regolare la potenza dissipata variando il duty cycle del segnale di controllo. Non si utilizza un resistore variabile, ma si gestisce l'accensione e lo spegnimento dello switch in modo proporzionale al duty cycle.
#### Caratteristiche del segnale di controllo
Il segnale che controlla lo switch è caratterizzato da:
- **Duty Cycle**: Definisce la frazione di tempo in cui lo switch è acceso.
- **Frequenza**: Deve essere sufficientemente elevata per garantire che il riscaldatore percepisca la potenza media dissipata.
Questa tecnica è estremamente efficiente e riduce le perdite energetiche rispetto ai sistemi che utilizzano resistenze variabili.
### Applicazioni dell'elettronica di potenza
#### Cos'è l'elettronica di potenza
L’elettronica di potenza è una branca dell’elettronica che si occupa della gestione di **potenze elevate**. Include dispositivi che lavorano con:
- **Tensioni**: Dell’ordine di decine o centinaia di volt.
- **Correnti**: Dell’ordine di ampere o decine di ampere.
Esempi:
- Sistemi di alimentazione per automobili elettriche.
- Inverter per pannelli solari.
#### Differenze con elettronica a bassa potenza
L’elettronica a bassa potenza, come quella presente negli smartphone, utilizza tensioni e correnti molto basse (tipicamente pochi volt e milliampere). È progettata per dispositivi alimentati a batteria e ottimizzati per consumi energetici ridotti.
# Energy Harvesting
## Cosa è l'energy harvesting
L’**energy harvesting** è una tecnica per raccogliere energia dall’ambiente e utilizzarla per alimentare dispositivi elettronici. Fonti comuni includono:
- **Energia solare**: Ad esempio, celle solari per piccoli circuiti.
- **Energia cinetica**: Vibrazioni o movimento.
- **Energia termica**: Differenze di temperatura.
## Applicazioni dell'energy haversting
- **Sensori indossabili**: Alimentati da celle solari o altre fonti ambientali.
- **Dispositivi IoT**: Che richiedono alimentazione continua ma a basso consumo.
## Fonti di energia utilizzabili
### Energia solare
Una delle opzioni più diffuse è rappresentata dall’energia solare. Le celle fotovoltaiche convertono la luce del sole in energia elettrica, fornendo una fonte di alimentazione pulita e rinnovabile.  
Esempi pratici includono:
- Segnali stradali alimentati da celle solari.
- Dispositivi portatili con pannelli fotovoltaici integrati.
### Energia elettromagnetica
L'ambiente è ricco di radiazioni elettromagnetiche, generate da dispositivi come router Wi-Fi, antenne radio, o telefoni cellulari. Queste radiazioni possono essere catturate e convertite in energia elettrica per alimentare piccoli circuiti elettronici.ù
### Energia meccanica con materiali piezoelettrici
I materiali piezoelettrici sono una risorsa innovativa per l'energy harvesting. Questi materiali generano energia elettrica quando vengono deformati.  
Esempi di utilizzo:
- Sensori incorporati nelle scarpe per produrre energia con il movimento.
- Sistemi che sfruttano vibrazioni ambientali, come quelle dei macchinari industriali.
## Applicazioni e sviluppi futuri
L’energy harvesting è particolarmente adatto per dispositivi elettronici a basso consumo, come:
- Sensori wireless per il monitoraggio ambientale.
- Dispositivi medici indossabili.
- Sistemi IoT (Internet of Things) alimentati da fonti rinnovabili.
## Soluzioni commerciali
Negli ultimi anni, il mercato ha visto l'introduzione di soluzioni basate sull’energy harvesting.  
Un esempio è la ricarica wireless tramite induzione elettromagnetica, ampiamente utilizzata per dispositivi come smartphone e smartwatch. Questo metodo consente di trasferire energia senza fili, migliorando la praticità d'uso e riducendo la dipendenza dai cavi.
## Idea alla base dell'energy haversting
Il principio cardine è quello di **sfruttare l'energia già disponibile nell’ambiente**, anziché fare affidamento su fonti energetiche esterne o su batterie tradizionali.  
Esempi di successo includono:
- Celle solari integrate in applicazioni urbane come segnaletica stradale.
- Sensori alimentati da vibrazioni o radiazioni elettromagnetiche.