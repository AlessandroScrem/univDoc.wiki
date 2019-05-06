## Problemi da risolvere
1.  Permettere alle classi Action di disegnare sulla viewport?
    * le Action sono membri di Env. 
    * se si: come passargli il puntatore
2.  Come creare un’interfaccia indipendente per le librerie grafiche (opengl o directx) 
    creare una classe interfaccia (CGL) e derivare metodi virtuali per opengl  o directx etc.
3.  Come discriminare cosa disegnare per ogni oggetto passato a (CGL)
    * Gli oggetti derivati da (obj) presenti in univ vengono chiamati da (CGL) passano le carattesistiche grafiche: colore ,wireframe o punti , shader e poligoni.

### Da implementare
1.  Sostituire dynarray con una interfaccia "collection" per contenere qualsiasi oggetto. 
2.  Creare un "adapter" per gli oggetti della libreria irit    
3.  Creare un "iteratore" per accedere ai membri interni degli oggetti della libreria irit   
4.  Spostare le liste di visualizzazione opengl all’interno della classe CGL
