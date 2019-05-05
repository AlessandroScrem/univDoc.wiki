
## Modifica gerarchia chiamate metodo finestra onDraw():

> **La nuova classe CGL:**
> deve contenere metodi pubblici (interfaccia) di visualizzazione indipendentii dalla libreria grafica.

> La univ camera non deve sapere come disegnare gli oggetti , deve solo
> passare le proprie caratteristiche ad un metodo CGL per settare la gl
> camera e fare tutto il resto.

  
    

        class CGL{
        CDC * pDC;
        LkUniv * univ; // quando inizializzare il puntatore?
        HDC      m_pDC;
        HGLRC    m_hrc; // da spostare nella classe specifica opengl

       public: 
        // metodi diventeranno virtuali
	BOOL Init(HDC pdc);                 // prima chiamata di inizializzazione	
	void OnDraw(Env * env);             // ridisegno grafica
	void OnPrint();                     // ridisegno grafica per stampa
	void OnSize(int width, int height); //reset per ridimensionamento device grafico 
	HDC  GetDC();                       // getter
            
        private:
	BOOL CGLSetPixelFormat();			// imposta il pixelformat opengl
	BOOL CreateRC();				// crea wglCreateContext()   e chiama CGL::GLRCMakeCurrent()
	void GLRCMakeCurrent();				// Associa  m_hrc (il rendering context opengl) -> m_pDC  (device contex windows)
	void InitGL();					// init colore sfondo e liste griglia e assi
	void prepareCamera(CCamera* cam);	        // imposta le caratteristiche della camera opengl 
	void prepareModel(Env* env);		        // ricalcola se necessario le liste modello prelevando i dati da univ->getvisible() 	
	BOOL redraw();					// finalizza la visualizzazione e chiama swapbuffers()  se no c'è altro cambiare nome
	void SetVieport(int width, int height);         // metodo privato 
	void ClearBG();					// ridisegna il Background
        }



 


  
