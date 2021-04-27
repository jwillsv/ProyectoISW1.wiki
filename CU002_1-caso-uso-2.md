## Primer caso de uso (Requerimiento 2).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar los integrantes y el peso del equipaje de cada uno del viaje propuesto|
|Descripción|Persistir la cantidad deintegrantes que llevaran equipaje (Denotado por el nombre del integrante)|
|Datos de entrada|Nombre del Integrante, peso total del equipaje|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ002|
|Precondicion/es|Mostrar la lista vacia de integrantes que llevaran un equipaje|
|PostConiciones/es|Mostrar los nombres y los pesos de equipaje de los integrantes del viaje|
|Mocup| Indica los nombres de los integrantes con el peso del equipaje respectivo ![req22](https://user-images.githubusercontent.com/79289703/116185203-c273f400-a6e6-11eb-95f4-5208e76973ab.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del integrante|Validar que sea un nombre|
| 2) Colocar el peso total del integrante |Validar que sea un valor flotante|
||Determinar si el equipaje no excede el peso máximo (23 kg); Si es así, debe agregarse dentro del valor total del equipaje  $120000|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|