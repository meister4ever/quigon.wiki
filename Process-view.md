### Threads
#### Server
Un proceso cuya tarea es levantar PortThreads. Cada vez que se le pide levantar un juego, este crea un thread nuevo que mantendrá referencia a aquiel y estara gestionando el port asignado para comunicacón con clientes. Server quedará en espera del proximo comando. Al terminar el uso del servidor, éste interrumpe todos los PortThread levantados.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANNGQ2bmpHeUpiakk)

#### PortThread
Un thread particular dentro del proceso Server. Encapsula un par ServerSocket/Game relacionados. Accepta los clientes (lanzando ClientThread) y los mantiene, asi que su responsabilidad es propagación de información entre ellos sobre cosas como los eventos del juego, connecciones y desconecciones de jugadores, perdidas, ganancias, etc. Resetea el juego si hay un ganador o se desconectó último cliente.

No termina su ejecución por si mismo. Queda interrumpido por Server cuando se cierra.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANbkpIaDR4UnhBeEU)

#### ClientThread
Un thread lanzado por PortThread para cada cliente conectado. Encapsula un Socket y gestiona intercambio de menssajes con el cliente particular, esperando mensajes de el y enviandole las respuestas y avisos.

No termina su ejecución por si mismo. Queda interrumpido por PortThread cuando este se interrumpe.

#### Client
Proceso que encapsula un Socket, dando una interfaz para connectarse a un puerto, enviarle mensajes, recibir respuestas y desconnectarse. Posee 2 threads. El principal, que gestiona comandos ingresados por usuario y envia mensajes a servidor en caso de estar conectado. Y uno que se lanza una vez conectado, que siempre queda en espera de mensajes que llegan desde el servidor (respuestas a los comandos o avisos).

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANZThqMlBibTctMHM)

### Diagramas de secuencia
#### Comando no soportado por el juego
Un comando no soportado por el juego es aquel que ningun item/objeto del juego puede procesarlo.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANblREaW4xUVZnQjg)

#### Comando invalido
![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANcmxvQnNQaGI3SEk)

#### Comando valido
![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANYkdqekNVcXNCa00)

#### Look around
![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANNmdkR05SNHQtT2s)

#### What can I do with
![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANNng4WnFMSWt4SzA)