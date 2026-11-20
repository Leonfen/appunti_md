##### CODICE RETI NEURALI

Passiamo ora alla parte di codice delle reti neurali.

Il prof forniche la cartella "nn-weights" che contiene dei pesi per i file che utilizziamo così da evitare la parte di addestramento. Inoltre ci è stato fornito un file contenente le funzioni che utilizziamo per il plot, chiamato "nn_utilis". In particolare di questo file usiamo la funzione:
```python
import numpy as np  
import matplotlib  
import matplotlib.pyplot as plt  
import os  
import pickle  
  
def hist_plot(history_dict, title):  
    acc = history_dict['accuracy']  
    val_acc = history_dict['val_accuracy']  
    loss = history_dict['loss']  
    epochs = range(1, len(acc) + 1) # 2 3  
    plt.figure()  
    plt.plot(epochs, acc, 'bo', label='Training acc')  
    plt.plot(epochs, val_acc, 'b', label='Validation acc')  
    plt.title(title)  
    eps = 3e-3  
    n = 7  
    ym = np.min([np.min(acc), np.min(val_acc)])-eps  
    yM = np.max([np.max(acc), np.max(val_acc)])+eps  
    yt = np.array([*range(n+1)])*(yM-ym)/n+ym  
    plt.yticks(yt)  
    plt.xlabel('Epochs')  
    plt.ylabel('Accuracy')  
    plt.legend(loc='lower right')  
    plt.ion()  
    plt.show()  
    plt.pause(3.0001)
```
(non credo valga la pena soffermarsi su di esso, anche perché come funzione è alquanto complessa)

Il dataset che usiamo è lo stesso usato nella [[Lezione 9 - Codice SVM]], ovvero MNIST, contenente numerose migliaia di immagini 28x28 rappresentanti cifre bianche su sfondo nero. Si tratta di un benchmark per l'addestramento delle NN.
```python
import numpy as np  
import matplotlib  
import matplotlib.pyplot as plt  
import tensorflow as tf  
import tensorflow.keras as keras

ds = keras.datasets.mnist  #carichiamo MNIST
(train_images, train_labels), (test_images, test_labels) = ds.load_data()  
  
class_names = ['0','1','2','3','4','5','6','7','8','9']  #le classi sono ovviamente le cifre fino a 10
#normalizziamo i valori dei pixel dividendo per 255
train_images = train_images/255.  
test_images = test_images/255.  
#stampiamo le dimensioni dei set  
print(f"TRAIN SET shape: {train_images.shape}")  
print(f"TEST SET shape: {test_images.shape}")  
#la parte qui sotto serve per stampare 25 elementi da MNIST  
plt.figure()  
for i in range(25):  
    plt.subplot(5,5,i+1)  
    plt.xticks([])  
    plt.yticks([])  
    plt.imshow(train_images[i], cmap="gray")  
    plt.xlabel(class_names[train_labels[i]])
```
![[Pasted image 20250329165938.png]]
Ecco come appaiono le cifre del dataset, mentre la forma dei test set e training set saranno:
```
TRAIN SET shape: (60000, 28, 28)  
TEST SET shape: (10000, 28, 28)
```
Ovvero il  training set avrà 60k immagini 28x28, mentre il test set ne avrà 10k.
```python
'''operiamo con il comando "rashape" una flattenizzazione a mano che ci danno dei vettori lunghi 784 (ovvero 28*28)'''
train_images = train_images.reshape((train_images.shape[0], 28*28))  
test_images = test_images.reshape((test_images.shape[0], 28*28))

'''costruiamo ora l'architattura della nostra rete neurale'''
model = keras.Sequential()  #inizzializiamo la rete con un modello a layer sequenziali appunto (un layer dopo l'altro)

'''andiamo a invocare un layer denso di rete neurale e obbligatoriamente dobbiamo dare noi in input il numero di neuroni di uscita, in questo caso 128. La funzione di attivazione di base è ReLU, ma noi la specifichiamo. Il numero di neuroni in ingresso deve essere almeno pari alla dimensione dell'immagine, in questo caso 28*28'''
model.add(keras.layers.Dense(128, activation="relu", input_shape=(28*28,))) 

'''il layer di output, sempre denso, con 10 neuroni di output (uno per cifra). Essendo una classificazione multiclasse conviene usare la softmax'''
model.add(keras.layers.Dense(10, activation="softmax"))

'''La fase fondamentale è quella di compilazione, dove noi specifichiamo alcune cose del nostro modello''' 
model.compile(optimizer="adam", loss="sparse_categorical_crossentropy", metrics=["accuracy"])
'''Col comando compile andiamo a specificare il tipo di ottimizzatore, il tipo di loss (Cathegorical CE in questo caso), e la metrica. L'algoritmo di ottimizzazione sono varianti della discesa del gradiente, in questo caso "adam" che è uno die più utilizzati (non andiamo nel dettaglio, dato che il principio alla base di tutti è sempre quello). Le "metrics" indicano invece quale parametro la rete neurale deve tenere in conto per valutare le proprie performance nella fase di addestramento. è quindi ciò su cui la rete deve concentrarsi a migliorare, nel nostro caso scegliamo l'accuratezza'''

'''Il training  al solito si fa col comando fit, in cui specifichiamo le immagini di addestramento; le label di addestramento; le epoche (quante volte vogliamo che l'algoritmo si addestri) e il numero di batch, ovvero i sottoinsiemi n cui dividere il training set'''
model.fit(train_images, train_labels, epochs=10, batch_size=32)
```
Otteniamo a video:
![[Pasted image 20250329172233.png]]
Quindi il progresso di ogni epoca, con il tempo impiegato, l'accuratezza ottenuta (si noti che è in crescita) come impostato nella metrica, e la loss che esce sempre di default. Si noti che anche per dataset così piccoli e modelli così relativamente semplici il programma debba impiegare su un calcolatore di media potenza ben più di un minuto di calcolo. 

##### RETI SHALLOW VS DEEP 

Il prof adesso  vuole dimostrare empiricamente un'affermazione della lezione scorsa, in cui si diceva che una rete profonda a più livelli operi meglio rispetto una rete shallow a due soli livelli. Si costruiscono quindi due modelli, uno shallow e uno deep, e li sui tempi di esecuzione per la classificazione delle immagini. Su dataset semplici, come la parte di cifre di MNIST, i tempi di esecuzioni sono li.
Usiamo allora per le labels usiamo un subset di MNIST contenente immagini di vestiari (quindi oggetti più complessi da riconoscere rispetto alle cifre numeriche).
```python
ds = keras.datasets.fashion_mnist  #carichiamo il dataset di fashion
(train_images, train_labels), (test_images, test_labels) = ds.load_data()  
  
class_names = [ 'Tshirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat', 'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']  #le labels
#normalizziamo  
train_images = train_images/255.  
test_images = test_images/255.  
#printiamo le forme dei set  
print(f"TRAIN SET shape: {train_images.shape}")  
print(f"TEST SET shape: {test_images.shape}")  
  
plt.figure()  
for i in range(25):  
    plt.subplot(5,5,i+1)  
    plt.xticks([])  
    plt.yticks([])  
    plt.imshow(train_images[i], cmap="gray")  
    plt.xlabel(class_names[train_labels[i]])
```
![[Pasted image 20250329181211.png]]
```python
#NN SHALLOW
model_1x16 = keras.Sequential() # LINEAR STACK OF LAYER  
model_1x16.add(keras.Input(shape=(28,28)))  #diamo un layer di input 28x28
model_1x16.add(keras.layers.Flatten())  #impostiamo un layer di flattening all'inizio
  
 
kernel_initializer = keras.initializers.glorot_uniform(seed=np.random.randint(20)+1)  #inizializzazione con un seed random
  
model_1x16.add(keras.layers.Dense(16, activation='relu', kernel_initializer=kernel_initializer))  #primo layer, l'input l'abbiamo già impostato, l'output è di 16 collegamenti. Funzione di attivazione ReLU, come prima
model_1x16.add(keras.layers.Dense(10, activation='softmax', kernel_initializer=kernel_initializer))  #secondo layer, in uscita abbiamo le 10 label e funzione di attivazione softmax
  
#le specifiche del modello sono le stesse dell'esempio precedente  
model_1x16.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy'])  
model_1x16.summary() #con il commando summary possiamo vedere a schermo le specifiche di questo modello 1x16
```
![[Pasted image 20250329192534.png]]
Ecco il sommario del modello, che è di tipo sequenziale. Come si vede il flattening è in ingresso e poi due layer "densi". Di lato la forma dell'output e il numero di parametri ad ogni layer.

<span style="color:rgb(0, 176, 240)">Altri comandi utili non visti in questo codice sono: </span>
- <span style="color:rgb(0, 176, 240)">model.predict(x_test): restituisce l'output della rete per ogni immagine.</span>
- <span style="color:rgb(0, 176, 240)">model.evaluate(x_test, y_test): restituisce loss e accuracy per valutare le performance della rete.</span>
```python
#TRAINING DEL MODELLO 1X16
EPOCHS = 20  
VERBOSE = 1
history = model_1x16.fit(train_images, train_labels, epochs=EPOCHS, verbose=VERBOSE, validation_data = (test_images, test_labels))  
history_dict = history.history  #ci da il risultato del fit
nn_utils.hist_plot(history_dict, "MODEL 1x16") #serve per stampare un grafico che vedremo più avanti
```
Non mostro il risultato, visto che poi confronteremo i due grafici ottenuti sull'accuratezza, ma la task è stata completata dal modello in un tempo di circa 2 min.
```python
#NN DEEP
model_4x16 = keras.Sequential([  
    keras.Input(shape=(28,28)),  #input sempre 28x28
    keras.layers.Flatten(),  #primo layer di flattening
    keras.layers.Dense(16, activation='relu'),  #4 layer intermedi
    keras.layers.Dense(16, activation='relu'),  
    keras.layers.Dense(16, activation='relu'),  
    keras.layers.Dense(16, activation='relu'),  
    keras.layers.Dense(10, activation='softmax')  #10 neuroni di output
])  
#dettagli del modell  
model_4x16.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy'])  
model_4x16.summary()
```
![[Pasted image 20250330122349.png]]
Come si vede il numero dei parametri è solo leggermente maggiore.
```python
#TRAINING MODELLO 4X16
history = model_4x16.fit(train_images, train_labels, epochs=EPOCHS, verbose=VERBOSE,validation_data = (test_images, test_labels))  
history_dict = history.history  
nn_utils.hist_plot(history_dict, "MODEL 4x16")
```
Il modello ha impiegato per la stessa task solo qualche secondo di differenza rispetto il modello shallow. 
Vediamo ora solo i grafici a confronto:
![[confronto shallow vs deep.png]]
Come si vede a parità di epoca i modelli deep raggiungono accuratezze più elevata.
##### RETI CONVOLUZIONALI

Le reti convoluzionali sono meglio disposte rispetto a quelle deep nell'analisi dell'immagini.
```python
import os  
import nn_utils  
import pickle  
import numpy as np  
import tensorflow.keras as keras  
import matplotlib.pyplot as plt  
  
from tensorflow.keras import layers  
from tensorflow.keras import models

#CREAZIONE DATASET (è sempre MNIST con le cifre)
ds = keras.datasets.mnist  
(x_train, y_train), (x_test, y_test) = ds.load_data()  
  
class_names = ['0','1','2','3','4','5','6','7','8','9']  
x_train = x_train.reshape((60000, 28, 28, 1))  
x_test = x_test.reshape((10000, 28, 28, 1))

#CREAZIONE DEL MODELLO CONVOLUZIONALE
model_conv = keras.Sequential()  
model_conv.add(keras.Input((28, 28, 1)))  #primo layer, input 28x28
model_conv.add(layers.Conv2D(32, (3, 3), activation='relu'))  #impostiamo i filtri, ovvero 32 di dimensioni 3x3 con funzione di attivazione ReLU
model_conv.add(layers.MaxPooling2D((2, 2)))  #pooling a un solo layer con filtro 2x2 (non si chiama filtro tecnicamente). Quindi da 32 immagini 28x28, dopo il pooling otteniamo 32 immagini 14x14
model_conv.add(layers.Conv2D(64, (3, 3), activation='relu'))  #secondo layer a 64 filtri, quindi le feature maps totali diverranno 64x32 di dimensione 14x14
model_conv.add(layers.MaxPooling2D((2, 2)))  #ora sono feture maps 7x7
model_conv.add(layers.Conv2D(64, (3, 3), activation='relu'))  #altro layer di 64
model_conv.add(layers.Flatten())  #flattening
model_conv.add(layers.Dropout(0.5))  #si inserisce un layer di dropout (vedi sotto)
model_conv.add(layers.Dense(64, activation='relu'))  #inizia il layer di rete neurale densa con input dipendente dai layer precedenti e output a 64
model_conv.add(layers.Dense(10, activation='softmax'))  #layer di classificazione a 10 neuroni
  
model_conv.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy']);  
model_conv.summary()
```
Lo strides e il padding sono preimpostati, ecco perché non figurano nel codice: lo stride è di base 1 e il padding è impostato in "valid" ovvero il padding è nullo e il filtro ridimensiona l'immagine originale.
Con "padding=same" il numero di padding è inpostato al valore necessario per ottenere in uscita un'immagine uguale a quella in entrata, esempio: con un filtro 3x3 il padding necessario per non ridurre l'immagine è di 1. Fosse un 5x5 sarebbe di 2. In questo caso il padding non ridimensione l'immagine originale
Come abbiamo visto dopo il flattening aggiungiamo un layer di dropout, ovvero un layer che con una probabilità (0.5, 50% in questo caso) disattiva uno dei neuroni del layer precedente. Perché si fa ciò? Beh empiricamente si è scoperto che questo migliora la prevenzione i overfitting.
Vediamo il sommario del modello:
![[Pasted image 20250330125702.png]]
Vediamo l'output di ogni layer e i parametri coinvolti. Il primo layer produce 32 feature map di dimensioni 26x26. Si sono persi due pixel in entrambe le dimensioni per il padding impostato a valid: senza padding un filtro 3x3 non restituisce tutti ai bordi dell'immagine originale. Quel "None" è riferito alle dimensioni dei Batch, in questo caso non impostate.
Come vediamo per i layer successivi ogni layer di pooling dimezza le dimensioni delle feature map e ogni layer convoluzionale le riduce in base alla dimensione del filtro. Si noti come nonostante ciò ad ogni convoluzione il numero di parametri aumenti di molto e come dopo la flattenizzazione otteniamo un unico vettore contenente tutti i dati.
```python
#Traning del modello convoluto
#Parametri
EPOCHS = 20  
VERBOSE = 1  
BS = 20

'''Questa parte di codice è ancillare, aiuta solo l'addestramento precaricando i pesi dal file nn_weights, così da velocizzare la rete neurale. Il prof dice di non soffermarcisi troppo, il risultato è comunque l'addestramento della rete sul database già visto'''

name = "conv_layers"  
exists = os.path.isfile(f'nn_weights/{name}.hist')  
if exists:  
    with open(f'nn_weights/{name}.hist','rb') as hist_file:  
        history_dict = pickle.load(hist_file)  
    model_conv.load_weights(f'nn_weights/{name}.weights.h5')  
else:  
    history = model_conv.fit(x_train, y_train, epochs=EPOCHS, verbose=VERBOSE, validation_data = (x_test, y_test))  
    history_dict = history.history  
    with open(f'nn_weights/{name}.hist','wb') as hist_file:  
        pickle.dump(history_dict, hist_file)  
    model_conv.save_weights(f'nn_weights/{name}.weights.h5')  
  
nn_utils.hist_plot(history_dict, name)
```
![[Pasted image 20250330174017.png]]
Ecco l'accuratezza in funzione delle epoche del programma nel training e nel test set.
```python
#STAMPIAMO LE FEATURE MAPS
plt.figure()  
plt.imshow(x_train[2], cmap='viridis')  #colore di campo verde
img = x_train[2].reshape((1,28,28,1))  #prende un elemento del training in input
  
layer_outputs = [layer.output for layer in model_conv.layers[1:5]]  #si prende l'autput corrispettivo di quell'input ai layer 1 e 5
activation_model = models.Model(inputs=model_conv.inputs, outputs=layer_outputs)  
  
activations = activation_model.predict(img)  #si vuole avere una visione grafica
  
# STAMPA DI TUTTE LE FEATURE MAPS  (anche qui il prof dice di non soffermarcisi troppo)
layer_names = []  
for layer in model_conv.layers[:8]:  
    layer_names.append(layer.name)  
  
images_per_row = 16  
  
for layer_name, layer_activation in zip(layer_names, activations):  
    n_features = layer_activation.shape[-1]  
    size = layer_activation.shape[1]  
    n_cols = n_features // images_per_row  
    display_grid = np.zeros((size * n_cols, images_per_row * size))  
    for col in range(n_cols):  
        for row in range(images_per_row):  
            channel_image = layer_activation[0,:,:,col * images_per_row + row]  
            channel_image -= channel_image.mean()  
            channel_image /= channel_image.std()  
            channel_image *= 64  
            channel_image += 128  
            channel_image = np.clip(channel_image, 0, 255).astype('uint8')  
            display_grid[col * size: (col + 1) * size,  
            row * size: (row + 1) * size] = channel_image  
    scale = 1. / size  
    plt.figure(figsize=(scale * display_grid.shape[1],scale * display_grid.shape[0]))  
    plt.title(layer_name)  
    plt.grid(False)  
    plt.imshow(display_grid, aspect='auto', cmap='viridis')
```
Possiamo andare a capire cosa la rete usa per riconoscere i pattern nelle nostre immagini andando a vedere le feature maps:
![[Pasted image 20250320172142.png]]
![[Pasted image 20250320172212.png]]
Questo è il prodotto di diversi filtri visti in basso che riconoscono i pattern del numero quattro. Questo è il primo filtro di convoluzione e l'immagine originale è ancora riconoscibile, ma se andiamo a livelli più in profondità abbiamo:
![[Pasted image 20250320172552.png]]
questo è l'ultimissimo layer di filtri, quello appena prima della flattenizzazione.
Come si può vedere ad occhi umani questi filtri non contengono informazione, ma per la rete questo che viene prodotto è il modo migliore (con accuratezza migliore) per riconoscere un immagine rappresentante il numero 4.
Il filtri neri, sia sopra che sotto sono filtri che non danno in output nulla, magari perché deputati ad aree dell'immagine che non devono contenere nulla.

##### CONFRONTO RETI DENSE VS CONVOLUZIONALI
Sullo stesso dataset di MNIST contenente immagini di abbigliamento andiamo ora a confrontare l'operato di reti dense rispetto quelle convoluzionali (<span style="color:rgb(0, 176, 240)">il prof non ha trattato questo codice, ma avendolo fornito mi sembrava giusto mostrarvelo</span>).
```python
import os  
import nn_utils  
import pickle  
import tensorflow.keras as keras  
import tensorflow.keras.layers as layers
#IMPORTIAMO IL DATASET
ds = keras.datasets.fashion_mnist  
(train_images, train_labels), (test_images, test_labels) = ds.load_data()  
#IMPOSTIAMO LE LABELS  
class_names = ['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat', 'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']  
#NORMALIZZAZIONE  
train_images = train_images/255  
test_images = test_images/255

#CREAZIONE DEL MODELLO DENSO
model_dense = keras.Sequential([  
    keras.Input((28, 28, 1)),  
    keras.layers.Flatten(),  
    keras.layers.Dense(100, activation='relu'),  
    keras.layers.Dense(10, activation='softmax')  
])  
#COMPILAZIONE DELLE CARATTERISTICHE DEL MODELLO  
model_dense.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy'])  
model_dense.summary() #Vi risparmio il sammary, tanto le caratteristiche del modello sono quasi uguali a quello del primo codice

#CREAZIONE DEL MODELLO CONVOLUZIONALE
model_conv = keras.Sequential([  
    keras.Input((28, 28, 1)),  
    layers.Conv2D(32, (3, 3), activation='relu'),  
    layers.MaxPooling2D((2, 2)),  
    layers.Conv2D(64, (3, 3), activation='relu'),  
    layers.MaxPooling2D((2, 2)),  
    layers.Conv2D(64, (3, 3), activation='relu'),  
    layers.Flatten(),  
    layers.Dense(64, activation='relu'),  
    layers.Dense(10, activation='softmax')])  
#COMPILAZIONE DELLE CARATTERISTICHE DLE MODELLO  
model_conv.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy'])  
model_conv.summary() #Anche qua, la struttura di questa rete è praticamente uguale all'altra già vista

#PARAMETRI
EPOCHS = 7  
VERBOSE = 1

#stessa parte di codice vista in precedenza che importa già i pesi da nn_weights per velocizzare i processi di classificazione
name = "dense"    
exists = os.path.isfile(f'nn_weights/{name}.hist')  
print(exists)  
if exists:  
    with open(f'nn_weights/{name}.hist','rb') as hist_file:  
        history_dict = pickle.load(hist_file)  
    model_dense.load_weights(f'nn_weights/{name}.weights.h5')  
else:  
    history = model_dense.fit(train_images, train_labels, epochs=EPOCHS, verbose=VERBOSE, validation_data = (test_images, test_labels))  
    history_dict = history.history  
    with open(f'nn_weights/{name}.hist','wb') as hist_file:  
        pickle.dump(history_dict, hist_file)  
    model_dense.save_weights(f'nn_weights/{name}.weights.h5')  
  
nn_utils.hist_plot(history_dict, name) #produce il grafico che confronteremo alla fine del codice

#ORA PASSIAMO ALLA RETE CONVOLUZIONALE
train_images = train_images.reshape((60000, 28, 28, 1)) # trasformazione dell'imput da 28x28 a 28x28x1  
test_images = test_images.reshape((10000, 28, 28, 1))  
#stessa parte di codice coi pesi importati da nn_weights  
name = "conv"  
exists = os.path.isfile(f'nn_weights/{name}.hist')  
if exists:  
    with open(f'nn_weights/{name}.hist','rb') as hist_file:  
        history_dict = pickle.load(hist_file)  
    model_dense.load_weights(f'nn_weights/{name}.weights.h5')  
else:  
    history = model_conv.fit(train_images, train_labels, epochs=EPOCHS, verbose=VERBOSE, validation_data = (test_images, test_labels));  
    history_dict = history.history  
    with open(f'nn_weights/{name}.hist','wb') as hist_file:  
        pickle.dump(history_dict, hist_file)  
    model_dense.save_weights(f'nn_weights/{name}.weights.h5')  
nn_utils.hist_plot(history_dict, name) #vediamo ora i due grafici a confronto
```
![[Densa vs Convoluzionale.png]]
Come si nota immediatamente, sebbene nel training set la rete densa operi **meglio** di quella convoluzionale, nel test set è chiara la tendenza della prima all'overfitting dei dati, laddove invece la rete densa sebbene abbia un'accuratezza incostante la mantiene più elevata all'epoca finale


(Il prof inizia l'argomento delle reti neurali avanzate che ho preferito integrare alla lezione successiva)