![[Pasted image 20240118001311.png]]
![[Pasted image 20240118001537.png]]
![[Pasted image 20240118002017.png]]
![[Pasted image 20240118002558.png]]
![[Pasted image 20240118002751.png]]
![[Pasted image 20240118003151.png]]
![[Pasted image 20240118003259.png]]
# Rappresentazione degli output negli archi
A differenza delle tradizionali rappresentazione degli output all'interno dei nodi, si adotterà un approccio diverso. L'output, in questo caso, dipende da due fattori chiave:
- Input
- Stato del sistema
Pertanto, non è più possibile legare strettamente l'output al nodo
Per superare questa sfida, si rappresenterà allora sia l'input che l'output direttamente sugli archi. 
Ogni arco conterrà quindi una coppia di informazioni "in-out", dove:
- "In" rappresenta una configurazione specifica dell'input al tempo T
- "Out" rappresenta invece l'output generato in risposta a un preciso input nello stesso intervallo di tempo
## Esempio
![[Pasted image 20240118003449.png]]
Ad esempio, considerando un automa a stati finiti con tre stati:
- S0
- S1
- S2
L'etichetta sull'arco S0 e S1 non rappresenterà solo la transizione fra questi dati, ma anche l'input 00 e l'output 00 generato in rispsota a un preciso input. Allo stesso modo, un altoro arco fra S0 e S2 rappresenterà l'input 01 e output 10. 
Questa strategia ci consente di rappresentare efficacemente la dipendenza dell'output sia dallo stato di partenza che dall'input, integrando entrambi come componenti essenziali dell'etichetta degli archi. 
Quindi, la componente "input" dell'etichetta di ogni arco rappresenta una configurazione specifica dell'input, utilizzata per passare da uno stato all'altro. La componente "output" in rosso dell'etichetta dell'arco rappresenta l'output generato in rispsota a un input specifico e da uno stato specifico. Questo approccio rende possibile modellare in modo efficace il comportamento del sistema. 
## Definizione delle tabelle di stato e prossimo stato
![[Pasted image 20240118003840.png]]
![[Pasted image 20240118004012.png]]
![[Pasted image 20240118004045.png]]
![[Pasted image 20240118004140.png]]
![[Pasted image 20240118004254.png]]
![[Pasted image 20240118004420.png]]
![[Pasted image 20240118004503.png]]
Si consideri adesso come definire le tabelle di stato e di prossimo stato all'interno del sistema. Si inizia dalla tabella di stato, dove ogni stato è rappresentato da una combinaizone di bit. Ad esempio, per tre stati, serviranno due bit (poichè 2^2 = 4). 
Successivamente, si definisce la tabella del prossimo stato, che determina come calcolare il prossimo stato in base all'input corrente e allo stato corrente. Le voci nella tabella sono qui organizzate in base allo stato corrente e all'input. 
Per ciascuna combinazione è indicato il prossimo stato, permettendoci quidni di stabilire la sequenza di stati in base all'input. 
Il processo ci consente di definire in modo efficace il comportamento del sistema, tenendo conto delle condizioni dello stato e degli input. Le tabelle saranno fondamentali per la modellazione del circuito. 
## Progettazione di un semaforo intelligente per un incrocio
![[Pasted image 20240118004514.png]]
Si veda quindi la progettazione di un circuito estremamente semplificato per la gestione di un semaforo intelligente in un incrocio di due strade. Questo semaforo si basa su deu componenti principali:
- Sensori
- Attuatori
### Sensori: mscar e iwcar
![[Pasted image 20240118004625.png]]
I sensori, chiamati "mscar" e "iwcar", svolgono un ruolo fondamentale nella gestione del semaforo intelligente. Questi sensori rivelano la presenza di vecioli in attesa delle direzioni nord-sud e est-ovest, rispettivamente. La rappresentazione di questi sensori è binaria: 
- 1 indica la presenza di veicoli in attesa
- 0 indica l'assenza di veicoli
### Attuatori
![[Pasted image 20240118005006.png]]
Gli attuatori, noti come "nslight" e "iwlight", sono respnosabili di controllare le luce del semaforo:
- Quando nslight è 1, il semaforo nord-sud è verde, consentendo il passaggio in quella direzione
- Qaudno iw light è 1, indica il verde per la direzione est-ovest
- Quando entrambi gli attuatori sono impostati su 0, il semaforo mostra rosso in entrambe le direzioni
Per il funzionamento di un semaforo intelligente, è essenziale considerare i dati di input dai sensori per determinare quando è appropriato cambiare lo stato dle semaforo. Ad esempio, il semaforo rimarrà verde per una data direzione finchè vi saranno veicoli in attesa in quella direzione o fino a quando scadrà un certo intervallo di tempo. Questa strategia consente anche di ottimizzare il flusso del traffioc dell'incrocio. 
### Implementazione di mappe di Karnaught
La progettazione del circuito richiede l'implementazione di mappe di Karnaught per gestire sia il prossimo stato che l'output in base ai dati di input. Il processo è simile agli altri circuiti, con l'obiettivo però di stabilizzare il circuito di stato e di output. 
### Esempio di semaforo e progettazione sequenziale
Viene quindi presentato un semaforo, dove i sensori rilevano la presenza di veicoli in attesa e gli attuatori controllano il funzioanmento delle luce del semaforo in base a tali informazioni. Il circuito è progettato quindi per ottimizzare il flusso del traffico in un incrocio, mantenendo il verde il più a lungo possibile nella direzione in cui vi sono i veicoli in attesa.
NB, il semaforo intelligente si basa sulle gestione di due semafori opposti, nord-sud ed est-ovest, in modo che siano verdi in momenti alterni
#### Definizione degli stati di input e output
La progettazione inizia con la definizione degli stati del semaforo intelligente. In questo caso, ci son due stati possibili:
- NS-green (nord-sud verde)
- EW-green (est-ovest verde)
Questi stati rappresentano le condizioni in cui una delle coppie di semafori è verde
Per definire quindi gli output associati a ciascuno di questi stati, utilizziamo la notazione "1-0" e "0-1". Ad esempio, "1-0" rappresenta l'output in cui i semafori nord-sud sono verdi (1) e quelli est ovest sono rossi (0). 
Viceversa invece per la notazione "0-1". 
#### Transizione fra gli stati
Per gestire la transizione fra gli stati, consideriamo il comportamento dei sensori di traffico e le regole del semaforo intelligente. Ad esempio, se il semaforo nord-sud è verde, e, alla fine del periodo stabilito, i sensori est-ovest rilevano la presenza di veicoli in attesa, passeremo allo stato "EW-Green" (est-ovest verde) in cui i semafori est-ovest diventano verdi. 
Tuttavia, se non ci sono veicoli in attesa in direzione est-ovest alla fine del periodo, il semaforo nord-sud rimarrà verde, e quindi rimarrà nello stesso satto "NS-green".
Per rappresentare queste transizioni in modo compatto, utilizziamo una notazione con la variabile X, che rappresenta qualsiasi valori din input che non influenzerà la decisione di transizione fra gli stati. Ad esempio, se siamo nello stato "NS-green" e il sensore est-ovest (EW-Gard) rileva che nessun veicolo è in attesa, rimarremo nello stesso stato "NS-green" perchè non vi sarà motivo di cambiare stato. 
#### Progettazione del circuito sequenziale
Il circuito deve contenere un registro con un solo bit che chiameremo "S", per memorizzare quindi lo stato corrente del semaforo. 
Successivamente, implementeremo la funzione "next state", che determina il prossimo stato in base allo stato corrente e all'input. La funzione "next state" considera sia lo stato corrente che l'input per decidere se passare a un altro stato, o rimanere nello stesso dato. 
La progettazione del circuito si basa sulel transizioni che si sono definite prima. Utilizziamo quindi la variabile "X" per rappresentare i valori di input che non influiscono la transizione. Ad esempio, se il semaforo è nello stato "NS-Green" e il sensore est-ovest (EW-Gard) rileva che nessun veicolo è in attesa, il circuito rimarrà comunque nello stato "NS-green". 
Si noti come in questa fase vengono utilizzati "flip-flop" e porte logiche per implementare la logica del cirucito e le transizioni fra gli stati. 
Il circuito sequenziale sarà così in grado di gestire il comportamneto del semaforo intelligente, passando automaticamente fra i due diversi stati in base alle condizioni del traffico. 
##### Utilizzo del flipf-flop
Il sistema del semaforo intelligente regola le fasi del semaforo nord-sud ed est-ovest in base alle condizioni del traffico utilizzando questo meccanismo. 
Eì improtante notare quidni che il sistema del semaforo intelligente tiene princiaplmente in conto dei sensori del traffico est-ovest (ewgard) quando questi sono attivi, mentre i sensori di traffico nord-sud (nsgard) non influenzano le decisioni del semaforo. Quando ewgard è uguale a 1, passiamo al sistema di semaforo est-ovest (ewgreen). In caso contrario, rimarremo nel sistema del semaforo est-ovest (ewgreen)
##### Costruzione della tabella di verità
Si crea quindi una tabella di verità per le diverse combinazioni di variabili di ingresso. Le variabili coinvolte includono:
- S (stato corrente)
- NS-gard (sensore di traffico nord-sud)
- EW-gard (sensore di traffico est-ovest)
La tabella di verità ci consente di vedere in quali configuraizoni le uscite dovrebbero essere attive (1) o disattive (0). In particolare, notiamo che ci sono 4 diverse combinazioni in cui l'uscita deve essere attiva:
- Quando S è 0 e EW-gard è 1
- Quando S è 1 e EW-gard è 1
- Qaundo S è 0 e NS-gard è 0
- Quando S è 1 e NS-gard è 0 e EW-gard è 1. 
Le altri configurazioni, invece, portano a uscita di 0. 
##### Espressioni per i nuovi stati
![[Pasted image 20240118005827.png]]
Le equazioni per calcolare i nuovi stati (Snew o S*) dipendono dalle variabili di ingresso. Ad esempio, NOT S ed EW-gard vengono messi in AND per ottenere il risultato per EW-NEW, mentre S ed EW-GARD vengono messi in AND con NOT-NS-gard per ottenere il risultato di NS-NEW. Queste equazioni riflettono come i nuovi stati sono determinati dalle condizioni del traffico e dallo stato corrente. 
##### Progettazione del circuito
![[Pasted image 20240118010026.png]]
Per progettare il circuito, colleghiamo direttamente S a EW-light, poichè quando S è 0, EW-light deve essere attiva. Allo stesso modo, not s viene utilizzato per generare NS-light. Queste due uscite rappresentano i semafori nord-sud ed est-ovest
Per il calcolo dei nuovi stati, usiamo porte logiche AND, OR e NOT per combinare le variabili di ingresso come specificato nelle equazioni. Il risultato è il nuovo stato che entra nel registro per determinare il comportamento futuro del sistema di semaforo. 
##### Frequenza di clock
![[Pasted image 20240118010741.png]]
La frequenza di clock determina la frequenza con cui il nuovo stato viene calcolato. La frequenza del clock è fondamentale per determinare quanto spesso il sistema di semaforo cambierà la configurazione. Questo dettaglio dipende dalle esigenze speicifche dell'incrocio e può variare di caso in caso. 
##### Sincronizzazione dei circuiti sequenziali con clock
Per garantire il corretto funzionamento dei circuiti sequenziali, è essenziale sincronizzare le operazioni con un segnale di clock. Il segnale di clock è un segnale periodico che regola il momento in cui il circuito effettua le sue operazioni. In altre parole, il clock determina la frequenza con cui le operazioni vengono eseguite.
##### Stabilità dell'output e variazione dell'input
Durante un periodo specifico, l'output di un circuito sequenziale rimane stabile, il che significa che non cambierà fino al prossimo ciclo del clock. Ciò garantisce che l'output del circuito non fluttui continuamente, garantendo la coerenza delle operazioni.
È importante notare che, anche se gli input del circuito sequenziale, ad esempio da sensori posti sull'asfalto, cambiano continuamente in risposta al traffico in arrivo o alla loro assenza, ciò non si traduce in cambiamenti continui dell'output del circuito. L'output cambia solo quando viene ricevuto il segnale di abilitazione, che determina il caricamento dello stato successivo.
##### Frequenza del clock
La frequenza del clock è un aspetto fondamentale nella sincronizzazione dei circuiti sequenziali. La frequenza con cui il clock passa da un ciclo all'altro determina la frequenza delle operazioni del circuito. Pertanto, la scelta della frequenza del clock deve essere basata sulle specifiche esigenze del sistema che il circuito controlla.
Per esempio, se desideriamo che il circuito utilizzi i dati dai sensori per determinare la sequenza del semaforo solo una volta all'infinito, la frequenza del clock dovrebbe essere inversamente proporzionale. In altre parole, se misuriamo il tempo in secondi e la frequenza in hertz, la frequenza dovrebbe essere pari all'inverso del periodo desiderato. Ad esempio, se vogliamo una sequenza una volta al minuto, la frequenza del clock dovrebbe essere di un sessantesimo di hertz, ossia 0,17 hertz.