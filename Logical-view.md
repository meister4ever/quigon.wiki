## Logical view

**Estructura de reglas **

Para modelar las reglas se eligió el patrón “**Interpreter**” debido a la dificultad que aparecía al momento de querer concatenar de distintas maneras reglas para ciertas acciones. 
A través de una _IExpression_ uno es capaz de escribir un conjunto de reglas lógicas para validar si se cumplen, dándonos la libertad de representar cualquier tipo restricciones que pudieran aparecer en el juego.
Por otro lado, para las reglas en sí (_RuleExpression_) hicimos especializaciones para reconocer si una regla válida:
* Contra un estado específico (_StateRule_): Si el elemento a validar tiene, o no tiene, un estado específico.
* Pertenencia de un elemento específico (_ContainerRule_): Si el elemento a validar esta en posesión, o no, de otro elemento específico.
* Verificar que un elemento este vacío (_isEmptyRule_), o no.
* Verificar el tamaño de un elemento contra otro.

![](https://docs.google.com/drawings/d/1cFxWCwq3DBFwZq7EmepSURnA5sZ21jNHzjpazJm_mPQ/edit?usp=sharing)