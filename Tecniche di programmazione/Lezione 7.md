# Alberi decisionali
![[Pasted image 20240614013217.png]]
Gli alberi decisionali sono un modello di supporto alle decisioni strutturato anche come un grafo ad albero, dove ogni singolo nodo ne rappresenta una decisione basata su un certo insieme di informaizoni. All'estermità delle ramificazioni dell'albero, troviamo anche le risposte o le decisioni finali basate sul percoso attraverso i nodi. 
## Strategie di attraversamento in un albero binario

In un albero binario, ci sono tre strategie comuni per attraversare i nodi:
1. Inordine: vista prima il sottoalbero sinistro, poi il nodo stesso e infine il sottoalbero destro
2. Anticipato (pre-order): visita prima il nodo corrente, poi il sottoalbero sinistro e infine quello destro
3. Posticipato (post-order): visita prima il sottoalbero sinistro, poi il sottoalbero destro e infine il nodo corrente. 
### Esempio di attraversamento inordine in pseudocodice
inorder_tree_walk(x):
    if x != NIL:
        inorder_tree_walk(x.left)
        print(key[x])
        inorder_tree_walk(x.right)
### Rappresentazione degli alberi generici
Negli alberi generici, ogni nodo può avere un numero variabile di figli anzichè solo due. Per rappresentarli, utilizziamo quindi una struttura di dati diversa, dove ogni nodo ha un puntatore al suo primo figlio e un puntatore al suo fratello più a destra. Questo permette anche di formare catene di nodi a ogni livello dell'albero, facilitando così l'aggiunta di nuovi nodi a ogni livello dell'albero, faciltiando l'aggiunta di nuovi nodi come fratelli. 
### Implementazioni delle funzioni di attraversamento in C++
#### Definizione della struttura a nodo per alberi binari
```
struct Nodo {
    int key;
    Nodo* left;
    Nodo* right;
    Nodo(int k) : key(k), left(nullptr), right(nullptr) {}
};
```
#### Funzione di attraversamento inordine
```
void inorder_tree_walk(Nodo* x) {
    if (x != nullptr) {
        inorder_tree_walk(x->left);
        std::cout << x->key << " ";
        inorder_tree_walk(x->right);
    }
}
```
#### Definizione della struttura nodo per alberi genetici
```
struct NodoGenerico {
    int key;
    NodoGenerico* child;
    NodoGenerico* sibling;
    NodoGenerico(int k) : key(k), child(nullptr), sibling(nullptr) {}
};
```
Le funzioni di attraversamento degli alberi binari possono essere adatte per gli alberi genetici modificando la struttura dei nodi e i puntatori ai figli. 
#### Inserimento in grafi binari
In un grafo binario odrinato, l'inserimento di un nuovo nodo è più complesso perchè deve rispettare anche l'ordinamento del grafo stesso. Ogni nodo ha regole precise: i valori più grandi si trovano a destra e quelli più piccoli a sinistra rispetto al nodo padre. Perciò, trovare il punto esatto per inserire il nuovo nodo richiede anche un'attenta analisi dei valori presenti al grafo. 
##### Algoritmo di inserimento
Esistono diversi approcci per l'inserimento di un nuovo nodo in un grafo binario:
1. Sostituzione di vettori limitati: se il grafo è rappresentato tramite vettori limitati, si possono sostituire i valori nel vettore precedente con gli indirizzi nel nuovo vettore nache più grande
2. Ricostruzione del grafo: altro approccio consiste invece nel ricostruire il grafo riconvertendo così un nodo figlio in uno padre e riordinando l'albero secondo i nuovi valori. 
#### Analisi degli algoritmi e ordini di grandezza
Parte essenziale delle tenciche di programmazione consiste anche nell'analizzare i costi computazionali di algoritmi e operazioni, indipendentemente dall'implmentazione specifica. 
##### Ricerca binaria
Esempio di algoritmo di ricerca è la ricerca binaria, che oeprando su un vettore ordinato, confronta anche il valore cercato con l'elemento mediano del vettore. Se il valore è maggiore, la ricerca continua nella metà destra del vettore; se è minore, nella metà sinistra. Questo procedimento si ripete ricorsivamente, dimezzando così goni volta che la dimensione dell'intervallo di ricerca. Pertanto, la complessità dell'algoritmo è di tipo logaritmico, più efficiente rispetto a una ricerca lineare. 
La ricerca binaria notiamo essere simile all'atto di cercare una parola in un dizionario: inizia dal termine centrale e si sposta avanti o indietro anche a seconda del confronto con la parola cercata, riducendo rapdiamente l'intervallo di ricerca fino a trovare la parola desiderata
