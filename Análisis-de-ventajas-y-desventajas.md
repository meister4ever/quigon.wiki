## Análisis de ventajas y desventajas it1
Las ventajas de nuestra aproximación a la entrega 1 fueron:
Realmente estabamos preparados para altos niveles de abstracción en cuanto a los juegos que podemos crear. Nuestro modelo es un engine.
El modo de implementación de este Engine es particularmente útil ya que permite extender el modelo cuando se requiere eventualmente nuevas funcionaldades.
Es decir, esta abierto a extensión, no a modificación. El interpreter y las interfaces ayudaron en ese objetivo.
Otra de las ventajas de nuestro modelo es el desacoplamiento entre módulos server, cliente, motor y juegos.
Otra ventaja es que la creación de los juegos se hace de una forma sencilla y desacoplada.
Tomamos estos lineamientos desde el momento 0 de ponernos a hacer esta entrega ya que ese nivel fue marcado como requerido desde un principio por César.
La "desventaja" de no usar objetos como "llave" "baúl" etc es que hubo que invertir bastante tiempo en la creación de los juegos, ya que usan objetos bastante abstractos.
La enorme ventaja que sobrepasa con creces a esa "desventaja" temporal es que al llegar al nivel adecuado de abstracción, pudimos concentrarnos en hacer builders mas poderosos (con métodos de creación) que aún usando objetos de alto nivel de abstracción pudiesen crear cada juego de forma razonable.