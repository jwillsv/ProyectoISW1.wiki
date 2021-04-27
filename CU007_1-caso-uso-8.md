## Primer caso de uso (Requerimiento 7).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Login del usuario|
|Descripción|Entrar a la plataforma del plan de viajes mediante el nombre y contraseña|
|Datos de entrada|Nombre del usuario, contraseña del usuario|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ007|
|Precondicion/es|Las casillas del nombre y la contraseña estan vacias|
|PostConiciones/es|Ninguno|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar el nombre de usuario|Validar que sea un nombre|
|2) Asignar la contraseña del usuario|Validar que sea una cadena|
||Validar que todos los campos esten llenos|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|