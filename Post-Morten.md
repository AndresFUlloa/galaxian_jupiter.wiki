# Análisis de Arquitectura de Software y Post Mortem del Proyecto de Juego en Pygame usando Python

---

## Resumen

El proyecto de desarrollo de un juego en Pygame se llevó a cabo siguiendo un proceso iterativo basado en el repositorio de GitHub, donde se trabajó en la rama "develop" y se crearon ramas individuales para cada tarea específica. Durante la primera semana, se completaron tareas como la implementación de la pausa en el juego y el movimiento del fondo de las estrellas.

**Evolución del Proceso por Semana:**
- **Semana 1**: Se realizó el setup del proyecto y se avanzó en la implementación de:
  - Pausa en el juego  
  - Movimiento del fondo de las estrellas.


## Análisis Arquitectónico

El análisis arquitectónico del juego se centró en la adopción del patrón Entity-Component-System (ECS) para impulsar el diseño orientado a datos. Esto se refleja en la estructura del proyecto, donde se encuentra un paquete ECS que contiene componentes y sistemas. Cada sistema se implementa en un archivo independiente, lo que favorece el principio de responsabilidad única y simplifica el mantenimiento del código.

Además, se creó un paquete de componentes que contiene archivos individuales para cada componente de ECS, junto con un subpaquete de etiquetas que ayuda a identificar entidades específicas.

Para las escenas del juego, se optó por utilizar la programación orientada a objetos y heredar de una clase `Scene`. Aunque este enfoque puede distanciarse ligeramente del diseño orientado a datos, se consideró que proporciona una mayor organización y comprensión del funcionamiento de las escenas.

**Diagrama de Componentes:**

![Component Diagram](https://raw.githubusercontent.com/AndresFUlloa/galaxian_jupiter/develop/files/component_diagram_1.png)
![Component Diagram](https://raw.githubusercontent.com/AndresFUlloa/galaxian_jupiter/develop/files/component_diagram_2.png)


**Diagrama UML de Clases para Escenas:**

![Class Diagram](https://raw.githubusercontent.com/AndresFUlloa/galaxian_jupiter/develop/files/class_diagram.png)

## Patrones Usados

Se emplearon varios patrones de diseño en el proyecto:

- **Entity-Component-System (ECS):** Se utilizó este patrón para organizar los componentes y sistemas del juego, lo que permitió una mayor flexibilidad y modularidad en el desarrollo.

- **Service Locator:** Se implementó este patrón para gestionar la carga de recursos como fuentes, imágenes y sonidos de manera eficiente, centralizando su acceso y facilitando su reutilización.

- **Input Command:** Este patrón se empleó para manejar las interacciones del jugador, desacoplando la lógica del juego de la interfaz física utilizada (en este caso, el teclado).

## Reflexión

**¿Qué salió bien?**
- Se logró una gran coordinación entre el equipo y una excelente segregación de tareas, lo que permitió un progreso eficiente en el desarrollo del proyecto.  dividimos las entregas en ramas independientes que se iban agregando a develop despues de una revisión de cada miembro del equipo.
  
**¿Qué salió mal?**
- Tuvimos problemas con la alineación de las balas del player, ya que se movian con el jugador, finalmente lo arreglamos, tambien fue un reto modificar los estados del juego para crear un componente y sistema que los gestionara.  También tuvimos problemas con el rebote de los enemigos y el stop motion, finalmente Integramos los 2 sistemas en uno.

**¿Qué se puede cambiar en el futuro?**
- si bien tuvimos reuniones de alineación, en algunas oportunidades dejamos vacios en la forma como debiamos resolver ciertas cosas, como fue el caso del PAUSE, ya que finalmente lo incluimos en un componente de estados, esto lo debimos planear desde el inicio, la arquitectura fue cambiando durante el desarrollo del juego. Adicionalmente, nos hubiera gustado ajustar las balas de los enemigos para que fueran mas rapidas en la medida que se avanzan en los niveles, volviendo el juego mas retador.

---

Este documento proporciona un análisis detallado de la arquitectura de software y un post mortem del proyecto de juego en Pygame. La implementación de patrones de diseño y la reflexión sobre el proceso de desarrollo ofrecen información valiosa para futuros proyectos.
