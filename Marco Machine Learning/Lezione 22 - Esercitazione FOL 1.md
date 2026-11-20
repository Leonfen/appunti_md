Lezione 22 - 23.04.2025

Per ognuno dei seguenti enunciati dichiarativi si fornisca un alfabeto del primo ordine, una corrispondente interpretazione, e una formula del primo ordine che lo formalizzi.
1. Tutti i cani sono animali
    $\mathcal{D}$={esseri viventi}, avrmmo potuto usare come dominio direttamente Animale, ma conviene più considerare questo una proposizione come vediamo in seguito
    $\mathcal{P}$={Animale(x), Cane(x)}, che definiamo come Animale(x)= $\begin{cases} \top \quad \text{se x è un animale} \\ \bot \quad \text{altrimenti}\end{cases}$ e con Cane(x)=$\begin{cases} \top \quad \text{se x è un animale} \\ \bot \quad \text{altrimenti}\end{cases}$ 
    Non servono costanti ne predicati per questa frase semplice, quindi $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$ 
    Quindi coi quantificatori scriveremo: $\forall$x, Cane(x) $\implies$ Animale(x)

2. Esiste una città che è la capitale di uno stato. 
    $\mathcal{D}$={città} $\cup$ {stati}, o più genericamente possiamo scrivere $\mathcal{D}$={luoghi}. Essenzialmente i due modi so uguali, lui stesso precisa che il dominio è scritto come qualcosa di informale (non deve essere troppo restrittivo o troppo largo come dominio, tipo dominio "universo" è un cheat e non si fa)
    $\mathcal{P}$={città(x), stato(x), capitale(x,y)}, definiti come città(x)=$\begin{cases} \top \quad \text{se x è una città} \\ \bot \quad \text{altrimenti}\end{cases}$ ; stato(x)=$\begin{cases} \top \quad \text{se x è uno stato} \\ \bot \quad \text{altrimenti}\end{cases}$ ; capitale(x,y)=$\begin{cases} \top \quad \text{se x è la capitale di y} \\ \bot \quad \text{altrimenti}\end{cases}$
    $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$
    Soluzione: $\exists$x, $\exists$y citta(x)$\wedge$stato(y)$\wedge$capitale(x,y)
    Una collega suggerisce di fare la frase "ogni stato ha una città che ne è capitale". Il dominio e le altre cose so le stesse. Scriveremo: $\forall$y, Stato(y) $\implies$ $\exists$x, citta(x)$\wedge$capitale(x,y).
    Il prof suggerisce ora di fare la frase "esiste una città che è la capitale dell'italia", quindi ora $\mathcal{C}$={Italia}; allora scriviamo: Stato("Italia")$\wedge$($\exists$x città(x)$\wedge$capitale(x,"Italia"))

3. Ogni persona ha un nome. 
4. C’è almeno un libro scritto da un autore.
5. Ogni numero naturale ha un successore.
6. Tutti i gatti che vivono in casa sono vaccinati.
7. Tutti gli studenti hanno almeno un docente. 
8. Esiste un computer che è usato da tutti i dipendenti.
9. Ogni studente che supera l’esame riceve un voto.
10. Ci sono due persone che amano entrambe la stessa musica. 
      $\mathcal{D}$={esseri viventi} $\cup$ {generi musicali}
      $\mathcal{P}$={Persona(x), Genere(x), AmaGenere(x,y)}, Persona=$\begin{cases} \top \quad \text{se x è una persona} \\ \bot \quad \text{altrimenti}\end{cases}$, Genere(x)=$\begin{cases} \top \quad \text{se x è un genere musicale} \\ \bot \quad \text{altrimenti}\end{cases}$, AmaGenere(x,y)=$\begin{cases} \top \quad \text{se x ama la musica y} \\ \bot \quad \text{altrimenti}\end{cases}$
      $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$
      Scriveremo: $\exists$x,$\exists$y,$\exists$z Persona(x)$\wedge$Persona(y)$\wedge$Genere(z)$\wedge$AmaGenere(x,z)$\wedge$AmaGenere(y,z)$\wedge$(x$\neq$y)
      Se aggiungessimo una terza persona dovremmo aggiungere per essa ognuno dei 3 predicati. Se ne aggiungiamo un'altra ancora dobbiamo ripetere la cosa. In sostanza questo esempio ci fa capire che uno dei limiti della logica del primo ordine è che ha un costo molto elevato quando si aumenta il "numero" di variabili diverse su cui applicare le preposizioni (il prof dice che l'incremento del costo è quadratico)
  
11. Ogni libro è posseduto da almeno una persona. 
12. Ogni medico cura almeno un paziente in un ospedale. 
13. Se uno studente frequenta un corso e il corso ha un esame, allora lo studente deve sostenere l’esame. 
14. Ogni persona ha due genitori distinti. 
    $\mathcal{D}$={esseri viventi}
    $\mathcal{P}$={Persona(x), Genitore(x,y)}, con Persona=$\begin{cases} \top \quad \text{se x è una persona} \\ \bot \quad \text{altrimenti}\end{cases}$ e Genitore(x,y)= $\begin{cases} \top \quad \text{se x è il genitore di y} \\ \bot \quad \text{altrimenti}\end{cases}$
    $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$
    Scriviamo: $\forall$y, Persona(y) $\implies$ $\exists$x, $\exists$z Genitore(x,y)$\wedge$Genitore(z,y); ma questa soluzione ha un problema perché può essere risolta nel caso in cui x=z, quindi non stiamo dicendo che i due genitore devono essere persone distinte. Dobbiamo aggiungere a $\mathcal{P}$ la funzione Uguale(x,y)=$\begin{cases} \top \quad \text{se x=y} \\ \bot \quad \text{altrimenti} \end{cases}$  . Allora riscriviamo la soluzione corretta come:  $\forall$y, Persona(y) $\implies$ $\exists$x, $\exists$z Genitore(x,y)$\wedge$Genitore(z,y)$\wedge \text{ } \neg$Uguale(x,z). Il prof è magnanimo e ci dice che negli esercizi non dobbiamo definire ogni volta il predicato di uguaglianza e va benissimo scrivere $\forall$y, Persona(y) $\implies$ $\exists$x, $\exists$z Genitore(x,y)$\wedge$Genitore(z,y)$\wedge \text{ } \neg$x=z, oppure x$\neq$z.
15. Esiste un oggetto che tutti desiderano. 
16. Non esiste nessuno che conosce tutti. 
17. Ogni insegnante che assegna compiti corregge almeno uno di essi. 
18. Se due persone sono amici, allora condividono almeno un interesse. 
     $\mathcal{D}$={esseri viventi} $\cup$ {ambiti}
     $\mathcal{P}$={Persona(x), Interesse(x), Amici(x,y), Hainteresse(x,y)}, con Persona=$\begin{cases} \top \quad \text{se x è una persona} \\ \bot \quad \text{altrimenti}\end{cases}$, Interesse(x)=$\begin{cases} \top \quad \text{se x è un interesse} \\ \bot \quad \text{altrimenti}\end{cases}$, Amici(x,y)=$\begin{cases} \top \quad \text{se x e y sono amici simmetricamente} \\ \bot \quad \text{altrimenti}\end{cases}$, Hainteresse(x,y)=$\begin{cases} \top \quad \text{se x ha interesse in y} \\ \bot \quad \text{altrimenti}\end{cases}$
     $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$
     Scriviamo: $\forall$x,$\forall$y, Persona(x)$\wedge$Persona(y)$\wedge$Amici(x,y)$\implies \exists$z, Interesse(z)$\wedge$Hainteresse(x,z)$\wedge$Hainteresse(y,z). In questa frase anzitutto notiamo come serve usare il $\forall$ su ogni x e y, perché altrimenti potremmo avere una coppia di persone che non sono amici ma hanno lo stesso interesse. Successivamente non serve specificare, come invece nell'esercizio prima, che x$\neq$y perché nella definizione di Amici(x, y) diamo per scontato che x e y sono distinti. E' una questione di interpretazione di linguaggio naturale: specificarlo non è un errore, ma l'esistenza del predicato Amici(x, y) non lo rende strettamente necessario. In poche parole: se sostituiamo sia x che y con la stessa costante "Luca", la frase rimane vera; se ci aggiungiamo la disuguaglianza x$\neq$y il caso non si pone proprio e la frase continua ad andare bene.
19. Ogni numero dispari è diverso da ogni numero pari. 
20. Per ogni problema esiste una soluzione, ma non tutte le soluzioni sono corrette.