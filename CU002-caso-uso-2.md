## Primer caso de uso (Requerimiento 2).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar los integrantes y el peso del equipaje de cada uno para el viaje propuesto|
|Descripción|Añadir los integrantes que van a ir al viaje, determinando el peso total del equipaje que aportarán|
|Datos de entrada|Nombre del Integrante, peso total del equipaje|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ002|
|Precondicion/es|En la tabla de los integrantes y pesos de equipaje (Por cada integrante un equipaje) esten vacios, las casillas que permiten añadir  los nombres de los integrantes y los pesos totales de los equipajes (Por cada integrante un equipaje) deben estar vacias.   |
|PostConiciones/es|Actualizar la tabla y vaciar las casillas de almacenado de información (Peso equipaje e integrante)|
|Mocup| Muestra el nombre del integrante a digitar y el peso total del equipaje![C021](https://user-images.githubusercontent.com/79289703/118176963-b337ba80-b3f7-11eb-9f22-b064a79b1e6e.PNG) Otro Mockup es la ventana que aparece al pulsar el boton "añadir" para almacenar la información dentro de la tabla (Nombre integrante y peso del equipaje) ![N21](https://user-images.githubusercontent.com/79289703/118177881-e890d800-b3f8-11eb-8eb6-fe393257611b.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del integrante|Validar que sea un nombre|
| 2) Colocar el peso total del equipaje del integrante |Validar que sea un valor flotante|
||Mostrar los datos de la tabla (Los que hayan sido alamcenados)|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios|Aparece mensaje de error; Llenar todos las casillas|
| 2) El peso del equipaje no es número de punto flotante|Aparecer mensaje de error; volver a digitar peso del equipaje |
| 3) El nombre del integrante no es un nombre (Posee carácteres especiales, numeros y empeiza con espacio vacio) |Aparecer mensaje de error; volver a digitar el nombre|