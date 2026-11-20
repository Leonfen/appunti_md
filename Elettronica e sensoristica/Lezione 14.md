# Esperimento con sensori di temperatura
Durante la lezione, abbiamo avviato un'attività pratica per testare il funzionamento dei sensori di temperatura. Ho introdotto diversi strumenti e vi ho invitato a partecipare attivamente all'esperimento. Iniziamo con un semplice sensore di temperatura a zero gradi centigradi, chiamato **bicicentro**. Questo dispositivo richiede una fornitura di tensione specifica, in questo caso di 108 V, per attivare le misurazioni. Con l'aiuto di un multimetro portatile, strumento che consente di misurare tensioni e resistenze, abbiamo collegato i terminali rosso e nero per monitorare la resistenza del sensore.
## Misurazione della resistenza
Al momento della misurazione, il multimetro ha indicato una resistenza iniziale di circa 110 ohm. Tale valore suggerisce che la temperatura ambientale è abbastanza bassa; a una temperatura maggiore, ci aspetteremmo una resistenza più elevata. Questo tipo di sensore di temperatura presenta un **Coefficiente di Temperatura Positivo** (CTP), il che significa che la resistenza aumenta all’aumentare della temperatura.
## Variazione della temperatura
Per verificare il comportamento del sensore, abbiamo tentato di riscaldarlo leggermente utilizzando il calore del corpo. Effettivamente, la resistenza è aumentata, passando a 111 ohm e oltre, stabilizzandosi infine con la riduzione del riscaldamento. Questo conferma che il sensore risponde a un incremento di temperatura aumentando la resistenza, come previsto.
### Breadbord e termistore
Oltre al bicicentro, abbiamo esplorato un secondo sensore di temperatura montato su una **breadboard**, un dispositivo usato per costruire circuiti semplici e temporanei senza saldature. Sulla breadboard è presente un **termistore** con **Coefficiente di Temperatura Negativo** (CTN), ovvero un dispositivo la cui resistenza diminuisce con l'aumento della temperatura.
### Misurazione del termistore
Per analizzare il comportamento del termistore, abbiamo collegato i terminali al multimetro e riscontrato un valore iniziale di circa $12k\Omega$, che conferma la sensibilità alle variazioni termiche tipica di questi dispositivi. Successivamente, toccando il termistore, la resistenza ha iniziato a scendere, attestandosi infine a circa $7.88k\Omega$, dimostrando così una relazione inversa fra temperatura e resistenza. 
### Costruzione di un partitore di tensione
Abbiamo quindi utilizzato il termistore come parte di un circuito con un **partitore di tensione**, collegato a una batteria da 3.2 V. In questo circuito, una resistenza $R_1$ è collegata in serie al termistore, con la tensione misurata ai capi del termistore stesso. Lo schema del circuito è rappresentato come segue: $$V_{out} = V_{in} \cdot \frac{R_{termistore}}{R_1 + R_{termistore}}$$
### Struttura della breadboard
La breadboard è progettata per agevolare la costruzione di circuiti temporanei, permettendo connessioni elettriche tra componenti posizionati su file e colonne adiacenti. I fori sulla stessa fila sono elettricamente connessi, mentre quelli su colonne diverse non lo sono, facilitando la realizzazione di configurazioni specifiche come il nostro partitore di tensione.
#### Connessione di alimentazione
Infine, abbiamo notato che le linee esterne della breadboard sono destinate all’alimentazione, permettendo una distribuzione ordinata della tensione nei circuiti. Utilizzando questa configurazione, è possibile costruire circuiti complessi in modo modulare e ordinato, ideale per i test e la prototipazione.
#### Connessione della batteria e configurazione del circuito
Iniziamo con la connessione della batteria sulla **breadboard**. Il terminale positivo della batteria è collegato a una delle colonne del circuito, mentre il terminale negativo è connesso alla colonna opposta. Su una breadboard, i collegamenti elettrici si realizzano lungo le colonne verticali, permettendo di distribuire la stessa tensione su più componenti posizionati lungo la stessa colonna.
Per la configurazione del circuito, ho posizionato il terminale positivo della batteria sulla colonna di alimentazione positiva e il terminale negativo sulla colonna di massa. Questo ci consente di misurare la tensione fornita dalla batteria, che in questo caso dovrebbe essere generata da due batterie in serie da 1.6V ciascuna, per un totale di circa 3.2V. 
#### Misurazione e verifica della tensione
Con il multimetro, abbiamo verificato che la tensione erogata dalle batterie fosse effettivamente 3.2V. Successivamente, si collega il polo positivo della batteria a una serie di resistore, ciascuno con un valore di resistenza diverso: $R_1$ da $1k\Omega$, $10k\Omega$, $100k\Omega$. In questo modo possiamo studiare il comportamento del circuito in funzione dei diversi valori di resistenza. 
#### Calcolo della tensione di uscita nel partitore di tensione
La tensione in uscita dal partitore, misurata ai capi del termistore, può essere calcolata con la seguente formula: $$V_{out} = V_{in} \cdot \frac{R_{sensore}}{R_1 + R_{sensore}}$$
In questo caso, ci aspettiamo i seguenti risultati: 
- Per $R_1 = 1k\Omega$, $V_{out}$ sarà vicino la tensione della batteria, visto che la $R_{sensore}$ è di circa $11k\Omega$, risultando così in: $$\frac{11}{12}\approx 0.92 \cdot V_{in}$$
- Per $R_1 = 10k\Omega$, $V_{out}$ sarà circa la metà di $V_{in}$, ovvero: $$\frac{10}{21}\approx 0.48 \cdot V_{in}$$
- Per $R_1 = 100k\Omega$, $V_{out}$ si avvicinerà a zero, visto che la resistenza del sensore sarà molto inferiore a $R_1$
#### Misurazione dei valori di resistenza
Abbiamo utilizzato il multimetro per verificare i valori dei resistori selezionati:
- La resistenza da $1k\Omega$ è risultata pari a circa 996$\Omega$
- La seconda resistenza ha misurato approssimativamente al suo valore, con una leggera variazione a causa della tolleranza
- La terza è stata confermata anche a tale valore, anche in questo caso con una tolleranza del 10%
#### Assemblaggio e collegamento del circuito
Per collegare il circuito, ho connesso il polo positivo della batteria a un terminale della resistenza $R_1$ e l'altro terminale della resistenza alla riga del sensore (termistore) sulla breadboard. Successivamente, ho collegato il polo negativo della batteria al terminale opposto del sensore.
Infine, per garantire che i collegamenti fossero corretti, ho utilizzato la funzione di test di continuità del multimetro, che emette un segnale sonoro in caso di cortocircuito. Ciò ha permesso di verificare che le connessioni fossero effettivamente in contatto e disposte come desiderato, assicurando la corretta continuità tra i componenti.
#### Verifica dei collegamenti nel circuito
Per assicurarmi che tutti i collegamenti nel circuito fossero corretti, ho usato il multimetro in modalità di continuità. Questo metodo ci permette di verificare se i terminali sono in contatto e collegati correttamente: il multimetro emette un segnale acustico in caso di connessione. Ho iniziato controllando i terminali delle tre resistenze, che devono essere uniti da un lato. Successivamente, ho collegato il termistore alla massa e verificato che il collegamento fosse stabile.
#### Misura della tensione con resistenze diverse
Per la prima misura, abbiamo impostato $R_1 = 1k\Omega$ e collegato i terminali del multimetro per misurare la tensione ai capi del termistore. La tensione letta è stata di 2.9V, in linea con le aspettative teoriche. Successivamente, riscaldando il termistore (ad esempio, toccandolo con le dita), abbiamo osservato una diminuzione della tensione, poiché la resistenza del termistore si riduce con l’aumento della temperatura.
##### Misura con $R_1 = 10k\Omega$ 
Successivamente, ho collegato $R_1​$ da $10 \, \text{k}\Omega$, in modo che il valore di $R_1$​ fosse simile alla resistenza del termistore. Abbiamo quindi misurato una tensione di circa $1,6 \, \text{V}$, valore atteso secondo la formula del partitore di tensione. Questo caso rappresenta un bilanciamento tra $R_1$​ e il sensore, garantendo una buona sensibilità del circuito alle variazioni di temperatura.
##### Misura con $R_1 = 100k\Omega$
Infine, abbiamo sostituito $R_1$ con una resistenza da $100k\Omega$, molto superiore alla resistenza del termistore. In questo caso, la tensione di uscita si è ridotta a $0,6 \, \text{V}$, il che conferma la teoria: con un $R_1$ molto grande, la tensione scende sensibilmente. Questo scenario riduce la sensibilità del circuito alle variazioni del termistore, ma garantisce un'alta linearità della risposta.
##### Sensibilità e linearità del partitore di tensione
Ricordiamo che per ottimizzare la sensibilità del circuito, è preferibile che $R_1$ sia uguale alla resistenza del termistore, $R_0$, così da avere la massima variazione di tensione rispetto la temperatura. Tuttavia, per ottenere una risposta lineare e minimizzare l'offset, è idelae che $R_1$ sia molto maggiore di $R_0$
## Effetti dell'autoriscaldamento
Un ulteriore aspetto da considerare nei sensori di temperatura è l’**autoriscaldamento**, che può interferire con la precisione del sensore. L'autoriscaldamento dipende dalla corrente che scorre nel circuito e dalla potenza dissipata dal resistore. La corrente in questo circuito può essere calcolata come: $$I = \frac{V_{batteria}}{R_1 + R_{sensore}}$$Dove $V_{batteria} = 3.2V$. La potenza dissipata sul resistore sarà quindi: $$P = I^2 \cdot R_{sensore} = \frac{V^2_{batteria}}{(R_1 + R_{sensore}) ^2}\cdot R_{sensore}$$Questo riscaldamento interno può alterare la misura della temperatura reale, perciò è importante controllare la corrente e minimizzare l'autoriscaldamento per ottenere letture precise.
### Riduzione dell'autoriscaldamento nel circuito
Per minimizzare il fenomeno dell’**autoriscaldamento** del sensore, è necessario ridurre la corrente che scorre nel circuito. Il caso che garantisce la corrente più bassa è quello in cui la resistenza totale è massima. In teoria, questo approccio dovrebbe ridurre al minimo l'autoriscaldamento, anche se in pratica l’effetto potrebbe essere inferiore a quanto previsto.
### Esperienza pratica di prototipazione
Abbiamo svolto una semplice esperienza di prototipazione utilizzando un circuito elementare per comprendere i principi di base del funzionamento dei sensori di temperatura. Sebbene questo esempio sia basico, permette di capire come si può progettare un circuito per raccogliere dati da un sensore. Con una breadboard, come quella utilizzata in questo esperimento, è possibile realizzare prototipi di circuiti sia in **serie** che in **parallelo**. Questo tipo di configurazione è comune quando si lavora con sensori come termistori, estensimetri, potenziometri, e così via.
### Connessione in serie e parallelo
Per realizzare una **connessione in parallelo** tra due resistenze, è sufficiente collegare entrambi i terminali delle resistenze sulla stessa riga della breadboard, assicurando che le resistenze condividano i punti di contatto. Per una **connessione in serie**, basta collegare un terminale di una resistenza con un terminale della seconda resistenza su una riga adiacente. Questa flessibilità permette di configurare facilmente diverse topologie circuitali senza dover saldare i componenti.
#### Funzionalità della breadboard come strumento di prototipazione
La breadboard è uno **strumento di prototipazione**, progettato per costruire e verificare la funzionalità dei circuiti prima della fase di saldatura. Anche se non è destinata a configurazioni permanenti, permette di testare rapidamente se un circuito risponde ai requisiti di progetto. Dopo aver verificato la funzionalità su breadboard, il circuito può essere miniaturizzato e ottimizzato, ad esempio, utilizzando software specifici per progettazione di circuiti stampati (PCB).
#### Ottimizzazione della sensibilità, offset e linearità
La scelta dei valori resistivi in un circuito con partitore di tensione comporta dei compromessi tra **sensibilità**, **offset** e **linearità**:
- **Sensibilità massima** si ottiene quando $R_1$ è simile alla resistenza del sensore $R_S$, ma ciò aumenta l'autoriscaldamento
- **Linearità massima** e **offset minimo** richiedono un $R_1$ molto superiore a $R_S$, riducendo però al sensibilità
#### Applicazioni future ed uso nel contesto clinico
Sebbene probabilmente non utilizzerete questi strumenti direttamente, potreste assistere ingegneri che, in un contesto clinico o diagnostico, monitorano le connessioni elettriche e identificano eventuali cortocircuiti o interferenze tra apparecchiature elettroniche. L'esperienza acquisita vi prepara a comprendere le basi del controllo dei collegamenti, una competenza utile nel campo delle apparecchiature mediche e nella collaborazione con esperti di elettronica.
### Riepilogo sull'interfacciamento dei sensori resistivi
Riprendiamo la lezione con un riepilogo delle basi dell'interfacciamento per sensori resistivi. Questo tipo di sensori, che può includere sensori di temperatura, luce e forza (come gli estensimetri), viene generalmente collegato in un **partitore di tensione** insieme a un resistore di valore noto. La scelta di quest'ultimo influisce direttamente sulle proprietà di risposta del sensore, determinando sensibilità e linearità della tensione di uscita.
Abbiamo descritto la tensione di uscita del partitore in funzione della tensione di alimentazione $V_B$, della reisstenza del sensore $R_S$, e della resistenza aggiuntiva $R_1$: $$V_{out} = \frac{1+x}{k+1+x}\cdot V_B$$Dove $k = \frac{R_1}{R_0}$ e $R_0$ rappresenta la resistenza del sensore a zero input (ad esempio, temperatura o forza nulla). Questo approccio consente di calcolare la **sensibilità** del partitore di tensione rispetto al parametro di ingresso $x$
### Sensibilità del partitore di tensione
La sensibilità massima si ottiene quando $R_1$ è uguale alla resistenza del sensore $R_S$, e il partitore offre la migliore risposta alle variazioni del sensore in questa configurazione: $$\text{Sensibilità} = \frac{k}{(k + 1 +x)^2}\cdot V_{B}$$Invece, per minimizzare l’**offset** (ovvero l'uscita del partitore quando $x = 0$), è necessario che $k$ sia elevato, quindi $R_1$ deve essere molto maggiore di $R_S$. In quesot modo, la tensione in uscita è ridotta, favorendo maggiore linearità a discapito della sensibilità
#### Autoriscaldamento del sensore e errore di misura
Quando si utilizzano sensori resistivi di temperatura, l’**autoriscaldamento** può causare errori di misura significativi. Questo errore, indicato come $\Delta T$, è proporzionale alla **potenza dissipata** dal sensore. L'errore si calcola come: $$\Delta T = \frac P H$$Dove $H$ è il **coefficiente di dissipazione termica** del mezzo circostante (aria, acqua, ecc.), e la potenza dissipata $P$ è data da:  $$P = R_S \cdot I^2$$La corrente $I$ nel circuito può essere espressa anche come: $$I = \frac{V_B}{R_1 + R_s}$$Percui, la potenza dissipata diventa: $$P = R_S \cdot (\frac{V_B}{R_1 + R_S})^2$$
##### Minimizzare l'errore di autoriscaldamento
Per ridurre $\Delta T$, è fondamentale diminuire la potenza dissipata. Per farlo, si calcola la derivata della potenza rispetto $R_S$ e la si pone uguale zero. Risolvendo, otteniamo che la potenza dissipata è massima quando $R_1$ è uguale a $R_S$: $$\frac{dP}{dR_S} = 0 \Rightarrow R_1 = R_S$$
Pertanto, nel caso in cui $R_1 = R_S$, sebbene ideale per massimizzare la **sensibilità** del sensore, causa anche il **massimo errore di autoriscaldamento**.
#### Compromessi nella configurazione del circuito
In sintesi, il compromesso in una configurazione del partitore di tensione è tra sensibilità e minimizzazione degli errori dovuti all'autoriscaldamento:
- **Massima sensibilità**: si ottiene quando $R_1 = R_S$, ma in questo caso si verifica anche il massimo autoriscaldamento
- **Minimo offset e massima linearità**: si ottiene quando $R_1$ è molto maggiore di $R_S$, riducendo la sensibilità ma migliorando la stabilità della lettura. 
Questo compromesso è cruciale in applicazioni sensibili, come nei sensori di temperatura, dove l'accuratezza della misura è influenzata dal riscaldamento interno del sensore.
#### Bilanciamento dei compromessi nel cirucito con resistenze in serie
In un circuito di partitore di tensione con resistenze, ogni aggiustamento tende a ottimizzare una caratteristica a scapito di un’altra. In particolare, impostando $R_1 = R_S$  otteniamo la **massima sensibilità** per il sensore, ma anche la **massima potenza dissipata**. Ricordiamo che la potenza dissipata è espressa come: $$P = R_S \cdot (\frac{V_B}{R_1 + R_S})^2$$Quando $R_1 = R_S$, possiamo semplificare in: $$P = \frac{V_B^2}{4R_S}$$Questo rappresenta il **valore massimo** di potenza dissipata, con conseguente aumento dell’autoriscaldamento. Per ridurre questa dissipazione, è necessario utilizzare resistenze $R_1$ significativamente maggiori $R_S$, riducendo però la sensibilità
#### Circuito a ponte per eliminare l'offset
Per risolvere il problema dell’offset mantenendo un’elevata linearità, possiamo adottare un **circuito a ponte**. In questo circuito, quattro resistenze formano due rami paralleli, di cui uno contiene il sensore. La tensione di uscita non è più misurata direttamente ai capi del sensore, ma come differenza di potenziale tra due nodi centrali del circuito, identificati come punti $A$ e $B$
##### Struttura del circuito a ponte
Il circuito a ponte consiste in: 
- **Ramo 1**: resistenze $R_1$ e $R_4$ in serie
- **Ramo 2**: resistenze $R_2$ e $R_S$ in serie
La tensione di uscita $V_{out}$ è calcolata come la differenza di ponteziale fra i punti A e B. $$V_{out} = V_B - V_A$$Dove $V_A$ e $V_B$ sono rispettivamente le tensioni nei nodi centrali dei rami del ponte
##### Calcolo della tensione ai nodi $A$ e $B$
La tensione in $A$ è determinata dal partitore di tensione formato da $R_1$ e $R_4$: $$V_A = \frac{R_4}{R_1 + R_4}\cdot V_{in}$$Analogamente, la tensione in $B$, ai capi di $R_S$ e $R_2$, è: $$V_B = \frac{R_S}{R_2 + R_S}\cdot V_{in}$$
#### Calcolo della tensione di uscita del ponte
La tensione di uscita a ponte è quindi: $$V_{out} = (\frac{R_S}{R_2 + R_S}-\frac{R_4}{R_1 + R_4})\cdot V_{in}$$Questa configurazione permette di ottenere una tensione di uscita che risponde alle variazioni di $R_S$, minimizzando l'offset. A differenza del partitore di tensione semplice, questo circuito garantisce una maggiore stabilità e riduce l’influenza dell’offset.
#### Linearizzazione e calcolo dell'offset
In presenza di sensori resistivi con risposta lineare, possiamo esprimere $R_S$ come:$$R_S = R_0 \cdot (1 + x)$$Dove $x$ rappresenta la variazione dell'input (come temperatura o forza). Sostituendo questa espressione nell’equazione per $V_{\text{out}}$​, otteniamo un’uscita proporzionale a $x$ e quindi alla grandezza fisica rilevata, con una risposta lineare e minima interferenza dell’offset.
Il **circuito a ponte** rappresenta dunque una soluzione efficace per ottenere un segnale di uscita stabile, riducendo il contributo di offset e massimizzando la precisione del sensore per variazioni della grandezza misurata.
##### Calcolo dell'offset nel circuito a ponte
Abbiamo visto che l’**offset** nel circuito a ponte rappresenta la tensione di uscita ($V_{out}$) quanto l'input $X$ è uguale a 0. Dalla formula generale per la tensione di uscita del circuito a ponte possiamo dire:$$V_{out} = (\frac{R_S}{R_2 + R_S}-\frac{R_4}{R_1 + R_4})\cdot V_{in}$$Per calcolare l'offset, impostiamo $X = 0$, il che implica che $R_S = R_0$ (la resistenza del sensore senza input). Quindi, l'offset $V_{out,offset}$ diventa: $$V_{out,offset} = (\frac{R_0}{R_2 + R_0}-\frac{R_4}{R_1 + R_4})\cdot V_{in}$$
##### Condizione di bilanciamento per annullare l'offset
Possiamo annullare l’offset stabilendo una **condizione di bilanciamento** per il ponte. Se impostiamo un parametro $K$ in modo tale che: $$K = \frac{R_1}{R_4} = \frac{R_2}{R_0}$$allora i due rapporti tra le resistenze saranno uguali, e l'offset si annullerà. In questo caso, la tensione di uscita $V_{out}$ sarà 0 quando $X = 0$, ovvero quando il ponte è bilanciato. 
#### Dimostrazione della condizione di bilanciamento
Per dimostrare questo risultato, esaminiamo l’equazione di $V_{out}$ e manipoliamola per verificare che, con $K = \frac{R_1}{R_4} = \frac{R_2}{R_0}$, otteniamo $V_{out} = 0$ quando $X = 0$. 
1. Riscriviamo $R_S$ in funzione di $R_0$ e $X$: $$R_S = R_0 \cdot(1+X)$$
2. Sostituiamo questa espressione in $V_{out}$: $$V_{out} = (\frac{R_0 \cdot(1+X)}{R_2 + R_0 \cdot(1+X)}-\frac{R_4}{R_1 + R_4})\cdot V_{in}$$
3. Ora, dividiamo sia numeratore che denominatore di ciascun termine per $R_0$ e $R_4$, rispettivamente, per semplificare i calcoli. 
4. Al numeratore del primo termine si ottiene $1+X$, mentre al denominatore si ottiene $K + (1+X)$, dove $K = \frac{R_2}{R_0}$. Similmente, nel secondo termine il numeratore diventa 1 e il denominatore $K + 1$
5. Sostituendo i valori, otteniamo: $$V_{out} = (\frac{1+ X}{K + 1 + X} - \frac 1 {K + 1})\cdot V_{in}$$
6. Espandendo e semplificando ulteriormente, quando $X = 0$, vediamo che i termini si annullano, confermando $V_{out} = 0$ quando la condizione di bilanciamento $\frac{R_1}{R_4} = \frac{R_2}{R_0} = K$ è soddisfatta. 
#### Vantaggi del circuito a ponte bilanciato
Grazie a questa condizione, l’offset viene eliminato automaticamente, migliorando la precisione della misura. In altre parole, rispettando il bilanciamento del ponte, otteniamo un segnale senza tensione residua in assenza di input, il che rende il circuito particolarmente adatto per misure sensibili.
#### Valutazione dei casi per la resistenza $R_1$ nel circuito
Quando $R_1$ è grande (ad esempio $R_1$ = 100 $k\Omega$), la corrente nel circuito si riduce, e, di conseguenza, diminusce anche la potenza dissipata. I casi principali da considerare per il valore di $R_1$ rispetto a $R_S$ sono: 
1. $R_1$ uguale a $R_S$: questo caso massimizza la sensibilità, ma comporta anche un aumento dell'offset e della potenza dissipata
2. $R_1$ **molto maggiore** di $R_S$: in questo caso, otteniamo la migliore linearità, il minimo offset e il minore errore da autoriscaldamento, anche se la sensibilità è ridotta. 
Il terzo caso (con $R_1 >> R_S$) è generalmente preferibile poiché, nonostante una sensibilità inferiore, si possono compensare le limitazioni di sensibilità utilizzando un amplificatore. L'amplificazione consente infatti di aumentare il segnale senza introdurre problemi di offset o errori dovuti all'autoriscaldamento.
##### Calcolo della sensibilità nel circuito a ponte
Per determinare la sensibilità del circuito a ponte, dobbiamo calcolare la derivata della funzione di trasferimento $V_{out}$ rispetto a $X$, dove $X$ rappresenta l'input (ad esempio, una variazione di temperatura o forza). La funzione di trasferimento del circuito a ponte può essere espressa come: $$V_{out} = \frac{K \cdot X}{(K + 1)(K + 1 + X)}\cdot V_{in}$$Dove $K = \frac{R_1}{R_4}  = \frac{R_2}{R_0}$
##### Derivata dalla funzione di trasferimento rispetto $X$
Per calcolare la sensibilità, prendiamo la derivata di $V_{out}$ rispetto a $X$: 
1. Definiamo $U$ e $V$ come le due parti della funzione, dove:
	1. $U = K \cdot X$, quindi la derivata $\frac{dU}{dX} = K$
	2. $V = (K + 1)(K + 1 + X)$, quindi la derivata $\frac{dV}{dX} = K + 1$
2. Applichiamo la regola del quoziente per la derivata: $$\frac{dV_{out}}{dX} = \frac{V \cdot \frac{dU}{dX}-U \cdot \frac{dV}{dX}}{V^2}$$Sostituendo i valori e semplificando, otteniamo: $$\frac{dV_{out}}{dX} = \frac{K(K + 1)(K + 1 + X)-K \cdot X \cdot (K + 1)}{((K + 1)(K + 1 + X))^ 2}\cdot V_{in}$$
Dopo ulteriori semplificazioni, possiamo esprimere la sensibilità del circuito a ponte come: $$\frac{dV_{out}}{dX} = \frac{K}{(K + 1 + X)^2}\cdot V_{in}$$Questa espressione è analoga alla sensibilità ottenuta per il partitore di tensione semplice. Pertanto, possiamo notare che sia il circuito a ponte che il partitore di tensione hanno una sensibilità definita da: $$\frac{K}{(K + 1 + X)^2}\cdot V_{in}$$
##### Condizione per la massima sensibilità
Per trovare la condizione di massima sensibilità rispetto al parametro $K$, caldoliamo la derivata dalla sensibilità rispetto $K$ e la poniamo uguale a zero, ipotizzando $X = 0$ per semplificare. In questo caso, la sensibilità si riduce a: $$\text{Sensibilità} = \frac{K}{(K + 1)^ 2}\cdot V_{in}$$Derivando questa funzione rispetto a $K$, possiamo troavre il valore ottimale di $K$ che massimizza la sensibilità per $X = 0$
#### Calcolo della sensibilità massima e offset nel circuito a ponte
Nel circuito a ponte, l’**offset** rappresenta la tensione di uscita ($V_{out}$)  quando l'input $X$ è nullo. La sensibilità del circuito può essere massimizzata ponendo il parametro $K$ uguale a $1$. Ricordiamo che: $$K = \frac{R_1}{R_4} = \frac{R_4}{R_0}$$e che la massima sensibilità si ottiene quando i rapporti tra le resistenze rispettano questa uguaglianza, ovvero quando $R_1 = R_4$ e $R_2 = R_0$. Non è necessario che tutte e quattro le resistenze siano uguali, ma solo che questi rapporti siano rispettati.
#### Sensibilità e offset nei circuiti di interfacciamento: partitore di tensione vs circuito a ponte
Per riassumere, consideriamo le differenze tra il **partitore di tensione** e il **circuito a ponte** in termini di sensibilità e offset:
1. **Partitore di Tensione**: La funzione di trasferimento per il partitore di tensione è data da: $$V_{out} = \frac{1 + X}{K + 1 + X}\cdot V_{in}$$Impostando $K = 1$ per ottenere la massima sensibilità, otteniamo: $$V_{out} = \frac{1 + X}{2 + X}\cdot V_{in}$$Questa espressione può essere approssimata come:$$V_{out}\approx \frac{V_{in}}{2} + \frac X 2 \cdot V_{in}$$In questo caso, anche con $X = 0$, si ottiene $V_{out} = \frac{V_{in}}2$, indicando un **offset pari a metà** della tensione di alimentazione $V_{in}$ 
2. **Circuito a Ponte**: La funzione di trasferimento per il circuito a ponte è data da: $$V_{out} = \frac{K \cdot X}{(K + 1)(K + 1 + X)}\cdot V_{in}$$Ponendo $K = 1$ per la massima sensibilità, otteniamo: $$V_{out} = \frac{X}{4 + X}\cdot V_{in}$$Approssimando questa espressione per valori piccoli di $X$, otteniamo: $$V_{out} \approx \frac X 4 \cdot V_{in}$$Se $X = 0$, l'uscita $V_{out}$ sarà 0, quindi **l’offset è nullo**. Questo dimostra come il circuito a ponte elimini automaticamente l’offset grazie alla configurazione bilanciata.
#### Riduzione dell'autoriscaldamento nel circuito a ponte
Nel circuito a ponte, il **self-heating** (autoriscaldamento) può essere minimizzato aumentando il valore di $R_2$​. Poiché la potenza dissipata è proporzionale alla corrente, un valore maggiore di $R_2$​ riduce la corrente nel circuito e quindi la potenza dissipata sul sensore. Questo implica anche che $R_1$​ debba essere sufficientemente grande rispetto a $R_4$ per mantenere l’equilibrio tra i rami del ponte.
#### Vantaggi del circuito a ponte
Il circuito a ponte offre diversi vantaggi rispetto al semplice partitore di tensione:
- **Offset Nullo**: Elimina automaticamente l’offset, offrendo un’uscita pari a zero quando l’input è nullo.
- **Massima Sensibilità**: La sensibilità è massima quando $K = 1$, ovvero quando i rapporti tra le resistenze nei rami del ponte sono uguali.
- **Gestione dell'Autoriscaldamento**: Con resistenze adeguate, è possibile ridurre il self-heating, migliorando l'affidabilità delle misure di temperatura o altre variabili.
Questa configurazione rende il circuito a ponte particolarmente utile per applicazioni di misura sensibili e accurate.
#### Ottimizzazione della linearità nel circuito a ponte
Nel circuito a ponte, per massimizzare la **linearità** è necessario rendere il parametro $K$ molto grande. Così facendo, il termine $X$ nella funzione di trasferimento diventa trascurabile rispetto $K$, riducendo così gli effetti non lineari. Questo compromesso, tuttavia, riduce la **sensibilità** del circuito, ma è possibile compensare tale limitazione con un amplificatore a valle. 
Ad esempio, se $K$ fosse uguale a 100, il termine dominante al denominatore sarebbe $K^2 \approx 10^4$, mentre il termine lineare contenente $X$ sarebbe molto inferiore e quindi trascurabile. Pertanto, la funzione diventa anche più lineare, ma con minore sensibilità.
#### Uso dell'amplificatore per migliorare la sensibilità. 
La sensibilità del sensore può essere migliorata utilizzando un **amplificatore** collegato al circuito a ponte. L'amplificatore permette di:
1. **Incrementare la sensibilità** amplificando il segnale d’uscita del ponte.
2. **Portare la tensione di uscita a un livello compatibile** con i blocchi successivi, come un convertitore analogico-digitale (ADC).
L’amplificatore viene solitamente rappresentato con un triangolo, con due terminali di ingresso (positivo e negativo) e un terminale di uscita. La tensione di uscita dell’amplificatore ($V_{out}$) è: $$V_{out} = G \cdot V_{in}$$Dove $G$ è il **guadagno** dell'amplificatore, che può essere maggiore di 1 per amplificare, o minore di 1 per attenuare il segnale. 
#### Connessione dell'amplificatore al circuito a ponte
Per collegare l'amplificatore al circuito a ponte: 
1. Si collega il segnale $V_{out}$ del ponte all'ingresso dell'amplificaotre. 
2. In uscita dall'amplificatore si ottiene una tensione amplificata, pari a $G \cdot V_{out}$
Se, ad esempio, $V_{out}$ dal ponte è $\frac X 4 \cdot V_{in}$, l'amplificatore restituirà $G \cdot \frac X 4 \cdot V_{in}$ aumentando la sensibilità del circuito. 
#### Caratteristiche degli amplificatori e funzione di filtro
Gli amplificatori non solo aumentano la sensibilità del segnale, ma possono anche attenuarlo selettivamente, agendo da **filtri attivi**:
- **Filtraggio**: Alcuni amplificatori attenuano o amplificano solo determinate frequenze, permettendo di eliminare i segnali indesiderati.
- **Risposta in frequenza**: Il guadagno di un amplificatore varia con la frequenza del segnale. Questo consente di amplificare selettivamente le frequenze desiderate, attenuando quelle indesiderate.
Ad esempio, un amplificatore configurato per segnali ECG può amplificare solo le frequenze tipiche del segnale cardiaco, riducendo i rumori provenienti da altre frequenze. Così, l’amplificatore non solo amplifica il segnale, ma anche filtra le interferenze, migliorando la precisione del sistema.
## Introduzione ai filtri passivi
In aggiunta ai filtri attivi, studierete anche i **filtri passivi**, che vengono realizzati con combinazioni opportune di **resistori, induttori e condensatori**. Questi filtri sono spesso usati per modellare la risposta del circuito senza bisogno di alimentazione attiva. Il loro scopo, all'interno di un sistema di condizionamento del segnale, è simile a quello dei filtri attivi: **amplificare il segnale utile** e **attenuare i rumori o le interferenze**.
### Funzione del circuito di condizionamento
L'obiettivo principale del **blocco di condizionamento** è garantire che il segnale di interesse venga amplificato, mentre tutte le componenti indesiderate (disturbi e rumori) vengano attenuate. Questo risultato viene raggiunto tramite una combinazione di operazioni di **filtraggio** e **amplificazione**, per isolare le informazioni rilevanti da possibili fonti di interferenza.
### Risposta in frequenza e filtraggio
È probabile che il concetto di **risposta in frequenza** e l'analisi nel **dominio delle frequenze** vi sia stato o vi sarà introdotto da un collega. L'analisi della risposta in frequenza è fondamentale per comprendere come filtri e amplificatori rispondano a diverse frequenze, attenuando quelle non desiderate e preservando quelle del segnale di interesse.
