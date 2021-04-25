## Tercer caso de uso (Requerimiento 3).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar los gastos del viaje|
|Descripción|Determinar los gastos que utilizara para el viaje (Pasajes,equipaje por integrante, lugares, actividades, recuerdos)|
|Datos de entrada|nombre de la actividad, gasto de la actividad, valor de los pasajes, valor del equipaje, nombre del recuerdo, gasto del recuerdo|
|Datos de salida|Nombre del inqulino|
|Actor|Usuario|
|Requerimiento Base|RQ003|
|Precondicion/es|Mostrar la lista vacia de integrantesque llevaran equipaje|
|PostConiciones/es|Mostrar los nombres de los inqulinos|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del recuerdo y lugar|Validar que sea una cadena|
|2) Colocar los gastos de los lugares y recuerdos a visitar |Validar que sea un número|
|||Validar que todos los datos esten llenos|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|