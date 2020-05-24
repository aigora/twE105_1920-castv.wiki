# Funciones implementadas
  
  1. `void EscribeNombre()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/EscribeNombre.jpg)
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/EscribeNombre1.jpg)

Con esta función representamos el título.


  2. `int abreSerie()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/abreSeries.jpg)

Función que guarda la serie y la muestra por pantalla.

  3. `int ingreso()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/ingreso.jpg)

La funcion ingreso está estructurada de tal manera que devuelve un valor entero que se utiliza en la función main para comprobar si una persona está registrada y en caso de ser así le permita acceder al programa completo.

La función en primera instancia verifica si el nombre introducido por consola coincide con alguno de los de las personas previamente registradas y a continuación si se encuentra coincidencia el usuario pasa a interactuar con una verificación de datos.

En esta se pide inicialmente la contraseña y en caso de ser olvidada (un máximo de tres oportunidades para ser introducida correctamente) se puede recuperar introduciendo datos personales como el DNI, pedido en el proceso de registro.


  4. `int meteprograma()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/MetePrograma.jpg)

Función que pasa datos de ficheros a variables de tipo estructura dia.

Como argumentos reseñables de esta función encontramos un vector de estructura tipo dia (variables destinatarias de los datos almacenados en los ficheros) y dos const char que utilizamos para crear el nombre de la ruta del fichero mediante concatenaciones.

Esto es así para reducir el numero de codigo necesario para poder manejar toda la información pues el punto fuerte de nuestro codigo es el manejo de una gran cantidad de información.

**Observación a tener en cuenta:** En el código de CasTv se aprecia el uso de una funcion denomida meteprograma2. El origen de esta funcion se establece en las discrepancias que tuvimos en cuanto al formato de los ficheros (añadir o no una descripción de los programas). Finalmente optamos por desarrollar una nueva función a modificar todos los ficheros pues era mas laborioso.


  5. `void ProgramacionCompleta()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/ProgramacionCompleta.jpg)

Llama a la función anterior reiteradamente para almecenar todos los programas de un mismo dia. Como en el caso anterior empleamos la concatenación para formar la ruta. Estos ficheros se extraen de la carpeta programacion.

**Observación:** Con las referencias a meteprograma adjudicamos a un vector de numeros enteros el numero de programas que lee del fichero.

Estos datos son usados posteriormente en varios bucles.


  6. `void programaciondia()`:
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/programaciondia.jpg)

Función utilizada para mostrar por pantalla la programacion completa (TDT) de un día escogido por el usuario. Al estar lso datos guardados en las varibales gracias a las funciones anteriores unicamente realizmos un barrido por todo el vector con un bucle for que tiene como limitador el número de programas de cada canal.

  7. `int abrepeliculas()`: Función creada para mostrar en pantalla las películas disponibles
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/abrepeliculas.jpg)

  8. `void detallespeliculas()`: Muestra los detalles de cada película, como títulos, duración o año de las mismas.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/detallespeliculas.jpg)

  9. `int calculaprecio()`: Calcula el precio de las películas de pago en función de cada temática.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/calculaprecio.jpg)

  10. `void retrocederprograma()`:Pregunta al usuario si quiere seguir usando el programa.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/retrocederprograma.jpg)

  11. `void CopiarFichero()`: Como su nombre indica, se usa para copiar un fichero en otro.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/copiarfichero.jpg)

  12. `int CompraPelicula()`: Función para la compra de películas y guardarlas en su nuevo fichero.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/CompraPelicula.jpg)

  13. `void ProgramacionActual()`: Función que nos muestra la programación actual en todas los canales.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/ProgramacionActual.jpg)

  14. `void MuestraTematicas()`: Muestra el formato correcto para que el usuario escriba las tematicas
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/MuestraTeatica.jpg)

  16. `int SelectorTematica()`: Realiza un filtrado por temáticas.
![](https://github.com/aigora/twE105_1920-castv/blob/master/images/imagenesfunciones/SelectorTematica.jpg)

