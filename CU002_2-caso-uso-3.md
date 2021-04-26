## Primer caso de uso (Requerimiento 2).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Mostrar integrantes que llevaran equipaje|
|Descripción|Mostrar dentro de una pantalla, los integrantes que llevaran equipaje, incluyendo el peso de este|
|Datos de entrada|Nombre del inquilino, peso total del equipaje|
|Datos de salida|Nombre del inquilino, peso total del equipaje|
|Actor|Usuario|
|Requerimiento Base|RQ002|
|Precondicion/es|Mostrar la lista vacia de integrantes que llevaran un equipaje|
|PostConiciones/es|Mostrar los nombres y el peso total del equipaje dentro de la lista|
|Mocup|![pais-recoleccion y fechas](https://user-images.githubusercontent.com/79289703/115793066-18683500-a391-11eb-9d48-063cf67ea14a.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Ver los integrantes con el peso total|Validar que sea un nombre|
||Validar que sea un valor flotante|
||Determinar si el equipaje no excede el peso máximo (23 kg)|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|