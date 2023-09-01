# Reglas de programación

***
## Global
* Siempre se debe especificar en cada uno de los métodos tipos de retorno y tipo del parámetro a usar.
* Nunca dejar código basura, es decir importar algo que no se use, o hacer llamados a métodos que no aporten al código.
## Controladores
* No se debe definir código reutilizable en ningún método de los contoladores (ej. Validaciones de formularios).
* Si se va a especificar un tipo de retorno que implique el uso de alguna clase, usar 'use', no poner el path completo del mismo en el retorno.
* Al retornar un objeto tipo 'View' no pasar cada uno de los parámetros a enviar de forma individual, utilizar un arreglo en el cual se introduzca en cada una de sus posiciones la información correspondiente para ser mostrada.
* Si hay posibilidad de errores (ej. id que no se encuentra/no existe) hacer el correspondiente manejo de errores mediante 'try catch', mostrando mensajes de error con datos en sesion ya sea en la misma página o redireccionando a otra según sea el caso. Es decir,no crear nuevas vistas solo para mostrar estos mensajes.
* De ser necesario, para no realizar miúltiples consultas en los controladores se debe obtener TODA la información requerida a visualizar, es decir, **eager loading.**
## Modelos
* Documentar de forma detallada los atributos que se tienen con relación a la base de datos para mayor entendimiento, especificar tipo (int, string, boolean, etc) e información sobre lo que significa ese atributo dentro del contexto de la clase.
* Si no se usa el Factory, ni fakers ni seeds NO incluirlo dentro del modelo.
## Vistas
* Todas las vistas deben realizarse con los templates de blade.
* Todas las vistas deben extender de los archivos de la carpeta layouts sea el caso, tanto el layout para el usuario/cliente como el layout para las vistas del administrador.
* NO realizar consultas en la vista para evitar **lazy loading.**
* Nunca abrir y cerrar PHP dentro de las vistas. Es decir, JAMÁS usar la etiqueta @php() de blade.
## Rutas
* Toda ruta debe estar asociada a un controlador. No crear la lógica del manejo dentro del archivo de rutas.
* Agrupar las rutas asociadas a un mismo controlador con route controller group. Por ejemplo:
```php
Route::controller('App\Http\Controllers\CartController')->group(function () {
    Route::get('/cart', 'index')->name("cart.index");
    Route::get('/cart/add/{id}', 'add')->name("cart.add");
    Route::get('/cart/removeAll/', 'removeAll')->name("cart.removeAll");
});
```
Más info: [Documentación oficial laravel: Group Controllers](https://laravel.com/docs/10.x/routing#route-group-controllers)

 
