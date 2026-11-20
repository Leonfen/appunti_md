
# Valutazione dell'allineamento e similarità fra sequenze
Nel contesto dell'allineamento di sequenze, la valutazione della similarità si basa sul numero di simboli in corrispondenza. La lezione precedente ha approfondito l'algoritmo di Niedermann-Busch, il quale restituisce il miglior allineamento tra due sequenze, indicando la similarità attraverso il numero di simboli identici.
## Diversi modi di allineare sequenze e ruolo degli algoritmi
Le sequenze possono essere allineate in modi diversi, come dimostrato con esempi specifici. Diverse considerazioni algoritmiche possono portare a risultati simili in termini di similarità, ma con configurazioni differenti. Si è esaminato il concetto che un allineamento possa essere considerato ottimo se mantiene costante la similarità tra le sequenze coinvolte.
## Fattori da considerare nella valutazione dell'allineamento
Nel valutare la qualità di un allineamento, è essenziale considerare diversi fattori. La similarità di quattro simboli identici non è l'unico criterio, ma bisogna ponderare la presenza di mismatch e gap. La valutazione numerica richiede l'introduzione di costanti e valori che quantificano quanto penalizzare la presenza di gap e mismatch.
## Ruolo delle matrici di sostituzione
Per valutare quanto penalizzare mismatch e gap, vengono utilizzate matrici di sostituzione. In particolare, sono state studiate due matrici: la matrice PAM e la matrice BLOSUM. Queste matrici forniscono indicazioni cruciali per determinare la penalizzazione associata all'accoppiamento di due simboli diversi, come nel caso di "a" e "ac".
### Ruolo degli amminoacidi e penalizzazione dei mismatch
Gli aminoacidi, quando sostituiti all'interno delle sequenze, determinano il costo associato al mismatch tra di essi. Alcuni mismatch risultano più gravosi di altri a causa delle differenze chimico-fisiche degli aminoacidi stessi. Il cambiamento tra aminoacidi fortemente diversi penalizza maggiormente, mentre sostituzioni tra aminoacidi simili, come la leucina e l'isoleucina, possono addirittura favorire la proteina complessiva.
### Valutazione della penalità: gap e mismatch
La valutazione della penalità implica la considerazione di gap e mismatch. Il mismatch ha un costo variabile, dipendente dalla differenza tra gli aminoacidi coinvolti. Al contrario, per esempio, si può assegnare un costo costante al gap, semplificando così il processo valutativo.
### Parametri e algoritmi nell'allineamento
Nell'utilizzo di algoritmi di allineamento come quello di Niedermann e Bush, è possibile specificare i valori per match, mismatch e gap. Questi valori possono essere impostati come costanti, non necessariamente estratti dalle matrici di sostituzione, facilitando la valutazione dell'allineamento.
#### Utilizzo di siti di algoritmi per allineamento
Alcuni siti offrono la possibilità di applicare algoritmi come quello di Niedermann e Bush, permettendo di specificare i valori di match, mismatch e gap. Questi parametri possono essere impostati come costanti, semplificando così il processo di allineamento senza dover ricorrere alle matrici di sostituzione.
#### Personalizzazione dei parametri e algoritmi di allineamento
Nell'uso degli algoritmi di allineamento, la personalizzazione dei parametri è fondamentale. Sebbene sia possibile assegnare valori arbitrari per alcuni algoritmi, strumenti specifici offrono un set limitato di opzioni derivanti da studi biologici. Modificare questi valori consigliati può risultare rischioso, poichè sono il risultato di studi scientifici. L'adattamento dei parametri dovrebbe avvenire all'interno di limiti suggeriti. 
### Ruolo degli algoritmi di allineamento globale
Gli algoritmi di allineamento globale, come il metodo Margucci, puntano a unire intere sequenze così da individuare le regioni conservate. Questo approccio è utile nel confrontare genomi completi o sequenze lunghe. Tuttavia, in confronti tra sequenze significativamente diverse o fra una sequenza lunga e una breve, l'approccio globale potrebbe non essere l'ideale, richiedendo una considerazione più mirata delle regioni specifiche. 
#### Situazioni limitate per allineamento globale
In confronti fra sequenze di lunghezze simili ma con differenze sostanziali o fra sequenze molto diverse in lunghezza, l'allineamento globale potrebbe non essere ottimale. Ad esempio, nel confronto fra genomi uamni e di insetti o nell'analisi di una piccola sequenza rispetto a una lunga, l'allineamento globale potrebbe non fornire risultati accurati. 
#### Utilizzo mirato dell'allineamento globale
L'approccio globale dell'allineamento si adatta meglio a situazioni in cui si confrontano interi genomi o sequenze lunghe simili, mentre può risultare meno efficace in comparazioni fra sequenze con gradi differenze o fra sequenze di lunghezze molto diverse. 
### Allineamento locale e algoritmi di Smith-Waterman
L'allineamento locale è cruciale quando si cerca una regione specifica in una sequenza lunga. In situazioni in cui le sequenze differiscono molto o quando si confronta una sequenza breve con una lunga, l'allineamento globale non è l'ideale. Si desidera allora trovare una **corrispondenza compatta** e simile a una sequenza più piccola all'interno di una sequenza più grande. 
#### Algoritmo di Smith-Watermna e approccio locale
Per affrontare queste sfide, gli **algoritmi di allineamento locale** come quello di Smith-Waterman si rivelano fondamentali. Questo algoritmo, sviluppato poco dopo l'approccio di Needleman-Wunsch, consente di individuare **corrispondenze locali** fra due sequenze. Utilizza infatti una matrice per determinare la corrispondenza fra i segmenti delle seuqenze, applicando anche i **costi specifici** per le corrispondenze e le differenze. 
##### Modifiche e sviluppi dell'algoritmo
L'algoritmo di Smith-Waterman ha subito alcune modifiche nel tempo, come la variante proposta da Modigliani. Queste modifiche sono state apportate per migliorare l'efficacia dell'allineamento in contesti specifici, mantenendo comunque il focus sull'**allineamento locale**.
#### Riempimento della matrice e scelta dei valori ottimali
Nel **riempimento della matrice** per l'allineamento, si adotta un approccio basato su regole specifiche. Partendo dall'inizializzazione della matrice con **costi predefiniti** per il mismatch e il gap, si procede con la compilazione seguendo le regole di scelta per determinare il valore ottimale in ogni cella.
##### Regole per il riempimento della matrice
Per **ogni cella IJ** della matrice, la scelta del suo contenuto segue le seguenti regole. Si selezione il **valore massimo** fra tre possibili opzioni:
- Cella I-1, J; incrementata di un **valore predefinito** (il costo del gap)
- Cella I, J-1, incrementata sempre di un **valore predefinito**. 
- La cella I-1, J-1, incrementata di un valore basato sulla **similarità** fra i caratteri in posizione I e in posizione J, prendendo in considerazione il valore appunta nella cella I-1, J-1. 
##### Calcolo dei costi e similarità
Il **calcolo dei costi** per il gap e la similarità fra i caratteri viene determinato in base a valori prefissati. Questi valori incidono direttamente sulla decisione del **valore ottimale** da inserire nella cella della matrice. 
##### Procedura di riempimento della matrice
L'algoritmo di allineamento confronta i caratteri delle sequenze, determinando i **missmatches e i match**, assegnando loro i costi corrispondenti e registrando i **valori ottimali** nella matrice
##### Decisione ottimali e massimizzazione dei valori
Ogni passaggio nell'algoritmo mira a selezionare il **valore massimo** fra le diverse opzioni possibili, mantenendo sempre l'obiettivo di **massimizzare la similarità** fra le sequenze allineate. 
##### Risultati delle scelte ottimali
Le decisioni prese durante il riempimento della matrice portano alla determinazione dei **valori ottimali** per ogni cella, rivelando la similarità fra i segmenti confrontati. 
#### Algoritmo di allineamento di Nivarne-Busch
L'algoritmo di **Nivarne-Busch** è un metodo fondamentale per allineare sequenze, operazione cruciale nella bioinformatica. Esso si basa anche su una serie di valutazione dei **valori ottimali** per ciascuna cella di una matrice, risultante dell'allineamento di due sequenze. 
##### Determinazione dei valori ottimali
Nel processo, si determinano i **valori ottimali** attraverso valutazioni basate su diverse combinazioni di **match, mismatch e gap**. Si seleziona il valore massimo fra le possibili operazioni per determinare la similarità fra le sequenze
##### Operazioni di allineamento
Muovendosi attraverso la matrice, si eseguono varie operazioni di allineamento. La direzione di spostamento (**orizzontale, verticale o diagonale**) indica se viene introdotto un gap o se si ha un **match/mismatch** fra i caratteri delle sequenze. 
##### Interpretazione dei movimenti
- **Orizzontale**: eliminazione di un simbolo
- **Verticale**: introduzione di un gap
- **Diagonale**: corrispondenza fra i simboli (match o mismatch).
##### Risultati dell'allineamento
L'algoritmo rileva le corrispondenze e le discrepanze fra le sequenze, determinando anche la similarità finale. La matrice ottenuta evidenzia anche il percorso seguito per l'allineamento, mostrando come i valori massimi siano stati raggiunti. 
##### Approfondimento dell'operazione
L'analisi del percorso seguito fornisce una panoramica sull'allineamento, mostrando come i **valori ottimali** siano stati determinati e come sia stata raggiunta la similarità fra le sequenze. 
##### Conclusione sull'algoritmo
L'algoritmo di **Nivarne-Busch** si dimostra essenziale nell'allineamento di sequenze, permettendo anche di valutare le similarità fra queste oltre che identificare le corrispondenze o le differenze. Questo approccio è cruciale per comprendere le relazioni genetiche e molecolari fra sequenze biologiche. 
### Modifica dell'algoritmo di Smith & Waterman
La **modifica** apportata all'algoritmo di **Smith & Waterman** rappresenta un cambiamento cruciale nel suo funzionamento e nella sua filosofia. Nonostante la modifica sia concettualmente semplice e immediata, ha un impatto significativo sul comportamento dell'algoritmo. 
#### Cambiamenti introdotti
I ricercatori hanno implementato questa modifica aggiungendo anche un'opzione, una sorta di parentesi graffa, per la scelta del valore della cella superiore, sinistra o diagonale. Questo valore aggiunto è un semplice 0. 
##### Ridefinizione delle valutazioni
La modifica ridefinisce la valutazione dei **valori massimi** fra i tre valori precedenti e l'aggiunta del valore 0 come opzione di valutazione. 
##### Concetto chiave: allineamento locale
L'idea fondamentale dietro questa modifica è quella di concentrarsi su **regioni** di sequenze contigue e simili, cercando di allinearle in maniera precisa. Questo concetto si concentra sul trovare porzioni di sequenze che corrispondono quasi esattamente fra loro
##### Utilizzo nell'allineamento genomico
Questa modifica ha un'applicazione rilevante nell'**allineamento di genomi**. Si cerca la corrispondenza fra una sequenza desiderata e il genoma, cercando una regione che sia molto simile alla sequenza di riferimento. 
##### Approccio al rilevamento di corrispondenze
Nel caso di **match**, ovvero quando si trovano simboli corrispondenti, essi contribuiscono positivamente al valore valutato. Al contrario, i **gap** e i **mismatch** hanno un impatto negativo, assegnando valori negativi alle corrispondenti valutazioni. 
##### Conclusioni sull'impatto della modifica
La modifica all'algoritmo di Smith & Waterman ha una rilevanza particolare nell'identificare corrispondenze fra sequenze, permettendo un allineamento più mirato e preciso. Questa ridefinizione dei valori valutati consente di individuare e valutare meglio le similarità e le differenze fra le sequenze. 
##### Impatto del peso delle similarità e dei Gap nell'allineamento preciso
Nell'**allineamento preciso** di sequenze, il peso delle similarità è cruciale. La modifica dell'algoritmo di **Smith & Waterman** considera il valore delle similarità come positivo, assicurando che i mismatch e i gap non abbiano un impatto eccessivo
##### Ruolo dello zero nell'allineamento
L'introduzione del valore **zero** si rivela essenziale. Se il massimo fra le valutazioni è negativo, indica un allineamento scadente, poichè i gap e i mismatch pesano di più delle corrispondenze. In questo caso, il **zero** agisce come un **reset**, consentendo di riconsiderare l'allineamento, cercando una soluzione migliore. 
##### Influenza nell'Algoritmo di Smith e Waterman
L'inserimento di un singolo **zero** modifica radicalmente la filosofia dell'algoritmo, ridisegnando anche il processo di allineamento. Nel traceback, mentre i primi tre valori offrono direzioni, lo zero indica l'assenza di un allineamento: un punto di partenza per riconosiderare l'intero processo. 
###### Esempio pratico
Nell'esemplificare l'algoritmo, valutare l'allineamento tra sequenze come "t" e "c" comporta diverse valutazioni. Se si confrontano singoli caratteri, si evidenzia come l'inclusione del **zero** impedisca l'allineamento quando non esiste una corrispondenza significativa.
##### Conclusione sull'impatto dell'allineamento locale
Lo **zero** indica che un allineamento locale non dovrebbe partire da quel punto specifico, essenzialmente azzerando l'allineamento locale in quel contesto specifico. 
##### Riflessioni e prossimi passi
L'esempio con caratteri specifici dimostra come la presenza del **zero** influenzi le valutazioni, suggerendo di ripensare l'allineamento locale in determinati casi. Il **reset** offerto dal **zero** invita a una revisione più accurata delle sequenze.
##### conseguenze del valore zero nell'allineamento ottimale
Nel contesto dell'**allineamento ottimale**, il valore **zero** riveste un ruolo cruciale nell'identificare la fine della parte allineata e la conseguente concentrazione su un particolare allineamento locale.
##### Ripercussioni dello zero nel processo di allineamento
L'introduzione del valore **zero** in determinati punti indica un rifiuto di allineare una parte specifica delle sequenze, enfatizzando il concentrarsi solo sulla parte successiva all'**zero**. Questa azione di **reset** permette di valutare e identificare la parte di sequenza che offre il migliore allineamento locale.
##### Fase di tracciamento all'indietro
Nella fase di **tracciamento all'indietro**, si parte dal valore massimo sulla matrice e si procede finché non si incontra il primo **zero**, determinando così la parte allineata migliore in modo indipendente dal resto delle sequenze.
##### Risultato finale dell'allineamento ottimale
La sezione allineata finisce al primo **zero**, indicando il rifiuto di allineare ulteriormente quella parte specifica, concentrandosi invece su una porzione successiva che offre il migliore allineamento locale.
##### Impatto del reset sull'allineamento
L'**azzeramento** ricorrente rappresentato dagli **zeri** indica il continuo ripensamento delle sezioni, concentrandosi ogni volta su un'allineamento locale più vantaggioso, nonostante la sequenza possa essere più lunga.
##### Considerazioni finali sull'allineamento ottimale
Il processo di partire dal valore massimo e procedere retroattivamente, resettando quando si incontra uno **zero**, definisce una strategia chiave per determinare l'allineamento ottimale in situazioni specifiche.
##### Interpretazioni dell'allineamento ottimale locale
L'**allineamento ottimale locale** comporta risultati significativamente diversi rispetto all'allineamento globale, evidenziando una qualità specifica di allineamento per sequenza.
##### Definizione della qualità dell'allineamento locale
Il valore numerico, come **10**, non rappresenta la lunghezza totale dell'allineamento, bensì la **qualità** di un particolare allineamento trovato in una delle sequenze coinvolte.
##### Ampiezza e similarità nei blocchi di allineamento
L'ampiezza degli allineamenti non indica necessariamente la lunghezza totale delle sequenze coinvolte, ma piuttosto la **massima similarità** individuata in un blocco specifico di allineamento.
##### Comparazioni e analogie nell'allineamento delle sequenze
Le analogie nell'allineamento delle sequenze possono essere paragonate a concetti più ampi, come trovare somiglianze in **diverse cose** o essere assimilate a metafore come **un albero di Natale** o **un pino**, rappresentando così un **insieme** di elementi allineati.
##### Riflessione sul significato della similarità nell'allineamento
Il concetto di similarità nell'allineamento non si riferisce alla lunghezza totale delle sequenze coinvolte ma si concentra sulla scoperta di allineamenti specifici e di alta qualità in blocchi particolari delle sequenze.
### Costo degli algoritmi di allineamento e utilizzo pratico
Nel contesto dell'allineamento di sequenze, la complessità dei **costi algoritmici** e il loro impiego pratico rappresentano un punto cruciale da considerare.
#### Costo quadratico degli algoritmi
L'allineamento di due sequenze tramite algoritmi come **Niemann e Bush** o **Smith e Waterman** comporta un costo **quadratico** rispetto alle dimensioni delle sequenze coinvolte. Questo implica che allineare sequenze lunghe milioni di caratteri può diventare estremamente oneroso.
##### Limitazioni del costo quadratico nell'analisi biologica
Il costo quadratico risulta eccessivo anche solo per due sequenze di dati biologici, rendendo difficile la gestione temporale dell'analisi. L'allineamento è comunemente utilizzato per **ricerca di similarità e filogenetica**, ma l'operazione di allineamento esatto con **banche dati di migliaia o milioni di sequenze** diventa proibitivamente dispendiosa.
##### Approccio eucaritstico ed algoritmi approssimati
Di conseguenza, l'adozione di **algoritmi euristici o approssimati** diventa cruciale. Questi algoritmi permettono di trovare soluzioni subottimali in tempi molto più rapidi, anche se non garantiscono la soluzione ottimale.
###### Selezione dei candidati tramite algoritmi euristici
L'idea principale è utilizzare algoritmi euristici per **selezionare un sottoinsieme di sequenze** dalla banca dati che possano essere candidate ad essere simili alla sequenza di ricerca. Questo sottolinea il concetto di una prima **selezione efficiente** di sequenze da sottoporre ad analisi più approfondite.
###### Raffinamento delle soluzioni
La fase successiva coinvolge un **raffinamento delle soluzioni** selezionate, che può comportare l'utilizzo di algoritmi esatti solo su un sottoinsieme di sequenze candidate. Questo approccio mira a bilanciare l'efficienza temporale con la precisione nell'analisi.
###### Conclusioni sull'approccio d'analisi
L'utilizzo di algoritmi euristici e l'adozione di fasi selettive e di raffinamento consentono un'analisi più efficiente di banche dati complesse, riducendo il costo computazionale senza compromettere eccessivamente la qualità dell'analisi.
### Valutazione dell'algoritmo di allineamento: sensibilità e selettività
Nel valutare l'efficacia di un algoritmo di allineamento, due concetti fondamentali da considerare sono la **sensibilità** e la **selettività** dell'algoritmo.
#### Classificazioni dei dati di output
Quando si lavora con algoritmi che trovano **candidati simili** o potenziali similitudini tra sequenze, è necessario comprendere come vengono classificati i dati risultanti. Si definiscono quattro insiemi: veri positivi, falsi positivi, veri negativi e falsi negativi.
#### Interpretazione dei risultati: veri e falsi
I **veri positivi** rappresentano le sequenze correttamente identificate come simili alla sequenza di ricerca, mentre i **falsi positivi** sono sequenze erroneamente identificate come simili alla sequenza di ricerca, nonostante non lo siano effettivamente.
##### Veri negativi e falsi negativi: correttezza della classificazione
I **veri negativi** sono le sequenze correttamente scartate in quanto non simili alla sequenza di ricerca, mentre i **falsi negativi** sono sequenze erroneamente scartate, sebbene siano simili alla sequenza di partenza.
##### Precisazione sull'algoritmo esatto
In un contesto di algoritmi esatti, la distinzione tra veri e falsi è netta, producendo solo veri positivi e veri negativi, poiché l'algoritmo esatto identifica accuratamente le similitudini.
##### Complessità degli algoritmi euristici
Gli algoritmi euristici, tuttavia, non garantiscono questa distinzione netta poiché possono identificare erroneamente sequenze simili o non simili a causa della loro natura approssimata.
##### Sensibilità e selettività: misure di valutazione
La **sensibilità** misura la capacità dell'algoritmo di trovare tutte le sequenze simili, mentre la **selettività** indica la capacità dell'algoritmo di trovare solo le sequenze simili senza includere falsi positivi.
##### Interpretazione dei rapporti di sensibilità e selettività
La sensibilità si calcola rapportando i veri positivi al totale delle sequenze simili, mentre la selettività confronta i veri positivi e falsi positivi rispetto al totale delle sequenze identificate dall'algoritmo.
##### Conclusioni sull'algoritmo ideale
Un algoritmo ideale dovrebbe avere sia sensibilità che selettività al massimo, cioè trovare tutte le sequenze simili e solo quelle simili, riducendo al minimo i falsi positivi.
##### Sensibilità e selettività: equilibrio cruciale nell'algoritmmo di allineamento 
Nei processi di allineamento, la **sensibilità** e la **selettività** risultano spesso contrastanti, seguendo un principio che sembra peculiare agli ingegneri: l'aumento di uno comporta la diminuzione dell'altro.
###### Equilibrio sensibilità-selettività
Immaginiamo questo concetto attraverso un esempio pratico. Se consideriamo di includere **tutte le sequenze** nel gruppo dei candidati, otterremmo una sensibilità massima, identificando tutte le similitudini. Tuttavia, questa inclusione massiccia genererebbe molti **falsi positivi**, riducendo drasticamente la selettività.
###### Sensibilità al massimo, selettività al minimo
In contrasto, se limitassimo i candidati a un numero esiguo o addirittura a nessuno, mantenendo solo poche sequenze altamente certe, avremmo una sensibilità alta, ma una selettività bassa. Ciò comporterebbe la presenza di **falsi negativi**, riducendo la precisione dell'allineamento.
###### Bilanciare sensibilità e selettività
La sfida principale è bilanciare questi due aspetti, poiché massimizzare uno a discapito dell'altro è relativamente semplice, bastando aumentare o ridurre le inclusioni. Un algoritmo ottimale deve essere in grado di costruire gruppi di candidati e scarti in modo da garantire valori elevati sia per la sensibilità che per la selettività.
###### Approfondimento sugli algoritmi euristici
Nelle prossime sessioni, esploreremo algoritmi euristici progettati per affrontare questa complessità, cercando soluzioni che consentano di ottenere un equilibrio ottimale tra sensibilità e selettività nell'allineamento di sequenze.