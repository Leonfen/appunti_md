Lezione 10 - 18.03.2025
##### RETI NEURALI
Finora abbiamo visto solo algoritmi induttivi subsimbolici di tipo shallow learning, passiamo ora al deep learning ovvero le reti neurali. 
Quando abbiamo fatto l'esercitazione in codice sulle regressioni ([[Lezione 6 - Codice Regressori e Classificatori Lineari]]) abbiamo visto come la distribuzione dei dati poteva essere interpretata come una serie di monomi che rappresentano l'andamento dei vari parametri dei dati. Questa interpretabilità era comune a tutti i predittori lineari e si perde ora con le reti neurali[^1][^2].

La struttura del neurone artificiale la abbiamo già vista nella [[Lezione 4 - Perceptron]]. In quel caso col Perceptron avevamo il limite di separabilità del data set, nonché l'output che fondamentalmente è booleano[^3].

Invece di avere una soglia come nel perceptron, le reti neurali avranno una funzione di attivazione[^4], tra le quali:
- **funzione sigmoide**[^5], già vista
- **funzione di attivazione di Tanh**[^6], ovvero una sigmoide con codominio tra -1 e 1
- **funzione di ReLU** (**Rectified Linear Unit**)[^7], che funziona in questo modo: l'output è zero finché l'input è minore di zero, l'output diviene poi lineare con l'input quando esso è maggiore o uguale a zero
- **funzione Leaky ReLu**[^8], una variane di ReLU che esiste per ragioni tecniche (<span style="color:rgb(0, 176, 240)">in pratica con la ReLU alcuni neuroni, ovvero quelli che ricevono input negativo, smettono di fatti di apprendere, di conseguenza il sistema è subottimale in alcuni casi. Con questa funzione di attivazione anche quei neuroni, seppur poco in base al peso assegnato, contribuiscono nel processo di apprendimento della rete</span>), in cui i valori negativi non sono mappati in zero ma in malori negativi relativamente piccoli
![[Pasted image 20250318115704.png]]
Se nel perceptron essenzialmente abbiamo un solo neurone artificiale, nelle reti neurali abbiamo una foresta di neuroni divisi in layer gerarchici:
![[Pasted image 20250318115722.png]]
- abbiamo i neuroni di input, che ricevono i valori di x (con tutti i vari attributi $x_{n}$)[^9] e l'output sarà poi forniti in ingresso ai neuroni del layer successivo[^10].
- ci saranno poi diversi layer nascosti che ricevono in input l'output del layer precedente e inviano in output al prossimo layer
- vi è infine un layer di uscita, che ci darà l'output finale
Il numero di neuroni in ogni livello è arbitrario e dipende dal tipo di funzione che la rete vuole operare. Ad esempio il layer di input dovrebbe avere tanti neuroni quanti attributi ha il dato x in ingresso. Ai layer successivi il numero di neuroni può essere "qualsiasi"[^11] e ad ogni passaggio cambierà l'interpretazione dei dati che abbiamo ricevuto. La rete nei suoi spazi intermedi "impara" (vedremo dopo come) a rappresentare i dati fra i vari layer di modo da "trasformare" la loro rappresentazione dall'ingresso dei dati rispetto allo scopo che deve svolgere in output.

Considerando solo reti neurali a due livelli (ingresso-uscita) <span style="color:rgb(192, 0, 0)">il numero di neuroni che dobbiamo usare per far funzionare reti più complesse cresce esponenzialmente</span>. A parità di complessità di output richiesta (<span style="color:rgb(255, 104, 204)">a stesso numero di valori che vogliamo predire o classificare</span>), una rete neurale distribuita su più layer ha un costo computazionale minore di una meno profonda, proprio perché in questo caso avremmo bisogno di più neuroni su singolo layer per ottenere lo stesso risultato[^12]. 
Si può anche dire che a parità di neuroni è preferibile un modello in cui essi sono disposti in più livelli, in quanto questo migliora la qualità dell'output.

Ad esempio, con le immagini succede che la rete impara a riconoscere nei primissimi layer concetti semplici tipo "i colori dell'immagine", nei layer successivi le forme, i margini, poi gli oggetti e così via. Questa schematizzazione non è data dal programmatore ma la rete "impara da sola" associando i dati via via più complessi: associa i colori e trova le forme, associa le forme e trova i margini, etc...

<span style="color:rgb(0, 176, 240)">In generale esiste una proprietà matematica,onosciuta come Universal Approximation Theorem, che afferma che " Una rete neurale con almeno un layer nascosto (quindi tre layer complessivi, uno nascosto, uno di input e uno di output) può approssimare qualsiasi funzione continua, a patto che abbia un numero sufficientemente grande di neuroni"</span>

Anche qui, come nei modelli lineari, dobbiamo tenere conto della funzione di loss che esprime l'errore compiuto sul training set. In questo caso abbiamo una tabella sul tipo di funzione di loss da usare

| Task                        | attivazione ultimo layer | neuroni ultimo layer | loss            |
| --------------------------- | ------------------------ | -------------------- | --------------- |
| Classificazione Binaria     | Sigmoide                 | 1                    | Binary CE       |
| Classificazione Multiclasse | Softmax                  | n                    | Cathegorical CE |
| Regressione                 | Linear                   | -                    | MSE             |
Prima riga della tabella è essenzialmente la RL (regressione logistica): un classificatore binario che sfrutta la funzione sigmoidea e una funzione di loss BCE[^13]. Una prima osservazione che possiamo fare su questa cosa è che quindi le reti neurali possono adoperare tutti i classificatori lineari visti precedentemente. 
Per la classificazione multiclasse avremo un ultimo layer con n neuroni (n = numero di classi da assegnare) e la funzione di loss sarà una variante del CE detta cathegorical (<span style="color:rgb(0, 176, 240)">il prof non la approfondisce, ma essenzialmente è come la BCE ma utilizza una scala di probabilità logaritmica, con una piccola variazione nella funzione di calcolo dalla loss</span>). L'attivazione dell'ultimo layer è in questo caso la **softmax**: in esso genereremo un vettore con n attributi, con la condizione che la somma di tutte le sue componenti sarà uguale a 1. In pratica questo vettore prodotto sarà un vettore di assegnazione a una classe: ogni attributo di questo vettore sarà la probabilità di assegnazione di quel dato alla classe. Ad esempio:
$$
y=[0.7,0.2,0.1]
$$
Significa che il dato x ha il 70% di probabilità di appartenere alla classe 1, 20% alla classe 2, 10% alla classe 3

Non necessariamente se abbiamo una multiclasse useremo una funzione di attivazione softmax, potremmo usare una sigmoide. In questo caso usiamo una serie di neuroni in output che daranno sempre un vettore di classificazione le cui componenti saranno la probabilità di assegnazione alle classi, ma in questo caso la somma degli attributi non sarà uguale ad 1. Questo ci porta ad una classificazione multilabel, ovvero una classificazione in cui il dato può essere assegnato a più classi contemporaneamente. Per scegliere quali classi assegnare fra le tante poniamo una sogli (magari a probabilità maggiore di 0.5).

Per quanto riguarda l'ultimo caso, nella regressione noi usiamo la loss del MSE, per calcolare la differenza rispetto al valore reale. Il numero di neuroni qui è variabile in base alla complessità della predizione. La funzione di attivazione sarà lineare, ovvero seguirà un profilo come y=mx+b, per esempio è consono usare la ReLU.

Come funzionerà la classe di ipotesi della rete neuronale? Prima osservazione è che queste ipotesi dipenderanno dai parametri di peso dei vari neuroni (quindi sia i w che i b dei vari neuroni). In questo caso la composizione dell'ipotesi è gerarchica, così come saranno gerarchici i pesi dei vari layer:
$$h_{w}(x)=\phi(w_{3}\phi(w_{2}\phi(w_{1}x+b_{1})+b_{2})+b_{3})$$[^14]
In questo caso abbiamo 3 layer, in cui $\phi$ rappresenta la funzione di attivazione per ogni output di ognuno dei tre layer quindi, ad esempio, $\phi(w_{1}x+b_{1})$ è l'output del primo layer $\phi(w_{2}\phi(w_{1}x+b_{1})+b_{2})$ quello del secondo etc... 
Per comodità di scrittura il prof ha posto che la funzione di attivazione di ogni layer sia la stessa, ma ovviamente nel caso reale non è detto che questo sia così.

E' dunque una funzione molto complessa, di fatti una funzione composta su più livelli. In generale non si può raggiungere una minimizzazione regolare, dato che la funzione non è convessa. Quindi dovremo accontentarci utilizzando il metodo del gradiente per un certo numero di epoche accontentandoci di un minimo locale. In ogni **epoca** del gradiente, ovvero le unità di tempo nel quale discendiamo il gradiente, divideremo il training set in più **batch**, sottoinsiemi del training set S. L'aggiornamento dei pesi sarà fatto un batch alla volta. Anche qua il punto di partenza $w^0$ lo si sceglie randomicamente:
L'algoritmo in pseudocodice in questo caso è (l'ho modificato un po' rispetto quello delle slide):

$w'^{0}=[0,\dots,0]$
for t in T:
    Batch=[]
    Batch.append(S.divide[t]) [^15]
    for B in Batch:
        $w_{j}^{t+1}=w_{j}^t-\eta{1 \over |B|}\sum_{x_{i} \in B} \nabla loss(h_{w}, (x_{i},y_{j}))$[^16]

Questa prende il nome di **Discesa del Gradiente Stocastica** (**SGD**).
Quindi per ogni epoca t andiamo a dividere il set S in varie batch e per ciascuna di esse andiamo a ricalcolare il gradiente di volta in volta. Tutto sta nel calcolo del gradiente, che è molto oneroso. Se consideriamo un caso in cui calcoliamo MSE avremmo:
$$\nabla [\frac{1}{2}(\phi(w_{3}\phi(w_{2}\phi(w_{1}x_{i}+b_{1})+b_{2})+b_{3}) -y_{j})^{2}]$$

Conoscendo la derivata di una funzione composta, ad esempio $f(g(x))$, che si calcola come: 
$$\frac{df(g(x))}{dx}= \frac{df(g(x))}{dg(x)} \times \frac{dg(x)}{dx}$$
ovvero la derivata di $f(x)$ in cui si sostituiscono le x con $g(x)$ per la derivata di $g(x)$. Nelle reti neurali, però, abbiamo **tante funzioni annidate**, quindi dobbiamo operare questa moltiplicazione **più volte**, uno strato alla volta, partendo dall’output e andando a ritroso. Questa operazione prende il nome di **Chain Rule**.
![[Pasted image 20250328174105.png]]
L'aggiornamento dei pesi è operato da un algoritmo iterativo (<span style="color:rgb(0, 176, 240)">un metodo che risolve un problema attraverso un processo che ripete una serie di calcoli o operazioni, ogni volta avvicinandosi progressivamente alla soluzione desiderata</span>) definito di backpropagation, che funziona nel seguente modo: i vari layer della rete passano in avanti il loro output al layer successivo, fino ad arrivare all'output finale e si calcola l'errore, confrontando l'output predetto con il valore reale utilizzando una funzione di loss. <span style="color:rgb(192, 0, 0)">A questo punto l'errore viene propagato all'indietro attraverso la rete, layer per layer, utilizzando la regola della catena si calcolano le derivate parziali della funzione di loss rispetto ai pesi e ai bias di ogni layer</span>.

(La parte finale di questa lezione, riguardante l'introduzione delle reti convoluzionali, è stata traslata alla lezione successiva per continuità tematica)



[^1]: Questo perchè ogni monomio era la rappresentazione di attributo nello spazio dimensionale. 
	La sua influenza nella retta di classificazione era quindi facilmente ricollegabile all'indice corrispondente al vettore pesi.

[^2]: Le reti neurali, invece, hanno un numero indefinito di neuroni all'interno delle loro reti, ognuno dei quali è collegato a un indefinito numero di neuroni del successivo (dove ogni collegamento è rappresentato da un peso): questo rende difficile ricollegare un peso a un attributo ben definito

[^3]: >**NB, l'output non è booleano: è binario; non restituisce cioè "True" o "False", ma una delle due classi di appartenenza**

[^4]: Funzioni che restituiscono valori continui

[^5]: $f(x) = \frac{1}{1+e^{-x}}$

[^6]: $f(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$

[^7]: $\mathrm{ReLU}(x) = \begin{cases} x \quad x>0 \\ 0 \quad x\leq 0 \end{cases}$

[^8]: $\mathrm{Leaky ReLU}(x) = \begin{cases} x \quad x>0 \\ \alpha x \quad x\leq 0 \end{cases}$ Dove $\alpha \to 0$

[^9]: <span style="color:rgb(255, 104, 204)">Il singolo neurone "n" del layer "i" (input) prenderà in riferimento il valore x dell'attributo n-esimo del dataset , con valore $x_n$</span>

[^10]: >**NB, l'output non è che la sommatoria pesata dei singoli valori in  input**

[^11]: <span style="color:rgb(255, 104, 204)">All'aumentare del numero di neuroni in un layer, la complessità computazionale all'interno del layer aumenterà in modo $O(n ** m)$, dove $n$ è il numero di attributi e $m$ il numero di neuorni nel layer</span>

[^12]: <span style="color:rgb(255, 104, 204)">Questo è dovuto al numero di collegamenti: aumentando il numero di neuroni all'interno di un singolo layer, piuttosto che disposti in più layer, serviranno più pesi per avere un risultato esatto</span>

[^13]: Questo significa che il punto può appartenere solo a una classe con maggiore probabilità, non che deve scegliere per forza fra due classi: ma anche fra 2 o più classi.

[^14]: > Funzione composta; si può quindi usare la "chain rule" per una facile derivazione

[^15]: Si divide qui l'intero dataset in n batch, di modo da trovare il minimo di ognuno di questi (aumentando così la probabilità di trovare il minimo globale dell'interno dataset)

[^16]: > **NB, la funzione di loss è data dal gradiente calcolato subito sotto**
