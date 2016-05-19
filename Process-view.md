Todo lo que se describe a continuación se quedó desde la primera iteración, y no sufrió modificaciones.

### Server
Un proceso cuya tarea es levantar PortThreads. Cada vez que se le pide levantar un juego, este crea un thread nuevo que mantendrá referencia a aquiel y se estará comunicando con el cliente. Server quedará en espera del proximo comando. Al terminar el uso del servidor, éste interrumpe todos los threads creados.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANNGQ2bmpHeUpiakk)

### PortThread
Un thread particular dentro del proceso Server. Encapsula un ServerSocket y tiene asociado el juego mas un puetro que va a estar escuchando. Al principio queda en espera del cliente. Una vez conectado, gestiona comunicación entre cliente y el juego que esta jugando. Si el cliente se desconecta, resetea el juego a su estado inicial y queda en espera del cliente.

No termina su ejecución po si mismo. Queda interrumpido por server cuando se cierra.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANYW8wLTZ2ejZlSUE)

### Client
Un proceso que encapsula un Socket, dando una interfaz para connectarse a un puerto, enviarle mensajes, recibir respuestas y desconnectarse.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANZThqMlBibTctMHM)