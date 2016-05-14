### Server

Un proceso cuya tarea es levantar PortThreads. Cada vez que se le pide cargar un juego, este crea un thread nuevo que mantendrá referencia a aquiel y va a estar comunicando con el cliente. Server quedara en espera del proximo comando. Al terminar el uso del servidor este terminara todos los threads creados.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANeWpRRk5RTm9XWVU)

### PortThread
Un thread particular dentro del proceso Server. Tiene asociado el juego en si mas el puetro que va a estar escuchando. Al principio queda en espera del cliente. Una vez conectado, gestiona comunicación entre cliente y el juego que esta jugando.

### Client