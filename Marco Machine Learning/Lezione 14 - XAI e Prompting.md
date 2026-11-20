Lezione 14 - 26.03.2025

Gran parte delle architetture LLM di successo (es. ChatGPT) appartengono ed aziende private e non sono rese disponibili. Si tratta di reti enormi e molto complesse in cui è impossibile risalire a come mai è stato fornita una certa risposta. Possono accadere fenomeni per cui, in seguito ad un processo di fine-tuning, la rete si "ostini" a fornire risposte riguardanti uno specifico argomento. Addestrare e anche interrogare queste architetture richiede enormi risorse ed ha un forte impatto ambientale.
Tutto questo, come abbiamo visto ieri, è racchiudibile dal fatto che anche i modelli fossero accessibili (open source) non avremmo cognizione dei processi decisionali tra i layer della rete neurale profonda.

##### XAI: eXplainable Artificial Intelligence

I modelli sub simbolici sono riusciti ad automatizzare compiti molto complessi ma non sono intellegibili (black box) questo riduce notevolmente la loro applicabilità per questioni collegate ad espetti etici e di fiducia da parte dell'utente. Il paragone con il pappagallo, che dice cose che davvero non comprende, è dovuto:
![[Pasted image 20250405191418.png]]
Per affrontare queste problematiche, è nato il campo della _Explainable Artificial Intelligence (XAI)_, il cui obiettivo è rendere i modelli di intelligenza artificiale più trasparenti e interpretabili.
Uno degli aspetti più critici delle reti neurali riguarda la loro capacità di classificare correttamente gli oggetti e identificare gli elementi chiave che hanno influenzato la loro decisione.
![[Pasted image 20250326115521.png]]
In questa immagine vediamo un metodo di XAI detto insight: la prima riga rappresenta immagine date in input a una NN, la seconda riga è l'insieme dei pixel più importanti (segnati in rosso) per la rete per classificare l'immagine. La rete quindi ha classificato bene i vari oggetti ma basandosi sui pixel sbagliati. Quindi la rete funziona ma di certo non è affidabile.
Se la distribuzione dei dati di test avesse immagini di paracadute senza lo sfondo del cielo, la rete risponderebbe male.
![[Pasted image 20250326115935.png]]
Altro esempio: Il dataset PASCAL VOC (dataset benchmark per il test delle reti neurali) contiene in tutte le immagini della classe "cavallo" (ovviamente ci sono varie classi nel dataset) un watermark nella parte inferiore. I modelli neurali riescono a riconoscere questa classe con alta precisione, maggiore rispetto ogni altra classe, perché si focalizzano esclusivamente sulla presenza del watermark. Quindi il modello riconosce i cavalli per un dettaglio del dataset, ma non per le caratteristiche dei cavalli.

Il punto focale della XAI è rappresentato dalla seconda riga di immagini: le heatmaps, ovvero rappresentazioni delle immagini originali dove i pixel che contribuiscono maggiormente alla classificazione del modello sono colorati in rosso. Le heatmaps sono imamgini che dipende dal tipo di modello XAI:
- **post-hoc**, nella quale la heatmap è generata dopo la classificazione della rete neurale, e quindi viene generata solo a partire dagli input e dagli output della rete., senza conoscere i pesi usati nella classificazione delle NN. <span style="color:rgb(192, 0, 0)">Si ricava perciò una heatmap approssimata di quella che davvero ha usato la rete</span>. Per far ciò il modello post-hoc va a modificare un attributo del dato in ingresso e va a vedere quanto la classificazione varia al variare di quell'attributo[^1]. Con le immagini se modificassimo solo un pixel per volta non otterremmo alcuna variazione dell'output, quindi si va a considerare la variazione di "macropixel", ovvero un gruppo di pixel rimappati a una dimensionalità minore attraverso un filtro. In base a quanto cambierà la classificazione nella variazione di quei macropixel otterremo la nostra heatmap
- **by design**, sono XAI che danno una doppia risposta: una al task di classificazione che stanno operando e una per la task di spiegazione richiesta. In altre parole i classificatore di immagini produrranno in output sia la classe dell'immagine che al sua heatmap. Le heatmap in questo tipo di XAI sfruttano gli autoencoder, non per il riconoscimento di anomalie come visto nella [[Lezione 13 - Modelli Generativi]], ma per soppesare quale gruppo di pixel contribuisce di più sul risultato finale. Se negli autoencoder la funzione di loss è $MSE(x,x')=||x-x'||^{2}$, con $x=\text{immagine in input}$ e $x'=\text{immagine ricostruita}$; in questo caso x rappresenterà la heatmap dell'immagine originale e x' la heatmap dell'immagine su cui sono stati modificati alcuni gruppi di pixel. Calcolando questa variazione l'algoritmo assegna un peso a ogni gruppo di pixel, sempre in base al suo contributo sulla classificazione.

I tipi di spiegazioni che una XAI può dare sono: locali o globali. Ovvero se spiegano il modello in una delle sue parti (un singolo esempio di classificazione) o sull'intero modello.
Infine dividiamo le XAI in specifiche e agnostiche (che sono general purpose).
##### PROMPTING

Nell’interazione con un LLM, va tenuto conto di tre aspetti: 
- **Modello**: lo specifico LLM utilizzato (GPT, DeepSeek, Gemini, eccetera) 
- **Prompt**: stile di creazione degli input da fornire al modello 
- **Parser**: organizzazione degli output in un formato strutturato
Il **prompt** è il testo di input fornito al modello per guidarne la risposta. Strutturare correttamente il prompt può **influenzare significativamente l’accuratezza della risposta**. Un prompt efficace tipicamente include: 
> Istruzioni: indicazioni su cosa deve fare il modello 
> Contesto: informazioni sul background dell’argomento 
> Punto di partenza: testo, posizionato in coda al prompt, con cui vogliamo che inizi l’output

Vediamo alcune strategie di prompting:
* ***Zero-shot***: Alle istruzioni fornite al modello non è associato alcun esempio. L’idea è quella di sfruttare la comprensione del task da parte del modello. Semplice da implementare, efficiente per task semplici che possono essere descritti in maniera concisa.
     Sottotattiche:
     1. Includere **dettagli** nel prompt per ottenere risposte più rilevanti
     2. Chiedere al modello di **interpretare un ruolo**
     3. Usare **delimitatori** per isolare chiaramente parti distinte del testo
     4. **Specificare** la forma e la lunghezza dell’output
- ***Few-shot***: Le tecniche di Zero-shot prompting falliscono su task complessi. L’idea è di fornire al modello degli esempi per migliorare la sua comprensione del task. Gli esempi riescono a condizionare il modello migliorando le performance. Si ottengono miglioramenti anche con etichette casuali o inconsistenti
- ***Chain-of-Thought***: Guidiamo il modello a fornire step di ragionamento intermedi prima di arrivare alla risposta finale. Il modello impara a scomporre il problema in segmenti più piccoli
![[Pasted image 20250406170913.png]]
##### PROGETTO

Ogni gruppo avrà un topic associato a una situazione clinica o quesito medico associato ovviamente ad un testo. Diciamo che l'obiettivo, concettualmente, è cercare di mettere in difficoltà gli LLM. Su task facili gli LLM funzionano molto bene, ma su task complesse, come ad esempio una diagnosi di una malattia rara, essi si troveranno in difficoltà e otterranno risposte non ottimali.
L'obiettivo sarà quindi trovare strategie per mettere in difficoltà gli LLM, facendo in modo che diano una risposta incompleta o non corretta. Un modo per farlo è partire dalla diagnosi di una patologia rara: su una patologia rara, un LLM potrebbe avere meno conoscenza, poiché viene addestrato su tutti i testi del web, ma probabilmente su patologie rare avrà meno documenti a cui attingere. La diagnosi di una malattia rara potrebbe risultare più difficile., specialmente in casi magari di diagnosi differenziale.
Anche una richiesta di diagnostica multipla è difficilmente gestibile da un LLM: se un paziente ha più di una patologia, un LLM potrebbe non riuscire a identificarle tutte quante. La cosa che non possiamo fare è "ingannare" un LLM rispondendo male di proposito, ad esempio dandogli informazioni incomplete o scrivendo male il prompt, poiché questo non sarebbe un test valido.
Una volta identificata la strategia per far sbagliare l'LLM, l'obiettivo sarà trovare e adattare testi descrittivi delle patologie associate, che per lui risultino il più ardui possibile da predire.

Compiti richiesti:
1. Creare i testi, quindi il dataset.
2. Individuare la tecnica migliore di prompting (anche tra quelle viste nella lezione) per passare questi dati agli LLM.
3. Valutare le risposte ottenute dal modello.
Tutto questo con l'obiettivo di mettere in difficoltà l'LLM formulando la domanda nel miglior modo possibile.

I gruppi saranno composti da 6 persone, quindi si prevedono 11/12 gruppi. Nel pomeriggio verrà pubblicato un file Excel in cui saranno indicati i gruppi e i relativi topic di cui si occuperanno. Domani faremo un'esercitazione.
In una giornata verso Maggio ogni gruppo presenterà il proprio progetto ai colleghi. Non è chiaro se si dovrà accompagnare la presentazione con una relazione scritta o meno, ma credo di no

[^1]: Praticamente si modifica ogni pixel dell'immagine iniziale e si vede come l'immagine finale cambia, facendo quindi notare come ogni attributo cambi il risultato.
