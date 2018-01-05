# Pannello
## Buchi
Ho realizzato i pannelli seguendo sempre la stessa procedura.
Ho iniziato partendo dal buco creando un cilindro ad otto lati. Con l'utilizzo di edit poly (vertex) ho eliminato le facce ottenendo un ottagono. 

Ho creato dei loop intorno selezionando gli edges esterni e utilizzando SHIFT+SCALE per due volte.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(91).png)

Ho ruotato l'ottagono ottenuto con ROTATE selezionandolo con il tasto dx (scrivendo 22,5). 

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(92).png)

Ho selezionato il poligono ottenuto e ho utilizzato il comando MIRROR per poterlo posizionare alla distanza necessaria e crearne quindi diverse copie. In questo modo ho posizionato tutti i buchi di cui avevo necessità per il ripiano.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(93).png)

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(96).png)

## Ripiano
Ho unito i bordi dei vari poligoni in modo da creare un piano unico con edit poly, selezionando poi gli edges e unendoli con il comando BRIDGE.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(97).png)

Ho selezionato i bordi esterni con edit poly edge e ho allungato con il comando SHIFT+MOVE

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(106).png)

Tenendo sempre selezionati i bordi di prima ho raddrizzato il bordo con il comando SCALE sull'asse delle x o delle y, portando il valore dell'asse a 0 (offset mode e non absolute mode).

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/Screenshot%20(107).png)

Ripeto l'operazione con MIRROR per specchiare e copiare il piano ottenuto.

Spostandone poi il pivot (HIERARCHY_EFFECT PIVOT ONLY) ho unito le due parti per avere un piano unico e creando un solo oggetto tramite l'uso di ATTACH.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/8.PNG)

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/9.PNG)

Ho poi cancellato le facce ottagonali più interne dove il buco passa da una parte all'altra di tutto il ripiano.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/12.PNG)

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/13.PNG)

Per creare gli altri buchi, che però non passano da una parte all'altra del ripiano, ho prima selezionato con edit poly tutta la superficie e usato il comando SHELL, per dare spessore al piano.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/15.PNG)

Successivamente ho selezionato tutte le facce tranne gli ottagoni dei buchi (non da parte a parte) e il primo cerchio intorno, ed ho utilizzato il comando EXTRUDE.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/14.PNG)


# Vite 101532

Sono partita da un cilindro e con edit poly ho aggiunto dei loop vicino ai bordi superiore ed inferiore.

Ho selezionato con edit poly polygon la faccia superiore ed inferiore, utilizzando poi il comando BEVEL.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/21.PNG)

Ho aggiunto con edit poly due loop al centro (oltre a quello centrale già esistente) con il comando SHIFT+R e ho poi selezionato le facce interne ai loop.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/22.PNG)

Con il comando EXTRUDE ho poi allargato le facce per creare la forma desiderata.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/23.PNG)

Infine ho applicato il turbosmooth inserendo dei loop per mantenere la forma (SHIFT+R).

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/24.PNG)


# Chiodo 101221

Sono partita creando un cilindro.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/25.PNG)

Con il comando edit poly polygon ho selezionato la faccia inferiore e ne ho creata una più piccola interna con il comando INSECT.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/26.PNG)

Ho poi selezionato la faccia appena creata e con extrude ho creato un secondo cilindro a partire da questa.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/27.PNG)

Ho poi inserito con SHIFT+R un loop nella parte in fondo del cilindro nuovo. Ho selezionato la faccia inferiore del cilindro e l'ho ristretta con il comando SCALE.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/28.PNG)

Infine ho utilizzato il comando turbosmooth inserendo dei loop con SHIFT+R per mantenerne la forma.

![](https://github.com/GiorgiaValenti/labmod17_ex2/blob/master/img/tutorial/29.PNG)