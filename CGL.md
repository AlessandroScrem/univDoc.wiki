### CGL *nuova classe*
* Si occupa di disegnare la view astraendo la libreria grafica utilizzata
* Dovrà contenere le liste di visualizzazione opengl
* Dovrà contenere un puntatore alla classe Env ? 
* Se il model modifica gli oggetti; CGL deve essere in grado di ricalcolare le liste opengl modificate
* deve contenere metodi pubblici (interfaccia) di visualizzazione indipendentii dalla libreria grafica.
> metodo  OnDraw chiamato da  (CSdiView)

> metodo  OnSelect  di selezione provvisorio

> metodo OnPrint  ridisegna la scena per stampa

> metodo OnSize  reset per ridimensionamento device grafico 

> metodo GetDC	getter HDC

> metodo SelStart rettangolo di selezione chiamato da lkAction::Select

> metodo SelMove rettangolo di selezione chiamato da lkAction::Select

> metodo SelEnd rettangolo di selezione chiamato da lkAction::Select


  
