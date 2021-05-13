## Segundo caso de uso (Requerimiento 3).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Asignar un monto de reserva para posibles emergencias dentro del viaje|
|Descripción|Ingresar un monto de emergencias para el viaje, permitiendo obtener un ingreso adicional en caso de que el usuario no le alcance el dinero para lo que va a comprar o gastar|
|Datos de entrada|Monto de emergencia|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ003|
|Precondicion/es|La casilla del monto de emergencia queda vacio|
|PostConiciones/es|Guardar la información dentro de un archivo de texto|
|Mocup|Muestra las casillas y las tablas para nombrar las actividades, recuerdos, y los gastos en general del viaje![CO32](https://user-images.githubusercontent.com/79289703/118065871-55f22980-b363-11eb-8943-d42eebc17ca8.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Digitar el monto correspondiente ||
## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) El monto es una cadena|Aparecer mensaje de error y permitir el seguimiento de llenado de datos|