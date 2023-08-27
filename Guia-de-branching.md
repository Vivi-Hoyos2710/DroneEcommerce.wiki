# Branching model
Se refiere a como se deben crear las distintas ramas en git/github cuando se desarrolla para seguir un estándar común.

Como beneficios tiene:
* Tener una mejor estructura
* Colaborar más eficientemente
* Aislar los cambios
* Controlar las versiones
* Detectar y corregir errores más rápido y fácil
* Revertir cambios
* Tener historial

Entre muchos otros...

## Ramas principales
Las ramas principales son
* Master: Rama donde se aloja el codigo listo para una entrega produccion. NO se le puede hacer commit directo, solo merge desde DEVELOP
* Develop: Rama donde se mergean todas las contribuciones para ser revisar que la funcionalidad sea correcta y donde se resuelve cualquier problema.

## Ramas de funcionalidad
* Feature: 
* * Rama donde se implementa una funcionalidad especifica
* * Esta se crea desde develop, normalmente se hace
* * * `git checkout develop` para cambiar a develop
* * * `git pull origin develop` para sincronizar los ultimos cambios
* * * `git checkout -b <NUEVA RAMA>` para crear y cambiar a la nueva rama
* * Se llama como `feature/<TITULO-TICKET> - <CORTA DESCRIPCION>` por ejemplo para un ticket llamado `F3: Implementar la ruta Admin` creariamos una branch `feature/F3-ruta-admin`

### Cuando se implementa la funcionalidad
Una vez realizados todos los cambios no commiteamos directamente a `develop`, si no que lo hacemos a la rama que creamos nosotros anteriormente.

Una vez ahi realizamos un PULL REQUEST (PR) a la rama `develop` para poder detectar conflictos de mergeo. 

Si no se detecta ningun conflicto no mergeamos nosotros, si no que elegimos un reviewer para que lea nuestros cambios y le de un visto bueno. Esta persona si le da merge a develop.

# Merge a master
Solamente la persona encargada del proyecto puede hacer merge a `master`, ya que esta es una rama protegida y se debe asegurar la funcionalidad de la aplicacion antes de unir los cambios.

El PR y aprobacion del mismo lo hace esta persona

![Branching model ejemplo](https://github.com/Vivi-Hoyos2710/DroneEcommerce/assets/65835577/4199a8e9-f319-4bcb-9c7a-f67794a1b736)

Imagen tomada de: 
Krusche, S., Berisha, M., & Bruegge, B. (2016, May 14). Teaching code review management using branch based workflows. Proceedings of the 38th International Conference on Software Engineering Companion. https://doi.org/10.1145/2889160.2889191
