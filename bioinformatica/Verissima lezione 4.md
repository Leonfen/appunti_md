Fin'ora con i microarray si è studiato dei dati che sono espressi in modo di espressioni in numeri reali, e si è quindi lavorato con variabili di tipo reale con tecniche di ambito informatico e statistico. 
L'analisi di sequenze è il secondo grosos darmo della bioinformatica ed è forse il ramo princiaple della bioinforamtica e questo è per ragioni sostanziali. 
Innanzitutto perchè da un pitn di vista biologico le più importanti molecole biologiche (DNA, RNA) hanno rappresentazioni in termini di sequenza di caratteri, dove il DNA non sarà alotro che una sequenza id lettere con basi mentre le proteine sono una seqeunza di lettere con uno degli amminaocidi. 
E' anche vero che le proprità funzionali delle molecole con il DNA che si può fare con diversi geni, proteine che possono avere altri folding. 
La seuqenza di caratteri che comongono le molecole però è sempre fondamentale per la loro funzione, quindi esistono anche milioni di lavori do ve la sola analisi di sequenza è hadato ampliamento di sequenza oltre che la scoperta di patologie e mutazioni della sequenza per scoperta di famraci e altro. 
Le sequenze rappresentano un modo per rappresentar ele moleo,e della biologia, dove lìimprotanza delle sequenze è improtante nel campo bionifiergnieristico. 
Molti altri aspetti della bioifnroamtica dipendono anche dall'anlisi di seuqenza. 
Tutto il mondo della filogenetica, con anche studi dell'evoluzione e altri di ricostruzione ancestrale di cosi e sequenzialmento dei genomi in vari argonmenti. 
Di base il tutotto si basa porprio su tecniche di analisi di sequenza. 
Le analisi di sequenza sono improatnti quindi anche per aspetti più ompelssi. 
Terzo aspetto fondamentale è impotante perchè dal punto di vista computaizonale presenta pecularietà e caratterisLe orrispodnenze che si vannoa  cercare se si vuole analizzare, fare ricerche non sono mai esatte. 
voleno quindi un gene che è essenziale per la vita, vi saranno sicuro dei geni codificanti in entrmabi i genomi, ma le stringhe fra due specie però non sono identiche fra loro. 
Le ricerche quindi non avranno mai corrispodnenze esatte, ma solo criteri simili l'uno all'altro. 
Si hannoq uidni uans erie di difficolà aggiuntive che nascono solo per esigenze nate a esigenze biologiche. 
Ci sta allora un'ampia fetta che è nata solo per sequenze biologiche. 
Queste sequenze sono state utilizzate proprio per i dati biolgoici, la necessità quindi di analizzare queste sequenze, nate soprattutto nate per i sequenziamenti biologici, ha dato una spinta molto grande all'informatihce. 
Molte cause dell'origine della biofinromatiche sono quidni nate proprio per l'analisi di seuqenza biolgoiche. 
Per essere più formali per parlare di sequenze biosgna intordurre l'alfabeto dei simboli. 
Abbiamo quindi un'alfabeto sigma, dove ci sono tutti i sinboli ammessi per quella sequenza. 
Ad esempio l'alfabeto dle DNA è fatto dalle lettere ACGT con alfabeto dell eprotiene fatto da 20 caratteri (amminoacidi) e una parola di italiano è fattoa da 26 caratteri etc etc. 
Ogni sigola sequenza di caratteri attinge alroa dai simboli che può utilizzare. 
Una sequenza non è quindi che una sequenza ordinata di simboli proveienti dall'alfabeto. 
Si ha quindi un insieme ocn ripetizione organito di simboli proivene ti da un certo alfabeto. 
Problema principale che si pone all'analisi di sequenze èandare a valutare quanto due sequenze siano simili fra loro. 
Ad esempio, due sequenze che cambiano solo di un carattere sono simili per 4 caratteri su 5. 
Norlamente su due sequenze si può sia misurare un cincetto di dstanza che di similarità< 
Le due sequenze sono quindi distanti un carattere su 5, oppure simili 4 caratteri su 5. 
Questa possibilità quindi di valutare le distnazae sulle sequenze, anche in termini di analisi di dati, li rende un dominio particolare. 
Anche ricordando come le variabili numeriche si possono definire distanza, le variabili categoriche non possono farlo.
Le sequenze, anche se non sono numeri, si può definrie una distanza; è quindi una varaibile abbastanza atipica. 
Questi infatti non sono numeri, eppure esiste un concetto di distanza fra loro. 
Avendo allora una coppia di stringhe si può dire quanto simili o distanti siano fra loro, a confronto invece da colore degli occhi ad esmepio.
Le sequenze quindi godono anche del concetto di distnaza., come diseguaglinza trinagolare. 
Avendo tre stringhe, notiamo come la distnza fra la stringa a e b è sempre maggiore della distanza fra la stringa c preso qualunque puntol. 
Dal pnto di vista concettuale, come valutare la distnza fra due stringhe. 
Facendo ad esempio una similiartià fra due stringhe della stessa lunghezza con solo un carattere diverso si avrà una similarità non immediata da vedere. 
Non si ha infatti un concetto che mi definisca appiano la similarità 
Esistono tantissimi modi infatti per calcolarla, ad esempio, nei nomi e cognomi vi è la "similarità fonetica". 
La similartià, nel caso sdi sequenze di DNA, un metodo semplice, applicato a stringhe della stessa lunghezza, è dato da quanti caratteri sono diversi e quanti sono uguali. 
Sono uguali quindi 4 caratteri su 7. 
Questa viene definita come "distanza di Hemming". 
Possibile alternativa, che viene anche utilizzata in ambito biologico è quello di leveshtein, anche detta come "edit distance". 
Questa distanza viene deifnita come la distanza fra due stringhe che viene valutata contando il nuemro di oeprazioni che si devono fare per trasformare una stirnga in un'altra. 
Tra le operazoni lecite, epr lo meno in questa dicitura, sono:
- Sostituzione di un carattere
- Inserimento di un carattere
- Rimozione di un carattere
Si possono qundi fare tre operazioni. 
La distanza, e, analogamente, la similarità, si valuta calcolando quante di quete oeprazioni elementari si devono fare per trasformare la stringa in un'altra di cofronto. 
Ad esempio, si potrebbe sostituire le lettere diverse, avendo cos'ì con 3 sostituzione la trasformazione di una stringa nell'altra. 
Si ptorebbe però fare anche un'altra caso, perponendo prima una sostituzione, ma, al posto di fare una doppia sostituzione si potrebbe togliere un carattere e togliere poi una c, facnedo diventare le due stringe uguali.  (le operazioni singole possono essere fatte su entrambe le stirnghe contempoeranemtne)
Si noti come in stringa id stessa lunghezza una cancellazione in una stringa implica una cancellazione anche nell'atlra. 
Stessa cosa sarebbe anche l'inserimento 
Notiamo quindi come questa operzione di inserimento-cancellazione che sarebbe utile per la corrispodnenza prende il nome di "indel". 
Allo stesso modo, in due stirnghe di stessa lunghezza si potrebbe effettuare concacellaizone e inserimento sulla stessa riga in posizioen diverse. 

---
# Introduzione all'analisi dei dati mediante python
Si parte dall'importazione del file "geo" e dall'ottenimento delle tre variabili cruciali per l'analisi: la serie di dati reale, la variabile di serie predefinita e la piattaforma su cui si basa
## Normalizzazione dei cluster e definizione delle classi
Successivamente, si concentriamo sulla normalizzazione dei nomi dei cluster per garantire coerenza e coesione delle analisi. Si procede quindi a definire le classi in base alle caratteristiche dei campioni, stabilendo anche criteri di suddivisione come casi di studio e controllo o tipologie di trattamento. 
## Assegnazione delle classi e preparazione per analisi statistica
Le calssi vengono poi assegnate alle righe del dataset in base ai criteri definiti, ad esempio, attribuendo la classe "no-virus" alle righe pari e un'altra classe alle righe dispari. Questo processo può essere adattato per l'avorare con più di due classi, se necesario. 
### Esecuzione dei test statistici
Successivamente, passiamo all'uso del pacchetto scientifico di Python per eseguire i test statistici sui dati. Estraiamo infatti i campioni di interesse basati sulle classi definite in precedenza, per lanciare quindi i test per identificare differenze statisticamente significative fra i gruppi.
### Selezione dei dati e avvio dei test
In questa fase, si selezionano specifiche colonne dal dataset, focalizzandosi su quelle diverse dalla classe. Si prendono in considerazione solo le righe con la classe "non virus" e tutte le colonne, eccetto quella della classe. Questo processo viene allora replicato per definire "Gruppo 1" e "Gruppo 2", ottenendo anche un insieme di righe e colonne specifiche per l'analisi. 
#### Esecuzione dei test statistici
Per eseguire i test statistici, si utilizza il modulo Python "scipy.stats". I test restituiscono in realtà due variabili: statistica e p-value, quest'ultimo essenziale per valutare la significatività dei risultati. Si utilizza quindi la funzione "ttest_int" per il test di tipo "t-student" su dati indipendenti. Questo processo, altamente efficiente grazie all'implementazione in Python, esegue numerosi test simultaneamente, restituendo valori di statistica e t-test. 
#### Valutazione dei risultati e selezione delle variabili rilevanti
I risultati dei t-test vengono esaminati per identificare le colonne significative. Si cerca di individuare le colonne con un valore t-value inferiore a una specifica soglia di significatività (ad esempio, 0.05), evidenziando le variabili che potrebbero essere considerate interessanti per ulteriori analisi. 
#### Approfondimento dei risultati biologici e ottimizzazione della selezione
Le colonne selezionate rappresentano un insieme di dati rilevanti dal punto di vista statico. Tuttavia, è importante notare che queste non corrispondono necessariamente ai nomi dei geni. Si consiglia di eseguire una validazione biologica per individuare le variabili biologicamente significative. La soglia di significatività può essere regoalta per aumentare o diminuire il numero di variabili selezionate. 
#### Analisi dei test e validazione dei geni rilevanti
Si analizzano in questa fase i nomi dei geni estratti dal dataset per verificare l'accuratezza e la completezza in accordo con le aspettative degli autori dello studio. Si discute allora l'importanza di avere tutti i geni ritenuti interessanti e si procede poi con la correzione statistica secondo la teoria dei test modificati di Benjamin Hochberg. 
#### Correzione statistica dei risultati
Si esplora l'applicazione della correzione di Benjamin Hochberg ai valori ottenuti, cercando di ottenere un insieme di valori corretti. Si illustra il processo di controllo delle scoperte false e si evidenziano i valori corretti in base alla correzione di Benjamin Hochberg.
#### Selezione delle variabili significative
Successivamente, si mostra anche come selezionare le variabili di interesse basate su valori corretti, come ad esempio i p-value inferiori a una specifica soglia (come 0.05). Si analizza quindi l'effetto della correzione statistica sui risultati ottenuti, evidenziando la differenza nei numeri di geni selezionati. 
#### Variazioni nei test statistici
Si descrivono varianti dei test statistici, come la correzione di Welch per test di t-student, spiegando le differenze nella gestione delle varianze dei dati. Si esplora quindi l'adattamento di test non parametrici, come il test di Kruskal-Wallis, in base anche alla necessità di analisi dei dati. 
#### Procedura di analisi e approfondimenti
Infine, si offre un sommario dei passi chiave nell'analisi dei dati, dalla raccolta e rinominazione dei dati fino all'applicazione dei test e alla selezione dei geni significativi. Si enfatizza anche la ripetibilità della procedura per ogni test applicato, evidenziando per ciascun test può portare a un insieme di geni diverso. 
#### Analisi con vulcano plot e selezione dei geni significativi
Il vulcano plot rappresenta un aspetto cruciale nell'analisi dei dati, offrendo una visualizzazione chiara dei geni rilevanti in relazione ai risultati dei test. Si esplora quindi il processo di creazione di questo grafico a dispersione, endatizzando anche l'utilizzo degli assi x e y così da rappresentare il rapporto fra le medie dei geni e i valori dei test. Si dettagliano poi i valcoli per ottenere i logaritmi necessari e come utilizzare anche le funzioni a disposizione, come ad esempio `geo.volcanoplot`, così da generare il plot in modo efficiente. 
##### Interpretazione del vulcano plot e geni significativi
Si illustra l'interpretazione dei vulcano plot, evidenziandone i geni sottoespressi e sovraespressi in base alla differenza delle medie e al valore del test statistico. Si analizza il significato delle posizioni dei punti nel grafico, delineando l'importanza di escludere o includere determinati geni in base alla loro posizione e significatività statistica. 
##### Esplorazione dei dati di down e up
Si discute quindi l'analisi dei dati di down e up, presentati come elenchi di celle che rappresentano i punti arancioni e verdi nel vulcano plot. Si spiega inoltre come questi elenchi siano correlati ai valori del grafico precedente, fornendo quidni ulteriori dettaglia sull'interpretazione dei valori di c.stat e sulle differenze di media fra gruppi. 
##### Chiarezza nell'analisi dei dati
Si noti come il vulcano plot si utilizzi per identificare i geni significativi e comprendere le differenze di espressione genica. Si evidenzia quindi l'importanza della posizione dei punti nel grafico e si fornisce un'interpretazione chiara dei risultati, permettendo di comprendere meglio il ruolo e la rilevanza dei geni nell'analisi bioinformatica. 
#### Selezione dei geni significativi e validazione nella letteratura scientifica
Il processo di identificazione dei geni significativi passa attraverso una serie di test che delineano i geni sovraespessi e sottoespressi. Si chiarisce quindi l'importanza di mantenere liste di geni inizialmente ridotte, consentendo anche una validazione ulteriore tramite ricerche di letteratura. L'approfondimento in queste ricerche fornisce indicazioni cruciali sui geni identificati, supportando allora la selezione dei geni più rilevanti. 
#### Esplorazione e analisi dei geni identificati
Si spiega l'importanza di verificare anche la presenza dei geni identificati in valori associati alla serie di dati scaricata, stabilendo correlazione con le scoperte precedenti. Si evidenzia inoltre che alcuni geni potrebbero non essere ancora documentati nella letteratura scientifica, suggerendo la loro rilevanza in potenziali nuove scoperte nell'ambito della patologia. 
##### Approfondimento dei geni significativi nella ricerca
Si propone di segnalre i geni identificati come significativi, ma non presneti in letteratura, a laboratori di biologia, favorendo così gli esperimenti biologici mirati per valutarne anche l'impatto sulla patologia. 
Questa fase di ricerca scientifica potrebbe rilevare nuove scoperte riguardo a geni non ancora documentati, evidenziando l'importanza della continua esplorazione e validazione dei dati. 
#### Calcolo di odds ratio e rischio relativo
Si introduce anche il concetto di odds ratio e rischio relativo e si offre poi una panoramica su come calcolarli utilizzando il sottopacchetto "contingency" del pacchetto "statistica". Si spiega inoltre l'uso delle tabelle di contingenza per eseguire questi calcoli, fornendo esemplificazione pratica delle procedure da seguire e dei dati da utilizzare. 
##### Approfondimento dei metodi statistici. 
Si utilizza l'applicazione pratica degli odds ratio, evidenziando come questi calcoli siano utili per ottenere valori precisi riguardo la correlazione fra variabili categoriche. Si offre inoltre comprensione dei processi di calcolo e del loro significato nei contesti scientifici e di ricerca. 
#### Interpretazione dei risultati dei test e adattamento dei codici di analisi
L'improtanza di comprendere l'interpretazione dei risultati dei test è cruciale, nonostante non si richiesta una comprensione approfondita della teoria dei test stessi. Si sottolinea poi l'importanza di leggere e interpretare i risultati dei test statistici comuni, come il p-test, l'u-test e altri, essenziali nei lavori scientifici. Si enfatizza il focus sull'interpretazione dei risultati ottenuti piuttosto che sulal spiegazione teoria dei test. 
##### Focalizzazione sulle scelte di analisi e sui parametri utilizzati
Si evidenzia poi l'importanza di focalizzarsi sulle sclete di analisi fatte durante il progetto. E' fondamentale descrivere e spiegare le sclete personali fatte durante l'analisi dei dati, come la selezione dei parametri di soglia nei test statistici. Si sottolinei come sia crcuaile comprendere le modifiche apportate ai codici e ai parametri di analisi per adattarli a specifici dati, anzichè limitarsi a usare codici senza comprensione. 
#### Capacità di utilizzare strumenti informatici a supporto della biologia. 
Si ribadisce l'importanza di utilizzare strumenti informatici come Python per supportare le analisi biologiche. Si sottolinea la necessità di saper utilizzare gli strumenti informatici per ottenere risultati significativi, e non tanto la comprensione approfondita della teoria informatica di base. L'obiettivo è utilizzare gli strumenti informatici come supporto per l'analisi biologica.
#### Presentazione chiara delle scelte e risultati
Si incoraggia a presentare chiaramente le scelte fatte durante l'analisi e i risultati ottenuti, senza perdere tempo nella spiegazione di concetti di base. È importante focalizzarsi sulla presentazione delle scelte fatte durante l'analisi dei dati e sui risultati significativi ottenuti dall'elaborazione, evitando di sprecare tempo su concetti fondamentali che non sono l'obiettivo principale della presentazione.