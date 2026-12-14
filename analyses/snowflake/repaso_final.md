# 🧠 HOJA DE REPASO — ÚLTIMO DÍA · SnowPro Core COF-C03
> 100 preguntas · 115 min · Aprobación: 750/1000 · Pesos: D1 31% · D2 20% · D3 18% · D4 21% · D5 10%
> ✅ = verificado en la documentación oficial

---

## 🎯 Estrategia para el día del examen
- **Alrededor del 70% se resuelve descartando opciones.** Primero eliminá lo imposible y después elegí entre las que quedan.
- **Calificadores:** "MÍNIMO", "MÁS rentable", "directamente", "PRIMERO" y "NO" definen la respuesta.
- **Regla de la vista más específica:** si preguntan dónde auditar algo, buscá la vista con el nombre más específico (`LOGIN_HISTORY`, `ACCESS_HISTORY`, `QUERY_ATTRIBUTION_HISTORY`).
- **Edición mínima:** identificá la función más exigente de la lista y elegí la edición más baja que la incluya. VPS casi siempre es un distractor.
- **Vas a sentir que te va mal:** es normal. Marcá las dudosas y volvé a ellas al final.

### Matriz rápida: permisos por funcionalidad

| Funcionalidad | Permisos mínimos/roles a reconocer |
|---|---|
| **Warehouse** | `USAGE` para usar · `OPERATE` para suspender/reanudar · `MODIFY` para cambiar · `MONITOR` para revisar actividad. |
| **Crear usuarios/roles** | `USERADMIN` para crear usuarios/roles; `SECURITYADMIN`/`MANAGE GRANTS` para conceder y revocar. |
| **Creación de objetos** | El propietario debe tener `CREATE` sobre el schema/database correspondiente y `USAGE` sobre sus contenedores. |
| **Stage interno** | `READ`/`WRITE`; externo: `USAGE` y una Storage Integration autorizada. |
| **COPY / descarga** | `USAGE` en stage y warehouse; `INSERT` para carga o lectura/`WRITE` para descarga; file format según la operación. |
| **Snowpipe** | `CREATE PIPE`, `USAGE` en stage/file format, `INSERT` en destino e integración/notificación para auto-ingest. |
| **Task** | `CREATE TASK`, `EXECUTE TASK`; serverless: además `EXECUTE MANAGED TASK`. |
| **Stream** | `CREATE STREAM`, acceso al objeto base y change tracking habilitado cuando sea necesario. |
| **Dynamic table** | `CREATE DYNAMIC TABLE`, lectura sobre fuentes y `USAGE` en el warehouse configurado. |
| **Replication/failover** | Roles habilitados por organización/edición y privilegios de los objetos/grupos; la replicación la habilita `ORGADMIN` en muchos flujos. |
| **Masking/row access/policies** | Permiso `CREATE` sobre policies y `APPLY` sobre el objeto/columna correspondiente. |
| **Resource monitor** | Normalmente administración de `ACCOUNTADMIN` o privilegios delegados; los warehouses necesitan asignación. |
| **Budget** | Permisos específicos del objeto de sistema o vista de presupuesto; no otorga acceso a los recursos monitoreados. |
| **Account Usage** | Rol con acceso a `SNOWFLAKE.ACCOUNT_USAGE` o database roles de monitoreo. |
| **Cortex Analyst/Search** | Rol habilitado por Cortex/base de datos, permisos sobre datos y modelos/servicios semánticos; cortex search requiere warehouse según su configuración. |
| **Search Optimization** | `ADD SEARCH OPTIMIZATION` sobre la tabla. |
| **QAS** | Privilegio para modificar el warehouse y habilitar query acceleration. |
| **Clustering/Automatic Clustering** | Privilegio para alterar la tabla y aplicar la clustering key. |
| **Materialized view** | `CREATE MATERIALIZED VIEW` en el schema y lectura sobre objetos base. |
| **Secure Data Sharing** | Proveedor: `CREATE SHARE`, `USAGE` y `SELECT` sobre objetos seguros. Consumidor: `IMPORT SHARE` y `CREATE DATABASE`. |
| **Reader account** | Proveedor: `ACCOUNTADMIN`/`CREATE MANAGED ACCOUNT`, share y resource monitor; el consumidor solo usa los shares del proveedor. |
| **Listing** | Proveedor habilitado para listings/Provider Studio y objetos publicados; consumidor necesita importar el share/crear la base o la aplicación. |
| **Data Clean Room** | `ACCOUNTADMIN` o administrador delegado; permisos de datos, warehouse, sharing/listing y políticas de privacidad. |
| **Native App** | Proveedor: application package, manifest, setup script, listing y release directives. Consumidor: crear/instalar la app y aceptar application roles/references. |
| **External/API/Git integration** | `CREATE INTEGRATION`; `USAGE` al integrarlo en stages/functions/repositorios; permisos cloud/secret/network adicionales. |

---

## 1️⃣ DOMINIO 1 — Arquitectura y warehouses (31%)

### Matriz de síntoma → solución (la más preguntada)
| Síntoma | Solución |
|---|---|
| Muchos usuarios concurrentes, `QUEUED_OVERLOAD_TIME` alto | **Multi-cluster (auto-scale)** |
| Una consulta compleja con **volcado a disco (spilling)**, sobre todo remoto | **Escalar verticalmente** (scale up) |
| Warehouse con consultas chicas + algunos scans enormes y selectivos | **QAS** |
| Búsqueda puntual (`= id`, `LIKE '%x%'`) en una tabla enorme | **SOS** |
| La misma agregación repetida sobre **una** tabla | **Vista materializada** |
| Pruning malo en filtros por rango | **Clustering key** |
| JOIN de varias tablas con frescura en minutos | **Dynamic table** |
| ML con mucha memoria en un solo nodo | **Snowpark-optimized** |
| `QUEUED_PROVISIONING_TIME` alto | El warehouse estaba **arrancando** (no es concurrencia) |
| `COMPILATION_TIME` alto | **Cloud Services** (un warehouse más grande no ayuda) |
| `TRANSACTION_BLOCKED_TIME` alto | **Bloqueos por DML** (ni scale up ni multi-cluster) |

### Trampas de warehouses
- `AUTO_SUSPEND = 0` (o NULL) = **NUNCA** se suspende.
- Facturación **por segundo**, con **60 s mínimos** cada vez que se reanuda. El tiempo inactivo antes de suspenderse **se cobra**.
- Créditos/h (Gen1): XS 1 · S 2 · M 4 · L 8 · XL 16 · 2XL 32 (se duplica en cada tamaño).
- Multi-cluster = **Enterprise**. **Maximized** (MIN = MAX) = todos los clusters siempre encendidos. **Auto-scale** (MIN < MAX) = según la demanda.
- Al reanudarse, un multi-cluster arranca con los **MIN** clusters.
- **ECONOMY** = solo agrega un cluster si lo puede mantener ocupado unos 6 minutos (acepta cola). **STANDARD** = agrega apenas hay cola.
- Multi-cluster **no** acelera una consulta individual.
- El cambio de tamaño solo afecta a las consultas **nuevas o en cola**; las que están en ejecución terminan con el tamaño anterior.
- Bajar `MAX_CONCURRENCY_LEVEL` = más recursos por consulta.
- ✅ Gen2: `GENERATION = '2'` (**con comillas**) o `RESOURCE_CONSTRAINT = STANDARD_GEN_2`. Es el valor por defecto, mejora DML y scans, y **no existe en X5L ni X6L**. **No** se combina con Snowpark-optimized.
- Snowpark-optimized: `WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED'` + `MEMORY_1X/16X/64X`, con una **tarifa mayor**.
- Privilegios de warehouse: `USAGE` = usarlo · `OPERATE` = suspenderlo y reanudarlo · `MODIFY` = cambiarle el tamaño · `MONITOR` = ver su actividad.

### Cachés
| Caché | Dónde vive | Clave |
|---|---|---|
| **De resultados** | Cloud Services | 24 h (hasta **31 días** si se reutiliza). **No necesita warehouse.** La invalidan las funciones no deterministas (`CURRENT_TIMESTAMP`) y **cualquier DML** sobre las tablas de la consulta. `USE_CACHED_RESULT = FALSE` la desactiva. |
| **De metadatos** | Cloud Services | `COUNT(*)` sin WHERE, `MIN`/`MAX` de números y fechas, `SHOW`, `DESCRIBE`: **sin warehouse**. |
| **Del warehouse (SSD)** | Cada warehouse (y cada cluster) | **Se pierde al suspender**. No se comparte entre warehouses. |

### Ediciones (mínimas)
- **Standard:** clonación, sharing, Time Travel de 1 día.
- **Enterprise:** multi-cluster, Time Travel de **hasta 90 días**, vistas materializadas, SOS, QAS, **Dynamic Data Masking/masking policies**, row access, tags, clasificación, `ACCESS_HISTORY`, rekeying.
- **Business Critical:** **PrivateLink, Tri-Secret Secure, HIPAA/PCI, failover groups y Client Redirect**.
- **VPS:** aislamiento total.
- **Impacto de edición:** puede alterar los costos unitarios de almacenamiento y cómputo según contrato, región y proveedor cloud.
- **No implica:** no cambia automáticamente la región, no fija un límite máximo de TB ni define un límite mensual universal de créditos.
- **Control de consumo:** resource monitor suspende warehouses; budget sirve para supervisar/avisar y no suspende por sí solo.
- **La edición es de cuenta:** se aplica a toda la cuenta, no a usuarios, warehouses, bases de datos o esquemas individuales.
- Cambiar de edición puede habilitar o deshabilitar funciones en toda la cuenta; cambiarla no cambia región ni proveedor cloud automáticamente.
- Antes de bajar de edición, comprobar dependencias de Time Travel extendido, multi-cluster, vistas materializadas, SOS, QAS, masking/row access, failover, PrivateLink y Tri-Secret Secure.
- Business Critical puede bloquear sharing con cuentas de edición inferior; deshabilitar esa restricción requiere la configuración y el privilegio adecuados.
- VPS es aislamiento dedicado, no una edición equivalente a Enterprise con más warehouse.

### Parámetros
- Sesión: cuenta → usuario → **sesión** (gana el más específico).
- Objeto: cuenta → base de datos → esquema → **tabla**.
- **Excepción:** `STATEMENT_TIMEOUT_IN_SECONDS` entre warehouse y sesión → **gana el MENOR**.
- Retención efectiva de una tabla = **MAX(DATA_RETENTION_TIME_IN_DAYS, MIN_DATA_RETENTION_TIME_IN_DAYS)**.
- En streams, `DATA_RETENTION_TIME_IN_DAYS` y `MAX_DATA_EXTENSION_TIME_IN_DAYS` tampoco se suman: se usa el máximo aplicable.
- COPY: la sentencia gana sobre stage y stage gana sobre tabla.
- Network policy: el usuario reemplaza a la cuenta y la lista de bloqueo puede prevalecer.
- Future grants: el grant del schema gana sobre el de database dentro de ese schema.
- Resource monitors: puede aplicar el de cuenta y el asignado al warehouse; actúa el primer límite alcanzado.
- No todos los parámetros admiten todos los ámbitos. Confirma los niveles admitidos con `SHOW PARAMETERS`.
- `SET x = ...` crea una **variable**. Un parámetro se cambia con `ALTER SESSION SET`.
- Para usar una variable como nombre de objeto: `IDENTIFIER($var)`.
- Para ver dónde está definido un parámetro: `SHOW PARAMETERS ... IN TABLE` y la columna `level`.

### Almacenamiento y objetos
- Las micro-particiones son **inmutables** (50–500 MB sin comprimir). El usuario no controla su tamaño.
- Clustering key: cardinalidad **intermedia**, por ejemplo `TO_DATE(ts)`. No usar un timestamp crudo, un UUID ni un booleano.
- Mejor candidata: columna usada frecuentemente en filtros selectivos o predicados combinados.
- Cardinalidad baja/alta y tipo `VARIANT` no son decisiones únicas: revisar patrones reales, distribución y expresiones semiestructuradas.
- Las tablas que se cargan en orden ya tienen **clustering natural**.
- `average_depth` ≈ 1 = agrupamiento ideal. Automatic Clustering = serverless. `RECLUSTER` manual está **deprecado**.
- Vista materializada: **sin JOIN**, sin ventanas, sin HAVING, ORDER BY ni LIMIT. Es serverless, **siempre devuelve datos actuales**, el optimizador la usa sin nombrarla, admite clustering key y se puede crear sobre una tabla externa.
- Dynamic table: usa **su warehouse**, `DOWNSTREAM` en las intermedias, `INCREMENTAL` o `FULL`, y **no admite DML**.
- Vista segura: oculta la definición y puede ser más lenta. Las vistas regulares también se pueden compartir; usa una segura cuando necesites proteger la definición o limitar la exposición.
- Una tabla temporal con el mismo nombre que una permanente la **tapa** en la sesión (y un `DROP` elimina la temporal).
- Una tabla en una **base de datos transitoria** es transitoria.
- El tipo de tabla **no se cambia con ALTER**: hay que recrearla con CLONE o CTAS.
- Iceberg gestionado por Snowflake: external volume, formato abierto, DML completo, y el almacenamiento lo **factura el proveedor de nube**.
- Tablas externas: DML de filas no permitido (`INSERT`, `UPDATE`, `DELETE`, `MERGE`); sí `SELECT`/`JOIN`.
- `ALTER EXTERNAL TABLE` sí está permitido para metadata (`REFRESH`, `ADD/REMOVE FILES`, `AUTO_REFRESH`, particiones). `ALTER TABLE ... RENAME TO` renombra el objeto, no los archivos fuente.
- Para persistir datos de una tabla externa, consultar y escribir el resultado en una tabla nativa con `CREATE TABLE AS`, `INSERT` u otro proceso admisible.
- Las tablas externas pueden exponer columna `VALUE` y pseudocolumnas `METADATA$`.
- Objetos de **esquema**: stages, file formats, secuencias, streams, tasks y pipes. Objetos de **cuenta**: warehouses, usuarios, roles, resource monitors, integrations y network policies.
- Las secuencias pueden tener **huecos**.
- UDF: no ejecuta DDL. Procedimiento: se invoca con `CALL`, ejecuta DDL y puede ser owner's rights o caller's rights.
- Con owner's rights, el procedimiento **no ve las variables de sesión** de quien lo llama.

### Herramientas e IA
- **`PUT`/`GET`:** solo con stages **internos**, solo desde CLI, SnowSQL o drivers, **nunca desde las hojas de trabajo de Snowsight**.
- **Snowflake CLI (`snow`)** es la herramienta actual; SnowSQL es legacy.
- **SnowCD:** `SYSTEM$ALLOWLIST()` / `SYSTEM$ALLOWLIST_PRIVATELINK()`. Solo diagnostica la **red**.
- Cloud Services se factura solo **por encima del 10% diario** del cómputo de warehouses.
- Snowpark es **lazy**: ejecutan las acciones (`collect`, `save_as_table`). `to_pandas()` trae los datos al cliente. Lenguajes: Python, Java y Scala.
- UDF SQL = lógica escrita en SQL. Snowpark UDF = lógica en Python, Java o Scala ejecutada dentro de Snowflake. External Function = llama a una API externa mediante API integration.
- Una UDF que accede directamente a una API externa requiere External Access Integration con network rules y secrets; no es el mismo patrón que una External Function.
- Streamlit in Snowflake = **owner's rights**.
- Cortex Analyst = datos **estructurados** + modelo semántico, integrado por API REST. Cortex Search = **texto**, búsqueda híbrida. **SOS ≠ Cortex Search.**
- Funciones de IA: `AI_CLASSIFY` = categorías · `AI_FILTER` = condición en el WHERE · `AI_COMPLETE` = generar texto · `AI_AGG` = agregar texto de muchas filas.
- Las funciones de IA se cobran por **tokens**; usar warehouses chicos.
- El acceso a Cortex se da con el rol de base de datos `SNOWFLAKE.CORTEX_USER` (que por defecto tiene PUBLIC).
- Model Registry = versionar modelos e inferir con `modelo!PREDICT`. Feature Store = features reutilizables. `FORECAST` = ML sin código.

---

## 2️⃣ DOMINIO 2 — Cuentas y gobernanza (20%)

### Roles
- Jerarquía: **ACCOUNTADMIN** > SECURITYADMIN > USERADMIN, y ACCOUNTADMIN > SYSADMIN. **PUBLIC** lo tienen todos. **ORGADMIN** opera a nivel de organización.
- Crear usuarios y roles con mínimo privilegio → **USERADMIN**. Otorgar cualquier privilegio (`MANAGE GRANTS`) → **SECURITYADMIN**.
- Los roles personalizados se otorgan a **SYSADMIN**.
- ACCOUNTADMIN: al menos 2 usuarios, con MFA, y **nunca como rol por defecto**.
- `GRANT ROLE a TO ROLE b` → **b hereda de a**. No se permiten ciclos.
- `SHOW GRANTS TO ROLE` = qué privilegios tiene el rol · `OF ROLE` = a quién se otorgó · `ON` = privilegios sobre un objeto.
- **DAC** = el propietario decide el acceso. **Managed access** = solo el propietario del esquema o `MANAGE GRANTS` pueden otorgar.
- Future grants: el de **esquema gana** sobre el de base de datos **en ese esquema**. `ON ALL` no cubre los objetos futuros y `ON FUTURE` no cubre los existentes.
- `GRANT OWNERSHIP` sobre un objeto con grants requiere `COPY CURRENT GRANTS` o `REVOKE CURRENT GRANTS`.
- Roles secundarios: leer = primario + secundarios. **`CREATE` y la propiedad = solo el PRIMARIO.** `CURRENT_ROLE()` devuelve solo el primario. `USE SECONDARY ROLES NONE` aísla el primario.
- En las políticas se usa **`IS_ROLE_IN_SESSION()`**, que contempla la jerarquía y los secundarios.
- Los roles de base de datos: se otorgan a roles de cuenta (no a usuarios), sirven solo para su propia base de datos y se pueden incluir en shares.

### Autenticación
- **SAML2** = login (SSO) · **SCIM** = altas, bajas y grupos convertidos en roles · **Snowflake OAuth** = tokens que emite Snowflake · **External OAuth** = tokens que emite el IdP.
- Key-pair: Snowflake guarda solo la clave **pública**; se rota con `RSA_PUBLIC_KEY_2`, y `DESC USER` muestra la huella (`_FP`).
- Los usuarios `TYPE = SERVICE` no tienen contraseña.
- Exigir MFA → **authentication policy**. Largo y vencimiento de contraseñas → **password policy**.
- **SQL API / API REST:** autenticación por OAuth, key-pair o Workload Identity Federation (WIF) según el escenario.
- **WIF** permite usar la identidad federada de una carga de trabajo compatible sin distribuir una clave privada persistente.
- Un proveedor externo de identidad puede emitir los tokens; configura Snowflake con una **security integration `EXTERNAL_OAUTH`** para validar esos tokens.
- **API integration ≠ security integration:** la API integration configura endpoints para external functions; no autentica solicitudes entrantes a la SQL API.
- Network policy: la de **usuario** reemplaza a la de **cuenta**; la lista de **bloqueo gana**; hay **una sola** activa por cuenta. Una network rule sin una política **asignada** no hace nada. `EGRESS`/`HOST_PORT` es para salida, no para el ingreso.
- Identificador preferido: **`orgname-account_name`**.
- **"Inicio de sesión y seguimiento" = logging and tracing** → event table, `LOG_LEVEL`, `TRACE_LEVEL`.
- Logins: 7 días → `INFORMATION_SCHEMA.LOGIN_HISTORY()`; meses → `ACCOUNT_USAGE.LOGIN_HISTORY`.

### Políticas de gobierno
| Necesidad | Mecanismo |
|---|---|
| Qué **filas** ve cada rol | **Row access policy** (una por tabla) |
| Enmascarar el **valor** de una columna | **Masking policy** (una por columna, mismo tipo de entrada y salida) |
| Usar la columna en WHERE o JOIN **sin verla** | **Projection policy** |
| Estadísticas solo sobre grupos mínimos | **Aggregation policy** (`MIN_GROUP_SIZE`) |
| Solo cruzar por ciertas columnas | **Join policy** |
| Detectar y etiquetar datos sensibles | **Data Classification** (no enmascara) |
| Evaluar la postura de seguridad | **Trust Center** (no requiere Business Critical) |

- Orden de evaluación: **row access → masking**.
- La masking policy se aplica también a través de **vistas** y **shares**.
- **Tag-based masking:** una política por tipo de dato en el tag. La política **directa** sobre la columna gana sobre la del tag.
- Los tags se **heredan**, y el valor más específico gana. `ALLOWED_VALUES` limita los valores. `SYSTEM$GET_TAG` consulta el valor.
- Cifrado: AES-256 + TLS, siempre. Rotación cada unos 30 días en todas las ediciones. Rekeying anual → Enterprise. Tri-Secret → Business Critical (si se revoca la clave, los datos quedan **inaccesibles**).
- Alertas: **se crean suspendidas**, sin `WAREHOUSE` son serverless, requieren `EXECUTE ALERT`. El correo requiere destinatarios **verificados**. Slack o Teams → notification integration de tipo **WEBHOOK**.
- Replication group = solo lectura (todas las ediciones). **Failover group = Business Critical** (`ALTER ... PRIMARY`). La replicación la habilita el **ORGADMIN**.
- `ACCESS_HISTORY`: consultas y usuario (`QUERY_ID`, `USER_NAME`), objetos directos (`DIRECT_OBJECTS_ACCESSED`), base a través de vistas (`BASE_OBJECTS_ACCESSED`) y objetos modificados (`OBJECTS_MODIFIED`).
- No confundir: grants a usuarios/roles → `GRANTS_TO_USERS` / `GRANTS_TO_ROLES`; estado y texto de consultas (incluidas fallidas) → `QUERY_HISTORY`; dependencias entre objetos → `OBJECT_DEPENDENCIES`.

### Costos
| Necesidad | Herramienta |
|---|---|
| **Cortar** el consumo de un warehouse | **Resource monitor** (solo lo crea ACCOUNTADMIN) |
| Aviso del gasto total, incluido el serverless | **Budget** (solo notifica, mensual) |
| Costo **por consulta** (sin tiempo inactivo) | `QUERY_ATTRIBUTION_HISTORY` |
| Costo por warehouse | `WAREHOUSE_METERING_HISTORY` |
| Ajuste diario del 10% | `METERING_DAILY_HISTORY` |
| Almacenamiento por tabla (Time Travel, Fail-safe, clones) | `TABLE_STORAGE_METRICS` |
| Todas las cuentas | `ORGANIZATION_USAGE` |

- Resource monitor: `SUSPEND` deja terminar las consultas en curso; `SUSPEND_IMMEDIATE` las cancela. Los triggers de más de 100% son válidos. Se aplican el de cuenta y el de warehouse (el primero que llega a su límite actúa). **No controla serverless** y **no consume créditos**. La frecuencia se cuenta **desde `START_TIMESTAMP`**.
- ACCOUNT_USAGE: 365 días, con latencia, incluye objetos eliminados. INFORMATION_SCHEMA: tiempo real, de 7 días a 6 meses.
- Mínimo privilegio para ver ACCOUNT_USAGE: roles de base de datos como `SNOWFLAKE.USAGE_VIEWER`.
- Las transferencias de **salida** a otra región o nube se cobran; la entrada no.

---

## 3️⃣ DOMINIO 3 — Carga, descarga y conectividad (18%)

### Stages
- Stage de **usuario** (`@~`) = personal. Stage de **tabla** (`@%t`) = sin grants y **sin transformaciones**. Stage **con nombre** = el recomendado.
- Interno → `READ`/`WRITE`. Externo → `USAGE`.
- Stage = ubicación de archivos, no tabla/cola. Externo: Storage Integration + permisos cloud; interno: Snowflake administra el almacenamiento.
- `LIST` inspecciona archivos · `SELECT ... FROM @stage` previsualiza · `PUT`/`GET` transfiere archivos locales solo a/desde stages internos con cliente compatible.
- Usa paths para separar feeds/fechas y file formats nombrados cuando se reutilicen; valida compresión, delimitadores, encabezados, fechas y encoding.
- Precedencia de opciones: **COPY > stage > tabla**.
- Cifrado: `SNOWFLAKE_FULL` es el valor por defecto; **`SNOWFLAKE_SSE`** se necesita para URLs prefirmadas y funciones de IA sobre archivos.
- URLs: scoped = 24 h · file URL = permanente, con privilegios · prefirmada = `expiration_time` en segundos, sin autenticación.

### COPY INTO
- Tabla destino + stage/path + file format + warehouse. `COPY INTO tabla FROM @stage` carga; `COPY INTO @stage FROM tabla/consulta` descarga.
- Para pocos archivos conocidos, `FILES` (máximo 1.000 en la referencia actual) suele ser más eficiente; `PATTERN` es regex y puede ser más costoso.
- Metadatos de carga: **64 días en COPY, 14 en Snowpipe**. Son **de la tabla**: `CREATE OR REPLACE` y `TRUNCATE` los **borran**.
- Si el archivo cambia (otro ETag), **se vuelve a cargar**.
- `FORCE = TRUE` vuelve a cargar todos los archivos, aunque figuren como cargados; puede duplicar datos. `LOAD_UNCERTAIN_FILES = TRUE` incluye archivos cuyo estado de carga es desconocido después de expirar los metadatos (se cumplen condiciones de antigüedad de más de 64 días); por defecto se omiten.
- **`ON_ERROR` por defecto: COPY = `ABORT_STATEMENT` · Snowpipe = `SKIP_FILE`.** El porcentaje va entre comillas: `'SKIP_FILE_10%'`.
- `SKIP_FILE_n` omite el archivo cuando las filas con error llegan al número `n`; `'SKIP_FILE_n%'` lo omite cuando el porcentaje supera `n%`.
- `SIZE_LIMIT` limita los bytes de datos que carga una sentencia; no limita el tamaño de cada archivo ni el número de filas.
- `VALIDATION_MODE` **no admite transformaciones** ni `MATCH_BY_COLUMN_NAME`. `RETURN_n_ROWS` falla al encontrar el primer error.
- `VALIDATE(t, JOB_ID => '_last')` revisa la última carga **de la sesión**; para otra sesión, se usa el query ID.
- `RETURN_FAILED_ONLY = TRUE` filtra el resultado de COPY para mostrar solo archivos fallidos; no cambia qué filas intenta cargar.
- Transformaciones de COPY permiten seleccionar/reordenar columnas y hacer casts con un subconjunto de funciones; **no** admiten `WHERE`, `JOIN`, `GROUP BY` ni `FLATTEN`. `MATCH_BY_COLUMN_NAME` e `INFER_NESTED_TYPES` no se combinan con una transformación `SELECT`.
- `PARSE_HEADER = TRUE` hace que `INFER_SCHEMA` use la fila de encabezado para obtener nombres; no es compatible con `SKIP_HEADER`.
- JSON: `STRIP_OUTER_ARRAY = TRUE` expone cada elemento del array exterior como una fila; `STRIP_NULL_VALUES = TRUE` elimina valores nulos del contenido parseado. `COMPRESSION = AUTO` no detecta Brotli: especifica `BROTLI`.
- `MATCH_BY_COLUMN_NAME` = mapear por nombre. `INCLUDE_METADATA` requiere `MATCH_BY_COLUMN_NAME` y que las columnas destino ya existan. La evolución de esquema requiere `MATCH_BY_COLUMN_NAME`, `ENABLE_SCHEMA_EVOLUTION = TRUE` y `EVOLVE SCHEMA` o `OWNERSHIP` sobre la tabla.
- `INFER_SCHEMA` + `USING TEMPLATE` permiten crear una tabla según el esquema inferido; no equivalen por sí solos a la evolución automática de una tabla existente.
- `ERROR_ON_COLUMN_COUNT_MISMATCH = FALSE` permite cargar campos coincidentes: los extras se ignoran y las columnas sin campo reciben `NULL` (si el archivo tiene registros de longitud uniforme).
- `PATTERN` es una **expresión regular**; en cargas masivas se aplica a la ubicación completa del `FROM`, mientras Snowpipe quita primero los segmentos incluidos en la ruta de la stage. Si `PURGE` no tiene permiso de borrado, el COPY **no falla**.
- Para identificadores dinámicos puede usarse `IDENTIFIER(variable)`; el valor de `FROM` debe ser literal y no admite una variable SQL directamente.
- Archivos balanceados: **100–250 MB comprimidos** es una heurística, no un límite universal. Comprimir reduce bytes transferidos; un archivo único grande limita el paralelismo, muchos diminutos agregan overhead.
- En tablas Iceberg administradas por Snowflake, `LOAD_MODE = FULL_INGEST` lee/re-escribe los archivos; `ADD_FILES_COPY` copia Parquet Iceberg-compatible sin transformación y puede combinarse con `PURGE` para retirar los archivos fuente tras una carga exitosa.
- COPY_HISTORY: 14 días en INFORMATION_SCHEMA, 365 en ACCOUNT_USAGE.

### Descarga
- Formatos: **solo CSV, JSON y Parquet**. La descarga JSON requiere una columna de salida `VARIANT`.
- Por defecto: **varios archivos de 16 MB, sin encabezado**. El máximo es **5 GB** (`SINGLE` + `MAX_FILE_SIZE`).
- `SINGLE = TRUE` genera un solo archivo; `OVERWRITE = TRUE` reemplaza archivos existentes; `HEADER = TRUE` escribe encabezados CSV. `MAX_FILE_SIZE` limita el tamaño objetivo de cada archivo.
- `PARTITION BY` organiza los archivos en rutas por valor y puede exponer ese valor en los nombres. No se combina con `SINGLE = TRUE`, `OVERWRITE = TRUE` ni `INCLUDE_QUERY_ID = FALSE`.
- `INCLUDE_QUERY_ID` incluye el ID de consulta en los nombres para evitar colisiones; no lo desactives si necesitas nombres únicos entre descargas.

### Ingesta automática
| | COPY | Snowpipe | Snowpipe Streaming |
|---|---|---|---|
| Unidad | Lote de archivos | Archivo | **Filas** |
| Cómputo | Warehouse | Serverless | Serverless |
| Latencia | Según la programación | Típicamente minutos; no es SLA | Puede ser de pocos segundos; depende del workload |

- Auto-ingest: **S3 → la SQS de `SHOW PIPES`** · **Azure y GCS → notification integration**. Sin eventos de nube → **API REST** (`insertFiles`).
- Snowpipe = `PIPE` guarda `COPY INTO`; eventos cloud o REST avisan de archivos nuevos. Backfill de archivos anteriores a la configuración debe planificarse aparte.
- Snowpipe cobra como servicio serverless, no como tiempo de warehouse; Streaming también es serverless. No confundir “sin warehouse asignado” con “sin costo”.
- Streaming: **Elastic Channels** = at-least-once, sin orden garantizado; **Named Channels** = orden y exactly-once por canal con gestión correcta de offset tokens.
- `ALTER PIPE REFRESH` = solo los **últimos 7 días**. Snowpipe **no garantiza el orden**.
- El COPY de un pipe **no se modifica**: hay que recrearlo (y se pierde su historial de carga).
- Dos pipes con rutas superpuestas → **duplicados**.
- Streams: un UPDATE se registra como un par DELETE + INSERT (`ISUPDATE = TRUE`). El offset avanza **solo con un DML confirmado** (no con un SELECT ni con un ROLLBACK). **Un stream por consumidor.**
- `APPEND_ONLY` = solo INSERT. Tablas externas → `INSERT_ONLY`. `SHOW_INITIAL_ROWS` = incluye las filas existentes.
- Un stream vencido (stale) aparece cuando se supera la retención efectiva.
- `DATA_RETENTION_TIME_IN_DAYS` y `MAX_DATA_EXTENSION_TIME_IN_DAYS` **no se suman**: el límite efectivo es el `MAX` de ambos; la extensión puede llegar hasta el máximo configurado (`14` por defecto en el ejemplo de estudio).
- Tasks: **se crean suspendidas**, necesitan **`EXECUTE TASK`**, y las serverless se crean **sin `WAREHOUSE`** y necesitan **`EXECUTE MANAGED TASK`**.
- La condición `WHEN SYSTEM$STREAM_HAS_DATA` se evalúa **sin warehouse**.
- Los tasks se ejecutan con su **rol propietario**.
- Grafo de tasks: solo la raíz tiene horario; para modificar hay que **suspender la raíz**; `SYSTEM$TASK_DEPENDENTS_ENABLE` activa todo; la finalizer task se ejecuta siempre; con varias predecesoras, espera a **todas**.

### Conectividad
- Una aplicación en un lenguaje → su **driver**. Sin poder instalar drivers → **SQL API (REST)**. Spark → conector con **push-down**.
- Storage integration: `DESC INTEGRATION` da el **ARN y el External ID** para la trust policy. La lista de **bloqueadas gana**. Una integración sirve para varios stages. Crearla requiere `CREATE INTEGRATION`; usarla, **`USAGE`**.
- SQL API: `POST /api/v2/statements` ejecuta SQL; el body puede indicar warehouse, database, schema y role, además de bindings tipados.
- Una respuesta asíncrona/incompleta puede devolver `202` y un **`statementHandle`**. Consulta su estado con `GET /api/v2/statements/{statementHandle}` o el campo `statementStatusUrl`; no repitas el POST original ni uses el handle como binding.
- Una solicitud múltiple puede devolver un statement handle individual por sentencia. Mantén el manejo de cada handle por separado.
- External function → **API integration**. UDF o procedimiento que llama directamente a una API desde Snowflake → **external access integration** (network rule `EGRESS` + secret opcional).
- No confundas external access integration con API integration: la primera controla la salida desde UDF/procedimientos; la segunda configura una external function para llamar a un servicio remoto.
- Git → API integration `git_https_api` + secret + `CREATE GIT REPOSITORY`; el repositorio es de **solo lectura** y se actualiza con **`FETCH`**.
- Errores de pipes y tasks → `ERROR_INTEGRATION` con una notification integration de tipo **QUEUE**.

---

## 4️⃣ DOMINIO 4 — Rendimiento, consultas y transformación (21%)

### Query Profile
- **Most Expensive Nodes** = por dónde empezar.
- *Partitions scanned / total* = pruning. *Percentage scanned from cache* = caché local.
- Join que produce muchas más filas de las que recibe = **join explosivo**: hay que corregir la clave (no tapar con `DISTINCT`).
- `CartesianJoin` = falta la condición de join. `JoinFilter` = una optimización (está bien).
- `QUERY RESULT REUSE` = se usó la caché de resultados.
- **Una función sobre la columna filtrada anula el pruning** (`YEAR(fecha) = 2026`): usar rangos.
- Analizar con SQL: `GET_QUERY_OPERATOR_STATS`. Agrupar por job: `QUERY_TAG`.

### QAS, SOS y vistas materializadas (las tres requieren Enterprise y son serverless)
| | QAS | SOS | Vista materializada |
|---|---|---|---|
| Se configura en | **Warehouse** | **Tabla** | Objeto propio |
| Ideal para | Scans grandes con filtros o agregaciones, en una carga mixta | Búsquedas puntuales, subcadenas, VARIANT, GEO | Agregación repetida sobre una tabla |
| Estimar | `QUERY_ACCELERATION_ELIGIBLE` | `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS` | — |
| Costo | `QUERY_ACCELERATION_HISTORY` | `SEARCH_OPTIMIZATION_HISTORY` | `MATERIALIZED_VIEW_REFRESH_HISTORY` |

- `QUERY_ACCELERATION_MAX_SCALE_FACTOR` = el máximo de cómputo extra (`0` = sin límite).
- SOS no sirve para filtros poco selectivos (como uno que devuelve el 30% de las filas). Se combina con el clustering.
- `ADD SEARCH OPTIMIZATION` sin `ON` = igualdad en las columnas admitidas.
- Mucho DML con pocas consultas → SOS y vistas materializadas cuestan más de lo que ahorran.
- La misma consulta exacta → **caché de resultados** (gratis), antes que una vista materializada.

### SQL y transformación
- **Orden lógico:** FROM → WHERE → GROUP BY → HAVING → **ventana → QUALIFY** → DISTINCT → ORDER BY → LIMIT.
- VARIANT: las claves **distinguen mayúsculas y minúsculas**. Sin cast devuelve un valor con comillas (usar `::STRING`). Los índices empiezan en **[0]**. El **null de JSON ≠ NULL de SQL** (`IS_NULL_VALUE`).
- FLATTEN: la columna clave es **`VALUE`** (para objetos, `KEY` y `VALUE`). `OUTER => TRUE` conserva los arrays vacíos; `RECURSIVE` + `PATH` recorre todos los niveles.
- `TRY_PARSE_JSON`, `TRY_CAST` y `TRY_TO_NUMBER` devuelven NULL en lugar de fallar. `PARSE_JSON` interpreta el JSON; `TO_VARIANT`, no.
- `OBJECT_CONSTRUCT` **omite los NULL**; `_KEEP_NULL` los conserva. `ARRAY_AGG` devuelve un ARRAY; `LISTAGG`, texto.
- `ROLLUP` = subtotales jerárquicos · `CUBE` = todas las combinaciones · `GROUPING SETS` = combinaciones a elección · `GROUPING()` distingue el NULL de un subtotal.
- Marco por defecto con ORDER BY = **RANGE (acumulado, los empates entran juntos)**. `LAST_VALUE` necesita `UNBOUNDED FOLLOWING`.
- `RANK` 1, 2, 2, **4** · `DENSE_RANK` 1, 2, 2, **3** · `ROW_NUMBER` = números únicos (para un top N exacto).
- Promedio móvil de 7 días = `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- Una ventana sin `PARTITION BY` sobre una tabla enorme = volcado a disco.
- `UNION ALL` > `UNION`. **`NOT IN` con NULL no devuelve filas** → usar `NOT EXISTS`. `LIMIT` sin `ORDER BY` no es determinista.
- MERGE con duplicados en el origen → **error**: deduplicar con QUALIFY.
- `INSERT OVERWRITE` **conserva los privilegios**; `CREATE OR REPLACE` no (salvo con `COPY GRANTS`).
- `ASOF JOIN` = la coincidencia más cercana en el tiempo. `INSERT ALL/FIRST` = varias tablas en una pasada.
- `COUNT_IF`, `ANY_VALUE`, `GROUP BY ALL` y `SELECT * EXCLUDE` (no `EXCEPT`).
- `APPROX_COUNT_DISTINCT` y HLL (combinable entre periodos). Para valores exactos: `MEDIAN` o `PERCENTILE_CONT`.
- `RESULT_SCAN(LAST_QUERY_ID())` sobre un `SHOW` → columnas en **"minúscula"**, entre comillas.

---

## 5️⃣ DOMINIO 5 — Colaboración (10%, pero ≥10 preguntas)

### Protección de datos
| Tipo de tabla | Time Travel | Fail-safe |
|---|---|---|
| Permanente | 0–1 día (Standard) · **0–90 días (Enterprise)** | **7 días** |
| Transitoria y temporal | **0–1 día** | **No tiene** |

- La retención por defecto es **1 día**. Una permanente con retención 0 **igual tiene 7 días de Fail-safe**.
- Una tabla eliminada conserva **la retención que tenía al eliminarla** (el caso de 90 días frente a 1 día).
- ✅ Al eliminar un **esquema o una base de datos**, los hijos se retienen **el mismo tiempo que el contenedor**, aunque tengan una retención explícita distinta.
- ✅ Si al clonar en un punto del tiempo un hijo ya no tiene historial, la clonación **falla**.
- ✅ `UNDROP` recupera **la versión más reciente** y **falla si el nombre existe**: hay que renombrar y repetir. `SHOW TABLES HISTORY` muestra las versiones eliminadas.
- `CREATE OR REPLACE` = un DROP implícito: se recupera renombrando y haciendo `UNDROP`.
- `TRUNCATE` se recupera con `BEFORE (STATEMENT => ...)`.
- `OFFSET` está en **segundos negativos**. `AT` incluye el instante; `BEFORE` lo excluye. Fuera de la retención = **error**.
- Fail-safe: solo el **soporte**, con el mejor esfuerzo, y **se cobra**.
- Clonación:
  - Los hijos conservan sus grants, pero el contenedor **no**.
  - Los **tasks quedan suspendidos** y el **historial de carga no se clona**.
  - **No** se puede clonar de transitoria o temporal a permanente.
  - **No** se pueden clonar bases de datos de un share, ni clonar entre cuentas.
  - `ALTER TABLE ... SWAP WITH` intercambia dos tablas.
- Replicación: entre regiones **y entre nubes** dentro de la misma organización. La secundaria es de **solo lectura** y tiene los datos del último refresco. Su costo incluye cómputo, transferencia y almacenamiento.
- Failover groups = Business Critical. Client Redirect usa un objeto `CONNECTION`.

### Sharing
- **Una base de datos por share**; para otras bases de datos, `REFERENCE_USAGE`.
- **Compartibles (lista vigente):** tablas, dynamic tables, external tables, Iceberg/Delta compatibles, vistas regulares/seguras/semánticas, **secure materialized views**, Cortex Search services, modelos `USER_MODEL`/`CORTEX_FINETUNED`/`DOC_AI` y UDF si su lenguaje de handler lo permite.
- **No se comparten como objetos:** external stages, warehouses, tasks, streams ni pipes. El consumidor usa su propio warehouse y no recibe integraciones/credenciales del proveedor; puede crear su propio stream sobre una tabla compartida si se habilitó change tracking.
- **Matiz de examen:** no memorizar “solo objetos seguros”; las vistas regulares sí se comparten, pero una vista materializada debe ser **segura**. Consulta [la lista oficial vigente](https://docs.snowflake.com/en/user-guide/data-sharing-intro) para compatibilidad específica de UDF, Iceberg y Delta.
- Share directo = **misma región y nube**. Para otras regiones: **listing con auto-fulfillment** (lo paga el proveedor) o replicación del share.
- Proveedor = **almacenamiento**; consumidor = **cómputo**. Los datos se ven **al instante**, y la revocación corta el acceso **al instante**.
- Filtrar por consumidor → **`CURRENT_ACCOUNT()`**. Probar antes con `SIMULATED_DATA_SHARING_CONSUMER`.
- El consumidor: necesita `IMPORT SHARE` + `CREATE DATABASE`, crea **una** base de datos por share, puede leer, unir y hacer CTAS a sus propias tablas. **No** puede hacer DML, Time Travel, clonar ni volver a compartir.
- `IMPORTED PRIVILEGES` = todo el share. Roles de base de datos = acceso por niveles.
- Business Critical → edición inferior: **bloqueado** por defecto; se habilita con `SHARE_RESTRICTIONS = FALSE`.
- Reader account: `CREATE MANAGED ACCOUNT ... TYPE = READER`. **La paga el proveedor** (usar un resource monitor). Sin carga de datos ni DML, solo los shares de ese proveedor. Su consumo se ve en `READER_ACCOUNT_USAGE`.
- **Clean room** = análisis conjunto con plantillas y aggregation, projection y join policies.

**Preparación previa de otras funcionalidades:**

| Funcionalidad | Qué preparar antes de usarla |
|---|---|
| **Data Clean Room** | Crear el room, preparar los datos y políticas y aprobar las plantillas de análisis. |
| **Secure Data Sharing** | Crear el share, añadir objetos seguros y conceder acceso a las cuentas consumidoras. |
| **Listings / Marketplace** | Preparar datos, metadatos, términos, visibilidad y modalidad de acceso. |
| **Cortex Search** | Crear el search service sobre texto y mantener el índice actualizado. |
| **Cortex Analyst** | Crear un modelo/vista semántica con tablas, relaciones, métricas y descripciones. |
| **Dynamic Tables** | Definir la consulta, el warehouse y el `TARGET_LAG`. |
| **Streams / Tasks** | Habilitar change tracking, crear el stream/task y configurar warehouse o ejecución serverless. |
| **External Tables** | Crear stage, formato de archivo y credenciales o integración. |
| **Policies** | Crear masking, row access o privacy policies y asignarlas a los objetos correspondientes. |
| **Native Apps** | Preparar application package, manifest, setup script, roles y versiones. |
| **Replication / Failover** | Crear grupos, cuentas secundarias y permisos antes de probar continuidad. |
| **Reader Account** | El proveedor crea la managed account y la agrega al share. |

### Marketplace y Native Apps
- Listing público = Marketplace · privado = cuentas invitadas · **interno** = solo tu organización.
- Los listings agregan monetización (de pago, prueba, personalizados), metadatos, alcance entre regiones y **métricas para el proveedor** (que no existen en un share directo).
- **Get** = una base de datos de solo lectura, sin copiar los datos.
- Native App:
  - Componentes: application package + `manifest.yml` (privilegios y **referencias**) + setup script.
  - Se actualiza con **versiones y parches** y una **release directive**.
  - Se ejecuta en la **cuenta y con el cómputo del consumidor**, y el **código del proveedor queda protegido**.
  - Con **event sharing**, el proveedor recibe los logs y trazas.

---

## 🔢 NÚMEROS PARA MEMORIZAR
| Dato | Valor |
|---|---|
| Mínimo de facturación al reanudar | **60 s** |
| Ajuste de Cloud Services | **10% diario** |
| Caché de resultados | **24 h, hasta 31 días** |
| Time Travel máximo (Enterprise) | **90 días** |
| Fail-safe | **7 días** |
| Metadatos de carga | COPY **64 d** · Snowpipe **14 d** |
| `ALTER PIPE REFRESH` | **7 días** |
| Extensión máxima de un stream (por defecto) | **14 días** |
| Archivo de descarga | **16 MB** por defecto · **5 GB** como máximo |
| Archivos de carga recomendados | **100–250 MB** comprimidos |
| ACCOUNT_USAGE | **365 días**, con latencia |
| INFORMATION_SCHEMA (consultas, logins, tasks) | **7 días** (COPY_HISTORY: 14) |
| Scoped URL | **24 h** |
| `TARGET_LAG` mínimo | **1 minuto** |
| Micro-partición | **50–500 MB** sin comprimir |

---

> 💪 **Último consejo:** descansá bien. Si dudás entre dos opciones, preguntate cuál **resuelve directamente** el problema con el **menor costo y la menor complejidad**: esa suele ser la correcta. ¡Éxitos en el examen!

---

## ⚠️ ERRORES FRECUENTES REFORZADOS

### Streams
- **Consultar un stream con `SELECT` no consume ni avanza el offset.** El offset avanza cuando una operación DML confirmada consume los cambios.
- En un **standard stream**, una fila insertada y luego actualizada aparece como una nueva fila con `METADATA$ISUPDATE = FALSE`; no como varios pares de actualización.
- En un **standard stream**, una inserción seguida de una eliminación puede quedar fuera del cambio neto. En un **append-only stream**, la inserción puede seguir apareciendo aunque la fila haya sido eliminada.
- `SYSTEM$STREAM_HAS_DATA` puede devolver `TRUE` como falso positivo. Por eso una tarea puede ejecutarse y luego consultar un stream sin registros.
- Consumir cambios en un stream es independiente por cada stream: consumir uno no avanza el offset de otro stream sobre la misma tabla.

### Roles y Snowpark
- `DELETE` permite eliminar filas seleccionadas; `UPDATE` modifica valores.
- Un stored procedure se ejecuta por defecto como `EXECUTE AS OWNER`; usar `EXECUTE AS CALLER` cambia explícitamente ese comportamiento.
- En la SQL API, no concatenes valores proporcionados por usuarios: usa bindings tipados.
- `202` significa que la ejecución continúa; usa el `statementHandle` para consultar el estado y no lo confundas con el `requestId`.
- `EXTERNAL_OAUTH` autentica tokens externos al presentar llamadas de la SQL API; no reemplaza una external access integration ni una API integration.
- Una external access integration puede usar `ALLOWED_NETWORK_RULES` y `SECRETS`; una API integration se usa para external functions tradicionales.

### Rendimiento y clustering
- Un *multi-cluster warehouse* mejora la concurrencia y reduce las esperas por carga; no mejora directamente el pruning de una sola consulta.
- Para filtros selectivos por rango sobre una tabla mal agrupada, evalúa una *clustering key*; compara microparticiones totales y leídas en el Query Profile.
- En una clave compuesta, el punto de partida es ordenar las columnas de menor a mayor cardinalidad y validar el beneficio con cargas reales.
- Para revisar `average_depth` y `overlaps`, usa `SYSTEM$CLUSTERING_INFORMATION`; `QUERY_HISTORY` no sustituye esas métricas.

### JOINs
- Un pedido con varias líneas y varios pagos puede producir *fanout* aunque exista una condición `JOIN`; no es necesariamente un CROSS JOIN.
- Para comprobar que un cliente tiene al menos un pedido sin combinar todas las filas relacionadas, usa `EXISTS`, no `CROSS JOIN`.
- Cuando se sospecha fanout, compara en el Query Profile las filas de entrada de ambas ramas y las filas de salida del JOIN.

### COPY INTO
- `MATCH_BY_COLUMN_NAME` no se combina con una transformación `SELECT` en `COPY INTO`; hay que elegir correspondencia por nombre o transformación explícita.
- `FILES` limita los archivos cargados. Cuando se usan junto a `PATTERN`, el patrón no amplía la selección; para aplicar el patrón, omite `FILES`.
- `FORMAT_NAME` y `TYPE` no deben combinarse en la misma especificación de formato.
- `INCLUDE_METADATA` requiere `MATCH_BY_COLUMN_NAME`; sus columnas destino deben existir antes de la carga.
- En `COPY INTO @location`, `PARTITION BY` no se combina con `SINGLE`, `OVERWRITE` ni `INCLUDE_QUERY_ID = FALSE`.