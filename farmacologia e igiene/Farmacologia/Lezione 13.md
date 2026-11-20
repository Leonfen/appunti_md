# Vie di somministrazione e andamento della concentrazione plasmatica
Come esempio di via che richiede un processo di assorbimento, abbiamo considerato la **somministrazione intramuscolare**. In questo caso, la **concentrazione plasmatica** del farmaco aumenta progressivamente nel tempo.  
Nella **fase ascendente della curva concentrazione-tempo**, tale incremento dipende da tre fattori principali:
- la **quantità di farmaco assorbita** nell’unità di tempo;
- la **quantità di farmaco eliminata** nell’unità di tempo;
- la **quantità di farmaco distribuita** nei tessuti nell’unità di tempo.

Tuttavia, la curva inizialmente non cresce in modo rapido. Questo andamento più lento si spiega considerando che, oltre all’assorbimento e all’eliminazione, il farmaco viene anche **distribuito nei tessuti**. Finché la distribuzione non si completa, la concentrazione plasmatica aumenta solo gradualmente.
## Il concetto di equilibrio di distribuzione
Durante la fase di distribuzione, una parte del farmaco viene “sottratta” al plasma per essere trasferita ai tessuti. Quando questo processo si stabilizza, si raggiunge il cosiddetto **equilibrio di distribuzione**.
In questo punto, la distribuzione non influisce più sull’andamento della curva: la concentrazione plasmatica aumenta più rapidamente fino al raggiungimento di un **picco massimo**. Se la somministrazione viene interrotta, prevalgono i **processi di eliminazione**, che determinano la successiva diminuzione della concentrazione.
All’equilibrio distributivo, le **concentrazioni plasmatica e tissutale** del farmaco risultano uguali.
Quando una delle due varia, anche l’altra segue la stessa direzione: se la concentrazione plasmatica diminuisce per effetto dei processi di eliminazione, i tessuti rilasciano parte del farmaco nel plasma, ristabilendo l’equilibrio.
Pertanto, nello studio della cinetica di un farmaco, è essenziale distinguere tra la fase **precedente** e quella **successiva** al raggiungimento dell’equilibrio di distribuzione.
## Somministrazione endovenosa e assenza di assorbimento
Nel caso della **via endovenosa**, non si presenta alcuna fase di assorbimento. Esistono due modalità principali:
1. **Infusione continua**
2. **Somministrazione in bolo** (dose unica somministrata rapidamente)

Le due modalità producono andamenti differenti della concentrazione plasmatica nel tempo.
### Infusione continua e raggiungimento del plateau
Quando un farmaco viene somministrato in **infusione continua**, la quantità fornita nell’unità di tempo è costante. In questa condizione, il problema del raggiungimento dell’equilibrio di distribuzione è trascurabile, poiché tale equilibrio viene raggiunto rapidamente. La velocità con cui la concentrazione plasmatica aumenta dipende esclusivamente dal bilancio tra:
- la **quantità di farmaco somministrata per unità di tempo**,
- la **quantità di farmaco eliminata** nello stesso intervallo.

All’inizio dell’infusione, l’eliminazione ha un peso minore: la concentrazione plasmatica cresce perché la quantità di farmaco eliminato è ancora ridotta. Tuttavia, poiché il processo di eliminazione segue una **cinetica di primo ordine**, la velocità di eliminazione cresce proporzionalmente alla concentrazione plasmatica.
Man mano che la concentrazione aumenta, l’eliminazione diventa progressivamente più significativa, fino a quando si raggiunge una condizione di equilibrio dinamico: la **quantità di farmaco somministrata** e quella **eliminata** risultano uguali.
In questo punto, la curva concentrazione-tempo assume un andamento **piatto** (plateau), e la concentrazione plasmatica si mantiene costante nel tempo, con eventuali oscillazioni minime e prive di rilievo clinico.
### Interruzione dell'infusione
Quando l’infusione viene interrotta, l’apporto di farmaco dall’esterno cessa. Di conseguenza, prevalgono i processi di **eliminazione**, che provocano una diminuzione della concentrazione plasmatica nel tempo.
La curva che descrive questo fenomeno assume un andamento **esponenziale decrescente**, tipico della cinetica di primo ordine: $$C(t) = C_{0} e^{-k_{e}t}$$Dove:
- $C(t)$ è la concentrazione plasmatica al tempo $t$
- $C_{0}$ è la concentrazione iniziale al momento dell'interruzione
- $k_{e}$ è la costante di eliminazione.

In sintesi, una volta interrotta l’infusione, la concentrazione del farmaco diminuisce in modo prevedibile, seguendo la logica dell’eliminazione esponenziale nel tempo.
### Simmetria tra fase di salita e fase di discesa
Nella **somministrazione in infusione continua**, la concentrazione plasmatica del farmaco aumenta progressivamente fino a raggiungere uno **stato stazionario** (o plateau). Quando l’infusione viene interrotta, la concentrazione decresce con la stessa cinetica con cui era aumentata.
In altre parole, la **fase di salita** e la **fase di discesa** della curva concentrazione-tempo presentano **lo stesso andamento temporale**, poiché entrambe sono governate dallo stesso processo di eliminazione. 
Pertanto, il **tempo necessario per raggiungere lo stato stazionario** è uguale al **tempo necessario per l’eliminazione del farmaco**.
Questo accade perché, in entrambi i casi, la concentrazione plasmatica varia secondo una cinetica di primo ordine.
### Ruolo centrale dell'eliminazione
Durante un’infusione continua, la **distribuzione** del farmaco non influenza significativamente l’andamento della curva, poiché l’**equilibrio di distribuzione** si raggiunge quasi immediatamente.  
L’unico processo che determina la velocità con cui la concentrazione plasmatica aumenta o diminuisce è, quindi, l’**eliminazione**.
Sia durante la fase ascendente (accumulo) che durante la fase discendente (diminuzione), il meccanismo di eliminazione è sempre presente e costante.  
Di conseguenza, la **pendenza della curva** dipende esclusivamente dalla capacità dell’organismo di eliminare il farmaco.
## Il concetto di emivita
Il parametro che descrive la velocità con cui un farmaco viene eliminato è la **emivita plasmatica** ($t_{1 / 2}$
Essa rappresenta il tempo necessario affinché la concentrazione plasmatica del farmaco si riduca alla metà del suo valore iniziale
L’emivita è un concetto fondamentale della **farmacocinetica**, poiché da essa dipendono:
- la **durata d’azione** del farmaco;
- l’**intervallo di somministrazione** ottimale;
- il **tempo necessario per raggiungere lo stato stazionario** durante una somministrazione cronica o in infusione continua.
### Stato stazionario ed eliminazione: la regola delle 4-5 emivite
In farmacocinetica, si considera che siano necessarie **4–5 emivite** per raggiungere lo **stato stazionario** durante una somministrazione continua, oppure per eliminare il farmaco dopo la sospensione della terapia.
Questo significa che, dopo 4–5 emivite, la concentrazione plasmatica del farmaco raggiunge un livello quasi costante (in fase di somministrazione) oppure diventa **clinicamente irrilevante** (in fase di eliminazione).
Tuttavia, è importante sottolineare che dopo 4–5 emivite il farmaco **non è completamente eliminato**: nel sangue è ancora presente una piccola quantità di sostanza, spesso inferiore alla **concentrazione minima efficace (CME)**, e quindi **incapace di produrre un effetto terapeutico**.
#### Implicazioni cliniche
Il concetto di emivita è essenziale per definire il **regime posologico** di un farmaco.  
Conoscere l’emivita consente di stabilire:
- quanto tempo è necessario per ottenere un effetto terapeutico stabile;
- quando è opportuno interrompere o modificare la somministrazione;
- per quanto tempo il farmaco continuerà ad agire dopo la sospensione.

Inoltre, la relazione diretta tra **tempo di eliminazione** e **tempo di raggiungimento dello stato stazionario** permette di prevedere con precisione l’andamento della concentrazione plasmatica, semplificando la pianificazione terapeutica.
#### Differenza tra riduzione dell'efficacia terapeutica ed eliminazione completa del farmaco
Quando si afferma che la **concentrazione plasmatica** del farmaco è scesa dopo un certo periodo, ciò significa che essa ha raggiunto livelli troppo bassi per produrre un **effetto terapeutico significativo**.  
Tuttavia, questo **non implica** che il farmaco sia stato completamente eliminato dal sangue.
Infatti, anche se la concentrazione non è più sufficiente a determinare un effetto farmacologico, una certa quantità di farmaco rimane ancora presente nel plasma.  
Per ottenere una **eliminazione completa** del farmaco dall’organismo, sono necessarie **più di 4–5 emivite**; generalmente occorrono **9–10 emivite**
È dunque essenziale distinguere tra:
- la **scomparsa dell’effetto terapeutico**, che avviene dopo circa 4–5 emivite;
- la **scomparsa completa del farmaco dal plasma**, che richiede tempi più lunghi, fino a 9–10 emivite.

Molti studenti tendono a confondere i due concetti, ma si tratta di processi differenti: dopo 4–5 emivite il farmaco **non è completamente eliminato**, ma solo **ridotto a livelli non terapeutici**.
### Il significato farmacologico dell'emivita
L’**emivita plasmatica** è il parametro farmacocinetico che esprime il tempo necessario affinché la concentrazione plasmatica del farmaco si dimezzi.
Questo valore è fondamentale poiché determina:
- la **durata d’azione** del farmaco;
- il **tempo necessario per raggiungere lo stato stazionario** durante una somministrazione continua;
- il **tempo richiesto per l’eliminazione quasi completa** del principio attivo.

Pertanto, dopo 4–5 emivite si raggiunge una concentrazione plasmatica troppo bassa per mantenere un effetto terapeutico, ma la totale eliminazione richiede un periodo più lungo, compreso tra **8 e 10 emivite**, a seconda delle caratteristiche del farmaco e del metabolismo del paziente.
### Concetto di "accumulo" durante l'infusione continua
Nel contesto dell’**infusione continua**, si parla spesso di **accumulo del farmaco**.  
Tuttavia, è importante chiarire che il termine “accumulo” non deve essere interpretato come **deposito o stoccaggio del farmaco nei tessuti**, ma come **incremento progressivo della concentrazione plasmatica** man mano che l’infusione procede nel tempo.
L’accumulo in questo caso rappresenta, dunque, l’aumento della quantità di farmaco nel plasma fino al raggiungimento dello **stato stazionario**.  
Ciò è diverso dal concetto di accumulo tissutale, che si verifica quando un farmaco lipofilo si concentra in tessuti specifici, come quello adiposo, in quantità superiori rispetto al sangue.
#### Velocità di accumulo ed eliminazione: simmetria cinetica
Durante l’infusione continua, la **velocità di accumulo** del farmaco nel plasma e la **velocità di eliminazione** che si osserva dopo la sospensione della somministrazione sono **praticamente uguali**.
Entrambi i processi seguono una **cinetica di primo ordine**, nella quale la variazione della concentrazione plasmatica nel tempo è proporzionale alla quantità presente: $$\frac{dC}{dt} = -k_{e} \cdot C$$Di conseguenza:
- il **tempo necessario per raggiungere il plateau** (stato stazionario) è lo stesso tempo che serve, dopo la sospensione, per ridurre la concentrazione plasmatica a livelli non terapeutici;
- entrambe le fasi — salita e discesa — dipendono dal medesimo parametro cinetico, l’emivita.
#### Il plateau e la relazione con le emivite
Osservando il profilo concentrazione-tempo di un farmaco somministrato in infusione continua, si nota che la **concentrazione plasmatica** cresce gradualmente fino a raggiungere un **plateau**, corrispondente allo stato stazionario.  
Per arrivare a questo punto, sono necessarie in media **4–5 emivite**
Quando la somministrazione viene interrotta, la concentrazione inizia a diminuire con la stessa pendenza con cui era salita.  
Anche in questo caso, servono **4–5 emivite** affinché il farmaco scenda a livelli **clinicamente irrilevanti**, ma non nulli.
Per ottenere una **eliminazione quasi totale**, sono necessarie circa **8–9 emivite**
Questa simmetria dimostra che i processi di **accumulo** e **eliminazione** sono speculari e determinati dalla stessa costante di eliminazione.
#### Implicazioni cliniche e somministrazione cronica
Il concetto di emivita assume una particolare importanza nelle **terapie croniche**, come la somministrazione di farmaci antipertensivi o antibiotici a lungo termine.  
In questi casi, è essenziale mantenere la **concentrazione plasmatica entro un intervallo terapeutico stabile** nel tempo, evitando sia i picchi tossici sia le concentrazioni inefficaci.
L’infusione continua rappresenta un modello ideale per comprendere questo principio: la velocità di somministrazione e quella di eliminazione si bilanciano, consentendo di mantenere una **concentrazione costante** del farmaco nel plasma.  
Ciò garantisce un **effetto terapeutico prolungato e controllato**, riducendo al minimo le fluttuazioni indesiderate.
##### Importanza della regolarità nella terapia cronica
Quando si intraprende una **terapia cronica**, ad esempio con un **farmaco antipertensivo**, è fondamentale che l’intervallo di somministrazione venga **rispettato scrupolosamente**.  
Il parametro di riferimento per stabilire questo intervallo è sempre **l’emivita** del farmaco, in quanto da essa dipende il mantenimento di una **concentrazione plasmatica costante** all’interno della **finestra terapeutica**.
Se la concentrazione plasmatica scende al di sotto dei valori terapeutici, il paziente **non è più protetto**: nel caso di un antipertensivo, ciò può comportare **crisi ipertensive** con gravi conseguenze cliniche.  
Pertanto, è indispensabile che il paziente rispetti **con precisione “tedesca”** l’orario di somministrazione stabilito.
Ad esempio, se la terapia prevede una dose ogni 12 ore, e la prima assunzione avviene alle 7:00 del mattino, la successiva deve essere assunta alle 19:00.  
Un anticipo di mezz’ora è tollerabile, ma un ritardo di un’ora o due altera l’equilibrio farmacocinetico, compromettendo il mantenimento dello **stato stazionario**.
##### Conseguenze della somministrazione irregolare
Quando un paziente assume il farmaco in modo disordinato — “quando se ne ricorda” — il sistema farmacocinetico viene continuamente perturbato.  
In tal caso:
- lo **stato stazionario** ($C_{ss}$​) non viene mai realmente raggiunto;
- la concentrazione plasmatica fluttua in modo imprevedibile;
- l’efficacia terapeutica si riduce drasticamente.

Ogni volta che il paziente salta una dose o modifica l’orario, il sistema deve “ricominciare” il processo di accumulo fino al raggiungimento dello stato stazionario, che richiede generalmente **4–5 emivite**.
Di conseguenza, durante questo periodo di instabilità farmacocinetica, il paziente **rimane esposto** a ricadute cliniche:
- nel caso di un antipertensivo, possono verificarsi **picchi di pressione arteriosa**;
- nel caso di un antibiotico, si riduce la **copertura antibatterica**, favorendo la sopravvivenza di microrganismi resistenti.

Tutto ciò **non dipende** da un malfunzionamento del farmaco, ma da un **errore nella gestione della terapia**.
##### Terapie acute e croniche: differenze di approccio
Ad esempio, se un paziente assume un analgesico come l’ibuprofene per un mal di testa, la somministrazione è **episodica** e finalizzata a ottenere un effetto immediato.  
In questo caso, **non è necessario rispettare orari prestabiliti**: il farmaco viene assunto “al bisogno”, raggiunge il suo effetto e viene eliminato senza richiedere un regime costante.
Nelle **terapie croniche**, invece, la costanza temporale è **essenziale**.  
È necessario rispettare
- la **dose prescritta**;
- l’**intervallo tra le somministrazioni**;
- l’**orario esatto** di assunzione.

Solo in questo modo è possibile mantenere la concentrazione plasmatica entro il **range terapeutico** desiderato, garantendo **efficacia costante** e prevenendo eventi avversi.
##### Ruolo del medico nel monitoraggio della terapia cronica
In ambito clinico, è frequente che un paziente anziano riferisca al medico che il farmaco “non funziona più”.  
Prima di modificare la terapia — ad esempio sostituendo un **ACE-inibitore** o un **sartano** con un **calcio-antagonista** — è indispensabile verificare **la corretta aderenza al regime terapeutico**.
Molti problemi farmacologici derivano semplicemente dal fatto che:
- il paziente **dimentica le dosi**;
- **posticipa o anticipa** le assunzioni;
- **mescola diversi orari**, generando oscillazioni della concentrazione plasmatica.

Per questo motivo, è fondamentale **indagare sempre** se l’orario di somministrazione viene rispettato.  
Solo dopo aver escluso errori di aderenza è corretto considerare una **modifica del principio attivo** o del dosaggio.
### Somministrazione endovenosa in bolo
Passando ora alla **somministrazione endovenosa in bolo**, la situazione farmacocinetica è completamente diversa da quella dell’infusione continua.  
Nel bolo, il farmaco viene somministrato **in un’unica dose concentrata** e in un **tempo estremamente breve**.
Immediatamente dopo la somministrazione, l’intera quantità di farmaco si trova nel sangue:  
se vengono somministrati 10 mg, si riscontrano **10 mg nel plasma**.
La **concentrazione plasmatica iniziale** ($C_{0}$) raggiunge quindi il suo **valore massimo possibile**.
#### Disequilibrio distributivo e scala logaritimica
Dopo la somministrazione in bolo, l’organismo si trova in una condizione di **disequilibrio distributivo**, poiché il farmaco è concentrato quasi interamente nel compartimento plasmatico.  
Con il passare del tempo, esso inizia a **distribuirsi nei tessuti**, mentre la concentrazione plasmatica diminuisce progressivamente.
Nei grafici che rappresentano l’andamento della concentrazione plasmatica nel tempo, è comune utilizzare una **scala logaritmica** sull’asse delle ordinate.  
In questa rappresentazione, la curva di eliminazione assume la forma di una **retta**, il che semplifica notevolmente l’analisi e il calcolo dei parametri cinetici.
In particolare, si può esprimere la concentrazione plasmatica in funzione del tempo come: $$C(t) = C_{0} e^{-k_{e}t}$$Attraverso l'estrapolazione di $C_{0}$ è possibile determinare con precisione i parametri cinetici del farmaco, come l’emivita e il volume di distribuzione apparente.
#### Fase iniziale della somministrazione in bolo
Quando un farmaco viene somministrato per via endovenosa in bolo, si instaura inizialmente una **condizione di disequilibrio distributivo**. In questa fase, la **concentrazione plasmatica** del farmaco diminuisce rapidamente.
Questo calo si verifica perché il farmaco, una volta immesso nel circolo ematico, inizia a **distribuirsi nei vari tessuti dell’organismo**, tra cui anche quelli che rappresentano il **bersaglio farmacologico**. Contemporaneamente, una parte del farmaco viene **eliminata** dai normali processi di escrezione.
Di conseguenza, la concentrazione plasmatica inizia a ridursi finché non si raggiunge un punto di equilibrio tra la quantità di farmaco presente nel sangue e quella presente nei tessuti. Questo punto viene definito **equilibrio distributivo**.
In tale momento, la concentrazione plasmatica e quella tessutale si equivalgono, e da quel punto in poi la distribuzione non influenza più la concentrazione del farmaco nel sangue. Da quel momento, **l’unico processo che determina la diminuzione della concentrazione plasmatica è l’eliminazione**.
#### Andamento della concentrazione plasmatica dopo il bolo
Nel caso di una **somministrazione singola in bolo**, la concentrazione plasmatica può soltanto **diminuire nel tempo**. Questo accade perché il paziente riceve l’intera dose in un’unica somministrazione:
> all’inizio, la concentrazione plasmatica è già al massimo possibile (picco), e poiché non vengono somministrate ulteriori dosi, la concentrazione può solo decrescere.

Pertanto, non si osserva alcuna fase ascendente della curva di concentrazione: la curva inizia direttamente dal picco massimo e decresce progressivamente.
##### Le due velocità di decadimento
La diminuzione della concentrazione plasmatica nel tempo non è costante, ma avviene **con due diverse velocità di decadimento**:
1. **Prima fase (distribuzione):** il farmaco si muove dal sangue verso i tessuti. La riduzione della concentrazione plasmatica in questa fase è dovuta principalmente alla **distribuzione**.
2. **Seconda fase (eliminazione):** una volta raggiunto l’equilibrio distributivo, la concentrazione plasmatica decresce **solo a causa dell’eliminazione** del farmaco dall’organismo.

Graficamente, nel primo tratto si osserva un calo più rapido, seguito da una fase di riduzione più lenta, corrispondente al vero e proprio **decadimento per eliminazione**.
##### Rappresentazione grafica e scala logaritmica
Nei grafici che rappresentano la concentrazione plasmatica dopo una somministrazione in bolo, spesso si utilizza una **scala logaritmica** sull’asse delle ordinate (concentrazione).
Questa scelta è dovuta al fatto che il **decadimento esponenziale** del farmaco nel tempo, se riportato su scala logaritmica, si traduce in una **linea retta**.
In termini matematici, la concentrazione plasmatica in funzione del tempo segue un modello di **cinetica di primo ordine**
Se si rappresenta $\ln C(t)$ in funzione del tempo, si ottiene una retta con pendenza pari a $-k$.
##### Cinetica di primo ordine ed esponenzialità del processo
La **cinetica di primo ordine** implica che la velocità di eliminazione del farmaco è **proporzionale alla concentrazione plasmatica** presente in quel momento.
Questo significa che, tanto maggiore è la concentrazione del farmaco, tanto più rapidamente esso verrà eliminato.ù
Il termine _esponenziale_ non è sinonimo di “veloce” in senso assoluto, ma indica che il processo dipende in modo proporzionale dalla quantità presente.  
In altre parole:
- se la concentrazione è elevata, la discesa sarà rapida;
- se la concentrazione è bassa, la riduzione sarà più lenta.

Pertanto, nel contesto farmacologico, **una cinetica di primo ordine** descrive perfettamente il comportamento di molti farmaci: la velocità di eliminazione decresce man mano che diminuisce la quantità di farmaco disponibile nel plasma.
Tuttavia, in entrambi i casi, la **percentuale eliminata rispetto alla quantità totale** resta costante.
#### Relazione tra quantità di farmaco e velocità di eliminazione
Il concetto di esponenzialità implica che la velocità del processo dipende dalla quantità presente.  
Pertanto
- Quando la quantità di farmaco è **grande**, la **curva di concentrazione plasmatica** scende più rapidamente.
- Quando la quantità di farmaco è **piccola**, la curva decresce più lentamente.

In questo senso, “esponenziale” non significa semplicemente “veloce”, ma indica un **andamento proporzionale**: la velocità di eliminazione è proporzionale alla quantità disponibile.
#### Equilibrio tra assorbimento ed eliminazione
Finché la somministrazione del farmaco continua, la quantità che entra nell’organismo è **maggiore** di quella eliminata.  
Nel caso di **infusione continua**, questo equilibrio porta al raggiungimento di una **condizione di plateau**, cioè di **stato stazionario**, dove la quantità somministrata per unità di tempo è uguale a quella eliminata.
Nel caso di una **somministrazione singola**, invece, la concentrazione plasmatica aumenta fino al **picco massimo**, dopodiché, cessata la somministrazione, i processi di eliminazione diventano predominanti e la concentrazione comincia a diminuire.
#### Analisi della curva di eliminazione
Osservando un grafico della concentrazione plasmatica nel tempo, si nota che la **curva di eliminazione** è inizialmente molto ripida: il farmaco scende rapidamente di concentrazione. Successivamente, la pendenza si riduce e la curva tende ad **appiattirsi**.
Questo comportamento riflette il fatto che:
- all’inizio, essendoci una grande quantità di farmaco, l’eliminazione è più rapida;
- in seguito, man mano che la concentrazione diminuisce, l’eliminazione rallenta.

In termini matematici, la concentrazione plasmatica decresce secondo un andamento esponenziale negativo
Di conseguenza, il **tempo necessario** per passare da una concentrazione elevata a una intermedia è **più breve** rispetto al tempo necessario per passare da una concentrazione bassa a una ancora più bassa.
##### Interpretazione del parametro $C_{0}$
Nel grafico della concentrazione plasmatica, una linea tratteggiata che interseca l’asse delle ordinate (asse delle $y$) individua il valore di **$C_{0}$​**, ovvero la **concentrazione plasmatica iniziale** del farmaco.
Questo parametro è fondamentale perché rappresenta il punto di partenza della funzione di decadimento esponenziale, che descrive la variazione della concentrazione nel tempo.
Tuttavia, è importante precisare che $C_{0}$​ **non corrisponde alla concentrazione immediatamente successiva alla somministrazione endovenosa**, cioè quella misurata appena dopo l’iniezione.  
Infatti, subito dopo la somministrazione in bolo, il farmaco si trova ancora in fase di **distribuzione** nei tessuti: la concentrazione nel sangue cala rapidamente perché parte del farmaco passa dal compartimento vascolare a quello extravascolare.
Per questo motivo, **per convenzione**, la concentrazione iniziale $C_{0}$​ viene calcolata **dopo il raggiungimento dell’equilibrio distributivo**, quando cioè la concentrazione tra sangue e tessuti si è stabilizzata.  
Solo in questa condizione è possibile considerare $C_{0}$​ come punto di riferimento per l’andamento di eliminazione del farmaco.
Quando un farmaco viene somministrato, ad esempio in **bolo endovenoso**, la concentrazione plasmatica iniziale aumenta rapidamente, ma tale valore dura solo pochi secondi. Subito dopo, infatti, il farmaco inizia a distribuirsi nei vari compartimenti dell’organismo, determinando un calo immediato della concentrazione nel sangue.
Per questo motivo, la **concentrazione misurata immediatamente dopo la somministrazione** non è un valore affidabile: non riflette ancora l’equilibrio tra il compartimento plasmatico e i tessuti.
Di conseguenza, la concentrazione **iniziale “vera”**, cioè quella considerata in farmacocinetica come $C_{0}$​, non coincide con quella misurata subito dopo la somministrazione, ma viene **determinata matematicamente** una volta che il farmaco ha raggiunto l’**equilibrio distributivo**.
##### Determinazione grafica di $C_{0}$
Per ottenere un valore affidabile di concentrazione iniziale, si procede **per estrapolazione grafica**.  
In pratica, si rappresenta graficamente la curva della concentrazione plasmatica nel tempo e si **prolunga la retta di eliminazione** (cioè il tratto della curva che rappresenta la fase di eliminazione del farmaco) fino a intersecare l’asse delle ordinate ($y$).
Il punto di intersezione sull’asse delle ordinate rappresenta la **concentrazione plasmatica al tempo zero**, ovvero $C_{0}$.  
In questo modo, si ottiene un valore di concentrazione iniziale che **non è influenzato dalla fase di distribuzione**, perché quest’ultima è già terminata.
Formalmente, quindi, $C_{0}$​ è definita come la **concentrazione plasmatica extrapolata** al tempo zero, dopo il completamento dell’equilibrio distributivo.
##### Importanza dell'equilibrio distributivo
Quando un farmaco viene somministrato per via endovenosa in bolo, la concentrazione nel plasma varia rapidamente durante la fase di distribuzione. In questo intervallo temporale, il valore della concentrazione può essere misurato in punti diversi della curva (ad esempio più in alto o più in basso), ma nessuno di essi rappresenta esattamente la concentrazione iniziale del farmaco nel sangue.
Solo **dopo** che si è raggiunto l’equilibrio di distribuzione tra plasma e tessuti è possibile considerare il sistema “stabile” e calcolare $C_{0}$​ per estrapolazione grafica.
In sintesi:
- La **fase di distribuzione** introduce variabilità e rende inaffidabile la misura diretta della concentrazione iniziale.
- La **fase di eliminazione**, invece, segue un andamento prevedibile e può essere utilizzata per il calcolo di $C_{0}$​.
##### Uso della scala logaritmica nel grafico farmacocinetico
Per costruire correttamente il grafico della concentrazione plasmatica nel tempo, si utilizza solitamente una **scala logaritmica** sull’asse delle ordinate.  
Questo perché, in scala logaritmica, la **curva esponenziale di eliminazione** diventa una **retta**, rendendo più semplice la lettura e l’estrapolazione dei dati.
In scala logaritmica, dunque, la relazione tra concentrazione e tempo è rappresentata da una **retta discendente**.  
Proiettando questa retta fino all’intersezione con l’asse delle ordinate, si ottiene il valore $C_{0}$.
Se si rappresentasse la stessa relazione su una scala **lineare**, la curva assumerebbe una forma esponenziale (iperbolica o parabolica), rendendo l’estrapolazione molto più complessa e meno precisa. 
L’utilizzo della scala logaritmica consente quindi di **semplificare i calcoli** e di ottenere una rappresentazione più lineare e intuitiva del processo di eliminazione.
##### Differenza tra bolo e infusione continua
Nel caso della **somministrazione in bolo**, la concentrazione plasmatica iniziale $C_{0}$​ viene ricavata per estrapolazione, come descritto sopra.  
Nel caso di una **infusione continua**, invece, il valore di $C_{0}$​ corrisponde alla **concentrazione plasmatica raggiunta nel momento in cui l’infusione viene interrotta**.
Da quel punto in poi, la concentrazione inizia a diminuire seguendo l’andamento esponenziale tipico della fase di eliminazione.
In entrambi i casi, i principi di base sono gli stessi: la differenza risiede nel **modo in cui il farmaco entra nell’organismo**, ma la **fase di eliminazione** segue sempre le stesse leggi cinetiche.
#### Equazione della cinetica di primo ordine
La relazione matematica che descrive la variazione della concentrazione plasmatica di un farmaco nel tempo segue la **legge di decadimento esponenziale**.
L'equazione fondamentale è: $$C(t) = C_{0}e^{-kt}$$Dove:
- $C(t)$: concentrazione plasmatica del farmaco al tempo t
- $C_{0}$: concentrazione plasmatica iniziale
- $k$: **costante di eliminazione**, che rappresenta la frazione di farmaco eliminata per unità di tempo.
    

La costante k è **caratteristica per ciascun farmaco** e dipende dai meccanismi biologici di eliminazione (metabolismo ed escrezione).
L’equazione mostra che la concentrazione del farmaco nel plasma **decresce esponenzialmente nel tempo**, e che la velocità di eliminazione è proporzionale alla quantità di farmaco presente in quel momento — concetto tipico della **cinetica di primo ordine**.
##### Significato concettuale dell'equazione
Dal punto di vista concettuale, l’equazione esprime che la diminuzione della concentrazione plasmatica è governata da un **processo proporzionale e costante in termini percentuali**: a ogni intervallo di tempo, viene eliminata una frazione fissa della quantità residua di farmaco.
In forma differenziale, la relazione può essere espressa come: $$\frac{dC}{dt} = -kC$$La soluzione di questa equazione differenziale è proprio la funzione esponenziale vista sopra.
Questo modello matematico costituisce la base della **farmacocinetica di primo ordine** e permette di derivare numerosi altri parametri importanti, come la **vita media ($t_{1/2}$)**, la **clearance** e il **volume di distribuzione**, che vengono calcolati a partire da questa formulazione.
##### Significato della proporzionalità nella cintetica di primo ordine
Nel contesto della cinetica di primo ordine, la velocità di eliminazione del farmaco dipende dalla concentrazione plasmatica istantanea.  
Se, per esempio, nel plasma sono presenti 100 molecole e nell’unità di tempo ne viene eliminato il 50%, la concentrazione si riduce a 50.  
Se invece la concentrazione iniziale è di 200 molecole, la stessa frazione del 50% comporterà l’eliminazione di 100 molecole.
Il concetto fondamentale è quindi che **la velocità di eliminazione è sempre proporzionale alla concentrazione presente nel plasma in quel momento**.  
Tale comportamento si osserva sia nei processi di **assorbimento** sia in quelli di **eliminazione**, purché si tratti di processi di **cinetica di primo ordine**.
###### Costanza percentuale di eliminazione
Poiché la frazione eliminata è costante, la riduzione della concentrazione segue un andamento regolare.  
Ad esempio, se in ogni ora viene eliminato il 25% della quantità presente:
- partendo da 100 molecole, ne rimangono 75;
- partendo da 200 molecole, ne rimangono 150.

In entrambi i casi la percentuale di eliminazione è identica, ma la quantità assoluta di farmaco eliminata varia in base alla concentrazione di partenza.  
Questo comportamento è ciò che caratterizza la **cinetica di primo ordine** ed è ciò che rende prevedibile l’andamento della concentrazione plasmatica nel tempo.
### Connessione tra cinetica, emivita e parametri farmacocinetici
L’equazione del decadimento esponenziale costituisce la base per il calcolo di numerosi parametri farmacocinetici, tra cui la **vita media di eliminazione (t_{1/2})**.  
Tuttavia, prima di poter calcolare l’emivita, è necessario comprendere la relazione tra questa e altri due parametri fondamentali:
- il **volume di distribuzione ($V_{d}$)**;
- la **clearance (Cl)**.

L’emivita non è quindi un parametro indipendente: essa **dipende direttamente** dal volume di distribuzione e dalla clearance secondo la relazione: $$t_{1 / 2} = \frac{0.693 \times V_{d}}{Cl}$$Questo significa che variazioni nel volume di distribuzione o nella clearance influenzano in modo proporzionale la durata di permanenza del farmaco nell’organismo.
#### Distribuzione del farmaco e concetto di volume apparente
Quando un farmaco entra in circolo, la sua distribuzione nei tessuti **non è uniforme**.  
Ciò è dovuto alle differenze tra i vari distretti corporei, come:
- composizione lipidica o acquosa dei tessuti,
- grado di perfusione sanguigna,
- presenza di barriere biologiche o legami proteici.

Poiché nella realtà la distribuzione è eterogenea, in farmacologia si utilizza un **parametro teorico** chiamato **volume di distribuzione ($V_{d}$)** per descrivere come il farmaco si “disperde” nei compartimenti corporei.
È importante sottolineare che il **volume di distribuzione è un volume virtuale** o, più propriamente, un **volume di distribuzione apparente**, poiché non rappresenta un vero volume anatomico, ma una grandezza calcolata che riflette il rapporto tra la quantità di farmaco nell’organismo e la sua concentrazione plasmatica.
#### Misura e significato del volume di distribuzione
Il volume di distribuzione si determina in genere dopo che il farmaco ha raggiunto l’equilibrio di distribuzione, cioè quando le concentrazioni nei tessuti e nel plasma sono stabili.  
In questo momento è possibile prelevare un campione di sangue e calcolare il parametro.
Formalmente, il volume di distribuzione è definito come: $$V_{d} = \frac{\text{Dose}}{C_{0}}$$Le **unità di misura** più comuni sono:
- **mg/L** per concentrazioni plasmatiche,
- oppure **L/kg** se si normalizza rispetto al peso corporeo del paziente.

Il valore di $V_{d}$ consente di comprendere quanto estensivamente il farmaco si distribuisce nei tessuti:
- un **$V_d$ basso** indica che il farmaco resta prevalentemente nel compartimento plasmatico;
- un **$V_d$ alto** suggerisce una marcata distribuzione tissutale o un forte legame con compartimenti extravascolari.
#### Utilità e implicazioni del volume di distribuzione
Il volume di distribuzione è uno strumento concettuale che consente di superare il limite della distribuzione non uniforme del farmaco.  
Sebbene non rappresenti un valore fisico reale, esso permette di:
- stimare la concentrazione plasmatica in funzione della dose somministrata,
- comprendere la capacità del farmaco di penetrare nei tessuti,
- calcolare altri parametri farmacocinetici come la clearance e l’emivita.

Pertanto, il **volume di distribuzione apparente** è una delle misure più utili in farmacologia per descrivere il comportamento cinetico dei farmaci nell’organismo.
#### Significato farmacologico del volume di distribuzione (Vd)
Il **volume di distribuzione (Vd)** fornisce informazioni fondamentali sull’**accumulo del farmaco** nei tessuti e sulla sua **velocità di eliminazione**.  
L’organismo umano contiene, in media, circa **42 litri di acqua**, suddivisi nei principali compartimenti:
- **acqua plasmatica** (circa 3 litri),
- **liquido interstiziale** (circa 12 litri),
- **acqua intracellulare o citoplasmatica** (circa 27 litri).

La somma di questi compartimenti rappresenta il volume totale dei fluidi corporei, che costituisce la base teorica per interpretare i valori di volume di distribuzione.
Idealmente, quindi, ci si potrebbe aspettare che il valore massimo di Vd​ coincida con questo volume totale, cioè **circa 42 litri**. Tuttavia, nella pratica farmacocinetica, questa corrispondenza non si verifica sempre.
##### Volume di distribuzione apparente e valori estremi
In realtà, molti farmaci presentano valori di volume di distribuzione **molto più elevati** rispetto ai 42 litri corporei. Alcuni possono raggiungere valori di **400 o persino 700 litri**.  
Questo accade perché il volume di distribuzione non rappresenta un valore fisico reale, bensì un **volume apparente**, ossia un parametro matematico che riflette la tendenza del farmaco ad accumularsi nei tessuti piuttosto che rimanere nel plasma.
Farmaci con **Vd elevato** si accumulano in misura significativa nei tessuti, come nel **tessuto adiposo** o in altri distretti con elevata affinità, mentre la **concentrazione plasmatica risulta molto bassa**.
Poiché il farmaco è sequestrato nei tessuti, il rilascio di quest’ultimo nel sangue avviene lentamente, e di conseguenza la **velocità di eliminazione complessiva diminuisce**.
##### Meccanismo di rilascio dal tessuto al plasma
Quando la concentrazione plasmatica diminuisce, il gradiente di concentrazione favorisce il **rilascio graduale del farmaco dai tessuti al plasma**.  
Tuttavia, poiché il farmaco possiede una forte **affinità tessutale**, tale rilascio è **lento e progressivo**.  
Questo significa che, anche se il farmaco ritorna nel plasma, la sua **eliminazione complessiva** continua a essere **più lenta** rispetto a quella di un farmaco con scarso accumulo tessutale.
##### Volume di distribuzione basso e implicazioni plasmatiche
Quando il **volume di distribuzione è basso**, il farmaco rimane prevalentemente confinato nel **compartimento plasmatico**.
Ad esempio:
- Un Vd di 1-2L indica che il farmaco è quasi interamente nel plasma
- Un Vd di **circa 20L** suggerisce invece che il farmaco **attraversa facilmente le membrane cellulari**, distribuendosi anche nei fluidi extracellulari.
In generale, un Vd basso indica una concentrazione plasmatica elevata, e quindi un'eliminazione potenzialmente più rapida.
Tuttavia, come vedremo, questa regola non è sempre valida, poiché intervengono altri fattori, in particolare il **legame alle proteine plasmatiche**.
##### Relazione tra volume di distribuzione e velocità di eliminazione
Il legame tra volume di distribuzione e velocità di eliminazione è spiegato dal principio di **cinetica di primo ordine**, per cui la quantità eliminata per unità di tempo è **proporzionale alla concentrazione plasmatica**.  
Pertanto:
- se la concentrazione plasmatica è bassa (ad esempio in caso di accumulo tessutale), il farmaco viene eliminato lentamente;
- se la concentrazione plasmatica è alta (ad esempio con basso Vd), la velocità di eliminazione tende a essere più rapida.

La relazione matematica che lega i parametri è: $$t_{1 / 2} = \frac{0.693 \times V_{d}}{Cl}$$
Tuttavia, la velocità di eliminazione non dipende esclusivamente da $V_{d}$: il **legame alle proteine plasmatiche** può modificarla in modo significativo.
#### Ruolo del legame con le proteine plasmatiche
Un farmaco con **basso volume di distribuzione** si trova quasi interamente nel plasma. Tuttavia, ciò **non implica necessariamente** che venga eliminato rapidamente.  
Infatti, occorre considerare il grado di **legame alle proteine plasmatiche** (soprattutto albumina e α1-glicoproteina acida).
Quando un farmaco è **fortemente legato** alle proteine plasmatiche, la **frazione libera** (cioè la parte farmacologicamente attiva e eliminabile) è molto ridotta.  
Solo la frazione libera può essere:
- distribuita nei tessuti,
- metabolizzata,
- o eliminata per via renale o epatica.

Pertanto, se un farmaco è legato per il 98% alle proteine plasmatiche, solo il **2%** rappresenta la quota effettivamente disponibile per i processi di eliminazione.
##### Conseguenze del legame proteico sulla cinetica di eliminazione
Il forte legame farmaco-proteina rallenta il processo di eliminazione perché il farmaco viene **rilasciato lentamente** dalle proteine man mano che la quota libera diminuisce.  
Questo meccanismo è analogo a quanto avviene con l’affinità tessutale: in entrambi i casi, il farmaco rimane “intrappolato” in un compartimento (tessuto o proteina) e viene rilasciato progressivamente nel plasma
In termini pratici
- elevato legame proteico → eliminazione lenta;
- bassa frazione libera → emivita più lunga.

> NB, la frazione libera legata al farmaco è il complementare della frazione legata alla proteine plasmatiche.
##### Interpretazione complessiva e implicazioni
Il **volume di distribuzione** è dunque un parametro fondamentale, ma deve sempre essere interpretato **insieme al grado di legame proteico e alla clearance**.
In sintesi
- un **Vd elevato** indica un farmaco che si accumula nei tessuti, con **concentrazione plasmatica bassa** e **eliminazione lenta**;
- un **Vd basso** indica un farmaco prevalentemente plasmatico, con **concentrazione elevata** e **eliminazione potenzialmente più rapida**,  
    **ma solo se** la **quota libera non è fortemente ridotta dal legame proteico**;
- un **elevato legame alle proteine plasmatiche** può **rallentare l’eliminazione**, anche quando il farmaco è confinato nel plasma.
#### Determinazione del volume di distribuzione (Vd)
Il **volume di distribuzione (Vd)** è un parametro farmacocinetico fondamentale, poiché fornisce informazioni su come un farmaco si distribuisce all’interno dell’organismo dopo la somministrazione.  
In termini matematici, il volume di distribuzione si calcola come: $$V_{d} = \frac{D}{C_{p{0}}}$$Dove:
- $D$ è la **dose somministrata del farmaco**
- $C_{p0}$ è la **concentrazione plasmatica** del farmaco al **tempo zero**, ovvero nel momento in cui si è raggiunto l'equilibrio distributivo
##### Modalità di determinazione del Vd
Esistono **due modalità principali** per determinare il volume di distribuzione:
1. **Per estrapolazione**
2. **Per via indiretta**

Nel caso della **somministrazione endovenosa**, il calcolo risulta più semplice, poiché tutta la dose del farmaco entra immediatamente nel circolo sistemico, senza che intervengano processi di assorbimento.
##### Rappresentazione grafica e fase di equilibrio distributivo
Dopo la somministrazione endovenosa del farmaco, la sua concentrazione plasmatica varia nel tempo e può essere rappresentata graficamente.  
In genere, la curva presenta **una fase iniziale di distribuzione** e una successiva **fase di eliminazione**.
Nel grafico, tuttavia, spesso manca la **prima parte della curva**, cioè quella che rappresenta la fase di distribuzione (la discesa più ripida iniziale). Questa porzione corrisponde al momento in cui il farmaco passa rapidamente dal plasma ai vari compartimenti corporei.
Successivamente, una volta raggiunto l’**equilibrio distributivo**, la concentrazione plasmatica diminuisce solo per effetto dell’eliminazione. È in questa fase che si effettua l’estrapolazione per calcolare $$C_{p 0}$$
##### Esempio pratico di calcolo
Immaginiamo di somministrare per via endovenosa una dose di **200 mg** di un farmaco.  
Dopo una serie di **prelievi seriati** e la determinazione delle **concentrazioni plasmatiche** nel tempo, costruiamo il grafico della **concentrazione plasmatica (mg/L)** in funzione del **tempo (h)**.
Nel momento in cui la curva mostra di aver raggiunto l’equilibrio distributivo, si può effettuare la **estrapolazione** della retta di eliminazione fino all’intersezione con l’asse delle ordinate (asse y).  
Da questo punto, ricaviamo il valore di $C_{p 0}$, cioè la **concentrazione plasmatica a tempo zero**.
###### Applicazione numerica
Supponiamo che: 
- La **dose iniziale** sia $D = 200\text{mg}$
- La **concentrazione plasmatica al tempo zero** risulti $C_{p 0} = 10 \text{mg/L}$

Applicando la formula si avrà un volume di distribuzione di **20 litri**
###### Interpretazione del risultato
Considerando che il corpo umano dispone di circa **42 litri totali di acqua**, un valore di **20 litri** indica che il farmaco:
- si distribuisce facilmente nel **liquido interstiziale** (che bagna le cellule),
- **non tende ad accumularsi** nei tessuti,
- presenta una **buona distribuzione** generale.

In altre parole, un farmaco con $V_d = 20 \, \text{L}$ mostra un comportamento farmacocinetico equilibrato: non è confinato solo nel plasma, ma neppure si accumula eccessivamente nei tessuti.  
Questo significa che, da un punto di vista distributivo, **non comporta particolari problematiche cliniche**.
Con una dose invece di 2000mg e una concentrazione plasmatica a tempo 0 paria a 10mg/L si ottiene un volume di distribuzione di **200 litri**, che appare immediatamente superiore alla reale quantità di acqua presente nell’organismo umano (circa 42 litri).  
È evidente, quindi, che il valore non rappresenta un volume reale, bensì **un volume apparente**.
###### Significato del volume di distribuzione apparente
Il valore di $V_{d} = 200L$ non indica che nel corpo esistano effettivamente 200 litri di acqua.  
Piuttosto, esprime che il farmaco **si distribuisce nei tessuti in modo tale** che la sua concentrazione nei tessuti stessi è **molto maggiore** rispetto a quella nel plasma.
Un valore così elevato suggerisce che il farmaco:
- è **altamente lipofilo**,
- ha **tendenza all’accumulo** nei tessuti,
- e mostra una **bassa concentrazione plasmatica**.
##### Interpretazione concettuale del volume di distribuzione
Il **volume di distribuzione apparente** può essere definito come _la quantità di acqua nella quale il farmaco dovrebbe essere disciolto per raggiungere la stessa concentrazione osservata nel plasma_.  
In altri termini, rappresenta un **modello semplificato**, nel quale l’organismo viene considerato come un **unico compartimento acquoso omogeneo**, privo di differenze tra plasma, interstizio e cellule.
Concettualmente, il Vd​ “sostituisce” i vari tessuti con un equivalente volume d’acqua, azzerando le differenze di distribuzione tra compartimenti.  
Così, un valore di **200 litri** indica che servirebbero **200 litri d’acqua** per ottenere nel corpo una concentrazione tissutale uguale a quella plasmatica.
###### Volume di distribuzione elevato e accumulo tissutale
Un **Vd elevato** (come 200 L) segnala che gran parte del farmaco:
- si **accumula nei tessuti** o nel **tessuto adiposo**,
- oppure si **lega alle proteine tissutali** con elevata affinità.

Al contrario, quando il **volume di distribuzione è basso** (ad esempio 1–2 L), significa che:
- il farmaco **rimane confinato nel plasma**,
- e presenta una **bassa diffusione nei tessuti**.
#### Importanza della quota libera
È importante ricordare che le **misurazioni farmacocinetiche** si riferiscono sempre alla **quota libera** del farmaco, cioè alla frazione non legata alle proteine plasmatiche.  
Quando il farmaco mostra un **volume di distribuzione basso**, questo valore si riferisce alla quota libera circolante.
Pertanto, se un farmaco è fortemente legato alle proteine plasmatiche, il valore di Vd​ risulterà **basso** anche se, in realtà, gran parte della molecola è “imprigionata” nel plasma.  
In questi casi, la **distribuzione effettiva** nei tessuti è limitata, ma la **liberazione dal legame proteico** può essere lenta, influenzando anche la **velocità di eliminazione**.
#### Considerazioni sui compartimenti acquosi dell'organismo
Nel corpo umano sono presenti circa **42 litri di acqua totale**, suddivisi in:
- **Acqua plasmatica** (circa 3–4 L),
- **Liquido interstiziale** (circa 10–12 L),
- **Acqua intracellulare** (circa 25–28 L).

Questi rappresentano i **compartimenti fisiologici** in cui i farmaci si possono distribuire.  
Idealmente, un farmaco dovrebbe trovarsi in equilibrio tra questi compartimenti, ma molti farmaci **non rispettano** questa distribuzione teorica.
Quando, attraverso il calcolo, otteniamo valori di Vd​ **molto superiori ai 42 litri**, non significa che il calcolo sia errato.  
Il valore elevato riflette semplicemente il **grado di lipofilia** del farmaco o la sua **propensione all’accumulo** nei tessuti.
##### Interpretazione dei valori di volume di distribuzione
- **Vd basso (1–5 L)** → il farmaco è prevalentemente nel **plasma**, probabilmente **idrofilo**.
- **Vd intermedio (10–20 L)** → il farmaco si distribuisce anche nel **liquido interstiziale**.
- **Vd elevato (> 40–50 L)** → il farmaco si **accumula nei tessuti**, è **lipofilo** e può avere **emivita lunga**.

Tuttavia, un **Vd basso** non garantisce necessariamente una **rapida eliminazione**, poiché se il farmaco è fortemente **legato alle proteine plasmatiche**, la sua quota libera sarà ridotta e l’eliminazione avverrà più lentamente.
## Clearance: altro parametro fondamentale
### Definizione e significato
La **clearance (Cl)** è un parametro farmacocinetico che descrive l’**efficienza di eliminazione** di un farmaco dall’organismo.  
Essa rappresenta il **volume di plasma completamente “ripulito” dal farmaco nell’unità di tempo**.
Matematicamente, la clearance è definita come: $$Cl = K \times V_{d}$$Dove:
- $K$ è la **costante di eliminazione** del farmaco
- $V_{d}$: **volume di distribuzione**

Questa relazione è molto utile in farmacologia perché consente, conoscendo due dei tre parametri, di calcolare il terzo.  
In pratica, è un metodo rapido e largamente applicato per stimare la capacità dell’organismo di eliminare un farmaco.
### Relazione con la cinetica di primo ordine
Nella maggior parte dei casi, i farmaci seguono una **cinetica di eliminazione di primo ordine**, in cui una **frazione costante** della quantità di farmaco presente nell’organismo viene eliminata per unità di tempo.  
Questo implica che la velocità di eliminazione è **proporzionale alla concentrazione plasmatica** del farmaco.
La clearance, quindi, è un parametro cruciale per comprendere **quanto rapidamente** un farmaco viene eliminato e per correlare la **distribuzione** alla **velocità di eliminazione**.
### Calcolo della quantità di farmaco eliminata
Se conosciamo il valore della clearance, è possibile calcolare **la quantità di farmaco eliminata nell’unità di tempo**.  
Questa quantità è data dal prodotto tra la clearance e la concentrazione plasmatica del farmaco ($C_{p}$) 
Questa relazione indica che la **velocità di eliminazione** è direttamente proporzionale sia alla clearance che alla concentrazione plasmatica.  
Pertanto, se la concentrazione plasmatica aumenta, anche la quantità di farmaco eliminata per unità di tempo aumenta, pur mantenendo costante la frazione eliminata (tipica della cinetica di primo ordine).
### La cinetica di primo ordine
Nella **cinetica di primo ordine**, come detto, la quantità di farmaco eliminata per unità di tempo dipende dalla concentrazione presente.  
In ogni intervallo temporale viene eliminata una **percentuale costante** del farmaco, non una quantità fissa.
Per esempio, se in un determinato momento sono presenti 100 molecole e la frazione eliminata è del 20%, dopo un intervallo di tempo ne resteranno 80.  
Se invece ne fossero 200, verrebbero eliminate 40 (cioè sempre il 20%).  
Ciò rende il processo proporzionale alla concentrazione e garantisce un andamento **esponenziale decrescente** della concentrazione nel tempo.
#### Rappresentazione grafica della cinetica
Se rappresentiamo l’andamento della concentrazione plasmatica nel tempo su **un grafico semilogaritmico**, la curva di eliminazione di un farmaco con cinetica di primo ordine assume l’aspetto di una **retta decrescente**.
La **pendenza** di questa retta è proporzionale alla costante di eliminazione $K$.
Dal grafico è possibile determinare l’**intervallo di tempo necessario affinché la concentrazione plasmatica si riduca della metà**, ovvero l’**emivita (t₁/₂)** del farmaco.
### L'emivita 
L’**emivita** o **tempo di dimezzamento** rappresenta l’intervallo di tempo necessario affinché la concentrazione plasmatica del farmaco si riduca del 50%.
Nella cinetica di primo ordine, questo intervallo di tempo è **costante** e dipende esclusivamente dal valore della costante di eliminazione $K$.
La relazione tra emivita e costante di eliminazione è data da: $$t_{1 / 2} = \frac{0.693}{K}$$Questo significa che, più alta è la costante di eliminazione, più breve sarà l’emivita del farmaco, e viceversa.  
L’emivita costituisce quindi un parametro essenziale per comprendere la **velocità di eliminazione** di un farmaco dall’organismo e per stabilire gli **intervalli di somministrazione** ottimali.
#### Cinetica di primo ordine e indipendenza dalla concentrazione iniziale
Nella **cinetica di eliminazione di primo ordine**, il tempo necessario per dimezzare la concentrazione di un farmaco è **indipendente dalla concentrazione iniziale**.  
Questo significa che, se per passare da 100 a 50 molecole serve un minuto, lo stesso tempo sarà necessario per passare da 200 a 100 molecole.  
Il processo segue infatti una legge esponenziale, nella quale **una frazione costante del farmaco** viene eliminata per unità di tempo, indipendentemente dalla quantità assoluta presente.
In altre parole, il tempo richiesto affinché la concentrazione si riduca del 50% rimane invariato, a prescindere dal punto di partenza.  
Questo concetto è fondamentale per comprendere il comportamento dell’**emivita farmacocinetica**.
##### Equazione della cinetica di eliminazione
L’andamento della concentrazione plasmatica nel tempo, in condizioni di cinetica di primo ordine, può essere descritto dall’equazione generale: $$C_{t} = C_{0} \cdot e^{-kt}$$Da questa equazione è possibile derivare il valore dell’**emivita (t₁/₂)**, ossia il tempo necessario affinché la concentrazione plasmatica si riduca del 50%.
Si ottiene quindi la relazione: $$t_{1 / 2} = \frac{0.693}{K}$$La costante **0,693** è il logaritmo naturale di 2, e rappresenta il fattore matematico che lega la velocità di eliminazione del farmaco alla sua emivita.
#### Significato dell'emivita
L’**emivita** è un parametro che **non dipende dalla concentrazione iniziale del farmaco**, ma riflette **l’efficienza dei processi di eliminazione** dell’organismo.  
Essa dipende esclusivamente dalle condizioni funzionali degli **organi deputati all’eliminazione**, come il **rene** e il **fegato**.
- **Farmaci con emivita breve** vengono eliminati rapidamente.
- **Farmaci con emivita lunga** permangono più a lungo nell’organismo.

In farmacologia clinica, l’emivita può variare in modo considerevole: alcuni farmaci hanno un’emivita di pochi minuti, altri di ore, giorni o addirittura settimane.  
Questo parametro è quindi determinante nella definizione degli **intervalli di somministrazione** e dei **dosaggi terapeutici**.
#### Effetti delle alterazioni funzionali sull'emivita
Quando gli organi responsabili dell’eliminazione — in particolare **rene** e **fegato** — presentano una ridotta funzionalità, l’emivita del farmaco tende ad **aumentare**.  
Ad esempio, in caso di **insufficienza renale**, un farmaco eliminato prevalentemente in forma immodificata per via renale richiederà **più tempo per essere smaltito**.
Questo accade perché la capacità di eliminazione per unità di tempo diminuisce.  
Il risultato è che, pur eliminandosi sempre una **frazione costante** della quantità presente, **occorre più tempo** per ridurre la concentrazione del 50%.
#### Esempio di allungamento dell'emivita in condizioni patologiche
Si consideri un farmaco presente nell’organismo in una quantità di **200 molecole**.  
In condizioni normali, se la sua emivita è di **1 ora**, dopo un’ora la concentrazione scenderà da 200 a 100 molecole.
Tuttavia, se il paziente presenta un’insufficienza renale, la capacità di eliminazione si riduce.  
In questo caso, per eliminare la stessa frazione (50%), **non basterà più un’ora**, ma potrebbero servire **due ore**.
Matematicamente, la frazione di eliminazione rimane invariata (50%), ma il **tempo necessario per raggiungere tale riduzione aumenta**.  
Si dice quindi che **l’emivita si allunga**.
##### Implicazioni cliniche
L’allungamento dell’emivita ha conseguenze cliniche rilevanti.  
Quando un paziente presenta **insufficienza renale o epatica**, il dosaggio dei farmaci deve essere **ridotto** o **spaziato nel tempo**, per evitare accumuli e tossicità.
Questo principio si fonda sul fatto che, anche se la percentuale di eliminazione per unità di tempo resta costante, **la velocità assoluta di eliminazione diminuisce** a causa della ridotta funzionalità d’organo.
La frazione rimane quindi la stessa (50%), ma l'intervallo di tempo necessario per raggiungere tale riduzione si **prolunga**.
Quando la funzionalità degli organi di eliminazione, come **rene** o **fegato**, risulta compromessa, l’**emivita del farmaco** tende ad **aumentare**.  
Questo significa che il tempo necessario per eliminare una stessa frazione del farmaco (generalmente il 50%) diventa più lungo.
Ad esempio, se in condizioni normali un farmaco impiega **1 ora** per dimezzare la sua concentrazione plasmatica, in presenza di una compromissione renale o epatica potrà richiedere **2 o 3 ore**.  
Il principio fondamentale resta lo stesso: la **percentuale eliminata** per unità di tempo (50%) **non cambia**, ma **si allunga il tempo necessario** per raggiungere quella riduzione.
###### Rischi di tossicità e necessità di riduzione della dose
L’allungamento dell’emivita comporta che le **concentrazioni plasmatiche del farmaco** rimangano elevate per più tempo.  
Di conseguenza, può verificarsi un **accumulo** del principio attivo, con il rischio di raggiungere **livelli tossici**.  
Ciò espone il paziente a **effetti avversi** o **collaterali** potenzialmente gravi.
Per evitare questi rischi, la strategia terapeutica prevede di **ridurre la dose somministrata** o **aumentare l’intervallo di somministrazione**.  
In questo modo, si compensa il rallentamento dei processi di eliminazione e si mantiene la concentrazione plasmatica del farmaco entro valori terapeutici sicuri.
Ridurre la dose non modifica la cinetica del farmaco (che resta di primo ordine), ma **bilancia l’effetto dell’allungamento dell’emivita** dovuto al malfunzionamento dell’organo eliminante.
###### Significato dell'emivita: intervallo di tempo tra due punti di concentrazione
L’emivita rappresenta il **tempo che separa due punti di concentrazione plasmatica**, in cui il secondo valore è la **metà del primo**.  
Quando questo intervallo si allunga, significa che la capacità dell’organismo di eliminare il farmaco è ridotta.
Visivamente, si può immaginare un grafico concentrazione-tempo in cui la curva di eliminazione si “appiattisce”:  
l’intervallo temporale tra due punti successivi di dimezzamento (ad esempio, da 200 a 100, poi da 100 a 50, ecc.) diventa progressivamente più ampio.
Questo fenomeno è ciò che intendiamo quando diciamo che **l’emivita si allunga**.
###### Cause dell'allungamento dell'emivita
Le **alterazioni patologiche degli organi deputati all’eliminazione**, cioè **rene** e **fegato**, sono le principali cause dell’aumento dell’emivita.  
In presenza di tali condizioni, il tempo necessario per eliminare il 50% del farmaco cresce rispetto a quanto avviene in un soggetto sano.
Questa variazione determina un **prolungamento degli effetti farmacologici**:
- In alcuni casi, ciò può risultare **vantaggioso**, ad esempio se si desidera mantenere un effetto terapeutico più a lungo.
- Tuttavia, più spesso, può essere **pericoloso**, poiché la concentrazione plasmatica rimane elevata e può indurre **tossicità sistemica**.
##### Metabolismo ed eliminazione: fegato e rene
L’eliminazione dei farmaci è il risultato dell’**insieme di due processi**:
1. **Metabolismo**, che avviene principalmente nel **fegato**.
2. **Escrezione**, che avviene soprattutto attraverso il **rene**.

Il fegato **biotrasforma** il farmaco producendo **metaboliti**, spesso **inattivi** dal punto di vista farmacologico.  
Questi metaboliti vengono poi **eliminati nelle urine** (nella maggior parte dei casi) o, più raramente, tramite la **bile** o altre vie di escrezione.
Tuttavia, il rene non elimina soltanto i metaboliti inattivi, ma anche una **quota di farmaco immodificato**, cioè **non metabolizzato**.  
Ciò accade perché il sangue trasporta il farmaco sia al fegato (dove avviene il metabolismo) sia al rene (dove può essere eliminato in forma invariata).
###### Differenze tra insufficienza renale e epatica
- In caso di **insufficienza renale**, il problema principale è la **riduzione dell’eliminazione del farmaco immodificato**.  
    Questo tipo di farmaco, non essendo stato metabolizzato, **mantiene la sua attività farmacologica** e tende ad accumularsi nel plasma, prolungando gli effetti terapeutici e aumentando il rischio di tossicità.
- In caso di **insufficienza epatica**, invece, il farmaco **non viene metabolizzato correttamente**.  
    Di conseguenza, la quota di farmaco **attivo e immodificato** che ritorna in circolo aumenta ulteriormente, prolungando ancora di più la sua permanenza nel sangue.

È importante sottolineare che il rene **non smette di eliminare i metaboliti** forniti dal fegato, ma riduce la sua capacità di eliminare la **quota immodificata di farmaco**.  
Ed è proprio questa frazione, ancora farmacologicamente attiva, che può determinare un **accumulo plasmatico pericoloso**.
##### Implicazioni cliniche e gestione del dosaggio
In entrambi i casi — **insufficienza renale o epatica** — si verifica un **allungamento dell’emivita** del farmaco.  
Il tempo necessario per eliminare il 50% della concentrazione plasmatica aumenta rispetto alla condizione fisiologica.
Esempio
- In condizioni normali, per eliminare il 50% di un farmaco (ad esempio, 100 molecole su 200) può servire **1 ora**.
- In caso di insufficienza renale o epatica, per eliminare la stessa quantità, possono servire **2 o 3 ore**.

Per compensare questo effetto, si **riduce il dosaggio del farmaco** o si **aumenta l’intervallo di somministrazione**, al fine di evitare accumulo e tossicità.