## Primer caso de uso Requerimiento.
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Selección de destino y fechas estimadas del viaje|
|Descripción|Establecer las fechas de inicio y fin del viaje, seleccionando un país que vaya escoger como destino|
|Datos de entrada|Nombre de país (Lista), fecha de inicio de viaje, fecha de terminación de viaje|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ001|
|Precondicion/es|Cargar los 20 paises para seleccionnar(En lista) y las casillas de las fechas de inicio y fin del viaje deben estar vacias|
|PostConiciones/es|Guarda la información en un archivo de texto, Sigue a la siguiente pagina (Integrantes y equipaje)|
|Mocup|![req1](https://user-images.githubusercontent.com/79289703/116184971-57c2b880-a6e6-11eb-80e2-d735d93ca369.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Seleccionar un país de la lista||
| 2) Seleccionar la fecha de inicio (Cualquier día)|Validar que la fecha inicial no sea menor al día actual |
| 3) Seleccionar la fecha de fin del viaje (Cualquier día)|La fecha de terminación no puede ser menor o igual a la fecha inicial |
| 4) Pasar a la siguiente pagina del plan|Guarda los datos que determino (Fechas y destino)|


## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 2) Las fecha de inicio es igual o menor al día actual|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
|3) Las fecha final no puede ser igual o menor a la fecha de inicio  |Aparecer mensaje de error y permitir el seguimiento de llenar datos|