## Primer caso de uso (Requerimiento 3).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Asignar los gastos posibles del viaje (Valor de pasajes, hospedaje, visita de lugares turisticos y los recuerdos del viaje)|
|Descripción|Ingresar la información de los gastos que se aplicaran dentro del viaje, indicando el valor de los pasajes y hospedaje, los lugares donde va a ir, los recuerdos que va a comprar. La información debe ser mostrada y debe guardarse dentro de un archivo de texto |
|Datos de entrada|Valor de los pasajes, valor del hospedaje, nombre del lugar, valor del lugar, nombre del recuerdo, valor del recuerdo, monto del equipaje|
|Datos de salida|Valor de los pasajes, valor del hospedaje, nombre del lugar, valor del lugar, nombre del recuerdo, valor del recuerdo, monto del equipaje (Guardados en un archivo txt)|
|Actor|Usuario|
|Requerimiento Base|RQ003|
|Precondicion/es|Mostrar las casillas de los pasajes y hospedaje vacios, las tablas de los costos de los lugares,recuerdos y del equipaje de los integrantes deben estar vacios (El listado de los integrantes debe aparecer cuando inicie esta ventana) y presentar el listado del tipo de vehiculo en el que irá|
|PostConiciones/es|Guardar la información dentro de un archivo de texto|
|Mocup|Muestra las casillas y las tablas para nombrar las actividades, recuerdos, y los gastos en general del viaje![CO31](https://user-images.githubusercontent.com/79289703/118159145-482fb900-b3e2-11eb-92f5-28d8d86c0602.PNG) Otro Mockups son las ventanas para añadir la información los nombres y montos (Caso para lugares y recuerdos)  y solo los costos en caso del equipaje ![N1](https://user-images.githubusercontent.com/79289703/118159382-9349cc00-b3e2-11eb-99c1-67cf626033fa.PNG) ![N2](https://user-images.githubusercontent.com/79289703/118159425-9ba20700-b3e2-11eb-8641-46161ccc3b3b.PNG) |

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Seleccionar el tipo de vehiculo al que irá ||
|2) Asignar los costos de los pasajes, hospedaje, equipaje (Por cada integrante), lugares y recuerdos|Debe reconocer los nombres como cadenas|
|3) Terminar proceso del plan (Caso gastos propuestos)|Los costos deben reconocerse como valores punto flotante|
||Validar que las casillas de pasajes y hospedaje deben estan llenos|
||En el caso de la tabla del equipaje de los integrantes, validar que esten las casillas del monto esten llenos|


## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) El valor del hospedaje no es un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos |
| 2) el valor de los pasajes no es un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 3) el valor de los montos no es entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 4) los nombres de los recuerdos y lugares debe no es una palabra (Sin espacios, sin caractes espaciales ni números ni letras con tildes)|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 5) El monto de los los lugares, recuerdos e equipaje no son un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
