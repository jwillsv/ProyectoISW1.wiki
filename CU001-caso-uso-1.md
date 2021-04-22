## Primer caso de uso Requerimiento.
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar un País de destino y la fecha inicial y la fecha de terminación de viaje|
|Descripción||
|Datos de entrada|Nombre de país, fecha de inicio de viaje, fecha de terminación de viaje|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ001|
|Precondicion/es|Cargar los 192 paises para seleccionnar(En lista)|
|PostConiciones/es|N/A|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Seleccionar un país de la lista||
| 2) Seleccionar la fecha de inicio y terminación de viaje|Validar que la fecha inicial no sea menor al día actual |
| 3) Permitir la opción de guardar|La fecha de terminación no puede ser menor o igual a la fecha inicial|

## Excepción.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Seleccionar un país de la lista||
| 2) Seleccionar la fecha de inicio y terminación de viaje|Validar que la fecha inicial no sea menor al día actual |
| 3) Permitir la opción de guardar|La fecha de terminación no puede ser menor o igual a la fecha inicial|