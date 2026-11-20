# Introduzione agli attuatori
Gli attuatori rappresentano una componente fondamentale nei sistemi elettronici, costituendo l'ultimo blocco della catena funzionale. Vengono definiti anche **trasduttori di uscita**, in quanto ricevono un segnale elettrico elaborato e lo convertono in un'azione fisica. Questo processo implica un'interazione diretta con il mondo esterno, come il controllo della temperatura, della luce o del movimento.
## Definizione di base
### Differenza fra sensori, trasduttori e attuatori
- **Sensori**: Misurano una grandezza fisica e producono un segnale elettrico in uscita.
- **Trasduttori**: Convertono una grandezza fisica in un'altra grandezza fisica.
- **Attuatori**: Eseguono il processo inverso rispetto ai sensori, trasformando un segnale elettrico in una grandezza fisica.
Questa relazione tra sensori, trasduttori e attuatori si inserisce in un diagramma a triangolazione, utile per comprendere il loro ruolo nei sistemi elettronici.
### Tipologie di attuatori
Gli attuatori possono essere classificati in diverse categorie, a seconda dell'azione che compiono. Tra le principali troviamo:
- **Attuatori di calore**: Utilizzati, ad esempio, per controllare la temperatura.
- **Attuatori di luce**: Come i LED.
- **Attuatori di forza o movimento**: Inclusi motori e sistemi di traslazione.
- **Attuatori di suono**: Ad esempio, gli altoparlanti.
- **Attuatori di polimento**: Impiegati in applicazioni industriali specifiche.
#### Esempi pratici
- **Termostato**: Rileva la temperatura attraverso un sensore e, in base al valore misurato, regola un sistema per riscaldare o raffreddare l'ambiente.
- **Telecomando**: Sebbene non convenzionale, può essere considerato un attuatore poiché consente di inviare segnali per interagire con dispositivi esterni.
## Funzionamento degli attuatori nei sistemi elettronici
In un sistema elettronico tipico, il segnale segue una sequenza ben definita:
1. **Misurazione**: Un sensore rileva una grandezza fisica.
2. **Condizionamento del segnale**: Il segnale viene amplificato, filtrato e convertito in formato digitale.
3. **Elaborazione**: L'unità centrale, spesso un microcontrollore, analizza il segnale.
4. **Conversione inversa**: Il segnale viene riconvertito in formato analogico.
5. **Azione**: L'attuatore riceve il segnale e produce un'azione fisica.
### Applicazioni pratiche
- **Sistema audio**: Il suono prodotto da una chitarra viene convertito in un segnale elettrico tramite un pick-up. Questo segnale è elaborato e trasmesso a un altoparlante, che riproduce il suono.
- **Controllo della temperatura**: Un sensore misura la temperatura ambiente, il dato è elaborato da un microcontrollore, che poi invia segnali a ventole o riscaldatori per regolare il clima. Anche il display che mostra la temperatura può essere considerato un attuatore, in quanto trasforma un segnale elettrico in un'informazione visiva.
### Display come attuatore
Un esempio specifico di attuatore è il **display a cristalli liquidi (LCD)**. Esso consente di visualizzare informazioni come la temperatura in tempo reale, rendendolo parte integrante di molti sistemi di monitoraggio.
## Visualizzazione e classificazione degli attuatori
Gli attuatori sono dispositivi che interagiscono con il mondo esterno attraverso grandezze fisiche. Nel caso del sistema elettronico, ad esempio, consentono di visualizzare i risultati elaborati, come la misura della temperatura su un display. La classificazione degli attuatori, a differenza dei sensori, avviene in base alla grandezza fisica su cui agiscono, ovvero il "dominio fisico" su cui esercitano un'azione.
### Classificazione degli attuatori
Gli attuatori si suddividono in diverse categorie, a seconda dell’aspetto della realtà fisica che modificano. Tra le principali tipologie troviamo:
1. **Attuatori di calore**
2. **Attuatori di luce**
3. **Attuatori di forza o movimento**
4. **Attuatori sonori**
#### Attuatori di calore
Gli attuatori di calore trasformano un segnale elettrico in calore, tipicamente per riscaldare un ambiente. Un esempio semplice è rappresentato dalle resistenze, che dissipano potenza elettrica in calore quando attraversate da una corrente. Questo principio si basa sulla formula: $$P = I^2 R$$Dove: 
- $P$ è la potenza dissipata (in watt)
- $I$ è la corrente (in Ampere)
- $R$ la resistenza (in Ohm)
Un'applicazione classica è costituita dalle resistenze riscaldanti nelle vecchie stufe.
#### Attuatori di luce
Gli attuatori di luce includono dispositivi come i LED (**Light Emitting Diode**), che convertono energia elettrica in luce. Questo componente, già ampiamente utilizzato nei sensori, si distingue per la sua capacità di emettere luce con elevata efficienza. Il LED opera in modo opposto rispetto al fotodiodo, che invece è un sensore ottico.
- **LED**: Converte un segnale elettrico in emissione luminosa.
- **Fotodiodo**: Converte la luce ricevuta in un segnale elettrico.
Questi due dispositivi trovano spesso impiego combinato in applicazioni come gli **optosensori**, utilizzati per il rilevamento di posizione, o nei saturimetri medici, dove il LED agisce come sorgente luminosa e il fotodiodo come rilevatore.
##### Differenze fra LED e laser
Un'altra sorgente luminosa comune è il **laser**, che differisce dal LED per la precisione e la coerenza del fascio luminoso. Il LED emette luce in modo diffuso, mentre il laser fornisce un raggio altamente focalizzato, rendendolo ideale per applicazioni mediche come:
- **Chirurgia**: Ablazione di tessuti, rimozione di masse tumorali.
- **Dermatologia**: Cura dell'acne e trattamenti cosmetici.
- **Oftalmologia**: Correzione dei difetti visivi.
La precisione del laser è cruciale nelle applicazioni chirurgiche e terapeutiche, dove la diffusione luminosa tipica dei LED non è adatta.
##### Applicazioni pratiche e sistemi combinati
Gli attuatori di luce, oltre ai LED e ai laser, includono i **display**, dispositivi che trasformano segnali elettrici in informazioni visive. Un display LCD (a cristalli liquidi), ad esempio, consente di mostrare dati come la temperatura, rendendoli comprensibili agli utenti.
Il **LED** emette luce in maniera diffusa, mentre il **laser** produce una radiazione luminosa confinata nello spazio, generando uno "spot" altamente focalizzato. Questa caratteristica rende il laser molto più preciso e selettivo, soprattutto in termini spaziali. Tuttavia, la precisione non è l'unico vantaggio del laser. Il laser è significativamente più potente rispetto al LED, permettendogli di interagire con materiali e tessuti grazie alla sua elevata intensità.
##### Applicazioni del laser
- **Ambito industriale**: I laser sono utilizzati per il taglio di materiali duri, incluse superfici metalliche.
- **Ambito medico**: La potenza e la precisione del laser trovano applicazioni in chirurgia, dermatologia (ad esempio per il trattamento dell'acne) e nella rimozione di tessuti tumorali. La capacità di concentrare la potenza in una piccola area è essenziale per interventi che richiedono un’alta selettività.
Il LED, al contrario, emette luce in modo diffuso, rendendolo inadatto per applicazioni che richiedono una potenza elevata o un’alta precisione.
#### Attuatori di forza, movimento e suono
##### Attuatori di forza e movimento
Gli attuatori di forza o movimento ricevono un segnale elettrico e lo trasformano in uno spostamento o un movimento, che può coinvolgere l'attuatore stesso o un oggetto ad esso connesso. Esempi comuni includono:
- **Solenoidi**: Generano movimento lineare tramite campi elettromagnetici.
- **Motori**: Convertono energia elettrica in movimento rotativo o lineare.
##### Attuatori di suono
Gli attuatori di suono, come gli altoparlanti, ricevono segnali elettrici e li trasformano in onde sonore. Questo li rende indispensabili in dispositivi audio e sistemi di comunicazione.
## Parametri di prestazione degli attuatori
### Potenza e consumo energetico
Gli attuatori richiedono energia elettrica in ingresso per generare un'uscita fisica. La quantità di potenza necessaria dipende dal tipo di attuatore:
- **LED**: Consumi tipicamente bassi, nell'ordine di pochi watt.
- **Motori o riscaldatori**: Richiedono potenze elevate, che possono arrivare a centinaia o migliaia di watt.
Ad esempio, le stufe elettriche per il riscaldamento ambientale possono superare la capacità di potenza domestica, causando lo scatto del contatore. Questo evidenzia l'importanza della potenza nominale degli attuatori, che varia notevolmente in base alle applicazioni.
### Efficienza di conversione degli attuatori
#### Definizione di efficienza
L’efficienza di un attuatore rappresenta il rapporto tra la potenza di uscita ($P_{out}$) e la potenza di ingresso ($P_{in}$): $$\eta = \frac{P_{out}}{P_{in}}\cdot 100\%$$Dove:
- $\eta$ è l'efficienza di conversione, espressa in percentuale
- $P_{out}$ è la potenza fisica in uscita
- $P_{in}$ la potenza elettrica in ingresso
#### Efficienza ideale
Un’efficienza del 100% indica che tutta la potenza in ingresso è convertita in potenza di uscita, senza perdite. Questo rappresenta un caso ideale.
#### Efficienza degli attuatori di calore 
Gli attuatori di calore, come le resistenze riscaldanti, si avvicinano al 100% di efficienza, poiché quasi tutta la potenza elettrica in ingresso viene trasformata in calore. Tuttavia, la maggior parte degli attuatori presenta perdite sotto forma di dissipazione o inefficienze meccaniche, che riducono il rendimento effettivo.
Negli attuatori di calore, l'efficienza di conversione è un parametro cruciale che descrive quanto della potenza elettrica in ingresso viene trasformata in calore utile. Gli attuatori resistivi, come i riscaldatori elettrici, si distinguono per un'efficienza prossima al 100%. Questo significa che quasi tutta l'energia elettrica viene dissipata sotto forma di calore, con perdite trascurabili.
Al contrario, in dispositivi come i LED, non tutta la potenza in ingresso viene convertita nell’uscita desiderata (luce). Una parte significativa dell'energia è dissipata sotto forma di calore, che rappresenta una perdita non utile al funzionamento.
### Principio di funzionamento degli attuatori di calore resistivi
#### Potenza dissipata
Negli attuatori di calore resistivi, la potenza dissipata ($P$) dipende dalla tensione ($V$) e dalla corrente ($I$) applicate al resistore, secondo la formula: $$P = V \cdot I$$Utilizzando la legge di Ohm ($V = R \cdot I$), è possibile esprimere la potenza in altre forme: $$P = \frac{V^2}{R}$$$$P = R \cdot I^2$$Dove: 
- $P$ la potenza dissipata (in watt),
- $V$ è la tensione applicata (in volt)
- $I$ è la corrente che scorre nel resistore (in ampere)
- $R$ è il valore della resistenza (in ohm)
La quantità di calore generata è proporzionale alla corrente che attraversa il resistore al suo valore resistivo
#### Classi di attuatori di calore resistivi
1. **Resistori di Comune Impiego**  
    Sono utilizzati quando è richiesta una dissipazione moderata di calore. Questi resistori hanno un valore di resistenza ben definito e una potenza nominale massima che non deve essere superata per evitare il danneggiamento. Superando il limite di potenza, il resistore si surriscalda e si brucia.
2. **Elementi Riscaldanti Speciali**  
    Per esigenze di dissipazione di calore più elevate, si ricorre a resistenze progettate per gestire potenze superiori, che possono raggiungere l'ordine dei kilowatt. Questi elementi includono:
    - Cavi riscaldanti appositamente progettati.
    - Resistenze industriali capaci di sopportare elevate temperature.
#### Applicazioni pratiche degli attuatori di calore
##### Stufe elettriche
Un esempio comune di attuatori resistivi è la stufa elettrica, che utilizza resistenze per riscaldare l'ambiente. La potenza nominale di questi dispositivi può raggiungere centinaia di watt o più. Se questa potenza supera il limite consentito dal contratto elettrico domestico, può far scattare il contatore.
##### Controllo della temperatura di laboratorio
Gli attuatori resistivi sono impiegati anche per il controllo della temperatura in laboratori e strumenti scientifici. Ad esempio, sono utilizzati per riscaldare camere in cui vengono testati dispositivi elettronici a temperature elevate, per studiarne le prestazioni.
### Raffreddamento: approccio complementare
Mentre il riscaldamento è realizzato tramite resistenze, il raffreddamento richiede tecniche differenti. Tipicamente, si utilizzano:
- **Liquidi refrigeranti**: Come nei frigoriferi, un fluido circolante abbassa la temperatura del sistema.
- **Pompe di raffreddamento**: Contribuiscono a mantenere il ciclo del fluido refrigerante.
Questi sistemi sono essenziali per evitare il surriscaldamento e garantire la stabilità termica dei dispositivi.
## Attuatori di luce: tipologie e caratteristiche
### Introduzione 
Le sorgenti luminose, utilizzate per illuminare ambienti o per specifiche applicazioni, rientrano tra gli **attuatori di luce**. Questi dispositivi convertono energia elettrica in energia luminosa. Esempi comuni includono le lampadine a incandescenza, le lampade fluorescenti e i moderni LED. Con il passare del tempo, l'efficienza e l'affidabilità dei LED hanno reso questa tecnologia predominante, sostituendo le opzioni più tradizionali.
### Tipologie di attuatori di luce
#### Lampadina a incandescenza
Le lampadine a incandescenza funzionano facendo passare corrente attraverso un filamento di tungsteno. Questo filamento, riscaldandosi, emette luce. Nonostante la semplicità del principio di funzionamento, le lampadine a incandescenza presentano diversi svantaggi:
- **Bassa efficienza**: Gran parte dell’energia elettrica viene dissipata sotto forma di calore, rendendole poco efficienti.
- **Breve durata**: Il filamento tende a deteriorarsi rapidamente, riducendo la vita utile del dispositivo.
#### Lampade fluorescenti
Le lampade fluorescenti offrono una maggiore efficienza rispetto alle lampadine a incandescenza. Tuttavia, anch'esse stanno progressivamente venendo sostituite dai LED per via di ulteriori miglioramenti in termini di durata ed efficienza.
### Ascesa dei LED
#### Vantaggi dei LED
I LED (**Light Emitting Diodes**) sono dispositivi a semiconduttore che convertono direttamente l’energia elettrica in luce con alta efficienza. Presentano numerosi vantaggi:
- **Alta efficienza energetica**: A parità di potenza ottica emessa, i LED richiedono un minore consumo elettrico rispetto alle lampadine tradizionali.
- **Lunga durata**: La vita utile dei LED è significativamente superiore rispetto a quella delle lampadine a incandescenza.
- **Tempi di risposta rapidi**: I LED possono accendersi e spegnersi istantaneamente, rendendoli ideali per applicazioni di segnalazione o comunicazione luminosa.
#### Svantaggi dei LED
Il principale svantaggio storico dei LED è stato il costo elevato rispetto alle lampade tradizionali. Tuttavia, con l’evoluzione tecnologica, i costi dei LED sono diminuiti drasticamente, rendendoli accessibili e competitivi.
#### Applicazione dei LED
I LED trovano largo impiego in molteplici ambiti:
1. **Illuminazione domestica e industriale**: Grazie alla loro efficienza e durata.
2. **Segnalazioni e comunicazione luminosa**: Come nei sistemi di allarme e nei segnali stradali, dove la velocità di accensione e spegnimento è cruciale.
3. **Dispositivi di alta precisione**: Ad esempio, nei laser a LED per applicazioni mediche e industriali.
### Struttura e materiali dei LED
#### Struttura Base
Dal punto di vista strutturale, un LED è un **diodo**. Si tratta di un dispositivo elettronico basato su semiconduttori. Tuttavia, a differenza di molti componenti elettronici che utilizzano il silicio, i LED sono realizzati con materiali semiconduttori differenti.
#### Materiali utilizzati
Il materiale più comune per la produzione dei LED è l'**arseniuro di gallio (GaAs)**. Questo materiale è preferito per le sue proprietà ottiche superiori rispetto al silicio. L'arseniuro di gallio consente una migliore efficienza nella conversione dell’energia elettrica in energia luminosa.
### Come funziona un LED
Il LED (**Light Emitting Diode**) trasforma un segnale elettrico in luce. Quando una corrente elettrica fluisce attraverso il diodo, le cariche elettriche si ricombinano cedendo energia sotto forma di fotoni, particelle che costituiscono la luce. Questo fenomeno è il risultato di un processo chiamato **emissione radiativa**.
#### Perchè non si usa il silicio
Il silicio, pur essendo un semiconduttore molto diffuso, non è adatto alla produzione di LED perché il processo di emissione radiativa in questo materiale è inefficiente. Al contrario, semiconduttori come l'**arseniuro di gallio (GaAs)** permettono una transizione più diretta tra le cariche elettriche e i fotoni, migliorando significativamente l'efficienza nella conversione da energia elettrica a energia luminosa.
### Colori dei LED e loro spettro di emissione
#### LED di diversi colori
I LED sono disponibili in una vasta gamma di colori, ciascuno corrispondente a un determinato **range di lunghezze d'onda** nello spettro visibile:
- **Rosso**: Lunghezza d'onda centrale nel rosso dello spettro visibile.
- **Giallo, Verde, Blu**: Coprono diverse parti dello spettro.
- **Infrarosso**: Emettono radiazioni luminose non visibili all’occhio umano, utilizzate in telecomandi e dispositivi di controllo.
##### LED bianchi
Il LED bianco è un'innovazione recente. La sua luce è ottenuta mescolando diverse lunghezze d'onda che coprono tutto lo spettro visibile. La scoperta del LED blu è stata fondamentale per completare questa gamma e consentire la creazione di LED bianchi.
### Differenze fra LED e Laser
#### Emissione spettrale
- **LED**: Emettono luce in un **range di lunghezze d'onda**. Ad esempio, un LED rosso non emette una singola lunghezza d'onda, ma un intervallo centrato sul rosso.
- **Laser**: Si avvicinano alla luce **monocromatica**, con un'emissione molto più concentrata su una singola lunghezza d'onda. Tuttavia, nessuna sorgente luminosa è completamente monocromatica.
#### Strutture ed applicazione dei LED
##### Struttura del LED
Un LED è composto da un singolo diodo, ma spesso vengono combinati più LED per creare configurazioni più complesse. Un esempio comune è il **display a sette segmenti**, in cui sette LED indipendenti formano i segmenti di una cifra numerica. Ogni segmento è controllato separatamente, accendendosi o spegnendosi per formare numeri o lettere.
##### Perchè i LED cambiano colore
Il colore della luce emessa da un LED dipende dal materiale semiconduttore utilizzato. Materiali differenti consentono la produzione di fotoni con lunghezze d'onda specifiche, determinando così il colore del LED.
##### LED bianchi nelle automobili
La luce bianca nei LED si ottiene combinando luci di diversi colori con intensità variabili. Questo ha reso il LED bianco possibile solo dopo la scoperta del LED blu, che ha completato l’intero spettro visibile, consentendo la produzione di dispositivi ad alta efficienza e lunga durata.
#### Tecnologia del LED: dal bianco al blu e funzionamento elettrico
##### Evoluzione del LED bianco
Le luci LED sono ormai comuni nelle automobili e negli ambienti domestici. Tuttavia, non è stato sempre così. Prima della scoperta del **LED blu**, non era possibile realizzare LED bianchi. La luce bianca, infatti, richiede una combinazione di lunghezze d'onda che coprono l'intero spettro visibile. L'innovazione chiave è stata l'uso del **nitruro di gallio (GaN)**, un semiconduttore che ha permesso di creare il primo LED blu negli anni ’90.
###### Scoperta del LED blu
- **Materiale chiave**: Nitruro di gallio ($GaN$). 
- **Scienziato pioniere**: Shuji Nakamura, premiato con il **Premio Nobel per la Fisica** per questa scoperta.
- **Impatto**: Ha reso possibile la creazione di LED bianchi e schermi RGB, trasformando il mondo dell'illuminazione e delle tecnologie visive.
##### Schemi a Colori: tecnologia RGB
###### Principio di funzionamento
Gli schermi a colori utilizzano il sistema **RGB**:
- **R**: Rosso
- **G**: Verde
- **B**: Blu
Ogni pixel dello schermo è composto da tre LED, uno per ciascun colore primario. Combinando le intensità di questi tre LED, si possono generare tutti i colori visibili. Questo principio è alla base dei moderni schermi LED.
#### Funzionamento elettrico del LED
##### Struttura del LED
Il LED è un tipo di diodo, un dispositivo elettronico a due terminali:
- **Anodo**: Terminale positivo.
- **Catodo**: Terminale negativo.
##### Polarizzazione del LED
Il LED è un **dispositivo unidirezionale**, il che significa che conduce corrente solo quando è polarizzato direttamente.
- **Polarizzazione diretta**: Il potenziale sull'anodo è superiore rispetto al catodo ($V_{\text{AC}} > 0$). In questa condizione, il LED si accende
- **Polarizzazione inversa**: Il potenziale sul catodo è superiore rispetto all'anodo ($V_{AC} < 0$). In questa condizione, il LED è spento. 
##### Curva corrente-tensione
La relazione fra corrente ($I$) e la tensione ($V_{AC}$) nel LED è caratteristica: 
1. Per $V_{AC} < 0$: la corrente è trascurabile, il LED è spento
2. Per $V_{AC} > V_t$ (tensione di soglia): la corrente aumenta esponenzialmente e il LED si riaccende. 
$$I ∝ e^{\frac{V_{AC}}{nV_t}}$$Dove: 
- $V_t$: costante termica
- $n$: fattore di idealità del diodo. 
#### Emissione di luce del LED
Quando polarizzato direttamente, il LED emette luce grazie a un processo di **emissione radiativa**.
- **Meccanismo**: Le cariche elettriche si ricombinano cedendo energia ai fotoni, particelle elementari della luce.
- **Materiali semiconduttori**: La scelta del semiconduttore, come il nitruro di gallio, determina la lunghezza d'onda della luce emessa, e quindi il colore del LED.
#### Struttura fisica del LED
Il LED è spesso incapsulato in una struttura a cupola trasparente:
- **Semiconduttore**: All'interno si trova il materiale attivo che genera la luce.
- **Encapsulante**: Protegge il semiconduttore e migliora l’efficienza di emissione luminosa.
I LED sono progettati per massimizzare l'emissione di luce verso l'esterno. La caratteristica **forma a cupola** del LED serve a ridurre le perdite ottiche interne e a minimizzare i fenomeni di riflessione alla superficie di interfaccia tra il materiale semiconduttore e l'aria. Questo design consente di aumentare la quantità di luce trasmessa all’esterno, migliorando l’efficienza complessiva del dispositivo.
##### Anodo e catodo
I due terminali del LED possono essere facilmente identificati:
- **Anodo**: Terminale più lungo, collegato al polo positivo della batteria.
- **Catodo**: Terminale più corto, collegato al polo negativo.
Quando il LED è connesso correttamente, si accende e produce luce. Se i terminali sono invertiti, il dispositivo non condurrà corrente e rimarrà spento.
#### Realizzazione di un circuito con LED, resistore e potenziometro
##### Circuito base
Il circuito da realizzare include:
1. **LED**: Fonte di emissione luminosa.
2. **Resistore**: Limita la corrente massima attraverso il LED per evitarne il danneggiamento.
3. **Potenziometro**: Permette di variare la resistenza del circuito, modulando così la corrente che attraversa il LED e, di conseguenza, l'intensità luminosa emessa.
##### Funzionamento del potenziometro
Un potenziometro è un resistore a resistenza variabile. Ruotando la levetta del potenziometro, si può:
- **Aumentare la resistenza**: Riducendo la corrente che attraversa il LED, diminuisce la luce emessa.
- **Diminuire la resistenza**: Incrementando la corrente, aumenta l’intensità luminosa.
#### Accoppiamento con un fotoresistore
##### Cosa sono i fotoresistori
I **fotoresistori** (o **LDR**, **Light Dependent Resistor**) sono sensori di luce la cui resistenza varia in funzione dell’intensità luminosa ricevuta. Quando la luce aumenta, la resistenza diminuisce, e viceversa.
##### Esperimento con LED e fotoresistore
L'obiettivo è accoppiare un LED con un fotoresistore per studiare come la luce emessa dal LED influenzi la resistenza dell’LDR.
- **Setup**:
    - Posizionare il LED vicino al fotoresistore.
    - Utilizzare il potenziometro per variare la luminosità del LED e osservare le variazioni di resistenza nel fotoresistore.
##### Considerazioni ambientali nell'esperimento
Per ottenere risultati accurati, è necessario minimizzare l'influenza della luce ambientale. Questo può essere fatto:
- **Operando al buio**: Ridurre al minimo le fonti di luce esterne.
- **Utilizzando una scatola schermante**: Posizionare il LED e il fotoresistore in un contenitore chiuso per isolare il sistema.
L'obiettivo è far sì che la resistenza del fotoresistore dipenda esclusivamente dalla luce emessa dal LED.
#### Dimostrazione pratica: circuito con LED, potenziometro e fotoresistore
##### Introduzione: potenziometro e la resistenza variabile
Il potenziometro è un dispositivo che permette di variare la resistenza tra i suoi terminali. In questa dimostrazione, è stato utilizzato un potenziometro con una resistenza regolabile tra 0 e 100 $k \Omega$. La regolazione avviene ruotando una levetta, la cui posizione determina il valore di resistenza attuale. Per iniziare, è stata misurata la resistenza del potenziometro usando un multimetro, confermando che la levetta era impostata al valore massimo, vicino a $100k\Omega$
##### Connessione del circuito: LED e potenziometro
Il circuito è stato configurato collegando in serie:
1. **Un LED** (diodo ad emissione luminosa).
2. **Un potenziometro** per regolare la corrente.
3. **Una batteria** come sorgente di tensione.
La polarità del LED è stata rispettata, collegando:
- L’**anodo** (terminale più lungo) al polo positivo della batteria.
- Il **catodo** al lato opposto del circuito.
##### Comportamento del LED in funzione della resistenza
###### Inizializzazione
Con la resistenza del potenziometro impostata al massimo ($100k\Omega$)
- La corrente nel circuito è minima, in quanto inversamente proporzionale alla resistenza ($I = \frac V R$)
- Il LED è spento, poiché la corrente non è sufficiente a superare la tensione di soglia.
###### Variazione della resistenza
Ruotando la levetta del potenziometro in senso antiorario, la resistenza diminuisce, consentendo il passaggio di una corrente maggiore:
- **Tensione di soglia**: Superato il valore minimo necessario, il LED si accende.
- **Incremento della corrente**: Riducendo ulteriormente la resistenza, aumenta l’intensità della luce emessa dal LED.
Osservazioni:
- La luminosità del LED cresce progressivamente con l’aumento della corrente.
- Una volta raggiunta la resistenza minima, il potenziometro non può aumentare ulteriormente la corrente; in quel caso, un'alimentazione a tensione variabile potrebbe permettere un’ulteriore intensificazione.
##### Importanza della polarità del LED
Invertendo i collegamenti del LED (catodo al polo positivo della batteria), il diodo non si accende:
- Il LED conduce corrente solo se polarizzato direttamente.
- Questo dimostra l’importanza di connettere correttamente i terminali del LED
##### Accoppiamento con un fotoresistore
###### Introduzione al fotoresistore
Il **fotoresistore** o **LDR** (Light Dependent Resistor) è un dispositivo la cui resistenza varia in funzione della luce che lo colpisce:
- **Maggiore luce**: Resistenza più bassa.
- **Minore luce**: Resistenza più alta.
###### Configurazione dell'esperimento
Il fotoresistore è stato posizionato vicino al LED per studiare come la luce emessa influenzi la sua resistenza:
1. **Accensione del LED**: Variando l’intensità luminosa tramite il potenziometro.
2. **Misurazione della resistenza**: Utilizzando un multimetro per rilevare i cambiamenti nella resistenza del fotoresistore in risposta alla luce.
###### Necessità di minimizzare la luce ambientale
Per isolare l’effetto della luce del LED, è stato suggerito di condurre l’esperimento in condizioni di oscurità o utilizzando una scatola schermante. In questo modo, le variazioni di resistenza del fotoresistore dipenderanno esclusivamente dalla luce emessa dal LED.
#### Influenza della luce ambientale
La resistenza di un **fotoresistore** (Light Dependent Resistor) varia in base alla luce che incide sulla sua superficie. Per ottenere misurazioni precise, è necessario ridurre al minimo l’effetto della luce ambientale, poiché quest’ultima potrebbe interferire con i risultati. Un fotoresistore presenta una curva caratteristica:
- **Al buio**: La resistenza è molto elevata.
- **Con luce intensa**: La resistenza diminuisce progressivamente, seguendo una relazione quasi lineare.
#### Misurazione della resistenza del fotoresistore
##### Procedura iniziale
Per misurare la resistenza del fotoresistore:
1. Sono stati utilizzati due fili per collegarlo al multimetro.
2. In condizioni di luce ambientale, il fotoresistore ha mostrato una resistenza iniziale di circa $13k\Omega$
##### Test al buio
Spegnendo la luce, la resistenza è aumentata a circa $1M\Omega$ ($10^6\Omega$), dimostrando una chiara relazione fra la riduzione della luce e incremento della resistenza
#### Influenza del LED sul fotoresistore
Un LED è stato posizionato vicino al fotoresistore per osservare come la sua luce influenzasse la resistenza del sensore. Man mano che il LED veniva acceso e la sua intensità luminosa aumentava:
- La resistenza del fotoresistore diminuiva gradualmente.
- Valori registrati:
    - Con il LED spento: $700k\Omega$ (quasi al buio)
    - Con il LED acceso: $35k\Omega$
##### Limitazioni dell'esperimento
La luce emessa dal LED si disperde in tutte le direzioni, rendendo difficile concentrare tutta l’emissione sul fotoresistore. Inoltre, la presenza di luce ambientale ha parzialmente influenzato i risultati.
#### Osservazioni interessanti
1. **Interazione con la Mano**  
	Posizionando una mano sopra il fotoresistore, la luce del LED veniva riflessa verso il sensore, riducendo ulteriormente la resistenza. Questo effetto è stato osservato:
	- Resistenza con mano: $40k\Omega$
	- Resistenza senza la mano: $48k\Omega$
2. **Variazioni ambientali**: 
   Anche in condizioni di laboratorio non completamente buie, il fotoresistore ha mostrato un comportamento coerente con il principio di base, evidenziando la sua sensibilità alle variazioni di luce.
#### Configurazione ottimale e limitazioni del circuito
Un esperimento ideale avrebbe richiesto un circuito inserito in una scatola chiusa per isolare il fotoresistore dalla luce ambientale, lasciando esposti solo i cavi necessari. Questo setup avrebbe ridotto le interferenze esterne e migliorato la precisione delle misurazioni. Inoltre, il circuito completo avrebbe previsto l'inserimento del fotoresistore in un **partitore di tensione**, permettendo di misurare non solo la resistenza ma anche una tensione proporzionale alla luce incidente.
##### Applicazione pratica: saturimetro
Un'applicazione tipica di questo approccio è il **saturimetro**, dove:
- Il LED illumina un tessuto (ad esempio un dito).
- La luce trasmessa o riflessa viene rilevata da un fotoresistore o fotodiodo.
- La tensione risultante, proporzionale alla quantità di luce rilevata, viene elaborata per calcolare la saturazione di ossigeno nel sangue.
#### Sensibilità del fotoresistore al LED e alla luce ambientale
Durante l’esperimento, è stata osservata una variazione significativa della resistenza del fotoresistore in risposta alla luce:
- **Con luce intensa**: la resistenza è scesa a circa $138\Omega$
- **Al buio**: la resistenza è aumentata fino a $1M \Omega$
Questa variazione, da valori prossimi a un circuito aperto (alta resistenza) a valori vicini a un cortocircuito (bassa resistenza), evidenzia l'elevata sensibilità del fotoresistore.
##### Effetto della luce ambientale e della mano
Quando una mano veniva posizionata sopra il LED, riflettendo maggiormente la luce verso il fotoresistore, si registrava una riduzione della resistenza fino a $40k\Omega$, dimostrando come piccole variazioni dell'intensità luminosa possano influenzare significativamente le misurazioni.
#### Matrici di LED nei display
##### Display a sette segmenti
Un’applicazione semplice ma diffusa dei LED è il **display a sette segmenti**, dove ogni segmento del numero visualizzato è controllato da un singolo LED. Questo tipo di display è comune in dispositivi come calcolatrici e orologi digitali.
#### Display a LED moderni
I moderni schermi piatti a LED utilizzano una **matrice rettangolare di LED**:
- **Display monocromatici**: Ogni pixel è costituito da un singolo LED di un colore specifico.
- **Display a colori**: Ogni pixel è formato da tre LED (rosso, verde, blu - **RGB**) che, combinando le loro intensità luminose, producono una vasta gamma di colori.
##### Tecnologia RGB
I **LED RGB** contengono tre elementi (rosso, verde e blu) in un unico dispositivo. La variazione della tensione applicata ai singoli elementi permette di controllare l’intensità luminosa di ciascun colore, creando tonalità personalizzate. Questi LED hanno più terminali per gestire separatamente ciascun colore.
### Utilizzo dei LED: comunicazione illumino-tecnica e applicazioni pratiche
#### LED Multicolori: triade RGB
Quando si parla di LED multicolori, si fa riferimento a una combinazione di tre LED, chiamata **triade RGB**:
- **R**: Rosso
- **G**: Verde
- **B**: Blu
Questi LED sono gestiti separatamente e, variando l'intensità luminosa di ciascuno, è possibile generare una vasta gamma di colori. Non è possibile, con un singolo LED, ottenere diversi colori variando solo il segnale elettrico; per cambiare colore è necessario utilizzare materiali semiconduttori specifici per ciascun colore. Pertanto, ogni LED della triade è costruito con materiali diversi per emettere lunghezze d’onda specifiche.
#### Comunicazione a corto raggio con LED
##### Funzionamento della trasmissione ottica
I LED trovano largo impiego nella **comunicazione wireless a corto raggio**, dove la trasmissione delle informazioni avviene attraverso la luce. Il principio è semplice:
1. **Trasmissione**: Un LED alimentato da una corrente variabile emette luce con intensità modulata.
2. **Ricezione**: Un fotosensore (come un fotodiodo) rileva la luce emessa e la converte in un segnale elettrico proporzionale all’intensità luminosa.
Questo sistema permette di trasmettere informazioni senza cavi, utilizzando la luce come vettore di segnale.
##### Limiti della comunicazione a corto raggio
- **Portata limitata**: La potenza luminosa emessa dai LED non è sufficiente per coprire lunghe distanze.
- **Esempi pratici**: Applicazioni come telecomandi a infrarossi utilizzano questo principio per comunicare con dispositivi come TV e sistemi audio.
#### Esempio: telecomandoa LED infrarossi
Nel telecomando:
- Un **LED a infrarossi** emette luce non visibile, modulata in base al pulsante premuto.
- Il dispositivo ricevente, solitamente integrato nel televisore, rileva la luce infrarossa e la converte in un segnale elettrico.
- Questo segnale viene elaborato per eseguire l'azione richiesta, come accendere o spegnere il dispositivo.
La scelta dell'infrarosso è strategica perché questa lunghezza d’onda non è percepibile dall’occhio umano, evitando disturbi visivi.
#### Applicazione dei LED nell'illumino-tecnica
##### L'illumino-tecnica
L'**illumino-tecnica** è la disciplina che si occupa di progettare soluzioni per illuminare ambienti residenziali, industriali, stradali e automotive. I LED sono sempre più utilizzati in questo campo grazie alla loro efficienza e versatilità.
##### Vantaggi dell'illuminazione a LED
- **Efficienza energetica**: I LED consumano meno energia rispetto alle lampadine a incandescenza o fluorescenti.
- **Durata**: Hanno una vita utile significativamente più lunga.
- **Flessibilità**: Possono essere progettati per emettere luce in diverse tonalità e intensità.
##### Ambiti di applicazione
- **Ambienti domestici**: Lampadine LED per l'illuminazione delle abitazioni.
- **Ambienti industriali**: Sistemi di illuminazione LED per magazzini e stabilimenti.
- **Strade e infrastrutture pubbliche**: Illuminazione stradale a LED, ormai largamente diffusa.
- **Automotive**: Fari e luci interne delle automobili.
- **Design e architettura**: Illuminazione decorativa e ambientale.
#### Vantaggi e applicazione dei LED: efficienza, durata e controllo
##### Efficienza energetica dei LED
I LED si distinguono per la loro **efficienza energetica**:
- A parità di intensità luminosa emessa, dissipano meno potenza elettrica rispetto alle lampadine tradizionali.
- Questo si traduce in un **minore consumo energetico**, con evidenti benefici sia economici che ambientali, soprattutto in ambiti come l'illuminazione domestica e pubblica.
##### Affidabilità e durata
Un altro grande vantaggio dei LED è la loro **durata**:
- Hanno un ciclo di vita molto più lungo rispetto alle lampadine a incandescenza o fluorescenti.
- Le lampadine tradizionali tendono a bruciarsi frequentemente, richiedendo sostituzioni costanti.
- I LED, invece, riducono drasticamente questa frequenza, rendendo gli interventi di manutenzione molto meno necessari.
**Costi Iniziali vs Risparmio a Lungo Termine**
- **Costo iniziale**: I LED richiedono un investimento iniziale maggiore.
- **Risparmio nel tempo**: La loro maggiore durata e il basso consumo energetico li rendono economicamente vantaggiosi sul lungo periodo.
Un esempio pratico è rappresentato dalla sostituzione dei punti luce all'interno di un’università. Nonostante l’investimento iniziale elevato (nell'ordine di milioni di euro), il risparmio energetico sta giustificando pienamente l’intervento.
##### Controllo flessibile dell'illuminazione
I LED consentono un **controllo molto preciso** della luce:
- Possono essere accesi, spenti o regolati singolarmente, anche da remoto.
- Questa caratteristica è ideale per sistemi di illuminazione intelligente, che permettono di ottimizzare il consumo e personalizzare l’illuminazione a seconda delle necessità.
Per implementare questo tipo di controllo, oltre alla sostituzione delle lampade, è stato necessario **ricablare gli edifici**, predisponendo sistemi di gestione centralizzati.
## Tecnologia a cristalli liquidi (LCD)
### Principio di funzionamento
I **display a cristalli liquidi (LCD)** si basano su una struttura composta da:
1. **Due fogli di vetro polarizzato**.
2. **Uno strato di cristalli liquidi** tra i fogli.
Quando si applica un campo elettrico tra i due vetri:
- La polarizzazione del liquido cambia in specifiche regioni.
- Questo permette di rendere alcune aree del display più luminose o opache, consentendo di rappresentare caratteri o immagini.
### Utilizzo degli LCD
I display a cristalli liquidi sono stati a lungo una tecnologia dominante in dispositivi come orologi, calcolatrici e piccoli schermi. Tuttavia, i **display a LED** stanno progressivamente sostituendo gli LCD grazie a:
- **Maggiore luminosità**.
- **Efficienza superiore**.
- **Migliore qualità dell'immagine**.
I LED stanno rivoluzionando il mondo dell'illuminazione e dei display grazie alla loro efficienza, affidabilità e flessibilità. In applicazioni che vanno dall'illuminazione stradale ai moderni schermi televisivi, i LED si affermano come la scelta preferita, segnando il passo rispetto a tecnologie più tradizionali come le lampadine a incandescenza o i display LCD.
### Confronto fra display LCD e LED: efficienza, qualità ed applicazioni
#### Differenze di risoluzione e costo
I display **a LED** offrono una **risoluzione dell'immagine nettamente superiore** rispetto a quelli **a LCD**, ma presentano costi iniziali più elevati. Tuttavia, grazie alla loro qualità superiore, i LED stanno progressivamente sostituendo i display LCD in molte applicazioni, soprattutto nel settore televisivo.
#### Vantaggi dei display LCD
Gli LCD presentano ancora vantaggi in applicazioni **low-power** grazie alla loro capacità di:
- **Sfruttare la luce ambientale**: Riducendo il consumo energetico necessario per visualizzare immagini.
- **Costo ridotto**: Sono più economici rispetto ai display a LED, rendendoli ideali per dispositivi a basso budget.
**Limitazioni**
- **Dipendenza dalla luce ambientale**: In assenza di luce naturale, i display LCD perdono brillantezza e diventano meno efficienti.
- **Retroilluminazione**: Per ovviare a questo problema, si utilizzano versioni retroilluminate che combinano LCD e LED, aumentando però i costi e riducendo uno dei principali vantaggi dei display LCD.
## Evoluzione dei costi dei display a LED
Nei primi anni di introduzione, i display a LED avevano costi significativamente più elevati rispetto agli LCD. Tuttavia, la diffusione su larga scala e i progressi nella produzione hanno ridotto questa differenza. Oggi, i display a LED sono più accessibili, rendendoli una scelta popolare per applicazioni che richiedono immagini di alta qualità.
### La tecnologia dei LED: varianti ed efficienza
I LED non sono tutti uguali; esistono diverse varianti realizzate con materiali differenti. Una categoria interessante sono i **LED organici (OLED)**, che non richiedono semiconduttori tradizionali. Il tipo di materiale utilizzato influenza:
- **Costo**: Materiali più avanzati tendono a essere più costosi.
- **Efficienza di conversione**: La capacità di convertire energia elettrica in luce varia tra il **5%** e il **30%**, con maggiore efficienza che corrisponde a una migliore qualità dell’immagine.
#### Definizione di efficienza di conversione nei LED
L'efficienza di un LED è data dal rapporto fra: $$\eta = \frac{P_{ottica}}{P_{elettrica}}$$Dove:
- $P_{ottica}$: potenza luminosa emessa
- $P_{elettrica}$: potenza elettrica assorbita
Tipicamente, l’efficienza dei LED è compresa tra il **10%** e il **20%**, inferiore ad altri dispositivi come gli attuatori termici, che raggiungono quasi il 100%.
#### Applicazioni e scelte tecnologiche
La scelta della tecnologia LED dipende dal tipo di applicazione:
- **Alta qualità dell'immagine**: Richiede LED ad alta efficienza, ideali per display multimediali, cinema e televisori di fascia alta.
- **Bassa qualità richiesta**: LED a bassa efficienza possono essere usati in applicazioni meno esigenti, come pannelli informativi o dispositivi didattici.
##### Esempi pratici
- **Display Multimediali Interattivi**: Sempre più diffusi nelle scuole e nei centri didattici.
- **Cinema e Proiezione**: Utilizzano sistemi avanzati per immagini di grande formato.
- **Telecomandi e Comunicazioni Wireless a Corto Raggio**: Impiegano LED come trasmettitori e fotosensori come ricevitori, come nei telecomandi a infrarossi.
I LED rappresentano una tecnologia versatile e in continua evoluzione, con applicazioni che spaziano dalla comunicazione wireless a corto raggio all’illuminazione e ai display di alta qualità. Sebbene inizialmente costosi, la riduzione dei prezzi e l'aumento dell'efficienza hanno reso i LED una soluzione preferita per un'ampia gamma di utilizzi. La loro combinazione di efficienza, flessibilità e qualità li rende fondamentali per il futuro della tecnologia visiva ed elettronica.
## Tecnologia della fibra ottica: struttura, principi ed applicazioni
### Comunicazioni wireless a corto e lungo raggio
Nei sistemi di comunicazione ottica, come il telecomando e il televisore, si utilizzano **LED a infrarossi** e **fotosensori a infrarossi** per trasmettere e ricevere segnali luminosi. Questo tipo di comunicazione è limitato al **corto raggio** perché i LED emettono luce di bassa potenza, insufficiente per raggiungere lunghe distanze.
Per le **comunicazioni a lungo raggio**, come quelle intercontinentali, entra in gioco la **fibra ottica**, che consente di trasportare segnali luminosi su distanze di centinaia o migliaia di chilometri, mantenendo l'integrità dell’informazione.
### Struttura della fibra ottica
La fibra ottica è un cavo cilindrico composto da due materiali distinti:
1. **Core** (nucleo): La parte centrale, responsabile del trasporto della luce.
2. **Cladding** (rivestimento): Il materiale che circonda il core.
Questi due strati sono realizzati con materiali otticamente differenti, come polimeri o vetro, scelti per avere indici di rifrazione diversi.
#### Indice di rifrazione
L'indice di rifrazione $n$ misura la velocità della luce in un materiale rispetto a quella del vuoto: 
- $n = 1$: la luce si propaga alla velocità massima (nel vuoto o nell'aria)
- $n > 1$: la luce rallenta all'interno di un materiale più denso. 
Nel caso della fibra ottica:
- Il **core** ha un indice di rifrazione più alto.
- Il **cladding** ha un indice di rifrazione più basso.
### Principio di funzionamento: riflessione interna totale
Quando un raggio luminoso entra nel core con un’angolazione appropriata:
1. La luce colpisce l'interfaccia core-cladding.
2. Si verifica un fenomeno di **riflessione interna totale**: la luce non esce dal core ma viene riflessa completamente all'interno.
Questo processo consente al segnale luminoso di propagarsi lungo la fibra con un movimento a zig-zag, mantenendo l’informazione luminosa confinata all’interno del core senza dispersioni esterne.
### Perdita di intensità e amplificatori ottici
Sebbene la fibra ottica sia altamente efficiente, esistono fenomeni che riducono l'intensità luminosa durante la propagazione:
- **Assorbimento**: Tutti i materiali reali assorbono una parte della luce, riducendo la potenza del segnale.
- **Fenomeni di dispersione**: Possono alterare la forma del segnale.
Per compensare queste perdite, vengono installati **amplificatori ottici** a intervalli regolari (decine o centinaia di chilometri) lungo il percorso della fibra. Questi dispositivi ripristinano l’intensità della luce, garantendo che il segnale mantenga la qualità necessaria per comunicazioni a lungo raggio.
### Applicazioni della fibra ottica
La fibra ottica trova applicazione in numerosi ambiti:
1. **Comunicazioni intercontinentali**: Trasporto di dati su migliaia di chilometri.
2. **Reti locali**: Connessioni all'interno di edifici, laboratori e data center.
3. **Telecomunicazioni**: Fornire connessioni internet ad alta velocità.
4. **Medicina**: Utilizzo in endoscopia e strumenti di imaging avanzato.
La fibra ottica rappresenta un pilastro fondamentale nelle moderne tecnologie di comunicazione, combinando l’efficienza della luce con la versatilità dell’elettronica. Grazie alla sua capacità di trasmettere informazioni su grandi distanze con perdite minime, ha rivoluzionato il modo in cui il mondo comunica, offrendo soluzioni rapide, affidabili e scalabili.
### Comunicazione in Fibra Ottica: funzionamento, componenti e lungo raggio
#### Amplificazione del segnale nella fibra ottica
Le comunicazioni in fibra ottica richiedono la propagazione della luce su grandi distanze. Durante il percorso, l’intensità luminosa diminuisce a causa delle perdite per assorbimento nel core. Per mantenere l’efficienza, si utilizzano **blocchi di amplificazione ottica** posizionati a intervalli regolari.
- **Blocco di amplificazione**: Ripristina l’intensità della luce ogni determinato numero di metri.
- **Incremento degli amplificatori**: Più lunga è la distanza, maggiore è il numero di amplificatori necessari.
Un’interruzione nel core della fibra, come un danno fisico, impedisce la continuità del segnale luminoso, rendendo il cavo inutilizzabile.
#### Componenti e flusso della comunicazione in Fibra Ottica
Il funzionamento della fibra ottica si basa su tre componenti principali:
1. **Sorgente luminosa**: Genera il segnale luminoso, tipicamente un **laser** o un **LED** (per brevi distanze).
2. **Fibra ottica**: Trasporta la luce confinata nel core attraverso il fenomeno della riflessione interna totale.
3. **Fotosensore**: Raccoglie il segnale luminoso in uscita e lo converte in segnale elettrico.
Questo sistema è utilizzato in molteplici contesti, dalle connessioni internet domestiche alle comunicazioni intercontinentali:
- **Segnale domestico**: La fibra ottica trasmette il segnale fino a un dispositivo ricevente nella casa, che converte la luce in un segnale elettrico elaborato dal mode.
#### Differenze fra LED e laser nella fibra ottica
Le comunicazioni ottiche a lungo raggio richiedono sorgenti luminose più potenti. Sebbene i LED siano comuni per le brevi distanze, nei sistemi a lunga distanza si utilizzano i **diodi laser**, che offrono:
- **Maggiore intensità luminosa**: Fondamentale per coprire grandi distanze senza perdere il segnale.
- **Radiazione collimata**: Il fascio di luce emesso dal laser è altamente concentrato e confinato in uno spot preciso, ideale per trasmettere dati con alta efficienza.
### Laser: funzionamento e caratteristiche
#### Significato dell'acronimo "LASER"
**LASER** significa:  
_Light Amplification by Stimulated Emission of Radiation_  
Tradotto, indica un dispositivo che amplifica la luce attraverso il fenomeno dell’emissione stimolata.
#### Processo di amplificazione
Il laser amplifica la luce generando fotoni in cascata:
1. **Emissione iniziale**: Un fotone stimola il mezzo laserante, che emette un secondo fotone identico al primo.
2. **Cascata**: Ogni fotone stimola l’emissione di nuovi fotoni, raddoppiando il numero in ogni passaggio $(1,2,4,8,\dots)$ 
3. **Alta intensità**: Questo meccanismo produce una luce estremamente intensa e concentrata.
#### Radiazione collimata
La luce prodotta dal laser è **collimata**, ovvero altamente direzionale, confinata in uno spot preciso:
- **Forma cilindrica**: I laser sono progettati per emettere luce da un’unica faccia del cilindro, garantendo una propagazione controllata e uniforme.
#### Applicazioni dei laser nelle comunicazioni ottiche
Nei sistemi ottici a lungo raggio, il laser svolge un ruolo cruciale:
1. **Trasmissione**: Genera il segnale luminoso, che viene trasmesso lungo la fibra ottica.
2. **Fibra ottica**: Trasporta il segnale confinato nel core, minimizzando le dispersioni.
3. **Ricezione**: Un fotosensore, come un fotodiodo, converte il segnale luminoso in un segnale elettrico.
#### Fibra ottica vs. Cavo in rame: efficienza e costo
##### Il passato: cavo in rame
Prima dell’avvento della fibra ottica, il **cavo in rame** era lo standard per la trasmissione di dati. Tuttavia, la fibra ottica ha gradualmente sostituito il rame grazie ai suoi numerosi vantaggi:
- **Efficienza**: La fibra ottica garantisce comunicazioni più veloci e stabili.
- **Lunghe distanze**: Meno perdite di segnale rispetto al rame.
- **Capacità superiore**: La fibra ottica può trasportare un volume di dati significativamente maggiore.
##### Lo svantaggio della fibra ottica: il costo
L’unico svantaggio della fibra ottica rispetto al rame è il **costo iniziale più elevato**, che può renderla meno accessibile per progetti con budget ridotti. Tuttavia:
- La diffusione della fibra ottica su larga scala ha portato a una significativa riduzione dei costi, seguendo le dinamiche di mercato di **domanda e offerta**.
- Oggi, il cavo in rame è quasi completamente sostituito dalla fibra ottica, utilizzato solo in casi molto specifici.
# Attuatori di forza, spostamento e movimento
## Definizione e correlazione
Gli attuatori che producono **forza**, **spostamento** o **movimento** sono spesso correlati tra loro, poiché un singolo dispositivo può svolgere tutte e tre le funzioni in base al contesto di utilizzo.
Un esempio tipico è il **motore a corrente continua (DC) con magneti permanenti**, il più comune tra questi dispositivi.
## Funzionamento del motore DC
- **Attuatore di Forza**:
    - Quando il movimento del motore è contrastato da un oggetto fisico, il motore genera una forza per superare la resistenza dell’oggetto.
    - Ad esempio, il motore applica una forza per spingere o muovere un peso che si oppone al suo movimento.
- **Attuatore di Spostamento**:
    - Se il motore è collegato a una molla, può produrre uno **spostamento** comprimendo o estendendo la molla.
    - Lo spostamento è proporzionale alla **corrente** che alimenta il motore, rendendolo controllabile in modo preciso.
- **Attuatore di Movimento**:
    - In assenza di resistenze esterne significative, il motore genera un movimento continuo, utile per molte applicazioni industriali e domestiche
## Dispositivi nella classe degli attuatori di movimento
### Solenoidi
I **solenoidi** sono dispositivi elettromeccanici che generano movimento lineare. Funzionano creando un campo magnetico quando vengono attraversati da corrente, attraendo o respingendo un nucleo metallico interno.
### Motori
I **motori a corrente continua (DC)** sono utilizzati per generare movimento rotatorio o lineare, adattandosi a una vasta gamma di applicazioni:
- **Industriali**: Robotica, nastri trasportatori.
- **Domestiche**: Elettrodomestici, giocattoli.
# Applicazioni dei Laser in ambito medico: esempi e considerazioni
## Introduzione: laser e medicina
I **laser** sono dispositivi sempre più utilizzati in ambito medico grazie alla loro capacità di eseguire trattamenti precisi e mirati. Questi dispositivi permettono di intervenire su specifiche aree del corpo minimizzando i danni ai tessuti circostanti. La versatilità dei laser li rende applicabili in molte discipline mediche, dalla dermatologia all’odontoiatria, dall’oncologia all’oculistica.
## Dermatologia: trattamento del neurofibroma
Una delle applicazioni dei laser è il trattamento del **neurofibroma**, una malattia dermatologica. In questo caso si utilizza un diodo laser che emette a una lunghezza d’onda di **975 nanometri**, nello spettro dell’infrarosso, con una potenza di **10 watt**.
- **Vantaggi**: La potenza relativamente bassa garantisce interventi selettivi, evitando danni ai tessuti sani.
- **Risultati**: Dopo alcune settimane di terapia, i pazienti mostrano miglioramenti significativi, con una riduzione delle lesioni.
## Odontoiatria: miglioramento estetico delle gengive
Un'altra applicazione riguarda il trattamento della **pigmentazione melaninica gengivale**. Questa procedura estetica utilizza laser per:
- Ridurre l’aspetto scuro e iperpigmentato delle gengive.
- Uniformare il colore gengivale, rendendolo più chiaro e naturale.
### Confronto fra tecnologie laser
In odontoiatria, si confrontano spesso diverse tecnologie laser:
- **Diodo laser**: Efficace per trattamenti meno invasivi.
- **Laser allo stato solido (Nd)**: Utilizzato per interventi più complessi, con vantaggi in termini di precisione.
I parametri considerati per scegliere la tecnologia includono:
- **Tempo di recupero**: Minore è il tempo necessario, migliore sarà il trattamento.
- **Effetti avversi**: Devono essere ridotti al minimo.
- **Efficacia del trattamento**: Quanto è risolutivo il laser per il problema specifico.
- **Durata del trattamento**: Tecnologie più avanzate possono ridurre i tempi richiesti.
## Effetto fotoacustico: una nuova frontiera
Il **fotoacustico** è un fenomeno interessante su cui si basa parte delle applicazioni mediche del laser. Questo effetto consente di utilizzare la luce laser per:
- Stimolare il tessuto bersaglio.
- Indurre una risposta che combina effetti termici e meccanici per trattamenti avanzati.
## Oncologia: trattamento dei tumori
In oncologia, il laser è utilizzato per:
1. **Rimuovere tessuti tumorali**: Un fotosensibilizzatore, attivato dalla luce laser, colpisce selettivamente la zona affetta.
2. **Interventi minimamente invasivi**: Permette di trattare aree specifiche riducendo il danno ai tessuti sani.
## Oculistica: correzione dei difetti visivi e trattamento del glaucoma
Nell’ambito oculistico, i laser sono usati per:
- **Correzione della miopia** e di altri difetti visivi, attraverso interventi come il LASIK.
- **Trattamento del glaucoma**: Una patologia che provoca un aumento della pressione intraoculare, trattata con laser per migliorare il deflusso del liquido oculare.
## Crescita del mercato dei laser medici
L’utilizzo dei laser in medicina è in costante crescita, con previsioni che indicano un’ulteriore espansione del mercato entro il **2030**, soprattutto negli Stati Uniti. Questo trend è guidato dalla crescente domanda di tecnologie minimamente invasive e altamente efficaci.
## Optoelettronica in medicina: storia, tecnologie e applicazioni
### Introduzione all'optoelettronica
L’**optoelettronica** è una branca dell’elettronica che utilizza dispositivi per generare, manipolare e rilevare la luce. Tra i dispositivi optoelettronici più noti troviamo:
- **Laser**
- **Fotodiodi**
- **LED**
Questa disciplina combina elettronica e ottica, trovando largo impiego in campo medico per trattamenti e diagnostica.
### Evoluzione storica
#### Prime applicazioni
- **Inizio del XX secolo**: I dispositivi optoelettronici erano utilizzati principalmente per trattare malattie della pelle in ambito dermatologico.
- **Anni ’50**: L’introduzione delle **fibre ottiche** ha rivoluzionato le indagini endoscopiche, consentendo analisi interne del corpo umano (es. esofago, laringe).
- **Anni ’60**: I **laser** hanno iniziato a essere utilizzati in chirurgia oculare ed estetica.
#### Tecnologie moderne
Più recentemente, i **diodi laser** hanno ampliato le loro applicazioni:
- **Chirurgia**
- **Dermatologia**
- **Otorinolaringoiatria**
Questa tecnologia si distingue per:
- Compattezza
- Efficienza energetica
- Versatilità
- Selettività nell’azione
### Confronto fra tecnologie laser
#### Diodo Laser vs Laser tradizionale (Nd)
Uno degli studi principali ha confrontato il **diodo laser** con il laser **Nd (laser allo stato solido)**.  
#### Vantaggi del diodo laser:
- **Compattezza**: Facilmente trasportabile, ideale per interventi in diverse sedi.
- **Minori costi**: Economico rispetto al laser tradizionale.
- **Gamma di lunghezze d’onda più ampia**: Consente una maggiore varietà di applicazioni mediche.
- **Minore consumo di energia**: Più sostenibile ed efficiente.
- **Durata del trattamento ridotta**: Accelera i tempi di intervento e recupero.
- **Minimizzazione del dolore**: Meno disagi durante e dopo il trattamento.
#### Imaging fotoacustico: caso di studio
Il lavoro di tesi si è concentrato sull’**imaging fotoacustico (PAI)**, una tecnica diagnostica non invasiva che ricostruisce immagini dei tessuti biologici senza danneggiarli.
##### Funzionamento della tecnica
- **Impulso laser**: Un laser invia un impulso che irradia i tessuti biologici.
- **Assorbimento dell’energia**: I tessuti assorbono l’energia luminosa, causando una lieve espansione termica.
- **Emissione di onde acustiche**: Questa espansione genera onde acustiche rilevate da sensori specifici.
- **Elaborazione dell’immagine**: Le onde acustiche vengono trasformate in immagini dettagliate dei tessuti.
##### Vantaggi 
- **Non invasivo**: A differenza dei raggi X, non richiede esposizione a radiazioni ionizzanti.
- **Elevata risoluzione**: Fornisce immagini ad alta definizione.
- **Applicazioni versatili**: Utilizzabile per diverse diagnosi, incluse patologie vascolari e oncologiche.
### Implicazioni in medicina
I laser e i dispositivi optoelettronici hanno rivoluzionato il settore medico, migliorando sia i trattamenti che le tecniche diagnostiche. Con tecnologie sempre più avanzate, come i diodi laser e l’imaging fotoacustico, si stanno ampliando le possibilità per interventi più sicuri, rapidi ed efficaci.
### Tecnica fotoacustica e applicazioni dei laser in medicina
#### Imaging fotoacustico
L’**imaging fotoacustico** è una tecnica diagnostica non invasiva che consente di rappresentare i tessuti biologici in immagini bidimensionali o tridimensionali. Questa metodologia combina l’utilizzo della luce (laser) e delle onde acustiche (ultrasuoni), fornendo una visione dettagliata della composizione chimica dei tessuti.
#### Funzionamento della tecnica fotoacustica
##### Assorbimento della radiazione laser
- **Invio del laser**: Un impulso laser illumina il tessuto biologico, che può contenere diverse molecole, come:
    - **Ossiemoglobina** (emoglobina con ossigeno)
    - **Desossiemoglobina** (emoglobina senza ossigeno)
    - **Acqua**
    - **Melanina**
- **Assorbimento selettivo**: Ogni molecola assorbe la luce in maniera diversa, a seconda dello spettro di assorbimento specifico.
##### Conversione della luce in calore
- La radiazione luminosa assorbita viene convertita in calore, provocando un **aumento locale della temperatura**.
- Questo riscaldamento causa un’espansione termoelastica nei tessuti, generando vibrazioni.
##### Generazione di ultrasuoni
- L’espansione elastica produce **ultrasuoni**, segnali acustici che si propagano nel tessuto.
- L’intensità degli ultrasuoni varia in base alla composizione chimica del tessuto e alla quantità di energia assorbita.
##### Rilevamento e ricostruzione dell'immagine
- **Ricezione degli ultrasuoni**: Un trasduttore converte gli ultrasuoni in segnali elettrici.
- **Elaborazione elettronica**: L’unità di elaborazione trasforma i segnali ricevuti in immagini ad alta risoluzione, bidimensionali o tridimensionali.
#### Schema del sistema fotoacustico
Il sistema può essere rappresentato come segue:
1. **Sorgente luminosa**: Un laser invia impulsi luminosi al tessuto biologico.
2. **Fibra ottica**: Guida la luce verso il punto da analizzare.
3. **Trasduttore a ultrasuoni**: Rileva i segnali acustici generati dall’espansione termoelastica.
4. **Unità di elaborazione**: Converte i segnali acustici in immagini diagnostiche.
#### Esempi di applicazioni
##### Rappresentazione di masse tumorali
Il sistema fotoacustico consente di rappresentare in **3D** una massa tumorale, evidenziando dettagli come:
- Zone venose
- Composizione chimica differenziata del tessuto
##### Studi su tessuti animali
Un esempio è lo studio sull’orecchio di un topo:
- L’immagine reale viene confrontata con la ricostruzione fotoacustica, che mostra in modo più netto dettagli come le vene.
##### Trattamento del glaucoma
- Sebbene questa tecnica sia utilizzata principalmente per la diagnostica, si esplorano applicazioni terapeutiche per patologie come il glaucoma.
#### Prospettive future: neurologia e malattie degenerative
Un campo in espansione è l’impiego del laser in **neurologia**, attualmente in fase sperimentale:
- **Obiettivi**: Trattare malattie degenerative come Parkinson e Alzheimer.
- **Potenziale**: Ridurre i sintomi o rallentare la progressione di patologie per cui non esiste ancora una cura definitiva.
### Tecnologie emergenti e applicazioni degli attuatori di forza: solenoidi
#### Innovazioni nella ricerca e nuove applicazioni
La ricerca scientifica è in continua evoluzione, e molte delle applicazioni avanzate che vediamo oggi, come i sistemi di imaging fotoacustico, rappresentano risultati di tesi o progetti sperimentali. Alcuni studenti, ad esempio, stanno studiando l’uso di **fotosensori in ambito medico**, esplorando non solo applicazioni consolidate come il saturimetro, ma anche soluzioni più avanzate ancora in fase di sviluppo.
Per queste ricerche, è essenziale partire da un’approfondita **revisione della letteratura**, che spesso include articoli scientifici fondamentali forniti come base dai supervisori. Questa metodologia permette di approfondire la conoscenza su tecnologie emergenti prima di proporre nuovi sviluppi.
#### Il solenoide: semplice attuatore lineare
##### Struttura del solenoide
Un **solenoide** è un attuatore elettromeccanico molto semplice e versatile. È costituito da:
1. **Bobina elettrica**: Un avvolgimento di filo conduttore attraverso cui scorre una corrente elettrica.
2. **Blocchetto ferromagnetico (Slug)**: Un nucleo metallico, solitamente ferromagnetico, che può muoversi dentro e fuori dalla bobina.
Quando una corrente attraversa la bobina, si genera un campo magnetico che **attira il blocchetto ferromagnetico** verso il centro della bobina.
##### Funzionamento del solenoide
- **Corrente nella bobina**: L’intensità della corrente che attraversa la bobina determina la forza magnetica generata.
- **Movimento del blocchetto**:
    - Aumentando la corrente, il blocchetto viene attratto più fortemente verso il centro della bobina.
    - Riducendo la corrente, l’attrazione diminuisce, e il blocchetto può ritornare nella posizione iniziale, se non vincolato.
- **Output dell’attuatore**: Il movimento del blocchetto può essere:
    - **Libero**: Permette lo scorrimento lungo un asse, spostando un oggetto connesso.
    - **Vincolato**: Contrasto da una molla per creare uno spostamento controllato.
    - **Interruttore**: Può attivare o disattivare un circuito o un dispositivo meccanico.
##### Esempio di applicazione lineare
- **Spostamento lineare**: Immaginate una bobina fissa con un blocchetto (slug) che si trova alla distanza massima dalla bobina in assenza di corrente.
- **Corrente modulata**: Aumentando progressivamente la corrente, il blocchetto viene attratto verso la bobina in modo proporzionale all’intensità della corrente. Questo movimento **lineare** è la caratteristica distintiva dei solenoidi.
#### Controllo analogico del movimento
La posizione dello slug rispetto alla bobina può essere modulata in modo **analogico**, variando l’intensità della corrente che attraversa la bobina. In pratica:
- **Corrente maggiore** → Movimento più vicino alla bobina.
- **Corrente minore** → Movimento più lontano dalla bobina.
Questa capacità di controllo rende i solenoidi ideali per applicazioni in cui è necessario gestire movimenti lineari precisi, come nei meccanismi di attivazione o nei dispositivi di automazione.
I solenoidi rappresentano un esempio di attuatore lineare semplice ma estremamente versatile. Grazie alla loro struttura e al controllo tramite corrente, trovano applicazione in:
- Sistemi di attivazione meccanica.
- Dispositivi elettromeccanici.
- Controlli di precisione per il movimento lineare.
Questa tecnologia, basata su principi elettromagnetici, continua a essere fondamentale in numerosi settori, dimostrando che anche i dispositivi più semplici possono avere un impatto significativo nell’innovazione tecnologica.
### Solenoidi e motori: attuatori versatili per il controllo di movimento e forza
#### Tipologie di solenoidi: lineari, rotazionali e digitali
I solenoidi non si limitano a operare in modo lineare; esistono anche versioni che producono movimenti **rotazionali**, ideali per applicazioni che richiedono spostamenti circolari. Inoltre, è possibile trovare solenoidi **digitali**, caratterizzati da un’uscita **binaria** (stati _on_/_off_).
##### Funzionamento dei solenoidi digitali
Un solenoide digitale funziona modulando lo stato dello **slug** (blocchetto ferromagnetico) tra due posizioni fisse:
1. **Posizione di attrazione**: Quando scorre corrente nella bobina, il blocchetto viene attratto al suo interno fino a raggiungere un fine corsa, ad esempio per attivare un interruttore e accendere un dispositivo.
2. **Posizione di rilascio**: Quando la corrente cessa, una **molla di ritorno** riporta lo slug alla posizione iniziale. Questa molla è essenziale per garantire il ritorno del blocchetto in assenza di forza elettromagnetica.
#### Applicazioni dei solenoidi
I solenoidi sono strumenti versatili e trovano impiego in una vasta gamma di applicazioni:
- **Movimento di oggetti collegati**: Lo spostamento lineare o rotazionale dello slug può essere utilizzato per spostare oggetti connessi.
- **Attivazione di interruttori**: Lo slug può attivare un meccanismo, come un interruttore elettrico, per accendere o spegnere dispositivi.
- **Modulazione di sistemi a valle**: Immaginate un solenoide che sposta una manopola su un dispositivo medico per regolare la sua intensità di funzionamento. Ad esempio, in un apparecchio fisioterapico, lo spostamento dello slug potrebbe controllare l’ampiezza di una funzionalità applicata al paziente.
#### Solenoidi rotazionale
I **solenoidi rotazionali** rappresentano una variante in cui lo spostamento non è lineare, ma **circolare**. Questo tipo di solenoide può essere utilizzato per regolare manopole o altri componenti che richiedono movimenti angolari.
#### Motori: una panoramica
Oltre ai solenoidi, anche i **motori** svolgono un ruolo fondamentale come attuatori di forza, spostamento o movimento. Esistono diverse tipologie di motori, classificate in base al tipo di corrente che li alimenta e al loro funzionamento:
1. **Motori AC (corrente alternata)**: Alimentati da un segnale alternato, come una corrente sinusoidale.
2. **Motori DC (corrente continua)**: Funzionano grazie a una corrente continua, garantendo un movimento fluido e costante.
3. **Motori passo-passo (stepper motors)**: Eseguono movimenti incrementali, operando in modo graduale (_step-by-step_), ideale per controlli di precisione.
##### Motori come interfacce nei sistemi elettronici
Analogamente ai solenoidi, i motori possono essere utilizzati come interfacce tra un sistema elettronico e un macchinario. Ad esempio:
- **Controllo diretto**: Un motore può azionare un macchinario, determinandone il funzionamento.
- **Regolazione di proprietà**: Tramite un motore, è possibile regolare una manopola o un componente mobile per modificare una proprietà specifica di un sistema
#### Anticipazioni dei motori
Si esploreranno in dettaglio le differenze tra queste tre tipologie di motori, analizzandone le applicazioni e le caratteristiche specifiche. Intanto, possiamo già intuire che:
- I **motori AC** sono ideali per applicazioni che richiedono potenza elevata.
- I **motori DC** offrono un controllo preciso e affidabile.
- I **motori passo-passo** trovano largo impiego in dispositivi che necessitano di movimenti incrementali, come nelle stampanti 3D o nei robot.
Questi dispositivi, insieme ai solenoidi, rappresentano un pilastro fondamentale nel mondo degli attuatori, offrendo soluzioni versatili per una vasta gamma di applicazioni tecniche e industriali.
