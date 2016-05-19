###  Server
Para correr sevidor:

```java -jar Server.jar```

Una vez levantado el servidor, se puede utilizar comando `/load game <path_to_jar>` para inicializar el juego (previamente compilado) ubicado en la ruta indicada y abrir un puerto que se quedara en espera de cliente. Todos los comandos, tanto en el cliente como en el servidor, se anteponen con `/`. En todo momento se puede cerrar al serrvidor, ejecutando `/exit`.

Se puede levantar varios juegos (o, incluso, un mismo juego varas veces) en distintos puertos y se soportan multiples clientes simultaneamente. Un puerto solo soporta unico cliente, pero una vez liberado, otro cliente puede utilizarlo. Cuando el cliente gana o pierde un juego, este ultimo se resetea en el estado inicial, arrancando el juego de nuevo. El cliente queda conectado. Una vez que el cliente se desconecta, el juego se resetea y el puerto queda abierto para otro cliente.

### Client
Para correr el cliente:

```java -jar Client.jar```

Del lado del cliente se puede utilizar comando `/connect <ip:port>` para connectarse a un puerto, inicializando el proceso del juego en si. Esto se puede hacer siempre, incluso si el cliente ya esta connectado a un puerto: se desconectara de aquel automaticamente.

Una vez conectado al servidor, el cliente puede consultar ayuda del juego que esta jugando con el comando `/help`, o enviar comandos relacionados con el gameplay del juego en si.

Para salir del juego y liberar el puerto se debe invocar `/exit game`. Tambien se puede usar `/exit` para cerrar cliente de una.

### Construcción de juegos nuevos
Para eso alcanza simplemente crear un proyecto nuevo, agregarle Engine.jar como una libreria y, utilizando clases provistas por la ultima, extender clase abstracta GameBuilderImp (esta a su vez implementa interfaz GameBuilder). Una vez compilado el juego en un JAR, puede ser pasado como parametro en `/load game <path_to_jar>` en el servidor.

Esta ultima funcionalidad no era provista durante iteración 1.