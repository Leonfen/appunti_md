# Curva sforzo-deformazione ($\sigma-\epsilon$)
Con il professore avete probabilmente già visto una curva del tipo sforzo-deformazione, chiamata anche **curva** $\sigma-\epsilon$
Questa curva presenta solitamente due tratti principali:
1. **Tratto elastico lineare**
2. **Tratto plastico** (non lineare)
## Comportamento elastico
Il termine "elastico" richiama l’immagine di un elastico: finché il materiale viene deformato entro certi limiti, esso ritorna al suo stato iniziale una volta rimosso il carico. Questo comportamento si verifica per deformazioni inferiori a: $$\epsilon < 0.002 \quad \text{(cioè 0.2\%)}$$Finché si rimane sotto questo valore, il materiale rientra nella **regione elastica**. In pratica, quando rimuovete il carico, il materiale **torna alla sua forma originaria** senza danni permanenti.
## Comportamento plastico
Il punto in cui il materiale inizia a deformarsi in maniera permanente si chiama **limite di snervamento**, indicato con $\sigma_{y}$ (sigma yield). Superato questo valore, il materiale entra nella **regione plastica**. Da qui in poi, anche rimuovendo il carico, il materiale **rimane deformato permanentemente**.
Un esempio pratico: se piegate leggermente una gruccia metallica per abiti, essa torna nella posizione originale (comportamento elastico). Tuttavia, se la piegate oltre una certa soglia, non tornerà più come prima (comportamento plastico).
Riassumendo:
- Se $\epsilon < 0.002$: **comportamento elastico**
- Se $\epsilon > 0.002$: **comportamento plastico**
## Rilevanza in medicina
Perché questi concetti ingegneristici sono utili in medicina?
Immaginate di progettare una protesi d'anca: questa non è una struttura teorica, ma qualcosa che sarà effettivamente **impiantato** all’interno di un corpo umano. Di conseguenza, bisogna assicurarsi che il materiale scelto:
- Non si deformi eccessivamente sotto carico.
- Abbia una durata nel tempo.
- Sia resistente alla corrosione e all’usura.
Inoltre, bisogna considerare la distribuzione dei carichi, per esempio nella **coppa acetabolare** o nella **testa femorale**, affinché la protesi funzioni correttamente senza causare danni ai tessuti circostanti.
### Carico applicato su una protesi e comportamento meccanico
Immaginiamo di applicare un carico su una protesi, come nel caso dello **stelo femorale**. Se il carico applicato risulta eccessivo, si può raggiungere un punto critico della curva sforzo-deformazione, fino a portare il materiale alla **rottura**.
Questo è uno degli scopi dell’utilizzo della curva sforzo-deformazione: prevedere il comportamento del materiale in funzione dei carichi applicati. In ambiti dove non ci sono ingegneri specializzati, è essenziale avere una comprensione anche qualitativa di queste curve, poiché anche un carico apparentemente banale, come il **peso del corpo umano**, può diventare critico per certi materiali impiantabili.
#### Sollecitazioni meccaniche naturali e artificiali
Non si tratta solo delle sollecitazioni indotte da dispositivi artificiali come le protesi. Anche il **corpo umano stesso** ha una resistenza meccanica che può essere superata. Per esempio, in caso di caduta, l’energia trasmessa all’osso può superare il limite elastico, causando **fratture**. Se invece ci si mantiene entro piccole deformazioni, il corpo (come un materiale elastico) può recuperare senza danni permanenti.
Finché siamo all’interno del **campo elastico**, la deformazione è reversibile. Oltre quella soglia, ci troviamo nel **campo plastico**, dove il danno diventa permanente.
## Analisi della curva semplificata
Per semplicità didattica, spesso si utilizza una curva meccanica semplificata, utile per distinguere tra materiali metallici e non metallici. Questo tipo di rappresentazione evita l’utilizzo di modelli matematici più complessi come l’interpolazione di curve o modelli non lineari, che, pur essendo precisi, risultano poco pratici in contesti clinici o di base.
### Definizione della deformazione ingegneristica
La **deformazione ingegneristica** è definita come: $$\epsilon = \frac{L - L_{0}}{L_{0}}$$Dove:
- $L_{0}$ è la lunghezza iniziale del campione
- $L$ è la lunghezza del campione durante la prova
Questa formula consente di quantificare quanto un materiale si è deformato rispetto alla sua dimensione originaria.
### Semplificazione del modello: retta elastica e retta plastica
Per interpretare il comportamento del materiale, si possono utilizzare due rette che rappresentano:
- Il comportamento elastico per $\epsilon < 0.002$
- Il comportamento plastico per $\epsilon > 0.002$
Quindi: 
- Se $x < 0.002$, si utilizza l'equazione della retta elastica
- Se $x \geq 0.002$ si utilizza l'equazione della retta plastica.
### Punto di Snervamento (punto B) e la discontinuità
Un punto particolarmente delicato è il **punto B**, che rappresenta il passaggio tra la curva elastica e quella plastica. In teoria, le due curve dovrebbero avere lo stesso valore in quel punto, ma in pratica, a causa della semplificazione della curva, si genera una **discontinuità numerica**.
Il motivo è che nella realtà esiste un **tratto instabile** tra i due comportamenti, che viene ignorato nel modello semplificato. Questa discontinuità può causare una lieve discrepanza nei calcoli. Per ovviare a ciò, si consiglia di usare l’equazione della **retta plastica** anche per il punto B.
#### Nomenclatura dei punti e calcoli del limite di snervamento
Il punto di snervamento si indica generalmente con $\sigma_{y}$​, mentre il punto di rottura viene indicato con $\sigma_{R}$ o $\sigma_{C}$​, a seconda dei testi.
Per calcolare il valore di snervamento, si parte dal valore di deformazione xxx espresso come strain. Ad esempio: $$\sigma_{Y} = 0.002$$La **tensione di snervamento** ($\sigma_{Y}$) si può ottenere da una relazione del tipo: $$\sigma_{Y} = E \cdot\epsilon_{Y}$$Dove:
- $E$ è il modulo di Young del materiale
- $\epsilon_{Y}$ è la deformazione al limite elastico
Analogamente, il punto di rottura può essere indicato con: $$\sigma_{R} = \sigma_{n} = C \cdot\epsilon^n$$Dove $C$ e $n$ sono parametri dipendenti dal materiale, generalmente forniti in letteratura o durante esercizi guidati. 
### Calcolo semplificato del punto di snervamento
In alcune esercitazioni, uno studente ha calcolato il **punto di snervamento** passando da un punto noto sulla curva e risolvendo un sistema di equazioni. Questo metodo richiede di sostituire i valori, semplificare e ricavare il valore cercato con vari passaggi matematici.
Per facilitare il processo, vi propongo un approccio diretto: utilizziamo una **formula semplificata** in cui, dato il valore della deformazione critica pari a $\epsilon = 0.002$, si può calcolare il punto di snervamento in modo immediato. 
> **Obiettivo: rendere intuitivo il calcolo del punto di snervamento e applicare lo stesso principio anche per la rottura**.

### Carico massimo sostenibile dalla protesi
Quando si valuta il comportamento meccanico di una **protesi**, ci si chiede: _qual è il carico massimo che posso applicare affinché la protesi non subisca deformazioni permanenti?_.
Questo carico corrisponde al **limite di snervamento**. Una volta superato tale valore, il materiale entra nel **comportamento plastico**: anche se il carico viene rimosso, la deformazione **rimane permanente**.
Il calcolo può essere espresso, ad esempio, come: $$\sigma_{Y} = k \cdot\epsilon^n$$Dove:
- $\sigma = 0.002$
- $n$ è un esponente specifico per il materiale (ad es. $n = 0.18$)
Applicando il calcolo: $$\sigma_{Y} = 0.002^{0.18} \approx \text{valore numerico da determinare}$$Il concetto è valido per **qualsiasi materiale**, che sia osso, titanio, magnesio, leghe cromo-cobalto, oro, ecc. Superare questo limite comporta **deformazione permanente**.
#### Esempio numerico: quando il materiale supera il limite
Supponiamo di avere un materiale che ha una soglia elastica a circa **261 MPa**. Finché il carico applicato è inferiore a questo valore, il materiale ritorna alla sua forma iniziale dopo la rimozione del carico.
Ma se il carico supera i **261 MPa**, allora il materiale entra in **campo plastico**. 
##### Calcolo della tensione a rottura
Per calcolare la **tensione a rottura** si può usare una formula simile, con parametri specifici. Ad esempio, dato: $$\sigma_{R} = \epsilon^n \quad \text{con } \epsilon = 0.18$$Otteniamo, ad esempio: $$\sigma_{R} = 0.18^{0.18} \approx 587 \text{MPa}$$
> **Valori come $\sigma_{Y}$ e $\sigma_{R}$ vi saranno sempre forniti negli esercizi. Il metodo è semplice**

1. Inserite $\epsilon = 0.002$ per trovare il punto di snervamento
2. Inserite $\epsilon = n$ per trovare il punto di rottura
Questo permette di **mappare completamente** il comportamento del materiale sotto carico.
## Interpretazione grafica: ritorno elastico e deformazione plastica
Prendiamo ad esempio un carico di **100 MPa**: il materiale si deforma, ma resta **nel campo elastico**. Quando rimuovete il carico, il materiale torna al suo stato iniziale (deformazione nulla, tensione nulla).
Se invece si raggiungono **260 MPa**, si è ancora nel limite elastico, ma **prossimi alla soglia**. Superati i **261 MPa**, il materiale subisce una **deformazione plastica**.
In termini grafici:
- Nel campo elastico, il materiale segue una **linea retta iniziale**
- Una volta superato $\sigma_{Y}$, segue una **curva plastica**
- Alla rimozione del carico, il materiale **non torna alla linea originale**, ma segue un'altra traiettoria parallela, lasciando una **deformazione permanente**.
### Deformazione permanente e protesi mal progettata
Un errore nella progettazione di una protesi può portare a **deformazioni plastiche non volute**, anche se non si verifica la rottura del materiale.
Ad esempio, se si impianta una protesi tarata per reggere fino a **300 MPa**, ma il paziente ha una massa corporea che genera sollecitazioni superiori, la protesi si deformerà **permanentemente**, anche senza rompersi.
Questo rappresenta comunque un **fallimento clinico e biomeccanico**, poiché la funzionalità dell’impianto risulta compromessa. Serve quindi una valutazione accurata dei **carichi reali** rispetto alla **resistenza del biomateriale**.
### Resilienza e tenacità: oltre snervamento e rottura
Sono stati menzionati anche due ulteriori concetti:
- **Resilienza**: capacità del materiale di assorbire energia **senza deformazioni permanenti**, ovvero **nel campo elastico**.
- **Tenacità**: quantità totale di energia che il materiale può assorbire **prima della rottura**, includendo anche la fase plastica.
Questi concetti possono essere **visualizzati nell’area sottesa** dalla curva sforzo-deformazione:
- La **resilienza** è l’area sotto la porzione elastica della curva.
- La **tenacità** è l’area totale sotto la curva fino al punto di rottura.
#### Resilienza e tenacità: concetti fondamentali
I concetti di **resilienza** e **tenacità** sono fondamentali per comprendere il comportamento meccanico dei biomateriali. Entrambi derivano da considerazioni energetiche sulla curva **sforzo-deformazione** del materiale.
- **Resilienza**: rappresenta la quantità di energia che un materiale può assorbire **nel campo elastico**, senza riportare deformazioni permanenti.
- **Tenacità**: misura l’energia totale assorbita fino alla **rottura**, includendo sia il comportamento elastico sia quello plastico.
Dal punto di vista matematico, entrambe possono essere espresse come **aree sottese dalla curva** sforzo-deformazione: $$U = \int \sigma \, d\epsilon$$Dove $\sigma$ è la tensione e $\epsilon$ è la deformazione
#### Approccio geometrico: semplificazione della curva
Sebbene il calcolo rigoroso richiederebbe l'integrazione della curva reale, in ambito didattico o clinico si preferisce spesso **semplificare la curva** sostituendola con tratti lineari. Questa semplificazione permette di
- Calcolare l’area elastica come **triangolo azzurro**.
- Calcolare l’area plastica come **trapezio giallo** o altre forme semplici.
##### Esempio di calcolo
Se la curva viene semplificata con segmenti lineari, le aree possono essere calcolate con formule geometriche elementari:
- **Resilienza** $R$: area del triangolo sotto il tratto elastico: $$R = \frac{1}{2} \cdot \sigma_{Y} \cdot \epsilon_{Y}$$
- **Tenacità** $T$: somma dell'area elastica e plastica: $$T = R + \text{Area sotto il tratto plastico}$$
#### Modulo di Young e pendenza della curva
La **pendenza della curva** nel tratto iniziale (elastico) è direttamente collegata al **modulo di Young** $E$, che indica la **rigidezza del materiale**: $$\sigma = E \cdot \epsilon$$Un materiale con **modulo di Young maggiore** ha una curva più **pendente** e quindi è **più rigido**. Tuttavia, può anche rompersi per **deformazioni più piccole**.
##### Esempio comparativo:
- **Osso**: $E \approx 20-40\text{ GPa}$
- **Alluminio**: $E \approx 70 \text{ GPa}$
- **Acciaio**: $E \approx 210\text{ GPa}$
> Il modulo di Young dell’osso è molto più basso rispetto a quello dell’alluminio e dell’acciaio, che risultano quindi più rigidi ma anche potenzialmente più "pericolosi" se usati in protesi senza adeguata progettazione biomeccanica.
#### Applicazione clinica: curva per biomateriali
Le curve sforzo-deformazione dei materiali come **osso** e **protesi** possono essere molto diverse. Se una protesi ha una rigidezza molto più alta dell’osso, può trasferire il carico in modo scorretto, creando problemi clinici. Questo fenomeno è legato al concetto di **mismatch meccanico**.
> Esempio: se immaginiamo una lattina fatta in acciaio, avrebbe una resistenza ben maggiore del suo contenuto, ma questo potrebbe rappresentare un **rischio biomeccanico** in ambito protesico.

#### Concetto di Shear Stress
Alla fine è stato menzionato lo **"shear stress"** (tensione di taglio). Questo è un altro parametro meccanico importante: $$\tau = \frac{F}{A}$$Dove:
- $\tau$ è la **tensione di taglio**
- $F$ è la **forza tangenziale applicata**
- $A$ è **area della superficie** sulla quale la forza agisce
Nei biomateriali, la tensione di taglio è fondamentale ad esempio:
- nei **giunti osso-protesi**
- nelle **interfacce adesive**,
- nei **materiali polimerici** soggetti a torsione o flessione.
### Sollecitazione dell'osso e protesi in titanio
Nel caso di una protesi, ad esempio una **protesi d’anca in titanio**, dobbiamo considerare le sollecitazioni che si trasmettono all’osso sottostante. Se una protesi è troppo rigida o massiccia, e viene caricata con forze elevate, può causare una **distribuzione non omogenea delle forze**.
Un errore comune è pensare: “Compro una protesi in titanio, spendo di più, sarà sicuramente più resistente”. In realtà, **la maggiore rigidezza del titanio rispetto all’osso** può diventare un problema.
Il titanio è sì un materiale eccellente per molti aspetti, ma può generare fenomeni di **usura**, rilasciando **micro- o nano-particelle** nel corpo. Inoltre, l’eccessiva differenza di resistenza tra la protesi e l’osso porta al rischio che l’osso stesso, meno resistente, **non sopporti il carico**.
#### Effetto del carico e trasferimento di sollecitazioni
Quando si applica un carico alla protesi, questo viene trasmesso all’osso in modo **non uniforme**. L’osso potrebbe **non riuscire a supportare** localmente il carico applicato, causando fratture o deformazioni.
Questo fenomeno è noto come **effetto di stress shielding**: la protesi assorbe gran parte del carico, **impedendo all’osso di essere stimolato meccanicamente**, e causando con il tempo **riassorbimento osseo**.
#### Effetto della temperatura sui materiali
Un altro aspetto cruciale è il comportamento dei materiali al **variare della temperatura**.
Quando un materiale viene riscaldato:
- gli **atomi si allontanano tra loro**,
- il materiale diventa **più malleabile**,
- ma anche **meno resistente**.
Quindi, all’aumentare della temperatura:
- la **resistenza meccanica diminuisce**,
- la **deformabilità aumenta**.
##### Rappresentazione grafica
Possiamo rappresentare due curve sforzo-deformazione per lo stesso materiale:
- Una a temperatura ambiente (es. 20°C)
- Una a temperatura elevata (es. 120°C)
La seconda curva risulterà **più bassa e più appiattita**, segnalando la **riduzione di resistenza** con l’aumento della temperatura.
Questo concetto è importante perché un biomateriale, una volta **impiantato nel corpo**, è esposto alla **temperatura fisiologica** (circa 37°C), che può alterare leggermente le sue proprietà meccaniche, soprattutto se il materiale è sensibile alla temperatura.
### Esempi pratici di deformabilità per riscaldamento
Questo principio è osservabile anche in oggetti di uso quotidiano: una padella calda, un coperchio metallico o una bottiglia di plastica lasciata al sole diventano **più morbidi e deformabili**. Lo stesso può accadere ai **biomateriali**, se non scelti correttamente.
Perciò è importante tenere conto del comportamento termico dei materiali **prima dell’impianto**, soprattutto se soggetti a riscaldamenti locali (es. frizioni o attriti meccanici).
#### Deformazione: allungamento e snervamento
Durante un test di trazione su un campione (ad esempio una **barra cilindrica**), possiamo analizzare il comportamento del materiale:
1. Se la **deformazione rimane sotto il limite elastico**, il materiale ritorna alla sua forma originale al rilascio del carico.
2. Se si supera il **punto di snervamento**, il materiale non ritorna completamente: resta **una deformazione plastica**.
3. Continuando ad allungare, si arriva infine alla **rottura**.
##### Allungamento percentuale a rottura
Durante questo processo, il materiale **si allunga**, e tale allungamento può essere quantificato con: $$\text{Allungamento percentuale} = \frac{L_{f} - L_{0}}{L_{0}}\cdot 100$$Dove:
- $L_{0}$ è la lunghezza iniziale
- $L_{f}$ è la lunghezza finale al momento della rottura
Questo valore indica **quanto il materiale si è allungato** in percentuale rispetto alla sua dimensione iniziale.
##### Strizione percentuale
Oltre all’allungamento, un altro parametro importante è la **strizione percentuale**, che misura la **riduzione della sezione trasversale** del provino nel punto di rottura: $$\text{Strizione percentuale} = \frac{A_{0} - A_{f}}{A_{0}}\cdot 100$$Dove:
- $A_{0}$ è l'area della sezione iniziale
- $A_{f}$ è l'area della sezione finale dopo la rottura
Questo valore descrive quanto il materiale **si è assottigliato localmente**, indicativo della sua **duttilità**.
#### Deformazione e riduzione della sezione
Quando un materiale viene sottoposto a **trazione**, la sua **lunghezza aumenta** rispetto alla condizione iniziale. Questo allungamento comporta, per conservazione del volume, una **riduzione della sezione trasversale** del materiale.
Immaginiamo una barra sottoposta a trazione:
- mentre si **allunga**,
- la sua **sezione si restringe**.
Poiché il volume si conserva (niente si crea, niente si distrugge), ciò che guadagna in lunghezza, il materiale lo "perde" in spessore. Da qui nasce il concetto di:
- **Allungamento percentuale a rottura**: $$\text{Allungamento \%} = \frac{L_f - L_0}{L_{0}} \cdot 100$$
- **Strizione percentuale**: $$\text{Strizione \%} = \frac{A_{0} - A_{f}}{L_{0}} \cdot 100$$
Dove $L_{0}$ e $A_{0}$ sono lunghezza e area iniziali, mentre $L_{f}$ e $A_{f}$ sono lunghezza e area al momento della rottura.
#### Deformazione totale: somma di componenti elastiche e plastiche
Nel diagramma sforzo-deformazione semplificato, la **deformazione totale** di un materiale può essere considerata come la somma delle sue due componenti: $$\epsilon_{\text{totale}} = \epsilon_{\text{elastica}} + \epsilon_{\text{plastica}}$$Questo approccio è valido solo nel modello semplificato (lineare a tratti), e non in presenza di leggi non lineari o logaritmiche. Rappresenta un’altra utile **semplificazione ingegneristica** per l’analisi dei biomateriali.
#### Invariabilità del volume
Uno dei principi fondamentali della meccanica dei materiali è quello della **conservazione del volume** durante la deformazione plastica: $$V_{0} = V_{f}$$Poiché il volume iniziale $V_{0}$ è uguale al volume finale $V_{f}$, possiamo scrivere: $$A_{0} \cdot L_{0} = A_{f} \cdot L_{f}$$Questo significa che, se conosciamo tre di questi valori, possiamo sempre calcolare il quarto. Ad esempio, se sappiamo che la lunghezza finale è aumentata e conosciamo l’area iniziale, possiamo calcolare l’area finale ridotta.
### Durezza: concetto e misurazione
La **durezza** di un materiale rappresenta la sua **resistenza alla penetrazione** da parte di un corpo più duro. Si misura tramite prove specifiche in cui uno **strumento chiamato durometro** applica un carico attraverso un **penetratore**.
La durezza è inversamente proporzionale alla profondità di penetrazione:
- più un materiale è **duro**, meno il penetratore riesce a penetrare.
#### Tipi di prove di durezza
Esistono diverse **scale di durezza**, ognuna associata a un tipo di penetratore e formula di calcolo differenti:
- **Brinell**: penetratore sferico.
- **Rockwell**: penetratore conico o sferico.
- **Vickers**: penetratore piramidale in diamante.
- **Knoop** (meno comune, usato per materiali molto sottili).
La **forma del penetratore** influenza la profondità e la geometria dell’impronta, e quindi anche il tipo di formula da usare.
##### Correlazioni con la resistenza a rottura
In alcuni casi, esistono correlazioni empiriche tra la **durezza** e la **resistenza a rottura** ($\sigma_{R}$) di un materiale. Anche se la durezza non misura direttamente la resistenza meccanica, può essere un **indicatore approssimativo** della sua robustezza.
### Attrito nei biomateriali
L’**attrito** è la forza che **si oppone al moto relativo** tra due superfici a contatto. Nei biomateriali, questo concetto è fondamentale per comprendere:
- il comportamento delle **superfici articolari** (es. protesi d’anca o ginocchio),
- l’usura dei materiali impiantabili,
- la necessità di **lubrificazione biologica o artificiale**.
Anche se si applicano lubrificanti (come liquido sinoviale o materiali ingegnerizzati), **l’attrito non può essere annullato completamente**, ma solo ridotto.
#### Importanza dell'attrito nei biomateriali
L’**attrito** è una forza fondamentale nella biomeccanica: senza di esso, non saremmo nemmeno in grado di camminare, poiché i nostri piedi scivolerebbero costantemente sul terreno. L’attrito rappresenta una **resistenza allo scorrimento** tra due superfici in contatto.
##### Aspetti positivi e negativi
- In molti casi l’attrito è **benefico** (es. nella deambulazione).
- In altri casi, soprattutto nelle **protesi**, può causare **usura** o **compromettere la funzionalità** del dispositivo.
### Usura nelle protesi e formazione di detriti
Nel caso delle **protesi articolari** o anche dell’interazione tra **ossa naturali**, la mancanza o la riduzione del **cuscinetto cartilagineo** può causare un aumento dell’attrito, con conseguente **usura dei materiali**.
#### Cosa accade
- Le superfici si consumano.
- Si generano **particelle di materiale** (detriti).
- Queste particelle possono:
    - rimanere **nell’ambiente articolare**,
    - **migrare** nel corpo,
    - **interferire** con lo scorrimento naturale,
    - causare **reazioni infiammatorie** o complicazioni sistemiche (soprattutto se il materiale non è biocompatibile).
#### Grippaggio e interferenze meccaniche
Quando le particelle da usura si accumulano tra due superfici a contatto (es. osso-protesi), possono causare un fenomeno noto come **grippaggio**:  
il movimento che inizialmente era fluido diventa **irregolare**, **a scatti**, fino a bloccarsi del tutto.
Questo compromette:
- la **funzionalità della protesi**,
- il **comfort del paziente**,
- e può portare a **fallimento clinico** dell’impianto.
#### Ripresa dei concetti fondamentali
La lezione riprende i concetti già affrontati dal professore Catapano, con l’obiettivo di **semplificare e chiarire** le nozioni chiave legate alla:
- **resistenza** dei materiali,
- **durezza**,
- **usura**,
- **compatibilità con l’osso**.
Questi concetti saranno fondamentali per comprendere le differenze tra materiali come **acciaio, titanio, cromo-cobalto**, metalli nobili e altri biomateriali utilizzati nelle protesi.
## Metalli per uso biomedico
Quando si analizza un materiale, si fa riferimento alla sua **struttura interna**. Questa struttura può essere studiata a **diversi livelli di approfondimento**:
### Livelli di analisi strutturale
1. **Atomico**: organizzazione e legami tra gli atomi.
2. **Reticolare**: disposizione spaziale degli atomi (cristallinità).
3. **Microscopico**: grani cristallini visibili al microscopio.
4. **Macroscopico**: forma e comportamento visibile a occhio nudo.

> Ogni livello influenza il comportamento meccanico del materiale e, nel caso dei biomateriali, la loro **idoneità all’impianto**.

### Effetti della struttura interna sulle proprietà meccaniche
Il comportamento meccanico di un materiale osservato a livello macroscopico è **direttamente influenzato** da ciò che avviene ai livelli inferiori.
- A livello **microscopico**, possiamo osservare i **grani** o **cristalli**.
- A livello **atomico**, analizziamo il tipo di **legami chimici**:
    - covalenti,
    - metallici,
    - ionici,
    - intermolecolari.
La **scala di riferimento** va dai:
- **nanometri** ($10^{-9} \, \text{m}$) a livello atomico,
- fino ai **millimetri o centimetri** a livello macroscopico.
#### Esempio: struttura e prestazioni meccaniche
Un materiale con **struttura atomica compatta e ordinata** tenderà a essere più:
- **resistente**,
- **duro**,
- e meno **deformabile**.
Al contrario, una struttura con difetti, bordi di grano discontinui o legami deboli sarà:
- più **duttile**,
- ma meno **resistente** alla trazione o alla fatica meccanica.
> È quindi fondamentale comprendere come la **struttura interna** condizioni la **prestazione finale** di un biomateriale.

### Classificazione dei materiali in biomateriali
I materiali utilizzati in ambito biomedico si suddividono in tre **categorie principali**:
1. **Materiali metallici**  
    Composti da metalli puri o leghe metalliche, come acciaio, titanio, cromo-cobalto, ferro-nickel, ecc.
2. **Materiali ceramici**  
    Hanno struttura rigida e fragile. Lavorano bene a **compressione**, ma male a **trazione**. Un esempio naturale è lo **smalto dentale**, progettato per sopportare carichi compressivi.
3. **Materiali polimerici**  
    Sono plastici o gommosi. Rientrano in questa categoria molti tipi di **plastiche e gomme sintetiche**, usate anche per dispositivi impiantabili flessibili.
#### Legami e proprietà dei metalli
I **metalli** si caratterizzano per la presenza di **legami metallici**, in cui gli **elettroni sono condivisi** tra molti atomi e si muovono liberamente tra i nuclei. Questo conferisce ai metalli alcune proprietà fondamentali:
- **Alta conducibilità elettrica e termica**
- **Duttilità** e **resistenza meccanica**
- **Lucentezza superficiale**
- **Buona lavorabilità (soprattutto a caldo)**
> Quando vengono riscaldati, i metalli diventano **più malleabili**, poiché gli elettroni si muovono con maggiore libertà e i reticoli atomici scorrono più facilmente.
#### Proprietà dei ceramici e dei polimeri
##### Ceramici
- Resistenti a compressione
- Fragili sotto trazione
- Poco deformabili
- Esempi: ossido di zirconio, ossido di alluminio, vetroceramiche
##### Polimeri
- Alta deformabilità
- Bassa resistenza meccanica (ma variabile)
- Buona biocompatibilità in molte formulazioni
- Esempi: polietilene, silicone, PTFE
## Biocompatibilità dei materiali
Il concetto di **biocompatibilità** è centrale in ambito biomedico. Indica la **capacità di un materiale** di funzionare in un ambiente biologico **senza provocare reazioni avverse**, come infiammazione, rigetto o tossicità.
> Un materiale biocompatibile deve poter essere **inserito nel corpo umano** senza generare problemi immunologici o metabolici.

Tuttavia, la biocompatibilità **non è assoluta**: un materiale può essere ben tollerato **fino a una certa concentrazione**, ma causare danni se presente in quantità eccessive.
### Leghe metalliche e degradazione
I **metalli puri** sono raramente utilizzati nei dispositivi medici. Si preferiscono le **leghe metalliche**, poiché offrono:
- maggiore **resistenza meccanica**,
- miglior **resistenza alla corrosione**,
- proprietà fisiche modulabili.
Esempi di leghe:
- **Acciai inossidabili** (es. **stainless steel**): ferro + carbonio + cromo (≥ 10.5%)
- **Leghe di titanio**
- **Leghe cromo-cobalto**
#### Degradazione: usura, corrosione ed erosione
Quando un materiale impiantato viene sollecitato meccanicamente o chimicamente, può degradarsi in tre modalità principali:
1. **Usura** – per attrito tra superfici
2. **Corrosione** – reazione chimica con fluidi corporei (es. formazione di **ruggine** nei metalli ferrosi)
3. **Erosione** – rimozione meccanica da fluidi in movimento
##### Esempio: ruggine del ferro
Il ferro (Fe), in ambiente umido, reagisce con l'ossigeno formando **ossido di ferro** (ruggine), che si disgrega facilmente: $$\text{Fe} \rightarrow \text{Fe}_{2}\text{O}_{3}$$Questa **perdita di materiale** comporta:
- indebolimento strutturale,
- rilascio di **particelle metalliche tossiche** nel corpo.
#### Tossicità e quantità critica
Anche un materiale considerato **non tossico**, come **ferro o zinco**, può diventare **pericoloso se presente in eccesso**.
> Il corpo umano tollera piccole quantità di ferro o zinco, ma un’immissione elevata può causare **accumulo tossico**, **infiammazioni** o danni sistemici.

Quindi la **biocompatibilità dipende anche dalla quantità rilasciata nel tempo**, soprattutto in caso di usura o corrosione del materiale impiantato.
##### Soluzione: acciai inossidabili e leghe speciali
Per contrastare la corrosione, si utilizzano leghe **inossidabili**. Ad esempio: $$\text{Stainless steel} = \text{Fe} + \text{C} + \text{Cr} \quad (\geq 10.5\%)$$L’aggiunta di **cromo** crea uno strato protettivo di ossido che **impedisce la corrosione** superficiale.
> Questo rende gli acciai inossidabili ideali per dispositivi biomedici come **viti ossee, placche, stent e impianti ortopedici.**

##### Problema della corrosione dell'acciaio
L’**acciaio comune**, se esposto all’ambiente (aria, umidità, fluidi), **si ossida** facilmente, formando la ben nota **ruggine**. Questo processo compromette la **resistenza meccanica** e la **durata del materiale**, rendendolo inadatto per applicazioni sensibili come i dispositivi impiantabili.
La reazione di ossidazione del ferro può essere semplificata come: $$\text{Fe} + O_{2} + \text{H}_{2}O \rightarrow Fe_{2}O_{3} \cdot xH_{2}O$$Questa formazione di ossido di ferro (ruggine) è **porosa e instabile**, facilitando la progressione della corrosione.
##### Invenzione dell'acciaio inossidabile
Per ovviare al problema della ruggine, è stato sviluppato l’**acciaio inossidabile**, o _stainless steel_, che si distingue per la sua **elevata resistenza alla corrosione**. Questo risultato si ottiene grazie all’aggiunta di **cromo** (Cr) e talvolta altri elementi in lega (come **nichel**, **molibdeno**).
> Il cromo, a contatto con l’ossigeno, forma uno **strato passivante** di ossido di cromo (Cr₂O₃), compatto e stabile, che **blocca ulteriori reazioni di ossidazione**.

La composizione tipica di un acciaio inossidabile è: $$Fe + \geq 10.5\% \, Cr + C + (\text{altri elementi})$$
##### Acciaio inossidabile in ambito domestico e biomedico
Un esempio quotidiano di acciaio inossidabile sono le **pentole da cucina**, le quali non si arrugginiscono proprio grazie alla presenza del cromo nella lega. L’utilizzo in ambito domestico è legato alla sicurezza alimentare: nessuno vorrebbe mangiare “spaghetti al pomodoro e ruggine”.
Allo stesso modo, **l'impiego dell'acciaio inossidabile in medicina** è motivato dalla necessità di evitare:
- rilascio di **ioni metallici tossici** nel corpo,
- perdita di massa del dispositivo,
- insorgenza di fenomeni infiammatori cronici.
##### Limiti dell'acciaio inossidabile in medicina
Non tutti i tipi di acciaio inossidabile sono **biocompatibili**. Solo alcune classi selezionate (es. **AISI 316L**) sono adatte per l’uso interno al corpo umano, in quanto offrono:
- elevata **resistenza alla corrosione nei fluidi fisiologici**,
- buona **tollerabilità biologica**,
- **assenza di rilascio eccessivo di ioni** (come nickel o cromo).

> Un acciaio adatto per pentole potrebbe **non essere adatto per impianti ossei**, poiché la condizione interna del corpo è molto più aggressiva dal punto di vista chimico e biologico.