## Generalidades

La fecha límite de esta entrega es el domingo 12 de febrero 11:59 PM GMT - 5. Siga las instrucciones a continuación para crear los entregables que serán calificados en el proceso de evaluación.

## Objetivo

- Evaluar el conocimiento de los estudiantes para implementar y desplegar una aplicación multicontenedor siguiendo buenas prácticas de desarrollo y calidad de código.

## Prerrequisitos

Para cumplir con las actividades del proyecto es necesario que cuente con ciertas herramientas instaladas en su máquina personal.

* [Postman](https://www.postman.com/)
* [Git](https://git-scm.com/). No olvide configurar su usuario de git para que las entregas estén marcadas con este.
* [Python 3.9](https://www.python.org/). Para ejecución de ejemplos y en el caso decida usar este lenguaje en su proyecto.
* IDE de su elección. Puede definirlo con su equipo de trabajo.
* [JMeter](https://jmeter.apache.org/)
* Docker y Docker compose

## Diseño

Para esta primera entrega, el equipo de desarrollo debe implementar los componentes que corresponden al siguiente diseño.

### Modelo de componentes

La entrega inicial cuenta con cuatro componentes/microservicios/aplicaciones que se relacionan como se presenta en este diagrama de componentes.

![diagramas entrega 1-Diagrama de componentes](https://user-images.githubusercontent.com/4722693/212612109-edbfa570-f5d4-4678-af63-6ee67149af4e.png)

Cada aplicación expone un API REST que se encuentra descrito en la documentación de cada una. La cuál la encuentra relacionada en la siguiente tabla.

| Nombre | Descripción | Documentación |
| :---   | :---- | :---- |
| **Gestión de usuarios** | registro de usuario, verificación de identidad, gestión del perfil. | [link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-curso-202311/wiki/Gesti%C3%B3n-de-usuarios) |
| **Gestión de publicaciones** | creación, consulta y búsqueda de publicaciones.| [link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-curso-202311/wiki/Gesti%C3%B3n-de-usuarios) |
| **Gestión de ofertas** | creación, y ordenamiento de ofertas.| [link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-curso-202311/wiki/Gesti%C3%B3n-de-usuarios) |
| **Gestión de trayectos** | registro y consulta de trayectos.| [link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-curso-202311/wiki/Gesti%C3%B3n-de-usuarios) |

> **Nota**: Aunque estemos construyendo aplicaciones para crear y consultar publicaciones y ofertas. Estas por sí solas no cubren el alcance de los requerimientos funcionales planteados. Para cumplir con esos requerimientos, es necesario orquestar varios microservicios, algo que haremos en la segunda entrega.

### Modelo de despliegue

![diagramas entrega 1-Diagrama de despliegue](https://user-images.githubusercontent.com/4722693/212612246-d53e79b5-ef79-4831-a94c-24ce3fcee237.png)

Nuestro sistema será desplegado por medio de contenedores, cada componente se ejecutará en un contenedor aparte incluyendo las bases de datos.

### Modelo de red

![diagramas entrega 1-Diagrama de red drawio (2)](https://user-images.githubusercontent.com/4722693/217117165-ecbc08fa-dfd7-41a7-9b2d-1887dfad33b2.png)

Las bases de datos estarán aisladas de los demás componentes con el fin de asegurar que solo el contenedor dueño de la base de datos pueda interactuar con ella.