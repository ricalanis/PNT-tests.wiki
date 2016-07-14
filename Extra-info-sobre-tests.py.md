# Sobre el llenado del log:

Este paso escribe en un log de los resultados de la prueba realizada
(Idealmente un google spreadsheets publico) De la forma:

fecha_prueba, codigo_sujeto_o_prueba_realizada , exito

Para las pruebas binarias:
- Si la prueba falla, exito = 0
- Si la prueba es exitosa, exito = 1 

Para el levantamiento de una solicitud:
exito se llena:

- Si se queda la prueba en el llenado de la solicitud, exito = 0
- Si se queda la prueba el proceso de búsqueda, exito = 1,
- Si se encuentra el registro del folio en el sistema al final, exito = 2

Vale la pena recordar que el flujo minimo para realizar una solicitud es el siguiente:
- Llenar los apellidos (Comunidad y comunidad respectivamente)
- Encontrar la lista de Estados
- Elegir un estado
- Encontrar la lista de sujetos obligados
- Elegir un sujeto obligado
- Marcar Checkbox de reconocer que se entregan datos 
- Mandar solicitud
- Aceptar el dialogo que entrega, si no se recibe: marcar como 0 el éxito. 
- Ir al buscador de propias solicitudes
- ingresar folio en el formulario
- iterar en los sistemas de información hasta encontrar folio: Si no se encuentra, marcar como 1 el éxito; Si sí, marcar como 2.