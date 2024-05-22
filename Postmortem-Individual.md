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
### Que salio bien?
1. Las funcionalidades clave, como el movimiento del jugador y de los enemigos, se implementaron de acuerdo al cronograma.
2. El sistema de stop motion, donde los enemigos se detenían por ciertos periodos de tiempo, fue desarrollado con éxito, añadiendo una capa adicional de estrategia al juego.
3. La implementación de sistemas de estados para gestionar animaciones y transiciones del juego fue efectiva y mejoró la organización y el flujo del juego.
4. A pesar de los desafíos técnicos, la jugabilidad se sintió fluida, lo que fue una grata sorpresa y reflejó un buen rendimiento general del juego.
### Que salió mal?
1. Los enemigos se quedaban bloqueados debido a conflictos entre el sistema de stop motion y el sistema de rebote.
2. Se encontraron problemas con los comandos cuando había cambios de estado y el jugador mantenía presionadas las teclas de movimiento, lo que causaba inconsistencias en el control del personaje.
### Soluciones implementadas
1. Unificación de Sistemas de Movimiento:
Para resolver los problemas de bloqueo de los enemigos, se unificaron el sistema de stop motion y el sistema de rebote, permitiendo un movimiento más coordinado.
2. Nuevo Sistema de Control de Movimiento y Comandos:
Se implementó un sistema separado para controlar el movimiento y otro para gestionar los comandos, mejorando la consistencia y la respuesta del control del jugador.
### Resumen de lo aprendido:
1. Valor del Patrón ECS:
El patrón ECS es extremadamente útil para mejorar el rendimiento y la organización del código en juegos.
2.Importancia de la Sensación del Juego:
Crear la sensación deseada del juego es un desafío complejo que requiere atención a muchos detalles pequeños.
3. Utilidad de los Sistemas de Estados:
Los sistemas de estados son valiosos para gestionar diferentes fases y animaciones del juego, y deberían ser considerados desde el inicio del proyecto.
### Oportunidades de mejora
1. Mayor Uso de Sistemas de Estados:
En futuros proyectos, aprovechar más los sistemas de estados desde el principio para una mejor gestión del flujo del juego.
2. Mejora en el Hitbox:
Implementar hitboxes más precisos en lugar de usar un cuadrado simplificado, para una mejor experiencia del usuario y precisión en las colisiones.


# Postmortem Jesus Diaz
### Descripción de lo que trabaje:
1. La posibilidad de pausar el juego con un botón de teclado de pausa y un texto que parpadee que diga PAUSED.
2. Despliegue del texto de puntaje en la parte superior con su texto 1-UP
3. Un mensaje de GAME OVER y reinicio del juego cuando el personaje muera por una bala
4. Documento de descripción de arquitectura y post-mortem grupal.
5. Readme
### Que salio bien y que salio mal?
1. En términos generales creo que logramos un game feeling aceptable; sin embargo, personalmente me di cuenta de que es algo complicado de lograr debido a tantas variables a tener en cuenta y como llegar a esa experiencia gratificando en conjunto con las mecánicas del juego, sonidos y desafíos que brinde es una tarea difícil 
### Resumen de lo aprendido:
1. El desacoplamiento que puede brindar ECS es muy interesante y útil como patrón de arquitectura de software
2. La composición que se ve altamente favorecida por ECS me resulto en un código mucho más limpio y fácil de estructurar
3. El diseño orientado a datos me permitió dar punto un punto diferente a los problemas y sobre todo el paradigma que implica desarrollar un juego me permitió desarrollar nuevas capacidades de abstracción y entendimiento de los problemas


# Postmortem Jorge Pardo
### Descripción de lo que trabaje:
1. Disparo de balas por parte de los enemigos ocasionalmente en su movimiento básico.
2. Colisión de balas enemigas con el jugador y balas del jugador con los enemigos.
3. Sonidos implementados y animación de imágenes
4. Escena Menú
### Que salió bien?
1. Organización de Tareas y responsabilidades ,ya que desde el principio hubo un ambiente de colaboración y de organización
2. con respecto a las actividades desarrolladas  , en la escena del menú el movimiento del es similar al original y el usuario puede cancelar el mismo para comenzar a jugar.
3. aunque se tuvieron algunos problemas con la animación de las explosiones por parte de las colisiones de las balas del enemigo con el player se logro ajustar la posición de la visualización de la explosión
4.direccion de las balas del enemigo hacia el player , ya que estas no solo se mueven de forma lineal , sino que tienen en cuenta la posición del player para brindar un mejor desafío al mismo. 
### Ajustes
1. a termino personal hay mucho que mejorar , teniendo en cuenta que es un juego clásico , por ejemplo mas trayectorias para los enemigos , dependiendo el nivel del jugador así mismo el juego reaccione , que hayan jefes inesperados , y posibilidad también de "Powers ups" para el jugador.
2. inclusión de una historia con escenas variadas. por ejemplo con diálogos o animaciones simples.
### Resumen de lo aprendido:
1. Conocer y aplicar el nuevo paradigma de ECS ya que personalmente es una nueva forma de pensar y diseñar sistemas , saliéndonos de la acostumbrada POO
2. Como funciona el sistema básico de un videojuego, aprender la filosofía y que implica la creación de un video juego ya que mas allá del aspecto técnico es una experiencia que debe entretener a sus jugadores.
3. Ser flexibles respecto a la implementación de patrones y paradigmas ya que como aprendimos antes, ECS es un paradigma poderoso , pero que no es necesario forzar el patrón para la construcción de todos los componentes , como por ejemplo en el caso de las escenas se pueden implementar de una manera mas fácil y practica con el paradigma POO.
4. como se pueden adaptar algunos patrones que ya se ven presentes en POO también para ECS , como el de comandos y estados.