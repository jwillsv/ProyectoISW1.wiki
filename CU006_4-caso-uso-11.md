## Cuarto caso de uso (Requerimiento 6).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Consultar los planes|
|Descripción|Permitir la opción de consultar un registro específico a modificar para simpliflicar el proceso de búsqueda |
|Datos de entrada|identificación|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ006|
|Precondicion/es|Mostrar el listado de los planes de viajes creados, Teniendo la opción de modificar, limpiar el plan de viajes|
|PostConiciones/es|Aparecera el registro buscado|
|Mocup|Muestra  ![C064](https://user-images.githubusercontent.com/79289703/118076452-cd31b880-b377-11eb-860a-6ae514c22f2e.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
||Generar la lista de los planes creados|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
|1) El ID de consulta esta vacio|Aparecer mensaje, no se encontro registro |
|1) El ID es una cadena|Aparecer mensaje |
