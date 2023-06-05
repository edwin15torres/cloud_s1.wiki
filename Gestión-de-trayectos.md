El microservicio de gestión de trayectos permite crear trayectos (rutas) para ser usados por las publicaciones.

## Entidad

Un trayecto consta de:

| Campo | tipo de dato| descripción |
| :---   | :----   | :----   |
| id | número |identificador del trayecto|
| sourceAirportCode | cadena de caracteres |código del aeropuerto de origen [(ver)](https://es.wikipedia.org/wiki/Anexo:Aeropuertos_seg%C3%BAn_el_c%C3%B3digo_IATA) |
| sourceCountry | cadena de caracteres|país de origen |
| destinyAirportCode | cadena de caracteres|código del aeropuerto de destino [(ver)](https://es.wikipedia.org/wiki/Anexo:Aeropuertos_seg%C3%BAn_el_c%C3%B3digo_IATA) |
| destinyCountry | cadena de caracteres| país de destino |
| bagCost | número|costo del envío de una maleta en el trayecto |
| createdAt | datetime|fecha de creación del trayecto |

> La fecha de expiración es calculada y no requiere ser guardada.

## API

### Creación de trayecto

* **Descripción**

Crea un trayecto con los datos brindados, solo un usuario autorizado puede realizar esta operación.

|||
| --- | --- |
| Método | POST |
| Ruta | /routes/|
| Parámetros | N/A |
| Encabezados | <code>Authorization: Bearer token</code> |
| Cuerpo |<code>{"sourceAirportCode": código del aeropuerto de origen, "sourceCountry": nombre del país de origen, "destinyAirportCode": código del aeropuerto de destino, "destinyCountry": nombre del país de destino, "bagCost": costo de envío de maleta}</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | En el caso que alguno de los campos no esté presente en la solicitud. |
| 412 | | En el caso que el trayecto ya exista y esté activo. Si el trayecto existe pero ya venció se creará uno nuevo. |
| 201 | <code>{"id": id del trayecto, "createdAt": fecha de creación del trayecto en formato ISO, "expireAt": último día de validez del trayecto en formato ISO.}</code>| En el caso que el trayecto se haya creado con éxito.|

### Buscar trayectos

* **Descripción**

Retorna el listado de trayectos activos que coinciden con los parámetros brindados. El resultado puede contener aquellos actualmente está activos, o aquellos que estarán activos en la fecha brindada en la búsqueda.

|||
| --- | --- |
| Método | GET |
| Ruta | /routes?from=code&to=code&when=start-date|
| Parámetros |*Todos son opcionales*: <br> <br>**from**: código del aeropuerto de origin<br>**to**: código del aeropuerto de destino <br>**when**: fecha en que se espera se haga el envío.<br>En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todos los trayectos.|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | Alguno de los valores no tiene un formato incorrecto: la fecha no es una fecha por ejemplo. |
| 200 | <code>[{"id": identificador del trayecto, ""sourceAirportCode": código del aeropuerto de origen, "sourceCountry": nombre del país de origen, "destinyAirportCode": código del aeropuerto de destino, "destinyCountry": nombre del país de destino, "bagCost": costo de envío de maleta}]</code>| Listado de trayectos que corresponden a la búsqueda |

### Consultar trayecto

* **Descripción**

Retorna un trayecto, solo un usuario autorizado puede realizar esta operación

|||
| --- | --- |
| Método | GET |
| Ruta | /routes/{id}|
| Parámetros |id: identificador del trayecto|
| Encabezados | <code>Authorization: Bearer token</code> |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 401 | | El token no es válido o está vencido. |
| 400 | | El id no es un número. |
| 404 | | No existe el trayecto con ese identificador. |
| 200 | <code>{"id": identificador del trayecto, ""sourceAirportCode": código del aeropuerto de origen, "sourceCountry": nombre del país de origen, "destinyAirportCode": código del aeropuerto de destino, "destinyCountry": nombre del país de destino, "bagCost": costo de envío de maleta}</code>| Trayecto que corresponde al identificador. |

### Consulta de salud del servicio

* **Descripción**

Usado para verificar el estado de la aplicación.

|||
| --- | --- |
| Método | GET |
| Ruta | /routes/ping |

* **Respuestas**

| Código | Cuerpo | Descripción |
| --- | --- | --- |
| 200 |  <code>pong</code> | Solo para confirmar que el servicio está arriba. |