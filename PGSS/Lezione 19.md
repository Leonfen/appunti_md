# Strutturazione della lista d'attesa e pianificazione settimanale
Per la gestione dei pazienti in attesa di trattamenti radioterapici, si adotta un sistema di pianificazione settimanale che suddivide ogni giorno in vari slot temporali. I pazienti in lista d'attesa sono organizzati in un insieme, che denominiamo $J$, dove ogni elemento rappresenta un paziente specifico. Definiamo quindi un sottoinsieme di pazienti come $j$, con valori che vanno da $j$, dove ogni elemento rappresenta un paziente specifico. Definiamo un sottinsieme di pazienti come $j$, con valori che vanno da $j = 1, 2, \dots, \frac{|J|}2$ cioè fino alla metà della cardinalità di $J$
Parallelamente, per i giorni della settimana definiamo l'insieme $K$, dove ogni giorno della settimana è rappresentato da un indice $k$ che varia da 1 fino alla cardinalità di $K$, denotata come $|K|$. 
## Strutturazione degli slot temporanei
![[Pasted image 20250128221856.png]]
Gli slot temporali, ovvero i singoli intervalli all'interno di ciascun giorno, sono rappresentati dall'insieme $W$. Anche in questo caso, ciascuno slot ha un indice $w$ che varia fino a 1 fino alla cardinalità $W$, indicata come $|W|$. Questi tre insiemi ($J, K, W$) costituiscono la struttura combinatoria necessaria a rappresentare il problema di pianificazione
### Attributi clinici del paziente
Per ciascun paziente, è necessario determinare due attributi specifici per ottimizzare la pianificazione del trattamento:
1. **Numero di sedute settimanali prescritte**: Indicato con $E_j$, rappresenta il numero di sedute settimanali stabilite dal medico radioterapista al momento della pianificazione del trattamento. Questo numero viene deciso in base alla frazionamento della dose e, nella pratica clinica, rimane costante per tutto il ciclo di trattamento.
2. **Priorità clinica**: Denotata con $PR_j$, la priorità è assegnata durante la visita iniziale e segue tipicamente quattro livelli: urgente, non urgente, palliativo urgente e palliativo non urgente. Questi livelli vengono ordinati per importanza e influenzano l’ordine di assegnazione delle risorse.
#### Codifica delle proprietà
Per facilitare la gestione delle priorità, queste possono essere codificate utilizzando potenze di 10. Ad esempio: 
- Priorità massima: 1000 = 10^3
- Seconda priorità = 100
- Terza priorità = 10
- Priorità minima = 1
Questo sistema permette di gestire in modo efficiente i pazienti con livelli di priorità diversi, favorendo l'accesso ai pazienti più urgenti.
#### Dinamica del processo di assegnazione delle celle
La pianificazione non avviene in un contesto statico: molte celle (slot temporali in giorni specifici) possono risultare già occupate da pazienti che hanno iniziato il loro ciclo di trattamento nelle settimane precedenti. La rappresentazione della situazione attuale si basa su una "fotografia" della settimana corrente, che comprende sia nuovi pazienti che iniziano il trattamento sia quelli che proseguono le sedute programmate nelle settimane precedenti.
#### Utilizzo di una maschera per le celle occupate
Per tener traccia delle celle già assegnate, si adotta una maschera che distingue tra slot liberi e occupati. La convenzione è semplice:
- 0 indica una cella libera
- 1 indica una cella occupata
Questa notazione consente di visualizzare rapidamente la disponibilità di slot e di pianificare i trattamenti in modo efficiente, evitando sovrapposizioni e garantendo la continuità del ciclo di sedute per ciascun paziente.
#### Matrice di pianificazione e codifica degli slot
Per gestire l'assegnazione dei pazienti in attesa, costruiamo una matrice di pianificazione chiamata "schede". Questa matrice ha una dimensione pari alla cardinalità di $K$ righe (corrisponde ai giorni della settimana) e $W$ colonne (che rappresentano i singoli slot temporali all'interno di ogni giorno). Il valore di ciascun elemento della matrice sarà: 
- 1 se lo slot è già occupato
- 0 se lo slot è disponibile
Questa struttura rappresenta la disponibilità settimanale e tiene conto dei pazienti che hanno già avviato il loro ciclo nelle settimane precedenti, creando una "fotografia" della settimana corrente.
#### Estrazione del paziente e determinazione della prima seduta
![[Pasted image 20250128222456.png]]
Il processo inizia con l’estrazione di un paziente dalla lista d’attesa. Dopo aver selezionato il paziente che deve avviare il ciclo di trattamento, occorre stabilire la tempistica della sua **prima seduta**, che deve occupare due slot consecutivi in un giorno specifico, come prescritto dai requisiti.
Una volta estratto il paziente, identifichiamo
- Il giorno della settimana, $k \in K$
- Lo slot temporale, $w \in W$
In cui il paziente $j$ avrà la sua prima seduta. 
Questa prima seduta è particolarmente importante perché richiede la disponibilità di due slot consecutivi nello stesso giorno, in conformità con le prescrizioni del trattamento.
##### Pianificazione delle sedute settimanali
Dopo aver programmato la prima seduta, si procede a pianificare le successive sedute settimanali per il paziente. Il numero totale di sedute per settimana è determinato dal parametro $E_j$, che è stato stabilito durante la visita iniziale e non deve essere variato durante il ciclo di trattamento
I giorni e gli slot per le sedute successive vengono programmati in modo tale da rispettare i requisiti clinici del paziente, con l’eventuale necessità di sedute consecutive su giorni specifici.
#### Decisioni binarie per l'assegnazione degli slot
![[Pasted image 20250128222704.png]]
L’intero processo di assegnazione può essere descritto come una serie di decisioni binarie:
1. **Avvio del ciclo di trattamento**: per ciascun paziente $j$ in lista, si definisce una variabile binaria $x_j$ che indica se il paziente inizia o meno il suo ciclo di trattamento: $$
\begin{cases*}1 & \text{se il paziente j inizia il ciclo}  \\ 0 & \text{altrimenti} \end{cases*}$$
2. **Assegnazione dello Slot per la Prima Seduta**: Una volta deciso che un paziente inizierà il trattamento, occorre determinare il giorno $k$ e lo slot $w$ in cui avrà la sua prima seduta. Anche questa è una decisione binaria, rappresentata da una variabile $t_{j,k,w}$: $$\begin{cases*}1 & \text{se il paziente j avrà la prima seduta nel giorno k e slot w}  \\ 0 & \text{altrimenti} \end{cases*}$$Questa variabile binaria viene definita per ogni combinazione di paziente, giorno e slot, assicurando che la prima seduta del paziente sia assegnata in conformità con la pianificazione settimanale e con gli slot disponibili.
### Struttura generale del problema di pianificazione
La struttura del problema di pianificazione è caratterizzata da tre decisioni principali:
- **Selezione del paziente** dalla lista d'attesa,
- **Assegnazione del giorno e dello slot** per la prima seduta,
- **Pianificazione delle sedute successive** in base ai requisiti di $E_j$
Queste decisioni, codificate tramite variabili binarie, guidano l’intero processo di programmazione e permettono di ottimizzare l’assegnazione delle risorse in base alla disponibilità settimanale degli slot e alla priorità dei pazienti.
#### continuazione del trattamento per i pazienti: decisione binaria
La terza decisione nel processo di pianificazione riguarda la continuità del trattamento per un paziente $j$ in specifici giorni e slot. Per ogni giorno $k$ e slot $w$ definiamo allora una variabile binaria $y_{j,k,w}$: $$\begin{cases*}1 & \text{se il paziente j avrà una seduta il giorno k nello slot w}  \\ 0 & \text{altrimenti} \end{cases*}$$Questo tipo di variabile consente di simulare le operazioni eseguite dal computer nel ciclo di assegnazione degli slot, iterando sistematicamente tra le celle della matrice di pianificazione e determinando se uno slot è disponibile per il paziente selezionato.
#### Obiettivo della pianificazione: massimizzare l'efficienza e l'efficacia
L’obiettivo generale del sistema di pianificazione è garantire sia la massima efficacia sia la massima efficienza nell’uso delle risorse sanitarie, specialmente per l'erogazione dei trattamenti radioterapici. In questo contesto:
- **Massima efficacia** implica assicurare che i pazienti in lista d’attesa siano appropriati, ossia che abbiano un reale bisogno clinico per il servizio.
- **Massima efficienza** implica sfruttare al meglio tutti gli slot disponibili, riempiendo ogni slot del calendario settimanale per minimizzare i tempi morti della macchina radioterapica.
Ottimizzare l’uso degli slot settimanali consente di accelerare il flusso dei pazienti, ridurre i tempi di attesa e garantire un migliore utilizzo delle risorse del reparto. Un sistema efficiente che evita periodi di inattività della macchina contribuisce indirettamente a migliorare la qualità del servizio offerto ai pazienti, svuotando più rapidamente la lista d’attesa e garantendo accesso tempestivo ai trattamenti.
#### Funzione obiettivo: massimizzare i pazienti ammessi ponderati per priorità clinica
![[Pasted image 20250128223311.png]]
L'obiettivo finale della pianificazione può essere espresso in una funzione obiettivo $Z$ da massimizzare. Tale funzione rappresenta il numero di pazienti che avviano il loro ciclo di trattamento, ciascuno ponderato in base alla propria priorità clinica. Formalmente, la funzione obiettivo può essere definita come: $$Z = \sum_{j \in J}PR_J \cdot x_j$$Dove 
- $x_j$ è una variabile binaria che vale 1 se il paziente $j$ inizia il ciclo e $0$ altrimenti
- $PR_j$ è il peso assegnato al paziente $j$ in funzione della sua priorità clinica
Questa funzione obiettivo tiene conto non solo del numero totale di pazienti trattati, ma anche della priorità di ciascun paziente, per assicurare che i pazienti più urgenti siano trattati per primi. Il valore massimo della funzione obiettivo è limitato dalla dimensione della lista d’attesa. Ad esempio, se nella lista vi sono 100 pazienti e tutti possono essere ammessi al ciclo, la funzione raggiunge il suo valore massimo rispetto alla priorità complessiva dei pazienti ammessi.
##### Formula della funzione obiettivo: pesatura delle priorità cliniche
La funzione obiettivo, finalizzata a massimizzare l’ammissione dei pazienti in base alla loro priorità clinica, può essere espressa come somma pesata dei pazienti in lista, ciascuno ponderato dalla propria priorità. Formalmente, questa funzione obiettivo è data da: $$Z = PR_1 \cdot x_1 + PR_2 \cdot x_2 + \dots + PR_n \cdot x_n$$Dove: 
- $PR_j$ rappresenta la priorità del paziente $j$
- $x_j$ è una variabile binaria che vale 1 se il paziente $j$ è ammesso al ciclo e $0$ altrimenti
- $n$ indica la dimensione della lista d'attesa, ossia il numero totale dei pazienti. 
Questo approccio di ponderazione permette di dare precedenza ai pazienti con priorità più alta, favorendo coloro che hanno esigenze cliniche più urgenti.
##### Vantaggi e limitazioni della funzione obiettivo
Quando si massimizza una funzione costituita dalla somma di questi termini ponderati, la priorità dei pazienti con pesi più alti (ad esempio, quelli con $PR_j = 1000$ rispetto a quelli con $PR_j = 1$) tende a prevalere. Ne deriva che i pazienti con priorità molto alta vengono ammessi più frequentemente, lasciando spesso in lista d'attesa i pazienti con priorità minore.
Questo esempio mostra chiaramente che il paziente con priorità più alta (peso 1000) è favorito rispetto a quello con priorità più bassa (peso 1), determinando uno sbilanciamento nella selezione dei pazienti.
##### Mitigazione delle priorità estreme
![[Pasted image 20250128223630.png]]
Questa forma di funzione obiettivo, se applicata rigidamente, rischia di privilegiare sempre i pazienti con priorità altissima, mentre coloro che hanno una priorità clinica inferiore rimangono in lista d’attesa. Per evitare tale rigidità, è possibile introdurre una modifica nella formulazione della funzione obiettivo. Una versione più articolata della funzione obiettivo potrebbe essere ottenuta attraverso un approccio empirico, basato su simulazioni e test che cercano di bilanciare l’ammissione dei pazienti, mantenendo comunque un’adeguata considerazione della priorità.
##### Approccio empirico e compromessi
L’approccio empirico consiste in una serie di prove iterative, senza una motivazione teorica rigorosa, ma con l’obiettivo di trovare un compromesso soddisfacente che consenta di ammettere un mix di pazienti con varie priorità. In altre parole, si effettua una ricerca empirica finché non si trova una formulazione che ottimizzi il compromesso tra efficienza e giustizia nella gestione della lista d’attesa.
#### Condizioni e vincoli della funzione obiettivo
A questo punto, per completare la funzione obiettivo, è essenziale considerare anche le condizioni e i vincoli che regolano il sistema. Questi vincoli assicurano che la funzione obiettivo massimizzi l’ammissione dei pazienti nel rispetto delle risorse disponibili e della capacità della struttura, mantenendo un equilibrio tra l’efficacia clinica e l’efficienza operativa.
### Condizioni logiche e requisiti di consistenza per la pianificazione degli slot
![[Pasted image 20250128223737.png]]
Per assicurare che la pianificazione degli slot sia coerente e rispetti criteri di buon senso e requisiti tecnici, sono stati stabiliti alcuni vincoli. Questi vincoli derivano sia da considerazioni logiche sia da specifici requisiti imposti dagli esperti del settore, in particolare dal reparto di radioterapia.
#### Vincolo di unicità per gli slot
Ogni slot deve essere associato a una sola attività specifica per evitare sovrapposizioni. Questo vincolo logico assicura che in ogni slot possa esserci:
- La prima seduta del ciclo per un paziente appena estratto,
- Oppure una seduta successiva, necessaria per proseguire il trattamento settimanale del paziente.
In sostanza, in ogni slot ($k, w$), può essere presente **una solo novità** per garantire la consistenza logica e corretto utilizzo delle risorse. 
#### Requisito per la prima seduta: occupazione di slot consecutivi
Un requisito specifico stabilisce che la prima seduta del ciclo di trattamento di un paziente deve occupare **due slot consecutivi**. Per implementare questa condizione, utilizziamo la variabile decisionale $t$ relativa al paziente $j$:
- Se $t_{j,k,w} = 1$, significa che il paziente $j$ inizia il ciclo nello slot ($k, w$)
- Questo implica che anche lo slot successivo ($k, w+1$) debba essere occupato
Per rappresentare questa occupazione consecutiva, introduciamo una **variabile ausiliaria** chiamata $\text{aux}_{j,k,w}$ per ogni slot, che garantisce che quando la variabile $t_{j,k,w}$ vale 1, anche $t_{j,k,w+1}$ assuma il valore 1. Questa condizione è stata definita come necessaria dal reparto per garantire che il paziente inizi il trattamento con una seduta estesa. 
#### Utilizzo di una maschera per slot occupati
In aggiunta alla variabile ausiliaria, è prevista una **maschera** indicata con $R$ per segnalare gli slot occupati in modo permenante, dove $R_{j,k,w} = 1$ indica che lo slot è riservato e non può essere modificato. Questa maschera serve a bloccare lo slot ($k, w + 1$) una volta che il ciclo è stato avviato, assicurando che i due slot consecutivi siano riservati per la prima seduta del paziente.
#### Vincolo di attività unica per slot
Un ulteriore vincolo di consistenza impone che, per ogni cella del calendario settimanale (ogni combinazione di $k$ e $w$), ci sia **al massimo una sola attività**. Le variabili binarie coinvolte devono quindi essere tali che solo una di esse possa assumere il valore 1 per ciascuno slot, assicurando che: $$\sum_j y_{j,k,w}+t_{j,k,w} \leq 1$$Dove: 
- $y_{j,k,w}$ rappresenta le sedute successive del paziente $j$
- $t_{j,k,w}$ rappresenta la prima seduta del ciclo per il paziente $j$
#### Riassunta della logica di pianificazione
In sintesi, il sistema di vincoli e maschere impostato garantisce:
1. **Unicità dell'attività per slot**: ogni slot può ospitare al massimo un’attività per evitare conflitti.
2. **Occupazione consecutiva per la prima seduta**: la prima seduta del ciclo di ogni paziente occupa due slot consecutivi.
3. **Riserva permanente tramite maschera**: la maschera RRR blocca gli slot che devono rimanere riservati una volta assegnati.
Questi vincoli assicurano una pianificazione efficace e consistente, in linea con i requisiti operativi del reparto di radioterapia e la necessità di ottimizzare l'uso degli slot disponibili.
#### Vincoli e condizioni per la consistenza nella pianificazione degli slot
![[Pasted image 20250128225906.png]]
Per assicurare un utilizzo corretto e non sovrapposto degli slot, la pianificazione settimanale deve rispettare una serie di condizioni logiche e requisiti clinici. Questi requisiti derivano sia dalle linee guida cliniche sia dalle necessità operative della radioterapia.
##### Condizione 1: unicità di attività in ogni slot
In ogni slot $(k, w)$ della settimana può essere presente **al più una sola attività**. Questo significa che: 
- Ogni slot può essere occupato da una sola seduta (o attività),
- Oppure può rimanere vuoto (valore 0).
Formalmente, definiamo una variabile binaria $R_{j, k, w}$ che vale: 
- 1 se lo slot ($k, w$) è occupato per una seduta (iniziale o successiva) o se è già riservato per pazienti che hanno iniziato il trattamento nelle settimane precedenti
- 0 altrimenti
In questo modo, se uno slot è occupato da una qualsiasi attività, tutte le altre variabili relative a quell’attività dovranno essere pari a zero. Questo vincolo di esclusività assicura che non ci sia sovrapposizione tra le sedute nello stesso slot.
##### Condizione 2: una sola seduta per paziente al giorno
Ogni paziente può ricevere **al massimo una seduta al giorno**. Questo requisito, basato su linee guida cliniche, previene la pianificazione di più sedute giornaliere per lo stesso paziente.
La condizione è espressa come segue:$$\sum_w y_{j, k, w}\leq 1 \space \space \space ∀j, k$$Dove: 
- $y_{j, k, w}$ è una variabile binaria che indica se il paziente $j$ ha una seduta nello slot ($k, w$)
In altre parole, per ogni paziente $j$ e giorno $k$, la somma degli $y_{j, k, w}$ su tutti gli slot $w$ deve essere al massimo 1, garantendo che al più uno slot sia assegnato al paziente in quel giorno. 
##### Condizione 3: una sola prima seduta nel ciclo per ogni paziente. 
Ogni paziente può avere **una sola prima seduta** all’interno dell’intero calendario settimanale. Questa condizione riguarda la variabile $t_{j, k, w}$, che rappresenta la prima seduta del ciclo per il paziente $j$
La condizione è formalizzata come: $$\sum_k \sum_w t_{j, k, w} \leq 1 \space \space \space \space ∀j$$Dove: 
- $t_{j, k, w} = 1$ indica che il paziente $j$ ha la prima seduta del ciclo nello slot $(k, w)$
Questa somma si estende su tutti i giorni $k$ e slot $w$ della settimana, garantendo quindi che ogni paziente $j$ abbia al massimo una sola prima seduta, che avvia il suo ciclo di trattamento. Questo vincolo assicura che la prima seduta del ciclo di ciascun paziente si unica e ben identificata all'interno del calendario. 
Queste tre condizioni stabiliscono un quadro di pianificazione coerente e non sovrapposto:
1. **Unicità di attività per slot**: ogni slot è associato a una sola attività o rimane vuoto.
2. **Una seduta giornaliera per paziente**: ciascun paziente può avere al massimo una seduta al giorno.
3. **Una sola prima seduta per ciclo**: ogni paziente può avere solo una prima seduta settimanale, necessaria per avviare il ciclo.
In questo modo, il sistema di pianificazione assicura la consistenza nella gestione degli slot, rispettando le priorità cliniche e ottimizzando l’uso delle risorse per garantire un servizio efficiente e organizzato.
### Vincoli per la gestione degli slot consecutivi e delle sedute prescritte
Nella pianificazione settimanale dei trattamenti radioterapici, i vincoli devono rispettare criteri logici e requisiti clinici imposti. Di seguito sono riportati i vincoli relativi all’uso degli slot consecutivi e al numero di sedute prescritte, nonché le relazioni tra le variabili coinvolte.
##### Condizione 1: assegnazione di due slot consecutivi per la prima seduta
Per ogni paziente $j$, la **prima seduta** deve occupare due slot consecutivi una sola volta nel ciclo di trattamento. Questo requisito implica che la variabile $t_{j, k, w}$, che rappresenta la prima seduta per un paziente, valga 1 in due slot consecutivi e in nessun altro slot. Di conseguenza, la variabile $r$, legata a $t$, seguirà questo stesso criterio. 
Il vincolo è espresso come: $$\sum_k \sum_w r_{j, k, w} \leq 1 \space \space \space \space ∀j$$Dove $r_{j, k, w}$ rappresenta gli slot consecutivi riservati alla prima seduta. Questo assicura che ogni paziente occupi due slot consecutivi solo una volta nel ciclo.
##### Condizione 2: numero esatto di sedute prescritte per settimana
Un requisito fondamentale del trattamento è che ogni paziente ammesso al ciclo (indicato dalla variabile $x_j = 1$) deve completare esattamente il numero di sedute settimanali prescritte, rappresentato da $E_j$. Ad esempio, se $E_j = 4$, il paziente dovrà anche effettuare quattro sedute a settimana. 
Questo si tradurrà quindi nel vincolo $$\sum_k \sum_w y_{j, k, w} = E_j \cdot x_j$$Dove: 
- $y_{j, k, w} = 1$ indica che il paziente $j$ ha una seduta nello slot ($k, w$)
- $E_j$ è il numero di sedute settimanali prescritte per il paziente $j$
- $x_j = 1$ significa che il paziente $j$ è stato ammesso al ciclo. 
Questo vincolo garantisce che i pazienti completino il numero di sedute stabilito e non possano essere assegnate sedute in eccesso o in difetto.
###### Relazione fra le variabili $t$ e $y$
La variabile $t$ rappresenta la prima seduta nel ciclo del paziente, mentre $y$ rappresenta le sedute complessive, comprese anche quelle successive. Se $t_{j, k, w} = 1$, allora anche $y_{j,k,w}$ deve valore 1, dato che la prima seduta è una seduta a tutti gli effetti. Tuttavia, $y$ può valore 1 anche nelle sedute successive, dove $t$ non deve necessariamente valore 1. 
Questa relazione è formalizzata anche come: $$y_{j,k,w} \geq t_{j,k,w}$$In altre parole, se $t_{j,k,w} = 1$, anche $y_{j,k,w} = 1$, ma non è obbligatorio che che $t_{j,k,w} = 1$ se $y_{j,k,w} = 1$
##### Ultima condizione: costruzione del calendario settimanale
Infine, un vincolo implicito, ma cruciale, è la corretta costruzione del calendario settimanale. Ogni slot deve seguire una logica che rispetti la priorità dei pazienti e la coerenza delle variabili. Questo garantisce che il calendario non includa sovrapposizioni o conflitti tra sedute, mantenendo ogni slot occupato secondo i criteri definiti.
Queste condizioni, nel loro insieme, garantiscono che il sistema di pianificazione possa gestire i pazienti in modo efficiente, rispettando sia la logica operativa sia le prescrizioni cliniche, e ottimizzando l'uso delle risorse disponibili.
#### Vincolo per la continuità delle sedute: giorni consecutivi
Un paziente che necessita di un numero specifico di sedute settimanali deve completarle in giorni consecutivi. Ad esempio, se un paziente ha bisogno di 4 sedute settimanali e il reparto è aperto dal lunedì al venerdì, è possibile che inizi il ciclo il mercoledì, ma solo se inizia al più tardi il martedì per rispettare i giorni consecutivi.
##### Calcolo del giorno limite di inizio
Per garantire che le sedute settimanali si svolgano in giorni consecutivi, è necessario determinare il **giorno limite di inizio** per ciascun paziente. Definiamo questa soglia come $\text{d\_lim}_j$, il giorno entro il quale il paziente $j$  deve iniziare le sedute settimanali per completare entro la settimana. Il giorno limite è quindi calcolato come: $$\text{d\_lim}_j = |K| -E_j +1$$Dove: 
- $|K|$ è il numero totale di giorni in cui il reparto è operativo (ad esempio, 5 giorni da lunedì a venerdì)
- $E_j$ è il numero di sedute prescritte per il paziente $j$
Per esempio, se $E_j  = 4$ sedute e $|K| = 5$, il giorno limite sarà:$$\text{d\_lim}_j = 5-4+1 = 2$$Questo indica che il paziente deve iniziare il ciclo **al più tardi il martedì** per rispettare il requisito di giorni successivi. 
##### Condizione per la pianificazione in giorni successivi
Dopo aver stabilito il giorno limite $\text{d\_lim}_j$, ogni paziente $j$ deve iniziare il ciclo entro quel giorno e completare le sedute in giorni consecutivi. La condizione si formalizza come: $$\sum_w t_{j, k, w} \geq 1 \space \space \space ∀k \leq \text{d\_lim}_j$$dove:
- $t_{j, k, w} = 1$ indica che il paziente $j$ ha inizia il ciclo nel giorno $k$ e slot $w$
- $k$ varia fra il primo giorno e il giorno limite $\text{d\_lim}_j$
##### Pianificazione di sedute successive
Per le sedute successive, assegniamo la variabile $y$ per garantire che ogni seduta del paziente si verifichi in giorni consecutivi. L'insieme degli slot per le sedute successive viene calcolato con: $$\sum_{s = k}^{k+E_j-1}y_{j,s,w} = E_j \cdot x_j$$Dove: 
- $s$ è un indice che scorre sui giorni consecutivi, a partire dal giorno $k$
- $x_j = 1$ indica che il paziente è stato ammesso al ciclo settimanale. 
###### Esempio di applicazione
Consideriamo un paziente $j$ che necessita di 3 sedute settimanali con un reparto operativo 5 giorni (da lunedì a venerdì). In questo caso, il giorno limite $\text{d\_lim}_j$ è 3 (mercoledì): $$\text{d\_lim}_j = 5 - 3 + 1 = 3$$Il paziente può iniziare il ciclo al più tardi il mercoledì, e completare le sedute nei giorni consecutivi rimanenti della settimana.
###### Sintesi del vincolo
In sintesi, questa condizione impone che:
1. Ogni paziente inizi il ciclo entro il giorno limite per rispettare i giorni consecutivi,
2. Le sedute settimanali si svolgano in modo contiguo, senza interruzioni nei giorni successivi.
Questo vincolo assicura che il trattamento sia completato entro i limiti settimanali, ottimizzando l’efficienza del calendario e rispettando le esigenze cliniche dei pazienti.
#### Pianificazione delle sedute per giorni consecutivi
Per rispettare il requisito delle sedute consecutive, si applica lo stesso criterio per tutti i pazienti. Ogni paziente $j$, una volta avviato il ciclo, deve completare il numero di sedute prescritte in giorni consecutivi. La somma delle sedute in giorni successivi assicura che il paziente rispetti la programmazione settimanale. 
##### Sommatoria per assegnare sedute consecutive
Consideriamo che il ciclo per un paziente possa iniziare in uno qualsiasi dei giorni fino al **giorno limite** $\text{d\_lim}_j$. Se il paziente $j$ inizia il trattamento il giorno 1, allora deve svolgere le sedute nei tre giorni consecutivi (ad esempio, lunedì, martedì, e mercoledì), affinché il requisito di continuità sia soddisfatto.
La condizione può essere espressa come: $$\sum_w y_{j, 1, w} + \sum_w y_{j, 2, w} + \sum_wy_{j, 3, w} \geq E_j$$Dove: 
- $y_{j, k, w} = 1$, indica che il paziente $j$ ha una seduta il giorno $k$ nello slot $w$
- $E_j$ è il numero di sedute settimanali prescritte. 
Questo vincolo richiede che, per soddisfare il ciclo, le sedute siano assegnate in giorni consecutivi fino a raggiungere $E_j$
##### Esempio di applicazione: giorno di inizo e giorni successivi
Se il paziente $j$ ha bisogno di 3 sedute settimanali e inizia il ciclo il lunedì:
1. Avrà la prima seduta il lunedì, la seconda il martedì, e la terza il mercoledì.
2. Analogamente, se inizia il ciclo il martedì, farà le sedute il martedì, mercoledì, e giovedì.
3. Se il ciclo inizia il mercoledì, le sedute si svolgeranno mercoledì, giovedì e venerdì.
In altre parole, per ogni giorno di inizio $k$ (fino a $\text{d\_lim}_j$), le sedute dovranno essere distribuite in giorni consecutivi fino a completare il numero di sedute richieste.
##### Vincoli di coerenza fra $T$ e $Y$
Tenendo conto della relazione tra le variabili $T$ (che rappresenta la prima seduta) e $Y$ (che rappresenta tutte le sedute), è necessario garantire che ogni ciclo venga avviato correttamente. Ad esempio: 
- Se il paziente inizia il ciclo lunedì $T_{j, 1, w} = 1$ per lo slot corrispondente alla prima seduta, e $Y_{j,k,w} = 1$ nei giorni successivi per ogni seduta successiva
- Questo assicura che ogni giorno di seduta abbia un solo $Y_{j,k,w} = 1$, senza sovrapposizioni, in conformità con i vincoli precedenti. 
##### Sintesi del vincolo di continuità
In conclusione, questo vincolo assicura che:
1. Ogni paziente inizi il ciclo entro il giorno limite per rispettare la continuità settimanale,
2. Le sedute si svolgano nei giorni successivi senza sovrapposizioni, rispettando i requisiti operativi.
Questa struttura di pianificazione garantisce una distribuzione efficace delle sedute settimanali per ciascun paziente, consentendo al sistema di massimizzare la capacità e rispettare i requisiti clinici.
