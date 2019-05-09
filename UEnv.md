## UEnv *Nuova classe*
> **Variabili**
- Pnt currenCamera  
- Pnt currenAction 
> **Metodi**
-   Costruttore crea tutte le camere camere e
-   Getcamera() getter currentcamera   
-   Getaction() getter currenaction   
-   Setaction() non utilizzato   
-   Setcamera() chiamato da csdiview::oncamerachange()   
-   onCommand() chiamato da cmainframe::oncommand() cambia il currentaction   
-   Centerobj() chiama currentcamera->centerobj()
-   Readigs()                      **spostare in univ? creare una classe specifica**
-   igstolk chiamato da readigs    **postare in univ? creare una classe specifica**
-   init per inserire griglie e assi 
-   handlemessage() ,riceve i messaggi mouse da sdiview::windowproc() e li passa a lkaction::currentaction()
-   undo() redo() chiamano univ::cm da.undo() (CmdArray template che contiene le classi lkdolly contenenti internamente dati e metodi per fare undo redo. 
-   setcoordinatesystem() chiamato da sdiview menu , chiama tutte le camere per cambiare il sistema di riferimento perspcamera->set()
> **Note**    

