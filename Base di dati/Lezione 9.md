# Introduzione e apertura di tabelle 
Iniziamo con una panoramica sul funzionamento di Access. Dopo aver aperto il databese, si vede immediatamente una finestra di avviso di sicurezza. La finestra mostra quindi la prima maschera oltre che la posizione degli oggetti in access. 
## Struttura dei dati
Nel database si possono trovare tabelle, form, query e report. Si noti come queste singolo tabelle si basino su uno schema relazionale
### Analisi di tabelle
Ogni tabella nel database ha una struttura che specifica gli attirbuit. Ad esempio, la tabella relativa ai medici contiene informaizoni sui medici, mentre la tabella dei pazienti contiene dati relativi ai pazienti. Si possono visualizzare i dati discussi sttemine fa o esaminare la struttura della tabella, che elenca anche gli attributi e il tipo di dati utilizzati. La chiave primaria è obbligatoria in ogni tabella, tranne che per gli attributi opzionali. 
#### Definizione della chiave primaria
La chiave primaria, essenziale per l'identificazione univoca dei record, deve essere specificata come campo obbligatorio. Alcuni attributi possono essere opzionali così da rendere il sistema più flessibile, ma la ahciave primaria deve sempre essere definita. 
#### Visualizzazione delle relazioni fra tabelle
Nel database si possono visualizzare come le tabelle siano relazionate fra loro utilizzando il pulsante "evoluzioni". Ogni linea rappresenta un possibile vincolo di integrità refernziale fra tabelle. Ad esempio, si veda una relazione fra le tabelle "Prestazione", "Pacchetto" e "Composto". Questo schema rappresenta graficamente le relazioni fra tabelle nel modello logico del database. 
#### Modifica ed eliminazione delle relazioni
Si possono modificare o eliminare relazioni fra tabelle facendo clic con il pulsante destro su una linea che collega le due tabelle. Questo ti consente di apportare modifiche e garantire l'integrità dei dati. 
#### Applicazione di vincoli
Le relazioni possono essere soggette a vincoli di integrità referenziale o di determinazione. E' possibile definire azioni di compensazione per gestire situazioni in cui i vincoli non sono soddisfatti. Queste azioni garantiscono che il database rimanga integro nonostante le modifiche apportate. 
#### Eliminazione a catena
L'eliminazione a catena nel database di Access implica che se rimuoviamo un pacchetto, verranno anche cancellate tutte le voci correlate. Questa operazione è irreversibile
### Struttura del database
Quando si crea un database in Access, questo contiene non solo i dati delle tabelle ma anche informazioni grafiche su come visualizzarli, compresi report e elementi di programmazione, se necessario.
#### Modifiche alle tabelle e protezione dei dati
Dopo aver aperto il database, è possibile apportare modifiche alle tabelle, ma una volta confermata la modifica, non è più possibile tornare indietro. Pertanto, l'eliminazione di una riga è definitiva. Inoltre, è possibile impostare una protezione dei casi attraverso l'autenticazione dell'utente tramite nome utente e password.
#### Interfaccia utente
L'interfaccia utente è personalizzabile e può essere configurata per iniziare con una specifica maschera. Questa maschera può essere visualizzata quando si accede all'applicazione e fornisce un punto di partenza per l'utente. È possibile creare pulsanti e finestre aggiuntive per gestire i dati, ad esempio, per pazienti o dipendenti.
#### Ricerca dei dati
Access consente di effettuare ricerche nei dati inseriti. È possibile inserire una parte del campo da cercare e, se necessario, utilizzare la funzione "Trova successivo" per individuare i dati corrispondenti. La precisione della ricerca dipende dalla quantità di informazioni fornite.
### Gestione dei dati e interfaccia utente in Access
#### Maschere e report
Il sistema in esame presenta due tipi di finestre: maschere e report. Le maschere consentono l'interazione con i dati, mentre i report sono orientati alla visualizzazione e spesso orientati alla stampa. Sono utilizzati per la consultazione dei dati e possono essere creati tramite strumenti predefiniti in Access.
#### Creazione di maschere e report
È possibile creare maschere e report in modo automatico o manuale. Il sistema offre opzioni per la creazione rapida di entrambi. Inoltre, è possibile personalizzare ulteriormente le maschere e i report per ottenere l'aspetto desiderato.
#### Ricerca nei dati
Access consente di effettuare ricerche nei dati inseriti. È possibile inserire parte del campo da cercare e, se necessario, utilizzare la funzione "Trova successivo" per individuare i dati corrispondenti. La precisione della ricerca dipende dalla quantità di informazioni fornite.
#### Gestione delle prenotazioni
Nel sistema, è possibile gestire le prenotazioni, che spesso avvengono per telefono. È possibile cercare pazienti per cognome, individuare le loro prenotazioni e specificare gli esami o le visite che desiderano effettuare.
#### Modello di relazione 
Infine, è stato menzionato un modello di relazione tra le visite e i medici, indicando che le visite possono essere eseguite da medici specifici. È importante considerare come questa relazione sia strutturata nel sistema.

### Modellare relazioni complesse fra dati
#### Strutturare le dipendenze
Il modello preso in esame include stazioni suddivise in "esame" e "visite specialistiche" e il personale sanitario suddiviso invece in "medici intervenienti"
#### Relazioni fra visite, medici e personale sanitario
Le relazioni tra "visita" e "medico" e "esame" e "personale sanitario" sono fondamentali. Le visite possono essere effettuate solo dai medici, mentre gli esami possono essere condotti dal personale sanitario generale. Questa struttura riflette la specificità dell'assistenza medica.
#### Ottimizzazione delle relazioni
Esaminiamo la creazione di relazioni tra le prestazioni mediche, i medici e il personale amministrativo. Queste relazioni vengono utilizzate per selezionare i medici abilitati a svolgere prestazioni specialistiche. Tuttavia, una relazione "prestazione specialistica" e "personale amministrativo" sembra non essere necessaria, poiché alcune prestazioni non specialistiche vengono eseguite da personale amministrativo. Pertanto, una revisione del modello potrebbe ridurre la complessità.
#### Registrazione delle prestazioni
Infine, esaminiamo come le prestazioni mediche vengano registrate nel sistema, distinguendo tra la descrizione delle prestazioni e il registro delle prestazioni prenotate dai pazienti. Questa distinzione è fondamentale per tenere traccia delle prenotazioni e delle prestazioni effettive.
#### Modellare relazioni fra prenotazioni e visite
##### Gestione delle prenotazioni
In questo capitolo, esamineremo la complessità delle relazioni tra le prenotazioni e le visite mediche in un sistema di gestione. La prenotazione non è sempre la visita effettiva, ma piuttosto un'appuntamento in cui viene prenotata una prestazione medica.
##### Rappresentare le prestazioni mediche
Le prestazioni mediche sono suddivise in due categorie, visite e esami. Le visite richiedono una prenotazione, mentre gli esami possono essere prenotati successivamente all'effettuazione. Per distinguere tra queste due categorie, utilizziamo una relazione 0,1 tra prenotazioni ed esami e 1,1 tra prenotazioni e visite.
##### Identificatori unici
Nel modello, ogni paziente è identificato da un codice univoco, ma l'attributo "ID" sembra duplicato. Un'attenta analisi potrebbe indicare che l'attributo "ID" dovrebbe essere unico per ogni paziente.
##### Dettagli sulla prenotazione
Le prenotazioni sono associate a un numero identificativo, paziente, prestazione, e data dell'appuntamento. Tuttavia, il medico scelto dal paziente nelle prestazioni specialistiche non è esplicitamente rappresentato in questo schema. La creazione di una relazione separata tra le prenotazioni specialistiche e i medici può essere una soluzione per questo problema.
##### Diversificare le prenotazioni
Esistono diverse soluzioni per la modellazione delle prenotazioni specialistiche. Una soluzione è quella di creare un'entità separata per queste prenotazioni. Un'altra opzione è quella di integrare queste prenotazioni all'interno dell'entità delle prenotazioni esistenti, includendo l'informazione del medico scelto.
#### Rappresentare la struttura del condominio
In questo capitolo, esamineremo come modellare la struttura complessa di un condominio, suddiviso in scale e appartamenti. Questa rappresentazione complessa richiede attenzione ai dettagli e alle scelte di progettazione per garantire la chiarezza e l'efficacia del modello.
##### Scale e identificatori
Ogni condominio può comprendere più scale, ognuna delle quali è identificata da un codice e il nome del condominio stesso. La coppia "codice" e "condominio" rappresenta l'identificatore univoco di una scala.
##### Gestione delle spese del condominio
Il concetto di "vuoto della scala" rappresenta la frazione delle spese del condominio che competono agli appartamenti inclusi nella scala. Questo attributo è utile per determinare come le spese comuni sono suddivise tra gli appartamenti.
##### Collegamento fra appartamenti e scale
Ogni appartamento è associato a una scala specifica tramite il numero della scala. Questo collegamento consente di individuare a quale scala appartiene ciascun appartamento.
##### Proprietari degli appartamenti
Gli appartamenti hanno dei proprietari, con attributi come nome, cognome e codice fiscale. Tuttavia, è importante considerare come gestire gli indirizzi di comunicazione per i proprietari che possiedono più appartamenti in condomini diversi. La scelta di collegare gli indirizzi direttamente all'appartamento o gestirli separatamente potrebbe influenzare la comunicazione efficace con i proprietari.
#### Struttura di pagamento e delle spese dei condomini
##### Classificazione delle spese
Per una gestione efficace delle spese, abbiamo suddiviso le spese in tre categorie principali: spese dell'appartamento, spese della scala e spese condominiali. Questa classificazione ci consente di assegnare chiaramente le spese a specifici ambiti.
##### Spese dell'appartamento
Queste spese sono specifiche di un singolo appartamento e includono ad esempio i costi di manutenzione dell'appartamento stesso. Ciascuna spesa dell'appartamento è associata a un appartamento specifico.
##### Spese della scala
Le spese della scala sono relative a una specifica scala di appartamenti e sono distribuite tra tutti gli appartamenti in quella scala. Ciascuna scala ha un attributo "porto" che rappresenta la quota di spese da pagare da ciascun appartamento. Ogni spesa della scala è collegata al condominio.
##### Spese condominiali
Le spese condominiali sono associate all'intero condominio e sono indipendenti dal "porto". Queste spese rappresentano le spese generali condivise tra tutti gli condomini.
##### Pagamenti e gestione del saldo
I pagamenti effettuati dai proprietari degli appartamenti sono registrati in un'entità separata, contenente l'importo del pagamento e la data in cui è stato effettuato. In questo modo, è possibile tracciare chi ha effettuato il pagamento per una specifica spesa.
##### Semplificazione del modello
Per semplificare il modello, proponiamo di collegare direttamente le spese dell'appartamento al condominio e alla scala in modo che ciascuna spesa sia chiaramente assegnata a un ambito specifico. Inoltre, mantenere un'entità di "Pagamenti" separata consente di tenere traccia dei pagamenti e dei saldi dei proprietari dei condomini in modo più efficiente.
##### Gestione delle spese in condomini
Per garantire una gestione chiara delle spese, è fondamentale suddividerle in modo appropriato, considerando le specifiche esigenze di ciascun appartamento. Ad esempio, le spese legate al balcone vanno assegnate all'appartamento in cui si trova il balcone.
##### Quote di spesa
Le quote di spesa sono strumenti utili per stabilire quanto ogni appartamento deve contribuire alle spese condominiali. Queste quote aiutano gli amministratori a comprendere come suddividere le spese in modo equo e chiaro.
##### Assegnazione delle spese
Le spese specifiche di un condominio vengono suddivise in base alle quote di ciascun appartamento. Questo approccio semplifica notevolmente la gestione delle spese condominiali.
