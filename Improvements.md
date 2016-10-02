#Improvements
Esta página de la wiki, se destina a la definición de las funcionalidades a implementar.

## Improvement 1: Diferencia entre coordenadas.

Se requiere la implementación de un método en la clase **Point**, que permita calcular la diferencia existente en cada eje (X,Y) entre dos coordenadas.

Encabezado del método: _**public Point diff(Point point) {}**_

Algunos casos de ejemplo:

`Coordenada1: Point(1, 2)`
`Coordenada2: Point(3, 5)`
`Resultado: Point(-2, -3)`

`Coordenada1: Point(2, 7)`
`Coordenada2: Point(1, 4)`
`Resultado: Point(1, 3)`

## Improvement 2: Desplazar la coordenada, _**N**_ unidades en el eje _**X**_ o _**L**_ unidades en el eje _**Y**_.

Se requiere la implementación de un método en la clase **Point**, que permita incrementar el valor de la coordenada en cierto eje, en un determinado número de unidades.

Encabezado del método: _**public void moveX(int translation) {}**_

Encabezado del método: _**public void moveY(int translation) {}**_

Algunos casos de ejemplo:

`Coordenada1: Point(1, 2)`
`Translation: 3`
`Coordenada1 tras llamada a moveX(): Point(4, 2)`

`Coordenada1: Point(6, 9)`
`Translation: 7`
`Coordenada1 tras llamada a moveY(): Point(6, 16)`

_Se recomienda utilizar un método genérico para el movimiento._

## Improvement 3: Suma de un número entero a una fracción.

Se requiere la implementación de un método en la clase **Fraction**, que permita realizar la suma de un número entero a una fracción.

Encabezado del método: _**public void sumInt(int numberToSum) {}**_

Algunos casos de ejemplo:

`Fracción: Fraction(1, 2)`
`numberToSum: 6`
`Resultado: Fraction(13, 2)`

`Fracción: Fraction(3, 7)`
`numberToSum: 4`
`Resultado: Fraction(31, 7)`

## Improvement 4: Producto entre un número y la inversa de una fracción.

Se requiere la implementación de un método en la clase **Fraction**, que permita realizar el producto entre un número entero y la inversa de una fracción.

Encabezado del método: _**public void inverseAndProduct(int numberForProductOperation) {}**_

Algunos casos de ejemplo:

`Fracción: Fraction(1, 2)`
`numberForProductOperation: 6`
`Resultado: Fraction(12, 1)`

`Fracción: Fraction(3, 7)`
`numberForProductOperation: 4`
`Resultado: Fraction(28, 3)`

## Improvement 5: Formatear el nombre de un usuario.

Se requiere la implementación de un método en la clase **User**, que permita formatear el nombre de un usuario, intercalando el caracter "_" entre cada letra.

Encabezado del método: _**public String includePointsInName() {}**_

Algunos casos de ejemplo:

`User: User("Fran", "López")`
`Resultado: "F.r.a.n"`

`User: User("Carmen", "Pérez")`
`Resultado: "C.a.r.m.e.n"`

## Improvement 6: Multiplicar cada elemento una colección de número decimales, por un número.

Se requiere la implementación de un método en la clase **DecimalCollection**, que permita multiplicar cada número de una colección de decimales, por otro número.

Encabezado del método: _**public void prod(double numberForProducts) {}**_

Algunos casos de ejemplo:

`DecimalCollection: DecimalCollection(3.1, 5.4, 4.7)`
`numberForProducts: 4.21`
`Resultado: DecimalCollection(13.051, 22.734, 19.787)`

`DecimalCollection: DecimalCollection(4.2, 1.3, 8.9)`
`numberForProducts: 4.9`
`Resultado: DecimalCollection(20.58, 6.37, 43.61)`