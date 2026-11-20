# Principi di conservazione e bilancio dell'energia
Le equazioni di bilancio derivano dai principi di conservazione, fondamentali per lo studio dei fenomeni di trasporto. Tuttavia, in questo contesto, non ci concentreremo sulle equazioni che descrivono la conservazione dell'energia nel suo complesso, ma esclusivamente su quelle che riguardano l'energia meccanica.
In determinate condizioni sperimentali, si può considerare solo la parte dell'energia totale che si manifesta come energia meccanica, ovvero:
- **Energia dovuta alla pressione**, che permette il movimento di un fluido in un tubo a causa di una differenza di pressione.
- **Energia potenziale gravitazionale**, associata alla variazione di altezza del fluido rispetto a una superficie di riferimento.
- **Energia cinetica**, legata alla velocità del fluido.
## Ipotesi di lavoro
L'equazione dell'energia meccanica si basa su alcune ipotesi fondamentali
1. Il fluido **non scambia lavoro** con l'ambiente circostante.
2. Il fluido **non scambia energia termica** con l'ambiente.
3. Il fluido è **in regime stazionario**, ossia le grandezze che lo descrivono non variano nel tempo.
4. Il fluido è **incomprimibile**, il che significa che la sua densità rimane costante.
5. Il sistema è **isotermo**, cioè la temperatura non cambia significativamente.
Una condizione particolarmente restrittiva è quella dell'**assenza di viscosità**. Nella realtà, ogni fluido ha una certa viscosità e quindi dissipa parte dell'energia durante lo scorrimento in un tubo. Tuttavia, in molti casi pratici, questa dissipazione può essere trascurata per ottenere una descrizione semplificata del fenomeno.
## Formulazione euleriana dell'equazione di bilancio
Quando si studia il trasporto di un fluido, l'equazione di bilancio viene formulata in termini **euleriani**, ovvero definendo un volume di controllo attraverso il quale il fluido scorre.
Nei problemi di trasporto di materia, possiamo scrivere il bilancio rispetto a:
- **Un volume di controllo infinitesimo**, ottenendo un'equazione differenziale che descrive localmente il comportamento del sistema.
- **Un volume finito**, nel qual caso le variabili possono variare solo nel tempo, ma non nello spazio.
Quando il bilancio è scritto su un volume finito, si parla di **equazione di bilancio macroscopica**. Questo approccio è esattamente quello utilizzato per derivare l’**equazione di Bernoulli**, che rappresenta un bilancio di energia meccanica su un volume finito coincidente con il fluido in movimento.
### Equazione di bilancio dell'energia meccanica
Scrivendo l’equazione di bilancio per un sistema in regime stazionario e senza dissipazioni, otteniamo che la variazione di energia meccanica è data dalla somma delle variazioni di energia cinetica, energia potenziale e **energia di flusso** (o energia di pressione).
In termini matematici, questa equazione è espressa come: $$\frac{v_{1}^2}{2}+gz_{1} + \frac{p_{1}}{\rho} = \frac{v_{2}^2}{2}+gz_{2}+\frac{p_{2}}{\rho}$$Dove:
- $v$ è la velocità del fluido
- $g$ è l'accelerazione di gravità
- $z$ è la quota (altezza)
- $p$ è la pressione
- $\rho$ è la densità del fluido
Poiché il sistema è **stazionario**, non vi sono variazioni nel tempo: l’energia totale che entra nel sistema è uguale a quella che esce.
#### Interpretazione dei termini e omogeneità dimensionale
Nell’applicazione dell’equazione di Bernoulli, possiamo riscrivere i termini in diverse forme a seconda dell’interpretazione fisica che vogliamo dare:
1. **In termini di energia**: ogni termine ha le dimensioni di un’energia per unità di massa.
2. **In termini di altezza** (_head form_): ogni termine è espresso in metri.
3. **In termini di pressione**: ogni termine è dimensionalmente una pressione.
In ogni caso, affinché l’equazione sia valida, i termini devono essere **dimensionalmente omogenei**, ossia appartenere alla stessa unità di misura.
## Equazione di Bernoulli e suoi limiti
L'equazione di Bernoulli è uno strumento utile per analizzare il comportamento dei fluidi in movimento, ma si basa su ipotesi semplificative che ne limitano l'applicabilità ai soli casi ideali. Tuttavia, in molti contesti pratici, i fluidi reali non rispettano tali condizioni, in quanto dissipano energia a causa dell'attrito viscoso sia tra gli strati fluidi interni sia con le superfici solide circostanti.
Per tenere conto di queste dissipazioni, l'equazione di Bernoulli può essere modificata, seppur in maniera approssimata. La sua versione estesa per i fluidi reali viene formulata attraverso un **bilancio macroscopico dell'energia**, ovvero una stima globale dell'energia che viene ceduta o acquisita dal fluido nel sistema, senza considerare le variazioni locali lungo l'asse del condotto.
### Bilancio macroscopico e lavoro sul fluido
Quando si considera un fluido reale, l'energia può essere modificata da diversi fattori, tra cui:
1. **Il lavoro di un dispositivo esterno**: ad esempio, una turbina che estrae energia dal fluido o una pompa che gli conferisce energia.
2. **Le perdite per attrito viscoso**: l'energia dissipata nel fluido a causa della viscosità.
Nel bilancio macroscopico, si calcola l'energia complessiva trasferita al fluido, senza analizzare dettagliatamente come essa venga distribuita lungo il sistema. Per questo motivo, i fenomeni dissipativi vengono trattati come parametri **concentrati**, piuttosto che distribuiti lungo il fluido.
Lavorando con il **bilancio macroscopico**, il termine relativo al lavoro svolto dal fluido sull'ambiente è generalmente considerato con segno negativo, mentre il lavoro svolto dall'ambiente sul fluido è positivo. Questo significa che:
- Se un fluido perde energia, essa viene ceduta all'ambiente circostante.
- Se un fluido guadagna energia, l’ambiente circostante gli ha fornito lavoro.
### Dissipazione dell'energia e perdite per attrito viscoso
L'attrito viscoso è il principale responsabile della dissipazione di energia in un fluido reale. Questa energia persa non è più disponibile per promuovere il movimento del fluido e, quindi, deve essere inclusa nel bilancio energetico con segno negativo. In altre parole, la dissipazione riduce l'energia utile del fluido.
Per gestire queste perdite nel calcolo, si utilizza una formulazione analoga a quella vista nell'equazione di Bernoulli, esprimendo l'energia dissipata **per unità di massa** o **per unità di volume**.
#### Efficienza delle pompe e delle turbine
Un aspetto importante da considerare è che dispositivi come **pompe e turbine** non operano con un’efficienza unitaria. Questo significa che:
- L’energia fornita da una pompa al fluido non coincide con l'energia elettrica che paghiamo per alimentarla, perché parte di essa viene dissipata nei meccanismi interni della pompa.
- Le turbine, analogamente, non riescono a convertire tutta l’energia del fluido in energia utile, poiché anch’esse subiscono perdite meccaniche.
Pertanto, quando si calcola il bilancio energetico di un fluido, è fondamentale tenere conto dell'efficienza dei dispositivi coinvolti nel processo di trasporto.
Il concetto chiave da considerare è il rendimento energetico dei sistemi di pompaggio e la dissipazione di energia nei fluidi in movimento all'interno di una tubazione. Quando si utilizza una pompa per trasferire un fluido, non tutta l’energia fornita alla pompa viene effettivamente trasferita al fluido. Questo perché il rendimento della pompa è sempre inferiore al 100%, spesso attestandosi intorno al 50-60%. In altre parole, parte dell’energia fornita alla pompa viene persa a causa di inefficienze meccaniche e dissipazione termica.
### Efficienza della pompa e energia effettivamente trasferita
L’energia utile che la pompa trasferisce al fluido è inferiore rispetto all’energia totale assorbita dal sistema. Se si vuole determinare quanta energia è stata effettivamente impiegata, si può misurare il consumo elettrico della pompa durante un intervallo di tempo. Questa energia assorbita sarà sempre maggiore di quella trasferita al fluido.
Tuttavia, oltre all’energia fornita dalla pompa, c’è un altro fattore critico da considerare: la dissipazione di energia lungo il percorso del fluido. Questa dissipazione avviene a causa degli attriti interni al fluido stesso e tra il fluido e le pareti della tubazione.
### Dissipazione energetica nel sistema di tubazioni
L’energia persa per attrito può essere suddivisa in due contributi principali:
1. **Perdite distribuite:** avvengono lungo tutto il tratto della tubazione e dipendono dalla viscosità del fluido e dalla rugosità delle pareti interne del tubo. Anche in una tubazione dritta e a sezione costante, il fluido dissipa energia mentre scorre.
2. **Perdite concentrate:** si verificano nei punti in cui la geometria del sistema cambia improvvisamente, come nelle curve, nei gomiti, nelle variazioni di diametro e nelle giunzioni tra tubi di dimensioni diverse. Questi elementi provocano turbolenze e variazioni nella velocità e direzione del fluido, aumentando le perdite di energia.
Ad esempio, in un impianto di irrigazione, l’acqua non scorre in un tubo perfettamente rettilineo e uniforme, ma attraversa adattatori, curve e restringimenti, ognuno dei quali introduce una resistenza aggiuntiva al flusso. In questi punti, l’energia viene dissipata, riducendo l’efficienza del trasporto del fluido.
### Impatto sulla progettazione degli impianti
Per minimizzare le perdite di energia e ottimizzare il rendimento del sistema, è fondamentale considerare questi fattori nella progettazione di un impianto idraulico. La scelta di materiali con una bassa rugosità, la riduzione del numero di curve e la selezione di pompe con elevata efficienza sono strategie chiave per migliorare le prestazioni complessive del sistema.
### Dissipazione dell'energia nei sistemi di trasporto dei fluidi
Nei sistemi di trasporto fluidi, l'energia viene dissipata a causa della resistenza opposta al movimento del fluido. Questa dissipazione può essere suddivisa in due categorie principali: **dissipazioni maggiori** e **dissipazioni minori**.
#### Dissipazioni maggiori e minori
Le **dissipazioni maggiori** derivano dallo scorrimento del fluido in tubazioni rettilinee a sezione uniforme. Queste perdite dipendono dal **regime di flusso** e dalla **rugosità interna delle pareti del tubo**. Più elevata è la velocità del fluido e maggiore è la rugosità delle pareti, più energia viene dissipata.
Le **dissipazioni minori**, invece, sono associate a discontinuità locali nel sistema, come curve, raccordi, valvole e restringimenti del diametro del tubo. Questi elementi disturbano il flusso e causano perdite di energia aggiuntive.
#### Influenza della velocità e del regime di flusso
La velocità del fluido ha un ruolo chiave nella dissipazione dell'energia. In generale, **l'energia dissipata non è proporzionale alla velocità, ma al suo quadrato**. Questo perché la maggior parte dell'energia utilizzata per trasportare un fluido è sotto forma di energia cinetica.
L'**esperimento di Reynolds** ha mostrato come il comportamento del fluido cambi a seconda del valore del **numero di Reynolds**. Questo numero permette di distinguere due regimi di flusso:
- **Regime laminare**: il profilo di velocità del fluido è parabolico e l'energia si dissipa in maniera controllata.
- **Regime turbolento**: il profilo di velocità è più uniforme e la dissipazione energetica è molto maggiore.
#### Lavoro di Reynolds e la misurazione delle perdite di energia 
Reynolds, con i suoi esperimenti, ha studiato la dissipazione dell’energia in un fluido in movimento dentro una tubazione, misurando le **perdite di carico**. Queste perdite possono essere espresse come **differenza di pressione**, poiché l'equazione di Bernoulli lega l'energia dissipata alla pressione e alla velocità del fluido.
Reynolds trovò che le perdite di carico erano **proporzionali alla lunghezza del tubo divisa per il diametro** e all’**energia cinetica del fluido**. L'energia dissipata può essere calcolata con la formula: $$\Delta P = f \cdot \frac{L}{D} \cdot \frac{1}{2}\rho v^2$$Dove:
- $f$ è il **coefficiente di attrito**
- $L$ è la lunghezza del tubo
- $D$ è il diametro del tubo
- $\rho$ è la densità del fluido
- $v$ è la velocità media del fluido
#### Coefficiente di attrito e abbaco di moody
Il **coefficiente di attrito** $f$ è un parametro fondamentale per stimare le perdite di carico. Questo coefficiente dipende principalmente dal **numero di Reynolds** e dalla **rugosità relativa del tubo**.
Un contributo significativo alla determinazione di $f$ è stato dato da Moody, che ha realizzato un **abbaco** (il diagramma di Moody) per rappresentare graficamente i valori del coefficiente di attrito in funzione del numero di Reynolds e della rugosità del tubo.
Storicamente, il coefficiente di attrito è stato definito in modo leggermente diverso da due scienziati: **Darcy** e **Fanning**. In particolare:
- Il coefficiente di **Darcy-Weisbach** è quattro volte più grande rispetto a quello di **Fanning**.
- È essenziale utilizzare il coefficiente corretto a seconda della formula e della tabella di riferimento, poiché un errore potrebbe portare a differenze significative nel calcolo dell’energia dissipata.
#### Dipendenza dal regime di moto e rugosità relativa
Il comportamento del fluido in un condotto dipende fortemente dal regime di moto. Se il moto è turbolento, entra in gioco un altro fattore fondamentale: la **rugosità relativa** del tubo. Questa grandezza si esprime come il rapporto tra la rugosità assoluta della superficie interna del tubo e il diametro del tubo stesso.
Più elevata è la rugosità rispetto al diametro del tubo, più il fluido percepisce la presenza delle asperità, influenzando la dissipazione di energia. Se invece il diametro è molto grande rispetto alle asperità della superficie, l’effetto della rugosità diventa trascurabile.
#### Diagrammi e coefficienti di attrito
Per analizzare l’influenza della rugosità e della velocità sul moto del fluido, sono stati sviluppati **diagrammi sperimentali**, come il celebre _abbaco di Moody_. Questi grafici riportano il coefficiente di attrito in funzione del numero di Reynolds e della rugosità relativa, permettendo di stimare con precisione la perdita di carico.
In ambito ingegneristico, esistono due principali formulazioni per il coefficiente di attrito:
- **Fattore di attrito di Darcy**, utilizzato nel sistema europeo.
- **Fattore di attrito di Fanning**, più diffuso nel sistema anglosassone.
Attenzione: i due coefficienti non sono identici, ma differiscono per un fattore 4. Utilizzare la tabella sbagliata può portare a errori significativi nel calcolo della dissipazione di energia.
#### Determinazione della perdita di carico
Per stimare la perdita di carico, si procede nel seguente modo:
1. **Determinare la velocità** del fluido a partire dalla portata.
2. **Calcolare il numero di Reynolds** usando velocità, densità e viscosità.
3. **Entrare nel diagramma di Moody**, individuando il coefficiente di attrito corrispondente.
4. **Inserire il coefficiente di attrito nella formula della perdita di carico**, che tiene conto dell’energia cinetica del fluido e della geometria del tubo.
Questo approccio consente di calcolare la dissipazione di energia in forma di perdita di carico, misurata come **differenza di pressione o differenza di quota**.
#### Influenza della perdita di carico sul moto del fluido
Un aumento della perdita di carico non significa che il fluido si fermi completamente. Infatti, il sistema si autoregola modificando la velocità del fluido per compensare l’energia dissipata.
Tuttavia, in alcuni casi particolari, il fluido **può fermarsi**. Questo accade quando il comportamento reologico del fluido non è quello di un **fluido newtoniano**, come nel caso dell’acqua.
#### Flussi non newtoniani e comportamento reologico
Le equazioni viste finora sono valide per fluidi newtoniani, in cui la viscosità rimane costante al variare dello sforzo di taglio. Ma esistono fluidi più complessi, detti **fluidi strutturati**, come:
- **Dentifrici**, che necessitano di una soglia minima di sforzo per iniziare a scorrere.
- **Sangue**, la cui viscosità dipende dalla concentrazione di cellule e proteine.
Nel caso di fluidi non newtoniani, il loro comportamento è descritto da relazioni più complesse, come la **legge di potenza**, che esprime lo sforzo di taglio in funzione del gradiente di velocità.
##### Verso il comportamento reologico del sangue
Nella prossima lezione approfondiremo il comportamento del **sangue**, che rappresenta un esempio tipico di fluido strutturato. A differenza dell’acqua, la sua viscosità non è costante, ma varia in base alla velocità di scorrimento e alla presenza di elementi corpuscolati. Questa caratteristica influenza la dinamica del flusso sanguigno nei vasi e le perdite di carico associate.
#### Parametri meccanici dei materiali
Quando si analizzano i materiali, uno dei parametri meccanici fondamentali che li caratterizza è lo **sforzo di resa** (_yield stress_). Questo parametro descrive il punto in cui il materiale inizia a deformarsi in modo permanente sotto l'azione di una forza applicata. È importante riconoscere che i corsi di studio non sono compartimenti stagni: le conoscenze acquisite in un ambito si intersecano continuamente con quelle di altri settori dell’ingegneria.
##### I fluidi con sforzo di resa: il caos del sangue e dei dentifrici
Alcuni fluidi non iniziano a scorrere immediatamente quando viene applicata una forza, ma necessitano di un certo valore minimo di sforzo affinché si verifichi il movimento. Tra questi fluidi vi sono il **sangue** e materiali più semplici come i **dentifrici**. Se non viene applicata una forza sufficiente, il fluido resta immobile, proprio come avviene per il dentifricio all’interno del suo tubetto: finché non si esercita una pressione adeguata, il fluido non esce.
Un esempio noto è quello delle pubblicità del ketchup Heinz, dove il prodotto scende molto lentamente dal contenitore. Questo comportamento è caratteristico di fluidi con sforzo di resa, che necessitano di un'energia iniziale per avviare il flusso.
##### Importanza della partecipazione attiva nello studio
Per comprendere a fondo questi fenomeni, è essenziale un atteggiamento attivo nello studio. La comprensione progressiva dei concetti è fondamentale, poiché concetti non assimilati in una fase iniziale diventano difficili da recuperare successivamente.
##### Perdite di carico e modifica dell'equazione di Bernoulli
Quando si analizzano i sistemi di fluidodinamica, è necessario considerare le **perdite di carico**, ovvero la dissipazione di energia che si verifica durante il moto di un fluido all'interno di un tubo. Per tenerne conto, l’equazione di Bernoulli viene modificata per includere questi effetti. Le perdite di carico si suddividono in:
- **Perdite di carico distribuite**, che si verificano lungo l’intera lunghezza della tubazione;
- **Perdite di carico concentrate**, che si localizzano in punti specifici della tubazione, come curve, valvole o restringimenti;
- **Perdite di carico minori**, che dipendono da singole discontinuità nel sistema.
In tutti i casi, la perdita di carico può essere espressa come una **caduta di quota piezometrica** o come una **differenza di pressione**.
##### Coefficienti di proporzionalità e perdite di carico
Per correlare la perdita di energia all'energia cinetica del fluido, si introduce un **coefficiente di proporzionalità**, che assume diverse denominazioni a seconda del contesto:
- Nel caso delle perdite di carico distribuite, la geometria dei tubi è presa in considerazione attraverso il **numero di Reynolds** e il **rapporto lunghezza-diametro**;
- Per le perdite di carico concentrate, la geometria della specifica parte dissipativa viene direttamente incorporata nel coefficiente di proporzionalità.
Il coefficiente di proporzionalità viene denominato in modi diversi:
- **Coefficiente di Kavamura (K)** quando la perdita è espressa in termini di quota piezometrica;
- **Coefficiente di perdita di pressione (PLC)** quando si considera la pressione.
##### Stima dei coefficienti e uso delle tabelle empiriche
L'unico modo per stimare con precisione questi coefficienti è fare riferimento a **tabelle empiriche**, che riportano valori sperimentali per diverse configurazioni geometriche. Le tabelle mostrano come la dissipazione varia in base alla forma della tubazione:
- Un angolo di **90° raccordato** avrà una certa dissipazione, mentre un angolo di **90° non raccordato** avrà un comportamento completamente diverso;
- Elementi come curve, raccordi a U o raccordi a T presentano coefficienti di dissipazione distinti.
Per una corretta analisi, è fondamentale selezionare la tabella appropriata e individuare la forma della tubazione corrispondente al sistema in esame.
#### Interpretazione e lettura delle tabelle di perdita di carico
Le tabelle fornite permettono di stimare le perdite di carico attraverso diversi parametri. In particolare, esse suggeriscono metodi per calcolare la perdita di quota in base a espressioni specifiche. Alcune di queste tabelle contengono il coefficiente di Kavamura, che può essere stimato attraverso formule predefinite, includendo i campi di applicazione in termini di geometria del dispositivo e velocità del fluido.
##### Cause della dissipazione di energia nei fluidi
La dissipazione di energia si verifica in diverse situazioni, come nel caso di tubi con angoli di 90 gradi non raccordati o in presenza di variazioni di sezione. Ad esempio, se un tubo è collegato al fondo di un serbatoio anziché posizionato lateralmente, si genera una resistenza aggiuntiva a causa del rapido passaggio del fluido da una sezione ampia a una più ristretta. Questo fenomeno porta a dissipazione energetica localizzata, influenzata dalla velocità del fluido e dalla geometria del sistema.
##### Numero di Reynolds e bilancio delle forze nei fluidi
Il numero di Reynolds è un parametro fondamentale per confrontare le forze inerziali e le forze viscose a cui è soggetto un fluido. Secondo la seconda legge della dinamica di Newton, una forza netta applicata a un corpo ne modifica la velocità in modo proporzionale. Allo stesso modo, in un fluido, la viscosità si oppone al moto, creando una resistenza anche in condizioni di flusso stazionario.
Quando un fluido si sposta attraverso sezioni di tubo con geometrie diverse, subisce effetti legati sia alla viscosità che all’inerzia. Se la velocità del fluido è elevata, le forze inerziali prevalgono su quelle viscose, impedendo al fluido di seguire perfettamente i contorni del condotto. Questo fenomeno porta alla formazione di discontinuità nel flusso e alla creazione di una **vena contratta**.
##### Effetti della vena contratta e applicazione del principio di Bernoulli
Quando un fluido passa da un condotto largo a uno più stretto, può verificarsi una separazione del flusso dovuta all'inerzia del fluido stesso. In queste condizioni, la dimensione effettiva del canale attraverso cui scorre il fluido diventa più piccola di quella geometrica del tubo, generando la cosiddetta vena contratta.
Applicando l’equazione di Bernoulli, si osserva che:
- La riduzione della sezione provoca un aumento della velocità del fluido (per il principio di continuità).
- Se la velocità aumenta, la pressione diminuisce.
Questo effetto è di particolare rilevanza nei sistemi di trasporto dei fluidi e deve essere considerato nel calcolo delle perdite di carico concentrate.
#### Variazione della pressione nella vena contratta
Quando il fluido attraversa la vena contratta, la pressione diminuisce a causa dell’aumento della velocità. Tuttavia, una volta superata questa zona, la sezione si espande nuovamente, la velocità si riduce e la pressione torna ad aumentare. Questo può sembrare controintuitivo, poiché ci si aspetterebbe che la pressione continui a diminuire per via della dissipazione di energia.
##### Problema del riflusso del fluido
A causa di questa variazione di pressione, il fluido vicino alle pareti del tubo può invertire il proprio moto, scorrendo in direzione opposta rispetto al fluido al centro del condotto. Questo fenomeno è dovuto alla maggiore pressione presente subito dopo la vena contratta, che spinge il fluido nelle zone adiacenti all’indietro, generando vortici.
##### Distacco della vena fluida
Quando il fluido non riesce più a seguire il profilo del condotto a causa della differenza di pressione, si ha il distacco della vena fluida. Questo comporta la formazione di zone di ricircolo, in cui il fluido rimane intrappolato generando vortici. L’energia persa in questo processo viene dissipata sotto forma di calore, riducendo l’efficienza del sistema.
##### Riduzione della dissipazione energetica
Per limitare questi effetti, è possibile ottimizzare la geometria del condotto, eliminando spigoli vivi e aumentando il raggio di curvatura. Un maggiore raggio di curvatura rispetto al diametro del tubo consente al fluido di seguire più facilmente il profilo del condotto, riducendo la dissipazione di energia e migliorando l’efficienza del sistema.
##### Importanza delle tabelle di coefficienti
Le tabelle riportano i valori dei coefficienti di dissipazione dell’energia, permettendo di stimare le perdite di carico nei diversi sistemi. Consultare questi dati consente di progettare condotti con geometrie ottimali, riducendo la dissipazione di energia e migliorando le prestazioni del sistema fluido-meccanico.
###### Oltre l'equazione di Bernoulli
L’equazione di Bernoulli, pur essendo utile per una prima analisi del moto dei fluidi, non tiene conto delle forze esercitate dal fluido sulle pareti del condotto. Per una descrizione più accurata, è necessario considerare anche la dissipazione energetica e le forze in gioco.
###### Forze esercitate dal fluido
Quando un fluido scorre in un sistema chiuso, esercita forze sulle pareti circostanti. Se queste forze non vengono correttamente considerate nella progettazione del sistema, possono verificarsi situazioni critiche, come il cedimento strutturale delle tubazioni. Un esempio pratico è il rischio di esplosione nei circuiti extracorporei durante operazioni mediche, dovuto a un assemblaggio non corretto del sistema.
###### Influenza delle forze nei dispositivi medici
Chi lavora con materiali a contatto con il sangue, come gli stent, sa che questi dispositivi non rimangono sempre pervi nel tempo. Uno dei fenomeni osservati è la formazione della neointima, una crescita di tessuto che può ridurre il lume del vaso. Questo accade perché il fluido, scorrendo, esercita forze sulle pareti del vaso e dello stent, influenzando la riorganizzazione delle cellule endoteliali. Se queste forze meccaniche superano una certa soglia, possono stimolare processi biologici che portano alla formazione della neointima, evidenziando così l'importanza di stimare con precisione tali sollecitazioni.
###### Importanza della stima delle forze nel corpo umano
Le forze esercitate dal fluido non si limitano a influenzare materiali artificiali, ma giocano un ruolo cruciale anche nel comportamento delle cellule dell’organismo. Ad esempio, se le cellule endoteliali vengono sottoposte a forze di taglio anomale rispetto ai valori fisiologici, la loro risposta biologica può essere alterata. Questo dimostra come la fluidodinamica non sia solo una questione ingegneristica, ma abbia implicazioni dirette sulla biologia e sulla medicina.
#### Profilo di velocità e limiti dell'equazione di Bernoulli
L’equazione di Bernoulli non fornisce informazioni dettagliate sul profilo di velocità del fluido in varie condizioni. Si assume spesso che, in regime laminare, il profilo sia parabolico e che, in regime turbolento, sia quasi piatto. Tuttavia, sarebbe fondamentale poter ottenere queste informazioni in modo più accurato, soprattutto in applicazioni cliniche. Per questo motivo, è necessario andare oltre Bernoulli e considerare altri strumenti analitici e sperimentali.
##### Equazione di Bernoulli in medicina
Si potrebbe pensare che l’equazione di Bernoulli sia utile solo per calcolare la potenza delle pompe idrauliche, ma in realtà ha applicazioni fondamentali anche in campo medico. Un esempio rilevante è la formazione di aneurismi.
L'aneurisma è una dilatazione patologica di un vaso sanguigno, spesso causata da un indebolimento della parete del vaso. Quando la parete si dilata, la sezione del vaso aumenta. Secondo l’equazione di continuità, un aumento della sezione comporta una riduzione della velocità del fluido. Applicando l’equazione di Bernoulli, si deduce che, con la diminuzione della velocità, la pressione locale aumenta.
###### Rischio degli aneurismi e intervento necessario
Se la pressione interna aumenta in un vaso già indebolito, il rischio di ulteriore dilatazione cresce. Senza un intervento tempestivo, l’aneurisma può continuare ad espandersi fino a rompersi, con conseguenze potenzialmente letali per il paziente. Questo mostra come concetti fluidodinamici apparentemente teorici abbiano un impatto concreto sulla pratica clinica.
## Ruolo della fluidodinamica
La fluidodinamica è una disciplina che si occupa dello studio del moto dei fluidi, sia all’interno di un tubo sia all’esterno di un oggetto solido. Il suo scopo principale è dimensionare le apparecchiature in modo da mantenere un determinato campo di moto stabile e prevedibile, analizzando le forze esercitate dal fluido sulle superfici solide. Questo è fondamentale in diversi settori, come quello medico e biotecnologico, dove le forze generate dal fluido possono avere un impatto significativo sulle cellule aderenti a una superficie.
### Equazione del moto: fondamenti e applicazioni
Per raggiungere questi obiettivi, la fluidodinamica si basa sull’equazione del moto, che rappresenta matematicamente il principio di conservazione della quantità di moto. Questo principio è una diretta applicazione della seconda legge della dinamica di Newton e permette di stimare non solo le pressioni, come fa l’equazione di Bernoulli, ma anche le forze coinvolte nel movimento dei fluidi, sia all’interno di un tubo sia all’esterno di un solido.
Nel nostro studio, ci concentreremo principalmente sulla stima delle forze che agiscono all'interno di un fluido confinato, lasciando da parte le analisi dettagliate dei flussi esterni a oggetti solidi. Tuttavia, esamineremo qualitativamente il comportamento dei campi di moto e il profilo di velocità in base alle condizioni di flusso.
### Perdite di carico e concordanza tra le equazioni
Uno degli aspetti fondamentali dell’equazione del moto è la sua capacità di stimare la perdita di carico in un tubo, una proprietà che avevamo già analizzato con l’equazione di Bernoulli. Verificheremo la concordanza tra i risultati ottenuti con i due approcci, approfondendo il legame tra i campi di moto e la perdita di energia meccanica.
Inoltre, esamineremo un fenomeno particolare: il distacco della linea di flusso, noto come separazione del flusso. Questo evento porta a una maggiore dissipazione di energia e può influenzare in modo significativo il comportamento del fluido e l’efficienza di diversi sistemi.
### Quantità di moto nei fluidi
Per comprendere meglio questi concetti, riprendiamo un principio fondamentale della dinamica: la quantità di moto. Essa è definita come il prodotto della massa di un corpo per la sua velocità e, essendo determinata da un vettore, possiede direzione e verso.
Quando si considera un fluido, la quantità di moto non è più associata a un singolo corpo, ma alla somma delle quantità di moto di tutti i suoi elementi costitutivi. Questa somma può essere espressa tramite un’integrazione estesa a tutto il fluido in esame, fornendo così una descrizione globale del suo comportamento dinamico.
#### Principio di conservazione della quantità di moto
Il principio di conservazione della quantità di moto stabilisce che la quantità totale di moto di un sistema rimane costante in assenza di forze esterne. Questo principio è alla base delle leggi di Newton, in particolare della prima e della seconda:
- La prima legge afferma che un corpo in stato di quiete o di moto rettilineo uniforme continuerà a mantenere tale stato se non intervengono forze esterne.
- La seconda legge stabilisce che la somma delle forze agenti su un punto materiale è pari alla massa del punto moltiplicata per la sua accelerazione.
Questa legge implica che, se un corpo è soggetto a più forze, la sua velocità varierà nel tempo in maniera proporzionale alla forza netta applicata.
#### Dai solidi ai fluidi: approccio diverso
Nel caso degli oggetti solidi, la seconda legge di Newton si applica direttamente al singolo corpo. Tuttavia, nei fluidi, dobbiamo considerare un insieme di particelle in movimento, il che rende necessaria una formulazione più complessa dell’equazione del moto. Il nostro studio si concentrerà proprio su questo aspetto, analizzando il comportamento dei fluidi in movimento e le forze che li governano.
In definitiva, la fluidodinamica non è solo un campo teorico, ma una disciplina con applicazioni concrete che vanno dall’ingegneria alla medicina, contribuendo alla progettazione di dispositivi e alla comprensione di fenomeni complessi che influenzano la nostra vita quotidiana.
### Seconda legge di Newton e contesto fluidodinamico
#### Interpretazione della seconda legge di Newton
Per comprendere il significato della seconda legge di Newton nel contesto fluidodinamico, è utile partire dalla sua formulazione classica. La legge stabilisce che la somma delle forze applicate a un corpo ne determina l’accelerazione, che è direttamente proporzionale alla forza risultante e inversamente proporzionale alla massa del corpo stesso.
Tuttavia, l'interpretazione di questa legge dipende dall’approccio adottato: **lagrangiano o euleriano**. L’approccio **lagrangiano** si focalizza sul moto di un singolo elemento fluido lungo la sua traiettoria, mentre l’approccio **euleriano**, più utile nella descrizione dei fluidi, considera le variazioni di velocità e accelerazione in un determinato volume di controllo, senza seguire individualmente le particelle di fluido.
#### Derivata temporale e descrizione Euleriana
Nell’approccio lagrangiano, l’accelerazione è semplicemente la derivata della velocità rispetto al tempo. Tuttavia, nei fluidi, è più conveniente lavorare con un volume di controllo fisso, adottando quindi una descrizione euleriana. Questo implica che la derivata temporale della velocità non è più sufficiente, ma va considerata la **derivata sostanziale** (o materiale), che tiene conto di due contributi:
1. **Variazione della velocità nel tempo**, ossia la classica accelerazione temporale.
2. **Variazione della velocità nello spazio**, dovuta alla differente velocità con cui il fluido si muove nei vari punti del volume di controllo.
Un esempio classico è quello di un fluido che attraversa un tubo a sezione variabile: la velocità di una particella fluida cambia non solo nel tempo, ma anche in funzione della posizione lungo il tubo.
#### Derivata sostanziale e equazione di bilancio
Per passare da un approccio lagrangiano a uno euleriano, bisogna riscrivere la derivata temporale come **derivata sostanziale**. In simboli: $$\frac{D\mathbf{v}}{Dt} = \frac{\partial\mathbf{v}}{\partial t} + (\mathbf{v}\cdot \nabla)\mathbf{v}$$Dove:
- $\frac{\partial\mathbf{v}}{\partial t}$ rappresenta la variazione locale della velocità nel tempo
- $(\mathbf{v}\cdot \nabla)\mathbf{v}$ rappresenta la variazione spaziale della velocità (termine convettivo)
Questa riscrittura permette di derivare **l'equazione di bilancio della quantità di moto** espressa in forma eureliana.
##### Quantità di moto nei fluidi
Mentre nei solidi la seconda legge di Newton si applica direttamente alla massa del corpo, nei fluidi è più utile formulare la legge in termini di **quantità di moto**. La quantità di moto di un fluido è definita come il prodotto della sua densità $\rho$, della velocità $\mathbf{v}$ e del volume considerato.
L’equazione di bilancio della quantità di moto tiene conto di tre aspetti principali:
- **Accumulo** della quantità di moto nel volume di controllo.
- **Flusso di quantità di moto** in entrata e in uscita dal volume.
- **Forze esterne** agenti sul fluido (pressioni, forze viscose, ecc.).
Il passaggio dall’approccio lagrangiano all’euleriano è cruciale per la descrizione dei fluidi in regime di moto variabile. La seconda legge di Newton, reinterpretata in termini di quantità di moto e applicata ai fluidi, porta alla formulazione delle equazioni fondamentali della fluidodinamica, tra cui l’equazione di Navier-Stokes.
L’adozione dell’approccio euleriano e della derivata sostanziale consente di descrivere accuratamente il comportamento dei fluidi in movimento, considerando sia le variazioni temporali che spaziali della velocità.
#### Ruolo della sezione convergente e la seconda legge di Newton
Abbiamo già discusso dell'importanza della sezione convergente di un condotto e del suo ruolo nel trasporto di quantità di moto. Ora, analizziamo il secondo membro dell'equazione della seconda legge di Newton, che esprime la derivata temporale della quantità di moto.  
Finora ci siamo concentrati sull’accelerazione, ma dobbiamo riconoscere che essa rappresenta una variazione della quantità di moto. Se riusciamo a scomporre la derivata sostanziale nei suoi due contributi principali—la variazione temporale e la variazione spaziale—possiamo riscrivere l'equazione in una forma adatta a un approccio euleriano, a condizione di identificare un volume di controllo.
##### Dalla seconda legge di Newton a un approccio Euleriano
Il nostro obiettivo è riformulare l’equazione di Newton in modo da esplicitarne i vari contributi, rendendola compatibile con un’analisi euleriana. La derivata sostanziale della quantità di moto include due termini:
1. **Derivata rispetto al tempo**
2. **Derivata rispetto allo spazio**
Cominciamo esprimendo il primo termine, ovvero la variazione temporale della quantità di moto, che è relativamente più semplice da trattare. Consideriamo un volume di controllo di forma generica, delimitato da una superficie di controllo attraverso la quale il fluido può entrare e uscire, trasportando con sé la sua quantità di moto.
Poiché la densità del fluido può variare in ogni punto del volume di controllo, la maniera più generale di descrivere questa variazione temporale consiste nel calcolare la derivata rispetto al tempo del prodotto massa per velocità. Questa operazione viene effettuata integrando, punto per punto, il prodotto densità-velocità su tutto il volume di controllo. In sostanza, abbiamo semplicemente generalizzato la scrittura dell'equazione per includere la possibilità di una densità variabile.
##### Contributo della variazione spaziale
Passiamo ora al secondo termine, che riguarda la variazione spaziale della quantità di moto. Questo termine rappresenta il flusso netto di quantità di moto attraverso il volume di controllo, concetto già incontrato nel trasporto di massa.
Ricordiamo che il flusso netto di una proprietà fisica attraverso una superficie di controllo si calcola considerando il flusso entrante e uscente dal volume. Nel caso della quantità di moto, dobbiamo prendere in esame il flusso netto di questa grandezza che attraversa la superficie di controllo.
##### Descrizione del flusso della quantità di moto
Quando analizziamo il trasporto di massa, consideriamo una superficie elementare $dA$ attraverso la quale la massa può fluire. Nel caso della quantità di moto, il concetto è simile: il flusso di quantità di moto può essere espresso come il prodotto tra la densità $\rho$ e la velocità $v$, moltiplicato per la velocità con cui il fluido attraversa la superficie.
Matematicamente, il flusso della proprietà attraverso un’area infinitesima si calcola come prodotto scalare tra il vettore velocità e il vettore superficie normale alla superficie stessa. La superficie viene rappresentata come un vettore la cui intensità è pari all’area stessa, con direzione e verso definiti dalla normale alla superficie. Per convenzione, il verso positivo è quello in uscita dal volume di controllo.
Nel passaggio dal bilancio della massa a quello della quantità di moto, il concetto rimane invariato: dobbiamo semplicemente moltiplicare la proprietà considerata (massa nel caso del trasporto di materia, quantità di moto nel nostro caso) per la velocità con cui il fluido attraversa la superficie di controllo.
Pertanto, il flusso netto di quantità di moto che entra o esce da un volume di controllo attraverso una superficie elementare $dA$ si esprime come il prodotto tra la densità $\rho$, la velocità $v$, e l'area dell'elemento superficiale. Questo termine rappresenta il contributo spaziale alla derivata sostanziale della quantità di moto.
#### Equazione di bilancio della quantità di moto in forma Euleriana
##### Dalla massa alla quantità di moto
Non è stata apportata alcuna modifica rispetto al bilancio di materia: è stato semplicemente sostituito il concetto di massa per unità di volume con la quantità di moto per unità di volume. Questa operazione non cambia la formulazione dell’equazione, ma ne estende il significato alla dinamica dei fluidi.
##### Determinazione automatica del segno del flusso
L’uso del prodotto scalare tra la quantità di moto $P$ e il versore normale nnn alla superficie elimina la necessità di specificare se il flusso è in ingresso o in uscita. Il segno è determinato dal coseno dell’angolo tra la velocità locale e la normale alla superficie. Integrare questa quantità su tutta la superficie di controllo consente di ottenere il flusso netto di quantità di moto attraverso il volume.
##### Seconda legge di Newton e forma euleriana
Ora possiamo riformulare la seconda legge di Newton in una forma più adatta a un approccio euleriano. La forza risultante che agisce sul fluido è uguale alla derivata sostanziale della quantità di moto, la quale si scompone in due contributi:
1. **Variazione temporale della quantità di m oto** all'interno del volume di controllo.
2. **Variazione spaziale della quantità di moto**, ovvero il flusso netto in ingresso e in uscita.
Di conseguenza, la somma delle forze agenti sul sistema è uguale alla variazione nel tempo della quantità di moto lineare più il flusso netto attraverso la superficie di controllo.
##### Interpretazione del bilancio della quantità di moto
L’equazione di bilancio può essere interpretata come:
- **Accumulo di quantità di moto nel sistema** (dipendenza temporale).
- **Flusso netto attraverso il volume di controllo** (ingresso meno uscita).
- **Generazione di quantità di moto**, dovuta a forze esterne applicate o a interazioni con l’ambiente circostante.
Quando si applica una forza esterna al sistema, si genera una variazione della quantità di moto. Se il sistema esercita una forza verso l’esterno, avviene una sottrazione di quantità di moto.
##### Significato fisico della derivata sostanziale
Convertendo la derivata sostanziale in termini di derivate temporali e spaziali, otteniamo la forma euleriana dell’equazione di bilancio della quantità di moto, comunemente nota come **equazione di moto**.
##### Espressione scalare e significato del flusso
Nella pratica, la formulazione può essere espressa in forma scalare, specialmente quando si considera un ingresso o un'uscita attraverso una sezione specifica. In questo caso, si può riferire il flusso di quantità di moto alla velocità media sulla sezione.
Il termine di derivata sostanziale, pur essendo scritto in forma vettoriale, ha un’interpretazione fisica chiara:
- Il prodotto scalare $v \cdot n$ rappresenta la componente della velocità ortogonale alla superficie.
- Il flusso netto della quantità di moto attraverso una superficie è dato dall’integrale della velocità media moltiplicata per l’area della sezione di controllo.
Questa formulazione permette di quantificare il trasporto della quantità di moto attraverso un volume di controllo e fornisce la base per l’analisi dei moti fluidi con approccio euleriano.
#### Portata massima e flusso di quantità di moto
La grandezza che abbiamo individuato è proprio la **portata massima**, ossia la quantità di moto che attraversa una superficie. Quando esprimiamo localmente questa relazione, stiamo semplicemente descrivendo il passaggio della quantità di moto attraverso una superficie infinitesima o finita. Tuttavia, per comprendere meglio il significato del termine **velocità media**, partiamo da qui: è chiaro il percorso logico che ci ha portati fino a questa espressione?
#### Interpretazione del flusso netto di quantità di moto
La difficoltà nel comprendere il secondo termine dell’equazione nasce spesso dalla presenza di prodotti scalari tra vettori. La domanda è: come possiamo affermare che si tratta di un flusso netto di quantità di moto? La chiave per rispondere a questa domanda è trasformare l'integrale in una forma più intuitiva.
Poiché un integrale rappresenta una sommatoria, possiamo suddividere la superficie di controllo in piccole aree finite. Definiamo l’area di un punto specifico sulla superficie di controllo come $A_{i}$. . Se consideriamo il prodotto scalare tra il vettore velocità e il vettore normale alla superficie, otteniamo la **componente della velocità ortogonale alla superficie attraverso cui la quantità di moto entra o esce**.
##### Dalla velocità media alla quantità di moto
Se passiamo da una superficie differenziale a una superficie finita, dobbiamo mediare la velocità sulla superficie $A$. Il secondo termine dell'equazione può allora essere espresso come: $$\rho \cdot \text{velocità media} \cdot A$$Dove:
- $\rho$ è la densità, ovvero la massa per unità di volume
- $V \cdot A$ rappresenta il volume di fluido che attraverso la superficie per unità di tempo.
- Moltiplicando per la densità, otteniamo la **massa che attraversa la superficie per unità di tempo**, cioè la **portata massica**.
Se moltiplichiamo la portata massica per il vettore velocità, otteniamo la **quantità di moto che entra o esce dalla superficie**. Questo termine è quindi definito come il prodotto della massa per la velocità, confermando la nostra definizione di quantità di moto.
### Bilancio della quantità di moto: forze coinvolte
Ora che abbiamo compreso il significato della portata massica e della quantità di moto, analizziamo il bilancio complessivo. L'equazione di bilancio della quantità di moto considera la **somma delle forze agenti sul fluido**, che possiamo suddividere in due categorie principali:
1. **Forze di Volume**  
    Queste forze agiscono su tutto il volume di fluido e sono dovute alla presenza di campi esterni. Gli esempi più comuni sono:
    - Il **campo gravitazionale terrestre**.
    - Un **campo artificiale**, come quello generato da una centrifuga.
2. **Forze di Superficie**  
    Sono le forze che agiscono su una superficie di controllo e comprendono:
    - **Forze di pressione**: come la pressione $P \cdot A$ che il fluido esterno esercita sul fluido contenuto nel tubo. La pressione in ingresso si oppone al movimento del fluido, mentre quella in uscita lo favorisce.
    - **Forze viscose**: derivano dagli sforzi tangenziali che agiscono tra strati di fluido o tra fluido e pareti del tubo.
#### Interazione fra fluido ed ambiente
Oltre alle forze interne, dobbiamo considerare anche le **forze di interazione tra fluido e ambiente circostante**. Se il fluido non esercitasse alcuna forza sulle pareti del tubo, queste non resisterebbero al passaggio del fluido e verrebbero trascinate via. Allo stesso modo, l’ambiente esterno può esercitare forze sul fluido, modificandone il comportamento.
Questa analisi ci permette di comprendere il ruolo delle varie forze e come esse influenzino la dinamica del fluido, portandoci alla formulazione dell’equazione di bilancio della quantità di moto.
##### Azione della pompa e forze coinvolte
Quando un fluido scorre all'interno di un tubo, la pompa esercita una forza per mantenerne il movimento. Ma cosa succede in un tratto di tubo in cui la pompa non è presente? La forza in gioco è quella che l’ambiente esercita sul fluido, che per il principio di azione e reazione è uguale e opposta alla forza che il fluido esercita sull’ambiente. Comprendere questa interazione è essenziale per determinare come vincolare il tubo alla parete e stimare l’intensità delle forze in gioco.
##### Importanza dell'equazione di moto
L’equazione del moto è lo strumento che permette di stimare le forze esercitate dal fluido sull’ambiente. Un esempio pratico è l’ugello collegato a una pompa per irrigare: per evitare che si stacchi, è necessario fissarlo con delle viti. Ma quante viti servono? E con quale forza devono agire? La risposta si trova nell’equazione del moto, che consente di calcolare la forza esercitata dal fluido sul tubo e quindi la forza necessaria per mantenere il sistema stabile.
#### Somma delle forze e quantità di moto
L’equazione del moto afferma che la somma delle forze esercitate sul fluido è uguale alla variazione della quantità di moto nel tempo e nello spazio. Se conosciamo le condizioni di flusso, la geometria del tubo, la portata e la viscosità, possiamo stimare i termini relativi alla quantità di moto in ingresso e in uscita. Considerando un tratto di tubo come volume di controllo, è possibile integrare l’equazione e determinare i contributi di quantità di moto.
##### Forze coinvolte nel bilancio del fluido
Una volta stimata la quantità di moto, possiamo calcolare la forza totale esercitata sul fluido. Questa forza è la somma di diverse componenti:
- **Forza gravitazionale**, che può essere facilmente stimata.
- **Forza di pressione**, che dipende dalla pressione P e dall’area della superficie su cui agisce.
- **Forza viscosa**, descritta dall’equazione di Newton per i fluidi newtoniani.
Sapendo stimare queste forze, possiamo determinare per differenza la forza esercitata dall’ambiente sul fluido. Per il principio di azione e reazione, l’opposto di questa forza corrisponde alla forza che il fluido esercita sull’ambiente.
Il metodo di analisi basato sull’equazione del moto consente di comprendere in maniera chiara le interazioni tra fluido e ambiente. Sebbene la parte matematica possa sembrare complessa, il concetto di base è semplice: identificare le forze in gioco e determinare il loro equilibrio. Un approccio chiaro e strutturato permette di evitare confusione e di affrontare i calcoli con maggiore sicurezza.
##### Importanza della definizione delle forze nel sistema
Prima di procedere con calcoli e applicazioni pratiche, è fondamentale comprendere come le forze interagiscano all'interno del sistema. L'obiettivo è garantire che il tubo rimanga saldo, contrastando la forza esercitata dal fluido. Se il tubo non è fissato, il fluido in movimento genera una reazione visibile, come nel caso di un tubo da giardino che si muove liberamente. Per evitarlo, dobbiamo vincolare il tubo con una forza uguale e opposta a quella esercitata dal fluido.
###### Lavorare con i vettori: difficoltà e approccio
Uno degli aspetti più complessi di questa analisi è che le quantità di moto e le forze sono grandezze vettoriali, quindi non possiamo trattarle come semplici scalari. Per calcolare la risultante di più vettori, possiamo seguire due metodi:
1. **Metodo grafico**, in cui disegniamo i vettori e sommiamo graficamente le loro componenti.
2. **Metodo analitico**, in cui scomponiamo i vettori lungo gli assi coordinati e sommiamo le singole componenti.
Dunque, lavoreremo con le componenti di ogni vettore lungo gli assi cartesiani per semplificare i calcoli.
### Definizione del volume di controllo e scelta del sistema di riferimento
Il primo passo per l’analisi è identificare un **volume di controllo**, ovvero la porzione di fluido che vogliamo studiare. Successivamente, dobbiamo scegliere un sistema di riferimento cartesiano. Se possibile, conviene orientare gli assi in modo da semplificare i calcoli:
- Se il tubo è disposto su un piano ortogonale alla gravità, possiamo ignorare la componente lungo l’asse $z$
- Se possibile, ruotiamo il sistema di riferimento affinché una delle superfici di ingresso o uscita abbia la normale coincidente con uno degli assi cartesiani. In questo modo, la componente della forza lungo quell'asse corrisponde direttamente all’intensità della forza stessa.
##### Applicazione dell'equazione di moto
Una volta definito il sistema di riferimento, possiamo applicare l’equazione del moto per calcolare le variazioni di quantità di moto nel tempo e nello spazio. I passaggi chiave sono
1. **Definire il formato del problema**: scegliere il tratto di tubo e il volume di controllo.  
2. **Definire il sistema di coordinate**: orientare gli assi in modo vantaggioso.
3. **Applicare l’equazione del moto**: calcolare i termini che descrivono la variazione di quantità di moto.
4. **Determinare la forza totale**: una volta ottenuta questa grandezza, possiamo scomporla nei suoi contributi fondamentali.
5. **Stimare le forze di pressione e di campo**: calcoliamo separatamente i contributi di pressione e della forza gravitazionale.
6. **Ricavare la forza risultante per differenza**: la forza esercitata dal fluido sull’ambiente sarà l’opposto della forza esercitata dall’ambiente sul fluido.
### Caso semplificato: tubo a sezione variabile
Consideriamo il caso più semplice di fluido in movimento: un fluido che attraversa un tubo a sezione variabile, disposto nello spazio in modo tale che la velocità all’ingresso e la velocità all’uscita siano entrambe orientate nella medesima direzione. Questo implica che possiamo considerare una sola componente della forza, semplificando notevolmente l’analisi.
#### Flusso stazionario non uniforme
Il fluido si muove in condizioni **stazionarie**, cioè non variabili nel tempo, ma **non uniformi** nello spazio, a causa della variazione del diametro del tubo. Nell’equazione del moto, il secondo membro contiene due termini
- la variazione temporale della quantità di moto;
- la variazione spaziale della quantità di moto.
Nel caso stazionario, il contributo temporale è nullo, quindi resta soltanto quello spaziale.
#### Componenti della quantità di moto
La quantità di moto entra ed esce dal sistema solo attraverso due superfici: la **sezione di ingresso** e la **sezione di uscita** del tubo. Dal momento che entrambe le velocità sono allineate con la stessa direzione cartesiana, possiamo trattare queste grandezze come **scalari** (anziché vettori), rendendo il calcolo più semplice.
#### Portate massiche e quantità di moto
La **portata massica in ingresso** ($\dot{m}$) può essere espressa come: $$\dot{m}_{1} = \rho_{1}\cdot A_{1} \cdot u_{1}$$Dove:
- $\rho_{1}$ è la densità del fluido in sezione di ingresso
- $A_{1}$ è l'area della sezione in ingresso
- $u_{1}$ è  la velocità media nella sezione di ingresso
Analogamente, la **portata massica in uscita** ($\dot{m}_{2}$) sarà: $$\dot{m}_{2} = \rho_{2} \cdot A_{2} \cdot u_{2}$$
#### Calcolo della forza totale
La **quantità di moto** che entra nel sistema sarà pari a: $$\dot{m}_{1} \cdot u_{1} = \rho_{1} \cdot A_{1} \cdot u_{1}^2$$quella che esce sarà: $$\dot{m}_{2} \cdot u_{2} = \rho_{2} \cdot A_{2} \cdot u_{2}^2$$La differenza tra le due rappresenta la **forza netta esercitata sul fluido**, ovvero: $$F = \dot{m} \cdot (u_{2} - u_{1})$$Nel caso in cui il fluido sia **incomprimibile**, ovvero a densità costante ($\rho_1 = \rho_2$​), la portata massica è costante e si semplifica ulteriormente il calcolo. In questo caso si ha anche conservazione della **portata volumetrica**: $$Q = A_{1} \cdot u_{1} = A_{2} \cdot u_{2}$$da cui si deduce che: $$u \propto \frac{1}{A}$$Cioè, all'aumentare dell'area, la velocità diminuisce e viceversa.
#### Direzione e intensità della forza totale
La forza totale risultante è diretta lungo il verso comune delle velocità di ingresso e uscita, quindi orientata lungo l’asse del tubo. La sua intensità, come visto, si calcola come: $$F = \dot{m} \cdot (u_{2} - u_{1})$$Se $\dot{m} = \rho \cdot Q$, allora: $$F = \rho \cdot Q \cdot (u_{2} - u_{1})$$Questa relazione ci permette di correlare forza, velocità e geometria del sistema.
