# Funciones implementadas

A continuación se muestran todas las funciones desarrolladas para la ejecución del programa junto a una breve descripción de cada una. Estas funciones se han guardado en una librería propia denominada "lib.h" por lo que las llamadas a estas funciones en la función main pueden ser llevadas a cabo sin una previa definición de estas en el programa donde se ejecuta main.
  
  1. `void EscribeNombre()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/EscribeNombre.jpg)
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/EscribeNombre1.jpg)

Con esta función representamos el título.


  2. `int abreSerie()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/abreSeries.jpg)

Función que guarda la serie y la muestra por pantalla.

  3. `int ingreso()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/ingreso.jpg)

La función ingreso está estructurada de tal manera que devuelve un valor entero que se utiliza en la función main para comprobar si una persona está registrada y en caso de ser así le permita acceder al programa completo.

La función en primera instancia verifica si el nombre introducido por consola coincide con alguno de los de las personas previamente registradas y a continuación si se encuentra coincidencia el usuario pasa a interactuar con una verificación de datos.

En esta se pide inicialmente la contraseña y en caso de ser olvidada (un máximo de tres oportunidades para ser introducida correctamente) se puede recuperar introduciendo datos personales como el DNI, pedido en el proceso de registro.


  4. `int meteprograma()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/MetePrograma.jpg)

Función que pasa datos de ficheros a variables de tipo estructura dia.

Como argumentos reseñables de esta función encontramos un vector de estructura tipo dia (variables destinatarias de los datos almacenados en los ficheros) y dos const char que utilizamos para crear el nombre de la ruta del fichero mediante concatenaciones.

Esto es así para reducir el numero de código necesario para poder manejar toda la información pues el punto fuerte de nuestro código es el manejo de una gran cantidad de información.

**Observación:** En el código de CasTv se aprecia el uso de una función denominada meteprograma2. El origen de esta función se establece en las discrepancias que tuvimos en cuanto al formato de los ficheros (añadir o no una descripción de los programas). Finalmente optamos por desarrollar una nueva función a modificar todos los ficheros pues era mas laborioso.


  5. `void ProgramacionCompleta()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/ProgramacionCompleta.jpg)

Llama a la función anterior reiteradamente para almacenar todos los programas de un mismo día. Como en el caso anterior empleamos la concatenación para formar la ruta. Estos ficheros se extraen de la carpeta programacion.

**Observación:** Con las referencias a meteprograma adjudicamos a un vector de números enteros el numero de programas que lee del fichero.
Estos datos son usados posteriormente en varios bucles.


  6. `void programaciondia()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/programaciondia.jpg)

Función utilizada para mostrar por pantalla la programación completa (TDT) de un día escogido por el usuario. Al estar los datos guardados en las variables gracias a las funciones anteriores únicamente realizamos un barrido por todo el vector con un bucle for que tiene como limitador el número de programas de cada canal.

  7. `int abrepeliculas()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/abrepeliculas.jpg)

 Función creada para mostrar en pantalla las películas del fichero que se introduzca como argumento (Ruta del fichero). Dentro del fichero se realiza la lectura y adjudicación de los datos del fichero al mismo tiempo que se muestra por pantalla los títulos de las películas numeradas ascendentemente.

Para aumentar la versatilidad de la función hemos introducido una condición en caso de que el fichero esté vacio. Esta condición solo es usada para saber si un usuario ha comprado alguna película con anterioridad y no afecta en caso de que el fichero tenga contenido.

  8. `void detallespeliculas()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/detallespeliculas.jpg)

Complementa la función anterior pues introduciendo el número de una película se obtienen los datos que no mostraba la anterior función. Estos son el título, la duración, la temática y el precio de la película (esto depende de su temática). 

  9. `int calculaprecio()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/calculaprecio.jpg)

Calcula y devuelve el precio de las películas en función de cada temática usando condicionales if y switch.

  10. `void retrocederprograma()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/retrocederprograma.jpg)

Pregunta al usuario si quiere seguir usando el programa. El argumento de esta función se utiliza para la condición del bucle global que engloba todas las funcionalidades del programa. 

Para terminar el programa se debe introducir por teclado "salir", de cualquier otra forma se vuelve al menú principal.

  11. `void CopiarFichero()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/copiarfichero.jpg)

Como su nombre indica, se usa para copiar un fichero en otro. Es usado para determinar las películas individuales de cada usuario.

  12. `int CompraPelicula()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/CompraPelicula.jpg)

Emplea la concatenación para crear el nombre de las rutas del saldo de cada usuario. De esta manera podemos acceder al saldo propiamente dicho y modificarlo una vez comprada la película. Esta función únicamente se manifestará si previamente se han cumplido unas condiciones en main, es por eso que dentro de la función CompraPelicula no hay requisitos respecto al saldo y al precio.

  13. `void ProgramacionActual()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/programacionactual.jpg)

Función que nos muestra la programación actual en todas los canales.
La principal diferencia entre esta función y las descritas anteriormente para mostrar la programación de los diferentes días es que en está función se incluyen como argumentos la hora y minutos del sistema.

Mediante condiciones formadas con srtcmp (la hora es de tipo char) las cuales son disjuntas para que solo se muestre por pantalla un único resultado y termine el bucle.

  14. `void MuestraTematicas()`: 
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/MuestraTeatica.jpg)

Muestra el formato correcto para que el usuario escriba las temáticas. Hemos implementado esta función pues la usamos varias veces (don't repeat your self).

  15. `int SelectorTematica()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/selector_tematica.JPG)

 Realiza un filtrado por temáticas usando memoria dinámica. El bucle se repite hasta que el usuario haya introducido todas las temáticas deseadas. 

Presenta varias condiciones para el correcto desarrollo de la función. Estas condiciones imposibilitan la repetición de temáticas y la introducción de temáticas inexistentes.
 
Los datos son escritos en un nuevo fichero (tematicas.txt) donde se almacenan temporalmente las películas de dichas temáticas.

Por otro lado la función devuelve un entero que se utiliza para asignar una determinada memoria a un puntero de tipo película que es donde se van a guardar estas películas filtradas.

16. `void FiltradoDuracion()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/filtrado_duracion.JPG)

Como argumentos de esta función caben destacar las cadenas referentes al intervalo de tiempo introducido por el usuario. Consiste en una sucesión de condiciones adjuntas con la comparacion de la duración de las películas y el intervalo introducido (strcmp, pues son cadenas de caracteres).
Si se cumple la condición muestra por pantalla la película y le adjunta una posición en un listado. Estas películas también se podía guardar en un vector con memoria dinámica pero tuvimos problemas de ejecución.

17. `void borrar()`:

![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/borrar.JPG)

Esta función se utiliza para limpiar la consola cada vez que se vuelve a menú.