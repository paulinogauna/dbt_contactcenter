Abajo están las secciones que faltaban en tu resumen del Dominio 1, en Markdown y con el mismo estilo que tu material. Puedes copiar el bloque y pegarlo entero.

Antes de usarlo:

Qué está confirmado: lo de Gen2 lo verifiqué en la documentación oficial de Snowflake.
Qué conviene revisar: el resto lo escribí de memoria, sin comprobarlo en esta conversación. Contrasta con la documentación vigente estos puntos: los créditos por hora de Gen2 y de Snowpark-optimized, qué funciones trae cada edición, los roles que dan acceso a costos en Snowsight, si las tablas Iceberg con catálogo externo admiten escritura, el detalle de la caché de resultados (si exige el mismo rol o solo los privilegios necesarios) y la lista de funciones de IA, que cambia seguido.
MARKDOWN

# Módulo 1 — Complemento: temas faltantes para el examen COF-C03

---

## 1.1 (complemento) Ediciones, facturación de Cloud Services y cachés

### Ediciones: tabla de decisión

| Necesidad del escenario | Edición mínima |
|---|---|
| Funcionalidad base, Time Travel de hasta 1 día, clonación, sharing, Snowpipe | **Standard** |
| Warehouses multi-cluster | **Enterprise** |
| Time Travel de hasta 90 días | **Enterprise** |
| Vistas materializadas | **Enterprise** |
| Search Optimization Service | **Enterprise** |
| Query Acceleration Service | **Enterprise** |
| Masking policies, row access policies, tagging, clasificación | **Enterprise** |
| `ACCESS_HISTORY` (linaje y auditoría por columna) | **Enterprise** |
| Re-cifrado periódico (`PERIODIC_DATA_REKEYING`) | **Enterprise** |
| Tri-Secret Secure (clave del cliente + clave de Snowflake) | **Business Critical** |
| Conectividad privada (AWS PrivateLink, Azure Private Link, GCP PSC) | **Business Critical** |
| Datos regulados (HIPAA/PHI, PCI DSS) | **Business Critical** |
| Failover/failback de cuentas y client redirect | **Business Critical** |
| Entorno completamente aislado y dedicado (sin hardware compartido con otras cuentas) | **Virtual Private Snowflake (VPS)** |

**Regla de examen:** las ediciones son acumulativas (Standard ⊂ Enterprise ⊂ Business Critical ⊂ VPS). Cuando preguntan por la edición **mínima**, elige la más baja que cubra *todas* las funciones pedidas. VPS casi siempre es un distractor, salvo que el escenario pida aislamiento total.

### Facturación de la capa de Cloud Services: la regla del 10%

- Cloud Services consume créditos (compilación, metadatos, autenticación, etc.).
- **Solo se factura la parte que supera el 10% del consumo diario de los warehouses.**
- Ejemplo: warehouses = 200 créditos/día → umbral = 20. Si Cloud Services consumió 26 → se facturan **6**.
- Si Cloud Services consume menos del 10% → se facturan **0**.
- El ajuste se calcula **por día** (UTC). Ver `METERING_DAILY_HISTORY` (columna `CREDITS_ADJUSTMENT_CLOUD_SERVICES`).

### Cachés: matices que el examen evalúa

| Caché | Dónde vive | Duración | Reglas clave |
|---|---|---|---|
| **Caché de resultados** | Cloud Services | 24 h; se renueva con cada reutilización, hasta **31 días** como máximo | La consulta tiene que ser igual; los datos no deben haber cambiado; sin funciones no deterministas (`CURRENT_TIMESTAMP()`, `RANDOM()`, `UUID_STRING()`); el rol tiene que tener los privilegios necesarios. **No necesita un warehouse encendido.** Se comparte entre usuarios. |
| **Caché de metadatos** | Cloud Services | Permanente (se mantiene con los datos) | Responde **sin warehouse**: `COUNT(*)`, `MIN`/`MAX` sobre columnas numéricas o de fecha, `SHOW`, `DESCRIBE`. **No** responde `AVG`, `COUNT(DISTINCT)` ni `SELECT *`. |
| **Caché del warehouse (SSD local)** | Cada warehouse | Mientras el warehouse esté encendido | Se **pierde al suspender**. No se comparte entre warehouses. En el Query Profile aparece como *"Percentage scanned from cache"*. |

```sql
-- Desactivar la caché de resultados (para benchmarks)
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Se resuelven con metadatos (sin reanudar el warehouse)
SELECT COUNT(*) FROM ventas;
SELECT MAX(id_venta) FROM ventas;
Trampas:

"Cambié de warehouse y la consulta volvió en 50 ms" → fue la caché de resultados, que no depende del warehouse.
"Suspender el warehouse borra la caché de resultados" → falso.
1.2 (complemento) Herramientas: SnowSQL, SnowCD, PUT/GET y Snowsight
Comparación de clientes
Herramienta	Qué es	Cuándo elegirla en el examen
Snowsight	Interfaz web	Trabajo interactivo, dashboards, monitoreo, Notebooks, Streamlit, carga de archivos por interfaz.
Snowflake CLI (snow)	CLI actual y recomendada	CI/CD, despliegue de Streamlit y Native Apps, proyectos (snowflake.yml), conexiones en config.toml.
SnowSQL	CLI legacy	Scripts SQL clásicos, PUT/GET. Suele aparecer como distractor cuando la pregunta pide la herramienta "actual" o "recomendada".
SnowCD	Herramienta de diagnóstico de conectividad	Verificar que la red del cliente llegue a todos los endpoints de Snowflake. No ejecuta SQL ni carga datos.
Extensión de VS Code	Integración con el IDE	Desarrollar SQL y Snowpark desde el editor.
PUT y GET: la limitación más preguntada
PUT (subir archivos locales a un stage interno) y GET (descargar archivos de un stage interno) no se pueden ejecutar desde las hojas de trabajo de Snowsight.
Se ejecutan desde Snowflake CLI, SnowSQL o drivers (JDBC, ODBC, Python, etc.).
PUT y GET no funcionan con stages externos: con S3, Azure o GCS se usan las herramientas del proveedor de nube.
Alternativa en Snowsight: subir los archivos por la interfaz (Add data / Load data o Upload files a un stage).
COPY INTO no lee archivos locales: solo lee stages.
BASH

snow sql -q "PUT file:///tmp/ventas.csv @mi_stage AUTO_COMPRESS=TRUE"
snow connection add          # crea una conexión en config.toml
snow connection test -c dev
snow streamlit deploy        # despliega una app de Streamlit
snow app run                 # despliega o ejecuta una Native App
SnowCD y las funciones de allowlist
SQL

-- Endpoints públicos que el cliente tiene que alcanzar
SELECT SYSTEM$ALLOWLIST();

-- Endpoints cuando la cuenta usa PrivateLink
SELECT SYSTEM$ALLOWLIST_PRIVATELINK();
Flujo: ejecutar la función → guardar la salida JSON en un archivo → snowcd allowlist.json → SnowCD informa qué hosts y puertos no son accesibles.

Trampa: SYSTEM$WHITELIST es el nombre antiguo (deprecado). Si aparecen ambos, la respuesta "actual" es SYSTEM$ALLOWLIST.

Snowsight y roles: quién ve qué
Área de Snowsight	Acceso por defecto
Cost Management / Billing	ACCOUNTADMIN. Se puede delegar con roles de base de datos de SNOWFLAKE (por ejemplo, USAGE_VIEWER) o con el privilegio MONITOR USAGE.
Facturación de toda la organización	ORGADMIN (o GLOBALORGADMIN en la cuenta de organización).
Query History de otros usuarios	ACCOUNTADMIN, o roles con MONITOR u OPERATE sobre el warehouse donde corrieron las consultas. Un usuario normal ve solo sus propias consultas.
Monitoreo de cuenta (warehouses, tasks, Copy History)	Depende de los privilegios sobre cada objeto (MONITOR, OWNERSHIP).
1.3 (complemento) Objetos, parámetros y precedencia
Objetos de organización
El rol ORGADMIN (o GLOBALORGADMIN) gestiona la organización: crea cuentas (CREATE ACCOUNT), lista cuentas (SHOW ACCOUNTS) y ve el uso de toda la organización.
La vista SNOWFLAKE.ORGANIZATION_USAGE consolida el uso y la facturación de todas las cuentas.
Objetos de cuenta frente a objetos de esquema
Nivel cuenta (fuera de las bases de datos)	Nivel esquema (dentro de base de datos.esquema)
Usuarios, roles	Tablas, vistas, vistas materializadas
Warehouses	Stages, file formats
Resource monitors	Streams, tasks, pipes
Integrations (storage, API, notification, security)	Secuencias
Network policies	UDF, procedimientos
Bases de datos, shares	Masking policies, row access policies, tags
Network rules, secrets, Cortex Search services
Trampa: los stages con nombre y los file formats son objetos de esquema, no de cuenta.

Precedencia de parámetros: dos jerarquías distintas
a) Parámetros de sesión: cuenta → usuario → sesión (gana el más específico).

SQL

ALTER ACCOUNT SET TIMEZONE = 'UTC';
ALTER USER ana SET TIMEZONE = 'America/Buenos_Aires';
ALTER SESSION SET TIMEZONE = 'Europe/Madrid';   -- gana este
b) Parámetros de objeto: cuenta → base de datos → esquema → tabla (gana el más específico).

SQL

ALTER ACCOUNT  SET DATA_RETENTION_TIME_IN_DAYS = 1;
ALTER DATABASE dw SET DATA_RETENTION_TIME_IN_DAYS = 30;
ALTER SCHEMA   dw.raw SET DATA_RETENTION_TIME_IN_DAYS = 90;
-- Las tablas de dw.raw sin valor explícito heredan 90
MIN_DATA_RETENTION_TIME_IN_DAYS (a nivel de cuenta) fija un piso: la retención efectiva es MAX(DATA_RETENTION_TIME_IN_DAYS, MIN_DATA_RETENTION_TIME_IN_DAYS).
c) La excepción clave: STATEMENT_TIMEOUT_IN_SECONDS

Se puede definir en cuenta, usuario, sesión y warehouse.
Si está definido en el warehouse y en la sesión, se aplica el valor menor (distinto de cero).
Ejemplo: warehouse = 900, sesión = 3600 → la consulta se cancela a los 900 s.
STATEMENT_QUEUED_TIMEOUT_IN_SECONDS funciona de la misma manera, pero para el tiempo en cola.
SQL

SHOW PARAMETERS LIKE 'STATEMENT_TIMEOUT%' IN WAREHOUSE etl_wh;
SHOW PARAMETERS IN SESSION;
Resolución de nombres y tablas temporales
Un nombre no calificado (ventas) se resuelve con CURRENT_DATABASE() y CURRENT_SCHEMA().
Si en la sesión creas una tabla temporal con el mismo nombre que una permanente, la temporal tiene prioridad y "tapa" a la permanente hasta que termina la sesión o la eliminas.
UDF frente a stored procedures
Característica	UDF / UDTF	Stored procedure
Cómo se invoca	Dentro de una consulta (SELECT f(x); una UDTF en el FROM con TABLE())	CALL proc()
Devuelve	Un valor escalar (UDF) o filas (UDTF)	Un valor o una tabla (no se puede usar en el FROM de otra consulta)
DDL y DML	No	Sí (puede ejecutar CREATE, MERGE, etc.)
Contexto de privilegios	—	EXECUTE AS OWNER (por defecto) o EXECUTE AS CALLER
Lenguajes	SQL, JavaScript, Python, Java, Scala	SQL (Snowflake Scripting), JavaScript, Python, Java, Scala
Variante segura	SECURE FUNCTION (oculta el código; obligatoria para compartir)	—
SQL

CREATE FUNCTION iva(monto NUMBER) RETURNS NUMBER AS 'monto * 0.21';

CREATE PROCEDURE limpiar_staging()
RETURNS STRING LANGUAGE SQL EXECUTE AS OWNER
AS $$ BEGIN TRUNCATE TABLE stg_ventas; RETURN 'ok'; END; $$;
CALL limpiar_staging();
Trampa: "procesar Python o Java personalizado dentro de un SELECT o un CTAS con alto rendimiento" → Snowpark (UDF de Snowpark), no una función externa.

Secuencias
Garantizan valores únicos, pero no consecutivos: puede haber huecos.
AUTOINCREMENT / IDENTITY usan secuencias internamente, así que también pueden tener huecos.
Si necesitas una numeración sin huecos, calcúlala con ROW_NUMBER().
SQL

CREATE SEQUENCE seq_pedidos START = 1 INCREMENT = 1;
CREATE TABLE pedidos (id NUMBER DEFAULT seq_pedidos.NEXTVAL, ...);
Streams (los lista el objetivo 1.3; se evalúan a fondo en el Dominio 3)
Tipo	Registra	Uso
Estándar	INSERT, UPDATE, DELETE	Tablas, vistas, dynamic tables
APPEND_ONLY = TRUE	Solo INSERT	Ingesta de solo inserciones (más eficiente)
INSERT_ONLY = TRUE	Solo INSERT	Tablas externas e Iceberg
Columnas: METADATA$ACTION (INSERT/DELETE), METADATA$ISUPDATE (TRUE si la fila es parte de un UPDATE), METADATA$ROW_ID.
Un UPDATE aparece como un par DELETE + INSERT con METADATA$ISUPDATE = TRUE.
El offset solo avanza cuando el stream se consume en un DML confirmado (INSERT ... SELECT FROM stream). Un SELECT no lo hace avanzar.
1.4 (complemento) Warehouses: el bloque más importante del examen
Créditos por hora (warehouse estándar Gen1)
Tamaño	XS	S	M	L	XL	2XL	3XL	4XL	5XL	6XL
Créditos/h	1	2	4	8	16	32	64	128	256	512
Cada tamaño duplica los recursos y el consumo del anterior.
Gen2 y Snowpark-optimized tienen tarifas propias: consulta la tabla de precios vigente y no asumas que son iguales a las de Gen1.
Multi-cluster: créditos = tamaño × clusters activos × horas.
Ejemplo de cálculo: LARGE durante 30 min = 8 × 0,5 = 4. MEDIUM con 3 clusters durante 20 min = 4 × 3 × (20/60) = 4. Total = 8 créditos.

Reglas de facturación
Se factura por segundo, con un mínimo de 60 segundos cada vez que el warehouse se reanuda.
El tiempo inactivo antes de que actúe AUTO_SUSPEND también se factura.
Ejemplo: XS suspendido + consulta de 10 s + AUTO_SUSPEND = 60 → se facturan unos 70 s.
Reanudar y suspender muchas veces seguidas puede salir más caro: cada reanudación cobra el mínimo de 60 s.
Un warehouse suspendido no consume créditos.
Cambiar el tamaño (resize)
Afecta solo a las consultas nuevas o en cola. Las que están en ejecución terminan con el tamaño anterior.
Agrandar el warehouse no soluciona las colas por concurrencia, salvo de forma indirecta.
Multi-cluster en detalle (requiere Enterprise)
Modo	Configuración	Comportamiento
Maximized	MIN_CLUSTER_COUNT = MAX_CLUSTER_COUNT (por ejemplo, 4 y 4)	Todos los clusters encendidos siempre que el warehouse esté activo. Carga constante y alta. Costo fijo alto.
Auto-scale	MIN < MAX (por ejemplo, 1 y 4)	Agrega y quita clusters según la demanda. Ideal para picos.
Política	Cuándo agrega un cluster	Cuándo quita uno	Uso
STANDARD (por defecto)	Apenas hay consultas en cola (o se prevé que las habrá)	Después de 2–3 verificaciones consecutivas con poca carga	Minimizar la espera (BI interactivo)
ECONOMY	Solo si hay carga para mantener el nuevo cluster ocupado unos 6 minutos	Después de 5–6 verificaciones consecutivas	Ahorrar créditos aceptando colas (batch)
SQL

CREATE WAREHOUSE bi_wh
  WAREHOUSE_SIZE = MEDIUM
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 4
  SCALING_POLICY = STANDARD
  AUTO_SUSPEND = 300
  AUTO_RESUME = TRUE;
Parámetros de warehouse que aparecen en preguntas
Parámetro	Qué controla
AUTO_SUSPEND	Segundos de inactividad antes de suspender (0 o NULL = nunca se suspende).
AUTO_RESUME	Si se reanuda automáticamente cuando llega una consulta.
INITIALLY_SUSPENDED	Crear el warehouse sin encenderlo.
MAX_CONCURRENCY_LEVEL	Cantidad de consultas simultáneas por cluster (por defecto 8). Bajarlo da más recursos a cada consulta; subirlo aumenta la concurrencia.
STATEMENT_TIMEOUT_IN_SECONDS	Tiempo máximo de ejecución de una consulta (se aplica el menor entre warehouse y sesión).
STATEMENT_QUEUED_TIMEOUT_IN_SECONDS	Tiempo máximo en cola antes de cancelarse.
ENABLE_QUERY_ACCELERATION / QUERY_ACCELERATION_MAX_SCALE_FACTOR	Activa QAS y limita cuánto cómputo extra puede usar (0 = sin límite).
RESOURCE_MONITOR	Monitor de recursos asignado al warehouse.
Tipos de warehouse: sintaxis
SQL

-- Standard Gen2 (forma recomendada; el valor va entre comillas)
CREATE WAREHOUSE wh_gen2 WAREHOUSE_SIZE = MEDIUM GENERATION = '2';
-- Forma equivalente
CREATE WAREHOUSE wh_gen2b WAREHOUSE_SIZE = MEDIUM RESOURCE_CONSTRAINT = STANDARD_GEN_2;
-- Convertir uno existente
ALTER WAREHOUSE mi_wh SET GENERATION = '2';

-- Snowpark-optimized
CREATE WAREHOUSE ml_wh
  WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED'
  WAREHOUSE_SIZE = MEDIUM
  RESOURCE_CONSTRAINT = MEMORY_16X;   -- MEMORY_1X | MEMORY_16X | MEMORY_64X
Gen2: es el valor por defecto al crear un warehouse estándar (donde está disponible). Mejora DELETE, UPDATE, MERGE y los scans. No existe en X5LARGE ni X6LARGE. GENERATION no se puede usar con Snowpark-optimized.
Snowpark-optimized: mucha más memoria por nodo. Sirve para entrenar ML en un solo nodo, para UDF o procedimientos con mucha memoria y para paquetes Python pesados. No acelera el SQL común.
Matriz de escenario → solución (memorizar)
Síntoma o escenario	Solución	Por qué
Muchos usuarios simultáneos, consultas rápidas, QUEUED_OVERLOAD_TIME alto	Multi-cluster (auto-scale)	Escala horizontal para la concurrencia
Una consulta compleja con bytes derramados (spilling) a almacenamiento local o remoto	Escalar verticalmente	Más memoria y disco local
Warehouse con consultas pequeñas y algunas consultas puntuales que escanean TB	QAS	Cómputo serverless extra solo para esas consultas
Búsquedas puntuales (WHERE id = x, ILIKE '%texto%') en tablas enormes	Search Optimization	Estructura de acceso para búsquedas selectivas
La misma agregación costosa repetida sobre una tabla que cambia poco	Vista materializada	Resultado precalculado y mantenido automáticamente
Filtros por rango con poco pruning en una tabla muy grande	Clustering key	Mejora el pruning
Pipeline declarativo con JOIN y una frescura objetivo	Dynamic table	Refresco automático según TARGET_LAG
QUEUED_PROVISIONING_TIME alto	El warehouse estaba arrancando o cambiando de tamaño	No es un problema de concurrencia
ETL y BI compiten en el mismo warehouse	Separar las cargas en warehouses distintos	Aislamiento y tamaño adecuado para cada una
ML con mucha memoria en un solo nodo	Snowpark-optimized	Más memoria por nodo
1.5 (complemento) Almacenamiento: detalles que el examen evalúa
Micro-particiones: lo que faltaba
Son inmutables: un UPDATE, DELETE o MERGE no modifica la partición en el lugar, sino que crea particiones nuevas. Las anteriores quedan para Time Travel y Fail-safe.
Por eso, las tablas con muchos DML generan más almacenamiento histórico.
El usuario no controla el tamaño (no hay un parámetro para eso), y las micro-particiones existen siempre, haya o no clustering key.
Clustering: métricas, costo y elección de la clave
SQL

SELECT SYSTEM$CLUSTERING_INFORMATION('logs', '(event_date)');  -- JSON con average_depth, overlaps, histograma
SELECT SYSTEM$CLUSTERING_DEPTH('logs', '(event_date)');        -- solo la profundidad promedio

ALTER TABLE logs CLUSTER BY (TO_DATE(event_ts));
ALTER TABLE logs SUSPEND RECLUSTER;   -- pausa Automatic Clustering
ALTER TABLE logs RESUME RECLUSTER;
ALTER TABLE logs DROP CLUSTERING KEY;
average_depth alto = muchas particiones con rangos superpuestos = mal pruning.
Automatic Clustering es un servicio serverless: consume créditos aparte. Ver AUTOMATIC_CLUSTERING_HISTORY.
Cómo elegir la clave:
Columnas usadas en filtros de rango o igualdad y en JOIN.
Cardinalidad intermedia: ni booleanos (muy baja) ni timestamps o UUID (muy alta).
Usar expresiones para bajar la cardinalidad: TO_DATE(ts), SUBSTRING(cod, 1, 3).
Se recomiendan 3 o 4 columnas como máximo, de menor a mayor cardinalidad.
Conviene en tablas muy grandes (varios TB), que se consultan mucho y en las que se lee más de lo que se modifica. Las tablas con DML constante encarecen el reclustering.
El comando ALTER TABLE ... RECLUSTER manual está deprecado.
Retención y Fail-safe por tipo de tabla
Tipo	Time Travel	Fail-safe	Persiste entre sesiones	Uso típico
Permanente	0–1 día (Standard) / 0–90 días (Enterprise o superior)	7 días	Sí	Datos de producción
Transitoria	0–1 día	No tiene	Sí	Staging que se puede reconstruir, ahorro de almacenamiento
Temporal	0–1 día	No tiene	No (muere con la sesión)	Cálculos intermedios de una sesión
Una base de datos o esquema transitorio solo puede contener tablas transitorias.
Fail-safe no se puede consultar (AT o BEFORE no llegan); solo el soporte de Snowflake puede recuperar datos de ahí.
Retención al eliminar un objeto: el objeto eliminado conserva la retención que tenía en el momento del DROP. Si se elimina una tabla en un esquema con 90 días y después el esquema pasa a 1 día, la tabla sigue recuperable durante 90 días.
Si eliminas un esquema o una base de datos, las tablas hijas sin retención explícita toman la del padre en el momento del DROP. Las que tienen retención explícita mantienen la suya.
SQL

CREATE TRANSIENT TABLE stg_ventas (...) DATA_RETENTION_TIME_IN_DAYS = 0;
UNDROP TABLE raw.eventos;
SELECT * FROM ventas BEFORE (STATEMENT => '01a2b3c4-...');
SELECT * FROM ventas AT (OFFSET => -3600);
Apache Iceberg: dos modelos de catálogo
Característica	Catálogo de Snowflake	Catálogo externo (Glue, REST/Polaris, etc.)
Lectura y escritura desde Snowflake	DML completo (INSERT, UPDATE, MERGE)	Principalmente lectura (algunos catálogos REST admiten escritura: revisa la documentación vigente)
Quién gestiona los metadatos	Snowflake	El catálogo externo
Almacenamiento	Tu bucket, mediante un external volume	Tu bucket
Formato	Parquet + metadatos Iceberg (abiertos: Spark, Trino, etc. los pueden leer)	Igual
Time Travel y clonación	Sí	Limitado
SQL

CREATE ICEBERG TABLE ventas_ice (id INT, monto NUMBER)
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'mi_volumen_s3'
  BASE_LOCATION = 'ventas/';
Tablas externas
Son de solo lectura: no admiten DML. Los datos quedan en S3, Azure o GCS.
Tienen una columna VALUE (VARIANT) más pseudocolumnas como METADATA$FILENAME.
AUTO_REFRESH = TRUE (con notificaciones de eventos) mantiene actualizados los metadatos de archivos; también existe ALTER EXTERNAL TABLE ... REFRESH.
Son más lentas que una tabla nativa. Se pueden acelerar con vistas materializadas sobre la tabla externa o con particiones (PARTITION BY).
Frente a Iceberg: la tabla externa es más simple, pero no admite DML. Iceberg con catálogo de Snowflake da DML completo y formato abierto.
Dynamic tables: lo que faltaba
SQL

CREATE DYNAMIC TABLE dt_silver
  TARGET_LAG = DOWNSTREAM        -- se refresca solo cuando lo necesita la siguiente tabla
  WAREHOUSE = etl_wh
  REFRESH_MODE = INCREMENTAL     -- AUTO | INCREMENTAL | FULL
AS SELECT ... FROM dt_bronze JOIN dim ...;

CREATE DYNAMIC TABLE dt_gold
  TARGET_LAG = '30 minutes'      -- la frescura la define la tabla final
  WAREHOUSE = etl_wh
AS SELECT ... FROM dt_silver;

ALTER DYNAMIC TABLE dt_gold REFRESH;   -- refresco manual
ALTER DYNAMIC TABLE dt_gold SUSPEND;
TARGET_LAG = DOWNSTREAM en las tablas intermedias y un valor de tiempo en la tabla final.
Si todas las tablas tienen DOWNSTREAM, ninguna define la frescura y no se refrescan automáticamente.
El refresco usa el warehouse indicado, no cómputo serverless.
Vista materializada, dynamic table y stream + task
Característica	Vista materializada	Dynamic table	Stream + task
JOIN	No (una sola tabla)	Sí	Sí (tú escribes la lógica)
Funciones de ventana, UDF, funciones no deterministas	No	Sí (con limitaciones en modo incremental)	Sí
Refresco	Automático, serverless, siempre al día	Según TARGET_LAG, con tu warehouse	Según el horario del task
El optimizador la usa sin nombrarla en la consulta	Sí (reescritura automática)	No	No
Esfuerzo	Mínimo	Bajo (declarativo)	Alto (imperativo: MERGE, SCD2, lógica a medida)
Edición	Enterprise	Standard	Standard
Caso ideal	Agregación repetida sobre una tabla grande que cambia poco	Pipelines con JOIN y una frescura objetivo	Lógica a medida, SCD Tipo 2, CDC con control fino
Vistas seguras: lo que faltaba
Ocultan la definición SQL a quien no es propietario (en SHOW VIEWS / GET_DDL).
Desactivan optimizaciones que podrían filtrar datos indirectamente (por ejemplo, el push-down de predicados de UDF). Pueden ser algo más lentas.
Son obligatorias para compartir vistas por Secure Data Sharing; las vistas estándar no se pueden compartir.
También existen vistas materializadas seguras y UDF seguras.
IS_SECURE en SHOW VIEWS indica si una vista es segura.
SQL

CREATE SECURE VIEW v_clientes_share AS
SELECT * FROM clientes WHERE cuenta = CURRENT_ACCOUNT();
ALTER VIEW v_existente SET SECURE;
1.6 (complemento) IA/ML y desarrollo de apps
Snowpark: conceptos evaluados
DataFrames lazy: las transformaciones (filter, select, join) no se ejecutan hasta una acción (collect(), show(), write.save_as_table(), count()).
Push-down: el código de DataFrame se traduce a SQL y corre en el warehouse; los datos no salen de Snowflake.
UDF, UDTF y procedimientos de Snowpark: en Python, Java o Scala, usables desde SQL.
Paquetes: el canal de Anaconda integrado (packages=['xgboost']) o paquetes en un stage.
Snowpark no es un tipo de warehouse: corre sobre warehouses estándar o Snowpark-optimized.
PYTHON

df = session.table("ventas").filter(col("pais") == "AR").group_by("region").agg(sum_("monto"))
df.write.save_as_table("ventas_ar_por_region", mode="overwrite")   # acá recién se ejecuta
Snowflake ML
Componente	Para qué
Model Registry	Versionar modelos, guardar métricas, controlar el acceso con RBAC e inferir desde SQL.
Feature Store	Definir, gestionar y reutilizar features (entidades, feature views).
ML Functions (FORECAST, ANOMALY_DETECTION, CLASSIFICATION, TOP_INSIGHTS)	ML sin escribir código de entrenamiento, desde SQL.
Snowpark ML Modeling	Entrenar con APIs similares a scikit-learn o XGBoost dentro de Snowflake.
SQL

-- Inferencia con un modelo del registro
SELECT mi_modelo!PREDICT(col1, col2) FROM datos_nuevos;
-- Una versión específica
SELECT MODEL(mi_modelo, v2)!PREDICT(col1, col2) FROM datos_nuevos;
Funciones de IA en SQL (Cortex): cuál elegir
Función	Uso
AI_COMPLETE	Generar texto o responder a un prompt con un LLM.
AI_CLASSIFY	Asignar una o varias categorías predefinidas.
AI_FILTER	Evaluar una condición en lenguaje natural → TRUE/FALSE (usable en el WHERE).
AI_AGG / AI_SUMMARIZE_AGG	Agregar o resumir texto de muchas filas (función de agregación).
AI_SENTIMENT	Sentimiento del texto.
AI_EXTRACT	Extraer campos estructurados de texto o documentos.
AI_TRANSLATE	Traducir.
AI_EMBED	Generar embeddings (vectores).
AI_SIMILARITY	Similitud entre dos textos o imágenes.
AI_PARSE_DOCUMENT	Extraer texto y diseño de PDF y documentos en stages (OCR o layout).
AI_TRANSCRIBE	Transcribir audio o video.
SQL

SELECT ticket_id,
       AI_CLASSIFY(descripcion, ['Facturación','Técnico','Envío','Otro']):labels[0]::STRING AS categoria
FROM tickets
WHERE AI_FILTER(PROMPT('¿El cliente está pidiendo un reembolso? {0}', descripcion));
Costo: se factura por tokens procesados (de entrada y de salida, según la función).
Inferencia en otra región: ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION'; si el modelo no existe en tu región.
Acceso: el rol de base de datos SNOWFLAKE.CORTEX_USER (o AI_FUNCTIONS_USER), otorgado a un rol de cuenta.
Cortex Search
Servicio de búsqueda híbrida (vectorial + palabras clave + reranking) sobre texto, para RAG y chatbots.
Se mantiene actualizado automáticamente según TARGET_LAG.
SQL

CREATE CORTEX SEARCH SERVICE manuales_search
  ON contenido
  ATTRIBUTES categoria, idioma
  WAREHOUSE = wh_cortex
  TARGET_LAG = '1 hour'
AS SELECT contenido, categoria, idioma, url FROM manuales_chunks;
Trampa: Search Optimization Service ≠ Cortex Search. SOS acelera búsquedas puntuales en SQL; Cortex Search hace búsqueda semántica sobre texto.
Cortex Analyst
Convierte preguntas en lenguaje natural en SQL sobre datos estructurados.
Se basa en un modelo semántico (YAML en un stage) o en una semantic view, con sinónimos, métricas, dimensiones y relaciones.
Se usa mediante una API REST o desde Snowflake Intelligence o Streamlit.
Comparación: Analyst = datos estructurados → SQL; Search = datos no estructurados → fragmentos relevantes.
Streamlit in Snowflake
Las apps se ejecutan con owner's rights: el usuario ve lo que puede ver el rol propietario de la app, aunque él no tenga acceso directo a las tablas.
Para compartir una app con un rol: GRANT USAGE ON STREAMLIT mi_app TO ROLE gerentes;.
La app es un objeto de esquema, y usa un warehouse para sus consultas.
Snowflake Notebooks
Celdas de SQL, Python y Markdown en Snowsight.
Dos runtimes: sobre un warehouse o sobre un container runtime (SPCS: compute pools, GPU, paquetes de pip).
Se pueden programar como tasks e integrar con Git.
El "warehouse predeterminado para Notebooks" no se evalúa hasta que tenga disponibilidad general.
Hoja rápida de trampas del Dominio 1
PUT y GET → no desde las hojas de trabajo de Snowsight; no con stages externos.
SnowSQL es legacy; la CLI actual es Snowflake CLI (snow).
SnowCD → SYSTEM$ALLOWLIST() / SYSTEM$ALLOWLIST_PRIVATELINK().
Cloud Services → solo se factura lo que supera el 10% del cómputo diario.
La caché de resultados no necesita warehouse, dura 24 h (hasta 31 días si se reutiliza) y la rompen las funciones no deterministas.
Suspender el warehouse borra solo su caché SSD.
Facturación: por segundo, con 60 s mínimos por reanudación.
Multi-cluster = Enterprise; ECONOMY = regla de unos 6 minutos.
STATEMENT_TIMEOUT_IN_SECONDS entre warehouse y sesión → gana el menor.
Gen2 → GENERATION = '2' (con comillas) o RESOURCE_CONSTRAINT = STANDARD_GEN_2; es el valor por defecto.
Snowpark-optimized → WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED' + MEMORY_1X/16X/64X.
Las micro-particiones son inmutables.
Clustering key con cardinalidad intermedia; usar TO_DATE(ts) en lugar de un timestamp.
Vista materializada: sin JOIN, Enterprise, serverless, reescritura automática.
Dynamic table: DOWNSTREAM en las intermedias y un tiempo en la final.
Las tablas transitorias y temporales no tienen Fail-safe y su retención máxima es 1 día.
Una tabla eliminada conserva la retención que tenía al eliminarla.
Una tabla temporal con el mismo nombre tapa a la permanente en la sesión.
Las secuencias pueden tener huecos.
Streamlit in Snowflake → owner's rights.
Cortex Search ≠ Search Optimization; Analyst = estructurados, Search = no estructurados.
VPS es casi siempre un distractor en las preguntas de "edición mínima".