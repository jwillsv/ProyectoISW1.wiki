## Segundo caso de uso (Requerimiento 7).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Creación del usuario|
|Descripción|Sección que permite la creación de nuevos usuarios para acceder a la aplicación del plan de viajes|
|Datos de entrada|Nombre del usuario, contraseña del usuario|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ007|
|Precondicion/es|Las casillas del nombre y la contraseña y la verificación de este estan vacias|
|PostConiciones/es|Debe generarse el usuario para poder entrar a la aplicación|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar el nombre de usuario|Validar que sea un nombre|
|2) Asignar la contraseña del usuario|Validar que sea una cadena|
||Validar que la contraseña coincida con la verificación|
||Validar que todos los campos esten llenos|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|