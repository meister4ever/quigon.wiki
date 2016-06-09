###  Server
Para correr sevidor:

```java -jar Server.jar```

Una vez levantado el servidor, se puede utilizar comando `/load game <path_to_jar>` para inicializar el juego (previamente compilado) ubicado en la ruta indicada y abrir un puerto que se quedara en espera de cliente/s. Todos los comandos especiales, tanto en el cliente como en el servidor, se anteponen con `/`. En todo momento se puede cerrar al servidor, ejecutando `/exit`.

Se puede levantar varios juegos (o, incluso, un mismo juego varas veces) en distintos puertos y se soportan multiples clientes simultaneamente. Un puerto soportara tantos clientes cuantos jugadores permite el juego. Cuando alguien gana un juego, este ultimo se resetea en el estado inicial, arrancando el juego de nuevo. Los clientes quedan conectados. Una vez que ultimo cliente se desconecta, el juego se resetea tambien.

### Client
Para correr el cliente:

```java -jar Client.jar```

Del lado del cliente se puede utilizar comando `/connect <ip:port>` para connectarse a un puerto, inicializando el proceso del juego en si. Esto se puede hacer siempre, incluso si el cliente ya esta connectado a un puerto: se desconectara de aquel automaticamente.

Una vez conectado al servidor, el cliente puede consultar ayuda del juego que esta jugando con el comando `/help`, o enviar comandos relacionados con el gameplay del juego en si (estos no requieren anteponer `/`).

Para salir del juego debe invocar `/exit game`. Tambien se puede usar `/exit` para cerrar cliente de una.

### Construcción de juegos nuevos
Para eso alcanza simplemente crear un proyecto nuevo, agregarle Engine.jar como una libreria y, utilizando clases provistas por la ultima, extender clase abstracta GameBuilderImp (esta a su vez implementa interfaz GameBuilder). Una vez compilado el juego en un JAR, puede ser pasado como parametro en `/load game <path_to_jar>` en el servidor.

Esta ultima funcionalidad recien apareció en iteración 2.