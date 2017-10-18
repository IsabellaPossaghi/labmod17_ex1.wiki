# MODELLAZIONE DI UN UTENSILE DA CUCINA - TUTORIAL

### Parte 1: Primo Cilindro - Manico

- Lavoro utilizzando le immagini dell’oggetto in prospetto frontale e laterale, posiziono ogni immagine nello spazio di modellazione inserendola dentro un piano avente le stesse dimensioni della foto (ho utilizzato maggiormente la finestra PERSPECTIVE, in basso a destra).

- Creo un cilindro con sezione esagonale. Aggiungo 2 round sections.
La lunghezza deve rispecchiare la foto del prospetto, come la larghezza. (correggere con EDIT POLY).

- Per mantenere più piatta una delle due estremità (quella che coinciderà con il punto d’unione con l’altro cilindro) utilizzo il comando TASSELLATE, prima di utilizzare TURBOSMOOTH. 

![]( https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_2.jpg)

### Parte 2: Sfera - Parte Concava

- Creo una sfera e con il comando EDIT POLY, opero sui POLYGON, seleziono le facce che non mi servono ed elimino la parte superiore che non serve, creando una sorta di semisfera.

- Ammorbidisco la curva con TURBOSMOOTH.

![]( https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_3.jpg)

- Per dare volume alla forma utilizzo il comando SHELL. Imposto lo spessore del comando secondo la dimensione che rispecchia più correttamente la foto.

- Per rendere il bordo della figura concava simile a quella dell’oggetto lo modello uso EDIT MESH, opero su VERTEX ed abbasso i vertici per appianarli, poi estrudo il bordo (adesso appianato) con il comando EDIT POLY, opero su POLYGON selezionando le facce che mi interessano e le estrudo con il comando EXTRUDE.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_4.jpg)

### Parte 3: Secondo Cilindro - Manico

- Creo un cilindro con sezione ottagonale. In questo caso non ci interessa l'aggiunta di ROUND SECTIONS perchè una delle due estremità andrà sezionata e l'altra sarà intersecata con il primo cilindro.
 
- Ammorbidisco le curve con il comando TURBOSMOOTH.

- Posiziono il secondo cilindro al centro del primo, aiutandomi con le foto dei prospetti dell’oggetto per raggiungere la lunghezza voluta.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_5.jpg)

- Per tagliare in diagonale il cilindro e creare l’attaccatura tra esso e la parte concava, procedo utilizzando il comando BOLEAN.

- Copio ed incollo la parte concava perchè una delle due verrà "eliminata" con il comando BOLEAN. 

- Allineo perfettamente la parte concava copiata con il secondo cilindro aiutandomi con il prospetto in foto.

- Seleziono COMPOUND OBJECTS, poi BOLEAN, SUBTRACT, poi seleziono ADD OPERANDS e seleziono la “semisfera”.

- Elimino la parte in eccesso che non mi serve più con EDIT POLY.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_6.jpg)

### Parte 4: Ultimi Dettagli

- Modello la forma appena ottenuta con EDIT MESH, operando con VERTEX sui vertici per ottenere la forma dell’attaccatura  tra la semisfera e la porzione di manico grigio uguale alla foto.

- OPZIONALE: utilizzare TURBOSMOOTH per rendere la superficie della forma concava ancora più morbida, anche se comporterebbe l'ottenere una maglia ancora più fitta.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_8.jpg)

- Ora incomincio ad unire i componenti, inizio con quelli in grigio.
Utilizzo il comando BOLEAN: seleziono la parte concava, COMPOUND OBJECTS, BOLEAN, UNION, ADD OPERANDS e seleziono il cilindro modificato grigio.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_7.png)

- Unisco la parte appena ottenuta con il resto del manico (in giallo nella foto), sempre utilizzando BOLEAN: seleziono la parte grigia, COMPOUND OBJECTS, BOLEAN, UNION, ADD OPERANDS e seleziono la parte gialla.

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_9.png)

### IL MODELLO VICINO ALLE FOTO DEL RELATIVO OGGETTO

![](https://github.com/IsabellaPossaghi/labmod17_ex1/blob/master/img/tutorial/869736_1.png)









