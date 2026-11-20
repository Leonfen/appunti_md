# Progettazione del sistema logistico per la distribuzione farmaceutica
## Orizzonte temporale e struttura logistica
Il sistema logistico è stato progettato considerando un orizzonte temporale di un anno per tutto il territorio dell'Italia regionale. L'associazione dispone di tre grandi depositi nazionali situati a Milano, Roma e Catania, con una capacità di immagazzinamento rispettivamente di 5 milioni, 4 milioni e 6 milioni di unità di farmaci.
Per migliorare l'efficienza distributiva, sono stati istituiti tre depositi locali, attraverso i quali i farmaci vengono distribuiti alle diverse aree di mercato. Questi depositi locali necessitano di un quantitativo minimo di farmaci pari a:
- **Napoli**: 4 milioni di unità
- **Bari**: 2 milioni di unità
- **Catanzaro**: 1 milione di unità
Ogni deposito locale deve rispettare i limiti minimi e massimi di approvvigionamento e stoccaggio.
## Costi di stoccaggio e trasporto
Il sistema logistico prevede due tipologie principali di costi
1. **Costi di magazzinaggio**, calcolati per ogni nodo (depositi nazionali e locali)
2. **Costi di trasporto**, calcolati fra i depositi nazionali e quelli locali. 
I costi unitari di stoccaggio per ciascun nodo sono:
- $C_1$: 3 €/unità (Milano)
- $C_2$​: 2 €/unità (Roma),
- $C_3$: 4 €/unità (Catania),
- $C_4$​: 2 €/unità (Napoli),
- $C_5$: 2 €/unità (Bari),
- $C_6$​: 3 €/unità (Catanzaro).
I costi di trasporto fra depositi nazionali ($i$) e locali $j$ sono rappresentati in una matrice. 
## Vincoli operativi
Sono presenti vincoli specifici che regolano la distribuzione:
1. **Esclusione di Catania verso Bari**: Per ragioni operative, il deposito di Catania non può fornire farmaci al deposito di Bari.
2. **Quantità minime obbligatorie**:
    - Catania deve inviare almeno 600.000 unità al deposito di Napoli.
    - Napoli deve ricevere almeno 100.000 unità.
3. **Percentuale minima di approvvigionamento**: Almeno il 40% dei farmaci destinati a Napoli deve provenire dal deposito di Roma.
## Modello di ottimizzazione
Per ottimizzare il piano logistico, è stato sviluppato un modello matematico che minimizza i costi complessivi di stoccaggio e trasporto.
#### Variabili decisionali
1. **Quantità da trasportare**: La variabile $x_{ij}$ rappresenta la quantità di farmaci trasportata dal deposito nazionale $i$ al deposito locale $j$: $$x_{ij} \quad \text{con} \quad i \in \{1,2,3\}, j \in \{1,2,3\}$$
2. **Quantità in magazzino**: la variabile $a_k$ rappresenta l'unità di farmaco presente in magazzino nel nodo $k$ con $k \in \{1, \dots, 6\}$: $$a_k \quad \text{con} \quad k = 1\text{ (Milano), 2 (Roma), 3 (Catania), 4 (Napoli), 5 (Bari), 6 (Catanzaro)}$$
### Obiettivo
L'obiettivo è minimizzare i costi totali, dati dalla somma dei costi di stoccaggio e trasporto: $$\min Z = \sum_{k = 1}^6 C_ka_k + \sum_{i = 1}^3 \sum_{j = 1}^3 T_{ij}x_{ij}$$Dove $C_k$ sono i costi unitari di magazzino e $T_{ij}$ i costi unitari di trasporto. 
### Vincoli
1. **Bilancio di approvvigionamento**: Ogni deposito locale deve ricevere almeno la quantità minima richiesta. $$\sum_{i = 1}^3 x_{ij} \geq Q_j, \quad \forall j \in \{1,2,3\}$$
2. **Capacità di stoccaggio**: Il quantitativo totale in ogni deposito non deve superare la capacità massima. $$a_k \leq \text{Capacità}_k, \quad \forall k \in \{1, \dots , 6\}$$
3. **Vincoli specifici**
	1. Almeno il 40% delle forniture di Napoli deve provenire da Roma: $$x_{21} \geq 0.4 \sum_{i = 1}^3 x_{i1}$$
Questo sistema consente di configurare il flusso ottimale di farmaci nel rispetto dei vincoli, assicurando un costo complessivo minimo.
## Configurazione a costo minimo per la logistica farmaceutica
### Obiettivo: minimizzazione dei costi
La funzione obiettivo del modello logistico consiste nel minimizzare il costo totale, dato dalla somma dei costi di trasporto e di magazzinaggio. Indichiamo con $Z$ il costo totale: $$Z = \sum_{i = 1}^3\sum_{j = 1}^3 T_{ij}x_{ij} + \sum_{k = 1}^6 C_ky_k$$Dove:
- $T_{ij}$: costo unitario di trasporto fra il deposito ($i$, nazionale) e ($j$, locale).
- $x_{ij}$: quantità di farmaci trasportata da $i$ a $j$
- $C_k$: costo unitario di stoccaggio nel nodo $k$
- $y_k$ quantità di farmaci stoccata nel nodo $k$
### Vincoli operativi
#### Capacità di stoccaggio nei depositi nazionali
Ogni deposito nazionale ha un limite massimo di capacità. Per ciascun nodo $i$ nazionale, la somma dei farmaci trasportati verso i depositi locali e quelli stoccati nel nodo deve rispettare tale limite: $$\sum_{j = 1}^3 x_{ij} + y_i \leq \text{Capacità}_i \quad \forall i \in \{1,2,3\}$$Specificando per i depositi nazionali: 
- **Milano ($i$ = 1):** $$x_{11} + x_{12} + x_{13} + y_1 \leq 5 \text{ milioni}$$
- **Roma** ($i = 2$): $$x_{21} + x_{22} + x_{23} + y_2 \leq 4 \text{ milioni}$$
- **Catania** ($i = 3$): $$x_{31} + x_{32} + x_{33} + y_3 \leq 6 \text{ milioni}$$
#### Richieste minime nei depositi locali
Ogni deposito locale deve ricevere almeno una quantità minima di farmaci per soddisfare la domanda. Inoltre, si considera l'eventualità che una parte delle unità rimanga stoccata nei magazzini locali. Per ogni nodo $j$ locale: $$\sum_{i = 1}^3 x_{ij} \geq \text{Richiesta}_j - y_j, \quad \forall_j \in \{1,2,3\}$$Specificando per i depositi locali:
- Napoli ($j = 1$): $$x_{11} + x_{21} + x_{31} \geq 4 \text{ milioni} - y_4.$$
- Bari ($j = 2$): $$x_{12} + x_{22} + x_{32} \geq 2 \text{ milioni} - y_5.$$
- Catanzaro ($j = 3$): $$x_{13} + x_{23} + x_{3} \geq 1 \text{ milione} - y_6.$$
#### Vincoli specifici
1. **Catania verso Bari**: Il deposito di Catania non può trasportare farmaci verso Bari: $$x_{32} = 0$$
2. **Minimo da Catania a Napoli**: Catania deve inviare almeno 600.000 unità a Napoli: $$x_{31} \geq 600.000$$
3. **Provenienza minima da Roma a Napoli**: Almeno il 40% dei farmaci trasportati verso Napoli deve provenire da Roma: $$x_{21} \geq 0.4 \sum_{i = 1}^3 x_{i1}$$
### Costruzione del flusso
Il flusso logistico è regolato in modo tale da rispettare la capacità dei magazzini nazionali e locali, le richieste minime dei depositi locali e le condizioni specifiche imposte. La configurazione deve essere ottimizzata per minimizzare i costi totali mantenendo un equilibrio tra quantità trasportate e quantità stoccate.
#### Limitazioni complessive
Per ciascun nodo $i$, il flusso totale di unità uscenti deve rispettare la capacità massima. Inoltre, ogni nodo $j$ locale deve soddisfare la domanda minima irchiesta. Le condizioni specifiche come quelle relative a Napoli e Catania devono essere rispettate durante il calcolo del flusso. 
#### Richieste minime dei depositi locali
##### Bari ($j = 2$)
Per il deposito locale di Bari, la quantità totale di farmaci che arriva dai depositi nazionali ($x_{1,2} + x_{2,2} + x_{3,2} \geq 2 \text{ milioni} - y_5$ Dove $y_5$ rappresenta le unità eventualmente stoccate nel deposito locale di bari. 
##### Catanzaro ($j = 3$)
Per il deposito di Catanzaro, la quantità totale di farmaci trasportata deve soddisfare la richiesta minima di 1 milione di unità, considerata la quantità stoccata: $$x_{13} + x_{23} + x_{3} \geq 1 \text{ milione} - y_6.$$Dove $y_6$ è il magazzino presente a catanzaro
#### Vincoli specifici
##### Assenza di flusso da Catania a Bari
Il trasporto di farmaci dal deposito di Catania verso Bari è escluso: $x_{3,2} = 0$
##### Flusso minimo da Catania a Napoli
Il deposito di Catania deve inviare almeno 600.000 unità di farmaci al deposito di Napoli: $$x_{3,1} \geq 600.000$$
##### Percentuale minima di farmaci da Roma a Napoli
Almeno il 40% dei farmaci ricevuti dal deposito di Napoli deve provenire dal deposito di Roma. Indichiamo il flusso totale verso Napoli come: $$\text{Flusso totale Napoli} = x_{1,1} + x_{2,1} + x_{3,1}$$Il vincolo diventa quindi: $$x_{2,1} \geq 0.4(x_{1,1} + x_{2,1} + x_{3,1})$$
#### Caratteristiche delle variabili
##### Quantità trasportate
Le variabili $x_{i,j}$, che rappresentano le unità di farmaco trasportate fra i depositi nazionali e locali, devono essere non negative. $$x_{i,j} \geq 0, \quad \forall i, j$$
##### Quantità stoccate
Le quantità stoccate nei magazzini ($y_k$) devono anch'esse essere non negative: $$y_k \geq 0, \quad \forall k$$Entrambe le variabili $x_{i,j}$ e $y_k$ rappresentano generiche unità di farmaci e, in questo contesto, non sono necessariamente intere. 
# Pianificazione degli interventi chirurgici: ottimizzazione del tempo totale
## Contesto operativo
Un grande ospedale dispone di un blocco operatorio con **quattro sale operatorie identiche**. Ogni giorno è possibile eseguire fino a dieci interventi chirurgici, ciascuno dei quali può essere assegnato a una sala qualsiasi. La durata di ogni intervento, indipendentemente dalla sala scelta, è specificata nella seguente tabella:

|**Intervento**|1|2|3|4|5|6|7|8|9|10|
|---|---|---|---|---|---|---|---|---|---|---|
|**Durata (minuti)**|50|45|75|80|60|190|90|85|55|150|
## Obiettivo
L'ospedale vuole completare **tutti gli interventi** nel **minor tempo totale possibile**, ossia minimizzare il tempo massimo richiesto tra tutte le sale per eseguire gli interventi assegnati.
## Assunzioni
1. Il **tempo di inizio** di ciascun intervento è **libero**, cioè non prefissato.
2. L'**ordinamento** degli interventi per ogni sala è flessibile e può essere deciso liberamente.
3. Ogni intervento deve essere assegnato a **una e una sola sala operatoria**.
## Struttura del problema
### Descrizione del problema
Si tratta di un problema di **assegnamento combinatorio**:
- Gli **interventi chirurgici ($i$)** devono essere assegnati a una delle quattro **sale operatorie** ($j$)
- L’obiettivo è trovare la configurazione di assegnamento che minimizzi il tempo totale di completamento delle operazioni ($T_{max}$)
Il problema prevede:
1. La distribuzione degli interventi tra le sale operatorie.
2. La determinazione della configurazione ottimale che minimizzi il tempo massimo complessivo.
### Rappresentazione matematica
#### Insiemi e variabili
**Insieme degli interventi**: $I = \{1,2, \dots, 10\}$.
**Insieme delle sale operatorie**: $J = \{1,2,3,4\}$
##### Variabile decisionale
Si introduce una variabile binaria $x_{ij}$ definita come: $$x_{ij} = \begin {cases*} 1 \quad \text{se l'intervento } i \text{ è assegnato alla sala } j \\ 0 \quad \text{altrimenti} \end{cases*}$$
##### Variabile obiettivo
Il tempo massimo richiesto per completare gli interventi è indicato con $T_{max}$
#### Funzione obiettivo
Minimizzare il tempo massimo di completamento degli interventi: $\min T_{max}$
#### Vincoli
1. **Assegnamento unico**: Ogni intervento deve essere assegnato a **una sola sala**: $$\sum_{j \in J}x_{ij} = 1, \quad \forall i \in I$$
2. **Tempo totale per ciascuna sala**: Il tempo totale richiesto da una sala $j$ è dato dalla somma dei tempi degli interventi assegnati a quella sala: $$T_j = \sum_{i \in I}d_i \cdot x_{ij}, \quad \forall j \in J$$Dove $d_i$ è la durata dell'intervento $i$
3. **Tempo massimo complessivo**: Il tempo massimo complessivo deve essere maggiore o uguale al tempo richiesto da ciascuna sala: $$T_j \leq T_{max}, \quad \forall j \in J$$
4. **Non negatività e binarietà**: $$x_{ij} \in \{0,1\}, \quad \forall i \in I, \forall j \in J$$
#### Esempio di configurazione
Supponiamo di avere la seguente distribuzione degli interventi:
- **Sala 1**: Interventi 1, 4, 6.
- **Sala 2**: Interventi 2, 5.
- **Sala 3**: Interventi 3, 7, 8.
- **Sala 4**: Interventi 9, 10.
#### Calcolo dei tempi
Se i tempi sono rappresentati sull'asse temporale $t$, il tempo massimo sarà determinato dalla sala col completamento più lungo. Ad esempio: 
- Sala 1: $50 + 80 + 190 = 320$ minuti
- Sala 2: $45+60 = 105$ minuti
- Sala 3: $75+90+85 = 250$ minuti
- Sala 4: $55 + 150 = 205$ minuti
In questo caso, il **tempo massimo** è $T_{max} = 320$ minuti

### Ottimizzazione del tempo complessivo per la pianificazione degli interventi
Il problema consiste nel minimizzare il **tempo complessivo di completamento** di dieci interventi chirurgici distribuiti su quattro sale operatorie. Questo tempo complessivo, indicato come **tempo massimo di completamento** ($T$) dipende dalla configurazione scelta per assegnare gli interventi alle sale. Ogni possibile configurazione produce un valore diverso di $T$, il quale rappresenta l'estremo superiore del tempo richiesto per completare tutte le operazioni.
#### Definizione della variabile chiave
##### Tempo massimo ($T$)
Il tempo massimo $T$ è una variabile il cui valore dipende dalla distribuzione degli interventi. Deve essere: $$T \geq 0$$e rappresenta il limite superiore del tempo necessario per completare tutte le operazioni su tutte le sale operatorie. L’obiettivo è minimizzare $T$.
##### Funzione obiettivo
L'obiettivo è completare tutti gli interventi nel minor tempo possibile, riducendo il valore di $T$. La funzione obiettivo è quindi: $$\min Z = T$$
#### Vincoli del problema
##### Assegnazione unica degli interventi
Ogni intervento deve essere assegnato a **una sola sala operatoria**. Per ciascun intervento $i$, la somma delle variabili binarie $x_{ij}$, che indicano l'assegnazione dell'intervento $i$ alla sala $j$, deve essere pari a 1: $$\sum_{j = 1}^4 x_{ij} = 1, \quad \forall i \in \{1,2, \dots, 10\}$$Dove: 
- $x_{ij} = 1$: se l'intervento $i$ è assegnato alla sala $j$
- $x_{ij} = 0$, altrimenti
##### Durata complessiva degli interventi per sale
Per ciascuna sala $j$, il tempo totale richiesto per completare tutti gli interventi assegnati non deve superare il tempo massimo $T$. Questo si traduce nel vincolo: $$\sum_{i = 1}^{10} d_i \cdot x_{ij} \leq T, \quad \forall j \in \{1,2,3,4\}$$Dove: 
- $d_i$: durata dell'intervento $i$
- $T$ tempo massimo complessivo
##### Non negatività
Le variabili $x_{ij}$ devono essere binarie: $$x_{ij} \in \{0,1\} \quad \forall i, j$$La variabile $T$ deve essere positiva: $$T \geq 0$$
#### Analisi grafica e significato di $T$
Il tempo massimo $T$ corrisponde al **segmento più lungo** fra i tempi di completamento delle sale operatorie
- Sala 1 $\sum d_i$ per gli interventi assegnati
- Sala 2: $\sum d_i$ per gli interventi assegnati
- Sala 3 e 4, analogalmente
Il valore di $T$ è il massimo di questi segmenti: $$T = \max (\sum_{i \in I_j} d_i), \quad \forall j \in \{1,2,3,4\}$$Dove $I_j$ è l'insieme degli interventi assegnati alla sala $j$. 
#### Relazione fra funzione obiettivo e vincoli
- La **funzione obiettivo** mira a ridurre il valore di $T$ il più possibile
- I **vincoli** garantiscono che la configurazione scelta sia consistente con la durata effettiva degli interventi e con la necessità che ogni intervento venga assegnato a una sola sala.
#### Procedura risolutiva
**Rappresentazione delle Decisioni**:
- Determinare il valore di $x_{ij}$ per ciascun $i$ e $j$, ossia quale intervento assegnare, a quale sala. 
**Calcolo del Tempo Massimo**: 
- Per ogni configurazione, calcolare il tempo totale richiesto da ciascuna sala e identificare anche il massimo fra questi.
**Ottimizzazione**:
- Fra tutte le configurazioni ammissibili, selezionare anche quella che minimizza $T$