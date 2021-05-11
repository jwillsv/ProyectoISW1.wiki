## Primer caso de uso Requerimiento.
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar un País de destino y la fecha inicial y la fecha de terminación de viaje|
|Descripción|Establecer las fechas de inicio y fin del viaje, seleccionando un país que vaya escoger como destino|
|Datos de entrada|Nombre de país (Lista), fecha de inicio de viaje, fecha de terminación de viaje (Guardado en un archivo de texto)|
|Datos de salida|Nombre de país, fecha de inicio de viaje, fecha de terminación de viaje (Guardados en un archivo.txt)|
|Actor|Usuario|
|Requerimiento Base|RQ001|
|Precondicion/es|Cargar los 20 paises para seleccionnar(En lista) y las casillas de las fechas de inicio y fin del viaje deben estar vacias|
|PostConiciones/es|Guarda la información en un archivo de texto, Sigue a la siguiente pagina (Integrantes y equipaje)|
|Mocup|![req1](https://user-images.githubusercontent.com/79289703/116184971-57c2b880-a6e6-11eb-80e2-d735d93ca369.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Seleccionar un país de la lista||
| 2) Seleccionar la fecha de inicio y terminación de viaje|Validar que la fecha inicial no sea menor al día actual |
| 3) Pasar a la siguiente pagina del plan|La fecha de terminación no puede ser menor o igual a la fecha inicial|
| |Guarda los datos que determino (Fechas y destino)|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|