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
|Mocup|Muestra los integrantes y los pesos totales de los equipajes de cada uno ![req22](https://user-images.githubusercontent.com/79289703/116185872-16cba380-a6e8-11eb-88ed-8087891059f3.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Ver los integrantes con el peso total|Validar que sea un nombre|
||Validar que sea un valor flotante|
||Determinar si el equipaje no excede el peso máximo (23 kg)|