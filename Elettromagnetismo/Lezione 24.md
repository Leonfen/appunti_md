# Differenze fra onde elettromagnetiche e meccaniche
Gli **ultrasuoni**, come le onde elettromagnetiche, sono una forma di onda, ma presentano caratteristiche e modalità operative differenti. Mentre le onde elettromagnetiche trasportano energia elettromagnetica, gli ultrasuoni veicolano **energia meccanica**. Questo tipo di energia necessita di un mezzo materiale per propagarsi, diversamente dalle onde elettromagnetiche, che possono viaggiare anche nel vuoto.
Gli ultrasuoni appartengono alla categoria delle onde sonore, con frequenze superiori alla gamma percepibile dall'orecchio umano, ovvero **oltre i 20 kHz**. In ambito diagnostico, le frequenze utilizzate vanno solitamente da **1 MHz a 20 MHz**.
## Principio di funzionamento degli ultrasuoni
In diagnostica, gli ultrasuoni vengono generati da un dispositivo chiamato **trasduttore**. Questo strumento ha una doppia funzione:
1. **Emissione di impulsi acustici:** Il trasduttore agisce come un altoparlante, emettendo un fascio sonoro altamente direzionale.
2. **Ricezione del segnale:** Il trasduttore funge anche da microfono, registrando i segnali di eco acustici riflessi dai tessuti attraversati dall'onda sonora.
Il **segnale di eco** trasportato contiene informazioni sulle proprietà fisiche del tessuto, come la densità e l'elasticità. Questi segnali vengono poi elaborati per generare immagini diagnostiche.
## Diagnostica a ultrasuoni vs. TAC
A differenza della **TAC** (Tomografia Assiale Computerizzata), che utilizza un tubo a raggi X e una rete di sensori posizionati attorno al paziente, nella diagnostica a ultrasuoni è lo stesso trasduttore che:
- **Emette** il fascio di ultrasuoni.
- **Riceve** il segnale di ritorno (eco).
- **Elabora** l'informazione per produrre un'immagine.
Questa tecnologia riduce l'esposizione del paziente a radiazioni ionizzanti e si distingue per la sua capacità di analizzare in dettaglio tessuti densi e biologici.
### Propagazione dell'onda acustica
La propagazione degli ultrasuoni nel tessuto biologico comporta un **trasferimento di energia meccanica**. Questo processo avviene attraverso un'oscillazione delle particelle del mezzo, attorno alla loro posizione di equilibrio. Durante la propagazione si ha uno **scambio di energia potenziale ed energia cinetica**, il cui equilibrio è determinato dalle proprietà del tessuto, quali:
- **Densità** del materiale.
- **Elasticità** del tessuto biologico.
Questa sensibilità alle caratteristiche meccaniche dei tessuti rende gli ultrasuoni particolarmente efficaci nell'identificazione di **patologie nei tessuti densi**.
### Funzionamento del trasduttore
Durante un esame ecografico, il trasduttore:
- Genera impulsi acustici intermittenti, con un breve intervallo di trasmissione rispetto al tempo totale dell'indagine.
- Registra il segnale di ritorno, che rappresenta l'eco riflessa dai diversi strati del tessuto.
L'informazione ottenuta viene poi trasformata in immagini che permettono una diagnosi dettagliata delle condizioni interne del corpo.
Concludendo, gli ultrasuoni costituiscono una tecnica diagnostica versatile e sicura, basata sull’interazione di onde meccaniche con i tessuti biologici, ideale per individuare patologie senza l’uso di radiazioni nocive.
### Conversione del segnale ultrasuono in elettrico
Gli ultrasuoni riflessi dai tessuti corporei generano **segnali di eco** che vengono captati dal trasduttore. Questo strumento converte l'energia meccanica degli ultrasuoni in **segnali elettrici**, che poi subiscono una serie di processi sul computer, quali:
- **Campionamento**: acquisizione dei segnali a intervalli regolari.
- **Quantizzazione**: trasformazione dei segnali in valori numerici discreti.
- **Elaborazione digitale**: applicazione di algoritmi per ottenere l'immagine finale.
Questi passaggi permettono di trasformare il segnale acustico iniziale in dati utilizzabili per la diagnostica.
#### Visualizzazione del segnale ecografico
Una volta convertito in segnale elettrico, il dato viene rappresentato sullo schermo come **punti luminosi**.
- **Intensità luminosa**: è proporzionale all'ampiezza del segnale riflesso.
- **Posizione**: è determinata dal tempo impiegato dal segnale per riflettersi e tornare al trasduttore. La posizione è calcolata considerando una **velocità costante** di propagazione del suono nei tessuti biologici, pari a circa **1540 m/s**.
La distanza tra il trasduttore e l'oggetto (ad esempio, un organo o una lesione) è determinata dalla formula: $$d = \frac{v \cdot t}{2}$$Dove $d$ è la distanza, $v$ la velocità di propagazione del suono, e $t$ il tempo impiegato dal segnale. 
#### Tipologie di onde e propagazione
Esistono due principali tipi di onde:

1. **Onde longitudinali**: le particelle si muovono nella stessa direzione di propagazione dell'onda.
2. **Onde trasversali**: le particelle oscillano in un piano perpendicolare alla direzione di propagazione.
Nei tessuti biologici (ad esempio, acqua o tessuti molli), le onde sono prevalentemente **longitudinali**. La propagazione è governata da parametri fisici come:
- **Velocità di propagazione** $v$
- **Frequenza** $f$
- **Lunghezza d'onda** $\lambda$ 
La relazione fra questi parametri è descritta dalla formula $$v = f \cdot \lambda$$
#### Lunghezza d'onda negli ultrasuoni
Consideriamo una frequenza tipica di **7.5 MHz** per un'ecografia. La lunghezza d'onda risultante può essere calcolata come: $$\lambda = \frac{v}{f}$$Inserendo i valori ($v = 1540 m/s, f = 7.5MHz$), otteniamo: $$\lambda = \frac{1540}{7.5 \cdot 10^6} = 0.2mm$$La lunghezza d'onda di **0.2 mm** indica che il sistema ecografico può rilevare dettagli di dimensioni comparabili. Questo parametro è fondamentale per la **risoluzione** dell'immagine: più piccola è la lunghezza d'onda, maggiore è la capacità di distinguere oggetti vicini.
#### Implicazioni diagnostiche
La lunghezza d'onda pone un limite alla dimensione minima degli oggetti rilevabili. Ad esempio, un'ecografia con **0.2 mm** di lunghezza d'onda permette di identificare formazioni patologiche di dimensioni simili, come piccoli trombi. Tuttavia, la precisione dipende anche dalla velocità di propagazione, che può variare leggermente nei diversi tessuti.
#### Relazione fra frequenza e risoluzione negli ultrasuoni
Come nelle microonde, anche negli ultrasuoni la **frequenza** gioca un ruolo cruciale nella definizione della risoluzione dell’immagine. Più alta è la frequenza, più corta è la **lunghezza d’onda** ($\lambda$), migliorando così la risoluzione. Tuttavia, questo miglioramento comporta una riduzione della capacità di penetrazione nei tessuti più profondi.
Per calcolare la lunghezza d'onda si utilizza la formula: $$\lambda = \frac{v}{f}$$Dove: 
- $v = 1540m/s$ (velocità del suono nei tessuti biologici)
- $f$ la frequenza. 
Ad esempio, con una frequenza di 12Mhz: $$\lambda = \frac{1540}{12 \cdot 10^6} \approx 0.13mm$$Questo calcolo dimostra che aumentando la frequenza, la lunghezza d’onda si riduce, consentendo di distinguere dettagli più piccoli. Tuttavia, una frequenza più elevata compromette la penetrazione, limitando la capacità di osservare formazioni più profonde.
#### Compromesso fra risoluzione e penetrazione
L’utilizzo di frequenze elevate migliora la risoluzione dell’immagine, ma riduce la profondità esplorabile. Questo compromesso si riflette nella pratica diagnostica:
- **Frequenze basse** (es. 3 MHz): maggiore capacità di penetrazione, utile per osservare strutture profonde.
- **Frequenze alte** (es. 12 MHz): migliore risoluzione per dettagli superficiali.
Gli operatori selezionano la frequenza operativa in base alle necessità diagnostiche specifiche, bilanciando risoluzione e profondità di indagine.
#### Impedenza acustica
Un concetto fondamentale nella diagnostica a ultrasuoni è l’**impedenza acustica** ($Z$), definita come: $$Z = \rho \cdot v$$Dove:
- $\rho$ è la densità del tessuto
- $v$ è la velocità del suono nel tessuto. 
L'impedenza acustica misura la resistenza che un mezzo oppone al passaggio delle onde sonore. Maggiore è la densità del tessuto, maggiore sarà l’impedenza. Per esempio:
- **Aria**: bassa densità, impedenza molto bassa.
- **Tessuto osseo**: alta densità, impedenza molto elevata.
Queste differenze di impedenza sono alla base del funzionamento ecografico, poiché generano riflessioni delle onde sonore utili per costruire l’immagine diagnostica.
#### Diagnostica in tessuti diversi
Gli ultrasuoni sono particolarmente efficaci per l’analisi di **tessuti densi** (ad esempio, tessuto muscolare o osseo). Tuttavia, l’efficacia diminuisce nei tessuti con impedenze molto basse, come l’aria, che riflette quasi completamente le onde sonore, impedendone la penetrazione.
L’analisi di tessuti diversi richiede un’attenta considerazione dei valori di impedenza acustica per scegliere le frequenze ottimali e interpretare correttamente i dati ottenuti.
#### Meccanismi di interazione degli ultrasuoni nei tessuti
Quando un’onda ultrasonora attraversa un tessuto biologico, si verificano diversi fenomeni di **interazione** che influenzano la propagazione del segnale. I principali meccanismi coinvolti sono:
1. **Riflessione**  
    La riflessione si verifica quando parte dell’onda sonora viene rinviata verso il trasduttore a causa della differenza di impedenza acustica tra due tessuti. La quantità di energia riflessa dipende dalla densità e dalle caratteristiche acustiche dei tessuti.  
    Nell'immagine ecografica, i segnali riflessi generano punti che identificano la presenza di lesioni o altre strutture, consentendo una mappatura accurata degli organi.
2. **Trasmissione**  
    Una parte dell'onda continua a propagarsi attraversando il tessuto. Questa trasmissione è importante per l’esplorazione di strati più profondi.
3. **Rifrazione**  
    La rifrazione si manifesta quando l’onda sonora cambia direzione nel passare da un tessuto a un altro con diversa densità o velocità acustica. Questo fenomeno, rappresentato graficamente, è associato alla diffusione (scattering) delle onde, utile per evidenziare patologie specifiche.
4. **Attenuazione**  
    Durante la propagazione, l’intensità dell’onda diminuisce a causa dell’assorbimento e della dispersione nel tessuto. Le onde di frequenza più alta sono maggiormente soggette a questo fenomeno, limitando la profondità esplorabile.
#### La scelta della frequenza: risoluzione e penetrazione
Le **frequenze elevate** offrono una migliore risoluzione, ma sono soggette a una maggiore attenuazione, rendendole adatte per l’analisi di strutture superficiali. Al contrario, le **frequenze basse** penetrano più in profondità, ma con una risoluzione inferiore.
Il **range operativo** delle sonde ecografiche varia tipicamente tra **2 MHz e 15 MHz**, a seconda delle applicazioni cliniche.
- Frequenze più basse (2-5 MHz): utilizzate per organi profondi (ad esempio, addome).
- Frequenze più alte (10-15 MHz): impiegate per analisi superficiali (ad esempio, tessuti muscolari o tendini).
#### Impedenza acustica modelli diagnostici
L'**impedenza acustica** ($Z$) è un parametro chaive, definito come $$Z = \rho \cdot v$$Dove:
- $\rho$ è la densità del tessuto
- $v$ è la velocità del suono nel tessuto
Maggiore è l’impedenza, maggiore sarà la resistenza del tessuto al passaggio delle onde sonore. Questo concetto spiega perché i segnali ecografici variano a seconda del tipo di tessuto attraversato:
- **Aria**: bassa densità, alta riflessione, scarsa penetrazione.
- **Osso**: alta densità, riflessione molto elevata.
- **Tessuti molli**: densità intermedia, equilibrio tra riflessione e trasmissione.
I medici si basano su modelli diagnostici che tengono conto delle incertezze legate a questi fenomeni, adattando le impostazioni dell’ecografo al tipo di tessuto da esaminare.
#### Panoramica delle applicazioni cliniche
Le sonde ecografiche sono strumenti essenziali nella diagnostica per immagini. La scelta della frequenza operativa determina l’efficacia dell’ecografia nelle diverse applicazioni cliniche, ad esempio:
- **Organi profondi**: bassa frequenza per una maggiore penetrazione.
- **Strutture superficiali**: alta frequenza per un dettaglio maggiore.
Questi principi operativi rendono l’ecografia una tecnica versatile, adatta a una vasta gamma di indagini diagnostiche.
#### Applicazioni cliniche delle frequenze ultrasuoni
##### Utilizzo delle frequenze per specifiche analisi
Le diverse frequenze degli ultrasuoni vengono scelte in base al tipo di indagine e all’area del corpo da esaminare:
- **2.5 MHz**: Utilizzata per esami addominali, ostetrici e ginecologici.
- **3.5 MHz**: Preferita per l'analisi superficiale dell’addome.
- **5.0 MHz**: Indicata per indagini vascolari, esami del seno e della cavità pelvica.
- **7.5 MHz**: Utilizzata per la tiroide e il seno, con la scelta della frequenza regolata in base alla densità del tessuto mammario.
- **10 MHz**: Adatta per analisi della tiroide, vasi superficiali, masse sottocutanee e diagnosi muscolo-scheletriche.
- **15 MHz**: Indicata per strutture molto superficiali, garantendo una risoluzione eccellente ma con penetrazione limitata.
La scelta della frequenza è determinante per l’efficacia dell’esame, ed è compito dell’operatore selezionare la sonda più adatta, in base alla profondità e al tipo di tessuto da analizzare.
##### Formazione dell'immagine ecografica
L’immagine ecografica viene ricostruita a partire dai segnali riflessi dagli strati di tessuto attraversati dagli ultrasuoni. Le leggi fisiche coinvolte includono:
- **Riflessione**: L’angolo di incidenza dell’onda ultrasonora è uguale all’angolo di riflessione. Tuttavia, questo principio può variare a seconda del tessuto incontrato.
- **Attenuazione**: Le onde a frequenza più alta sono maggiormente assorbite, limitando la profondità di analisi.
- **Fenomeni legati ai materiali ricchi di calcio**: Strutture come i calcoli biliari riflettono completamente l’onda sonora, generando ombre scure dietro di sé e aree molto luminose nella zona riflessa.
#### Caratteristiche dei calcoli biliari e diagnostica
I calcoli biliari, spesso ricchi di calcio, sono facilmente identificabili tramite ecografia grazie alla loro capacità di:
1. Riflettere completamente l’onda sonora, impedendo la sua penetrazione.
2. Generare un’area iperecogena (molto luminosa) nel punto di riflessione.
3. Creare **ombre acustiche posteriori**, segno distintivo di strutture dense.
Questo fenomeno rende l’ecografia uno strumento efficace per diagnosticare calcoli biliari, fornendo informazioni dettagliate sulle loro dimensioni e posizione.
#### Riflessione e contorni degli organi nell'ecografia
Quando un segnale ultrasonoro incontra un **contorno** tra due tessuti con diversa impedenza acustica, si verifica un fenomeno di **riflessione**. Questo fenomeno consente di delineare i confini degli organi e di identificare eventuali anomalie, come tumori o lesioni.
Ad esempio, in un’immagine ecografica possono essere evidenziati:
- Il **contorno della colecisti**.
- Il **profilo renale**.
Queste caratteristiche richiedono una conoscenza approfondita della fisiologia e anatomia umana da parte del medico, che deve distinguere correttamente tra organi, tessuti e patologie.
#### Assorbimento e riconoscimento delle cisti
Un altro fenomeno osservabile è l’**assorbimento**, che determina la riduzione dell’energia ultrasonora mentre attraversa i tessuti. Un esempio clinico è la diagnosi di **cisti epatiche**:
- Le cisti appaiono come aree bianche ben definite nelle immagini ecografiche, dovute alla loro composizione e al comportamento riflettente degli ultrasuoni.
#### Utilizzo del doppler in diagnostica vascolare
L’**effetto Doppler** è impiegato per analizzare il flusso sanguigno nei vasi, fornendo informazioni su:
- **Velocità**.
- **Direzione** del flusso.
##### Applicazioni del doppler
Questo tipo di diagnostica è particolarmente utile per evidenziare:
1. **Insufficienze venose o arteriose**.
2. **Placche aterosclerotiche**, che restringono il lume vascolare.
3. **Trombi**, che ostacolano o bloccano il flusso sanguigno.
Grazie all’effetto Doppler, si possono identificare variazioni locali della velocità del sangue causate dalla presenza di queste ostruzioni.
### Principio dell'effetto doppler
Il principio dell’effetto Doppler si basa sul cambiamento di frequenza del segnale ultrasonoro quando rimbalza su un oggetto in movimento, come il sangue. In presenza di **placche** o **trombi**, la velocità e la propagazione del flusso sanguigno risultano alterate, permettendo la localizzazione delle aree critiche.
## Principi della risonanza magnetica
La **risonanza magnetica (RM)** è una tecnica diagnostica avanzata basata su principi fisici diversi rispetto ad altre metodologie, come i raggi X o gli ultrasuoni. Questa tecnologia sfrutta la sensibilità dei tessuti biologici ai campi magnetici, consentendo un’analisi dettagliata della struttura interna del corpo umano.
Il principio fondamentale della RM si basa sulla reazione dei nuclei atomici (in particolare dell'idrogeno, abbondante nei tessuti ricchi di acqua) quando immersi in un **campo magnetico esterno**. Questi nuclei, dotati di uno spin naturale, si allineano al campo magnetico applicato, generando segnali misurabili e analizzabili.
### Sensibilità ai tessuti e vantaggi diagnostici
La RM rileva le proprietà dei tessuti in funzione della loro **percentuale di acqua** e delle **caratteristiche fisiche**. Alterazioni di queste proprietà, causate da condizioni fisiologiche o patologie, sono facilmente evidenziabili.
#### Confronto con altre tecniche
- **Raggi X**: Forniscono informazioni fino al livello elettronico della materia.
- **Risonanza Magnetica**: Permette di osservare oltre, fino al nucleo degli atomi, offrendo un’analisi più profonda e dettagliata.
Questa capacità rende la RM una delle tecnologie diagnostiche più potenti e sensibili attualmente disponibili.
### Funzionamento della risonanza magnetica
#### Campo magnetico esterno. 
Quando un **campo magnetico costante** ($B_0$) viene applicato: 
- I nuclei atomici, inizialmente orientati casualmente, si **allineano** lungo la direzione del campo.
- Questo allineamento modifica lo stato energetico dei nuclei, preparando il sistema per l’acquisizione di segnali diagnostici.
#### Applicazione di un campo alternato
Un secondo campo magnetico alternato induce una perturbazione negli spin nucleari. Al cessare di questa perturbazione, i nuclei rilasciano energia tornando allo stato iniziale, generando un segnale misurabile. Questo segnale è alla base dell'elaborazione delle immagini RM.
### Evoluzione storica della risonanza magnetica
1. **Introduzione del concetto (1959)**: La RM fu inizialmente proposta in California come metodo non invasivo per analisi molecolari.
2. **Scoperta applicativa (1971)**: Si osservò che i **tempi di rilassamento** (proprietà legate allo spin nucleare) differivano significativamente tra tessuti sani e tumorali in laboratorio.
    - Questa scoperta aprì la strada all’uso clinico della RM per la diagnosi di tumori e altre patologie.
3. **Sviluppo come strumento diagnostico**: La RM ha progressivamente dimostrato potenzialità superiori a quelle dei raggi X, degli ultrasuoni e di altre tecnologie come la tomografia computerizzata (TAC).
### Applicazioni cliniche e potenzialità
Grazie alla sua elevata sensibilità, la risonanza magnetica è particolarmente utile per:
- Diagnosi di **tumori**.
- Studio di tessuti molli (muscoli, legamenti, sistema nervoso).
- Analisi dettagliata di strutture profonde, inaccessibili con altre tecniche.
La RM rappresenta oggi una delle frontiere più avanzate della diagnostica per immagini, con la capacità di fornire informazioni precise senza l’uso di radiazioni ionizzanti, garantendo così sicurezza e affidabilità.
### Brevetto della risonanza magnetica
Nel 1972 venne depositato un **brevetto** relativo all’apparato e al metodo per la risonanza magnetica, pubblicato ufficialmente nel 1974. Il disegno schematico nel brevetto rappresenta il funzionamento del sistema diagnostico, mostrando il corpo umano avvolto da un campo magnetico generato da una struttura cilindrica simile a una **calamita**.
### Componenti principali del sistema di risonanza magnetica
#### Magnete principale
- Genera un **campo magnetico costante** di elevata intensità.
- È fondamentale per orientare i nuclei atomici all'interno del corpo umano.
#### Bobine di gradiente magnetico
- Producono un **campo magnetico variabile**, essenziale per localizzare i segnali di risonanza magnetica provenienti dai diversi strati dei tessuti.
#### Bobine a radiofrequenza
- Utilizzate sia in **trasmissione** (per eccitare i nuclei atomici) che in **ricezione** (per rilevare i segnali emessi dai nuclei dopo l’eccitazione).
#### Sistema di controllo
- Coordina:
    - Il movimento del paziente durante lo scanning.
    - L'acquisizione e l’elaborazione dei dati.
    - La visualizzazione delle immagini diagnostiche.
- Include meccanismi di **sicurezza**, fondamentali per prevenire incidenti legati agli oggetti ferromagnetici.
### Rischi e sicurezza nella risonanza magnetica
#### Pericolo degli oggetti ferromagnetici
Oggetti contenenti ferro o acciaio, se portati in prossimità del magnete, possono trasformarsi in veri e propri **proiettili**, a causa della forza magnetica esercitata. Questo fenomeno è spiegato dalla **legge della forza magnetica**, che descrive l'interazione intensa tra il campo magnetico e materiali ferromagnetici.
- **Conseguenze**:
    - Oggetti come gioielli, orecchini, reggiseni con ferretti e altri accessori metallici possono essere pericolosi.
    - Possono danneggiare il paziente o l'apparecchiatura
#### Procedure di sicurezza
- Prima di sottoporsi a una risonanza magnetica, ai pazienti viene richiesto di:
    - Rimuovere tutti gli oggetti metallici.
    - Indossare un camice privo di parti metalliche.
- Queste misure riducono il rischio di incidenti durante la procedura.
### Esperienza del paziente nella risonanza magnetica
La risonanza magnetica può risultare **claustrofobica** per alcune persone, poiché il corpo viene posizionato all’interno di uno spazio ristretto e avvolto dal magnete. Per garantire la sicurezza e il comfort del paziente:
- Si adottano accorgimenti per minimizzare il disagio.
- Il personale sanitario guida il paziente durante l'intera procedura, monitorando costantemente la situazione.