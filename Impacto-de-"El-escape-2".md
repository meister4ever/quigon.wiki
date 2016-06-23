###Modificaciones al Engine
Para el concepto del random y del tiempo, se tuvo que modificar el modelo dependiendo de nuevas interfaces, en nuestro caso la interfaz GameRandom y la clase abstracta GameTimer (que debía extender de Observable).

También se hicieron implementaciones por defecto de GameRandom (que utiliza random de java) y de GameTimer (que utiliza timer de java). A todos los juegos en la clase padre GameBuilderImp se le setean por defecto los mismos.

En el caso que se desea tener otro tipo de implementación de GameRandom y GameTimer, se le pueden setear las implementaciones de los mismos antes del "build" del juego.

####Mockeo de tiempo y random
Para los test se implementaron las clases MockGameTimer y MockGameRandom, las cuales se le setean al builder del juego previo al build.
MockGameRandom: En lugar de tomar random, se toma circularmente enteros de una lista.

####Modificaciones al builder del juego "el Escape 2" (EntregaBuilder):
