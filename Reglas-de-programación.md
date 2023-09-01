# Reglas de programación

***
## Global
* Siempre se debe especificar en cada uno de los métodos tipos de retorno y tipo del parámetro a usar.
## Controladores
* No se debe usar código reutilizable en ningún método de los contoladores (ej. Validaciones de formularios).
* Si se va a especificar un tipo de retorno que implique el uso de alguna clase, usar 'use', no poner el path del mismo en el retorno.
* Al retornar un objeto tipo 'View' no pasar cada uno de los parámetros a enviar de forma individual, utilizar un arreglo en el cual se inroduzca en cada una de sus posiciones la informació correspondiente.
* Si hay posibilidad de errores (ej. id que no se encuentra/no existe) hacer el correspondiente manejo de errores mediante 'try catch', mostrando mensajes de error con datos en sesion ya sea en la misma página o redireccionando a otra según sea el caso. Es decir,no crear nuevas vistas solo para mostrar estos mensajes.

 
