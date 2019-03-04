Detecta si una persona tiene diferencias genéticas basándose en su secuencia de ADN. Para eso es necesario crear un programa con un método o función con la siguiente firma (En alguno de los siguiente lenguajes: Java 

boolean hasMutation( String[] dna ); // Ejemplo Java

Debe recibir como parámetro un array de Strings que representan cada fila de una tabla
de (NxN) con la secuencia del ADN. Las letras de los Strings solo pueden ser: (A,T,C,G), las
cuales representa cada base nitrogenada del ADN.

Sin mutación:

A T G C G A
C A G T G C
T T A T T T
A G A C G G
G C G T C A
T C A C T G

Con mutación:

A T G C G A
C A G T G C
T T A T G T
A G A A G G
C C C C T A
T C A C T G

Sabrás si existe una mutación si se encuentra más de una secuencia de cuatro letras
iguales, de forma oblicua, horizontal o vertical.
Ejemplo (Caso mutación):

String[] dna = {"ATGCGA","CAGTGC","TTATGT","AGAAGG","CCCCTA","TCACTG"};

En este caso el llamado a la función hasMutation(dna) devuelve “true”.
Desarrolla el algoritmo de la manera más eficiente posible.

Desafíos:

Nivel 1:
Programa (en cualquier lenguaje de programación) que cumpla con el método pedido solicitado.

Nivel 2:
Crear una API REST, hostear esa API en un cloud computing libre (Google App Engine, Amazon AWS, etc), crear el servicio “/mutation/” en donde se pueda detectar si existe mutación enviando la secuencia de ADN mediante un HTTP POST con un JSON el cual tenga el
siguiente formato:
POST → /mutation/
{
“dna”:["ATGCGA","CAGTGC","TTATGT","AGAAGG","CCCCTA","TCACTG"]
}
En caso de verificar una mutación, debería devolver un HTTP 200-OK, en caso contrario un 403-Forbidden

Nivel 3:
Anexar una base de datos, la cual guarde los ADN’s verificados con la API.Sólo 1 registro por ADN.
Exponer un servicio extra “/stats” que devuelva un JSON con las estadísticas de las verificaciones de ADN: {“count_mutations”:40, “count_no_mutation”:100: “ratio”:0.4}

Tener en cuenta que la API puede recibir fluctuaciones agresivas de tráfico (Entre 100 y 1
millón de peticiones por segundo).

Test-Automáticos, Code coverage > 80%.

