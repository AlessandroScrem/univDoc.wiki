## Problemi da risolvere
1.  Chi si occupa di visualizzare? Univ o le singole camere? 
    i metodi  classe CGL chiamati dalla view , disegna gli oggetti attraverso un puntatore a univ    
2.  Come creare un’interfaccia indipendente per le librerie grafiche (opengl o directx) 
    creare una classe interfaccia (CGL) e derivare metodi virtuali per opengl  o directx etc.
3.  Come discriminare cosa disegnare per ogni oggetto passato a (CGL)
    Gli oggetti derivati da (obj) presenti in univ vengono chiamati da (CGL) passano le carattesistiche grafiche: colore ,wireframe o punti , shader e poligoni.

### Da implementare
1.  Sostituire dynarray con una interfaccia "collection" per contenere qualsiasi oggetto. 
2.  Creare un "adapter" per gli oggetti della libreria irit    
3.  Creare un "iteratore" per accedere ai membri interni degli oggetti della libreria irit   
4.  Spostare le liste di visualizzazione all’interno della classe CGL
