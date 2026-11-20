# Sensori di forza resistivi: principi e applicazioni
## Introduzione ai sensori di forza resistivi
Oggi approfondiremo i sensori estensivi, noti in inglese come _strain gauges_, utilizzati principalmente per misurare la forza. Questi sensori appartengono alla categoria dei sensori resistivi, il che significa che funzionano come resistori la cui resistenza varia in risposta a uno sforzo meccanico applicato. In sostanza, la forza esercitata su questi dispositivi modifica le loro proprietà geometriche, alterando le dimensioni del materiale resistivo e, di conseguenza, la resistenza.
## Principio di funzionamento
Quando si applica una forza su un materiale conduttivo, come un metallo o un semiconduttore, la sua resistenza dipende dalla geometria dell'elemento stesso. Allungare o comprimere il materiale causa una variazione nella lunghezza e nella sezione trasversale, cambiando quindi la sua resistenza. Questo effetto è noto come **effetto resistivo**, ed è alla base del funzionamento dei sensori di forza resistivi.
In formula, possiamo descrivere la variazione di resistenza $R$ come una funzione della lunghezza $L$ e della sezione trasversale del materiale. Quando il sensore si allunga, ad esempio, la resistenza aumenta; al contrario, se viene compresso, la resistenza diminuisce. Questo fenomeno è simile a quello dei sensori termoresistivi, che modificano la resistenza in risposta alla temperatura. Nel caso dei sensori di forza, invece, la resistenza varia per effetto dello sforzo meccanico.
## Misura della forza tramite la variazione di resistenza
Registrando la variazione di resistenza, è possibile determinare l'entità della forza applicata. Quando il sensore subisce una deformazione, possiamo risalire alla forza responsabile di tale cambiamento. Tuttavia, è importante considerare che un singolo elemento resistivo può rispondere a diverse variabili fisiche, come la luce o la temperatura, oltre alla forza. Questo significa che bisogna gestire con attenzione le interferenze dovute ad altre grandezze fisiche, come la temperatura, che possono influenzare la misura e introdurre errori. Tali errori vengono compensati successivamente nell'elaborazione dei dati.
### Applicazioni in campo biomedico
I sensori resistivi sono ampiamente utilizzati anche in ambito biomedico. Un esempio è la loro applicazione per misurare la pressione cardiovascolare o il tasso di respirazione, posizionando il sensore a contatto con la cassa toracica. Inoltre, possono essere usati per monitorare le contrazioni uterine.
### Definizione di stress e strain
Per comprendere meglio il funzionamento di questi sensori, è necessario introdurre i concetti di **stress** e **strain**.
- **Stress**: Indicato con la lettera greca $\sigma$, lo stress è definito come la forza applicata per unità di area sull'oggetto. Si calcola con la formula $$\sigma = \frac F A$$Dove $F$ è la forza applicata ed $A$ è l'area su cui agisce
- **Strain**: lo strain, indicato con $\epsilon$, rappresenta la deformazione relativa dell'elemento resistivo causata dalla forza applicata. E' definito come al variazione della lunghezza $\Delta L$ rispetto alla lunghezza originale $L$: $$\epsilon = frac {\Delta L} L$$Dove $\Delta L$ è l'incremento di lunghezza e $L$ è la lunghezza nominale del materiale resistivo. 
### Struttura tipica di un sensore estensivo
Un sensore di forza resistivo è rappresentato simbolicamente come un resistore con due terminali, collegabile a un circuito elettrico. È generalmente realizzato con un filo sottile, disposto in una configurazione a serpentina. Questa particolare struttura consente al sensore di deformarsi principalmente lungo una sola direzione, che diventa così la direzione di sensibilità preferenziale. Quando si applica una forza lungo questa direzione, il sensore risponde con una variazione di resistenza; al contrario, le variazioni lungo le direzioni perpendicolari sono minime e trascurabili.
Questa progettazione assicura che il sensore sia principalmente sensibile alla forza applicata nella direzione orizzontale, riducendo l’influenza delle forze in altre direzioni e permettendo misure più accurate della deformazione.
## Sensori estensimetrici: funzionamento e classificazione
### Direzione di sensibilità nei sensori estensimetrici
I sensori estensimetrici sono progettati per essere sensibili principalmente lungo una sola direzione, chiamata **direzione di sensibilità**. Ciò significa che, quando si applica una forza, la deformazione del sensore lungo altre direzioni, come quella perpendicolare alla sensibilità (ad esempio, la direzione verticale), ha un impatto minimo sulla resistenza complessiva del dispositivo. Questo assicura che le variazioni di resistenza siano principalmente dovute alla deformazione lungo la direzione di sensibilità, riducendo al minimo l'influenza delle forze applicate in altre direzioni.
### Struttura dell'estensimetro
Il sensore estensimetrico è realizzato con una configurazione a serpentina di linee sottili, progettate in modo da rispondere alla deformazione principalmente lungo una direzione specifica. Quando viene applicata una forza sull'oggetto a contatto con il sensore, la struttura a serpentina si allunga o si comprime in base alla forza esercitata, provocando una variazione nella resistenza totale dell'elemento resistivo.
Questa disposizione a serpentina consente di misurare variazioni di resistenza causate esclusivamente dalla deformazione lungo la direzione di sensibilità, rendendo il sensore meno sensibile a deformazioni in altre direzioni.
### Sensori a contatto ed alimentazione esterna
Gli estensimetri appartengono alla categoria dei sensori a contatto, poiché devono essere posizionati direttamente a contatto con la superficie dell'oggetto che si intende misurare. Ad esempio, se il sensore viene utilizzato per monitorare il tasso di respirazione di una persona, va posto a contatto con la cassa toracica del paziente.
Inoltre, gli estensimetri richiedono una fonte di alimentazione esterna per funzionare. La variazione di resistenza generata dalla deformazione viene misurata collegando l'elemento resistivo a un circuito che converte il cambiamento di resistenza in un segnale di tensione proporzionale. Secondo la classificazione, questo tipo di sensore è un **sensore attivo resistivo** poiché necessita di un’alimentazione esterna, chiamata anche **segnale di eccitazione**.
### Materiali per estensimetri: metalli e semiconduttori
I sensori resistivi possono essere realizzati con diversi materiali. In particolare, è possibile utilizzare metalli o semiconduttori. Ciascun materiale presenta caratteristiche specifiche che lo rendono adatto a particolari applicazioni e contesti, e la scelta tra metalli e semiconduttori può influire sulla sensibilità e sulla precisione del sensore.
### Stress e Strain: definizioni e relazioni
Per comprendere meglio il funzionamento dei sensori estensimetrici, è necessario definire due grandezze fondamentali:
- **Stress**: Lo stress, indicato con σ, rappresenta la forza applicata per unità di area e si calcola con la formula: $$\sigma = \frac F A$$Dove $F$ è la forza applicata e $A$ l'area dell'oggetto su cui agisce la forza
- **Strain**: Lo strain, indicato con $\epsilon$, rappresenta la deformazione relativa dell'oggetto e si calcola come la variazione della lunghezza $\Delta L$ rispetto alla lunghezza originale $L$: $$\epsilon = \frac {\Delta L}L$$Dove $\Delta L$ è l'incremento di lunghezza e $L$ è la lunghezza iniziale dell'elemento. 
#### Legge di Hooke e modulo di elasticità
Esiste una relazione fondamentale tra stress e strain, che consente di collegare la deformazione all’entità della forza applicata. Questa relazione è descritta dalla **Legge di Hooke**, la quale afferma che lo stress è proporzionale allo strain e che la costante di proporzionalità è chiamata **modulo di elasticità** o **modulo di Hooke**, indicato con $E$: $$\sigma = E \cdot \epsilon$$Dove $E$ dipende dal materiale utilizzato e, purtroppo, anche dalla temperatura. Questa dipendenza dalla temperatura rappresenta una potenziale fonte di errore nella misura, in quanto il modulo di Hooke può variare al variare delle condizioni termiche.
### Linearità e zona elastica nei sensori estensimetrici
#### Importanza della linearità fra Stress e Strain
La proporzionalità lineare tra **stress** (sforzo) e **strain** (deformazione) è una caratteristica desiderata nei sensori, poiché assicura un comportamento prevedibile e affidabile. Tuttavia, la linearità dipende dal tipo di materiale e tende a mantenersi solo entro un certo intervallo di stress. Superato un certo livello di stress, la relazione tra stress e strain perde linearità, rendendo il sensore meno affidabile. Pertanto, per la maggior parte delle applicazioni, si opera entro questo **range lineare**.
Esiste anche un limite massimo di stress che un estensimetro può sopportare senza danneggiarsi. Applicare un livello di stress troppo elevato può portare alla rottura del sensore, rendendolo inutilizzabile e richiedendo la sua sostituzione. Per evitare questi problemi, è necessario assicurarsi che l’estensimetro operi entro la **zona elastica**.
#### Zona elastica e limite di linearità
La **zona elastica** è la regione in cui stress e strain sono proporzionali e la relazione tra di essi rimane lineare. Al di fuori di questa zona, per stress crescenti, la linearità si perde e si entra in una fase non lineare che può eventualmente condurre alla rottura del dispositivo.
La zona elastica è delimitata da un valore chiamato **limite elastico**, che rappresenta il massimo stress applicabile mantenendo il comportamento elastico del materiale. Al di sotto di questo limite, il materiale ritorna alla sua forma originale una volta rimosso lo stress, garantendo la **reversibilità** del sensore. Se invece si supera il limite elastico, il sensore non recupera la sua forma originale, compromettendo le misurazioni future. Un ulteriore aumento dello stress può infine causare la rottura del dispositivo.
#### Variazione di resistenza e misura dello stress
Nei sensori resistivi, la variazione della resistenza è direttamente correlata alla variazione di lunghezza (e quindi alla deformazione) del sensore. Grazie alla **legge di Hooke**, che descrive la linearità tra stress e strain, possiamo risalire allo stress applicato misurando la variazione di resistenza. La legge di Hooke consente dunque di misurare lo stress applicato tramite la deformazione e la corrispondente variazione di resistenza, facilitando una misura accurata della forza applicata.
## Gage Factor: sensibilità del sensore
### Definizione del Gage Factor 
Il **Gage Factor** (o fattore di estensione) è un parametro fondamentale nei sensori estensimetrici e rappresenta la sensibilità del sensore alla deformazione. Viene definito come il rapporto tra la **variazione frazionaria della resistenza** e la **variazione frazionaria della lunghezza** (strain) del sensore: $$\text{Gage Factor} = \frac{\Delta R / R}{\Delta L / L}$$Dove $\Delta R$ è la variazione della resistenza e $\Delta L$ è la variazione della lunghezza del sensore. 
#### Significato del Gage Factor
Un Gage Factor elevato indica che una piccola variazione di lunghezza comporta una grande variazione di resistenza, rendendo il sensore più sensibile alla deformazione. Al contrario, un Gage Factor basso implica che a una stessa variazione di lunghezza corrisponde una variazione ridotta della resistenza, riducendo la sensibilità del sensore.
In generale, un **Gage Factor elevato** è preferibile poiché rende il sensore più sensibile e preciso nelle misurazioni. Questo è particolarmente utile in applicazioni dove è importante rilevare anche piccole variazioni di forza o deformazione.
#### Relazione fra Gage Factor e deformazione
Utilizzando il Gage Factor, possiamo esprimere la variazione frazionaria della resistenza in funzione della deformazione. La relazione diventa: $$\frac{\Delta R}R = \text{Gage Factor} \times \frac{\Delta L} L$$Questa equazione descrive come la variazione di resistenza è direttamente proporzionale alla deformazione, permettendo di determinare la forza applicata misurando la variazione di resistenza.
## Analisi e sensibilità dei sensori estensimetrici
### Relazione fra Stress, Strain e modulo di elasticità
Abbiamo definito la legge di Hooke, che stabilisce una relazione lineare tra **stress** (sforzo) e **strain** (deformazione) nella **zona elastica** del materiale. La legge si esprime come: $$\sigma = E \cdot \epsilon$$Dove: 
- $\sigma$ rappresenta lo stress, cioè la forza per unità di area. 
- $\epsilon$ rappresenta lo strain, cioè la deformazione relativa ($\frac{\Delta L}L$)
- $E$ è il modulo di elasticità o **modulo di Hooke**, una costante dipendente dal materiale. 
In un estensimetro, possiamo anche esprimere la variazione frazionaria della resistenza come funzione del **Gage Factor** ($G$), che rappresenta la sensibilità del sensore alla deformazione: $$\frac{\Delta R}{R} = G \cdot \epsilon$$
### Equazione della variazione di resistenza in funzione della forza
Combinando la legge di Hooke con la formula del Gage Factor, otteniamo una relazione tra la variazione di resistenza e la forza applicata. Sostituendo $\epsilon = \frac{\sigma}E = \frac{F}{A \cdot E}$ nell'equazione del Gage Factor, otteniamo: $$\frac{\Delta R}R = G \cdot \frac{F}{A\cdot E}$$Dove:
- $F$ è la forza applicata
- $A$ è l'area della sezione del dispositivo
- $E$ e $G$ sono proprietà note del materiale. 
Questa equazione mostra che la variazione frazionaria della resistenza dipende direttamente dalla forza applicata, rendendo possibile misurare la forza a partire dalla variazione di resistenza del sensore.
#### Equazione della resistenza totale del sensore
La resistenza totale del sensore in presenza di forza può essere scritta come: $$R = R_0 \cdot (1 + \frac{\Delta R}{R_0})$$Dove: 
- $R_0$ è la resistenza del dispositivo in assenza di forza
- $\frac{\Delta R}{R_0}$ rappresenta la variazione frazionaria della resistenza dovuta alla forza applicata. 
Sostituendo $\frac{\Delta R}{R_0}$ con l'espressione del Gage Factor, possiamo riformulare l'equazione come: $$R = R_0 \cdot (1 + G \cdot \frac{F}{A \cdot E})$$Questa formula esprime la **funzione di trasferimento** del sensore, ossia la relazione tra la forza applicata (input) e la resistenza del dispositivo (output).
##### Sensibilità del sensore e funzione di trasferimento
La **sensibilità** del sensore è data dalla pendenza della curva di risposta, ossia dalla derivata della resistenza rispetto alla forza: $$\text{Sensibilità} = \frac{dR}{dF} = \frac{R_0 \cdot G}{A \cdot E}$$Per aumentare la sensibilità del sensore, è quindi utile:
1. Aumentare il **Gage Factor** ($G$),
2. Ridurre l'**area** della sezione del dispositivo ($A$),
3. Utilizzare materiali con un **modulo di elasticità** ($E$) basso.
I sensori estensimetrici possono essere costruiti sia con materiali metallici sia con semiconduttori, con differenze nelle proprietà di sensibilità e resistenza.
##### Rappresentazione della funzione di trasferimento
La funzione di trasferimento del sensore viene spesso espressa come: $$R = R_0 \cdot (1 + X)$$Dove $X = G \cdot \frac{F}{A \cdot E}$ rappresenta il termine variabile in funzione della forza applicata, ovvero la quantità di ingresso del sistema. 
#### Realizzazione dei sensori estensimetrici: metalli e semiconduttori
##### Materali per sensori estensimetrici: metalli vs. semiconduttori
I sensori estensimetrici possono essere costruiti con due tipi principali di materiali: **metalli** e **semiconduttori**. Questi materiali influenzano le caratteristiche di resistenza e deformabilità del sensore.
- **Metalli**: I metalli sono caratterizzati da alta conducibilità elettrica e bassa resistenza, rendendoli materiali stabili e duraturi per la realizzazione di estensimetri.
- **Semiconduttori**: I semiconduttori, invece, hanno una minore conducibilità e una resistenza più elevata, risultando in un comportamento diverso e una sensibilità maggiore alle variazioni di deformazione.
##### Vantaggi e svantaggi dei sensori in metallo
I sensori estensimetrici metallici presentano alcune caratteristiche chiave:
- **Vantaggio**: Hanno una relazione altamente lineare tra variazione di resistenza ($\Delta R$) e variazione di lunghezza ($\Delta L$), il che garantisce una buona precisione nelle misurazioni. 
- **Svantaggio**: Il **Gage Factor** ($G$), parametro che definisce la sensibilità del sensore, è tipicamente basso per i metalli, con un valore intorno a 2. Ciò limita la sensibilità del sensore, soprattutto rispetto ai semiconduttori.
##### Vantaggi e svantaggi dei sensori in semiconduttori
Gli estensimetri a semiconduttore, di solito realizzati in silicio, offrono una sensibilità superiore:
- **Vantaggio**: Il Gage Factor dei semiconduttori è molto più alto, con valori compresi tra -100 e +150. Ciò significa che il sensore è fino a 50-75 volte più sensibile rispetto ai sensori metallici.
- **Svantaggio**: Il Gage Factor nei semiconduttori può essere sia positivo sia negativo, a seconda del materiale specifico. Questo comporta una variazione di resistenza che può aumentare o diminuire in base alla forza applicata, rendendo necessaria una configurazione accurata per ottenere letture corrette.
##### Direzione di sensibilità e installazione dei sensori
La direzione di sensibilità dell'estensimetro è un fattore cruciale durante l'installazione, poiché il sensore deve essere posizionato in modo tale che la forza o la deformazione avvenga lungo la sua direzione sensibile. In caso contrario, la misura non rifletterà correttamente l'entità della deformazione.
##### Applicazioni strutturali
Gli estensimetri trovano applicazioni importanti nel monitoraggio delle strutture, come ponti e edifici, per rilevare crepe o deformazioni causate da fattori come terremoti o degrado strutturale. Quando installati su una superficie con una crepa, l’estensimetro deve essere orientato lungo la direzione dell’apertura della crepa, per garantire che le variazioni di deformazione siano misurate correttamente.
Ad esempio, in un edificio che presenta crepe, il sensore viene posizionato con la direzione di sensibilità parallela alla direzione di potenziale allargamento della crepa. In questo modo, se la crepa si espande, l’estensimetro registra la deformazione e permette di monitorare lo stato di salute strutturale dell'edificio.
#### Sensibilità del sensore e funzione di trasferimento
Per valutare la sensibilità di un sensore estensimetrico, si considera la **funzione di trasferimento**, che rappresenta la relazione tra la forza applicata (input) e la resistenza del dispositivo (output). La curva di risposta ideale è lineare, con una pendenza che dipende dal Gage Factor e dalla configurazione del sensore.
- **Caso di G positivo**: Se il Gage Factor è positivo, la resistenza aumenta con l’aumentare della forza.
- **Caso di G negativo**: Se il Gage Factor è negativo, la resistenza diminuisce con l’aumentare della forza, indicando una pendenza decrescente.

## Considerazioni sui materiali: sensibilità e linearità
### Metalli vs. Semiconduttori
Come abbiamo visto, gli estensimetri possono essere realizzati in **metalli** o **semiconduttori**, ciascuno con vantaggi e svantaggi specifici:
- **Estensimetri metallici**: Presentano una **buona linearità** tra la variazione di resistenza e la deformazione (tipicamente con una non-linearità inferiore allo 0,1%). Tuttavia, hanno un **Gage Factor basso** (circa 2), limitando la sensibilità.
- **Estensimetri a semiconduttore**: Offrono una sensibilità molto più elevata grazie a un Gage Factor che varia tra -100 e +150. Tuttavia, la loro **linearità è inferiore** a quella dei metalli e richiede spesso una compensazione. Inoltre, i semiconduttori sono più costosi dei metalli, quindi la scelta del materiale dipende anche dal budget e dalle esigenze specifiche dell’applicazione.
### Applicazioni pratiche e criteri di scelta
Per applicazioni che richiedono alta sensibilità, come misurazioni di precisione, gli estensimetri a semiconduttore sono preferibili. Tuttavia, se l’applicazione richiede linearità e stabilità a lungo termine, come nel monitoraggio strutturale, gli estensimetri metallici sono più adatti.
In sintesi, la scelta tra metalli e semiconduttori implica un compromesso tra sensibilità, linearità e costo, da valutare attentamente in base all’utilizzo specifico del sensore.
#### Esempio pratico: calcolo della variazione di resistenza
Per comprendere meglio il funzionamento di queste equazioni, possiamo applicare un esempio pratico. In questo esercizio, utilizziamo le formule sopra menzionate per calcolare la variazione di resistenza in base alla forza applicata, considerando i parametri specifici di un materiale e la configurazione del dispositivo scelto.
#### Esercizio pratico: calcolo della variazione di resistenza in un estensimetro metallico
##### Descrizione del sistema
Immaginiamo di avere un **estensimetro metallico** fissato a un montante in **alluminio**. La sezione del montante ha una **geometria cilindrica** con un diametro esterno di 50 mm e un diametro interno di 47.5 mm, risultando in una struttura cava. L’estensimetro ha una **resistenza iniziale** $R_0$ (in assenza di stress) pari a 350 Ohm e un **Gage Factor** ($G$) di 2.1. Il **modulo di elasticità** dell’alluminio, noto anche come modulo di Young, è pari a 73 GPa (gigapascal), con "giga" che indica $10^9$.
In questo scenario, dobbiamo calcolare la **variazione di resistenza** dell'estensimetro quando viene applicata una forza corrispondente a un carico di 1000 kg sul montante. Questa forza causerà una deformazione dell'estensimetro, modificandone la resistenza.
##### Dati del problema
- **Resistenza iniziale** ($R_0$) = 350 Ohm
- **Gage Factor** ($G$) = 2.1
- **Modulo di elasticità** ($E$) = 73GPa = $73 \times 10^9$ Pa
- **Diametro esterno** ($D_{\text{est}}$) = 50mm
- **Diametro esterno** ($D_{\text{int}}$) = 47.5mm
- **Carico** = 1000Kg (che corrisponde a una forza peso $F$). 
##### Calcolo dell'area della sezione circolare
Poichè il montante è cavo, l'area della sezione resistente ($A$) si calcola come la differenza tra l’area del cerchio esterno e quella del cerchio interno: $$A = \pi (\frac{D_{\text{est}}}{2})^2 - \pi (\frac{D_{\text{int}}}{2})^2$$
##### Calcolo della forza peso applicata
La forza peso $F$ si ottiene moltiplicando la massa applicata per l'accelerazione gravitazionale $g ≈ 9.81\space m/s^2$: $$F = m \cdot g = 1000 \space kg \times 9.81 \space m/s^2 = 9810\text{N}$$
##### Calcolo dello stress
Lo stress $\sigma$ è definito come la forza per unità di area: $$\sigma = \frac F A$$
##### Calcolo dello strain
Lo strain $\epsilon$ è dato dalla legge di Hooke: $$\epsilon = \frac \epsilon E = \frac E {A \cdot E}$$
##### Calcolo della variazione di resistenza
La variazione frazionaria della resistenza $\frac{\Delta R}{R_0}$ è data dalla formula del Gage Factor: $$\frac{\Delta R}{R_0} = G \cdot \epsilon$$E quindi la variazione assoluta di resistenza $\Delta R$ sarà: $$\Delta R = R_0 \cdot G \cdot \epsilon$$
###### Conclusione dell'esercizio
Risolvendo l’equazione completa, possiamo determinare la variazione della resistenza $\Delta R$ dell'estensimetro in seguito ad applicazione della forza peso. 
##### Calcolo dell'area e dalla variazione di resistenza in un estensimetro metallico
###### Calcolo dell'area della sezione del montante
Consideriamo un estensimetro metallico applicato a un montante cilindrico in alluminio, che presenta un **diametro esterno** di 50 mm e un **diametro interno** di 47.5 mm, quindi una struttura cava. L’area della sezione resistente, data dalla differenza tra le aree delle sezioni circolari esterna e interna, si calcola come: $$A = \frac \pi 4 (D_{\text{est}}^2 - D_{\text{int}}^2)$$Dove: 
- $D_{\text{est}} = 50$mm
- $D_{\text{est}} = 47.5$mm
Sostituendo i valori: $$A = \frac \pi 4 (50^2 - 47.5^2)$$Eseguendo i calcoli si ottiene: $$50^2 = 2500, \text{           } \space \space \space \space 47.5^2 = 2256.25$$ $$A = \frac \pi 4 \times (2500 - 2256.25) = \frac \pi 4 \times 243.75$$$$A ≈ 191.44mm^2$$Convertiamo l'area del **sistema internazionale** (metri quadri): $$A = 191.44 \times 10^{-6} m^2$$
###### Calcolo della variazione di resistenza ($\Delta R$)
L’estensimetro ha una **resistenza iniziale** $R_0$ di 350 Ohm e un **Gage Factor** $G$ di 2.1. Applichiamo quindi una forza peso corrispondente a un carico di 1000kg. La forza peso si calcola come: $$F = m \cdot g = 1000Kg \times 9.81 m/s^2 = 9810 \text{N}$$Utilizziamo ora la formula per la variazione frazionaria della resistenza: $$\Delta R = R_0 \cdot G \cdot \frac F {A \cdot E}$$Dove: 
- $E = 73 \times 10^9$ Pa è il modulo di elasticità dell'alluminio. 
Sostituendo i valori diventa: $$\Delta R = 350 \cdot 2.1 \cdot \frac{9810}{191.44 \times 10^{-6} \cdot 73 \times 10^9}$$Eseguendo i calcoli, otteniamo: $$\Delta R ≈ 0.515 \Omega$$
##### Variazione percentuale della Resistenza
La variazione percentuale della resistenza rispetto a $R_0$ è: $$\frac{\Delta R}{R_0} \times 100 = \frac{0.515}{350} \times 100 ≈ 0.15\%$$Questa variazione molto piccola indica una **sensibilità moderata** per questo estensimetro metallico.
##### Confronto con un estensimetro a Gage Factor Elevato
Supponiamo di utilizzare un estensimetro con un **Gage Factor di 100**. Ripetiamo i calcoli con lo stesso carico, mantenendo gli altri parametri invariati: $$\Delta R = 350 \cdot 100 \cdot \frac{9810}{191.44 \times 10^{-6}\cdot 73 \times 10^9}$$In questo caso otteniamo: $$\Delta R ≈ 24.54 \Omega$$
##### Variazione percentuale della resistenza
Con il nuovo Gage Factor, la variazione percentuale della resistenza è: $$\frac{\Delta R}{R_0} \times 100 = \frac{24.54}{350} \times 100 ≈ 7\%$$Questa percentuale significativamente maggiore indica una **sensibilità superiore**. Tuttavia, l’uso di estensimetri con Gage Factor elevato comporta uno svantaggio: una **linearità inferiore** rispetto ai sensori metallici.
## Sensori di spostamento: definizioni e tipologie
Introdurremo ora i **sensori di spostamento**, che misurano la posizione o il movimento di oggetti fisici.
### Definizione di posizione e spostamento
Quando parliamo di **posizione** di un oggetto, ci riferiamo alle sue coordinate rispetto a un punto di riferimento, che possono essere espresse sia in termini **lineari** che **angolari**. La **posizione lineare** indica la distanza in una determinata direzione, mentre la **posizione angolare** misura l’orientamento dell’oggetto rispetto a un asse di rotazione.
**Spostamento**, invece, si riferisce alla variazione di posizione di un oggetto, ossia il movimento da un punto all’altro lungo una specifica distanza o angolo.
### Metodologie di misura dello spostamento
Esistono numerosi tipi di sensori per misurare lo spostamento, ciascuno basato su un principio di funzionamento diverso. Questi includono:
- **Sensori resistivi**: Basati sulla variazione di resistenza, come i potenziometri.
- **Sensori induttivi**: Misurano spostamenti utilizzando variazioni nel campo magnetico.
- **Sensori meccanici**: Utilizzano principi puramente meccanici.
- **Sensori ottici**: Sfruttano la luce per rilevare lo spostamento.
- **Sensori a ultrasuoni**: Utilizzati ad esempio nei sistemi di parcheggio per rilevare la **prossimità** di un oggetto, indicandone la posizione e aiutando a evitare collisioni durante il parcheggio.
#### Tipologie di sensori di posizione: analogici e digitali
Come per altre tipologie di sensori, anche quelli di posizione e spostamento possono essere **analogici** o **digitali**:
- **Sensori analogici**: Rilevano lo spostamento all’interno di un certo intervallo continuo, in cui la variabile può assumere un numero infinito di valori.
- **Sensori digitali**: Funzionano come sensori di soglia, indicando se l’oggetto ha raggiunto o meno una certa posizione o se ha superato un determinato limite. Sono simili a un sensore binario che segnala solo se una soglia è stata superata, come un termostato che indica se la temperatura ha raggiunto o superato un valore specifico.
### Potenziometro: sensore resistivo di spostamento
Uno dei sensori di spostamento più semplici è il **potenziometro**, che può misurare sia spostamenti **lineari** che **angolari**. Sebbene molti conoscano il potenziometro come un **resistore variabile** utilizzato per modificare la resistenza in un circuito, in ambito dei sensori di posizione è ampiamente utilizzato per rilevare spostamenti.
#### Caratteristiche dei potenziometri
- **Tipologia**: Sono sensori resistivi, quindi basati sul cambiamento di resistenza.
- **Funzionamento a contatto**: L’oggetto da misurare deve essere fisicamente a contatto con il potenziometro.
- **Sensori attivi**: Richiedono un’alimentazione esterna, poiché producono un segnale di variazione di resistenza in risposta allo spostamento.
Quando il potenziometro è integrato in un circuito, la variazione di resistenza dovuta al movimento si traduce in un segnale di tensione in uscita.
#### Tipologie di potenziometri: lineari ed angolari
Esistono due principali configurazioni di potenziometri:
1. **Potenziometri angolari**: Misurano spostamenti angolari e hanno una struttura circolare.
2. **Potenziometri lineari**: Misurano spostamenti lineari lungo una direzione rettilinea.
Sul lato destro, il simbolo circuitale di un potenziometro è rappresentato con una resistenza a tre terminali: due terminali fissi ai lati e un **terzo terminale mobile**, indicato da una freccia. Questo terzo terminale permette di regolare la resistenza del potenziometro in base allo spostamento lungo il materiale resistivo tra i due terminali fissi.
##### Differenza fra potenziometri e resistori fissi
A differenza di un resistore fisso, che ha solo due terminali e una resistenza costante, il potenziometro possiede un **terzo terminale mobile** che varia la resistenza in base alla posizione del terminale mobile lungo il materiale resistivo. Questo consente al potenziometro di funzionare come un sensore di spostamento, rilevando variazioni lineari o angolari a seconda della sua configurazione.
#### Funzionamento del potenziometro come sensore di spostamento
##### Struttura del potenziometro: terzo terminale
Il potenziometro è simile a un resistore, ma ha un **terzo terminale** collegato a un contatto scorrevole che si muove lungo la pista resistiva. Questo terminale mobile (indicato con una freccia nel simbolo circuitale) permette di modificare la resistenza effettiva misurata, spostandosi lungo l’elemento resistivo. Così, se questa è la nostra resistenza fissa, il contatto scorrevole può muoversi in una direzione specifica per rilevare lo **spostamento** dell’oggetto collegato al terminale mobile.
Il contatto scorrevole può trovarsi a diverse posizioni:
- All’estremità superiore,
- All’estremità inferiore,
- In una posizione intermedia lungo la pista resistiva.
##### Contatto scorrevole nei sensori lineari
Nei **potenziometri lineari**, il contatto scorrevole è rappresentato da una levetta che può muoversi lungo una direzione fissa. L’oggetto di cui vogliamo misurare la posizione è fisicamente collegato a questa levetta, consentendo al potenziometro di rilevare la posizione dell’oggetto lungo la pista resistiva.
##### Misurazione della tensione in uscita
Per utilizzare il potenziometro come sensore, si applica una **tensione di alimentazione** tra i due terminali fissi del dispositivo. Tuttavia, il segnale di **tensione di uscita** non viene misurato tra questi due terminali, ma tra uno dei terminali fissi e il contatto scorrevole.
Rappresentando il potenziometro nel circuito, si nota che il terminale mobile introduce una variazione di resistenza tra i due estremi della resistenza totale. La tensione di uscita misurata tra il contatto scorrevole e uno dei terminali fissi cambia al variare della posizione del contatto lungo la pista resistiva.
#### Divisione della resistenza e circuito equivalente
Il potenziometro può essere visto come un circuito con **due resistenze in serie**: 
- $R_1$: la resistenza tra il terminale superiore e il contatto scorrevole
- $R_2$: la reisstenza fra il contatto scorrevole e il terminale inferiore
La resistenza totale del potenziometro è data da: $$R_{\text{totale}} = R_1 + R_2$$
##### Esempio di posizione del contatto scorrevole
- **Contatto vicino all'estermità superiore**: in questo caso, $R_1$ è piccolo e $R_2$ è grande, perchè il contatto scorrevole è vicino al terminale superiore. 
- **Contatto vicino all'estermità inferiore**: $R_1$ diventa grande e $R_2$ è piccolo, dato che il contatto scorrevole è vicino al terminale inferiore. 
In entrambi i casi, la **tensione di uscita** è misurata su $R_2$, ossia fra il contatto scorrevole e il terminale inferiore del potenziometro. 
##### Calcolo della tensione di uscita con un partitore di tensione
Il circuito del potenziometro funziona come un **partitore di tensione** con due resistenze in serie. La tensione su $R_2$ (ossia la tensione di uscita) si calcola in base alla tensione totale $V_{\text{totale}}$ applicata fra i terminali estremi e si distribuisce proporzionalmente fra $R_1$ e $R_2$: $$V_{\text{uscita}} = V_{\text{totale}} \cdot \frac{R_2}{R_1 +R_2}$$Questa equazione mostra che la tensione di uscita dipende dalla posizione del contatto scorrevole, rendendo il potenziometro un sensore efficace per misurare spostamenti lineari e angolari.
### Funzionamento del potenziometro come partitore di tensione
#### Calcolo della tensione in uscita
Il potenziometro funge da **partitore di tensione**, con la tensione di uscita calcolata in base alla resistenza della porzione di pista occupata dal contatto scorrevole. La formula per la tensione di uscita è $$V_{\text{uscita}} = V_{\text{totale}} \cdot \frac{R_2}{R_1 +R_2}$$Dove: 
- $V_{\text{totale}}$ è la tensione applicata fra i terminali estremi del potenziometro
- $R_1$ e $R_2$ sono le resistenze lungo le due porzioni della pista resistiva determinate dalla posizione del contatto scorrevole. 
La frazione $\frac{R_2}{R_1 + R_2}$ cambia al variare della posizione del contatto scorrevole, influenzando così la tensione in uscita. Monitorando $V_{\text{uscita}}$, possiamo dedurre la posizione del contatto scorrevole e quindi la posizione dell'oggetto a esso correlato. 
##### Circuito equivalente del potenziometro
Nel circuito del potenziometro:
- La tensione è applicata tra i due terminali fissi,
- La tensione di uscita è misurata tra uno dei terminali fissi e il contatto scorrevole (o cursore).
Il contatto scorrevole divide la resistenza totale $R_T$ in due diverse resistenze: 
- La resistenza **inferiore** $R_1 = (1-\alpha)R_T$
- La resistenza **superiore** $R_2 = \alpha R_T$
Qui, $\alpha$ è un parametro che varia fra 0 e 1 e rappresenta anche la posizione relativa del cursore lungo la pista resistiva. 
##### Interpretazione di $\alpha$ come posizinoe del cursore
Il valore di $\alpha$ indica la frazione di resistenza associata alla posizione del cursore: 
- Quando il cursore è all'estermità **inferiore**, $\alpha = 0$, quindi $R_1 = R_T$ e $R_2 = 0$
- Quando il cursore è all'estermità **superiore**, $\alpha = 1$, quindi $R_1 = 0$ e $R_2 = R_T$
- A metà corsa, quindi $\alpha = 0.5$, $R_1$ e $R_2$, sono uguali e ciascuno è paria  metà della resistenza totale. 
In questo modo, il parametro $\alpha$ consente di rilevare la posizione del cursore lungo la pista resistiva in modo proporzionale
##### Calcolo della tensione di uscita in funzione di $\alpha$
La tensione di uscita del potenziometro, che riflette la posizione del cursore, è data da: $$V_{\text{uscita}} = \alpha \cdot V_{\text{totale}}$$Dove: 
- $\alpha$ = $\frac d D$
- $d$ p la distanza del cursore metallico all'estremo inferiore del potenziometro
- $D$ è la lunghezza del potenziometro. 
Questa relazione mostra che la **tensione di uscita** è direttamente proporzionale alla posizione del cursore, permettendo di usare il potenziometro sia per misurare **posizioni assolute** che **spostamenti relativi** rispetto a un riferimento.