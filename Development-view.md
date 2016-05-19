Actualmente Engine, Server, Client y cada uno de los juegos quedan en un proyecto Gradle (modulo) separado. Client es totalmente independiente de todo lo demas, como resultado de su compilación se genera un JAR ejecutable. Engine contiene todo el modelo (que incluye diferentes tipos de elementos, reglas y acciones), logica, parseo de comandos, etc. que brinda el motor de juegos. Ese proyecto compila en un Engine.jar que luego es utilizado por Server y cada uno de los juegos como una libreria. Server compila en un archivo ejecutable y utiliza en tiempo de ejecución los JARs resultado de compilación de juegos.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANU2JFVXA1TEctZVE)

De esa forma uno podria crear proyecto separado para implementar un juego, y solo seria necesario que tenga el Engine.jar. 
Esto no era asi durante la primera iteración, donde el motor, servidor y todos los juegos eran parte de un solo modulo y siempre vinian juntos.