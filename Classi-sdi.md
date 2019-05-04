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

	OnDraw()  chiama pDoc->env.GetCamera()->OnDraw();
	da cambiare in  CGL::cgl.onDraw(&env); //passa il puntatore a env provvisoriamente !!
	
