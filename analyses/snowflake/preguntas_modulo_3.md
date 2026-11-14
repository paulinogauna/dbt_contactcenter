# Módulo 3 — Banco de preguntas ultra-difíciles (Tanda 1: P1–P20)
## Snowflake SnowPro Core COF-C03 · Dominio 3: Carga, descarga y conectividad (18%)
### Foco: 3.1 Carga y descarga de datos

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 1** (3.1 Tipos de stage interno) [Selección única]
Tres equipos (ETL, Calidad y BI) tienen que subir archivos con `PUT` a una misma ubicación interna, cargarlos en **varias tablas** distintas y aplicar transformaciones en el `COPY`. Seguridad exige controlar con grants qué rol puede leer y cuál puede escribir.
¿Qué tipo de stage corresponde?
A. Stage de usuario (`@~`) de cada ingeniero.
B. Stage de tabla (`@%tabla`) de cada tabla destino.
C. Stage interno con nombre (`CREATE STAGE`), con `READ` y `WRITE` otorgados a los roles que correspondan.
D. Un stage externo sin storage integration.

---

**Pregunta 2** (3.1 Limitaciones del table stage) [Selección única]
Un ingeniero sube `clientes.csv` a `@%clientes` y ejecuta:
```sql
COPY INTO clientes (id, nombre)
FROM (SELECT $1, UPPER($2) FROM @%clientes)
FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1);
```
La sentencia falla.
¿Por qué?
A. Los stages de tabla **no admiten transformaciones** durante la carga; hay que usar un stage con nombre (o de usuario), o cargar sin transformar y transformar después.
B. `UPPER` no está permitido en COPY.
C. Falta `VALIDATION_MODE`.
D. Los stages de tabla solo admiten archivos JSON.

---

**Pregunta 3** (3.1 Privilegios de stages) [Seleccione 2 de 5]
El rol `ETL` tiene que usar el stage interno `raw.int_stage` (subir con `PUT`, leer con `COPY` y borrar con `REMOVE`) y el stage externo `raw.s3_stage` (leer con `COPY`).
¿Cuáles **dos** grants son correctos?
A. `GRANT USAGE ON STAGE raw.int_stage TO ROLE etl;`
B. `GRANT READ, WRITE ON STAGE raw.int_stage TO ROLE etl;`
C. `GRANT READ, WRITE ON STAGE raw.s3_stage TO ROLE etl;`
D. `GRANT USAGE ON STAGE raw.s3_stage TO ROLE etl;`
E. `GRANT OWNERSHIP ON STAGE raw.int_stage TO ROLE etl;` (es la única forma de poder ejecutar `PUT`)

---

**Pregunta 4** (3.1 Precedencia de opciones) [Selección única]
- La tabla `ventas` tiene `STAGE_FILE_FORMAT = (TYPE = CSV FIELD_DELIMITER = ';')`.
- El stage `raw.st_ventas` tiene `FILE_FORMAT = (TYPE = CSV FIELD_DELIMITER = '|')`.
- Se ejecuta `COPY INTO ventas FROM @raw.st_ventas FILE_FORMAT = (TYPE = CSV FIELD_DELIMITER = ',');`

¿Qué delimitador se usa?
A. `;`, porque la definición de la tabla siempre gana.
B. `|`, porque gana la definición del stage.
C. Se produce un error por la definición duplicada.
D. `,`, porque las opciones de la sentencia `COPY` tienen prioridad sobre las del stage y las de la tabla.

---

**Pregunta 5** (3.1 File format CSV) [Selección única]
Un proveedor envía archivos con estas características: encabezado en la primera fila, campos separados por `|`, textos entre comillas dobles que pueden contener `|`, el valor `N/A` representa un nulo, y las fechas vienen como `31/12/2026`.
¿Qué file format carga los archivos correctamente?
A. `TYPE = CSV FIELD_DELIMITER = '|' PARSE_HEADER = TRUE SKIP_HEADER = 1 NULL_IF = ('N/A') DATE_FORMAT = 'DD/MM/YYYY'`
B. `TYPE = CSV FIELD_DELIMITER = '|' SKIP_HEADER = 1 FIELD_OPTIONALLY_ENCLOSED_BY = '"' NULL_IF = ('N/A') DATE_FORMAT = 'DD/MM/YYYY'`
C. `TYPE = CSV RECORD_DELIMITER = '|' SKIP_HEADER = 1 ESCAPE = '"' EMPTY_FIELD_AS_NULL = 'N/A'`
D. `TYPE = CSV FIELD_DELIMITER = '"' SKIP_HEADER = 1 NULL_IF = ('N/A') DATE_FORMAT = 'MM/DD/YYYY'`

---

**Pregunta 6** (3.1 PARSE_HEADER) [Selección única]
Un ingeniero quiere cargar CSV cuyas columnas vienen en distinto orden según el archivo, mapeándolas por **nombre**. Define el file format `TYPE = CSV PARSE_HEADER = TRUE SKIP_HEADER = 1` y usa `MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE`. Recibe un error.
¿Cuál es la causa?
A. `MATCH_BY_COLUMN_NAME` no admite CSV en ningún caso.
B. Falta `ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE`.
C. `PARSE_HEADER = TRUE` ya usa la primera fila como encabezado y **no se puede combinar** con `SKIP_HEADER`; hay que quitar `SKIP_HEADER`.
D. Hay que usar `CASE_SENSITIVE`.

---

**Pregunta 7** (3.1 JSON) [Selección única]
El archivo `eventos.json` contiene un único array: `[{"id":1,...},{"id":2,...}, ... 200.000 objetos]`. Al cargarlo en una tabla con una columna VARIANT sin opciones especiales, se obtiene **una sola fila** con todo el array (o un error por el tamaño).
¿Qué opción hace que cada objeto sea una fila?
A. `STRIP_OUTER_ARRAY = TRUE` en el file format JSON.
B. `STRIP_NULL_VALUES = TRUE`.
C. `LATERAL FLATTEN` dentro del `COPY`.
D. `ALLOW_DUPLICATE = TRUE`.

---

**Pregunta 8** (3.1 Metadatos de carga) [Selección única]
El lunes se cargó `ventas_2026_11_01.csv`. El martes, el proveedor **corrige y vuelve a subir** el archivo con el **mismo nombre** (con otro contenido) y se ejecuta el mismo `COPY` sin `FORCE`.
¿Qué ocurre?
A. Se omite, porque ese nombre de archivo ya figura en los metadatos de carga.
B. Falla con un error de archivo duplicado.
C. Se carga solo la diferencia entre las dos versiones.
D. **Se carga**, porque Snowflake identifica cada archivo también por su ETag/hash: al cambiar el contenido, se considera un archivo nuevo (y puede haber filas duplicadas si no se limpió la carga anterior).

---

**Pregunta 9** (3.1 Metadatos de carga y DDL) [Selección única]
Un pipeline ejecuta todos los días `CREATE OR REPLACE TABLE raw.pedidos (...)` y después `COPY INTO raw.pedidos FROM @raw.st_pedidos/`. El stage conserva los archivos de los últimos 30 días, y el equipo nota que la tabla tiene los datos de **todos** esos días, repetidos cada día.
¿Por qué?
A. `COPY` siempre carga todos los archivos del stage.
B. `CREATE OR REPLACE` crea una **tabla nueva, sin metadatos de carga**, así que el `COPY` vuelve a cargar todos los archivos del stage. Conviene filtrar con `PATTERN`, usar `PURGE` o mover los archivos ya procesados.
C. Los metadatos de carga duran 1 día.
D. Es un error de Snowflake: los metadatos de carga son del stage, no de la tabla.

---

**Pregunta 10** (3.1 FORCE frente a LOAD_UNCERTAIN_FILES) [Seleccione 2 de 5]
Un stage tiene archivos de hace 3 meses que **nunca se cargaron**, junto con otros cargados hace 1 semana. Se quiere cargar los viejos sin volver a cargar los de la semana pasada.
¿Cuáles **dos** afirmaciones son correctas?
A. Por defecto, `COPY` puede **omitir** los archivos con `LAST_MODIFIED` de más de 64 días cuyo estado de carga no se conoce, porque se los considera "inciertos".
B. `FORCE = TRUE` carga solo los archivos inciertos.
C. `PURGE = TRUE` hace que se carguen los archivos inciertos.
D. Los metadatos de carga duran 14 días en un COPY masivo.
E. `LOAD_UNCERTAIN_FILES = TRUE` carga los archivos inciertos y sigue omitiendo los que tienen metadatos de carga recientes (los de la semana pasada).

---

**Pregunta 11** (3.1 Selección de archivos) [Selección única]
El stage tiene archivos como `ventas/2026/11/ventas_ar_001.csv.gz`, `ventas/2026/11/ventas_cl_001.csv.gz` y `ventas/2026/11/devoluciones_ar_001.csv.gz`. Hay que cargar **solo las ventas de Argentina**.
¿Qué cláusula corresponde?
A. `FILES = ('ventas_ar_*')`
B. `PATTERN = 'ventas_ar'`, que busca coincidencias exactas por prefijo.
C. `PATTERN = '.*ventas_ar_.*[.]csv[.]gz'`
D. `WHERE METADATA$FILENAME LIKE '%ventas_ar%'` dentro del COPY.

---

**Pregunta 12** (3.1 ON_ERROR) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre `ON_ERROR` son correctas?
A. `CONTINUE` omite el archivo completo cuando encuentra una fila con error.
B. El valor por defecto en un `COPY INTO <tabla>` masivo es `ABORT_STATEMENT`.
C. El valor por defecto en Snowpipe es `SKIP_FILE`.
D. `SKIP_FILE` carga las filas válidas y omite solo las inválidas.
E. `ON_ERROR` no se puede usar con archivos Parquet.

---

**Pregunta 13** (3.1 SKIP_FILE con porcentaje) [Selección única]
Se ejecuta un `COPY` con `ON_ERROR = 'SKIP_FILE_10%'` sobre dos archivos:
- `a.csv`: 1.000 filas, 50 con error (5%)
- `b.csv`: 1.000 filas, 150 con error (15%)

¿Qué resultado se obtiene?
A. Se cargan 950 filas de `a.csv` (las 50 inválidas se omiten) y `b.csv` se omite completo.
B. Se cargan las 2.000 filas.
C. Se omiten los dos archivos, porque los dos tienen errores.
D. Se cargan 950 filas de `a.csv` y 850 de `b.csv`.

---

**Pregunta 14** (3.1 VALIDATION_MODE) [Selección única]
Un ingeniero ejecuta un `COPY` sin transformaciones con `VALIDATION_MODE = RETURN_10_ROWS`. El tercer registro del primer archivo tiene una fecha inválida.
¿Qué devuelve?
A. Las 10 primeras filas válidas, saltando la inválida.
B. Las 10 primeras filas y carga el resto.
C. Todos los errores de todos los archivos.
D. Un **error** en el primer registro inválido, porque `RETURN_n_ROWS` valida y devuelve n filas solo si no encuentra errores. Para listar todos los errores se usa `RETURN_ERRORS`.

---

**Pregunta 15** (3.1 VALIDATE) [Selección única]
Ayer se ejecutó un `COPY` con `ON_ERROR = CONTINUE` (query ID `01b3...`) que cargó parcialmente la tabla `pagos`. Hoy, en **otra sesión**, se quieren ver las filas rechazadas por esa carga.
¿Qué consulta corresponde?
A. `SELECT * FROM TABLE(VALIDATE(pagos, JOB_ID => '_last'));`
B. `SELECT * FROM TABLE(VALIDATE(pagos, JOB_ID => '01b3...'));`
C. Volver a ejecutar el COPY con `VALIDATION_MODE = RETURN_ALL_ERRORS`.
D. `SELECT * FROM ACCOUNT_USAGE.LOAD_HISTORY WHERE status = 'REJECTED';`

---

**Pregunta 16** (3.1 Historial de carga) [Selección única]
Un auditor necesita el historial de todos los archivos cargados (con COPY y Snowpipe) en la tabla `raw.eventos` durante los **últimos 6 meses**, incluyendo cuántas filas tuvieron errores.
¿Qué fuente corresponde?
A. `TABLE(INFORMATION_SCHEMA.COPY_HISTORY(TABLE_NAME => 'EVENTOS', START_TIME => ...))`
B. `LIST @raw.st_eventos;`
C. `SNOWFLAKE.ACCOUNT_USAGE.COPY_HISTORY`, que conserva 365 días e incluye las cargas por COPY y por Snowpipe.
D. `ACCOUNT_USAGE.QUERY_HISTORY` filtrando por `COPY`.

---

**Pregunta 17** (3.1 Metadatos de archivo) [Selección única]
Hay que guardar en cada fila cargada **el nombre del archivo de origen** y **el número de fila dentro del archivo**, para trazabilidad.
¿Qué `COPY` lo logra?
A.
```sql
COPY INTO raw.ventas (archivo, fila_archivo, id, monto)
FROM (SELECT METADATA$FILENAME, METADATA$FILE_ROW_NUMBER, $1, $2 FROM @raw.st_ventas/)
FILE_FORMAT = (FORMAT_NAME = raw.ff_csv);
```
B. `COPY INTO raw.ventas FROM @raw.st_ventas INCLUDE_FILENAME = TRUE;`
C. `COPY INTO raw.ventas FROM @raw.st_ventas FILE_FORMAT = (FORMAT_NAME = raw.ff_csv) DETAILED_OUTPUT = TRUE;`
D. No se puede: hay que consultar `COPY_HISTORY` después.

---

**Pregunta 18** (3.1 Detección de esquema) [Selección única]
Un proveedor envía archivos Parquet con 120 columnas y, de vez en cuando, **agrega columnas nuevas**. El equipo no quiere escribir el DDL a mano ni modificar la tabla cada vez que cambia el esquema.
¿Qué combinación corresponde?
A. Una tabla con una sola columna VARIANT y `STRIP_OUTER_ARRAY = TRUE`.
B. Una tabla externa con `AUTO_REFRESH = TRUE`.
C. `PARSE_HEADER = TRUE` en un file format Parquet.
D. Crear la tabla con `USING TEMPLATE` a partir de `INFER_SCHEMA(...)`, activar `ENABLE_SCHEMA_EVOLUTION = TRUE` en la tabla y cargar con `MATCH_BY_COLUMN_NAME`.

---

**Pregunta 19** (3.1 Descarga) [Seleccione 2 de 5]
Un equipo tiene que exportar datos de Snowflake a un stage externo.
¿Cuáles **dos** afirmaciones son correctas?
A. `COPY INTO @stage` permite descargar en formato Avro y ORC.
B. Por defecto, `COPY INTO @stage` genera **un solo** archivo con encabezado.
C. Para descargar a **JSON**, la consulta tiene que devolver **una sola columna** de tipo VARIANT u OBJECT (por ejemplo, con `OBJECT_CONSTRUCT(*)`).
D. El tamaño por defecto de cada archivo descargado es de 5 GB.
E. Con `PARTITION BY` se generan carpetas o prefijos según una expresión (por ejemplo, por fecha) en la ubicación de destino.

---

**Pregunta 20** (3.1 Directory tables) [Selección única]
Un stage **externo** sobre S3 tiene un directory table. El equipo quiere (1) que el directory table se actualice solo cuando llegan PDF nuevos, sin ejecutar comandos a mano, y (2) que un task procese **solo los archivos nuevos**.
¿Qué configuración corresponde?
A. `DIRECTORY = (ENABLE = TRUE)` y un task que ejecute `LIST @stage` cada minuto.
B. `DIRECTORY = (ENABLE = TRUE AUTO_REFRESH = TRUE)` con notificaciones de eventos del bucket, más un **stream sobre el stage** (`CREATE STREAM ... ON STAGE ...`) que consuma el task.
C. Una tabla externa con `AUTO_REFRESH = TRUE` y una vista materializada encima.
D. Snowpipe con `AUTO_INGEST = TRUE` que cargue los PDF en una columna VARIANT.

---
---

# 🔑 Clave de respuestas — Tanda 1 (Módulo 3)

| # | Resp. | Explicación |
|---|---|---|
| 1 | **C** | Solo el **stage con nombre** admite grants a varios roles, carga a varias tablas y transformaciones. El de usuario es personal y el de tabla sirve solo para su tabla. |
| 2 | **A** | Los stages de tabla **no admiten transformaciones** en COPY. Es una limitación clásica. |
| 3 | **B, D** | Stage interno → `READ`/`WRITE`. Stage externo → `USAGE`. No hace falta ser propietario para ejecutar `PUT`. |
| 4 | **D** | Precedencia: **COPY > stage > tabla**. |
| 5 | **B** | `FIELD_OPTIONALLY_ENCLOSED_BY` maneja las comillas, `NULL_IF` el valor nulo y `DATE_FORMAT` el día/mes/año. `PARSE_HEADER` y `SKIP_HEADER` no se combinan. |
| 6 | **C** | `PARSE_HEADER` y `SKIP_HEADER` son **incompatibles**. |
| 7 | **A** | `STRIP_OUTER_ARRAY` convierte cada elemento del array externo en una fila. `FLATTEN` no se puede usar dentro de COPY. |
| 8 | **D** | Los metadatos de carga identifican el archivo por nombre **y por ETag/hash**: si el contenido cambia, se vuelve a cargar. |
| 9 | **B** | Los metadatos de carga son **de la tabla**; `CREATE OR REPLACE` los borra. Es una trampa típica. |
| 10 | **A, E** | Pasados los 64 días sin metadatos, los archivos son "inciertos" y se omiten. `LOAD_UNCERTAIN_FILES` los carga y respeta los metadatos existentes. `FORCE` carga **todo**. |
| 11 | **C** | `PATTERN` es una **expresión regular** sobre la ruta completa. `FILES` no admite comodines y el COPY no tiene `WHERE`. |
| 12 | **B, C** | Valores por defecto: COPY = `ABORT_STATEMENT`, Snowpipe = `SKIP_FILE`. `CONTINUE` salta filas, no archivos. `SKIP_FILE` omite el archivo entero. |
| 13 | **A** | `SKIP_FILE_10%` omite el archivo si sus errores **superan** el 10%. En los que no lo superan, se cargan las filas válidas. |
| 14 | **D** | `RETURN_n_ROWS` falla en el primer error. `RETURN_ERRORS` y `RETURN_ALL_ERRORS` listan todos. |
| 15 | **B** | `_last` es la última carga **de la sesión actual**. Para una ejecución anterior de otra sesión hay que usar su **query ID**. |
| 16 | **C** | Para 6 meses se necesita **ACCOUNT_USAGE.COPY_HISTORY** (365 días). La función de INFORMATION_SCHEMA cubre 14 días. |
| 17 | **A** | Las pseudocolumnas `METADATA$FILENAME` y `METADATA$FILE_ROW_NUMBER` se usan en el SELECT del COPY. |
| 18 | **D** | `INFER_SCHEMA` + `USING TEMPLATE` crea la tabla; `ENABLE_SCHEMA_EVOLUTION` agrega columnas nuevas al cargar con `MATCH_BY_COLUMN_NAME`. |
| 19 | **C, E** | La descarga admite **solo CSV, JSON y Parquet**. JSON requiere una sola columna VARIANT u OBJECT. `PARTITION BY` organiza la salida. Por defecto se generan **varios archivos de 16 MB**, sin encabezado. |
| 20 | **B** | `AUTO_REFRESH` con notificaciones de eventos mantiene el directory table al día, y un **stream sobre el stage** detecta los archivos nuevos para el task. |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×4 · D ×4
# Módulo 3 — Banco de preguntas ultra-difíciles (Tanda 2: P21–P40)
## Snowflake SnowPro Core COF-C03 · Dominio 3: Carga, descarga y conectividad (18%)
### Foco: 3.2 Ingesta automática

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 21** (3.2 Snowpipe en Azure) [Selección única]
Una empresa con cuenta en **Azure** quiere cargar automáticamente los archivos que llegan a un contenedor de Blob Storage. Creó el stage externo con storage integration y ejecutó `CREATE PIPE p_ventas AUTO_INGEST = TRUE AS COPY INTO ...;`, pero el pipe nunca se dispara.
¿Qué le falta?
A. Configurar en el contenedor una notificación hacia la cola SQS que muestra `SHOW PIPES`.
B. Cambiar a `AUTO_INGEST = FALSE` y llamar a la API REST.
C. Una API integration con `API_PROVIDER = azure_api_management`.
D. Configurar **Event Grid** hacia una Storage Queue, crear una **notification integration** (`TYPE = QUEUE`, `NOTIFICATION_PROVIDER = AZURE_STORAGE_QUEUE`) y referenciarla en el pipe con `INTEGRATION = '...'`.

---

**Pregunta 22** (3.2 Snowpipe en AWS) [Selección única]
En AWS se creó un pipe con `AUTO_INGEST = TRUE` sobre `s3://acme-raw/eventos/`. Para completar la configuración, el equipo de nube pregunta **a dónde** deben enviar las notificaciones de eventos del bucket.
¿Qué hay que hacer?
A. Ejecutar `SHOW PIPES` (o `DESC PIPE`), tomar el ARN de la columna `notification_channel` (la cola SQS que administra Snowflake) y configurarlo como destino de las notificaciones de eventos `ObjectCreated` del bucket.
B. Crear una notification integration de tipo `QUEUE` para S3, porque es obligatoria.
C. Configurar una Lambda que ejecute `COPY INTO` por cada archivo.
D. No hace falta nada más: `AUTO_INGEST = TRUE` configura el bucket automáticamente.

---

**Pregunta 23** (3.2 Archivos previos al pipe) [Seleccione 2 de 5]
Un pipe con auto-ingest se creó hoy. En el bucket ya había archivos de los **últimos 5 días** y otros de **hace 2 meses**, todos sin cargar.
¿Cuáles **dos** afirmaciones son correctas?
A. El pipe carga automáticamente todos los archivos que ya estaban en el bucket.
B. `ALTER PIPE ... REFRESH` pone en cola los archivos de los **últimos 7 días** que no se cargaron, así que cubre los de los últimos 5 días.
C. `ALTER PIPE ... REFRESH` carga los archivos sin límite de antigüedad.
D. Para los archivos de hace 2 meses, conviene un **`COPY INTO` manual** (con un warehouse), en lugar del pipe.
E. Hay que recrear el pipe con `FORCE = TRUE`.

---

**Pregunta 24** (3.2 Diagnóstico de Snowpipe) [Selección única]
Los archivos llegan al bucket, pero la tabla no recibe datos desde hace 3 horas. Antes de revisar la configuración de la nube, el ingeniero quiere saber si el pipe está pausado, si tiene archivos pendientes y cuál fue el último error.
¿Qué ejecuta?
A. `SHOW TASKS;`
B. `SELECT * FROM TABLE(VALIDATE(tabla, JOB_ID => '_last'));`
C. `SELECT SYSTEM$PIPE_STATUS('raw.p_eventos');`, que devuelve, entre otros, `executionState`, `pendingFileCount` y el último error.
D. `DESC STAGE raw.st_eventos;`

---

**Pregunta 25** (3.2 Comportamiento de Snowpipe) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre Snowpipe son correctas?
A. Snowpipe **no garantiza** que los archivos se carguen en el orden en que llegan.
B. Snowpipe usa el warehouse que se indica en `CREATE PIPE ... WAREHOUSE = ...`.
C. Snowpipe carga cada archivo en menos de un segundo después de su llegada.
D. `PURGE = TRUE` dentro del COPY del pipe borra los archivos del bucket después de cargarlos.
E. Snowpipe usa cómputo **serverless**, y su costo se ve en `PIPE_USAGE_HISTORY`. Muchos archivos muy chicos lo encarecen, porque cada archivo tiene un costo.

---

**Pregunta 26** (3.2 Modificar un pipe) [Selección única]
Hay que cambiar el file format que usa el `COPY` de un pipe en producción que procesa archivos continuamente.
¿Cuál es el procedimiento recomendado?
A. `ALTER PIPE p_ventas SET COPY_STATEMENT = '...';`
B. Pausar el pipe (`PIPE_EXECUTION_PAUSED = TRUE`), recrearlo con `CREATE OR REPLACE PIPE` con la nueva definición y reanudarlo. Hay que tener en cuenta que recrear el pipe **pierde su historial de carga**, así que conviene evitar que se vuelvan a cargar archivos ya procesados.
C. `ALTER PIPE p_ventas REFRESH FILE_FORMAT = ...;`
D. Cambiar el file format del stage, porque el pipe siempre usa el del stage.

---

**Pregunta 27** (3.2 Conector de Kafka) [Selección única]
Un equipo usa el conector de Kafka con el método basado en archivos, y los datos tardan varios minutos en verse en Snowflake. Necesitan latencia de **segundos**, sin escribir archivos intermedios.
¿Qué cambio corresponde?
A. Bajar `buffer.flush.time` a 1 segundo con el método basado en archivos.
B. Cambiar a un task con `SCHEDULE = '1 MINUTE'`.
C. Configurar el conector con `snowflake.ingestion.method = SNOWPIPE_STREAMING`.
D. Reemplazar el conector por una tabla externa sobre el topic.

---

**Pregunta 28** (3.2 Snowpipe Streaming) [Selección única]
Una aplicación Java usa el SDK de Snowpipe Streaming. Después de un reinicio, quiere **retomar exactamente** desde el último registro confirmado en Snowflake, sin duplicar ni perder datos.
¿Qué mecanismo usa?
A. Los metadatos de carga de 14 días del pipe.
B. `SYSTEM$PIPE_STATUS`.
C. Un stream sobre la tabla destino.
D. Los **offset tokens** por **canal**: la aplicación consulta el último offset confirmado del canal y reanuda desde ahí.

---

**Pregunta 29** (3.2 Streams: UPDATE) [Seleccione 2 de 5]
Se crea un stream estándar sobre `CLIENTES`. Luego se ejecuta `UPDATE clientes SET ciudad = 'Rosario' WHERE id = 7;` y se consulta el stream.
¿Cuáles **dos** afirmaciones son correctas?
A. El cambio aparece como **dos filas**: una con `METADATA$ACTION = 'DELETE'` (el valor anterior) y otra con `METADATA$ACTION = 'INSERT'` (el valor nuevo).
B. El cambio aparece como una sola fila con `METADATA$ACTION = 'UPDATE'`.
C. Las dos filas tienen `METADATA$ISUPDATE = TRUE`.
D. Un stream `APPEND_ONLY` mostraría las dos filas.
E. El stream guarda una copia completa de la tabla en cada cambio.

---

**Pregunta 30** (3.2 Offset del stream) [Selección única]
Sobre el stream `st_ord` se ejecuta, en este orden:
1. `SELECT * FROM st_ord;` (devuelve 500 filas)
2. `BEGIN; INSERT INTO hist SELECT * FROM st_ord; ROLLBACK;`
3. `SELECT COUNT(*) FROM st_ord;`

¿Cuántas filas devuelve el paso 3?
A. 0, porque el `INSERT` consumió el stream.
B. 500, porque un `SELECT` no hace avanzar el offset, y el `INSERT` se revirtió con `ROLLBACK`, así que el offset tampoco avanzó.
C. 0, porque el `SELECT` del paso 1 vació el stream.
D. 1.000, porque el `ROLLBACK` duplica los registros.

---

**Pregunta 31** (3.2 Varios consumidores) [Selección única]
Dos tasks distintos, `t_auditoria` y `t_dwh`, leen **el mismo stream** `st_pagos` y cada uno inserta en su propia tabla. El equipo nota que, según cuál se ejecute primero, el otro casi nunca recibe datos.
¿Cuál es la solución?
A. Crear **un stream por consumidor** sobre `PAGOS` (`st_pagos_auditoria` y `st_pagos_dwh`), porque cada DML que consume un stream hace avanzar su offset para todos sus lectores.
B. Ejecutar los dos tasks en la misma transacción para siempre.
C. Usar `SHOW_INITIAL_ROWS = TRUE`.
D. Subir `MAX_DATA_EXTENSION_TIME_IN_DAYS`.

---

**Pregunta 32** (3.2 Stream vencido) [Selección única]
La tabla `LOGS` tiene `DATA_RETENTION_TIME_IN_DAYS = 1` y `MAX_DATA_EXTENSION_TIME_IN_DAYS` con su valor por defecto. Sobre ella hay un stream que **nadie consumió en 20 días**.
¿Qué ocurre?
A. Nada: los streams no vencen.
B. El stream devuelve solo los cambios del último día.
C. Snowflake extiende la retención indefinidamente mientras el stream exista.
D. El stream quedó **stale** (vencido): Snowflake extiende la retención para los streams sin consumir, pero solo hasta `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 días por defecto). Pasado ese límite el stream deja de ser utilizable y hay que recrearlo.

---

**Pregunta 33** (3.2 Carga inicial con streams) [Selección única]
Se crea un stream sobre una tabla que **ya tiene 10 millones de filas**, y el pipeline necesita procesar esas filas existentes **y** después los cambios nuevos, con el mismo código.
¿Qué opción corresponde?
A. `CREATE STREAM st ON TABLE t APPEND_ONLY = TRUE;`
B. `CREATE STREAM st ON TABLE t AT (OFFSET => -999999);`
C. `CREATE STREAM st ON TABLE t SHOW_INITIAL_ROWS = TRUE;`: la primera lectura devuelve las filas existentes como INSERT, y después solo los cambios.
D. No se puede: hay que hacer una carga inicial aparte.

---

**Pregunta 34** (3.2 Privilegios de tasks) [Selección única]
El rol `ETL_OWNER` creó y reanudó (`RESUME`) un task con warehouse. `SHOW TASKS` muestra `state = started`, pero `TASK_HISTORY` registra fallos de privilegios en cada ejecución. El rol tiene `USAGE` sobre el warehouse y los privilegios sobre las tablas.
¿Qué le falta al rol propietario?
A. `OWNERSHIP` sobre el warehouse.
B. El privilegio **`EXECUTE TASK`** a nivel de cuenta, que necesita el rol propietario para que el task se ejecute.
C. `MONITOR` sobre el task.
D. `CREATE PIPE` en el esquema.

---

**Pregunta 35** (3.2 Tasks serverless) [Seleccione 2 de 5]
Un equipo quiere convertir un task que se ejecuta cada 2 minutos (y dura unos 10 segundos) en un **task serverless**, para no pagar el mínimo de 60 segundos ni el tiempo inactivo del warehouse.
¿Cuáles **dos** acciones o afirmaciones son correctas?
A. Hay que crear un warehouse de tamaño `SERVERLESS`.
B. Se **omite** el parámetro `WAREHOUSE` en el `CREATE TASK` (opcionalmente con `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE`).
C. Los tasks serverless no consumen créditos.
D. Los tasks serverless solo admiten `SCHEDULE` con CRON.
E. El rol propietario necesita el privilegio de cuenta **`EXECUTE MANAGED TASK`**, y el costo se ve en `SERVERLESS_TASK_HISTORY`.

---

**Pregunta 36** (3.2 Grafos de tasks) [Selección única]
Un grafo tiene la raíz `t_root` (con horario) y las tasks hijas `t_a` y `t_b`. Todo está en ejecución. Un ingeniero intenta `ALTER TASK t_b MODIFY AS ...;` y recibe un error.
¿Qué tiene que hacer?
A. **Suspender la raíz** (`ALTER TASK t_root SUSPEND;`), modificar `t_b` y volver a activar el grafo (por ejemplo, con `SYSTEM$TASK_DEPENDENTS_ENABLE('t_root')`).
B. Suspender solo `t_b`, porque las hijas son independientes de la raíz.
C. Recrear todo el grafo con `CREATE OR REPLACE`.
D. Usar `EXECUTE TASK t_b` con la nueva definición.

---

**Pregunta 37** (3.2 Finalizer task) [Selección única]
Un grafo de 12 tasks carga datos. El equipo quiere que, **siempre** al terminar el grafo (haya fallado o no alguna task), se ejecute una limpieza de las tablas temporales y se envíe un aviso.
¿Qué corresponde?
A. Agregar una task hija con `AFTER` de todas las demás.
B. Una alerta sobre `TASK_HISTORY` cada 5 minutos.
C. Poner `SUSPEND_TASK_AFTER_NUM_FAILURES = 0`.
D. Crear una **finalizer task** asociada a la raíz (`FINALIZE = t_root`), que se ejecuta siempre al terminar el grafo, aunque haya habido fallos.

---

**Pregunta 38** (3.2 Parámetros de tasks) [Seleccione 2 de 5]
Un task que corre cada 5 minutos a veces tarda 8 minutos, y otras veces falla durante horas por un problema del origen, consumiendo créditos inútilmente.
¿Cuáles **dos** parámetros abordan esos problemas?
A. `MAX_CONCURRENCY_LEVEL = 1` en el task.
B. `AUTO_SUSPEND = 300` en el task.
C. `ALLOW_OVERLAPPING_EXECUTION` (en la raíz), que controla si puede empezar una nueva ejecución mientras la anterior sigue en curso. Por defecto es `FALSE`: no se superponen.
D. `SUSPEND_TASK_AFTER_NUM_FAILURES = n`, que suspende el task después de n fallos consecutivos.
E. `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` en el stream.

---

**Pregunta 39** (3.2 Dynamic tables y DML) [Selección única]
Un analista intenta corregir un valor con `UPDATE dt_ventas_diarias SET total = 0 WHERE fecha = '2026-11-01';`, donde `dt_ventas_diarias` es una dynamic table.
¿Qué ocurre y qué debería hacer?
A. El `UPDATE` se aplica y se mantiene en los refrescos siguientes.
B. El `UPDATE` se aplica, pero el siguiente refresco lo sobrescribe.
C. Falla: las dynamic tables **no admiten DML directo**, porque su contenido lo define su consulta. Hay que corregir los datos en las tablas base (o cambiar la consulta) y refrescar.
D. Falla solo si `REFRESH_MODE = FULL`.

---

**Pregunta 40** (3.2 Elegir el patrón) [Selección única]
Hay que mantener `DIM_CLIENTE` como **SCD Tipo 2**: cuando cambia la dirección de un cliente en `STG_CLIENTE`, se **cierra** la fila vigente (con `fecha_fin` y `es_actual = FALSE`) y se **inserta** una versión nueva, conservando todo el historial.
¿Qué patrón es el más adecuado?
A. Una dynamic table con `TARGET_LAG = '10 minutes'` sobre `STG_CLIENTE`.
B. Un **stream** sobre `STG_CLIENTE` y un **task** que ejecute un `MERGE` que cierre las versiones vigentes e inserte las nuevas (o UPDATE + INSERT en una transacción).
C. Una vista materializada con `GROUP BY cliente_id`.
D. Time Travel con `AT(OFFSET => ...)`, sin guardar el historial.

---
---

# 🔑 Clave de respuestas — Tanda 2 (Módulo 3)

| # | Resp. | Explicación |
|---|---|---|
| 21 | **D** | En **Azure** (y en GCP), el auto-ingest requiere una **notification integration** y Event Grid (o Pub/Sub). En S3 se usa la SQS de Snowflake. |
| 22 | **A** | En S3, el destino es la **cola SQS** que muestra `notification_channel` en `SHOW PIPES`. No hace falta una notification integration. |
| 23 | **B, D** | `REFRESH` cubre los últimos **7 días**. Para archivos más antiguos se usa un COPY manual. El pipe solo reacciona a eventos nuevos. |
| 24 | **C** | `SYSTEM$PIPE_STATUS` devuelve el estado de ejecución, los archivos pendientes y los errores. |
| 25 | **A, E** | Snowpipe es serverless, **no garantiza el orden** y tarda alrededor de un minuto. `PURGE` no se admite en un pipe. |
| 26 | **B** | La definición del COPY de un pipe no se puede modificar: hay que **recrearlo**. Al recrearlo se pierde su historial de carga y hay riesgo de duplicados. |
| 27 | **C** | `SNOWPIPE_STREAMING` inserta filas con latencia de segundos, sin archivos intermedios. |
| 28 | **D** | Los **offset tokens por canal** permiten procesamiento exactly-once y retomar exactamente donde quedó. |
| 29 | **A, C** | Un UPDATE se registra como un par DELETE + INSERT, las dos filas con `ISUPDATE = TRUE`. Un stream APPEND_ONLY solo registra los INSERT. |
| 30 | **B** | El offset avanza **solo con un DML confirmado**. Un SELECT y un ROLLBACK no lo mueven. |
| 31 | **A** | **Un stream por consumidor.** Si comparten el stream, el primer DML lo vacía para el otro. |
| 32 | **D** | La extensión automática llega hasta `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 por defecto). A los 20 días el stream está vencido (stale). |
| 33 | **C** | `SHOW_INITIAL_ROWS = TRUE` devuelve el contenido existente en la primera lectura. |
| 34 | **B** | El rol propietario necesita **`EXECUTE TASK`** (privilegio de cuenta). |
| 35 | **B, E** | Un task serverless se crea **sin `WAREHOUSE`** y requiere **`EXECUTE MANAGED TASK`**. Consume créditos serverless (visibles en `SERVERLESS_TASK_HISTORY`). |
| 36 | **A** | Para modificar una task del grafo hay que **suspender la raíz**. `SYSTEM$TASK_DEPENDENTS_ENABLE` vuelve a activar todo. |
| 37 | **D** | La **finalizer task** se ejecuta siempre al final del grafo, incluso si hubo fallos. Una task hija con `AFTER` no se ejecuta si falla alguna task previa. |
| 38 | **C, D** | `ALLOW_OVERLAPPING_EXECUTION` (por defecto `FALSE`) evita ejecuciones superpuestas, y `SUSPEND_TASK_AFTER_NUM_FAILURES` corta los fallos repetidos. Los tasks no tienen `AUTO_SUSPEND` ni `MAX_CONCURRENCY_LEVEL`. |
| 39 | **C** | Las dynamic tables **no admiten DML** directo: se corrigen las tablas base o la consulta. |
| 40 | **B** | SCD2 necesita lógica imperativa (cerrar y abrir versiones): stream + task + MERGE. Una dynamic table es un único SELECT declarativo y no conserva el historial de esta forma. |

**Distribución de respuestas (selección única):** A ×3 · B ×4 · C ×4 · D ×4
# Módulo 3 — Banco de preguntas ultra-difíciles (Tanda 3: P41–P60)
## Snowflake SnowPro Core COF-C03 · Dominio 3: Carga, descarga y conectividad (18%)
### Foco: 3.3 Conectores e integraciones + escenarios combinados del dominio

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 41** (3.3 Drivers) [Selección única]
Un equipo desarrolla una **API web en Node.js** que tiene que ejecutar consultas parametrizadas en Snowflake con alto rendimiento y manejo de conexiones.
¿Qué componente es el adecuado?
A. El driver de Snowflake para Node.js.
B. El conector de Spark.
C. SnowCD.
D. Una storage integration.

---

**Pregunta 42** (3.3 SQL API) [Selección única]
Una función serverless en un entorno muy restringido **no permite instalar ningún driver ni librería**, pero sí puede hacer llamadas HTTPS. Tiene que ejecutar SQL en Snowflake y consultar el estado de las sentencias largas.
¿Qué opción corresponde?
A. El driver ODBC.
B. SnowSQL empaquetado dentro de la función.
C. La **SQL API** de Snowflake (REST, `/api/v2/statements`), autenticándose por ejemplo con key-pair (JWT) u OAuth.
D. El conector de Kafka.

---

**Pregunta 43** (3.3 Conector de Spark) [Seleccione 2 de 5]
Un equipo usa Spark (Databricks o EMR) con el **conector de Snowflake para Spark** para leer tablas grandes, filtrarlas y agregarlas.
¿Cuáles **dos** afirmaciones son correctas?
A. El conector siempre copia la tabla completa al clúster de Spark antes de filtrar.
B. El conector puede hacer **query push-down**: traduce los filtros, proyecciones y agregaciones a SQL y los ejecuta en Snowflake, de modo que viaja menos información.
C. El conector de Spark reemplaza a los warehouses: el cómputo de Snowflake no se factura.
D. Las consultas que el conector envía a Snowflake se ejecutan en un **warehouse** de Snowflake, que consume créditos.
E. El conector de Spark solo puede escribir en Snowflake, no leer.

---

**Pregunta 44** (3.3 Conector de Kafka) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre el **conector de Kafka** son correctas?
A. En el modo basado en archivos (Snowpipe), el conector escribe archivos en un **stage interno** y usa **pipes** para cargarlos en las tablas destino.
B. El conector de Kafka requiere una storage integration hacia el clúster de Kafka.
C. El conector se ejecuta dentro de un warehouse de Snowflake.
D. En el modo Snowpipe Streaming, el conector también escribe archivos intermedios en S3.
E. En el modo **Snowpipe Streaming**, el conector inserta filas directamente en las tablas, sin stage intermedio, y con menor latencia.

---

**Pregunta 45** (3.3 Configurar la storage integration en AWS) [Selección única]
El ACCOUNTADMIN ejecutó `CREATE STORAGE INTEGRATION s3_int ... STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::111122223333:role/sf_role' ...`. Al crear un stage con esa integración y ejecutar `LIST`, recibe un error de acceso denegado.
¿Qué paso falta?
A. Agregar las claves `AWS_KEY_ID` y `AWS_SECRET_KEY` a la integración.
B. Volver a crear la integración con `ENABLED = FALSE`.
C. Otorgar `USAGE` sobre el bucket a PUBLIC.
D. Ejecutar `DESC INTEGRATION s3_int;`, tomar `STORAGE_AWS_IAM_USER_ARN` y `STORAGE_AWS_EXTERNAL_ID` y configurarlos en la **trust policy** del rol IAM `sf_role` en AWS.

---

**Pregunta 46** (3.3 Privilegios de integraciones) [Seleccione 2 de 5]
El ingeniero de datos (rol `DATA_ENG`, sin ACCOUNTADMIN) tiene que crear stages externos que usen la integración `s3_int`, creada por el ACCOUNTADMIN.
¿Cuáles **dos** afirmaciones son correctas?
A. `DATA_ENG` puede usar cualquier integración sin grants, porque son objetos públicos.
B. Crear integraciones requiere el privilegio de cuenta `CREATE INTEGRATION` (que tiene ACCOUNTADMIN por defecto). Son objetos **de cuenta**, no de esquema.
C. Para crear un stage que use `s3_int`, `DATA_ENG` necesita `USAGE` sobre la integración (además de `CREATE STAGE` en el esquema).
D. Cada stage externo necesita su propia storage integration.
E. Las storage integrations son objetos de esquema y se otorgan con `GRANT ... ON SCHEMA`.

---

**Pregunta 47** (3.3 Ubicaciones permitidas y bloqueadas) [Selección única]
```sql
CREATE STORAGE INTEGRATION s3_int ...
  STORAGE_ALLOWED_LOCATIONS = ('s3://acme-raw/')
  STORAGE_BLOCKED_LOCATIONS = ('s3://acme-raw/rrhh/');
```
Un ingeniero crea `CREATE STAGE st_rrhh URL = 's3://acme-raw/rrhh/nomina/' STORAGE_INTEGRATION = s3_int;`.
¿Qué ocurre?
A. Se crea y funciona, porque `s3://acme-raw/` está permitido.
B. Falla (o el acceso se deniega), porque la ubicación está dentro de una ruta **bloqueada**, y la lista de bloqueo tiene prioridad sobre la de permitidos.
C. Se crea, pero solo se puede escribir, no leer.
D. Se crea, y la lista de bloqueo solo se aplica a ACCOUNTADMIN.

---

**Pregunta 48** (3.3 Reutilizar integraciones) [Selección única]
La integración `s3_int` tiene `STORAGE_ALLOWED_LOCATIONS = ('s3://acme-raw/ventas/')`. El equipo quiere crear tres stages: `s3://acme-raw/ventas/2025/`, `s3://acme-raw/ventas/2026/` y `s3://acme-raw/ventas/devoluciones/`.
¿Qué es correcto?
A. Los tres stages pueden usar la **misma** integración, porque están dentro de una ubicación permitida.
B. Hay que crear una integración por stage.
C. Solo se puede crear un stage por integración.
D. Hay que agregar cada subruta a `STORAGE_ALLOWED_LOCATIONS`.

---

**Pregunta 49** (3.3 Storage integration en Azure) [Selección única]
Después de crear una storage integration con `STORAGE_PROVIDER = 'AZURE'` y `AZURE_TENANT_ID = '...'`, el stage devuelve un error de autorización.
¿Qué falta, típicamente?
A. Configurar una cola SQS.
B. Agregar una clave SAS a la integración.
C. Ejecutar `DESC INTEGRATION`, abrir la **`AZURE_CONSENT_URL`** para dar consentimiento a la aplicación de Snowflake en el tenant, y asignar a esa aplicación (la que indica `AZURE_MULTI_TENANT_APP_NAME`) un rol con acceso al contenedor de almacenamiento.
D. Crear una API integration de tipo Azure.

---

**Pregunta 50** (3.3 External functions) [Selección única]
Un equipo quiere llamar desde SQL a un modelo de scoring expuesto en **AWS API Gateway** con una **external function** (`CREATE EXTERNAL FUNCTION ...`).
¿Qué integración necesita?
A. Una storage integration.
B. Una notification integration de tipo WEBHOOK.
C. Una security integration de tipo OAUTH.
D. Una **API integration** con `API_PROVIDER = aws_api_gateway`, `API_AWS_ROLE_ARN` y `API_ALLOWED_PREFIXES` con la URL del endpoint.

---

**Pregunta 51** (3.3 External access) [Selección única]
Una UDF de **Python** tiene que llamar con `requests` a la API REST de un proveedor de cotizaciones (`api.cotizaciones.com`) usando un token, sin pasar por API Gateway.
¿Qué mecanismo corresponde?
A. Una external function con una API integration.
B. Una **external access integration** que referencie una network rule de salida (`MODE = EGRESS`, `TYPE = HOST_PORT`, `VALUE_LIST = ('api.cotizaciones.com')`) y un **secret** con el token, y asignarla a la UDF con `EXTERNAL_ACCESS_INTEGRATIONS = (...)`.
C. Una network policy que permita `api.cotizaciones.com`.
D. Una storage integration hacia la API.

---

**Pregunta 52** (3.3 Componentes de external access) [Seleccione 3 de 5]
¿Qué **tres** componentes forman parte de la configuración para que un procedimiento de Python acceda a un servicio externo con autenticación?
A. Una **network rule** con `MODE = EGRESS`.
B. Una **storage integration**.
C. Un **secret** con las credenciales.
D. La cláusula `EXTERNAL_ACCESS_INTEGRATIONS` (y `SECRETS`) en la definición del procedimiento.
E. Una **network policy** asignada al usuario que ejecuta el procedimiento.

---

**Pregunta 53** (3.3 Integración con Git) [Selección única]
Un equipo quiere que Snowflake lea scripts SQL de su repositorio **privado** de GitHub y ejecutarlos con `EXECUTE IMMEDIATE FROM`.
¿Qué secuencia es correcta?
A. `CREATE STORAGE INTEGRATION ... STORAGE_PROVIDER = 'GITHUB'` y un stage externo.
B. Una external function que llame a la API de GitHub.
C. Crear un **secret** con el token, una **API integration** con `API_PROVIDER = git_https_api`, `API_ALLOWED_PREFIXES` y `ALLOWED_AUTHENTICATION_SECRETS`, y después `CREATE GIT REPOSITORY ... ORIGIN = '<url>' API_INTEGRATION = ... GIT_CREDENTIALS = ...`.
D. Una network rule `HOST_PORT` hacia `github.com` y nada más.

---

**Pregunta 54** (3.3 Repositorio Git) [Selección única]
Un ingeniero hizo *push* de un cambio a la rama `main` en GitHub. En Snowflake, `EXECUTE IMMEDIATE FROM @repo_etl/branches/main/deploy.sql;` sigue ejecutando la versión anterior.
¿Qué tiene que hacer?
A. Ejecutar `ALTER GIT REPOSITORY repo_etl FETCH;` para traer los cambios más recientes al clon de Snowflake.
B. Recrear la API integration.
C. Esperar 24 horas a la sincronización automática.
D. Ejecutar `PUT` del archivo al repositorio.

---

**Pregunta 55** (3.3 Notificación de errores) [Selección única]
Un equipo de operaciones quiere recibir en **AWS SNS** un mensaje cada vez que el pipe `p_ventas` encuentra errores al cargar un archivo, sin tener que consultar el historial.
¿Qué configuración corresponde?
A. Una alerta que consulte `COPY_HISTORY` cada hora.
B. Un resource monitor con `NOTIFY`.
C. Una storage integration con `ERROR_NOTIFICATION = TRUE`.
D. Una **notification integration** de tipo `QUEUE` hacia SNS (con `DIRECTION = OUTBOUND`), asignada al pipe con `ERROR_INTEGRATION = <integración>`.

---

**Pregunta 56** (Escenario combinado 3.1 + 3.2 + 3.3) [Selección única]
Un minorista recibe archivos CSV de proveedores en `s3://acme-landing/` a cualquier hora. Requisitos: (1) sin credenciales de AWS en Snowflake, (2) carga automática al minuto de llegar el archivo, sin warehouses encendidos, (3) aviso en SNS si un archivo falla y (4) las filas inválidas no deben frenar el resto del archivo.
¿Qué diseño cumple todo?
A. Stage externo con `CREDENTIALS = (...)`, un task cada minuto con `COPY` y `ON_ERROR = ABORT_STATEMENT`.
B. **Storage integration** + stage externo + **pipe con `AUTO_INGEST = TRUE`** (con la SQS en las notificaciones del bucket) cuyo COPY use `ON_ERROR = CONTINUE`, y `ERROR_INTEGRATION` hacia una notification integration de SNS.
C. Snowpipe Streaming con el SDK de Java leyendo los archivos de S3.
D. Una tabla externa con `AUTO_REFRESH = TRUE` y una alerta diaria.

---

**Pregunta 57** (Escenario combinado: datos no estructurados) [Selección única]
Llegan contratos en PDF a un bucket de S3. Hay que extraer automáticamente su texto con `AI_PARSE_DOCUMENT` **a medida que llegan** y guardarlo en una tabla.
¿Qué diseño es el más adecuado?
A. Snowpipe con `AUTO_INGEST = TRUE` cargando los PDF en una columna VARIANT.
B. Un COPY con `FILE_FORMAT = (TYPE = PDF)`.
C. Storage integration + stage externo con `DIRECTORY = (ENABLE = TRUE AUTO_REFRESH = TRUE)` y notificaciones de eventos + **stream sobre el stage** + **task** con `WHEN SYSTEM$STREAM_HAS_DATA(...)` que aplique `AI_PARSE_DOCUMENT` a los archivos nuevos e inserte el resultado.
D. Una tabla externa sobre los PDF con una vista materializada.

---

**Pregunta 58** (Escenario combinado: elegir el método de ingesta) [Selección única]
Una empresa tiene tres fuentes:
1. Un backfill **único** de 4 TB en 20.000 archivos Parquet ya disponibles en S3.
2. Un proveedor que deja archivos JSON **de forma irregular** en un bucket, y se necesitan disponibles en unos minutos.
3. Sensores IoT que publican **200.000 eventos por segundo** en Kafka, y se necesitan disponibles en segundos.

¿Qué combinación es la correcta?
A. 1 = Snowpipe, 2 = COPY INTO, 3 = tabla externa
B. 1 = Snowpipe Streaming, 2 = Snowpipe, 3 = COPY INTO
C. 1 = tabla externa, 2 = Snowpipe Streaming, 3 = Snowpipe
D. 1 = **COPY INTO** con un warehouse dimensionado para la carga, 2 = **Snowpipe con auto-ingest**, 3 = **Snowpipe Streaming** (conector de Kafka)

---

**Pregunta 59** (Escenario combinado: descarga a un tercero) [Selección única]
Hay que entregar todos los días un archivo Parquet a un **socio** en **su propio** bucket de S3 (otra cuenta de AWS), sin manejar credenciales del socio en Snowflake.
¿Qué diseño corresponde?
A. Crear una **storage integration** con un rol IAM (en la cuenta del socio, o con acceso cruzado configurado) que tenga permiso de escritura en su bucket, con su ruta en `STORAGE_ALLOWED_LOCATIONS`. Después, un task diario que ejecute `COPY INTO 's3://bucket-socio/entregas/' STORAGE_INTEGRATION = ... FROM (...) FILE_FORMAT = (TYPE = PARQUET)` (o el COPY hacia un stage externo con esa integración).
B. `GET` desde un stage interno hacia el bucket del socio.
C. Compartir la tabla con un share directo, porque los shares escriben en S3.
D. Snowpipe en sentido inverso, con `AUTO_INGEST = TRUE`.

---

**Pregunta 60** (Escenario combinado: privilegios para un stage externo) [Seleccione 2 de 5]
El rol `ETL` tiene que **crear** el stage externo `raw.st_s3` usando la integración existente `s3_int`, y después cargar desde él.
¿Qué **dos** privilegios necesita como mínimo (además de `USAGE` sobre la base de datos y el esquema)?
A. `USAGE` sobre la integración `s3_int`.
B. `OWNERSHIP` sobre la integración `s3_int`.
C. El privilegio de cuenta `CREATE INTEGRATION`.
D. `READ` y `WRITE` sobre el bucket desde Snowflake.
E. `CREATE STAGE` sobre el esquema `raw`.

---
---

# 🔑 Clave de respuestas — Tanda 3 (Módulo 3)

| # | Resp. | Explicación |
|---|---|---|
| 41 | **A** | Para una aplicación en un lenguaje concreto se usa el **driver** de ese lenguaje (Node.js, JDBC, ODBC, Python, Go, .NET). |
| 42 | **C** | Sin poder instalar drivers, la opción es la **SQL API (REST)**. |
| 43 | **B, D** | El conector de Spark hace **push-down** a Snowflake, y esas consultas se ejecutan en un warehouse que consume créditos. |
| 44 | **A, E** | En modo Snowpipe usa un stage interno y pipes; en modo Snowpipe Streaming inserta filas directamente. |
| 45 | **D** | La relación de confianza se completa en AWS con el **ARN del usuario IAM y el External ID** que muestra `DESC INTEGRATION`. |
| 46 | **B, C** | Crear integraciones requiere `CREATE INTEGRATION` (son objetos de cuenta). Usarlas en un stage requiere `USAGE` sobre la integración. Una misma integración sirve para varios stages. |
| 47 | **B** | `STORAGE_BLOCKED_LOCATIONS` tiene prioridad sobre las permitidas. |
| 48 | **A** | Una integración cubre cualquier stage **dentro** de sus ubicaciones permitidas. |
| 49 | **C** | En Azure se da consentimiento con `AZURE_CONSENT_URL` y se asigna un rol de almacenamiento a la aplicación multi-tenant de Snowflake. |
| 50 | **D** | Las **external functions** requieren una **API integration** (con API Gateway, API Management o Google API Gateway). |
| 51 | **B** | Para que una UDF o un procedimiento llame directamente a una API externa se usa una **external access integration** (network rule de salida + secret). |
| 52 | **A, C, D** | External access = network rule `EGRESS` + secret + `EXTERNAL_ACCESS_INTEGRATIONS`/`SECRETS` en la función. Las network policies controlan el **ingreso** de usuarios. |
| 53 | **C** | La integración con Git usa una API integration `git_https_api` + secret + `CREATE GIT REPOSITORY`. |
| 54 | **A** | El repositorio en Snowflake es un clon de solo lectura: hay que hacer **`FETCH`** para traer los cambios. |
| 55 | **D** | Los errores de pipes (y de tasks) se notifican con `ERROR_INTEGRATION` y una notification integration de tipo `QUEUE`. |
| 56 | **B** | Storage integration (sin credenciales), Snowpipe con auto-ingest (serverless), `ON_ERROR = CONTINUE` (las filas inválidas no frenan el archivo) y `ERROR_INTEGRATION` (aviso en SNS). |
| 57 | **C** | Directory table con `AUTO_REFRESH` + stream sobre el stage + task + `AI_PARSE_DOCUMENT` es el patrón para datos no estructurados. COPY no carga PDF. |
| 58 | **D** | Backfill masivo → COPY. Archivos irregulares → Snowpipe. Filas de alta frecuencia → Snowpipe Streaming. |
| 59 | **A** | La descarga directa a una URL (o a un stage externo) usa una **storage integration** con permiso de escritura. GET solo descarga a la máquina local, y los shares no escriben en S3. |
| 60 | **A, E** | Se necesita `USAGE` sobre la integración y `CREATE STAGE` en el esquema. No hace falta ser propietario de la integración ni el privilegio para crear integraciones. |

**Distribución de respuestas (selección única):** A ×4 · B ×3 · C ×4 · D ×4