## Segundo caso de uso (Requerimiento 7).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Creación del usuario|
|Descripción|Sección que permite la creación de nuevos usuarios para acceder a la aplicación del plan de viajes|
|Datos de entrada|Nombre del usuario, contraseña del usuario, Verificación de la contraseña|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ007|
|Precondicion/es|Las casillas del nombre y la contraseña y la verificación de este estan vacias|
|PostConiciones/es|Debe generarse el usuario para poder entrar a la aplicación|
|Mocup|Muestra la pantalla de creación de usuario (Nombre y contraseña con su verificación de este último)![req72](https://user-images.githubusercontent.com/79289703/116187613-75dee780-a6eb-11eb-93a8-d1b9bb44f240.PNG)|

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