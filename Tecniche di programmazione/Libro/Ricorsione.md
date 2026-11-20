# Introduzione
Un modo per descrivere la ripetizione all'interno di un programma informatico è attraverso l'uso dei cicli. Un altro, ma completamente diverso per ottenere la ripetizione, è attraverso un processo noto come "ricorsione". La ricorsione è una tecnica mediante quale una funzione effettua una o più chiamate a se stessa durnate l'esecuzione, o mediante la quale una struttura dati si basa su istanze più piccole dello stesso tipo di struttura nella sua rappresentazione. Vi sono molti esempi di ricorsione nell'arte e nella natura 
Ad esempio, i modelli di frattali sono naturalmente ricorsivi. Un esempio fisico di ricorsione usato nell'arte sono invece le bambole russe Matryoshka: ogni bambola è fatta di legno massiccio, oppure è cava e contiene un'altra bambola Matryoshka al suo interno. 
Nel campo dell'informatica, la ricorsione fornisce anche un'alternativa elegante e potente per eseguire compiti ripetitivi. Infatti, alcuni linguaggi di programmazione (ad esempio, Scheme, Smalltalk) non supportano esplicitamente costrutti in loop e invece si basano direttamente sulla ricorsione per esprimere la ripetizione. La maggior parte dei linguaggi di programmazione moderni supporta la ricorsione funzionale utilizzano il meccanismo identico utilizzato per supportare forme tradizionali di chiamate di funzione. 
Quando una chiamata della funzione effettua una chiamata ricorsiva, quella chiamata viene sospesa fino a quando la chiamata ricorsiva non viene completata
La ricorsione è quindi una tecnica importante nello sviluppo delle struttura dati e algoritmi. 
4 buoni esempi di ricorsione sono:
- Funzione fattoriale, classica funzione matematica che ha una naturale definizione ricorsiva
- Un righello inglese ha un modello ricorsivo che ricorda una semplice struttura frattale
- La ricerca binaria è fra gli algoritmi informatici più importanti. Essa ci consente di individuare efficeinetemente un valore desiderato in un insieme di dati anche se con miliardi di voci
- Il sistema di file per ocmputer ha una struttura ricorsiva in cui le directory possono essere annidate arbitrariamente all'interno di altre. Gli algoritmi ricorsivi sono allora ampliamente utilizzati per esplorare e gestire quesit sistemi di file. 
# Funzione Fattoriale
Per dimostrare i meccanismi della ricorsione, iniziamo con un semplice esempio matematico di calcolo del valore della funzione fattoriale. Il fattoriale di un numero intero positivo n, indicato con n!, è definito come il prodotto degli interi da 1 a n. Se n = 0, allora per convenzione si definisce n! come 1. Più formalmente, per qualsiasi numero intero n ≥ 0:
![[Pasted image 20240513105319.png]]

Ad esempio, 5! = 5 * 4 * 3 * 2 * 1 = 120. La funzione fattoriale è importante perché è nota essere uguale al numero di modi in cui n elementi distinti possono essere disposti in una sequenza, cioè il numero di permutazioni di n elementi. Ad esempio, i tre caratteri a, b e c possono essere disposti in 3! = 3 * 2 * 1 = 6 modi: abc, acb, bac, bca, cab e cba.
Esiste una naturale definizione ricorsiva per la funzione fattoriale. Per vedere ciò, osserviamo che 5! = 5 * (4 * 3 * 2 * 1) = 5 * 4!. Più in generale, per un numero intero positivo n, possiamo definire n! come n * (n-1)!. Questa definizione ricorsiva può essere formalizzata come:
![[Pasted image 20240513105452.png]]
Questa definizione è tipica di molte definizioni ricorsive. Prima di tutto, contiene uno o più casi base, definiti non ricorsivamente in termini di quantità fisse. In questo caso, n = 0 è il caso base. Contiene anche uno o più casi ricorsivi, definiti facendo appello alla definizione della funzione in fase di definizione.
