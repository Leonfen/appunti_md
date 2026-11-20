## Introduzione alla risonanza magnetica

La lezione è dedicata alla **risonanza magnetica (RM)**, in particolare agli aspetti legati alla fisica della tecnica e al funzionamento dell'apparecchio.

A differenza della radiografia e della tomografia computerizzata (TC), la RM **non utilizza radiazioni ionizzanti**: si basa sulla presenza di un **campo magnetico** e sull'invio di **onde radio**, che sono pur sempre radiazioni elettromagnetiche ma non hanno un'azione ionizzante. Il concetto fondamentale è che la RM è una tecnica innocua, che può essere ripetuta e che non causa nel corpo umano alterazioni o effetti significativi di tipo ionizzante.

## Principio fisico

### I protoni di idrogeno come sorgente del segnale

Il corpo umano è composto prevalentemente da acqua, e l'acqua è costituita da atomi di idrogeno: la RM sfrutta la presenza di questi atomi, che compongono i nostri tessuti.

L'**atomo di idrogeno** possiede un unico protone che ruota nello spazio e, ruotando, genera un piccolo campo elettrico e di conseguenza un **mini campo magnetico**[^1]. Questo campo magnetico può essere descritto come un **vettore**, dotato quindi di una direzionalità: ogni protone si comporta come una piccola calamita orientata nello spazio.

In condizioni normali, cioè fuori dal campo magnetico dell'apparecchio, i protoni sono sparsi in modo casuale all'interno dei tessuti e i loro campi magnetici sono disordinati, privi di un orientamento comune.

### Magnetizzazione

Quando il soggetto entra in un campo magnetico si verifica il fenomeno della **magnetizzazione**. Questa è la prima fase dell'esame: il paziente entra nella sala del magnete, viene fatto accomodare sul lettino, steso, e con un pulsante viene inserito all'interno dell'apparecchiatura, costituita principalmente da un grande magnete. Tutti i protoni del soggetto si allineano sul campo magnetico generato dall'apparecchio.

Il campo magnetico, generato dal magnete, si distribuisce sui tre piani dello spazio e tutti i protoni si orientano lungo l'asse principale, che nello schema è l'**asse Z**.

> [!important] Il campo magnetico è sempre acceso Quando un apparecchio di RM viene installato, il campo magnetico viene "tirato su", cioè creato, e da quel momento resta sempre presente, tutto il giorno, senza mai essere spento. L'accensione o lo spegnimento della macchina riguarda solo il software e il resto delle apparecchiature, come il lettino; il campo magnetico è sempre presente.

Il soggetto che entra nel magnete si magnetizza, cioè va incontro all'orientamento dei suoi protoni, ma naturalmente non avverte nessuna variazione o sensazione. I protoni si orientano lungo l'asse principale, principalmente in senso orario verso questa direzionalità, mentre un numero minore di protoni si orienta in senso antiorario.

Per fare un esempio: in assenza di campo magnetico i protoni all'interno dei tessuti sono orientati in tutte le direzioni; nel momento in cui si arriva al campo magnetico vengono orientati lungo l'asse principale, in senso orario oppure antiorario. Il protone orientato sull'asse principale continua comunque a ruotare, perché essendoci il protone e l'elettrone intorno c'è sempre questa rotazione, ma ora è orientata verso l'asse principale.

### Le fasi dell'esame

⭐ Da ricordare: le fasi del fenomeno di risonanza magnetica sono, nell'ordine:

1. magnetizzazione;
2. precessione;
3. risonanza;
4. eccitazione e rilassamento;
5. ricezione del segnale.

### Impulso di radiofrequenza ed eccitazione

All'interno dell'apparecchio è presente una sorta di **antenna** (la **bobina**) che viene posizionata sull'organo che si studia, nel nostro caso il cervello. È un'antenna radio che invia **impulsi di radiofrequenza**, cioè onde radio.

Le onde radio appartengono alle onde elettromagnetiche, quindi sono onde capaci di avere una propria energia. Le onde elettromagnetiche sono di molti tipi: vanno dalle onde radio alle onde del forno a microonde, ai raggi solari, ai raggi X, e rappresentano una vasta gamma di onde caratterizzate da due parametri fondamentali, la **lunghezza d'onda** e di conseguenza la loro carica, la loro forza, la loro **energia**.

Le onde radio hanno una lunghezza d'onda elevata, tanto che vengono trasmesse con le antenne e noi ascoltiamo radio, televisione e così via; hanno quindi una bassa energia, e questo fa sì che non siano nocive per il corpo umano e per i tessuti. Hanno però una loro energia: quando viene inviata con la bobina, l'onda radio entra nel corpo e va a contatto con i protoni, che sono tutti regolarmente allineati.

> [!info] Analogia del bowling Si può immaginare il gioco del bowling: l'onda radio è la palla che viene lanciata contro i birilli, e i birilli sono i protoni. Cediamo energia ai protoni tramite l'onda radio, come lanciando la palla contro i birilli: è come dare un urto ai protoni, e l'urto è dato da questa energia. I birilli cadono e si spargono nello spazio circostante: allo stesso modo i protoni ricevono l'impulso e cambiano di conseguenza la loro posizione iniziale.

Nella figura, la bobina circonda ad esempio la testa ed emette l'onda radio; questa colpisce il protone, che cambia traiettoria. Poiché il protone ha già una sua forza, è come quando si spinge un'altalena: la spinta viene data nel momento in cui è più efficace. Il protone, che già ruota per se stesso, riceve un ulteriore impatto e passa da uno stato relativamente stazionario a uno **stato di eccitazione**.

### Risonanza, rilassamento e ricezione del segnale

Quando l'onda radio si ferma, il protone risuona nello spazio circostante: tutti i protoni che hanno ricevuto energia risuonano e cedono a loro volta energia al tessuto circostante. In sintesi, si stimola il protone facendolo passare da uno stato stazionario a uno stato eccitato; si toglie l'impulso dell'onda radio e a poco a poco il protone torna allo stato preesistente, liberando la sua energia e ritornando allo stato stazionario. Nella figura il protone che ruota riceve energia e, quando questa cede, ritorna lentamente allo stato preesistente, tornando orientato come prima nel campo magnetico principale. Dallo stato eccitato i protoni passano quindi allo stato di **rilassamento**.

Questo stato di rilassamento comporta la **liberazione di energia**, che viene captata di nuovo dalla bobina e dall'apparecchio e, attraverso il software, viene trasformata in un'immagine. L'energia raccolta viene trasformata mediante un modello matematico, un algoritmo, con la cosiddetta **trasformazione di Fourier**, in caratteristiche dei tessuti e in **voxel** con caratteristiche della scala di grigi. Dalla liberazione dell'energia arriva dunque il segnale all'interno dell'apparecchio e, di conseguenza, la ricostruzione delle immagini.

A seconda di come viene dato l'impulso e del tempo che il protone impiega a tornare allo stato preesistente si ottengono caratteristiche, e quindi immagini, diverse:

- se il protone torna allo stato preesistente sul piano longitudinale si ha un rilassamento longitudinale, cioè il **T1**;
- se torna sul piano trasversale si ha un rilassamento trasversale, cioè il **T2**;
- esiste inoltre il tempo di rilassamento **T2 star** (T2*), che informa sulle caratteristiche del tessuto.

Questi tempi, espressi in millisecondi, danno informazioni su come è organizzato il tessuto nel quale è posizionato il protone studiato.

## Il rilassamento T1

Il **T1** è il rilassamento longitudinale: è il tempo che il protone impiega a passare dallo stato eccitato allo stato di rilassamento sul piano longitudinale. Dopo l'impulso, la magnetizzazione longitudinale è abbattuta; a poco a poco l'orientamento sul piano longitudinale aumenta, fino al recupero della posizione finale, cioè il ritorno del protone alla condizione preesistente orientata lungo l'asse principale. Quando viene superato il **63%** di questo orientamento si ha il segnale. Il segnale varia a seconda delle caratteristiche del tessuto: ogni tessuto ha un tempo longitudinale, un T1, diverso.

- Il **tessuto adiposo** (il grasso) impiega poco a tornare allo stato preesistente: ha un T1 più breve, circa **300 millisecondi**. Nell'immagine questo si traduce in un segnale bianco, **iperintenso**.
- I **liquidi**, come il liquor, impiegano molto tempo, circa **3000 millisecondi**: il segnale si trasforma in un'intensità **ipointensa** (scura).
- La **sostanza grigia** ha un tempo intermedio, di circa **950 millisecondi**.

Il tessuto, in base alle sue caratteristiche di composizione, impiega più o meno tempo a tornare allo stato preesistente. Nel caso del tessuto adiposo ci mette molto poco perché i protoni sono legati a componenti proteiche e simili, che accelerano il processo. Quando invece i protoni sono più liberi, come nell'acqua, non sono legati a proteine o ad altre componenti (o ce ne sono poche), e il segnale impiega molto tempo e si trasforma in un'immagine scura. Questo crea un'immagine T1 con le sue caratteristiche anatomiche.

> [!info] Differenza rispetto alla TC Con la TC i raggi attraversano il corpo e si ottiene un'immagine di densità: il discorso finisce lì. Con la RM non funziona così: si può caratterizzare meglio il tessuto dal punto di vista biologico, ottenendo maggiori informazioni di tipo anatomico, strutturale, microstrutturale, metabolico e funzionale.

L'esame di RM è composto da una serie di acquisizioni (T1, T2, T2 star e così via) che forniscono la stessa anatomia ma caratteristiche tissutali diverse. Se il tessuto adiposo in T1 è bianco iperintenso, nel T2 deve avere la caratteristica del T2 corrispondente al tessuto adiposo. Ma se questo tessuto adiposo contiene una patologia, non si avranno un T1 e un T2 normali, bensì ad esempio un T1 diverso rispetto al T2.

⭐ Il "gioco" di leggere le immagini di RM consiste nel vedere le varie sequenze e nel caratterizzare il tessuto che si sta osservando.

## Il rilassamento T2

Il T1 è sull'asse longitudinale, il **T2** è sul piano trasversale. Il concetto è lo stesso: si dà sempre l'impulso e si aspetta quanto tempo impiega il protone a tornare, questa volta sul piano trasversale. Il tempo dipende sempre dalle caratteristiche dei tessuti, ma in questo caso si ha il contrario rispetto al T1: il T2 del liquor è più lungo, mentre quello del tessuto adiposo è più breve. L'immagine risulta quindi completamente diversa: il liquor è **bianco** e il tessuto adiposo è **nero** (ipointenso).

Riassumendo il confronto:

|Tessuto|Tempo|Segnale in T1|Segnale in T2|
|---|---|---|---|
|Tessuto adiposo (grasso)|T1 breve (circa 300 ms); T2 breve|Bianco, iperintenso|Scuro, ipointenso|
|Liquor|T1 lungo (circa 3000 ms); T2 lungo|Nero, ipointenso|Bianco, iperintenso|
|Sostanza grigia|T1 intermedio (circa 950 ms)|Grigio intermedio|Intermedio|

⭐ Un liquor normale è **ipointenso in T1** e **bianco iperintenso in T2**.

Se però nel liquor è presente ad esempio del **sangue**, il segnale non sarà quello descritto in condizioni normali (ipointenso in T1 e iperintenso in T2), ma subirà variazioni: il sangue è diverso dal liquido perché contiene proteine, globuli rossi, plasma, e di conseguenza ha una risonanza diversa, con immagini dalle caratteristiche diverse.

## Il segnale T2 star (T2*)

Il segnale **T2 star** è il terzo carattere di segnale. Si sta componendo l'esame di RM secondo le caratteristiche tissutali basate sulla fisica dei tessuti e dei protoni. Il T2 star è diverso dal T1 e dal T2: ha caratteristiche T2, ma si differenzia perché è basato su un altro principio.

### Depositi minerali e suscettività

I tessuti normali contengono acqua, proteine e altre componenti, tra cui i **depositi minerali**. Si pensi all'emoglobina, che contiene ferro, al calcio, al sodio: sono tutti minerali, parte importante dei nostri tessuti perché importanti nei processi di metabolismo e catabolismo. Le membrane cellulari hanno bisogno di sodio e potassio per funzionare bene; il ferro è importante perché lega l'ossigeno che si libera nei tessuti. All'interno dei tessuti ci sono quindi sicuramente depositi minerali.

Non tutte le sostanze presenti nel corpo hanno però la capacità di modificare il campo magnetico. Se si prende un pezzo di ferro e lo si avvicina a una calamita, questa lo attira: il ferro è una sostanza minerale in grado di cambiare il campo magnetico. Un pezzo di plastica, un pezzo di legno, l'acqua non modificano il campo magnetico e non hanno nessun effetto su di esso.

Il principio che descrive questa proprietà si chiama **suscettività**: è la caratteristica di un materiale di essere capace di magnetizzarsi o meno. I materiali si dividono in:

- **diamagnetici**: non hanno alcun effetto sul campo magnetico (legno, acqua, plastica e così via);
- **ferromagnetici**: come il ferro;
- **paramagnetici**: sono un po' magnetici; ne è un esempio il **gadolinio**, il mezzo di contrasto utilizzato in RM, che è una terra rara. Si possono avere effetti paramagnetici, con campi magnetici più piccoli, anche con poco ferro, poco calcio e così via.

La sequenza T2 star studia proprio l'**inomogeneità di un campo magnetico**, cioè quanto minerale è presente all'interno del tessuto e quanto i protoni sono alterati dalla presenza di questo deposito di minerali come calcio, ferro e simili. Le immagini ottenute sono basate sul rilassamento della magnetizzazione trasversale, che è legato alla presenza dei minerali.

Nella figura mostrata, nei nuclei della base è presente molto ferro, e le immagini mostrano principalmente il deposito di ferro. Ciò è importante perché nel sangue c'è ferro, e il ferro può essere presente nell'invecchiamento fisiologico dei tessuti e nelle patologie.

## Riepilogo del processo

Il paziente viene inserito nel campo magnetico, dentro lo scanner. Poiché siamo dei magneti, avendo molti protoni (le molecole di acqua all'interno dei tessuti), tutti i protoni si allineano nella direzione del campo principale.

A questo punto, con l'antenna che circonda l'organo da studiare (una sorta di caschetto se si studia l'encefalo, una sorta di cuscino per la colonna vertebrale, un'altra forma di cuscino per il ginocchio: sono tutte antenne), si invia un'onda radio, cioè un impulso di radiofrequenza, che crea un disallineamento dei protoni. Quando l'impulso dell'onda radio si arresta, i protoni si riallineano secondo il campo principale. Questo riallineamento è il rilassamento, dal quale viene emesso un segnale, cioè una quantità di energia liberata dai protoni. Il segnale viene captato sempre dalla bobina, che lo invia al computer, il quale converte questa energia in un'immagine[^2] con tempi diversi: se il rilassamento è longitudinale sarà un T1, se è trasversale sarà un T2[^3].

## Riconoscere le sequenze: esempi di immagini normali

Ripetiamo le caratteristiche: in un'immagine **T2** il liquor è bianco, **iperintenso**, perché il T2 impiega molto tempo a tornare allo stato preesistente e questo allungamento del tempo risulta in un segnale iperintenso. Al contrario, in un'immagine **T1** il liquor è **ipointenso**, nero. Le sequenze possono essere realizzate su un piano assiale, su un piano coronale o su un piano sagittale.

⭐ Davanti a un'immagine da leggere bisogna capire subito se si tratta di una sequenza T1, T2 o T2 star, perché per interpretarla occorre sapere che cosa si sta vedendo.

### T2 pesata, piano assiale

Immagine dell'encefalo in cui il liquor è iperintenso all'interno del sistema ventricolare e degli spazi liquorali pericerebrali; il tessuto adiposo è più scuro, quindi ipointenso; la corteccia ha un segnale intermedio, come quello ad esempio dei nuclei della base, quindi è un po' meno grigia.

### T1 pesata, piano assiale

Si tratta di cervelli normali in cui il liquor è ipointenso sia all'interno dei ventricoli sia a livello degli spazi pericerebrali; la corteccia è un po' più grigia e il tessuto adiposo un po' più chiaro.

### T1 pesata, piano coronale

In questa immagine, andando davanti, si vedono i bulbi oculari; è presa in coronale anche la regione cervicale, con il processo odontoideo di C2 (la seconda vertebra), che si collega all'atlante, poi C3 e C4, le vertebre cervicali. Si vedono inoltre i lobi temporali, l'ippocampo, il lobo temporale superiore, il lobo frontale, i ventricoli e così via.

### Sequenza FLAIR

La **FLAIR** è l'acronimo di **Fluid Attenuated Inversion Recovery**: è una sequenza T2 pesata alla quale viene inviato un impulso che elimina il liquor. Il segnale dei tessuti è come quello di una T2, ma il liquor viene eliminato e quindi risulta come in una T1. Questo permette di vedere facilmente le lesioni all'interno dei tessuti (alcune immagini verranno mostrate successivamente).

Le sequenze T1 e T2 all'inizio sono sequenze di base; poi esistono molte altre sequenze. Una sequenza molto utile e molto utilizzata, di cui non è stato ancora parlato, verrà trattata più avanti.

**FLAIR, piano sagittale.** Si vedono il midollo, la giunzione con l'encefalo, il ponte, il bulbo, il mesencefalo, il cervelletto, la linea mediana con il corpo calloso; si vede un emisfero, ed è proprio la porzione centrale mediana. Anteriormente si vedono il massiccio facciale con il naso, la lingua con la cavità orale e lo spazio aereo: l'aria è nera, ipointensa. Si riconoscono la piccola ghiandola adenoipofisi, il seno frontale, il seno sfenoidale e i segni del massiccio facciale; si possono contare le vertebre (due, tre, quattro, cinque).

**FLAIR, ancora sagittale.** Il liquor è tendenzialmente scuro sia dentro i ventricoli sia intorno; piccole alterazioni intorno ai ventricoli appaiono invece bianche, iperintense, come se fossero in T2.

**FLAIR, piano assiale.** Il liquor risulta scuro come in T1, ma il tessuto cerebrale ha un grado intermedio: il grasso è più scuro, un po' meno rispetto al T2 ma comunque più scuro rispetto al T1, e la corteccia è più chiara rispetto al T1; quindi il segnale è più simile a quello del T2.

## Campo magnetico e tipi di apparecchio

Le immagini viste finora si riferiscono a un apparecchio con un campo magnetico intermedio, che è però in genere considerato la macchina più utilizzata in ambito ospedaliero: una macchina da **1,5 Tesla**. Il **Tesla** è l'unità di misura del campo magnetico. Dal punto di vista clinico esistono scanner che vanno da **0,2 fino a 3 Tesla**; esistono inoltre apparecchi utilizzati nella ricerca, a **5 o a 7 Tesla**. Alla Dulbecco sono presenti sia apparecchi da 1,5 Tesla sia apparecchi da 3 Tesla.

Non tutti gli apparecchi sono uguali: come esempio, la differenza tra una 500 e una Ferrari. I campi magnetici caratterizzano in modo diverso gli apparecchi.

⭐ Per lo studio del sistema nervoso, quindi per la neuroradiologia, è migliore un campo magnetico elevato, cioè almeno a partire da **1,5 Tesla**.

Con un campo magnetico maggiore si ha necessariamente un aumento del segnale: l'impulso ottenuto dai protoni è maggiore con un apparecchio da 1,5 o da 3 Tesla rispetto ad esempio a uno da 0,5. Questa maggiore intensità del campo dà una migliore **risoluzione spaziale**, che si traduce in immagini in cui si vede meglio, e può portare benefici anche per il **contrasto** delle immagini in T1, in T2 e in T2 star; il beneficio è elevato in particolare nel T2 e nel T2 star.

Oltre alle tecniche convenzionali (quelle che rientrano nella terminologia T1, T2, T2 star) si possono eseguire le cosiddette **tecniche avanzate**: diffusione, suscettività, perfusione, spettroscopia, risonanza magnetica funzionale e così via. L'importante è che cambiando il tipo di sequenza inviata ai tessuti si ottiene una diversa risposta, e quindi una diversa informazione.

Se si ha la possibilità di studiare l'encefalo dal punto di vista 3D, quindi volumetrico, si possono ottenere dall'apparecchio molti segnali: T1, T2, T2 star, tensore di diffusione, perfusione, spettroscopia, ossigenazione, con immagini diverse. Tutte funzionano nello stesso modo.

## I biomarcatori

Le misure ottenute, ad esempio in millisecondi in T1 e in T2, sono parametri di tipo fisico indiretto che danno un'informazione sulle caratteristiche dei tessuti: si tratta di **biomarcatori**, cioè un marcatore, un'informazione, una misura di ciò che è presente in quel tessuto.

> [!info] Definizione I **biomarcatori** sono misure indirette di parametri fisici legati ai tessuti. Non si ha una misura diretta (non si preleva il tessuto per misurare quanto zucchero o quanto calcio contiene): indirettamente, tramite misurazioni temporali come il T1 e il T2 in millisecondi, si ottiene l'informazione fisica contenuta nel tessuto.

Tutto questo fornisce un profilo del tessuto sia dal punto di vista **qualitativo** (tessuto adiposo, sangue, liquido, calcio e così via) sia dal punto di vista **quantitativo**: si può misurare, con un diametro, l'intensità del segnale, il volume del tessuto o della lesione, l'area, e anche le caratteristiche stesse di come è composto, quanto ferro c'è, quanta acqua c'è e così via.

## Vantaggi, svantaggi e controindicazioni

Il vantaggio della RM è una maggiore **sensibilità** e una maggiore **specificità** rispetto alla TC. Lo svantaggio è la durata: l'esame TC dura attualmente pochi secondi, mentre in RM l'acquisizione, nella modalità più breve, dura circa 10 minuti, ma può raggiungere i 20-30 minuti. Questo può essere più difficile nei pazienti che hanno paura, che hanno claustrofobia, che sono poco collaboranti perché malati, perché bambini, perché anziani, con qualche risvolto negativo.

Esistono delle **controindicazioni**, che sono però oggi **relative**:

- **pacemaker**: può essere spento temporaneamente durante l'esame e poi, in presenza del cardiologo, viene riacceso subito dopo la fine dell'esame;
- **materiale metallico presente nel corpo**: la maggior parte del materiale chirurgico è in **titanio**, che non è un metallo magnetico e quindi non risente del campo magnetico; le protesi ortopediche, essendo fissate all'osso tramite viti, non creano problemi all'interno del campo magnetico, non si muovono e non hanno quindi reali controindicazioni.

## Il mezzo di contrasto in risonanza magnetica

Come per la TC, anche per la RM la somministrazione del mezzo di contrasto segue caratteristiche analoghe: viene utilizzato quando c'è un'**alterazione della barriera ematoencefalica**. La barriera ematoencefalica è la struttura che impedisce il passaggio, attraverso i vasi, di sostanze di certe dimensioni: le molecole di grande dimensione rimangono quindi all'interno dei vasi. Se invece c'è un'alterazione della barriera ematoencefalica[^4], il mezzo di contrasto passa. È il caso di:

- lesioni tumorali;
- metastasi;
- processi di tipo infiammatorio o infettivo.

In queste condizioni la barriera è alterata, quindi il mezzo di contrasto passa attraverso la distribuzione vascolare ai tessuti e si riesce a vedere l'immagine potenziata.

Rispetto alla TC, il mezzo di contrasto in RM è un mezzo di contrasto **inerte**: appartiene alla serie chimica delle **terre rare**, è il **gadolinio**, e gli effetti indesiderati sono molto rari.

- **Gravidanza**: è l'unica evenienza da considerare, ma è una controindicazione relativa, nel senso che se c'è bisogno l'esame si può effettuare.
- **Allattamento**: il gadolinio può passare nel latte e dare un sapore sgradevole, causando la cessazione dell'allattamento; se necessario si raccoglie il latte prima dell'esame e poi si aspetta un certo tempo, perché il mezzo di contrasto venga eliminato in modo fisiologico.
- **Effetti collaterali**: molto raramente possono comparire nausea e vomito, sensazione di calore, cefalea transitoria e così via. Convulsioni ed episodi sincopali, in 40 anni di attività lavorativa del professore, non sono mai stati visti.

## Imaging multiparametrico e multidimensionale

Si parla di **imaging multiparametrico e multidimensionale** in RM. È **multiparametrico** perché si acquisiscono parametri diversi (T1, T2, FLAIR): si tratta della stessa sezione, dello stesso livello, dello stesso soggetto. Multiparametrico significa quindi diverse pesature (pesatura T1, pesatura T2) ovvero anche diversi **contrasti**, perché il contrasto è quello che si ottiene tra sostanza bianca, grigia, liquor e così via.

La durata dell'acquisizione è indicativamente di 5 minuti per il T1, 3 minuti per il T2 e 3 minuti per la FLAIR, per un totale di circa **11 minuti** di esame. Gli apparecchi attuali, anche se non tutti, eseguono un'**acquisizione 3D**: in automatico si ottengono i tre piani dello spazio (assiale, coronale e sagittale) senza alcuna elaborazione successiva. Le immagini T1 volumetriche mostrate hanno una risoluzione spaziale elevata[^5], e con esse si riconoscono sistema ventricolare, spazi liquorali (in T1 il liquor è nero, ipointenso) e corpo calloso, con una panoramica completa.

⭐ Il **T1** è in generale una sequenza molto **anatomica**: fornisce informazioni anatomiche molto significative; se si cercano strutture anatomiche, la sequenza T1 è quella da guardare.

Durante l'esame si acquisisce una serie di sequenze di diversa pesatura per costruire una valutazione individuale, un profilo del paziente. Nell'esempio mostrato si hanno un T1 coronale, un gradient echo (quindi un T2 star), un T2, una diffusione, una perfusione, una FLAIR: a poco a poco si aggiungono sequenze diverse.

Rientrano tra le **tecniche convenzionali** sempre il T1, il T2 e la FLAIR; sotto, nell'esempio, si ha un'immagine T2 star detta **gradient echo**. La **DWI** (**diffusion weighted imaging**) viene acquisita e fornisce due immagini contemporaneamente: la DWI stessa e la mappa ADC.

### Angio-RM

È possibile studiare i vasi con l'**angio-RM**, in modo simile all'angio-TC, ma il principio è diverso. Nell'angio-TC si somministra un mezzo di contrasto e si acquisisce immediatamente, quando il contrasto passa all'interno dei vasi. Nell'angio-RM non si deve somministrare nessun mezzo di contrasto[^6]: la macchina studia la **velocità dei protoni** che passano all'interno dei vasi ed elimina tutto ciò che è intorno, cioè tutti i protoni che non si muovono. È un concetto nuovo.

## La sequenza T1: anatomia, morfologia e trofismo

Il T1 è una sequenza che offre una elevata caratterizzazione anatomica: permette di studiare e osservare bene com'è fatto il sistema ventricolare, com'è fatto l'insieme dei solchi, il **trofismo**, quindi se si ha di fronte un tessuto che sta andando incontro a invecchiamento fisiologico o patologico (come le demenze e così via). È dotata di un elevato contrasto tra sostanza bianca, grigia e liquor.

### Agenesia del corpo calloso e atrofia sottotentoriale

Un'immagine sagittale T1 mostra un corpo calloso normale; un'immagine patologica mostra l'assenza del corpo calloso: si tratta di una malformazione che si chiama **agenesia del corpo calloso**.

In un altro confronto, in un encefalo normale si osservano la porzione iniziale del midollo cervicale, il bulbo, il ponte, il cervelletto, il corpo calloso. Nell'immagine patologica il cervelletto è ridotto di dimensioni e i solchi sono più profondi: è un'atrofia. Il ponte, normalmente tondeggiante e dotato di una convessità, è qui appiattito e praticamente assente: si ha quindi un'**atrofia del ponte e del cervelletto**, un'atrofia **sottotentoriale**.

In questi casi si osserva l'immagine anatomica in T1 e una variazione nella morfologia e nell'anatomia del cervello, cioè una variazione della sua forma, del suo profilo, dei suoi limiti, delle sue caratteristiche anatomiche; non si osserva ancora un cambiamento nelle caratteristiche del tessuto.

### La mielinizzazione nel cervello in sviluppo

Lo stesso accade osservando un cervello nel corso dello sviluppo: a una settimana, a tre mesi, a un anno, a due anni, a dieci anni, il cervello non solo cambia di dimensioni, ma cambia anche un po' di intensità di segnale. Nei primi mesi il cervello non è mielinizzato: la sostanza bianca (assoni, dendriti e così via) non è rivestita in modo sufficiente da **mielina**. La mielina è come il tessuto adiposo: siccome il tessuto adiposo in T1 ha un T1 breve e risulta normalmente bianco, la presenza della mielinizzazione rende la sostanza bianca chiara in T1, mentre nel cervello immaturo è ancora scura.

La mielinizzazione permette di capire se un cervello è maturato in modo fisiologico o se c'è qualche sviluppo patologico, un'alterazione dello sviluppo cerebrale, come ad esempio in alcune malattie di tipo pediatrico[^7]. Questi cambiamenti di aspetto radiologico dal bambino all'adulto possono costituire un problema anche a livello diagnostico per le patologie: bisogna essere consapevoli di osservare un cervello non maturo e non leggerlo come quello di un adulto. Lo si impara con gli atlanti oppure con la pratica clinica: un cervello di un bambino di due anni è fatto in un certo modo.

> [!info] La mielinizzazione È il processo per cui tutti gli assoni e i dendriti si rivestono di mielina: come i fili elettrici che si rivestono di plastica, che altrimenti disperderebbero la loro corrente. La mielina aumenta la **velocità di conduzione** degli assoni, quindi è molto importante.

La mielinizzazione è un **processo ordinato**: inizia nelle porzioni posteriori dell'encefalo e procede anteriormente, cioè comincia a livello occipitale e parietale e poi si porta a livello frontale. Corrisponde alla maturazione del bambino: inizialmente vede luci e colori, poi comincia a muoversi in modo adeguato e poi a camminare. A livello occipitale c'è la corteccia visiva, a livello parietale l'orientamento nello spazio: questa è la prima maturazione che segue la mielinizzazione. Poi si mielinizzano i fasci cortico-spinali, che permettono la mobilità e la capacità di muovere adeguatamente le mani, di mettersi in piedi e così via.

Nel cervello pediatrico bisogna sapere che, se il bambino ha due o tre anni, le caratteristiche del suo cervello in RM sono quelle di un bambino corrispondente e non di un ragazzo ad esempio di 14 o 15 anni. La maturazione è in genere pressoché completa intorno ai 15-16 anni, ma diventa completa intorno ai denti[^8]. Se in un bambino o in un adulto si vede un cervello con una mielinizzazione non normale, significa che c'è stata un'alterazione della mielinizzazione, un processo di tipo malformativo[^9].

### Trofismo e invecchiamento: demenza di Alzheimer

Il T1 mostra bene l'anatomia e la morfologia[^10] e permette una valutazione del **trofismo**. Come i muscoli, che in palestra con i pesi si ipertrofizzano e diventano più grossi (il trofismo è la dimensione del muscolo), nel caso del cervello non si ha un aumento, ma una capacità di mantenerlo, sicuramente tenendolo allenato. Si parla di trofismo quando si dice che un cervello invecchia, in modo fisiologico (normale) oppure in modo patologico.

Nelle immagini mostrate, sopra è presente un soggetto di 76 anni con cervello normale; sotto un soggetto di 75 anni, dello stesso genere, con dilatazione dei ventricoli, dilatazione degli spazi liquorali pericerebrali e dilatazione dei solchi: è un soggetto con **demenza di Alzheimer**. Il T1 mostra queste variazioni, che corrispondono dal punto di vista clinico a disturbo della memoria, disturbo dell'orientamento spaziale, disturbo del linguaggio e così via.

## Il T1 e la caratterizzazione del tessuto: la melanina

Il T1 disegna bene l'anatomia e la morfologia del cervello, ma mostra anche il tessuto adiposo, la componente proteica, i minerali e così via. Il segnale è diverso perché, come si ricorda, il tessuto adiposo in T1 è più chiaro; le sostanze che compongono i tessuti hanno anch'esse una differenza di T1. Si cerca quindi di capire, con il T1, come si vede il segnale ad esempio di grasso, proteine, minerali, **melanina**, **metemoglobina** (una fase di degradazione del sangue).

### Melanina e melanoma

La melanina è contenuta nei melanociti della pelle, ma possono esistere anche forme neoplastiche che contengono melanina: il **melanoma**, un tumore che origina a livello cutaneo, notevolmente aggressivo, che metastatizza ai tessuti e anche a livello cerebrale.

La melanina, come sostanza in sé, è una molecola proteica che risulta **iperintensa in T1**, cioè bianca. Quando si vede all'interno del cervello un segnale di tipo bianco in T1, si può supporre che si tratti di melanina.

Nelle immagini mostrate, con la freccia si indicano piccoli depositi a livello del cervelletto e anche sulla superficie dell'encefalo: si tratta di localizzazioni patologiche di melanoma a livello cerebrale, con metastasi **cerebellari** e sulla **superficie meningea**.

Un altro esempio è la metastasi da melanina all'interno del **globo oculare**, sede che può essere colpita nei melanomi metastatizzati; in T1 si osserva la parte fluida del globo oculare, che si vede nera come se fosse liquido, e una formazione tondeggiante bianca, la melanina. Il grasso del globo oculare è tessuto adiposo ed è bianco in T1, quindi è bianco anche quello normale.

⭐ La melanina risulta **nera, ipointensa in T2**: quindi se si vede un'area **iperintensa in T1 e ipointensa in T2** dove non dovrebbe essere, si può pensare che si tratti di melanina.

È il caso ad esempio di un paziente portatore di un melanoma, operato qualche tempo prima, che comincia ad avere ad esempio una cefalea pulsante e così via, e può presentare localizzazioni metastatiche.

## Il mezzo di contrasto in T1: esempi di potenziamento

⭐ La somministrazione del mezzo di contrasto in RM viene effettuata su **immagini T1 pesate**.

Quando si acquisisce un esame di RM si esegue il **T1 basale**, poi si somministra il mezzo di contrasto, si aspetta qualche minuto e si acquisisce nuovamente un T1. Il mezzo di contrasto, che è una sostanza paramagnetica, una terra rara, ha la capacità di cambiare l'intensità del campo magnetico in T1 e di far vedere, se c'è un'alterazione della barriera ematoencefalica, l'eventuale **potenziamento**. Il mezzo di contrasto (il gadolinio) viene quindi in generale acquisito solo in T1.

Esempi:

- **Lesione tumorale.** In un T1 di base è presente una lesione; dopo il contrasto diventa bianca, iperintensa in T1: ha preso contrasto perché c'è un'alterazione della barriera.
- **Tumore di basso grado.** Prende contrasto in T1.
- **Tumore di alto grado.** Presenta un bordo che prende il contrasto; si parla di **potenziamento contrastografico**.
- **Sclerosi multipla** (patologia demielinizzante). Si vedono molti puntini bianchi: sono lesioni demielinizzanti, placche infiammate in quel momento perché c'è attività di malattia, e quindi prendono contrasto. Tra queste ce ne sono alcune che non prendono contrasto perché sono vecchie, cicatrizzate e non infiammate. Quelle infiammate in quel momento, che danno la sintomatologia del paziente, prendono il contrasto.

La lezione prosegue la prossima settimana, probabilmente martedì, con la continuazione dell'argomento; i PDF delle lezioni verranno resi disponibili.

---

[^1]: ⏱ 0:4:15 – frase confusa sulla generazione del campo elettrico e del mini campo magnetico da parte del protone.

[^2]: ⏱ 0:30:9 – passaggio poco chiaro sulla conversione dell'energia in immagine.

[^3]: ⏱ 0:30:18 – frase finale poco chiara ("in detenzione abbiamo un T2").

[^4]: ⏱ 0:45:5 – termine poco chiaro prima di "barriera ematoencefalica" ("della parete basale").

[^5]: ⏱ 0:50:9 – espressione sulla risoluzione spaziale non chiara.

[^6]: ⏱ 0:55:8 – frase poco chiara ("intracranica per noi").

[^7]: ⏱ 0:59:38 – tipo di malattie pediatriche non chiaro.

[^8]: ⏱ 1:2:57 – termine finale non chiaro ("intorno ai denti").

[^9]: ⏱ 1:3:27 – frase confusa su processo malformativo e origine genetica.

[^10]: ⏱ 1:3:54 – termine non chiaro prima di "morfologia".