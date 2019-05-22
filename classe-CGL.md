### CGL *nuova classe*
* Si occupa di disegnare la view astraendo la libreria grafica utilizzata
* Dovrà contenere le liste di visualizzazione opengl
* Dovrà contenere un puntatore alla classe Env ? 
* Se il model modifica gli oggetti; CGL deve essere in grado di ricalcolare le liste opengl modificate
* deve contenere metodi pubblici (interfaccia) di visualizzazione indipendentii dalla libreria grafica.
> **Metodi**
- OnDraw chiamato da  (CSdiView)
- OnSelect  di selezione provvisorio
- OnPrint  ridisegna la scena per stampa
-  OnSize  reset per ridimensionamento device grafico 
- GetDC	getter HDC
-  SelStart rettangolo di selezione chiamato da lkAction::Select
- SelMove rettangolo di selezione chiamato da lkAction::Select
-  SelEnd rettangolo di selezione chiamato da lkAction::Select


  
