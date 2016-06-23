###Modificaciones al Engine
En una primera aproximación al concepto de tiempo y de random teníamos implementaciones concretas tanto del tiempo como del random. Al ser sumado el requisito de los test a la entrega, tuvimos que hacer uso del principio de inversión de la dependencia y crear abstracciones, en nuestro caso la interfaz GameRandom y la clase abstracta GameTimer (que debía extender de Observable).

También se hicieron implementaciones por defecto de GameRandom (que utiliza random de java) y de GameTimer (que utiliza timer de java). A todos los juegos en la clase padre GameBuilderImp se le setean por defecto los mismos.

En el caso que se desea tener otro tipo de implementación de GameRandom y GameTimer, se le pueden setear las implementaciones de los mismos antes del "build" del juego.

####Uso de interfaz GameRandom
Los movimientos (por ejemplo el movimiento que logra que el bibliotecario cambie de lugar) cuando lo necesitan, toman random de una implementación de Interfaz GameRandom por defecto o la que se setea al builder antes de hacer build del juego.

####Uso de clase abstracta GameTimer
En el momento que se buildea el juego se le setea una implementación de GameTimer, que es un observable y es un único y principal reloj que tiene por observers a las TimeConditions.

GameTimer les notifica a TimeConditions sobre el avance del tiempo. En el momento correspondiente las TimeConditions notifican a las TimedMoves, que son sus observers, que se cumplieron sus condiciones temporales de ejecución.

Las TimedMoves al hacer el update, si se cumplen las reglas necesarias para su ejecución, ejecutan las acciones correspondientes. Como consecuencia de ejecución de una acción, que puede ser una de las que componen un move (por ejemplo despertar bibliotecario), puede inicializarse otra TimeCondition (la de movimiento que logra que el bibliotecario cambie de cuarto).

###Mockeo de tiempo y random
Para los test se implementaron las clases MockGameTimer y MockGameRandom, las cuales se le setean al builder del juego previo al build.

***MockGameRandom.*** En lugar de tomar random, se toma circularmente enteros de una lista.

***MockGameTimer.*** No utiliza ningún timer para correr el tiempo automáticamente, sino el tiempo se hace avanzar manualmente. Por ejemplo avanzar 360 segundos el juego.
En el caso de los tests nos sirvió para simular el paso del tiempo a conveniencia y no forzar la ejecución de los eventos temporales.