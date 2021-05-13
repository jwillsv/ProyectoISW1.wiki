## Segundo caso de uso (Requerimiento 7).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Creación del usuario|
|Descripción|Registrar un nuevo usuario dentro del sistema del planificador de viaje, para permitir un acceso al planificador de viajes|
|Datos de entrada|Nombre del usuario, contraseña del usuario, Verificación de la contraseña|
|Datos de salida|Registro de usuario creado|
|Actor|Usuario|
|Requerimiento Base|RQ007|
|Precondicion/es|Las casillas del nombre y la contraseña y la verificación de este estan vacias|
|PostConiciones/es|Debe generarse el usuario para poder entrar a la aplicación|
|Mocup|Muestra la pantalla de creación de usuario donde se muestra el nombre del usuario, contraseña y la verificación de está ![req72](https://user-images.githubusercontent.com/79289703/116187613-75dee780-a6eb-11eb-93a8-d1b9bb44f240.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar el nombre de usuario|Validar que sea un nombre|
|2) Asignar la contraseña del usuario|Validar que sea una cadena|
|3) Validar la creación del usuario|Validar que la contraseña coincida con la verificación|
||Validar que todos los campos esten llenos|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios| Aparecer mensaje de error; Llenar todas las casillas|
| 2) El usuario no es un nombre (Posee números, carácter especial o comienza con una cadena vacia)|Aparecer mensaje de error; volver a digitar el nombre|
| 3) La contraseña no coincide con su verificación|Aparecer mensaje de error; Volver a digitar la contraseña y en la casilla de verificación (Deben ser iguales)|