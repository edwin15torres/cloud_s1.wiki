El microservicio de gestión de publicaciones permite crear, buscar y consultar publicaciones.

## Entidad

Una publicación consta de:

| Campo | tipo de dato|descripción |
| :---   | :----   |:----   |
| id | número |identificador de la publicación|
| routeId | número |identificador del trayecto |
| userId | número |identificador del usuario dueño de la publicación |
| plannedStartDate | datetime | fecha planeada de inicio del viaje |
| plannedEndDate | datetime | fecha planeada de finalización del viaje |
| createdAt | datetime | fecha de creación de la publicación |

## API

### Creación de publicación

* **Descripción**

Crea una publicación asociada al usuario al que pertenece el token.

|||
| --- | --- |
| Método | POST |
| Ruta | /posts/|
| Parámetros | N/A |
| Encabezados | <code>Authorization: Bearer token</code> |
| Cuerpo |<code>{"routeId": id del trayecto en el que se creará la publicación, "plannedStartDate": fecha planeada de salida del origen en formato ISO, "plannedEndDate": fecha planeada de llegada en formato ISO}</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | En el caso que alguno de los campos requeridos no esté presente en la solicitud. |
| 412 | | En el caso que las fechas no sean válidas, fechas anteriores o no lineales. |
| 201 | <code>{"id": id de la publicación, "userId": id del usuario que crea la publicación, "createdAt": fecha de creación de la publicación en formato ISO}</code>| En el caso que la publicación se haya creado con éxito.|

### Buscar publicaciones

* **Descripción**

Retorna el listado de publicaciones que coinciden con los parámetros brindados.

|||
| --- | --- |
| Método | GET |
| Ruta | /posts?when=start-date&route=id&filter=me|
| Parámetros |*Todos son opcionales*: <br> <br>**when**: fecha en que se espera se haga el envío.<br>**route**: id del trayecto que se desea usar para el envío.<br>**filter**: solo se admite el valor "me", cuando está presente solo retorna el listado de publicaciones del usuario dueño de la sesión.<br> En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todas las publicaciones.|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | Alguno de los valores no tiene un formato correcto: la fecha no es una fecha por ejemplo. |
| 200 | <code>[{"id": identificador de la publicación, "routeId": identificador del trayecto, "userId": identificador del usuario que realizó la publicación, "plannedStartDate":fecha en que se planea el inicio del viaje en formato ISO, "plannedEndDate": fecha en que se planea la finalización del viaje en formato ISO, "createdAt": fecha de creación de la publicación en formato ISO}]</code>| Listado de trayectos que corresponden a la búsqueda |

### Consultar publicación

* **Descripción**

Consulta la publicación a la que pertenece el identificador, solo un usuario autorizado puede hacer esta operación.

|||
| --- | --- |
| Método | GET |
| Ruta | /posts/{id}|
| Parámetros |id: identificador de la publicación|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | El id no es un número. |
| 404 | | No existe la publicación con ese identificador. |
| 200 | <code>{"id": identificador de la publicación, "routeId": identificador del trayecto, "userId": identificador del usuario que realizó la publicación, "plannedStartDate": fecha en que se planea el inicio del viaje en formato ISO, "plannedEndDate": fecha en que se planea la finalización del viaje en formato ISO, "createdAt": fecha de creación de la publicación en formato ISO}</code>| Publicación que corresponde al identificador. |

### Consulta de salud del servicio

* **Descripción**

Usado para verificar el estado de la aplicación.

|||
| --- | --- |
| Método | GET |
| Ruta | /posts/ping |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 200 |  <code>pong</code> | Solo para confirmar que el servicio está arriba. |