# Generatore reale di tensione e sue problematiche
![[image-1379.png]]
Nella lezione precedente, abbiamo approfondito il concetto di **generatore reale di tensione**, un elemento circuitale ben definito che genera una differenza di potenziale. Tuttavia, nel momento in cui lo utilizziamo per rappresentare dispositivi fisici, emergono alcune problematiche legate all'incongruenza del modello. Ad esempio, se mettiamo due generatori ideali di tensione indipendenti con valori diversi in parallelo, il sistema risulta inconsistente. Questo accade perché si arriva a un paradosso in cui una stessa quantità $Q_1$ deve essere uguale e diversa da un'altra $Q_2$ contemporaneamente, cosa che non è logicamente sostenibile. 
## Generatori ideali di corrente di tensione: proprietà fondamentali
Per i **generatori ideali di corrente**, la situazione è simile ma opposta rispetto ai generatori di tensione. Due generatori ideali di corrente possono essere messi in parallelo, poiché si comportano come sorgenti di flusso di carica. L'effetto combinato è che la corrente totale risulta essere la somma algebrica delle due correnti. Ad esempio, se $I_1$ è la corrente di un generatore orientata verso l'alto e $I_2$ quella di un altro orientata verso il basso, la corrente risultante sarà: $$I_{\text{totale}} = I_1 - I_2$$Diversamente, i **generatori ideali di tensione** possono essere sommati in serie, portando alla somma complessiva delle tensioni. Tuttavia, non è possibile mettere in serie due generatori ideali di corrente con valori differenti, perché ciò implicherebbe che la stessa corrente debba assumere valori simultaneamente uguali e diversi, il che è logicamente impossibile.
### Limiti e considerazioni sui generatori in serie e parallelo
Quando si mettono in serie due generatori ideali di corrente identici, non emergono contraddizioni, ma dal punto di vista concettuale non si ottiene alcuna informazione aggiuntiva rispetto all’uso di un solo generatore. La corrente risultante sarà la stessa: $$I_1 = I_2$$In altre parole, mettere in serie due generatori identici è equivalente a utilizzare un unico generatore con la stessa corrente. Se invece i generatori sono diversi, si arriva anche a una contraddizione logica. 
### Applicazione ai pannelli fotovoltaici
Un esempio pratico di dispositivo assimilabile a un generatore di corrente è la **cella fotovoltaica**. I pannelli fotovoltaici funzionano convertendo la luce solare, composta da fotoni, in energia elettrica. Questo avviene attraverso l’interazione dei fotoni con il materiale semiconduttore all’interno del pannello, generando così una corrente elettrica.
Questo principio di funzionamento evidenzia la natura fisica di tali dispositivi, mostrando come la comprensione teorica dei generatori di corrente sia fondamentale per il loro utilizzo pratico.
#### Funzionamento dei pannelli solari e il generatore reale di corrente
I **pannelli solari** funzionano assorbendo i fotoni della luce solare, che liberano elettroni all’interno delle celle fotovoltaiche. Questo processo genera una corrente elettrica. I pannelli sono costituiti da celle di forma esagonale o ottagonale, disposte sia in serie che in parallelo.
- Quando le celle sono **collegate in serie**, la stessa corrente attraversa tutte le celle.
- Quando sono **collegate in parallelo**, la tensione rimane costante tra tutte le celle.
Questo schema rende i pannelli flessibili nel soddisfare diverse esigenze di tensione e corrente.
## Generatore reale di corrente
![[image-1380.png]]
Un generatore reale di corrente si differenzia dal generatore ideale perché include una **resistenza interna**. Questa resistenza non è posta in serie, come nel caso dei generatori reali di tensione, ma in parallelo al generatore ideale di corrente. Questo modello è più realistico e permette di risolvere alcune incongruenze teoriche.
### Equazioni fondamentali
![[image-1381.png]]
Consideriamo un generatore reale di corrente con una resistenza interna. Applicando la **Legge di Kirchhoff delle correnti (KCl)** al nodo $A$, che collega il generatore, la resistenza interna e il carico esterno, otteniamo: $$I_{\text{effettiva}}  + I_R - I_G = 0$$Da cui segue: $$I_{\text{effettiva}} = I_G - I_R$$Questo indica che non tutta la corrente generata internamente viene erogata al carico esterno; una parte viene dissipata nella resistenza interna.
#### Confronto con il generatore reale di tensione
Nel **generatore reale di tensione**, la resistenza interna genera una caduta di tensione, per cui la tensione ai capi del generatore è inferiore rispetto alla tensione nominale. Analogamente, nel **generatore reale di corrente**, la corrente erogata al carico esterno è sempre minore della corrente nominale del generatore. La resistenza interna dissipa parte della corrente, limitando così la potenza effettivamente disponibile.
#### Limite alla potenza erogabile
Se consideriamo un generatore ideale di corrente che alimenta un carico resistivo, la potenza generata è data da: $$P = I^2 \cdot R$$Quando al resistenza del carico $R$ tende all'infinito, anche la potenza generata tende all'infinito, cosa fisicamente impossibile. Il modello del generatore reale di corrente introduce una resistenza interna che previene incongruenza, distribuendo parte della corrente al suo interno. 
### Generatori reali in serie
Quando colleghiamo due generatori reali di corrente in serie, la situazione è diversa rispetto ai generatori ideali. Non esiste più una singola corrente che attraversa entrambi i generatori. La corrente su ciascun ramo è influenzata dalla resistenza interna di ciascun generatore. Applicando la KCl al nodo comune, otteniamo una relazione più complessa: $$-I_1 + I_{R1} + I_2 +I_{R2} = 0$$Questo significa che non c'è più obbligo che $I_1$  sia uguale a $I_2$, evitando così contraddizioni. 
#### Calcolo della corrente e potenza nei circuiti con generatore ideale
![[image-1382.png]]
##### Partitore di corrente
Quando si considera un generatore reale con una resistenza interna ($R_g$) che alimenta un cavo resistivo ($R_l$), il comportamento del circuito può essere analizzato utilizzando il principio del **partitore di corrente**. La formula per calcolare la corrente che attraversa il carico è: $$I_{R_l} = I_g \cdot \frac{R_g}{R_g + R_l}$$Dove: 
- $I_g$ è la corrente del generatore ideale al suo interno
- $R_g$ è la resistenza interna del generatore
- $R_l$ è la resistenza del carico. 
Questa relazione mostra che la corrente all'esterno è limitata e non può mai raggiungere valori infiniti.
##### Comportamento al limite della resistenza del carico
###### Caso $R_l \rightarrow \infty$ 
Quando la resistenza del carico tende all'infinito, la corrente che attraversa il carico tende a zero ($I_{R_l} \rightarrow 0$). In questo scenario, la potenza dissipata dal carico viene calcolata come: $$P_{R_l} = I_{R_l}^2 \cdot R_l$$
Diventa anch'essa nulla, poichè la corrente si annulla nonostante la resistenza cresca indefinitamente. 
###### Caso $R_l \rightarrow 0$:
Se la resistenza del carico tende a zero, tutta la corrente generata attraversa il carico, ma la potenza scambiata è nuovamente nulla. Questo accade perché un cortocircuito non consuma potenza: $$P_{R_l} = I_{R_l}^2 \cdot R_l = 0$$
###### Andamento della potenza in funzione di $R_l$
La potenza dissipata dal carico raggiunge un massimo per un valore intermedio di $R_l$. Per valori estremamente bassi o alti di $R_l$, la potenza tende a zero. Questo comportamento definisce un intervallo di resistenze per cui la potenza è massima. 
##### Bilancio energetico del generatore reale. 
Il bilancio energetico del generatore reale distingue tra tre tipi di potenza:
1. **Potenza generata** ($P_g$)
   È la potenza totale prodotta dal generatore reale, pari alla somma della potenza dissipata nella resistenza interna e della potenza erogata al carico.
2. **Potenza dissipata** ($P_d$)
   E' la potenza assorbita dalla resistenza interna del generatore, calcolabile come: $$P_{d} = I_{g}^2 \cdot R_g = 0$$
3. **Potenza erogata** ($P_e$)
   E' la potenza effettivamente assorbita dal carico: $$
   $$
#### Rendimento del generatore reale
Il rendimento $η$ di un generatore reale misura l’efficienza con cui trasferisce energia al carico ed è definito come: $$η = \frac{P_e}{P_g} = 1$$Questo valore è sempre inferiore a 1, tranne in casi ideali. La formula del rendimento dipende direttamente dal rapporto tra la resistenza interna ($R_g$) e la resistenza del carico ($R_l$)
#### Risoluzione del problema sulla potenza infinita
Il modello di generatore reale elimina il problema della potenza infinita presente nei generatori ideali. Introducendo una resistenza interna, si limita la corrente erogabile e, di conseguenza, la potenza generata. Questo approccio è valido sia per i generatori reali di tensione che per quelli di corrente.
#### Limiti al massimo trasferimento di potenza ed energia
Nel modello di generatore reale, le perdite interne impongono un **limite massimo alla potenza erogata**, così come alla potenza generata. Questo limite dipende dal rapporto tra la resistenza interna ($R_g$)  e la resistenza del circuito ($R_l$). Importante domanda applicativa è:
- Quando la potenza erogata è massima?
- Quando il rendimento è massimo?
Queste considerazioni sono cruciali per gestire il **trasferimento di potenza** e di **energia**, due concetti strettamente correlati ma distinti
#### Energia vs potenza
- **Energia**: È la quantità utile per compiere un lavoro, ad esempio quella fornita da un alimento per sostenere un’attività fisica prolungata.
- **Potenza**: È il tasso con cui l’energia viene trasferita o consumata, ad esempio durante uno sprint.
Un **maratoneta** ottimizza il trasferimento di energia per mantenere un’efficienza elevata nel tempo, mentre un **centometrista** massimizza il trasferimento di potenza per un'esplosione di energia in un breve intervallo. Questo è evidente anche nella loro struttura fisica: il centometrista ha muscolatura sviluppata per potenza immediata, il maratoneta invece presenta una massa grassa minima per ridurre le perdite.
##### Applicazioni energetiche e di potenza
Il principio si applica anche in ambito tecnologico:
- **Centrali elettriche**: Si punta a minimizzare le perdite energetiche per massimizzare il rendimento.
- **Trasmissione di segnali o energia**: In alcuni casi, come la trasmissione di un segnale o la ricarica veloce di un dispositivo, si cerca di massimizzare la potenza trasferita, anche a scapito del rendimento.
#### Ricerca dei veicoli elettrici: energia e potenza
La ricarica delle auto elettriche è un esempio pratico di questo equilibrio. Esistono tre modalità principali di ricarica:
- **Ricarica lenta**: 8 ore.
- **Ricarica veloce**: 2 ore.
- **Ricarica ultra-rapida**: 20 minuti.
L’energia totale trasferita alla batteria è la stessa nei tre casi. Tuttavia, la **potenza trasferita** aumenta in modo significativo con la riduzione del tempo di ricarica: $$P_\text{rapida} = 24P_{\text{lenta}}$$Per trasferire energia rapidamente, è necessaria una potenza molto maggiore, il che comporta alcune conseguenze:
1. **Spreco energetico**: La ricarica ultra-rapida spreca più energia a causa di perdite aumentate durante il processo.
2. **Riduzione del rendimento**: Il massimo trasferimento di potenza non coincide con il massimo rendimento, quindi un maggiore trasferimento di potenza implica accettare un rendimento più basso.
#### Rendimento e sprechi energetici
Quando si opta per una ricarica ultra-rapida, si deve accettare il fatto che una parte significativa dell’energia sarà persa. Questo fenomeno è una conseguenza dell’incompatibilità tra massima potenza trasferita e massimo rendimento. Infatti: $$\eta = \frac{\text{Potenza erogata}}{\text{Potenza generata}}$$Con ricariche rapide, il rendimento $\eta$ diminuisce, richiedendo anche un compromesso fra velocità ed efficienza. Questo rappresenta una delle sfide principali nella progettazione di infrastrutture di ricarica per veicoli elettrici. 
#### Teorema del massimo trasferimento di potenza e concetti correlati
##### Limitazioni nel trasferimento di potenza
Un problema pratico dei sistemi energetici, come le batterie e i dispositivi elettrici, è il limite al trasferimento di potenza. Se tutti ricaricassero rapidamente milioni di auto elettriche simultaneamente, si verificherebbe un **blackout** a causa della richiesta energetica eccessiva. Questo porta all'importanza del **teorema del massimo trasferimento di potenza**, che stabilisce le condizioni per ottimizzare la potenza trasferita da un generatore a un carico.
##### Bilancio energetico: potenza generata, dissipata ed erogata
Ogni sistema elettrico reale presenta tre quantità principali: 
1. **Potenza generata** ($P_g$) è la potenza prodotto dal generatore
2. **Potenza dissipata** ($P_d$): è l'energia persa nella resistenza interna del generatore
3. **Potenza erogata** ($P_e$): è la potenza trasferita la carico
Queste quantità sono legate dal bilancio energetico: $$P_g = P_d + P_e$$Il **rendimento** ($\eta = \frac{P_e}{P_g}$)
#### Calcolo delle potenza nel generatore reale di tensione
![[image-1383.png]]
Consideriamo un generatore reale di tensione con resistenza interna $R_g$ hce alimenta un carico $R_l$ in un circuito a maglia unica. La corrente del circuito è data da: $$I = \frac{V_g}{R_g + R_l}$$Dove $V_g$ è la tensione nominale del generatore. 
![[image-1384.png]]
Da questa equazione possiamo calcolare:
1. Potenza generata: $$P_g = V_g \cdot I = \frac{V_g ^ 2}{R_g + R_l}$$
2. Potenza dissipata (nella resistenza interna): $$P_d = I^2 \cdot R_g = \frac{V_g ^ 2 \cdot R_g}{(R_g + R_l)^2}$$
3. Potenza erogata (al carico): $$P_e = I^2 \cdot R_l = \frac{V_g^2 \cdot R_l}{(R_g + R_l) ^ 2}$$
#### Condizione di massimo trasferimento di potenza
Il **massimo trasferimento di potenza** si verifica quando la resistenza del carico $R_l$ è uguale alla resistenza interna del generatore $R_g$. In questa condizione $$R_ l  = R_g$$La potenza erogata al carico è massima, ma il rendimento ($\eta$) è solo del 50% poichè metà della potenza è dissipata nella resistenza interna
#### Rendimento e potenza al limite
1. **Quando $R_l \rightarrow \infty$**
   Il rendimento $\eta$ tende a 1, ma la potenza erogata ($P_e$) tende a 0. Questo significa che per massimizzare l'efficienza energetica, il trasferimento di potenza diventa estremamente lento.
2. **Quando $R_l \rightarrow 0$**
   La potenza erogata è nulla, poichè tutta la corrente si dissipa nella resistenza interna senza compiere lavoro utile. 
Questi concetti si applicano a tutte le forme di energia (elettrica, termica, meccanica), dove un aumento della potenza trasferita è sempre associato a maggiori perdite.
#### Trasferimento di potenza nei dispositivi di uso quotidiano
Un esempio pratico è la **ricarica dei telefoni**. I caricabatterie sono progettati con differenti livelli di potenza:
- **Caricatori lenti**: Trasferiscono energia in modo efficiente ma richiedono più tempo.
- **Caricatori veloci**: Permettono una ricarica rapida, ma con maggiori perdite di energia.
Questa variazione è dovuta al concetto di trasferimento di potenza: caricatori con potenza maggiore trasferiscono energia più velocemente, ma con un rendimento inferiore.
#### Analisi del massimo trasferimento di potenza
Il trasferimento di potenza da un generatore reale a un carico dipende dalla relazione tra la **resistenza interna del generatore** ($R_g$) e la **resistenza del carico** ($R_l$). La potenza erogata è massima quando $R_l$ è opportunamente scelto, come stabilito dal **teorema del massimo trasferimento di potenza**. Vediamo i dettagli di questo comportamento.
##### Formula della potenza erogata
La potenza erogata al carico $R_l$ è data dalla formula: $$P_e = \frac{V_g ^ 2 \cdot R_1}{(R_g + R_l)^2}$$Dove:
- $V_g$ è la tensione nominale del generatore
- $R_g$ è la resistenza interna del generatore
- $R_l$ è la resistenza del carico
##### Comportamento ai limiti di $R_l$
1. Quando $R_1 \rightarrow 0$
   La potenza erogata è nulla, perchè $R_l$ è al numeratore
2. Quando $R_1 \rightarrow \infty$
   Anche in questo caso, la potenza erogata tende a zero, perchè il termine $(R_g + R_l)^2$ al denominatore cresce indefinitamente. 
#### Analisi grafica della potenza erogata
![[image-1385.png]]
Tracciando il grafico di $P_e$ in funzione di $R_l$, si osserva che la curva inizia da 0, sale fino a un massimo per poi tornare a 0. Poichè la funzione è continua (essendo un rapporto di polinomi), esiste un punto $R_l^*$ per cui la potenza erogata raggiunge il massimo. Questo punto rappresenta la condizione ottimale per il massimo trasferimento di potenza. 
##### Derivata della potenza per determinare $R_l^*$
Per trovare il valore di $R_l$ che massimizza $P_e$, calcoliamo la derivata della potenza rispetto a $R_l$ e la poniamo ancora uguale a 0: $$\frac{dP_e}{dR_l} = 0$$La derivata si calcola utilizzando la regola del quoziente: $$\frac{dP_e}{dR_l} = \frac{V_g^2 \cdot [(R_g + R_l)^2 - 2R_l \cdot (R_g + R_l)]}{(R_g + R_l)^4}$$Poichè il denominatore non può essere nullo ($R_g > 0$), è sufficiente annullare il numeratore: $$(R_g + R_l)^2 - 2R_l \cdot (R_g + R_l) = 0$$Espandendo e semplificando: $$R_g^2 + 2R_gR_l + R_l^2 - 2R_lR_g-2R_l^2 = 0$$$$R_g^2 - R_l^2 = 0$$Da cui: $$R_l = R_g$$
#### Condizione di massimo trasferimento di potenza
La potenza erogata è massima quando: $$R_l^* = R_g$$Questo significa che per massimizzare la potenza trasferita al carico, la resistenza del carico deve essere uguale alla resistenza interna del generatore.
##### Applicazione pratica
In applicazioni pratiche, come i caricabatterie, il sistema generatore-carico è progettato per adattare $R_l$ a $R_g$ (o viceversa)  al fine di massimizzare il trasferimento di potenza. Questo ottimizza la velocità di ricarica ed efficienza energetica, ma può essere accompagnato da procedure per limitare eventuali perdite o danni da surriscaldamento. 
#### Massima potenza, rendimento e dualità nei generatori reali
![[image-1386.png]]
##### Condizioni di massima potenza e rendimento
Quando la **resistenza del carico** ($R_l$) è uguale alla **resistenza interna del generatore** ($R_g$), la potenza erogata è massima, ma il **rendimento** ($\eta$) non è ottimale. Questo perchè, in questa condizione, metà dell'energia viene dissipata nella resistenza interna. Il rendimento è quindi dato da: $$\eta = \frac{P_e}{P_g} = \frac 1 2$$Questo implica che, sebbene il **trasferimento di potenza** sia massimo, dal punto di vista dell’economia energetica, la situazione è tutt’altro che ideale, poiché metà dell’energia è sprecata.
##### La potenza generata e dissipata
Quando $R_l = R_g$, la potenza generata dal generatore si divide equamente: 
- Potenza dissipata nella resistenza interna ($P_d$): $$P_d = \frac{V_g^2}{4R_g}$$
- **Potenza erogata al carico ($P_e$)**: $$P_e = \frac{V_g ^ 2}{4R_g}$$
La potenza totale generata è quindi: $$P_g = P_e + P_d = \frac{V_g ^ 2}{2R_g}$$
#### Rendimento a differenti valori di $R_l$
1. **Caso $R_l \rightarrow 0$**
   La potenza dissipata è massima, ma la potenza erogata è nulla, poiché il carico è un cortocircuito. In questa condizione, tutto l’energia viene dissipata internamente.
2. **Caso $R_l \rightarrow \infty$**
   Il rendimento $\eta$ tende a 1, ma la potenza erogata ($P_e$) tende a 0, rendendo i sistema inefficace per trasferire energia utile. 
#### Dualità col generatore di corrente
![[image-1387.png]]
Nel caso del **generatore reale di corrente**, il comportamento è duale rispetto al generatore di tensione. La potenza e la tensione tra i nodi vengono calcolate in modo analogo, utilizzando le conduttanze invece delle resistenze. La corrente erogata dal generatore ideale è: $$I = \frac{V}{G_g + G_l}$$Dove: 
- $G_g = \frac 1 {R_g}$ è la conduttanza interna del generatore
- $G_l = \frac 1 {R_l}$ è la conduttanza del carico
##### Differenza del potenziale fra i nodi
La tensione fra i nodi A e B si calcola come: $$V_{AB} = I \cdot \frac 1 {G_g + G_l}$$Oppure, direttamente: $$V_{AB} = I_G \cdot \frac{G_g \cdot G_l}{G_g + G_l}$$Questa relazione rappresenta la dualità del generatore di corrente rispetto al generatore di tensione. 
#### Calcolo delle potenze nel generatore di corrente
1. Potenza generata ($P_g$): $$P_g = I_G^2 \cdot \frac 1 {G_g + G_l}$$
2. Potenza dissipata ($P_d$): $$P_d = I_G^2 \cdot \frac 1 {G_g}$$
3. Potenza erogata ($P_e$): $$P_e = I_G ^ 2 \cdot \frac 1 {G_l}$$![[Pasted image 20241211164120.png]]
#### Dualità nei generatori reali e equivalenza circuitale
##### Dualità fra resistenza e conduttanza
- **Resistenza** ($R$) con **conduttanza** ($G$), dove $G = \frac 1 R$
- **Corrente** ($I$) con **Tensione** (V)
Ad esempio: 
- La potenza dissipata nel generatore di corrente è: $P_d = V_{AB}^2 \cdot G_g$. Dove $V_{AB}$ è la tensione fra i terminali $A$ e $B$, e $G_g$ è la conduttanza interna. 
##### Rendimento per generatore reale di corrente
Anche il rendimento $\eta$ segue la stessa logica del generatore reale di tensione, con la conduttanza al posto della resistenza. E' definito come: $$\eta = \frac {P_e} {P_g} = \frac {G_l}{G_g + G_l}$$Dove:
- $G_l$ è la conduttanza del carico
- $G_g$ è la conduttanza interna del generatore. 
Questa relazione mostra che il rendimento dipende direttamente dalla conduttanza del carico, con dinamiche analoghe a quelle viste per la resistenza nei generatori di tensione. 
#### Analisi del massimo trasferimento di potenza. 
![[image-1388.png]]
Il massimo trasferimento di potenza per un generatore di corrente si verifica quando: $$G_l = G_g$$In questa condizione:
- La potenza erogata è massima. 
- Il rendimento $\eta$ è pari a $\frac 1 2$, indicando che metà della potenza generata è dissipata dalla conduttanza interna. 
![[image-1389.png]]
#### Equivalenza dei generatori reali
##### Definizione di equivalenza
Un **generatore reale di tensione** e un **generatore reale di corrente** possono essere resi equivalenti se soddisfano determinate condizioni. Questo principio è un'estensione dell'equivalenza già nota per altri elementi circuitali (resistori, condensatori, induttori). L'equivalenza dei generatori reali afferma che un generatore reale di tensione può essere sostituito da un generatore reale di corrente (e viceversa) senza che le grandezze elettriche osservabili all'esterno del circuito cambino.
##### Condizioni per equivalenza
L'equivalenza è garantita se:
1. La tensione nominale $V_g$ e la corrente nominale $I_g$ soddisfano la relazione: $$V_g = I_g \cdot R_g$$Dove $R_g$ è la resistenza interna del generatore di tensione o il reciproco della conduttanza interna del generatore di corrente. 
2. Le resistenze interne del generatore reale di tensione $R_g$ e dle generatore reale di corrente $R_g$ sono uguali. 
#### Implicazioni pratiche dell'equivalenza
Quando si osserva un generatore reale, come una batteria o un alimentatore, esso può essere rappresentato circuitalmente in due modi equivalenti:
1. **Generatore reale di tensione**: Modello costituito da un generatore ideale di tensione in serie con una resistenza interna.
2. **Generatore reale di corrente**: Modello costituito da un generatore ideale di corrente in parallelo con una conduttanza interna.
Per un carico esterno $R_l$, i due modelli sono indistinguibili se le condizioni di equivalenza sono soddisfatte. 
#### Estensione del concetto di equivalenza
L’equivalenza tra generatori reali si aggiunge a quella tra altri componenti circuitali, come:
- Resistori in serie e in parallelo.
- Condensatori e induttori equivalenti.
- Generatori ideali di tensione in serie e generatori ideali di corrente in parallelo.
Questi concetti permettono di semplificare circuiti complessi mantenendo inalterate le prestazioni elettriche.
### Analisi dell'equivalenza nei generatori reali
L’equivalenza tra un **generatore reale di tensione** e un **generatore reale di corrente** si basa sul fatto che, dal punto di vista esterno (corrente e tensione misurabili), i due circuiti si comportano in modo identico. Questo principio consente di rappresentare un generatore reale in due modi equivalenti utilizzando componenti diversi, purché vengano rispettate alcune condizioni.
#### Dimostrazione dell'equivalenza
![[image-1391.png]]
1. Caso limite: **cortocircuito** ($R_l = 0$)
   Quando il carico $R_l$ è un cortocircuito:
	- Nel **generatore reale di tensione**, la corrente di cortocircuito ($I_{cc}$) è data da: $$I_{cc} = \frac {V_g}{R_g}$$Dove $V_g$ è la tensione ideale del generatore e $R_g$ la resistenza interna. 
	- Nel **generatore reale di corrente**, la corrente di cortocircuito è: $$I_{cc} = I_g$$Dove $I_g$ è la corrente ideale del generatore
	Per l'equivalenza, le correnti di cortocircuito devono essere uguali $$\frac {V_g}{R_g} = I_g$$
2. Caso limite: **Circuito aperto** ($R_l \rightarrow \infty$) 
   Quando il carico è staccato ($R_l = \infty$)
    - Nel **generatore reale di tenisone**, la tensione a vuoto ($V_0$) è uguale alla tensione ideale del generatore: $$V_0 = V_g$$
    - Nel **generatore reale di corrente**, la tensione a vuoto è data dalla relazione fra la corrente del generatore e la resistenza interna: $$V_0 = I_g \cdot R_g$$
    Per l'equivalenza, le tensioni a vuoto devono essere uguali: $$V_g = I_g \cdot R_g$$
##### Condizioni di equivalenza
Le due condizioni sopra devono essere soddisfatte simultaneamente per garantire l’equivalenza:
1. La corrente di cortocircuito è identica: $$\frac {V_g}{R_g} = I_g$$
2. La tensione a vuoto è identica: $$V_g = I_g \cdot R_g$$
Da  queste equazioni, si deduce che la **resistenza interna** del generatore di tensione $R_g$ e del generatore di corrente $R_g$ devono essere uguali, e che $V_g$ e $I_g$ sono legati da $$V_g = I_g \cdot R_g$$
#### Applicazione: modelli equivalenti
![[image-1392.png]]
Se queste condizioni sono rispettate:
- Un generatore reale di tensione può essere sostituito da un generatore reale di corrente e viceversa.
- Dal punto di vista del carico $R_l$, il comportamento elettrico (tensione e corrente) è identico, indipendentemente dal modello utilizzato. 
##### Estensione del concetto: la retta di carico
L’equivalenza dei generatori è strettamente legata al concetto di **equazione caratteristica del circuito**, che nei circuiti lineari si manifesta come **retta di carico**.
- La retta di carico rappresenta la relazione tra tensione e corrente in un generico blocco circuitale lineare.
- Se un generatore (o un blocco equivalente) è connesso a un carico, la retta di carico descrive l’interazione tra il generatore e il carico.
### Equazione di porta e retta di carico
![[image-1393.png]]
Una **rete circuitale generica** (lineare o non lineare) può essere rappresentata come un blocco connesso a due terminali, dove si misura: 
- La **tensione di porta** ($V_{AB}$) fra i terminali $A$ e $B$
- La **corrente di porta** ($I_{AB}$) attraverso i terminali
Queste grandezze non sono indipendenti, ma collegate da una relazione matematica detta **equazione di porta**, che caratterizza il comportamento del blocco.
#### Equazione di porta: concetto generale
Per un circuito generico, lineare o non lineare, l’equazione di porta descrive tutti i valori ammissibili di tensione e corrente. Se si varia il carico connesso alla rete, $V_{AB}$ e $I_{AB}$ assumeranno coppie di valori che **giacciono su una curva nel piano tensione-corrente**. Questa curva è determinata dalle caratteristiche interne del circuito.
#### Caso dei circuiti lineari: la retta di carico
Nel caso di un **circuito lineare**, l’equazione di porta si semplifica a una relazione lineare, e la curva diventa una **retta**. Questa retta, chiamata **retta di carico**, rappresenta: $$V_{AB} = V_g - I_{AB} \cdot R_g$$Dove:
- $V_g$ è la tensione nominale del generatore
- $R_g$ è la resistenza interna del generatore
Tutti i valori ammissibili di $V_{AB}$ e $I_{AB}$ saranno punti su questa retta. 
#### Concetto di equivalenza fra blocchi circuitali
Due blocchi circuitali (anche molto diversi per complessità interna) sono equivalenti dal punto di vista esterno se hanno **la stessa equazione di porta**. Nel caso lineare, questa condizione si riduce ad avere **la stessa retta di carico**. Ad esempio, un blocco con tre elementi interni può essere equivalente a un blocco con milioni di elementi, perchè la relazione tensione-corrente misurata all'esterno sia identica
##### Importanza dell'equivalenza
L’equivalenza consente di semplificare modelli circuitali complessi:
- Si può sostituire un circuito complicato con un blocco più semplice che conserva le stesse proprietà esterne.
- Questo principio è fondamentale per modellare fenomeni fisici, biologici o tecnici con circuiti elettrici.
#### Applicazione dell'equivalenza: modellazione e semplificazione
Quando si modella un sistema complesso (ad esempio, un fenomeno biologico o un processo fisico), inizialmente si potrebbe costruire un modello dettagliato con molti componenti. Tuttavia, tale modello potrebbe essere ingombrante da utilizzare.
##### Semplificazione del modello
Utilizzando il concetto di equazione di porta:
1. Si identifica un blocco equivalente che abbia la stessa equazione di porta (o la stessa retta di carico nel caso lineare).
2. Il blocco originale, anche se complesso, può essere sostituito da un circuito più semplice con un comportamento esterno identico.
#### Retta di carico e punto di lavoro nei generatori reali
![[image-1394.png]]
##### Relazione fra tensione e corrente in un generatore reale
Il **generatore reale** è descritto da una relazione fra:
- La **tensione ai terminali** ($V_{AB}$) del carico
- La **corrente** ($I_{AB}$) che attraversa il carico
Queste grandezze sono legate dalla **retta di carico**, che rappresenta graficamente il comportamento del generatore quando connesso a diversi carichi.
##### Equazione della retta di carico
Consideriamo un generatore reale composto da una tensione ideale ($V_g$) in serie con una resistenza interna ($R_g$) e connesso a un carico generico $R_L$. Utilizzando la **Legge di Kirchhoff delle tensioni (KVL)**, otteniamo: $$V_g = I_{AB} \cdot R_g + V_{AB}$$Da cui: $$V_{AB} = V_g - I_{AB} \cdot R_g$$Questa è l'equazione della retta di carico:
- **Intercetta sull'asse** $V_{AB}: \space V_{AB} = V_g$ quando $I_{AB} = 0$ (circuito aperto). 
- **Intercetta sull'asse** $I_{AB}: \space I_{AB} = \frac{V_g}{R_g}$ quando $V_{AB} = 0$ (cortocircuito). 
##### Analisi dei punti di intersezione
I punti estremi della retta di carico sono: 
1. **Cortocircuito** ($R_L = 0$):
   La corrente è massima e pari a: $$I_{cc} = \frac{V_g}{R_g}$$Mentre la tensione ai terminali è zero ($V_{AB} = 0$)
2. **Circuito aperto** ($R_L \rightarrow \infty$)
   La tensione è massima e pari a: $$V_0 = V_g$$Mentre la corrente ai terminali è nulla ($I_{AB} = 0$)
##### Punto di lavoro
Quando il generatore è connesso a un carico resistivo ($R_L$)
- La relazione tensione-corrente del carico è data dalla **legge di Ohm**: $$V_{AB} = I_{AB} \cdot R_L$$
Il **punto di lavoro** si ottiene graficamente come l’intersezione tra:
1. La **retta di carico** del generatore.
2. La retta caratteristica del carico, definita dalla relazione $V_{AB} = I_{AB} \cdot R_L$
##### Effetti della variazione della resistenza di carico
1. **Riduzione di $R_L$** (verso 0)
   La pendenza della retta del carico diminuisce, avvicinandosi al punto di cortocircuito. La corrente aumenta, mentre la tensione diminuisce.
2. **Aumento di $R_L$** (verso $\infty$)
   La pendenza della retta del carico diventa più verticale, avvicinandosi al punto di circuito aperto. La tensione aumenta, mentre la corrente diminuisce.
##### Interpretazione grafica
Il grafico delle rette di carico e del carico permette di risolvere il circuito in modo visivo, individuando il punto di lavoro. Questo approccio, anche se non frequentemente utilizzato in applicazioni pratiche, è utile per comprendere come il generatore e il carico interagiscono.
#### Equivalenza fra generatori reali e teoremi fondamentali
![[image-1395.png]]
##### Equivalenza fra generatori reali di tensione e correnti
Abbiamo visto che un **generatore reale di tensione** è equivalente a un **generatore reale di corrente** a condizione che:
1. **Resistenza interna identica**: $$R_{vg} = R_g$$
2. **Relazione fra tensione e corrente** $$V_g = I_g \cdot R_g$$
Questa equivalenza si basa sul fatto che entrambi i generatori condividono:
- La stessa **corrente di cortocircuito** ($I_{cc} = \frac {V_g}{R_g}$)
- La stessa **tensione a vuoto** $V_0 = V_g$ 
Dal punto di vista esterno, i due generatori sono indistinguibili poiché hanno la stessa **retta di carico**.
##### Implicazioni della retta di carico
![[image-1396.png]]
Per due generatori equivalenti:
- La **retta di carico** è identica, poiché la resistenza interna è la stessa.
- L’equivalenza garantisce che le equazioni di porta siano identiche, permettendo la sostituzione di uno con l’altro senza modificare le proprietà elettriche misurate all’esterno.
##### Modelli pratici di alimentatori
![[image-1397.png]]
Dal punto di vista pratico:
- Un alimentatore può essere modellato come un **generatore reale di tensione** o come un **generatore reale di corrente**, a seconda delle necessità dell’analisi.
- Questo approccio semplifica l’interpretazione e la progettazione di circuiti elettrici.
### Teoremi fondamentali: Thévenin e Norton
Nella prossima lezione, approfondiremo due teoremi fondamentali:
1. **Teorema di Thévenin**: Qualsiasi circuito lineare può essere rappresentato come un generatore reale di tensione con una resistenza interna.
2. **Teorema di Norton**: Qualsiasi circuito lineare può essere rappresentato come un generatore reale di corrente con una conduttanza interna.
Questi teoremi dimostrano che:
- Qualsiasi circuito lineare, per quanto complesso, può essere semplificato in un modello equivalente contenente solo due elementi (tensione/corrente ideale e resistenza/conduttanza interna).
- Questa semplificazione è un risultato fondamentale per l’analisi circuitale.