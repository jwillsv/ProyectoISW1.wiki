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
|Digitar el código de identificación (ID)|Validar que el ID sea un entero|
||Buscar el ID dentro de los registros generados|
||Generar la lista de los planes creados|

## Excepción.
|Paso|Solución|
|---------|---------------------------------|
|1) El ID de consulta esta vacio||
|1) El ID no es un entero|Aparecer mensaje: El registro no existe|
