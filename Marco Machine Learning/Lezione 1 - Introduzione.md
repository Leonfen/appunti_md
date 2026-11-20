Prof Ferragina
luca.ferraggina@unica.it
Teams 31buh47
Ufficio: cubo41C, terzo piano

**Autore Appunti: Marco De Crea**
**Redattore, co-autore, fact-checker, direttore e grande capo: Michele De Rose (Magnifico dei magnifici)**

Le note di approfondimento saranno segnate<span style="color:rgb(0, 176, 240)"> in azzurro</span> [^1]

Lezione 1 - 25.02.2025
Differenze tra metodi tradizionali di apprendimento e metodi di deep learning:
* Nei primi l'approccio è basato su regole predefinite, modelli statistici e algoritmi, con una richiesta di una minor quantità di dati, ma con una maggiore qualità richiesta per acquisire informazioni nell'apprendimento e poterle memorizzare
* Nei secondi l'approccio si basa sulle reti neurali a molteplici livelli (accennate nel corso di data mining) che lavorano su una mole impressionante di dati ai fini della risoluzione di problemi di elevata complessità
L'intelligenza artificiale (IA) si basa sulla capacità di elaborare informazioni e compiere determinate attività in modo autonomo, simulando in alcuni casi il comportamento umano. Attualmente, i sistemi di IA sono in grado di eseguire compiti specifici, come il riconoscimento di immagini o l'analisi di segnali audio.
Un vantaggio quindi sistemico dell'uso di IA è la loro capacità di elaborare grandi moli di informazioni con minori limitazioni rispetto "all'occhio" e all'esperienza umana; quindi l'uso diviene pressoché ubiquitario nei casi di: bioimmagini, per la grande mole di informazione che ogni singola immagine contiene; diagnostica integrata, ovvero l'insieme di tutti quei dati (bpm, saturazione ossigeno, ritmi sonno, pressione, temperatura corporea etc...) diagnostici rilevati giornalmente tramite determinati dispositivi come braccialetti o smartwatch. 

Un software molto usato è AlphaFold di Google, ovvero un programma di intelligenza artificiale usato per la predizione della struttura 3D delle proteine e basato sulla tecnologia di DeepMind. Il software attinge da un database open source con oltre 600 milioni di strutture proteiche e con la sua terza edizione è ora in grado di predire la struttura degli acidi nucleici

Un intelligenza artificiale, per definizione, è un artefatto che simula un’intelligenza reale. Per intelligenza possiamo dare diverse definizioni, fra le quali la “capacità di risolvere i problemi”. Per risolvere una task bisogna avere visone dei dati, riuscire ad estrarli da una fonte, assumere il dominio su cui si possono elaborare i dati pe risolvere la suddetta task e avere capacità di astrazione per poter svolgere il problema.

Quindi una AI deve:
- “**pensare come un essere umano**”: indagare, attraverso le neuroscienze, la psicologia e varie branche della ricerca, come funziona appieno la mente umana per poi poterla imitare totalmente nella macchina. <span style="color:rgb(0, 176, 240)">Si punta al concetto di "intelligenza artificiale forte" o AGI: modello in grado di elaborare le informazioni raccolte e svolgere qualsiasi compito; come una vera intelligenza umana (o superumana) ma artificialmente prodotta
</span>
- “**pensare razionalmente**”: pensare in maniera logica, seguendo i pensieri della logica e della matematica. Questa è un operazione di notazione logica oltre che scientifica, tradurre un problema in criteri logici. Questo punto può essere problematico poiché molte informazioni della realtà quotidiana non possono essere facilmente trasformate in strutture logiche rigorose. La conoscenza umana è spesso informale, ambigua o incompleta, rendendo difficile la sua traduzione in regole matematiche ben definite. 
- “**agire come un essere umano**”: fare in modo che il computer acquisisca capacità di problem solving in ambiti in cui l’agente umano è più capace, eguagliando o superando l’agente umano stesso. Si rifà all’idea del test di Turing: elaborazione del linguaggio naturale, rappresentazione della conoscenza, ragionamento automatico, apprendimento automatico, visione artificiale totale. Un AI che passa il test di Turing deve non solo essere capace di captare ed elaborare le informazioni, ma anche di esprimerle in linguaggio umano come farebbe un essere umano
- “**agire razionalmente**”: studiare e costituire un agente razionale, dove con agente intendiamo un entità che agisce e lo fa secondo le norme del pensiero razionale sopra espresso. L’ai deve agire ai fini di massimizzare un certo obbiettivo, in maniera molto specifica sul tipo di task da compiere. Inoltre la razionalità è un principio più efficiente da affinare in un’ai piuttosto che la simulazione di un pensiero umano, dato che tale aderenza è non solo più difficile ma anche meno efficace nella risoluzione dei compiti.

![[Pasted image 20250303230905.png]]
Definiamo un **algoritmo come classico**, o **deterministico**, quando un esso computa un numero determinato di passaggi logici per poter risolvere una mansione. Le decisioni vengono assunte sulla base di una sequenza non ambigua di istruzioni (ndr, "non ambigua" leggasi come: la cui semantica è nota a priori). In altre parole sono programmi le cui risposte e i cui passaggi sono interamente determinati dal loro sviluppatore e in cui ogni errore o mancanza di risposta può essere fatto risalire a un passaggio preciso dell'algoritmo e una spiegazione che lo giustifica.

A differenza degli algoritmi classici i software di intelligenza artificiale non seguono necessariamente una sequenza determinata di passaggio. Dividiamo le AI in:

-            **Algoritmi deduttivi**: sistemi che sfruttano formalismi logici eseguibili su calcolatore, e sfruttano i relativi meccanismi deduttivi. Sfruttano la deduzione, a partire da un set di regole definito e preciso conosciuto a priori e dato in input, di modo da ottenere in output una risposta per la risoluzione del problema. La differenza con gli algoritmi classici è che li sia le regole che la conoscenza alla base è data (si intende le operazioni logico-matematiche che il software e tenuto a svolgere per la predizione) dallo sviluppatore nella realizzazione dell’algoritmo, qui le regole sono già date, ma la conoscenza di base può essere qualsiasi: i mattoncini sono dati dal programmatori, ma come avviene la costruzione della casa non è noto a priori. Negli algoritmi classici il modo di elaborare le informazioni è già scelto e noto dallo sviluppatore, negli algoritmi deduttivi invece quel che avviene nel mezzo non è noto (“si va dal modello del programmatore alla decisione in maniera automatica”). Esempi di algoritmi: MyCin (che effettua diagnosi a partire da una base di conoscenza), Eliza (simula una seduta da uno psicologo)
![[Pasted image 20250303232835.png]]

-             **Algoritmi induttivi**: si induce la conoscenza in maniera capovolta rispetto a quelli deduttivi, ci sii focalizza in questo caso sui dati per generare regole. Un sistema di questo tipo matura il suo specifico schema funzionale sfruttando gli esempi fornitigli in una prima fase, pre-produttiva, detta addestramento (memori del corso di data mining, noi creiamo due set di dati “training set” e “test set”. Sul training l’algoritmo si allena a riconoscere pattern, sul test set l’algoritmo si calibra). La funzionalità non sono definite in maniera precisa e puntuale dal loro progettista, ma dipendono dall’insieme degli esempi che il sistema esamina nella fase di addestramento. In altre parole sia le regole che il risultato finale vengono sviluppate in itinere dall’algoritmo in base a quello più efficace per risolvere il problema stesso. Il percorso migliore è scelto dall’algoritmo stesso in base ai risultati dell’addestramento. Quindi “dagli esempi al modello e dal modello alle decisioni automaticamente”.
     Si dividono in due gruppi:
     -  _sistemi simbolici_ (sistemi di classificazione vari come rule-base, alberi decisionali):  in essi si mantiene una corrispondenza tra i simboli manipolati (gli attributi dei dati) de sistema e “oggetti del mondo” che vengono rappresentati, alle decisioni che assumono e alle evetuali azioni che intraprendono possono essere generalmente associate delle spiegazioni che le giustificano
     - _sistemi sub-simbolici_ (basati su reti neurali e componenti che mimano il comportamento neuronale): ormai in uso capillare, in essi la corrispondenza tra oggetti e simboli non sussiste, sono come black box in cui non sappiamo come i dati vengono rielaborati e  in cui le motivazioni che giustificano le decisioni non sono chiare.  Ci sono degli approcci per correggere questo difetto di una rete neurale:  **explainable AI**, che risale la catena di processi decisionali fino a capire quali decisioni la rete neuronale ha preso in ogni passaggio; oppure creare un secondo output dell’algoritmo che spiega il processo decisionale dall’acquisizione dei dati fino alla risposta (ma non come rispondono per esempio i chatbot quando chiedi di motivare una risposta, deve essere un processo chiaro passaggio per passaggio)
       I modelli sub simbolici si dividono ulteriormente in: **shallow** (di cui un esempio lo abbiamo visto in data mining con il SVM), sistemi di apprendimento automatico con poche trasformazioni interne; e **deep** (le reti neurali vere e proprie) con molteplici strati di elaborazione.
![[Pasted image 20250303232931.png]]
-            **Algoritmi esplorativi**: (solo introdotti) <span style="color:rgb(255, 104, 204)"> algoritmi che forniscono conoscenza attraverso l'iterazione di tutto il dataset utilizzato, di modo da ricercare la funzione migliore possibile per la risoluzione del problema. Esempi visti precedentemente includono algoritmi di back-tracking[^2], algoritmi genetici[^3] e di ricerca locale[^4]. 
</span>

[^1]: Solamente i <span style="color:rgb(255, 104, 204)"> i ricchioni </span>scrivono così

[^2]: Metodo di programmazione che itera tutte le possibili combinazioni di risoluzioni

[^3]: Questi sono stati invece visti alle lezioni di PGSS: essi agiscono creando $n$ generazioni, cambiando continuamente le variabili in gioco trovando infine quella con la "[[https://it.wikipedia.org/wiki/Algoritmo_genetico|fitness]]" più alta

[^4]: Algoritmo accennato in data mining:
	1. Si suddividerà in $|N|$ sottoinsiemi l'intero dataset
	2. Si prenderà casualmente un sottoinsieme $n$ e si calcolerà la sua bontà
	3. Si prenderà ora un sottoinsieme vicino a $n$, tale che la sua bontà sia maggiore
	4. Si itera fino ad arrivare a un valore ottimale
