## Nuevas funcionalidades.

* Login de usuario.
* Selección de personaje.
* Tutorial.
* Limitaciones de invitado.
* Nuevo nivel (Easy - 3).

***

## Casos de uso.

![Caso de uso individual](https://i.ibb.co/bsGYkC9/Casos-de-uso-individual-sprint-2.png)

***

**Login de usuario:** El usuario podrá logearse con su usuario y contraseña para acceder con el permiso fullAcces de la pagina, con los que podrá elegir entre mas personas, y jugar mas dificultades. 
En el local storage se guarda un token que se obtiene de la bd y permite que el usuario navege libremente por 24 hs hasta que se revoque el token.

**Selección de personaje:** Se podrá elegir entre cuatro personajes distintos para que se desplace por el tablero.

**Tutorial:** EL usuario podrá acceder al tutorial donde podra adquirir informacion de los controles del juego y del los elementos del tablero.

**Nuevo nivel:** Nuevo nivel diseñado de dificultad fácil, con mas de un camino y dos elementos agregados; una llave y una puerta. Si el usuario intenta pasar por la puerta sin haber agarrado la key pierde.

**Limitaciones de invitado:** Si el usuario no esta logeado, tendrá limitaciones como las dificultades (solo easy) y un único personaje para elegir.
