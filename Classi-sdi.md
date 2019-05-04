# CsdiDoc
> Variabili

	MsgHndlr msg; // classe per notificare  messaggi a AfxGetMainWnd() 
	Lpar   lpar;  //struttura per leggere file : da sistemare.....
	Env		env;  // cambiare in lkuniv
	CGL		cgl;  // nuova classe grafica 
> Metodi

# CsdiView
> Variabili

> Metodi

	PreCreateWindow() chiama:
	// spostare a CGL::Init; per fare tutto li
	pDoc->env.CreateRC(pDC->m_hDC);

	// spostare a CGL::init; colora lo sfondo e crea le liste griglia e assi
	pDoc->env.Init();

	OnDraw()  chiama:
	pDoc->env.GetCamera()->OnDraw();
	da cambiare in  CGL::cgl.onDraw(&env); //passa il puntatore a env provvisoriamente !!
	
# CMainFrame
> Variabili

> Metodi
	OnCameraChange() chiama env.setCamera() in base alla camera selezionata.
	pDoc->env.CGLSetViewport(size) spostare a CGL
 
