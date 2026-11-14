# Módulo 3 — Banco de preguntas ultra-difíciles (Tandas 4 y 5: P61–P100)
## Snowflake SnowPro Core COF-C03 · Dominio 3: Carga, descarga y conectividad (18%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---
# TANDA 4 (P61–P80) · Foco: 3.1 Carga y descarga
---

**Pregunta 61** (3.1 File formats reutilizables) [Selección única]
Doce pipelines cargan CSV con exactamente las mismas opciones (delimitador `;`, encabezado, comillas y `NULL_IF`). Cada vez que cambia una opción, el equipo tiene que modificar los doce `COPY`.
¿Qué práctica resuelve el problema?
A. Copiar las opciones en un comentario de cada tabla.
B. Crear un objeto **file format** con nombre (`CREATE FILE FORMAT raw.ff_csv_proveedor ...`) y usarlo en cada COPY con `FILE_FORMAT = (FORMAT_NAME = raw.ff_csv_proveedor)` (o asignarlo al stage). Así, un cambio se hace en un solo lugar.
C. Usar `MATCH_BY_COLUMN_NAME` para no necesitar file format.
D. Guardar las opciones en una variable de sesión.

---

**Pregunta 62** (3.1 Compresión) [Selección única]
Un stage recibe archivos `.csv.gz`, `.csv.bz2` y `.csv` sin comprimir mezclados. El file format no indica `COMPRESSION`.
¿Qué ocurre al cargarlos?
A. Fallan los comprimidos, porque hay que indicar `COMPRESSION = GZIP`.
B. Solo se cargan los `.gz`.
C. Hay que descomprimirlos antes con `GET`.
D. Con el valor por defecto `COMPRESSION = AUTO`, Snowflake detecta automáticamente el tipo de compresión de cada archivo y los carga.

---

**Pregunta 63** (3.1 Cantidad de columnas distinta) [Selección única]
La tabla destino tiene 10 columnas, pero algunos CSV del proveedor traen 11 (agregó una columna al final). El COPY falla en esos archivos con un error de cantidad de columnas.
¿Qué opción permite cargarlos, ignorando la columna extra?
A. `ERROR_ON_COLUMN_COUNT_MISMATCH = FALSE` en el file format.
B. `SKIP_HEADER = 11`.
C. `TRUNCATECOLUMNS = TRUE`.
D. `ON_ERROR = ABORT_STATEMENT`.

---

**Pregunta 64** (3.1 Espacios y campos vacíos) [Seleccione 2 de 5]
Un CSV trae valores como `"  Juan  "` y campos vacíos entre delimitadores (`a,,c`). El negocio quiere quitar los espacios de los extremos y que los campos vacíos se carguen como NULL.
¿Qué **dos** opciones corresponden?
A. `TRIM_SPACE = TRUE`
B. `SKIP_BLANK_LINES = TRUE`
C. `EMPTY_FIELD_AS_NULL = TRUE`
D. `STRIP_NULL_VALUES = TRUE`
E. `ESCAPE_UNENCLOSED_FIELD = NONE`

---

**Pregunta 65** (3.1 Cargar solo algunas columnas) [Selección única]
Un archivo tiene 6 columnas, pero la tabla `clientes(id, email, fecha_alta, origen)` solo necesita la 1.ª, la 3.ª y la 6.ª; `origen` tiene que llevar el valor fijo `'WEB'`.
¿Qué COPY lo logra?
A. `COPY INTO clientes FROM @st/ FILE_FORMAT = (...) COLUMNS = (1, 3, 6);`
B. `COPY INTO clientes FROM @st/ MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;`
C. `COPY INTO clientes (id, email, fecha_alta, origen) FROM (SELECT $1, $3, $6, 'WEB' FROM @st/) FILE_FORMAT = (...);`
D. No se puede: hay que cargar las 6 columnas en una tabla intermedia.

---

**Pregunta 66** (3.1 Listar y borrar archivos) [Selección única]
Un ingeniero quiere borrar del stage interno `@raw.int_stage` **solo** los archivos de 2024 (con `_2024_` en el nombre), después de confirmar cuáles son.
¿Qué secuencia corresponde?
A. `GET @raw.int_stage PATTERN = '.*_2024_.*';` y después `DELETE FROM @raw.int_stage;`
B. `TRUNCATE STAGE raw.int_stage;`
C. `DROP STAGE raw.int_stage;`
D. `LIST @raw.int_stage PATTERN = '.*_2024_.*';` para verificarlos y después `REMOVE @raw.int_stage PATTERN = '.*_2024_.*';`

---

**Pregunta 67** (3.1 PURGE) [Selección única]
Un COPY con `PURGE = TRUE` carga 100 archivos de un stage **externo** de S3. Después se ve que los archivos siguen en el bucket, y el COPY terminó sin error.
¿Cuál es la explicación más probable?
A. `PURGE` solo funciona con stages de usuario.
B. `PURGE` intenta borrar los archivos cargados con éxito, pero si Snowflake **no tiene permiso para borrar** en el bucket (por ejemplo, el rol IAM no permite `s3:DeleteObject`), el COPY no falla y los archivos quedan.
C. `PURGE` borra los archivos 24 horas después.
D. `PURGE` solo borra los archivos que tuvieron errores.

---

**Pregunta 68** (3.1 SIZE_LIMIT) [Selección única]
Un stage tiene 500 archivos de 1 GB cada uno. Para hacer una prueba, se ejecuta `COPY INTO t FROM @st SIZE_LIMIT = 5000000000;` (unos 5 GB).
¿Qué ocurre?
A. Snowflake carga archivos hasta **superar** el límite de datos indicado: deja de cargar archivos **nuevos** cuando se supera el límite, así que carga unos 5 o 6 archivos (al menos uno siempre se carga).
B. Carga 5 GB exactos, cortando el último archivo por la mitad.
C. Falla, porque los archivos superan el límite.
D. `SIZE_LIMIT` limita el tamaño de cada archivo individual.

---

**Pregunta 69** (3.1 Textos más largos que la columna) [Selección única]
La columna `descripcion` es `VARCHAR(100)`, y algunos registros del archivo tienen 250 caracteres. El negocio acepta **recortarlos** en lugar de rechazar las filas.
¿Qué opción corresponde?
A. `ENFORCE_LENGTH = TRUE`
B. `ON_ERROR = SKIP_FILE`
C. `TRUNCATECOLUMNS = TRUE` (equivale a `ENFORCE_LENGTH = FALSE`)
D. `FIELD_OPTIONALLY_ENCLOSED_BY = '"'`

---

**Pregunta 70** (3.1 Parquet en una columna VARIANT) [Selección única]
Un proveedor envía Parquet con un esquema que cambia seguido. El equipo decide guardar **cada registro completo** en una tabla `raw_eventos (v VARIANT)` y extraer los campos después.
¿Qué COPY corresponde?
A. `COPY INTO raw_eventos FROM @st/ FILE_FORMAT = (TYPE = PARQUET) MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;`
B. `COPY INTO raw_eventos FROM @st/ FILE_FORMAT = (TYPE = CSV);`
C. `COPY INTO raw_eventos FROM @st/ FILE_FORMAT = (TYPE = PARQUET) STRIP_OUTER_ARRAY = TRUE;`
D. `COPY INTO raw_eventos FROM (SELECT $1 FROM @st/) FILE_FORMAT = (TYPE = PARQUET);`, porque en los formatos semiestructurados y columnares `$1` es el registro completo como un objeto.

---

**Pregunta 71** (3.1 Consultar archivos del stage sin cargarlos) [Selección única]
Antes de definir la tabla, un analista quiere explorar los primeros registros de unos JSON que están en `@raw.st_json/` y ver el campo `cliente.id`.
¿Qué consulta funciona?
A. `SELECT * FROM @raw.st_json/ LIMIT 10;` sin file format, porque Snowflake detecta JSON.
B. `SELECT $1:cliente.id FROM @raw.st_json/ (FILE_FORMAT => 'raw.ff_json') LIMIT 10;`
C. `SELECT cliente.id FROM TABLE(@raw.st_json/);`
D. No se puede consultar un stage: hay que cargar los datos primero.

---

**Pregunta 72** (3.1 Salida del COPY) [Selección única]
Un COPY procesa 2.000 archivos y la salida es una tabla enorme, con una fila por archivo. El equipo solo quiere ver en la salida **los archivos que tuvieron problemas**.
¿Qué opción corresponde?
A. `RETURN_FAILED_ONLY = TRUE`
B. `VALIDATION_MODE = RETURN_ERRORS`
C. `DETAILED_OUTPUT = FALSE`
D. `ON_ERROR = CONTINUE`

---

**Pregunta 73** (3.1 Estados de carga) [Selección única]
Con `ON_ERROR = CONTINUE`, la salida del COPY muestra para un archivo `status = PARTIALLY_LOADED`, `rows_parsed = 10.000` y `rows_loaded = 9.940`.
¿Qué significa?
A. El archivo se cargará completo en el próximo COPY.
B. El archivo se cargó dos veces.
C. Se cargaron 9.940 filas válidas y se omitieron **60 filas con errores**. Esas filas se pueden revisar con `VALIDATE`.
D. Las 60 filas restantes quedaron en una tabla de errores automática.

---

**Pregunta 74** (3.1 Opciones de descarga) [Seleccione 2 de 5]
Un job diario descarga a `@out/ventas/` con `COPY INTO @out/ventas/ FROM ...`. Los consumidores se quejan de que **se mezclan** archivos de ejecuciones anteriores con los nuevos, y a veces un archivo nuevo **pisa** a uno anterior con el mismo nombre.
¿Cuáles **dos** opciones ayudan?
A. `SINGLE = FALSE`, que ya es el valor por defecto.
B. `INCLUDE_QUERY_ID = TRUE`, que agrega el ID de la consulta al nombre de los archivos y evita choques de nombres entre ejecuciones.
C. `PURGE = TRUE`, que borra los archivos anteriores del destino.
D. `OVERWRITE = TRUE`, que reemplaza los archivos existentes con el mismo prefijo de destino (útil si se quiere que cada ejecución deje solo su resultado).
E. `MAX_FILE_SIZE = 0`

---

**Pregunta 75** (3.1 Encabezado al descargar) [Selección única]
Un sistema destino exige que el CSV descargado tenga **encabezado con los nombres de las columnas**. El COPY actual genera archivos sin encabezado.
¿Qué opción falta?
A. `SKIP_HEADER = 1`
B. `PARSE_HEADER = TRUE`
C. `INCLUDE_METADATA = TRUE`
D. `HEADER = TRUE` (por defecto es `FALSE` en la descarga)

---

**Pregunta 76** (3.1 Descargar a la máquina local) [Selección única]
Un analista necesita llevar a su laptop un CSV con el resultado de una consulta de 2 millones de filas.
¿Qué secuencia corresponde?
A. `COPY INTO @~/export/ FROM (SELECT ...) FILE_FORMAT = (TYPE = CSV) HEADER = TRUE;` (al stage de usuario) y después `GET @~/export/ file:///C:/descargas/;` desde Snowflake CLI o SnowSQL.
B. `GET` directamente desde la tabla: `GET ventas file:///C:/descargas/;`
C. `COPY INTO 'file:///C:/descargas/ventas.csv' FROM ventas;`
D. `PUT @~/export/ file:///C:/descargas/;`

---

**Pregunta 77** (3.1 Cifrado de un stage externo) [Selección única]
El bucket de S3 exige que todos los objetos que se escriban (por ejemplo, con COPY de descarga) queden cifrados con una **clave KMS concreta** de la empresa.
¿Qué opción del stage corresponde?
A. `ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')`
B. `ENCRYPTION = (TYPE = 'SNOWFLAKE_FULL')`
C. `ENCRYPTION = (TYPE = 'AWS_SSE_KMS' KMS_KEY_ID = '<id-de-la-clave>')`
D. `ENCRYPTION = (TYPE = 'AWS_SSE_S3')`

---

**Pregunta 78** (3.1 Columnas del directory table) [Seleccione 2 de 5]
Un equipo consulta `SELECT * FROM DIRECTORY(@docs_stage);` para inventariar PDF.
¿Qué **dos** columnas encuentra en el resultado?
A. `ROW_COUNT`, con la cantidad de páginas del PDF.
B. `OWNER_ROLE`, con el rol que subió el archivo.
C. `RELATIVE_PATH`, con la ruta del archivo dentro del stage.
D. `CONTENT`, con el texto extraído del PDF.
E. `FILE_URL`, con una URL de archivo para acceder a él (con los privilegios correspondientes).

---

**Pregunta 79** (3.2 Snowpipe sin eventos de nube) [Selección única]
Una aplicación sube archivos con `PUT` a un **stage interno** y quiere que se carguen automáticamente con Snowpipe, apenas termina cada subida.
¿Qué mecanismo corresponde?
A. `AUTO_INGEST = TRUE`, que funciona igual en stages internos y externos.
B. Llamar a la **API REST de Snowpipe** (`insertFiles`) desde la aplicación, indicando los archivos subidos, con un pipe creado sin auto-ingest.
C. Un directory table con `AUTO_REFRESH`.
D. Snowpipe no funciona con stages internos.

---

**Pregunta 80** (3.2 Pipes superpuestos) [Selección única]
Hay dos pipes con auto-ingest: `p_ventas` sobre `@st/ventas/` y `p_todo` sobre `@st/`, los dos cargando en la **misma tabla**. Se observan filas duplicadas.
¿Por qué?
A. Snowpipe siempre duplica las cargas.
B. Falta `ON_ERROR = SKIP_FILE`.
C. Hay que poner `PURGE = TRUE`.
D. Cada pipe tiene **sus propios metadatos de carga**: los archivos de `ventas/` coinciden con los dos pipes y cada uno los carga. Hay que evitar rutas superpuestas (o separar los destinos).

---
# TANDA 5 (P81–P100) · Foco: 3.2 Ingesta automática + 3.3 Conectores
---

**Pregunta 81** (3.2 Pipe pausado) [Selección única]
`SYSTEM$PIPE_STATUS('p_eventos')` devuelve `"executionState": "PAUSED"` y `"pendingFileCount": 340`.
¿Qué hay que hacer para que vuelva a cargar?
A. `ALTER PIPE p_eventos SET PIPE_EXECUTION_PAUSED = FALSE;` (y, si hace falta, `ALTER PIPE ... REFRESH` para los archivos que llegaron mientras estaba pausado, dentro de los 7 días).
B. Recrear el pipe con `CREATE OR REPLACE`.
C. Ejecutar `ALTER WAREHOUSE ... RESUME` para el warehouse del pipe.
D. Esperar: los pipes se reanudan solos cada 24 horas.

---

**Pregunta 82** (3.2 Transformaciones en Snowpipe) [Selección única]
Un equipo quiere que el pipe, además de cargar, convierta a mayúsculas un campo y agregue el nombre del archivo de origen.
¿Qué es correcto?
A. Snowpipe no admite transformaciones: hay que cargar en crudo y transformar con un task.
B. Snowpipe admite transformaciones, pero solo con `VALIDATION_MODE`.
C. La definición del pipe admite un COPY con un **SELECT de transformación simple** (por ejemplo, `SELECT UPPER($1), $2, METADATA$FILENAME FROM @st`), con las mismas limitaciones que las transformaciones de COPY.
D. Hay que usar Snowpipe Streaming.

---

**Pregunta 83** (3.2 Alcance de las notificaciones) [Selección única]
El bucket `s3://acme/` tiene muchas carpetas, pero el pipe solo debe procesar `s3://acme/ventas/`. El equipo nota que la cola de notificaciones recibe eventos de todo el bucket.
¿Qué configuración es la más adecuada?
A. Crear un pipe por carpeta del bucket.
B. Definir el **stage** (o la ruta del COPY del pipe) en `s3://acme/ventas/` y, en S3, filtrar las notificaciones de eventos por **prefijo** `ventas/`, para no enviar eventos irrelevantes.
C. Poner `PATTERN = '.*'` en el pipe.
D. Bajar la frecuencia de las notificaciones de S3.

---

**Pregunta 84** (3.2 Elegir entre Snowpipe y Snowpipe Streaming) [Selección única]
Una aplicación de pagos genera **eventos individuales** (no archivos) que tienen que estar consultables en Snowflake en **segundos**, y el equipo quiere evitar la complejidad de agrupar eventos en archivos.
¿Qué opción corresponde?
A. Snowpipe con auto-ingest.
B. Un task que ejecute `INSERT ... VALUES` cada segundo.
C. Un COPY cada minuto.
D. Snowpipe Streaming (con el SDK o el conector correspondiente), que escribe **filas** directamente en las tablas.

---

**Pregunta 85** (3.2 Streams sobre vistas) [Selección única]
Un ingeniero intenta `CREATE STREAM st_v ON VIEW v_ventas_activas;` (una vista sobre `ventas` y `clientes`) y recibe un error relacionado con el seguimiento de cambios.
¿Qué falta?
A. Activar **`CHANGE_TRACKING = TRUE`** en las **tablas base** de la vista (o tener los privilegios para que se active al crear el stream).
B. Convertir la vista en una vista materializada.
C. Usar `APPEND_ONLY = TRUE`, porque es obligatorio en las vistas.
D. No se pueden crear streams sobre vistas.

---

**Pregunta 86** (3.2 Streams APPEND_ONLY) [Selección única]
Sobre `logs` hay un stream `APPEND_ONLY`. Se insertan 1.000 filas y luego se borran 200 de esas mismas filas, antes de consumir el stream.
¿Cuántas filas muestra el stream?
A. 800, porque descuenta las eliminadas.
B. 1.200.
C. 1.000, porque un stream `APPEND_ONLY` solo registra las inserciones y **no** refleja los DELETE.
D. 0, porque el DELETE invalida el stream.

---

**Pregunta 87** (3.2 Costo de los tasks condicionados) [Selección única]
Un task con warehouse está programado cada 5 minutos con `WHEN SYSTEM$STREAM_HAS_DATA('st_pagos')`. Durante la noche el stream está vacío.
¿Qué pasa con el costo en esas ejecuciones?
A. Cada ejecución reanuda el warehouse y cobra el mínimo de 60 segundos.
B. La condición `WHEN` se evalúa **sin reanudar el warehouse**: si no hay datos, el task se omite y no se consumen créditos de warehouse.
C. El task falla y se suspende.
D. La condición se evalúa con el warehouse, pero gratis.

---

**Pregunta 88** (3.2 Cláusula CHANGES) [Selección única]
Un analista quiere ver **una sola vez** los cambios que tuvo `clientes` en la última hora, sin crear un stream ni consumir ningún offset.
¿Qué opción corresponde?
A. `SELECT * FROM clientes AT (OFFSET => -3600);`
B. `SELECT * FROM ACCOUNT_USAGE.ACCESS_HISTORY;`
C. `SHOW STREAMS;`
D. Activar `ALTER TABLE clientes SET CHANGE_TRACKING = TRUE;` (si no estaba activo antes del periodo) y consultar `SELECT * FROM clientes CHANGES (INFORMATION => DEFAULT) AT (OFFSET => -3600);`

---

**Pregunta 89** (3.2 Horario CRON con zona horaria) [Selección única]
Un task tiene que ejecutarse **de lunes a viernes a las 7:30, hora de Buenos Aires**.
¿Qué `SCHEDULE` corresponde?
A. `SCHEDULE = 'USING CRON 30 7 * * 1-5 America/Buenos_Aires'`
B. `SCHEDULE = '7:30 MON-FRI'`
C. `SCHEDULE = 'USING CRON 7 30 * * 1-5 UTC-3'`
D. `SCHEDULE = '1440 MINUTE'`

---

**Pregunta 90** (3.2 Ejecutar un task a mano) [Selección única]
Un ingeniero quiere probar **una vez**, ahora, un task que está suspendido, **sin activarlo** en su horario.
¿Qué comando corresponde?
A. `ALTER TASK t_carga RESUME;`
B. `CALL t_carga();`
C. `EXECUTE TASK t_carga;`
D. `ALTER TASK t_carga SET SCHEDULE = '1 MINUTE';`

---

**Pregunta 91** (3.2 Varias tasks predecesoras) [Selección única]
En un grafo, `t_reporte` se define con `AFTER t_ventas, t_inventario`.
¿Cuándo se ejecuta `t_reporte`?
A. Cuando termina cualquiera de las dos.
B. Cuando terminan **las dos** predecesoras en la ejecución del grafo.
C. En paralelo con las dos.
D. Tiene que tener su propio `SCHEDULE`.

---

**Pregunta 92** (3.2 Pasar valores entre tasks) [Selección única]
En un grafo, la task `t_extraer` calcula cuántas filas procesó, y la siguiente, `t_validar`, necesita ese número para decidir si continúa.
¿Qué mecanismo corresponde?
A. Una variable de sesión con `SET`.
B. Escribir el número en una tabla temporal.
C. Un stream entre las dos tasks.
D. `SYSTEM$SET_RETURN_VALUE(...)` en `t_extraer` y `SYSTEM$GET_PREDECESSOR_RETURN_VALUE(...)` en `t_validar`.

---

**Pregunta 93** (3.2 Historial de tasks) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre el historial de ejecución de tasks son correctas?
A. `INFORMATION_SCHEMA.TASK_HISTORY()` devuelve las ejecuciones recientes (los últimos 7 días) **sin latencia**.
B. `TASK_HISTORY` solo existe en Snowsight.
C. `SHOW TASKS` muestra el historial de las últimas 1.000 ejecuciones.
D. Las ejecuciones fallidas no quedan registradas.
E. `ACCOUNT_USAGE.TASK_HISTORY` conserva 365 días, con latencia.

---

**Pregunta 94** (3.2 Con qué privilegios se ejecuta un task) [Selección única]
Ana creó un task con el rol `ETL_OWNER`. Después le quitaron a Ana ese rol y ella dejó la empresa. El task sigue ejecutándose sin problemas.
¿Por qué?
A. Los tasks se ejecutan con los privilegios de ACCOUNTADMIN.
B. Los tasks se ejecutan con los privilegios de su **rol propietario** (`ETL_OWNER`), no con los del usuario que los creó.
C. El task quedó "congelado" con los permisos de Ana.
D. Es un error: tendría que haber fallado.

---

**Pregunta 95** (3.2 Inicialización de las dynamic tables) [Selección única]
Se crea una dynamic table pesada **en horario laboral**, y el equipo no quiere que la carga inicial se ejecute en ese momento, sino en el **primer refresco programado**.
¿Qué opción corresponde?
A. `REFRESH_MODE = FULL`
B. `TARGET_LAG = DOWNSTREAM`
C. `INITIALIZE = ON_SCHEDULE` (el valor por defecto es `ON_CREATE`, que la llena al crearla).
D. Crearla suspendida con `INITIALLY_SUSPENDED = TRUE`.

---

**Pregunta 96** (3.2 Operar dynamic tables) [Seleccione 2 de 5]
¿Cuáles **dos** acciones u observaciones sobre las dynamic tables son correctas?
A. Se refrescan con un task que el usuario tiene que crear.
B. Se puede forzar un refresco manual con `ALTER DYNAMIC TABLE dt REFRESH;`.
C. Admiten `INSERT` directo para cargas puntuales.
D. Su historial de refrescos se puede consultar, por ejemplo, con `INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY()`.
E. El `TARGET_LAG` mínimo es de 1 segundo.

---

**Pregunta 97** (3.3 Elegir la forma de conexión) [Selección única]
Tres casos:
1. Un script de Python que ejecuta consultas SQL simples y trae los resultados.
2. Un pipeline que tiene que transformar 2 TB con **DataFrames** que se ejecutan dentro de Snowflake.
3. Una aplicación sin posibilidad de instalar drivers, que solo puede hacer llamadas HTTPS.

¿Qué combinación es la correcta?
A. 1 = **Python Connector**, 2 = **Snowpark**, 3 = **SQL API (REST)**
B. 1 = Snowpark, 2 = Python Connector, 3 = JDBC
C. 1 = SQL API, 2 = conector de Spark, 3 = ODBC
D. 1 = SnowCD, 2 = Snowpipe, 3 = conector de Kafka

---

**Pregunta 98** (3.3 Cadena de conexión JDBC) [Selección única]
Un equipo configura una aplicación Java con el driver JDBC y quiere usar el **identificador de cuenta preferido**.
¿Qué URL corresponde?
A. `jdbc:snowflake://xy12345.snowflakecomputing.com/` (con el account locator, que es el formato preferido)
B. `jdbc:postgresql://acme.snowflake.com:5432/`
C. `jdbc:snowflake://snowflakecomputing.com/?account=acme`
D. `jdbc:snowflake://acme-finanzas_prod.snowflakecomputing.com/` (con `<orgname>-<account_name>`)

---

**Pregunta 99** (3.3 Storage integration en GCS) [Selección única]
Después de crear una storage integration con `STORAGE_PROVIDER = 'GCS'`, el stage sobre `gcs://acme-datos/` devuelve acceso denegado.
¿Qué falta?
A. Una clave HMAC en la integración.
B. Una notification integration de tipo PUBSUB.
C. Ejecutar `DESC INTEGRATION`, tomar la **cuenta de servicio** de Snowflake (`STORAGE_GCP_SERVICE_ACCOUNT`) y darle en GCP los permisos sobre el bucket (por ejemplo, con un rol de IAM).
D. Una API integration de tipo Google.

---

**Pregunta 100** (3.3 Repositorio Git público) [Selección única]
Un equipo quiere usar en Snowflake scripts de un repositorio **público** de GitHub, sin autenticación.
¿Qué hace falta?
A. Un secret con un token, igual que para un repositorio privado.
B. Una **API integration** con `API_PROVIDER = git_https_api` y `API_ALLOWED_PREFIXES` que incluya la URL, y `CREATE GIT REPOSITORY` sin `GIT_CREDENTIALS`.
C. Una storage integration hacia GitHub.
D. Nada: `EXECUTE IMMEDIATE FROM 'https://github.com/...'` funciona directamente.

---
---

# 🔑 Clave de respuestas — Tandas 4 y 5 (P61–P100)

| # | Resp. | Explicación |
|---|---|---|
| 61 | **B** | Un **file format con nombre** centraliza las opciones y se reutiliza en varios COPY o stages. |
| 62 | **D** | `COMPRESSION = AUTO` (por defecto) detecta la compresión de cada archivo. |
| 63 | **A** | `ERROR_ON_COLUMN_COUNT_MISMATCH = FALSE` tolera las columnas sobrantes. |
| 64 | **A, C** | `TRIM_SPACE` quita los espacios y `EMPTY_FIELD_AS_NULL` convierte los campos vacíos en NULL. `STRIP_NULL_VALUES` es una opción de JSON. |
| 65 | **C** | Un SELECT de transformación permite elegir las columnas por posición y agregar valores fijos. |
| 66 | **D** | Con `LIST ... PATTERN` se verifica y con `REMOVE ... PATTERN` se borra. |
| 67 | **B** | Si no hay permiso de borrado, `PURGE` **no hace fallar** el COPY: los archivos simplemente quedan en el bucket. |
| 68 | **A** | `SIZE_LIMIT` deja de cargar archivos nuevos cuando se **supera** el límite, y siempre carga al menos uno. No corta archivos. |
| 69 | **C** | `TRUNCATECOLUMNS = TRUE` recorta los textos largos. |
| 70 | **D** | En Parquet, JSON y similares, `$1` es el registro completo, que se puede guardar en un VARIANT. |
| 71 | **B** | Los stages se pueden consultar directamente con `$1` y un file format. |
| 72 | **A** | `RETURN_FAILED_ONLY` muestra solo los archivos con problemas. |
| 73 | **C** | `PARTIALLY_LOADED`: se cargaron las filas válidas y se omitieron las inválidas, que se revisan con `VALIDATE`. |
| 74 | **B, D** | `INCLUDE_QUERY_ID` evita choques de nombres entre ejecuciones, y `OVERWRITE` reemplaza los archivos anteriores. `PURGE` es para la carga, no para la descarga. |
| 75 | **D** | En la descarga, `HEADER` es FALSE por defecto. |
| 76 | **A** | Se descarga a un stage interno (por ejemplo, el de usuario) y luego `GET` desde un cliente. |
| 77 | **C** | `AWS_SSE_KMS` con `KMS_KEY_ID` cifra con una clave KMS concreta. |
| 78 | **C, E** | El directory table tiene `RELATIVE_PATH`, `SIZE`, `LAST_MODIFIED`, `MD5`, `ETAG` y `FILE_URL`. No incluye el contenido. |
| 79 | **B** | Sin eventos de nube (por ejemplo, en stages internos), Snowpipe se dispara con la **API REST** (`insertFiles`). |
| 80 | **D** | Cada pipe tiene sus propios metadatos: dos pipes con rutas superpuestas cargan los mismos archivos. |
| 81 | **A** | El pipe se reanuda con `PIPE_EXECUTION_PAUSED = FALSE`, y con `REFRESH` se recuperan los archivos de los últimos 7 días. |
| 82 | **C** | Los pipes admiten transformaciones simples de COPY, incluidas las pseudocolumnas `METADATA$`. |
| 83 | **B** | Se acota la ruta del stage o del pipe y se **filtran los eventos por prefijo** en S3. |
| 84 | **D** | Eventos individuales con latencia de segundos → **Snowpipe Streaming**. |
| 85 | **A** | Un stream sobre una vista requiere **change tracking** en las tablas base. |
| 86 | **C** | Un stream `APPEND_ONLY` solo registra los INSERT. |
| 87 | **B** | `SYSTEM$STREAM_HAS_DATA` se evalúa **sin warehouse**: si no hay datos, la ejecución se omite y no se cobra. |
| 88 | **D** | La cláusula `CHANGES` (con change tracking activo) consulta los cambios sin un stream. |
| 89 | **A** | En CRON, el orden es minuto, hora, día del mes, mes, día de la semana, seguido de la zona horaria. |
| 90 | **C** | `EXECUTE TASK` ejecuta el task una vez a mano, sin activar su horario. |
| 91 | **B** | Con varias predecesoras, la task espera a que terminen **todas**. |
| 92 | **D** | `SET_RETURN_VALUE` y `GET_PREDECESSOR_RETURN_VALUE` pasan valores dentro del grafo. |
| 93 | **A, E** | INFORMATION_SCHEMA: 7 días, sin latencia. ACCOUNT_USAGE: 365 días, con latencia. Las ejecuciones fallidas también quedan registradas. |
| 94 | **B** | Los tasks se ejecutan con su **rol propietario**. |
| 95 | **C** | `INITIALIZE = ON_SCHEDULE` posterga la carga inicial hasta el primer refresco programado. |
| 96 | **B, D** | Se pueden refrescar a mano con `ALTER ... REFRESH` y su historial se consulta con `DYNAMIC_TABLE_REFRESH_HISTORY`. No admiten DML, y el `TARGET_LAG` mínimo es de 1 minuto. |
| 97 | **A** | SQL simple → Python Connector. DataFrames en Snowflake → Snowpark. Solo HTTPS → SQL API. |
| 98 | **D** | El identificador preferido es `orgname-account_name`. El account locator es el formato legacy. |
| 99 | **C** | En GCS se da acceso al bucket a la **cuenta de servicio** de Snowflake que muestra `DESC INTEGRATION`. |
| 100 | **B** | Un repositorio público necesita la API integration, pero **no** un secret. |

**Distribución de respuestas (selección única):** A ×8 · B ×9 · C ×9 · D ×9