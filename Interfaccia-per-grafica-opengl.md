
## Modifica gerarchia chiamate metodo finestra onDraw():

 > **La nuova classe CGL:**
> deve contenere metodi pubblici (interfaccia) di visualizzazione indipendentii dalla libreria grafica.

    

        class CGL{
        CDC * pDC;
        LkUniv * univ;
        
       public: 
        CGL::CGL(CDC * pDC, LkUniv * univ) ; 
        Init(); //CreateRC(); CGLSetPixelFormat();
        OnDraw();
        OnSize(); //gldAspect()  
        OnPrint(); //
            
        private:  
        CGLSetPixelFormat();  
        CreateRC() // wglCreateContext()  
        CGL::prepareCamera() ; // metodo privato  
        // ricalcola se necessario le liste modello prelevando i dati da univ->getvisible()
        CGL::prepareModel(); // metodo privato
        // finalizza la visualizzazione e chiama swapbuffers()
        
        CGL:: redraw(); // metodo privato 
        }

  
### pDoc->cgl.OnDraw(); // chiamta da sdiView::OnDraw()

> La univ camera non deve sapere come disegnare gli oggetti , deve solo
> passare le proprie caratteristiche ad un metodo CGL per settare la gl
> camera e fare tutto il resto.

  

    CGL::OnDraw(){
    
    // imposta le caratteristiche della camera prendendole da univ->getcurrentcamera()
    CGL::prepareCamera() ; // metodo privato
    // ricalcola se necessario le liste modello prelevando i dati da univ->getvisible()
    CGL::prepareModel(); // metodo privato
    // finalizza la visualizzazione e chiama swapbuffers()
    CGL:: redraw(); // metodo privato
    }
 

> 

    CGL::OnPrint(){
    
    // imposta le caratteristiche della camera prendendole da univ->getcurrentcamera()
    CGL::prepareCamera() ; // metodo privato
    // ricalcola se necessario le liste modello prelevando i dati da univ->getvisible()
    CGL::prepareModelForPrint(); // metodo privato
    // finalizza la visualizzazione e chiama swapbuffers()
    CGL:: endPrint(); // metodo privato
    }

