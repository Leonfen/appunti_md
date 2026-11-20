# Problema costi di immagazzinamento
I costi di magazzinaggio variano a seconda del semestre. Per ogni confezione immagazzinata alla fine del semestre, i costi sono i seguenti:
- **Primo semestre**: €0,5
- **Secondo semestre**: €0,6
- **Terzo semestre**: €0,3
- **Quarto semestre**: €0,4
Questa variabilità nei costi richiede un'accurata pianificazione per controllare le spese legate al magazzinaggio, assicurando al contempo che la domanda venga soddisfatta.
## Obiettivo dell'azienda farmaceutica
L'azienda desidera:
1. Garantire la copertura della domanda per i farmaci.
2. Controllare i costi di magazzinaggio.
Per raggiungere questi obiettivi, è necessario definire un piano di produzione ottimale che minimizzi i costi complessivi. In assenza di informazioni sui profitti, il criterio di ottimalità si concentra esclusivamente sul contenimento dei costi di magazzinaggio.
## Dati disponibili
### Domanda
La domanda di farmaci è specificata per ogni semestre e suddivisa tra i due prodotti, A e B.
### Disponibilità del personale tecnico
Il personale disponibile varia per semestre:
- **Primi due semestri**: 350 unità
- **Terzo semestre**: 300 unità
- **Quarto semestre**: 284 unità
Il processo produttivo richiede:
- **Farmaco A**: 2 unità di personale per confezione.
- **Farmaco B**: 3 unità di personale per confezione.
#### Magazzino
- Il magazzino iniziale è di 120 confezioni per il farmaco A e 150 per il farmaco B.
- Alla fine del periodo, si richiede un livello minimo di magazzino di 1.000 confezioni per entrambi i farmaci.
#### Costi di magazzino
I costi unitari variano come indicato sopra per ciascun semestre.
### Obiettivo di ottimizzazione
L'obiettivo è minimizzare i costi totali di magazzinaggio. Ciò implica:
1. Soddisfare la domanda prevista per ciascun semestre.
2. Rispettare i vincoli relativi alle risorse disponibili (personale e capacità del magazzino).
## Decisioni da prendere
### Quantità da produrre
Occorre determinare quante confezioni dei farmaci A e B produrre per ciascun semestre.  
Le quantità di produzione possono essere rappresentate come: $$x_{i, j} \quad \text{dove} \quad i \in \{A, B\} \quad \text{e} \quad j \in \{1,2,3,4\}$$Le variabili $x_{i,j}$ rappresentano il numero di confezioni prodotte e devono essere valori interi non negativi ($x_{i, j} \geq 0$)
### Livello di magazzino
Bisogna decidere il numero di confezioni da mantenere in magazzino alla fine di ogni semestre.  
Questa quantità è indicata come: $$y_{i, j} \quad \text{dove} \quad i \in \{A, B\} \quad \text{e} \quad j \in \{1,2,3,4\}$$Anche $y_{i,j}$ deve essere non negativo ($y_{i,j} \geq 0$)
### Rappresentazione sintetica
1. **Variabili decisionali**:
	1. $x_{i, j}$: quantità di farmaco $i$ prodotta in semestre $j$
	2. $y_{i, j}$: quantità di farmaco $i$ in magazzino alla fine del semestre $j$
2. **Obiettivo**
   Minimizzare i costi totali di magazzinaggio: $$\min \sum_{i \in \{A, B\}}\sum_{j = 1}^4c_j \cdot y_{i, j}$$Dove $c_j$ è il costo unitario di magazzinaggio per il semestre $j$
3. **Vincoli**:
	1. Soddisfare la domanda per ogni farmaco in ogni semestre.
	2. Rispettare la disponibilità di personale.
	3. Garantire livelli minimi e massimi di magazzino.
### Rappresentazione della funzione obiettivo
La funzione obiettivo rappresenta i costi totali di magazzinaggio, che devono essere minimizzati. Assumendo una relazione lineare e proporzionale tra le quantità immagazzinate e i relativi costi, la funzione obiettivo può essere scritta come: $$Z = 0.5 \cdot (y_{A, 1} + y_{B, 1}) + 0.6 \cdot (y_{A, 2} + y_{B, 2} + 0.3 \cdot (y_{A, 3} + y_{B, 3}) + 0.4 \cdot(y_{A, 4} + y_{B, 4})$$Dove $y_{i, j}$ rappresenta la quantità di farmaco $i$ immagazzinata alla fine del semestre $j$, e i coefficienti ($0, 5,  0, 6, 0, 3, 0, 4$) sono i costi unitari per semestre. 
### Condizioni e vincoli
#### Soddisfacimento della domanda
Ogni semestre deve rispettare il bilancio complessivo tra il magazzino iniziale, la produzione e le vendite per soddisfare la domanda. Le condizioni per ogni semestre sono le seguenti:
1. **Semestre 1:** $$y_{A, 1} = y_{A, 0} + x_{A, 1} - d_{A, 1}$$$$y_{B, 1} = y_{B, 0} + x_{B, 1} - d_{B, 1}$$Dove $y_{A, 0}$ e $y_{B, 0}$ sono i livelli di magazzino iniziale (125 e 150 per A e B, rispettivamente), $x_{ij}$ rappresenta la produzione del farmaco $i$ nel semestre $j$ e $d_{ij}$ la domanda del farmaco $i$ nel semestre $j$
2. **Semestre 2**: $$y_{A, 2} = y_{A, 1} + x_{A, 2} - d_{A, 2}$$$$y_{B, 2} = y_{B, 1} + x_{B, 2} - d_{B, 2}$$
3. **Semestre 3**: $$y_{A, 3} = y_{A, 2} + x_{A, 3} - d_{A, 3}$$$$y_{B, 3} = y_{B, 2} + x_{B, 3} - d_{B, 3}$$
4.  **Semestre 4**: $$y_{A, 4} = y_{A, 3} + x_{A, 4} - d_{A, 4}$$$$y_{B, 4} = y_{B, 3} + x_{B, 4} - d_{B, 4}$$
In ciascun semestre, il livello finale del magazzino deve essere maggiore o uguale al livello minimo richiesto di 1.000 unità per ciascun farmaco: $$y_{A,j}, y_{B, j}\geq 1000 \quad \forall j \in \{1,2,3,4\}$$
#### Vincoli sulle risorse disponibili
Il personale disponibile per ogni semestre impone un limite alla produzione. Se ogni unità di farmaco A richiede 2 unità di personale e ogni unità di farmaco B ne richiede 3, allora il vincolo è: $$2x_{A, j} + 3x_{B, j} \leq R_j \quad \forall j \in \{1,2,3,4\}$$Dove $r_j$ è la disponibilità di personale per il semestre $j$ (350, 350, 300, 284)
### Interpretazione delle variabili 
#### Magazzino iniziale
Il magazzino iniziale ($y_{A, 0}$ e $y_{B, 0}$) rappresenta le quantità già presenti prima dell'inizio del processo. Durante il periodo di analisi, le quantità prodotte e vendute influenzano i livelli finali. 
#### Vincoli di magazzino
I vincoli del tipo $y_{i, j} \geq 1000$ garantiscono che, alla fine di ciascun semestre, rimangano almeno 1.000 unità in magazzino per ogni farmaco. Questa condizione è essenziale per soddisfare le richieste di sicurezza dell'azienda.
#### Ottimizzazione dinamica
La formulazione del problema è dinamica: ogni semestre influenza il successivo, con le quantità prodotte, vendute e immagazzinate che si concatenano.
### Vincoli per il farmaco B
#### Condizioni sul magazzino
Analogamente a quanto fatto per il farmaco A, le condizioni sul magazzino per il farmaco B devono garantire che alla fine di ogni semestre vi sia un livello minimo di scorte pari a 1.000 unità. Le relazioni per i quattro semestri sono: 
1. **Semestre 1**$$y_{B, 1} = y_{B, 0} + x_{B, 1} - d_{B, 1} \quad \text{ con } y_{B, 1} \geq 1000$$
   Dove $y_{B, 0} = 150$ rappresenta il magazzino iniziale per il farmaco B, $x_{B, 1}$ è la quantità prodotta nel primo semestre, e $d_{B, 1}$ è la domanda del primo semestre
2. **Semestre 2**: $$y_{B, 2} = y_{B, 1} + x_{B, 2} - d_{B, 2} \quad \text{ con } y_{B, 2} \geq 1000$$Dove $y_{B, 2}$ è il magazzino alla fine del secondo semestre, $x_{B, 2}$, la quantità prodotta e $d_{B, 2}$ la domanda. 
3. **Semestre 3**: $$y_{B, 3} = y_{B, 2} + x_{B, 3} - d_{B, 3} \quad \text{ con } y_{B, 3} \geq 1000$$
4. **Semestre 4** $$y_{B, 4} = y_{B, 3} + x_{B, 4} - d_{B, 4} \quad \text{ con } y_{B, 4} \geq 1000$$
In ciascun semestre, il livello finale di magazzino deve essere sufficiente a soddisfare sia i requisiti di domanda che i vincoli di scorte minime. 
#### Vincoli sulle risorse disponibili
##### Utilizzo del personale
La disponibilità di personale limita la produzione complessiva di entrambi i farmaci. Per ciascun semestre, i vincoli sulle risorse sono:
1. **Semestre 1**: $$2x_{A, 1} + 3x_{B, 1} \leq 350$$
2. **Semestre 2:** $$2x_{A, 2} + 3x_{B, 2} \leq 350$$
3. **Semestre 3**: $$2x_{A, 3} + 3x_{B, 3} \leq 300$$
4. **Semestre 4**: $$2x_{A, 4} + 3x_{B, 4} \leq 284$$
Questi vincoli riflettono il consumo di 2 unità di personale per ogni confezione di farmaco A e 3 unità per ogni confezione di farmaco B.
#### Sintesi delle relazioni
##### Vincoli di magazzino
Per entrambi i farmaci A e B, le quantità immagazzinate alla fine di ciascun semestre devono rispettare le seguenti condizioni: $$y_{i, j} = y_{i, j - 1} + x_{i, j} - d_{i, j} \quad \text{con }y_{i, j} \geq 1000 \quad \forall i \in \{A, B\}, j \in \{1, 2, 3, 4\}$$
##### Vincoli di risorse
Per ciascun semestre, la capacità del personale limita la produzione di A e B secondo: $$2x_{A, j} + 3x_{B, j} \leq r_j \quad \forall j \in \{1,2,3,4\}$$
# Problema di localizzazione degli ambulatori in calabria
La Regione Calabria, attraverso il Dipartimento per la Tutela della Salute, ha deliberato la realizzazione di tre nuovi ambulatori clinici ad alta specializzazione. Sono stati identificati sei potenziali siti per la localizzazione di questi ambulatori. L'analisi della domanda di servizi sanitari è stata effettuata considerando gli otto distretti sanitari nei quali il territorio è suddiviso.
Questa descrizione introduce due componenti fondamentali del problema:
- **Nodi di servizio**: i sei potenziali siti di localizzazione degli ambulatori ($J = 6$)
- **Nodi di domanda**: gli otto distretti sanitari ($I = 8$)
## Analisi della domanda
Per ciascun nodo di domanda (distretto sanitario) è stata stimata la domanda giornaliera di servizi sanitari, indicata come $H_i$, per $i \in \{1,2, \dots , 8\}$. I valori di $H_i$ sono riportati in una tabella e rappresentano la quantità di domanda per ciascun distretto.
### Struttura di copertura della domanda
La copertura della domanda è rappresentata da una matrice binaria $a_{ij}$, dove: $$\begin{cases*} 1 \quad \text{se il sito } j \text{ copre il distretto } i \\ 0  \quad \text{altrimenti} \end{cases*}$$Un valore di 1 nella matrice indica che il sito $j$ (nodo di servizio) è in grado di soddisfare la domanda del distretto $i$ (nodo di domanda). Ad esempio, se un asterisco nella tabella indica che il sito 1 copre i distretti 2, 4, 6, nella matrice corrisponderanno valori $a_{2, 1} = 1, a_{4, 1} = 1, a_{6, 1} = 1$, mentre le altre celle saranno 0. 
## Obiettivo del problema
L'obiettivo strategico della Regione Calabria è localizzare tre ambulatori in modo da garantire la **massima copertura possibile della domanda** sanitaria. Questo significa privilegiare i nodi di domanda con livelli più alti di richiesta ($H_i$) e cercare di coprire il maggior numero di distretti sanitari, nel rispetto della struttura di copertura indicata dalla matrice $a_{ij}$. 
**Nota importante**: Non è garantito che tutti i nodi di domanda saranno coperti; il problema si concentra sull'ottimizzazione della copertura in base al livello di domanda.
### Traduzione in termini decisionali
#### Decisioni da prendere
1. **Localizzazione degli ambulatori**: 
   Determinare in quale dei sei siti ($J$) localizzare i tre ambulatori. La decisione può essere data da una variabile binaria $x_j$, dove: $$x_j = \begin{cases*} 1 \quad \text{se l'ambulatorio è localizzato nel sito } j \\ 0 \quad \text{altrimenti} \end{cases*}$$Con il vincolo che il numero totale di ambulatori localizzati sia pari a 3: $$\sum_{j = 1}^6 x_j = 3$$
2. **Copertura dei nodi di domanda**:
   Stabilire quali nodi di domanda saranno coperti. Questo è rappresentato tramite una variabile binaria $y_i$, dove: $$\begin{cases*} 1 \quad \text{se il nodo di domanda } i \text{ è coperto} \\ 0 \quad \text{altrimenti} \end{cases*}$$
#### Vincoli di copertura
La copertura di un nodo di domanda $i$ dipende dai siti effettivamente localizzati. In termini matematici: $$y_i \leq \sum_{j = 1}^6 a_{ij} \cdot x_j \quad \forall i \in \{1,2,\dots , 8\}$$Questo vincolo garantisce che un nodo di domanda $i$ possa essere considerato coperto solo se almeno un nodo di servizio ad esso collegato è attivo. 
#### Obiettivo di ottimizzazione
L'obiettivo è massimizzare la domanda coperta, privilegiando i nodi di domanda con livelli più alti di $H_i$. La funzione obiettivo può quindi essere espressa come:$$\max \sum_{i = 1}^8 H_i \cdot y_i$$In questa funzione: 
- $H_i$ rappresenta il livello di domanda per il nodo $i$
- La massimizzazione della somma premia i nodi con valore di $H_i$ più alti, privilegiandoli nella copertura
### Vincoli
#### Localizzazione dei tre ambulatori
Esattamente tre nodi di servizio devono essere localizzati: $$\sum_{j = 1}^6 x_j = 3$$
#### Copertura dei nodi di domanda
Un nodo di domanda $i$ può essere coperto ($y_i = 1$) solo se almeno un nodo di servizio che lo copre è stato localizzato. Questo vincolo utilizza la matrice di copertura $a_{ij}$, dove $a_{ij} = 1$ se il nodo di servizio $j$ può coprire il nodo di domanda $i$, 0 altrimenti: $$y_i \leq \sum_{j = 1}^6 a_{ij} \cdot x_j \quad \forall i \in \{1, 2, \dots, 8\}$$Questo vincolo garantisce che la copertura di $y_i$ sia condizionata dalla localizzazione di almeno un nodo di servizio collegato. 
#### Esempio di applicazione dei vincoli
##### Vincolo della copertura del nodo di domanda 1
Supponiamo che il nodo di domanda $1$ possa essere coperto da nodi di servizio 2, 3, 5. Allora il vincolo diventa: $$y_1 \leq x_2 + x_3 + x_5$$Se $y_1 = 1$, almeno uno tra $x_2, x_3, x_5$ deve essere uguale a 1, garantendo allora la copertura del nodo di domanda 1. 
##### Vincolo di somma per i nodi localizzati
Esattamente tre nodi debbono essere localizzati. Ad esempio, se i nodi 2, 3, 5 sono selezionati, avremo: $$x_2 + X_3 + x_5 = 3$$
#### Considerazioni per la struttura dei vincoli
I vincoli rispettano la struttura della matrice di copertura. Questa matrice definisce, per ciascun nodo di domanda, quali nodi di servizio possono garantirne la copertura. L’implementazione del modello assicura che:
- La copertura sia limitata ai nodi di servizio effettivamente localizzati.
- La massimizzazione della funzione obiettivo tenga conto dei livelli di domanda per privilegiare i nodi con $H_i$ più elevato. 
# Ottimizzazione dell'irraggiamento per il trattamento del tumore
Il trattamento del tumore prevede l’irraggiamento da cinque posizioni diverse, ognuna caratterizzata da un’angolazione specifica e da coefficienti di assorbimento che determinano quanta radiazione raggiunge il tumore e gli organi sani circostanti. Il tumore è circondato da quattro organi sani da preservare, e il trattamento deve rispettare soglie di sicurezza per evitare danni agli organi adiacenti.
## Componenti del modello
### Variabili decisionali
**Quantità di radiazione per posizione** ($x_j$): 
Variabile continua che rappresenta l'intensità di radiazione emessa dalla posizione $j$: $$x_j \geq 0 \quad \forall j \in \{1,2,3,4,5\}$$La radiazione può assumere valori reali, compatibili per l'unità di misura in Gray. 
### Parametri del modello
1. **Coefficienti di assorbimento** ($a_{ij}$): 
   Percentuale di radiazione emessa dalla posizione $j$ che raggiunge il tumore ($i = 0$) o un organo sano ($i = 1, 2, 3, 4$)
2. **Limite massimo per posizione** ($R_j$):
   La quantità di radiazione emssa da ciascuna posizione non può superare $R_j$: $$x_j \leq R_j \quad \forall j \in \{1,2,3,4,5\}$$
3. **Soglie massime di radiazione assorbita dagli organi sani** ($M_i$): 
   Ogni organo sano ($i = 1, 2, 3, 4$) ha un limite massimo di radiazione assorbibile: $$\sum_{i = 1}^5 a_{ij} \cdot x_j \leq M_i \quad \forall i \in \{1,2,3,4\}$$
4. **Limite totale di radiazione** ($T$): 
   L’intensità complessiva delle radiazioni utilizzate nel trattamento non può superare 60 Gray: $$\sum_{j = 1}^5 x_j \leq 60$$
## Funzione obiettivo
L’obiettivo è massimizzare l’effetto delle radiazioni sul tumore, ossia la quantità totale di radiazione assorbita dal tumore: $$Z = \max \sum_{j = 1}^5 a_{0j} \cdot x_j$$Dove $a_{0j}$ rappresenta il coefficiente di assorbimento per il tumore dalla posizione $j$. 
## Vincoli del problema
1. **Limiti sulle intensità per posizione** $$x_j \leq R_j \quad \forall j \in \{1,2,3,4,5\}$$
2. **Limite sull'assorbimento degli orgnai sani**: $$\sum_{j = 1}^5 a_{ij} \cdot x_j \leq M_i \quad \forall i \in \{1,2,3,4\}$$
3. **Limite totale sull'intensità** $$\sum_{j = 1}^5 x_j \leq 60$$
### Interpretazione del modello
1. **Coefficienti di assorbimento ($a_{ij}$)**
   Per ogni posizione $j$, i coefficienti $a_{ij}$ specificano quanto nella radiazione emessa raggiunge il tumore ($i = 0$) e gli organi sani ($i = 1, 2, 3, 4$). Ad esempio, se $a_{01} = 0.4$, il 40% della radiazione emessa dalla posizione 1 raggiunge il tumore. 
2. **Limiti di sicurezza**:
   I vincoli garantiscono che nessun organo sano superi il livello massimo di radiazione ammissibile ($M_i$) e che l'irraggiamento totale sia contenuto entro i 60 Gray disponibili
3. **Distribuzione ottimale**
   Il modello determina la quantità di radiazione $x_j$ da erogare per ciascuna posizione, tenendo conto di tutti i vincoli e massimizzando l'efficacia sul tumore. 
## Ottimizzazione dell'irraggiamento: formulazione completa del problema
### Obiettivo
L’obiettivo è massimizzare la quantità totale di radiazione assorbita dal tumore, tenendo conto dei coefficienti di assorbimento specifici per ogni posizione di irraggiamento.
La funzione obiettivo si esprime come: $$Z = \max \sum_{j = 1}^5 a_{0j} \cdot x_j$$Dove: 
- $x_j$ rappresenta la quantità di radiazione emessa dalla posizione $j$
- $a_{0j}$ è il coefficiente di assorbimento della radiazione dal cannone $j$ al tumore (prima riga della tabella).
Ad esempio: $$Z = 0.4x_1 + 0.3x_2 + 0.25x_3 + 0.7x_4 + 0.5x_5$$
### Vincoli del problema
#### Limite totale di radiazione
La somma delle radiazioni emesse da tutte le posizioni non può superare 60 Gray: $$\sum_{j = 1}^5 x_j \leq 60$$
#### Limiti di radiazione per posizione
La radiazione emessa da ciascuna posizione $j$ non può superare un valore massimo $R_j$, come specificato nella seconda tabella: $$x_j \leq R_j \quad \forall j \in \{1,2,3,4,5\}$$
#### Limiti di assorbimento per gli organi sani
Per ciascun organo sano ($i = 1,2,3,4$), la radiazione assorbita deve rispettare una soglia massima $M_i$, tenendo conto dei coefficienti di assorbimento $a_{ij}$: $$\sum_{j = 1}^5 a_{ij} \cdot x_j \leq M_i \quad \forall i \in \{1,2,3,4\}$$Questi coefficienti ($a_{ij}$) modulano la quantità di radiazione emessa da ciascuna posizione in base alla percentuale effettivamente assorbita dagli organi sani. 
#### Interpretazione dei parametri
1. $a_{ij}$: coefficiente di assorbimento che specifica la percentuale di radiazione emessa dalla posizione $j$ e assorbita dall'organo $i$ (o tumore per $i = 0$)
2. $R_j$: massimo livello di radiazione che può essere erogato dalla posizione $j$
3. $M_i$: soglia massima di radiazione assorbibile dall'organo sano $i$
4. $x_j$: radiazione erogata dalla posizione $j$
# Pianificazione della produzione di vaccini
L’obiettivo è pianificare la produzione mensile di vaccini per i prossimi quattro mesi, minimizzando i costi complessivi. I costi includono:
- **Costi di produzione interna ed esterna.**
- **Costi di giacenza per le dosi immagazzinate.**
Le decisioni riguardano la quantità di vaccini da produrre internamente, da acquistare da fornitori esterni e da immagazzinare, rispettando le limitazioni di capacità e soddisfacendo la domanda prevista.
## Dati del problema
1. **Capacità produttiva interna:**
    - Massimo 3 milioni di dosi al mese.
    - Costo unitario di produzione: 6 €/dose.
2. **Capacità produttiva esterna:**
    - Massimo 1,5 milioni di dosi al mese.
    - Costo unitario di produzione: 8 €/dose.
3. **Costo di giacenza:**
    - 2 €/dose per ogni mese di immagazzinamento.
4. **Domanda stimata (in milioni di dosi):**
    - **Mese 1:** 2,5
    - **Mese 2:** 2,8
    - **Mese 3:** 3,2
    - **Mese 4:** 3,4
5. **Orizzonte temporale:** 4 mesi.
## Componenti del modello
### Variabili decisionali
1. **Produzione interna** ($x_t$):
   Quantità di vaccini prodotti internamente nel mese $t$ ($t = 1,2,3,4$)
2. **Produzione esterna** ($y_t$): 
   Quantità di vaccini acquistati da fornitori esterni nel mese $t$ ($t = 1, 2,3,4$)
3. **Giacenza** ($s_t$)
   Quantità di vaccini immagazzinati alla fine del mese $t$
### Funzione obiettivo
Minimizzare il costo totale, che include: 
1. **Costo di produzione interna**: $$6\sum_{t = 1}^4 x_t$$
2. **Costo di produzione esterna**: $$8\sum_{t = 1}^4 y_t$$
3. **Costo di giacenza**: $$2 \sum_{t = 1}^4 s_t$$
La funzione obiettivo complessiva è quindi: $$Z = \min(6\sum_{t = 1}^4 x_t + 8\sum_{t = 1}^4 y_t + 2 \sum_{t = 1}^4 s_t)$$
### Vincoli
1. **Bilancio fra produzione, domanda e magazzino**
   Per ogni mese $t$, la produzione interna, la produzione esterna e le scorte devono soddisfare la domanda, tenendo conto delle giacenze dal mese precedente: $$x_t + y_t + s_{t - 1} = d_t + s_t \quad \forall t \in \{1 , 2, 3, 4\}$$Dove $d_t$ è la domanda del mese $t$ e $s_0$ (giacenza iniziale) è 0
2. **Capacità produttiva interna**: $$x_t \leq 3 \quad \forall t \in \{1,2,3,4\}$$
3. **Capacità produttiva esterna** $$y_t \leq 1.5 \quad \forall t \in \{1,2,3,4\}$$
4. **Giacenza non negativa** $$s_t \geq 0 \quad \forall t \in \{1,2,3,4\}$$
5. **Produzione non negativa** $$x_t \geq 0, y_t \geq 0 \quad \forall t \in \{1,2,3,4\}$$
### Interpretazione del modello
1. **Bilancio mensile:**  
    Ogni mese, la somma delle dosi prodotte e acquistate, più le scorte iniziali, deve essere sufficiente a soddisfare la domanda e lasciare eventuali giacenze per il mese successivo.
2. **Capacità produttiva:**  
    I vincoli sulle quantità prodotte (interne ed esterne) garantiscono che non si superino le capacità massime definite.
3. **Costo totale:**  
    La funzione obiettivo minimizza i costi totali, considerando sia la produzione interna ed esterna sia il magazzinaggio.
### Pianificazione della produzione e magazzino per 4 mesi
L'obiettivo è minimizzare i costi totali di gestione della produzione e del magazzino per un periodo di 4 mesi. I costi totali comprendono:
1. **Costi di produzione interna.**
2. **Costi di acquisizione esterna.**
3. **Costi di magazzinaggio.**
Il problema richiede il rispetto di vincoli legati alla capacità produttiva, alla domanda mensile e al bilancio tra produzione, domanda e magazzino.
### Componenti del modello
#### Variabili decisionali
1. **Produzione interna** ($x_i$): 
   Quantità prodotta internamente nel mese $i$, con: $$x_i \geq 0 \quad \forall i \in \{1,2,3,4\}$$
2. **Produzione esterna** ($x_i^{'}$): 
   Quantità acquistata da fornitori esterni nel mese $i$, con $$x_i^{'} \geq 0 \quad \forall i \in \{1,2,3,4\}$$
3. **Livello di magazzino** ($s_i$): 
   Quantità di vaccini immagazzinati alla fine del mese $i$, con: $$s_i \geq 0 \quad \forall i \in \{1,2,3,4\}$$
#### Funzione obiettivo:
Minimizzare i costi totali, dati dalla somma dei costi di produzione interna, produzione esterna e giacenza in magazzino: $$Z = \min \sum_{i = 1}^4 (6x_i + 8x_i^{'}+2s_i)$$dove:
- 6 €/dose è il costo di produzione interna.
- 8 €/dose è il costo di produzione esterna.
- 2 €/dose è il costo di magazzinaggio mensile.
### Vincoli 
#### Capacità di produzione
- La produzione interna è limitata a 3 milioni di dosi al mese: $$x_i \leq 3 \quad \forall i \in \{1,2,3,4\}$$
- La produzione esterna è limitata a 1.5 milioni di dosi al mese: $$x_i^{'} \leq 1.5 \quad \forall i \in \{1,2,3,4\}$$
#### Vincoli di bilancio
Per ciascun mese $i$, la quantità disponibile (somma di produzione interna, produzione esterna e magazzino iniziale) deve soddisfare la domanda e lasciare scorte per il mese successivo: $$s_{i -1} + x_i + x_i^{'}=d_i + s_i \quad \forall i \in \{1,2,3,4\}$$Dove: 
- $s_0 = 0$ (scorte iniziali)
- $d_i$ domanda stimata per il mese $i$
#### Non negatività
Tutte le variabili devono essere non negative: $$x_i \geq 0, x_i^{'}\geq 0, s_i \geq 0 \quad \forall i \in \{1,2,3,4\}$$