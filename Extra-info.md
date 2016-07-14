# Sobre el llenado del log:

Este paso escribe en un log de los resultados de la prueba realizada
(Idealmente un google spreadsheets publico) De la forma:

fecha_prueba, sujeto_o_prueba_realizada , exito

Para las pruebas binarias:
- Si la prueba falla, exito = 0
- Si la prueba es exitosa, exito = 1 

Para el levantamiento de una solicitud:
exito se llena:

- Si se queda la prueba en el llenado de la solicitud, exito = 0
- Si se queda la prueba el proceso de búsqueda, exito = 1,
- Si se encuentra el registro del folio en el sistema al final, exito = 2

Vale la pena recordar que el flujo que usaremos para llenar el formulario es:
- Llenar los apellidos (Comunidad y comunidad respectivamente)
- Encontrar la lista de sujetos obligados
- 