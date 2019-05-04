## Univ

> **Variabili**
- lista dynarray degli oggetti
- Contatore oggetti
- Colori cl gm cp
 - Switch per disegnare cl gm cp 
> **Metodi**
- Draw() chiamato da activeCamera->Draw() chiama rebuildlist() se modificato altrimenti chiama CGLView::calllist()
- Rebuildlist() per costruire le gllist chiamando obj->draw() tramite dynarray
- Draw2d() chiamato da sdiview::onprint() chiama obj->draw2d() tramite dynarray
- Drawselectbuffer() chiamato da cpersp::select() chiama obj->drawselectbuffer() tramite  dynarray per selezionare l oggetto.
- Getbbox() chiamato da camera::centerobj() lkaction: lkcenterobj() crea un box di tutti gli
 oggetti scorrendo il dynarray
## Env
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
-   Readigs()   
-   igstolk chiamato da readigs 
-   init per inserire griglie e assi 
-   handlemessage() ,riceve i messaggi mouse da sdiview::windowproc() e li passa a lkaction::currentaction()
-   undo() redo() chiamano univ::cm da.undo() (CmdArray template che contiene le classi lkdolly contenenti internamente dati e metodi per fare undo redo. 
-   setcoordinatesystem() chiamato da sdiview menu , chiama tutte le camere per cambiare il sistema di riferimento perspcamera->set()
> **Note**    
> Eredita OGLlview !!, troppo vincolate , seguire pattern MVC, deve stare nella view o nel controller
## Obj
> **Variabili**
 - pnt a univ
> **Metodi**
-   Costruttore memorizza il 
-  virtual draw() draw2d() non è un draw !! Serve per ricreare le liste di visualizzazione   
-   virtual drawselectbuffer()
-   virtual bbox()  
-   getnewid() crea un nuovo idarray per ogni nuovo obj 
-   getobjstate() setobjstate()
- getobjtype() chiamato da univ::select()
-  remove id() chiamato dal distruttore 
> **Note**
Classe padre per tutti gli oggetti
opengl sparse ovunque , correggere !!
## Camera
> **Variabili**

> **Metodi**
- costruttore chiama costruttore Obj e collega il puntatore a Univ
- OnSize chiamato da CsdiView OnSize() ;da CsdiView::OnPrint() ;da CMainFrame::OncameraChange() 
  chiama gldAspect. Da spostare gl nella classe OGL.
-Select() chiamato da LkSelect :: LMouse_Up() utilizza le gl per selezionere un oggetto e cambia lo stato dell Obj in active. Da spostare gl nella classe OGL.
- CenterObj chiamato da env::CenterObj() aggiorna la posizione della camera per ri centrare l'oggetto  
- virtual onDraw chiamato da CsdiView::OnDraw() aggiorna la camera gl, trasforma matrici gl chiama univ->Draw() per aggiornare le liste gl infine chiama univ->swapBuffers() Da spostare gl e liste , matrici nella classe OGL.  
 > **Note**
classe eredita Obj
    
## Oggetti derivati da Obj

-   Hanno, colore , eventualmente shader    
-   aggiungere : id, nome   
-   Possono avere proprietà tipo wireframe, control point, hull, punti, etc.    
-   Contengono i dati interni che rappresentano l oggetto (es cagd , camera, vettore)    
-   cercare di estrarre il dato interno, se possibile con un adapter alla libreria irit   
-   Prevedere la possibilità di inserire i collegamenti agli oggetti/metodi che lo creano/influenzano (associativitå parametrica)

