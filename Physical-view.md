## Physical view

## Estructura global del proyecto
Todo el proyecto esta dividido en 2 modulos, que se pueden construir por separado y son totalmente independientes. Como resultado se generan 2 archivos ejecutables: _Server.jar_ y _Client.jar_.

Para correr los ejecutables (por separado, in distintas consolas):

```java -jar Server.jar```

```java -jar Client.jar```

## Server
Una vez levantado el servidor, se puede utilizar comando `/load game <game>` para inicializar el juego y abrir un puerto que se quedara en espera de cliente. Todos los comandos, tanto en el cliente como en el servidor, se anteponen con `/`. En todo momento se puede cerrar al serrvidor, ejecutando `/exit`.

Se puede levantar varios juegos (o, incluso, un mismo juego varas veces) en distintos puertos y se soportan multiples clientes simultaneamente. Un puerto solo soporta unico cliente, pero una vez liberado, otro cliente puede utilizarlo. Cuando el cliente gana un juego, este ultimo se resetea en el estado inicial, arrancando el juego de nuevo. El cliente queda conectado. Una vez que el cliente se desconecta, el juego se resetea y el puerto queda abierto para otro cliente.

## Client

Del lado del cliente se puede utilizar comando `/connect <ip:port>` para connectarse a un puerto, inicializando el proceso del juego en si. Esto se puede hacer siempre, incluso si el cliente ya esta connectado a un puerto: se desconectara de aquel automaticamente.

Una vez conectado al servidor, el cliente puede consultar ayudas para cualquiera de los juegos con comando `/help <game>`, o enviar comandos relacionados con el gameplay del juego en si.

Para salir del juego y liberar el puerto se debe invocar `/exit game`. Tambien se puede usar `/exit` para cerrar cliente de una.
