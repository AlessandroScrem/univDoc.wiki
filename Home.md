# Documentazione classi univ

### Univ 

> E' il model : la lista degli oggetti presenti (dynarray) per ora 
> Dovrà contenere la lista degli oggetti attivi / visibili /invisibili
> Dovrà contenere  il pointer alla camera attiva (se esiste ) altrimenti  NULL 

### Env

> E' il controller:  contiene le caratteristiche e i metodi  dell ambiente di visualizzazione grafica
> colori di default model  CL CP active/unactive
> Toggle model  CL CP shade etc
> Dovrà contenere il puntatore alle classi Action
> Dovrà contenere il puntatore alle classi Camera 

### CGL
> Si occupa di disegnare la view astraendo la libreria grafica utilizzata
> Dovrà contenere le liste di visualizzazione oggetti per le opengl
> Se il model modifica gli oggetti CGL deve ricalcolare le liste degli oggetti modificati
