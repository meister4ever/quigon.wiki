Actualmente Engine, Server, Client y cada uno de los juegos quedan en un proyecto Gradle separado. Client es totalmente independiente de todo lo demas, como resultado de su compilación se genera un JAR ejecutable. Engine contiene todo el modelo, reglas, logica, etc. que brinda el motor de juegos. Ese proyecto compila en un Engine.jar que luego es utilizado por Server y cada uno de los juegos como una libreria. Server compila en un archivo ejecutable y utiliza en tiempo de ejecución los JARs resultado de compilación de juegos.

![](http://drive.google.com/uc?export=view&id=0B34IyVcRmLANWG5meHVVV0UzeFk)

El empaquetamiento de los módulos mas relevante en la iteración 1 fue desacoplar la lógica de la creación de un juego y su puesta en funcionamiento con el juego en sí. 
De esta forma se logró que realmente lo logrado fuese un motor de juegos de aventura gráfica que tomase en cuenta los requerimientos de los juegos pasados como ejemplo.
Específicamente tenemos dentro del Engine la lógica, el parseo y "modelo" que son las acciones. Estos 3 corresponden formalmente a lo que se conoce como modelo, es el "kernel" de nuestra arquitectura de software.
La idea detrás de esto es que este abierta a extensión y no asi a modificación.