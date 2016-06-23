## Logical view it1

Los juegos son modelados en base a elementos que los mismos contienen, tales como cofres, llaves, un jugador, etc. Movimientos que pueden ejecutar con dichos elementos, acciones que son desencadenadas por el movimiento, y reglas que definen si una acción o movimiento son válidos.

Por ejemplo, se tiene el movimiento *pick* que ejecuta un elemento *key*:
`pick key` . Este movimiento desencadena dos acciones, una es que la llave pasa a estar en posesión del jugador, y, la otra, la llave deja de estar disponible. Para ejecutar esto, se deben cumplir las reglas que, el jugador tenia espacio para agregar la llave (por ejemplo), y que la llave estaba disponible para ser tomada.


### Estructura de reglas

Para modelar las reglas se eligió el patrón “**Interpreter**” debido a la dificultad que aparecía al momento de querer concatenar de distintas maneras reglas para ciertas acciones. 

A través de una _IExpression_ uno es capaz de escribir un conjunto de reglas lógicas para validar si se cumplen, dándonos la libertad de representar cualquier tipo restricciones que pudieran aparecer en el juego.

Por otro lado, para las reglas en sí (_RuleExpression_) hicimos especializaciones para reconocer si una regla válida:
* Contra un estado específico (_StateRule_): Si el elemento a validar tiene, o no tiene, un estado específico.
* Pertenencia de un elemento específico (_ContainerRule_): Si el elemento a validar esta en posesión, o no, de otro elemento específico.
* Verificar que un elemento este vacío (_isEmptyRule_), o no.
* Verificar el tamaño de un elemento contra otro.

![](http://drive.google.com/uc?export=view&id=0B2OVri_hc5e3UHFHZzdzVEctMUE)


### Estructura de acciones

Dado que son los elementos los que ejecutan los movimientos, de manera natural se utilizó el patrón "**Command**" para esta lógica.

Los elementos poseen una lista de movimientos válidos, sobre los cuales, al llegar la directiva de ejecutar X movimiento sobre el elemento Y, el elemento recorre su lista, en caso de ser X un movimiento válido, simplemente se ejecuta, e valida las reglas necesarias para ejecutarse. En caso de cumplirse, se ejecutan las acciones que desencadena el movimiento, modificando los elementos que están en juego.

![](http://drive.google.com/uc?export=view&id=0B2OVri_hc5e3VXpPdFpXTWVURkU)
