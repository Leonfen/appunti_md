# Trasporto attraverso dominio di forma variabile
Riprendendo la scorsa lezione, è stato analizzato un esempio in cui si descriveva il trasporto all’interno di un dominio di forma variabile (ad esempio una sezione circolare o quadrata), in contatto da un lato con una **soluzione ideale** e dall’altro con uno **scarico ideale**. Entrambe le sezioni mantengono **concentrazione costante** del soluto, sia nel tempo che nello spazio:
- La **sezione di ingresso** è caratterizzata da una concentrazione omogenea in ogni punto;
- La **sezione di uscita** mantiene lo stesso comportamento ideale.
Un esempio concreto considerato è stato quello di un **pezzo di tessuto** (es. in una biopsia), oppure di un fluido all’interno di un **tubicino in idrogel**, in cui si vuole descrivere il **trasporto di materia** in termini pratici.
## Profilo di concentrazione in un regime stazionario
Nelle precedenti lezioni è stata introdotta l’equazione di bilancio della materia. In particolare, si è osservato che, in **assenza di reazioni chimiche** e in **regime stazionario**, il profilo di concentrazione assume una **forma lineare**. In simboli: $$\frac{d^2C}{dx^2} = 0 \quad \Rightarrow \quad C(x) = C_{0} + (C_{L} - C_{0}) \frac{x}{L}$$Dove:
- $C(x)$ è la concentrazione lungo la direzione $x$
- $C_{0}$ e $C_{L}$ sono concentrazioni all'estremità del dominio
- $L$ è la lunghezza del dominio di trasporto.
Questo risultato è valido **solo** in condizioni stazionarie e in assenza di fonti o pozzi di massa (cioè senza reazioni chimiche). Questo approccio consente di modellare il comportamento della diffusione semplice in strutture ideali e simmetriche.
## Profilo di concentrazione lineare
Inizialmente, si è osservato che la concentrazione del soluto all'interno del sistema si distribuisce in maniera lineare. Questo significa che il gradiente di concentrazione, in un contesto ideale, decresce in modo costante lungo il percorso del soluto attraverso il mezzo considerato.
### Modello semplificato a due strati di tessuto
Per semplificare l'analisi, si è scelto di studiare il trasporto della materia al di sotto di un _patch_, ovvero un sistema a rilascio controllato a contatto con un tessuto biologico. L'obiettivo era osservare come il soluto si muove attraverso due strati distinti di tessuto.
Questi due strati si differenziano per la loro **struttura fisica**, e di conseguenza, per il loro effetto sulla **mobilità del soluto** (indicato con $J$). La differenza strutturale si traduce in una diversa resistenza al trasporto. Ad esempio, un tessuto come la gengiva, generalmente più idratato, oppone una resistenza inferiore rispetto a un tessuto come il derma, che funge da barriera naturale più rigida.
#### Impostazione dell'asse di riferimento e profilo di concentrazione
Si considera un asse di riferimento parallelo al dispositivo di trasporto, con l’origine posta nella sezione di ingresso del soluto. La sezione di uscita si trova a una distanza $L$ dall'ingresso
Nel caso di un mezzo **omogeneo**, la concentrazione varia linearmente lungo la direzione $z$. Si definisce un profilo di concentrazione tale che al concentrazione alla sezione di ingresso ($z = 0$) sia $C_{1}$, e alla sezione di uscita ($z = L$) sia $C_{2}$. Si osserva quindi che: $$C_{1} > C_{2}$$Il gradiente di concentrazione $\frac{dC}{dz}$, cioè la derivata della concentrazione rispetto alla posizione, risulta **costante**: $$\frac{dC}{dz} = \frac{C_{2} - C_{1}}{L}$$Essendo il profilo lineare, questa pendenza rappresenta l'andamento della concentrazione in ogni punto lungo l'asse. 
#### Calcolo del flusso e legge di Fick
Il **flusso di materia** attraverso una sezione del tessuto viene espresso come: $$J = -D \cdot \frac{dC}{dz}$$Dove:
- $J$ è il flusso molare per unità di superficie
- $D$ è il coefficiente di diffusione del soluto
- $\frac{dC}{dz}$ è il gradiente di concentrazione
Il segno negativo indica che il trasporto avviene nella direzione di decrescente concentrazione.
In questo modello, si è anche ipotizzato che l’**area della sezione trasversale** del canale di trasporto sia **costante** lungo l’intero percorso del soluto. Questa semplificazione consente di trattare il problema come un sistema lineare a geometria fissa.
##### Concetto di portata molare
La **portata molare** (quantità di soluto trasportata per unità di tempo) è proporzionale al flusso $J$ e dell'area $A$ della sezione trasversale: $$\dot{n} = J \cdot A = -D \cdot A \cdot \frac{C_{2}-C_{1}}{L}$$Questo tipo di formulazione è del tutto analogo alla legge di Ohm per i circuiti elettrici, dove il flusso di materia corrisponde alla corrente elettrica, il gradiente di concentrazione rappresenta la differenza di potenziale e l’inverso del coefficiente di diffusione rappresenta una **resistenza al trasporto**.
##### Interpretazione in termini di resistenza
Infine, si può identificare il **trasporto del soluto** come un fenomeno guidato da una forza (differenza di concentrazione) ostacolata da una **resistenza** del mezzo: $$J = \frac{\Delta C}{R}$$Dove:
- $\Delta C = C_{1} - C_{2}$
- $R = \frac{L}{D}$ rappresenta la resistenza al trasporto. 
Questo approccio concettuale permette di estendere il modello anche a sistemi più complessi, come quelli multistrato, semplicemente combinando in serie le resistenze dei singoli strati.
##### Estensione al caso a più strati: resistenze in serie
Quando il soluto attraversa **più strati di tessuto**, ognuno con proprietà diverse, è possibile estendere il modello lineare trattando ogni strato come una **resistenza al trasporto**. Questo approccio consente di utilizzare un'analogia elettrica: ogni strato è assimilabile a una **resistenza in serie**.
Ad esempio, supponiamo che il primo strato (come l'epitelio) sia molto più impermeabile rispetto al secondo (come il connettivo). In tal caso, il primo strato opporrà una maggiore resistenza al passaggio del soluto, rallentando il processo complessivo di diffusione.
La **resistenza totale al trasporto** sarà data dalla somma delle resistenze dei singoli strati: $$R_{\text{totale}} = R_{1} + R_{2} = \frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}$$Dove:
- $L_{i}$ è lo spessore dell'i-esimo strato
- $D_{i}$ è il coefficiente di diffusione nell'i-esimo strato.
Il flusso molare totale attraverso il sistema multistrato è quindi: $$J = \frac{\Delta C}{R_{\text{totale}}} = \frac{C_{1} - C_{3}}{\frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}}$$Dove $C_{1}$ è la concentrazione alla superficie d'ingresso e $C_{3}$ quella all'uscita dell'intero sistema. 
#### Profilo di concentrazione nei sistemi stratificati
Il profilo di concentrazione non sarà più una retta unica, ma un **segmento spezzato** con due tratti lineari, ciascuno relativo a uno dei due strati. Questo perché all'interno di ogni strato il profilo resta lineare, ma con **pendenze diverse**, determinate da ciascun coefficiente di diffusione.
Nel primo strato (spessore $L_{1}$): $$\frac{dC}{dz} = \frac{C_{2} - C_{1}}{L_{1}}$$Nel secondo strato (spessore $L_{2}$): $$\frac{dC}{dz} = \frac{C_{3} - C_{2}}{L_{2}}$$Quindi, la **discontinuità del gradiente** di concentrazione tra i due strati è una diretta conseguenza della **discontinuità nelle proprietà diffusionali** dei materiali. Tuttavia, affinché il sistema sia in equilibrio, il flusso deve rimanere **costante** in entrambi gli strati: $$J = -D_{1} \cdot \frac{C_{2} - C_{1}}{L_{1}} = -\frac{D_{2}\cdot(C_{3} - C_{2})}{L_{2}}$$
#### Importanza della geometria e delle condizioni al contorno
L'intero modello assume che:
- la **sezione trasversale** sia costante lungo l’asse $z$
- Le **condizioni al contorno** siano ben definite, ovvero $C_{1}, C_{2}, C_{3}$ siano noti o determinabili da misure sperimentali. 
Queste ipotesi permettono una descrizione analitica accurata del sistema e la previsione del comportamento del soluto.
Questo approccio stratificato fornisce un modello teorico utile per analizzare molti sistemi biologici reali, come il trasporto attraverso la pelle, le mucose o i dispositivi di somministrazione transdermica. In sintesi:
- Il flusso $J$ è guidato da una differenza di concentrazione,
- La resistenza totale è la somma delle resistenze parziali,
- Il profilo di concentrazione assume tratti lineari distinti per ciascun strato,
- Il flusso resta costante in regime stazionario.
#### Resistenza al trasporto: definizione e fattori influenti
La **resistenza al trasporto** di una specie chimica attraverso un mezzo aumenta in due condizioni fondamentali:
1. Quando è maggiore la **lunghezza del tratto** che la specie deve attraversare;
2. Quando sono più **bassi i coefficienti di diffusione** (o mobilità) del soluto nel mezzo attraversato.
In altre parole, maggiore è lo spessore della regione (es. tessuto biologico) e minore è la capacità del soluto di muoversi al suo interno, più difficile sarà il passaggio, e quindi più **ripida** sarà la pendenza nel profilo di concentrazione.
Se, ad esempio, un soluto passa prima attraverso la pelle e poi nella gengiva, poiché quest’ultima è più idratata, ci si aspetta che i suoi **coefficienti di diffusione** siano maggiori. Ciò implica che la **resistenza al trasporto** sarà **minore nella gengiva** e quindi anche la pendenza del profilo di concentrazione sarà **meno accentuata**.
#### Continuità del flusso e discontinuità della concentrazione
Durante il trasporto attraverso due fasi differenti, uno degli aspetti fondamentali è la **continuità del flusso**. Questo significa che, anche se il materiale attraversa zone con proprietà diverse, il **flusso molare** (J) deve rimanere costante in condizioni stazionarie.
Tuttavia, la **concentrazione** può subire un **salto all’interfaccia tra due fasi** differenti. Tale discontinuità non è arbitraria, ma dipende da una proprietà termodinamica ben definita: la **solubilità** del soluto nelle due fasi. $$\begin{gather}
J_{1} = J_{2} \quad \text{(continutà del flusso)} \\ C_{1} \neq C_{2} \quad \text{(possibile salto di concentrazione se le solubilità sono diverse)} \end{gather}$$Se il soluto si trova a passare da una zona altamente idratata (idrofila) ad una più **idrofobica** (come la superficie della pelle), la sua **solubilità sarà inferiore** nella fase idrofobica. Questo può generare un **salto di concentrazione** all'interfaccia.
#### Caso di solubilità uniforme
Nel caso in cui il soluto attraversi due fasi **fortemente idratate**, la **solubilità è praticamente la stessa**. Anche se la mobilità (ovvero il coefficiente di diffusione) può variare, non si osservano salti di concentrazione significativi.
Un esempio utile è il confronto tra due idrogel con lo stesso contenuto d'acqua ma diversa **densità di fibre**. Le fibre rallentano il trasporto del soluto poiché ne allungano il **cammino medio**, ostacolando il movimento.
Fisicamente, è come camminare in un **canneteto** invece che in una **prateria**: nel primo caso ci si muove più lentamente perché occorre deviare continuamente il percorso. Analogamente, un soluto in un tessuto con più fibre impiega più tempo ad attraversarlo, pur essendo la **solubilità identica**.
#### Differenza di solubilità tra fasi: quando si manifesta
Una differenza di **solubilità** si manifesta quando si passa tra due fasi **chimicamente differenti**, come nel caso di:
- una fase idrofoba (es. epidermide),
- una fase idrofila (es. mucosa gengivale).
Questa discontinuità chimica comporta un salto di concentrazione all’interfaccia. Il fenomeno è descritto dalla legge di partizione, secondo cui: $$\frac{C_{1}}{C_{2}} = K$$Dove $K$ è il **coefficiente di ripartizione** (o solubilità relativa) fra le due fasi. 
### Modello di trasporto diffusivo a due strati
Nel caso in cui il trasporto sia **puramente diffusivo** e avvenga attraverso **due fasi diverse**, ma con **solubilità equivalente**, possiamo analizzare il sistema trattando ogni strato come una **resistenza** e descrivendo il trasporto con la **legge di Fick** in forma semplificata.
La forza motrice del trasporto è rappresentata dalla **differenza di concentrazione** tra i due estremi. Tale differenza può essere vista come un’**analogia alla tensione elettrica** che "spinge" il flusso. $$J = \frac{\Delta C}{R_{\text{tot}}}$$Dove:
- $J$ è il flusso di massa (mol/m²·s)
- $\Delta C$ è la differenza di concentrazione tra ingresso ed uscita.
- $R_{\text{tot}}$ è la **resistenza totale al trasporto**, data dalla somma delle resistenze parziali: $$R_{\text{tot}} = \frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}$$
Ogni tratto del profilo di concentrazione sarà lineare **all’interno di ogni fase**, ma la pendenza cambierà a seconda della resistenza locale.
#### Interpretazione fisica della "caduta" di concentrazione
La differenza di concentrazione tra i due lati di un sistema può essere interpretata come una **“caduta di potenziale”** analoga a quella elettrica: rappresenta il **“prezzo”** che il sistema paga per permettere il passaggio del soluto attraverso una resistenza. 
Maggiore è la **resistenza**, maggiore dovrà essere la **differenza di concentrazione** per mantenere lo stesso flusso. Questo principio richiama la formulazione della **legge di Ohm** adattata al trasporto diffusivo: $$J = \frac{\Delta C}{R}$$Dove:
- $J$ è il flusso 
- $\Delta C$ la forza spingente (differenza di concentrazione)
- $R$ la resistenza opposta dal mezzo. 
##### Resistenza totale al trasporto in un sistema a due fasi
Quando un soluto attraversa due fasi differenti, la **resistenza totale al trasporto** che esso incontra è la somma delle resistenze offerte da ciascuna fase. Indichiamo con $R_{J, 1}$ e $R_{J, 2}$ le resistenze associate rispettivamente alla fase 1 e alla fase 2. Allora, la resistenza totale risulta: $$R_{\text{tot}} = R_{j, 1} + R_{j, 2}$$Ogni contributo può essere calcolato come il rapporto tra lo spessore della fase e il coefficiente di diffusione nella stessa: $$R_{j, 1} = \frac{L_{1}}{D_{1}}, \quad R_{j, 2} = \frac{L_{2}}{D_{2}}$$Dove:
- $L_{1}$, $L_{2}$ sono gli spessori delle due fasi
- $D_{1}$, $D_{2}$ sono i rispettivi coefficienti id diffusione per la specie $J$.
### Generalizzazione al caso con salto di concentrazione
Finora si è considerato il caso in cui il soluto si dissolva nelle due fasi in modo analogo, ovvero con **solubilità identica**, per cui la concentrazione è continua all’interfaccia. Tuttavia, oggi si intende affrontare il caso più generale in cui **la concentrazione presenta un salto all’interfaccia** tra fase 1 e fase 2, dovuto a una diversa solubilità della specie $J$  nelle due fasi.
Questa discontinuità rappresenta una situazione più realistica in molti sistemi biologici e industriali.
#### Forma del profilo di concentrazione
Una domanda cruciale è se la presenza di un salto di concentrazione all’interfaccia modifichi la **forma del profilo di concentrazione** all'interno delle singole fasi.
La risposta è **no**: la forma dell’equazione che descrive la variazione della concentrazione in ciascuna fase resta invariata. Questo perché la **legge di bilancio di materia** che governa il comportamento del sistema non cambia.
#### Derivazione dell'equazione del bilancio di materia
Consideriamo un sistema unidimensionale lungo l’asse $z$, che presenta simmetria rispetto alle altre coordinate spaziali. Si analizza la variazione della concentrazione lungo questo asse usando un **volume di controllo differenziale**, compreso tra due sezioni: una a distanza $z$ e l'altra a $z + \Delta z$. 
In condizioni di:
- **Assenza di reazioni chimiche**
- **regime stazionario** (nessuna variazione nel tempo)
i termini di accumulo e generazione sono nulli. Il bilancio di materia allora impone che il flusso entrante nel volume di controllo sia uguale a quello uscente.
In forma matematica, per il flusso diffusivo $J$, si ottiene: $$\frac{d^2C_{J}}{dz^2} = 0$$Questa è l'equazione differenziale del secondo ordine che descrive il comportamento del sistema in ciascuna fase. 
#### Soluzione del profilo di concentrazione
La soluzione generale dell’equazione differenziale precedente è una retta. Dunque, il **profilo di concentrazione è lineare** in ciascuna fase.
Per la fase 1: $$C_{j}^{(1)}(z) = A_{1}z + B_{1}$$Per la fase 2: $$C_{j}^{(2)}(z) = A_{2}z + B_{2}$$Queste espressioni rappresentano la soluzione generale del profilo in assenza di generazione e in regime stazionario.
##### Condizioni al contorno
Poiché stiamo risolvendo due equazioni differenziali del secondo ordine, abbiamo bisogno di **quattro condizioni al contorno** per determinare le costanti $A_{1}, B_{1}, A_{2}, B_{2}$
Le condizioni tipiche sono:
1. Concentrazione nota all’ingresso della fase 1.
2. Concentrazione nota all’uscita della fase 2.
3. Continuità del **flusso diffusivo** all’interfaccia.
4. Discontinuità della **concentrazione** all’interfaccia (dovuta alla diversa solubilità).
In questo contesto, l’unico aspetto che cambia rispetto al caso trattato in precedenza è proprio la **condizione al contorno all’interfaccia**, in quanto ora bisogna tenere conto del **salto di concentrazione** legato al rapporto di solubilità tra le due fasi.
In sintesi:
- Le equazioni e la forma delle soluzioni restano **identiche**.
- Il profilo di concentrazione in ciascuna fase è **lineare**.
- Cambia solo il **valore della concentrazione all’interfaccia**, che deve essere calcolato tenendo conto del rapporto di distribuzione tra le due fasi.
Il salto all’interfaccia è un’informazione **aggiuntiva**, che completa la descrizione del sistema ma **non altera la natura delle equazioni del trasporto**.
Nel contesto dei fenomeni di trasporto, le **condizioni al contorno** descrivono il comportamento del sistema agli estremi del dominio di interesse, ossia all'ingresso e all'uscita. Esse sono fondamentali per definire univocamente le soluzioni delle equazioni di bilancio, come quella del bilancio di materia.
###### Prima condizione: concentrazione all'ingresso
La prima condizione al contorno si riferisce alla **concentrazione del soluto all'ingresso del sistema**. Supponiamo che la coordinata spaziale lungo il sistema sia $z$, e che l'ingresso corrisponda a $z = 0$. La condizione imposta è: $$C_{1}(0) = C_{0}$$Questo valore rappresenta la concentrazione nota all'ingresso del sistema. 
###### Seconda condizione: continuità della concentrazione all'interfaccia
Consideriamo ora un punto interno al sistema dove si ha il contatto tra due sezioni o due zone distinte, per esempio in $z = L_{1}$. La **seconda condizione al contorno** riguarda l'uguaglianza delle concentrazioni nelle due zone a tale punto di interfaccia: $$C_J^{(1)}(L_1) = C_J^{(2)}(L_1)$$Dove $C_{j}^{(1)}$ e $C_{j}^{(2)}$ sono le concentrazioni della specie $J$ nella sezione 1 e nella sezione 2, rispettivamente, valutate nel punto $z = L_{1}$. 
###### Terza condizione: continuità del flusso
Sempre in corrispondenza dell'interfaccia $z = L_{1}$, si impone la **continuità del flusso di massa**. $$J^{(1)}(L_1) = J^{(2)}(L_1)$$Dove $J^{(i)}$ rappresenta il flusso della specie nella sezione $i$. Ciò garantisce che la quantità di materia che lascia una fase sia uguale a quella che entra nell'altra. 
##### Considerazione sulla solubilità tra fasi diverse
Nel caso in cui il soluto sia presente in **due fasi differenti**, si introduce una **nuova complessità**: la solubilità della specie chimica può variare da una fase all’altra. Questo si verifica, ad esempio, quando un soluto disciolto nella saliva entra in contatto con i tessuti della guancia. In questo caso, la **concentrazione del soluto nel tessuto** non è necessariamente uguale a quella nella saliva, proprio a causa della diversa solubilità.
##### Coefficiente di partizione
Per modellare correttamente questo comportamento, si ipotizza che all’interfaccia tra due fasi sussista **l’equilibrio termodinamico**. Questo porta all’introduzione del **coefficiente di partizione** $K$, definito come: $$K = \frac{C_{\text{fase 1}}}{C_{\text{fase 2}}}$$Dove $C_{\text{fase 1}}$ e $C_{\text{fase 2}}$ sono le concentrazioni del soluto nelle due fasi in contatto. Il coefficiente $K$ descrive quanto il soluto preferisce un fase rispetto l'altra. 
Ad esempio, se si assume come fase di riferimento quella in cui si può misurare facilmente la concentrazione (come la saliva), si può scrivere. $$C_{1} = K \cdot C_{\text{rif}}$$Dove $C_{1}$ è la concentrazione del soluto nella fase interna (come il tessuto), e $C_{\text{rif}}$ quella nella fase di riferimento (la saliva).
##### Condizioni al contorno generali
Nel caso più generale, in presenza di due fasi con solubilità diverse, **le condizioni al contorno devono tener conto della discontinuità di concentrazione** all’interfaccia. Si descrivono quindi con l’ausilio del coefficiente di partizione, sia all’ingresso che all’uscita del sistema. Se all’uscita il soluto passa da una fase 2 a una fase di riferimento, si può scrivere: $$C_2 = K' \cdot C_{\text{rif}}$$Dove $K'$ è il coefficiente di partizione nella sezione di uscita. 
Queste relazioni sono fondamentali per modellare correttamente i fenomeni di trasporto in presenza di discontinuità di fase, come nel caso di processi di diffusione tra fase liquida e tessuto, tra membrana e fluido, ecc.
##### Equilibrio di concentrazione tra due fasi
Nel contesto dei fenomeni di trasporto tra due fasi, quando analizziamo l'interfaccia tra la **fase 1** e la **fase 2**, è importante considerare le concentrazioni che si stabiliscono all’equilibrio. La **concentrazione del soluto nella fase 2** in corrispondenza della **sezione** $N$ è espressa come: $$C_{2, N} = K_{N} \cdot C_{\text{riferimento}}$$Tuttavia, non è possibile scrivere direttamente un ciclo di equilibrio 0 a questo punto, perché le concentrazioni che si stabiliscono non corrispondono a quelle interne effettive. In particolare, la concentrazione che si ha in uscita dall’interfaccia non coincide con quella interna, quindi è errato assumere che l’equilibrio coinvolga direttamente le concentrazioni di riferimento senza mediazione.
Possiamo ipotizzare che vi sia un equilibrio **tra le due zone a cavallo dell’interfaccia**, ma non possiamo affermare che le concentrazioni di equilibrio siano semplicemente pari a quelle delle zone di riferimento. Sarebbe un’approssimazione non corretta, in quanto la concentrazione dipende dalle condizioni reali di trasferimento.
##### Terza condizione al contorno
Nel problema analizzato, la **terza condizione al contorno (boundary condition)** assume un ruolo centrale. Considerando la coordinata spaziale $z$, per $z = 0$, la concentrazione nella fase 1, indicata con $C_{1}$, sarà $$C_{1} = K_{1} \cdot C_{0}$$Questa relazione è derivata dalla quarta condizione, che lega la concentrazione in fase 1 a quella in fase 0 mediante il coefficiente di distribuzione $K_{1}$. Allo stesso modo, alla posizione $z = L$, viene fissata una condizione sulla concentrazione nella fase 2: $$C_{2} = K_{2} \cdot C_{L}$$Dove $C_{L}$ rappresenta la concentrazione imposta nella zona di scarico in equilibrio. 
#### Continuità dei flussi attraverso l'interfaccia
Un'altra condizione fondamentale riguarda la **continuità del flusso di massa** attraverso l’interfaccia. Indichiamo con $J_{z, 1}$ e $J_{z, 2}$ i flussi nella direzione $z$ nelle due fasi.
All'interfaccia, posta alla distanza $L_{1}$, si impone la condizione: $$J_{z1}(L_{1}) = J_{z{2}}(L_{1})$$Questa relazione garantisce la conservazione della massa e costituisce la **terza condizione di bilancio** del sistema.
##### Condizione di equilibrio alla frontiera (BC2)
Per quanto riguarda la seconda condizione al contorno, è necessario un approfondimento. Dobbiamo determinare come si equilibrano le concentrazioni realizzate nel punto di interfaccia. Le concentrazioni del soluto nelle due fasi in corrispondenza dell’interfaccia devono trovarsi in equilibrio secondo le **leggi di distribuzione**. In pratica, il rapporto tra le concentrazioni è legato al coefficiente di partizione tra le fasi.
Questo coefficiente riflette la **capacità del soluto di sciogliersi** in una fase rispetto all’altra. Per evitare di entrare nel dettaglio dei meccanismi di solubilizzazione, si assume un approccio semplificato: tutte le concentrazioni vengono riferite a una **fase di riferimento**.
Questa semplificazione consente di trattare le condizioni al contorno in modo uniforme. Se la fase di riferimento coincide con quella presente nel **serbatoio di alimentazione** o nel **serbatoio di scarico**, la condizione al contorno sarà più semplice, perché in quel caso non vi è differenza di solubilità e le concentrazioni risultano uguali: $$C_{\text{fase 1}} = C_{\text{fase 2}}$$
#### Condizione teorica di concentrazione all'interfaccia
Per descrivere con precisione il comportamento del soluto all’interfaccia, si introduce una **concentrazione teorica** $C_{M}$ che rappresenta la concentrazione del soluto qualora si sciogliesse **esattamente nella stessa fase** del serbatoio. Si assume quindi: $$C_{M} = \frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{1})}{K_{2}}$$In queste equazioni:
- $C_{1}(L_{1})$ è la concentrazione nella fase 1 in corrispondenza dell'interfaccia
- $C_{2}(L_{1})$ è la concentrazione nella fase 2 in corrispondenza dell'interfaccia
- $K_{1}$ e $K_{2}$ sono i coefficienti di ripartizione tra soluto e rispettive fasi.
Imponendo l’uguaglianza tra le due espressioni di $C_{M}$, si ottiene la **boundary condition 2** (BC2): $$\frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{2})}{K_{2}}$$Questa equazione consente di determinare una concentrazione incognita conoscendone una e i coefficienti di partizione. È un passaggio chiave nell’analisi dei sistemi bifasici con trasporto di massa.
##### Importanza della condizione di equilibrio interfacciale
Questo passaggio è uno dei più complessi da comprendere, in quanto richiede una piena consapevolezza del significato fisico del coefficiente di partizione. Esso rappresenta la tendenza del soluto a distribuirsi tra le due fasi a contatto all’interfaccia.
Se ci fossero dubbi su questa formulazione o sul suo significato, è opportuno soffermarsi e approfondire il concetto, poiché costituisce una base fondamentale per lo studio dei fenomeni di trasporto interfasici.
##### Determinazione delle costanti nei profili di concentrazione
Una volta definite le **quattro condizioni al contorno**, possiamo procedere con la **risoluzione completa del problema**. Ma perché proprio quattro? Perché dobbiamo determinare **quattro costanti ignote**:
- $A_{1}, B_{1}$: costanti nel profilo di concentrazione nella fase 1
- $A_{2}, B_{2}$: costanti del profilo nella fase 2. 
Le equazioni generali che descrivono l’andamento della concentrazione in ciascuna fase dipendono da queste costanti, e per identificarne i valori abbiamo bisogno di un sistema completo di quattro equazioni — appunto, le quattro condizioni al contorno.
##### Applicazione delle condizioni e risoluzione del sistema
Applicando le condizioni ai profili di concentrazione scritti in forma generica, è possibile risolvere il sistema tramite **sostituzione diretta**. Ciò consente di stimare i valori delle grandezze $A_{1}, B_{1}, A_{2}, B_{2}$, completando così l'analisi matematica del sistema.
Questa formulazione ci permette di **evitare la stima di un ulteriore coefficiente di partizione** tra la fase 1 e la fase 2, che altrimenti aggiungerebbe complessità al modello. Si tratta quindi di una scelta funzionale anche per **semplificare** l’analisi e migliorare la **gestione computazionale del problema**.
#### Profili di concentrazione e condizioni al contorno
Abbiamo osservato che, in molti problemi di trasporto, la **forma dei profili di concentrazione** rimane invariata, anche nel caso in cui si introducano delle riserve o modifiche strutturali. In particolare, ciò che può cambiare sono le **condizioni al contorno**: sebbene il loro numero resti costante, le espressioni possono essere modificate in base al sistema fisico considerato.
Nel contesto dello studio del trasporto tra due fasi, le due **domande chiave** che ci poniamo sono:
1. Qual è l’andamento dei profili di concentrazione?
2. Come si calcolano i flussi del soluto?
##### Determinazione dei flussi senza espressioni analitiche complesse
Per stimare i **flussi di materia** non è sempre necessario ricavare un’espressione analitica completa dei profili di concentrazione. Quando questi profili sono **lineari**, possiamo affermare che la derivata della concentrazione (ossia il **gradiente**) è costante e può essere stimata direttamente conoscendo le **concentrazioni alle estremità** delle fasi.
##### Continuità dei flussi tra due fasi
Alla **interfaccia tra due fasi**, imponiamo la **continuità del flusso** di materia. In regime **stazionario**, il flusso di soluto deve essere lo stesso in entrambe le fasi. Questo principio è analogo a quanto si studia nell’ambito dell’elettricità, quando si analizza il passaggio di corrente in un circuito con **resistenze in serie**: la corrente è identica in ogni tratto, ma cambia la **differenza di potenziale** a seconda della resistenza.
Allo stesso modo, nei fenomeni di trasporto, il **flusso resta costante** ma varia il **gradiente di concentrazione**, che rappresenta la “resistenza” al trasporto.
##### Flusso diffusivo: applicazione della legge di Fick
Nel caso in cui il trasporto avvenga per **diffusione semplice**, il flusso è descritto dalla **prima legge di Fick**: $$J = -D \frac{dC}{dz}$$Dove:
- $J$ è il flusso di massa
- $D$ è il **coefficiente di diffusione** del soluto nella fase considerata
- $\frac{dC}{dz}$ è il **gradiente di concentrazione** lungo la direzione $z$.
Poiché in molte applicazioni il profilo di concentrazione è **lineare**, possiamo stimare il gradiente come rapporto tra la differenza di concentrazione alle estremità della fase e la lunghezza della fase: $$J = -D \cdot \frac{C_{in}-C_{out}}{L}$$Dove:
- $C_{in}$: concentrazione all'ingresso della fase
- $C_{out}$: concentrazione all'uscita.
- $L$: lunghezza della fase
##### Flusso nella fase I: stima tramite condizione ai bordi
Consideriamo ora la fase I. Il flusso nella fase I si scrive come: $$J_{1} = -D_{1}\cdot\frac{(C_{1}(0) - C_{1}(L_{1}))}{L_{1}}$$Per rendere l’espressione più generale e facilmente misurabile, le concentrazioni sono espresse con riferimento alle condizioni nei **serbatoi di ingresso e uscita** (alimentazione e scarico), ovvero nei punti in cui la concentrazione del soluto può essere effettivamente determinata.
In particolare:
- La concentrazione **all'ingresso della fase I**, $C_{1}(0)$, può essere scritta come: $$C_{1}(0) = K_{1} \cdot C_{0}$$Dove $C_{0}$ è la concentrazione del soluto nel serbatoio di alimentazione e $K_{1}$ è il coefficiente di partizione tra il serbatoio e la fase I
- La concentrazione **all'interfaccia tra fase I e fase II**, $C_{1}(L_{1})$, si scrive: $$C_{1}(L_{1}) = K_{1} \cdot C_{N}$$Dove $C_{N}$ è la concentrazione del soluto nel serbatoio d'uscita (dove il soluto è disciolto nel liquido della fase II). 
  Pertanto, il **flusso nella fase I** può essere riscritto come: $$J_{1} = -K_{1}\cdot D_{1}\cdot \frac{C_{0}-C_{N}}{L_{1}}$$
##### Generalizzazione del flusso attraverso le due fasi
Un'espressione analoga si può scrivere per il **flusso nella fase II**, mantenendo il principio che **il flusso deve essere identico** per entrambe le fasi in regime stazionario.
Questa formulazione ci consente di ottenere un’espressione unica del flusso riferita alla **caduta totale di concentrazione** che si verifica tra l’ingresso e l’uscita del sistema, a prescindere dai dettagli interni delle due fasi.
L’intero ragionamento permette di esprimere il flusso in funzione di:
- **Dati misurabili** (concentrazioni nei serbatoi),
- **Proprietà fisiche del sistema** (coefficiente di diffusione e coefficienti di partizione),
- **Geometria del sistema** (lunghezze delle fasi).
Questa semplificazione è cruciale per l’analisi e la progettazione di sistemi in cui il soluto attraversa più fasi, come nei processi di estrazione, assorbimento o scambio ionico.
#### Analogia con legge di Ohm nei fenomeni di trasporto
Per comprendere meglio i fenomeni di trasporto, è utile riscrivere le equazioni che descrivono il flusso in un sistema multistrato facendo un’analogia con la legge di Ohm. In questa visione, la **forza spingente** che promuove un flusso $J_{x}$ o $J_{z}$ (a seconda della direzione considerata) può essere associata a una **differenza di potenziale**, mentre la resistenza al trasporto rappresenta l’opposizione al passaggio della specie.
Si può dunque affermare che la **resistenza totale al trasporto** si comporta come il reciproco di una **conducibilità**. Questo permette di sommare le resistenze parziali come si fa per le resistenze elettriche poste in serie. In simboli: $$J = \frac{\Delta C}{R_{\text{totale}}}$$Dove:
- $\Delta C$ è la differenza di concentrazione (forza spingente)
- $J$ è il flusso
- $R_{\text{totale}}$ è la somma delle resistenze parziali al trasporto
##### Identificazione delle resistenze nelle diverse fasi. 
È fondamentale comprendere che la **resistenza** di ciascuna fase è data dal rapporto tra la lunghezza della fase ($\Delta x$) e il coefficiente di diffusione ($D$) all'interno della stessa: $$R = \frac{\Delta x}{D}$$Nel caso in cui le due fasi coinvolte nel trasporto non abbiano la stessa solubilità per la specie in esame, il coefficiente di diffusione deve essere corretto tenendo conto del **coefficiente di partizione** $K$ della specie tra le due fasi. Pertanto, la resistenza per una fase di modifica in: $$R = \frac{\Delta x}{KD}$$Dove $K$ tiene conto della solubilità differente dlela specie trassportata nella fase di riferimento. 
Conoscendo i valori di $\Delta x, D, K$ per ciascuna fase, si può calcolare la resistenza totale del sistema come: $$R_{\text{totale}} = \sum_{i = 1}^2 \frac{\Delta x_{i}}{K_{i}D_{i}}$$Con questa informazione e conoscendo la differenza di concentrazione, è possibile determinare il flusso. 
##### Costruzione dei profili di concentrazione
Per determinare i profili di concentrazione all’interno delle diverse fasi, si parte dal presupposto che, in regime stazionario e in assenza di reazioni chimiche, la concentrazione varia linearmente lungo ciascuna fase. Il profilo generico può essere espresso nella forma: $$C_{i}(x) = A_{i}x + B_{i}$$dove $C_{i}(x)$ rappresenta al concentrazione della specie nella fase $i$ in funzione della distanza $x_{i}$ e $A_{i}, B_{i}$ sono costanti da determinare. 
Poiché ci sono due fasi, occorrerà determinare quattro costanti: $A_{1}, B_{1}$ per la fase 1 e $A_{2}, B_{2}$ per la fase 2. Queste costanti si determinano risolvendo un sistema di **quattro equazioni in quattro incognite**, ottenuto imponendo le **condizioni al contorno**.
##### Condizioni al contorno: determinazione delle costanti
Le condizioni al contorno specificano il valore della concentrazione alle interfacce del sistema. La **prima condizione al contorno** assegna il valore della concentrazione alla sezione d’ingresso del sistema, ovvero all’interfaccia tra il fluido del serbatoio ideale di alimentazione e la fase 1. Indichiamo la concentrazione nel serbatoio con $C_{0}$, mentre quella nella fase 1 al punto $x = 0$ con $C_{1}(0)$
Supponendo un profilo lineare nella fase 1: $$C_{1}(x) = A_{1}x + B_{1}$$valutando a $x = 0$: $$C_{1}(0) = B_{1} = K_{1}C_{0}$$otteniamo quindi: $$B_{1} = K_{1}C_{0}$$Questa espressione fornisce il valore di una delle quattro costanti. Le altre tre si determinano analogamente, imponendo le ulteriori condizioni al contorno (ad esempio, continuità della concentrazione all'interfaccia tra le fasi e uguaglianza dei flussi).
##### Condizione al contorno 2: concentrazione all'interfaccia
La **seconda condizione al contorno** assegna il **valore della concentrazione all'interfaccia**, ovvero nella sezione terminale della **fase 2**, nel punto di contatto con il **serbatoio di scambio**.
Questa condizione impone che la **concentrazione nella fase 2**, alla distanza $L$ dall'ingresso, sia pari a: $$C_{2}(x = L) = K_{2} \cdot C_{L}$$Dove:
- $C_{L}$ è la concentrazione nel serbatoio di scambio
- $K_{2}$ è il **coefficiente di partizione** relativo alla fase 2. 
Ora, consideriamo l'espressione generale della concentrazione $C_{2}(x)$ lungo la fase 2: $$C_{2}(x) = A_{2}x + B_{2}$$Valutandola al punto $x = L$, otteniamo: $$C_{2}(L) = A_{2}L + B_{2}$$Imponendo la condizione al contorno: $$A_{2}L + B_{2} = K_{2}C_{L}$$Da questa relazione si ottiene **un'equazione utile** per determinare le costanti $A_{2}$ e $B_{2}$ ma non è ancora sufficiente per calcolarle entrmabe: abbiamo bisogno di ulteriori condizioni. 
#### Condizioni al contorno 3 (BC3): continuità delle concentrazioni
La **terza condizione al contorno** impone la **continuità delle concentrazioni** riferite alle fasi acquose. In particolare, afferma che le concentrazioni della specie nelle due fasi all’interfaccia sono uguali, tenendo conto dei rispettivi coefficienti di partizione: $$\frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{1})}{K_{2}}$$Dove:
- $L_{1}$ è la distanza finale dalla fase 1, coincidente con l'inizio della fase 2. 
- $C_{1}(x) = A_{1}x + B_{1}$, concentrazione in fase 1
- $C_{2}(x) = A_{2}x + B_{2}$: concentrazione in fase 2
Sostituendo i valori per $x = L_{1}$: $$\frac{A_{1}L_{1} + B_{1}}{K_{1}} = \frac{A_{2}L_{1} + B_{2}}{K_{2}}$$Questa equazione rappresenta un secondo vincolo utile per la determinazione dei coefficienti $A_{1}, B_{1}, A_{2}, B_{2}$
##### Condizione al contorno 4: continuità del flusso
La **quarta condizione** riguarda l’**eguaglianza dei flussi** tra le due fasi all’interfaccia. Cosa significa?
Il **flusso diffusivo** nella fase 1 in prossimità dell’interfaccia deve essere uguale a quello nella fase 2. Il flusso diffusivo $J$ è descritto dalla **legge di Fick**: $$J = -D \frac{dC}{dx}$$ dove $D$ è il **coefficiente di diffusione** della specie nella fase considerata. 
Nel punto $x = L_{1}$, il flusso nella fase 1 è: $$J_{1} = -D_{1} \frac{dC_{1}}{dx} \Bigg |_{x = L_{1}}$$Poichè $C_{1}(x) = A_{1}x + B_{1}$, la derivata è semplicemente: $$\frac{dC_{1}}{dx} = A_{1} \quad \Rightarrow \quad J_{1} = -D_{1}A_{1}$$Analogamente, per la fase 2: $$J_{2} = -D_{2}A_{2}$$Imponendo l'uguaglianza dei flussi: $$D_{1} A_{1} = D_{2} A_{2}$$Questa rappresenta la **terza equazione** utile a determinare i coefficienti delle concentrazioni nelle due fasi.
#### Determinazione del profilo di concentrazione
Con le tre equazioni ottenute dalle condizioni al contorno (valore finale in fase 2, continuità delle concentrazioni, continuità del flusso), è ora possibile risolvere un **sistema lineare** per determinare $A_{1}, B_{1}, A_{2}, B_{2}$. Questo approccio è del tutto analogo al metodo di **sostituzione** appreso in algebra: si risolvono le equazioni simultaneamente sostituendo un’espressione nell’altra fino a ottenere i valori delle incognite.
#### Calcolo del flusso
Una volta noto il profilo di concentrazione, è possibile determinare il **flusso totale** calcolandolo in **una qualsiasi delle due fasi**, dato che è lo stesso. In generale: $$J = -D_{1} \frac{dC_{1}}{dx} = -D_{1} A_{1}$$oppure: $$J = -D_{2} A_{2}$$Verificare che il flusso ottenuto sia coerente da entrambi i lati è un buon controllo di correttezza.
#### Coefficiente di diffusione
Fino a questo punto, abbiamo trattato il **coefficiente di diffusione** $D$, detto anche **diffusività**, come una **costante di proporzionalità** che lega il flusso alla pendenza della concentrazione secondo la legge di Fick.
Tale coefficiente ha **dimensioni fisiche** fondamentali. Considerando: $$J = -D \frac{dC}{dx}$$Dove:
- $J$ ha dimensioni di quantità per unità di superficie e tempo: $\left[ \frac{mol}{m^2\cdot s} \right]$
- $\frac{dC}{dx}$ ha dimensioni: $\left[ \frac{mol}{m^4} \right]$
Da cui segue che il **coefficiente di diffusione** $D$ ha dimensioni: $$[D] = \left[ \frac{m^2}{s} \right]$$Queste dimensioni indicano che la diffusività misura la **velocità con cui una sostanza si diffonde nello spazio**. È quindi fondamentale nei problemi di trasporto di massa in sistemi bifasici o interfacciali.
#### Flusso di massa e sue dimensioni
Quando ci interroghiamo su cosa sia il **flusso di massa**, è fondamentale comprenderne la natura fisica e le dimensioni. Il flusso rappresenta una **grandezza intensiva**, ovvero una portata riferita a una superficie. Più precisamente, si tratta della quantità di massa (o moli, o volume) che attraversa una data sezione per unità di tempo e superficie.
Per esempio, il **flusso volumetrico** è definito come: $$\text{Flusso volumetrico} = \frac{Q}{A}$$Dove $Q$ è la portata volumica (in $\frac{m^3}{s}$) e $A$ è al superficie. di conseguenza, le sue dimensioni sono $\frac{m}{s}$cioè una **velocità**.
#### Flusso di materia: caso particolare
Il **flusso di materia** (o **flusso molare**) è spesso trattato in maniera analoga. Si definisce come: $$J = \frac{\dot{n}}{A}$$Dove $\dot{n}$ è la **portata molare** (mol/s) e $A$ è sempre la superficie. Le dimensioni sono dunque $$\left[ \frac{mol}{m^2 \cdot s} \right]$$Questa espressione è utile per quantificare quanto materiale in moli attraversa una superficie per unità di tempo. È cruciale nei processi in cui il trasporto non avviene solo per **convezione**, ma anche per **diffusione**.
#### Coefficiente di diffusione e sue dimensioni
Il passaggio da un sistema dominato dalla convezione a uno dove domina la diffusione comporta la comparsa di un nuovo parametro fondamentale: il **coefficiente di diffusione**. Questo coefficiente ha le seguenti dimensioni: $$D \; [=] \; \frac{mol}{m^2 \cdot s} \cdot \frac{m^4}{mol} = \frac{m^2}{s}$$In altre parole, il coefficiente di diffusione misura la **propensione di un soluto a muoversi in un mezzo**.
#### Influenza del mezzo sul coefficiente di diffusione
Il **valore del coefficiente di diffusione** varia drasticamente in funzione del mezzo in cui si realizza il trasporto:
- Nei **gas**, i valori tipici si trovano nell'intervallo: $$D \approx 10^{-6} - 10^{-5} \frac{m^2}{s}$$
- Neli **liquidi**, il coefficiente è molto più basso: $$D \approx 10^{-10} - 10^{-9} \frac{m^2}{s}$$
La differenza può arrivare fino a **quattro ordini di grandezza**, ovvero un fattore di 10.000. Questa variabilità si spiega col fatto che in un liquido le molecole devono "spostare" un numero molto maggiore di altre molecole attorno a sé, rendendo il movimento più difficile.
##### Determinazione sperimentale e teorica del coefficiente
Il **modo più affidabile per ottenere** $D$ è tramite dati sperimentali, i quali si trovano comunemente in letteratura tecnica. Tuttavia, è essenziale assicurarsi che le **condizioni sperimentali** (temperatura, pressione, tipo di solvente) siano compatibili con quelle del sistema in esame.
Se i dati sperimentali non sono disponibili, è possibile ricorrere a **modelli semi-empirici**, come quelli proposti da **Fuller, Chapman-Enskog** o **Stokes-Einstein**, a seconda del caso.
##### Diffusione nei gas: dipendenza da parametri fisici
Per la diffusione in fase gassosa, una delle equazioni più impiegate è la seguente (equazione di Fuller o Chapman-Enskog): $$D \propto \frac{T^{3/2}}{P \cdot \sigma_{12}^2 \cdot \Omega}$$Dove:
- $T$ è la temperatura (in Kelvin)
- $P$ la pressione
- $\sigma_{12}$ diametro di collisione medio tra le molecole del soluto e del solvente
- $\Omega$ è la funzione 
- $\epsilon_{12}$ è l'energia di interazione tra le molecole
- $k_{B}$ è al costante di Boltzmann, usata per normalizzare $\epsilon_{12}$
In particolare: 
- **All'aumentare di** $T$, la **diffusività aumenta** (le molecole sono più mobili). 
- **All'aumentare di $P$**, la **diffusività diminuisce** (le molecole sono più compresse e si ostacolano). 
	I parametri come $\sigma_{12}$ e $\epsilon_{12}$ si trovano tabulati per ciascuna specie chimica. 
#### Diffusione nei liquidi: nessuna teoria generale
A differenza dei gas, **non esiste una teoria univoca per la diffusione nei liquidi**. La diffusività viene pertanto misurata o stimata con metodi empirici. Uno dei più noti è l’equazione di **Stokes-Einstein**, che per una miscela binaria assume la forma: $$D = \frac{k_{B}T}{6\pi \eta r}$$Dove:
- $k_{B}$ è la costante di Boltzmann
- $T$ è la temperatura
- $\eta$ è la viscosità dinamica del liquido
- $r$ è il raggio idrodinamico della particella
Questa equazione permette di stimare $D$, ma ha un margine di errore significativo, soprattutto in sistemi complessi.
Nel campo dei fenomeni di trasporto, comprendere a fondo il significato fisico e le dimensioni delle grandezze coinvolte è essenziale. Il **flusso**, la **portata**, e il **coefficiente di diffusione** sono tutte grandezze cardine che permettono di descrivere il comportamento dei sistemi in cui avvengono trasferimenti di materia. Sebbene i dati sperimentali siano sempre da preferire, gli strumenti teorici rimangono fondamentali per stimare i parametri nei casi in cui i dati non siano disponibili.
#### Effetto della temperatura e della viscosità sul coefficiente di diffusione
Il **coefficiente di diffusione** $D$ cresce al crescere della temperatura. Questo accade perché, aumentando l'energia termica, le molecole si muovono più rapidamente, migliorando la loro mobilità all'interno del mezzo. D'altra parte, $D$ è **inversamente proporzionale** al **raggio idrodinamico di Stokes-Einstein** del soluto, cioè una misura della "grandezza effettiva" della particella in movimento attraverso un fluido.
Inoltre, un’altra variabile fondamentale è la **viscosità** del solvente: quanto più il fluido è viscoso, tanto più difficile sarà il movimento del soluto al suo interno. La viscosità rappresenta infatti una **resistenza interna** al moto del soluto.
#### Influenza della dimensione del soluto
La dipendenza del coefficiente di diffusione dal raggio del soluto ci informa che particelle **più grandi** tendono ad avere una **diffusività minore**. Questo principio è coerente con il fatto che un soluto di grandi dimensioni trova maggiore resistenza a muoversi tra le molecole del solvente.
Solitamente, in laboratorio, non si misura direttamente il raggio di Stokes. Tuttavia, si può collegare tale raggio al **peso molecolare** del soluto, considerando una relazione empirica che lo assimila ad una **sfera** ideale.
#### Relazione tra peso molecolare e raggio di Stokes
Einstein ha derivato una relazione tra il **raggio idrodinamico** e il **peso molecolare** $M$ del soluto, espressa come: $$r \propto \left( \frac{M}{\rho} \right)^{1/3}$$dove $\rho$ rappresenta la **densità del fluido**. Ciò significa che il raggio cresce con il peso molecolare e decresce con l’aumento della densità del mezzo.
#### Uso dei diagrammi log-log
Per stimare parametri sperimentali come il coefficiente di diffusione, si fa spesso uso di **diagrammi logaritmici** (log-log). Se si rappresenta il logaritmo di $D$ contro il logaritmo del peso molecolare o del raggio idrodinamico, si ottiene una **retta**, la cui pendenza riflette l’esponente della relazione. Per esempio: $$\log(D) = -\frac{1}{3}\log(M) + \text{costante}$$Questa è una tecnica utile per **estrapolare** valori del coefficiente di diffusione per specie di cui si conosce solo il peso molecolare.