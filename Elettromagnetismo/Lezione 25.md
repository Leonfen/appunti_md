# Comportamento dei circuiti
Riprendiamo il discorso iniziato nelle lezioni precedenti per approfondire cosa accade nei circuiti quando i segnali presenti sono di tipo sinusoidale. In particolare, analizzeremo l'effetto degli elementi reattivi nei circuiti. Finora ci siamo concentrati su circuiti che includono esclusivamente resistori, considerando generatori reali e altri componenti semplici. Abbiamo quindi trattato circuiti definiti "senza memoria", ovvero circuiti in cui l'uscita dipende istantaneamente dal valore corrente dell'ingresso.
# Circuiti senza memoria
![[image-1418.png]]
Un circuito è definito "senza memoria" se il valore della sua uscita dipende solo dal valore istantaneo delle cause che lo generano. In altre parole, esiste una relazione istantanea e diretta tra causa (ingresso) ed effetto (uscita). Ad esempio, un circuito che contiene soltanto resistori è senza memoria perché il resistore è un elemento lineare che opera come una costante moltiplicativa sull’ingresso. Di conseguenza, la corrente e la tensione in ciascun resistore saranno proporzionali al segnale in ingresso.
Questa proprietà implica che, per qualsiasi forma d'onda generata dal circuito, la corrente e la tensione nei resistori seguiranno proporzionalmente quella stessa forma d’onda. In sintesi, nei circuiti senza memoria, il comportamento è completamente determinato dal valore istantaneo dell'ingresso.
## Circuiti con memoria
Un circuito con memoria, invece, presenta una relazione causa-effetto che dipende non solo dal valore istantaneo dell’ingresso, ma anche dai valori passati. Questo tipo di circuito può "ricordare" l’effetto delle eccitazioni precedenti. Ad esempio, la temperatura di una stanza dipende non solo dall'istante in cui il riscaldamento è acceso, ma anche da quanto a lungo è rimasto acceso in precedenza. Questo fenomeno di accumulo è comune in molti ambiti fisici, chimici e biologici.
Un circuito acquisisce memoria quando contiene elementi reattivi come condensatori o induttori. Questi componenti, infatti, introducono una relazione più complessa tra ingresso e uscita, basata su funzioni matematiche come la derivata e l'integrale, che implicano dipendenza dal passato.
### Ruolo degli elementi reattivi
I condensatori e gli induttori, essendo legati rispettivamente alle operazioni di integrazione e derivazione, conferiscono al circuito la capacità di memoria. La funzione integrale accumula informazioni nel tempo, mentre la derivata dipende dal comportamento della funzione in un intervallo, richiedendo quindi informazioni sui valori passati.
Ad esempio, un singolo condensatore inserito in un circuito trasforma quest’ultimo in un sistema con memoria. In un tale circuito, l'uscita non sarà più proporzionale all'ingresso, ma sarà determinata da una combinazione più complessa di operazioni matematiche, incluse integrazioni e derivate.
## Differenza fra circuiti con e senza memoria
Nei circuiti costituiti solo da resistori, il rapporto tra ingresso e uscita è descritto da una semplice costante moltiplicativa. La corrente e la tensione nei resistori sono proporzionali al segnale in ingresso. Tuttavia, nei circuiti con memoria, questo rapporto diventa più articolato, essendo descritto da un operatore $L$, che include moltiplicazioni per costanti, derivate ed integrali
In termini matematici, ciò significa che l’analisi di un circuito con memoria richiede lo studio di equazioni differenziali che coinvolgono derivate e integrali delle grandezze elettriche: $$L(u(t)) = v(t)$$Dove $u(t)$ rappresenta l'ingresso al circuito e $v(t)$ l'uscita. Questo approccio rende l'analisi dei circuiti con memoria più complessa rispetto a quelli senza memoria. 
### Teoria dei circuiti e dei segnali
La teoria dei circuiti e, più in generale, quella dei segnali sono state sviluppate per semplificare l’analisi dei sistemi elettrici e dei segnali nel tempo. Nel corso dei decenni, questa disciplina ha ideato metodi per risolvere circuiti con memoria e differenti tipi di eccitazione senza dover ricorrere alla soluzione di equazioni differenziali, che sono generalmente più complesse.
#### Trasformate e analisi in frequenza
Gran parte della teoria dei circuiti ruota intorno al concetto di trasformata e analisi in frequenza. Strumenti come la serie di Fourier, la trasformata di Fourier e la trasformata di Laplace sono stati sviluppati proprio per agevolare l’analisi dei segnali e dei circuiti. Probabilmente avrete già incontrato queste tecniche in altri corsi.
Il primo metodo che introdurremo è il **metodo dei fasori**, che ha una doppia utilità:
1. **Valenza pratica:** è cruciale, ad esempio, per l’analisi dei segnali sinusoidali, utilizzati in campi come la distribuzione dell’energia elettrica, le comunicazioni e altre applicazioni.
2. **Transizione dal dominio del tempo al dominio della frequenza:** questo metodo ci permette di passare da un’analisi nel tempo a un’analisi nel dominio delle frequenze, semplificando notevolmente lo studio di circuiti complessi.
#### Segnali sinusoidali: proprietà e importanza
![[image-1419.png]]
Un segnale sinusoidale ha la forma di una funzione seno o coseno. Questi segnali, noti anche come correnti e tensioni alternate (AC, **Alternating Current**), si oppongono ai segnali a corrente continua (DC, **Direct Current**). La distribuzione dell’energia elettrica, per esempio, si basa sull’uso di tensioni e correnti alternate che variano secondo leggi sinusoidali.
Grazie all’analisi di Fourier, qualsiasi segnale variabile nel tempo può essere scomposto in una somma di contributi sinusoidali. Questo processo segue due approcci principali:
- **Serie di Fourier:** usata per segnali periodici, rappresenta il segnale come una somma infinita di termini discreti.
- **Integrale di Fourier:** usato per segnali non periodici, descrive il segnale come una somma continua (infinita e non numerabile).
Nella teoria dei circuiti, per convenzione, si utilizza la funzione coseno per rappresentare i segnali sinusoidali, poiché il seno e il coseno sono intercambiabili modificando opportunamente la fase.
#### Parametri di un segnale sinusoidale
![[image-1420.png]]
Ogni segnale sinusoidale è caratterizzato da tre parametri fondamentali:
1. **Ampiezza** ($V_m$): indica il massimo valore del segnale
2. **Frequenza angolare** ($\omega$) rappresenta la velocità con cui il segnale varia nel tempo ed è definita come $\omega = 2\pi f$, dove $f$ è la frequenza in hertz. 
3. **Fase iniziale** ($\phi$): determina lo spostamento del segnale nel tempo. Ad esempio: 
	1. Se $\phi = 0$, abbiamo un coseno "standard"
	2. Se $\phi = -\frac{\pi}{2}$, otteniamo un seno
Il periodo $T$ del segnale è il tempo necessario affinché il segnale completi un ciclo completo, ed è legato alla frequenza della relazione: $$f = \frac 1 T \quad \text{oppure} \quad T = \frac1 f$$In un segnale sinusoidale, il periodo è la distanza temporale fra due massimi (o minimi) consecutivi. 
![[image-1421.png]]
#### Importanza dei segnali sinusoidale nei circuiti
![[image-1422.png]]
I segnali sinusoidali sono essenziali non solo perché possono descrivere molti fenomeni fisici, ma anche perché ci permettono di scomporre qualsiasi segnale complesso in componenti più semplici. Inoltre, nei circuiti con memoria, in cui non esiste una relazione istantanea tra ingresso e uscita, i segnali sinusoidali conservano una proprietà unica: se gli ingressi di un circuito sono sinusoidali, anche le uscite saranno sinusoidali.
Questa caratteristica semplifica enormemente l’analisi, poiché:
1. Se un circuito ha un solo ingresso sinusoidale, l’uscita sarà una sinusoide alla stessa frequenza.
2. Se più ingressi sinusoidali hanno la stessa frequenza, tutte le uscite saranno anch’esse sinusoidali con la medesima frequenza, anche se con ampiezze e fasi diverse.
#### Applicazione ai circuiti complessi
Questa proprietà è valida anche in circuiti complessi, che includono sia elementi resistivi (resistori) sia reattivi (condensatori e induttori). Anche con numerosi generatori e componenti, la conoscenza della frequenza degli ingressi permette di prevedere le frequenze delle uscite. Questo ci fornisce un’informazione preziosa **a priori**, semplificando il processo di analisi.
#### Stabilità dei circuiti a regime sinusoidale
Se sappiamo in anticipo che tutti i generatori presenti in un circuito sono sinusoidali e operano alla stessa frequenza, possiamo dedurre che, dopo un periodo transitorio, il circuito raggiungerà il **regime sinusoidale stazionario**. In questa condizione, tutte le grandezze elettriche, come tensioni e correnti nei rami del circuito, saranno sinusoidali e avranno la stessa frequenza dei generatori.
Questa proprietà ci permette di semplificare l'analisi del circuito. Conoscendo la frequenza comune a tutte le grandezze, dobbiamo calcolare solo due parametri per ogni sinusoide:
1. **Ampiezza**
2. **Fase**
#### Analisi dei circuiti lineari a regime sinusoidale
![[image-1423.png]]
Nei circuiti lineari con memoria, operanti in regime sinusoidale, tutte le grandezze elettriche possono essere descritte utilizzando solo ampiezza e fase. Questo semplifica lo studio del sistema, poiché non è necessario risolvere equazioni differenziali.
Se gli ingressi del circuito sono sinusoidali con la stessa frequenza, anche le uscite saranno sinusoidali alla medesima frequenza. Questa proprietà si applica a circuiti che includono sia componenti resistivi che reattivi, come condensatori e induttori, e rende l’analisi predittiva e semplificata.
#### Misurazione della funzione di trasferimento
![[image-1424.png]]
Un'applicazione pratica di questa proprietà è la misurazione della **funzione di trasferimento** di un sistema o di un filtro. La procedura standard è la seguente:
1. Si applica al sistema una sinusoide a una determinata frequenza.
2. Si misura l’uscita, determinandone ampiezza e fase.
3. Si ripete il processo variando la frequenza dell’ingresso.
L'analisi dei dati ottenuti consente di costruire due grafici fondamentali:
- **Diagramma dell’ampiezza:** mostra come l’ampiezza dell’uscita varia in funzione della frequenza.
- **Diagramma della fase:** rappresenta la variazione della fase dell’uscita rispetto all’ingresso in funzione della frequenza.
Questa tecnica è utilizzata in diversi contesti, come l'**esame audiometrico**, per valutare la risposta del sistema uditivo a stimoli sonori di frequenze diverse.
#### Esame audiometrico: applicazione pratica
L’esame audiometrico misura la funzione di trasferimento dell’orecchio umano. Durante il test, si applicano suoni sinusoidali a diverse frequenze, rilevando il livello minimo di intensità sonora percepibile. La risposta dell’orecchio a questi stimoli è anch’essa sinusoidale, dimostrando che il sistema uditivo non distorce i segnali sinusoidali in ingresso. Questa proprietà semplifica l’analisi e consente di tracciare un profilo della sensibilità uditiva in funzione della frequenza.
#### Sinusoidi nei circuiti con componenti reattivi
Un altro esempio pratico della semplicità dei segnali sinusoidali riguarda i circuiti con componenti reattivi. Consideriamo un circuito composto da un resistore e un condensatore. Se applichiamo un segnale non sinusoidale, come un’onda quadra o triangolare, la risposta del circuito sarà complessa e difficilmente prevedibile. Tuttavia, se applichiamo un segnale sinusoidale, l’uscita sarà sempre una sinusoide con la stessa frequenza dell’ingresso, ma con ampiezza e fase diverse.
Questa proprietà rende i segnali sinusoidali particolarmente utili per analizzare e descrivere i comportamenti dei circuiti, ed è uno dei motivi per cui l’energia elettrica è distribuita utilizzando segnali sinusoidali.
#### Analisi del circuito nel dominio della frequenza
Un grande vantaggio del regime sinusoidale è che le **relazioni costitutive** degli elementi circuitali (inclusi condensatori e induttori) possono essere descritte senza ricorrere a derivate o integrali. Inoltre, le **leggi di Kirchhoff** possono essere applicate direttamente nel dominio della frequenza, semplificando ulteriormente l’analisi.
## Fasore
Nel contesto dell'analisi dei circuiti con segnali sinusoidali, il concetto di **fasore** è una rappresentazione estremamente utile. Un fasore è un **numero complesso** che descrive le due caratteristiche fondamentali di una sinusoide: l’ampiezza e la fase. Introducendo il fasore, possiamo analizzare i circuiti con memoria (che includono condensatori e induttori) come se fossero circuiti resistivi, ma lavorando con valori di tensione e corrente complessi anziché reali.
### Fasori e rappresentazione in frequenza
L’idea alla base dell’uso dei fasori è semplice: dato che lavoriamo con grandezze sinusoidali di frequenza fissa, possiamo rappresentare ogni segnale sinusoidale tramite il suo fasore. Questo approccio elimina la necessità di risolvere equazioni differenziali complesse e permette di applicare facilmente i concetti di serie, parallelo e trasformazioni equivalenti come i teoremi di Thévenin e Norton.
La sinusoide $u(t) = U_0 \cos(\omega_0 t + \phi)$, dove: 
- $U_0$ è l'ampiezza
- $\omega_0$ è la frequenza angolare (fissata per il circuito)
- $\phi$ la fase iniziale
  Può essere rappresentata dal **fasore U** dato da: $$U = U_0e^{j\phi}$$
Qui, $U_0$ è un numero reale che rappresenta l'ampiezza, e $e^{j\phi}$ è un numero complesso che rappresenta la fase sul piano complesso. 
#### Rappresentazione del piano complesso
Sul piano complesso, il termine $e^{j \phi}$ si trova sul **cerchio unitario**, con:
- **Parte reale** ($\cos(\phi)$)
- **Parte immaginaria** ($j \sin(\phi)$)
Grazie all'identità di Eulero, possiamo riscrivere $e^{j \phi}$ come $\cos(\phi) + j\sin(\phi)$. Pertanto, una sinusoide può essere espressa come: $$u(t) = Re\{U \cdot e^{j\omega t}\}$$Dove Re indica la parte reale. Questo approccio semplifica il lavoro, poichè il fasore $U$ è indipendente dal tempo e contiene tutte le informazioni statiche (ampiezza e fase) necessarie per descrivere la sinusoide. 
#### Vantaggi dell'uso dei fasori
![[image-1425.png]]
L’adozione dei fasori offre molti vantaggi:
1. **Notazione Compatta:** Invece di scrivere $u(t) = 10 \cos (100t + 30°)$, possiamo semplicemente indicare $U = 10 \angle 30°$
2. **Semplificazione dei Calcoli:** Operazioni complesse con sinusoidi, come somma, sottrazione o moltiplicazione, diventano molto più semplici quando si utilizzano i numeri complessi.
3. **Generalizzazione:** Le leggi e i teoremi dei circuiti (Kirchhoff, Thévenin, Norton) rimangono validi nel dominio dei fasori, rendendo l’analisi dei circuiti più efficiente.
#### Modulo e argomento del fasore
Dal fasore $U$, possiamo ricavare:
- Il **modulo** $|U|$, che corrisponde all'ampiezza della sinusoide
- **L'argomento arg**($U$) che rappresenta la fase iniziale della sinusoide. 
Questi parametri descrivono completamente una grandezza sinusoidale. Il fasore stesso è quindi una rappresentazione temporaneamente indipendente del segnale.
#### Proprietà principali dei fasori
Una proprietà fondamentale dei fasori è che molte operazioni sulle sinusoidi si trasformano in operazioni algebriche semplici. Ad esempio:
- La somma di due sinusoidi con la stessa frequenza si traduce nella **somma dei loro fasori**: $$U_{totale} = U_1 + U_2$$
Questa regola elimina la necessità di utilizzare complicate formule trigonometriche per la somma o sottrazione di sinusoidi. 
#### Proprietà del fasore: somma di sinusoidi
![[image-1426.png]]
Il fasore di una somma di sinusoidi è dato dalla **somma dei fasori** delle singole componenti. Questo significa che possiamo sommare direttamente i fasori delle grandezze sinusoidali per ottenere il fasore risultante. Facciamo un esempio pratico per chiarire il concetto.
##### Esempio: calcolo del fasore somma
Consideriamo due grandezze sinusoidali:
- $a_1(t) = 3\cos(t)$
- $a_2(t) = 4\cos(t + \frac{\pi} 2)$ 
###### Fasori delle singole sinusoidi
1. Primo fasore ($a_1$)
   La sinusoide $a_1(t)$ ha ampiezza 3 e fase 0. Il suo fasore è quindi: $$A_1 = 3e^{j0} = 3$$
2. Secondo fasore ($a_2$)
   La sinusoide $a_2(t)$ ha ampiezza 4 e fase $\frac \pi 2$. Il suo fasore: $$A_2 = 4e^{j \frac \pi 2} = 4j$$Infatti $e^{j \frac \pi 2} = j$ perchè corrisponde a un numero complesso puramente immaginario. 
##### Somma di fasori
Sommiamo ora i due fasori: $$A_{totale} = A_1 + A_2 = 3 + 4j$$
Il fasore totale rappresenta la somma delle due sinusoidi. Questo ci permette di descrivere la sinusoide risultante senza dover sommare direttamente le due funzioni nel dominio del tempo. 
#### Conversione nella forma cartesiana alla forma polare
![[image-1427.png]]
Per comprendere meglio il fasore risultante, possiamo convertirlo dalla forma cartesiana ($3 + 4j$) alla forma polare:
1. **Modulo** ($|A_{totale}|$):
   Il modulo è data dalla radice quadrata della somma dei quatrati delle parti reale e immaginaria. $$|A_{totale}| = \sqrt{(3^2 + 4^2)} = \sqrt{(9+16)} = 5$$
2. **Fase** ($\phi$):
   La fase si ottiene calcolando l'arcotangente del rapporto fra parte immaginaria e parte reale: $$\phi = \arctan(\frac 4 3)$$In questo caso $\phi \approx 53.13°$
Il fasore totale nella forma polare è quindi: $$A_{totale} = 5e^{j 53.13°}$$
#### Interpretazione del risultato
![[image-1428.png]]
La sinusoide risultante della somma è: $$a_{totale}(t) = 5\cos(t + 53.13°)$$Questo risultato mostra che la somma di due sinusoidi con la stessa frequenza genera una nuova sinusoide con:
- La **stessa frequenza** delle componenti,
- Una **nuova ampiezza** e una **nuova fase** determinate dalla somma dei fasori.
#### Proprietà utili per l'analisi dei circuiti
- **Principio di Sovrapposizione**:  
    In un circuito con più ingressi sinusoidali, possiamo analizzare ogni eccitazione separatamente, calcolare i rispettivi fasori e poi sommarli per ottenere il risultato totale. Questa proprietà è fondamentale per risolvere circuiti complessi con molteplici eccitazioni.
- **Operazioni di Derivazione e Integrazione**:  
    Se si deriva o integra una grandezza sinusoidale, il risultato sarà ancora una grandezza sinusoidale con la stessa frequenza, ma con ampiezza e fase modificate. Questo semplifica enormemente i calcoli, poiché le derivate e gli integrali si traducono in semplici operazioni sui fasori:
	- La derivata introduce un fattore $j \omega$ al fasore
	- L'integrale introduce un fattore $\frac 1 {j \omega}$
#### Derivata e integrale nel dominio dei fasori
![[image-1429.png]]
##### Derivata di una sinusoide
Consideriamo una grandezza sinusoidale in ingresso: $$i_{in}(t) = A \cos(\omega_0t + \phi)$$Se deriviamo questa funzione nel dominio del tempo, otteniamo una nuova sinusoide con:
1. **Ampiezza moltiplicata per** $\omega_0$
2. **Fase incrementata di $+ \frac{\pi}{2}$**
Nel dominio dei fasori, il fasore di ingresso è: $$I_{in} = Ae^{j\phi}$$
Il fasore di uscita sarà: $$I_{out} = A\omega_0 e^{j \phi} \cdot e^{j \frac \pi 2}$$Utilizzando l'identità $e^{j \frac \pi 2} = j$, possiamo semplificare $$I_{out} = j \omega_0 I_{in}$$Nel dominio dei fasori, derivare una sinusoide equivale a modificare il fasore per $j \omega_0$
##### Integrale di una sinusoide
![[image-1430.png]]
Se integriamo una sinusoide del tipo $i_{in}(t) = A \cos(\omega_0 t + \phi)$
La funzione risultante avrà: 
1. **Ampiezza divisa per $\omega_0$**
2. **Fase diminuita di $-\frac \pi 2$**
Nel dominio dei fasori, il fasore di ingresso è: $$I_{in} = Ae^{j \phi}$$
Il fasore di uscita sarà: $$I_{out} = \frac{A}{\omega_0}e^{j \phi} \cdot e^{-j \frac \pi 2}$$Utilizzando l'identità $e^{-j\frac \pi 2} = -j$, otteniamo: $$I_{out} = \frac{-jA}{\omega_0}e^{j \phi}$$Nel dominio dei fasori, integrare una sinusoide equivale a dividere il fasore per $j\omega_0$. 
#### Proprietà inverse di derivata e integrale
Derivata e integrale sono operazioni inverse. Pertanto, se applichiamo prima una derivata e poi un integrale (o viceversa), torniamo al punto di partenza, ottenendo la stessa funzione sinusoidale iniziale. Questo principio semplifica notevolmente l'analisi dei circuiti.
#### Analisi dei circuiti nel dominio dei fasori
![[image-1431.png]]
Per analizzare i circuiti in regime sinusoidale permanente, passiamo al **dominio dei fasori**, dove le operazioni differenziali si trasformano in operazioni algebriche. Questo approccio introduce il concetto di **circuito simbolico**, una rappresentazione semplificata nel dominio dei fasori che utilizza gli elementi del circuito fisico reale.
#### Impedenza: ruolo dei componenti nel domino dei fasori
![[image-1432.png]]![[image-1433.png]]
Nel dominio dei fasori, ogni elemento del circuito è rappresentato dalla sua **impedenza**, un’estensione del concetto di resistenza ai circuiti AC (corrente alternata). L’impedenza è un numero complesso che collega tensione e corrente nel dominio dei fasori. Vediamo le impedenze dei principali elementi circuitali: 
1. **Resistore** ($R$): $$Z_R= R$$
2. **Induttore** ($L$): $$Z_L = j \omega L$$
3. **Condensatore** ($C$): $$Z_C = \frac 1 {j \omega C}$$
#### Proprietà dei circuiti a regime sinusoidale permanente
Quando un circuito opera in **regime sinusoidale permanente**, tutte le tensioni e le correnti sono sinusoidali e condividono la stessa frequenza. Questo permette di sostituire ogni elemento del circuito con la sua rappresentazione nel dominio dei fasori, semplificando notevolmente i calcoli.
##### Leggi di Kirchhoff nel dominio dei fasori
Le leggi di Kirchhoff (delle correnti e delle tensioni) restano valide anche nel dominio dei fasori. Le equazioni che descrivono il circuito possono essere risolte considerando le impedenze dei componenti e utilizzando le stesse regole applicate ai circuiti resistivi.
#### Relazione fra tensione e corrente nei circuiti sinusoidali
In un circuito in regime sinusoidale permanente: 
- Per un **resistore**, la relazione fra tensione e corrente è semplice: $$\frac{v_R (t)}{i_R(t)} = R$$
Dove $R$ è il valore di resistenza. Questa è la classica legge di Ohm. 
- Per componenti come **condensatori** e **induttori**, il rapporto tra tensione e corrente non ha lo stesso significato diretto nel dominio del tempo. Tuttavia, nel **dominio dei fasori**, possiamo definire una relazione analoga utilizzando l'**impedenza**, un concetto che generalizza la resistenza per includere gli effetti di derivazione e integrazione.
#### Definizione di impedenza
![[image-1434.png]]
L’**impedenza** di un elemento è il rapporto tra il **fasore della tensione** e il **fasore della corrente**. Nel dominio dei fasori, la legge di Ohm simbolica diventa: $V = Z \cdot I$
Dove:
- $V$ è il fasore di tensione
- $I$ il fasore della corrente
- $Z$ è l'impedenza
L'impedenza ha le dimensioni di una resistenza ed è misurata in Ohm ($\Omega$)
#### Impedenza del condensatore
![[image-1435.png]]
Consideriamo un condensatore in regime sinusoidale permanente:
1. La relazione tra corrente e tensione nel dominio del tempo è: $$i_C (t) = C \frac d {dt}v_C(t)$$Dove $C$ è la capacità del condensatore
2. Nel dominio dei fasori, la derivata temporale si traduce in una moltiplicazione per $j \omega$: $$I_C = C \cdot j \omega \cdot V_C$$
3. Dividendo per $I_C$ troviamo l'impedenza del condensatore: $$Z_C = \frac{V_C}{I_C} = \frac 1 {j \omega C}$$
L'impedenza del condensatore è: $$Z_C = \frac 1 {j \omega C}$$
#### Impedenza dell'induttore
Per un induttore, la relazione tra tensione e corrente è:
1. Nel dominio del tempo: $$v_L(t) = L \frac d {dt} i_L(t)$$
2. Nel dominio dei fasori: $$V_L = L \cdot j \omega  \cdot I_L$$
3. Dividendo per $I_L$, l'impedenza dell'induttore è: $$Z_L = j \omega L$$
L'impedenza dell'induttore è: $$Z_L = j \omega L$$
#### Impedenza del resistore
Per un resistore, la relazione tensione-corrente è puramente lineare e segue la legge di Ohm: $$Z_R = R$$
#### Analisi dell'impedenza
![[image-1436.png]]
Le impedenze nei circuiti sinusoidali variano a seconda della frequenza:
1. **Resistore:** L’impedenza è costante e pari a $R$
2. **Induttore**: impedenza $Z_L = j \omega L$ aumenta con la frequenza
	1. Per $\omega = 0$ (corrente continua) l'induttore si comporta come un cortocircuito. 
	2. Per $\omega \rightarrow \infty$, l'induttore si comporta come un circuito aperto. 
3. **Condensatore**: l'impedenza $Z_C = \frac 1 {j \omega C}$, diminuisce all'aumentare della frequenza: 
	1. Per $\omega = 0$, il condensatore si comporta come un circuito aperto
	2. Per $\omega \rightarrow \infty$, il condensatore si comporta come un corto circuito. 
#### Ammettenza: reciproco dell'impedenza
![[image-1437.png]]
L’**ammettenza** è il reciproco dell’impedenza e collega il fasore della corrente con il fasore della tensione: $$Y = \frac 1 Z$$E' anch'essa un numero complesso, rappresentabile come: $$Y = G + jB$$Dove:
- $G$ è la **conduttanza** (parte reale)
- $B$ è la **suscettanza** (parte immaginaria). 
#### Parte reale e parte immaginaria dell'impedenza
L’impedenza è una grandezza complessa che si compone di:
- **Parte reale**: chiamata **resistenza** ($R$), rappresenta la componente dissipativa del circuito. 
- **Parte immaginaria**: chiamata **reattanza** ($X$) rappresenta la componente reattiva, legata alla capacità o all'induttanza.
Da questa definizione deriva il termine **elementi reattivi** per condensatori e induttori, poiché possiedono una reattanza non nulla.
##### Ammettenza: parte reale e immaginaria
Analogamente all'impedenza, anche l'**ammettenza** ($Y$), definita come il reciproco dell'impedenza, è una grandezza complessa con due componenti:
- **Parte reale**, chiamata **conduttanza** ($G$), rappresenta la capacità di condurre corrente
- **Parte immaginaria**: chiamata **suscettanza** ($B$), rappresneta la capacità di immagazzinare energia
##### Impedenza nei componenti reali
![[image-1438.png]]
###### Resistore
L’impedenza del resistore è puramente reale: $$Z_R = R$$La reattanza $X$ è nulla, quindi un resistore non ha componente immaginaria
###### Condensatore
L'impedneza di un condensatore è puramente immaginaria e negativa: $$Z_C = \frac {-j}{\omega C}$$Qui la resistenza $R$ è nulla, mentre la reattanza è data da $X = \frac{-1}{\omega C}$
###### Induttore
L'impedenza di un induttore è puramente immaginaria e positiva: $$Z_L = j \omega L$$Anche in questo caso, R è nullo e la reattanza è $X = \omega L$
#### Combinazione di impedenze
Quando più elementi sono collegati in **serie** o in **parallelo**, le loro impedenze si sommano esattamente come le resistenze:
1. **Serie**:  
    La somma è algebrica: $$Z_{tot} = Z_1 + Z_2 + \dots + Z_n$$
2. **Parallelo**: 
   La somma è reciproca: $$\frac 1 {Z_{tot}} = \frac 1 {Z_1} + \frac 1 {Z_2} + \dots + \frac 1 {Z_n}$$Questo vale per impedenze complesse, permettendo di trattare resistori, condensatori e induttori con un approccio unificato.
#### Importanza dell'impedenza nel dominio dei fasori
Grazie al dominio dei fasori, possiamo rappresentare qualsiasi circuito sinusoidale in regime permanente attraverso un’unica grandezza: l’**impedenza equivalente**. Questa unificazione consente di:
1. **Eliminare le distinzioni** tra resistori, condensatori e induttori.
2. **Trattare tutti gli elementi con la stessa formula generale**: $$V = Z \cdot I$$
   Dove $Z$ è impedenza complessa. 
#### Applicazioni pratiche: serie e parallelo nel domino dei fasori
Nel dominio dei fasori, possiamo combinare resistori, condensatori e induttori in modo omogeneo:
##### Circuito con impedenze in serie
Ad esempio, un resistore e un induttore in serie avranno un’impedenza totale: $$Z_{tot} = R + j \omega L$$
##### Circuito con impedenze in parallelo
Ad esempio, un condensatore e un induttore in parallelo avranno un’impedenza totale: $$\frac 1 {Z_{tot}} = \frac 1 {Z_C} + \frac 1 {Z_L}$$Questi calcoli permettono di semplificare il circuito complessivo a un’unica impedenza equivalente, indipendentemente dalla natura dei componenti.
#### Teorema di Thévenin nel dominio dei fasori
Nel dominio dei fasori, il **teorema di Thévenin** si estende facilmente. Un generico circuito lineare in regime sinusoidale può essere rappresentato da:
1. Un generatore sinusoidale equivalente.
2. Impedenza equivalente $Z_{eq}$
Questo consente di analizzare il circuito in modo semplice e uniforme.
#### Procedura per analisi in regime sinusoidale
![[image-1439.png]]
Quando analizziamo un circuito in regime sinusoidale permanente:
1. **Identificare i generatori sinusoidali**: Devono operare alla stessa frequenza.
2. **Sostituire ogni elemento con la sua impedenza**: Resistori, condensatori e induttori sono rappresentati dalle rispettive impedenze.
3. **Rappresentare le tensioni e le correnti come fasori**: Ogni grandezza sinusoidale è descritta da un numero complesso.
4. **Applicare le leggi di Kirchhoff**: Le leggi delle correnti e delle tensioni si applicano nel dominio dei fasori.
5. **Calcolare l’impedenza equivalente**: Se necessario, combinare le impedenze in serie e parallelo.
#### Generatori e circuiti simbolici nel dominio dei fasori
Quando un circuito sinusoidale è trasformato nel **dominio dei fasori**, tutti gli elementi fisici vengono rappresentati con modelli simbolici. In particolare:
1. **Generatore sinusoidale:** Diventa un generatore "in continua" nel dominio dei fasori, il cui valore è un numero complesso pari al fasore del generatore sinusoidale.
2. **Elementi passivi:** Come resistori, condensatori e induttori, vengono rappresentati attraverso la loro impedenza o ammettenza, grandezze che descrivono il rapporto tra tensione e corrente nel dominio dei fasori.
#### Dal circuito fisico a quello simbolico
Per trasformare un circuito fisico in un circuito simbolico:
1. **Generatore sinusoidale:** Sostituirlo con il suo fasore, ad esempio: $$V_g = 10e^{j \phi}$$
2. **Resistore**: rappresentarlo con impedenza equivalente, $Z_R = R$
3. **Condensatore**: sostituirlo con la sua impedenza, $Z_C = \frac {-j}{\omega C}$. Ad esempio, se $\omega = 10 rad/s$ e $C = 10^{-6}F,$ otteniamo $$Z_C = \frac{-j}{10^{-5}}$$Il risultato è un **circuito simbolico** in cui impedenze e generatori sono rappresentati da numeri complessi. Questo circuito si comporta esattamente come il circuito originale, ma le grandezze sono trattate nel dominio dei numeri complessi, semplificando i calcoli.
#### Analisi del circuito simbolico: partitore di tensione
![[image-1440.png]]
Consideriamo un circuito simbolico con un generatore $V_g$, un resistore $Z_R$ e un condensatore $Z_C$ in serie. Questo circuito può essere visto come un **partitore di tensione**. La tensione ai capi del condensatore $V_C$ è data da: $$V_C = V_g \cdot \frac{Z_C}{Z_R + Z_C}$$Sostituendo i valori delle impedenze: $$V_C = V_g \cdot \frac{\frac{-j}{\omega C}}{R + \frac{-j}{\omega C}}$$Eseguendo i calcoli
1. **Semplificazione:** Mettiamo a comune denominatore il termine $R + \frac{-j}{\omega C}$ $$V_C = V_g \frac {-j}{j \omega R C - \omega^2C^2 R - j}$$
2. **Interpretazione:** La tensione $V_C$ dipende dalla frequenza $\omega$, rendendo il circuito un **filtro**. 
#### Funzione di filtro: passa-basso
![[image-1441.png]]
Il circuito analizzato si comporta come un **filtro passa-basso**, con le seguenti proprietà:
1. **A basse frequenze (**$\omega \rightarrow 0$):$$V_C \rightarrow V_g$$
   Il condensatore si comporta come un circuito aperto, quindi tutta la tensione si trova ai suoi capi
2. **Ad alte frequenze** ($\omega \rightarrow \infty$): $$V_C \rightarrow 0$$Il condensatore si comporta come un cortocircuito, quindi non rimane tensione ai suoi capi. 
Questo comportamento riflette la selettività del filtro, che lascia passare solo le frequenze basse e attenua quelle alte.
#### Concetto di filtro
Un filtro è un operatore che modifica un segnale in base a una sua proprietà, come la frequenza. Nel dominio dei fasori, i filtri vengono classificati in:
- **Passa-basso:** Lascia passare le frequenze basse, attenuando quelle alte.
- **Passa-alto:** Lascia passare le frequenze alte, attenuando quelle basse.
- **Passa-banda:** Lascia passare solo un intervallo specifico di frequenze.
- **Elimina-banda:** Attenua un intervallo specifico di frequenze.
Nel caso specifico del partitore di tensione analizzato, il circuito si comporta come un filtro passa-basso.
#### Vantaggi dell'analisi del dominio dei fasori
L’uso del dominio dei fasori semplifica notevolmente l’analisi dei circuiti sinusoidali:
1. **Operazioni complesse diventano algebriche:** Operazioni come derivata e integrale si riducono a moltiplicazioni e divisioni.
2. **Partitori di tensione e altre analisi:** Il circuito simbolico permette di utilizzare le stesse leggi applicate ai resistori nei circuiti CC, ma estese a grandezze complesse.
3. **Comportamenti in funzione della frequenza:** È possibile analizzare come il circuito reagisce a diverse frequenze, classificandolo come filtro.
#### Applicazione dei filtri
1. **Elettrocardiogramma (ECG):**  
    I segnali utili dell’ECG si trovano in una banda di frequenza definita. Un filtro può eliminare componenti indesiderate, come il rumore ambientale ad alta frequenza.
2. **Cancellazione del rumore:**  
    Le cuffie con cancellazione attiva del rumore utilizzano filtri per attenuare i segnali indesiderati, migliorando l’esperienza sonora.
3. **Elaborazione digitale:**  
    I filtri possono essere implementati sia a livello hardware (circuiti fisici) sia a livello software (elaborazione numerica), replicando il comportamento di circuiti RLC.
#### Vantaggi del dominio dei fasori
L’uso del dominio dei fasori offre diversi vantaggi:
1. **Unificazione degli elementi circuitali:** Tutti gli elementi passivi sono rappresentati da impedenze, che si comportano come resistori complessi.
2. **Dipendenza dalla frequenza:** L’impedenza di condensatori e induttori varia con la frequenza, permettendo di progettare filtri selettivi.
3. **Semplificazione dell’analisi:** Le leggi di Kirchhoff e le tecniche standard per circuiti resistivi possono essere applicate direttamente ai circuiti simbolici.
#### Passaggi per l'analisi
1. **Trasformazione del circuito nel dominio dei fasori:**  
    Sostituire generatori e elementi passivi con i rispettivi fasori e impedenze.
2. **Applicazione delle leggi di Kirchhoff:**  
    Usare KVL e KCL per scrivere le equazioni del circuito.
3. **Risoluzione del circuito simbolico:**  
    Risolvere le equazioni algebriche per determinare le tensioni e le correnti.
### Applicazione delle leggi di Kirchhoff nel dominio dei fasori
#### Legge delle tensioni di Kirchhoff (KVL) in regime sinusoidale
![[image-1442.png]]
La legge delle tensioni di Kirchhoff (KVL) afferma che la somma algebrica delle tensioni in un percorso chiuso è zero: $$\sum_{k = 1}^N V_k = 0$$In **regime sinusoidale**, tutte le tensioni $V_k$ sono grandezze sinusoidali. Come discusso, il **fasore della somma** delle tensioni corrisponde alla somma dei rispettivi fasori. Quindi, nel dominio dei fasori, possiamo scrivere: $$\sum_{k = 1}^N V_k = 0$$Dove: 
- $V_k$ è il fasore della tensione $V_k$
- La somma algebrica dei fasori equivale al fasore nullo (0)
Questo implica che la KVL è valida anche nel dominio dei fasori, consentendo di applicare le stesse tecniche utilizzate nei circuiti resistivi.
#### Analisi dei circuiti simbolici
Nel **circuito simbolico** trasformato nel dominio dei fasori:
1. Le **leggi di Kirchhoff** (KVL e KCL) rimangono valide.
2. Le relazioni costitutive dei componenti (basate sull’impedenza) si applicano direttamente.
Le stesse metodologie usate per i circuiti resistivi possono essere applicate per risolvere circuiti simbolici, semplificando l'analisi. Una volta risolto il circuito simbolico, il risultato sarà una serie di **numeri complessi** (fasori) che rappresentano tensioni e correnti.
#### Dal dominio dei fasori al dominio del tempo
Dopo aver risolto il circuito simbolico, il passaggio finale consiste nel trasformare i risultati dal dominio dei fasori al dominio del tempo: $$V_k \rightarrow V_k (t) = |V_k|\cos(\omega t + \phi)$$Dove:
- $|V_k|$ è il modulo del fasore (ampiezza)
- $\phi$ è l'argomento del fasore (fase)
Questo permette di ottenere le grandezze temporali corrispondenti. 
#### Circuiti con generatori a frequenze diverse
![[image-1443.png]]
Se un circuito contiene generatori a **frequenze diverse**, è possibile applicare il **principio di sovrapposizione degli effetti**:
1. Analizzare il circuito separatamente per ogni frequenza.
    - Trasformare il circuito nel dominio dei fasori per una specifica frequenza.
    - Risolvere per ottenere i fasori delle tensioni e delle correnti a quella frequenza.
2. Convertire i fasori nel dominio del tempo per ogni frequenza.
3. **Somma finale nel dominio del tempo:** Combina i risultati temporali per ottenere le grandezze totali.