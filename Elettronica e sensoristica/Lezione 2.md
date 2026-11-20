# Definizione di elettronica e sensoristica
Questa è la disciplina che si occupa della progettazione e realizzazione dell'hardware, cioè dei componenti elettronici fisici che possiamo toccare con mano. Su quesit componenti, poi, vengono eseguiti i software sviluppati dagli informatici. La sensoristica è una sottodisciplina dell'elettronica, focalizzata sulla progettazione e realizzazione dei sensori. Questi sono dispositivi che ricevono in ingresso una grandezza fisica e la convertono in un segnale elettrico. Esempio classico è un sensore di temperatura, che trasforma il valore della temperatura in segnale elettrico. 
## Definizione di sistema
Si è data una definizione di "sistema", che rappresenta come un volume chiuso, all'interno del quale tutti gli input e output sono noti. Un sistema può essere rappresentato come una scatola nera con ingressi e uscite. La natura degli input e degli output determina automaticamente la natura del sistema stesso. Ad esempio, in un sistema audio, l'ingresso sarà probabilmente un sengale audio, mentre l'uscita potrà essere lo stesso segnale audio amplificato o elaborato, emesso dall'ultimo blocco del sistema, come un altoparlante. 
### Relazione fra input, output e funzionalità
Input e output sono collegati fra loro tramite una funzione specifica, che viene implementata da diversi componenti elettronici all'interno del sistema. Il sistema, quindi, deve essere progettato per eseguire una determinata funzione, che può includere operazioni di amplificazione, filtraggio o elaborazione dei dati. Ad esempio, l'elaborazione può includere operazioni matematiche come somme o moltiplicazioni, una volta che il segnale è satto convertito in un formato numerico. 
### Esempio di sistema audio
Esempio classico di sistema elettroncio è un sistema audio composto da un microfono, amplificatore audio e un altoparlante. In questo caso, il microfono agisce come sensore, convertendo così il segnale audio in ingresso in un segnale elettrico. Questo segnale viene poi inviato all'amplificatore audio, che ha compito di amplificare il segnale, ovvero, aumentarne l'ampiezza. 
#### Importanza dell'amplificazione 
L'amplificazione è un concetto che troveremo frequentemente. Amplificare significa rendere più grande qualcosa, e, in questo caso specifico, rendere più ampio un segnale eelttrico. L'amplificazione è importante perchè un segnale più grande è più facilmente leggibile ed interpretabile. Inoltre, se il segnale originale è piccolo, può essere facilmente disturbato da segnali di rumore o disturbi generati dalla stessa circuitera elettronica. Se amplifichiamo il segnale, anche in presenza di disturbi, sarà più facile distinguere il segnale di interessa dal rumore, che risulterà relativamente meno significativo. 
#### Filtraggio del segnale
Accanto all'amplificazione, altro concetto fondamentale è il filtraggio. Questo processo è simile all'uso di un setaccio da cucina: filtra ciò che non è rilevante, lasciando passare solo il segnale di interesse. 
In un sistema elettronico, il filtraggio serve invece a eliminare il rumore e a conservare solo il segnale che trasporta l'informazione utile per l'applicazione in questione. 
### Funzionamento di un sistema audio
Nel nostro sistema udio, uno dei blocchi principali è l'amplificatore audio, che rappresenta un'unità di elaborazione. In uscita, troviamo l'altoparlante, il quale riceve il sengale elettrico amplificato dall'amplificatore e lo riconverte in un segnale acustico, ossia un segnale sonore percepibile. In questo contesto, l'altoparlante è considerato un attuatore, poichè prende in ingresso un segnale elettrico e lo converte in una grandezza fisica appartenente al mondo reale, come il suono. 
## Grandezze fisiche: continue e discrete
Nella realtà che ci circonda, siamo quotidianamente a contatto con una vasta gamma di grandezze fisiche, come temperatura, umidità e pressione. Queste grandezze fisiche possono essere classificate in due grandi categorie: grandezze continue e discrete.
- **Grandezze Continue**: Una grandezza continua, come ad esempio la temperatura, varia in modo graduale e può assumere un numero infinito di valori.
- **Grandezze Discrete**: Al contrario, una grandezza discreta può assumere solo un numero finito di valori distinti. Un esempio classico è la popolazione: possiamo avere 1, 2, o 3 abitanti, ma non 2,5. Utilizzare valori decimali per la popolazione non ha senso.
La maggior parte delle grandezze fisiche nel mondo reale sono continue, il che significa che possono assumere un numero infinito di valori. Queste grandezze sono definite come segnali analogici.
### Segnali analogici
Un segnale analogico è una funzione continua che varia nel tempo e può assumere infiniti valori in un certo invervallo. Un esempio tipico è il grafico di un segnale analogico, dove sull'asse delle ordinate (y) abbiamo una tensione elettrica sull'asse delle ascisse (x) il tempo. In questo caso, il segnale è una tensione, ma potrebbe essere anche una grandezza fisica, come la temperatura, in funzione del tempo. La caratteristica di un segnale analogico è che varia dolcemente fra valori continui, senza interruzioni
### Segnali digitali
Diversamente dai segnali analogici, i segnali digitali sono segnali discreti, ovvero possono assumere solo un numero limitato di valori distinti, detti "livelli". Esempio tipico di segnale digitale è il segnale elaborato dai nostri computer o smartphone, dispositivi che utilizzano elettronica digitale. Nel grafico di un segnale digitale, vediamo come al tensione varia in modo brusco da un livello all'altro, creando così un profilo "a gradini" o seghettato. Fra due livelli discreti non esiste alcun valore intermedio accettabile. 
### Segnali binari
Una sottocategoria dei segnali digitali è rappresentata dai segnali binari, comunemente utilizzati in informatica. Un segnale binario può assumere solo due livelli, rappresentati dai bit 0 e 1. Esempio di segnale binario è una stringa di bit, come 1, 0, 1, 1, 0, 0, 1, 0 che può essere visualizzata in un grafico con soli due valori possibili. Questi segnali sono alla base del funzionamento dei dispositivi digitali come computer e smartphone. 
### Differenza fra segnali analogici e digitali
Il segnale analogico è quello che trasporta l'informazioni in modo più accurato e fedele, perchè può assumere un numero infinito di valori. Il segnale digitale, invece, è essenzialmente un'approssimazione del segnale analogico. 
Quando si converte un segnale analogico in digitale, ad esempio, un valore analogico "x" viene approssimato a uno dei livelli di valori discreti consentiti. Tuttavia, quel valore discreto non corrisponderà esattamente al valore analogico originale, ma sarà solo il più vicino possibile. Questo comporta anche una perdita di inofrmaizone nel passaggio dal mondo analogico a digitale. 
### Pro e contro dell'elaborazione digitale
Nonostante la perdita di informazioni, l'elaborazione nel dominio digitale presenta anche vantaggi significativi. In particolare, la memorizzazione e l'elaborazione dei segnali digitali sono molto più semplici ed efficienti dal punto di vista energetico e più facili da implementare. Questo è uno dei motivi per cui l'elaborazione digitale è così diffusa
Per passare dal segnale analogico al digitale, è necessario un componente chiamato **convertitore analogico-digitale (ADC)**. Quando invece vogliamo ritornare dal digitale all'analogico, serve un altro convertitore, chiamato **convertitore digitale-analogico (DAC)**. Sebbene l'elaborazione digitale sia più efficiente, il passaggio da un segnale analogico a uno digitale comporta una perdita di informazione che non può essere recuperata.
### Segnali analogici nel modno reale
In molti sistemi elettronici non è necessario riconvertire il segnale digitale in uno analogico. Tuttavia, in alcuni casi, come per gli attuatori (ad esempio un motore), dopo l'elaborazione digitale è necessario ritornare al mondo anlogico, perchè gli attuatori operano su grandezze fisiche analogiche. Questo passaggio è necessario per interagire col mondo reale, che è prevalentemente costiuito da grandezze fisiche continue, come temperatura, pressione, velocità, etc. 
## Introduzione all'analisi di Fourier
L'analisi di Fourier è una rappresentazione di un segnale nel dominio della frequenza. 
Ogni segnale che varia nel tempo può essere rappresentato anche nel dominio della frequenza. Los trumento matematico che ci consente di effettuare questo si chiama "analisi di Fourier". 
Possiamo quindi prendere un segnale qualsiasi che varia nel tempo, e rappresentarlo come somma del suo valore medio (detto anche valore di c). Per ottenere il valore medio, si utilizza un'operazione matematica chiamata "integrazione", che consente di calcolare la media su un determinato periodo di tempo. 
### Valore medio e componenti armoniche
Il concetto di valore medio è alla base della rappresentazione dei segnali nel domonio della frequenza. Oltre al valore medio, possiamo descrivere quindi un segnale come la somma di diverse componenti. 
Difatti, si ha la sommatoria delle singole armoniche, data da $\sum_{1 -> ∞}^{h}$, dove $h$ rappresenta l'indice di armonica. L'armonica non sarebbe altro che la somma di una funzione seno e una funzione coseno. 
Queste funzioni sinusoidali e cosinusoidali sono ben note. Si immagini una tensione elettrica variabile nel tempo, rappresentabile attraverso l'ampiezza del segnale. Utilizzando quindi al funzione seno (che è più semplice da considerare), possiamo esprimere il segnale come $V(t) = A * sin(ωt + ϕ)$. Dove:
- $ω$ rappresenta la frequenza angolare (o pulsazione angolare), che è data da $2\pi$ per la frequenza e si misura in radianti al secondo
- $t$ è il tempo
- $\phi$ è la fase iniziale o assoluta del segnale
La fase iniziale è importante perchè  a tempo $t = 0$, il segnale non necessariamente vale zero. Se $\phi$ è uguale a 0, il segnale inizierà dal valore massimo o monimo a seconda della funzione usata. 
### Armoniche e frequenze
La prima armonica è detta "armonica fondamentale" e rappresenta anche la frequenza principale del segnale. La seconda armonica ha una frequenza doppia, la terza tripla, e così via all'infinito. 
Questa decomposizione ci permette anche di descrivere diverse frequenze presenti in un segnale. 
Ogni frequenza è associata a una funzione seno, e la sua ampiezza ci indica quanto quella frequenza contribuisce al segnale complessivo. se l'ampiezza è alta, quella particolare frequenza è importante; se è zero, quella frequenza non è presente nel segnale. 
### Filtraggio e frequenze di disturbo
Il concetto di **filtraggio** si basa sulla possibilità di discriminare le diverse frequenze di un segnale, trattandole in modo differente. Alcune frequenze possono essere lasciate passare senza modifiche, mentre altre vengono bloccate o attenuate. Questo è utile quando il nostro segnale di interesse è affiancato da **frequenze di disturbo**, come il rumore a 50 Hz che proviene dall'alimentazione di rete (220V a 50 Hz) o da **rumori ad alta frequenza** generati dai componenti elettronici stessi.
In molti casi, il segnale di interesse è sommerso da disturbi che non ci servono. Quindi, dobbiamo usare un filtro per eliminare questi rumori indesiderati e far passare solo le frequenze che ci interessano.
#### Rappresentazione nel dominio della frequenza
Passare dal dominio del tempo al **dominio della frequenza** è cruciale per comprendere quali frequenze sono presenti in un segnale. Questo ci permette di decidere quali frequenze devono essere filtrate e quali lasciate passare attraverso il nostro sistema. Per fare questo, utilizziamo l'**analisi di Fourier**, che scompone un segnale nel tempo nelle sue componenti frequenziali.
#### Importanza del filtraggio
Il filtraggio è essenziale in molte applicazioni elettroniche, specialmente quando si devono eliminare i rumori o le frequenze che non sono rilevanti per il segnale di interesse. Durante il corso, approfondiremo questo argomento e, con l'aiuto del professor Ricci, capirete meglio come funziona e perché è così importante per il trattamento dei segnali.
### Problemi legati al rumore di rete
Quando si lavora con strumentazioni elettroniche alimentate dalla rete elettrica, è molto comune imbattersi in rumore di rete, spesso causato dalla frequenza di 50Hz dell'alimentazione. Se il sistema non è in grado di filtrare questo rumore, può capitare che i dati acquisiti siano compromessi. Il rumore a 50Hz può sommarsi al segnale di interesse, venendo elaborato insieme a quest'ultimo. Questo porta a risultati inaffidabili, in quanto il disturbo è stato elaborato come se fosse parte del segnale utile. 
Portare con sè un disturbo significa, che, oltre al segnale di interesse, si effettuano operazioni logiche, matematiche e aritmeiche anche sul rumore. Questo rende il risultato finale meno preciso, poichè contaminato dalle informazioni indesiderate. Per questo motivo, è fondamentale eliminare il rumore e concentraarsi sull'elaborazione esclusiva del sengale di interesse, soprattutto in applicazioni sensibili come quelle mediche. 
### Esempio di rumore e segnali bioelettrici
Immaginiamo quindi un'applicazione medica in cui il segnale di interesse è un segnale bioelettrico prelevato da un paziente. Se il sistema elettronico che lo elabora non è in grado di filtrare il rumore. Ad esempio quello a 50Hz della rete, il segnale bioelettrico potrebbe essere inquinato, rendendo i dati meno affidabili per l'analisi medica. 
## Introduzione all'analisi di Fourier
Passiamo ora all'analisi di Fourier, uno strumento matematico che ci permette di rappresentare un segnale che varia nel tempo cmoe somma di un valore medio e di una serie infinita di funzioni sinusoidali a diverse frequenze. La frequenza fondamentale del segnale è indicata come la "prima armonica" ($h = 1$), e le armoniche successive $(h = 2, 3, ...)$ rappresentano le frequenze multiple del segnale originale. Questo strumento ci consente di scomporre un segnale complesso in una serie di onde sinusoidali di frequenze diverse
### Esempio di segnale ad onda quadra
Si vede un esempio concreto con un segnale ad onda quadra. Questo segnale ha una forma squadrata, e non può essere facilmente rappresentato con una sola funzione seno. Se guardiamo il grafico in alto al sinistra, possiamo vedere il segnale a onda quadra in blu, e la sua armonica fondmaentale rappresentata in rosso. Come si può notare, la sola armonica fondamentale non riesce a riprodurre fedelmente il segnale originale. 
Man mano che aggiungiamo sempre più armoniche, iniziamo a vedere anche un migliroamento nella riproduzione del segnale. Nel secondo grafico, la somma di due armoniche si avvicina un po' di più al segnale originale, ma è ancora lontana dalla precisione. Nel terzo grafico, con l'aggiunta invece della terza armonica, il segnale rosso (somma delle singole armoniche) si avvicina ancora di più al segnael blu originale. Col quarto grafico, la differenza fra segnale originale e quello ottenuto dalla somma di quattro armoniche diventa sempre più piccola. 
Sommando un numero molto elevato di armoniche, ad esempio 10k armoniche, il nostro occhio umano non sarebbe più in grado di distinguere il segnale originale dalla somma delle funzioni seno associate alle armoniche. Questo dimostra quindi la potenza dell'analisi di Fourier: possiamo rappresentare anche nu segnael complesso come una somma di funzioni sinusoidali a diverse frequenza. 
### Dominio della frequenza e filtraggio
Grazie all'analisi di Fourier, possiamo rappresentare lo stesso segnael nel dominio della frequenza. Questo ci permette anche si sapere quante e quali frequenze sono presenti nel segnale. E' un passaggio cruciale, soprattutto quando dobbiamo applicare tecnihce di filtraggio per eliminare le frequenze indesiderate, come il rumore di rete o il rumore ad alta frequenza prodotto dai componenti elettronici. 
### Esempio di onda quadra con valore medio
Nell'esempio, abbiamo di nuovo un sengale a onda quadra, ma questa volta il segnale varia fra 1 e -1, il che significa che il valore medio del segnale è 0. Anche qui possiamo vedere, come, attraverso l'aggiunta delle armoniche, possiamo avvicinarmi sempre più alla riproduzione del segnale originale. 
L'**analisi di Fourier** ci permette di rappresentare e comprendere le componenti frequenziali di un segnale, scomponendolo in una somma di armoniche. Questo è fondamentale per molte applicazioni, tra cui il **filtraggio** di segnali, dove vogliamo eliminare le frequenze indesiderate e concentrarci solo su quelle rilevanti per l'applicazione specifica. In sintesi, rappresentare un segnale nel dominio della frequenza ci fornisce una visione chiara delle **frequenze presenti** e ci aiuta a decidere quali far passare e quali eliminare.
#### Valore medio e spettro del segnale a onda quadra
Nel caso di un segnale a onda quadra, l'ampiezza varia fra un valore massimo di 2.5 e minimo di 0.5. Questi valori rappresentano le due estreme ampiezze del segnale. Poichè il semiperiodo del segnale è del 50%, il valore medio si calcola come la media fra 2.5 e 0.5, risultando in 1.5. 
### Spettro del segnale
Nella parte inferiore sinistra della rappresentazione, vediamo lo "spettro del segnale". Lo spettro è la rappresentazione grafica del contenuto frequenziale del segnale, e si ottiene dall'analisi di Fourier. Quando si palra di spettro, si rappresenta sull'asse delle x la frequenza e sull'asse delle y l'ampiezza associata alle armoniche a quelle frequenze. 
La prima barra, posizionata a frequenza 0, rappresenta il "valore medio" del segnale, che abbiamo visto essere 1.5. Successivamente, la prima armonica fondamentale si trova alla frequenza angolare $ω_0$. Questa rappresentaizone è in termini di frequenza angolare, ma possiamo anche convertire facilmente la frequenza angolare in frequenza moltiplicando per $2\pi$
### Armoniche dispari e decrescita dell'ampiezza
Nel caso del segnale a onda quadra, solo le armoniche dispari sono presenti (ad esempio, $h = 1, 3, 5, ...$). Ciò significa che le armoniche pari non contribuiscono alla ricostruzione del segnale. Man mano che $h$ aumenta, l'ampiezza delle armoniche decresce, indicando che le prime armoniche hanno un impatto maggiore nella riproduzione del segnale originale. In pratica, più è alta l'ampiezza di un'armonica, maggiore è il suo contributo nella rappresentazione del segnale. 
Le armoniche con ampiezza minore continuano a essere utili, ma la loro perdita non influirebbe significativamente sull'elaborazione del segnale. Tuttavia, eliminare le prime armoniche o il valore medio comporterebbe la pardita di una parte sostanziale dell'informazione contenuta nel segnale. 
#### Filtraggio delle frequenze
Il filtraggio consiste nel lasciare passare alcune frequenze e nell'eliminare o attenuare le altre. Ad esempio, un "filtr passa-basso" consente alle frequenze basse di passare, mentre elimina quelle alte. Un filtro che permette il passaggio fino a una frequenza di $9\omega_0$ taglierebbe tutte le altre frequenze superiore, ma sarebbe comunque in grado di ricostruire un segnale abbastanza vicino l'originale utilizzando solo le prime quattro armoniche. 
#### Amplificazione e filtraggio
L'amplificazione e il filtraggio sono strettamente correlati. Un amplificatore è un circuito elettronico che amplifica un segnale, ma l'ampiezza con cui amplifica dipende dalla frequenza del segnael. Ad esempio, se un segnale ha un'ampiezza di 2 e viene amplificato 10 volte, diventerà 20, ma questa amplificazione potrebbe variare fra le frequenze basse ed alte. 
L'**analisi di Fourier** permette di rappresentare un segnale nel **dominio della frequenza**, identificando le sue armoniche principali e consentendo operazioni come il filtraggio. Il filtraggio, a sua volta, consente di isolare o rimuovere certe frequenze, migliorando la qualità e l'affidabilità del segnale per l'elaborazione. Amplificazione e filtraggio lavorano insieme per ottimizzare l'elaborazione del segnale, a seconda delle necessità dell'applicazione.
#### Amplificazione e filtraggio delle sequenze
L'amplificazione di un segnael dipende dalla frequenza, e questo implica che l'amplificatore agisce anche come filtro. Amplificare amggiromente alcune frequenze rispetto ad altre significa che le frequenze amplificate meno vengono, di fatto, filtrare. Questo perchè le frequenze che subiscono un'amplificazione minore hanno ampiezza ridotta rispetto a quelel amplificate di più. Quindi, un amplificatore non solo amplifica i segnali, ma tratta le armoniche in modo diverso, amplificandole in misura differente. 
#### Concetto di filtraggio
Tecnicamente, un filtro lascia inalrterate alcune frequenze del segnale, mentre ne attenua altre. Attenuare significa quindi moltiplicare l'ampiezza di una frequenza per un valore infeirore ad 1. Ad esempio, se un segnael viene attenuato a metà, l'ampiezza viene moltiplicata per 0.5. Questo riduce l'ampiezza del segnale, eliminando o attenuando le frequenze indesiderate. Un filtro, dunque, è un componente che seleziona le frequenze di interesse ed attenua o elimina anche quelle che non lo sono. 
#### Amplificatore come filtro
Un amplificatore può essere anche progettato per amplificare diverse frequenze in modo diverso, e ciò permette quidni di selezionare le frequenze rilevanti per una determinata applicaizone. Il progettista elettronico può calibrare un amplificatore di modo da amplificare le frequenze di interesse, attenuando però le altre. Ad esempio, se si progetta un amplificatore per un'applicazione biomedica, è essenziale selezionare le frequenze specifiche del segnale di interesse
### Esempio di segnale ECG
Un segnale ECG (elettrocardiogramma) contiene la maggior parte della sua informazione in un range di frequenze fra le 0.05Hz e 120Hz. Per ricostruire correttamente il segnale ECG, bisogna sommare tutte le componenti armoniche comprese in questo intervallo. In questo caso, il filtro ideale dovrebbe lasciare passare le frequenze in questo range ed eliminare in tutte le altre, di modo da assicurarsi che il segnale in uscita sia il più vicino possibile al segnale ECG originale. 
Tuttavia, se un altro segnale di disturbo, con frequenze comprese nello stesso intervallo, si somma al segnale ECG, diventa più difficile separare il seganle interesse dal rumore. Questo rende la progettazione del filtro molto più complessa. 
### Esempio di segnale EMG
Il **segnale EMG** (elettromiogramma), utilizzato per misurare l'attività muscolare, ha un contenuto informativo che si trova in un range di frequenze compreso tra **5 Hz e 2.000 Hz**. Anche in questo caso, il filtro ideale dovrebbe **lasciare passare** solo le frequenze in questo intervallo, eliminando le altre. La progettazione del filtro e dell'amplificatore dipende sempre dal tipo di segnale che si intende trattare, e nel caso dei segnali biomedici, le frequenze di interesse variano a seconda dell'applicazione.
### Banda passante e progettazione del filtro
Il **range** di frequenze che un filtro lascia passare viene chiamato **banda passante**. Per un segnale come l'EMG, che copre un intervallo di frequenze più ampio rispetto all'ECG, è necessario un filtro con una banda passante più estesa. La banda passante è quella porzione di frequenze che non viene attenuata dal filtro, e la sua ampiezza dipende dal tipo di segnale che si vuole trattare.
In sintesi, l'**amplificatore** e il **filtro** lavorano insieme per selezionare e amplificare solo le frequenze di interesse, eliminando o attenuando quelle indesiderate. La progettazione di questi componenti è fondamentale per garantire che il segnale finale contenga solo l'informazione rilevante per l'applicazione, come nel caso dei segnali **biomedici** come l'ECG o l'EMG. Amplificazione e filtraggio, quindi, vanno di pari passo e sono determinanti per ottenere un segnale chiaro e privo di disturbi.
#### Frequenza della banda passante e banda di stop
Le **frequenze** che si trovano al di fuori della **banda passante** di un filtro fanno parte della **banda di stop**, ovvero la gamma di frequenze che il filtro deve attenuare o eliminare. Questo concetto è cruciale per la progettazione di sistemi elettronici, e sebbene possa sembrare complesso, è importante capire la distinzione tra la banda di frequenze che vogliamo lasciare inalterata (banda passante) e quelle che dobbiamo filtrare (banda di stop).
#### Funzione di trasferimento
Concetto chiave in questo contesto è la funzione di trasferimento. Questa è la relazione matematica che lega l'output di un sistema al suo input. Nel caso di un filtro la funzione di trasferimento si rappresenta come guadagno del filtro in funzione della frequenza. Il guadagno indica quanto un segnale viene amplificato o d attenuato. Ad esempio, un guadagno di 1 significa che il segnale passa inalterato, mentre un guadagno di 0 implica che il segnale viene completamente eliminato. 
##### Esempio di funzione di trasferimento di un filtro
Consideriamo un filtro progettato per lavorare su segnali con frequenze comprese tra **5 Hz e 2000 Hz**. Idealmente, la funzione di trasferimento dovrebbe avere un guadagno di **0** per le frequenze inferiori a 5 Hz e superiori a 2000 Hz, e un guadagno di **1** per le frequenze comprese tra questi due valori. Ciò significa che il filtro lascia passare senza modifiche le frequenze nella banda passante, mentre elimina quelle al di fuori.
Nella realtà, non è possibile ottenere un filtro con una risposta così netta e "squadrata"; le transizioni tra le bande non sono così brusche. Tuttavia, il principio rimane lo stesso: la **banda passante** rappresenta l'intervallo di frequenze che il filtro lascia passare, mentre la **banda di stop** include quelle che attenua.
### Importanza del contenuto frequenziale del segnale
Per poter progettare correttamente un sistema elettronico o filtro, è fondamentale conoscere il contenuto frequenziale del segnale che si vuole trattare. Ogni segnale ha un certo numero di armoniche e frequenze che trasportano l'inofrmaizone. un progettista deve quindi sapere in quale range di frequenze si trova l'informazione rilevante e progettare il sistema anche in modo da agire principalmente su quel range, eliminando le frequenze che non contengono un'informaizone utile. 
#### Relazione fra input e output: guadagno
Il **guadagno** è un parametro che indica la relazione tra **output** e **input** in un sistema. Se il guadagno è **1**, l'output sarà uguale all'input. Se il guadagno è **0**, l'output sarà **0** e il segnale sarà eliminato. In un amplificatore, il guadagno può variare notevolmente, fino a valori come **10.000** o più, per amplificare segnali deboli come quelli bioelettrici.
#### Esempio di amplificazione del seganle EMG
Alcuni segnali bioelettrici, come quelli ottenuti dal corpo umano, hanno ampiezze molto piccole. Esempio tipico del segnale è l'EMG (elettromiogramma), la cui ampiezza può variare fra 0.1 e 5 microvolt (1 microvolt = $10^{-6}$ volt). 
Questi segnali sono così deboli che, senza amplificazione, sarebbero inutilizzabili. Ad eseempio, se un segnale EMG ha un'ampiezza di 1 microvolto e viene amplificato di $10^6$, l'ampiezza finale sarà 1 volt, livello di tensione accettabile per la conversione ed elaborazione del segnale. 
#### Necessità dell'amplificazione
Prima di convertire e elaborare segnali come l'EMG, è indispensabile **amplificarli**. Poiché i segnali bioelettrici hanno ampiezze così piccole, un qualsiasi disturbo presente nel sistema potrebbe sovrastare completamente il segnale di interesse. Amplificando il segnale, si rende possibile una successiva elaborazione corretta, poiché il segnale sarà abbastanza grande da distinguersi dai disturbi.
In sintesi, la **rappresentazione dei segnali nel dominio della frequenza** è essenziale per comprendere come trattare i segnali elettronici. Attraverso concetti come la **funzione di trasferimento**, il **guadagno** e il **filtraggio**, possiamo progettare sistemi che isolano le frequenze di interesse, amplificano i segnali deboli e attenuano o eliminano le frequenze indesiderate. L'amplificazione è particolarmente importante per segnali bioelettrici, che richiedono di essere ingranditi per poter essere utilizzati in modo efficace.
#### Importanza della conoscenza del contenuto frequenziale
E' importante comprendere il contenuto frequenziale di un segnael per due motivi principali:
1. Dobbiamo sapere quale informazione viene trasportata dal segnale
2. Dobbiamo conoscere in quale range di frequenze si trovano le armoniche con ampiezza maggiore, ovvero quelle che contribuiscono di più alla ricostruzione del segnale nel dominio della frequenza. 
Le armoniche hanno un'ampiezza maggiore sono quelel che "pesano" di più nella rappresentazione del segnale. Questo è fondamentale perchè ogni sistema elettronico si comporta in modo diveros a seconda delle frequenze. Perciò, quando sappiamo in quali frequenze si trova l'informazione rilevante, possiamo progettare il sistema di modo da elaborare e far passare solo quelle frequenze, attenuando o eliminandone altre. 
## Diagrammi a blocchi per la rappresentazione dei sistemi
Un modo per rappresentare un sistema elettroncio è utilizzare un diagramma a blocchi. Questo tipo di rappresentazione ci aiuta a identificare facilmente i componenti principali del sistema, anche se non conosciamo esattamente come ogni blocco funzioni internamente. Il diagramma a blocchi ci permette anche di visualizzare come fluisce l'informazione attraverso il sistema, tramite le frecce che indicano la direzione del flusso. 
### Esempio: unità di controllo del motore
Esempio pratico di diagramma a blocchi è la "centralina di controllo del motore" di un'auto. In questo diagramma, possiamo vedere diversi blocchi come l'alimentazione (power star flyer), i sensori di alta temperatura e unità di controllo del motore (indicato come EQ). Inoltre, vi sono componenti come la bobina e il distributore. 
Le frecce che collegano i vari blocchi rappresentano il flusso di energia o informazione. Ad esempio, l'alimentatore è collegato all'unità di controllo e alla bobina, e la frecci ache parte dall'alimentatore indica che fornisce energia a questi blocchi. In questo caso, l'alimentatore è considerato la sorgente di energia, mentre i blocchi che ricevono l'alimentazione ne rapppresentano il carico. 
#### Flusso di informazione dai sensori all'unità di controllo
Le frecce che vanno dai sensori all'unità di controllo rappresentano il flusso di informazione. I sensori rilevano una grandezza fisica, la convertono poi in un segnale elettrico e inviano il segnale all'unità di controllo. In questo contesto, i sensori sono la sorgente dell'informazione, mentre l'unità di controllo rappresenta il carico, ovvero il blocco che riceve il segnale. 
#### Interazione fra i blocchi
In altre parti del diagramma, come la connessione fra l'unità di controllo e la bobina, il flusso di informazione procede sempre da sinistra a destra. In questo caso, l'unità di controllo agisce come sorgente e la bobina come carico, poichè la bobina riceve l'informazione dall'unità di controllo. 
Il **diagramma a blocchi** permette di visualizzare in modo chiaro le relazioni tra i componenti di un sistema elettronico. Aiuta a identificare i **blocchi principali**, come fluisce l'informazione o l'energia, e quali blocchi fungono da sorgenti o carichi. Questa rappresentazione è fondamentale per comprendere la struttura e il funzionamento di sistemi complessi come le unità di controllo del motore.
#### Flusso di energia e informazione nei blocchi
In un sistema elettronico, ogni blocco vede il blocco precedente come una sorgente di energia o informazione, e il blocco successivo come carico. Questo flusso può essere lineare, ma nei sistemi più complessi può anche includere frecce che tornano indietro, rappresentando il controllo, o retroazione. 
La secnoda è utilizzata per regolare il sistema e riavviare il flusso di informazioni basandosi su feedback. 
#### Esempio di funzionamento del sistema
Consideriamo un sistema con un **alimentatore** che fornisce energia alla **centralina** e alla **bobina**. I **sensori** rilevano informazioni fisiche, come la temperatura, e le trasmettono sotto forma di segnali elettrici all'**unità di controllo**. L'unità di controllo, alimentata dall'alimentatore e basata sui segnali dei sensori, decide se accendere o meno la bobina, controllando così il funzionamento del sistema.
In questo contesto:
- I **sensori** sono le **sorgenti** di informazione e non sono carichi di nessun altro blocco.
- L'**unità di controllo** è il **carico** dei sensori, poiché riceve i loro segnali, ed è a sua volta **sorgente** per la bobina.
- La **bobina** è il **carico** finale dell'unità di controllo.
#### Diagramma a blocchi: aiuto intuitivo
Anche senza conoscere i dettagli tecnici di ciascun componente, come la bobina, il **diagramma a blocchi** fornisce una visione intuitiva di come funziona il sistema. Le **frecce** indicano le relazioni tra i blocchi, mostrando il flusso di energia o informazione. Questo aiuta a comprendere le **interdipendenze** tra i vari componenti e come funzionano insieme.
#### Esempio di sistema elettronico semplificato
Consideriamo ora un sistema elettronico più semplice con tre blocchi principali:
1. **Sensore**
2. **Blocco centrale** (composto da componenti elettrici ed elettronici)
3. **Attuatore**
In questo caso, il **sensore** è la **sorgente** del sistema e l'**attuatore** è il **carico** finale. Il collegamento tra questi blocchi è costituito da un circuito che, anche se non dettagliato, è composto da elementi come sorgenti di tensione, resistenze e condensatori, i quali determinano il modo in cui i blocchi interagiscono.
#### Complessità dei sistemi elettronici
I sistemi elettronici possono variare in complessità. Un esempio semplice è un sistema formato da un microfono, un amplificatore e un altoparlante. Tuttavia, i sistemi più complessi richiedono l'uso di più **moduli** o **sottomoduli** per funzionare correttamente. Nel diagramma di esempio, il **blocco centrale** è costituito da tre sottomoduli, ciascuno con funzioni specifiche.
#### Definizione di sorgente e carico
La distinzione tra **sorgente** e **carico** dipende dalla relazione tra i blocchi. Un blocco che si trova a monte è considerato una **sorgente**, mentre il blocco successivo, che riceve il segnale o l'energia, è il **carico**. Nel caso di un sistema elettronico, il **sensore** è generalmente considerato la sorgente, poiché è il primo blocco che si interfaccia con il mondo reale e non riceve segnali da altri blocchi. Possiamo pensare al sensore come al **carico della realtà**, poiché raccoglie le informazioni dal mondo fisico.
## Architettura generale di un sistema elettronico
Si vede l'architettura generale di un sistema elettronico. Tuttavia, non tutti i sistemi includono tutti i blocchi presenti in questo schema. Alcuni sistemi eletttronici possono essere più semplici, mentre altri possono essere anche più complessi. Nel nostro diagramma, il mondo reale (analogico) è il punto d'ingresso del sistema, e il seganle di partenza è un segnale analogico che varia nel tempo, indicato con $x_a(t)$. Il seganel può essere una grandezza fisica come la temperatura, la pressione o un seganel bioelettrico prelevato da un paziente. 
### Sensore: trasduttore di input
Il primo blocco nel sistema è il **sensore**, noto anche come **trasduttore di input**. Un trasduttore è un dispositivo che riceve una **grandezza fisica** in input e la converte in una grandezza fisica differente. In questo caso, il sensore trasforma una grandezza fisica in un **segnale elettrico**, perché i **segnali elettrici** sono più **facili da elaborare**, **trasmettere** e **memorizzare** rispetto alle grandezze fisiche. Dopo il sensore, abbiamo un **segnale elettrico analogico**, rappresentato come una **tensione** o una **corrente**.
### Circuito di condizionamento del segnale
Dopo il sensore, il segnale elettrico passa attraverso un **circuito di condizionamento del segnale**, che opera ancora nel **dominio analogico**. Il ruolo di questo circuito è di **amplificare** e **filtrare** il segnale. L'**amplificazione** aumenta l'ampiezza del segnale, mentre il **filtraggio** tratta le diverse frequenze del segnale in modo diverso: alcune frequenze vengono amplificate, altre attenuate. Questo processo è fondamentale per isolare il **segnale di interesse** dalle interferenze o disturbi presenti.
In uscita dal circuito di condizionamento, abbiamo ancora un **segnale analogico**, ma modificato rispetto a quello di ingresso. Il segnale potrebbe avere un'**ampiezza maggiore** grazie all'amplificazione e un **contenuto frequenziale** differente, poiché alcune frequenze sono state trattate in modo diverso. A questo punto, l'**obiettivo** è eliminare i disturbi e conservare solo il segnale utile per l'elaborazione.
### Conversione da analogico a digitale
Una volta che il segnale è stato condizionato, si procede alla **conversione da analogico a digitale**. Questa operazione permette di trasformare il segnale analogico filtrato e amplificato in un **segnale digitale**, pronto per l'elaborazione successiva. La conversione viene eseguita da un modulo che comprende diversi **sottomoduli**, ognuno con funzioni specifiche.
L'architettura di un sistema elettronico parte dal mondo reale, dove un **segnale fisico** viene convertito da un **sensore** in un segnale elettrico. Questo segnale elettrico passa poi attraverso un **circuito di condizionamento**, dove viene amplificato e filtrato per rimuovere i disturbi, e infine viene convertito in un segnale digitale per ulteriori elaborazioni. Questa catena di processi è essenziale per garantire che solo il **segnale di interesse** venga elaborato e che eventuali interferenze vengano eliminate.
### Modulo di elaborazione del segnale
Il modulo di elaborazione del segnale è composto da tre blocchi principali:
1. Convertitore analogico-digitale (ADC)
2. Convertitore digitale-analogico (DAC)
3. Unità centrale di elaborazione
Quando il sistema passa dal dominio analogico a quello digitale, l'ADC converte il segnael analogico in un segnale digitale discreto. Successivamente, il segnale digitale viene elaborato dall'unità centrale, che effettua operazioni logiche aritmetiche, come somme e moltiplicazioni, utilizzando funzioni logiche come AND, OR e XOR. Alla fine dell'elaborazione, il sistema restituisce anche un segnale digitale. 
#### Conversione da digitale ad analogico
Se l'output del sistema è destinato a un attuatore, che opera nel mondo fisico-analogico, è necessario convertire nuovamente il segnale digitale in un segnale analogico. Il DAC svolge questa conversione, trasformando il segnale elaborato in un segnael elettrico analogico, che viene poi inviato all'attuatore. 
L'attuatore, a sua volta, converte il segnale elettrico in una grandezza fisica. Ad esempio, un attuatore di luce potrebbe ricevere un segnale elettrico e modulare l'intensità della luce emessa. In questo modo, il sistema ritorna al mondo analogico da cui era partito, trasformando un segnale fisico come la luce o il suono. 
### Intera catena del sistema elettronico
L'architettura descrive la catena completa di un sistema elettronico, che inizia con un segnale fisico analogico (ad esempio, temperatura o pressione), per poi convertirlo in un segnale elettrico, lo elabora in digitale e infine lo trasforma di nuovo in un segnale fisico. Questo flusso viene rappresentato attraverso un diagramma a blocchi, dove le frecce indicano il flusso dell'informazione fra i vari componenti del sistema. 
### Ruolo dei vari blocchi
- **Sensore**: Il primo blocco, che funziona come un **trasduttore**. Converte una grandezza fisica in un segnale elettrico.
- **Circuito di Condizionamento**: Amplifica e filtra il segnale elettrico, preparando il segnale per la conversione analogico-digitale.
- **ADC**: Converte il segnale elettrico analogico in digitale.
- **Unità di Elaborazione**: Elabora il segnale digitale con operazioni logiche e aritmetiche.
- **DAC**: Converte il segnale digitale elaborato in un segnale elettrico analogico.
- **Attuatore**: Trasforma il segnale elettrico in una grandezza fisica.
### Caratteristiche del sensore
Un buon sensore deve avere alcune caratteristiche fondamentali come:
- Sensibilità: deve essere sensibile alla grandezza fisica che si vuole rilevare, minimizzando la sensibilità ad altre grandezze
- Accuratezza: deve fornire una misura precisa della grandezza fisica reale, ad esempio temperatura
- Precisione: deve essere in grado di riprodurre la stessa misura anche in condizioni identiche. Se misura 15 gradi una volta, deve dare lo stesso valore in misurazioni successive. 
L'architettura di un sistema elettronico segue una catena ben definita: parte da un **segnale fisico analogico**, lo converte in un segnale elettrico, lo elabora nel dominio digitale e, infine, lo trasforma di nuovo in un segnale fisico. Ogni blocco del sistema ha un ruolo specifico, e il **diagramma a blocchi** aiuta a visualizzare il flusso di informazioni tra questi blocchi. Inoltre, la progettazione di un buon sensore richiede attenzione alla sua sensibilità, accuratezza e precisione per garantire risultati affidabili.
#### Altre caratteristiche
Un **sensore** può avere diverse caratteristiche, come **accuratezza** e **precisione**, che sono fondamentali per il suo funzionamento. Ad esempio, un sensore potrebbe non essere accurato e non rilevare esattamente la temperatura reale, ma potrebbe comunque essere **preciso** se fornisce sempre lo stesso valore in condizioni stabili, anche in assenza di variazioni della grandezza fisica.
Oltre a queste qualità, un sensore dovrebbe essere **compatto** e il meno invasivo possibile. Questo aspetto è particolarmente importante nei **dispositivi indossabili** o **wearable devices**, ampiamente utilizzati in ambito medico. Tali dispositivi devono essere **comodi da indossare**, non invasivi e adattarsi perfettamente alla forma del corpo umano, come nel caso di una **patch biomedicale**.
#### Efficienza energetica e sensibilità
Dal punto di vista energetico, un sensore deve essere **efficiente**, consumando il meno possibile. Inoltre, è importante che il sensore sia **sensibile**, ma non confondere la sensibilità con la **selettività**. Un sensore **selettivo** rileva solo la grandezza fisica di interesse, mentre un sensore **sensibile** è in grado di rilevare anche piccole variazioni della grandezza fisica.
La sensibilità è descritta matematicamente come la **derivata** dell'uscita rispetto all'ingresso. Un sensore con una derivata più alta è più sensibile, poiché una piccola variazione dell'ingresso provoca una variazione significativa dell'uscita. La **funzione di trasferimento** di un sensore rappresenta questa relazione tra ingresso e uscita. Se il grafico della funzione ha una maggiore **pendenza**, significa che il sensore è più sensibile.
#### Invecchiamento
Oltre a sensibilità, accuratezza e precisione, un buon sensore deve avere un **tempo di vita** lungo. I dispositivi elettronici tendono a degradarsi con il tempo, un processo chiamato **invecchiamento**. Ad esempio, un dispositivo può funzionare perfettamente quando esce dalla fabbrica, ma le sue prestazioni calano nel tempo, come accade per la batteria di uno smartphone. Questo è un aspetto importante da considerare nella progettazione di sensori.
#### Classificazione dei sensori
Un modo comune per classificare i sensori è in base alla **grandezza fisica** che misurano. Ad esempio:
- **Sensori di luce**: misurano la luminosità.
- **Sensori di temperatura**: rilevano la temperatura.
- **Sensori di forza**: misurano la forza applicata.
Anche se questi sensori possono sembrare lontani dalle applicazioni quotidiane, in realtà sono ampiamente utilizzati in diversi settori, come la medicina e l'industria.
I **sensori** possono misurare una vasta gamma di grandezze fisiche, come la **forza**, l'**apertura**, il **movimento**, lo **spostamento** o il **suono**. In ambito medico, questi dispositivi vengono definiti **trasduttori fisiologici**, poiché rilevano grandezze fisiche di interesse, ad esempio per il **sistema cardiovascolare** o **respiratorio**. Alcuni sensori possono essere utilizzati per rilevare variazioni di temperatura o altre grandezze fisiche specifiche.
#### Esempi di sensori
Per un sensore di temperatura elettronico, si utilizza un componente che varia una proprietà elettrica in base alla temperatura. Ad esempio, una resistenza può cambiare il proprio valore in funzione della temperatura, permettendone così di misurare elettricamente la stessa. Un sensore di luce, invece, utilizza una componente che varia la propria corrente o tensione a seconda dell'illuminazione: principio simile a quello delle celle solari, che convertono la luce solare in energia elettrica
### Circuito di condizionamento del segnale
Il circuito di condizionamento del segnale ha il compito di preparare il segnale per la sua successiva elaborazione. Questo blocco amplifica e filtra il segnale di modo da renderlo più adatto a moduli successivi. Condizionare un segnael significa, ad esempio, eliminarne i disturbi e amplificare le frequenze di interesse, di modo che il segnale possa essere memorizzato ed elaborato facilmente. Il processo è particolarmente importante quando si ha a che fare con segnali complessi che contengono molte frequenze. 
#### Esempio di segnale ed armoniche
Il **circuito di condizionamento del segnale** ha il compito di preparare il segnale per la sua successiva elaborazione. Questo blocco amplifica e filtra il segnale per renderlo più adatto ai moduli successivi. **Condizionare un segnale** significa, ad esempio, eliminare i disturbi e amplificare le frequenze di interesse, in modo che il segnale possa essere memorizzato ed elaborato facilmente. Questo processo è particolarmente importante quando si ha a che fare con segnali complessi che contengono molte frequenze.
I sensori rappresentano il primo blocco di un sistema elettronico e trasformano grandezze fisiche in segnali elettrici. Dopo la rilevazione, il **circuito di condizionamento** del segnale prepara il segnale per la sua elaborazione, amplificando le frequenze di interesse e filtrando il rumore. Questo processo è fondamentale per garantire che i blocchi successivi possano elaborare il segnale in modo efficiente.
#### Condizionamento del segnale ed amplificazione
Quando un segnale è costiuito da una somma di due sinusoidi con ampiezze e frequenze differenti, come nel nostro esempio, il primo segnale rappresenta il segnale di interesse, mentre il secondo rappresenta un disturbo o rumore. In questi casi, il circuito di condizionamento dove attenuare la frequenza del segnale indesiderato e amplificare o lasciare passare il segnale di interesse
#### Esempio di amplificazione
Immaginiamo di progettare un amplificatore che:
- Amplifica il segnale di interesse di 10 volte
- Amplifica il segnale di disturbo con un fattore minore, ad esempio 2 volte.
Dopo l'amplificazione, il segnale di interesse, che inizialmente aveva un'ampiezza di 5, sarà amplificato fino a 50, mentre il disturbo, inizialmente con ampiezza di 2, sarà amplificato a 4. Il rapporto fra le due ampiezze era 5:2 (2.5), prima dell'amplificazione, ma diventa 50:2 (12.5) dopo l'amplificazione. 
Questo significa che, dopo condizionamento, il segnale di interesse è molto più distinguibile rispetto al rumore, perchè la sua ampiezza è aumentata in modo più significativo. 
#### Funzione di trasferimento ed amplificazione ideale
L'amplificazione ideale prevederebbe la completa eliminazione del disturbo, moltiplicando il segnale indesiderato per 0. Tuttavia, nella realtà, non è possibile ottenere una funzione di trasferimento perfettamente squadrata. Acnhe se amplifichiamo un disturbo, facciamo comunque un'operazione vantaggiosa se il segnale di interesse viene amplificato molto più rispetto al disturbo. Questo rende il segnale finale più ampio e facile da distinguere. 
##### Importanza dell'amplificazione
L'amplificazione è importante non solo per filtrare e rendere più grande il segnale di interesse rispetto al disturbo, ma anche per preparare il segnale alla conversione analogico-digitale. In molti casi, i segnali che rileviamo hanno ampiezze molto piccole, come ad esempio i segnali EMG, che possono avere ampiezze nell'ordine di microvolt ($10^{-6}$ volt). Amplificare questi segnali è essenziale per poterli convertire ed elaborare nel dominio digitale. 
#### Amplificazione e sensibilità del sistema
L'amplificazione migliora anche la sensibilità di un sistema. Se prendiamo come esempio un sesore, la funzione di trasferimento di un sensore descrive la relazione fra ingresso e uscita. Amplificando l'uscita, aumentiamo la sensibilità, poichè una piccola variazione dell'integresso provoca una variazione più grande nell'uscita.
Si immaginino due funzioni di trasferimento:
1. La prima rappresenta l'uscita reale del sensore
2. La seconda rappresenta al stessa uscita dopo amplificazione
La seconda notiamo avere una pendenza maggiore, indicando sensibilità maggiore, perchè una variaizone all'ingresso provoca una risposta amplificata. 
#### Amplificazione in ambito medico
Nell'**ambito medico**, l'amplificazione è fondamentale per due motivi:
1. I **segnali bioelettrici**, come quelli EMG, sono molto piccoli e devono essere amplificati per poter essere utilizzati.
2. L'amplificazione migliora la **sensibilità** del sistema, rendendo il segnale più leggibile e interpretabile.
##### Elettrodi e preamplificazione
Un **elettrodo**, in sostanza, è un **sensore** che viene utilizzato per prelevare un **segnale bioelettrico**, come quello rilevato da una pasta conduttiva posta su un paziente. Solitamente, l'elettrodo viene collegato a un **circuito di amplificazione** per potenziare il segnale. Gli **elettrodi preamplificati**, invece, integrano già un **circuito di condizionamento** del segnale, in modo che l'amplificazione avvenga direttamente sull'elettrodo stesso, rendendo il segnale più chiaro e riducendo i disturbi.
Agire direttamente vicino alla fonte del segnale è preferibile, perchè trasportare un segnale lungo un filo elettrico può anche aggiungere disturbi o perdite di intensità. Per esempio, durante il trasporto, possono aggiungersi anche interferenze dell'ambiente circostante, come quelle generate da dispositivi elettronici vicini, riducendo la qualità del segnale originale. 
##### Conversione analogico-digitale
Dopo aver amplificato e filtrato il segnale analogico, si procede con la conversione analogico-digitale tramite convertitore ADC. Questo circuito trasforma il segnale elettrico analogico in un segnale digitale. Tuttavia, non tutti i sistemi richiedono questo passaggio, specialmente in alcuni sistemi uadio o altri dispositivi analogici. La conversione è necessaria se si vuole utilizzare un sistema di elaborazione digitale, ma in alcuni casi l'elaborazione può essere fatta completamente nel dominio analogico. 
#### Vantaggi del mondo digitale
Nonostante la conversione comporti alcuni svantaggi, come l'aggiunta di nuovi componenti al sistema e possibile perdita di informazione (nota come "errore di quantizzazione"), i vantaggi del mondo digitale superano di gran lunga questi problemi. L'elaborazione digitale è più semplice ed efficiente dal punto di vista energetico rispetto elaborazione analogica. Ad esempio, sommare due segnali digitali è molto più semplice rispetto la somma di segnali analogici. 
#### Riduzione del rumore
Una delle principali sfide nella progettazione di sistemi elettronici è la gestione del **rumore**. Dopo la **conversione analogico-digitale**, l'influenza del rumore è ridotta, rendendo più affidabile l'elaborazione dei segnali. Il rumore è inevitabile in qualsiasi sistema elettronico, poiché anche i **componenti elettronici** stessi generano disturbi. Tuttavia, lavorando nel dominio digitale, possiamo gestire meglio questi **disturbi** e minimizzare il loro impatto sul segnale di interesse.
#### Conversione analogico-digitale e rumore
Una delle tecniche principali per contrastare il **rumore** in un sistema elettronico è la **conversione da analogico a digitale**. Un **convertitore ADC** prende un segnale analogico continuo e lo trasforma in un **segnale discreto** digitale. La precisione di questa conversione dipende dal **numero di bit** utilizzati. Ad esempio, un segnale digitale a **1 bit** potrebbe solo distinguere due stati (0 e 1), quindi una temperatura verrebbe rappresentata con scarsa accuratezza. Aumentando il numero di bit, miglioriamo la **precisione** della rappresentazione digitale del segnale.
##### Numero di bit e la precisione
Aumentare il numero di bit di un convertitore digitale permette di **migliorare la precisione** con cui possiamo rappresentare un segnale, ma comporta un maggiore utilizzo di **circuiti digitali più complessi** e **potenti**. C'è un limite fisico e pratico all'aumento del numero di bit, infatti la maggior parte dei computer e laptop moderni utilizzano **64 bit**, e non esistono dispositivi comuni che lavorano con migliaia di bit.
Il numero di bit necessario dipende dall'**applicazione**. Ad esempio, per sensori che non richiedono una precisione elevata, come quelli utilizzati in dispositivi di consumo generici, bastano **4-8 bit**. Tuttavia, in ambiti in cui la **precisione è vitale**, come in campo medico, potrebbero essere necessari **10, 20 o 40 bit** per garantire la massima accuratezza.
#### Compromessi fra qualità e costo
Un altro fattore da considerare è il **costo**. Più bit utilizziamo, maggiore è la precisione, ma anche il costo del dispositivo aumenta. Il compromesso tra **costo e qualità** dipende dall'applicazione. In un contesto medico, dove la precisione è fondamentale per la salute del paziente, può valere la pena investire di più in un convertitore digitale. Al contrario, in applicazioni meno critiche, come il controllo della temperatura in una stanza, si può optare per soluzioni più economiche con minore accuratezza.
#### Applicazioni critiche e scelte di precisione
In applicazioni critiche, come i **sistemi elettronici di controllo spaziale**, dove ogni errore potrebbe essere fatale, il costo diventa secondario rispetto alla **precisione** e all'**accuratezza**. Ad esempio, spendere 300 euro per un convertitore analogico-digitale di alta precisione per un **sistema di controllo di una navicella spaziale** è considerato accettabile. Al contrario, per applicazioni meno cruciali, è più sensato optare per soluzioni più economiche, bilanciando costi e prestazioni in base alle necessità.
### Conversione ed elaborazione digitale
Quando un segnale viene **convertito da analogico a digitale** tramite un **convertitore ADC (Analog to Digital Converter)**, è pronto per essere elaborato in modo digitale. Questo passaggio è essenziale perché l'elaborazione digitale è **più efficiente** e offre maggiore **immunità al rumore** rispetto all'elaborazione analogica. Una volta convertito, il segnale può essere processato da un **calcolatore digitale**, che può essere un **microcontrollore** (unità di elaborazione più semplice) o un **microprocessore** (unità più complessa).
#### Elaborazione di segnali digitali
laborare un segnale digitalmente significa eseguire **operazioni logico-aritmetiche** sui dati digitali rappresentati sotto forma di bit. Ad esempio, possiamo fare operazioni come:
- **NOT**: inversione del segnale (se l'input è 0, l'output sarà 1 e viceversa).
- **AND, OR**: operazioni logiche tra segnali.
- **Somma e moltiplicazione**: operazioni aritmetiche complesse.
L'insieme di queste operazioni consente di **tradurre** digitalmente la **funzionalità** che il sistema deve implementare. Per esempio, in un'**unità di controllo di un motore**, il sistema potrebbe eseguire una serie di operazioni per decidere se **accendere o spegnere** il motore in base ai dati provenienti dai sensori, come il sensore di temperatura.
#### Esempio di funzionamento: centralina di controllo
Immaginiamo una **centralina di controllo** che monitora la temperatura dell'acqua del motore. Se il sensore rileva un aumento anomalo della temperatura, la centralina potrebbe inibire l'accensione del motore. In questo caso, viene eseguita un'operazione di **comparazione**: se la temperatura supera una certa soglia, la centralina segnalerà l'anomalia al guidatore tramite un **display** o un **allarme luminoso**.
#### Memorizzazione ed elaborazione dei dati
I dati elaborati digitalmente possono:
- Attivare un attuatore per eseguire un'azione fisica
- Essere visualizzati su display
- Essere memorizzati in una memoria elettronica
Esistono due tipi principali di memorie
- Memoria volatile, più veloce, ma perde i dati quando il sistema viene spento
- Memoria non volatile: più lenta, ma conversa i dati anche dopo lo spegnimento (come disco rigido)
#### Trasmissione dei dati
Oltre a essere memorizzati, i dati elaborati possono essere **trasmessi** a distanza tramite **internet** o altri **protocolli di comunicazione** (wireless o cablati). Questo è utile in applicazioni di **controllo remoto**, dove l'operatore non si trova fisicamente vicino al sistema di controllo.
##### Sistemi elettronici in ambito biomedicale
Quando ci si confronta con un sistema elettronico, specialmente in ambito biomedicale, è utile conoscere il funzionamento interno, poichè offre un valore aggiunto alla comprensione complessiva. Nel corso, verranno mostrati esempi di schede elettroniche, come Arduino, utili anche per principianti. 
Quesot è un piccolo computer con unità di elaborazione e memoria, che consente di realizzare applicazioni di controllo ed elaborazione di sistemi elettronici anche complessi. 
### Ruolo dell'attuatore
Alla fine di un sistema elettronico, l'output solitamente va a un **attuatore**, l'ultimo blocco del sistema. L'attuatore è un dispositivo che riceve un **segnale elettrico** (di solito **analogico**) e produce un **output fisico**, come movimento, luce o calore. Tuttavia, poiché il sistema può lavorare in digitale, è necessaria una **conversione da digitale ad analogico (DAC)** per poter interfacciare l'attuatore con il resto del sistema.
#### Esempi di attuatore
Gli attuatori possono essere usati in vari ambiti, incluso il **medico**. Per esempio:
- **Termostati**: controllano il riscaldamento o il raffreddamento in base al segnale ricevuto.
- **Robot chirurgici**: agiscono sulla base di segnali ricevuti dai sensori per compiere movimenti precisi.
- **Pacemaker**: invia impulsi elettrici al cuore per regolarne il battito.
#### Sensori ed attuatori nel corpo umano
Facendo un'analogia con il corpo umano, si possono identificare i **sensori** e gli **attuatori** naturali. Gli **occhi** e le **orecchie** sono esempi di sensori, poiché raccolgono informazioni dall'ambiente, mentre le **braccia** sono attuatori, poiché eseguono azioni fisiche. In alcuni casi, come le mani, possono funzionare sia da sensori che da attuatori.
#### Classificazione degli attuatori
Gli attuatori possono essere classificati in base alla **grandezza fisica** su cui operano:
- **Attuatori di luce**: emettono luce in risposta a un segnale elettrico.
- **Attuatori di movimento**: controllano il movimento meccanico.
- **Attuatori di temperatura**: regolano la temperatura.
##### Caso del pacemaker
Il **pacemaker** è un esempio di sistema elettronico complesso che combina sensori, unità di elaborazione e attuatori. Il sensore monitora il battito cardiaco, l'unità di elaborazione decide se e come inviare impulsi elettrici, e l'attuatore, tramite fili collegati al cuore, regola il ritmo cardiaco. Il pacemaker, quindi, è un esempio chiaro di come sensori e attuatori lavorano insieme in un sistema elettronico per una funzione vitale.
### Sistemi elettronici biomedicali
In un tipico **sistema biomedicale** di diagnostica, come un elettrocardiografo, l'elemento di interesse è il **paziente**. Il sistema preleva segnali bioelettrici dal corpo umano, che diventano il punto di partenza per l'elaborazione. Ecco una panoramica generale dell'architettura e dei passaggi principali.
#### 1. Sensore (trasduttore di input)
Il sistema inizia con un **sensore** che raccoglie una grandezza fisica dal paziente, come la pressione sanguigna o l'elettrocardiogramma (ECG). Questo sensore converte la quantità fisica in un segnale elettrico, come corrente o tensione. I sensori in ambito biomedicale sono vari e possono misurare diverse grandezze come:
- **Flusso del sangue**
- **Pressione sanguigna**
- **Elettrocardiogramma (ECG)**
- **Ossimetria** (livello di ossigeno nel sangue)
I segnali bioelettrici, come l'**ECG** o l'**elettroencefalogramma (EEG)**, sono già segnali elettrici, ma sono molto deboli, quindi necessitano di essere **amplificati** e **filtrati**.
#### 2. Blocco di condizionamento del segnale
A valle del sensore troviamo il **blocco di condizionamento**, responsabile di:
- **Amplificare** i segnali bioelettrici deboli
- **Filtrare** il rumore per isolare il segnale di interesse
Questo passaggio è essenziale per ottenere dati utilizzabili per la diagnosi.
#### 3. Elaborazione e conversione del segnale
Se il sistema lavora in digitale, dopo il condizionamento è necessaria la **conversione analogico-digitale (ADC)**. In questa fase, il segnale analogico viene digitalizzato per essere elaborato da un **calcolatore digitale** o **microcontrollore**, che può effettuare operazioni logiche o aritmetiche sul segnale.
#### 4. Visualizzazione e memorizzazione dei dati
Una volta elaborato, il segnale può essere visualizzato su un **display** per consentire al medico di interpretarlo. Inoltre, è possibile che i dati vengano **memorizzati** per una successiva analisi, tipico nei laboratori medici, dove il **tecnico** esegue la misurazione e il **medico** interpreta i dati successivamente.
#### 5. Trasmissione dei dati
In alcuni sistemi biomedicali, soprattutto nel contesto della **telemedicina**, i dati raccolti possono essere trasmessi a distanza tramite protocolli di comunicazione, consentendo diagnosi o consultazioni remote.
### Classificazione dei sistemi elettronici biomedicali
I sistemi elettronici biomedicali possono essere classificati in base all'applicazione. Alcuni esempi includono:
- **Sistemi di monitoraggio** (come ECG o EEG)
- **Strumenti diagnostici** (come apparecchiature per la risonanza magnetica o la radiografia)
- **Sistemi terapeutici** (come i pacemaker o le pompe di insulina)
#### 1. Strumenti di misura, registrazione e monitoraggio
Questi sistemi vengono impiegati principalmente a scopo diagnostico e includono:
- **Elettrodi**: Sensori utilizzati per rilevare segnali bioelettrici.
- **Sensoristica Biomedicale**: Include sensori di temperatura, pressione, forza, movimento, ecc.
- **Sistemi di Registrazione e Monitoraggio**: Questi dispositivi monitorano i dati del paziente in tempo reale o differito, come ad esempio sistemi per il monitoraggio costante dei parametri vitali.
#### 2. Sistemi di imaging
Questi sistemi forniscono una **ricostruzione visiva** del corpo umano, tipicamente dell'interno del corpo. Alcuni esempi:
- **Radiografia** (raggi X)
- **Tomografia**
- **Imaging a Ultrasuoni**
- **Imaging Termico**
Questi sistemi si distinguono per il **principio di funzionamento** utilizzato. Ad esempio, la radiografia sfrutta i raggi X, mentre i sistemi a ultrasuoni usano onde sonore ad alta frequenza.
- **Imaging Fotoacustico**: È un esempio avanzato di imaging che utilizza impulsi laser per generare onde sonore tramite l'assorbimento di energia da parte dei tessuti. Le onde sonore vengono convertite in segnali elettrici per ricostruire immagini 2D o 3D del tessuto biologico.
#### 3. Apparecchiature terapeutiche
Questi sistemi elettronici vanno oltre la diagnosi e vengono utilizzati per **intervenire direttamente sul paziente**. Esempi includono:
- **Pacemaker**: Regolano il battito cardiaco.
- **Defibrillatori**: Apparecchi salvavita che correggono aritmie pericolose tramite scariche elettriche.
- **Strumenti Chirurgici**: Come i laser utilizzati in oftalmologia o dermatologia.
- **Apparecchiature per Fisioterapia**: Come la tecarterapia, che utilizza l'energia per stimolare la rigenerazione dei tessuti.
### Ruolo dei sistemi elettronici e sensori
Il fine ultimo dei sistemi elettronici utilizzati in campo medico è quello di comprendere le componenti fondamentali che costituiscono queste apparecchiature. In particolare, possiamo individuare elementi come i sensori, gli attuatori e i ramificatori. Oltre a questi, esistono anche dei moduli aggiuntivi, rispetto a quelli già esaminati nell'architettura generale, che svolgono operazioni più specifiche.
#### Esempio del pulsossimetor e separazione dei segnali
Un esempio di modulo aggiuntivo è il pulsossimetro, il cui funzionamento verrà approfondito in dettaglio successivamente. In questo dispositivo, sono presenti blocchi chiamati multiplexer, che non verranno trattati nello specifico, poiché servono essenzialmente a separare segnali di natura diversa. Il loro scopo è quello di scomporre un segnale iniziale in due segnali distinti: uno legato all'ossiemoglobina e l'altro all'emoglobina legata all'ossigeno. Grazie al rapporto tra questi due segnali, è possibile dedurre la qualità dell'ossigenazione del sangue. Questo processo risulta piuttosto chiaro nella sua motivazione.
#### Struttura generale di un sistema elettronico medico
In ogni apparecchiatura elettronica medica, troverete sempre un sensore, eventualmente un attuatore, e un circuito di condizionamento che svolge funzioni di amplificazione e filtraggio del segnale. Infine, vi è la parte di elaborazione, che oggi è quasi interamente digitale. In passato, alcune apparecchiature funzionavano anche in analogico, ma attualmente quasi tutti i dispositivi sono digitali, richiedendo una conversione da analogico a digitale.
### Interazione fra paziente, medico e ingegnere biomedico
In queste apparecchiature, il paziente rappresenta il soggetto da misurare, ma se è presente un attuatore, diventa anche colui che riceve l'azione di quest'ultimo. Il medico, o in alcuni casi l'ingegnere biomedico, ha il compito di interpretare i parametri del sistema. Ad esempio, in ambito chirurgico, durante un intervento che prevede l'uso di strumenti robotici, l'ingegnere biomedico assiste il medico, pur non essendo lui a operare direttamente. Questo supporto è essenziale per regolare i parametri del sistema e interpretare i segnali forniti dall'apparecchiatura.
### Strumentazioni mediche: TAC
Infine, vedremo anche alcuni esempi pratici di strumentazioni diagnostiche ampiamente utilizzate, come la TAC. La Tomografia Assiale Computerizzata è una tecnica di imaging basata sull'uso di raggi X, impiegata per ricostruire immagini tridimensionali dell'interno del corpo umano. Nonostante il termine "assiale" derivi dalle prime versioni di queste macchine, che si muovevano lungo un solo asse, le versioni moderne eseguono movimenti rotazionali, rendendo il termine obsoleto. Oggi, una definizione più corretta sarebbe Tomografia Computerizzata (TC), senza la specifica "assiale".
#### Funzionamento della TAC
Nel processo di scansione, i raggi X attraversano il corpo del paziente e vengono ricevuti da un sistema di rilevamento, che li converte in segnali elettrici. Questi segnali vengono poi elaborati per creare immagini dettagliate dell'interno del corpo. Anche qui, la presenza di trasduttori e convertitori elettronici è fondamentale per il funzionamento della macchina.
#### Condizionamento del segnale elettrico e ricostruzione delle immagini
Il segnale elettrico rilevato da un'apparecchiatura biomedica viene innanzitutto condizionato per prepararlo all'elaborazione successiva. In questo processo, interviene un'unità di elaborazione che si occupa di ricostruire l'immagine del paziente, in particolare quella del suo corpo. In questo sistema, troviamo diversi componenti essenziali: un sensore, un circuito di condizionamento, e un sistema di compressione che permettono l'esecuzione corretta delle operazioni.
### Componenti fondamentali di un sistema biomedico
Ogni apparecchiatura biomedica, come quella usata per la diagnostica o per il trattamento, è composta da blocchi funzionali ben definiti. Oltre al sensore e al circuito di condizionamento, vi è un display per la visualizzazione dei risultati, e spesso un sistema di registrazione per memorizzare le informazioni. Durante il corso, l'obiettivo principale è quello di comprendere queste componenti fondamentali e il loro funzionamento all'interno di un'apparecchiatura biomedica.
#### Importanza della comprensione dei componenti
Capire i blocchi funzionali di un dispositivo non solo aiuta a comprendere come questo lavora, ma consente anche di utilizzare correttamente l'apparecchiatura stessa. Questo è particolarmente utile nel contesto della diagnostica medica, dove la corretta interpretazione dei segnali e delle immagini è fondamentale per il trattamento del paziente.