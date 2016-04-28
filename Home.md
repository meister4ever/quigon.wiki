# TP gupal

### Git Workflow
GitFlow

### Descripción general y uso
Todo el proyecto esta dividido en 2 modulos, que se puede compilar por separado y son totalmente independientes. Como resultado se generan 2 archivos ejecutables: _Server.jar_ y _Client.jar_.

Para correr los ejecutables (por separado, in distintas consolas):

```java -jar Server.jar```

```java -jar Client.jar```

Una vez levantado el servidor, se puede utilizar comando `/load game <game>` para inicializar el juego y abrir un puerto que se quedara en espera de cliente. Todos los comandos, tanto en el cliente como en el servidor, se anteponen con `/`.
