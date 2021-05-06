## Primer caso de uso (Requerimiento 4).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Asignar los gastos reales para comparar con los propuetos antes del viaje|
|Descripción|Persistir la información de los gastos reales del viaje, permitiendo comparar con los gastos propuestos en el plan de viajes. Debe guardarse la información comparada en un archivo de texto |
|Datos de entrada|Valor real de los pasajes, valor real del hospedaje, valor real de los lugar (Lista), valor real del recuerdos (Lista)|
|Datos de salida|Comparativa del gasto de los pasajes, comparativa del gasto del hospedaje, comparativa del gasto de los lugares, comparativa del gasto de los recuerdos |
|Actor|Usuario|
|Requerimiento Base|RQ004|
|Precondicion/es|Mostrar las casillas de los pasajes y hospedaje vacios, los nombres de los lugares, recuerdos e integrantes de los equipajes respectivos; Deben aparecer dentro de las tablas; con las casillas de los gastos vacios|
|PostConiciones/es|Guardar la información dentro de un archivo de texto|
|Mocup|Muestra las casillas y las tablas con los nombres de las actividades, recuerdos e integrantes de equipaje (Muy similar cuando agregaba los gastos al hacer el plan de viajes) ![req4](https://user-images.githubusercontent.com/79289703/116186319-ff40ea80-a6e8-11eb-866c-befd5a36861e.PNG)|

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar los costos de los pasajes, hospedaje, equipaje (Por cada integrante), lugares y recuerdos||
||Los costos deben reconocerse como valores punto flotante|
||Todas las casillas deben estar llenas|


## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan llenos| |
| |Aparecer mensaje de error|
| |Volver a la opción de llenar datos|