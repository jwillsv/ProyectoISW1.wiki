## Primer caso de uso (Requerimiento 4).
|Campo|Información|
|---------|----------------------------------------------------|
|Autor|Jason Stephen Wills Vargas|
|Nombre|Asignar los gastos reales para comparar con los propuetos antes del viaje|
|Descripción|Persistir la información de los gastos reales del viaje, permitiendo comparar con los gastos propuestos en el plan de viajes. Debe guardarse la información comparada en un archivo de texto |
|Datos de entrada|Valor real de los pasajes, valor real del hospedaje, valor real de los lugar (Lista), valor real del recuerdos (Lista)|
|Datos de salida|Valor real de los pasajes, valor real del hospedaje, valor real de los lugar (Lista), valor real del recuerdos (Lista), Comparativa del gasto de los pasajes, comparativa del gasto del hospedaje, comparativa del gasto de los lugares, comparativa del gasto de los recuerdos (Guardados en un archivo.txt) |
|Actor|Usuario|
|Requerimiento Base|RQ004|
|Precondicion/es|Mostrar las casillas de los pasajes y hospedaje vacios, los nombres de los lugares, recuerdos e integrantes de los equipajes respectivos; Deben aparecer dentro de las tablas; con las casillas de los gastos vacios|
|PostConiciones/es|Guardar la información dentro de un archivo de texto|
|Mocup|Muestra las casillas y las tablas con los nombres de las actividades, recuerdos e integrantes de equipaje (Muy similar cuando agregaba los gastos al hacer el plan de viajes) ![COR64](https://user-images.githubusercontent.com/79289703/118186602-8ab5bd80-b403-11eb-85b7-f71cf45381a9.PNG) El otro Mockup muestra una ventana emergente para asignar los gastos reales (Caso para los lugares, recuerdos y equipaje) ![N2](https://user-images.githubusercontent.com/79289703/118187347-6d352380-b404-11eb-86a9-85b6190d0a25.PNG) |

## Flujo.
|Actor|Sistema|
|---------|---------------------------------|
|1) Asignar los costos de los pasajes, hospedaje, equipaje (Por cada integrante), lugares y recuerdos|Los costos deben reconocerse como enteros|
|2) Terminar el proceso de comparaciones de gastos del plan propuestos|Validar que todas las casillas deben estar llenos|
||Guardar la información: Gastos del hospedaje y pasaje, gastos de los pesos del equipaje (Por integrante) y los nombres y gastos de los lugares y recuerdos del país |


## Excepción.
|Paso|Solución|
|---------|---------------------------------|
| 1) Los datos estan vacios|Aparecer mensaje de error y permitir el seguimiento de llenar datos |
| 2) El valor del hospedaje no es un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos |
| 3) el valor de los pasajes no es un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
| 4) El monto de los los lugares, recuerdos e equipaje no son un entero|Aparecer mensaje de error y permitir el seguimiento de llenar datos|
