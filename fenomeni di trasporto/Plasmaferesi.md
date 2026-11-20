
---
#Catapano_progetto
#### Applicazioni biomediche e farmacocinetiche
Questo approccio viene spesso utilizzato **in farmacocinetica** e **farmacodinamica**, anche se raramente si parla esplicitamente di coefficiente di dispersione.
Nella pratica:
- Si introduce un **tracciante** e si osserva la risposta di un organo o tratto corporeo;
- I dati sperimentali vengono confrontati con modelli **compartimentali** (es. modello a uno o più compartimenti);
- L’obiettivo non è tanto stimare un parametro fisico, ma **riprodurre la risposta del sistema biologico**.
È importante sapere che i **modelli farmacocinetici** e i **modelli basati su dispersione** sono concettualmente equivalenti: si può **passare da uno all’altro** stimando i parametri appropriati.
#### Espressione generalizzata del trasporto
In un contesto più generale, l’equazione che descrive il trasporto in presenza di variazioni tridimensionali (cioè **in tutte le direzioni spaziali**) è: $$\frac{\partial C}{\partial t} = -\nabla \cdot (-D_{\text{disp}} \nabla C + \vec{v}C) + R(C)$$Dove:
- $\nabla\cdot$ è l'operatore divergenza
- $\nabla C$ è il gradiente di concentrazione
- $\vec{v}$ è il campo di velocità del fluido
- $R(C)$ è il termine di reazione chimica.
In pratica, tuttavia, la maggior parte dei sistemi trattati è **unidimensionale** (ad esempio variazione solo lungo z). Per questo motivo, si usa spesso la forma semplificata: $$\frac{\partial C}{\partial t} = D_{\text{disp}} \frac{\partial^2C}{\partial z^2} -v \frac{\partial C}{\partial z} + R(C)$$
#### Confronto tra modelli: interpretazione fisica
Concentrandoci ora **esclusivamente sul trasporto**, senza reazioni chimiche, possiamo confrontare i due contributi principali:
- **Termine convettivo**: $\frac{\partial C}{\partial z}$
- **Termine dispersivo**: $D_{\text{disp}} \frac{\partial^2 C}{\partial z^2}$​
Entrambi agiscono sulla distribuzione del soluto lungo il reattore. La differenza sta nella **natura del trasporto**:
- Il primo è **orientato e diretto**.
- Il secondo è **statistico, dovuto a rimescolamento interno**.
Capire come questi due termini si bilanciano è fondamentale per costruire un modello affidabile del sistema.
Il passaggio dal concetto di **diffusione molecolare** alla **dispersione** rappresenta un’evoluzione naturale nella modellazione dei fenomeni di trasporto nei sistemi reali. Questo approccio consente di rappresentare accuratamente:
- Sistemi tecnici complessi (reattori, dispositivi);
- Sistemi biologici (organi, tessuti);
- Sistemi farmacocinetici (assorbimento, distribuzione).
Saper utilizzare i **modelli convettivo-dispersivi** e interpretarne correttamente i **parametri adimensionali** è una competenza essenziale per qualsiasi studio avanzato nel campo del trasporto di massa.
#### Significato fisico degli operatori differenziali
Nell'equazione generale dei fenomeni di trasporto, compaiono operatori matematici che, a prima vista, possono sembrare complessi. Ad esempio, il simbolo $\nabla$ (nabla) rappresenta il **gradiente**, e indica la derivata spaziale in **tre dimensioni**. 
Quando scriviamo un termine come: $$\nabla \cdot (-D \nabla C)$$stiamo calcolando il **flusso netto diffusivo** in un volume, cioè la differenza tra quanto entra e quanto esce per diffusione da tutte le superfici del volume.
Allo stesso modo, il termine: $$\nabla\cdot(\vec{v} C)$$rappresenta il **flusso netto convettivo**, ovvero il contributo del movimento del fluido al trasporto della specie.
In sostanza, anche se la notazione cambia da una a tre dimensioni, il significato fisico resta lo stesso: questi termini indicano **quanto della specie considerata entra o esce da un volume per diffusione o convezione**.
#### Perchè non serve complicare il tutto in forma tridimensionale
Nella pratica, i sistemi analizzati sono spesso **unidimensionali**, cioè le variazioni avvengono lungo una sola direzione (di solito l’asse zzz). In questo caso, gli operatori vettoriali possono essere **semplificati**:
- Il gradiente $\nabla C$ diventa $\frac{dC}{dz}$
- Il laplaciano $\nabla^2 C$ diventa $\frac{d^2 C}{dz^2}$​
La forma semplificata dell’equazione di trasporto in una dimensione, in presenza di diffusione, convezione e reazione, è: $$\frac{\partial C}{\partial t} = D \frac{\partial^2C}{\partial z^2} - v \frac{\partial C}{\partial z} + R(C)$$Dove $D$ è il coefficiente di diffusione, $v$ la velocità del fluido e $R(C)$ è il termine di reazione
#### Riflessioni sulla plasmaferesi e applicazioni cliniche
Passando ora all’applicazione clinica, l’esempio della **plasmaferesi** introduce nuovi aspetti legati al **trasporto attraverso membrane**, che verranno affrontati in una lezione specifica sui **mezzi eterogenei**. È importante comprendere la distinzione tra:
- **Plasmaferesi a membrana**: basata sul passaggio selettivo attraverso una barriera fisica (membrana).
- **Plasmaferesi a centrifugazione**: utilizza la forza centrifuga per separare le componenti del sangue.
In Italia, la **plasmaferesi a membrana** è ancora meno diffusa rispetto a quella **per centrifugazione**, che viene preferita in diversi centri clinici, soprattutto per la **distribuzione preesistente di apparecchiature per il frazionamento del sangue** nelle banche ematiche.
#### Biocompatibilità e fenomeni di trasporto
Nel contesto della plasmaferesi (e in generale di tutte le tecnologie extracorporee), uno degli aspetti più importanti è la **biocompatibilità**. Si analizzerà a parte il fenomeno dell’**adsorbimento proteico** sulle superfici del dispositivo, che è strettamente legato ai fenomeni di trasporto attraverso la membrana.
Si tratta di processi complessi che rientrano nell’ambito delle **interazioni tra biomateriale e ospite**. Non solo l’organismo reagisce all’impianto con una risposta immunitaria, ma anche il materiale del dispositivo può **subire modificazioni** nella sua funzionalità a causa delle interazioni con i fluidi biologici.
### Introduzione al trasporto in mezzi eterogenei
In una prossima lezione si affronterà il **trasporto attraverso mezzi eterogenei**, come ad esempio **membrane semipermeabili**. Si introdurranno:
- I **parametri caratteristici** (permeabilità, coefficiente di riflessione, ecc.);
- Le **equazioni di progetto** per valutare l’efficacia di un dispositivo;
- I **problemi principali**, come l’occlusione dei pori e la perdita di efficienza.
Questo sarà particolarmente utile per comprendere non solo le applicazioni ingegneristiche, ma anche i principi alla base delle **scelte terapeutiche**.
#### Plasmaferesi: aspetti clinici e progettuali
Nel caso della plasmaferesi, è fondamentale comprendere:
- **Quando utilizzarla**: esistono condizioni cliniche in cui il trattamento è raccomandato o sconsigliato. Spesso l’indicazione si basa su **ipotesi fisiopatologiche** che possono non essere sempre verificate.
- **Come funziona il trattamento**: si basa su una separazione selettiva delle componenti plasmatiche con l’obiettivo di **rimuovere sostanze tossiche, autoanticorpi o complessi immuni**.
- **Cosa si vuole ottenere**: riduzione del carico patologico circolante.
- **Caratteristiche dei dispositivi**: tipologia della membrana, selettività, portate operative, compatibilità biochimica.
- **Modello di progetto**: occorre disporre di **una semplice equazione di dimensionamento**, basata sui parametri fisiologici del paziente e sulle caratteristiche del dispositivo.
#### Scelta del sistema e condizioni operative
Uno degli aspetti fondamentali nella gestione della plasmaferesi è **la scelta del sistema terapeutico più appropriato**: quale tecnologia utilizzare, **per quanto tempo** somministrare il trattamento e in quali **condizioni operative**. Queste scelte vanno fatte tenendo conto delle condizioni cliniche del paziente e delle **risposte fisiologiche attese** durante e dopo il trattamento.
#### Valutare l'efficacia del trattamento
Dopo aver impostato e condotto il trattamento, ci si deve chiedere: **il paziente ha risposto come previsto?**  
La valutazione non si limita all’effetto immediato, ma include la **valutazione della risposta sistemica** e degli eventuali **effetti collaterali**. Questo approccio è fondamentale per guidare sia la personalizzazione della terapia che l’aggiustamento dei parametri per i trattamenti successivi.
#### Modellizzazione a compartimenti: uno o due?
La risposta del paziente può essere **modellata matematicamente** per simulare il comportamento delle sostanze rimosse (come tossine, autoanticorpi ecc.) durante il trattamento. Si possono adottare:
- **Modelli a un compartimento**, in cui si considera il corpo come un unico volume funzionale;
- **Modelli a due compartimenti**, che distinguono tra plasma e compartimento extravascolare (es. tessuti interstiziali).
I **modelli più semplici** sono sufficienti nella maggior parte dei casi. Tuttavia, quando i fenomeni di scambio tra compartimenti sono significativi, può essere utile utilizzare un modello più complesso. L’importante è **capire i limiti** del modello e utilizzarlo per ottenere **informazioni affidabili**, senza inseguire una precisione eccessiva che potrebbe compromettere l’utilità clinica.
#### Tecniche e volumi nella plasmaferesi
La plasmaferesi può essere condotta in due modi principali:
- **Con rimozione di grandi volumi di plasma** (Large Volume Plasma Exchange);
- **Con rimozione di piccoli volumi** (Selective or Low Volume Apheresis).
La comprensione della tecnica **a grandi volumi** è fondamentale: solo dopo averla compresa a fondo si può affrontare con più facilità quella a piccoli volumi. In teoria, bisognerebbe anche tener conto del **bilancio dei fluidi** corporei, considerando i volumi nei vari compartimenti corporei e gli **effetti osmotici**, ma ciò è facoltativo e può essere affrontato solo se necessario o se si dispone di dati adeguati.
#### Biocompatibilità dei materiali e rischi clinici
Un aspetto spesso trascurato ma fondamentale è la **biocompatibilità dei materiali** utilizzati nei dispositivi per plasmaferesi.  
Il trattamento extracorporeo può infatti attivare **risposte immunitarie**, generando reazioni dell’ospite verso il materiale del dispositivo. Tuttavia, accade anche il contrario: **i fluidi biologici possono alterare le proprietà del materiale**, compromettendo la sua funzionalità.  
Questa interazione bidirezionale è un aspetto chiave da considerare, specialmente nei trattamenti prolungati o ripetuti.
#### Utilizzo clinico e diffusione della tecnica
La **plasmaferesi a membrana** non è ancora largamente utilizzata in Italia: centri come Ancona la adottano, ma altrove si preferisce la **plasmaferesi per centrifugazione**, soprattutto perché si sfruttano le stesse **centrifughe già impiegate per la raccolta del sangue**.  
Tuttavia, le due tecniche **non sono equivalenti**, e ciascuna ha **vantaggi e svantaggi** in termini di:
- Efficienza;
- Rischi clinici;
- Costi;
- Compatibilità con i reparti clinici in cui viene usata (nefrologia, neurologia, immunologia).
#### Aspetti operativi e progettazione del trattamento
Il clinico deve essere in grado di **interpretare il circuito extracorporeo** e comprendere le **caratteristiche della macchina**:
- Quali sono i materiali impiegati?
- Come reagiscono con il sangue?
- Qual è la configurazione del circuito?
Queste competenze rimangono fondamentali per il medico, poiché condizionano l’efficacia e la sicurezza della terapia.
Nei manuali si trovano spesso tabelle del tipo:
- "Questa tecnica funziona per questa malattia";
- "Qui è efficace, qui no".
È importante non fermarsi all’elenco, ma chiedersi **perché una tecnica ha funzionato in un caso e in un altro no**. Solo così è possibile comprendere
- Le **condizioni fisiologiche necessarie** affinché il trattamento abbia successo;
- I **criteri di selezione dei pazienti**;
- Le **ragioni del fallimento o del successo clinico**.
##### Confronto tra centrifugazione e membrana
Infine, è utile esaminare **vantaggi e svantaggi** delle due tecnologie (centrifuga vs membrana), anche in termini di:
- Costi operativi;
- Flessibilità di utilizzo;
- Necessità di personale formato;
- Applicazioni in reparti diversi (nefrologia vs neurologia, ecc.).
In alcune realtà cliniche, si usano le centrifughe **perché già presenti per altri scopi**, ma ciò **non garantisce l’adeguatezza della tecnica** per tutte le indicazioni terapeutiche.
#### Plasmaferesi: terapia di trasporto ad alta intensità
La plasmaferesi è una **procedura terapeutica extracorporea** basata su **fenomeni di trasporto di massa**, attraverso i quali una parte significativa del **plasma del paziente viene rimossa e sostituita**. Per questo motivo, la procedura richiede **un accesso vascolare efficiente**, poiché le **portate ematiche necessarie sono elevate**, e il **volume di fluido da trattare è considerevole**.
#### Compatibilità dei fluidi di sostituzione
Un aspetto spesso sottovalutato riguarda la **compatibilità dei fluidi di sostituzione**. Non è sufficiente rimpiazzare il plasma con un qualsiasi fluido: occorre considerare:
- La **composizione elettrolitica e proteica** del sostituto;
- La **compatibilità immunologica** (specialmente se si utilizza plasma da donatore);
- La **capacità di mantenere l’omeostasi** del paziente durante lo scambio.
L’uso di **soluzioni proteiche concentrate**, di **pool di plasma da più donatori** o di **plasma autologo** richiede competenza e attenzione, poiché il rischio di reazioni avverse è elevato.
##### Limiti fisiologici e necessità di più sessioni
Durante una sessione di plasmaferesi si può rimuovere solo una **percentuale limitata del volume plasmatico totale** del paziente. Questo comporta spesso la necessità di **ripetere il trattamento in più sedute** per ottenere un'efficace rimozione delle sostanze patologiche, garantendo al contempo la **stabilità emodinamica del paziente**.
La **somministrazione dei fluidi sostitutivi deve essere simultanea** alla rimozione, per evitare sbilanciamenti pressori e ipovolemia. Errori nella tempistica o nella gestione della sostituzione possono **provocare collasso circolatorio**.
#### Requisiti strutturali e logistici
La plasmaferesi richiede:
- **Personale esperto**;
- **Macchinari idonei** (membrane, pompe, filtri);
- Grandi quantità di **fluidi di sostituzione** (soprattutto per scambi ad alto volume).
La procedura è **complessa e poco diffusa**, proprio per la sua intensità logistica e terapeutica.
#### Modelli a compartimenti e fenomeni di trasporto
Per valutare l’efficacia del trattamento e ottimizzare i protocolli, si possono utilizzare **modelli matematici** basati sulla teoria dei **compartimenti fisiologici**.
##### Modelli possibili
- **Modello a un compartimento**: assume che tutta la sostanza da rimuovere sia contenuta nel plasma.
- **Modello a due compartimenti**: considera sia il plasma sia un **compartimento extravascolare** (come i tessuti interstiziali), tra cui avvengono scambi per diffusione.
Il secondo modello è più utile nei casi in cui la **sostanza target** (es. tossina idrofobica) si distribuisca anche nei **tessuti lipidici**. L’efficacia della rimozione, infatti, dipende non solo dalla quantità rimossa dal plasma, ma anche dalla **velocità di diffusione tra compartimenti**.
##### Applicazioni cliniche: urgenze e patologie autoimmuni
La plasmaferesi si utilizza in **situazioni cliniche estreme**, come:
- **Intossicazioni acute** (es. epatite fulminante da farmaci o tossine);
- **Patologie autoimmuni** (es. Guillain-Barré, miastenia grave);
- **Sepsi** in pazienti critici.
In alternativa o in aggiunta si possono utilizzare:
- **Dialisi extracorporee classiche**;
- **Emodiafiltrazione**;
- **Emofiltrazione continua artero-venosa (CAVH)**, che sfrutta la **pressione artero-venosa naturale** per generare il flusso senza necessità di pompe meccaniche.
Tuttavia, **la plasmaferesi ha un ruolo insostituibile** in situazioni in cui si desidera una **rimozione rapida e selettiva** di proteine patologiche o tossine.
#### Accesso vascolare nei pazienti acuti
Uno degli aspetti critici è rappresentato dall’**accesso vascolare**, soprattutto nei pazienti **non cronici**, dove **non c'è tempo per creare una fistola artero-venosa**. In questi casi:
- Si utilizza un **catetere venoso centrale**, spesso posizionato in **vena succlavia** o **giugulare**.
- È necessaria una **persona esperta in cannulazioni**.
Purtroppo, in molti contesti clinici, questa competenza **si sta perdendo**, e sempre più spesso si delegano anche procedure basilari come le **iniezioni endovenose**. Questo rappresenta un limite importante alla diffusione della tecnica.
#### Indicazioni cliniche e decisioni terapeutiche
Come medici, è essenziale:
- **Capire quando è indicata la plasmaferesi**;
- Valutare **se la propria struttura** dispone delle risorse per farla;
- Saper scegliere il **modello di trattamento** più semplice ed efficace;
- Considerare la plasmaferesi come **terapia complementare** in scenari clinici estremi, piuttosto che una scelta di prima linea.
L'obiettivo non è padroneggiare modelli complessi, ma:
- **Capire i limiti e le potenzialità** degli strumenti clinici;
- **Usare il modello più semplice** che consenta previsioni affidabili;
- Conoscere la relazione tra **fenomeni di trasporto**, **modelli fisiologici** e **risposte terapeutiche**.
Infine, è importante saper **leggere criticamente la letteratura**, valutando anche i **modelli clinici minimi di trattamento**: ciò richiede attenzione al **peso corporeo**, alla **massa grassa** (soprattutto se la tossina è lipofila), e alla **composizione compartimentale** del paziente.
#### Modello a due compartimenti e fenomeno del rebound
Quando si analizza il trasporto di sostanze nel corpo umano attraverso trattamenti extracorporei come la **plasmaferesi**, l'approccio a **due compartimenti** diventa essenziale per descrivere correttamente la **dinamica della rimozione**.  
Il primo compartimento è il **plasma**, dal quale viene effettivamente rimossa la sostanza durante il trattamento; il secondo è il **compartimento extravascolare**, che include spazi interstiziali, tessuti o compartimenti intracellulari dove la sostanza può trovarsi in equilibrio dinamico.
Un effetto cruciale in questo modello è il cosiddetto **effetto rebound**: una volta che il trattamento termina e il plasma è stato "ripulito", si osserva **un ritorno della sostanza** dal compartimento extravascolare al plasma.  
Questo fenomeno **è sempre presente**, anche se spesso sottostimato, e può portare a un **aumento improvviso e inatteso** della concentrazione nel plasma post-trattamento.
#### Implicazioni cliniche dell'effetto Rebound
L’effetto rebound può rappresentare un problema significativo, soprattutto se:
- La sostanza rimossa ha un **elevato volume di distribuzione**;
- Il **tempo di equilibrio tra compartimenti** è lento;
- Non si è pianificata una **ripetizione mirata del trattamento**.
Per questo motivo, è fondamentale **monitorare attentamente l’andamento delle concentrazioni plasmatiche** anche nelle ore successive alla fine del trattamento.
#### Pianificazione delle sessioni di trattamento
Uno degli aspetti strategici più importanti è la **tempistica della ripetizione della plasmaferesi**.  
Ripetere il trattamento **troppo frequentemente** può essere inefficace: si rischia di rimuovere solo ciò che è immediatamente disponibile nel plasma, **senza dare il tempo necessario** affinché la sostanza target **diffonda dal compartimento extravascolare** al plasma.
Al contrario, attendere **troppo a lungo** potrebbe annullare l’effetto terapeutico.  
È quindi necessario stimare **il tempo ottimale tra le sessioni**, basandosi sulla **velocità di diffusione tra compartimenti**, che è influenzata da:
- **Convezione** all’interno dei tessuti;
- **Diffusione passiva**;
- **Legami con strutture tissutali** o proteine plasmatiche.
#### Parametri nei modelli a due compartimenti
Nei modelli matematici a due compartimenti, il passaggio della sostanza tra i compartimenti è descritto tramite **parametri concentrati** (lumped parameters), che **riassumono in forma compatta**:
- Il **flusso netto** della sostanza tra compartimenti;
- Gli effetti **combinati di convezione e diffusione**;
- Le eventuali **resistenze al trasporto**.
Questi parametri non rappresentano direttamente quantità fisiche semplici, ma **valori efficaci**, ottenuti mediante calibrazione con dati sperimentali o clinici. Sono strumenti potenti per **prevedere l'andamento della concentrazione** nel tempo, anche dopo la fine del trattamento.
#### Approccio incrementale alla modellazione
Nel lavorare con questi modelli, è fondamentale **non lasciarsi sopraffare dalla complessità**. È molto più utile iniziare con una **struttura semplice**, come un modello a un compartimento, e poi **aggiungere gradualmente livelli di complessità**, ad esempio:
- L’introduzione del secondo compartimento;
- L’inclusione di un effetto rebound esplicito;
- La stima dei tempi di equilibrio.
Questo approccio permette di **comprendere a fondo ogni passaggio** e di adattare il modello al **problema clinico specifico**, senza perdere il controllo sull’interpretazione dei risultati.
Il vero obiettivo non è costruire un modello “perfetto” o complesso, ma **comprendere bene ciò che si sta modellando**.  
Anche un modello semplice, se ben calibrato, può offrire **indicazioni cliniche affidabili** e supportare la decisione su:
- **Durata e frequenza delle sedute**;
- **Quantità da rimuovere**;
- **Rischio di rebound**;
- **Efficacia a lungo termine del trattamento**.
Il modello a due compartimenti, se ben compreso, **apre a scenari molto interessanti** nella gestione del paziente e nella progettazione di strategie terapeutiche basate sul trasporto di massa.
