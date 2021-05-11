## Primer caso de uso (Requerimiento 3).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Asignar los gastos posibles del viaje (Valor de pasajes, hospedaje, visita de lugares turisticos y los recuerdos del viaje)|
|Descripción|Persistir la información de los gastos que se aplicaran dentro del viaje, indicando el valor de los pasajes y hospedaje, los lugares donde va a ir, los recuerdos que va a comprar. La información debe guardarse dentro de un archivo de texto |
|Datos de entrada|Valor de los pasajes, valor del hospedaje, nombre del lugar (Lista), valor del lugar (Lista), nombre del recuerdo (Lista), valor del recuerdo (Lista), valor del equipaje de cada integrante (Lista)|
|Datos de salida|Valor de los pasajes, valor del hospedaje, nombre del lugar, valor del lugar, nombre del recuerdo, valor del recuerdo valor del equipaje de cada integrante (Guardados en un archivo txt)|
|Actor|Usuario|
|Requerimiento Base|RQ003|
|Precondicion/es|Mostrar las casillas de los pasajes y hospedaje vacios, las tablas de los costos de los lugares y recuerdos y el equipaje de los integrantes vacios (El listado de los integrantes debe aparecer cuando inicie esta ventana) y presentar el listado del tipo de vehiculo en el que irá|
|PostConiciones/es|Guardar la información dentro de un archivo de texto|
|Mocup|Muestra las casillas y las tablas para nombrar las actividades, recuerdos, y los gastos en general del viaje![CO3](https://user-images.githubusercontent.com/79289703/117853244-cdce3000-b24d-11eb-9f23-8fd13b44ec1d.PNG))|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Seleccionar el tipo de vehiculo al que irá ||
|2) Asignar los costos de los pasajes, hospedaje, equipaje (Por cada integrante), lugares y recuerdos|Debe reconocer los nombres como cadenas|
|3) Terminar proceso del plan (Caso gastos propuestos)|Los costos deben reconocerse como valores punto flotante|
||Los casillas de pasajes y hospedaje deben estan llenos|
||En los lugares, recuerdos y equipaje (Caso de los costos) no deben estar vacios|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos (Hospedaje y Pasajes deben estar llenos)| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|