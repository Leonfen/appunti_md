# Filtri e porte nei circuiti elettronici
I filtri elettronici si basano sul concetto di **porte**, ovvero componenti circuitali con ingressi e uscite ben definite. Per descrivere tali porte, utilizziamo le **caratteristiche di ingresso** e **caratteristiche di uscita**, esaminando le relazioni tra le grandezze in gioco, come tensione e corrente.
Ad esempio, possiamo considerare il rapporto tra:
- **Tensione di ingresso** e **corrente di ingresso**,
- **Tensione di uscita** e **corrente di uscita**.
Questi rapporti definiscono proprietà fondamentali del circuito, come **impedenze di ingresso** e **impedenze di uscita**.
## Amplificazione e attenuazione
Nei circuiti elettronici, è comune incontrare due operazioni principali:
1. **Amplificazione**: Quando un circuito incrementa il valore di una grandezza (es. tensione o corrente) rispetto al valore originale.
2. **Attenuazione**: Quando il circuito riduce il valore di una grandezza.
Un circuito si dice **attivo** se può fornire guadagni superiori a uno, spesso grazie all’uso di dispositivi come transistor alimentati esternamente. Al contrario, un circuito è **passivo** quando non può amplificare la potenza, ma solo modificarla attraverso attenuazione.
## Guadagni e potenza dei circuiti
I circuiti attivi possono raggiungere guadagni di potenza elevati, grazie a una fonte di alimentazione esterna. Al contrario, i circuiti passivi hanno sempre una potenza di uscita inferiore o uguale alla potenza in ingresso.
Ad esempio, in una configurazione a cascata di più elementi, il guadagno complessivo può essere calcolato sommando i guadagni individuali in scala logaritmica. Questo si esprime comunemente in **decibel (dB)**: $$G_{tot} = 10\log_{10}(G_1 \cdot G_2 \cdot \space \dots \space  \cdot G_n)$$oppure, più semplicemente: $$G_{tot} = G_1 + G_2 + \dots + G_n \quad \text{in dB}$$
### Rappresentazione e risposte in frequenza
Quando si analizzano circuiti elettronici, è essenziale considerare le loro **risposte in frequenza**. Questa analisi permette di comprendere come il circuito reagisce ai segnali di diversa frequenza e si esprime attraverso:
1. **Ampiezza**: Indica la variazione del segnale in funzione della frequenza.
2. **Fase**: Determina il ritardo o l'anticipo del segnale rispetto al segnale di ingresso.
La rappresentazione delle risposte in frequenza è fondamentale per identificare le **componenti parassite** di un circuito, come capacità o induttanze indesiderate, che diventano rilevanti a frequenze elevate.
#### Analisi dei segnali
Un segnale sinusoidale può essere descritto matematicamente dalla formula: $$s(t) = A \cdot \sin (\omega t + \phi)$$Dove:
- $A$ è l'ampiezza
- $\omega$ è la frequenza angolare ($\omega = 2 \pi f$)
- $\phi$ la fase
Questa rappresentazione è utile per confrontare due segnali con caratteristiche diverse. Ad esempio, possiamo analizzare:
- Differenze di ampiezza fra i segnali
- Differenze di fase, distinguendo se un segnale è in anticipo ($\phi > 0$) o in ritardo ($\phi < 0$) rispetto l'altro. 
#### Importanza della risposta in frequenza
La **risposta in frequenza** di un circuito ci permette di analizzare i limiti pratici dei componenti, come le **resistenze** e le **capacità parassite**, che introducono modifiche indesiderate al segnale. Questo studio è essenziale per garantire prestazioni ottimali, specialmente in applicazioni ad alta frequenza.
Ad esempio, la rappresentazione logaritmica in decibel facilita il confronto tra i vari livelli di segnale e semplifica l’interpretazione della risposta complessiva del circuito: $$20\cdot \log_{10}\bigg(\frac{V_{out}}{V_{in}}\bigg) \quad \text{(in dB)}$$
## Comportamento di induttori e condensatori nei circuiti
### Induttori e fenomeno dello sfasamento
Gli **induttori** nei circuiti elettrici presentano un comportamento particolare: se una corrente sinusoidale attraversa un induttore, la tensione ai suoi capi sarà anch'essa sinusoidale, ma sfasata in anticipo rispetto alla corrente. Questo significa che: $$v_L(t) = L \frac{di(t)}{dt}$$In un circuito alternato, l'induttore introduce un'induttanza che si esprime come: $$X_L = \omega L$$dove $\omega = 2\pi f$ è la pulsazione. Tale induttanza aumenta anche con la frequenza, causando uno sfasamento positivo fra tensione e corrente. 
### Condensatori e duale degli induttori
Analogamente, i **condensatori** mostrano un comportamento opposto. Quando una corrente sinusoidale attraversa un condensatore, la tensione ai suoi capi è sinusoidale, ma sfasata in ritardo rispetto alla corrente. Questo fenomeno si può descrivere matematicamente come: $$v_C(t) = \frac 1 C \int i(t)dt$$La **reattanza capacitiva** del condensatore è definita come: $$X_C = \frac 1 {\omega C}$$Con l’aumentare della frequenza, la reattanza capacitiva diminuisce, facendo sì che il condensatore si comporti come un cortocircuito a frequenze molto alte.
#### Impedenza nei circuiti in corrente alternata
L’**impedenza** è una grandezza complessa che combina una componente reale (la resistenza) e una componente immaginaria (la reattanza). Si può esprimere come: $$Z = R + jX$$Dove: 
- $R$ è la resistneza
- $X$ è la somma algebrica di $X_L$ (induttanza) e $X_C$ (capacità)
Questa definizione è utile per analizzare il comportamento dei circuiti in funzione della frequenza, comprendendo come le diverse componenti influenzino il segnale.
#### Risposta in frequenza e modulazione
La **risposta in frequenza** di un circuito rappresenta come il guadagno (ampiezza) e la fase del segnale variano al variare della frequenza. È una funzione complessa che si può scrivere come: $$H(j \omega) = |H (j \omega)|e^{j \phi(\omega)}$$Dove: 
- |$H(j \omega)$| rappresenta l'ampiezza
- $\phi(\omega)$ rappresenta la fase
Questa rappresentazione consente di studiare sia i segnali modulati in ampiezza che in fase, rendendo possibile analizzare circuiti complessi e il loro comportamento con segnali reali.
#### Effetti dello sfasamento
Gli **elementi reattivi**, come induttori e condensatori, introducono **sfasamenti** che possono essere positivi (anticipo) o negativi (ritardo). In particolare:
- Gli **induttori** causano uno sfasamento positivo (+90°)
- I **condensatori** causano uno sfasamento negativo (-90°C)
Questo sfasamento è fondamentale per determinare come un circuito reagisce ai segnali in ingresso, sia in termini di modulazione che di filtraggio.
#### Applicazioni pratiche
La comprensione dell’impedenza e della risposta in frequenza è essenziale per progettare circuiti elettronici efficaci. Consente di:
1. Modellare segnali sinusoidali e modulati.
2. Analizzare le differenze di ampiezza e fase tra segnali.
3. Progettare filtri che separano o combinano frequenze specifiche.
Ad esempio, con l’analisi in frequenza è possibile studiare la **modulazione di fase** o di **ampiezza** dei segnali, esprimendoli in un **piano complesso** che evidenzia i cambiamenti delle componenti in funzione della frequenza. Questi concetti sono alla base della progettazione di dispositivi moderni, come amplificatori, filtri e trasmettitori.
### Filtraggio nei circuiti
Un filtro è un circuito progettato per **selezionare le frequenze di interesse** di un segnale, attenuando o eliminando le altre. Ad esempio, nei ricevitori radio, i filtri consentono di isolare una specifica frequenza per sintonizzarsi su una stazione desiderata. I filtri possono essere:
- **Passivi**, composti da elementi come resistenze, induttori e condensatori, che non forniscono amplificazione ma consentono il passaggio selettivo delle frequenze.
- **Attivi**, che includono amplificatori per migliorare la risposta del circuito.
#### Tipi di filtri
I filtri possono essere classificati in base alla loro funzione:
1. **Filtro passa-basso**: Lascia passare le frequenze inferiori a una certa soglia, attenuando quelle superiori.
2. **Filtro passa-alto**: Lascia passare le frequenze superiori a una certa soglia, attenuando quelle inferiori.
3. **Filtro passa-banda**: Consente il passaggio di una gamma di frequenze, attenuando quelle al di fuori della banda.
4. **Filtro elimina-banda**: Blocca una gamma specifica di frequenze, lasciando passare quelle al di fuori.
Questi filtri hanno una risposta ideale che si può adattare alle applicazioni reali tramite circuiti passivi o attivi.
### Risposta in frequenza e funzioni di trasferimento
#### Rappresentazione complessa della risposta
La risposta di un filtro può essere rappresentata mediante una **funzione di trasferimento** complessa:$$H(j \omega) = |H (j \omega)|e^{j \phi(\omega)}$$Dove: 
- |$H(j \omega)$| rappresenta l'ampiezza
- $\phi(\omega)$ rappresenta la fase
#### Modulazione della risposta
La risposta dei filtri si analizza calcolando:
1. **Modulo** della funzione di trasferimento: $$|H(j \omega)| = \sqrt{\text{Re}^2 + \text{Im}^2}$$
2. **Fase**: $$\phi(\omega) = \tan^{-1}(\frac{\text{Im}}{\text{Re}})$$
Questi parametri aiutano a determinare come il filtro modifica l’ampiezza e la fase del segnale in funzione della frequenza.
#### Confronto fra filtri passivi e attivi
##### Filtri passivi
I filtri passivi si basano su componenti come **resistenze**, **induttori** e **condensatori**, e la loro funzione principale è quella di selezionare le frequenze attraverso il comportamento reattivo dei componenti. Ad esempio:
- Un **condensatore** agisce come un cortocircuito alle alte frequenze ($X_C \rightarrow 0$) e come un circuito aperto alle basse frequenze ($X_C \rightarrow \infty$)
- Un **induttore** si comporta come un circuito aperto alle alte frequenze ($X_L \rightarrow \infty$) e come un cortocircuito alle basse freuqenze ($X_L \rightarrow 0$)
Questa proprietà permette ai filtri passivi di essere utilizzati in configurazioni specifiche per ottenere filtri passa-basso, passa-alto, passa-banda ed elimina-banda.
##### Filtri attivi
I filtri attivi, al contrario, utilizzano amplificatori operazionali, transistor o altri dispositivi attivi, combinati con elementi passivi, per ottenere:
- **Guadagni maggiori di 1**, rendendo possibile l’amplificazione del segnale desiderato.
- **Controllo più preciso** delle frequenze di taglio e una maggiore flessibilità nel design.
- La capacità di evitare perdite significative di segnale, compensando l'attenuazione naturale introdotta dagli elementi reattivi.
Un esempio comune è l’uso di un filtro passa-banda attivo per isolare una gamma di frequenze, mantenendo un segnale amplificato senza perdita di potenza.
#### Analisi della risposta in frequenza
##### Caratteristiche della risposta
La **risposta in frequenza** di un filtro viene analizzata attraverso due parametri principali:
1. **Ampiezza (Modulo)**: Indica il guadagno del filtro per una determinata frequenza. È spesso rappresentato in scala logaritmica in decibel: $$G(\omega) = 20 \log_{10}(|H(j\omega)|)$$
2. **Fase**: misura lo sfasamento introdotto dal filtro alla frequenza considerata, espresso in gradi o radianti. 
##### Risposta ideale e reale
Idealmente, un filtro dovrebbe avere una transizione netta tra le frequenze passanti e quelle attenuate. Tuttavia, nella realtà:
- **Filtri passivi** hanno una transizione graduale, con attenuazioni limitate e pendenze modeste.
- **Filtri attivi** possono avere una pendenza più ripida e una risposta più vicina a quella ideale.
La progettazione di un filtro si basa quindi sul bilanciamento tra **efficienza** e **complessità** del circuito.
#### Applicazioni e considerazioni progettuali
##### Filtri in applicazioni pratiche
I filtri trovano applicazione in numerosi contesti, tra cui:
- **Comunicazioni radio**: Isolano la frequenza di interesse eliminando le interferenze.
- **Elettronica audio**: Rimuovono rumori indesiderati o isolano bande di frequenza per l’equalizzazione.
- **Strumentazione elettronica**: Selezionano segnali specifici in misurazioni sensibili.
##### Frequenze di taglio
Le frequenze di taglio, definite come i punti in cui il guadagno scende al 70,7% del valore massimo ($-3\text{dB}$) rappresentano una misura fondmaentale nella progettazione. Ad esempio:
- In un filtro passa-basso, la frequenza di taglio superiore determina la gamma di frequenze trasmesse. 
- In un filtro passa-banda, due frequenze di taglio definiscono i limiti della banda. 
### Analisi del circuito con componenti reattive
#### Risposta del circuito in frequenza
Un circuito reattivo può essere rappresentato attraverso la sua **funzione di trasferimento** $H(j \omega)$, che descrivere il comportmaento in frequenza in termini di ampiezza e fase. Analizziamo quindi il caso dei circuiti RLC (resistenza, induttanza e capacità) con particolare attenzione ai limiti estremi. 
- Per basse frequenze ($\omega \rightarrow 0$), il comportamento del circuito è dominato dalla resistenza. 
- Per alte frequenze ($\omega \rightarrow \infty$), le proprietà reattive di condensatori ed induttori diventano prevalenti. 
La funzione di trasferimento generica si esprime anche come: $$H(j \omega) = \frac {V_{out}}{V_{in}} = \frac R {R + j \omega L - \frac{1}{j\omega C}}$$
#### Analisi specifica del comportamento
1. **Caso** $\omega \rightarrow 0$:
	1. L'induttanza si comporta come un cortocircuito ($j \omega L \rightarrow 0$)
	2. La capacità si comporta come un circuito aperto ($\frac 1 {j \omega C} \rightarrow \infty$). Il guadagno si riduce quindi a: $$H(j \omega) = \frac R R = 1$$
2. **Caso $\omega \rightarrow \infty$**:
	1. L'induttanza diventa predominante ($j \omega L \rightarrow \infty$)
	2. La capacità diventa trascurabile ($\frac 1 {j \omega C} \rightarrow 0$). Il guadagno tende a: $$H(j \omega) = \frac R {j \omega L} \rightarrow 0$$
3. **Frequenza di risonanza**:
   Quando il circuito è in risonanza, la reattanza dell'induttore e del condensatore si annulleranno reciprocamente: $$\omega_0 = \frac 1 {\sqrt{LC}}$$Alla frequenza di risonanza, la funzione di trasferimento è massima. 
#### Calcolo della potenza e della frequenza
##### Potenza del circuito
La potenza trasportata in un circuito reattivo dipende dalla tensione e dalla corrente, e può essere analizzata considerando la componente reale (potenza attiva) e quella immaginaria (potenza reattiva). La relazione è: $$P = V_{eff} I_{eff}\cos \phi$$Dove:
- $V_{eff}$ e $I_{eff}$ sono i valori efficaci di tensione e corrente. 
- $\phi$ è lo sfasamento fra tensione e corrente. 
##### Frequenza di taglio
La frequenza di taglio è definita dal punto in cui il guadagno scende a $-3\text{dB}$, ovvero: $$\omega_c = \frac R L$$In termini di frequenza lineare: $$f_c = \frac{\omega_c}{2\pi} = \frac R {2 \pi L}$$
#### Conclusioni sull'analisi in frequenza
- **Guadagni a Limiti Estremi**:
    - A basse frequenze, il guadagno si avvicina a 1.
    - A frequenze alte, il guadagno tende a 0.
- **Frequenza di Risonanza**:  
    La risonanza rappresenta il punto di massimo trasferimento di energia nel circuito, dove $$H(j \omega) = \frac R R  = 1$$
- La progettazione di un circuito RLC richiede il bilanciamento tra resistenza, capacità e induttanza per ottenere il comportamento desiderato. Ad esempio, la scelta di $R, L, C$ influenza direttamente la frequenza di taglio e risonanza. 
### Analisi del comportamento dei circuiti coi filtri
I filtri elettronici sono progettati per selezionare o attenuare specifiche frequenze. A seconda della configurazione del circuito, possiamo ottenere comportamenti differenti:
1. **Passa-basso**: Lascia passare le basse frequenze, attenuando quelle alte.
2. **Passa-alto**: Attenua le basse frequenze, lasciando passare quelle alte.
3. **Passa-banda**: Permette il passaggio di una banda specifica di frequenze.
4. **Elimina-banda**: Blocca una determinata banda di frequenze.
Il comportamento dei filtri è fortemente influenzato dai componenti del circuito, come resistenze, condensatori e induttori.
#### Analisi matematica del comportamento
##### Funzione di trasferimento
La funzione di trasferimento di un circuito filtro esprime il rapporto tra tensione di uscita e tensione di ingresso. Per un circuito RC (resistenza e capacità), la funzione di trasferimento è data da: $$H(j \omega) = \frac 1 {1 + j \omega RC}$$Dove: 
- $\omega = 2 \pi f$ è la pulsazione angolare
- $R$ la resistenza
- $C$ la capacità
#### Guadagno in modulo
Il modulo della funzione di trasferimento rappresenta il guadagno del circuito: $$|H(j \omega)| = \frac 1 {\sqrt{1 + (\omega R C)^2}}$$Questo valore dipende dalla frequenza del segnale in ingresso:
- Per basse frequenze ($\omega \rightarrow 0$), $|H(j \omega)| \rightarrow 1$, quindi il segnale passa senza attenuazione
- Per alte frequenze ($\omega \rightarrow \infty$), $|H(j \omega)|\rightarrow 0$, attenuando il segnale. 
#### Fase del segnale
La fase del segnale viene calcolata come: $\phi(\omega) = -\tan^{-1}(\omega R C)$ 
- Alle base frequenze ($\omega \rightarrow 0$), $\phi \rightarrow 0°$, il segnale non subisce sfasamento. 
- Alle alte frequenze ($\omega \rightarrow \infty$), $\phi \rightarrow -90°$, il segnale subisce uno sfasamento massimo. 
#### Frequenza di taglio
La **frequenza di taglio** è il punto in cui il guadagno scende a $-3 \text{dB}$, corrispondente al 70.7% del valore massimo. Si calcola come: $$f_c = \frac 1 {2\pi RC}$$
#### Comportamenti specifici
##### Passa-basso con condensatore
In un filtro RC passa-basso, il condensatore agisce come un cortocircuito alle alte frequenze, attenuando il segnale. Il comportamento del filtro può essere descritto così:
- Alle basse frequenze ($\omega \rightarrow 0$), il condensatore si comporta come un circuito aperto e lascia passare il segnale. 
- Alle alte frequenze ($\omega \rightarrow \infty$), il condensatore "blocca" il segnale, attenuandolo. 
##### Passa-alto con condensatore:
Nel caso di un filtro RC passa-alto: 
- Alle basse frequenze ($\omega \rightarrow 0$), il condensatore agisce come un circuito aperto, impedendo al segnale di passare. 
- Alle alte frequenze ($\omega \rightarrow \infty$), il condensatore si comporta come un cortocircuito, lasciando passare il segnale. 
##### Inversione e sfasamento
Un filtro può introdurre **inversioni di fase** e **sfasamenti** che variano in funzione della frequenza. Ad esempio:
- Per un filtro passa-basso, la fase diminuisce progressivamente da $0°$ a $-90°$ man mano che aumneta la frequenza. 
- Per un filtro passa-alto, la fase passa da $90°$ a $0°$ al crescere della frequenza. 
### Analisi dei circuiti RL e comportamenti in frequenza
Un circuito RL (resistenza e induttanza) è fondamentale per comprendere i fenomeni di filtraggio nei segnali. Esso può funzionare come:
- **Filtro passa-basso**: Lascia passare le basse frequenze e attenua le alte.
- **Filtro passa-alto**: Lascia passare le alte frequenze e attenua le basse.
La configurazione del circuito e la posizione dei componenti (serie o parallelo) determinano il comportamento specifico.
#### Funzione di trasferimento del circuito RL
##### Formulazione generale
Applicando la **legge di Kirchhoff** alle maglie, otteniamo la funzione di trasferimento: $$H(j \omega) = \frac {V_{out}}{V_{in}}$$Per un circuito RL in serie, con $R$ e $L$ rappresentanti resistenza e induttanza rispettivamente, si ricava: $$H (j \omega) = \frac{Z_L}{R + Z_L} = \frac{j \omega L}{R + j \omega L}$$
##### Modulazione del guadagno
Il guadagno in modulo è: $$|H(j \omega)| = \frac{\omega L}{\sqrt{R^2 + (\omega L)^2}}$$
Analizzandolo:
1. **Basse frequenze** ($\omega \rightarrow 0$): $$|H(j \omega)| \rightarrow 0$$Alle basse frequenze, il segnale viene attenuato quasi completamente (filtro passa-alto)
2. **Alte frequenze** ($\omega \rightarrow \infty$): $$|H(j \omega)| \rightarrow 1$$Alle altre frequenze, il segnale passa senza attenuazione. 
##### Fase del segnale
La fase del circuito RL è data da: $$\phi (\omega) = \tan^{-1}(\frac{\omega L}{R})$$
1. Per basse frequenze ($\omega \rightarrow 0$), $\phi \rightarrow 0°$, nessuno sfasamento
2. Per alte frequenze ($\omega \rightarrow \infty$), $\phi \rightarrow 90°$, massimo sfasamento. 
##### Frequenza di taglio
La **frequenza di taglio** $f_c$ è il punto in cui il guadagno scende al 70.7% del massimo. Si calcola come: $$f_c = \frac R {2\pi L}$$In termini di pulsazione angolare: $$\omega_c = \frac R L$$Questo valore identifica il limite fra il comportamento passa-basso e passa-alto. 
#### Confronto fra passa-basso e passa-alto
##### Passa-basso RL
In una configurazione passa-basso:
- Alle **basse frequenze**, il segnale passa senza attenuazione.
- Alle **alte frequenze**, il segnale viene attenuato progressivamente.
La funzione di trasferimento in modulo è: $$|H(j \omega)| = \frac R {\sqrt{R ^ 2 + (\omega L)^2}}$$
##### Passa-alto RL
In una configurazione passa-alto:
- Alle **basse frequenze**, il segnale viene attenuato completamente.
- Alle **alte frequenze**, il segnale passa senza attenuazione.
La funzione di trasferimento in modulo è: $$|H(j \omega)| = \frac{\omega L}{\sqrt{R + (\omega L)^2}}$$
#### Effetti di sfasamento e configurazione
##### Sfasamento della fase
In entrambe le configurazioni RL: 
- La **fase** varia da $0°$ a $90°$ in un passa-alto
- La **fase** varia da $90°$ a $0°$ in un passa-basso. 
##### Influenza della configurazione
La configurazione del circuito (serie o parallelo) determina la natura del filtro:
1. **Serie**: Resistenza e induttanza in serie permettono configurazioni passa-basso o passa-alto semplici.
2. **Parallelo**: Permette configurazioni più complesse, come passa-banda o elimina-banda, basate sulla combinazione di elementi reattivi.
### Analogie fra RL e RC
I circuiti RL e RC (resistenza e capacità) condividono molti comportamenti analoghi:
- Entrambi possono funzionare come passa-basso o passa-alto
- La frequenza di taglio dipende da parametri specifici ($R, L$ per RL; $R, C$ per RC)
- Il comportamento della fase è simile, con sfasamenti dipendenti dalla frequenza. 
#### Differenze essenziali
Le principali differenze tra RL e RC risiedono nel comportamento alle alte e basse frequenze, legato alle proprietà fisiche di induttori e condensatori: 
- Gli induttori oppongono maggiore reattanza alle alte frequenze ($Z_L = j \omega L$). 
- I condensatori oppongono maggiore reattanza alle basse frequenze ($Z_C = \frac 1 {j \omega C}$)
#### Filtraggio e combinazione dei filtri
Il filtraggio è un processo essenziale per selezionare specifiche frequenze di interesse in un segnale, attenuando quelle indesiderate. I filtri possono essere combinati per ottenere configurazioni più sofisticate, come filtri passa-banda o elimina-banda.
##### Funzioni di trasferimento e guadagni
###### Guadagno e fase nei filtri
Un filtro modifica il guadagno e la fase del segnale in base alla frequenza. In particolare:
1. **Guadagno**:
	1. Alle basse frequenze, un filtro passa-alto attenua il segnale, mentre un filtro passa-basso lo lascia passare.
	2. Alle alte frequenze, il comportamento è opposto. 
2. **Fase**:
	1. Nei filtri passa-basso, la fase del segnale varia da $0°$ a $-90°$
	2. Nei filtri passa-alto, la fase varia da $+90°$ a $0°$
Queste caratteristiche permettono di controllare la risposta del circuito in modo specifico. 
##### Calcolo della funzione di trasferimento
Per un filtro generico RL o RC, la funzione di trasferimento è data da: $$H(j \omega) = \frac{Z_{\text{desiderata}}}{Z_{\text{totale}}}$$Per esempio, in un circuito RL passa-basso: $$H(j \omega) = \frac R {R + j \omega L}$$Mentre in un circuito passa-alto RL: $$H(j \omega) = \frac {j \omega L}{R + j \omega L}$$
#### Configurazioni di filtri
##### Filtri combinati
Combinando filtri elementari (passa-alto, passa-basso), possiamo ottenere:
1. **Filtro passa-banda**:
   Lascia passare una banda specifica di frequenze, attenuando quelle al di fuori. Si realizza mettendo in serie o in parallelo filtri passa-basso e passa-alto: $$H (j \omega) = H_{\text{passa-alto}}(j \omega) \cdot H_{\text{passa-basso}}(j \omega)$$La frequenza centrale e la larghezza di banda dipendono dai valori di $R$, $L$ e $C$
2. **Filtro elimina-banda**:
   Blocca una specifica banda di frequenze, lasciando passare quelle al di fuori. Si realizza combinando in parallelo un passa-basso e un passa-alto.
##### Considerazioni sui componenti
Nei filtri combinati, è essenziale:
- **Dimensionare i componenti**: i valori di $R, L$ e $C$ determinano le frequenze di taglio e il comportamento del filtro. 
- **Ottimizzare la qualità del filtro**: la qualità (fattore $Q$) è definita come: $$Q = \frac {\omega_0}{\Delta \omega}$$Dove: $\omega_0$ è la frequenza centrale e $\Delta \omega$ è la larghezza di banda. 
#### Analisi dei filtri RLC
##### Filtri RLC in serie e parallelo
I filtri RLC combinano resistenze, induttori e condensatori per ottenere risposte più precise:
1. **Configurazione in Serie**:  
   Le impedenze si sommano: $$Z_{\text{totale}} = R + j \omega L - \frac 1 {j \omega C}$$Il comportamento varia in base alla frequenza: 
   - Alle alte frequenze, la reattanza capacitiva domina ($-\frac 1 {j \omega C}$)
   - Alle basse frequenze, la reattanza induttiva domina ($j \omega L$)
2. **Configurazione in parallelo**
   La resistenza equivalente si calcola come: $$\frac 1 {Z_{\text{totale}}} = \frac 1 R + \frac 1 {j \omega L} + j \omega C$$Questo permette di ottenere un comportamento selettivo per frequenze specifiche. 
##### Calcolo della frequenza di risonanza
La frequenza di risonanza per un circuito RLC è data da: $$\omega_0 = \frac 1 {\sqrt{LC}}$$In questa frequenza, l'impedenza complessiva del circuito è minima (se in serie) o massima (se in parallelo), permettendo un guadagno massimo o minimo. 
#### Personalizzazione del filtro
##### Modulazione dei componenti
Modificando i valori di resistenze, capacità e induttanze, possiamo:
- Regolare la frequenza di taglio o di risonanza.
- Aumentare o diminuire la larghezza di banda del filtro.
- Ottimizzare il guadagno e lo sfasamento per applicazioni specifiche.
##### Realizzazione di filtri complessi
Filtri più complessi possono essere costruiti combinando filtri base:
- **Passa-banda stretto**: Utilizza più stadi in serie per ottenere una banda più selettiva.
- **Elimina-banda stretto**: Blocca con precisione frequenze indesiderate.
#### Filtri: selezione e configurazione
Il filtraggio consente di **selezionare specifiche frequenze** da un segnale, eliminando quelle indesiderate. Questo processo è cruciale in molte applicazioni, come l’elaborazione audio, la comunicazione e l’analisi dei segnali. Esistono diverse classi di filtri che, a seconda della configurazione, possono:
- Lasciare passare le **alte frequenze** (filtro passa-alto).
- Lasciare passare le **basse frequenze** (filtro passa-basso).
- Selezionare una **banda specifica** (filtro passa-banda).
- Bloccare una **banda specifica** (filtro elimina-banda).
##### Filtri passivi e combinazioni elementari
###### Filtri passivi
I filtri passivi sono costituiti da elementi come: 
- **Resistenze** ($R$)
- **Condensatori** ($C$)
- **Induttori** ($L$)
Questi filtri **non amplificano il segnale**: il loro guadagno è sempre inferiore o uguale a 1 ($G \leq 1$). Sono utilizzati per ottenere risposte di base in frequenza senza bisogno di alimentazione esterna. 
###### Configurazione base
1. **Filtro Passa-Basso**:
   - Permette il passaggio delle basse frequenze e attenua quelle alte.
   - Si realizza combinando una resistenza e un condensatore ($RC$) o una resistenza e un induttore ($RL$)
	   - Resistenza e condensatore in serie, col condensatore collegato a massa
	   - Resistenza e induttore in serie, con induttore collegato a massa
	La **frequenza di taglio è calcolata come**: $$f_c = \frac 1 {2 \pi RC} \quad \text{(per circuiti RC)}$$
	Oppure: $$f_c = \frac R {2\pi L} \quad \text{(per circuiti RL)}$$
2. **Filtro passa-alto**:
   - Permette il passaggio delle alte frequenze e attenua quelel basse
   - Si realizza invertendo la posizione del condensatore o dell'induttore rispetto la configurazione passa-basso. 
	   - Condensatore in serie e resistenza in parallelo
	   - Induttore in serie e resistenza in parallelo. 
	Anche in questo caso, la frequenza di taglio dipende dai valori di $R, C$ o $R, L$
#### Risposte in frequenza e fase
##### Guadagno
Il comportamento dei filtri è descritto dalla **funzione di trasferimento**: $$H (j \omega) = \frac {V_{out}}{V_{in}}$$
- Per un filtro passa-basso, il guadagno alle basse frequenze ($\omega \rightarrow 0$) tende a 1, mentre alle alte frequenze tende a 0. 
- Per un filtro passa alto, il guadagno si comporta in mood opposto. 
##### Fase
Il filtraggio modifica anche la fase del segnale:
- Nei filtri passa-basso, la fase varia da $0°$ (basse frequenze) a $−90°$ (alte frequenze).
- Nei filtri passa-alto, la fase varia da $+90°$ (basse frequenze) a $0°$ (alte frequenze).
Questo sfasamento è importante per applicazioni in cui la coerenza temporale del segnale è critica.
#### Filtri combinati
##### Passa-banda e elimina banda
1. **Filtro passa-banda**:
   - Lascia passare una gamma specifica di frequenze, attenuando quelle al di fuori.
   - Si realizza combinando un filtro passa-basso e un filtro passa-alto in serie: $$H(j \omega) = H_{\text{passa-basso}}(j \omega) \cdot H_{\text{passa-alto}}(j \omega)$$
2. **Filtro elimina-banda**: 
   - Blocca una gamma specifica di frequenze, lasciando passare quelle al di fuori.
   - Si realizza combinando un filtro passa-basso e uno passa-alto in parallelo.
##### Configurazioni e ottimizzazione
Le configurazioni dei filtri combinati richiedono un’accurata selezione dei componenti:
- La **frequenza centrale** di un filtro passa-banda è data da: $$f_0 = \frac 1 {2 \pi \sqrt{LC}}$$
- La **banda passante** dipende dal rapporto tra resistenze e reattanze.