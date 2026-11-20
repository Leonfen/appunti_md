Lezione 2 - 26.02.2025
##### PREDITTORE ED IPOTESI
L’obbiettivo del machine learning è la costruzione di programmi in grado di imparare dai dati, generalizzando regole da applicare in esempi concreti: trasformare **l’esperienza in competenza**, passando al contempo **dal particolare al generale**. L’apprendimento è un tratto distintivo degli esseri intelligenti e le finalità del machine learning è quella di implementare algoritmi intelligenti in contesti in cui l’umano è particolarmente bravo a operare ma in cui è propenso a errori per i limiti fisici preesistenti. 
I dati che noi diamo in pasto ai nostri algoritmi possono essere considerati:  
- **Strutturati**, se seguono un formato che permette l'immagazzinamento in database o tabelle e la loro analisi tramite query (quindi sia dati numerali che cardinali)
- **Non strutturati**,  dove il formato di partenza è variabile e impedisce l'analisi automatizzata direttamente (vi rientrano immagini, audio, pagine web, etc..)

<span style="color:rgb(255, 104, 204)"> NB: I dati verranno sempre visti come una serie di bit (0 e 1); la differenza fra questi è come si può fare operazione con gli stessi: se con i dati strutturati (numeri, lettere, dati cardinali o simili) è facilmente possibile utilizzarli come argomenti di una funzione, per quelli non strutturati c'è bisogno di un'operazione aggiuntiva che li renda disponibili all'analisi 

![[Pasted image 20250308111511.png]]

Gli elementi fondamentali del machine learning sono 3:
- Input: un training set su cui l'algoritmo si allenerà a riconoscere le labels da assegnare in base agli attributi di ciascun dato assegnato.[^1]
- Learner: l’algoritmo di apprendimento vero e proprio che genera in uscita un nuovo algoritmo chiamato "predittore"[^2]. Il learner può generare vari output di predizione a partire da uno stesso training set
- Output: il predittore, cioè un algoritmo in grado di predire l’etichetta per nuovi dati in ingresso. Alternativamente l’output predittivo potrà essere quello di un attributo del dato in ingresso, invece che la sua classificazione. Per generare l’output l’algoritmo deve prima passare per un test set, ovvero una serie di dati non etichettati. Le etichette del test set saranno più o meno accurate rispetto alla realtà: questo andrà a favorire solo i predittori, tra tutti quelli in uscita dal learner, meglio capaci di fare ipotesi corrette
I tipi di task su cui opera il predittore sono fondamentalmente 2: classificazione (binaria o multiclasse) e regressione (in cui non prediciamo una classe o un valore discreto ma un valore continuo sul nuovo dato in ingresso)[^3].

(Breve distinguo per chi non ha seguito data mining: Una funzione di regressione è generalmente rappresentata da una linea[^4] che cerca di minimizzare la distanza dai punti di dati, cercando di trovare il miglior iperpiano che approssimi la relazione tra input e output.
Nella classificazione, invece, l’obiettivo è dividere i gruppi di dati in classi distinte. Qui, il modello non cerca di adattarsi perfettamente ai dati, ma di tracciare un confine decisionale che separi chiaramente le classi.)

Ogni elemento del training set sarà costituito da dei vettori, ovvero elementi contenenti diversi attributi del tipo:  $t_{\text{set}}$ = ${(x_1, y_1, z_1,…), (x_2, y_2, z_2, …), … , (x_n, y_n, z_n, …)}$

Esempio: vogliamo classificare i frutti di un supermercato nelle categorie “buono” e “cattivo”, analizzando colore e consistenza.

·        Dominio X dei dati = tutti i frutti del supermercato

·        Label set Y (il codominio della funzione) = { ‘cattivo’, ‘buono’} alternativamente = {0, 1}  o = {-1, 1}, nel caso della funzione di regressione invece

·        Training set  S = i frutti che abbiamo mangiato nella nostra vita

L'output del learner (cioè noi in questo)  sarà una funzione $h: X \to Y$, e sarà chiamato predittore, ipotesi o classificatore. Più propriamente scriveremo $H_s = A(S)$, ovvero la funzione predittore data dal training set S; <span style="color:rgb(255, 104, 204)"> questo si può anche esprimere come: ipotesi del punto $s$ su tutto quanto il dataset $S$.

Per capire quanto un algoritmo di predizione sia efficace andiamo a considerare una funzione di etichettatura ideale $f: X \to Y$  tale che $f(x) = y$  con y = etichetta reale di X. 
Consideriamo poi una distribuzione di probabilità D in X che genera i dati (sia questa distribuzione che la funzione di etichettatura f sono ignote e supponiamo che esistano) e confrontiamo la capacità del predittore di dare una risposta uguale alla funzione f, secondo la formula: 
$$L_D(h)=P[h(x) \ne f(x)]$$
L'obbiettivo è creare un algoritmo _A_ che restituisca una funzione _h(x)_ con minimo o nullo $L_D$, che prenderà il nome di **Errore di Generalizzazione**. L'errore di generalizzazione non può essere calcolato poiché sia f (la funzione reale) che D non sono noti.

 Per compensare a ciò andiamo a definire un **Rischio empirico**: ovvero data un ipotesi _h(x)_ è un training set S con |S| = m (la cardinalità di S) il rischio empirico è uguale a :

$$L_s(h) = {|\{x_i: h(x_i) \ne y_i\}| \over m}$$
Il rischio empirico misura quindi misura l'errore sul training set, ovvero la frazione di dati (delle $x_i$)  in S su cui _h(x)_ si sbaglia.
Possiamo usare $L_s$ per calcolare $L_D$., minimizzando il primo con l'obbiettivo di ridurre anche il secondo. Attenzione però che un minimo rischio empirico non equivale ad un minimo errore di generalizzazione: può capitare che l'algoritmo si adatti troppo bene ai dati in S e vada in **overfitting**, performando male su nuovi dati.
Esempio: 
![[Pasted image 20250308115434.png]]
Ritornando all'esempio dei frutti buoni e frutti cattivi. Nell'immagine si vede la schematizzazione di un algoritmo predittivo. Le features di colore e compattezza sono codificate nell’intervallo [0, 1]. Ai fini dell'esempio la funzione f(x) e D sono fatti in modo che all'interno del quadrato centrale ci sia la metà dei frutti e un area di esattamente $1 \over 2$ (ricorda che nella realtà distribuzione e funzione di etichettatura non sono noti).  L'algoritmo predittivo usa come training set S il quadrato centrale di questo dataset.
Questo algoritmo risponderà bene solo per i frutti che sono ai margini del dataset, ma avrà un elevato errore empirico: precisamente 0.5 (perché solo un frutto su 2 rientra nell'area considerata dall'algoritmo). In altre parole sbaglierà sui frutti buoni nel 50% dei casi, perché è scritto in modo che da assegnare come buono solo un elemento presente nel training set S, tutto il resto è cattivo a prescindere. Questo è un caso di overfitting minimizzando il rischio empirico ma comportandosi come un decisore casuale nell’errore di generalizzazione.

Nota: esiste anche l'**underfitting**, cioè quando la classe di ipotesi è troppo ristretta e il modello non predice correttamente i dati reali, in genere per insufficiente numero di caratteristiche analizzate (un modello troppo "semplice").

![[Pasted image 20250308120523.png]]
Per cambiare l’algoritmo andiamo a  considerare altre funzioni di predizione h, come si vede nel grafico (i punti all’interno saranno buoni e quelli all’esterno saranno cattivi). Dobbiamo allora scegliere la funzione di predizione "migliore".

L'errore di generalizzazione deve essere confrontato con una soglia di accuratezza, ovvero un valore che ci stabilisca su che percentuale del dominio l'ipotesi _h_ si sbaglia:
$$L_D(h_S) \leq \varepsilon $$
con $\varepsilon$ soglia di accuratezza. Quindi se $\varepsilon = 0.1$ _h_ si sbaglierà al più sul 10% del dominio 

 La probabilità che questa condizione si verifichi deve essere all’interno di un intervallo di confidenza, ovvero:
 $$P[L_D(h_S) \leq \varepsilon] \geq  1 – \delta$$
  
con $\delta$  rappresentante la confidenza. Quindi se $\delta = 0.1$ l'algoritmo 9 volte su dieci produrrà un predittore accurato
Da questi due parametri nascono i due principali problemi del machine learning: 
> **problema di accuratezza**: che dipende da quanto è bravo il modello a predire i dati
> **problema di confidenza**: che dipende dalla probabilità con cui noi possiamo produrre un predittore nell'intervallo dia ccuratezza

Questi due problemi sono strettamente collegati: vogliamo trovare un predittore che sia sufficientemente accurato con alta probabilità.
Per formalizzare questo concetto, esiste un **teorema fondamentale** (**PAC learning theory**), che fornisce stime sulla relazione tra accuratezza, confidenza e dimensione del training set. Questo teorema stabilisce un bound per l’errore di generalizzazione, permettendoci di capire **quanti dati sono necessari per ottenere un modello affidabile**.

Il teorema dice che, se valgono le seguenti ipotesi:

1)        Assunzione di realizzabilità: $\exists$  $h^* \in H, L_D(h^*)=0$ . Ovviamente non è detto esista una funzione con errore di generalizzazione nullo

2)        Assunzione di indipendenza: gli esempi del training set sono indipendenti, ovvero campionati in maniera indipendente e tutti nella stessa distribuzione di probabilità

3)        La classe di ipotesi H è finita

4)       Vale la disequazione: $$m \geq {{log({|H|\over \delta})}\over \varepsilon}$$Quindi "la cardinalità di S deve essere maggiore o uguale del rapporto tra il logaritmo della cardinalità dell'insieme delle ipotesi fratto l'accuratezza, il tutto diviso l'accuratezza" 
(La base dell’algoritmo non importa, poiché ci interessa solo la crescita verso un asintoto dell’algoritmo stesso).

Allora la condizione di probabilità   $P[L_D(h_S) \leq \varepsilon] \geq  1 – \delta$   sarà verificata

La quarta ipotesi denota una serie di considerazioni fondamentali:
- Se m aumenta (aumenta il numero dei dati del set di training) la cardinalità di H aumenta (per principio di proporzionalità diretta)
- Se m aumenta, $\varepsilon$ diminuisce per proporzionalità inversa, aumentando quindi l'accuratezza della funzione h
- Se m aumenta, $\delta$  diminuisce, aumentando quindi la confidenza della funzione

Non sempre la classe di ipotesi H è finita, per ridurla dobbiamo discretizzare l’insieme di funzioni $h_S$  che possiamo creare. Questo anche perché nella realtà la capacità computazionale di un calcolatore è comunque finita. In alcuni casi l'ipotesi sull’infinità di H può essere del tutto rimossa. (il prof anticipa che sarà un principio che affronteremo più avanti). L'unica cosa non modificabile è il quarto vincolo (teorema di no free lunch) altrimenti cadremmo nell’overfitting.

Si può rimuovere però l’ipotesi di realizzabilità. Finora abbiamo ragionato con attributi e classi semplificate, ma nella realtà può accadere che due elementi con le stesse caratteristiche appartengano a due classi diverse. Questo può accadere perché gli attributi con cui stiamo classificando il dataset non sono bastevoli per generalizzare correttamente i dati in ingresso.
Per rimuovere questa ipotesi non possiamo avere una funzione di etichettatura f, ma dobbiamo porci la domanda “qual è la probabilità che l’oggetto x abbia l’etichetta y?

Per rispondere usiamo un **classificatore bayesiano**, già visto in data mining, la cui struttura è la seguente:
![[Pasted image 20250308130317.png]]

Quindi le due classi (1 e 0) saranno assegnate a seconda se la probabilità condizionata di assegnazione a un classe del dato in ingresso x sia maggiore di 0.5 
![[Pasted image 20250308130636.png]]
Nel grafico vediamo un esempio con due classi di dati. Nell'area in viola le probabilità di assegnazione si equivalgono, rendendo possibile un mismatch tra una classe e l'altra. L'area compresa tra le due curve combacerà con l'errore di generalizzazione.

Da questa premessa deriviamo una variazione del teorema di PAC learning detta "agnostica", poiché non si pone l'ipotesi dell'esistenza della funzione di etichettatura. Le ipotesi adesso sono:

1)        Assunzione di indipendenza sul training set

2)        La classe di ipotesi H è finita

3)        $m \geq m_H(\varepsilon, \delta)$, con $m_H$ rappresentante una funzione non precisata per cui valgono le considerazioni dette sul teorema originale

Allora vale che: $P[ L_D(h_S) \leq min_{h \in H}L_D(h)+ \varepsilon] \geq 1- \delta$ 

Ovvero la probabilità che io mi avvicini il più possibile al minimo errore di generalizzazione tra tutte le ipotesi appartenenti alla classe H, dato il mio training set S, rientra nell’intervallo di confidenza. Più formalmente "La probabilità che l'errore di generalizzazione del mio classificatore h, dato un training set S, sia minore o uguale alla somma tra il minimo errore di generalizzazione, tra tutte le ipotesi contenute in H, e l'accuratezza; appartiene all'intervallo di confidenza"

Anche qui la condizione che H sia finita è sufficiente ma non è necessaria, quindi può essere annullata. Esiste quindi versioni di PAC agnostico che valgono per ipotesi infinite (caso reale in cui si usano le AI).

Generalizzano l’approccio fatto finora:

·        Classificazione binaria,  codominio: |Y| = 2

·        Classificazione multiclasse, codominio: |Y| > 2

·        Regressione, codominio: $Y \in R$ . 

Nella regressione non si considera tanto se si sbaglia o meno ma di quanto si sbaglia.
Definiremo il rischio empirico a partire dalla **funzione di loss _l_**. Il suo ruolo è misurare quanto bene o male un modello di apprendimento sta predicendo i risultati corretti. Si scriverà differentemente in caso di classificazione o nel caso di regressione:

$l_{binario}=0$ se $h(x)=y$; 
      $= 1$ se $h(x) \ne y$ 

$l_{regnessione}=(h(x)-y)^2$  

In un caso sarà una funzione booleana, nell'altro sarà uguale all'errore quadratico. Il rischio empirico sarà invece:
$$L_S(h)={{1\over m} \sum_{i=1}^m{l[h(x_i), y_i]}}$$
Che altro non è che l'errore quadratico medio nel caso di una regressione

[^1]: Questi dati possono essere di ogni tipo: strutturati (ordinali, cardinali, o continui/discreti) o non strutturati (immagini, come con gli algoritmi generativi).

[^2]: NB, questo ovviamente non solo potrà predire, ma anche classificare, generare o altro a seconda della sua task.

[^3]: NB, questa affermazione è una generalizzazione: gli algoritmi generativi, ad esempio, sono dei metodi che creano una serie di valori a partire da quelli in input, quasi "predicendo", a partire da un preciso input (come un testo), un output non per forza numerico (immagine)

[^4]: Non per forza retta, come si vedrà dopo
