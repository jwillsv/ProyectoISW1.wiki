## Primer caso de uso (Requerimiento 2).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Almacenar los integrantes y el peso del equipaje de cada uno para el viaje propuesto|
|Descripción|Persistir la cantidad de integrantes que llevaran equipaje (Denotado por el nombre del integrante)|
|Datos de entrada|Nombre del Integrante, peso total del equipaje|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ002|
|Precondicion/es|Las casillas de peso y equipaje deben estar vacias|
|PostConiciones/es|Mostrar los nombres y los pesos de equipaje de los integrantes del viaje (Despues de registrar integrante)|
|Mocup| Muestra el nombre del integrante a digitar y el peso total del equipaje ![req2](https://user-images.githubusercontent.com/79289703/116185563-7a090600-a6e7-11eb-8bf7-6f1f99603943.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Colocar el nombre del integrante|Validar que sea un nombre|
| 2) Colocar el peso total del equipaje del integrante |Validar que sea un valor flotante|
|3) Terminar proceso de añadir integrantes|Determinar si el equipaje no excede el peso máximo (23 kg); Si es así, debe agregarse dentro del valor total del equipaje  $120000 adicionales|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios| |
| 2) El peso es puede ser una cadena|Aparecer mensaje de error|
| 3) El nombre del integrante es un numero |Volver a la opción de llenar datos|