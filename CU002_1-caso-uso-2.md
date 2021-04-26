## Primer caso de uso (Requerimiento 2).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar los integrantes y el peso del equipaje de cada uno del viaje propuesto|
|Descripción|Mostrar dentro de una pantalla, los integrantes que llevaran equipaje (Denotado por el nombre del integrante)|
|Datos de entrada|Nombre del inquilino, peso total del equipaje|
|Datos de salida|Nombre del inquilino, peso total del equipaje|
|Actor|Usuario|
|Requerimiento Base|RQ002|
|Precondicion/es|Mostrar la lista vacia de integrantes que llevaran un equipaje|
|PostConiciones/es|Mostrar los nombres y los pesos de equipaje de los integrantes del viaje|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del integrante|Validar que sea un nombre|
| 2) Colocar el peso total del integrante |Validar que sea un valor flotante|
||Determinar si el equipaje no excede el peso máximo (23 kg)|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|