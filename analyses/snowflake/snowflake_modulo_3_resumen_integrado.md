# Snowflake SnowPro Core — Módulo 3
## Resumen integrado: carga, descarga de datos y conectividad

Este resumen integra el Dominio 3 de la guía SnowPro Core C03 con `snowflake_3.docx` y las secciones pertinentes de `notes.md`. Incluye los SQL de estudio y explicaciones para distinguir métodos que suelen confundirse. Los ejemplos no se ejecutaron; revisa nombres, privilegios y configuración antes de adaptarlos a una cuenta.

> **Peso del dominio:** 18% según la guía utilizada para este resumen. Confirma la ponderación en la versión vigente.

## Alcance oficial

| Objetivo | Contenido que debes poder explicar o elegir |
|---|---|
| **3.1 Carga y descarga** | Formatos de archivo, stages internos y externos, cifrado del lado del servidor, directory tables, `COPY INTO` y gestión de errores. |
| **3.2 Ingesta automática** | Snowpipe, Snowpipe Streaming, Streams, Tasks y Dynamic Tables. |
| **3.3 Conectividad** | Drivers y conectores de Snowflake; Storage, API y Git integrations. |

> **Prioridad:** la guía indica que Openflow no se evaluará hasta que esté disponible de forma generalizada. Conócelo a nivel conceptual, pero prioriza los objetivos 3.1–3.3.

### Mapa mental: elige por el problema

| Caso | Herramienta que debes considerar |
|---|---|
| Cargar un archivo o lote de archivos staged | **`COPY INTO <tabla>`** |
| Cargar automáticamente archivos que llegan a un stage | **Snowpipe** |
| Ingerir eventos/filas continuamente con baja latencia | **Snowpipe Streaming** |
| Detectar cambios de una tabla (CDC) | **Stream** |
| Programar o condicionar la ejecución de SQL | **Task** |
| Mantener una tabla derivada según una consulta y un objetivo de frescura | **Dynamic Table** |

No son seis variantes del mismo objeto: `COPY INTO`, Snowpipe y Snowpipe Streaming ingieren datos; un Stream expone cambios; una Task orquesta SQL; una Dynamic Table administra el refresco de un resultado declarativo.

---

## 3.1 Carga y descarga de datos

### El patrón general de carga desde archivos

Para cargas de archivos, el flujo mental es:

1. Dejar el archivo en un **stage**.
2. Confirmar que está disponible con `LIST`.
3. Revisar una muestra del contenido con `SELECT` desde el stage.
4. Definir o elegir un **file format**.
5. Cargarlo con `COPY INTO <tabla>`.
6. Revisar el resultado, los errores y los datos cargados.

Un stage es una ubicación de archivos; no equivale a una tabla y `LIST` solo muestra archivos, no carga sus filas.

### Stages: internos y externos

| Tipo | Ubicación y referencia | Uso típico |
|---|---|---|
| **User stage** | Stage privado del usuario actual; se referencia como `@~`. | Pruebas y cargas personales. |
| **Table stage** | Stage asociado automáticamente a una tabla; se referencia como `@%nombre_tabla`. | Cargas puntuales relacionadas con esa tabla. |
| **Named internal stage** | Stage con nombre, por ejemplo `@DB.SCHEMA.LOAD_STAGE`; los archivos se almacenan dentro de Snowflake. | Flujo compartido y reutilizable dentro de Snowflake. |
| **External stage** | Referencia una ubicación en S3, Azure o GCS. | Leer o escribir archivos que permanecen en almacenamiento cloud externo. |

#### Alcance y permisos de stages internos

| Característica | User stage `@~` | Table stage `@%tabla` | Named internal stage `@stage` |
|---|---|---|---|
| Creación | Automática para cada usuario. | Automática para cada tabla. | Se crea explícitamente con `CREATE STAGE`. |
| Acceso | Privado al usuario correspondiente. | Vinculado a la tabla y sus privilegios. | Puede compartirse mediante grants. |
| Uso típico | Pruebas personales. | Carga puntual a la tabla asociada. | Cargas compartidas y de producción. |
| File format | No se define individualmente como objeto del stage. | Puede usar el formato asociado a la tabla. | Puede tener configuración propia. |
| Limitaciones | No se concede a otros roles. | No se comparte como un named stage y admite menos opciones de carga/transformación. | La opción flexible para varios consumidores y tablas. |

Para un **stage interno con nombre**, los privilegios de stage incluyen `READ` y `WRITE`; en un **external stage**, el privilegio es `USAGE`. `READ` permite leer/descargar y usar el stage como origen; `WRITE` permite operaciones de escritura como cargar archivos al stage. La disponibilidad de operaciones específicas depende además del cliente y del objeto.

```sql
GRANT READ, WRITE ON STAGE SALES_DB.RAW.LOAD_STAGE TO ROLE ETL_ROLE;
GRANT USAGE ON STAGE SALES_DB.RAW.EXT_STAGE TO ROLE ETL_ROLE;
```

Los stages internos guardan los archivos dentro de Snowflake; los externos mantienen los archivos en el proveedor cloud. Ambos pueden usarse como origen o destino de `COPY INTO`, pero no son intercambiables en la forma de transferir archivos desde una computadora.

| Pregunta | Stage interno | External stage |
|---|---|---|
| ¿Dónde viven los archivos? | Almacenamiento administrado por Snowflake. | S3, Azure o GCS. |
| Ejemplos | User, table y named internal stage. | Stage que referencia un bucket/ubicación externa. |
| ¿Cómo llegan archivos desde la computadora? | `PUT` desde un cliente compatible. | Herramientas/API del almacenamiento cloud. |
| ¿Cómo se descargan a la computadora? | `GET` desde un cliente compatible. | Herramientas/API del almacenamiento cloud. |
| ¿Qué configura el acceso externo? | No aplica al almacenamiento interno. | Storage Integration y permisos del proveedor, o el mecanismo de autorización admitido. |

**Pregunta típica:** “¿Puedo usar `PUT` para subir un archivo local a un external stage?” → **No. `PUT` y `GET` son para transferencias con stages internos.**

```sql
CREATE STAGE SALES_DB.RAW.LOAD_STAGE
  COMMENT = 'Stage interno para archivos de carga';

LIST @SALES_DB.RAW.LOAD_STAGE;

-- Ejemplo de inspección de un archivo CSV sin cargarlo a una tabla:
SELECT $1, $2, $3
FROM @SALES_DB.RAW.LOAD_STAGE
  (FILE_FORMAT => 'SALES_DB.RAW.CSV_FORMAT')
LIMIT 10;
```

`$1`, `$2`, etc. representan campos posicionales del archivo. Inspeccionarlos ayuda a confirmar delimitadores, encabezados, cantidad de columnas y valores inesperados antes de cargar.

#### `PUT` y `GET`

- **`PUT`** transfiere archivos desde el equipo cliente hacia un **stage interno**. Se ejecuta desde un cliente compatible, como SnowSQL o Snowflake CLI; no es una operación genérica para subir un archivo local a cualquier external stage.
- **`GET`** descarga archivos desde un **stage interno** hacia el equipo cliente.
- `PUT`/`GET` no se ejecutan en una worksheet SQL estándar de Snowsight; usa un cliente compatible o las funciones de carga de archivos que ofrezca la interfaz.
- Para un external stage, el archivo se coloca o recupera usando las herramientas del almacenamiento cloud y sus permisos; el stage solo referencia ese almacenamiento.

```sql
-- Sintaxis de ejemplo en un cliente compatible (no en una hoja SQL común):
PUT file://C:/data/sales.csv @SALES_DB.RAW.LOAD_STAGE AUTO_COMPRESS=TRUE;
GET @SALES_DB.RAW.LOAD_STAGE/sales.csv.gz file://C:/data/downloads/;
```

En Windows, ajusta las rutas locales al formato que acepte el cliente usado. `PUT` y `GET` describen la dirección de transferencia; `COPY INTO` mueve datos entre archivos staged y tablas.

### Direcciones de `COPY INTO`

La dirección depende del destino indicado:

| Sintaxis | Dirección | Resultado |
|---|---|---|
| `COPY INTO nombre_tabla FROM @stage` | Stage → tabla | **Carga** archivos a Snowflake. |
| `COPY INTO @stage FROM <tabla_o_consulta>` | Tabla/consulta → stage | **Descarga/exporta** filas a archivos. |

Es una distinción muy preguntable: `COPY INTO` no significa siempre “cargar”; mira si después de `INTO` aparece una tabla o una ubicación `@stage`.

#### External stages y Storage Integration

La práctica recomendada para acceder a S3, Azure o GCS es una **Storage Integration**: establece una relación de confianza entre Snowflake y la identidad/rol configurado en la nube para conceder acceso a ubicaciones permitidas. Evita incrustar credenciales cloud sensibles directamente en un stage.

```sql
-- Ejemplo conceptual para AWS: completar ARN y ubicaciones según la cuenta.
CREATE STORAGE INTEGRATION SALES_S3_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = S3
  ENABLED = TRUE
  STORAGE_ALLOWED_LOCATIONS = ('s3://company-raw-data/landing/');

CREATE STAGE SALES_DB.RAW.EXT_LOAD_STAGE
  URL = 's3://company-raw-data/landing/'
  STORAGE_INTEGRATION = SALES_S3_INT;
```

La integración no concede automáticamente acceso a todos los datos del bucket: también deben configurarse los permisos del lado cloud y los grants de Snowflake. Configura cifrado del lado del servidor según los requisitos del proveedor y del stage. No confundas autenticación/autorización para leer el bucket con cifrado de los archivos.

### Cifrado del lado del servidor

El **server-side encryption (SSE)** cifra los archivos en reposo en el almacenamiento que los aloja; las claves y el proceso de cifrado se gestionan del lado del servicio/proveedor según su configuración. No es lo mismo que cifrar una conexión de red, ni que una Storage Integration.

- Un stage interno usa almacenamiento administrado por Snowflake y su configuración de cifrado correspondiente.
- Un external stage depende del almacenamiento cloud y de la configuración de cifrado de ese proveedor.
- Algunos usos de archivos/stages pueden exigir un tipo concreto de cifrado. En los apuntes de Cortex, por ejemplo, `SNOWFLAKE_SSE` aparece como requisito para las funciones que leen ciertos archivos multimedia; no generalices ese requisito a todos los stages o cargas.
- En stages internos, `SNOWFLAKE_FULL` suele ser el valor por defecto y `SNOWFLAKE_SSE` puede ser necesario para ciertos accesos por URL prefirmada. El tipo de cifrado elegido puede restringir usos posteriores; revisa los requisitos antes de crear el stage, ya que el cambio posterior puede no estar permitido.

### Directory Tables y External Tables

Una **Directory Table** expone metadata de los archivos de un stage habilitado para directorio. Puede incluir ruta, tamaño y fecha de modificación. No carga el contenido del archivo a una tabla ni es una copia de ese contenido.

```sql
CREATE STAGE SALES_DB.RAW.DOCS_STAGE
  DIRECTORY = (ENABLE = TRUE);

-- Consulta metadata de archivos, no el contenido de cada documento.
SELECT RELATIVE_PATH, SIZE, LAST_MODIFIED
FROM DIRECTORY(@SALES_DB.RAW.DOCS_STAGE);

-- Actualiza el inventario cuando corresponda.
ALTER STAGE SALES_DB.RAW.DOCS_STAGE REFRESH;
```

La actualización de metadata puede configurarse según el tipo de stage y el mecanismo de notificación disponible; no asumas que todos los stages detectan archivos nuevos de forma idéntica o instantánea.

Los metadatos de directorio pueden incluir `RELATIVE_PATH`, `SIZE`, `LAST_MODIFIED`, `MD5`, `ETAG` y `FILE_URL`. El refresco manual se hace con `ALTER STAGE ... REFRESH`; el refresco automático de stages externos requiere la configuración de eventos/notificaciones del proveedor. La disponibilidad de auto-refresh en stages internos es distinta y debe verificarse.
Las notificaciones y el mantenimiento automático pueden generar consumo serverless; valida los costos del proveedor y del servicio.

```sql
SELECT RELATIVE_PATH, SIZE, LAST_MODIFIED, FILE_URL
FROM DIRECTORY(@SALES_DB.RAW.DOCS_STAGE);
```

Las URLs de archivos tienen distintos modelos de acceso:

| Función | Acceso y duración | Uso típico |
|---|---|---|
| `BUILD_SCOPED_FILE_URL` | URL temporal, limitada por el alcance/privilegios de Snowflake. | Acceso a un archivo desde código o una vista autorizada. |
| `BUILD_STAGE_FILE_URL` | Referencia del archivo que sigue requiriendo autenticación y privilegios sobre el stage. | Enlaces para usuarios que ya tienen acceso a Snowflake. |
| `GET_PRESIGNED_URL` | URL firmada para acceso externo durante una expiración configurada. | Entregar un archivo a una aplicación/navegador externo. |

En la guía de estudio, una scoped URL suele describirse con vigencia de 24 horas; verifica la duración vigente para la función y el caso. No trates una URL firmada como pública permanente ni una URL de stage como autorización independiente. La disponibilidad, expiración y requisitos cambian según la función y el tipo de stage.

Una **External Table** expone datos de archivos externos como filas/columnas consultables sin cargar primero esos registros a una tabla Snowflake estándar. Requiere metadata de archivos y sus mecanismos de actualización; no es lo mismo que una Directory Table, que ofrece inventario de archivos.

Se puede crear un stream sobre una directory table para detectar archivos nuevos y encadenar su procesamiento. Esto sigue siendo seguimiento de metadata de archivos, no una copia del contenido dentro del stream.

```sql
CREATE STREAM SALES_DB.RAW.DOCS_STREAM
  ON STAGE SALES_DB.RAW.DOCS_STAGE;
```

| Objeto | Qué representa | ¿Guarda/carga los registros del archivo? |
|---|---|---|
| **Stage** | Ubicación o referencia de archivos. | No carga registros a una tabla. |
| **Directory Table** | Metadata/inventario de archivos de un stage. | No; muestra metadata. |
| **External Table** | Una definición tabular para consultar datos externos. | No los materializa como tabla interna al crearla. |
| **Tabla Snowflake estándar** | Datos cargados en almacenamiento de Snowflake. | Sí. |

### File Formats

Un **file format** indica cómo interpretar los bytes del archivo. Puede definirse en línea o como objeto reutilizable. Snowflake admite formatos como CSV, JSON, Avro, ORC, Parquet y XML; las opciones disponibles dependen del tipo.

```sql
CREATE FILE FORMAT SALES_DB.RAW.CSV_FORMAT
  TYPE = CSV
  FIELD_DELIMITER = ','
  SKIP_HEADER = 1
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  TRIM_SPACE = TRUE
  EMPTY_FIELD_AS_NULL = TRUE
  NULL_IF = ('', 'NULL');
```

Parámetros CSV que conviene reconocer:

| Parámetro | Efecto |
|---|---|
| `FIELD_DELIMITER` | Define el separador entre campos. |
| `RECORD_DELIMITER` | Define el separador entre filas. |
| `SKIP_HEADER` | Omite filas de encabezado. |
| `FIELD_OPTIONALLY_ENCLOSED_BY` | Indica el carácter opcional que encierra campos, como comillas dobles. |
| `NULL_IF` | Valores textuales que se interpretan como `NULL`. |
| `EMPTY_FIELD_AS_NULL` | Determina si los campos vacíos se interpretan como `NULL`. |
| `TRIM_SPACE` | Elimina espacios alrededor de campos según las reglas del formato. |
| `ERROR_ON_COLUMN_COUNT_MISMATCH` | Controla el tratamiento de filas con diferente cantidad de columnas. |

Si omites el tipo de formato, Snowflake puede asumir CSV en contextos de carga; especifica el formato cuando el archivo tenga encabezado, delimitador, estructura o tipo distinto al supuesto.

Si una misma opción de formato/copia aparece en varios niveles, prevalece la configuración más específica de la operación (la sentencia `COPY` sobre la configuración del stage y la del stage sobre la asociada a la tabla, cuando esos parámetros aplican). Evita configurar valores contradictorios; inspecciona el SQL final de la carga.

Opciones adicionales que conviene reconocer:

| Opción | Uso |
|---|---|
| `PARSE_HEADER = TRUE` | Interpreta la primera fila CSV como nombres de columna en flujos compatibles; no se combina con `SKIP_HEADER`. |
| `ESCAPE` / `ESCAPE_UNENCLOSED_FIELD` | Define caracteres de escape para campos CSV entrecomillados o no entrecomillados. |
| `SKIP_BLANK_LINES` | Omite líneas vacías en CSV. |
| `DATE_FORMAT` / `TIMESTAMP_FORMAT` | Controla la interpretación de fechas/horas en formatos compatibles. |
| `ENCODING` | Define la codificación de texto para CSV; UTF-8 es el caso habitual. |
| `STRIP_NULL_VALUES` / `ALLOW_DUPLICATE` | Opciones de JSON para valores nulos o claves duplicadas, según el comportamiento requerido. |
| `BINARY_AS_TEXT` / `USE_LOGICAL_TYPE` | Opciones para interpretar columnas de Parquet. |

Para JSON, suele ser práctico cargar primero cada registro a una columna `VARIANT`. Si el archivo es un array JSON externo, `STRIP_OUTER_ARRAY = TRUE` permite interpretar cada elemento del array como una fila.

```sql
CREATE FILE FORMAT SALES_DB.RAW.JSON_FORMAT
  TYPE = JSON
  STRIP_OUTER_ARRAY = TRUE;

CREATE TABLE SALES_DB.RAW.EVENTS_RAW (RAW VARIANT);

COPY INTO SALES_DB.RAW.EVENTS_RAW
FROM @SALES_DB.RAW.LOAD_STAGE/events.json
FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.JSON_FORMAT);

SELECT
  RAW:event_type::STRING AS EVENT_TYPE,
  RAW:customer_id::NUMBER AS CUSTOMER_ID
FROM SALES_DB.RAW.EVENTS_RAW;
```

`VARIANT` permite conservar estructuras semiestructuradas y extraer/castear campos después de la carga. Si hay arrays anidados, `LATERAL FLATTEN` puede convertir sus elementos en filas; no confundirlo con `STRIP_OUTER_ARRAY`, que actúa al leer un array externo del archivo.

Snowflake admite más formatos en carga que en descarga; la guía de estudio enumera CSV/TSV, JSON, Avro, ORC, Parquet y XML para carga, mientras que los formatos de descarga habituales son CSV, JSON y Parquet. El límite de tamaño de un valor `VARIANT` y la lista exacta de formatos pueden cambiar; no memorices el valor histórico de 16 MB como un límite actual sin comprobarlo.

Para cargas paralelas, usa archivos de tamaño razonable y evita tanto una gran cantidad de archivos diminutos como un solo archivo gigantesco. Un warehouse más grande no puede paralelizar un único archivo como si fueran varios; dividirlo puede ayudar. Los 100–250 MB aparecen como una guía práctica en algunos materiales, no como una garantía universal: confirma si la recomendación vigente se refiere al tamaño comprimido o sin comprimir y al método de carga.

### Carga por lotes con `COPY INTO <tabla>`

`COPY INTO <tabla>` carga uno o más archivos de un stage a una tabla. Snowflake paraleliza la operación y utiliza compute de warehouse para cargas bulk. Por esto suele ser adecuado para archivos en lote y grandes volúmenes.

```sql
CREATE TABLE SALES_DB.RAW.SIGNUPS (
  CUSTOMER_ID NUMBER,
  SIGNUP_DATE DATE,
  CHANNEL VARCHAR
);

COPY INTO SALES_DB.RAW.SIGNUPS
FROM @SALES_DB.RAW.LOAD_STAGE/signups/
FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.CSV_FORMAT)
ON_ERROR = 'ABORT_STATEMENT';
```

Es posible seleccionar campos, reordenarlos y aplicar transformaciones compatibles durante `COPY INTO`:

```sql
COPY INTO SALES_DB.RAW.SIGNUPS
  (CUSTOMER_ID, SIGNUP_DATE, CHANNEL)
FROM (
  SELECT
    $1::NUMBER,
    TO_DATE($2, 'YYYY-MM-DD'),
    UPPER($3)
  FROM @SALES_DB.RAW.LOAD_STAGE/signups/
)
FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.CSV_FORMAT);
```

Las transformaciones de `COPY` están sujetas a restricciones; no lo trates como una consulta arbitraria que puede hacer cualquier join, agregación o filtro. Para transformaciones complejas, carga primero a una tabla raw y transforma en un paso SQL posterior.

Opciones de selección que debes reconocer:

- `FILES = (...)` selecciona nombres de archivo concretos.
- `PATTERN = '...'` selecciona archivos por expresión regular.
- `MATCH_BY_COLUMN_NAME` puede mapear columnas por nombre en formatos compatibles; es distinto del mapeo posicional habitual.
- `FORCE = TRUE` vuelve a cargar archivos que Snowflake considera ya cargados. Úsalo con precaución porque puede duplicar datos.
- `PURGE = TRUE` solicita eliminar del stage los archivos que se cargaron correctamente; verifica el stage y la política de retención antes de usarlo.

También existen `SIZE_LIMIT`, `TRUNCATECOLUMNS` y `RETURN_FAILED_ONLY` para controlar tamaño de carga, tratamiento de cadenas largas y detalle del resultado, respectivamente; confirma la sintaxis y restricciones antes de usarlos.

Snowflake mantiene metadata de archivos cargados para evitar duplicaciones accidentales. Como referencia habitual en materiales de estudio, el historial de archivos de `COPY INTO` puede cubrir hasta 64 días y el de Snowpipe hasta 14; los periodos dependen del servicio y pueden cambiar. La identificación puede considerar el nombre y la metadata/huella del archivo, por lo que un archivo modificado puede ser elegible para una nueva carga. `FORCE = TRUE` omite esa protección; reemplazar o vaciar una tabla puede afectar el historial de carga asociado, por lo que no se debe tomar como estrategia de deduplicación.

`LOAD_UNCERTAIN_FILES` permite controlar el tratamiento de archivos antiguos para los que ya no hay metadata suficiente para decidir si se cargaron; úsalo solo tras revisar el riesgo de duplicados. `FILES` y `PATTERN` ofrecen selección más precisa; los límites de cantidad de nombres admitidos pueden cambiar.

Para mapear datos por nombre y guardar metadata del archivo en columnas de destino, `MATCH_BY_COLUMN_NAME` puede combinarse con `INCLUDE_METADATA` en los formatos/escenarios compatibles:

```sql
COPY INTO SALES_DB.RAW.SIGNUPS
  (CUSTOMER_ID, SIGNUP_DATE, CHANNEL, SOURCE_FILE, SOURCE_ROW)
FROM @SALES_DB.RAW.LOAD_STAGE/signups/
FILE_FORMAT = (TYPE = CSV PARSE_HEADER = TRUE)
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE
INCLUDE_METADATA = (
  SOURCE_FILE = METADATA$FILENAME,
  SOURCE_ROW = METADATA$FILE_ROW_NUMBER
);
```

La sintaxis de `INCLUDE_METADATA`, los formatos compatibles y las columnas de metadata disponibles dependen del tipo de carga. Las pseudocolumnas que se suelen reconocer incluyen `METADATA$FILENAME`, `METADATA$FILE_ROW_NUMBER`, `METADATA$FILE_LAST_MODIFIED` y `METADATA$FILE_CONTENT_KEY`.

Para generar una tabla a partir de archivos y permitir evolución de esquema, se puede usar `INFER_SCHEMA`/`USING TEMPLATE` en formatos compatibles. La evolución automática requiere habilitarla en la tabla y cumplir los requisitos de carga por nombre; no infiere ni transforma cualquier cambio arbitrario.

```sql
ALTER TABLE SALES_DB.RAW.SIGNUPS
  SET ENABLE_SCHEMA_EVOLUTION = TRUE;

COPY INTO SALES_DB.RAW.SIGNUPS
FROM @SALES_DB.RAW.LOAD_STAGE/signups/
FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.PARQUET_FORMAT)
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;
```

Después de cargar, valida filas y tipos:

```sql
SELECT COUNT(*) AS ROWS_LOADED
FROM SALES_DB.RAW.SIGNUPS;

SELECT *
FROM SALES_DB.RAW.SIGNUPS
LIMIT 10;
```

### Gestión de errores y validación de carga

`VALIDATION_MODE` permite revisar errores potenciales sin escribir filas en la tabla. Según el caso, se pueden solicitar errores encontrados o filas de muestra.

```sql
COPY INTO SALES_DB.RAW.SIGNUPS
FROM @SALES_DB.RAW.LOAD_STAGE/signups/
FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.CSV_FORMAT)
VALIDATION_MODE = RETURN_ALL_ERRORS;
```

No confundas esta validación previa con `ON_ERROR`, que define el comportamiento de una carga que sí intenta insertar datos.

| Opción `ON_ERROR` | Comportamiento general | Cuándo considerarla |
|---|---|---|
| `ABORT_STATEMENT` | Predeterminada; detiene la carga al encontrar un error. | Feeds controlados donde cualquier registro inválido debe bloquear la carga. |
| `CONTINUE` | Carga filas válidas y omite las inválidas. | Cuando se acepta carga parcial y hay un proceso explícito para revisar/reprocesar errores. |
| `SKIP_FILE` | Omite el archivo que contiene errores. | Lotes de varios archivos donde un archivo defectuoso no debe afectar los demás. |
| `SKIP_FILE_n` / `SKIP_FILE_n%` | Omite archivos cuando los errores alcanzan el umbral indicado. | Tolerancia limitada a errores, con seguimiento y reglas de calidad. |

`SKIP_FILE` y sus umbrales pueden requerir almacenar/bufferizar más contenido antes de decidir y ser más lentos que continuar fila por fila. `CONTINUE` no debe usarse como “éxito sin revisar”: una carga parcial es segura solo si los errores se registran y se corrigen o reprocesan.

Los valores predeterminados no son iguales en todos los caminos: `COPY INTO <tabla>` masivo usa habitualmente `ABORT_STATEMENT`, mientras que Snowpipe usa habitualmente `SKIP_FILE`. `VALIDATION_MODE` ofrece modos como `RETURN_n_ROWS`, `RETURN_ERRORS` y `RETURN_ALL_ERRORS`; este último ayuda a recuperar errores de cargas parciales anteriores cuando aplica. La validación no escribe filas y tiene restricciones, por ejemplo con transformaciones de `COPY` y descargas.

```sql
-- Examina los errores de una carga reciente usando su historial.
SELECT *
FROM TABLE(VALIDATE(
  SALES_DB.RAW.SIGNUPS,
  JOB_ID => '_last'
));

-- Revisa historial de carga (las columnas disponibles dependen de la vista).
SELECT *
FROM TABLE(SALES_DB.INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'SIGNUPS',
  START_TIME => DATEADD('hour', -24, CURRENT_TIMESTAMP())
));
```

Los resultados de `COPY INTO`, `VALIDATE` e historial de carga cumplen propósitos distintos: resumen de la operación, errores de filas y auditoría de archivos/cargas. La retención del historial tiene límites; no asumas que es un archivo permanente de auditoría.

`INFORMATION_SCHEMA.COPY_HISTORY()` sirve para revisar cargas recientes dentro de su ventana; `ACCOUNT_USAGE.COPY_HISTORY` ofrece un historial más amplio con latencia. `ACCOUNT_USAGE.LOAD_HISTORY` se centra en cargas bulk, mientras que `VALIDATE_PIPE_LOAD` y el historial de Snowpipe son vías específicas para investigar pipes. Confirma la retención actual por vista.

### Descarga con `COPY INTO @stage`

`COPY INTO @stage` descarga filas de una tabla o consulta a archivos. Por defecto puede generar varios archivos para paralelizar. Luego se pueden dejar en un stage interno o escribir en una ubicación externa, si la configuración lo permite.

```sql
COPY INTO @SALES_DB.RAW.UNLOAD_STAGE/sales/
FROM (
  SELECT CUSTOMER_ID, SIGNUP_DATE, CHANNEL
  FROM SALES_DB.RAW.SIGNUPS
)
FILE_FORMAT = (TYPE = PARQUET COMPRESSION = SNAPPY);
```

```sql
-- Ejemplo de descarga a CSV en un único archivo.
COPY INTO @SALES_DB.RAW.UNLOAD_STAGE/sales.csv
FROM SALES_DB.RAW.SIGNUPS
FILE_FORMAT = (TYPE = CSV FIELD_OPTIONALLY_ENCLOSED_BY = '"')
SINGLE = TRUE
HEADER = TRUE;
```

- `SINGLE = TRUE` produce un archivo en vez de varios; puede reducir paralelismo y no es una buena elección automática para grandes volúmenes.
- `MAX_FILE_SIZE` orienta el tamaño máximo objetivo de cada archivo de salida; no convierte una descarga grande en una operación necesariamente de archivo único.
- El tipo de `FILE_FORMAT` determina la representación de salida, como CSV o Parquet.
- Para bajar un archivo de un stage interno a la máquina cliente se usa `GET`; para un external stage, se usan las herramientas cloud.
- `HEADER` controla si se escribe un encabezado CSV; `OVERWRITE` puede reemplazar archivos con nombres coincidentes; `PARTITION BY` organiza los archivos por expresión; `INCLUDE_QUERY_ID` ayuda a evitar colisiones de nombres. Revisa los valores por defecto y restricciones en la referencia actual.
- Para salida JSON, prepara una expresión que devuelva una columna `VARIANT`/`OBJECT` (por ejemplo, con `OBJECT_CONSTRUCT`). La salida puede partirse en varios archivos, y el límite de `MAX_FILE_SIZE` depende del destino y de la configuración.
- La descarga estándar admite un subconjunto de formatos —habitualmente CSV, JSON y Parquet—. `SINGLE` y `HEADER` suelen ser `FALSE` si no se indican. Valores como el objetivo inicial de 16 MB y el máximo para destinos externos dependen del servicio/configuración y deben verificarse.

---

## 3.2 Ingesta automática y procesamiento de cambios

### Tasks: programación y orquestación

Una **Task** ejecuta SQL de manera programada o por condición. Una task nueva se crea suspendida; `RESUME` la habilita, `SUSPEND` la pausa y `EXECUTE TASK` inicia una ejecución bajo demanda sin activar permanentemente un schedule. Puede usar un warehouse o cómputo serverless.

```sql
CREATE OR REPLACE TASK SALES_DB.RAW.LOAD_SIGNUPS_TASK
  WAREHOUSE = ETL_WH
  SCHEDULE = '15 MINUTE'
AS
  COPY INTO SALES_DB.RAW.SIGNUPS
  FROM @SALES_DB.RAW.LOAD_STAGE/signups/
  FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.CSV_FORMAT)
  ON_ERROR = 'ABORT_STATEMENT';

ALTER TASK SALES_DB.RAW.LOAD_SIGNUPS_TASK RESUME;
```

Para una task serverless se omite `WAREHOUSE` y se configura el tamaño inicial administrado por Snowflake. El consumo aparece en el historial serverless de tasks; que no use warehouse no significa que sea gratuita. Las tasks serverless requieren privilegios de cuenta adicionales.

La task se ejecuta en el contexto de privilegios del rol propietario, no del usuario que creó la tarea. Los privilegios comunes incluyen `CREATE TASK` en el schema y `EXECUTE TASK` a nivel de cuenta; una task serverless también requiere `EXECUTE MANAGED TASK`. Para una task con warehouse, se necesitan los privilegios de acceso requeridos al warehouse y a los objetos referenciados.

Una task condicional puede activarse cuando haya cambios pendientes:

```sql
CREATE TASK SALES_DB.RAW.PROCESS_SIGNUPS_TASK
  WAREHOUSE = ETL_WH
  WHEN SYSTEM$STREAM_HAS_DATA('SALES_DB.RAW.SIGNUPS_STREAM')
AS
  INSERT INTO SALES_DB.ANALYTICS.SIGNUPS_AUDIT
    (CUSTOMER_ID, ACTION)
  SELECT CUSTOMER_ID, METADATA$ACTION
  FROM SALES_DB.RAW.SIGNUPS_STREAM;
```

En un grafo de tasks, la raíz define el schedule y las tareas descendientes se conectan con `AFTER`. Se debe suspender la raíz antes de modificar el grafo. Un finalizer puede usarse para limpieza/notificación al final del grafo, incluso cuando hubo fallos, conforme a su comportamiento configurado. Funciones como `SYSTEM$TASK_DEPENDENTS_ENABLE` ayudan a habilitar descendientes. Los límites de cantidad de tasks, intervalo mínimo y reintentos cambian; confirma los valores actuales en la documentación.

Parámetros que conviene reconocer incluyen `SUSPEND_TASK_AFTER_NUM_FAILURES`, `ALLOW_OVERLAPPING_EXECUTION`, `USER_TASK_TIMEOUT_MS`, `ERROR_INTEGRATION` y `TASK_AUTO_RETRY_ATTEMPTS`. Para observar tareas, compara `SHOW TASKS`, `INFORMATION_SCHEMA.TASK_HISTORY()` y `ACCOUNT_USAGE.TASK_HISTORY`, teniendo en cuenta sus diferentes ventanas de historial/latencia.

### Dynamic Tables

Una **Dynamic Table** declara el resultado deseado de una consulta; Snowflake administra sus refrescos y dependencias según un objetivo de frescura.

```sql
CREATE OR REPLACE DYNAMIC TABLE SALES_DB.ANALYTICS.SIGNUPS_BY_CHANNEL
  TARGET_LAG = '5 minutes'
  WAREHOUSE = ETL_WH
  REFRESH_MODE = AUTO
AS
SELECT CHANNEL, COUNT(*) AS SIGNUP_COUNT
FROM SALES_DB.RAW.SIGNUPS
GROUP BY CHANNEL;
```

`TARGET_LAG` es una meta de frescura, no un cron exacto ni una garantía de que el refresh siempre terminará dentro del tiempo solicitado. También puede configurarse como `DOWNSTREAM` en tablas intermedias; una tabla posterior puede establecer la meta temporal que define la frescura del pipeline. No dejes todo el grafo en `DOWNSTREAM` si necesitas una meta temporal explícita.

`REFRESH_MODE` puede permitir que Snowflake elija (`AUTO`), solicitar procesamiento incremental (`INCREMENTAL`) o refresco completo (`FULL`). Las consultas admitidas para cada modo varían; una construcción no compatible puede impedir el modo incremental o llevar a otra estrategia. `INITIALIZE` controla cuándo comienza la inicialización, por ejemplo al crear la tabla o al programar su refresco. Los límites de `TARGET_LAG` y las restricciones por modo deben verificarse en la documentación vigente.

Dynamic Tables sirven para transformaciones declarativas expresables como `SELECT`; Tasks con Streams dan más control procedural para CDC a medida, SCD Tipo 2 o lógica que no encaja en el modelo declarativo. Una Dynamic Table no sustituye un procedimiento con lógica arbitraria.

| Característica | Dynamic Table | Stream + Task |
|---|---|---|
| Enfoque | **Declarativo:** defines consulta y meta de frescura. | **Procedural/orquestado:** defines cambios, condiciones y pasos. |
| Quién gestiona el refresco | Snowflake administra dependencias y refresh según configuración. | El usuario define y opera la Task y el procesamiento del Stream. |
| Caso típico | Tabla derivada que debe mantenerse actualizada automáticamente. | CDC/SCD personalizado y lógica de pipeline explícita. |

El historial de refresco se puede investigar con las funciones/vistas `DYNAMIC_TABLE_REFRESH_HISTORY` disponibles y las herramientas de Snowsight; confirma su alcance y retención en la cuenta.

### Comparación de métodos de ingesta

| Método | Entrada | Compute y ritmo | Mejor para |
|---|---|---|---|
| **`COPY INTO <tabla>`** | Archivos en un stage. | Bulk, bajo demanda o con Task; usa warehouse. | Cargas por lotes y backfills. |
| **Snowpipe** | Archivos staged detectados por notificaciones/eventos o mecanismo de ingesta compatible. | Carga continua/automática en micro-lotes; compute serverless administrado por Snowflake. | Archivos que llegan continuamente a un stage. |
| **Snowpipe Streaming** | Registros enviados directamente mediante SDK/connector. | Ingesta de baja latencia, sin esperar a agrupar primero archivos en un stage. | Filas/eventos continuos, por ejemplo desde una aplicación o Kafka. |
| **`INSERT` / `INSERT ... VALUES`** | Filas expresadas en SQL o producidas por otra consulta. | Ejecución SQL normal, generalmente con warehouse. | Volúmenes pequeños o datos creados dentro de Snowflake; no sustituye una carga bulk de archivos. |
| **Connectors (p. ej., Kafka o Spark)** | Datos de una aplicación/plataforma externa. | Depende del conector y del método de escritura/configuración. | Integrar Snowflake con una plataforma concreta. |
| **Openflow** | Flujos de datos orquestados desde fuentes externas. | Depende del servicio y de la configuración del flujo. | Integraciones/flows gestionados; prioridad baja para este examen según la guía. |

### Snowpipe

**Snowpipe** automatiza la carga de archivos nuevos desde un stage a una tabla. En una configuración de auto-ingest, el almacenamiento cloud emite notificaciones de llegada; Snowpipe las usa para procesar archivos sin requerir que una persona ejecute `COPY INTO` cada vez.

```sql
CREATE OR REPLACE PIPE SALES_DB.RAW.SIGNUPS_PIPE
  AUTO_INGEST = TRUE
AS
  COPY INTO SALES_DB.RAW.SIGNUPS
  FROM @SALES_DB.RAW.EXT_LOAD_STAGE/signups/
  FILE_FORMAT = (FORMAT_NAME = SALES_DB.RAW.CSV_FORMAT)
  ON_ERROR = 'CONTINUE';
```

Para auto-ingest se configura además el mecanismo de notificación del proveedor cloud y se asocia de forma segura al pipe; `AUTO_INGEST = TRUE` por sí solo no crea ni autoriza toda la cadena de eventos.

El mecanismo de eventos depende del proveedor:

| Proveedor | Patrón frecuente |
|---|---|
| **AWS S3** | Notificaciones de S3 hacia una cola SQS administrada/asociada por Snowflake; el estado del pipe ayuda a obtener el notification channel. |
| **Azure** | Eventos de Event Grid y una notification integration compatible con Azure Storage Queue. |
| **GCS** | Eventos de almacenamiento publicados mediante Pub/Sub y la integración configurada para GCP. |

En AWS, la configuración de notificaciones suele usar el `notification_channel` del pipe. En Azure y GCP se necesita configurar la integración de notificación de acuerdo con la arquitectura de la cuenta. Snowpipe también puede invocarse mediante la API REST para notificar archivos sin auto-ingest por eventos.

- Snowpipe es serverless desde la perspectiva del usuario: no hay que asignarle un virtual warehouse para cada carga.
- Snowpipe incurre en consumo/costo de servicio serverless; “sin warehouse” no significa “sin costo”.
- Procesa archivos que llegan al stage; no es el método de baja latencia por fila de Snowpipe Streaming.
- La metadata del pipe ayuda a gestionar archivos procesados y evitar recargas accidentales. Tiene límites de retención; para controlar duplicados duraderos, diseña idempotencia en la tabla/pipeline.
- Monitorea estado, errores e historial del pipe antes de asumir que cada evento resultó en filas cargadas.

```sql
SELECT SYSTEM$PIPE_STATUS('SALES_DB.RAW.SIGNUPS_PIPE');

ALTER PIPE SALES_DB.RAW.SIGNUPS_PIPE
  SET PIPE_EXECUTION_PAUSED = TRUE;

-- Una vez corregida la configuración:
ALTER PIPE SALES_DB.RAW.SIGNUPS_PIPE
  SET PIPE_EXECUTION_PAUSED = FALSE;

ALTER PIPE SALES_DB.RAW.SIGNUPS_PIPE REFRESH;
```

`ALTER PIPE ... REFRESH` sirve para buscar archivos elegibles que llegaron antes o no fueron notificados, dentro de la ventana permitida por el servicio. No garantiza recuperar indefinidamente cualquier archivo antiguo. El `COPY` de un pipe no se modifica como si fuera una carga bulk editable; para cambiar su definición suele requerirse suspender/recrear el pipe, planificando el riesgo de duplicados. `PURGE` no es una opción general para los pipes: define por separado el ciclo de vida/borrado de los archivos.

- Snowpipe no garantiza el orden de carga de los archivos.
- La latencia es de baja latencia basada en archivos, no una garantía de segundos; el rendimiento real depende de carga y eventos.
- Si se pierde metadata de seguimiento o se recrea un pipe, verifica cómo evitar reprocesar archivos.
- El costo es serverless y la unidad/modelo de precios puede cambiar; consulta la tabla vigente. No memorices una tarifa fija por archivo como regla universal.

### Snowpipe Streaming

**Snowpipe Streaming** ingiere filas directamente desde clientes compatibles, como SDKs o conectores, sin usar el patrón de “esperar archivos en un stage y ejecutar `COPY INTO`”. Se orienta a latencia menor y eventos/filas continuos.

| Aspecto | Snowpipe | Snowpipe Streaming |
|---|---|---|
| Entrada | Archivos que llegan a un stage. | Filas/registros enviados por un cliente/SDK compatible. |
| ¿Requiere stage de archivos como paso de entrada? | Sí. | No en el patrón de ingesta de filas. |
| Compute | Serverless; no requiere asignar un virtual warehouse al pipe. | Ingesta administrada/serverless; no usa `COPY INTO` sobre un stage de archivos. |
| Ritmo | Carga automática de archivos, típicamente en micro-lotes. | Flujo continuo de registros con baja latencia. |
| Ejemplo mental | “El proveedor deposita archivos; cárgalos cuando lleguen.” | “Llegan eventos IoT; ingrésalos continuamente.” |
| Decisión típica | La unidad que entrega la fuente es un archivo. | La unidad que entrega la fuente es un evento/fila y la latencia importa. |

Distinción de examen:

- **Snowpipe:** archivos staged → carga automática a tabla.
- **Snowpipe Streaming:** registros enviados en un stream de ingesta → tabla.
- **`COPY INTO`:** archivos staged → carga bulk iniciada explícitamente o desde una Task.

La elección depende de la forma y latencia del dato. No elijas Streaming solo porque la fuente “se actualiza a menudo”: verifica si entrega archivos o eventos/filas, y si la prioridad es latencia por fila o carga por lotes.

**Pregunta típica:** “Llegan eventos IoT continuamente y se requiere baja latencia, sin esperar a que se acumulen archivos. ¿Qué elegir?” → **Snowpipe Streaming**, no Snowpipe.

Snowpipe Streaming usa **channels** como conexiones lógicas de escritura y tokens de offset para reanudar la ingesta y gestionar checkpoints. La semántica exactly-once depende del uso correcto del SDK/cliente y de los offsets; no la asumas automáticamente si el consumidor no persiste y reenvía esos valores correctamente.

Hay arquitecturas de Snowpipe Streaming que escriben filas directamente y opciones de alto rendimiento que usan un pipe como punto de entrada. Los nombres, SDKs recomendados, métodos de Kafka y telemetría de clientes/archivos migrados evolucionan; distingue el concepto (filas, canales, offsets, baja latencia) y valida la arquitectura vigente antes de memorizar nombres exactos.

Para Kafka, reconoce la diferencia entre configurar la ingesta por archivos mediante Snowpipe y enviar registros mediante Snowpipe Streaming. La propiedad exacta del conector y los nombres de los métodos dependen de la versión del conector.

### Streams: change data capture (CDC)

Un **Stream** expone cambios en una tabla u objeto compatible desde un offset. No es otra tabla que almacena una copia independiente de todas las filas; permite consumir cambios y avanzar el offset cuando las operaciones consumidoras se confirman.

Columnas metadata que conviene reconocer:

| Columna | Qué indica |
|---|---|
| `METADATA$ACTION` | Si el registro representa una inserción o una eliminación en el conjunto de cambios. |
| `METADATA$ISUPDATE` | Señala filas asociadas con una actualización; una actualización puede representarse como borrado e inserción. |
| `METADATA$ROW_ID` | Identificador asociado a la fila para seguimiento de cambios. |

```sql
CREATE OR REPLACE STREAM SALES_DB.RAW.SIGNUPS_STREAM
  ON TABLE SALES_DB.RAW.SIGNUPS;

SELECT
  CUSTOMER_ID,
  METADATA$ACTION,
  METADATA$ISUPDATE,
  METADATA$ROW_ID
FROM SALES_DB.RAW.SIGNUPS_STREAM;
```

Tipos que debes distinguir:

| Tipo de Stream | Cambios/caso de uso |
|---|---|
| **Standard** | Captura cambios de inserción, actualización y eliminación para el objeto compatible. |
| **Append-only** | Captura inserciones; optimizado cuando el caso de uso solo agrega filas y no necesita reconciliar actualizaciones/eliminaciones. |
| **Insert-only** | Aplica a objetos compatibles con semántica insert-only, como ciertos objetos externos; no lo supongas como opción normal para cualquier tabla interna. |

```sql
SELECT SYSTEM$STREAM_HAS_DATA('SALES_DB.RAW.SIGNUPS_STREAM');
```

`SYSTEM$STREAM_HAS_DATA` ayuda a decidir si hay cambios pendientes; un `TRUE` no procesa los datos. El consumidor aún debe ejecutar una operación que lea/procese el Stream. No dejes el offset sin consumir indefinidamente: considera la retención de datos de origen y el riesgo de que el Stream quede stale.

Si se necesita inicializar un consumidor con las filas ya existentes, `SHOW_INITIAL_ROWS = TRUE` permite que la lectura inicial del stream las presente como inserciones, según la configuración soportada. Un Stream puede crearse sobre objetos compatibles como tablas, vistas, tablas externas, directory tables y dynamic tables; los tipos de stream válidos dependen del objeto (por ejemplo, ciertas fuentes externas usan semántica insert-only).

Un mismo Stream está diseñado para un offset/consumidor: si varios procesos deben seguir los cambios de forma independiente, crea un Stream para cada consumidor. En una transacción explícita, leer cambios y confirmar el DML asociado determina cuándo avanza el offset; un `SELECT` aislado no lo consume.

El Stream puede quedar **stale** si su offset deja de estar dentro de la retención disponible de la fuente; en ese caso se debe recrear y puede ser necesario volver a sincronizar el consumidor. Snowflake puede extender la retención de la tabla de origen para dar tiempo a los streams, hasta el límite configurado por `MAX_DATA_EXTENSION_TIME_IN_DAYS`. Inspecciona `STALE`/`STALE_AFTER` en `SHOW STREAMS` y consume los cambios oportunamente. No memorices un valor predeterminado de días sin comprobar la cuenta actual.

Si no se desea crear un objeto Stream, la cláusula `CHANGES` permite consultar cambios cuando el change tracking está habilitado:

```sql
ALTER TABLE SALES_DB.RAW.SIGNUPS SET CHANGE_TRACKING = TRUE;

SELECT *
FROM SALES_DB.RAW.SIGNUPS
  CHANGES(INFORMATION => DEFAULT)
  AT (TIMESTAMP => DATEADD(HOUR, -1, CURRENT_TIMESTAMP()));
```

La lectura/captura de cambios no es lo mismo que procesarlos con una Task. El costo de un Stream no debe confundirse con el cómputo que ejecuta su consumidor; la retención extendida puede afectar almacenamiento.

### Patrón Stream + Task

Un patrón común es crear una Task que se active cuando el Stream tenga datos. La Task procesa los cambios y los escribe en una tabla destino.

```sql
CREATE OR REPLACE TASK SALES_DB.RAW.PROCESS_SIGNUPS_TASK
  WAREHOUSE = ETL_WH
  WHEN SYSTEM$STREAM_HAS_DATA('SALES_DB.RAW.SIGNUPS_STREAM')
AS
  INSERT INTO SALES_DB.ANALYTICS.SIGNUPS_AUDIT
    (CUSTOMER_ID, ACTION, IS_UPDATE, ROW_ID)
  SELECT
    CUSTOMER_ID,
    METADATA$ACTION,
    METADATA$ISUPDATE,
    METADATA$ROW_ID
  FROM SALES_DB.RAW.SIGNUPS_STREAM;

ALTER TASK SALES_DB.RAW.PROCESS_SIGNUPS_TASK RESUME;
```

La condición evita ejecutar el procesamiento cuando no hay cambios pendientes. Verifica además que el rol propietario tenga los privilegios para ejecutar la Task y leer/escribir los objetos. El SQL debe reflejar las columnas reales del Stream y de la tabla destino.

Para grafos más amplios, solo la raíz define el schedule y las dependientes usan `AFTER`; una task puede depender de más de una task anterior. Suspende la raíz antes de modificar el grafo y habilita los descendientes de forma controlada. Finalizer tasks sirven para trabajo de cierre, por ejemplo limpieza o notificación. `SYSTEM$SET_RETURN_VALUE` y `SYSTEM$GET_PREDECESSOR_RETURN_VALUE` pueden pasar valores entre tareas en escenarios compatibles.

El límite de tasks por grafo, mínimo de schedule y comportamiento de reintentos son detalles que pueden cambiar. Aprende el patrón del DAG y confirma cifras exactas en la documentación.

Para ejecución serverless, se omite `WAREHOUSE` y se define el tamaño inicial administrado, según los parámetros admitidos:

```sql
CREATE TASK SALES_DB.RAW.DAILY_CLOSE_TASK
  SCHEDULE = 'USING CRON 0 2 * * * America/Buenos_Aires'
  USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE = 'MEDIUM'
AS
  CALL SALES_DB.RAW.CLOSE_DAY();
```

Consulta `INFORMATION_SCHEMA.TASK_HISTORY()` para una ventana operacional reciente y `ACCOUNT_USAGE.TASK_HISTORY` para auditoría histórica, validando latencia y retención.

---

## 3.3 Drivers, conectores e integraciones

### Drivers vs. connectors vs. integrations

| Componente | Qué aporta | Ejemplos / contexto |
|---|---|---|
| **Driver** | Interfaz cliente para que una aplicación se conecte a Snowflake y ejecute SQL desde un lenguaje o protocolo. | JDBC, ODBC, Snowflake Connector for Python, Node.js, Go y .NET. |
| **Connector** | Integración para conectar Snowflake con una plataforma/aplicación concreta o mover datos entre ellas. | Snowflake Connector for Kafka, Snowflake Connector for Spark y conectores de herramientas de BI/ETL. |
| **Integration object** | Objeto de Snowflake que guarda/configura una relación segura con un servicio o sistema externo. | Storage Integration, API Integration, Git Integration. |
| **SQL API** | API REST para enviar sentencias SQL por HTTP cuando el cliente no usa un driver tradicional. | Aplicación web/servicio que integra SQL mediante HTTP. |

Los términos pueden aparecer en nombres de productos que se solapan; para resolver preguntas, identifica la función: conectarse desde código, mover datos con una plataforma específica o autorizar acceso a un servicio externo.

**Reconocimiento rápido:** JDBC/ODBC y los drivers de Python, Node.js, Go o .NET permiten a aplicaciones cliente conectarse y enviar operaciones a Snowflake. Kafka Connector y Spark Connector integran Snowflake con sus plataformas; no son los mismos objetos que Storage/API/Git Integration.

El conector de Spark puede empujar operaciones compatibles para ejecutarlas en Snowflake (*pushdown*); no asumas que todo el conjunto de datos se descarga necesariamente a Spark. Para una aplicación que necesita enviar SQL por HTTP sin un driver, considera la SQL API. Los nombres de conectores soportados dependen de la versión y producto.

### Storage Integration

Se usa con external stages para autorizar el acceso de Snowflake a ubicaciones de almacenamiento cloud, mediante la configuración de identidad/permisos del proveedor. Evita guardar claves cloud directamente en definiciones de stage.

**No confundir:** una Storage Integration resuelve confianza y autorización al almacenamiento; `FILE_FORMAT` describe los bytes; `COPY INTO` realiza la carga/descarga.

La integración define ubicaciones permitidas y se combina con una relación de confianza del lado cloud. En AWS, `DESC INTEGRATION` devuelve valores que el administrador usa para configurar la trust policy del rol IAM; Azure y GCS requieren pasos equivalentes con sus identidades/roles. Una integración es un objeto de cuenta y puede reutilizarse en stages dentro de su alcance permitido.

```sql
CREATE STORAGE INTEGRATION SALES_S3_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = '<AWS_ROLE_ARN>'
  STORAGE_ALLOWED_LOCATIONS = ('s3://company-raw/landing/')
  STORAGE_BLOCKED_LOCATIONS = ('s3://company-raw/landing/restricted/');

DESC INTEGRATION SALES_S3_INT;
GRANT USAGE ON INTEGRATION SALES_S3_INT TO ROLE ETL_ROLE;
```

Guarda ARN, IDs externos y credenciales reales en el sistema de configuración/secretos correspondiente; los valores del ejemplo son marcadores, no deben copiarse como si fueran credenciales funcionales.

### API Integration

Una API Integration configura el acceso seguro a un servicio API externo en las funciones compatibles de Snowflake, por ejemplo cuando una funcionalidad necesita comunicarse con un endpoint externo. No reemplaza una Storage Integration para leer un bucket como stage.

No confundas **External Function** con una UDF que hace una llamada HTTP por su cuenta: una External Function suele conectarse mediante API Integration; código Python/Java que accede directamente a un endpoint externo requiere una External Access Integration con reglas de red de salida y secretos autorizados. Para Git repositorios, API Integration usa el proveedor Git compatible (`git_https_api`) y credenciales permitidas, si el repositorio las requiere.

| Tipo de integración | Para qué sirve |
|---|---|
| **Storage Integration** | Autorizar stages externos/almacenamiento externo. |
| **API Integration** | Autorizar endpoints para External Functions o acceso a Git, según el proveedor configurado. |
| **Notification Integration** | Notificaciones de auto-ingest en ciertos proveedores, errores de pipes/tasks, alertas o email. |
| **External Access Integration** | Permitir que código compatible contacte servicios externos mediante network rules y secrets. |
| **Security Integration** | Configuración de SAML, SCIM u OAuth. |
| **Catalog Integration** | Conectar catálogos externos para tablas compatibles, como ciertos escenarios Iceberg. |

### Git Integration

Una Git Integration permite que objetos/capacidades compatibles de Snowflake accedan a un repositorio Git, sus ramas y archivos. Sirve para código y artefactos versionados; no es un conector de filas ni un stage de datos.

El patrón de configuración incluye un secret cuando el repositorio es privado, una API Integration permitida para el prefijo del proveedor Git y el objeto Git Repository. `FETCH` sincroniza el contenido disponible para usarlo desde rutas del repositorio. Repositorios públicos pueden no necesitar credenciales, según el proveedor. Revisa permisos, versión del flujo y operaciones de escritura soportadas: el objeto de repositorio usado por SQL no debe asumirse como un canal universal de `push`.

```sql
CREATE API INTEGRATION GIT_API_INT
  API_PROVIDER = git_https_api
  API_ALLOWED_PREFIXES = ('https://github.com/company/')
  ENABLED = TRUE;

CREATE GIT REPOSITORY SALES_DB.DEV.ETL_REPO
  API_INTEGRATION = GIT_API_INT
  ORIGIN = 'https://github.com/company/etl.git';

ALTER GIT REPOSITORY SALES_DB.DEV.ETL_REPO FETCH;
LIST @SALES_DB.DEV.ETL_REPO/branches/main/;
```

Las rutas para branches, tags y commits permiten seleccionar una versión concreta del código. No guardes tokens en SQL versionado ni en el repositorio; con repositorios privados, configura secrets y grants mediante el proceso aprobado.
Para un repositorio privado, comprueba que la API Integration permita el secret mediante `ALLOWED_AUTHENTICATION_SECRETS` y que el repositorio lo asocie con `GIT_CREDENTIALS`; el ejemplo anterior omite ese cableado porque representa el patrón público.

### Regla de selección rápida

- **Mi aplicación debe conectarse y enviar SQL:** driver.
- **Quiero integrar una plataforma como Kafka/Spark:** connector correspondiente.
- **Snowflake necesita leer/escribir en un bucket externo:** external stage + Storage Integration.
- **Una función compatible debe llamar un endpoint externo:** API Integration (y configuración asociada).
- **Quiero acceder a código guardado en un repositorio:** Git Integration.

---

## Confusiones frecuentes del examen

1. **`PUT` no es `COPY INTO`:** `PUT` sube archivos locales a un stage interno desde un cliente; `COPY INTO <tabla>` carga registros desde un stage a una tabla.
2. **`GET` no descarga filas de una tabla:** obtiene archivos desde un stage interno al equipo cliente. Para exportar filas, usa `COPY INTO @stage`.
3. **Stage no es tabla:** contiene/referencia archivos; `LIST` no carga esos archivos.
4. **Directory Table no es External Table:** la primera inventaría archivos; la segunda permite consultar datos externos en forma tabular.
5. **`VALIDATION_MODE` no es `ON_ERROR`:** el primero inspecciona sin cargar; el segundo decide cómo tratar errores durante la carga.
6. **`CONTINUE` puede dejar carga parcial:** audita los errores, notifícalos y define cómo reprocesar filas rechazadas.
7. **`FORCE=TRUE` puede duplicar datos:** omite la protección basada en historial de carga de archivos.
8. **Snowpipe no requiere un warehouse asignado, pero sí tiene costo:** usa compute serverless.
9. **Snowpipe y Snowpipe Streaming no procesan lo mismo:** archivos staged frente a registros enviados directamente.
10. **Stream no es una copia completa ni una tabla de almacenamiento CDC:** expone cambios desde un offset; hay que consumirlos.
11. **Task empieza suspendida:** tener un `SCHEDULE` no significa que ya se esté ejecutando.
12. **`TARGET_LAG` no es el intervalo exacto de refresco:** es el objetivo de frescura de una Dynamic Table.
13. **Storage Integration no define el formato del archivo:** autoriza acceso cloud; `FILE_FORMAT` interpreta el archivo.
14. **Openflow:** la guía indica que no se evaluará hasta su disponibilidad general; entender el concepto, sin desplazar los temas prioritarios.
15. **Alcance de los objetivos:** Tasks y Dynamic Tables se repasan dentro de 3.2 (ingesta automática/orquestación), no como parte de 3.1.
16. **Permisos de stage:** `READ`/`WRITE` corresponden a stages internos con nombre; external stages usan `USAGE`. User/table stages tienen restricciones propias.
17. **Metadatos de carga no son deduplicación permanente:** `FORCE` puede reprocesar archivos y la retención del historial tiene límites.
18. **Snowpipe no garantiza orden ni latencia exacta:** archivos por eventos; Streaming ingiere filas por channels y offsets, pero la semántica exactly-once requiere manejo correcto del cliente.
19. **Stream stale:** recrearlo puede requerir resincronizar el consumidor; un Stream debe mantenerse separado por consumidor independiente.
20. **Task serverless no es gratis:** omitir `WAREHOUSE` cambia el tipo de cómputo y sus permisos/costos, no elimina el costo.
21. **External Function vs. External Access Integration:** API Integration para external functions; External Access Integration para código compatible que hace llamadas de salida.

## Hoja de memorización: temas de mayor prioridad

| Categoría | Recuerda |
|---|---|
| **Carga** | User/table/named stage; `PUT`/`GET` para internal stages; `COPY INTO tabla` carga y `COPY INTO @stage` descarga; `VALIDATION_MODE` inspecciona, `ON_ERROR` controla la carga. |
| **Formatos** | CSV y headers; JSON a `VARIANT`; `STRIP_OUTER_ARRAY` para un array externo; `FLATTEN` para arrays anidados; evolución de esquema requiere configuración compatible. |
| **Automatización** | Snowpipe para archivos; Snowpipe Streaming para eventos/filas; Streams para CDC; Tasks para orquestación; Dynamic Tables para resultados declarativos con `TARGET_LAG`. |
| **Conectividad** | Drivers/SQL API para aplicaciones; Kafka/Spark Connectors para plataformas; Storage/API/External Access/Git Integrations cumplen propósitos distintos. |

Las cifras exactas que pueden cambiar (límites de tamaño, retención, intervalo mínimo de schedule, número máximo de tasks y tarifas de Snowpipe/Streaming) se deben comprobar en la documentación vigente. El archivo complementario incluye notas de memoria sobre estos puntos, pero no se deben tratar como valores garantizados.

Openflow se menciona en la guía, pero con la nota de que no se evaluará hasta que esté disponible de forma general. Funciones de IA para leer documentos, Cortex Search/Agents y pipelines de audio/video de `notes.md` no son el foco del Dominio 3; no les dediques tiempo de repaso de carga/conectividad si aún faltan los objetivos oficiales.

## Repaso rápido

- **Recuerdo:** ¿qué método elegirías para procesar automáticamente archivos nuevos que llegan a un bucket externo?
  - **Respuesta esperada:** External stage con acceso seguro y Snowpipe auto-ingest, configurando también las notificaciones del proveedor cloud.
- **Aplicación:** recibes eventos continuamente y necesitas menor latencia que esperar a que se acumulen archivos. ¿Qué compararías?
  - **Respuesta esperada:** Snowpipe Streaming frente a Snowpipe; Streaming recibe filas/registros, mientras Snowpipe procesa archivos staged.
- **Recuerdo:** ¿qué dirección representa cada variante de `COPY INTO`?
  - **Respuesta esperada:** `COPY INTO tabla FROM @stage` carga; `COPY INTO @stage FROM tabla/consulta` descarga.
- **Aplicación:** una aplicación Python debe conectarse para enviar SQL, mientras otro equipo integra eventos desde Kafka. ¿Qué tipos de herramienta considerarías?
  - **Respuesta esperada:** Python Connector/driver para la aplicación; Kafka Connector para la integración con Kafka.
- **Aplicación:** el archivo tiene registros JSON con un array externo. ¿Qué configuración permite convertir cada elemento en una fila al cargar?
  - **Respuesta esperada:** File format JSON con `STRIP_OUTER_ARRAY = TRUE`, cargando el contenido en una columna `VARIANT` si se busca conservar la estructura.
- **Aplicación:** se desea ejecutar una transformación solo cuando existan cambios nuevos en una tabla. ¿Qué componentes encajan?
  - **Respuesta esperada:** Stream para exponer cambios y Task con `WHEN SYSTEM$STREAM_HAS_DATA(...)` para procesarlos.
- **Aplicación:** Snowflake necesita acceder a un bucket de S3 sin credenciales incrustadas en el stage. ¿Qué objeto es relevante?
  - **Respuesta esperada:** Storage Integration, además de configurar la confianza/permisos del lado de AWS.
- **Aplicación:** se pide una tarea programada que actualice una tabla derivada con la menor lógica de orquestación manual posible; la transformación se puede expresar con un `SELECT`. ¿Qué dos alternativas compararías y qué detalle distingue la elección?
  - **Respuesta esperada:** Dynamic Table para la solución declarativa según `TARGET_LAG`; Stream + Task si se necesita CDC procedural/control explícito.
- **Aplicación:** dos pipelines deben procesar independientemente los mismos cambios. ¿Deberían compartir un solo Stream?
  - **Respuesta esperada:** no; crea un Stream por consumidor independiente para evitar que el consumo de uno avance el offset que necesita el otro.
- **Aplicación:** una consulta `COPY INTO` falló y necesitas inspeccionar errores sin insertar filas. ¿Qué mecanismo eliges?
  - **Respuesta esperada:** `VALIDATION_MODE`; `ON_ERROR` se usa para decidir el comportamiento de una carga que sí intenta ejecutarse.


## Fuentes integradas

- [Guía de estudio SnowPro Core C03 (PDF)](./SnowProCoreStudyGuideC03_ESP%20(1).pdf)
- [Apuntes snowflake_3 (DOCX)](./snowflake_3.docx)
- [notes.md](./notes.md)
- [Complemento falta_modulo_3.md](./falta_modulo_3.md) (integrado selectivamente; validar cifras, costos, sintaxis y disponibilidad que el propio complemento identifica como variables).


| 2 | **A** | Los stages de tabla **no admiten transformaciones** en COPY. Es una limitación clásica. 
| 4 | **D** | Precedencia: **COPY > stage > tabla**. |
| 6 | **C** | `PARSE_HEADER` y `SKIP_HEADER` son **incompatibles**. |
| 9 | **B** | Los metadatos de carga son **de la tabla**; `CREATE OR REPLACE` los borra. Es una trampa típica. |
| 15 | **B** | `_last` es la última carga **de la sesión actual**. Para una ejecución anterior de otra sesión hay que usar su **query ID**. |
se puede tener un stream sobre un stage q tiene un directory table
| 23 | **B, D** | `REFRESH` cubre los últimos **7 días**. Para archivos más antiguos se usa un COPY manual. El pipe solo reacciona a eventos nuevos. | (SNOWPIPE)
| 25 | **A, E** | Snowpipe es serverless, **no garantiza el orden** y tarda alrededor de un minuto. `PURGE` no se admite en un pipe. |
| 26 | **B** | La definición del COPY de un pipe no se puede modificar: hay que **recrearlo**. Al recrearlo se pierde su historial de carga y hay riesgo de duplicados. |
| 32 | **D** | La extensión automática llega hasta `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 por defecto). A los 20 días el stream está vencido (stale). |
C. `CREATE STREAM st ON TABLE t SHOW_INITIAL_ROWS = TRUE;`: la primera lectura devuelve las filas existentes como INSERT, y después solo los cambios.
| 34 | **B** | El rol propietario necesita **`EXECUTE TASK`** (privilegio de cuenta). |
| 37 | **D** | La **finalizer task** se ejecuta siempre al final del grafo, incluso si hubo fallos. Una task hija con `AFTER` no se ejecuta si falla alguna task previa. |
| 42 | **C** | Sin poder instalar drivers, la opción es la **SQL API (REST)**. |
| 43 | **B, D** | El conector de Spark hace **push-down** a Snowflake, y esas consultas se ejecutan en un warehouse que consume créditos. |
| 44 | **A, E** | En modo Snowpipe usa un stage interno y pipes; en modo Snowpipe Streaming inserta filas directamente. | KAFKA
| 46 | **B, C** | Crear integraciones requiere `CREATE INTEGRATION` (son objetos de cuenta). Usarlas en un stage requiere `USAGE` sobre la integración. Una misma integración sirve para varios stages. |
| 50 | **D** | Las **external functions** requieren una **API integration** (con API Gateway, API Management o Google API Gateway). |


**Pregunta 52** (3.3 Componentes de external access) [Seleccione 3 de 5]
¿Qué **tres** componentes forman parte de la configuración para que un procedimiento de Python acceda a un servicio externo con autenticación?
A. Una **network rule** con `MODE = EGRESS`.
C. Un **secret** con las credenciales.
D. La cláusula `EXTERNAL_ACCESS_INTEGRATIONS` (y `SECRETS`) en la definición del procedimiento.
| 53 | **C** | La integración con Git usa una API integration `git_https_api` + secret + `CREATE GIT REPOSITORY`. |
| 54 | **A** | El repositorio en Snowflake es un clon de solo lectura: hay que hacer **`FETCH`** para traer los cambios. |
| 55 | **D** | Los errores de pipes (y de tasks) se notifican con `ERROR_INTEGRATION` y una notification integration de tipo `QUEUE`. |
| 57 | **C** | Directory table con `AUTO_REFRESH` + stream sobre el stage + task + `AI_PARSE_DOCUMENT` es el patrón para datos no estructurados. COPY no carga PDF. |