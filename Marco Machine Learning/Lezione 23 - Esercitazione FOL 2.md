Lezione 23 - 24.04.2025

21. Chi non ha mai letto un libro non può essere considerato un intellettuale. 
     $\mathcal{D}$={persone} $\cup$ {cose}
     $\mathcal{P}$={Intellettuale(x), Libro(x), Leggere(x,y)}, con Intellettuale(x)=$\begin{cases} \top \quad \text{se x è un intellettuale} \\ \bot \quad \text{altrimenti}\end{cases}$, Libro(x)=$\begin{cases} \top \quad \text{se x è un libro} \\ \bot \quad \text{altrimenti}\end{cases}$  , Leggere(x,y)=$\begin{cases} \top \quad \text{se x legge y} \\ \bot \quad \text{altrimenti}\end{cases}$ 
     $\mathcal{C}=\varnothing, \mathcal{F}=\varnothing$
     Scriviamo: $\forall$x Intellettuale(x) $\implies$ $\exists$y Leggere(x, y)$\wedge$Libro(y)
22. Se una persona non rispetta le regole, allora non può far parte del consiglio. 
23. Se un computer non ha accesso alla rete, allora non può scaricare aggiornamenti. 
24. Se una persona non ha una licenza valida, allora non può guidare legalmente. 
25. Chi non partecipa attivamente non ha diritto di voto.
26. Chiunque non abbia letto tutti i documenti richiesti non potrà sostenere alcun esame, a meno che non abbia un permesso speciale.
27. Se un sistema rifiuta tutte le credenziali corrette, allora non è sicuro.
28. Chiunque non sia stato verificato da almeno due revisori indipendenti non può essere accettato per la conferenza.
     $\mathcal{D}$={persone} $\cup$ {attività}
     $\mathcal{P}$={Ricercatore(x), Revisore(x), Conferenza(x), Verifica(x, y), Accettato(x, y)}, con Ricercatore(x)=$\begin{cases} \top \quad \text{se x è un ricercatore} \\ \bot \quad \text{altrimenti}\end{cases}$  , Revisore(x)=$\begin{cases} \top \quad \text{se x è un revisore} \\ \bot \quad \text{altrimenti}\end{cases}$, Conferenza(x)=$\begin{cases} \top \quad \text{se x è una conferenza} \\ \bot \quad \text{altrimenti}\end{cases}$, Verifica(x, y)=$\begin{cases} \top \quad \text{se x è verificato da y} \\ \bot \quad \text{altrimenti}\end{cases}$, Accettato(x, y)=$\begin{cases} \top \quad \text{se x è accettato a y} \\ \bot \quad \text{altrimenti}\end{cases}$
     $\mathcal{C}$={"Conf"}, il prof ci da per costante una data conferenza, giusto per variare la tipologia di esercizio.
     $\mathcal{F}=\varnothing$
     Scriviamo: $\forall$x Ricercatore(x) $\wedge$ Accettato(x, "Conf") $\wedge$ Conferenza("Conf") $\implies$ $\exists$y, $\exists$z Revisore(y) $\wedge$ Verifica(y, x) $\wedge$ Revisore(z) $\wedge$ Verifica(z, x) $\wedge$ y$\neq$z
29. Un giocatore è in stallo se non è sotto scacco, ma non ha mosse legali disponibili.
     ...
     $\forall$x Giocatore(x)
