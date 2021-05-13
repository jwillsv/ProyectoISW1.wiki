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
|PostConiciones/es|Entrar a la plataforma de la aplicación|
|Mocup|Muestra el login para entrar a la aplicación (Desde el nombre y usuario)![req71](https://user-images.githubusercontent.com/79289703/116187153-9c505300-a6ea-11eb-911a-3bced05436b9.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar el nombre de usuario|Validar que sea un nombre|
|2) Asignar la contraseña del usuario|Validar que sea una cadena|
|3) Permite la opción de crear usuario si no esta registrado dentro del sistema|Validar que todos los campos esten llenos|
|4) Validar los datos para entrar la plataforma |Buscar que el usuario exista dentro de la aplicación|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios| Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 2) El usuario es un número, carácter especial o comienza con una cadena vacia|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 3) La información no se encuentra|Aparecer mensaje de error y permitir el seguimiento de llenar datos|