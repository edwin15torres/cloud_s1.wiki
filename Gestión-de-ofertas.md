El microservicio de gestión de ofertas permite crear y consultar ofertas.

## Entidad

Una oferta consta de:

| Campo | tipo de dato|descripción |
| :---   | :----   |:----   |
| id | número|identificador de la oferta|
| postId | número| identificador de la publicación asociada a la oferta |
| userId | número| identificador del usuario que realizó la oferta |
| description | cadena de caracteres| descripción de no más de 140 caracteres sobre el paquete a llevar. |
| size | cadena de caracteres| un valor que describe subjetivamente del tamaño del paquete, puede ser LARGE|MEDIUM|SMALL |
| fragile | booleano |si es un paquete delicado o no |
| offer | número |valor en dólares de la oferta por llevar el paquete |
| createdAt | datetime |fecha de creación de la publicación |

## API

### Creación de oferta

* **Descripción**

Crea una oferta asociada al usuario al que pertenece el token, solo un usuario autorizado puede realizar esta operación.

|||
| --- | --- |
| Método | POST |
| Ruta | /offers/|
| Parámetros | N/A |
| Encabezados | <code>Authorization: Bearer token</code> |
| Cuerpo |<code>{"postId": id de la publicación asociada a la oferta, "description": descripción del paquete a llevar, "size": LARGE ó MEDIUM ó SMALL, "fragile" : booleano que indica si es un paquete delicado o no, "offer": valor en dólares de la oferta para llevar el paquete}</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | En el caso que alguno de los campos requeridos no esté presente en la solicitud. |
| 412 | | En el caso que los valores no estén entre lo esperado, por ejemplo el tamaño del paquete no sea válido, o la oferta sea negativa. |
| 201 | <code>{"id": id de la oferta, "userId": id del usuario dueño de la oferta, "createdAt": fecha de creación de la oferta}</code>| En el caso que la oferta se haya creado con éxito.|

### Listar ofertas

* **Descripción**

Retorna el listado de ofertas que coinciden con los parámetros brindados.

|||
| --- | --- |
| Método | GET |
| Ruta | /offers?post=id&filter=me |
| Parámetros | *Todos son opcionales*: <br> <br>**post**: id de la publicación que se desea usar para el envío. <br> **filter**: solo se admite el valor "me" el cuál indica que deben ser solo ofertas del usuario dueño de la sesión.<br> En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todas las ofertas.|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | Alguno de los valores no tiene un formato correcto: el id no corresponde al tipo de valor esperado. |
| 200 | <code>[{"id": identificador de la oferta, "postId": identificador de la publicación, "userId": identificador del usuario dueño de la oferta, "description": descripción del paquete a llevar, "size": LARGE ó MEDIUM ó SMALL, "fragile" : booleano que indica si es un paquete delicado o no, "offer": valor en dólares de la oferta para llevar el paquete, "createdAt": fecha de creación de la publicación en formato ISO}]</code>| Listado de ofertas que corresponden a la búsqueda |

### Consultar oferta

* **Descripción**

Retorna una oferta que coincide con el identificador brindado, solo un usuario autorizado puede realizar esta operación.

|||
| --- | --- |
| Método | GET |
| Ruta | /offers/{id}|
| Parámetros |id: identificador de la oferta|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | El id no es un número. |
| 404 | | No existe la oferta con ese identificador. |
| 200 | <code>{"id": identificador de la oferta, "postId": identificador de la publicación, "userId": identificador del usuario dueño de la oferta, "description": descripción del paquete a llevar, "size": LARGE ó MEDIUM ó SMALL, "fragile" : booleano que indica si es un paquete delicado o no, "offer": valor en dólares de la oferta para llevar el paquete, "createdAt": fecha de creación de la publicación en formato ISO}</code>| Oferta que corresponde al identificador. |

### Consulta de salud del servicio

* **Descripción**

Usado para verificar el estado de la aplicación.

|||
| --- | --- |
| Método | GET |
| Ruta | /offers/ping |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 200 |  <code>pong</code> | Solo para confirmar que el servicio está arriba. |