# Sequenziamento di Sanger
Il sequenziamento di Sanger è una tecnica enzimatica conosciuta anche come "sequenziamento della catena" perchè si basa sulla replicazione del DNA in vitro. In questo processo, vengono utilizzati anche didesossinucleotidi trifosfati, che interrompono quindi la replicazione del DNA, bloccando allora la sintesi del DNA stesso. 
Il risultato di un sequenziamento di Sanger è un elettroferogramma, caratterizzato da picchi di colore rosso, blu, nero e verde, ognuno dei quali rappresenta poi un nucleotide diverso, marcato sempre in modo specifico. Questo processo notiamo utilizza un sistema automatizzato con un capillare che funge da matrice, permettendo di distinugere i nucleotidi fra loro. 
## Interpretazione dell'elettroferogramma
L'elettroferogramma ottenuto dal sequenziamento di Sanger richiede anche un'interpretazione accurata. E' necessario confrontare quindi la sequenza con quelle disponibili in banche dati online per verificarne la corrispondenza. Sebbene vi siano anche elementi bioinformatici impliciti, come il punteggio di qualità FREG per la chiamata delle basi, la qualtià della sequenza può essere comrpomessa in base a picchi confusi, suggerendo così la necessità di ripetere il processo. 
Questo metodo presenta inoltre alcuni limiti, soprattutto rispetto alle tecnologie di sequenziamento più avanzate. 
## Next generation Sequencing (NGS)
La situazione cambia radicalmente col Next Generation Sequencing (NGS), o sequenziamento di seconda generazione. 
Questo metodo consente di ottenere anche migliaia di reads, ovvero piccoli frammenti di DNA sequenziati in parallelo, da centinaia di campioni contemporaneamente. A differenza del sequenziamento di Sanger, che analizza quindi un campione alla volta, l'NGS può sequenziare anche numerosi frammenti da molti pazienti anche simultaneamente, comprendo così diversi esoni con un costo inferiore e in meno tempo. 
### Interpretazinoe dei dati NGS
L'NGS produce allora una grande quantità di dati, inclusi numerose varianti nucleotidiche, quali richiedono approfondita interpretazione per determinare la loro rilevanza clinica. Ogni varanti è identificata anche da una specifica posizione sul cromosoma rispetto al genoma di riferimento, come indicato dalla notazione "1500 A>C", che significa una sostituzione di adenina con citosina alla posizione 1.5k. 
Tuttavia, questa informazione è utile solo se accompagnata da un'adeguata annotazione. 
#### Processi bioinformatici dell'NGS
Dopo il sequenziamento, i dati venogno analizzati attraverso un server che esegue le analisi primarie e secondarie bioinformatiche. 
Le reads vengono allora valutate per la qualità della chiamata (quality call), assicurando che ogni nucleotide sia correttamente inserito nella stringa di DNA. 
Successivamente, le reads vengono allineate al genoma di riferimento per identificare anche eventuali varianti. L'annotazione delle varianti, conosicuta quindi come "variant calling", è cruciale per deterimnare se una variante è un polimorfismo o una mutazione, e per valutare sua possibile importanza funzionale e genica. 
#### Annotazione delle Varianti
Quando un numero come "A>G" appare in un gene correlato allo stress ossidativo, è fondamentale sapere qual è la funzione di quel gene e dove si trova la variazione, come in un esone, introne o nella regione UTR 5'. Le migliaia di sequenze prodotte dai sequenziamenti di nuova generazione necessitano di annotazioni dettagliate per ogni variante, sia funzionali che strutturali, per avere un senso compiuto.
#### Filtri bioinformatici
Il processo di NGS produce anche una mole enorme di dati che devono essere interpretati tramite filtri bioinformatici. Le prime analisi, priamrie, secondarie e terziarie, vengono effettuate dalla macchina, quale allinea le reads e annota le varianti diverse. 
Successivamente, ulteriori analisi possono essere eseguite con software specifici per approfondire i risultati ottenuti. 
#### Tipologie di NGS
Esistono diverse tipologie di sequenziamento NGS
1. Sequenziamento dell'intero genoma (Genome Sequencing): sequenzia l'intero genoma, comprese le sequenze codificanti e non codificanti per un totale di circa 3 miliardi di paia di basi. 
2. Sequenziameto dell'intero esoma (Exome Sequencing): ci si concenra solo sulle regioni codificanti del genoma (esoni), eliminando poi le porzioni non codificanti. Viene spesso utilizzato in diagnostica e ricerca per identificare anche mutazioni nelle regioni codificanti. 
3. Sequencing mirato (targeted sequencing): analizza specifici geni di interesse. Per esempio, in caso di malattia conosciuta, si possono sequenziare anche solo i geni associati alla malattia, riparmiando tempo e risorse. 
#### Importanza del sequenziamento mirato
Il sequenziamento mirato è essenziale in diagnostica perchè cosnente di analizzare solo i gein rilevanti per una determinata malattia. Ad esempio, se una malattia è associata a quattro geni specifici, si può utilizzare anche un pannello mirato per sequenziare due soli geni, migliorando così efficienza e riducendo i costi
#### Profondità di sequenziamento
La profodnità di sequenziamento si riferisce al numero di volta che una regione del gene è stata sequenziata. Maggiore è quindi la profondità, più attendibile sarà il dato ottenuto. Per esempio, nel sequenziamento dell'intero esoma, la profondità tipica può variare da 50X a 100X, mentre nel sequenziamento mirato può arrivare fino a 500X. 
#### Applicazioni cliniche
In diagnostica clinica, si utilizzano spesso il sequenziamento mirato ed esoma clinico. Questo rappresenta anche regioni del DNA sequenziate per tutti gli esomi, ma filtra solo per i geni mendeliani, cioè quelli correlati alle malattie ereditarie. Questo approccio ci permette di ottenere dati specificie  rilevanti per la diagnosi genetica, migliorando quindi precisione ed efficacia dle trattamento. 
#### Affidabilità del sequenziamento
L'affidabilità del sequenziamento è strettamente legata alla copertura delle reads. Maggiore è quindi la copertura, più attendibile sarà anhe il risultato. Quando si sequenziano 3 miliardi di nucleotidi, è necessario avere ua profondità minima di 30X per ottenere dei dati affdabili. Questo garantisce anche la capacità di identificare tutte le varianti, incluse SNPs (polimofrismi a lungo errmine) e indels (inserzioni e delezioni). Tuttavia, questo paproccio è molto pooco utilizza non vegnono realizzati. 
#### Sequenziamento dell'esoma
Il sequenziamento dell'intero esoma (Exome Sequencing) è più economico rispetto al sequenziamento genomico completo e consente di identificare nuovi geni associati a malattie ancora sconosciute. Tuttavia, è più costoso rispetto al sequenziamento mirato (Targeted Sequencing), che si concentra su geni specifici. L'Exome Sequencing permette anche di trovare varianti incidentali, ovvero scoperte casuali non direttamente correlate alla malattia inizialmente studiata, come ad esempio varianti associate a malattie neurodegenerative trovate durante lo studio di una malattia cardiovascolare.
#### Problemi etici
La scoperta di varanti incidentali solleva anche problemi etici significativi. Ad esempio, se durante un sequenziamento dell'esoma per una malattia cardiologica si trova in una variante associata a una malattia neodegerenrativa grave, si ponle questione di informare il paziente in questa scoperta,,
#### Tipologie di NOS
Ecco tre principaòli tipologie di NGS:
1. **Whole Genome Sequencing (WGS)**: Sequenzia l'intero genoma, comprese le sequenze codificanti e non codificanti, offrendo una copertura completa.
2. **Exome Sequencing**: Sequenzia solo le regioni codificanti del genoma, gli esoni, eliminando le parti non codificanti.
3. **Targeted Sequencing**: Sequenzia specifici geni di interesse, risultando più economico e spesso utilizzato in diagnostica clinica.
### Profondità di sequenziamento 
La profondità di sequenziamento varia fra le diverse metologie. Il targeted sequencing offre anche una maggiore profondità di copertura perchè si concentra in un numero limitato di geni. Invece, il Whole Genome Sequencing copre l'intero genoma ma con una profondità inferiore. La profondità di sequenziamento è cruciale per la precisione dei risultati; maggiore è allora la proobabilità, più attendibile sarà il adto ottenuto. 
#### Interpretazione delle varianti 
L'interpretazione delle varianti genetiche è compelssa e richiede diverse analisi, fra cui:
- Analisi in silico
- Analisi in vitro
- Analisi in vitvo. 
Anche nel caso del Targeted sequencing, dove si analizzano specifici geni, l'identificazione di varnati sconosciute necessita di ulteriori studi per determinare quindi la loro rilevanza clinica. L'americon calloge of medical genetics and genomics (ACMG) fornisce linee guida per classificare le varianti come polimorfismi o mutazioni in base al loro dominio e alla segregazione con malattie familiari
##### Limitazioni del targeted sequencing
Una delle limitazioni del targeted sequencing è che non consente una facile rianalisi. Una volta che un pannello di geni è stato sequenziato, qualsiasi nuova informazione genetica che emerge di seguito richiede un nuovo sequenziamento, limitandone così flessibilità eaggioramento continuo dei dati genetici. 
#### Durata e conservazione del DNA
Quando si esegue un test genetico, a differenza di test come quello del colesterolo o della glicemia, il test del DNA è per sempre. Se il paziente ha dato consenso informato, il suo DNA può essere invece conservato ed utilizzato anche anni dopo per nuove scoperte su geni e mutazioni. Questo permette allora di fare una rianalisi del sequenziamento, sia dall'esoam che del genoma, anche a distanza di tempo. 
#### Profondità di copertura e costi
La profondità di copertura è cruciale per l'affidabilità dei risultati. Nel sequenziamento mirato, i geni analizzati rimangono anche gli stessi, a meno che non si rifaccia un nuovo pannello. Sebbene i costi del sequenziamento siano quindi diminuiti dal 2015, il sequenziamento dell'intero genoma è anche più costoso, seguito poi da esoma e infine da pannello di geni mirato. Tuttavia, l'esoma può talvolta essere meno costoso del sequenziamento di un pannello di geni, grazie anche a progressi tecnologici che abbassano i costi. 
#### Sensibilità e copertura 
La scelta dell'approccio dipende dagli obiettivi e dalla sensibilità richiesta. Il sequenziamento dell'intero genoma offre una copertura completa ma può essere anche meno approfondito. Il sequenziamento mirato, invece, permette di evitare anche varianti incidentali non rilevanti per la diagnosi e offre una maggiore profondità di copertura per i geni selezionati. Più si restringe allora la zona di sequenziamento, meno probabilità vi saranno di trovare invece varianti accidentali, che possono essere imporatnti per la ricerca ma problematiche per la diagnosi. 
#### Conservazione dei dati
Uno dei principali problemi del sequenziamento di seconda generazione è la grande quantità di dati generati, che devono essere allora conservati in modo sicuro. Questi dati, che possono raggiungere anche i terabyte, devono essere archiviati su piattaforme adeguate e criptate, perchè contengono informazioni sensibili su pazienti. 
#### Dimensioni nei progetti di sequenziamento
I progetti di NGS variano in base al target, il sequenziamento dell'intero genoma copre 3 miliardi di paiai di basi, l'esoma circa 50 milioni, mentre i pannelli di geni pososno sequenziare da 1.5 a 50k paia di basi, a seconda dell'estensione del pannello. 
#### Linee guida e approccio diagnostico
Le linee guida della Società Italiana di Genetica Umana aiutano a determinare il miglior approccio per la diagnosi di malattie genetiche. Con il Whole Genome Sequencing e l'Exome Sequencing, si adotta un'analisi agnostica, cioè senza presupposti su cosa trovare. Questo differisce dal metodo diagnostico tradizionale, dove si cerca un gene specifico.
#### Vantaggi e limiti nel sequenziamento
Il Whole Genome Sequencing e l'Exome Sequencing permettono di analizzare nuovi geni e identificare nuove mutazioni, ma presentano anche limiti, come la necessità di una scelta accurata e di un contesto clinico appropriato. La difficoltà interpretativa rende il Genome Sequencing meno applicabile rispetto all'Exome Sequencing, che è più indicato per patologie con geni non ancora identificati.
### Archiviazione e cloud
E' necessario un sistema di archiviazione, come un cloud, per geistre la grande quantità di dati generati dal sequenziamento dell'esoma (Exome Sequencing). Grazie a questa tecnologica, oggi conosciamo anche molte malattie associate a nuovi geni. 
#### Strategia tradizionale e nuova strategia
La strategia tradizinoale per identificazione dei geni di malattia includeva la costruzione di un albero genealogico, l'analisi del pattern di ereditarietà, l'anlisi di linkage per individuare il cromoosma coinvolto, il restringimento della regione cromosomica per trovare il locus e l'analisi dei geni candidati. I geni candidati venivano poi sequenziati col metodo di Sanger. 
#### Sequenziamento dell'esoma (Exome Sequencing)
Con l'Exome Sequencing, il sequenziamento viene effettuato senza considearre le informazioni preesistenti sull'ereditarietà della malattia, l'organizzazione cromosomica o l'aspetto funzionale dei pathway correlati. Si sequenziamento tutte le parti codificanti dei geni, permettendo l'identificazione di geni di malattia nel 25% dei casi. 
#### Filtraggio delle varianti
Dal sequenziamento dell'esoma si ottengono generalmente tra 20.000 e 50.000 varianti. Per identificare quelle effettivamente causative, queste varianti devono essere filtrate. Le analisi di qualità effettuate dal server possono eliminare le varianti non codificanti e quelle sinonimo, riducendo il numero di varianti a circa 5.000, un numero più gestibile per ulteriori analisi.
##### Utilizzo di software di bioinformatica
Software di bioinformatica permettono di filtrare ulteriormente le varianti, eliminando i polimorfismi benigni grazie ai database come EXAC e GnomeAD. Questi database contengono varianti frutto del progetto sul genoma umano e permettono di identificare varianti benigne. Il numero di varianti può così essere ridotto ulteriormente, da 5.000 a un numero tra 150 e 500.
#### Varianti importanti
Le varianti missense, che influiscono sulla sequenza amminoacidica delle proteine, e quelle che intervengono nello splicing, sono particolarmente importanti. Le varianti private, specifiche di alcune famiglie con malattie ereditarie, sono altrettanto rilevanti.
#### Filtraggio nei database
Dopo il filtraggio iniziale, le varianti rimanenti vengono ulteriormente analizzate utilizzando database come dbSNP e HapMap, per escludere quelle che non hanno impatto sulla malattia in questione. Le varianti patogeniche non devono essere presenti nelle popolazioni sane di controllo.
#### Analisi di segregazione
Le varianti finali devono essere presenti solo negli individui malati, segregando con la malattia nei pazienti considerati. Questo passaggio è cruciale per identificare le varianti causative effettive.
### Annotazioni delle varianti
Quando viene identificata una variante genetica, è importante annotare quale gene è coinvolto. Ad esempio, per malattie come la sclerosi laterale amiotrofica, sappiamo che alcune proteine sono coinvolte nei processi trascrizionali, nella formazione dei mitocondri e nello stress ossidativo. In questi casi, si effettua una priorizzazione, considerando le varianti nei geni che potrebbero essere funzionalmente associati alla malattia.
#### Sequenziamento dell'esoma clinico
Con il sequenziamento dell'esoma clinico, si considerano solo le regioni codificanti correlate a malattie mendeliane. Questo approccio permette di trovare nuove varianti causative, varianti responsabili di fenotipi non collegati alla domanda clinica (incidental findings), e varianti di significato incerto, che potrebbero essere correlate alla malattia ma richiedono ulteriori studi per essere comprese e pubblicate in contesti scientifici.
#### Pannelli di Geni Targeted
Il pannello di geni targeted è ampiamente utilizzato nelle indagini diagnostiche. La scelta dei geni può essere fisica o virtuale.
- **Pannello Fisico**: Consiste nella selezione manuale di geni specifici correlati alla malattia. Questi geni vengono combinati e sequenziati, creando un pannello su misura, come un abito sartoriale. Questo metodo prevede la costruzione del pannello genico in laboratorio, dove si sequenziano solo i geni selezionati.
- Pannello virtuale: inq uesto caso, l'intero esoma viene analizzato e poi si sclegono solo i geni di interesse tramite filtro. La macchina analizza quindi tutto l'esoma, ma il risultato finale include solo varianti dei geni selezionati, riducendo allora la quantità di varianti da esaminare
##### Vantaggi del pannello virtuale
Il vantaggio del pannello virtuale è che si ottengono informazioni solo sui geni selezionati, senza essere sommersi da un numero eccessivo di varianti. Anche se il risultato può sembrare simile a quello del pannello fisico, la differenza sta nel processo di selezione dei geni da analizzare.
##### Applicazioni nelle malattie complesse
Questo approccio è particolarmente utile per malattie complesse ereditarie. Ad esempio, nel caso della malattia di Charcot-Marie-Tooth, che coinvolge problemi di trasmissione nervosa e demielinizzazione, è possibile utilizzare il sequenziamento per identificare varianti nei geni correlati. Ci sono diversi tipi di questa malattia, come la neuropatia demielinizzante (tipo 1) e la malattia assonale (tipo 2), ciascuna con diverse modalità di trasmissione. Il sequenziamento mirato permette di identificare varianti specifiche associate a ciascun tipo di malattia.
Quando si decide quale tipo di sequenziamento utilizzare, è importante considerare il contesto clinico e le informazioni disponibili. In molte malattie complesse, il sequenziamento dell'esoma o il pannello di geni targeted possono fornire informazioni preziose per la diagnosi e il trattamento.
#### Scelta nel tipo di sequenziamento
Quando si deve scegliere il tipo di sequenziamento NGS per una determinata malattia, come ad esempio la Charcot-Marie-Tooth (CMT), è importante considerare anche i diversi geni coinvolti. CMT può avere quindi una presentazione clinica diversa a seconda dei geni coinvolti, come MPZ o GJB2 per le forme dominanti, o altri geni per le forme recessive e X-linked. Alcuni geni sono ancora sconosciuti, anche se si conosce la regione cromosomica coinvolta. 
#### Utilizzo del sequenziamento nell'esoma
Se il fenotipo di CMT non è chiaramente caratterizzato clinicamente, si può optare per il sequenziamento dell'esoma (Exome Sequencing). Dopo aver eseguito il sequenziamento dell'esoma, si possono filtrare anche i rusltati per i 20 geni noti associati a CMT. Questo approccio permette di restringere l'analisi a geni specifici senza utilizzare un pannello fisico o virtuale. 
#### Pannello di geni targeted
Se si ha una conoscenza approfondita della malattia, come una forma dominante di CMT di tipo 1, si può utilizzare anche un pannello di geni fisico. Questo pannello includerà solo i geni specifici correlati alla forma studiata, garantendo così una maggiore efficienza nel sequenziamento e successiva analisi. Il pannello fisico consente anche una copertura maggiore (ad esempio, 500X) e l'analisi simultanea di più pazienti, grazie a uso di chip nanotecnologici che caricano frammenti di DNA. 
##### Vantaggi del targeted sequencing
Il sequenziamento targeted è vantaggioso anche per malattie con mutazioni in geni noti. Offre un costo inferiore, una maggiore copertura e anche la possibilità di analizzare un numero elevato di pazienti contemporaneamente. Tuttavia, il pannello fisico ha il limite di diventare obsoleto se non viene aggiornato con nuovi geni scoperti. 
##### Exome sequencing
Il sequenziamento dell'esoma ha vantaggio di una'analisi agnostica: si sequenzia tutto e poi ci si focalizza sui geni di interesse. Questo approccio è utile quando si analizzano malattie complesse o quando non si conoscono tutti quanti i geni coinvolti. 
### Workflow del sequenziamento
Il Workflow di ricerca del sequenziamento inlcude:
1. Parte di analisi delle famiglie: consulenza genetica e costruzione di alberi genealogici 
2. Formazione delle librerie: preparazione die campioni per il sequenziamento
3. Sequenziamento: processo eseguito al bancone di laboratorio
4. Dry lab: analisi bioinformatica primaria, secondaria e terziaria. 
#### Analisi bioinformatica
La parte bioniformatica (dry lab) è essenziale per interpretare i dati di sequenziamento. Include anche l'annotazione delle varianti, il filtarggio delle varianti non rilevanti e l'identificazione delle varianti patogeniche. I database come i dbSNP e HapMap sono utilizzati per escludere varianti comuni e benigne concentrandosi sulle varianti rilevanti per la malattia studiata. 
La scelta del tipo di sequenziamento dipende dalla conoscenza della malattia e dai geni coinvolti. Il pannello fisico è utile per malattie con geni noti, mentre il sequenziamento dell'esoma è preferibile per malattie complesse o con geni sconosciuti. Ogni approccio ha i suoi vantaggi e limiti, ma l'obiettivo è sempre ottenere dati affidabili per una diagnosi accurata.
### Flusso di lavoro del sequenziamento NGS
Il processo di sequenziamento NGS inizia con la creazione di librerie di DNA. Il DNA viene poi frammentato e ogni frammento viene "barcodato" con un codice univoco, permettendo di miscelare campioni di pazienti diversi pur mantenendoli identificabili. Per il sequenziamento, è necessario avere un filamento singolo di DNA, perchè il metodo Sanger richiede il sequenziamento in forma revers o forward, preparando così il template a filamento singolo. 
Questo template viene poi caricato su chip e inserito quindi nel sequenziatore per l'analisi. 
##### Preparazione del template
La preparazione del template viene a seconda della piattaforma utilizzata. Ad esempio, nella tecnolgoia ion proton (non torrent), si utilizza una metodica chiamata "emulsion PCR" (emPCR). In questo processo, minuscole biglie, invisibili ad occhio nudo, hanno braccetti complementari ai linker presenti su frammenti di DNA, inclusi i barcode e altre sequenze chiave per il sequenziamento. 
#### Emulsione e amplificazione clonale
Le biglie sono immerse in una soluzione di olio che crea goccioline, ognuna delle quali funge da microreattore. In queste goccioline, avviene l'amplificazione clonale: ogni gocciolina contiene tutti i componenti necessari per la PCR (primers, dNTPs, Taq polimerasi, magnesio e il frammento di DNA). Ogni biglia, con il frammento di DNA attaccato, viene amplificata per produrre molte copie dello stesso frammento di DNA, creando una biglia con "capelli" di DNA clonali.
##### Caricamento su Chip
Dopo amplificazione clonale, le biglie cariche di frammenti di DNA vengono caricate anche su chip specifico per il sequenziamento. Questo chip, come l'S5, permette di leggere ed analizzare i frammenti di DNA amplificati, generando così i dati necessari all'interpretazione successiva. 
##### Processo di sequenziamento
Il sequenziamento avviene su piattaforme che variano nel metodo di preparazione del template. In ogni gocciolina di emulsione, che funge da microreattore, avviene l'amplificazione del DNA, creando molteplici copie del frammento originale. Questo processo garantisce che ogni frammento di DNA sia adeguatamente rappresentato e pronto per il sequenziamento.
Il workflow del sequenziamento NGS è complesso e coinvolge diverse fasi di preparazione e amplificazione del DNA. L'uso di biglie e goccioline di emulsione permette di ottenere una quantità significativa di dati, che possono essere analizzati per scoprire varianti genetiche e altre informazioni cruciali. Questo processo avanzato rende possibile il sequenziamento accurato e dettagliato di campioni di DNA, facilitando la ricerca genetica e le applicazioni cliniche.
### Processi di Enrichment
Un passaggio cruciale nel sequenziamento NGS è l'enrichment, sia per  il target, sia per l'esoma. L'enrichment consiste nella'mplificare ripetutamente una specifica parte del DNA. Questo processo avivene anche in ogni gicciolina di emulsione e permette di sequenziare più evolte un frammento di DNA, migliorandone la copertura.
#### Importanza della copertura
La copertura è fondamentale: meno campioni si caricano su chip, maggiore sarà la profondità di sequenziamento per ciascuno. Ad esempio, caricando meno campioni, si ottiene anche una maggiore copertura, misurata in termini di quante volte una regione è stata sequenziata (ad esempio, 20X, 50X). Una copertura adeguata è essenziale per garantire la precisione dei fatti. 
#### Visualizzazione dei risultati
I risultati del sequenziamento non sono presentati come un elettroferogramma, ma come una serie di dati sui genomi di riferimento. 
Per ogni campione, le reads forward e reverse sono messe a confronto.
La vissualizzazione include il cromosoma, il gene, la poszione, l'alle di riferimento e la chiamate effetuata (omozigote ed eterozigote), con annotazioni funzionali come le regioni di splicing. 
#### Analisi della famiglia 
L'analisi della famiglia (madre, padre, figli) permette di confrontare le varianti dei soggetti affetti rispetto ai genitori. Questo confronto è utile per identificare varianti patogeniche. Se una variante è presente nei genitori non affetti, significa che potrebbe essere recessiva e i genitori sono portatori. Il trio (proband e genitori) è spesso utilizzato per scartare varianti non rilevanti.
##### Interpretazione dei dati
I dati includono informazioni dettagliate come lo score di patogenicità delle varianti e la loro presenza nei database di conoscenza esistenti. Le varianti possono essere classificate come o meno rilevanti per la malattia, aiutando a focalizzare l'attenzione sulle mutazioni potenzialmente patogeniche.
Il processo di sequenziamento NGS è complesso e richiede una serie di passaggi per preparare e amplificare il DNA, caricare i campioni su chip e analizzare i dati risultanti. L'enrichment e la copertura sono fondamentali per ottenere risultati accurati, e l'analisi della famiglia aiuta a identificare le varianti rilevanti per la diagnosi genetica. Il workflow comprende la preparazione delle librerie, l'amplificazione clonale e l'analisi bioinformatica per interpretare i dati e produrre un report diagnostico.
#### Validazione tramite Sanger e aspetto bioinformatico
Per comprendere appieno il ruolo della genetica nell'identificare patologie, è essenziale validare i dati attraverso il processo di Sanger. Questo significa analizzarli con l'elettroterogramma, rendendo Sanger la tecnolgoia più affidabile e precisa. L'aspetto bioinformatico, incluso l'ETGS, è altrettanto cruciale. Col file generato dalla macchina, possiamo comprendere al meglio i dati che essa fornisce. Il processo coinvolge sia il server che la macchina stessa, seguito da una nostra parte di analisi. 
#### Formati dei dati genomici e loro importanza
I dati genomici generati dal NGS assumono diverse forme, dai "raw data" ottenuti direttamente dal seqeunzaitore alla varianti identificate. Questi dati sono essenziali per comprendere le variazioni genetiche e le loro implicazioni. I formati includono il FASTQ per le letture, BAM o SAM per i file di allineamento e UCF per le varianti, ciascuno offrendo anche informazioni specifiche che possono essere utilizzate anche per ulteriori analisi
#### Rianalisi dei dati genomici
La versatilità dei formati dei dati genomici consente quindi rianalisi attraverso diversi software, garantendo allora una comprensione più approfondita e una correzione degli errori eventualmente riscontrati. Il BEDFILE, ad esempio, offre una visualizzazione dettagliata delle coordinate cromosomiche degli ampliconi, facilitando così la comprensione dei risultati del sequenziamento. 
### Dati grezzi e formato FASTQ
I dati grezzi, o "raw reads", vengono letti nel formato FASTQ, che include sia la sequenza genetica che i punteggi di qualità associati. Questo formato anche simile al precednete formato FASTA ma integrato coi punteggi di qualità, fornisce informazioni cruciali sulla precisione e affidabilità delle letture genetiche. 
#### Analisi degli allineamenti
Infine, gli allineamenti dei dati genomici offrono un'ulteriore comprensione delle relazioni fra le sequenze genetiche e i genomi di riferimento. Questi allineamenti sono fondamentali per identificare variazioni e comprendere meglio la struttura genetica delle popolazioni studiate. 
#### Decodificando i dati genomici: lettura, allineamento e analisi
##### Allineamento delle reads e formato BAM
Le reads allineate al genoma di riferimento sono definite attraverso un file di tipo "sum flash bam". Il foramto BAM rappresenta una forma binaria più compatta e adatta per l'analisi successiva. Questo tipo di allineamento consiste nel confrontare le sequenze ottenute con quelle del genoma di riferimento. 
##### Significato dei file di allineamento in SUMFORMAT
I file di allineamento in SUMFORMAT contengono una serie di identificatori che forniscono acnhe informazioni sulle reads e loro allineamento. Questi identificatori includono anche il numero di nucleotidi e altre caratteristiche che permettono di comprendere la struttura e le variazioni presenti nelle sequenze genetiche. 
##### Formati bionfirmatici dei dati genomici
Fra i formati bioinformatici più utilizzati troviamo anche FASTA, FASTQ e il SUMFORMAT, ciascuno con il proprio scopo specifico. Il FASTA è utilizzato quindi per l'analisi in silico, mentre il FASTQ fornisce inofrmazioni sulla qualità delle letture genetiche. Il SUMFORMAT, sebbene complesso, fornisce dettagli su tutti gli aspetti del sequenziamento, inclusi il flusso di lavoro e la qualità delle basi. 
##### Varianti calling e format CF
Dopo l'allineamento, possiamo identificare anche le varianti genetiche attraverso il "variant calling". Il format CF, o "variant call format", fornisce informazioni dettagliate sulle varianti identificate, inclusi i cambiamenti nel gene coinvolto e loro funzione
#### Analisi esterna e utilizzo del software
L'allineamento può essere eseguito anche attraverso software esterni, come il Genome Analysis Toolkit, che offre strumenti gratuiti per allineamento e analisi delle varianti. Questo approccio permette anche una maggiore flessibilità nell'interpretare e analizzare i dati genomici. 
L'analisi dei dati genomici, dalla lettura al variant calling, fornisce una panoramica dettagliata delle caratteristiche genetiche studiate. Il report finale rappresenta il risultato di un processo complesso che comprende la preparazione delle librerie, il sequenziamento e l'analisi bioinformatica, offrendo una visione completa del campione studiato.
#### Sequenziamento dei frammenti genetici
Durante il processo di sequenziamento, vengono esaminati anche numerosi frammenti di DNA. Questi frammenti sono composti da quattro basi principali: adenina, guanina, citosina e timina. 
L'interpretazione di questi dati può risultare complessa, ma fornisce informazioni cruciali su quale cromosoma è stato sequenziato, cosa è stato trovato e con quale frequenza. 
Queste informazioni sono essenziali per comprendere anche la struttura genetica e identificare eventuali anomalie. 
#### Interpretazione dei dati di sequenziamento
Aspetto importante è la capacità di interpretare i dati ottenuti dal sequenziamento di nuova generazione (NGS). Ad esempio, il risultato di un NGS può mostrare un tratto di genoma di iferimento molto dettagliato, dove si possono distinguere quindi le singole basi (C, A, T, G) e i rispettivi amminoacidi. Nei risultati, i frammenti di DNA possono essere rappresentati in direzione avanti (forward) e indietro (reverse), e la profondità di sequenziamento è indicata dal numero di letture (reads). 
#### Mutazioni e variazioni genetiche
Le variazioni genetiche sono comuni nei risultati del sequenziamento. Una sostituzione di una base, come da citosina a timina, può essere individuata se compare con una certa frequenza nelle letture. Per esempio, se una timina è letta 7 volte su 10 al posto di una citosina, questo indica una possibile mutazione. La precisione dell'interpretazione aumenta con un maggior numero di letture.
#### Delezioni e frameshift
Un altro tipo di variazione è la delezione, dove una o più basi del DNA sono mancanti. Questo può causare uno slittamento del frame di lettura (frameshift), alterando la sequenza degli aminoacidi e potenzialmente portando a disfunzioni proteiche. Ad esempio, se in una posizione c'è una G invece di una A, questo cambiamento può causare uno slittamento nel frame di lettura del codone.
##### Conteggio e percentuali dei nucleotidi
Le amcchine di sequenziamento forniscono un conteggio dettalgiato die nucleotidi presenti. Se la distribuzione delle letture è bilanciata, come un 50% di letture forrward e 50% reverse, il dato è considerato afidabile. Variazioni significative nella percentuale di un nucleotide suggeriscono anche mutazioni, sostitutizioni o polimorfismi. 
#### Aggiornamento dei sistemi di analisi
Con l'aggiornamento dei sistemi di analisi genomica, come l'uso di differenti software di chiamata delle varianti (variant call), è possibile rianalizzare i genomi già sequenziati e trovare nuove varianti non rilevate in precedenza. Questo processo è utile per aggiornare le conoscenze genetiche e migliorare la diagnosi delle variazioni genomiche.
### Mosaicismo e sequenziamento
Il mosaicismo è una condizione in cui solo una parte delle cellule presenta mutazioni genetiche, rendendo difficile la loro rilevazione con metodi tradizionali come il sequenziamento Sanger. Tuttavia, l'NGS può aiutare a identificare queste variazioni anche quando presenti in una minoranza delle cellule. Per esempio, l'analisi di un elettroferogramma di una famiglia (trio: padre, madre e figlio) può rivelare variazioni minime come un picco più basso o una seconda linea nel grafico.
In conclusione, l'interpretazione dei dati di sequenziamento richiede attenzione e precisione, ma offre una comprensione dettagliata delle variazioni genetiche e delle loro implicazioni per la salute.
#### Analisi del mosaicismo genetico
Il sequenziamento dello stesos gene, o oesnoe, tramite tenciche come 'X-O-X-I-Q-Z-I-C, offre una panoramica dettagliata delle sequenze genetiche. Ad esempio, nel caso di un paziente affetto da sclerosi tuberosa, in cui sono coinvolti i geni TSC1 e TSC2 su cromosomi diversi, il sequenziamento completo dei 41 esoni del gene TSC2 può risultare oneroso e laborioso. Tuttavia, il sequenziamento di nuova generazione (NGS) offre un'alternativa più efficiente, consentendo un'analisi approfondita con un solo test.
#### Rivelazione dei mosaicismi
L'analisi del sangue fornisce informazioni preziose sui mosaicismi, ovvero su mutazioni genetiche presenti solo in alcune cellule. Qeusti mosaicismi possono anche essere difficili da rilevare tramite il sangue, ma l'NGS offre una soluzione più sensibile. Il conteggio dettagliato dei nucleotidi diversi permette anche di identificare variazioni minori, che potrebbero non essere indicative di mosaicismo. 
#### Interpretazione dei risultati NGS
L'interpretazione dei risultati del NGS è fondamentale ma comunque complessa. PEr determinare se una variante è patogenetica, è necessario confrontare i dati con un database di normali e valutare le evidenze della patogeneticità. Le linee guida stabiliscono anche criteri rigorosi per classificare le varianti, considerando anche fattori come la frequenza della variante nella popolazione. Il suo effetto sulla proteina e la conservazione del nucleotide nella posizione interessata. 
### Classificazione delle varianti
Le varianti possono essere classificate in base alla loro probabilità di essere patogeniche, con una scala che va da "poco supportata" a "molto supportata". Questa classificazione dipende da fattori come l'effetto della mutazione sulla proteina e la frequenza della variante nella popolazione. Le varianti più rare e quelle che influenzano regioni conservate del gene sono spesso considerate più suscettibili di essere patogene.
#### Implicazioni cliniche
La corretta interpretazione delle varianti genetiche è fondamentale per una diagnosi precisa e per la pianificazione del trattamento. Le varianti patogene possono influenzare il rischio di sviluppare determinate malattie e orientare le decisioni terapeutiche. Pertanto, una valutazione accurata delle varianti è essenziale per fornire una consulenza genetica appropriata ai pazienti e alle loro famiglie.
### Integrare l'Analisi del Fenotipo nei Risultati Genetici

Nel contesto dell'analisi genetica, è essenziale considerare anche il fenotipo del paziente. Questo significa condurre una ricerca approfondita sulla letteratura scientifica per comprendere se esistono correlazioni tra le varianti genetiche e i fenotipi osservati. A volte, dopo aver condotto analisi di nuova generazione (NGS), è necessario rivalutare il fenotipo del paziente per comprendere appieno l'impatto delle varianti genetiche identificate.
### Approccio al Deep Phenotyping
L'approccio al "deep phenotyping" implica una rigorosa analisi clinica per identificare caratteristiche fenotipiche rilevanti, seguita da un'indagine genetica dettagliata. Questo processo consente di correlare le varianti genetiche alle manifestazioni cliniche della malattia e di ridefinire il fenotipo del paziente di conseguenza.
### Considerazioni sull'Ereditarietà e sulle Manifestazioni Cliniche
Nell'interpretare i risultati genetici, è importante valutare non solo la frequenza delle varianti nella popolazione, ma anche il loro potenziale patogenetico e il meccanismo di ereditarietà. È cruciale confrontare il fenotipo clinico del paziente con le caratteristiche tipiche della malattia associate alle varianti genetiche identificate.
### Ruolo dell'Analisi Clinica nella Validazione dei Risultati Genetici
Nonostante l'ausilio di software, l'interpretazione dei risultati genetici richiede un'analisi manuale e una valutazione critica da parte degli esperti. Questo processo, noto come "deep and reverse phenotyping", coinvolge la rivalutazione del paziente e la verifica della congruenza tra il fenotipo clinico e i risultati genetici.
### Comunicazione e Condivisione dei Risultati
La collaborazione tra specialisti medici e genetisti è fondamentale per garantire una valutazione completa e accurata dei risultati genetici. La comunicazione efficace e la condivisione delle informazioni consentono di formulare una diagnosi precisa e di orientare il trattamento in modo mirato.
In conclusione, l'integrazione dell'analisi del fenotipo nei risultati genetici è cruciale per una valutazione complessiva e per fornire una consulenza genetica personalizzata ai pazienti e alle loro famiglie.