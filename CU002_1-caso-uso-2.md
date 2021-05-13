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
|Mocup| Muestra el nombre del integrante a digitar y el peso total del equipaje ![image](https://user-images.githubusercontent.com/79289703/118065405-884f5700-b362-11eb-8585-53ea025ba6d5.png)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del integrante|Validar que sea un nombre|
| 2) Colocar el peso total del equipaje del integrante |Validar que sea un valor flotante|
||Mostrar los datos de la tabla (Los que hayan sido alamcenados)|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios| |
| 2) El peso es una cadena|Aparecer mensaje de error y permite |
| 3) El nombre del integrante es un número |Aparecer mensaje de error y permitir el seguimiento de llenar datos|