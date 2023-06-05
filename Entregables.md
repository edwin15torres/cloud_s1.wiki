## Entregable 1 - Código

Teniendo en cuenta la documentación anterior, usted y su equipo deben construir todos los microservicios haciendo uso del lenguaje o lenguajes de programación que ustedes consideren y respetando el diseño. Su entrega debe cumplir los siguientes lineamientos:

1. Este proyecto se trabajará única y exclusivamente en los repositorios brindados por la dirección del curso. Si no ha sido agregado, favor comuníquese con el tutor por medio de slack.
2. Cada componente será un microservicio y tendrá una base de datos independiente. La base de datos debe ejecutarse en otra contenedora, NO debe usarse servicios externos.
3. Utilice un solo repositorio de GitHub para almacenar el código fuente de todos los microservicios. Cada componente debe estar en una carpeta aparte y no debe haber acoplamiento entre ellas. Todo el código debe ser entregado sobre la rama principal master/main.
4. Cada componente está formado por el código fuente, sus pruebas unitarias, un archivo README.md con la descripción del componente y el archivo Dockerfile.
  - El código debe contar con pruebas unitarias que cubran al menos 80% del código de cada microservicio. La ejecución de las pruebas se validará únicamente sobre su ejecución en el pipeline.
5. Debe haber un archivo README.md en la raíz del repositorio que indique la estructura de las carpetas y cómo hacer el despliegue.
6. En la raíz del proyecto se debe encontrar el archivo docker-compose.yaml que ejecuta todos nuestros microservicios.
7. Cada componente puede ser construido en python, nodejs, java o el lenguaje que desee. Nuestra recomendación es trabajar con python dada su experiencia en otros cursos con el framework flask.
8. En la raíz del proyecto se debe encontrar un archivo yaml con el nombre config.yaml con la siguiente estructura. (Este archivo es necesario para las pruebas por parte del equipo calificador y su entrega es obligatoria).
```
team: <nombre del equipo>
board: <link al dashboard de tareas del equipo>
user-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servidor de user>
  authors:
    - <usuario uniandes>
post-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servidor de post>
  authors:
    - <usuario uniandes>
offer-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servidor de offer>
  authors:
    - <usuario uniandes>
journey-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servidor de journey>
  authors:
    - <usuario uniandes>
```
9. En la raíz del proyecto se debe encontrar un archivo de colección de postman <collection-api.json> con el que se prueban todos los microservicios.
10. En la raíz del proyecto se debe encontrar la configuración del pipeline de github, el cual ejecuta las pruebas y valida un mínimo de cubrimiento del 80% por componente (En el código fuente de este repositorio encontrará un ejemplo de un proyecto en python y como está configurado un pipeline de github).
   - [Código de ejemplo de configuración de pipeline de github](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-1-proyecto-202311)
   - [Resultado de la ejecución de las pruebas donde se valida el 80% de la cobertura de código](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-1-proyecto-202311/actions/runs/3977139009/jobs/6818039021)
11. El repositorio cuenta con el release "Entrega 1" sobre la rama master. La calificación será única y exclusivamente sobre este release.
12. Esta entrega es sobre un ambiente local, **NO** debe hacer uso de proveedores de nube.

### Formato de Entrega:

Link del release Entrega 1 del repositorio.

## Entregable 2 - Showcase

Se debe entregar un video donde se presente al equipo que trabajó en la entrega, una descripción del repositorio y un demo de cómo funciona la aplicación en conjunto con la ejecución de pruebas con postman. La duración del video debe estar entre cinco y diez minutos.

### Formato de Entrega:

Un solo archivo mp4 con el nombre sustentacion.mp4 donde describa los puntos antes mencionados. En caso de encontrarse más archivos, se tomará únicamente el que cumpla con el nombre como la entrega.