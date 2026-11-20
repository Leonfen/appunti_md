# Pianificazione e gestione della produzione
La pianificazione della produzione è un aspetto cruciale per soddisfare la domanda del mercato mantenendo i costi sotto controllo. Nel caso in esame, l'obiettivo è organizzare la produzione di due dispositivi, A e B, su un orizzonte temporale di tre quadrimestri. La pianificazione deve tener conto della domanda prevista, delle risorse disponibili, dei vincoli di magazzino e della necessità di ottimizzare i costi.
## Domanda e vincoli temporali
Le previsioni di vendita per l’anno successivo sono espresse in termini di domanda trimestrale e sono riportate nella seguente tabella (non inclusa nel testo originale). L'orizzonte temporale considerato comprende tre quadrimestri, durante i quali è necessario soddisfare completamente la domanda.
Tuttavia, vi sono alcune limitazioni:
1. I dispositivi **A** non possono essere prodotti nell’ultimo quadrimestre a causa di lavori di ristrutturazione degli impianti.
2. Alla fine di ogni quadrimestre, è obbligatorio mantenere in magazzino almeno **100 pezzi** per ciascun dispositivo.
3. All’inizio del periodo, il magazzino contiene **85 pezzi di A** e **102 pezzi di B**
## Costi e obiettivo della pianificazione
Ogni pezzo immagazzinato comporta un costo di stoccaggio pari a **5 euro**. Pertanto, l’obiettivo principale è minimizzare i costi di magazzino garantendo al contempo il soddisfacimento della domanda. Questo richiede una produzione anticipata strategica per i dispositivi A e B, mantenendo però sotto controllo le scorte in eccesso.
La pianificazione deve quindi rispondere a queste domande:
- **Quanto produrre** per ciascun dispositivo in ogni quadrimestre?
- **Quanto immagazzinare** al termine di ciascun quadrimestre?
## Definizione delle variabili decisionali
Per formalizzare il modello di ottimizzazione, definiamo le seguenti variabili decisionali:
1. $A_i$: quantità di dispositivi A prodotti nel quadrimestre $i$, dove $i = 1, 2, 3$
2. $B_i$: quantità di dispositivi B prodotti nel quadrimestre $i$, dove $i = 1, 2, 3$
3. $I_{A, i}$: quantità di dispositivi A immagazzinati al termine del quadrimestre $i$
4. $I_{B, i}$: quantità di dispositivi $B$ immagazzinati al termine del quadrimestre $i$
## Vincoli operativi
Per garantire la fattibilità della soluzione, il piano deve rispettare i seguenti vincoli:
1. **Domanda trimestrale:** La produzione e le scorte devono soddisfare la domanda di ciascun quadrimestre.
2. **Capacità di produzione:** Ogni dispositivo A richiede **1 ora** di lavorazione, mentre un dispositivo B richiede **1,5 ore**. La disponibilità di tempo di produzione per ogni quadrimestre deve essere rispettata.
3. **Scorte minime:** Alla fine di ogni quadrimestre, devono essere presenti in magazzino almeno **100 pezzi** per ciascun dispositivo.
4. **Vincolo iniziale:** Il magazzino iniziale contiene **85 pezzi di A** e **102 pezzi di B**.
## Funzione obiettivo
La funzione obiettivo del modello consiste nel **minimizzare i costi complessivi di magazzino**, che dipendono dalla quantità di dispositivi immagazzinati. Formalmente: $$\min\sum_{i = 1}^3(5 I_{A, I} + 5I_{B, i})$$Il modello matematico risultante guida la definizione di un piano di produzione ottimale. Tale piano stabilisce quante unità produrre e immagazzinare per ciascun dispositivo in ogni quadrimestre, rispettando i vincoli e minimizzando i costi. Questo approccio garantisce una gestione efficiente delle risorse produttive e dei magazzini, soddisfacendo al contempo la domanda di mercato.
## Contesto e obiettivo del modello
La pianificazione ottimale della produzione e della gestione del magazzino rappresenta un tema chiave per il controllo dei costi e il soddisfacimento della domanda. Il caso analizzato si concentra esclusivamente sulla minimizzazione dei **costi di magazzino**, dato che non sono disponibili informazioni relative a prezzi di vendita o ricavi. Di conseguenza, l'attenzione è posta sul calcolo e sull'ottimizzazione dei costi unitari legati alle scorte in ogni quadrimestre.
### Costi di Magazzino: dettagli quadrimestrali
I costi unitari di magazzino variano tra i quadrimestri:
- **Primo quadrimestre:** €5 per unità immagazzinata.
- **Secondo quadrimestre:** €7 per unità immagazzinata.
- **Terzo quadrimestre:** €3 per unità immagazzinata.
La formula per il calcolo del costo totale di magazzino in un quadrimestre è data da: $$\text{Costo totale} = \text{Costo unitario} \times (\text{Quantità di A immagazzinata + Quantità di B immagazzinata})$$Di conseguenza, il costo totale complessivo del magazzino si ottiene sommando i costi di tutti i quadrimestri.
### Vincoli: domande e risorse
#### Soddisfacimento della domanda
La domanda di ciascun dispositivo deve essere pienamente soddisfatta in ogni quadrimestre, senza sovrapproduzione non necessaria per evitare un uso inefficiente delle risorse. Questo obiettivo viene raggiunto bilanciando:
1. **Quantità prodotta.**
2. **Quantità immagazzinata.**
La formula generale per soddisfare la domanda è: $$\text{Quantità prodotta + Scorte iniziali - Quantità richiesta = Scorte Finali}$$
#### Vincoli sulle scorte minime
Alla fine di ogni quadrimestre, è necessario garantire una **scorta minima** di almeno **100 unità** per ciascun dispositivo, per fronteggiare eventuali fluttuazioni future della domanda.
#### Disponibilità temporale
Il processo di produzione è soggetto a vincoli temporali legati al numero di ore disponibili per la produzione in ogni quadrimestre. Ogni dispositivo richiede un determinato tempo di lavorazione:
- **Dispositivo A:** 1 ora per unità.
- **Dispositivo B:** 1,5 ore per unità.
Il tempo totale utilizzato non può superare la disponibilità oraria del quadrimestre. Questo vincolo si traduce in: $$\text{Tempo totale usato} \leq \text{Tempo disponibile}$$
## Strutturazione del modello
Per impostare correttamente il modello, è necessario seguire un processo strutturato composto da tre fasi principali:
1. **Identificazione dei dati essenziali:** Riconoscere i vincoli, i costi e le risorse disponibili.
2. **Definizione delle variabili decisionali:**
	1. $A_i$: quantità prodotta di A nel quadrimestre $i$
	2. $B_i$: quantità prodotta di B nel quadrimestre $i$
	3. $I_{A, i}$: scorte di A nel quadrimestre $i$
	4. $I_{B, i}$: scorte di B nel quadrimestre $i$
3. **Modellazione dell'obiettivo e dei vincoli:**
   - Obiettivo: minimizzare i costi totali di magazzino.
   - Vincoli: soddisfacimento della domanda, rispetto delle scorte minime, disponibilità temporale.
### Funzione obiettivo
La funzione obiettivo per minimizzare i costi complessivi di magazzino è: $$\min Z = 5(I_{A,1}+ I_{B, 1}) + 7(I_{A,2}+ I_{B, 2}) + 3(I_{A,3}+ I_{B, 3})$$
La corretta impostazione del modello richiede una chiara documentazione dei passaggi seguiti, dalla definizione dei dati alla formulazione del modello. Omettere dettagli come i vincoli o la struttura del problema può comportare difficoltà nell'interpretazione e penalità, soprattutto in contesti accademici. È dunque fondamentale descrivere il percorso logico che porta alla costruzione del modello e non limitarsi alla sola esposizione della funzione obiettivo e dei vincoli.
### Strutturazione del modello di pianificazione
La pianificazione ottimale della produzione su un orizzonte temporale deve considerare le risorse disponibili, i vincoli di produzione e le esigenze di magazzino, oltre al soddisfacimento della domanda. In questo contesto, il modello include il bilanciamento tra produzione, scorte iniziali, scorte finali e domanda per ogni quadrimestre.
#### Vincoli di produzione e risorse temporali
Per ciascun quadrimestre, è necessario rispettare i vincoli relativi alla capacità produttiva:
- Ogni unità del dispositivo $A$ richiede **1 ora** di produzione
- Ogni unità del dispositivo $B$ richiede **1.5 ore** di produzione
Nel **terzo quadrimestre**, non è possibile produrre $A$, come esplicitamente indicato nel testo. Questo implica che: $$A_3 =0$$La produzione totale in ogni quadrimestre deve rispettare i limiti di tempo disponibili.
### Bilancio del magazzino
#### Definizione generale
Per ogni quadrimestre, il bilancio del magazzino si basa sul principio che le quantità disponibili (produzione e scorte iniziali) devono soddisfare sia la domanda sia le scorte finali. Formalmente: $$\text{Scorte iniziali + Produzione = Domanda + Scorte finali}$$
##### Bilancio per il dispositivo A
1. **Primo quadrimestre**$$85 + A_1 = I_{A, 1} + \text{Domanda}_{A, 1}$$Dove:
	1. 85: scorte iniziali di $A$
	2. $A_1$: produzione di $A$ nel primo quadrimestre
	3. $I_{A, 1}$: scorte finali di $A$ nel primo quadrimestre
	4. $\text{Domanda}_{A, 1}$: domanda di $A$ nel primo quadrimestre
2. **Secondo quadrimestre**: $$I_{A, 1} + A_2 = I_{A, 2} + \text{Domanda}_{A, 2}$$Dove $I_{A, 1}$ rappresenta le scorte finali del primo quadrimestre, che diventano le scorte iniziali del secondo
3. **Terzo quadrimestre**
   Dato che $A_3 = 0$, il bilancio diventa: $$I_{A, 2} = I_{A, 3} + \text{Domanda}_{A, 3}$$In questo caso, le scorte iniziali del terzo quadrimestre sono usate esclusivamente per soddisfare la domanda e mantenere le scorte finali
##### Bilancio per dispositivo B
Il bilancio $B$ segue una struttura analoga
1. **Primo quadrimestre** $$102 + B_1 = I_{B, 1} + \text{Domanda}_{B, 1}$$
2. **Secondo quadrimestre**: $$I_{B, 1} + B_2 = I_{B, 2} + \text{Domanda}_{B, 2}$$
3. **Terzo quadrimestre**: $$I_{B, 2} + B_3 = I_{B, 3} + \text{Domanda}_{B, 3}$$
##### Interpretazione del modello
Il bilancio di magazzino per ciascun quadrimestre può essere interpretato in due componenti:
1. **Quantità disponibili:** somma di produzione e scorte iniziali.
2. **Quantità utilizzate:** somma delle scorte finali e della domanda soddisfatta.
Il vincolo generale si esprime quindi come: $$\text{Produzione  + Magazzino iniziale = Magazzino finale + Domanda soddisfatta}$$
##### Implementazione dei vincoli del modello
I vincoli includono:
1. **Capacità produttiva:** il tempo utilizzato non deve eccedere il tempo disponibile.
2. **Domanda:** ogni quadrimestre deve soddisfare interamente la domanda.
3. **Condizioni di magazzino:** il magazzino iniziale e la produzione devono bilanciare le scorte finali e la domanda.
Questi vincoli si traducono in un sistema di equazioni lineari che descrivono il modello complessivo, necessario per calcolare la produzione ottimale di $A$ e $B$. 
### Variabili decisionali e vincoli del modello
Nella costruzione di un modello di ottimizzazione, le variabili decisionali rappresentano i valori da determinare per soddisfare l'obiettivo del problema. Nel nostro caso, le variabili sono articolate su tre quadrimestri e devono soddisfare una serie di condizioni e vincoli specifici che definiscono la **regione ammissibile** del modello.
#### Vincoli di magazzino per dispositivo B
Per il dispositivo $B$, il bilancio di magazzino segue lo stesso schema di $A$:
1. **Primo quadrimestre**
   Il magazzino iniziale ($102$) più la produzione del primo quadrimestre ($B_1$) deve essere uguale alla somma del magazzino finale ($I_{B, 1}$) e della domanda da soddisfare ($\text{Domanda}_{B, 1}$)$$102 + B_1 = I_{B, 1} + \text{Domanda}_{B, 1}$$
2. **Secondo quadrimestre**
   Il magazzino finale del primo quadrimestre ($I_{B, 1}$) più la produzione del secondo quadrimestre ($B_2$) deve eguagliare il magazzino finale del secondo quadrimestre ($I_{B, 2}$) più la domanda del secondo quadrimestre ($\text{Domanda}_{B, 2}$): $$I_{B, 1} + B_2 = I_{B, 2} + \text{Domanda}_{B, 2}$$
3. **Terzo quadrimestre**
   Il magazzino finale del secondo quadrimestre ($I_{B, 2}$) più la produzione del terzo quadrimestre ($B_3$) deve uguagliare il magazzino finale del terzo quadrimestre ($I_{B, 3}$) più la domanda del terzo quadrimestre ($\text{Domanda}_{B, 3}$)$$I_{B, 2}+  B_3 = I_{B, 3} + \text{Domanda}_{B, 3}$$
#### Vincoli di scorte minime
A fine quadrimestre, è necessario mantenere una scorta minima di 100 unità per ogni dispositivo, anche per il dispositivo $A$ nel terzo quadrimestre, nonostante non venga prodotto. Questi vincoli sono espressi come: $$I_{A,i} \geq 100, I_{B, i} \geq 100 \quad \forall i \in \{1, 2, 3\}$$
### Regione ammissibile
La regione ammissibile del modello è definita dall’insieme di tutte le configurazioni delle variabili decisionali ($A_i, B_i, I_{A, i}, I_{B, i}$) che soddisfano contemporaneamente i vincoli di:
1. Bilancio del magazzino
2. Scorte minime
3. Produzione non negativa ($A_i, B_i \geq 0$)
4. Magazzino non negativo ($I_{A, i}, I_{B, i} \geq 0$). 
Questi vincoli formano un sistema di equazioni e disequazioni lineari che definiscono il problema di ottimizzazione.
### Funzione obiettivo
L'obiettivo del modello è minimizzare i costi di magazzino, espressi come: $$\min Z = \sum_{i = 1}^3 (C_{A, i} \cdot I_{A, i} + C_{B, i} \cdot I_{B, i})$$Dove $C_{A, i}$ e $C_{B, i}$ rappresentano i costi unitari di immagazzinamento per $A$ e $B$ nel quadrimestre $i$. 

# Approccio quantitativo alla pianificazione dietetica
Un problema classico in ambito medico, come la scelta di una terapia o dieta ottimale, può essere affrontato in modo sistematico attraverso modelli quantitativi. Nel caso di una dieta terapeutica per pazienti oncologici, l’obiettivo è determinare una composizione ottimale degli alimenti per massimizzare i benefici, penalizzando gli alimenti meno salutari tramite un parametro di costo associato.
## Struttura del problema e definizione delle variabili
### Insiemi e nutrienti
Gli alimenti sono numerati da $i = 1, 2, 3, 4, 5$, con un parametro di costo unitario associato a ciascuno. Questo parametro rappresenta una penalizzazione: più alto è il costo, meno salutare è considerato l’alimento. Inoltre, gli alimenti contengono unità di sostanze nutritive essenziali:
1. **Proteine** $j = 1$
2. **Carboidrati** $j = 1$
3. **Grassi** $j = 1$
4. **Vitamine** $j = 1$
5. **Calcio** $j = 1$
### Obiettivo
L'obiettivo è formulare un modello di ottimizzazione che minimizzi il costo totale della dieta, garantendo al contempo un apporto minimo di nutrienti essenziali.
### Vincoli nutrizionali
Ogni nutriente deve soddisfare un apporto minimo specifico: $$\text{Proteine:}\sum_{i = 1}^5 x_ip_{i1} \geq 3$$$$\text{Carboidrati:}\sum_{i = 1}^5 x_ip_{i2} \geq 10$$$$\text{Grassi:}\sum_{i = 1}^5 x_ip_{i3} \geq 2$$$$\text{Vitamine:}\sum_{i = 1}^5 x_ip_{i4} \geq 2$$$$\text{Calcio:}\sum_{i = 1}^5 x_ip_{i5} \geq 2$$Dove $x_i$ è la quantità dell'alimento $i$ presente nella dieta, e $p_{ij}$ rappresenta il contenuto del nutriente $j$ nell'alimento $i$
### Condizione di esclusione fra gli alimenti
Esiste una restrizione specifica: **se l’alimento 1 è presente nella dieta, l’alimento 5 non può esserlo** e viceversa. Questo vincolo può essere espresso mediante variabili binarie: 
- Definiamo $y_1$ e $y_5$ come variabili binarie, dove $y_i = 1$ indica la presenza dell'alimento $i$ e $y_i = 0$ la sua assenza
- Il vincolo diventa $$y_i + y_5 \leq 1$$
Inoltre, se $y_i = 1$, allora $x_i > 0$, mentre se $y_i = 0$, allora $x_i = 0$. Questo vincolo lega le quantità di $x_i$ alle variabili binarie: $$x_i \leq M \cdot y_i \quad \forall i$$Dove $M$ è un valore sufficientemente grande
### Funzione obiettivo
La funzione obiettivo mira a minimizzare il costo totale penalizzato: $$\min Z = \sum_{i = 1}^5 c_ix_i$$Dove $c_i$ è il parametro di costo unitario associato ad alimento $i$.
#### Vincoli di non negatività
Le quantità degli alimenti devono essere non negative: $$x_i \geq 0 
\quad \forall i$$
## Interpretazione del modello
Il modello matematico risultante integra vincoli nutrizionali, condizioni di esclusione e minimizzazione del costo. Esso è risolvibile con tecniche di programmazione lineare intera, considerando le variabili continue $x_i$ e binarie $y_i$. 
### Traduzione in condizioni logiche in vincoli matematici
Quando un modello di ottimizzazione richiede di mettere in relazione variabili continue con variabili binarie, è necessario tradurre le condizioni logiche in vincoli matematici utilizzando tecniche specifiche. Questo approccio consente di modellare situazioni in cui la presenza o assenza di un alimento o risorsa influenza le scelte disponibili. 
Nel caso analizzato, la condizione è: $$\text{Se } x_1 > 0 \text{ , allora } x_5 = 0$$Per rappresentare questa relazione, utilizziamo una **variabile binaria indicatrice**. 
#### Definizione della variabile indicatrice
La variabile binaria $y$ assume i seguenti valori: $$y = \begin{cases*} 1 \quad \text{se } x_1 > 0 \\ 0 \quad \text{altrimenti} \end{cases*}$$Questa variabile è utilizzata per vincolare $x_1$ e $x_5$ secondo la logica richiesta
#### Vincolo per la variabile $x_1$
Per garantire che $y$ assuma il valore corrento in relazione a $x_1$, introduciamo il numero $M$, valore molto grande rispetto ai dati del problema. Il vincolo è formulato come: $$x_1 - M \cdot y \leq 0$$
- Se $x_1 > 0$, allora $y = 1$, rendendo il vincolo valido perchè $x_1 - M \cdot 1 \leq 0$ 
- Se $x_1 = 0$, il vincolo è comunque soddisfatto qualsiasi sia il valore di $y$. 
Il parametro $M$ deve essere sufficientemente grande rispetto ai valori attesi di $y_1$, per garantire che la relazione sia coerente. 
#### Vincolo per la variabile $x_5$
La condizione $x_5 = 0$ quando $y = 1$ è rappresentata come: $$x_5 - M \cdot (1 - y) \leq 0$$
- Se $y = 1$, il vincolo diventa $x_5 \leq 0$, forzando $x_5 = 0$ perchè $x_5 \geq 0$ per definizione
- Se $y = 0$, il vincolo diventa $x_5 < M$, permettendo a $x_5$ di assumere valori positivi. 
#### Interpretazione dei vincoli
I due vincoli insieme assicurano che: 
1. Se $x_1 > 0$, allora $y = 1$ e $x_5 = 0$
2. Se $x_1 = 5$, allora $y = 0$ e $x_5$ può essere positivo. 
Questo meccanismo lega le variabili $x_1$ e $x_5$ attraverso la variabile binaria $y$, rispettando così la condizione logica iniziale. 
#### Scelta del valore $M$
Il parametro $M$ deve essere scelto con attenzione, in base all'ordine di grandezza delle quantità coinvolte. Nel caso di una dieta, $M$ potrebbe essere un valore significativamente maggiore rispetto alle quantità tipiche degli alimenti, ad esempio: $$M = 10kg$$Questo garantisce che i vincoli siano rispettati senza introdurre errori numerici significativi.
### Sintesi del modello
I vincoli finali per il modello sono:
1. $x_1 - M \cdot y \leq 0$
2. $x_5 - M \cdot (1 - y) \leq 0$
3. $x_1, x_5 \geq 0$
4. $y \in \{0, 1\}$
Questi vincoli assicurano una rappresentazione precisa della relazione tra $x_1$ e $x_5$. 
## Ottimizzazione della dieta e modello esteso
L’obiettivo del problema è configurare una dieta ottimale minimizzando i costi associati agli alimenti, soddisfacendo i vincoli nutrizionali e rispettando condizioni logiche specifiche. La formulazione matematica si estende al caso in cui si integrano nodi di servizio e di domanda per distribuire risorse, come avviene in una rete logistica.
### Funzione obiettivo: minimizzazione del costo totale
La funzione obiettivo consiste nel minimizzare il costo totale $Z$ associato agli alimenti presenti nella dieta. E' definita come: $$Z = \sum_{i = 1}^5 c_i\cdot x_i$$Dove $c_i$ è  il costo unitario dell'alimento $i$ e $x_i$ rappresenta la quantità utilizzata
#### Vincoli nutrizionali
I vincoli assicurano che la dieta contenga almeno le quantità minime di ciascun nutriente richiesto. Ogni vincolo si esprime come una combinazione lineare delle unità di nutrienti contenute negli alimenti:
1. **Proteine:**$$x_2 + 5x_3 + 2x_4 \geq 3$$
2. **Carboidrati**$$7x_1 + 2x_4 + 3x_5 \geq 10$$
3. **Grassi**: $$x_1 + 3x_2 + 4x_3 + x_4 \geq 2$$
4. **Vitamine** $$x_1 + x_2 + 3x_4 + 2x_5 \geq 3$$
5. **Calcio**: $$4x_1 + x_3 + x_5 \geq 2$$
#### Vincoli di condizioni logiche
##### Esclusione fra alimenti 1 e 5
Se l’alimento 1 è presente nella dieta $(x_1 > 0)$, allora l'alimento 5 non può esserlo ($x_5 = 0$). Utilizziamo una variabile binaria $y$ per esprimere questa relazione. 
1. Per $x_1$: $$x_1 - M \cdot y \leq 0$$
2. Per $x_5$: $$x_5 - M \cdot (1 - y) \leq 0$$
Dove $M$ è un valore molto grande rispetto i dati del problema, ad esempio $M = 10$. 
##### Vincoli di non negatività
Le quantità degli alimenti devono essere non negative: $x_i \geq 0 \quad \forall i$ 
# Problema di distribuzione
Si da un problema di distribuzione caratterizzato da: 
- **Nodi di servizio** ($I$): rappresentano i punti di distribuzione, numerati da $1$ a $3$
- **Nodi di domanda** ($J$): rappresentano i punti di consumo, numerati da 1 a 5
L’obiettivo è minimizzare i costi di trasporto tra i nodi di servizio e di domanda, rispettando la domanda richiesta in ogni nodo di consumo.
## Funzione obiettivo
Minimizzare il costo totale di trasporto: $$Z = \sum_{i \in I}\sum_{j \in J}c_{ij} \cdot x_{ij}$$Dove $c_{ij}$ è il costo unitario di trasporto del nodo di servizio $i$ al nodo di domanda $j$, e $x_{ij}$ è la quantità trasportata. 
### Vincoli di offerta e domanda
#### Offerta nei nodi di servizio:  
La quantità totale inviata da ciascun nodo di servizio non può superare la capacità disponibile: $$\sum_{j \in J} x_{ij} \leq \text{Capacità}_i \quad \forall i \in I$$
#### Domanda dei nodi di consumo
Ogni nodo di domanda deve ricevere esattamente la quantità richiesta: $$\sum_{i \in I} x_{ij} = \text{Domanda}_j \quad \forall j \in J$$
#### Non negatività
$$x_{ij} \geq 0 \quad \forall i \in I, \forall j \in J$$

## Modello di localizzazione e trasporto
Il problema descritto riguarda la localizzazione ottimale di depositi e il trasporto di dispositivi biomedicali dai depositi ai nodi di domanda. L'obiettivo è minimizzare i costi complessivi, tenendo conto dei vincoli di capacità dei depositi e della soddisfazione della domanda dei clienti.
### Definizione delle variabili decisionali
#### Localizzazione dei depositi
$y_i$: variabile binaria che indica se il deposito $i$ viene localizzato: $$y_i = \begin{cases*} 1 \quad \text{se il deposito } i \text{ è attivo} \\ 0 \quad \text{altrimenti} \end{cases*}$$Dove $i \in \{1, 2, 3\}$ rappresenta i tre siti potenziali. 
#### Trasporto dai depositi ai nodi di domanda
$x_{ij}$: quantità di dispositivi trasportati da deposito $i$ al nodo di domanda $j$, dove $i \in \{1, 2, 3\}$ e $j \in \{1, 2, 3, 4, 5\}$: $$x_{ij} \geq 0$$
## Funzione obiettivo
La funzione obiettivo consiste nel minimizzare i costi totali, che comprendono: 
### Costi di localizzazione dei depositi: 
$$\sum_{i = 1}^3 C_i \cdot y_i$$Dove $C_i$ rappresenta il costo di attivazione del deposito $i$: 
- $C_1 = 10000$
- $C_2 = 15000$
- $C_3 = 13000$
### Costi di trasporto
$$\sum_{i = 1}^3 \sum_{j = 1}^5 c_{ij} \cdot x_{ij}$$Dove $c_{ij}$ è il costo unitario di trasporto dal deposito $i$ al nodo $j$
La funzione obiettivo totale è: $$Z = \sum_{i = 1}^3 C_i \cdot y_i + \sum_{i = 1}^3 \sum_{j = 1}^5 c_{ij} \cdot x_{ij}$$
### Vincoli del modello
#### Soddisfazione della domanda dei nodi di domanda
La quantità totale ricevuta da ciascun nodo di domanda deve essere pari alla domanda specificata: $$\sum_{i = 1}^3 x_{ij} = D_j \quad \forall j \in \{1,2,3,4,5\}$$Dove $D_j$ rappresenta la domanda del nodo $j$: 
- $D_1 = 91$
- $D_2 = 170$
- $D_3 = 135$
- $D_4 = 153$
- $D_5 = 115$
#### Capacità massima dei depositi
La quantità totale trasportata da ciascun deposito non deve superare la sua capacità massima: $$\sum_{j = 1}^5 x_{ij} \leq \text{Capacità}_i \cdot y_i \quad \forall i \in \{1,2,3\}$$Dove la capacità massima per ciascun deposito è: 
- $\text{Capacità}_1 = 180$
- $\text{Capacità}_2 = 230$
- $\text{Capacità}_3 = 500$
Se il deposito $i$ non è attivo ($y_i = 0$), allora la quantità trasportata $x_{ij}$ è forzata a 0. 
#### Limite del numero massimo di depositi attivati
È possibile attivare al massimo due depositi: $$\sum_{i = 1}^3 y_i \leq 2$$
#### Vincoli di non negatività
Le quantità trasportate devono essere non negative: $$x_{ij} \geq 0 \quad \forall i, \forall j$$
