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

