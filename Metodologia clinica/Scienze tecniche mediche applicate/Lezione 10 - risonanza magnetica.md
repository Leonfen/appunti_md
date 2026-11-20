# Comportamento dei protoni nel campo magnetico
Quando i protoni si trovano in direzione opposta rispetto al campo magnetico applicato, significa che hanno acquisito una quantità di energia superiore rispetto ai protoni orientati nella stessa direzione del campo.  
Per questo motivo, i protoni orientati **in senso opposto** si collocano a un **livello energetico più elevato**, mentre quelli **paralleli al campo magnetico** si trovano in uno stato energetico inferiore.
## Orientamento dei vettori e livelli energetici
Consideriamo ora due vettori:
- Vettore **campo magnetico esterno**, indicato come $\vec{B_{0}}$
- e il vettore associato al **momento magnetico del protone**, $\vec{\mu}_{p}$

Se i due vettori hanno **la stessa direzione e lo stesso orientamento** (ossia sono paralleli), l’energia del sistema è più bassa.  
Se invece i vettori risultano **paralleli ma di orientamento opposto**, l’energia associata al protone aumenta.  
La **differenza di energia** tra questi due stati è **direttamente proporzionale** all’intensità del campo magnetico applicato: $$\Delta E \propto B_{0}$$
## Distribuzione casuale dei protoni senza campo magnetico
In assenza di un campo magnetico esterno, i protoni all’interno del tessuto biologico sono **orientati in modo casuale e stocastico**.  
Poiché i momenti magnetici individuali si annullano a vicenda, la **magnetizzazione complessiva del sistema** risulta nulla.
### Applicazione in un campo magnetico statico
Quando si introduce un **campo magnetico statico** $B_{0}$, i protoni si dispongono su **due distinti livelli energetici**:
- uno **inferiore** (protoni paralleli a $B_0$​)
- e uno **superiore** (protoni antiparalleli a $B_{0}$​).

A livello macroscopico, la **popolazione di protoni paralleli** al campo magnetico è maggiore, poiché tale stato richiede meno energia.  
Questa **leggera differenza di popolazione** genera una magnetizzazione netta nel tessuto.
### Condizione di risonanza magnetica
Per ottenere informazioni da un determinato tessuto, è necessario che il sistema entri in **risonanza**.  
La condizione di risonanza si verifica quando viene fornita **un’energia esterna** che possiede **la stessa frequenza angolare** con cui precessano i protoni nel campo $B_{0}$​.  
Tale frequenza è detta **frequenza di Larmor**, espressa come: $$\omega_{0} = \gamma B_{0}$$Dove:
- $\omega_{0}$ è la **frequenza di risonanza**
- $\gamma$ è il **rapporto giromagnetico del protone**
- $B_{0}$ è l'intensità del campo magnetico statico

Quando un’onda elettromagnetica di frequenza $\omega_{0}$ interagisce con i protoni, essi **assorbono energia**, passando allo stato energetico superiore.
### Generazione del campo magnetico a radiofrequenza
Per indurre la risonanza, si utilizza un **campo magnetico alternato** $B_{1}$, generato da una **bobina a radiofrequenza (RF)**.
Il campo $B_{1}$ è applicato **ortogonalmente** al campo statico $B_{0}$ e oscilla con la stessa frequenza $\omega_{0}$, permettendo così il trasferimento di energia ai protoni.
Durante un esame di **risonanza magnetica (RM)**, per ogni distretto corporeo da analizzare (ad esempio gamba, testa o torace) viene impiegata una bobina specifica, progettata per emettere radiofrequenze localizzate nella regione di interesse.
### Campi magnetici e magnetizzazione risultante
In sintesi, nel sistema si considerano **due campi magnetici principali**:
1. Il **campo magnetico statico** $B_{0}$​, responsabile dell’allineamento dei protoni.
2. Il **campo magnetico oscillante** $B_{1}$​, che induce la risonanza e il conseguente assorbimento di energia.

Quando il campo $B_{1}$ viene disattivato, i protoni rilasciano l’energia precedentemente assorbita, ritornando allo stato di equilibrio.  
Questo processo di rilassamento è alla base della **formazione del segnale RM**.
#### Componenti della magnetizzazione
La magnetizzazione totale del sistema $\vec{M}$ può essere scomposta in due componenti:
- **Longitudinale**, lungo l’asse $z: M_{z}$,
- **Trasversale**, sul piano $xy: M_{xy}$​.

All’inizio, quando viene applicato solo $B_{0}$​, la magnetizzazione è unicamente **longitudinale**: $$M = M_{0} = M_z$$
Quando invece si applica il campo a radiofrequenza $B_{1}$​, parte della magnetizzazione viene deviata sul piano trasversale, consentendo la **rilevazione del segnale indotto**.
#### Assorbimento e rilascio di energia
Durante la risonanza, i protoni assorbono energia e si portano su livelli energetici più alti.  
Quando il campo di radiofrequenza viene rimosso, essi rilasciano tale energia, producendo un segnale che può essere rilevato e analizzato.  
Questo principio costituisce la **base fisica della risonanza magnetica nucleare (RMN)**, ampiamente applicata in **metodologia clinica di laboratorio** per la diagnosi e lo studio dei tessuti biologici.
### Transizione dei protoni tra i livelli energetici
Quando viene applicato un impulso di radiofrequenza, i protoni subiscono un **passaggio da un livello energetico all’altro**.  
In questo processo, la **magnetizzazione longitudinale** (indicata come $M_{0}$) si riduce, mentre compare una **magnetizzazione trasversale** sul piano perpendicolare al campo magnetico principale.
Questa conversione di magnetizzazione — da longitudinale a trasversale — è il fondamento delle **sequenze T1 e T2**, che rappresentano i due principali tempi di rilassamento nella risonanza magnetica nucleare.  
In base a come viene gestita l’introduzione e l’assorbimento di energia, è possibile ottenere diverse tipologie di sequenze, ciascuna in grado di fornire informazioni specifiche sul tessuto analizzato.
#### Sequenze di rilassamento T1 e T2
Il **tempo di rilassamento T1** (o rilassamento longitudinale) rappresenta il tempo necessario affinché la magnetizzazione lungo l’asse z ritorni al proprio valore di equilibrio dopo l’eccitazione.  
Il **tempo di rilassamento T2** (o rilassamento trasversale) descrive invece la perdita di coerenza dei vettori magnetici sul piano xy, che causa la riduzione della magnetizzazione trasversale.
La relazione tra le due componenti è dinamica: quando la magnetizzazione longitudinale diminuisce, quella trasversale aumenta, e viceversa. Questo scambio di energia avviene in tempi brevissimi e consente la generazione del segnale di risonanza magnetica.
#### Angolo di ribaltamento e impulso di radiofrequenza
L’interazione tra i protoni e l’impulso di radiofrequenza provoca un **ribaltamento della magnetizzazione** di un determinato angolo rispetto all’asse z.  
Questo angolo è detto **angolo di ribaltamento** o **flip angle**, e rappresenta la misura della rotazione della magnetizzazione totale sul piano trasversale.
Il valore del flip angle dipende da due fattori principali:
- **L’ampiezza dell’impulso di radiofrequenza**;
- **La sua durata**.

All’aumentare della durata dell’impulso, la magnetizzazione longitudinale Mz​ diminuisce progressivamente fino ad annullarsi, mentre la magnetizzazione trasversale Mxy​ aumenta fino a un valore massimo, che si ottiene con un **ribaltamento di 90°**: $$\begin{gather} M_z = M_{0}\cos(\alpha) \\ M_{xy} = M_{0} \sin(\alpha)
\end{gather}$$Dove $\alpha$ è l'angolo di ribaltamento
Prolungando ulteriormente l’impulso, la magnetizzazione può addirittura **invertere direzione**, raggiungendo un ribaltamento di **180°**, condizione in cui il vettore di magnetizzazione si orienta in senso opposto rispetto all’asse $z$.
#### Distribuzione dei protoni e assorbimento di energia
In condizioni iniziali, la maggior parte dei protoni si trova nel **livello energetico inferiore**, ossia in stato di **allineamento parallelo** al campo magnetico statico $B_{0}$​, mentre solo pochi protoni occupano il livello superiore (antiparallelo).
Quando viene applicato il campo a radiofrequenza, i protoni assorbono energia e **si spostano dal livello inferiore a quello superiore**.  
In questo modo, si raggiunge temporaneamente una **condizione di equilibrio tra i due livelli energetici**, con una concentrazione simile di protoni in ciascuno stato.
#### Necessità della rilevazione del segnale
Dopo aver fornito energia ai protoni, è necessario **rilevare il segnale di ritorno** per ottenere l’immagine diagnostica.  
A questo scopo, la bobina di radiofrequenza (RF) svolge un **duplice ruolo**:
1. **Trasmettitore**, quando emette l’impulso di radiofrequenza;
2. **Ricevitore**, quando intercetta le onde elettromagnetiche emesse dai protoni durante il rilassamento.
#### Fenomeno di rilassamento
Quando l’impulso di radiofrequenza termina, i protoni iniziano a **rilasciare l’energia assorbita**.  
Questa energia viene emessa sotto forma di **onde elettromagnetiche** che sono captate dalla stessa bobina RF, ora operante in modalità ricezione.
Questo processo prende il nome di **rilassamento** e comporta il ritorno del sistema alla condizione di equilibrio iniziale.  
Il segnale indotto durante tale fase — noto come **segnale di rilassamento libero** o **Free Induction Decay (FID)** — è la base del segnale utilizzato per la **ricostruzione dell’immagine di risonanza magnetica**.
#### Tempi di rilassamento e loro importanza clinica
I **tempi T1 e T2** sono parametri fondamentali nella **metodologia clinica** applicata alla diagnostica per immagini.  
Essi consentono di distinguere tra diversi tipi di tessuti biologici in base alla loro capacità di rilasciare o trattenere energia magnetica.
In particolare:
- Il **T1** è influenzato dall’interazione tra protoni e ambiente circostante (rilassamento spin-reticolo);
- Il **T2** dipende dalle interazioni tra spin vicini (rilassamento spin-spin).

La misurazione di questi tempi consente di ottenere **contrasti diagnostici** differenti, fondamentali per la caratterizzazione tissutale in campo clinico e di laboratorio.
##### Tempo di rilassamento e ritorno all'equilibrio
Nel contesto della risonanza magnetica nucleare (RMN), il sistema dei protoni tende a ritornare alla **condizione di equilibrio magnetico** dopo l’eccitazione prodotta da un impulso di radiofrequenza (RF).  
Questo ritorno allo stato di equilibrio non è immediato, ma avviene nel corso di un intervallo di tempo specifico, definito **tempo di rilassamento**.
La **magnetizzazione longitudinale** (indicata come $M_{z}$), ), inizialmente ridotta a seguito dell’impulso RF, recupera progressivamente il suo valore di equilibrio $M_{0}$.
Il tempo necessario affinché $M_{z}$ raggiunga circa il **63% del suo valore di equilibrio** viene definito **tempo di rilassamento T1**, espresso matematicamente come: $$M_{z}(t) = M_{0} (1 - e^{-t/T_{1}})$$Questo parametro è fondamentale per descrivere la **sequenza di rilassamento T1**, ovvero il processo mediante cui la magnetizzazione longitudinale si ristabilisce.
##### Sequenza di rilassamento T2
La **magnetizzazione trasversale** (Mxy​), generata dall’impulso di radiofrequenza, non rimane stabile: dopo aver raggiunto il suo valore massimo, comincia a **decadere nel tempo**.  
Questo decadimento segue un andamento **esponenziale inverso**, fino a ridursi a zero.  
Il tempo necessario affinché Mxy​ diminuisca al **37% del valore iniziale** definisce il **tempo di rilassamento T2**, espresso come: $$M_{xy}(t) = M_{xy}(0)e^{-t/T_{2}}$$Il **T2** rappresenta quindi la perdita di coerenza delle fasi di precessione dei protoni (rilassamento spin-spin), mentre il **T1** riflette lo scambio di energia con l’ambiente circostante (rilassamento spin-reticolo).
Entrambi i tempi, T1 e T2, costituiscono le **sequenze fondamentali della risonanza magnetica**, utilizzate per la ricostruzione dell’immagine in base alle proprietà fisiche e biochimiche dei tessuti.
#### Significato fisico del rilassamento magnetico
Il fenomeno del rilassamento magnetico è il **processo mediante il quale il sistema dei protoni rilascia l’energia** precedentemente assorbita.  
In termini fisici, il rilassamento avviene perché il sistema tende a ristabilire la propria condizione di equilibrio dopo essere stato perturbato da:
1. Un **campo magnetico statico** (B0​), costante nel tempo;
2. Un **campo magnetico variabile** (B1​), generato dall’impulso RF.

Dopo l’eccitazione, il sistema deve **cedere l’energia assorbita**, che può essere trasferita:
- all’ambiente circostante (rilassamento spin-reticolo, T1);
- o ad altri spin vicini (rilassamento spin-spin, T2).
#### Architettura del sistema di risonanza magnetica
Un moderno sistema di risonanza magnetica è costituito da vari elementi essenziali che cooperano per generare, modulare e rilevare i segnali di risonanza:
1. **Magnete principale**  
    Genera il campo magnetico statico B0​, che determina l’allineamento dei protoni.  
    La stabilità e l’omogeneità di questo campo sono fondamentali per la qualità dell’immagine.
2. **Bobine a radiofrequenza (RF)**  
    Producono il campo magnetico oscillante B1​ necessario per eccitare i protoni.  
    Le stesse bobine fungono anche da ricevitori del segnale di rilassamento.
3. **Bobine di gradiente**  
    Generano variazioni spaziali controllate del campo magnetico, consentendo di codificare la posizione del segnale e quindi di ricostruire le immagini tridimensionali.
4. **Consola di controllo e acquisizione**  
    Coordina l’emissione e la ricezione dei segnali, gestisce la sequenza temporale degli impulsi e controlla l’elaborazione dei dati per produrre l’immagine finale.
#### Importanza dei parametri del campo magnetico
determinano la **risoluzione e la qualità dell’immagine diagnostica**.  
I parametri più importanti sono:
- **Intensità**: l’ampiezza del campo magnetico, espressa in Tesla (T);
- **Omogeneità**: la costanza del campo all’interno del volume di interesse;
- **Stabilità**: la capacità del campo di mantenere costante la propria intensità nel tempo.

Il **rapporto segnale/rumore (SNR)** è direttamente proporzionale all’intensità del campo magnetico.
Ciò significa che aumentando B0​ si ottengono immagini più nitide e dettagliate. Tuttavia, campi troppo elevati richiedono sistemi di schermatura e controllo più sofisticati
#### Valori tipici di campo magnetico
Nella pratica clinica e sperimentale si utilizzano campi magnetici di diversa intensità in base alla finalità diagnostica o di ricerca:
- **Basso campo**: 0.15 T−1.0 T(applicazioni di base o apparecchiature portatili);
- **Medio campo**: 1.5 T−3.0 T (standard per diagnostica clinica avanzata);
- **Alto campo**: 7.0 T (ricerca scientifica e imaging cerebrale ad alta risoluzione);
- **Ultra-alto campo**: fino a 11 T, utilizzato per studi di neuroimaging e ricerche di precisione in campo biofisico.

L’aumento del campo magnetico comporta un incremento della sensibilità e della risoluzione, ma anche una maggiore complessità nella gestione tecnica del sistema e nei fenomeni di rilassamento.
#### Omogeneità del campo magnetico
L’**omogeneità del campo magnetico** rappresenta un parametro fondamentale nella risonanza magnetica (RM), poiché influenza direttamente la qualità e la risoluzione dell’immagine.  
Il campo magnetico generato dal **solenoide principale** (indicato come B0​) deve essere **costante e uniforme** lungo tutta la sua estensione.  
In altre parole, in ogni punto della sezione del solenoide, l’intensità del campo magnetico deve mantenersi costante, con variazioni minime dell’ordine di parti per milione (ppm).
Ogni centimetro del solenoide deve quindi presentare lo stesso valore di B0​ affinché non si verifichino **perdite di segnale** o **distorsioni di immagine**.  
Oltre all’omogeneità spaziale, è essenziale la **stabilità temporale**: il campo non deve subire fluttuazioni di intensità nel tempo, ma deve mantenere il proprio valore durante l’intera acquisizione.
#### Volume di interesse e costanza del campo
Il **volume di interesse (VOI)** corrisponde alla regione anatomica oggetto di indagine.  
Questa porzione di tessuto deve essere investita da un campo magnetico B0​ che sia **statico, omogeneo e costante** per tutta la durata della sequenza di acquisizione.
La qualità del segnale e la precisione diagnostica dipendono fortemente da questa condizione di uniformità.  
Un campo magnetico non omogeneo o instabile determinerebbe artefatti e distorsioni nell’immagine finale, compromettendo l’analisi clinica.
#### Verifica e controllo del campo magnetico
Il controllo dell’uniformità e della stabilità del campo magnetico viene eseguito tramite appositi **phantom** di calibrazione, ovvero dispositivi di test di forma generalmente cilindrica o sferica.  
Questi phantom vengono inseriti all’interno del sistema di risonanza magnetica e sottoposti a indagini mirate per valutare:
- la **sensibilità** del sistema;
- le **prestazioni** in termini di intensità di campo;
- la **riproducibilità** delle immagini nel tempo.

Tali test sono eseguiti da **fisici medici** e **tecnici di radiologia** per verificare che non emergano anomalie o degradi prestazionali nel funzionamento del tomografo RM.
### Geometria e tecnologia del campo magnetico
La **geometria del campo magnetico** dipende dalla configurazione del magnete e dalla tecnologia di produzione del campo stesso.  
I magneti utilizzati nei sistemi di risonanza magnetica possono essere classificati in tre principali categorie:
1. **Magneti permanenti**
2. **Magneti resistivi**
3. **Magneti superconduttori**

Ciascun tipo presenta caratteristiche costruttive e prestazionali differenti, che influenzano l’intensità del campo generato, i costi di gestione e le applicazioni cliniche.
#### Magneti permanenti
I **magneti permanenti** sono realizzati in materiali ferromagnetici (come ferro, neodimio o leghe particolari) che, una volta magnetizzati, mantengono il proprio campo senza necessità di alimentazione elettrica esterna.  
Essi sono in grado di generare un campo magnetico B0​ stabile e omogeneo, ma di **bassa intensità**, generalmente **inferiore a 1 Tesla**.
Questi magneti vengono impiegati in apparecchiature RM dedicate a sezioni anatomiche specifiche (ad esempio per la risonanza magnetica dell’occhio o delle articolazioni), dove è sufficiente una minore profondità di penetrazione del campo.
Dal punto di vista costruttivo, i magneti permanenti possono presentare **forme ad anello o ad H**, e sono progettati per garantire la migliore uniformità possibile del campo magnetico pur in presenza di una struttura compatta.
#### Magneti resistivi
I **magneti resistivi** sono costituiti da **bobine di rame** attraverso le quali scorre corrente elettrica.  
L’intensità del campo magnetico generato è proporzionale alla corrente che attraversa le spire, secondo la legge: $$B_{0} \propto NI$$Dove:
- $N$: numero di spire del solenoide
- $I$: corrente elettrica

Sebbene i magneti resistivi possano produrre campi di intensità variabile (fino a circa 1–2 Tesla), presentano **elevati costi di gestione**, dovuti all’elevato consumo energetico e alla necessità di **raffreddamento costante** per evitare il surriscaldamento delle bobine.
Inoltre, tali sistemi richiedono una **manutenzione continua** e producono una dispersione termica significativa, che può influire sulla stabilità del campo magnetico.  
Nonostante ciò, offrono la possibilità di modulare l’intensità del campo in modo dinamico, rendendoli utili in determinate applicazioni sperimentali.
#### Magneti superconduttori
I **magneti superconduttori** rappresentano lo standard nei sistemi di risonanza magnetica ad alta intensità.  
Essi sfruttano il fenomeno della **superconduttività**, proprietà fisica per la quale alcuni materiali, al di sotto di una determinata temperatura critica, **annullano completamente la propria resistenza elettrica**.
Quando la temperatura scende sotto il valore di transizione $T_{c}$, la resistenza del materiale tende a zero.
Questo consente di mantenere la corrente elettrica nelle bobine **senza necessità di alimentazione esterna continua**, riducendo drasticamente il consumo energetico e permettendo di ottenere campi magnetici estremamente elevati (fino a **7–11 Tesla**).
Le bobine vengono raffreddate con **elio liquido** o **azoto liquido** per raggiungere temperature prossime allo zero assoluto (circa **4 K**).  
Grazie a queste caratteristiche, i magneti superconduttori offrono **grande stabilità, alta omogeneità e intensità di campo superiore**, risultando ideali per indagini diagnostiche ad alta risoluzione e studi di ricerca avanzata.
Questo permette al sistema di mantenere il flusso di corrente necessario per generare il campo magnetico **senza dissipazione di energia**.
I superconduttori utilizzati nei sistemi RM vengono raffreddati a circa **4 Kelvin** (circa **–269 °C**), grazie all’impiego di **elio liquido**.  
L’elio è circondato da uno strato di **azoto liquido**, che funge da **barriera termica** per ridurre la dispersione di calore tra l’ambiente esterno e il bagno criogenico interno.
##### Struttura a strati e isolamento termico
La configurazione tipica del magnete superconduttore è di tipo **cilindrico** o **solenoidale**, composta da più **strati concentrici**.  
Lo strato più interno contiene le **spire superconduttrici**, immerse nell’elio liquido.  
All’esterno di questo si trova uno strato di **azoto liquido**, che agisce come **isolante termico** per mantenere la temperatura interna costante.
Questa disposizione “a guscio” permette di evitare dispersioni termiche e garantisce la stabilità del campo magnetico generato.  
Il mantenimento dell’isolamento è fondamentale, poiché variazioni anche minime della temperatura potrebbero compromettere la superconduttività del materiale.
##### Fenomeno del Quenching
Uno dei fenomeni più critici nei magneti superconduttori è il **quenching**, ovvero la **perdita improvvisa della condizione di superconduttività** in una o più sezioni delle spire.  
Il quenching può essere causato da:
- un’anomalia meccanica nelle spire del conduttore;
- un difetto nei sensori termici;
- un aumento localizzato della temperatura;
- un malfunzionamento del sistema di isolamento criogenico.

Quando si verifica il quenching, la resistenza elettrica locale aumenta bruscamente, generando un rapido riscaldamento e una **liberazione di energia** che può essere significativa.  
In casi estremi, tale fenomeno può determinare un **rilascio violento di gas criogenici** o addirittura **un’esplosione della struttura del magnete**.
Per prevenire tali eventi, i sistemi RM sono dotati di **sensori di sicurezza** e **valvole di sfiato**, oltre a richiedere **manutenzione costante** e **monitoraggio continuo** della temperatura e della pressione criogenica.
##### Confronto tra le tipologie di magneti
Le principali differenze tra i tre tipi di magneti utilizzati nella risonanza magnetica (permanenti, resistivi e superconduttori) riguardano l’intensità di campo, i costi di gestione e la sensibilità diagnostica.

| Tipo di magnete | Alimentazione esterna               | Intensità di campo | Costo di gestione          | Qualità immagine |
| --------------- | ----------------------------------- | ------------------ | -------------------------- | ---------------- |
| Permanente      | Non necessaria                      | Bassa (<1 T)       | Basso                      | Limitata         |
| Resistivo       | Necessaria (corrente continua)      | Media (≈1–2 T)     | Alta                       | Buona            |
| Superconduttore | Non continua (dopo carica iniziale) | Alta (fino a 11 T) | Medio-alta (per criogenia) | Eccellente       |

I **magneti permanenti** offrono stabilità ma bassa intensità, mentre i **magneti resistivi** richiedono grande potenza elettrica.  
I **magneti superconduttori**, invece, garantiscono un campo stabile e intenso, ideale per ottenere **immagini ad alta risoluzione** e **miglior rapporto segnale/rumore**.
##### Il ruolo del magnete principale ($B_{0}$)
Il **magnete principale** ($B_0$) genera il campo magnetico statico uniforme che attraversa il corpo del paziente.  
Questo campo provoca l’allineamento dei protoni (soprattutto dell’idrogeno presente nei tessuti biologici), condizione essenziale per la successiva fase di eccitazione e rilassamento che dà origine al segnale di risonanza.
Il paziente, una volta posizionato nel magnete, si trova immerso nel campo B0​, che determina il livello energetico di riferimento del sistema.
##### Campi magnetici aggiuntivi: bobine a radiofrequenza (RF)
Oltre al campo magnetico statico, il sistema di risonanza magnetica utilizza **bobine a radiofrequenza (RF)**.  
Queste bobine generano **campi magnetici variabili ($B_1$)**, utilizzati per eccitare i protoni e portare il sistema in **risonanza**.  
Le bobine RF hanno una doppia funzione: agiscono sia come **trasmettitori** dell’impulso di energia, sia come **ricevitori** del segnale di rilassamento emesso dai tessuti.
Il segnale captato viene poi amplificato ed elaborato per la **ricostruzione dell’immagine**.
###### Bobine di gradiente
Per localizzare spazialmente il segnale proveniente dal volume anatomico di interesse, vengono impiegate le **bobine di gradiente**.  
Queste bobine generano **campi magnetici lineari** che variano lungo le tre direzioni spaziali ortogonali:
- asse **Z** (longitudinale),
- asse **X**,
- asse **Y**.

Il campo magnetico totale può quindi essere espresso come: $$B(x,y, z) = B_{0} + G_{x}x + G_{y}y + G_{z}z$$Dove $G_{x}, G_{y}, G_{z}$ rappresentano i **gradienti di campo** applicati rispettivamente lungo i tre assi.
##### Disposizione e funzionamento delle bobine di gradiente
Le **bobine di gradiente** lungo l’asse **Z** sono generalmente di forma **circolare** e disposte in modo simmetrico.  
La corrente che attraversa tali bobine crea un campo che varia linearmente lungo la direzione longitudinale, utile per selezionare sezioni del corpo in base alla profondità.
Le bobine di gradiente lungo gli assi **X** e **Y**, invece, hanno una geometria più complessa, spesso a **cella rettangolare** o a “cestello”.  
Esse generano campi che variano trasversalmente e permettono di codificare le informazioni spaziali nelle direzioni orizzontale e verticale.
Combinando le tre coppie di bobine (X, Y, Z), il sistema è in grado di **indirizzare selettivamente la magnetizzazione** lungo un piano specifico, consentendo la **ricostruzione tridimensionale** dell’immagine anatomica.
In sintesi, la catena funzionale di un sistema di risonanza magnetica comprende:
1. **Magnete principale ($B_0$)** – genera il campo statico uniforme.
2. **Bobine a radiofrequenza (RF)** – eccitano i protoni e rilevano il segnale.
3. **Bobine di gradiente** – forniscono l’informazione spaziale.
4. **Sistema di elaborazione** – trasforma il segnale ricevuto in immagine diagnostica.

L’interazione tra questi elementi permette di ottenere **immagini ad alta risoluzione** e di analizzare le **caratteristiche tissutali** a livello molecolare, fondamentale per la diagnosi clinica e la ricerca biomedica.
##### Eccitazione del sistema e orientamento delle bobine
Durante l’acquisizione di immagini in **risonanza magnetica (RM)**, il sistema viene eccitato mediante **bobine disposte lungo i tre assi cartesiani** principali: **Z**, **X** e **Y**.  
Ogni bobina genera un campo magnetico variabile che agisce in una direzione specifica.  
L’eccitazione lungo un determinato asse produce un segnale che è **proprio e univoco** per quella direzione spaziale, poiché ogni piano di stimolazione corrisponde a una **specifica sezione anatomica**.
Questa relazione diretta tra eccitazione e risposta consente di **identificare la posizione spaziale** del segnale e di **ricostruire l’immagine finale**.  
Il principio fondamentale alla base di questo processo è che **a differenti eccitazioni corrispondono differenti piani di acquisizione**, ognuno dei quali contribuisce alla formazione dell’immagine tridimensionale complessiva.
In sintesi, la possibilità di eccitare il sistema lungo più direzioni e di registrare selettivamente la risposta da ciascun piano consente la **ricostruzione tridimensionale del volume di interesse** (ad esempio, un organo o un distretto corporeo specifico).
##### Bobine a radiofrequenza (RF): struttura e funzione
Le **bobine a radiofrequenza (RF)** svolgono un ruolo fondamentale nella risonanza magnetica, poiché funzionano sia come **trasmettitori** che come **ricevitori** del segnale.  
Durante la fase di trasmissione, le bobine RF generano un campo magnetico oscillante ($B_1$) che induce la **risonanza dei protoni** nel volume anatomico esaminato.  
Durante la fase di ricezione, invece, captano le **onde elettromagnetiche emesse** dai protoni che tornano allo stato di equilibrio, rilevando così il **segnale di rilassamento**.
In termini fisici, l’interazione tra campo magnetico statico ($B_0$) e campo di radiofrequenza ($B_1$) può essere rappresentata come: $$\vec{B}_{\text{tot}} = \vec{B}_{0} + \vec{B}_{1}(t)$$Dove:
- $\vec{B}_{0}$: campo statico generato dal magnete principale
- $\vec{B}_{1}(t)$: campo variabile prodotto dalla bobina RF durante l'impulso di eccitazione
##### Posizionamento delle bobine RF e volume di interesse
Le bobine a radiofrequenza devono essere **posizionate il più vicino possibile al volume anatomico di interesse**, per ottimizzare il **rapporto segnale/rumore (SNR)** e massimizzare la sensibilità del sistema.  
In generale, quanto più la bobina è prossima al tessuto da analizzare, tanto più elevata sarà la qualità del segnale rilevato.
Le configurazioni delle bobine RF possono variare a seconda della regione anatomica da studiare:
- **Bobine di volume**: coprono interamente il distretto corporeo (ad esempio testa, torace o addome) e generano un campo uniforme.
- **Bobine di superficie**: vengono poste in prossimità di aree specifiche (come ginocchio, polso o regione cervicale) e offrono un’elevata sensibilità locale, a scapito però dell’omogeneità.

Nel caso in cui sia necessario esaminare aree più ampie o profonde, vengono utilizzate **bobine combinate o multicanale**, che consentono una copertura completa mantenendo una buona qualità di segnale.
##### Adattamento delle bobine RF a scenari specifici
Le tecnologie di risonanza magnetica permettono di personalizzare la configurazione delle bobine RF in base al tipo di indagine clinica.  
Ad esempio, nel caso di **risonanza magnetica fetale**, vengono impiegate **bobine dedicate** progettate per adattarsi alla superficie del **paziente materno**.
In tale contesto, la bobina non viene posizionata direttamente sul feto, ma sulla regione addominale della madre, in modo da **captare indirettamente** il segnale proveniente dal feto stesso.  
Questo tipo di configurazione presenta un **rapporto segnale/rumore inferiore** rispetto a quello ottenuto con bobine strettamente localizzate, tuttavia è sufficiente per ottenere **immagini clinicamente utili** e sicure sia per la madre che per il bambino.
Le bobine fetali sono generalmente più leggere, flessibili e adattabili alle variazioni anatomiche del corpo materno, garantendo comunque una **distribuzione omogenea del campo di radiofrequenza**.
##### Principi di acquisizione e ricostruzione dell'immagine
Grazie alla combinazione tra **bobine di gradiente** e **bobine a radiofrequenza**, il sistema di risonanza magnetica è in grado di acquisire e ricostruire immagini ad alta risoluzione.  
Ogni impulso di eccitazione RF, applicato in combinazione con specifici gradienti di campo, seleziona un piano spaziale distinto.  
La **somma dei segnali** provenienti dai diversi piani, elaborata attraverso algoritmi di trasformazione (come la **Trasformata di Fourier**), permette la **ricostruzione tridimensionale** dell’immagine anatomica.
Il processo può essere sintetizzato come segue:
1. Applicazione del campo statico B0B_0B0​ per allineare i protoni.
2. Eccitazione mediante impulso RF ($B_1$).
3. Emissione del segnale di rilassamento da parte dei protoni.
4. Codifica spaziale tramite gradienti ($G_x, G_y, G_z$).
5. Ricostruzione dell’immagine con trasformazioni matematiche.