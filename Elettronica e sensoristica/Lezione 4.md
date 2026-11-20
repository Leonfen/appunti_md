# Sistema internazionale e la grandezza elettriche
Prima di entrare nel dettaglio delle grandezze elettriche è fondamentale descrivere anche il sistema internazionale. Lo scopo è quello di misurare quantità fisiche e poterle anche comunicare in modo chiaro fra persone di diverse nazioni. Questo richiede anche l'adozione di standard condivisi, un linguaggio universale, affinchè chiunque possa comprendere le grandezze che si stanno analizzando. 
Nel sistema internazionale si trovano diverse grandezze fondamentali legate all'elettronica, come la capacità, indicata anche col simbolo di "C" e misurata in Farad (F). La carica elettrica si rappresenta con "Q", mentre la corrente elettrica è indicata con "I". Abbiamo poi la tensione (simbolizzata con "V) o "E", misurata in Volt (V), e la frequenza, che si misura invece in Hertz (Hz). Altre grandezze includono invece l'induttanza, espressa in Henry (H), il tempo misurato in secondi (s), la potenza di Watt (W), la resistenza in Ohm ($\Omega$), e, infine, la temperatura espressa in Kelvin (K). 
## L'uso di Prefix internazionali
In elettronica, ci si trova spesso a lavorare con quantità anche molto grandi o molto piccole. Per esempio, potremmo dover gestire correnti di un milione di Ampere. invece di scrivere quindi un numero così grande, possiamo anche utilizzare i prefissi del SI, come "Mega" (M), per semplificare la notazione. Quindi, un milione di Ampere diventa un Megaampere (MA). Allo stesso modo, per valori nche piccoli come 0.001 Ampere, possiamo usare "milli" (m) e scrivere quindi milliampere (mA). Questo metodo rende più agevole la lettura e comprensione delle grandezze in gioco. 
## La carica elettrica
La prima grandezza elettrica da analizzare è la carica elettrica. Questa rappresenta anche una proprietà fondamentale della materia, legata alle particelle che compongono gli atomi, come elettroni, protoni e neutroni. Gli elettroni sono particelle cariche negativamente, con una carica elementare di -1.602 x $10^{-19}$ Coulomb (C). I protoni, al contrario, hanno una carica positiva dello stesso modulo, ma di segno opposto. 
Negli atomi, il numero di protoni e di elettroni è uguale, rendendo così l'atomo elettricamente neutro. In natura, si trovano solo multipli interi della carica elementare, il che significa che, se si vuole sapere quante particelle sono contenute in un Coulomb, basta dividere un Coulomb per la carica elementare, ottenendo così un numero molto grande, di circa 6.24 x $10^{18}$ particelle
### Conservazione della carica
Un principio fondamentale legato alla carica è la legge di conservazione della carica, che afferma che la carica elettrica non può nè essere creata, nè distrutta, ma solo trasferita da un corpo all'altro. Questo significa che, in un sistema isolato, la quantità totale di carica rimane costante. Tuttavia, è possibile che la carica si distribuisca diversamente all'interno del sistema. 
Il movimento delle cariche in un circuito è ciò che si chiama "corrente elettrica". La corrente rappresenta anche il flusso di cariche attraverso un conduttore in un determinato invervallo di tempo. Matematicamente, la corrente è definita come la derivata della carica rispetto al tempo: $I = \frac{dq}{dt}$. Questo ci permette anche di calcolare quante cariche si spostano in un determinato lasso di tempo. 
#### La corrente elettrica
La corrente elettrica può essere interpretata come il movimento di energia all'interno di un circuito. Se si immagina un filo conduttore, in cui la carica cambia nel tempo secondo la relazione $Q(t) = 10t$ Coulomb, la corrente sarà la derivata di questa quantità, risultando anche in $I = 10A$. Ciò significa che stiamo trasferendo cariche a una velocità di 10 Ampere. 
### Calcolo della carica trasferita
Quando si vuole determinare quante cariche siano state trasferite nel tempo, possiamo calcolarlo utilizzando l'integrale della corrente rispetto al tempo. Partendo dalla formula iniziale della corrente, possiamo integrarla fra due istanti di tempo, ad esempio $T_0$ e $T_1$, per ottenere la quantità totale di carica trasferita fra questi due momenti. Questo ci permette anche di capire quanta energia elettrica è stata spostata da un punto all'altro all'interno di un circuito. 
### Ruolo della corrente nel trasporto di energia
E' importante comprendere che la corrente elettrica, essendo un flusso di cariche, ha lo scopo principale di trasportare energia. Per esempio, in un sistema come quello di una batteria, la corrente trasferisce l'energia della batteria stessa verso i vari componenti del circuito. Esistono quindi due tipi di corrente: la corrente continua (o stazionaria), che rimane costante nel tempo, e la corrente alternata, che varia sia in intensità che direzione. Quest'ultima può invertire anche la sua direzione più volte in un determinato intervallo di tempo. 
#### Corrente positiva e negativa
Per convenzione, si considera "corrente positiva" il flusso di cariche positive, ma in realtà, il movimento effettivo di cariche in un circuito è dovuto agli elettroni, che hanno carica negativa. Tuttavia, la convenzione stabilisce il flusso di cariche positive è opposto al flusso di elettroni. Quindi, anche se fisicamente si spostano gli elettroni, consideriamo il flusso positivo come quello di cariche positive che si muovono nel senso opposto a quello degli elettroni. 
### Differenza di potenziale e lavoro elettrico
Altro concetto cruciale è la differenza di potenziale (o tensione), che rappresenta l'energia per unità di carica. Questa può anche essere definita matematicamente come la derivata dell'energia rispetto la carica, ed è ciò che permette di spostare le cariche da un punto all'altro all'interno di un circuito. Se, ad esempio, vogliamo spostare una carica da un punto A a un punto B, la differenza di potenziale fra A e B è ciò che fornisce l'energia necessaria a compiere questo spostamento. Il lavoro svolto dal campo elettrico per spostare queste cariche può essere descritto come integrale del campo elettrico fra i due punti. 
### Generatore di tensione: batteria ed altri esempi
Un generatore di tensione, come una batteria, svolge questo lavoro. Applicando allora una differenza di ptoenziale ai suoi terminali, la bateria genera un campo elettrico che sposta le cariche attraverso il circuito. La batteria presenta un polo positivo (con potenziale più alto) e un polo negativo (con potenziale più basso), e gli elettroni si muovono dal polo negativo verso quello positivo. Tuttavia, per convenzione, consideriamo il flusso positivo come movimento opposto, ossia dal polo positivo verso quello negativo. 
#### Analogia idraulica per capire il circuito elettrico
Per facilitare la comprensione del ruolo della differenza di potenziale e della corrente in un circuito, spesso si ricorre all'**analogia idraulica**. Possiamo immaginare la corrente elettrica come il flusso d’acqua all’interno di un tubo. In questo contesto, la pompa dell'acqua rappresenta la batteria o il generatore di tensione, mentre il tubo rappresenta il conduttore attraverso cui fluisce la corrente. Se il tubo ha una sezione ristretta in qualche punto, per mantenere lo stesso flusso d’acqua, è necessaria una maggiore differenza di pressione. Allo stesso modo, in un circuito elettrico, una resistenza maggiore richiede una differenza di potenziale maggiore per mantenere costante il flusso di corrente.
#### Differenza di potenziale e circuiti
La differenza di potenziale, in un circuito elettrico, può anche essere paragonata alla differenza di pressione in un tubo con una sezione ridotta e una sezione normale. Questa differenza permette anche il passaggio della corrente attraverso il carico, come una resistenza, che richiede così una differenza di potenziale per spingere gli elettroni da un punto all'altro. In altre parole, affinchè una corrente possa fluire correttamente, è necessaria anche una differenza di potenziale che fornisca l'energia per il movimento delle cariche. 
#### Convenzione per la differenza di potenziale
Per convenzione, possiamo scrivere la differenza di potenziale fra due punti, ad esempio fra A e B, come $V_{AB}$. Se $V_A$ è maggiore di $V_B$, la differenza sarà positiva. Per esempio, se $V_A$ è 9 volt più alta di $V_B$, allora $V_{AB} = 9V$. D'altra parte, la differenza $V_{BA}$ sarebbe negativa, cioè $V_{BA} = -9V$, poichè $V_B$ è inferiore a $V_A$. 
Quindi, quello che conta non è il valore assoluto dei potenziali di A e B, ma la differenza fra essi. 
#### Riferimento di massa nei circuiti
In un circuito elettrico, i potenziali devono essere sempre misurati rispetto ad un riferimento comune. Questo riferimento, spesso chiamato "massa" o "terra", viene convezionalmente considerato a 0 V. Tutti i potenziali vengono definiti rispetto a questo punto di riferimento. Ad esempio, se diciamo che $V_A = 9V$, intendiamo che il potenziale del punto A è di 9 volt rispetto la massa. Allo stesso modo, possiamo anche definire la differenza di potenziale fra due punti come $V_A - V_B$, che rappresenta il potenziale relativo fra A e B. 
### Rappresentazione dei potenziali nei circuiti
Quando si rappresentano graficamente i potenziali nei circuiti, si possono usare due modalità. La prima consiste nell'indicare direttamente la differenza di potenziale fra due punti, con una freccia che punta dal punto a potenziale maggiore a quello a potenziale minore. Ad esempio, se la freccia punta da A a B, significa che $V_A > V_B$ . La seconda modalità prevede di indicare semplicemente il potenziale di un punto rispetto la massa, con $V_A$ o $V_B$, e in questo caso il riferimento è sempre implicito rispetto al potenziale di massa. 
#### Esempio pratico: potenziale e corrente
Per chiarire meglio il concetto di potenziale e corrente, consideriamo un esempio pratico. Immaginiamo di avere una lampadina attraverso la quale scorre corrente per due secondi. Durante questo periodo, la lampadina eroga 2,3 kilojoule di energia, che potrebbe essere sotto forma di calore o luce. La domanda che ci poniamo è: quanta tensione è necessaria affinché questa corrente possa scorrere attraverso la lampadina?
Per risolvere il problema, possiamo usare la relazione tra energia, potenza e tensione. Poiché sappiamo quanta energia è stata trasferita in un determinato intervallo di tempo, possiamo determinare la tensione richiesta per sostenere questo flusso di corrente attraverso il circuito.
### Energia trasferita e calcolo della carica
La corrente è il mezzo attraverso il quale l'energia viene trasferita all'interno di un circuito, come nel caso di una batteria che alimenta un dispositivo. Per calcolare quanta carica è stata trasferita dalla batteria a un dispositivo, possiamo utilizzare anche l'integrale della corrente rispetto al tempo. Ad esempio, integrando la corrente fra $t_0 = 0$ secondi e $t_1 = 2$ secondi, possiamo determinare la carica totale trasferita.
Si immagini che la corrente sia costante a 10 ampere in questo intervallo di tempo. L'integrale della corrente fornisce il risultato di $10 × (2 - 0) = 20$ Coulomb. Pertanto, in due secondi, la batteria ha trasferito 20 Coulomb di carica. 
#### Relazione fra energia, carica e tensione
La tensione è definita come la quantità di energia per unità di carica, misurata anche in joule per Coulomb (J/C). Se conosciamo l'energia trasferita dalla batteria, possiamo anche calcolare la tensione necessaria. Ad esempio, se la batteria ha trasferito 2.3kJ di energia, psosiamo calcolare la tensione dividendo questa energia per la carica totale trasferita: $$V = \frac{2300J}{20C} = 115V$$
Questo significa che, affinchè la lampadina funzioni, è necessaria una tensione di 115V. 
#### Dissipazione di energia
Quando la corrente passa attraverso un circuito, l'energia trasferita può anche essere dissipata in vari modi. Parte dell'energia viene trasformata in calore, riscaldando il componente, mentre un'altra parte può essere convertita in luce, come nel caso di una lampadina. La quantità di energia dissipata dipende dalle caratteristiche del circuito e dal dispositivo alimentato. 
#### La potenza: energia nel tempo
La potenza rappresenta la velocità con cui l'energia viene trasferita o consumata in un circuito, ed è definita come il rapporto fra l'energia e il tempo. In pratica, la potenza indica quanto velocemente un dispositivo assorbe o utilizza l'energia fornita dalla batteria. La potenza si misura in watt (W), che corrisponde a joule al secondo (J/s). 
Ad esempio, un dispositivo che consuma molta energia in breve tempo avrà bisogno anche di una potenza maggiore. Al contrario, un dispositivo che richiede meno energia nel tempo assorbirà una potenza inferiore. Quindi, il consumo di potenza varia a seconda dell'intensità delle applicazioni: dispositivi che richiedono operazioni più "pesanti" avranno bisogno di più potenza. 
#### Relazione fra potenza, tensione e corrente
La potenza può essere espressa in vari modi. Una delle formule principali è:
$$P = V × I$$
Dove P è la potenza, V è la tensione e I è la vorrente. Questa relazione è fondamentale anche per comprendere come l'energia, la tensione e la corrente interagiscono all'interno di un circuito. 
Altro modo di esprimere la potenza è attraverso la derivata dell'energia rispetto al tempo, il che ci da' una misura della quantità di energia trasferita in un determinato intervallo di tempo. 
#### Conservazione dell'energia nei circuiti
Il principio di conservazione dell'energia afferma che, in un circuito chiuso, la somma delle potenze erogate e quelle assorbite debba essere uguale a zero. Questo significa che l'energia totale fornita dai generatori, come le batterie o altri dispositivi, deve essere pari all'energia assorbita dai carichi, come resistenze o lampadine. In altre parole, l'energia non può essere creata o distrutta, ma solo traferita o trasforamta. 
#### Connessioni nei circuiti: utilizzatore e generatore
Quando si analizzano i circuiti elettrici, è importante distinguere fra due tipi di connessioni: la connessione dell'utilizzatore e la connessione del generatore. La connesione dell'utilizzatore si riferisce alla situazione in cui la corrente entra nel terminale positivo di un dispositivo, come una resistenza o una lampadina. In questo caso, il dispositivo sta assorbendo energia. 
D'altra parte, la connessione del generatore si verifica quando la corrente esce dal terminale positivo, indicando che l'elemento sta erogando energia al circuito, come avviene con una batteria. In ogni caso, la somma delle potenze erogate ed assorbite nel circuito deve rispettare il principio di conservazione dell'energia. 
#### Differenza di potenziale e potenza dei circuiti
Nel contesto di un circuito elettrico, la differenza di potenziale è un concetto chiave per comprendere appieno il movimento delle cariche e l'energia che ne circola. Quando una corrente entra in un punto a potenziale maggiore, la potenza viene considerata positiva. Qeusto avviene perchè la potenza è il prodotto fra la tensione e la corrente, e, in questa configurazione, la potenza è erogata dal generatore verso il carico. 
Al contrario, se la corrente entra in un punto a potenziale minore, la potenza sarà negativa, indicando invece che l'energia viene assorbita. In questi casi, possiamo scrivere la potenza come: $P = -V × I$, con il segno negativo che riflette l'assorbimento di energia da parte del carico
#### La potenza nei generatori ed utilizzatori
Quando si tratta di un **generatore** (come una batteria), la corrente entra dal terminale negativo e la potenza viene erogata, quindi positiva. Se, invece, la corrente entra dal terminale positivo, la potenza risulta negativa, indicando che l'energia viene assorbita. Questa distinzione è fondamentale per determinare se un dispositivo sta erogando o assorbendo energia.
In un **utilizzatore** (come una resistenza), si considera positiva la corrente che entra nel terminale a potenziale maggiore. Questo indica che il dispositivo sta assorbendo potenza. Nel caso opposto, se la corrente entra nel terminale a potenziale minore, l'utilizzatore non sta funzionando correttamente, poiché dovrebbe sempre assorbire potenza.
### Resistenze ed erogazione di potenza
Le resistenze, come altri dispositivi passivi, non possono erogare potenza. Possono solo dissiparla, ad esempio sotto forma di calore, come accade anche in una lampadina. Al contrario, i generatori di tensione e corrente, come le batterie, possono fornire anche potenza ai circuiti. Questa differenza è quindi cruciale per capire il ruolo di ciascun componente all'interno di un circuito. 
#### Energia e potenza
L'energia rappresenta la capacità di un sistema di compiere lavoro, ed è strettamente legata alla potenza. La potenza, misurata in Watt (W) è la quantità di energia trasferita o consumata per unità di tempo. Un watt corrisponde infatiti a un joule per secondo, ed esprime anche la velocità con cui l'energia viene erogata o assorbita. 
Ad esempio, se un dispositivo consuma 1kW di potenza per un'ora, l'energia totale consumata sarà di 1kWh. Questa unità di misura è comunemente utilizzata per indicare il consumo energetico degli elettrodomestici.
Se lo stesso dispositivo consuma 1kW per due ore, allora l'energia consumata sarà di 2kWh. 
#### Applicazioni pratiche
Nel caso degli elettrodomestici, come un forno o una lavatrice, il consumo di energia dipende dalla potenza assorbita e dal tempo di utilizzo. Un dispositivo che consuma 1kW di potenza per un'ora consuma la stessa quantità di energia di un altro, che consuma invece 0.5kW per due ore. Questo esempio dimostra come l'energia totale consumata dipenda sia dalla potenza istantanea che dalla durata di utilizzo. 
#### Costo dell'energia e risparmio
Dal punto di vista dei costi, se un elettrodomestico consuma meno potenza ma impiega più tempo per svolgere lo stesso lavoro, il costo finale dell'energia sarà lo stesso. Questo accade perché il consumo energetico totale dipende dalla quantità di energia utilizzata, non dalla velocità con cui viene consumata.
### Esempio di consumo energetico domestico
In casa, vi sono molti dispositivi che consumano energia elettrica. alcuni fra i principali sono elettrodomestici come lavatrici, forni, televisori e computer. Questi dispositivi spesso rappresentano una parte significativa del consumo totale di energia domestica. Ad esempio, si immagini di avere vari apparecchi con potene diverse: un forno che consuma 205w, un computer che consuma 60w, una lampadina da 45w e un altro dispositivo da 30w. Se vogliamo calcolare il consumo di un ulteriore dispositivo, possiamo utilizzare il principio di conservazione d'energia. 
#### Calcolo della potenza assorbita
Per calcolare la potenza assorbita da un dispositivo non noto, possiamo applicare la legge di conservazione dell'energia. Supponiamo che la somma delle potenze assorbite dai vari dispositivi sia uguale alla potenza erogata dal generatore. In questo caso, possiamo scrivere l'equazione: $$P_{totale} = P_1 + P_2 + P_3 + P_4 + P_5$$
Dove $P_{totale} = -205W$, che rappresenta la potenza erogata, e $P_1$, $P_2$, $P_4$, $P_5$ sono rispettivamente, 60 W, 45W, 30W e $P_3$ è la potenza da determinare. Utilizzando la somma, otteniamo: $$-205 = 60 + 45 + 30 + P_3$$Da qui, risolviamo per $P_3$, che risulta: $$P_3 = -205 - (60 + 45 + 30) = - 205 - 135 = - 70W$$Questo significa che l'ultimo dispositivo assorbe 70W di potenza. 
#### Importanza delle componenti elettriche
Le componenti elettriche, come le resistenze, i generatori di tensione e corrente, sono fondamentali per il funzionamento dei circuiti. Le componenti possono essere classificate in **passive** e **attive**. Le componenti passive, come le resistenze, possono solo **assorbire potenza**, dissipandola sotto forma di calore. Le componenti attive, come i generatori, possono **erogare potenza** al circuito, fornendo l'energia necessaria al funzionamento degli altri dispositivi.
#### Funzionamento del generatore di tensione
Un generatore di tensione ha il compito di creare una differenza di potenziale fra due punti di un circuito, permettendo così il flusso di corrente. Questa differenza di potenziale viene anche misurata in volt (V) ed è ciò che permette il trasferimento di energia elettrica attraverso il circuito. Per esempio, se abbiamo una batteria con una tensione di 5 V, significa che vi è una differenza di potenziale di 5V fra i suoi terminali. 
Il terminale con potenziale maggiore, indicato con il simbolo più, genera un campo elettrico che spinge le cariche (elettroni) verso il terminale con potenziale minore. Questo flusso di cariche costituisce la corrente elettrica, che permette il trasferimento di energia da un punto all'altro del circuito. 
#### Energia e conversazione della potenza
In ogni circuito elettrico, la **somma delle potenze** deve essere uguale a zero, secondo il principio di conservazione dell'energia. Ciò significa che l'energia erogata dai generatori deve essere pari all'energia assorbita dai carichi, come le resistenze o altri dispositivi. In pratica, i generatori forniscono l'energia necessaria per far funzionare i dispositivi, e questa energia viene dissipata o utilizzata nel circuito.
#### Misura della potenza ed energia nel tempo
La potenza si misura in **watt** (W), che corrisponde a joule per secondo (J/s). L'energia consumata da un dispositivo può essere calcolata moltiplicando la potenza per il tempo di utilizzo. Ad esempio, un dispositivo che consuma 1 kilowatt (kW) per un'ora consuma 1 kilowattora (kWh) di energia. Questo è l'unità di misura comune per il consumo energetico degli elettrodomestici.
Inoltre, se un dispositivo consuma 1 kilowatt di potenza per due ore, l'energia totale consumata sarà di 2 kilowattora (kWh). La conoscenza di questi principi è essenziale per comprendere il funzionamento dei dispositivi domestici e per ottimizzare il consumo energetico.
### Differenza di potenziale e generazione di corrente
Quando si parla di potenziale elettrico, dobbiamo sempre considerare la differenza di potenziale fra due punti, ma il potenziale assoluto. Questo significa che, senza un riferimento, come ad esempio il valore zero (la massa), non è possibile definire un potenziale assoluto, ma solo la differenza fra due punti di un circuito. 
Un generatore di tensione crea un **campo elettrico** che sposta le cariche all'interno del circuito, permettendo il flusso di corrente. La differenza di potenziale, che si misura in **volt**, rappresenta l’energia necessaria per spostare una carica tra due punti del circuito. Ad esempio, se il generatore impone una differenza di potenziale di 1 volt, significa che si sta fornendo una quantità di energia pari a 1 joule per ogni Coulomb di carica spostata.
#### Generatori di tensione e corrente: indipendenti e dipendenti
Esistono due tipi princiapli di generatori elettrici
1. Generatore di tensione indipendente: questo tipo di generatore impone una tensione fissa fra due punti del circuito, indipendentemente dalla corrente che scorre nel circuito. Per esempio, se un generatore fissa una tensione di 10 volt fra due punti $A$ e $B$, continuerà a mantenere questa tensione cosatnte, anche se la corrente del circuito cambia. Il generatore fornirà tutta la corrente necessaria per mantenere questa tensione. 
2. Generatore di corrente indipendente: questo egneratore, invece, fissa una corrente costante nel circuito, indipendentemente dalla tensione che si sviluppa ai suoi capi. Ciò significa che il generatore eroga una corrente fissa, anche se la tensione ai suoi terminali varia in base alle condizioni del circuito. 
### Generatori ideali vs generatori reali
Nella teoria dei circuiti, i generatori sono spesso rappresentati come **ideali**, ovvero in grado di mantenere la loro tensione o corrente fissa, indipendentemente dalle condizioni esterne. Tuttavia, nella realtà, i generatori non sono perfetti e presentano **effetti parassiti**.
- **Generatore di tensione reale**: Nella pratica, un generatore di tensione reale non riesce a mantenere una tensione fissa indipendentemente dalla corrente. All'aumentare della corrente erogata, infatti, si verifica una perdita di tensione a causa della resistenza interna del generatore. Per modellare questo comportamento, i generatori reali sono rappresentati da un simbolo che include una resistenza interna, indicando che la tensione erogata dipende dalla corrente assorbita.
- **Generatore di corrente reale**: Allo stesso modo, un generatore di corrente reale non riesce a mantenere una corrente costante indipendentemente dalla tensione ai suoi capi. Quando la tensione aumenta, anche la corrente tende a variare. Anche in questo caso, per rappresentare un generatore di corrente reale, si usa un simbolo che indica una dipendenza tra la corrente erogata e la tensione applicata.
#### Funzionamento di nu generatore ideale
Nel contesto di un generatore ideale di tensione, il generatore eroga qualsiasi corrente sia necessaria per mantenere una tensione fissa fra i suoi terminali. Questo significa che, indipendentemente dal carico collegato, il generatore continua a fornire la tensione nominale. Analogamente, un generatore ideale di corrente è in grado di fornire una corrente costante, indipendnetemente della tensione ai suoi capi. 
Tuttavia, come detto, nella realtà vi sono delle limitazioni. I generatori reali non possono mantenere una tensione o corrente perfettamente costante in ogni condizione, a causa anche delle perdite interne e delle caratteristiche fisiche dei materiali
#### Modellazione dei generatori reali
Per tenere conto delle limitazioni dei generatori reali, si utilizzano modelli che includono elementi come la **resistenza interna**. Nei **generatori di tensione**, la tensione erogata diminuisce con l'aumentare della corrente assorbita, mentre nei **generatori di corrente**, la corrente erogata varia in base alla tensione applicata. Questi modelli più complessi permettono di descrivere meglio il comportamento reale dei generatori nei circuiti.
#### Generatori di tensione e corrente: dipendenti e indipendenti
Nel mondo dell'elettronica, i generatori di tensione e generatori di corrente si dividono in due categorie principali: indipendenti e dipendenti. Quelli indipendenti fissano un valore di tensione o corrente fra due punti in un circuito, mantenendolo costante indipendentemente dalle altre condizioni del circuito. 
Al contrario, i generatori dipendenti sono controllati da altre grandezze pesanti nel circuito. Ad esempio, la tensione o la corrente erogata dal generatore dipendente può variare anche in funzione di un'altra tensione o corrente presente nell'altro ramo del circuito. 
Questo significa che la grandezza erogata dal generatore dipendente è influenzata dalle condizioni del circuito, e non è un valore fisso. 
#### Esempio di generatore dipendente
Un esempio di **generatore dipendente di tensione** potrebbe essere un generatore la cui tensione erogata tra due punti $A$ e $B$ dipende dalla tensione presente nell'altro ramo del circuito. In questo caso, il generatore eroga una tensione proporzionale alla tensione di riferimento, determinato da un altro componente del circuito. 
Allo stesso modo, un **generatore dipendente di corrente** potrebbe erogare una corrente proporzionale a una corrente rilevata in un altro ramo del circuito. Questi generatori sono detti anche **generatori controllati**, poiché la grandezza che erogano è determinata dal valore di una variabile esterna al generatore stesso.
### Tipologie di generatori dipendenti
Esistono quattro tipi principali di generatori dipendenti:
1. **Generatore di tensione controllato in tensione (VCCS)**: La tensione erogata dipende da una tensione in un'altra parte del circuito.
2. **Generatore di corrente controllato in corrente (CCCS)**: La corrente erogata dipende dalla corrente in un altro ramo del circuito.
3. **Generatore di tensione controllato in corrente (VCCS)**: La tensione erogata dipende da una corrente in un altro punto del circuito.
4. **Generatore di corrente controllato in tensione (CCVS)**: La corrente erogata dipende da una tensione presente in un'altra parte del circuito.
#### Calcolo della corrente in un generatore dipendente
Supponiamo di voler calcolare la corrente che scorre in un ramo del circuito che include anche un generatore di corrente dipendente. Si immagini che il generatore eroghi una corrente $I$ proporzionale a un'altra corrente $I_{ref}$ nel circuito, con un fattore di proporzionalità $\alpha$. La corrente erogata dal generatore sarà quindi $$I = \alpha ⋅ I_{ref}$$Se conosciamo $I_{ref}$, possiamo facilmente calcolare la corrente erogata dal generatore dipendente. 
#### Esempio di potenza di un generatore dipendente
Consideriamo un circuito in cui abbiamo diversi elementi $P_1, P_2, P_3, P_4$ e vogliamo calcolare la potenza assorbita o erogata da ciascuno di questi elementi. Supponiamo inoltre che la corrente che soccre in un ramo sia fissata dal generatore dipendente e sia pari a 5A. 
- Se la tensione ai capi di P1 è di 20V, la potenza erogata dal generatore sarà:$$P_1 = 20 × 5A = 100W$$
- La potenza assorbita da $P_2$, ocn una tensione di 12V, sarà: $$P_2 = 12V × 5A = 60W$$
#### Convenzione sulla potenza: positiva o negativa
Nel caso del **generatore dipendente**, la **potenza** può essere **positiva** o **negativa**, a seconda che l'elemento stia erogando o assorbendo energia. Se la corrente entra nel **polo positivo** dell'elemento, si dice che l'elemento sta **assorbendo potenza** (positiva). Se la corrente entra nel **polo negativo**, l'elemento sta **erogando potenza** (negativa).
Ad esempio, se la corrente entra nel polo positivo di $P_2$, la potenza sarà positiva, indicando anche che l'elemento sta assorbendo l'energia. Se invece la corrente entra nel polo negativo di $P_1$, la potenza sarà negativa, indicando che l'elemento sta erogando energia
#### Esempio finale: somma delle potenze
In ogni circuito, la somma delle potenze assorbite ed erogate deve essere uguale a zero, seceondo il principio di conservazione dell'energia. Supponiamo di avere i seguenti valori di potenza per quattro elementi del circuito:
- $P_1 = -100W$ (erogata)
- $P_2 = +60W$ (assorbita)
- $P_3 = +48W$ (assorbita)
Per trovare la potenza $P_4$ possiamo sommare tutte le potenze e porre il risultato uguale a zero. $$P_1 + P_2 + P_3 + P_4 = 0$$$$-100 + 60 +48 + P_4 = 0$$Da cui otteniamo: $$P_4 = -8W$$
Quindi, $P_4$ sta erogando una potenza di 8W. 
### Differenza di potenziale e calcolo della potenza
Quando si analizza un circuito elettrico, è fondamentale considerare anche la differenza di potenziale fra i punti, poichè è questa che determina il flusso di corrente. La differenza di potenziale funziona come una "spinta" che permette alla corrente di scorrere attraverso i componenti del circuito. Analogamente al concetto di differenza di pressione nei fluidi, in un circuito elettrico deve esserci una differenza di potenziale affinchè la corrente possa fluire. 
Se consideriamo quindi due punti $A$ e $B$ di un circuito, la tensione fra questi punti sarà diversa se vi sono componenti tra di essi che assorbono ed erogano energia. Ad esempio, se un punto ha un potenziale di 8V, e la corrente entra da un punto a potenziale minore, possiamo calcolare la potenza erogata o assorbita utilizzando la formula: $$P = V × I$$ Dove $V$ è la tensione e $I$ è la corrente. Se la corrente entra nel polo negativo, la potenza sarà negativa (erogata), mentre se entra nel polo positivo, la potenza sarà positiva (assorbita). 
#### Conservazione della potenza
Il **principio di conservazione della potenza** è uno dei concetti fondamentali nei circuiti elettrici. In un circuito chiuso, la somma delle potenze erogate e assorbite deve essere pari a zero. Questo significa che l'energia fornita dai generatori deve essere uguale all'energia assorbita dai carichi. In altre parole, non può esserci una creazione o distruzione di energia, ma solo un trasferimento da un componente all’altro.
### Esercizi su circuiti e potenza
Quando analizziamo un circuito con più componenti, l'obiettivo è determinare la **potenza** erogata o assorbita da ciascun elemento e le correnti che attraversano il circuito. Supponiamo di avere un circuito con vari componenti $P_1, P_2, P_3, P_4$ e vogliamo quindi calcolare la potenza in ciascuno di essi
#### Esempi di calcolo della potenza
Consideriamo un esempio in cui abbiamo i seguenti elementi:
1. **P1**: Un generatore di corrente.
2. **P2**: Un resistore.
3. **P3**: Un altro resistore.
4. **P4**: Un componente generico.
Utilizziamo il **principio dell'utilizzatore**, dove la corrente entra dal punto di potenziale maggiore. Possiamo quindi calcolare la potenza come segue:
- Per **P1**, la corrente erogata è pari a 10 A, e la tensione ai capi è di 30 V. La potenza erogata da **P1** sarà:$$P_1 = -10 × 30 = -300W$$
  Questa è una potenza negativa, perchè erogata dal generatore
- Per P2, la corrente entra dal punto a potenziale maggiore, quindi la potenza sarà positiva (assorbita):$$P_2 = 10 × 10 = 100W$$
  Questa è assorbita dal resistore
- Per P3, con una tensione di 14 V e una corrente di 20A, la potenza sarà:$$P_3 = 14 × 20 = 280W$$
  Questa è anche potenza assorbita. 
- Per P4, se la corrente entra dal punto di potenziale minore, la potenza sarà negativa, ovvero:$$P_4 = erogata$$
#### Componenti attivi e passivi
Nel circuito, ci sono due tipi principali di componenti:
- **Componenti attivi**: Come i generatori, che erogano potenza.
- **Componenti passivi**: Come le resistenze, che assorbono potenza.
Queste due categorie di componenti sono cruciali per capire come l'energia viene trasferita all'interno del circuito.
#### Importanza della conservazione dell'energia
Quando si progetta o si analizza un circuito, è essenziale comprendere quanta energia viene fornita dai generatori e quanta ne viene assorbita dai componenti passivi. Questo è importante anche per applicazioni pratiche, come il calcolo del consumo energetico di una batteria o la gestione dell'energia in un dispositivo elettronico.
#### Generatori controllati
In un circuito, possiamo avere anche **generatori controllati**, come i **generatori di corrente controllati in corrente**. Questi sono particolari perché la loro uscita dipende da un'altra grandezza nel circuito, come una corrente o una tensione. In questo caso, la corrente erogata dal generatore dipende da una corrente di riferimento e da un fattore di proporzionalità, rappresentato da $\alpha$
Ad esempio, se abbiamo un generatore di corrente controllato, la corrente erogata sarà: $$I_{erogata} = \alpha × I_{riferimento}$$
Dove $\alpha$ è il fattore di proporzionalità e $I_{riferimento}$ è la corrente di riferimento nel circuito. 
##### Calcolo della potenza nei componenti del circuito
Nel nostro esempio, stiamo calcolando la potenza erogata o assorbita da vari componenti nel circuito. Partiamo quindi con l'elemento P5, e consideriamo allora la tensione e la corrente per calcolare la potenza:
- P5: la tensione ai capi di P5 è di 12V, mentre la corrente che attraverso il componente è di -4A. Quindi, la potenza sarà:$$P_5 = -4A × 12A = -48W$$
  Questo valore negativo indica che P5 sta erogando potenza, ossia sta fornendo energia al circuito
##### Somma delle potenze nel Circuito
Per verificare se i calcoli sono corretti, dobbiamo sommare tutte le potenze erogate e assorbite dai vari componenti del circuito. In un circuito chiuso, la somma totale delle potenze deve essere pari a zero, secondo il principio di conservazione dell'energia.
Ecco le potenze:
- **P1 = -200 W**
- **P2 = 280 W**
- **P3 = 32 W**
- **P4 = -60 W**
- **P5 = -48 W**
Sommiamo queste potenze:$$-200 + 280 + 32 - 60 - 48 = 0$$
La somma totale è zero, quindi i calcoli sono corretti. Questo conferma che l'energia erogata dai componenti attivi (come generatori) è pari all'energia assorbita dai componenti passivi (come resistenze), rispettando il principio di conservazione dell'energia.
##### Corrente nel circuito
Un altro aspetto importante è analizzare la **corrente** che attraversa i vari rami del circuito. In molti casi, le correnti in rami diversi del circuito possono essere uguali, se sono collegate in serie. Ad esempio, se la corrente che attraversa **P5** è la stessa che attraversa **P4**, possiamo affermare che la corrente in quel ramo è condivisa tra i due componenti.
Nel caso in cui ci siano più rami con correnti diverse, possiamo applicare le **leggi di Kirchhoff** per determinare come la corrente si divide o si somma nei nodi del circuito.
##### Direzione della corrente e verso nel generatore
Il **verso della corrente** è determinato dalla configurazione del circuito e dai generatori. Nel nostro esempio, il generatore di corrente impone un flusso di corrente nel circuito, indicato dalla freccia. Questa freccia ci dice che la corrente deve fluire in una direzione specifica, e ciò influisce sul segno della potenza calcolata.
Se la corrente scorre in direzione opposta a quella prevista dal generatore, la potenza risulterà negativa, indicando che il componente sta erogando energia. Al contrario, se la corrente fluisce nella direzione prevista, la potenza sarà positiva e il componente starà assorbendo energia.
## Esercizio finale
Per consolidare questi concetti, possiamo fare un esercizio pratico. Dato un circuito con più componenti, come generatori e resistenze, possiamo:
1. Determinare le tensioni e le correnti per ogni componente.
2. Calcolare la potenza erogata o assorbita.
3. Verificare che la somma delle potenze sia zero, rispettando il principio di conservazione dell'energia.
4. Analizzare il verso della corrente per confermare se un componente sta erogando o assorbendo potenza.
L'analisi accurata dei componenti e delle correnti ci permette di comprendere il comportamento complessivo del circuito e di ottimizzare il funzionamento dei dispositivi coinvolti.
### Legge dell'utilizzatore e del generatore
Quando si analizza un circuito, è importante scegliere una convenzione per calcolare la potenza, che può essere la legge dell'utilizzatore, o la "legge del generatore". Entrambe sono valide, ma portano a interpretazioni diverse per la potenza e la tensione. 
- Legge dell'utilizzatore: se applichiamo questa convenzione, la potenza assorbita sarà considerata positiva. Questo significa che la corrente entra nel polo positivo del componente, e la tensione ai capi della resistanza sarà positiva, con una potenza positiva indicante che l'energia viene assorbita. La potenza sarà calcolata come: $$P = V × I$$Se la tensione $V$ e la corrente $I$ sono entrambe positive, la potenza sarà positiva, indicando quindi che il componente sta assorbendo energia
- Legge del generatore: in questo caso, la potenza erogata sarà negativa: questo indica che il generatore sta fornendo energia al circuito e la tensione sarà negativa. La convenzione è che la potenza erogata dal generatore sarà negativa se la corrente esce dal polo positivo. 
#### Calcolo della potenza e delle tensioni nei circuiti
Quando analizziamo un circuito con resistenze, la scelta della convenzione determina come interpretiamo la potenza. Ad esempio, se usiamo la **legge dell'utilizzatore**, possiamo dire che la potenza assorbita da una resistenza sarà positiva, e la tensione ai suoi capi sarà positiva. Se invece usiamo la **legge del generatore**, la potenza sarà negativa, e la tensione sarà considerata negativa.
#### Esempi di calcolo
1. Caso A: supponiamo di avere una resistenza con corrente $I = 2A$ e resistenza $R = 50\Omega$. Applicando la formula:$$V = R × I = 50 × 2 = 100V$$
La tensione sarà positiva perchè la corrente entra nel punto di potenziale maggiore. 
2. Caso B: in un altro caso, abbiamo una resistenza di $R = 2k\Omega$ e una corrente di $I = 2A$. La tensione sarà:$$V = R × I = 2000 × 2 = 4000 V$$
Anche in questo caso la tensione sarà positiva
3. Caso C: se consideriamo una resistenza molto bassa, come $R = 0.1 \Omega$  e una corrente di $I = 5A$, la tensione sarà:$$V = R × I = 0.1 × 5 = 0.5V$$
In questo esempio, la tensione è molto piccola, ma ancora positiva. 
#### Circuito aperto e cortocircuito
Esistono due casi particolari nei circuiti elettrici:
- **Cortocircuito**: Un cortocircuito è un collegamento con **resistenza pari a zero**, il che significa che non c'è nessuna resistenza al passaggio della corrente. Tuttavia, nella realtà, non esiste una resistenza esattamente pari a zero, ma può essere molto bassa. In un cortocircuito, la corrente sarà teoricamente infinita, poiché non c'è resistenza a limitarla.
- **Circuito aperto**: In un circuito aperto, la resistenza è **infinita**, impedendo il passaggio della corrente. Questo scenario è l'opposto del cortocircuito: qui, nessuna corrente può fluire perché la resistenza è troppo alta.
##### Esempio di cortocircuito
Se in un circuito con un carico $R$, sostituiamo il carico con un cortocircuito, tutta la corrente fluirà attraverso il percorso di resistenza nulla. La corrente sarà molto elevata, e se non c'è alcun componente a limitarla, si rischiano danni al circuito o ai componenti, poiché una corrente infinita non può essere gestita.
##### Importanza della resistenza
In ogni circuito, la resistenza gioca un ruolo fondamentale nel determinare come la corrente scorre. La **corrente elettrica** seguirà sempre il percorso di **minima resistenza**, quindi un cortocircuito può portare tutta la corrente attraverso un unico punto, saltando i componenti che invece dovrebbero limitare il flusso di corrente. Questo è il motivo per cui i cortocircuiti devono essere evitati, perché possono causare guasti o sovraccarichi.
### Correnti e resistenze nei circuiti
In un circuito elettrico, ogni componente contribuisce al comportamento generale del sistema, e possiamo calcolare le tensioni, correnti e potenze utilizzando leggi fondamentali come la **Legge di Ohm** e il **principio di conservazione dell'energia**.
#### Caso di cortocircuito e circuito aperto
Quando si verifica un **cortocircuito**, la resistenza è praticamente zero. Anche se nella realtà non esiste una resistenza perfettamente nulla, nei cortocircuiti la corrente tende a essere estremamente elevata, poiché non vi è una resistenza significativa a limitarla. Se un generatore fosse collegato a un cortocircuito, l'eccesso di corrente renderebbe invisibile qualsiasi altro elemento nel circuito, poiché la corrente preferirebbe sempre il percorso a bassa resistenza.
In un **circuito aperto**, al contrario, la resistenza è infinita, il che significa che non può passare corrente attraverso quel ramo. Pertanto, qualsiasi carico collegato a un circuito aperto non riceverà corrente, poiché il percorso è interrotto.
#### Distribuzione della corrente
Quando analizziamo un circuito con rami a bassa resistenza e rami ad alta resistenza, la **corrente preferirà sempre il percorso con resistenza minore**. Questo principio è fondamentale per capire come si distribuisce la corrente nei diversi rami del circuito. In un cortocircuito, tutta la corrente scorrerà attraverso il percorso a bassa resistenza, ignorando qualsiasi altro carico presente nel circuito.
### Esercizio pratico: calcolo di correnti, tensioni e potenze
Si considera ora un esercizio in cui si deve calcolare corrente, tensione e potenza per ciascun elemento del circuito. Si suppone di avere un generatore insieme a 4 diverse resistenze: $R_1, R_2, R_3, R_4$
#### Passo 1: calcolo delle resistenze
- **R2**: Se la tensione ai capi di R2R_2R2​ è di 14V e la corrente è 1A, possiamo calcolare la resistenza utilizzando la **Legge di Ohm**:$$R_2 = \frac{V}{I} = \frac{14V}{1V} = 14\Omega$$
- R3: se la tensione ai capi di $R_3$ è di 6V e la corrente è 1A, la resistenza sarà:$$R_2 = \frac{V}{I} = \frac{6V}{1V} = 6\Omega$$
- R4: per $R_4$, con una tensione di 24V e una corrente di 1.2A, possiamo calcolare la resistenza come $$R_2 = \frac{V}{I} = \frac{24V}{1.2V} = 20\Omega$$
#### Passo 2: calcolo delle potenze
Dopo aver calcolato le resistenze, possiamo procedere al calcolo delle potenze assorbite o erogate da ciascun componente.
- **P1 (Generatore)**: La potenza erogata dal generatore, con una corrente di 2A e una tensione di 30V, sarà:$$P_1 = 2A × 30V = 60W$$
  La potenza erogata è positiva se la corrente esce dal polo positivo del generatore
- P2 (Resistenza $R_1$): la potenza assorbita dalla resistenza $R_1$, con una corrente di 2A e una tensione di 20V, sarà:$$P_2 = 2A × 20V = 40W$$
  Poichè si tratta di una resistenza, la potenza assorbita sarà positiva
- P3 (Resistenza $R_2$): la potenza assorbita da R2 sarà:$$P_3 = 1A × 14 V = 14W$$
- P4: (Resistenza $R_3$): la potenza assorbita da $R_3$ sarà: $$P_4 = 1A × 6V = 6W$$
- P5 (Resistenza $R_4$): infine, per $R_4$, con una corrente di 1.2A e una tensione di 24V, la potenza sarà:$$P_5 = 1.2A × 24V = 28.8W$$
#### Passo 3: somma delle potenze
Per verificare la correttezze dei calcoli, possiamo sommare tutte le potenze assorbite ed erogate: se questa risulta corretta, significa che il circuito rispetta il principio di conservazione dell'energia. 


