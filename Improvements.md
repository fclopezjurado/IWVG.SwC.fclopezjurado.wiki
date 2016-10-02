#Improvements
Esta página de la wiki, se destina a la definición de las funcionalidades a implementar.

## Improvement 1: Diferencia entre coordenadas

Se requiere la implementación de un método en la clase **Point**, que permita calcular la diferencia existente en cada eje (X,Y) entre dos coordenadas.

Encabezado del método: _**public Point diff(Point point) {}**_

Algunos casos de ejemplo:

`Coordenada1: Point(1, 2)`
`Coordenada2: Point(3, 5)`
`Resultado: Point(-2, -3)`

`Coordenada1: Point(2, 7)`
`Coordenada2: Point(1, 4)`
`Resultado: Point(1, 3)`

## Improvement 2: Desplazar la coordenada, _**N**_ unidades en el eje _**X**_ o _**L**_ unidades en el eje _**Y**_

Se requiere la implementación de un método en la clase **Point**, que permita incrementar el valor de la coordenada en cierto eje, en un determinado número de unidades.

Encabezado del método: _**public void moveX(int translation) {}**_

Encabezado del método: _**public void moveY(Point translation) {}**_

Algunos casos de ejemplo:

`Coordenada1: Point(1, 2)`
`Translation: 3`
`Coordenada1 tras ejecución de moveX(): Point(4, 2)`

`Coordenada1: Point(6, 9)`
`Translation: 7`
`Coordenada1 tras ejecución de moveY(): Point(6, 16)`

_Se recomienda utilizar un método genérico para el movimiento._