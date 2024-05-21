# Postmortem Roberto Amin
### Descripción de lo que trabaje:
1. Wiki del proyecto
2. Dibujo y movimiento del fondo de estrellas
3. Disparo de la bala del jugador con la letra Z, controlando que exista una unica bala en la pantalla a la vez.
4. Texto READY y sonido de introducción al comenzar el primer nivel
5. Distribución del juego en web a traves de itch.io
6. Readme
### Que salio bien y que salio mal?
1. tuve problemas con el disparo de la bala del player buscando que esta se recargara cada vez que disparaba, es decir, desaparecerla mientras se disparo y aparecerla cuando no, dando la sensación de que la nave habia cargado dicha bala.
2. tuvimos que re-organizar el codigo para crear diferentes estados de una manera portable: Ready, Play, Pause, Game_Over entre otros...
### Resumen de lo aprendido:
1. Aprendi la aplicacion de ECS y como mezclar POO con ECS
2. Como convertir un video juego en una aplicacion modular en la que multiples desarrolladores aportan individualmente cada parte del codigo
3. Como intervenir el playLook y Feel, a veces lo dejamos de lado, pero un sonido que falte cambia completamente la experiencia, igualmente en el manejo de textos, imagenes y otros
4. Manejo de escenas y estados durante el juego es vital, nos da flexibilidad, transportabilidad, pero ademas contexto a los jugadores, es como construir una historia paso a paso.

# Postmortem Andres Ulloa
### Descripción de lo que trabaje:
1. Repositorio GitHub
2. Implementacion de arquitectura ECS y creacion de escenas
3. Movimiento de player con las flechas izq y der
4. Escenas juego
5. Creación y movimiento de los enemigos durante el juego
### Que salio bien y que salio mal?
1. 
2.
### Resumen de lo aprendido:
1. 
2.
3.


# Postmortem Jesus Diaz
### Descripción de lo que trabaje:
1. La posibilidad de pausar el juego con un botón de teclado de pausa y un texto que parpadee que diga PAUSED.
2. Despliegue del texto de puntaje en la parte superior con su texto 1-UP
3. Un mensaje de GAME OVER y reinicio del juego cuando el personaje muera por una bala
4. Documento de descripción de arquitectura y post-mortem grupal.
5. Readme
### Que salio bien y que salio mal?
1. En términos generales creo que logramos un game feeling aceptable; sin embargo, personalmente me di cuenta de que es algo complicado de lograr debido a tantas variables a tener en cuenta y como llegar a esa experiencia gratificando en conjunto con las mecánicas del juego, sonidos y desafíos que brinde es una tarea difícil 
2.
### Resumen de lo aprendido:
1. El desacoplamiento que puede brindar ECS es muy interesante y útil como patrón de arquitectura de software
2. La composición que se ve altamente favorecida por ECS me resulto en un código mucho más limpio y fácil de estructurar
3. El diseño orientado a datos me permitió dar punto un punto diferente a los problemas y sobre todo el paradigma que implica desarrollar un juego me permitió desarrollar nuevas capacidades de abstracción y entendimiento de los problemas


# Postmortem Jorge Pardo
### Descripción de lo que trabaje:
1. Disparo de balas por parte de los enemigos ocasionalmente en su movimiento básico.
2. Colisión de balas enemigas con el jugador y balas del jugador con los enemigos.
3. Sonidos implementados y animación de imágenes
4. Escena Menu
### Que salio bien y que salio mal?
1. 
2.
### Resumen de lo aprendido:
1. 
2.
3.