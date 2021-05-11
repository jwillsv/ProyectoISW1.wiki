## Primer caso de uso (Requerimiento 6).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Permitir Limpiar el archivo de texto para ingresar nuevos datos y modificar un plan|
|Descripción|Tener la opción de limpiar el archivo de texto de plan de viajes para volver a ingresar los gastos propuestos. Por otro lado permite la modificación del plan de viajes|
|Datos de entrada|Ninguno|
|Datos de salida|Ninguno|
|Actor|Usuario|
|Requerimiento Base|RQ006|
|Precondicion/es|Mostrar el listado de los planes de viajes creados, Teniendo la opción de limpiar el archivo de texto y la opción de modificar viajes|
|PostConiciones/es|Aplicar el efecto correspondiente de acuerdo a las acciones permitidas (Modificar: Cambiar datos, Limpiar: Borrar datos)|
|Mocup|Muestra la tabla con los respectivos planes de viajes, permitiendo modificar, y hacer la comparación (Gastos reales)![CO6](https://user-images.githubusercontent.com/79289703/117894588-451db700-b282-11eb-9b30-dca5ff414923.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
| 1) Limpiar los gastos propuestos||
| 2) Modificar un plan seleccionado||
| 3) Permite salir de la plataforma de los planes de viajes|Genera los planes que han sido creados por el usuario |
