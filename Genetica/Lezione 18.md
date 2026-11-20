    If IsNull(Me.txtLogin) Then
        MsgBox "Please Enter Login", vbInformation, "Need ID"
        Me.txtLogin.SetFocus
    ElseIf IsNull(Me.txtPass) Then
        MsgBox "Please Enter Password", vbInformation, "Need Password"
        Me.txtPass.SetFocus
    Else
        If txtPass = DLookup("Password", "FARMACISTA", "Numero_di_Licenza='" & [txtLogin] & " '") Then
            MsgBox "Successo"
            DoCmd.Close
            DoCmd.OpenForm "getScorteScadute"
        Else
            MsgBox "Password o Licenza non corretta"
            Me.txtPass.Value = ""
            Me.txtLogin.Value = ""
        End If
    End If# Introduzione alle tecnologie genetiche
Le tecnolgoie utilizzate per identificare mutazioni o varianti del DNA sono fondamentali per la consulenza genetica in Italia e la gestione delle questioni ereditarie. Questo include anche la discussione di specifici casi clinici e le relative strategie di intervento. 
# Test genetici: fondamenti e utilizzo
I test genetici sono strumenti cruciali nei laboratori di genetica medica. Questi testi consentono infatti d'esaminare le sequenze di DNA, determinare variazioni e identificare anche mutazioni, fornendo così informaizoni vitali per la diagnosi e trattamento delle patologie ereditarie. 
## Sequenziamento del DNA: metodologie ed applicazioni
Il sequenziamento del DNA è un processo fondamentale che rileva anche l'ordine dei nucleotidi in sequenza. Questo metodo, che può essere di priam, seconda o anche terza generazione, ci consente di identificare mutazioni e comprendere la base geentica di varie condizioni patologiche. 
### Definizione e scopi dei test genetici
I test genetici comprendono anche analisi di DNA, RNA, cromosomi e successive proteine per identificare anche genotipi e mutazioni associate a condizioni ereditarie. Questi test sono utilizzati anche nei programmi di screening prenatale, neonatale e nelle famiglie a rischio per valutazione del rischio e successiva pianifidazione del trattamento. 
### Implicazioni e aspetti etici dei test genetici
I test genetici differiscono da altri test medici per la loro capacità di diagnosticare e predire anche patologie genetiche. Tuttavia, implicano anche considerazioni etiche e psicologiche significative, richiedendo anche un supporto specialistico per il paziente e la famiglia durante tutto il processo, dalla consulenza pre-test alla gestione post-test delle informazioni genetiche rilevanti. 
### Implicazioni psicologiche dei risultati genetici
La consapevolezza di essere portatori di una malattia ereditaria, anche se non manifestata, può pesare notevolmente sulla coscienza delle persone. E' quindi essenziale fornire un sostegno psicologico adeguato, perchè ciò consente anche di valutare i soggetti asintomatici, cioè coloro che potrebbero essere predisposti geneticamente a una malattia, ma non ne mostrano ancora i sintomi. 
#### Gestione dei risultati genetici e considerazioni etiche
La gestione die test genetici può essere complessa, soprattutto quando si tratta di malattie per le quali non esiste terapia disponibile. Le decisione riguarda alla divulgazione dei risultati e all'adesione ai test dipendono dalla natura delle malattia e dalle preferenze del soggetto. Tuttavia, i test genetici possono essere fondamnetali per avviare anche protocolli terapetuici specifici, come anche nel caso di alcuni tumori. 
#### Specificità e sensibilità dei test genici
La validità di un test genetico è determinata dalla sua specificità e sensibilità. La specifciità del test indica anche la percentuale di campioni correttamente identificati come negativi per la mutazione cercata, aiutando anche a valutare i falsi positivi. La sensibilità, invece, indica la percentuale di campioni positivi per la mutazione su una popolazione di individui affetti, valutando così i falsi negativi. Un test genetico è considerato "accurato" quando ha alta specificità e sensibilità, riducendo allora al minimo gli errori tecnici. 
#### Scopo e metodologia dei test genetici
I test genetici vengono eseguiti per diversi motivi:
- Confermare sospetti di malattie ereditarie
- Classificare malattie in base alla loro caratterisithce cliniche
- Migliorare la consulenza genetica 
- Stabilire piani terapuetici
Questo approccioè supportato da studi scientifici recenti che valutano anche l'accuratezza dei test, tenendo conto anche di parametri come la sensibilità e specificità. 
### Esempio di studio sulla sclerosi adenotrofica
Esempio concetro è rappresentato da uno studio del 2023 condotto su pazienti affetti da scleoris adenotrofica. L'analisi di trascrittomica su fibroblasti ha quindi permesso di discriminare fra pazienti e controlli, ottenendo anche risultati che indicavano alterazione genetica con elevata precisione
#### Valutazione dell'accuratezza del test genetico
L'accuratezza del test viene valutata considerando veri positiv, veri negativi, falsi positivi e falsi negativi. Questi parametri vengono allora analizzati mediante una formula matematica che tiene conto proprio della snesibilità e della specificità del test, fornendo così una valutazione precisa della sua validità
#### Importanza della consulenza genetica
Ogni processo di test genetico è accompagnato da un programma di consulenza, che cmoprende sia una fase pre-test che post-test. La consulenza pre-test fornisce anche informazioni sul test stesso e sul suo significato, mentre la consulenza post-test interpreta il risultati ottenuti e fornisce quindi indicazioni sulle implicazioni genetiche e terapuetiche. Questo processo include la costruzione di un albero genealogico dettagliato per valutare anche rischio ereditario e pianificare allora le azioni rpeventive necessarie. 
#### Consenso informato e regolamentazione etica
Prima di procedere con un test genetico, è fondamentale ottenere nache consenso informato del apziente. Questo documento fornisce informazioni dettagliate sul tipo di test, rischi e vantaggi associati, nonchè la possibilità di ricerca futura sul DNA del paziente. Tuttavia, tutte queste procedure sono strettamente regolate da comitati etici regionali, che valutando così la fattivilità etica dei progetti di ricerca e garantiscono anche il rispetto della privacy del paziente.
#### Diagnosi genetica: approcci indiretti e diretti
La diagnosi genetica può essere ottenuta tramite anche approcci diretti e indiretti. Nel caso di approccio indiretto, come l'analisi di linkage, si identificano regioni cromosomiche associate anche a una malattia senza ancora identificare il gene specifico. al contrario, l'approccio diretto coinvolge la conoscenza dle gene e delle mutazioni specifiche ad esso associate, consentendo anche una diagnosi più precisa. 
#### Estrazione del DNA e metodi di analisi
Per condurre un'analisi genetica, è necessario estrarre il DNA da varie fonti biologiche, come snague, capelli o anche tessuti. 
Esistono anche diversi metodi di estrazioni del DNA, da quelli manuali a quelli automatizzati, che consentono una manipolazione sicura ed efficiente del mateirale genetico. Questi avanzamenti tecnologici hanno reso il processo di diagnosi genetica più accessibile e preciso. 
#### Estrazione e valutazione del DNA
Durante l'estrazione del DNA, una piccola aliquota di sangue, solitamente circa 200 microlitri, viene utilizzata anche per ottenere il materiale genetico. La scelta del metodo di estrazione dipedne dall'applicazione specifica, con l'obiettivo di ottimizzare i processi e ridurre anche la variabiltià dell'operatore. I metodi automatizzati, sebbene efficienti, possono talvolta presentare limitazioni nella reazione. 
#### Valutazione della quantità e qualità del DNA
Dopo l'estrazione, il DNA viene valutato sia per quantità che per qualità. Sistemi automatizzati come il nanodrop consentono anche di misurare la concentrazione e la purezza del DNA mediante spettrofotometria. La curva di assorbimento a 260-280 nanometri fornisce anche informazioni sulla concentrazione e sulal qualità del DNA, identificando allora eventuali contaminazione durante l'estrazione. 
#### Metodi di valutazione avanzati
Oltre al nanodrop, esistono anche metodi più sensibili per valutare la qualità del DNA, come il qubit e il Bionana Analyer. Il qubit utilizza la fluorescenza per quantificare il DNA a doppia elica, fornendo allora una valutazione più accurata della quantità di materaile genetico utile. Il Bionana analyzer, basato sulla nanotecnolgoia, analizza quindi il DNA attraverso una serie di picchi che indicano sia quantità, che qualità del materiale. 
#### Controllo di qualità e purezza del DNA
Durante la valutazione del DNA, viene considerato anche il rapporto di assorbanza (O.D.) a 260-280, che indica anche purezza del DNA. Un valore ottimale si attesta intorno a 1.7-1.9 per il DNA, mentre per l'RNA è necessario un rapporto più alto. Il rapporto di 260-230 per l'RNA indica eventuali contaminazioni da fenoli o altri reagenti utilizzati quindi durante l'estrazione. Questi parametir sono essenziali epr garantire la qualità e l'affidabilità dei dati ottenuti durante naalisi genetica. 
### Elettroforesi del DNA e preparazione del Gel
In laboratorio, soprattutto in biologia molecolare e genetica medica, l'elettroforesi del DNA è un'importante tecnica di analisi. Si basa su utilizzo di agarosio, polimero lineare ottenuto da alghe marine, per creare quindi un gel di separazione. La cocnentrazione di agarosio determina la densità del gel e quindi la dimensione dei frammenti di DNA che possono essere separati. 
### Creazione del Gel di agarosio
Per preparare il gel di agaroiso, si mischia la polverina di agarosio con un apposito tampone e si crea così una soluzione. La concentrazione del gel può inoltre variare, ad esempio 2% o 0.8%, a seconda delle dimensioni dei frammenti di DNA da separare. Una volta preparata la soluzione di agarosio, essa viene riscaldata e versata in una vaschetta apposita. 
### Elettroforesi e separazione del DNA
Dopo il raffreddamento e la solidificazione del gel, si crea anche una serie di pozzetti utilizzando un pettine. 
Questi pozzetti servono allora per caricare il DNA da analizzare. Durante elettroforesi, una differenza di ptoenziale fra gli elettrodi induce anche movimento del DNA attraverso il gel. I frammenti più piccoli si muovono più velocemente e raggiungno anche il polo positivo prima dei frammenti più grandi. 
#### Creazione di mini gel e caricamento del DNA
La preparazione di un mini egl coinvolge anche il caricamento della soluzione di agarosio nella vaschetta, la creazione dei pozzetti e la polimerizzazione del gel. Una volta solidificato, il pettine viene invece rimosso, lasciando allora i pozzetti pronti per il caricamento del DNA. Questo viene inserito allora nei pozzetti e successivamente sottoposto ad elettroforesi. 
L'elettroforesi del DNA è una tecnica fondamentale per separare e analizzare frammenti di DNA. La preparazione accurata del gel di agarosio e il caricamento corretto del DNA sono cruciali per ottenere risultati affidabili. Questo processo consente agli scienziati di studiare la struttura e le caratteristiche del DNA per una vasta gamma di applicazioni in ambito di ricerca e diagnostico.
#### Preparazione e caricamento del DNA per l'elettroforesi
Dopo la preparazione del gel di agarosio, il DNA viene caricato nei pozzetti utilizzando al Gilson insieme a un colorante, come il blu di bromofenolo, ed eventualmente glicerolo per aumentarne la densità. Il colorante permette anche di monitorare la migrazione del DNA durante elettroforesi, mentre il glicerolo aiuta a far precipitare il campione nel fondo del pozzetto. 
#### Elettroforesi e visualizzazione del DNA
Una volta caricato il DNA, la cameretta viene collegata a un generatore di corrente per avviare l'elettroforesi. Durante la corsa, la velocità del DNA dipende dalle sue dimensioni, dalla concentrazione del gel e dal voltaggio applicato. Dopo un certo periodo, il gel viene arrestato e le bande di DNA vengono visualizzate utilizzando un transilluminatore con raggi ultravioletti, che evidenzia la fluorescenza causata dall'etidio bromuro, un intercalante fluorescente delle basi del DNA.
L'elettroforesi del DNA è una tecnica essenziale per separare e analizzare frammenti di DNA in base alle loro dimensioni. La preparazione accurata dei campioni e la corretta esecuzione dell'elettroforesi sono fondamentali per ottenere risultati affidabili. L'uso di coloranti e intercalanti fluorescenti facilita la visualizzazione e l'interpretazione dei dati ottenuti dall'analisi elettroforetica del DNA.
#### Tipi di gel di Agarosio e utilizzo degli enzimi di restrizione. 
Il gel di agarosio può essere di tipo analitico o preparativo, a seconda comunqeu dell'uso previsto. Un gel analitico è utilizzato per l'analisi diretta dei frammenti di DNA, ad esempio durante la digestione con enzimi di restrizione. Questo tipo di gel fornisce anche informazioni sulla distribuzione e sulla lunghezza dei frammenti di DNA. 
D'altro canto, un gel preparativo è utilzizato quando è necessario isolare specifici frammenti di DNA per ulteriore analisi, come sequenziamento. In questo caso, i frammenti di interesse vengono tagliati e isolati dal gel per analisi successiva. 
#### Enzimi di restrizione e riconoscimento delle sequenze specifiche
Gli enzimi di restrizione, o endonucleasi, sono utilizzati anche per tagliare il DNA in sequenze speicifhce. Questi enzimi possono creare anche estramità coesive o piatte a seconda della sequenza riconosciuta e del punto di taglio del DNA. Le estremità coesive sono spesso utilizzate nelle tecniche di ingegneria genetica perchè consentono anche inserimento di altre sequenze. 
#### Nomenclatura e specificità degli enzimi di restrizione
Gli enzimi di restrizione sono nominati in base all'organismo di origine e alla sequenza di riconoscimento specifica. Ad esempio, ECO-RI deriva da Escherichia coli, ceppo R e indica anche la prima endonucleasi scoperta in questo ceppo. Ogni enzima ha una sequenza di riconoscimento specifica che determina il punto di taglio del DNA
#### Analisi dei frammenti di restrizione e polimorfismi della lunghezza dei frammenti. 
Le tecniche basate sugli enzimi di restrizioen, come analisi dei polimorfismi della lunghezza dei frammenti di restrizione (RFLP), consentono di identificare anche variazioni nella sequenza di DNA in base a lunghezza dei frammenti ottenuti dopo la digestione con gli enzimi di restrizione. 
Questo metodo è inoltre utilzizato per individuare mutazioni o polimorfismi che influenzano la sequenza di riconsocimetnod egli enzimi di restrizione. 
### Genetipizzazione tramite Southern blotting o PCR
La genetipizzazione può essere effettuata utilizzando anche il metodo del Souther Blotting o la PCR. Entrambi i metodi portano comunque alla stessa conclusione, ma spesso la loro scelta dipende dall'obiettivo specifico dell'analisi o dalla disponibilità di uno dei due metodi. 
In entrambi i casi, sia che si utilizzi Souther Blotting, sia che si utilizzi la PCR, il DNA ottenutodall'estrazione viene anche trattato con un enzima di restrizione per frammentarlo. Questi frammenti di DNA vengono poi separati su un gel elettroforeti e trasferiti su un filtro di microcellulosa per analisi successiva. 
#### Principio di Souther Blotting
Il Souther Blotting è una tecnica più tradizionale che richiede anche una quantità significativa di DNA. Dopo l'elettroforesi del DNA genomico su un gel, il DNA viene anche trasferito su un filtro di microcellulosa. Successivamente, il filtro viene ibridato con una sonda di DNA radioattiva o fluorescente, che si lega specificamente a sequenze complementari nel DNA. Questo permette anche di visualizzare la posizione delle sequenze di interesse nel gel. 
#### Utilizzo di sonde per analisi dei frammenti di DNA
Le sonde di DNA sono frammenti di DNA noti che vengono utilizzati per dentificare specifiche sequenze di interesse nel campione. Queste sonde possono essere marcate radioattivamente o con coloranti fluorescenti per permettere la loro rilevazione dopo ibridazione con DNA su filtro di microcellulosa
#### Blotting per le proteine e possibilità di rivelazione
Oltre al southern blotting per il DNA, esiste anche il blotting per le proteine, che consente quindi di rilevare la presenza e la quantità di proteine specifiche anche in un campione. 
Dopo blotting, sia per DNA che per proteine, è possibile effettuare comunque una rivelazione mediante utilizzo di sondaggi specifici per visualizzare i risultati dell'analisi. 
In conclusione, il Southern Blotting è una tecnica consolidata che richiede un'analisi dettagliata e una quantità significativa di DNA, mentre la PCR è più rapida e sensibile, ma può essere influenzata dalla presenza di inibitori nel campione. La scelta tra i due metodi dipende dall'obiettivo dell'analisi e dalle risorse disponibili nel laboratorio.
### Utilizzo del Souther Blotting in genetica molecolare
Il southern blotting è una tecnica comunemente utilizzata in genetica molecolare, specialmente quando si affrontano dimensioni elevate, come nel caso delle espansioni nei dati non codificanti, come ad esempio nella malattia di Friedreich. Queste espansioni possono consistere anche in migliaia di varie basi, e il souther blotting è una tecnica che consente di rivelare queste espansioni attraverso l'uso di sonde specifiche che coprono quindi le porzioni del DNA genomico. 
#### PCR (Reazione a catena della polimerasi)
La PCR è un'altra tecnica utilizzata per amplificazione dei segmenti specifici di DNA. 
Questo metodo consente anche di ottenere grandi quantità di un tratto specifico di DNA in vitro, che può poi essere analizzato. Nella PCR, il DNA estratto viene amplificato utilizzando dei primers specifici e un'enzima termostabile chiamato "Taq polimerasi". 
LA reazione avviene attraverso tre step fondamentali:
- Denaturazione
- Annealing dei primers
- Elongation
Tutto questo porta anche a polimerizzazione del tratto di DNA di interesse. 
#### Utilizzo dei primers e analisi dei frammenti di DNA
I primers sono sequenze di DNA complementari al segmento di DNA di interesse e vengono anche utilizzati per inizialre il processo di amplificazione durante la PCR. L'analisi dei frammenti di DNA amplificati può essere seguita utilizzando dei software specializzati che aiutano a progettare i primers più adatti per l'amplificazione di specifiche sequenze di DNA. 
#### Limitazioni e curve di amplificazione
La PCR ha anche delle limitazioni, come la disponibilità di reagenti e stabilità dell'enzima Taq polimerasi, che può quindi degradarsi con l'aumentare della temperatura. La reazione di amplificazione della PCR segue anche una curva esponenziale fino a quando i reagenti sono presenti in quantità sufficiente, dopodichè raggiunge un plateau a causa dell'esaurimento die reagenti e della degradazione dell'enzima. 
In conclusione, il Souther Blotting e la PCR sono due tecniche fondamnetali in genetica molecolare che consentono anche di analizzare e amplificare specifici segmenti di DNA ai fini diagnostici e di ricerca. 
La scelta di queste tecniche dipende dalle dimensioni del segmento di DNA di interesse e dagli obiettivi dell'analisi. 
#### Applicazioni del souther blotting e della PCR in genetica molecolare
Il Souther blotting e la PCR (reazione a catena della polimerasi) sono due tecniche fondamentali utilizzate in genetica molecolare con ampie applicazioni della genetica forense, medica, e nell'ingegneria molecolare. Esse permettono anche di analizzare e amplificare specifici segmenti di DNA per una vasta gamma di analisi. 
#### Diagnosi molecolare: anemia falciforme come esempio
Prendiamo ad esempio la diagnosi molecolare dell'anemia falciforme. Questa condizione è causata da un cambaimento amminoacidico che prota a globuli rossi a assumere una forma a falce. Entrambe le tecniche, il Souther blotting e la PCR, possono essere impiegate per l'analisi, in particolare attraverso l'uso del DRFLP (Digestion-Restriction Fragment Length Polymorphism)
#### Procedura di analisi
Nel contesto di un'indagine diagnostica, vengono confrontati anche campioni di DNA normali con controlli positivi e negativi. Questo viene fatto anche per assicurare l'affidabilità dell'analisi e rivelare eventuali errori tecnici. Tre estrazioni di DNA vengono eseguite e i campioni vengono fatti correre su un gel, seguito poi da esposizione al Souther Blotting. Il DNA viene quindi trasferito dal gel a un filtro di nitrocellulosa, e viene utilizzata una sonda specifica per rivelare la presenza o l'assenza della mutazione. 
#### Utilizzo delle sonde
Le sonde sono tratti di DNA noti e marcanti utilizzati per seguire anche specifici segmenti durante l'analisi. Ad esempio, una sonda può essere progettata per essere complementare a una parte del DNA che è presente in entrambi gli alleli SNP1 e SNP2. 
Durante il processo un enzima di restrizione, come l'EcoRNA, riconosce un sito polimorfico e taglia quindi il DNA in una posizione specifica. Il risultato è la generazione di frammenti di diverse lunghezze, che possono essere rivelati ed analizzati. 
#### Interpretazione dei risultati
L'interpretazione dei risultati avviene confrontando i frammenti ottenuti con un amrcatore noto. Ad esempio, la presenza di un frammento di 3KB indica una doppia dose dell'allele in entrambi gli alleli, mentre un frammento di 5KB indica un omozigote in cui il sito polimorfico non è stato riconosciuto. 
La rpesenza di entrambi i frammenti indica un eterozigote. 
In conclusione, il Souther blotting e la PCR sono struamenti potenti per l'analisi molecolare del DNA, offrendo così una rapida e affidabile valutazione di variazioni genetiche rilevanti per una vasta gamma di applicazioni. 
### Applicazione della PCR nella diagnosi molecolare dell'anemia falciforme
La PCR (Reazione a catena della polimerasi) offre un'alternativa più rapida e diretta rispetto al Southern Blotting per l'analisi molecolare dell'anemia falciforme. 
In questo contesto, l'anemia falcifore è causata da una specifica mutazione che porta anche a sostituzione di un acido glutammico con una TA nell'emoglobina, porducendo anche emoglobina S, responsabile quindi della malattia. 
#### Procedura di amplificazione PCR
Per identificare questa mutazione, si amplifica un tratto specifico di DNA noto per contenere anche la sequenza in cui si verifica la sostituzione. Utilizzando allora dei primer specifici, che si legano ai lati del tratto d'interesse, e un enzima come la MST, il tratto di DNA viene amplificato. Successivamente, il prodotto di ampklificazione viene sottoposto a una digestione con un enzima di restrizione, come il MST2, che riconosce e talgia il DNA in una posizione specifica. 
#### Interpretazione dei risultati
L'analisi dei frammenti di restrizione ottenuti dal prodotto di amplificazione fornisce anche informazioni cruciali sulla presenza o assenza della mutazione. Se l'enzima di restrizione riconosce anche il sito della sequenza noramle (equal type), verranno prodotti due frammenti di dimensioni specifiche. Al contrario, se il sito è mutato, l'enzima non riconoscerà anche la sequenza e produrrà un unico frammento
#### Identificazione dei genotipi
Attraverso la RFLP (restriction fragment length polymorphism) analysis, è possibile distinguere fra eterozigoti ed omozigoti per la mutazione. Gli eterozigoti mostreranno anche tnrambi i pattern di frammenti, mentre gli omozigoti avranno solo un pattern specifico. 
Questa analisid ei frammenti di restrizione consente di determinare chi è portatore della mutazione e di fornire informaizoni crucilai per la diagnosi di malattie genetiche come la fibrosi citstica. 
In conclusione, la PCR seguita dalla RFLP analysis, è un metodo efficace per la diagnosi molecolare di malattie genetiche, consentendo allora una rapida e precisa identificazione di mutazioni specifiche. 
### Analisi dei polimorfismi del DNA mediante E-VNTR e DNA fingerprinting
#### Concetto di E-VNTR e DNA fingerprinting
L'E-VNTR (Variable Number of Tandem Repeats) è una tecnica utilizzata per individuare anche polimorfismi del DNA, principalmente tramite la ripetizione di microsatelliti. A differenza però dell'RFLP (Restriction Fragment Length Polymorphism), che si basa su variazioni nella lunghezza dei frammenti di DNA dopo la digestione enzimatica, l'E-VNTR si concentra anche su variazione del numero di ripetizioni di sequenze nucleotidiche specifiche
#### Applicazioni in genetica forense e paternità
L'analisi dei frammenti ottenuti dall'E-VNTR è fondamentale anche nel DNA fingerprinting, tecnica anche utilizzata principalmente in genetica forense e nell'analisi della paternità. Questa tecnica si basa sulla diversità dei polimorfismi del dNA fra gli individui, che si manifestano come diversi pattern di bande sui gel elettroforetici. 
#### Procedure di analisi
Per eseguire un'analisi di esclusione o inclusione di paternità, si estrae il DNA dai campioni biologici dei presunti genitori e del figlio. Successivamente, il DNA viene sottoposto a PCR per amplificare regioni contenenti sequenze E-VNTR specifiche. I prodotti di amplificazione vengono quindi separati e visualizzati su gel elettroforetico.
#### Interpretazione dei risultati
L'interpretazione dei risultati si basa su comparazione dei pattern di bande fra figlio e presunti genitori. Se il figlio ha ereditato una banda da entrambi i genitori per ogni loco, si conferma la paternità. Al contrario, se il figlio ha una banda che non corrisponde a nessuno dei genitori, si esclude la paternità del presunto padre. 
#### Approccio moderno: G-scan
Sebbene in passato l'analisi fosse condotta manutalmente attraverso autoradiografie, oggi viene utilizzato un approccio automatizzato noto come "G-scan". Questo software analizza anche i picchi ottenuti dalla spettrometria di massa durnate elettroforesi capillare, semplificando e velocizzando così il processo di interpretazione dei risultati. 
In conclusione, l'E-VNTR e il DNA fingerprinting sono strumenti cruciali in genetica forense e nell'analisi della paternità, consentendo di determinare l'identità genetica e la relazione tra gli individui con precisione e affidabilità.
## Analisi dei microsatelliti e identificazione del sesso tramite amerogenina
### Introduzione all'analisi dei microsatelliti
L'analisi dei microsatelliti è una tecnica utilizzata per individuare polimorfismi del DNA, basati anche sulla variazione nella lunghezza delle riptezioni di sequenze nucleotidiche specifiche. Questa variazione è caratterizzata da un'elevata variabilità fra gli individui e viene allora utilizzata per creare profili genetici unici.
### Identificazione del DNA tramite microsatelliti
Durante l'analisi dei microsatelliti tramite G-scan, i picchi corrispondenti ai diversi alleli vengono evidenziati con colori diversi. Questi picchi rappresnetano anche frammenti di DNA di lunghezza variabile, che possono essere diversi per ogni individuo. Utilizzando allora marcatori specifici, coem DS5-818 e DS7, è possibile stabilire anche un profilo genetico univoco
#### Identificazione del sesso tramite Amerogenina
Il gene Amerogenina è utilizzato per distinguere il sesso dell'individuo durante l'analisi genetica. Questo gene contiene una specifica regione che differisce tra i cromosomi sessuali X e Y. Nelle femmine (XX), viene rilevato un singolo picco, mentre nei maschi (XY), vengono rilevati due picchi. Questa differenza consente di identificare il sesso dell'individuo con precisione.
#### Interpreting dei risultati
Durante l'analisi dei microsatelliti, un individuo può mostrare omozigosi (un solo picco) o eterozigosi (due picchi) per un determinato locus. La presenza di più picchi indica la presenza di varianti alleliche per quel locus. L'interpretazione dei risultati si basa sulla comparazione dei picchi ottenuti con i marcatori di riferimento e sulla determinazione del sesso tramite Amerogenina.
In conclusione, l'analisi dei microsatelliti e l'identificazione del sesso tramite Amerogenina sono tecniche fondamentali in genetica forense e nell'analisi della parentela. Queste metodologie forniscono informazioni preziose per determinare l'identità genetica e il sesso degli individui con alta precisione.