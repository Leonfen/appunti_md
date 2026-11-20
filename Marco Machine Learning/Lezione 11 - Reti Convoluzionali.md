Lezione 11 - 19.03.2025
##### RETI CONVOLUZIONALI

Ora passiamo ad una generalizzazione delle reti neurali: le **reti convoluzionali** (o CNN - Convolutional Neural Networks).  
Finora abbiamo parlato di **reti dense** (o fully connected), in cui ogni neurone di un layer è connesso a tutti i neuroni del layer successivo[^1].
Con le CNN, invece:
- Questa connessione completa non esiste più: i neuroni sono collegati solo ad una parte locale dell’input (come vedremo più avanti nella lezione).
- Le CNN sono **specializzate nell’elaborazione di immagini** e sfruttano concetti provenienti dalla **computer vision**, come **filtri** e **convoluzione**.
Il filtro (funzione kernel di queste reti) è un operatore che si applica ad ogni singolo pixel dell'immagine e ne coinvolge quelli adiacenti. Come abbiamo visto nel corso di datamining e come vediamo nell'immagine sotto, il filtro scorre pixel per pixel andando ad eseguire operazioni algebriche sulla matrice contente il pixel di riferimento e quelli adicenti, restituendo una nuova immagine (che può essere di dimensioni diverse rispetto a quella originale) con un valore diverso per tutti i pixel coinvolti dal filtro. 
![[Pasted image 20250319115505.png]]
Si può generalizzare l'operazione di convoluzione di un filtro su un immagine $I$ di dimensioni $i\times j$ come:
$$C(i, j) = \sum_{m}\sum_{n}I(i, j)K(m,n)$$
Dove C sono i valori risultanti della convoluzione, applicati poi ad ogni filtro dell'immagine restituita; K(m, n) sono i coefficienti del filtro[^3].
Per i pixel dei bordi andiamo a considerare un cornicione di "pixel virtuali" con valore 0, per applicare il filtro anche sui pixel del margine che non hanno un vicinato completo. Questa operazione è detta **padding**.
![[Pasted image 20250319115529.png]]
(La matrice originale è quella verde, quella con Padding è in blu).

Alternativamente, in alcune tecniche, si può popolare la cornice di padding non con pixel di valore nullo, ma con valori uguali a quelli dei pixel contigui. Il padding inoltre si bilancia in base alle dimensione del filtro: se  avessimo un filtro invece che 3x3 uno 5x5, il padding ai margini dovrebbe essere di 3 pixel almeno.[^4]
La dimensione del filtro può variare, purché sia ovviamente minore rispetto alle dimensioni dell'immagine.

Esempi di filtri classici:
- Filtri per il rilevamento dei contorni.
- Filtri per sfocatura (blur).
- Filtri per la rilevazione di bordi (edge detection).

Nelle **reti convoluzionali** (CNN) l'idea fondamentale è che non saremo noi a stabilire i valori nei filtri, ma, durante l'addestramento, **sarò la rete stessa ad apprendere automaticamente** i filtri da utilizzare. 
Noi definiremo quindi solo la **dimensione** dei filtri e altri **parametri strutturali** [^5]della rete. 
Inoltre, i valori dei filtri (i numeri che li compongono), diventeranno a tutti gli effetti i **pesi da ottimizzare** tramite l'algoritmo di **backpropagation**.
Possiamo quindi dire che la rete apprende da sola **quali filtri** sono più adatti al compito, imparando quali pattern rilevare nell’immagine.

Ogni layer convoluzionale applica una serie di filtri di uguali dimensioni che lavorano in parallelo. Se applichiamo 10 filtri a un livello convoluzionale, otterremo 10 immagini filtrate distinte come risultato che prenderanno il nome di **feature maps**. 
Quando si applica un **secondo livello convoluzionale**, i filtri non vengono più applicati a una singola immagine, ma a un insieme di **feature maps** ottenute dal livello precedente. Se, ad esempio, il primo livello convoluzionale genera **10 feature maps**, i filtri del secondo livello convoluzionale dovranno essere applicati a tutte e 10 le feature maps contemporaneamente.
Questo significa che un filtro, invece di essere una singola **matrice** $3 \times 3$, sarà un **insieme di 10 matrici** $3 \times 3$, ognuna applicata a una specifica feature map del livello precedente[^6].

Come nelle reti neurali dense, vengono applicate al risultato della convoluzione funzioni di attivazioni e unità di bias. Quindi le funzioni di attivazioni sono le stesse della lezione [[Lezione 10 - Deep Learning]]. 
Alla fine dei vari layer convoluzionali applicheremo quella che è detta "flattenizzazione". Per flattenizzazione o flattering intendiamo il trasformare una matrice in un vettore: inserire tutti i dati di ogni colonna e riga in un'unica riga. Ad esempio: 
$$
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5&6 \\
7&8&9
\end{bmatrix}= \begin{bmatrix}
1,&2,&3,&4,&5,&6,&7,&8,&9
\end{bmatrix}
$$

Nel nostro caso il flattering viene applicato a ciascuna delle immagini (che ricordiamo essere una matrice di pixel) prodotta nella parte convoluzionale della rete neurale. Ogni immagine (una per filtro) viene trasformata in un vettore lunghissimo che sarà poi dato in pasto al layer di input della rete neurale densa (posta dopo la rete convoluzionale)[^7]. Di conseguenza avremo almeno tanti neuroni quanti sono i pixel dell'immagine uscita dalla convoluzione, anzi **di più**.
Abbiamo infatti più matrici (quali corrispondono alle feature maps), che, insieme, costituiscono un oggetto matematico chiamato **tensore**. Un tensore può essere visto come un’estensione delle matrici: mentre una matrice è bidimensionale (**righe × colonne**), un tensore può avere più dimensioni. Nel nostro caso, il tensore risultante è un insieme di matrici **impilate l’una sull’altra**, rappresentando quindi una struttura tridimensionale. 

L'operazione di flattering che ci interessa sarà quello di trasformare il tensore di convoluzione in un unico vettore, che avrà come dimensioni il numero delle immagini per le dimensioni di ciascuna. Il numero di neuroni che ci servono in input nella parte di deep learning deve quindi essere pari alle dimensioni del tensore flattenizzato. 

Attenzione che aumentare il numero di neuroni su un layer si rallenta la velocità di addestramento della rete neurale, dato che ovviamente a aumentata complessità corrisponde un aumentato costo computazionale. 

Come vediamo nell'immagine giù abbiamo un altro layer intermedio tra quello convoluzionale e quello di pooling.
![[Pasted image 20250319120315.png]]
Lo scopo del layer di pooling è ridurre la dimensionalità dell'output della rete convoluzionale. Sono filtri che rimappano l'immagine in uscita dalla rete convoluzionale in immagini più piccole. Sono quindi formati da filtri che riducono il numero di pixel dell'immagine. 

Abbiamo 2 strategie di base:
![[Pasted image 20250319122106.png]]
Nel primo andiamo a inserire solo il valore massimo all'interno del filtro di pooling[^9] (che è 2x2 in questo caso) nel secondo abbiamo una media dei pixel nel filtro[^8].
Tra i due è preferito il max pooling sull'avarage, questo per considerazioni pratiche: la conservazione dell'informazione è conservata meglio nei massimi dei valori di pixel dell'immagine e in generale i dati non si mostrano appiattiti come nella media.

Oltre che al pooling anche gli stesi livelli di convoluzione contribuiscono alla riduzione della dimensionalità: applicando anche un filtro che non mantiene inalterata la dimensione dell'immagine all'interno della convoluzione possiamo ottenere una riduzione più graduale della dimensionalità dell'immagine nel corso della convoluzione (questo riduce la perdita di informazione prima del deep learnin).

Data un immagine di input, la dimensione dell’output è univocamente determinata da **dimensione**, **stride** e **padding** del filtro che si applica.

Il parametro di stride ci dice di quanto muoviamo il filtro tra i pixel dell'imagine originale.
Il padding e la dimensione le abbiamo viste prima, in alcuni casi la dimensione del padding cambia in base alla taglia del filtro o alla necessità di averlo o meno.
![[Pasted image 20250319122723.png]]
In questo esempio abbiamo padding nullo in un'immagine  6x6 e un filtro 3x3. Lo stride è di 2 pixel, significa che otterremo una matrice 2x2. Questo perché come vediamo cn stride 2 e il prossimo pixel centrale sarebbe il 3 finale della seconda riga, ma avendo padding 0 li non è applicabile e così si applica direttamente alle 3 righe al di sotto.
![[Pasted image 20250319123037.png]]
Aggiungendo uno di padding abbiamo aumentato la dimensione della matrice di risultato.

Per complicare le cose le immagini sono a colori, quindi ogni colore è il risultato della somma delle componenti su ciascuno dei 3 canali RGB, ovvero una componente per i colori del Rosso (Red), del Verde (Green) e del Blu (Blue). Si devono quindi applicare i filtri (sia nel pooling che nella convoluzione) per ciascun canale, quindi il triplo dei filtri che rispetto ad un'immagine in bianco e nero.  
![[Pasted image 20250319123535.png]]
Rispetto alle reti dense, quelle convoluzionali presentano un numero molto minore di pesi, grazie al fenomeno di weight sharing (che nasce dalla necessità di evitare eccessiva complessità di calcolo). Il weight sharing significa che <span style="color:rgb(192, 0, 0)">gli stessi pesi vengono condivisi su tutta l’immagine</span>, ovvero <span style="color:rgb(192, 0, 0)">lo stesso filtro viene applicato su tutte le regioni dell’immagine</span>. 
Questo aspetto le rende più efficienti e permette di considerare molti filtri in parallelo.
![[Pasted image 20250319123826.png]]
Prendendo in esempio l'ultimo pixel in basso a destra dell'immagine ridotta (in arancione):
essa è il prodotta dall'immagine originale 3x3 moltiplicata per il filtro 2x2, con il pixel in basso a destra che nasce dall'operazione di convoluzione operata sui pixel 5-6-8-9. Nel primo layer, come vediamo, abbiamo 9 neuroni (uno per pixel dell'immagine) coi pixel 5-6-7-8 cerchiati in rosso. Il secondo layer è costituito dai neuroni che rappresentano ciascun pixel dell'immagine ridotta, con il quarto cerchiato in rosso che rappresenta il pixel che prendiamo in considerazione. In una rete neurale deep avremmo avuto un collegamento da ciascun neurone del primo layer al quarto neurone del secondo, quindi 9 pesi in totale. Nelle reti convoluzionali invece, come vediamo, i collegamenti sono solo 4, quelli provenienti solo dai neuroni dei pixel che hanno partecipato alla convoluzione. In questo modo riduciamo il numero dei collegamenti e quindi dei pesi da aggiornare su tutta la rete. I pesi si mantengono così uguali su tutti i neuroni interessanti dalla convoluzione, poiché dipendono da uno stesso filtro applicato. 

Abbiamo quindi riduzione dei collegamenti rispetto alla rete neurale classica (non vengono considerate le connessioni die pixel che non contribuiscono all'operazione di convoluzione) ma soprattutto l'aggiornamento dei pesi non riguarda ogni singolo peso di ogni connessione, ma solo le frecce colorate.

(<span style="color:rgb(0, 176, 240)">Ho spostato la parte di codice relativa a questa lezione nella successiva. Allego però un video illustrativo su come le CNN funzionano:</span> https://youtube.com/shorts/N6NBT-n9mmo?si=xRoTX2a4XeWsYzN0)

[^1]: Si hanno quindi $\sum_{i = 1}^{m - 1} n_{i}\cdot n_{i + 1}$ connessioni (o pesi), dove:
	- $i$ è l'indice del layer
	- $n$ è il numero di neuoroni
	

[^2]: Il Kernel non è sinonimo di filtro, ma è un **operatore**

[^3]: I pesi del filtro, i quali verranno aggiornati a ogni epoca per trovare il filtro migliore.

[^4]: Volendo avere un'immagine di dimensione uguale a quella originale, dovremmo aumentare il padding in funzione di:
	- Grandezza del filtro
	- Quanto scorre il filtro

[^5]: Questi sono quindi gli **iperparametri** della rete: ciò che noi definiremo prima di lanciare l'algoritmo

[^6]: Quindi, aggiungendo un altro layer contenente 3 filtri, avremo alla fine la presenza di $10 \cdot 3$ immagini. 

[^7]: > **Ricorda**: una rete densa collega ogni singolo neurone della rete a tutti i successivi del layer successivo: quindi vi saranno in input tanti neuroni quanti sono quelli all'interno del vettore; per questo è utile diminuire a 1 la dimensione della matrice. 
	> Da notare è che, qualsiasi sia l'operazione, il risultato finale della rete densa sarà uguale.

[^8]: Qui i dati si uniformano fra loro

[^9]: Si aumenta qui il contrasto
