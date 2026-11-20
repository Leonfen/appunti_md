Lezione 20 - 15.04.2025

Vediamo ora il Backward Chaining in logica del primo ordine. Come in quello visto nella [[Lezione 16 - Inferenza Logica]] in questo algoritmo diremo che un fatto B è deducibile se nella KB c’è una regola del tipo A ⇒ B. Data una KB e una lista di query $\mathbb{Q}$ selezioniamo ciascun elemento della lista di query da verificare e cerchiamo una regola nelle KB in cui questo elemento appare. Nella logica di primo ordine abbiamo una forma del tipo:
$$
A_{1},A_{2},A_{3},\dots A_{N} \implies B
$$
Quindi dobbiamo aggiungere diverse preposizioni A alla $\mathbb{Q}$ per verificarle. Se una delle premesse non è deducibile non lo è neanche B. Possono esserci più premesse che verificano B, basta che una sia vera affinché B sia verificato, purché ogni volta che effettuiamo una sostituzione bisogna verificare che questa sia compatibile con il resto della premessa.

Applichiamolo sullo stesso esempio del Forward Chain: "La legge dice che per un cittadino statunitense è un crimine vendere armi ad una nazione pericolosa. La Corea, paese nemico degli USA, possiede dei missili. Tutti i suoi missili le sono stati venduti dall’agente statunitense Smith."
KB: 
- Fatti
    - F1: Possiede(Corea, M), 
    - F2: Missile(M),
    - F3: Statunitense(Smith), 
    - F4: Nemici(Corea, USA)
- Regole
    - R1: Statunitense(x), Arma(y), Vende(x, y, z), Pericolosa(z) ⇒ Criminale(x), 
    - R2: Missile(x), Possiede(’Corea’, x) ⇒ Vende(’Smith’, x, ’Corea’), 
    - R3: Missile(x) ⇒ Arma(x), 
    - R4: Nemici(x, ’USA’) ⇒ Pericolosa(x)}
$\mathbb{Q}_{0}$={Criminale(Smith)}
...

esempio sulla contraddizione di antonio che si deve laureare a luglio.

Dal punto di vista applicativo noi vorremmo far laureare antonio, ovvero se avesse accettato il voto di AI. Dunque sull'esempio possiamo dire che esiste una sequenza di deduzioni che ci avrebbe restituito Antonio laureato, ma non la otteniamo con l'algoritmo di forward. Di fatti con l'algoritmo di forward non è detto che tu arrivi a quell'obbiettivo, dato che poste delle scelte ottieni due alberi diversi. ora passiamo all'algoritmo di backward. 