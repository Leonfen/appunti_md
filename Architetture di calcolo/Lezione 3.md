# Classificazione delle memorie nei sistemi di calcolo
![[Pasted image 20231003161144.png]]
Ricordiamo come nel contesto delle architetture e sistemi di calcolo, le memorie possano essere suddivise in diverse categorie, basate anche su vari parametri. 
## Classificazione in base a persistenza
![[Pasted image 20231003161152.png]]
Una delle prime classificazione riguarda la "persistenza" della memoria. 
Le memorie "persistenti" vengono così definite perchè mantengono i dati anche quando il loro circuito di alimentazione è spento; queste memorie includono:
- Dischi
- Nastri
- Altri dispositivi progettati per la conservazione a lungo termine
Le memorie volatili, invece, mantengono i dati unicamente durante l'esecuzione dei programmi (ad esempio, i registri mantengono i "dati temporanei"). 
## Classificazione in base all'accessibilità
Altro criterio di classificazione è dettato dall'accessibilità delle memorie. Le memorie, infatti, possono essere definite:
- Offline, non sono sempre disponibili e richiedono una connessione alla macchina per accedere ai dati
- Online (autonome), sempre accessibili e non richiedono una connessione continua alla macchina. 
## Teoria degli errori offline
E' importante notare come le memorie possono essere soggette a molti errori, come l'invecchiamento dei supporti che può infatti causare la perdita di dati. Questi errori possono anche verificarsi durante la copia dei dati da un dispositivo all'altro. 
## Classificazione gerarchica
Si noti come le diverse memorie possono anche essere rappresentate tramite una struttura gerarchica, dove le memorie più in alto nella piramide sono di dimensioni più piccole ma hanno anche un costo per byte più elevato. 
Le memorie più basse nella piramide sono più grandi e meno costose invece per unità di memorizzazione. 
E' importante notare anche come le memorie persistenti hanno un periodo di vita finito, e il deterioramento dei dati può anche verificarsi col tempo. E' quindi essenziale adottare misure di conservazione appropriate, come il backup su cloud, così da garantire la sicurezza a lungo termine dei dati (spostandosi da una parte all'altra del cloud è come se le memorie venissero "ripristinate"). 
### Danni e rumore nella comunicazione dei dati
Nei sistemi di comunicazione dei dati, è importante considerare l'effetto dei danni e del rumore. Il rumore è una componente presente in molti segnali e può essere visto come una sorta di interferenza che si sovrappone anche al segnale principale, rendendolo così più difficile da interpretare. Si immagini di ascoltare la radio e sentire interferenze durante la trasmissione: questo è un esempio di "rumore". 
Il "rumore" può causare errori anche nella trasmissione dei dati, il che risulta essere abbastanza problematico. 
Oggi, tuttavia, abbiamo sviluppato metodi per superare il rumore migliorando la comprensione del segnale. Ad esempio, in ambiente informatico, i dati possono essere inviati tramite internet, via cavo, satellite e anche altri canali. 
Durante il trasferimento, ci sono dispositivi che possono alterare il contenuto dei dati, rendendoli inutilizzabili o alterati. 
#### Distanza di Hamming
![[Pasted image 20231003161212.png]]
Per valutare la differenza tra due sequenze di bit, usiamo il concetto di "distanza di Hamming". 
Si immaginino due parole, dove una "parola" è una sequenza di bit. 
La distanza di Hamming è il numero di bit in cui queste due parole differiscono nella stesse posizioni. Ad esempio, se due parole differisocno solo per un bit, la distanza di Hamming è quindi 1. 
Questo concetto è molto importante perchè la probabilità che le due parole con una grande distanza di Hamming diventino uguali è molto bassa. 
#### Bit di parità
Quando inviamo o memorizziamo i dati, è essenziale rilevare eventuali errori. Una tecnica comune è data dall'utilizzo dei "bit di parità". 
Questi bit aggiuntivi vengono aggiunti appunto a ogni parola o sequenza di bit. I bit di parità è impostato in modo che il numero totale di bit nella parola (compresi quelli di parità), sia pari o dispari, a seconda del sistema. 
Se prendiamo quindi una sequenza di bit e ne aggiungiamo un bit di parità, possiamo calcolare il numero totale di bit "1". 
Se questo numero è dispari aggiungeremo un bit di partià "1" in modo che il numero totale sia pari. 
Se il numero è già pari, aggiungeremo invece un bit di parità uguale a 0 così da mantenerlo pari. 
Questo ci aiuterà quindi a rilevare errori, poichè se un bit cambia durante la trasmissione o la memorizzazione, il numero totale di bit "1" diventerà dispari, indicando quindi la rpesenza di un errore. 
Il bit di parità è un modo efficace per rilevare e identificare errori nei dati, garantendo che i dati siano trasferiti o memorizzati correttamente. Questo metodo è spesso alla base per molte altre tecniche di rilevamento e correzione degli errori. 
##### Rilevazione degli errori
Il bit di parità è un bit aggiuntivo che viene utilizzato per il rilevamento degli errori nei dati. Il bit di parità viene quindi aggiunto a una sequenza di bit (che viene detta "parola") che viene utilizzato per garantire che il numero totale di bit "1" nella parola sia pari o dispari. Se il numero è dispari, viene aggiunto anche un bit di parità "1" per renderlo pari, e viceversa. Questo permette di rilevare un errore se al più di un solo bit cambi durante la trasmissione o la memorizzazione dei dati. 
##### Distanza di Hamming
La "distanza di Hamming" viene utilizzata come unità di misura di quanto le due sequenze di bit risultino diverse fra loro. Questa distanza rappresenta il numero di bit in cui le due sequenze differiscono nelle stesse posizioni. Una distanza di Hamming maggiore implica che le sequenze sono più diverse fra loro. 
#### Memoria principale e indirizzi
![[Pasted image 20231003161307.png]]
La memoria principale, o RAM (random access memory), è una componente fondamentale nei computer in cui vengono memorizzati i programmi e i dati durante l'esecuzione. 
Ogni cella di memoria ha un indirizzo che rappresenta la sua posizione univoca della memoria. Gli indirizzi sono inoltre espressi in forma binaria, e ogni cella può anche memorizzare un certo numero di bit (ad esempio, 8 bit). 
##### Dimensione delle celle di memoria
Nei computer più antichi, le celle di memoria erano a 8 bit. Questo significa che ogni cella poteva al massimo memorizzare 8 bit di dati. 
Tuttavia, nelle moderne architetture di computer, la dimensione delle celle di memoria può variare, ma spesso sono di 8 bit o multipli di 8 (16 bit, 32 bit e 64 bit).
Le celle di memoria più grandi consentono quindi di memorizzare dati più ampi in una singola posizione di memoria. 
###### Vantaggi delle celle di memoria più grande
L'uso delle celle di memoria più grandi può aumentare l'efficienza della memoria, poichè è possibile memorizzare più dati in meno posizione di memoria, riducendo così il tempo d'accesso ai dati. Inoltre, le celle di memoria più grandi possono essere utili anche per memorizzare dati più complessi, come numeri interi più grandi o stringhe di caratteri. 
Tuttavia, la scelta delle dimensioni delle celle di memoria dipende dalle esigenze specifiche dell'architettura del computer e anche dalle applicazioni previste. 
Le moderne architetture dei computer utilizzano spesso celle di memoria di dimensioni diversi in base alle esigenze di prestazioni e capacità di memorizzazione. 
#### Bit e cella di memoria 
##### Definizione di bit 
Un bit è l'unità di base per la memorizzazione dei dati in un computer. Può rappresentare uno dei due valori: 0 o 1. I bit vengono utilizzati per rappresentare informazioni digitali. 
##### Celle di memoria
La memoria principale è organizzata in celle di memoria, ognuna delle quali può memorizzare una serie di bit. La dimensione delle celle di memoria può variare, ma è importante notare che una maggiore dimensione di bit consente anche di rappresentare un maggior numero di valori diveris. 
#### Capacità di memoria
##### Calcolo della capacità
La capacità complessiva della memoria principale si calcola moltiplicando il numero di righe per il numero di colonne delle celle di memoria. Ad esempio, se abbiamo 64 righe e 8 colonne, otteniamo una capacità di 64 x 8 = 512 bit. 
##### Dimensione delle celle
Le celle di memoria possono essere di diverse dimensioni, e la scelta dipende in realtà dal desing del computer. Ad esempio, una cella da 8 bit può memorizzare 8 valori binari distinti. 
#### Bit di partià
##### Introduzione ai bit di parità
I bit id parità sono utilizzati per rilevare gli errori nella memorizzazione dei dati. Ogni parola memorizzata in memoria viene associata a un bit di parità. 
##### Funzionamento dei bit di parità
Il bit di parità è calcolato in modo da verificare se il numero di bit impostati su 1 nella parola è pari o dispari. Se il numero è pari, il bit di parità è impostato su 1; se è dispari, il bit di parità è impostato su 0. 
##### Rilevamento degli errori
I bit di parità possono rilevare errori qunado al massimo un bit è stato alterato nella parola memorizzata. Se più di un bit è stato modificato, l'errore potrebbe non essere rilevato. 
#### Dimensione della mmeoria in base 2 e in base 10. 
##### Interpretazione dei multipli
La capacità della memoria può essere espressa in base 2 o in base 10. In base 2, un gigabyte (GB) equivale a 2^30 byte, mentre, in base 10, un gigabyte è considerato come 10^9 byte. Quesat differenza può portare a discrepanze nelle dimensioni segnalate dai produttori di dispositivi di memorizzazione. 
##### Impatto sugli acquisti
Gli acquirenti di dispositivi di memorizzazione dovrebbero essere consapevoli delle differenze fra la rappresentazione di base 2 e in base 10, poichè può influenzare la capacità effettiva di memorizzazione. 
#### Memoria Cache: ottimizzazione Hardware
![[Pasted image 20231003161324.png]]
La memoria cache è una componente hardware critica nei computer moderni. Questa piccola memoria veloce si trova vicino alla CPU e serve a memorizzare temporaneamente i dati a cui la CPU accede frequentemente, riducendo i tempi di accesso alla memoria centrale. 
##### Struttura della memoria cache
![[Pasted image 20231003161332.png]]
La memoria cache è molto più piccola della memoria principale (RAM) ed è in genere una frazione molto più piccola di quest'ultima. Solitamente, la cache rappresenta solo una piccola percentuale della capacità totale di memorizzazione.
##### Funzionamento della Cache
###### Utilizzo prevalente
Quando la CPU ha bisogno di un dato, prima lo trova se l'informazione rilevante la si trova nella cache. Se il dato è già qui presente, la CPU può accedervi più velocemente, risparmiando quindi tempo rispetto all'accesso alla memoria principale più lenta. 
###### Tasso di successo
L'eficacia della cache dipende dal tasso di successo, cioè la percentuale di volte in cui la CPU trova i dati nella cache invece di doverli recupaerare dalla RAM. Un alto tasso di successo è essenziale per sfruttare appieno i vantaggi della cache. 
#### Principio di località
##### Località temporale
Il principio di località afferma che i programmi tendono a accedere frequentemente agli stessi dati o alle stesse istruzioni in un breve periodo di tempo. Questo significa che la CPU ha più probabilità di trovare i dati richiesti nella cache se sono stati recentemente utilizzati. 
##### Località spaziale
La località spaziale afferma che i dati situati vicini fra loro in memoria sono spessi utilizzati insieme. Di conseguenza, quando la CPU accede a un dato, è probabile che acceda anche ai dati vicini. La cache utilizza questo principio memorizzando blocchi di dati vicini fra loro, di modo da soddisfare più richieste in una sola volta. 
#### Ottimizzazione delle prestazione
L'uso efficacie della acche aiuta a migliorare le prestazioni del sistema, poichè riduce il tempo di accesso ai dati frequentemente utilizzati. Gli algoritmi di gestione della cache, come la sostituzione di dati meno utilizzati con quelli più utilizzati, sono progettati per massimizzare il tasso di successo della cache. 
La cache è quindi una componente cruciale per migliorare le prestazioni dei computer moderni. 
Ottimizzando l'uso dei principi di località e garantendo un elevato tasso di successo della cache, è possibile garantire che la CPU possa accedere rapidamente ai dati di cui ha bisogno di eseguire le istruzioni dei programmi. 
#### Cache e principio di località: ottimizzazione della memoria
Si ricordi che la cache è una componente fondamentale nei computer moderni che aiuta anche ad accelerare l'accesso ai dati frequentemente utilizzati dalla CPU. Questo è possibile grazie al principio di località, che indica che i dati accessibili in un certo momento tendono a essere vicini a quelli utilizzati in momenti precedenti o successivi
##### Esempio del fascicolo e della scrivania
Per comprendere meglio il principio di località, possiamo fare un parallelo con la situazione di un pimpiegato che alvora con un fascicolo. Se l'impiegato prende il fascicolo e lo porta sulla scrivania quando ne ha bisogno, è più probabile che trovi altri documenti correlati alla sua attività. Quindi, risparimiando tempo, può evitare anche di dover tornare all'armadio per cercare nuovi documenti. 
##### Principio di località, temporale e spaziale
###### Località temporale
Il principio di località temporale suggerisce che se un dato è stato richiesto in un momento precedente, è probabile che esso venga richiesto nuovamente in futuro. Quindi, memorizzare temporaneamente i dati recentemente utilizzati nella cache è vantaggioso. 
###### Località spaziale
La località spaziale afferma che i dati vicini fra loro in memoria sono spesso utilizzati insieme. Di conseguenza, quando un dato viene richiesto, è probaible che vengano richiesti anche dati vicini. La cache sfrutta proprio questo principio memorizzando blocchi di dati correlati. 
#### Vantaggi della cache: ottimizzazione delle prestazioni
Utilizzando il principio di località, la cache migliora le prestazioni del sistema, consentendo alla CPU di accedere rapidamente ai dati frequentemnete utilizzati. Gli algoritmi di gestione della cache garantiscono un alto tasso di successo. 
##### Memoria RAM e tipi di Cache
###### Memoria RAM
![[Pasted image 20231003161353.png]]
La RAM è una forma di memoria principale che può essere utilizzata dalla CPU per l'accesso ai dati e alle istruzioni dei programmi. Gli indirizzi di memoria sono usati per accedere ai dati nella RAM. 
###### Memoria Cache
La memoria cache è una memoria molto più piccola ma più veloce rispetto alla RMA situata vicino alla CPU. Contiene copie dei dati frequentemente utilizzati per ridurre i tempi di accesso. 
#### Dischi magnetici e memorie SSD
##### Dischi magnetici
I dischi magnetici sono dispositivi di memorizzazione che utilizzano materiali magnetici per memorizzare i dati. Sono noti per la loro durabilità e vengono spesso utilizzati nei server. 
##### Memorie SSD
Le memorie SSD (solid state drives) sono dispositivi di memorizzazione basati su componenti elettronici senza parti in movimento. 
Queste sono veloci, ma possono avere capacità limitata rispetto ai dischi magnetici (oltre che meno duraturi). 
La cache e il principio di località sono concetti fondamentali per l'ottimizzazione delle prestazioni dei sistemi informatici. Memorizzare temporaneamente dati frequentemente utilizzati consente alla CPU di lavorare più efficientemente, riducendo il tempo di accesso ai dati, migliorandone la velocità del sistema.
### Funzionamento di un disco magnetico
![[Pasted image 20231003161402.png]]
Un disco magnetico è un dispositio di memorizzazione che utilizza il magnetismo per registrare e leggere dati. Questo processo conivolge piatti circolari sottili, testine mobili e un motore di rotazione. 
#### Componenti principali di un disco magnetico
![[Pasted image 20231003161411.png]]
- Piatti: i dischi magnetici sono costituiti da uno o più piatti circolari sottili. Nei dischi moderni, ci sono spesso più piatti sovrapposti di modo da aumentare la capacità di memorizzazione complessiva
- Testine di lettura/scrittura: le testine sono piccoli dispositivi che fluttuano vicino alla superficie dei piatti. Sono responsabili della lettura e della scrittura dei dati magnetici sui piatti
- Motre di rotazione: i piatti sono montati su un albero e ruotati a vleocità costante da un motore. La rotazione dei piatti è fondamentale per l'accesso ai dati. 
![[Pasted image 20231003161427.png]]
##### Processo di lettura e scrittura
- Scrittura: quando si desidera scrivere dati su un disco magnetico, la testina applica un campo magnetico anche alla sueprficie del piatto. Questo campo magnetico magnetizza appunto le particelle della usperficie del disco, creando una rappresentazione binaria dei dati (1 e 0). Sarà proprio il senso della magnetizzazione (positivo o negativo) a rappresentare i dati
- Lettura: per leggere i dati, la testina fluttura sopra la superficie del piatto mentre il disco ruota. A seconda della direzione in cui sono magnetizzate le particelle, la testina riuscirà a rilevare un valore positivo o negativo; questo viene poi tradotto nella rappresentazione binaria (1 o 0) dei dati. 
#### Organizzazione dei dati
I dati sono organizzati in tracce circolari e concentriche, ognuna delle quali è chiamata "traccia". 
Le tracce sono inoltre suddivise in settori, che sono porzioni di dati circolari fra due punti di interruzione. I bit di inizio e fine di un settore, noti come "bit di sincronizzazione", aiutano la testina a identificare i confini del settore e leggere i dati in modo accurato 
##### Cilindri
Un cilindro è un insieme di tracce che si trovano alla stessa distanza dal centro di rotazione e si estendono attraverso tutti i piatti. Ad esempio, se ci sono 8 tracce alla stessa distanza dai piatti su tutti e 4 i piatti, si ha un cilindro composto da 8 tracce. 
#### Durata dei dischi magnetici vs. memorie SSD
I dischi magnetici tradizionali possono avere una durata più lunga rispetto alle memorie SSD quando utilizzati in applicazioni che richiedono frequenti operazioni di lettura e scrittura. Tuttavia, le memorie SSD sono più veloci e spesso vengono utilizzate in situazioni in cui la velocità è fondamentale, come nei computer porattili e nei server web
Si veda allora come i dischi magnetici sono una forma affidabile di memorizzazione dait, soprattutto nei sistemi che richiedono in una maggiore durata. 
#### Parametri di prestazione dei dischi magnetici
![[Pasted image 20231003161445.png]]
- Seek time: tempo necessario per spostare la testina dalla sua posizione attuale a una nuova traccia, di modo che possa leggere o scrivere i dati. 
  Questo tempo è in realtà suddiviso in altre tre fasi:
  - Accelerazione 
  - Velocità costante
  - Decelerazione
 Si noti come il tempo di seek dipende dalla distanza fra la posizione corrente e la destinazione. 
- Latency time: tempo che trascorre fra il momento in cui la testina è posizionata correttamente sulla traccia e il momento in cui i dait passano sotto la testina a causa della rotazione del disco. Questo tempo è determinato dalla velocità di rotazione del disco e dalla posizione della traccia rispetto alla testina. 
- Tempo totale di accesso (access time): il tempo totale di accesso è la somma del Seek time e del Latency time. Questo parametro rappresenta il tempo totale necessario per accedere ai dati. Minimizzando il tempo totale di accesso, si migliora anche la velocità del disco magnetico. 
- Rate di trasferimento dati: questo parametro indica la quantità di dati che possono essere letti o scritti dal disco in un certo intervallo di tempo, generalmente espresso in megabyte al secondo (MB/s) o (Mbps). Un tasso di trasferimento più alto indica prestazioni migliori. 
- Desnità di area: rappresenta il numero di bit che possono essere memorizzati in un'area specifica dei piatti del disco, spesso misurata in unità come kilobits per pollice quadrato (Kb/in^2)
- Densità lineare: rappresenta il numero di bit che possono essere memorizzati lungo la lunghezza di una traccia specifica, generalmente misurata in unità come bit per pollice (bpi)
- Capacità del disco: quantità totale di dati che può essere memorizzata su disco. Questo parametro dipende dalla densità di area, dalla densità lineare e dal numero di piatti su disco. 
- Errore di bit: gli errori di bit sono errori di lettura o scrittura dei dati dovuti a varie cause, tra cui interferenze elettriche o magnetiche. Per gestire gli errori, i dischi magnetici utilizzano codici di correzione degli errori
#### Formattazione dei dischi magnetici
![[Pasted image 20231003161501.png]]
La formattazione dei dischi magnetici è un processo iniziale che crea la struttura di base sul disco in modo che i dati possono essere scirtti e letti. Questo processo crea tracce circolari concentriche, settori e aree per i dati. Inoltre, vengono scritti codici di correzione degli errori per garantire l'integrità dei dati. 
#### Latenza dei dischi magnetici
La latenza dei dischi magnetici rappresenta il tempo necessario perchè i settori desiderati si trovino esattamente sotto la testina di lettura/scrittura dopo che questa è stata posizionata sulla traccia corretta. Questo tempo è quindi dettato da due parti principali:
- Seek time
- Latency time
##### Seek time 
Il seek time è il tempo necessario per spostare la testina dalla sua posizione attuale a una nuova traccia. Esso è influenzato principalmente dalla distanza fra la posizione corrente e la destinazione sulla traccia. E' generlamente il parametro ceh richiede più tempo durante un'operazione di accesso ai dati. 
##### Latency time:
Il latency time rappresenta il tempo trascorso fra il momento in cui la testina è posizionata correttamente sulla traccia e il momento in cui i dati passano sotto la testina a causa della rotazione del disco. La velocità di rotazione del disco è un fattore chaive che influisce su questa latenza. Una volta che la testina è posizionata sulla traccia corretta, il tempo di latenza è in gran parte determinato dalla velocità di rotazione del disco. 
#### Velocità di rotazione del disco
La velocità di rotazione del disco è un parametro critico per la latenza dei dischi magnetici. Come evidenziato, la velocità di rotazione è misurata in "giri al minuto" (RPM). 
Un disco che ruota a 15k RPM impiega quindi circa 4 millisecondi per completare un giro completo. Tuttavia, in media, ciò significa che ci vorrà circa la metà di questo tempo (circa 2 millisecondi) per posizionare i dati sotto la testina in un disco moderno, poichè il disco gira continuamente e i dati passano sotto la tesitna durante la rotazione
#### Importanza delle prestazioni dei dischi
Le prestazioni dei dischi magnetici sono essenziali per determinare l'efficienza complessiva di un sistema informatico. 
Un disco lento può diventare infatti un collo di bottiglia per le prestazioni del sistema, specialmente in situazioni in cui sono richieste operazioni di lettura e scrittura intensive. 
Pertanto, la scelta di un disco adeguato alle esigenze di un'applicazione o di un sistema è fondamentale così da garantire prestazioni ottimali. 
I moderni dischi magnetici utilizzano anche tecniche avanzate così da ottimizzare prestazioni, fra cui le cache di lettura/scrittura, algoritmi di posizionamento intelligente e velocità di rotazione elevate. E' però importante tenere presente che, nonostante i miglioramenti, i dischi magnetici possono essere più lenti rispetto alle altre forme di memorizzazione come gli SSD (solid state drive) quando si tratta di accesso casuale ai dati. 
Proprio per questo, quando si progetta o valuta un sistema infromatico, è importante considerare le prestazioni dei dischi e come questi influiranno sulle operazioni del sistema. 
#### Differenze fra i vari tipi di memoria
![[Pasted image 20231003161515.png]]
Come notiamo, i dischi SSD, basati su memorie "flash" offrono quindi numerosi vantaggi rispetto ai dischi tradizionali, tra cui:
- Maggiore velocità di accesso ai dati
- Maggiore resistenza agli urti
- Consumo energetico inferiore
- Minore probabilità di danneggiamento fisico
Questi, come contro, possono però avere una minore durata in termini di cicli di scrittura rispetto ai dischi magnetici. 
E' importante quindi considerare attentamente le esigenze specifiche e il budget quando si sceglie fra i dischi magnetici, SSD e altri dispositivi di archiviazione. 
Anche se le SSD offrono prestazioni superiori, queste offrono un tempo di conservazione minore, oltre che un costo maggiore a pairtà di bit. 
Non per caso, per conservare una mole di dati immensa si preferisce utilizzare dischi magnetici o nastri. 
![[Pasted image 20231003161526.png]]
