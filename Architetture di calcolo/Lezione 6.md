# Rappresentazione dei valori numerici
Nei computer, i valori numerici vengono rappresentati quantitativamente in modo digitale. Qeusto significa che utilizzamo simboli così da rappresentare valori su una scala, e il sistema di conversione binario è il più comune, essendo questo basato su due simboli distinti
![[Pasted image 20231204100115.png]]
## Sistemi di rappresentazione numerica
Oltre al sistema binario però esistono anche altri sistemi di rappresentazione numerica, come il sistema decimale. 
Nel computer è però utilizzato soprattutto il sistema binario. 
![[Pasted image 20231204100158.png]]
![[Pasted image 20231204100340.png]]
![[Pasted image 20231204100350.png]]
### Rappresentazione decimale
Per comprendere come un numero decimale viene effettivamente rappresentato, si consideri come esempio il numero 2001. Ogni cirfra di questo numero ha un valore che dipende dalla sua posizione nel numero stesso. 
Ad esempio, 2001 si scompone in una somma di cifre moltiplicate per potenze di 10 in base alla loro posizione:
- Il numero "1" rappresenta le unità, quindi vale 1. 
- Il numero 0 rappresenta le decine
- Un altro 0 rappresenta le centinaia
- Il 2 rappresenta invece le migliaia, quindi vale 2000
Pertanto, il valore complessivo del numero 2001 è 2000 + 0 + 0 + 1 = 2001
![[Pasted image 20231204100358.png]]
![[Pasted image 20231204100531.png]]
### Rappresentazione binaria
Per la rappresentazione binaria di un altro numero, come ad esempio 2001, si avrà una rappresentazione equivalente a 11111010001. 
Per determinarne quindi il valore, dobbiamo calcolare il valore di ciascuna fibra in base alla sua posizione. 
- Cominciando da destra, si rappresenterà la cifra 2^0, con valore uguale a 1. 
- La cifra successiva a sinsitra rappresenta 2^1 x 0, quindi valore 0
- Continuando così, assegnamo a ciascuna cifra il valore in base alla sua posizione
In generale, la rappresentazione binaria di un numero è quindi una somma di potenze di 2, dove ogni potenza è moltiplicata per 1 o per 0, a seconda del valore della cifra. Ad esempio, 2001 in binario è 2^10 + 2^9 + 2^6 + 2^5 + 2^4 + 2^0, che sommato darà quindi 2001.
![[Pasted image 20231204100539.png]]
![[Pasted image 20231204100546.png]]
### Altri sistemi di rappresentazione
Oltre al decimale e al binario, ci sono altri sistemi di rappresentazione numerica, ma il principio di base rimane lo stesso: attribuiamo qui un valore alle cifre in base alla loro posizione all'interno del numero, usando la base del sistema in questione. 
Inoltre, a volte, viene aggiunto un indicatore di base sotto al numero così da specificare la base utilizzata. Questo indicatore aiuta quindi a distinguere fra diversi sistemi di rappresentazione numerica. 
![[Pasted image 20231204100555.png]]
### Conversione da ottale a decimale
Per convertire un numero ottale in decimale, dobbiamo valutare il valore di ciascuna cifra in base alla sua posizione. Le cifre ottali vanno raggruppate in gruppi da tre e convertite in decimale. 
Ad esempio, il numero 3721 in base 8 può essere convertito in 7211 in base 10. 
![[Pasted image 20231204100602.png]]
### Conversione da esadecimale a decimale
Anche la conversione da esadecimale a decimale segue lo stesso principio. 
Dobbiamo valutare il valore di ciascuna cifra in base alla sua posizione. Tuttavia, nel sistema esadecimale, le cifre vanno da 0 a 15, e le lettere da A a F rappresentano le cifre da 10 a 15. 
Quindi, D rappresenta 13 in base 10. Ad esempio, il numero 7D in base 16 è equivalente a 125 in base 10. 
### Conversione da ottale a binario
La conversione da ottale a binario segue una procedura simile. Le cifre otali venogno convertite in gruppi di tre cifre binarie e poi combinate. Ad esempio, il numero 125 in ottale è equivalente a 101 010 101 in binario. 
### Considerazione sulla conversione
![[Pasted image 20231204100620.png]]
Quando si guarda un numero binario, l'ultima cifra, o la cifra più a destra, denota se il numero sarà pari o dispari. 
Se l'ultima cifra è 1 il numero sarà dispari, altrimenti sarà pari. 
Questo è valido perchè le potenze di 2 successive a quella più a destra sono pari. 
### Conversione da binario a esadecimale e viceversa
La conversione fra binario ed esadecimale o viceversa segue la stessa logica dei raggruppamenti. Tuttavia, i gruppi sono di quattro cifre nel caso dell'esadecimale. 
Quindi, quando vogliamo convertire da binario a esadecimale, raggruppiamo le cifre binarie in gruppi da quattro e poi convertiamo ciascun gruppo in esadecimale. Il processo ivnerso è valido anche per la conversione da esadecimale a binario. 
### Calcolo delle potenze di 2
Prima di iniziare la conversione, dobbiamo avere familiarità con le potenze di 2, che sono essenziali per questo processo. 
Le potenze di 2 iniziano con 2^0, che è anche uguale a 1, e poi aumentano esponenzialmente. 
#### Decomposizione del numero decimale
![[Pasted image 20231204100640.png]]
Per convertire un numero decimale in binario, iniziamo sottraendo dal numero da convertire di 2 più grande che sia inferiore al numero. 
Ad esempio, per il numero decimale 1492.25 la potenzia di 2 più grande inferiore è 2^10 (1024). Quindi, decomporremo il numero in 1024 + 468.25. 
#### Ripetizione della decomposizione
![[Pasted image 20231204100649.png]]
Proseguiamo quindi con la deocmposizione del valore rimanente (468.25) fino a quando raggiungiamo il risultato finale. Ad esempio, 468.25 viene deocmposto in 256 + 212.25 e così via. 
Continueremo quindi fino a che non raggiungeremo il valore di 0.25
#### Conversione dei resti in binario
Ogni volta che decomponiamo il numero in una somma, otteniamo una serie di potenzie di 2, e queste potenze corrispondono alle posizioni in cui vi saranno le cifre binarie. 
Ad esempio, 2^10 corrisponde alla posizione 10, mentre 2^8 alla posizioen 8 e così via. 
### Creazione della rappresentazione binaria
Ogni volta che abbiamo una potenza di 2 nell'espressione, mettiamo un "1" nella posizione corrispondente nella rappresentazione binaria. Tutte le altre posizioni contengono "0". Alla fine si otterrà quindi una stringa binaria, che rappresenta il numero decimale
#### Determinare il valore dei bit
Per calcolare il valore di un numero binario, dobbiamo iniziare dalla posizione più a sinistra, anche nota come "bit numero 10". Questo bit viene valutato come 1 perchè fa parte della decomposizione in base 2. Successivamente valutiamo il bit in posizione 9, che è 0, poichè 2 alla 9 non fa parte della decomposizione. 
Continueremo quindi con la valutazione per ciascuna posizione, assegnando anche valori in base alla decomposizione.
##### Gestione della parte frazionata
Nel caso di numeri frazionari, dobbiamo considerare anche la parte a destra del punto decimale. In questo caso useremo esponenti negativi di 2 così da indicare le posizioni a destra del punto. Ad esempio, 2 elevato alla meno 2 rappresenta la posizione meno 2, che contiene un 1. 
Invece, 2 elevato alla meno 1 rappresenta la posizione meno 1, contenente uno 0 poichè 2 alla meno 1 non fa parte della decomposizione. 
###### Conversione in binario frazionario
Per convertire un numero decimale frazionario in un numero binario frazionario associamo ai bit una serie di valori basati sulla decomposizione in base 2. Le posizioni con un valore di 1 nella decomposizione ricevono un "1" nella rappresentazione binaria, mentre le altre posizioni contengono "0". 
##### Verifica del processo
Per confermare la correttezza del processo di conversione, possiamo effettuare l'operazione inversa, cioè la conversione da binario a decimale. Se il risultato coincide con il numero decimale originale, allora abbiamo eseguito correttamente la conversione. 
#### Conversione da decimale a binario
Esiste anche un metodo più semplice per convertire un numero decimale in binario, che consiste nel ripetere la divisione per 2. Ogni volta che dividiamo, otterremo un resto che sarà 0 o 1, e questi resti, letti in ordine inverso, costituiranno la rappresentazione binaria del numero decimale. 
#### Conversioni fra diverse basi
Per convertire da una base diversa da quella binaria, come ottale o esadecimale, possiamo passare prima al sistema binario e poi alla base desiderata. Ad esempio, per convertire da decimale a esadecimale, passeremo prima da decimale a binario e poi da binario a esadecimale. 
E' importante notare che il valore numerico di un numero non cambia durante il processo di conversione fra diverse rappresentazioni. Il processo può anche comportare molteplici passaggi, ma il valore resta invariato. 
# Dimensione limitata della memoria
![[Pasted image 20231204100658.png]]
La memoria del computer ha una dimensione limitata, ma ciò non implica che la rappresentazione die numeri sia anch'essa limitata. In passato, i registri dei computer di prima generazione avevano una dimensione tipica di 8 bit, equivalente a un byte. Questo concetto ha portato all'uso di multipli del byte, come il kilobyte, il megabyte etc etc. 
## I multipli di Byte e delle Word
![[Pasted image 20231204100706.png]]
Oltre ai byte, nei computer si utilizzano anche le "word", che sono multipli del byte e di solito corrispondono alla dimensione dei registri o delle aree di memoria del computer. 
Ad esempio, in nu computer a 32 bit, una word è composta da 4 byte (32 bit), mentre in un computer a 64 bit, una word è costituita da 8 byte (64 bit). 
Il numero di valori rappresentabili in una word è dato da 2 elevato alla sua dimensione in bit. 
![[Pasted image 20231204100716.png]]
### Conversione dei multipli del byte
Per evitare la necessità di memorizzare i nomi dei multipli, vengono utilizzati simboli comuni come il KB, MB, GB. Questi simboli rappresentano potenze di due e sono definiti su base binaria. 
### Numeri negativi e rappresentazione
![[Pasted image 20231204100724.png]]
La rappresentazione dei numeri engativi può essere gestita in diveris modi. Una possibile rappresentazione utilizza un bit per indicare il segno del numero (positivo o negativo), seguito anche dai restanti bit per rappresentare il valore assoluto. 
Un'altra rappresentaizone comune è quella del "complemento a 2", che semplifica le operazioni di differenza, rendendo possibile anche l'utilizzo della stessa unità logico-aritmetica (ALU), così per sommare e sottrarre i numeri. 
![[Pasted image 20231204100734.png]]
### Uniformità nella rappresentazione dello 0. 
Idealmente, un sistema di rappresentazione dovrebbe garantire che lo 0 sia rappresentato in un solo modo, evitando ambiguità. 
Un aspetto improtante è che non ci siano due diverse rappresentazioni che attraversano lo 0. 
In questo contesto si menziona anche il "modulo di segno", così per risolvere il problema. 
### Condizioni di rappresentazione ideale
Due condizioni ideali sono richieste per la rappresentazione dei numeri nel computer: la preservazione di un'unica rappresentazione dello zero e la possibilità di avere lo stesso disegno per numeri positivi e negativi. 
#### Difficoltà nella rappresentaizone dello 0
La rappresentazione di un unico zero è difficoltosa perchè complessa da ottenere. 
La seconda condizione è ancora più problematica. 
Ad esempio, con 10 bit di combinazioni possibili, i numeri positivi vanno da 0 a 1023. Tuttavia, se si desidera rappresentare anche i numeri negativi, s deve sacrificare un intervallo, rendendo difficile soddisfare questa condizione. 
#### Rappresentazione modulo e segno
Nel sistema di rappresentazione modulo e segno, il primo bit rappresenta il segno del numero (0 per positivo, 1 per negativo), mentre i restanti bit rappresentano il valore assoluto del modulo. 
Questa rappresentaizone implica quindi che 0 può essere sia negativo che positivo.
#### Rappresentazione complemento a due
![[Pasted image 20231204100742.png]]
La rappresentazione complemento a due è utilizzata per rappresentare numeir negativi in modo diverso dalla rappresentaizone modulo e segno. Per ottenere il complemento a due di un numero negativo, si invertono tutti gli 0 in 1 e si aggiunge 1 al risultato. 
Questo sistema semplifica quindi le operazioni di somma e sottrazione. 
La rappresentazione del complemento a due garantisce che la somma di un numero positivo e del suo complemento a due negativo dia come risultato 0. 
##### Sommare e riportare in binario
![[Pasted image 20231204100751.png]]
Nel sistema binario, quando si sommano due bit, ci sono quattro possibili casi:
- 0 + 0 = 0
- 0 + 1 = 1
- 1 + 0 = 1
- 1 + 1 = 0 con riporto di 1.
Questi casi sono analoghi alla somma dei numeri decimali, ma con valori binari. 
Ogni somma binaria produce una somma e un eventuale riporto. 
#### Sommare due bit per volta
Quando si sommano due bit per volta, è possibile che un riporto di una somma influenzi la somma successiva. Ad esempio, 1 + 1 può generare un ripoto, che viene considerato nella somma successiva. 
##### Gestire il riporto
![[Pasted image 20231204100803.png]]
La gestione del riporto è cruciale nella somma di numeri binari. Se un riporto si verifica durante la somma di due bit, deve essere considerato nella somma successiva, poichè influenzerà anche il risultato finale. 
Il riproto può essere quindi prodotto da qualsiasi somma, che dia come risultato un valore maggiore di uno. 
##### Circuiti sommatore
I circuiti sommatore sono ciruciti elettronici in grado di sommare due parole binarie in complemento a due e gestire i riporti. Questi circuiti sono fondamentali per la rappresentaizone e la manipolazione dei numeri binari nei computer. 
##### Risoluzione degli esercizi
Le basi fondamentali per risolvere esercizi più complessi coinvolgono somme e sottrazioni di numeri binari in complemento a due. 
##### Ignorare il riporto
![[Pasted image 20231204100814.png]]
In alcune situazioni, il riproto generato dalla somma di numeri in complemento a due può essere ignorato: questo avviene quando i numeri sommati sono di segno opposto
![[Pasted image 20231204100830.png]]
##### **L'Overflow nei Numeri in Complemento a Due**
![[Pasted image 20231204100841.png]]
Il problema dell'overflow si presenta quando sommiamo due numeri in complemento a due e otteniamo un risultato che supera i limiti della rappresentazione binaria, causando un errore nei calcoli.
![[Pasted image 20231204100850.png]]
![[Pasted image 20231204100902.png]]
##### **Gestione dei Bit di Segno**
![[Pasted image 20231204100911.png]]
Nel complemento a due, il bit più significativo (il bit di segno) rappresenta il segno del numero. Se il bit di segno è 0, il numero è positivo; se è 1, il numero è negativo. I restanti bit rappresentano il valore assoluto del numero.

##### **Calcolo dell'Overflow**
![[Pasted image 20231204100919.png]]
Per calcolare l'overflow, dobbiamo confrontare gli ultimi due riporti ottenuti durante la somma. Se i due riporti sono diversi, c'è una situazione di overflow. In altre parole, se il riporto usato per calcolare i bit di segno è diverso dal riporto ottenuto sommando i bit di segno, allora si verifica l'overflow.
![[Pasted image 20231204100927.png]]
##### **Esempio Pratico**
Per chiarire il concetto, prendiamo un esempio in cui sommiamo due numeri in complemento a due: 10 e -3. Eseguiamo la somma bit per bit e osserviamo come si verifica l'overflow quando i due riporti sono discordi.

##### **Risoluzione dell'Overflow**
L'overflow è un errore nei calcoli che deve essere rilevato e gestito. Spesso, nei computer, ci sono circuiti appositi che monitorano gli ultimi due riporti e segnalano un overflow quando si verifica. Riconoscere e gestire l'overflow è essenziale per evitare errori nei calcoli e nel trattamento dei dati binari.