# Introduzione
L’obiettivo dell’attività proposta è individuare un **dataset** disponibile in rete (ad esempio tramite Google Dataset Search) che tratti un tema a scelta, preferibilmente collegato all’ambito **cardiologico**.  
Su questo dataset sarà necessario condurre una **prima analisi esplorativa**, seguita da una **personalizzazione** dei dati per l’inserimento di nuovi soggetti o casi clinici, con particolare attenzione ai parametri di laboratorio rilevanti per la funzione cardiaca (come troponine, creatina chinasi, D-dimero, colesterolo, ecc.).
Successivamente, si dovrà applicare un **algoritmo di classificazione** o di **modellizzazione predittiva**, scelto in base al tipo di problema affrontato, e infine si procederà alla fase di **addestramento del modello**, parte cruciale del lavoro analitico.
## Impostazione del problema clinico
Prima di procedere con l’analisi, è importante **definire chiaramente il problema clinico**.  
Ad esempio, si può ipotizzare un caso in cui il dataset contenga informazioni su pazienti cardiologici con differenti valori ematici e segni clinici.  
Il punto di partenza deve essere:
- **Qual è il problema dal punto di vista clinico?**
- **Qual è l’obiettivo del modello?**

Un possibile obiettivo può essere, ad esempio, la **classificazione dei pazienti a rischio di infarto miocardico** in base a marcatori biochimici e parametri vitali.
## Struttura e organizzazione del dataset
Il dataset è costituito da un insieme di **variabili indipendenti** (feature) e da una **variabile dipendente** o **target**, che rappresenta l’output da prevedere.  
Nel linguaggio della modellizzazione:
- Le **feature** vengono indicate con X.
- Il **target** viene indicato con Y.

Formalmente, ogni osservazione del dataset può essere descritta come: $$Y = f(X) - \epsilon$$Dove $f$ è il modello e $\epsilon$ l'errore residuo.
Le variabili indipendenti possono includere, ad esempio, parametri clinici come pressione arteriosa, frequenza cardiaca, età, peso, livelli plasmatici di colesterolo o troponina.  
Il **target** può invece rappresentare l’esito clinico (ad esempio: “presenza o assenza di evento ischemico acuto”).

# Preparazione del progretto
Nella prossima fase operativa, un progetto completo seguirà una sequenza strutturata di attività tipiche delle Scienze Tecniche di Laboratorio applicate alla cardiologia.
Il workflow prevede:
## Analisi esplorativa dei dati (EDA)
Si parte dall’analisi preliminare del dataset clinico per:
- valutare la qualità dei dati,
- analizzare distribuzioni e valori anomali,
- verificare la presenza di pattern iniziali,
- comprendere la natura delle variabili cardiologiche raccolte.
## Suddivisione del dataset
Si procede alla **divisione in sottoinsiemi**, spesso tramite tecniche di cross-validation, per poter:
- allenare i modelli,
- verificare le prestazioni,
- ridurre il rischio di overfitting.
## Tuning degli iperparametri
Vengono selezionati gli iperparametri ottimali utilizzando:
- **Grid Search**,
- **Random Search**.

Questa fase consente di migliorare la performance del modello scelto.
## Scelta del modello
A seconda dell’obiettivo biologico e clinico:
- si sceglie un modello di **classificazione** (per distinguere gruppi o patologie),
- oppure un modello di **regressione** (per stimare valori cardiologici continui).  
    È possibile impiegare anche metodi non supervisionati, come clustering o riduzione dimensionale.
## Explainability
La fase finale consiste nell’**interpretazione clinica dei risultati**, la parte più importante per la disciplina laboratoristica:
- si valutano i parametri ottenuti,
- si giudica la coerenza con la fisiopatologia cardiaca,
- si verificano le ipotesi cliniche iniziali,
- si discute l’applicazione reale dei risultati.

Questa interpretazione spetta al professionista sanitario, non al modello, e rappresenta la base della valutazione complessiva del progetto.
# Modalità di valutazione
L’esame si compone di:
- un progetto di gruppo più articolato,
- una prova orale individuale più sintetica,
- eventuali esercizi e domande su classificazione, regressione, clustering, validazione e interpretazione clinica.