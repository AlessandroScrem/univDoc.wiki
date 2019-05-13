# Descrizione classi univ

### Obj
* E' la classe base di ogni entità appartenente a univ
* Contiene il puntatore a univ.

### Nurbs
* Sono oggetti derivati da Obj appartenenti a univ
* E la classe interfaccia di tutte le entita di tipo nurbs (surface curve etc..)

### CCamera 
* Sono oggetti derivati da Obj appartenenti a univ
* Contengono le informazioni proprie delle camere.

### Univ 

* E' il model : la lista degli oggetti presenti (dynarray) per ora 
* Dovrà contenere la lista degli oggetti attivi / visibili /invisibili
* Dovrà contenere  il pointer alla camera attiva (se esiste ) altrimenti  NULL 

### UEnv *nuova classe*

* E' il controller:  contiene le caratteristiche e i metodi  dell ambiente di visualizzazione grafica
     colori di default model  CL CP active/unactive Toggle model  CL CP shade etc
* Contiene il puntatore alle classi Action
* Contiene  il puntatore alle classi Camera
* Contiene  un puntatore alla classe CGL per utilizzare la view (deve esere inizializzato alla costruzione)
* Contiene  il puntatore alla classe univ (deve esere inizializzato alla costruzione)

### Action 
* Sono le azioni che si possono compiere dall interfaccia grafica
* Selezione deselezione trasformazionei camera e oggetti
* Gestisce undo e redo Camera (spostare la funzionalità in una classe specifica)
* Devono conoscere univ e CGL perche modificano lo stato del model e agiscono sulla grafica
> Potrebbe ricevere il puntatore a CGL all atto della creazione.

> Potrebbe ricevere  il puntatore all oggetto da modificare con un puntatore Obj che verrà deferenziato all 
   interno il Metodo action stesso (esempio metodo Tumble-track-zoom- riceverà classe camera, metodo move riceve la classe 
    Obj , etc..).

### CGL *nuova classe*
* Si occupa di disegnare la view astraendo la libreria grafica utilizzata
* Dovrà contenere le liste di visualizzazione opengl
* Dovrà contenere un puntatore alla classe Env ? 
* Se il model modifica gli oggetti; CGL deve essere in grado di ricalcolare le liste opengl modificate


