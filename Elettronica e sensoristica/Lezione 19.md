# Ruolo dei filtri in elettronica
In elettronica, la selezione dei segnali di interesse è fondamentale per molte applicazioni. Questo processo viene spesso effettuato attraverso l'uso di filtri, che consentono di isolare le frequenze desiderate e attenuare quelle indesiderate. Esistono due principali categorie di filtri: **passivi** e **attivi**. La differenza principale tra i due risiede nei componenti utilizzati e nelle capacità di amplificazione.
## Filtri passivi: funzionamento e limitazioni
I filtri passivi sono realizzati utilizzando esclusivamente componenti passivi come resistenze ($R$), induttanze ($L$) e capacità ($C$). Una caratteristica fondamentale dei filtri passivi è che non richiedono alimentazione esterna. Tuttavia, presentano una limitazione significativa: non possono amplificare i segnali, avendo un guadagno di potenza massimo pari a 1. Questo li rende meno adatti quando è necessario compensare perdite di segnale o interfacciarsi con carichi più impegnativi.
Un filtro passivo può essere progettato per rispondere a specifiche frequenze combinando i componenti sopra citati. Ad esempio, la configurazione di un filtro passa-basso semplice utilizza una resistenza in serie e una capacità in parallelo rispetto al carico.
## Filtri attivi: caratteristiche e vantaggi
I filtri attivi, invece, includono componenti attivi come amplificatori operazionali. Essi richiedono una fonte di alimentazione esterna, ma sono in grado di amplificare i segnali, ottenendo un guadagno di potenza maggiore di 1. Questa caratteristica li rende ideali per applicazioni dove è necessaria una maggiore flessibilità nella progettazione e performance migliorate.
L'utilizzo di amplificatori operazionali permette anche di realizzare configurazioni avanzate con prestazioni migliorate, ad esempio filtri con pendenza di attenuazione più ripida.
## Analisi di un filtro passivo passa-basso
Un filtro passa-basso consente il passaggio delle basse frequenze attenuando quelle alte. La funzione di trasferimento di un filtro passa-basso è espressa come il rapporto tra la tensione di uscita ($V_{out}$) e quella in ingresso ($V_{in}$): $$H(f) = \frac {V_{out}}{V_{in}}$$Alle basse frequenze, la reattanza del condensatore è elevata, comportando un'attenuazione minima. Invece, alle alte frequenze, la reattanza diminuisce, causando un'attenuazione significativa.
### Frequenza di taglio e definizione
La **frequenza di taglio** ($f_c$) è il punto in cui l'attenuazione del filtro raggiunge metà della potenza del segnale in ingresso. Questa condizione corrisponde a: $$|H(f)| = \frac 1 {\sqrt2}$$In termini di potenza, si ha una riduzione del 50%, mentre in termini di tensione il segnale si riduce di un fattore $\frac 1{\sqrt 2}$. Per un filtro RC passa-basso, la frequenza di taglio è calcolata come: $$f_c = \frac 1 {2 \pi RC}$$Dove: 
- $R$ resistenza Ohm
- $C$ capacità Farad
### Andamento della risposta in frequenza
La risposta in frequenza di un filtro non è una transizione netta tra frequenze consentite e attenuate, ma segue un andamento graduale. La pendenza della transizione viene spesso espressa in dB/decade e per un filtro passa-basso di primo ordine è pari a $-20 \text{dB/decade}$ 
### Frequenza di taglio e alla fase nei filtri
La frequenza di taglio rappresenta un parametro cruciale nella progettazione dei filtri, poiché identifica il punto in cui il comportamento del filtro cambia significativamente. In corrispondenza di questa frequenza, la risposta in ampiezza del filtro raggiunge un valore specifico (ad esempio, $\frac 1 {\sqrt 2}$ per la tensione) e la fase subisce una transizione evidente. In particolare, nei filtri passa basso, la fase si sposta gradualmente da $0°$ fino a raggiungere $-90°$ in corrispondenza della frequenza di taglio. 
#### Configurazione di un filtro passa-basso con condensatore in parallelo
Per realizzare un filtro passa-basso, si può utilizzare anche una configurazione in cui la resistenza $R$ è in serie col generatore e il condensatore ($C$) è posto in parallelo all'uscita. La funzione di trasferimento di questo filtro è definita come: $$H(f) = \frac {V_{out}}{V_{in}}$$Alle basse frequenze, la reattanza del condensatore è elevata ($X_C = \frac1{2 \pi f C}$, il che consente al segnale di attraversare il circuito senza attenuazioni significative. Alle alte frequenze invece, la reattanza del condensatore si riduce, cortocircuitando l'uscita e attenuando il segnale. 
#### Transizione della fase e frequenza di taglio
La transizione della fase nel filtro passa-basso inizia da $0°$ alle basse frequenze e raggiunge $-90°$ per frequenze elevate. Il punto corrispondente alla frequenza di taglio è spesso associato a un angolo di fase intermedio, come $-45°$, che rappresenta un valore transitorio significativo per analisi del segnale. 
La frequenza di taglio è definita come: $$f_c = \frac 1 {2\pi RC}$$Questo valore indica il punto in cui il filtro attenua la potenza del seganle di metà rispetto a quella di ingresso. 
#### Realizzazione di filtri passa-alto
Per progettare un filtro passa-alto, si inverte la disposizione dei componenti: il condensatore $C$ è posto in serie col generatore e la resistenza $R$ è in parallelo all'uscita. In questo caso, la funzione di trasferimento permette il passaggio delle alte frequenze, attenuando invece quelle basse. La frequenza di taglio segue la stessa relazione del filtro passa-basso.  $$f_c = \frac 1 {2\pi RC}$$
#### Filtri combinati e filtri multistadio
È possibile combinare filtri passa-basso e passa-alto in configurazioni in serie per ottenere altre tipologie di filtri, come i filtri passa-banda o taglia-banda. Ad esempio:
- Un filtro passa-banda consente il passaggio di un intervallo di frequenze specifico, attenuando quelle al di fuori dell’intervallo.
- Un filtro taglia-banda attenua le frequenze centrali di un intervallo, lasciando passare quelle esterne.
I filtri multistadio consentono di ottenere risposte in frequenza più selettive, aumentando la pendenza di attenuazione attraverso una cascata di elementi.
## Filtri passa-banda e modulazione in frequenza
Un filtro passa-banda consente il passaggio di un intervallo specifico di frequenze, attenuando quelle al di fuori di esso. Sebbene il termine suggerisca un’unica frequenza centrale, in realtà il filtro consente il passaggio di una **banda di frequenze** limitata. Questo tipo di filtro è particolarmente utile in applicazioni come la comunicazione radio, dove è necessario selezionare solo alcune frequenze e scartare le altre.
Per realizzare un filtro passa-banda, si può utilizzare una configurazione in cui un'induttanza $L$ è posta in serie con una capacità $C$. La funzione di trasferimento risultante consente anche di modulare la frequenza di modo da evidenziare quelle di interesse. 
### Impedenza nei circuiti LC
L'impedenza di un circuito che combina induttanza e capacità può essere espressa matematicamente come: $$Z_L = j \omega L, \quad Z_C = \frac 1 {j \omega C}$$Combinando tutti gli elementi in serie, si ottiene un'impedenza equivalente a: $$Z = j \omega L - \frac 1 {j \omega C} = j\bigg(\omega L - 1\frac1{\omega C}\bigg)$$Questi valori consente di selezionare una specifica frequenza di risonanza modulando i valori di $L$ e $C$. La frequenza di risonanza è data da: $$f_0 = \frac 1 {2 \pi \sqrt{LC}}$$
#### Amplificatori e componenti attivi
Gli amplificatori, detti componenti attivi, prelevano energia da una fonte esterna per amplificare segnali o fornire potenza ai carichi collegati. Questi dispositivi sono essenziali per migliorare la qualità dei segnali che attraversano il circuito. Un amplificatore si distingue per avere un guadagno di potenza ($P_{out}/P_{in}$) maggiore di 1, a differenza dei componenti passivi, che non possono superare questa soglia. 
#### Collegamenti fra sistemi e carichi
In un sistema elettronico complesso, ogni componente vede come carico il dispositivo successivo. Questo aspetto è cruciale per il funzionamento corretto del sistema, poiché le caratteristiche del carico influenzano il comportamento del segnale. Ad esempio:
- Un **sensore** fornisce un segnale che deve essere amplificato per essere processabile.
- Un **amplificatore** trasferisce il segnale amplificato al carico successivo, che potrebbe essere un altro circuito o un dispositivo finale.
Ogni blocco del sistema deve essere progettato per garantire un'adeguata corrispondenza tra sorgente e carico, evitando perdite o distorsioni.
#### Importanza della gestione del carico
Capire come un carico interagisce con la sorgente è fondamentale per implementare funzioni di amplificazione efficaci. Ad esempio, un amplificatore deve essere progettato in modo da adattare l'impedenza del carico a quella della sorgente, garantendo la massima efficienza. Inoltre, i sensori, spesso dotati di segnali di uscita deboli, richiedono una gestione accurata per evitare distorsioni o perdite.
## Caratteristiche dei circuiti e dei modulatori
Nel contesto dell’elettronica, la capacità di modellare e comprendere il comportamento di circuiti e modulatori è essenziale per ottimizzare il trasferimento di segnali e garantire il corretto funzionamento del sistema. Una delle caratteristiche principali da considerare è la resistenza d’ingresso, che influisce sulla capacità del circuito di interagire con la sorgente di segnale senza introdurre distorsioni significative.
### Resistenza d'ingresso ed isolamento del circuito
Per garantire un’efficiente trasmissione del segnale, la **resistenza d’ingresso** di un amplificatore o di un circuito sensore deve essere idealmente molto alta. Questo assicura che il circuito non sottragga corrente alla sorgente, mantenendo il segnale originale invariato. Una resistenza d’ingresso molto alta rappresenta quindi un elemento chiave per ridurre l’impatto del circuito sul segnale sorgente.
L’importanza di questa caratteristica è evidente nei sistemi in cui il segnale d’ingresso è debole, come nel caso di alcuni sensori. In questi casi, è essenziale che l’amplificatore o il dispositivo successivo abbia un’elevata resistenza d’ingresso per preservare la qualità del segnale.
### Modellazione del circuito e resistenza d'uscita
Oltre alla resistenza d’ingresso, è fondamentale considerare la **resistenza di uscita**. Una resistenza di uscita bassa garantisce che il segnale trasferito al carico non venga significativamente attenuato. In un sistema ideale, la resistenza di uscita dovrebbe essere prossima a zero, consentendo un trasferimento ottimale di potenza al carico senza perdita.
Se la resistenza di uscita fosse troppo alta, il segnale destinato al carico verrebbe compromesso, riducendo l’efficacia del circuito. Pertanto, un equilibrio tra le caratteristiche di ingresso e di uscita è cruciale per la progettazione di sistemi elettronici efficienti.
#### Generatori dipendenti e guadagno
Un altro elemento essenziale nei circuiti elettronici è rappresentato dai **generatori dipendenti**. Questi dispositivi generano una tensione o una corrente che dipende da una grandezza elettrica presente in un'altra parte del circuito. Esistono due tipi principali:
- **Generatori controllati in tensione (VCG)**: la tensione generata è proporzionale a una tensione d’ingresso.
- **Generatori controllati in corrente (CCG)**: la corrente generata è proporzionale a una corrente d’ingresso.
Il guadagno ($A$) di un generatore dipendente è definito come il rapporto fra il segnale di uscita e quello di ingresso. Questo parametro è fondamentale per determinare anche l'efficacia del generatore nell'amplificazione del segnale. 
#### Implementazione di sensori e amplificatori nei circuiti
Nella progettazione di circuiti che coinvolgono sensori e amplificatori, è importante considerare l’interazione tra sorgente e carico. Un sensore tipicamente produce un segnale debole che deve essere amplificato per diventare processabile. L’amplificatore svolge un ruolo cruciale in questo processo, ma deve essere progettato per garantire che la sua resistenza d’ingresso sia sufficientemente alta per non alterare il segnale del sensore.
Allo stesso tempo, la resistenza d’uscita dell’amplificatore deve essere bassa per trasferire efficacemente il segnale amplificato al dispositivo successivo, che potrebbe essere un altro circuito o un attuatore
#### Comportamento dei circuiti con amplificatori
I circuiti che includono amplificatori richiedono una modellazione accurata per garantire il corretto trasferimento del segnale dal generatore al carico. La progettazione deve tenere conto delle resistenze d’ingresso e d’uscita, del guadagno dell’amplificatore e delle interazioni tra i vari componenti, come sensori e attuatori. In questo contesto, l’obiettivo principale è ottenere un segnale di uscita conforme alle specifiche richieste, minimizzando perdite e distorsioni.
#### Configurazione del sistema e resistenze coinvolte
In un circuito tipico:
- Il **generatore** è caratterizzato da una tensione ($V_s$) e da una resistenza interna ($R_s$)
- L’**amplificatore** presenta un guadagno ($A_v$) e una resistenza d'ingresso ($R_i$)
- Il **carico** è rappresentato da una resistenza ($R_L$) collegata all'uscita dell'amplificatore
La tensione generata dal sensore ($V_s$)  deve attraversare $R_s$ e $R_i$ prima di essere amplificata. Il corretto dimensionamento di queste resistenze è fondamentale per massimizzare l'efficienza del circuito. 
#### Calcolo della corrente e tensione d'ingresso
Per calcolare la corrente nel circuito, si utilizza la legge di Ohm e la legge della maglia: $$I_1 = \frac {V_S} {R_s + R_i}$$Ad esempio, con:
- $V_s = 2$V
- $R_s  = 100\Omega$
- $R_i = 1000 \Omega$
Si ottiene: $$ I_1 = \frac 2 {1100} \approx 0.00182\text{A (1.82mA)}$$La tensione all'ingresso dell'amplificatore ($V_{in}$) è data dalla caduta di tensione su $R_i$: $$V_{in} = I_1 \cdot R_i$$Sostituendo i valori: $$V_{in} = 0.00182 \cdot 1000 = 1.82V$$
#### Calcolo della tensione di uscita
La tensione di uscita ($V_{out}$) è determinata dal guadagno dell'amplificatore: $$V_{out} = A_v \cdot V_{in}$$Con $A_v = 10$: $$V_{out} = 10 \cdot 1.82 = 18.2V$$Questa tensione è disponibile per il carico collegato all'uscita del circuito. 
#### Considerazioni sulle resistenze d'uscita e di carico
La resistenza di uscita dell'amplificatore ($R_0$) e la resistenza di carico ($R_L$) influenzano la tensione effettiva fornita al carico. La tensione finale sul carico ($V_L$) è data da: $$V_L = V_{out} \cdot \frac {R_L} {R_L + R_o}$$Se $R_o$ è trascurabile rispetto a $R_L$, la tensione sul carico sarà approssimativamente uguale a $V_{out}$. Questo è un aspetto cruciale nella progettazione dei circuiti, poichè una bassa resistenza di uscita garantisce anche una migliore trasmissione della potenza al carico. 
#### Analisi circuitale: resistenze, tensioni e correnti
##### Equazione del circuito e corrente di uscita
Partendo dalla legge delle maglie, possiamo scrivere: $$-V_g + I_oR_o + I_oR_L = 0$$Riorganizzando, otteniamo: $$I_0 = \frac {V_g}{R_o + R_L}$$Consideriamo $V_g = 10V$, $R_0 = 50\Omega$ e $R_L = 50 \Omega$. Sostituendo: $$I_o = \frac {10}{100} = 0.1A$$La corrente di uscita $I_o$ è quindi $0.1$ A
##### Tensione di uscita
La tensione di uscita ($V_o$) è data da: $$V_o = I_o R_L$$Sostituendo $I_o = 0.1A$ e $R_L = 50 \Omega$:$$V_o = 0.1 \cdot 50 = 5V$$

#### Calcolo del guadagno effettivo
Il guadagno teorico di un amplificatore ($A_v$) è definito come il rapporto fra la tensione di uscita e quella di ingresso: $$A_v = \frac {V_o}{V_{in}}$$Con $V_{in} = 1.8V$ e $V_o = 5V$: $$A_v = \frac 5 {1.8} \approx 2.78$$Tuttavia, in un circuito reale, il guadagno effettivo può differire dal valore teorico a causa delle perdite introdotte da resistenze interne e carichi non ideali.
### Sensibilità e comportamento ideale
#### Resistenza d'ingresso infinita
Un amplificatore ideale ha una resistenza d’ingresso infinita, impedendo il passaggio di correnti e mantenendo inalterata la tensione applicata. In questo caso, la tensione in ingresso al circuito è uguale alla tensione della sorgente: $$V_{in} = V_s$$Se $V_s = 10V$, allora: $$V_{in} = 10V$$
#### Resistenza di uscita nulla
Un amplificatore ideale presenta una resistenza d’uscita nulla, garantendo il trasferimento completo della tensione al carico: $$V_L = V_o$$Tuttavia, in presenza di resistenze finite, parte della tensione si disperde, e $V_L$ risulta inferiore a $V_o$
##### Considerazioni progettuali
###### Impatto di componenti non ideali
Nella realtà, i transistor e altri componenti elettronici presentano proprietà non ideali, come resistenze parassite o sensibilità a variazioni di carico. Questo influisce sulla precisione del guadagno e sulla stabilità del circuito.
###### Progettazione con sensibilità
Nella realtà, i transistor e altri componenti elettronici presentano proprietà non ideali, come resistenze parassite o sensibilità a variazioni di carico. Questo influisce sulla precisione del guadagno e sulla stabilità del circuito.
###### Progettazione con sensibilità
Progettare circuiti con resistenze e carichi corretti è essenziale per ridurre l'impatto delle imperfezioni. Ad esempio, un carico mal dimensionato può causare perdite significative o distorsioni del segnale.
#### Analisi circuitale di un amplificatore: resistene, guadagno e tensione di uscita
##### Modellazione del circuito
Il circuito considerato presenta un amplificatore con:
- **Tensione a vuoto: $V_{open} = 20mV$**
- **Resistenza d'ingresso: $R_{in} = 10k\Omega$**
- **Resistenza d'uscita: $R_{out} = 25\Omega$**
L'amplificatore è collegato a una sorgente di tensione con:
- **Tensione di uscita della sorgente:**$V_s = 20V$
- **Resistenza interna della sorgente**: $R_s = 200\Omega$
In uscita, il carico è un resistore con: 
- **Resistenza di carico**: $R_L = 1k\Omega$
L’obiettivo è calcolare la tensione di uscita effettiva e il guadagno reale del sistema.
##### Calcolo della tensione di ingresso
La tensione d'ingresso ($V_{in}$) si ottiene considerando il partitore di tensione fra la resistenza interna della sorgente ($R_s$) e la resistenza d'ingresso dell'amplificatore ($R_{in}$): $$V_{in} = V_s \cdot \frac {R_{in}}{R_s + R_{in}}$$Sostituendo i valori: $$V_{in} = 20 \cdot \frac {10.000}{10200} \approx 19.61V$$
##### Calcolo della tensione d'uscita (ideale)
La tensione d'uscita ideale ($V_{out, ideal}$) è data dal prodotto del guadagno ideale ($A_v$) e dalla tensione d'ingresso: $$V_{out, ideal} = A_v \cdot V_{in}$$Con $A_v = 20$ $$V_{out, ideal} = 20 \cdot 19.61 \approx 392.2V$$
##### Effetto del carico sull'uscita
La tensione reale in uscita ($V_{out, real}$) tiene conto del partitore di tensione fra la resistenza d'uscita dell'amplificatore ($R_{out}$) e la resistenza di carico ($R_L$)$$V_{out, real} = V_{out, ideal} \cdot \frac{R_L} {R_L + R_{out}}$$Sostituendo i valori: $$V_{out, real} = 392.2 \cdot \frac{1000}{1025} = 392.2 \cdot \frac{1000}{1025}\approx 382.4V$$
##### Calcolo del guadagno reale
Il guadagno reale ($A_v^{real}$) è definito come il rapporto fra la tensione di uscita reale e la tensione in ingresso $$A_v^{real} = \frac{V_{out, real}}{V_{in}}$$Sostituendo i valori: $$A_v^{real} = \frac {382.4}{19.61} \approx 19.5$$
##### Notazioni utili
**Perché il guadagno reale è inferiore a quello ideale?** Il guadagno reale risulta inferiore a causa della resistenza d'uscita dell'amplificatore ($R_{out}$), che forma un partitore di tensione con la resistenza di carico ($R_L$)
**Quali sono le implicazioni pratiche?** Nei progetti reali, è fondamentale ridurre $R_{out}$ rispetto a $R_L$ per minimizzare la perdita di tensione e avvicinare il comportamento del circuito a quello ideale
### Analisi circuitale di un amplificatore con resistenze d'ingresso e d'uscita
#### Premessa sull'amplificatore ideale e reale
Un amplificatore ideale ha:
- **Resistenza d’ingresso infinita**: per non sottrarre corrente dalla sorgente.
- **Resistenza d’uscita nulla**: per trasferire tutta la tensione al carico.
Nel caso reale, invece, l’amplificatore è caratterizzato da: 
- **Resistenza d’ingresso finita**: $R_{in} = 150 k\Omega$
- **Resistenza d’uscita**: $R_{out} = 25 \Omega$
Il sistema include: 
- **Sorgente di tensone** con $R_s = 200\Omega$
- **Resistenza di carico** $R_L = 125 \Omega$
L’obiettivo è studiare il comportamento del circuito, calcolare la tensione di uscita ($V_{out}$) e il guadagno reale ($A_v^{real}$) 
##### Calcolo della tensione d'ingresso
La tensione d’ingresso $V_{in}$ si ottiene considerando il partitore di tensione tra la resistenza interna della sorgente ($R_s$) e la resistenza d'ingresso dell'amplificatore ($R_{in}$): $$V_{in} = V_s \cdot \frac{R_{in}}{R_s + R_{in}}$$Con:
- $V_s = 250mV$
- $R_s = 200\Omega$
- $R_in = 150k\Omega$ $$V_{in} = 250 \cdot \frac{150000}{150200} \approx 249.83mV$$
##### Calcolo della tensione di uscita (ideale)
La tensione ideale in uscita ($V_{out, ideal}$) è data dal prodotto fra guadagno ideale ($A_v$) e la tensione in ingresso ($V_{in}$): $$V_{out, ideal} = A_v \cdot V_{in}$$Con $A_v = 10$ $$V_{out, ideal} = 10 \cdot 249.83 \approx 2.488V$$
##### Effetto della resistenza di uscita e del carico
La tensione reale in uscita ($V_{out, real}$) tiene conto del partitore di tensione fra la resistenza d'uscita dell'amplificatore ($R_{out}$) e la resistenza di carico ($R_L$):$$V_{out, real} = V_{out, ideal} \cdot \frac{R_L}{R_L + R_{out}}$$Sostituendo i valori: $$V_{out, real} = 2.498 \cdot \frac{125}{150} \approx 2.082V$$
##### Calcolo del guadagno reale
Il guadagno reale ($A_v^{real}$) si ottiene come rapporto fra la tensione reale in uscita e la tensione in ingresso. $$A_v^{real} = \frac {V_{out, real}}{V_{in}}$$Sostituendo i valori: $$A_v^{real} = \frac{2.082}{0.24983} \approx 8.33$$
##### Considerazioni progettuali
- **Massima Potenza Trasferita**: La massima potenza viene trasferita al carico quando la resistenza di uscita ($R_{out}$​) è pari alla resistenza di carico ($R_L$​).
- **Efficienza**: Per migliorare l’efficienza, $R_{out}$​ dovrebbe essere molto più bassa di $R_L$​, riducendo le perdite di tensione.
- **Guadagno Reale vs Guadagno Ideale**: Il guadagno reale è inferiore al guadagno ideale a causa delle resistenze interne e del carico collegato
### Analisi circuitale: massimizzazione della potenza e calcolo in scala decibel
#### Introduzione alla potenza massima e resistenza di carico
La potenza massima trasferita al carico ($R_L$​) si verifica quando la resistenza di carico è uguale alla resistenza di uscita dell’amplificatore ($R_O$). Questo principio, noto come **condizione di adattamento dell'impedenza**, è fondamentale per ottimizzare il trasferimento energetico.
La potenza trasferita è data da: $$P_O = \frac {V_{out}^2}{R_L}$$La potenza d’ingresso si calcola considerando la tensione applicata sulla resistenza d’ingresso ($R_I$) $$P_{in} = \frac{V_{in}^2}{R_I}$$
#### Calcolo delle tensioni e potenze
##### Dati iniziali:
- **Tensione d'uscita** ($V_{out}$): 15.2V
- **Tensione d’ingresso ($V_{in}$​)**: 1.82 V 
- **Resistenza di ingresso ($R_I$)**: 1 kΩ
- **Resistenza di carico ($R_L$​)**: 50 Ω .
##### Potenza d'ingresso:
$$P_{in} = \frac{V_{in}^2}{R_I}$$Sostituendo: $$P_{in} = \frac {1.82^2}{1000} \approx 3.31mW$$
##### Potenza d'uscita
$$P_O = \frac{V_{out}^2}{R_L}$$Sostituendo: $$P_O = \frac{15.2^2}{50} \approx 4.62W$$
#### Guadagno di potenza
Il guadagno di potenza ($A_p$)  è definito come il rapporto tra la potenza d’uscita e la potenza d’ingresso: $$A_P = \frac{P_O}{P_{in}}$$Sostituendo i valori: $$A_P = \frac{4.62}{0.00331} \approx 1396$$
#### Conversione in scala decibel
Il guadagno di potenza in decibel ($A_P^{\text{dB}}$) è calcolato come: $$A_P^{dB} = 10 \cdot \log_{10}(A_p)$$Sostituendo: $$A_P^{dB} = 10 \cdot \log_{10}(1396) \approx 31.45 \text{dB}$$
#### Scala decibel per tensione
Il guadagno in tensione ($A_V$) è calcolato come il rapporto fra la tenisone in uscita e ingresso: $$A_V = \frac{V_{out}}{V_{in}}$$Sostituendo: $$A_V = \frac{15.2}{1.82} \approx 8.35$$
Il guadagno in decibel sarà: $$A_V^{dB} = 20 \cdot \log_{10}(A_V) = 18.42dB$$
## Analisi circuitale: guadagno, effetti parassiti e risposta in frequenza
### Guadagno teorico e reale
Il guadagno di un amplificatore è idealmente definito come il rapporto tra la tensione di uscita e la tensione di ingresso. Tuttavia, nella realtà, il guadagno effettivo è influenzato da vari fattori come le resistenze di ingresso e di carico, le capacità parassite e la risposta in frequenza del sistema. Questi effetti limitano le prestazioni del circuito rispetto a quelle teoriche.
### Effetti parassiti
Gli **effetti parasiti** derivano dalle caratteristiche intrinseche dei componenti circuitali. Essi includono:
- **Capacità parassite**: introducono limiti nella risposta in frequenza, attenuando i segnali ad alte frequenze.
- **Induttanze parassite**: causano comportamenti imprevedibili in circuiti ad alta frequenza.
Questi effetti modificano il guadagno del circuito al variare della frequenza. A frequenze basse e medie, l’amplificatore può mantenere un guadagno quasi costante, ma a frequenze alte il guadagno si riduce significativamente.
### Guadagno in banda media
Il **guadagno di banda media** rappresenta il valore di guadagno operativo nominale del circuito, valido per un intervallo di frequenze in cui il sistema funziona correttamente. Ad esempio:
- Un amplificatore progettato per lavorare a $1 \text{MHz}$ potrebbe avere un guadagno costante in un intervallo da $500 \text{kHz}$ a $1.5\text{Mhz}$
- Oltre questa banda, il guadagno diminuisce a causa degli effetti parassiti
Per definire il guadagno di banda media, si calcola il valore medio del guadagno nella banda operativa. Questo parametro è essenziale per caratterizzare l’amplificatore in applicazioni pratiche.
#### Calcolo della frequenza di taglio
La **frequenza di taglio** è il punto in cui il guadagno scende di $-3 \, \text{dB}$ rispetto al valore nominale. Questo rappresenta una riduzione della potenza del segnale al 50% del valore iniziale.
Se il guadagno iniziale è $A_v$, il punto di taglio si trova quando il guadagno diventa: $$A_v^{taglio} = \frac{A_v}{\sqrt 2}$$In decibel, questa condizione è descritta come: $$\text{Guadagno (dB)} = 20 \cdot \log_{10}(\frac{A_v}{\sqrt 2}) \approx \text{Guadagno nominale} - 3 \text{dB}$$
#### Scala decibel per potenza
Il guadagno di potenza ($A_P$) può essere espresso in decibel per una rappresentazione più compatta e comprensibile: $$A_P^{dB} = 10 \cdot \log_{10}(A_p)$$Ad esempio, se il guadagno di potenza è $A_p = 3.5 \cdot 10^3$, il guadagno in decibel sarà: $$A = 10 \cdot \log_{10}(3.5 \cdot 10^3) \approx 35.44 dB$$
#### Determinazione della banda passante
La banda passante è definita come l’intervallo di frequenze in cui il guadagno è prossimo al valore nominale. Viene delimitata dalle frequenze di taglio inferiore ($f_L$) e superiore ($f_H$): $$\text{Banda passante} = f_H - f_L$$Se, ad esempio: 
- $f_L = 10 \text{kHz}$
- $f_H = 1MHz$
La banda passante è: $$\text{Banda passante} = 1000 - 10 = 990 \text{kHz}$$
#### Analisi di filtri passivi e banda passante
I filtri passivi, come i filtri passa-basso e passa-banda, sono strumenti fondamentali per gestire segnali in funzione delle frequenze. Questi dispositivi permettono di eliminare o attenuare componenti indesiderate, come rumore o segnali a frequenze non rilevanti, preservando quelle utili.
Un filtro è spesso definito dalla sua **frequenza di taglio** ($f_c$), e, nel caso di filtri più complessi, dalla **banda passate**, ovvero l'intervallo di frequenze che il filtro lascia passare
#### Filtro passa basso
Il filtro passa-basso permette il passaggio delle basse frequenze attenuando quelle alte. La sua risposta in frequenza è caratterizzata da una **frequenza di taglio** ($f_c$) al di sopra della quale il segnale viene progressivamente attenuato. 
In questo caso:
- **A basse frequenze**: il filtro si comporta come un circuito aperto, consentendo il passaggio del segnale
- **Ad alte frequenze**: il filtro attenua progressivamente, bloccando i segnali oltre $f_c$
Un’applicazione tipica è la rimozione della componente ad alta frequenza di un segnale, ad esempio il rumore.
#### Filtro passa banda
Un filtro passa-banda consente il passaggio di un intervallo specifico di frequenze, attenuando sia quelle al di sotto di una frequenza di taglio inferiore ($f_c$) sia quelle al di sopra di una frequenza di taglio superiore ($f_c$)
La **banda passante** ($B$) è definita come la differenza fra la frequenza di taglio superiore ($f_{c, alta}$) e quella inferiore ($f_{c, bassa}$): $$B = f_{c, alta} - f_{c, bassa}$$Questi filtri trovano applicazione in casi in cui è necessario isolare un intervallo di frequenze, ad esempio nella trasmissione radio o nella gestione di segnali audio.
#### Gestione della componente DC
Un aspetto critico nei filtri è la gestione della componente DC (a frequenza zero). Nel caso di un filtro passa-basso, la componente DC viene preservata. Tuttavia, in alcune applicazioni, come quelle audio o di trasmissione dati, la componente DC può essere indesiderata.
Per eliminare la componente DC:
- Si utilizzano **condensatori di accoppiamento** per bloccare la frequenza zero, rendendo il circuito equivalente a un filtro passa-alto.
- Questo approccio garantisce che solo le frequenze sopra una determinata soglia passino attraverso il circuito.
##### Larghezza di banda
La **larghezza di banda** è un parametro chiave per valutare la capacità di un sistema di gestire un intervallo di frequenze. Ad esempio:
- Per un filtro passa-banda: $$B = f_{c, alta} - f_{c, bassa}$$
- Per un filtro passa basso: la larghezza di banda coincide con la frequenza di taglio ($f_c$)
La scelta della banda passante è cruciale nelle applicazioni in cui è necessario bilanciare l'attenuazione del rumore e la fedeltà del segnale. 
#### Applicazioni pratiche
I filtri passivi sono utilizzati in una vasta gamma di applicazioni, tra cui:
- **Elettronica audio**: per eliminare rumore e gestire frequenze specifiche.
- **Comunicazioni**: per isolare bande di frequenze in trasmissioni radio.
- **Sensori**: per rimuovere segnali indesiderati, preservando solo quelli rilevanti per l’applicazione.
### Amplificatori differenziali
Gli amplificatori differenziali sono progettati per amplificare la differenza tra due segnali d’ingresso, eliminando o riducendo i segnali comuni a entrambi gli ingressi, chiamati **segnali di modo comune**. Questa caratteristica li rende particolarmente utili in applicazioni in cui è necessario mitigare il rumore esterno o interferenze.
Un amplificatore differenziale è rappresentato da due ingressi:
- **Ingresso non invertente (+)**: il segnale d’ingresso è amplificato positivamente.
- **Ingresso invertente (-)**: il segnale d’ingresso è invertito prima di essere amplificato.
L'uscita è data dalla relazione: $$V_{out} = A_v \cdot (V_{in+} - V_{in-})$$Dove:
- $A_v$ è il guadagno differenziale
- $V_{in +}$ e $V_{in - }$ sono rispettivamente i segnali sugli ingressi non invertente e invertente. 
#### Vantaggi degli amplificatori differenziali
##### Riduzione del rumore
Uno dei principali vantaggi dell’amplificatore differenziale è la capacità di attenuare il rumore esterno, come il rumore termico o elettromagnetico. Questo avviene perché i segnali di rumore, comuni a entrambi gli ingressi (segnali di modo comune), vengono ridotti grazie al **rapporto di reiezione del modo comune (CMRR)**.
Il segnale di modo comune ($V_{cm}$) è definito come: $$V_{cm} = \frac {V_{in +} + V_{in -}}{2}$$L'amplificatore amplifica principalmente la differenza fra $V_{in+}$ e $V_{in -}$, ignorando il contributo di $V_{cm}$
##### Sensibilità ai segnali differenziali
Gli amplificatori differenziali sono ideali per amplificare segnali molto piccoli, come quelli provenienti da sensori. Questi segnali possono essere sommersi dal rumore quando trasmessi in modalità a singolo terminale, ma in modalità differenziale il rumore viene eliminato, preservando il segnale utile.
##### Caso pratico: effetto del rumore
Consideriamo un circuito con un segnale di ingresso $V_s$, una resistenza interna $R_s$ e un'amplificazione differenziale. In presenza di un rumore $V_{noise}$, il segnale all'ingresso dell'amplificatore può essere espresso come: $$V_{in} = V_s + V_{noise}$$L'uscita differenziale sarà: $$V_{out} = A_v \cdot (V_{in+} - V_{in -})$$Poichè il rumore $V_{noise}$ è comunque a entrambi gli ingressi, viene eliminato dall'operazione differenziale, lasciando solo la parte utile del segnale
##### Considerazioni sul comportamento reale
Nella pratica, l’amplificazione differenziale può essere influenzata da:
- **Resistenze interne del circuito**: ad esempio, la resistenza $R_s$ della sorgente e $R_g$ dell'amplificatore. 
- **Effetti del carico**: le resistenze di carico $R_L$ e di uscita $R_o$  introducono perdite di segnale
  La tensione di uscita reale sarà: $$V_{out} = \frac{V_{in} \cdot R_L}{R_o + R_L}$$
Se $V_{in}$ include rumore, l’uscita ne sarà influenzata proporzionalmente, a meno che non venga applicata un’amplificazione differenziale efficace.
##### Differenza fra approccio differenziale e a singolo terminale
Confrontiamo l’approccio differenziale con un approccio a singolo terminale:
- **Amplificatore a singolo terminale**: amplifica tutti i segnali, inclusi quelli di rumore, risultando meno efficace in ambienti rumorosi.
- **Amplificatore differenziale**: amplifica solo il segnale differenziale, eliminando i segnali di modo comune (rumore).
Ad esempio, se $V_s = 2mV$, $V_{noise} = 1mV$ e il guadagno $A_v = 100$
- In un amplificatore a singolo terminale $V_{out} = A_v \cdot (V_s + V_{noise}) = 300mV$ 
- In un amplificatore differenziale: $V_{out} = A_v \cdot V_s = 200mV$
#### Segnale differenziale negli amplificatori operazionali
Un amplificatore differenziale amplifica la differenza tra due segnali di ingresso, $V_+$ e $V_-$, eliminando i segnali comuni a entrambi. Questo approccio è utile per gestire segnali molto piccoli e mitigare interferenze o rumore esterno. La tensione di uscita ($V_{out}$) è espressa come: $$V_{out} = A_v \cdot (V_+ - V_-)$$Dove: 
- $A_v$ è il guadagno differenziale
- $V_+$ e $V_-$ sono le tensioni sui due ingressi. 
#### Vantaggio dell'utilizzo di segnali differenziali
##### Riduzione del rumore
Uno dei principali vantaggi è la capacità di eliminare i segnali di **modo comune** ($V_{cm}$) che rappresentano il rumore presente i egual misura su entrambi gli ingressi. 
Il segnale differenziale può essere scritto come: $$V_{in} = V_+ - V_-$$Se su entrambi gli ingressi è presente un rumore $V_{noise}$, il segnale differenziale risulta: $$V_{in} = (V_+ + V_{noise}) - (V_- + V_{noise} ) = V_+ - V_-$$Il rumore comune viene eliminato, migliorando anche la qualità del segnale
##### Amplificazione di piccoli segnali
Gli amplificatori differenziali sono ideali per gestire segnali molto piccoli, tipicamente nell’ordine di millivolt o microvolt, come quelli prodotti da sensori. In queste situazioni, il rumore esterno può essere significativo, e l’eliminazione dei segnali di modo comune migliora notevolmente l’affidabilità del sistema.
##### Esempio pratico
Consideriamo un circuito con:
- Una sorgente $V_s$ che genera un segnale di interesse
- Una resistenza interna $R_s$ 
- Un rumore $V_{noise}$ che agisce su entrambi gli ingressi
La tensione differenziale all’ingresso sarà: $$V_{in} = \frac{V_s \cdot R_g}{R_s + R_g} + V_{noise}$$Grazie all'operazione differenziale, il rumore $V_{noise}$ viene eliminato all'uscita. 
#### Componenti ed assemblaggio
Gli amplificatori operazionali possono essere integrati in un singolo chip o distribuiti su più componenti. I chip sono spesso montati su circuiti stampati ($PCB$) utilizzando anche diverse tecniche: 
- **Montaggio superficiale (SMD)**: i componenti sono saldati direttamente sulla superficie del circuito.
- **Montaggio a foro passante (THT)**: i pin dei componenti attraversano il PCB e vengono saldati sul lato opposto.
Questi approcci garantiscono una maggiore flessibilità nel design del circuito, ottimizzando lo spazio e le prestazioni.
#### Applicazioni degli amplificatori operazionali
Gli amplificatori operazionali trovano applicazione in molti ambiti, tra cui:
- **Sensori analogici**: amplificazione e filtraggio dei segnali provenienti da sensori.
- **Strumentazione medica**: monitoraggio di segnali biologici (es. ECG).
- **Sistemi audio**: eliminazione del rumore e gestione dei segnali.
- **Telecomunicazioni**: amplificazione dei segnali per trasmissione e ricezione.
### Amplificatori operazionali: principi e progettazione
#### Concetto di guadagno ed ingressi virtuali
Gli amplificatori operazionali sono caratterizzati da un guadagno teoricamente infinito ($A_v \rightarrow \infty$), che amplifica la differenza di tensione fra i terminali di ingresso ($V_+$ e $V_-$). Tuttavia, nella pratica, affinchè il sistema funzioni correttamente e l'uscita rimanga limitata, è necessario che la differenza di tensione fra gli ingressi sia approssimativamente nulla: $$V_+ - V_- \approx 0$$Questa condizione è chiamata **punto virtuale**, perchè i terminali di ingresso non sono fisicamente collegati, ma appaiono "equipotenziali" grazie all'elevato guadagno dell'amplificatore. 
#### Relazione fra tensione di ingresso e uscita
L'uscita ($V_0$) di un amplificatore operazionale dipende dalle resistenze del circuito e dalla tensione di ingresso. Considerando un circuito con resistenze $R_1$ e $R_2$, possiamo esprimere la relazione come: $$V_0 = V_{in} \cdot (1 + \frac {R_1}{R_2})$$Questa equazione mostra che il guadagno del circuito può essere regolato variando i valori di $R_1$ e $R_2$
#### Condizioni per il guadagno
Per progettare un amplificatore con un guadagno specifico: 
- Si determina il rapporto $\frac{R_1}{R_2}$ in base al guadagno desiderato: $$1+\frac{R_1}{R_2} = \text{Guadagno desiderato}$$
- Da questa relazione, si ottengono: $$\frac{R_1}{R_2} = \text{guadagno desiderato }-1$$
Ad esempio, per ottenere un guadagno di 25: $$\frac{R_1}{R_2} = 25 - 1 = 24$$Se $R_2 = 1k\Omega$, allora $R_1 = 24k\Omega$. 
##### Progettazione per guadagni specifici
Per ottenere un guadagno elevato, come 400: $$\frac{R_1}{R_2} = 400 -1 
= 399$$Se $R_2 = 1k\Omega$, allora $R_1 = 399k\Omega$. Questi valori possono essere implementati selezionando resistenze standard o utilizzando un trimmer per una regolazione fine.
#### Invertente vs. non invertente
##### Configurazione non invertente
In questa configurazione: $$V_0 = V_{in} \cdot \bigg(1 + \frac{R_1}{R_2}\bigg)$$Il segnale di uscita è **in fase** col segnale di ingresso
##### Configurazione invertente
In questa configurazione: $$V_0 =-V_{in} \cdot \frac{R_1}{R_2}$$Il segnale di uscita è in **anti-fase** ($180°$ rispetto al segnale di ingresso). 
#### Considerazioni pratiche
Sebbene il guadagno teorico degli amplificatori operazionali sia infinito, nella realtà esso è limitato e dipende:
- Dalla larghezza di banda,
- Dalle caratteristiche del circuito (ad esempio, resistenze e capacità parassite).
La progettazione richiede quindi di bilanciare:
- Il guadagno necessario,
- La stabilità del circuito,
- La risposta in frequenza.
##### Concetto di cortocircuito virtuale
In un amplificatore operazionale ideale, due proprietà fondamentali governano il suo funzionamento: il **guadagno infinito** e la **resistenza di ingresso infinita**. Il guadagno infinito implica che la differenza di tensione tra i due ingressi ($V_+$ e $V_-$) è approssimativamente zero. Questo fenomeno è noto come **cortocircuito virtuale**, perchè i terminali di ingresso sembrano essere equipotenziali, anche se non sono fisicamente collegati.
La condizione: $$V_+ = V_-$$Tutto questo è fondamentale per analizzare e progettare circuiti basati su amplificatori operazionali. 
##### Effetto della resistenza di ingresso infinita
La resistenza di ingresso infinita comporta che nessuna corrente entra nei terminali di ingresso dell'amplificatore ($I_{in} = 0$). Di conseguenza, tutta la corrente generata nel circuito fluisce attraverso le resistenze esterne. Questa caratteristica semplifica notevolmente l'analisi del circuito e garantisce che le prestazioni del sistema non siano influenzate dal carico interno dell'amplificatore.
##### Analisi circuitale
Per comprendere meglio il funzionamento, consideriamo un circuito invertente con una resistenza $R_1$ fra ingresso invertente e la sorgente di segnale, e una resistenza $R_2$ fra l'ingresso invertente e uscita. L'ingresso non invertente è collegato a massa ($V_+ = 0$)
La legge delle maglie di Kirchhoff applicata la nodo dell'ingresso invertente fornisce: $$\frac{V_{in} - V_-}{R_1} + \frac{V_- - V_{out}}{R_2} = 0$$Poichè $V_+ = V_- = 0$ (cortocircuito virtuale), questa relazione diventa: $$\frac{V_{in}}{R_1} = \frac{V_{out}}{R_2}$$Da cui si ottiene la tensione di uscita: $$V_{out} = - \frac{R_2}{R_1} \cdot V_{in}$$Questa formula dimostra che il guadagno del circuito è determinato dal rapporto fra le due resistenze $R_2$ e $R_1$
##### Condizioni operative
1. **Tensione di Ingresso e Uscita**: La tensione in ingresso al terminale invertente è zero ($V_- = 0$), quindi l'unica variabile rilevante è la corrente che attraversa $R_1$ e $R_2$. 
2. **Correnti nel Circuito**: Poiché $I_{in} = 0$, tutta la corrente proveniente dalla sorgente ($I_1$) fluisce attraverso $R_2$. La relazione fra le correnti è quindi: $$I_1 = I_2 \quad \text{dove} \quad I_1 = \frac{V_{in}}{R_1} \quad \text{e} \quad I_2 = \frac{V_{out}}{R_2}$$
### Progettazione e analisi di un amplificatore operazionale invertente
#### Comprensione delle maglie nel circuito
Per analizzare il comportamento di un amplificatore operazionale invertente, è fondamentale applicare la **legge delle maglie di Kirchhoff**. Supponiamo che i nodi principali siano identificati come $A, B$ e $C$. Nel caso ideale, il nodo $B$ rappresenta un **punto virtuale** con tensione $V_B = 0$, poichè il guadagno dell'amplificatore è teoricamente infinito e i due ingressi ($V_+$ e $V_-$) sono equipotenziali. 
Analizzando il percorso della corrente attraverso la resistenza $R_2$, possiamo scrivere l'equazione della maglia fra $A, B$ e di nuovo $A$: $$-V_{out} + I \cdot R_2 = 0$$Da cui si trova la corrente: $$I = \frac{V_{out}}{R_2}$$Questa corrente fluisce unicamente attraverso $R_2$, perchè la resistenza di ingresso dell'amplificatore è infinita ($I_{in} = 0$)
#### Corrente e relazione fra le resistenze
Passando alla maglia $A-C-A$, dove $C$ rappresenta il nodo di ingresso, l'equazione diventa: $$V_{in} - I \cdot R_1 = 0$$Da cui si ottiene: $$I = \frac{V_{in}}{R_1}$$Poiché l’ingresso dell’amplificatore non assorbe corrente ($I_{in} = 0)$, tutta la corrente proveniente da $R_1$ deve attraversare $R_2$. Di conseguenza, possiamo eguagliare le correnti: $$\frac{V_{in}}{R_1} = \frac{V_{out}}{R_2}$$Da questa relazione si ricava la tensione di uscita: $$V_{out} = - \frac{R_2}{R_1} \cdot V_{in}$$
##### Amplificazione invertente
La formula sopra mostra che: 
- $V_{out}$ è proporzionale a $V_{in}$
- Il segnale è **invertito di fase** ($180°$)
- Il guadagno dipende dal rapporto $R_2/R_1$
Se, ad esempio, si desidera un guadagno di $-25$, è necessario progettare $R_2$ e $R_1$ in modo che: $$\frac{R_2}{R_1} = 25$$
##### Configurazione pratica
Quando si collega un amplificatore operazionale in configurazione invertente:
- L'ingresso di segnale ($V_{in}$) è collegato a $R_1$
- $R_2$ collega l'ingresso invertente all'uscita. 
- L'ingresso non invertente è collegato a massa. 
Questo schema garantisce l’inversione del segnale e l’amplificazione desiderata, mantenendo il punto virtuale ($V_- = 0$) e rispettando la condizione $I_{in} = 0$. 
##### Differenza con configurazione non invertente
La configurazione invertente, oltre ad amplificare, inverte la fase del segnale. In contrasto, una configurazione non invertente amplifica il segnale senza modificarne la fase. Entrambe le configurazioni utilizzano il principio del cortocircuito virtuale e possono essere progettate per ottenere guadagni specifici modificando i valori di $R_1$ e $R_2$. 
### Analisi e utilizzo degli amplificatori operazionali: configurazione non invertente e buffer
#### Configurazione non invertente
La configurazione non invertente di un amplificatore operazionale rappresenta una struttura di base che permette di amplificare un segnale senza invertirne la fase. L'ingresso positivo ($V_+)$ è collegato al segnale di interesse, mentre l'ingresso negativo ($V_-$) riceve una retroazione negativa attraverso la rete resistiva. Questo schema garantisce la stabilità del circuito e consente di ottenere un guadagno controllabile. 
Per progettare un amplificatore non invertente:
- Si utilizza una resistenza di retroazione ($R_1$​) e una resistenza di ingresso ($R_2$) per determinare il guadagno, secondo la relazione: $$V_{out} = V_{in} \cdot \bigg(1 + \frac{R_1}{R_2}\bigg)$$
Il guadagno è sempre positivo, garantendo che il segnale in uscita sia in fase con quello in ingresso.
##### Analisi di una configurazione invertente
Nella configurazione invertente, il segnale di ingresso è applicato al terminale negativo ($V_-$), mentre il terminale positivo ($V_+$) è collegato a massa. Il circuito introduce un'inversione di fase di 180°, amplificando contemporaneamente il segnale. 
Applicando la legge delle maglie di Kirchhoff al nodo $V_-$: $$\frac{V_{in} - V_-}{R_1} = \frac{V_- - V_{out}}{R_2} $$Poichè $V_- = 0$ (grazie al cortocircuito virtuale), questa relazione diventa: $$\frac{V_{in}}{R_1} = \frac{-V_{out}}{R_2}$$Risolvendo per $V_{out}$, si ottiene: $$V_{out} = -\frac{R_2}{R_1} \cdot V_{in}$$Questo dimostra che il segnale è amplificato ed invertito di fase. Ad esempio, se si desidera un guadagno di $-25$, è necessario progettare $R_2$ e $R_1$ in modo che: $$\frac {R_2} {R_1} = 25$$
##### Utilizzo del buffer
Un buffer è una configurazione speciale di amplificatore operazionale in cui il segnale di uscita è identico a quello di ingresso ($V_{out} = V_{in}$). Questo schema è utilizzato per disaccoppiare i circuiti a monte da quelli a valle. E' particolarmente utile quando:
- Il segnale di ingresso proviene da un sensore con una capacità di pilotaggio limitata.
- È necessario proteggere il sensore o il circuito sorgente dagli effetti del carico.
Un buffer è configurato collegando direttamente l'uscita al terminale invertente ($V_-$), mentre l'ingresso è applicato al termine non invertente ($V_+$). Questo garantisce che: $$V_{out} = V_{in}$$La resistenza di ingresso infinita impedisce l'assorbimento di corrente dal circuito sorgente, mentre la resistenza di uscita nulla consente di pilotare carichi resistivi o capacitivo senza degradare il segnale.
#### Applicazioni del buffer
I buffer sono utilizzati in molte applicazioni, come:
- Amplificatori di segnale per sensori.
- Circuiti di condizionamento del segnale.
- Isolamento tra stadi di un sistema elettronico.
Ad esempio, un sensore che genera un segnale debole potrebbe non essere in grado di pilotare direttamente un carico a valle. Utilizzando un buffer, il segnale del sensore viene amplificato in corrente, mantenendo inalterata la tensione e proteggendo il sensore.
#### Configurazione di amplificatore operazionale non invertente
La configurazione non invertente rappresenta un caso fondamentale per l’uso degli amplificatori operazionali, dove il segnale di ingresso viene applicato al terminale positivo ($V_+$) dell'amplificatore. Questo schema consente di amplificare il segnale senza invertirne la fase. La retroazione negativa, applicata attraverso una rete resistiva, stabilizza il circuito e determina il guadagno. 
#### Analisi circuitale
Quando la resistenza $R_2$ è infinita, il circuito si comporta come un circuito aperto. In questa configurazione: 
- La tensione di uscita ($V_0$) è identica a quella di ingresso ($V_{in}$) ovvero: $$V_0 = V_{in}$$Questo comportamento è tipico di un **buffer non invertente** e rappresenta un caso speciale in cui il guadagno è pari a uno.
- Se invece $R_1 = 0$ e $R_2$ è finita, il guadagno può essere espresso come: $$V_0 = V_{in} \cdot \bigg(1 + \frac{R_2}{R_1}\bigg)$$
##### Caso pratico
Consideriamo un amplificatore non invertente con: 
- $R_1 = 0$
- $R_2 = \infty$ 
In questa configurazione, la tensione di ingresso e quella di uscita sono uguali ($V_0 = V_{in}$). Questo schema è ideale per disaccoppiare il segnale di ingresso dal carico, evitando che l'impedenza del carico influenzi il comportamento del circuito sorgente
Se $R_1$ e $R_2$ hanno valori finiti, la tensione di uscita è data dalla formula generale: $$V_0 = V_{in} \cdot (1 + \frac{R_2}{R_1})$$
###### Applicazione delle leggi di Kirchhoff
Per analizzare il circuito, si applicano le leggi delle maglie:
1. La prima equazione di Kirchhoff al nodo $V_-$: $$\frac{V_{in}  - V_-}{R_1} = \frac{V_- - V_0}{R_2}$$Poichè $V_+ = V_-$, possiamo sostituire $V_- = V_{in}$, semplificando l'equazione
2. Risolvendo: $$V_{0} = V_{in} \cdot (1 + \frac{R_2}{R_1})$$
##### Utilità del buffer
La configurazione con $R_1 = 0$ e $R_2 = \infty$ è spesso utilizzata per creare un buffer. Un buffer consente di: 
- **Isolare** il circuito sorgente da quello di carico
- Garantire che il segnale di uscita abbia la stessa ampiezza di quello di ingresso ($V_0 = V_{in}$)
- **Proteggere il sensore** o il circuito sorgente da variazioni di impedenza del carico
Ad esempio, se un sensore produce un segnale debole, il buffer amplifica in corrente il segnale senza alterarne la tensione. 
###### Esempio: sensore con partitore variabile
Supponiamo di avere un sensore con un partitore resistivo in cui una delle resistenze varia con la temperatura. Collegando direttamente il sensore a un carico, l’impedenza del carico potrebbe alterare il comportamento del sensore. Utilizzando un buffer tra il sensore e il carico:
- Il segnale del sensore non viene influenzato dal carico.
- Il buffer fornisce corrente al carico mantenendo intatta la tensione.
### Analisi dell'uso di Buffer per isolare sensori e carichi
La tensione in uscita ($V_{out}$) di un circuito amplificatore è spesso il risultato di un’operazione che coinvolge il segnale di ingresso ($V_{in}$) e una rete resistiva. In molti casi, questa tensione viene determinata dalla relazione: $$V_{out} = V_{in} \cdot (\frac{R_2}{R_1 + R_2})$$Questa configurazione è particolarmente sensibile quando le resistenze dipendono da grandezze fisiche, come la temperatura. Tuttavia, se si collega direttamente il carico al circuito senza adeguata protezione, il carico stesso può influenzare negativamente il funzionamento del sensore o del circuito sorgente.
#### Problema del collegamento diretto
Quando un carico è direttamente collegato a un sensore:
- Il carico può influenzare la tensione generata dal sensore, alterando la misura.
- Le caratteristiche del carico, come l'impedenza, possono interferire con la risposta del circuito sorgente.
Questo rende necessario isolare il sensore dal carico per evitare distorsioni nel segnale.
#### Soluzione: utilizzo di un buffer
Per evitare che il carico influenzi il sensore, è possibile inserire un buffer tra il sensore e il carico. Il buffer è configurato come un amplificatore operazionale con guadagno unitario ($V_{out} = V_{in}$) e ha le seguenti proprietà:
- **Resistenza di ingresso elevata:** evita che il buffer assorba corrente dal sensore.
- **Resistenza di uscita bassa:** consente di pilotare il carico senza alterare il segnale.
In questo modo, il segnale del sensore viene trasferito al carico senza subire distorsioni.
#### Implementazione del buffer
Nella configurazione con buffer:
1. **Sensore:** genera un segnale proporzionale alla grandezza fisica (ad esempio, temperatura).
2. **Buffer:** amplifica in corrente il segnale senza modificarne la tensione, proteggendo il sensore.
3. **Carico:** riceve il segnale isolato dal sensore.
Il circuito risultante garantisce che: $$V_{out} = V_{in}$$
### Importanza dei concetti fondamentali
È essenziale comprendere le basi del funzionamento del buffer e dei cortocircuiti virtuali negli amplificatori operazionali. In particolare:
- **Resistenza di ingresso infinita:** garantisce che nessuna corrente venga assorbita dal buffer.
- **Tensione differenziale nulla**: assicura che il cortocircuito virtuale mantenga $V_+ = V_-$
Questi principi sono alla base delle configurazioni con amplificatori operazionali e permettono di risolvere molte problematiche legate all'isolamento e all'integrità del segnale.