Abajo va el complemento en Markdown, listo para pegar.

Ojo: este complemento lo escribí de memoria, sin verificarlo en la documentación de Snowflake. Antes de estudiarlo, contrasta sobre todo:

Límites: el tamaño máximo de un valor VARIANT (históricamente 16 MB; Snowflake lo amplió), el intervalo mínimo de SCHEDULE en tasks y el máximo de tasks por grafo.
Costos: el modelo de facturación de Snowpipe y de Snowpipe Streaming, que cambió recientemente.
Snowpipe Streaming: los nombres de la arquitectura nueva (high-performance) y del SDK.
Detalles de sintaxis: las opciones de INCLUDE_METADATA, las de ENABLE_SCHEMA_EVOLUTION y la lista de formatos admitidos en descarga.
MARKDOWN

# Módulo 3 — Complemento: temas faltantes para el examen COF-C03

> **Peso del dominio:** **18%**.
> **Corrección de alcance:** según la guía, **Tasks y Dynamic Tables** pertenecen al **3.2 (ingesta automática)**, no al 3.1.
> 3.1 = file formats, stages (internos, externos, SSE, directory tables), COPY INTO, manejo de errores.
> 3.2 = Snowpipe, Snowpipe Streaming, Streams, Tasks, Dynamic Tables (Openflow no se evalúa).
> 3.3 = drivers, conectores, storage integration, API integration, integración con Git.

---

## 3.1 (complemento) Carga y descarga: lo que faltaba

### Stages internos: limitaciones de cada tipo

| Característica | User stage `@~` | Table stage `@%tabla` | Named internal stage `@stage` |
|---|---|---|---|
| Se crea | Automáticamente para cada usuario | Automáticamente para cada tabla | `CREATE STAGE` |
| Quién accede | **Solo ese usuario** | Usuarios con privilegios sobre **la tabla** | Roles con `READ` / `WRITE` sobre el stage |
| Se puede otorgar a otros roles | No | **No** | **Sí** |
| Se puede modificar o eliminar | No | No (se elimina con la tabla) | Sí |
| File format propio | No | Sí (el de la tabla) | Sí |
| **Transformaciones en COPY** | Sí | **No** | Sí |
| Carga a varias tablas | Sí | **No** (solo a esa tabla) | Sí |
| Uso típico | Archivos personales | Carga puntual a una tabla | **Producción y equipos** (recomendado) |

**Privilegios de stage:** stage interno → `READ` (leer, GET, COPY) y `WRITE` (PUT, REMOVE). Stage externo → `USAGE`.

```sql
GRANT READ, WRITE ON STAGE raw.load_stage TO ROLE etl;
GRANT USAGE ON STAGE raw.ext_stage TO ROLE etl;
REMOVE @raw.load_stage/old/ PATTERN = '.*2024.*';   -- borrar archivos del stage
Precedencia de las opciones de formato y copia
Si el mismo parámetro está en varios lugares, gana el más específico:

sentencia COPY INTO > definición del stage (FILE_FORMAT, COPY_OPTIONS) > definición de la tabla (STAGE_FILE_FORMAT)

Si no se define nada, el formato por defecto es CSV con delimitador de coma.

Cifrado de stages: valores concretos
Stage	Opción ENCRYPTION	Comentario
Interno	TYPE = 'SNOWFLAKE_FULL' (por defecto)	Cifrado del lado del cliente más el del servidor. Los archivos bajados con URLs prefirmadas no se pueden abrir.
Interno	TYPE = 'SNOWFLAKE_SSE'	Solo del lado del servidor. Necesario para servir archivos con GET_PRESIGNED_URL o abrirlos desde el navegador, y para algunos servicios de IA o documentos.
Externo S3	AWS_SSE_S3, AWS_SSE_KMS (con KMS_KEY_ID), AWS_CSE (con MASTER_KEY)	SSE: cifra S3. CSE: cifra el cliente.
Externo Azure	AZURE_CSE	
Externo GCS	GCS_SSE_KMS	
SQL

CREATE STAGE docs_stage ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE') DIRECTORY = (ENABLE = TRUE);
Trampa: el tipo de cifrado de un stage interno no se puede cambiar después de crearlo: hay que recrearlo.

Directory tables: lo que faltaba
Columnas: RELATIVE_PATH, SIZE, LAST_MODIFIED, MD5, ETAG, FILE_URL.
Actualización:
Manual: ALTER STAGE ... REFRESH.
Automática en stages externos: DIRECTORY = (ENABLE = TRUE AUTO_REFRESH = TRUE) + notificaciones de eventos (SQS en S3, Event Grid en Azure, Pub/Sub en GCS).
En stages internos, el refresco automático tiene soporte limitado: revisa la documentación vigente.
Se puede crear un stream sobre un directory table para procesar los archivos nuevos (por ejemplo, PDF que llegan para ser parseados).
Se paga el mantenimiento: las notificaciones se cobran como Snowpipe (serverless).
SQL

CREATE STREAM docs_stream ON STAGE docs_stage;   -- stream sobre el directory table
SELECT RELATIVE_PATH, BUILD_SCOPED_FILE_URL(@docs_stage, RELATIVE_PATH) FROM DIRECTORY(@docs_stage);
URLs de archivos (datos no estructurados)
Función	Duración	Requiere autenticarse en Snowflake	Uso
BUILD_SCOPED_FILE_URL(@stage, 'ruta')	24 h	Sí (con los privilegios de quien la generó)	Dar acceso temporal desde UDF, procedimientos o vistas con owner's rights
BUILD_STAGE_FILE_URL(@stage, 'ruta')	Permanente	Sí, más privilegios sobre el stage	Acceso estable para usuarios con permisos
GET_PRESIGNED_URL(@stage, 'ruta', expiration_time)	Configurable en segundos (expiration_time)	No (cualquiera con el enlace)	Compartir con aplicaciones externas o navegadores
File formats: opciones que faltaban
Opción	Formato	Efecto	Trampa
COMPRESSION = AUTO	Todos	Detecta gzip, bz2, brotli, zstd, deflate o raw_deflate (al cargar)	Al descargar, el CSV y el JSON salen en gzip por defecto; Parquet en snappy.
PARSE_HEADER = TRUE	CSV	Usa la primera fila como nombres de columna (con MATCH_BY_COLUMN_NAME o INFER_SCHEMA)	No se puede combinar con SKIP_HEADER.
ESCAPE / ESCAPE_UNENCLOSED_FIELD	CSV	Carácter de escape para campos entre comillas / sin comillas (por defecto \\)	
SKIP_BLANK_LINES	CSV	Ignora las líneas vacías	
DATE_FORMAT, TIMESTAMP_FORMAT	CSV/JSON	Formato de las fechas	AUTO es el valor por defecto.
ENCODING	CSV	Codificación del texto (por defecto UTF8)	
ERROR_ON_COLUMN_COUNT_MISMATCH	CSV	TRUE por defecto: falla si cambia la cantidad de columnas	
STRIP_OUTER_ARRAY	JSON	Cada elemento del array externo pasa a ser una fila	Evita superar el límite de tamaño de un VARIANT.
STRIP_NULL_VALUES	JSON	Elimina los campos con valor null	
ALLOW_DUPLICATE	JSON	Permite claves duplicadas (se queda la última)	
BINARY_AS_TEXT	Parquet	Interpreta BINARY como texto	
USE_LOGICAL_TYPE	Parquet	Usa los tipos lógicos de Parquet	
Formatos admitidos para cargar: CSV/TSV, JSON, Avro, ORC, Parquet, XML.
Formatos admitidos para descargar: solo CSV/TSV, JSON y Parquet.
Un valor VARIANT tiene un límite de tamaño (históricamente 16 MB comprimido; Snowflake lo amplió, revisa el valor vigente). Un archivo JSON con un único array gigante puede fallar si no se usa STRIP_OUTER_ARRAY = TRUE.
Buenas prácticas de tamaño de archivos (pregunta clásica)
Archivos de 100–250 MB comprimidos para COPY y Snowpipe. Evitar millones de archivos chicos y archivos enormes (de más de 100 GB).
Dividir los archivos grandes para paralelizar: cada hilo del warehouse procesa un archivo.
Organizar los archivos en rutas por fecha (/año/mes/día/) para cargar con prefijos o PATTERN.
Un warehouse más grande no acelera la carga de un único archivo grande. Para eso hay que dividir el archivo.
COPY INTO: metadatos de carga y opciones que faltaban
Metadatos de carga (evitan duplicados):

Los guarda la tabla. COPY masivo: 64 días. Snowpipe: 14 días.
Identifican cada archivo por nombre + ETag/MD5: si el archivo se modifica, cambia el ETag y se vuelve a cargar.
Archivos "inciertos": si LAST_MODIFIED tiene más de 64 días y ya no hay metadatos, Snowflake los omite por defecto. LOAD_UNCERTAIN_FILES = TRUE los carga igual. FORCE = TRUE carga todo, aunque ya se haya cargado.
CREATE OR REPLACE TABLE borra los metadatos de carga: el siguiente COPY vuelve a cargar todo. TRUNCATE también los borra.
Opción de COPY	Efecto
FILES = ('a.csv','b.csv')	Archivos concretos (hasta 1.000)
PATTERN = '.*ventas_2026.*[.]csv'	Expresión regular sobre la ruta
FORCE = TRUE	Vuelve a cargar los archivos ya cargados (duplica)
LOAD_UNCERTAIN_FILES = TRUE	Carga los archivos de más de 64 días sin metadatos
PURGE = TRUE	Borra del stage los archivos cargados con éxito (sin error si no puede borrarlos)
SIZE_LIMIT = n	Deja de cargar archivos nuevos cuando se supera ese volumen en bytes (siempre carga al menos un archivo)
TRUNCATECOLUMNS = TRUE / ENFORCE_LENGTH = FALSE	Recorta los textos más largos que la columna en lugar de fallar
RETURN_FAILED_ONLY = TRUE	El resultado de COPY muestra solo los archivos con errores
MATCH_BY_COLUMN_NAME = CASE_SENSITIVE / CASE_INSENSITIVE	Mapea por nombre (Parquet, Avro, ORC, JSON y CSV con PARSE_HEADER)
INCLUDE_METADATA = (col = METADATA$FILENAME)	Agrega metadatos de archivo al usar MATCH_BY_COLUMN_NAME
ON_ERROR	Ver la tabla de abajo
Pseudocolumnas de metadatos en COPY y en consultas al stage
SQL

COPY INTO raw.ventas (archivo, fila, cargado_en, id, monto)
FROM (SELECT METADATA$FILENAME, METADATA$FILE_ROW_NUMBER,
             METADATA$START_SCAN_TIME, $1, $2
      FROM @raw.load_stage/ventas/)
FILE_FORMAT = (FORMAT_NAME = raw.csv_format);
También existen METADATA$FILE_LAST_MODIFIED y METADATA$FILE_CONTENT_KEY.

Transformaciones en COPY: qué se puede y qué no
✅ Se puede	❌ No se puede
Reordenar columnas, omitir columnas, casts ($1::NUMBER)	WHERE (filtrar filas)
Funciones escalares (UPPER, TO_DATE, SUBSTR, CONCAT)	JOIN, GROUP BY, agregaciones
Extraer de VARIANT ($1:campo::STRING)	FLATTEN
Secuencias o DEFAULT en las columnas destino	Funciones de ventana, ORDER BY, LIMIT
VALIDATION_MODE (no se combina con transformaciones)
Transformaciones desde un table stage
Detección de esquema: INFER_SCHEMA y evolución de esquema
SQL

-- Detectar las columnas de archivos Parquet
SELECT * FROM TABLE(INFER_SCHEMA(LOCATION => '@raw.ext_stage/ventas/', FILE_FORMAT => 'raw.parquet_ff'));

-- Crear la tabla a partir del esquema detectado
CREATE TABLE raw.ventas USING TEMPLATE (
  SELECT ARRAY_AGG(OBJECT_CONSTRUCT(*))
  FROM TABLE(INFER_SCHEMA(LOCATION => '@raw.ext_stage/ventas/', FILE_FORMAT => 'raw.parquet_ff')));

-- Que la tabla agregue columnas nuevas automáticamente al cargar
ALTER TABLE raw.ventas SET ENABLE_SCHEMA_EVOLUTION = TRUE;
COPY INTO raw.ventas FROM @raw.ext_stage/ventas/
  FILE_FORMAT = (FORMAT_NAME = raw.parquet_ff) MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;
Manejo de errores: valores concretos
VALIDATION_MODE (no carga nada):

Valor	Devuelve
RETURN_n_ROWS (por ejemplo, RETURN_10_ROWS)	Las primeras n filas si no hay errores, o falla en el primer error
RETURN_ERRORS	Todos los errores de todos los archivos
RETURN_ALL_ERRORS	Igual que el anterior, más los errores de archivos ya cargados parcialmente antes con ON_ERROR = CONTINUE
Restricción: VALIDATION_MODE no funciona con transformaciones en el COPY ni en un COPY de descarga.

ON_ERROR: valores por defecto distintos (pregunta clásica):

Contexto	Valor por defecto
COPY INTO <tabla> masivo	ABORT_STATEMENT
Snowpipe	SKIP_FILE
Valores: CONTINUE, SKIP_FILE, SKIP_FILE_<n> (n errores), 'SKIP_FILE_<n>%' (porcentaje, entre comillas) y ABORT_STATEMENT.
ABORT_STATEMENT falla también si no encuentra archivos o si un archivo está vacío o corrupto.
Con SKIP_FILE, el archivo se omite completo aunque tenga una sola fila mala.
Revisar errores después de cargar:

Herramienta	Uso	Retención
VALIDATE(tabla, JOB_ID => '_last' / '<query_id>')	Filas rechazadas de un COPY anterior	14 días
INFORMATION_SCHEMA.COPY_HISTORY()	Historial de carga (COPY + Snowpipe) de una tabla	14 días
ACCOUNT_USAGE.COPY_HISTORY	Historial de toda la cuenta	365 días (con hasta unas 2 h de latencia)
ACCOUNT_USAGE.LOAD_HISTORY	Solo COPY masivo (sin Snowpipe)	365 días
VALIDATE_PIPE_LOAD(pipe, start_time)	Errores de Snowpipe	14 días
Descarga (COPY INTO @stage): valores que faltaban
Opción	Valor por defecto o límite
MAX_FILE_SIZE	16 MB por defecto; máximo 5 GB en stages externos (S3, Azure, GCS)
SINGLE	FALSE (genera varios archivos en paralelo, data_0_0_0.csv.gz)
HEADER	FALSE (en CSV no incluye encabezado salvo que se pida)
OVERWRITE	FALSE (con TRUE reemplaza los archivos con el mismo nombre)
PARTITION BY <expr>	Genera carpetas por valor (/fecha=2026-01-01/)
INCLUDE_QUERY_ID = TRUE	Agrega el ID de la consulta al nombre del archivo (evita pisar archivos)
DETAILED_OUTPUT = TRUE	Lista cada archivo generado con su tamaño y cantidad de filas
FILE_FORMAT	Solo CSV, JSON o Parquet
Descarga a JSON: la consulta debe devolver una sola columna VARIANT u OBJECT (por ejemplo, con OBJECT_CONSTRUCT(*)).
Se puede descargar directamente a una URL externa con storage integration: COPY INTO 's3://bucket/out/' STORAGE_INTEGRATION = s3_int FROM ....
SQL

COPY INTO @raw.unload_stage/ventas/
FROM (SELECT * FROM ventas WHERE fecha >= '2026-01-01')
PARTITION BY ('fecha=' || TO_VARCHAR(fecha))
FILE_FORMAT = (TYPE = PARQUET)
MAX_FILE_SIZE = 268435456     -- 256 MB
HEADER = TRUE;

COPY INTO @raw.unload_stage/json/
FROM (SELECT OBJECT_CONSTRUCT(*) FROM clientes)
FILE_FORMAT = (TYPE = JSON);
3.2 (complemento) Ingesta automática: lo que faltaba
Snowpipe: configuración por nube
Nube	Mecanismo de notificación	Objeto en Snowflake
AWS S3	Notificación de eventos de S3 → cola SQS administrada por Snowflake (o SNS)	SHOW PIPES → columna notification_channel (ARN de la SQS que se configura en el bucket)
Azure Blob/ADLS	Event Grid → Storage Queue	NOTIFICATION INTEGRATION (TYPE = QUEUE, NOTIFICATION_PROVIDER = AZURE_STORAGE_QUEUE) y INTEGRATION = '...' en el pipe
GCS	Pub/Sub	NOTIFICATION INTEGRATION (NOTIFICATION_PROVIDER = GCP_PUBSUB)
SQL

-- Azure: el pipe necesita la notification integration
CREATE PIPE raw.p_ventas AUTO_INGEST = TRUE INTEGRATION = 'AZ_NOTIF_INT'
AS COPY INTO raw.ventas FROM @raw.az_stage/ventas/ FILE_FORMAT = (FORMAT_NAME = raw.csv_format);
Sin auto-ingest: se llama a la API REST de Snowpipe (insertFiles) indicando qué archivos cargar (sirve también para stages internos).

Snowpipe: operación y monitoreo
Acción	Comando
Estado del pipe (pausado, archivos pendientes, último error)	SELECT SYSTEM$PIPE_STATUS('raw.p_ventas');
Pausar o reanudar	ALTER PIPE raw.p_ventas SET PIPE_EXECUTION_PAUSED = TRUE / FALSE;
Cargar archivos que llegaron antes de crear el pipe o que se perdieron	ALTER PIPE raw.p_ventas REFRESH; → solo archivos de los últimos 7 días
Errores	VALIDATE_PIPE_LOAD(...), COPY_HISTORY
Costo	ACCOUNT_USAGE.PIPE_USAGE_HISTORY
Notificar fallos	ERROR_INTEGRATION = <notification integration> en el pipe
Reglas de examen:

Snowpipe no garantiza el orden de carga de los archivos.
Latencia típica: alrededor de 1 minuto después de llegar el archivo (no son segundos).
Metadatos de carga: 14 días (frente a 64 de COPY). Si se recrea el pipe, se pierden y puede haber duplicados.
No se puede cambiar el COPY de un pipe: hay que recrearlo. Para no recargar todo, conviene pausarlo antes y usar REFRESH con cuidado.
ON_ERROR por defecto es SKIP_FILE.
PURGE no se admite en el COPY de un pipe: los archivos se borran aparte (con políticas de ciclo de vida del bucket o con REMOVE).
Costo: cómputo serverless facturado según el volumen y los archivos procesados (el modelo de precios cambió recientemente; revisa la tabla de consumo vigente). No usa warehouse.
Snowpipe cobra un costo fijo por archivo, así que muchos archivos chicos encarecen la carga: conviene agrupar en archivos de 100–250 MB.
Snowpipe Streaming: lo que faltaba
Escribe filas directamente en la tabla mediante un SDK (Java, y el SDK nuevo con más lenguajes) o el conector de Kafka.
Conceptos:
Canales (channels): conexiones lógicas de escritura hacia una tabla.
Offset tokens: permiten retomar desde el último punto confirmado (procesamiento exactly-once si el cliente maneja bien los offsets).
Latencia: los datos se pueden consultar en segundos.
Sin stage ni archivos intermedios. Es serverless: no usa warehouse.
Arquitecturas:
Clásica: las filas se escriben directamente en la tabla.
High-performance (nueva): usa un objeto PIPE como punto de entrada y permite transformaciones livianas. Revisa en la documentación vigente cuál es la arquitectura por defecto.
Conector de Kafka: snowflake.ingestion.method = SNOWPIPE_STREAMING (filas, baja latencia) o SNOWPIPE (archivos, latencia más alta).
Monitoreo: SNOWPIPE_STREAMING_FILE_MIGRATION_HISTORY, SNOWPIPE_STREAMING_CLIENT_HISTORY, SHOW CHANNELS.
Criterio	COPY INTO	Snowpipe	Snowpipe Streaming
Unidad	Lotes de archivos	Archivos individuales	Filas
Disparador	Manual o task	Evento de nube o API REST	SDK o conector
Cómputo	Warehouse	Serverless	Serverless
Latencia	Minutos u horas (según el horario)	Alrededor de 1 minuto	Segundos
Metadatos de carga	64 días	14 días	Offset tokens por canal
ON_ERROR por defecto	ABORT_STATEMENT	SKIP_FILE	—
Caso de examen	Backfill, carga nocturna	Archivos que llegan de forma irregular	IoT, Kafka, CDC en tiempo real
Streams: lo que faltaba
Stream "stale" (vencido):

Un stream queda stale si su offset queda fuera de la retención de Time Travel de la tabla y deja de ser utilizable: hay que recrearlo.
Para evitarlo, Snowflake extiende automáticamente la retención de la tabla hasta MAX_DATA_EXTENSION_TIME_IN_DAYS (14 días por defecto) mientras el stream no se consuma.
SHOW STREAMS → columnas STALE y STALE_AFTER.
Consumir el stream con regularidad (por ejemplo, con un task) evita que quede stale.
Más detalles:

SHOW_INITIAL_ROWS = TRUE: la primera lectura devuelve todas las filas existentes como INSERT (sirve para la carga inicial).
Objetos sobre los que se puede crear un stream: tablas, vistas (incluidas las seguras), tablas externas (INSERT_ONLY), directory tables (stages), dynamic tables e Iceberg.
Un stream por consumidor: si dos procesos consumen el mismo stream, el primero que hace DML lo vacía para el otro. Hay que crear un stream por cada consumidor.
Dentro de una transacción explícita, el stream muestra siempre el mismo contenido (lectura repetible) hasta el COMMIT.
Alternativa sin objeto stream: la cláusula CHANGES (requiere CHANGE_TRACKING = TRUE en la tabla).
SQL

ALTER TABLE ventas SET CHANGE_TRACKING = TRUE;
SELECT * FROM ventas CHANGES(INFORMATION => DEFAULT) AT(TIMESTAMP => DATEADD(HOUR, -1, CURRENT_TIMESTAMP()));
Un stream no consume créditos por sí mismo (solo hay costo de almacenamiento por la retención extendida).
Tasks: lo que faltaba
Warehouse o serverless:

SQL

-- Serverless: se omite WAREHOUSE (Snowflake ajusta el tamaño automáticamente)
CREATE TASK t_serverless
  SCHEDULE = 'USING CRON 0 2 * * * America/Buenos_Aires'
  USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE = 'MEDIUM'
  SERVERLESS_TASK_MAX_STATEMENT_SIZE = 'LARGE'
AS CALL sp_cierre_diario();
Serverless: se factura aparte (SERVERLESS_TASK_HISTORY). Conviene para tasks cortos y frecuentes, porque evita el mínimo de 60 s del warehouse y el tiempo inactivo.
Privilegios (trampa frecuente):

EXECUTE TASK (a nivel de cuenta): lo necesita el rol propietario para que el task se ejecute.
EXECUTE MANAGED TASK (a nivel de cuenta): necesario para tasks serverless.
CREATE TASK en el esquema y USAGE sobre el warehouse.
El task se ejecuta con los privilegios del rol propietario, no con los del usuario que lo creó.
Triggered tasks (sin horario, se disparan cuando hay datos):

SQL

CREATE TASK t_triggered WAREHOUSE = etl_wh
  WHEN SYSTEM$STREAM_HAS_DATA('raw.st_ventas')
AS MERGE INTO ...;
Grafos de tasks (DAG):

Solo la raíz tiene SCHEDULE. Las hijas usan AFTER t_padre (pueden tener varios padres).
Un grafo admite un máximo de alrededor de 1.000 tasks (revisa el límite vigente).
Un finalizer task (FINALIZE = t_root) se ejecuta siempre al terminar el grafo, aunque falle, y sirve para limpiar o notificar.
Hay que suspender la raíz antes de modificar cualquier task del grafo.
SELECT SYSTEM$TASK_DEPENDENTS_ENABLE('t_root'); activa recursivamente todas las tasks del grafo.
Para pasar valores entre tasks: SYSTEM$SET_RETURN_VALUE() y SYSTEM$GET_PREDECESSOR_RETURN_VALUE().
Parámetros útiles:

Parámetro	Efecto
SUSPEND_TASK_AFTER_NUM_FAILURES = n	Suspende el task después de n fallos seguidos
ALLOW_OVERLAPPING_EXECUTION = TRUE	Permite que una ejecución empiece antes de que termine la anterior (en la raíz)
USER_TASK_TIMEOUT_MS	Tiempo máximo de ejecución
ERROR_INTEGRATION	Notifica los fallos (SNS, Event Grid o Pub/Sub)
TASK_AUTO_RETRY_ATTEMPTS	Reintentos automáticos del grafo
Monitoreo: INFORMATION_SCHEMA.TASK_HISTORY() (7 días), ACCOUNT_USAGE.TASK_HISTORY (365 días) y SHOW TASKS (la columna state muestra started o suspended).

Dynamic tables en el 3.2: lo que faltaba
REFRESH_MODE:
AUTO (por defecto): Snowflake elige.
INCREMENTAL: procesa solo los cambios.
FULL: recalcula todo.
Algunas construcciones no se admiten en modo incremental (ciertas funciones no deterministas) y fuerzan FULL.
INITIALIZE: ON_CREATE (por defecto, carga al crearse) o ON_SCHEDULE.
TARGET_LAG: un tiempo (como mínimo 1 minuto) o DOWNSTREAM.
Monitoreo: INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY() y el grafo en Snowsight.
Son el reemplazo declarativo de stream + task cuando la lógica se puede expresar como un solo SELECT.
No sirven para SCD Tipo 2 con lógica a medida ni para procedimientos (para eso se usa stream + task).
3.3 (complemento) Conectores e integraciones: lo que faltaba
Drivers y conectores: lista de reconocimiento
Categoría	Ejemplos
Drivers	JDBC, ODBC, Python Connector, Node.js, Go, .NET, PHP PDO
SQL API	API REST para enviar SQL por HTTP sin driver (/api/v2/statements)
Conectores de plataforma	Kafka (Snowpipe o Snowpipe Streaming), Spark (con query push-down: el SQL se ejecuta en Snowflake)
Snowflake Native Connectors	ServiceNow, Google Analytics, MySQL, PostgreSQL, SharePoint (hoy en gran parte en Openflow, que no se evalúa)
Snowpark	API de DataFrames (Python, Java, Scala), no es un driver de conexión genérico
Trampas:

El conector de Spark empuja el procesamiento a Snowflake (push-down). No mueve todos los datos a Spark.
Para una aplicación web sin driver que necesita ejecutar SQL, la respuesta es la SQL API (REST).
Storage integration: detalles de configuración
SQL

CREATE STORAGE INTEGRATION s3_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/snowflake_role'
  STORAGE_ALLOWED_LOCATIONS = ('s3://acme-raw/ventas/', 's3://acme-raw/clientes/')
  STORAGE_BLOCKED_LOCATIONS = ('s3://acme-raw/ventas/confidencial/');

DESC INTEGRATION s3_int;
-- → STORAGE_AWS_IAM_USER_ARN y STORAGE_AWS_EXTERNAL_ID: se configuran en la trust policy del rol IAM

GRANT USAGE ON INTEGRATION s3_int TO ROLE sysadmin;  -- para poder crear stages con ella
La crea ACCOUNTADMIN o un rol con el privilegio CREATE INTEGRATION. Es un objeto de cuenta.
Una integración puede servir para varios stages dentro de las ubicaciones permitidas.
Azure: se aprueba una URL de consentimiento (AZURE_CONSENT_URL) y se asigna un rol al service principal. GCS: se da acceso a la cuenta de servicio de Snowflake.
Se usa también para: COPY de descarga directo a una URL, tablas externas, external volumes (Iceberg, que tiene su propio objeto) y directory tables.
Tipos de integración (tabla de decisión)
Integración	TYPE / clave	Para qué
Storage integration	TYPE = EXTERNAL_STAGE	Stages externos (S3, Azure, GCS) sin credenciales
API integration	API_PROVIDER = aws_api_gateway / azure_api_management / google_api_gateway	External functions (llamar a un endpoint externo desde SQL)
API integration (Git)	API_PROVIDER = git_https_api	Repositorios Git
Notification integration	TYPE = EMAIL / QUEUE / WEBHOOK	Auto-ingest en Azure o GCP, errores de pipes y tasks, alertas y correos
External access integration	ALLOWED_NETWORK_RULES (con MODE = EGRESS) + ALLOWED_AUTHENTICATION_SECRETS	Que UDF o procedimientos (Python, Java) llamen a APIs externas por HTTP
Security integration	SAML2 / SCIM / OAUTH / EXTERNAL_OAUTH	Autenticación (Dominio 2)
Catalog integration	CATALOG_SOURCE = GLUE / ICEBERG_REST / ...	Tablas Iceberg con catálogo externo
Trampas:

External function → API integration. UDF de Python que llama a una API REST → external access integration (network rule + secret).
Auto-ingest en S3 → no necesita notification integration (usa la SQS de Snowflake). En Azure y GCP sí la necesita.
Integración con Git: sintaxis completa
SQL

CREATE SECRET git_secret TYPE = PASSWORD USERNAME = 'mi_usuario' PASSWORD = '<token_personal>';

CREATE API INTEGRATION git_api_int
  API_PROVIDER = git_https_api
  API_ALLOWED_PREFIXES = ('https://github.com/acme/')
  ALLOWED_AUTHENTICATION_SECRETS = (git_secret)
  ENABLED = TRUE;

CREATE GIT REPOSITORY dev.tools.repo_etl
  API_INTEGRATION = git_api_int
  GIT_CREDENTIALS = git_secret
  ORIGIN = 'https://github.com/acme/etl.git';

ALTER GIT REPOSITORY dev.tools.repo_etl FETCH;          -- trae los últimos cambios
LIST @dev.tools.repo_etl/branches/main/;
EXECUTE IMMEDIATE FROM @dev.tools.repo_etl/branches/main/sql/deploy.sql;
El repositorio es un clon de solo lectura: Snowflake no hace push desde SQL (Snowsight sí permite commit y push desde Notebooks y Workspaces).
Rutas: /branches/<rama>/, /tags/<tag>/ y /commits/<hash>/.
Uso: ejecutar SQL versionado, crear UDF o procedimientos desde archivos del repositorio, y Notebooks y Streamlit conectados a Git.
Los repositorios públicos no necesitan secret.
Hoja rápida de trampas del Dominio 3
Peso: 18%. Tasks y Dynamic Tables pertenecen al 3.2.
Table stage: sin transformaciones, sin grants, solo para esa tabla. User stage: solo ese usuario.
Stage interno: READ/WRITE. Stage externo: USAGE.
Precedencia de opciones: COPY > stage > tabla.
SNOWFLAKE_FULL es el cifrado por defecto; SNOWFLAKE_SSE es necesario para URLs prefirmadas. El tipo no se cambia después de crear el stage.
Scoped URL = 24 h; file URL = permanente; presigned = expiration_time en segundos y sin autenticación.
Formatos de descarga: solo CSV, JSON y Parquet. JSON = una sola columna VARIANT u OBJECT.
Archivos de 100–250 MB comprimidos. Para un solo archivo gigante, dividirlo (un warehouse más grande no ayuda).
Metadatos de carga: 64 días (COPY) frente a 14 días (Snowpipe). Un archivo modificado (otro ETag) se vuelve a cargar.
CREATE OR REPLACE TABLE y TRUNCATE borran los metadatos de carga.
LOAD_UNCERTAIN_FILES = archivos de más de 64 días; FORCE = todo.
PARSE_HEADER no se combina con SKIP_HEADER.
Transformaciones de COPY: sin WHERE, JOIN, GROUP BY ni FLATTEN.
VALIDATION_MODE no admite transformaciones; RETURN_ALL_ERRORS incluye los archivos cargados parcialmente.
ON_ERROR por defecto: ABORT_STATEMENT (COPY) frente a SKIP_FILE (Snowpipe). El porcentaje va entre comillas: 'SKIP_FILE_10%'.
COPY_HISTORY: 14 días en INFORMATION_SCHEMA frente a 365 en ACCOUNT_USAGE.
Descarga: 16 MB por defecto, 5 GB como máximo; SINGLE y HEADER son FALSE por defecto.
Auto-ingest: S3 → SQS de Snowflake (notification_channel); Azure y GCS → notification integration.
ALTER PIPE REFRESH → solo los últimos 7 días.
Snowpipe: sin orden garantizado, unos 60 s de latencia, sin PURGE, no se modifica (se recrea).
Snowpipe Streaming: filas, segundos, canales, offset tokens, sin stage.
Stream stale → retención extendida hasta MAX_DATA_EXTENSION_TIME_IN_DAYS (14). Un stream por consumidor.
SHOW_INITIAL_ROWS = TRUE para la carga inicial. Cláusula CHANGES = cambios sin stream.
Tasks: se crean suspendidas; el propietario necesita EXECUTE TASK (y EXECUTE MANAGED TASK si son serverless).
Task serverless = se omite WAREHOUSE.
DAG: solo la raíz tiene horario; hay que suspender la raíz para modificar; SYSTEM$TASK_DEPENDENTS_ENABLE; el finalizer siempre se ejecuta.
Dynamic table: TARGET_LAG ≥ 1 minuto o DOWNSTREAM; refresco AUTO/INCREMENTAL/FULL.
Spark connector = push-down; aplicación sin driver = SQL API (REST).
Storage integration: DESC INTEGRATION → ARN y External ID para la trust policy; STORAGE_BLOCKED_LOCATIONS.
External function → API integration; UDF que llama a una API → external access integration.
Git: API_PROVIDER = git_https_api + secret + CREATE GIT REPOSITORY + FETCH; es de solo lectura.

---

¿Seguimos con el **resumen del Módulo 4**? También puedo generarte **30 preguntas ultra-difíciles** solo sobre estos temas nuevos del Dominio 3, en bloques de 10.