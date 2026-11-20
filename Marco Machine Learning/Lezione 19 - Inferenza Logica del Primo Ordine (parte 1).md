Lezione 19 - 09.04.2025
##### INFERENZA LOGICA DEL PRIMO ORDINE

Primo problema che osserviamo nel tentativo di applicare inferenza con logica del primo ordine è quello dei quantificatori, quindi $\forall \text{ e } \exists$. Per migliorar questa parte operiamo una **instanziazione universale (UI)** ovvero sostituiamo una variabile universale in un assioma con un termine senza variabili. Esempio: dall'assioma $\forall x$ King(x) $\wedge$ Greedy(x) $\implies$ Evil(x), inferiamo King("John") $\wedge$ Greedy("John") $\implies$ Evil("John"). Non ci sono più variabili, non ci sono quantificatori, abbiamo trasfromato la logica del primo rodine in logica proposizionale (il prof specifica che non è esattamente così, perché abbiamo comunque un predicato, ma un predicato applicato a delle costanti possono essere trattate come logica proposizionale).

Inoltre applichiamo una Instannziazione Esistenziale (EI) ovvero sostituimao una ariabile esistenziale con una costante che non appare nelle KB. Esempio: $\exists x$ Crown(x) $\wedge$ OnHead(x, "John") inferiamo che...

(esempio sull'utilizzo del modus poens, che puoi copiare dalle slide perché che palle)

Il processo illustrato prima ha due problematiche:
- presenza di funzioni
- viene generata ...

Se assumo che apperengano alla KB i seguenti fatti: 
$$
P_{1}(C), P_{2}(C),(P_{1}(x)\wedge P_{2}(x)) \implies Q(x)
$$
Dove C sono costanti e x variabili, allora inferiamo che $Q(C)$ è vero. Questo prende il nome di **Modus Ponens Generalizzato** (**MPG**) e vale $\forall x$.

Unifichiamo ciò che abbiamo appreso: data una KB immaginiamo ch chiedere chie che conosce John ovvero fornire la query Knows("John", x). Se nelle KB abbiamo Knows(John, Jane), data quella query operiamo la sostituzione x -> Jane e otteniamoo una regola pressente nelle KB, quindi rispondiamo affermativamente alla query. 
Mantenendo la stesse query nelle KB abbiamo adesso Knows(y, Bill) (ovvero Bill conosce ogni y) per rispondere alla query operiamo 2 sostituzioni: x -> Bill, y -> John

Come nella normale inferenza logica si può applicare l'algoritmo di Forward Chaining con gli stessi meccanismi. (Esempio dell'agente smith che vende armi ai coreani)

KB: F1: Possiede(Corea, M), , F2: Missile(M), F3: Statiunitense(Smith) F4: Nemici(Corea, USA)
Quindi inferiamo:
R1 non ancora ammplicabile per l'assenza di Arma(y) nella KB
Da R2: x ->M, Missile(M), Possiede(Corea, M) $\implies$ Vende(Smith, M, Corea)
Da R3: x ->M, Missile(M) $\implies$ Arma(M)
da R4: x -> Corea, Nemicci(Corea, USA) $\implies$ Pericolosa(Corea)
Ora ritorniamo a R1: x->Smith, y->M, z->Corea, Statiunitense(Smith), Arma(M), Vende(Smith, M, Corea), Pericolosa(Corea) $\implies$ Criminale(Smith)
Abbiamo applicato MPG. L'algoritmo nella realtà per rispondere ad ogni R va a scorrere itirativamente tutti i fatti della KB
Il prof precisa che se nelle KB avessimo avuto una regola F3: Missile(N), avremmo dovuto applicare R3 su entrambe ottenendo 2 nuovi fatti. La caratteristica di questo algoritmo su questa inferenza logica è che le regole sono riutilizzabili più volte.