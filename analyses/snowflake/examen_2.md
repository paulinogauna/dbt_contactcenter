# 🎯 SIMULACRO FINAL COF-C03 — PARTE 1 (P1–P50)
## SnowPro Core · 50 preguntas · Tiempo sugerido: 57 minutos · Aprobación de referencia: 38/50

> Elegí una opción, salvo que se indique "Seleccione N". En las de selección múltiple, la pregunta vale solo si todas las opciones elegidas son correctas.
> No mires la clave hasta terminar.

---

**1.** A las 9:00, 200 usuarios abren tableros de Tableau sobre `BI_WH` (MEDIUM, cuenta Enterprise). Cada consulta tarda 2 s en ejecutarse, pero `QUEUED_OVERLOAD_TIME` es alto durante 90 minutos. El resto del día, la carga es baja. ¿Cuál es la solución **más rentable**?
A. Escalar `BI_WH` a 2XLARGE de forma permanente.
B. Configurar multi-cluster en auto-scale (`MIN_CLUSTER_COUNT = 1`, `MAX_CLUSTER_COUNT = 4`).
C. Configurar multi-cluster con `MIN_CLUSTER_COUNT = 4` y `MAX_CLUSTER_COUNT = 4`.
D. Activar Query Acceleration Service.

**2.** Una masking policy usa `CURRENT_ROLE() = 'PII_READER'`. Los analistas tienen `ANALISTA` como rol primario y `PII_READER` como secundario (con `USE SECONDARY ROLES ALL`), pero ven `***`. ¿Qué corrige la política?
A. Reemplazar la condición por `IS_ROLE_IN_SESSION('PII_READER')`.
B. Reemplazar la condición por `CURRENT_USER() = 'PII_READER'`.
C. Darles `OWNERSHIP` sobre la política.
D. Cambiar la masking policy por una row access policy.

**3.** (Seleccione 2) ¿Cuáles **dos** afirmaciones sobre `ON_ERROR` son correctas?
A. `CONTINUE` omite el archivo completo cuando encuentra un error.
B. Su valor por defecto en un `COPY INTO <tabla>` masivo es `ABORT_STATEMENT`.
C. `SKIP_FILE` carga las filas válidas y omite solo las inválidas.
D. Su valor por defecto en Snowpipe es `SKIP_FILE`.
E. `ON_ERROR` no se aplica a archivos JSON.

**4.** Una consulta con varios JOIN y un `ORDER BY` vuelca 120 GB a **almacenamiento remoto** en un warehouse MEDIUM. El pruning es bueno y no hay cola. ¿Cuál es la acción **más efectiva**?
A. Convertir el warehouse en multi-cluster.
B. Activar Search Optimization.
C. Escalar verticalmente el warehouse (por ejemplo, a XLARGE).
D. Bajar `AUTO_SUSPEND`.

**5.** Una aseguradora necesita: masking dinámico, Search Optimization y conexión **por Azure Private Link**, al menor costo posible. ¿Qué edición necesita?
A. Standard
B. Enterprise
C. Virtual Private Snowflake
D. Business Critical

**6.** Un proveedor en AWS us-east-1 quiere compartir datos con clientes en Azure y GCP, **sin configurar la replicación a mano**. ¿Qué opción corresponde?
A. Un listing con Cross-Cloud Auto-Fulfillment.
B. Un share directo con `ADD ACCOUNTS`.
C. Una reader account por región.
D. Un clon de la base de datos en cada región.

**7.** Se configura `STATEMENT_TIMEOUT_IN_SECONDS` así: cuenta = 7200, warehouse `ETL_WH` = 900, y en la sesión `ALTER SESSION SET ... = 3600`. Una consulta en `ETL_WH` necesita 40 minutos. ¿Qué ocurre?
A. Termina, porque el valor de sesión tiene prioridad.
B. Se cancela a los 60 minutos.
C. Se cancela a los 15 minutos, porque entre warehouse y sesión se aplica el valor menor.
D. Termina, porque el valor de cuenta es el máximo.

**8.** (Seleccione 2) Un resource monitor a nivel de cuenta llegó al 100% con `SUSPEND_IMMEDIATE`. La cuenta también usa Snowpipe y Automatic Clustering. ¿Cuáles **dos** afirmaciones son correctas?
A. Solo se suspenden los warehouses administrados por el usuario.
B. Snowpipe y Automatic Clustering también se detienen.
C. El monitor consumió créditos por cada acción que disparó.
D. El monitor también detiene el almacenamiento facturado.
E. Para seguir el gasto total, incluido el serverless, conviene usar budgets.

**9.** (Seleccione 2) En una tabla de 10.000 millones de filas, ¿cuáles **dos** consultas se benefician más de Search Optimization?
A. `WHERE fecha BETWEEN '2026-01-01' AND '2026-06-30'` (devuelve el 50% de las filas).
B. `WHERE email = 'ana@x.com'` (devuelve 1 fila).
C. `WHERE descripcion ILIKE '%reembolso duplicado%'`.
D. `SELECT pais, COUNT(*) ... GROUP BY pais`.
E. `ORDER BY fecha DESC LIMIT 100`.

**10.** En una cuenta Enterprise se ejecuta `CREATE TRANSIENT TABLE stg.t (id INT) DATA_RETENTION_TIME_IN_DAYS = 30;`. ¿Qué ocurre?
A. Se crea con 30 días de Time Travel y sin Fail-safe.
B. No se admite: las tablas transitorias tienen como máximo 1 día de Time Travel.
C. Se crea con 30 días de Time Travel y 7 de Fail-safe.
D. Se crea como tabla permanente.

**11.** Un ingeniero ejecuta `COPY INTO t (id, nombre) FROM (SELECT $1, UPPER($2) FROM @st/) FILE_FORMAT = (...) VALIDATION_MODE = RETURN_ERRORS;`. ¿Qué ocurre?
A. Devuelve todos los errores, sin cargar nada.
B. Carga las filas válidas y devuelve las inválidas.
C. Devuelve las 10 primeras filas.
D. Falla, porque `VALIDATION_MODE` no admite COPY con transformaciones.

**12.** Un administrador configura `AUTO_SUSPEND = 0` en `ADHOC_WH` "para que se suspenda apenas termine cada consulta". ¿Qué ocurre en realidad?
A. El warehouse **nunca** se suspende automáticamente.
B. Se suspende de inmediato al terminar cada consulta.
C. Se aplica el valor por defecto de 600 segundos.
D. Se desactiva `AUTO_RESUME`.

**13.** El administrador ejecutó `GRANT SELECT ON FUTURE TABLES IN DATABASE dw TO ROLE lector;` y `GRANT SELECT ON FUTURE TABLES IN SCHEMA dw.stg TO ROLE qa;`. Después se crea `dw.stg.t_nueva`. ¿Qué rol recibe automáticamente `SELECT`?
A. Los dos roles.
B. Solo `lector`.
C. Solo `qa`, porque el future grant de esquema tiene prioridad en ese esquema.
D. Ninguno.

**14.** Un tablero repite cada 5 minutos `SELECT region, SUM(monto), CURRENT_TIMESTAMP() FROM ventas GROUP BY region;`, y la tabla cambia una vez al día. Todas las ejecuciones usan el warehouse. ¿Por qué?
A. La caché de resultados dura 5 minutos.
B. Las agregaciones no usan la caché de resultados.
C. El warehouse se suspende entre ejecuciones.
D. `CURRENT_TIMESTAMP()` impide reutilizar la caché de resultados.

**15.** (Seleccione 2) Ana ejecuta una consulta Q en `WH1`. Más tarde, `WH1` se suspende por `AUTO_SUSPEND`. Beto, con el mismo rol, ejecuta exactamente la misma Q, sin cambios en los datos. ¿Cuáles **dos** afirmaciones son correctas?
A. Beto puede obtener el resultado desde la caché de resultados, sin reanudar ningún warehouse.
B. Hay que reanudar `WH1` para leer su caché local.
C. La caché de resultados se perdió al suspenderse `WH1`.
D. La caché local (SSD) de `WH1` se perdió al suspenderse.
E. Las cachés locales se comparten entre warehouses.

**16.** Un pipe con `AUTO_INGEST = TRUE` sobre Azure Blob Storage nunca se dispara. ¿Qué falta?
A. Configurar la cola SQS que muestra `SHOW PIPES`.
B. Configurar Event Grid y una notification integration (`AZURE_STORAGE_QUEUE`), y referenciarla en el pipe con `INTEGRATION`.
C. Una API integration de Azure.
D. Poner `AUTO_INGEST = FALSE`.

**17.** El esquema `dw.stg` tiene 30 días de retención, y su tabla `logs` tiene 2 días (explícitos). Se elimina el esquema y, 10 días después, se ejecuta `UNDROP SCHEMA dw.stg;`. ¿Qué pasa con `logs`?
A. No vuelve, porque venció a los 2 días.
B. Hay que recuperarla con el soporte de Snowflake.
C. Vuelve con el esquema, porque al eliminar el esquema sus tablas se retienen el mismo tiempo que él.
D. El `UNDROP` falla.

**18.** ¿Cuál de estas sentencias **falla**?
A. `CREATE WAREHOUSE w1 WAREHOUSE_SIZE = MEDIUM GENERATION = 2;`
B. `CREATE WAREHOUSE w2 WAREHOUSE_SIZE = MEDIUM GENERATION = '2';`
C. `CREATE WAREHOUSE w3 WAREHOUSE_SIZE = MEDIUM RESOURCE_CONSTRAINT = STANDARD_GEN_2;`
D. `CREATE WAREHOUSE w4 WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED' WAREHOUSE_SIZE = MEDIUM RESOURCE_CONSTRAINT = MEMORY_16X;`

**19.** La network policy de la cuenta permite `10.0.0.0/16` y bloquea `10.0.5.0/24`. Un usuario sin política propia se conecta desde `10.0.5.8`. ¿Qué ocurre?
A. Se permite, porque la IP está en el rango permitido.
B. Se permite solo si el usuario es ACCOUNTADMIN.
C. La política queda inválida por la superposición.
D. Se bloquea, porque la lista de bloqueo tiene prioridad.

**20.** Un analista escribe `SELECT ..., ROW_NUMBER() OVER (PARTITION BY id ORDER BY fecha DESC) AS rn FROM t WHERE rn = 1;` y recibe un error. ¿Qué lo corrige?
A. `HAVING rn = 1`
B. `QUALIFY rn = 1`
C. `WHERE ROW_NUMBER() OVER (...) = 1`
D. `GROUP BY rn`

**21.** (Seleccione 2) Una analista no puede ejecutar `PUT file://C:\x.csv @st;` desde una hoja de trabajo de Snowsight. ¿Cuáles **dos** alternativas sirven?
A. Ejecutar el `PUT` como ACCOUNTADMIN en Snowsight.
B. `COPY INTO t FROM 'file://C:\x.csv';`
C. Ejecutar el `PUT` desde Snowflake CLI o SnowSQL.
D. Ejecutar `GET` en lugar de `PUT`.
E. Usar la carga de archivos de la interfaz de Snowsight.

**22.** El lunes se cargó `v.csv` con COPY. El jueves se vuelve a ejecutar el mismo COPY, **sin cambios en el archivo** y sin `FORCE`. ¿Qué ocurre?
A. El archivo se omite, porque los metadatos de carga (que se guardan 64 días) indican que ya se cargó.
B. El archivo se vuelve a cargar y se duplican las filas.
C. El COPY falla por duplicado.
D. El archivo se omite solo si se usó `PURGE`.

**23.** Hay que precalcular un resultado que **une 3 tablas**, con una frescura de 15 minutos y sin orquestar tasks. ¿Qué objeto corresponde?
A. Una vista materializada con refresco cada 15 minutos.
B. Una vista segura con caché.
C. Una dynamic table con `TARGET_LAG = '15 minutes'`.
D. Una vista materializada sobre una vista con los JOIN.

**24.** En Snowpark Python, `df = session.table("v").filter(...).select(...)` todavía no ejecutó nada. ¿Cuál de estas llamadas **dispara** la ejecución?
A. `df.join(...)`
B. `df.filter(...)`
C. `df.select(...)`
D. `df.collect()`

**25.** Marketing tiene que poder filtrar por `dni` en el `WHERE`, pero **nunca** verlo en el resultado. ¿Qué política corresponde?
A. Masking policy
B. Projection policy
C. Aggregation policy
D. Row access policy

**26.** Un proveedor crea una reader account para una ONG sin cuenta de Snowflake. ¿Quién paga el cómputo que use?
A. El proveedor.
B. La ONG, con tarjeta de crédito.
C. Snowflake, porque es gratuito.
D. Se reparte entre los dos.

**27.** `BI_WH` (MEDIUM, 4 créditos/h, en auto-scale) estuvo 30 minutos con 1 cluster, 30 minutos con 3 clusters y 30 minutos con 2 clusters, y luego se suspendió. ¿Cuántos créditos consumió?
A. 6
B. 12
C. 18
D. 24

**28.** Un task con `SCHEDULE = '5 MINUTE'` no tiene ninguna ejecución en `TASK_HISTORY` dos horas después de crearlo. ¿Cuál es la causa más probable?
A. `SCHEDULE` requiere CRON.
B. Los tasks no pueden usar warehouses de usuario.
C. Los tasks se crean suspendidos: falta `ALTER TASK ... RESUME`.
D. Falta un stream.

**29.** `LATERAL FLATTEN(INPUT => data:items)` hace desaparecer los pedidos con `items` vacío, y el negocio necesita verlos con nulos. ¿Qué cambio corresponde?
A. `OUTER => TRUE`
B. `RECURSIVE => TRUE`
C. `MODE => 'ARRAY'`
D. Reemplazar `LATERAL` por `LEFT JOIN`, sin otros cambios.

**30.** En un día, los warehouses consumen 200 créditos y Cloud Services, 26. ¿Cuántos créditos de Cloud Services se facturan?
A. 26
B. 20
C. 0
D. 6

**31.** (Seleccione 2) Con Okta, se quiere (1) que los usuarios inicien sesión con credenciales corporativas y (2) que las altas y bajas se sincronicen automáticamente. ¿Qué **dos** integraciones hacen falta?
A. Una storage integration hacia Okta.
B. Una security integration de tipo SAML2.
C. Una network policy con las IP de Okta.
D. Una security integration de tipo SCIM.
E. External OAuth.

**32.** `SELECT * FROM st;` devuelve 500 filas. Luego se ejecuta `BEGIN; INSERT INTO h SELECT * FROM st; ROLLBACK;`. ¿Cuántas filas devuelve ahora el stream?
A. 0
B. 500
C. 1.000
D. Error

**33.** Diez procesos hacen `UPDATE` en paralelo sobre la misma tabla, y `TRANSACTION_BLOCKED_TIME` es alto. ¿Qué acción ataca la causa?
A. Escalar el warehouse a 4XLARGE.
B. Configurar multi-cluster.
C. Activar QAS.
D. Consolidar o serializar los DML, porque la espera se debe a bloqueos de transacciones.

**34.** (Seleccione 2) Una minorista quiere (1) preguntas en lenguaje natural sobre tablas de ventas con definiciones de negocio y (2) un chatbot sobre 50.000 manuales ya convertidos a texto, con búsqueda híbrida. ¿Qué **dos** componentes corresponden?
A. Cortex Analyst con un modelo semántico o una semantic view.
B. Search Optimization Service sobre los manuales.
C. Un Cortex Search Service sobre el texto.
D. `AI_SENTIMENT`.
E. Feature Store.

**35.** Seguridad necesita los logins fallidos de los últimos 5 meses. ¿Qué fuente corresponde?
A. `INFORMATION_SCHEMA.LOGIN_HISTORY()`
B. `ACCOUNT_USAGE.ACCESS_HISTORY`
C. `ACCOUNT_USAGE.LOGIN_HISTORY`
D. Query History en Snowsight.

**36.** Un stage con una storage integration de S3 devuelve "acceso denegado" al ejecutar `LIST`. ¿Qué paso suele faltar?
A. Configurar `STORAGE_AWS_IAM_USER_ARN` y `STORAGE_AWS_EXTERNAL_ID` (que muestra `DESC INTEGRATION`) en la trust policy del rol IAM.
B. Agregar `AWS_KEY_ID` a la integración.
C. Otorgar `USAGE` a PUBLIC.
D. Recrear la integración con `ENABLED = FALSE`.

**37.** Ana ejecuta una consulta pesada en `WH_A`, e inmediatamente Beto ejecuta **otra** consulta distinta sobre las mismas tablas en `WH_B`. ¿Qué es correcto?
A. Beto aprovecha la caché local de `WH_A`.
B. Beto no aprovecha la caché local de `WH_A`, porque cada warehouse tiene su propia caché.
C. Beto usa la caché de resultados.
D. Beto usa la caché de metadatos para todo.

**38.** Una tabla de 60 TB se filtra por rango de día sobre `event_ts` (TIMESTAMP con milisegundos). ¿Qué clustering key es la más adecuada?
A. `CLUSTER BY (event_ts)`
B. `CLUSTER BY (event_id)` (un UUID)
C. `CLUSTER BY (TO_DATE(event_ts))`
D. `CLUSTER BY (es_valido)` (un BOOLEAN)

**39.** (Seleccione 2) Se clona `prod_db`, que tiene tasks en ejecución y tablas cargadas con COPY. ¿Cuáles **dos** afirmaciones son correctas?
A. Los tasks clonados se ejecutan de inmediato.
B. Los tasks clonados quedan suspendidos.
C. El clon duplica todo el almacenamiento.
D. Los tasks clonados escriben en `prod_db`.
E. Las tablas clonadas no heredan los metadatos de carga: un COPY puede volver a cargar archivos ya cargados.

**40.** Un CISO quiere evaluar la cuenta contra los CIS Benchmarks y recibir hallazgos con recomendaciones. ¿Qué debe usar?
A. Trust Center
B. `ACCESS_HISTORY`
C. Una network policy
D. `SYSTEM$CLASSIFY`

**41.** Existe la tabla permanente `clientes` (1 millón de filas). En la sesión se ejecuta `CREATE TEMPORARY TABLE clientes (id INT); DROP TABLE clientes; SELECT COUNT(*) FROM clientes;`. ¿Qué devuelve el `SELECT`?
A. Un error: la tabla no existe.
B. 0
C. Un error, porque se eliminaron las dos.
D. 1.000.000, porque el `DROP` eliminó la tabla temporal.

**42.** Hay que exportar unos 3 GB a **un único** CSV con encabezado en un stage externo. ¿Qué combinación corresponde?
A. `SINGLE = TRUE` solamente.
B. `PARTITION BY 'x' HEADER = TRUE`
C. `SINGLE = TRUE HEADER = TRUE MAX_FILE_SIZE = 5368709120`
D. `GET ... SINGLE = TRUE`

**43.** Los montos de una categoría son 100, 90, 90 y 80 (ordenados de mayor a menor). ¿Qué devuelve `RANK()`?
A. 1, 2, 2, 4
B. 1, 2, 2, 3
C. 1, 2, 3, 4
D. 1, 1, 2, 3

**44.** El rol `APP_OWNER` (con `SELECT` sobre `nomina`) creó una app de Streamlit y otorgó `USAGE` sobre la app a `GERENTES`, que no tiene acceso directo a la tabla. ¿Qué ve un gerente?
A. Un error, porque la app usa los privilegios de quien la abre.
B. Los datos, porque la app se ejecuta con los privilegios de su propietario.
C. Los datos, solo si activa roles secundarios.
D. Los datos enmascarados automáticamente.

**45.** En un esquema con managed access, el propietario de una tabla intenta otorgar `SELECT` sobre ella a otro rol, y falla. ¿Quién puede otorgarlo?
A. Cualquier rol con `CREATE TABLE`.
B. Solo ACCOUNTADMIN.
C. El propietario de la base de datos.
D. El propietario del esquema o un rol con `MANAGE GRANTS`.

**46.** Una plataforma de IoT publica 200.000 eventos por segundo en Kafka, y los datos tienen que estar disponibles en segundos, sin archivos intermedios. ¿Qué opción corresponde?
A. El conector de Kafka en modo Snowpipe Streaming.
B. Snowpipe con auto-ingest.
C. `COPY INTO` cada 30 segundos.
D. Una tabla externa.

**47.** `WHERE TO_CHAR(fecha,'YYYY-MM') = '2026-10'` escanea casi todas las particiones de una tabla bien agrupada por `fecha`. ¿Qué reescritura recupera el pruning?
A. `WHERE YEAR(fecha) = 2026 AND MONTH(fecha) = 10`
B. `WHERE CAST(fecha AS VARCHAR) LIKE '2026-10%'`
C. `WHERE fecha >= '2026-10-01' AND fecha < '2026-11-01'`
D. Agregar `SAMPLE (10)`.

**48.** En una cuenta Enterprise: cuenta `DATA_RETENTION_TIME_IN_DAYS = 1` y `MIN_DATA_RETENTION_TIME_IN_DAYS = 14`; la base de datos `dw` tiene 30; la tabla `t1` tiene 7 explícitos y `t2` no tiene valor propio. ¿Cuál es la retención efectiva?
A. t1 = 7; t2 = 30
B. t1 = 14; t2 = 30
C. t1 = 14; t2 = 14
D. t1 = 7; t2 = 1

**49.** Un proveedor **Business Critical** no puede agregar a un share a un consumidor de edición Enterprise. ¿Cómo lo resuelve, si lo aprueba?
A. Bajando su cuenta a Enterprise.
B. Las cuentas Enterprise no pueden recibir shares.
C. Usando una reader account.
D. Agregando la cuenta con `SHARE_RESTRICTIONS = FALSE` (con el privilegio `OVERRIDE SHARE RESTRICTIONS`).

**50.** La columna `email` tiene el tag `pii` (que tiene asignada una masking policy) y, además, una masking policy asignada directamente. ¿Qué política se aplica?
A. La del tag.
B. Las dos, en cadena.
C. La asignada directamente a la columna.
D. Ninguna, por el conflicto.

---
---

# 🔑 CLAVE — PARTE 1

| # | Resp. | Dom. | Regla clave |
|---|---|---|---|
| 1 | B | D1 | Concurrencia → multi-cluster en auto-scale |
| 2 | A | D2 | `IS_ROLE_IN_SESSION` contempla la jerarquía y los roles secundarios |
| 3 | B, D | D3 | COPY = ABORT_STATEMENT; Snowpipe = SKIP_FILE |
| 4 | C | D4 | Volcado a disco remoto → escalar verticalmente |
| 5 | D | D1 | Private Link → Business Critical |
| 6 | A | D5 | Otras regiones o nubes → listing con auto-fulfillment |
| 7 | C | D1 | Entre warehouse y sesión gana el menor |
| 8 | A, E | D2 | Los resource monitors solo controlan warehouses; los budgets incluyen serverless |
| 9 | B, C | D4 | SOS: búsquedas puntuales y por subcadena |
| 10 | B | D1 | Transitorias: 1 día como máximo |
| 11 | D | D3 | `VALIDATION_MODE` no admite transformaciones |
| 12 | A | D1 | `AUTO_SUSPEND = 0` = nunca se suspende |
| 13 | C | D2 | El future grant de esquema gana en ese esquema |
| 14 | D | D4 | Las funciones evaluadas en cada ejecución impiden reutilizar la caché |
| 15 | A, D | D1 | La caché de resultados no usa warehouse; la caché local se pierde al suspender |
| 16 | B | D3 | Azure y GCP → notification integration |
| 17 | C | D5 | ✅ Los hijos se retienen el mismo tiempo que el contenedor |
| 18 | A | D1 | ✅ `GENERATION` va entre comillas |
| 19 | D | D2 | La lista de bloqueo gana |
| 20 | B | D4 | QUALIFY filtra por funciones de ventana |
| 21 | C, E | D1 | PUT desde CLI, SnowSQL o drivers, o la carga por la interfaz |
| 22 | A | D3 | Metadatos de carga: 64 días |
| 23 | C | D4 | Vistas materializadas sin JOIN → dynamic table |
| 24 | D | D1 | Snowpark es lazy: ejecutan las acciones |
| 25 | B | D2 | Filtrar sin ver → projection policy |
| 26 | A | D5 | Las reader accounts las paga el proveedor |
| 27 | B | D1 | 4 × (0,5 + 1,5 + 1) = 12 |
| 28 | C | D3 | Los tasks se crean suspendidos |
| 29 | A | D4 | `OUTER => TRUE` |
| 30 | D | D1 | 26 − 20 (el 10%) = 6 |
| 31 | B, D | D2 | SAML2 = login; SCIM = aprovisionamiento |
| 32 | B | D3 | El offset avanza solo con un DML confirmado |
| 33 | D | D4 | Bloqueos → rediseñar los DML |
| 34 | A, C | D1 | Analyst = datos estructurados; Search = texto |
| 35 | C | D2 | ACCOUNT_USAGE: 365 días |
| 36 | A | D3 | Trust policy con el ARN y el External ID |
| 37 | B | D4 | La caché local es de cada warehouse |
| 38 | C | D1 | Bajar la cardinalidad con una expresión |
| 39 | B, E | D5 | Los tasks clonados quedan suspendidos; no se hereda el historial de carga |
| 40 | A | D2 | Postura de seguridad → Trust Center |
| 41 | D | D1 | La tabla temporal "tapa" a la permanente |
| 42 | C | D3 | `SINGLE` + `MAX_FILE_SIZE` (16 MB por defecto) |
| 43 | A | D4 | `RANK` deja huecos |
| 44 | B | D1 | Streamlit usa owner's rights |
| 45 | D | D2 | Managed access → propietario del esquema o `MANAGE GRANTS` |
| 46 | A | D3 | Filas y segundos → Snowpipe Streaming |
| 47 | C | D4 | Rango sobre la columna sin transformar |
| 48 | B | D1 | Retención efectiva = máximo entre el valor y el piso |
| 49 | D | D5 | `SHARE_RESTRICTIONS = FALSE` |
| 50 | C | D2 | La política directa gana sobre la del tag |

### Puntaje por dominio (Parte 1)
| Dominio | Preguntas | Tus aciertos |
|---|---|---|
| D1 | 1, 5, 7, 10, 12, 15, 18, 21, 24, 27, 30, 34, 38, 41, 44, 48 (16) | __ / 16 |
| D2 | 2, 8, 13, 19, 25, 31, 35, 40, 45, 50 (10) | __ / 10 |
| D3 | 3, 11, 16, 22, 28, 32, 36, 42, 46 (9) | __ / 9 |
| D4 | 4, 9, 14, 20, 23, 29, 33, 37, 43, 47 (10) | __ / 10 |
| D5 | 6, 17, 26, 39, 49 (5) | __ / 5 |
| **Total** | **50** | __ / 50 |
# 🎯 SIMULACRO FINAL COF-C03 — PARTE 2 (P51–P100)
## SnowPro Core · 50 preguntas · Tiempo sugerido: 58 minutos · Aprobación de referencia: 38/50

> Elegí una opción, salvo que se indique "Seleccione N". En las de selección múltiple, la pregunta vale solo si todas las opciones elegidas son correctas.
> No mires la clave hasta terminar.

---

**51.** Un stored procedure de Snowpark Python entrena XGBoost en memoria, en un solo nodo, sobre 60 millones de filas, y falla por falta de memoria en un warehouse estándar LARGE. ¿Qué recomendación es la más adecuada?
A. Multi-cluster con `MAX_CLUSTER_COUNT = 3`.
B. Activar QAS.
C. Un warehouse Snowpark-optimized (por ejemplo, MEDIUM con `MEMORY_16X`).
D. Un warehouse Gen2 4XLARGE.

**52.** Un nuevo integrante del equipo de identidades tiene que **crear usuarios y roles**, sin poder otorgar privilegios sobre objetos ajenos ni ver la facturación. ¿Qué rol de sistema le corresponde?
A. USERADMIN
B. SECURITYADMIN
C. SYSADMIN
D. ACCOUNTADMIN

**53.** Un archivo JSON contiene un único array con 200.000 objetos, y al cargarlo se obtiene una sola fila (o un error de tamaño). ¿Qué opción hace que cada objeto sea una fila?
A. `STRIP_NULL_VALUES = TRUE`
B. `STRIP_OUTER_ARRAY = TRUE`
C. `LATERAL FLATTEN` dentro del COPY
D. `ALLOW_DUPLICATE = TRUE`

**54.** Un tablero regulatorio agrega `SUM(monto)` sobre **una sola tabla** que recibe inserts cada minuto, y **nunca** debe mostrar datos desactualizados. ¿Qué objeto corresponde?
A. Una dynamic table con `TARGET_LAG = '1 minute'`.
B. Una dynamic table con `TARGET_LAG = DOWNSTREAM`.
C. Una vista estándar con caché.
D. Una vista materializada, que combina el resultado precalculado con los cambios recientes y siempre devuelve datos actuales.

**55.** Un organismo exige que su entorno de Snowflake **no comparta ningún recurso** (incluidos los metadatos) con otras cuentas. ¿Qué edición corresponde?
A. Business Critical con PrivateLink.
B. Virtual Private Snowflake (VPS).
C. Enterprise con network policies.
D. Business Critical con Tri-Secret Secure.

**56.** `svc_dbt` usa key-pair, y hay que rotar la clave **sin interrumpir** los jobs. ¿Qué procedimiento corresponde?
A. `SET RSA_PUBLIC_KEY = '<nueva>'` y reiniciar todos los jobs a la vez.
B. Crear un usuario `svc_dbt2`.
C. `SET RSA_PUBLIC_KEY_2 = '<nueva>'`, migrar los clientes y después `UNSET RSA_PUBLIC_KEY`.
D. Usar una contraseña durante la transición.

**57.** Unos archivos Parquet tienen las mismas columnas que la tabla, pero en otro orden y con mayúsculas distintas. ¿Qué opción permite cargarlos sin un SELECT de transformación?
A. `MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE`
B. `PARSE_HEADER = TRUE`
C. `ERROR_ON_COLUMN_COUNT_MISMATCH = FALSE`
D. `ENFORCE_LENGTH = FALSE`

**58.** Una consulta sobre una tabla de 900.000 micro-particiones muestra `COMPILATION_TIME` = 48 s y `EXECUTION_TIME` = 3 s, sin cola. ¿Qué es correcto?
A. Escalar el warehouse a 2XLARGE reduce la compilación.
B. La compilación ocurre en la capa de servicios en la nube (análisis, optimización y metadatos), así que agrandar el warehouse prácticamente no la cambia.
C. Multi-cluster reparte la compilación entre los clusters.
D. Subir `AUTO_SUSPEND` reduce la compilación.

**59.** La tabla `pedidos` se eliminó 3 veces (v1, v2, v3) y hoy existe la v4. Hay que recuperar la **v2** sin perder la v4. ¿Qué secuencia corresponde?
A. `UNDROP TABLE pedidos VERSION 2;`
B. `UNDROP TABLE pedidos;` una sola vez.
C. Renombrar la v4, hacer `UNDROP` (vuelve la v3), renombrarla y hacer `UNDROP` otra vez (vuelve la v2).
D. Pedirle la v2 al soporte de Snowflake.

**60.** (Seleccione 3) ¿Qué **tres** objetos se crean **dentro de un esquema**?
A. Stage interno con nombre
B. Network policy
C. File format
D. Resource monitor
E. Secuencia

**61.** `TRANSACCIONES` tiene una aggregation policy con `MIN_GROUP_SIZE => 10`, y en un `GROUP BY ciudad` una ciudad tiene 4 filas. ¿Qué ocurre con esa ciudad?
A. La consulta falla.
B. Se muestra con su conteo real.
C. Se redondea a 10.
D. Sus filas se combinan en un grupo "resto" (con la clave en NULL).

**62.** (Seleccione 2) Un pipe con auto-ingest se creó hoy, y ya había archivos sin cargar de los últimos 5 días y de hace 2 meses. ¿Cuáles **dos** afirmaciones son correctas?
A. El pipe carga automáticamente todos los archivos que ya existían.
B. `ALTER PIPE ... REFRESH` pone en cola los archivos de los últimos 7 días.
C. `REFRESH` carga archivos sin límite de antigüedad.
D. Para los archivos de hace 2 meses conviene un `COPY INTO` manual.
E. Hay que recrear el pipe con `FORCE = TRUE`.

**63.** Una vista combina `ventas_2025` y `ventas_2026` con `UNION`, sin duplicados posibles entre ambas, y el Query Profile muestra un `Aggregate` costoso al final. ¿Qué lo resuelve?
A. Reemplazar `UNION` por `UNION ALL`.
B. Agregar `DISTINCT` en cada SELECT.
C. Agregar un `ORDER BY` antes del UNION.
D. Convertirla en vista segura.

**64.** (Seleccione 2) `ETL_WH` (MEDIUM) ejecuta 2 consultas largas y tiene 5 en cola cuando se cambia a XLARGE. ¿Cuáles **dos** afirmaciones son correctas?
A. Las consultas en ejecución se cancelan y se reinician.
B. Las consultas en ejecución terminan con los recursos que tenían al empezar.
C. Hay que suspender el warehouse antes de cambiar el tamaño.
D. Las consultas en cola y las nuevas usan el tamaño XLARGE.
E. Se factura retroactivamente la hora completa a tarifa XLARGE.

**65.** Tableau Server tiene que conectarse con la identidad de cada usuario, con tokens **emitidos por Snowflake** y sin un IdP externo. ¿Qué integración corresponde?
A. External OAuth
B. Snowflake OAuth (`TYPE = OAUTH`)
C. SCIM
D. Key-pair compartido

**66.** Se crea un stream sobre una tabla que ya tiene 10 millones de filas, y el pipeline tiene que procesar esas filas **y** después los cambios, con el mismo código. ¿Qué opción corresponde?
A. `APPEND_ONLY = TRUE`
B. `AT (OFFSET => -999999)`
C. `SHOW_INITIAL_ROWS = TRUE`
D. No se puede.

**67.** Las consultas filtran `WHERE payload:device_id::STRING = 'ABC'` sobre un VARIANT en una tabla enorme. ¿Qué sentencia corresponde?
A. `CLUSTER BY (payload)`
B. `CREATE INDEX ON logs(payload:device_id)`
C. `SET SEARCH_OPTIMIZATION = 'VARIANT'`
D. `ADD SEARCH OPTIMIZATION ON EQUALITY(payload:device_id)`

**68.** (Seleccione 2) Sobre las tablas Iceberg **gestionadas por Snowflake** en el bucket propio, ¿cuáles **dos** afirmaciones son correctas?
A. Requieren un `EXTERNAL_VOLUME`.
B. Los datos se guardan como Avro dentro de Snowflake.
C. Otros motores (por ejemplo, Spark) pueden leerlas, porque el formato es abierto.
D. No se pueden consultar con SQL estándar.
E. Solo admiten carga con Snowpipe Streaming.

**69.** Una consulta de hace 5 minutos no aparece en `ACCOUNT_USAGE.QUERY_HISTORY`. ¿Dónde se puede ver ya?
A. En `INFORMATION_SCHEMA.QUERY_HISTORY()` (o en Snowsight), que no tienen latencia.
B. En `ACCESS_HISTORY`.
C. En ningún lado hasta el día siguiente.
D. Con `ALTER ACCOUNT REFRESH`.

**70.** Un `COPY INTO t FROM (SELECT $1, UPPER($2) FROM @%t)` falla. ¿Por qué?
A. `UPPER` no está permitido en COPY.
B. Falta `VALIDATION_MODE`.
C. Los stages de tabla solo admiten JSON.
D. Los stages de tabla no admiten transformaciones en COPY.

**71.** Después de `SHOW WAREHOUSES`, ¿qué consulta filtra correctamente su resultado?
A. `SELECT name FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())) WHERE auto_suspend IS NULL;`
B. `SELECT "name" FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())) WHERE "auto_suspend" IS NULL;`
C. `SELECT * FROM SHOW WAREHOUSES;`
D. `SELECT * FROM INFORMATION_SCHEMA.SHOW_WAREHOUSES;`

**72.** Un warehouse multi-cluster de reportes batch acepta cola, pero se encienden clusters que trabajan muy poco tiempo. ¿Qué cambio reduce el consumo sin quitar el escalado?
A. `MIN_CLUSTER_COUNT = MAX_CLUSTER_COUNT`
B. `MAX_CONCURRENCY_LEVEL = 1`
C. `SCALING_POLICY = ECONOMY`
D. `SCALING_POLICY = STANDARD`

**73.** Un banco con Tri-Secret Secure revoca el acceso de Snowflake a su clave en KMS. ¿Qué ocurre?
A. Nada, porque Snowflake usa su propia clave.
B. Solo se bloquean las cargas.
C. Los datos pasan a Fail-safe.
D. Los datos quedan inaccesibles hasta que se restablezca el acceso a la clave.

**74.** (Seleccione 2) Para convertir un task cada 2 minutos en **serverless**, ¿cuáles **dos** afirmaciones son correctas?
A. Se omite `WAREHOUSE` en el `CREATE TASK`.
B. Hay que crear un warehouse de tipo SERVERLESS.
C. Los tasks serverless no consumen créditos.
D. Solo admiten CRON.
E. El rol propietario necesita `EXECUTE MANAGED TASK`.

**75.** `LAST_VALUE(estado) OVER (PARTITION BY cliente ORDER BY fecha)` devuelve el estado de la fila actual, no el último del cliente. ¿Qué lo corrige?
A. Usar `LAG`.
B. Quitar `PARTITION BY`.
C. Agregar `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
D. Agregar `IGNORE NULLS`.

**76.** Un warehouse SMALL (2 créditos/h) tiene `MIN_CLUSTER_COUNT = 3` y `MAX_CLUSTER_COUNT = 3`, y está activo 2 horas con poca carga. ¿Cuántos créditos consume?
A. 12
B. 4
C. 6
D. 24

**77.** La vista segura del share usa una tabla de **otra base de datos**, y el consumidor recibe un error. ¿Qué falta?
A. Agregar la segunda base de datos al share con `USAGE`.
B. `GRANT REFERENCE_USAGE ON DATABASE ref_db TO SHARE s;`
C. Convertir la vista en vista estándar.
D. Clonar la tabla en el consumidor.

**78.** Se creó una alerta con `SCHEDULE = '15 MINUTE'`, y `ALERT_HISTORY` no registra ninguna ejecución después de un día. ¿Cuál es la causa más probable?
A. Las alertas solo son serverless.
B. `SYSTEM$SEND_EMAIL` solo funciona dentro de tasks.
C. Las alertas se crean suspendidas: falta `ALTER ALERT ... RESUME` (y el privilegio `EXECUTE ALERT`).
D. `SCHEDULE` no admite minutos.

**79.** En la cadena `DT_BRONZE → DT_SILVER → DT_GOLD`, solo `DT_GOLD` necesita una frescura de 30 minutos. ¿Qué configuración corresponde?
A. 30 minutos en las tres.
B. `DOWNSTREAM` en bronze y silver, y 30 minutos en gold.
C. `DOWNSTREAM` en las tres.
D. `REFRESH_MODE = INCREMENTAL` solo en gold.

**80.** Un MERGE falla porque `stg_cliente` tiene dos filas para el mismo `cliente_id`. ¿Qué lo corrige?
A. Usar `MERGE ... FORCE`.
B. Agregar una clave primaria a `dim_cliente`.
C. Separar el UPDATE y el INSERT.
D. Deduplicar el origen, por ejemplo con `QUALIFY ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY updated_at DESC) = 1`.

**81.** (Seleccione 2) ¿Cuáles **dos** afirmaciones sobre las vistas seguras son correctas?
A. Cifran los datos con otra clave.
B. Ocultan la definición SQL a los roles que no son propietarios.
C. No se pueden incluir en un share.
D. Solo existen como vistas materializadas.
E. Pueden ser más lentas, porque evitan optimizaciones que podrían exponer datos.

**82.** El tag `cost_center = 'FIN'` está asignado al esquema, y la tabla `pagos` tiene asignado `cost_center = 'TES'`. ¿Qué valor tienen las tablas?
A. Las tablas sin tag propio heredan `FIN`, y `pagos` mantiene `TES`.
B. Todas valen `FIN`.
C. Ninguna, porque los tags no se heredan.
D. Todas valen `TES`.

**83.** El stage tiene `ventas_ar_001.csv.gz`, `ventas_cl_001.csv.gz` y `devoluciones_ar_001.csv.gz`. ¿Qué cláusula carga solo las ventas de Argentina?
A. `FILES = ('ventas_ar_*')`
B. `PATTERN = 'ventas_ar'`
C. `PATTERN = '.*ventas_ar_.*[.]csv[.]gz'`
D. `WHERE METADATA$FILENAME LIKE '%ventas_ar%'`

**84.** A cada operación hay que asignarle la **última cotización** con `ts_cot <= ts_op`. ¿Qué construcción corresponde?
A. `ASOF JOIN ... MATCH_CONDITION (o.ts_op >= c.ts_cot) ON o.instrumento = c.instrumento`
B. `CROSS JOIN` con `QUALIFY`.
C. `LEFT JOIN ON ts_op = ts_cot`.
D. `LATERAL FLATTEN`.

**85.** Una herramienta de ETL abre una sesión nueva en cada paso. El paso 1 crea una tabla `TEMPORARY` y el paso 2 no la encuentra. La tabla se puede reconstruir y no necesita Fail-safe. ¿Qué es lo mejor?
A. Una tabla permanente con retención 0.
B. Una vista materializada.
C. Subir la retención de la tabla temporal.
D. `CREATE TRANSIENT TABLE`.

**86.** (Seleccione 2) Un consumidor creó `prov_db` desde un share. ¿Qué **dos** acciones **puede** hacer?
A. `CREATE TABLE mi_db.t AS SELECT ... FROM prov_db.public.x JOIN mi_db.y ...`
B. `UPDATE prov_db.public.x SET ...`
C. `CREATE DATABASE copia CLONE prov_db;`
D. `GRANT IMPORTED PRIVILEGES ON DATABASE prov_db TO ROLE analistas;`
E. `SELECT ... FROM prov_db.public.x AT (OFFSET => -3600);`

**87.** Una cuenta **Enterprise** con un **replication group** no puede promover la secundaria para escribir en ella después de una caída. ¿Por qué?
A. Falta ejecutar `ALTER REPLICATION GROUP ... PRIMARY`.
B. Los replication groups son de solo lectura; para promover hace falta un failover group, que requiere Business Critical.
C. Hay que esperar el siguiente refresco.
D. Hace falta VPS.

**88.** Una UDF de Python tiene que llamar con `requests` a `api.cotizaciones.com`, usando un token. ¿Qué mecanismo corresponde?
A. Una external function con una API integration.
B. Una network policy.
C. Una external access integration (network rule de salida + secret), asignada a la UDF con `EXTERNAL_ACCESS_INTEGRATIONS`.
D. Una storage integration.

**89.** Antes de activar QAS, FinOps quiere la lista de las consultas que habrían sido elegibles y el tiempo que podrían ahorrar. ¿Qué vista corresponde?
A. `QUERY_ACCELERATION_HISTORY`
B. `QUERY_ACCELERATION_ELIGIBLE`
C. `SEARCH_OPTIMIZATION_HISTORY`
D. `WAREHOUSE_LOAD_HISTORY`

**90.** (Seleccione 3) El warehouse está suspendido, con `AUTO_RESUME = FALSE`. ¿Qué **tres** sentencias se ejecutan igual?
A. `SELECT COUNT(*) FROM ventas;`
B. `SELECT MAX(fecha_venta) FROM ventas;` (columna DATE)
C. `SELECT AVG(monto) FROM ventas;`
D. `SHOW TABLES LIKE 'VENTAS';`
E. `SELECT DISTINCT region FROM ventas;`

**91.** Un proveedor quiere: (1) ofrecer un dataset a cualquier cliente de Snowflake, (2) ofrecer otro solo a 5 socios y (3) publicar datasets solo dentro de su organización. ¿Qué combinación corresponde?
A. 1 = share directo, 2 = listing público, 3 = reader accounts
B. 1 = listing privado, 2 = listing público, 3 = share directo
C. 1 = reader account, 2 = clean room, 3 = replicación
D. 1 = listing público, 2 = listing privado, 3 = listing interno de la organización

**92.** Una empresa quiere migrar a Gen2 y empezar por la carga que **más se beneficia**. ¿Cuál conviene?
A. El warehouse de ETL con muchos MERGE, UPDATE y DELETE.
B. El warehouse que solo atiende consultas resueltas por la caché de resultados.
C. El warehouse Snowpark-optimized de ML.
D. El warehouse que más tiempo pasa suspendido.

**93.** `PARSE_JSON(payload_txt)` falla por unas pocas filas mal formadas, entre 50 millones. ¿Qué permite procesar todo y encontrar las filas malas?
A. `TO_VARIANT(payload_txt)`
B. `ALTER SESSION SET JSON_ERRORS = IGNORE`
C. `TRY_PARSE_JSON(payload_txt)`, que devuelve NULL en las filas inválidas.
D. Volver a cargar con `ON_ERROR = CONTINUE`.

**94.** Hay que asignarle a cada ticket **una** categoría entre `['Facturación','Técnico','Envío','Otro']`, en SQL y sin entrenar modelos. ¿Qué función corresponde?
A. `AI_SENTIMENT`
B. `AI_CLASSIFY(texto, ['Facturación','Técnico','Envío','Otro'])`
C. `AI_EXTRACT`
D. `AI_EMBED` + `ORDER BY` por similitud

**95.** Una empresa instala una Native App de fraude que tiene que analizar **sus** tablas. ¿Qué es correcto?
A. La app copia los datos a la cuenta del proveedor.
B. El proveedor paga todo el cómputo.
C. El consumidor puede ver todo el código de la app.
D. La app se ejecuta en la cuenta del consumidor, con su cómputo y con acceso que él aprueba, y el código del proveedor queda protegido.

**96.** Un auditor quiere saber qué **columnas de qué tablas base** se leyeron a través de la vista `v_salarios`. ¿Dónde lo busca?
A. `QUERY_HISTORY.QUERY_TEXT`
B. `OBJECT_DEPENDENCIES`
C. `ACCESS_HISTORY.BASE_OBJECTS_ACCESSED`
D. `ACCESS_HISTORY.DIRECT_OBJECTS_ACCESSED`

**97.** Un reporte necesita, en una sola consulta, **solo** los totales por región, por canal y el total general, sin la combinación región + canal. ¿Qué cláusula corresponde?
A. `GROUP BY GROUPING SETS ((region), (canal), ())`
B. `GROUP BY ROLLUP (region, canal)`
C. `GROUP BY CUBE (region, canal)`
D. `GROUP BY region, canal`

**98.** ¿Qué afirmación sobre el **cómputo** de las dynamic tables y de las vistas materializadas es correcta?
A. Las dos son serverless.
B. Las dos usan el warehouse de quien las consulta.
C. Las dynamic tables se refrescan con el warehouse que indica su definición; las vistas materializadas se mantienen con cómputo serverless.
D. Ninguna de las dos consume créditos.

**99.** `SELECT * FROM clientes WHERE id NOT IN (SELECT cliente_id FROM bajas);` devuelve 0 filas, y `bajas.cliente_id` tiene algunos NULL. ¿Qué lo corrige?
A. Agregar `DISTINCT` a la subconsulta.
B. Es un error de Snowflake.
C. `NOT IN` no admite subconsultas.
D. Usar `NOT EXISTS` (o filtrar los NULL de la subconsulta).

**100.** Una empresa con edición Standard necesita: (1) failover a otra región con promoción del secundario, (2) multi-cluster y (3) 30 días de Time Travel. ¿Cuál es la edición **mínima**?
A. Business Critical
B. Enterprise
C. Virtual Private Snowflake
D. Standard

---
---

# 🔑 CLAVE — PARTE 2

| # | Resp. | Dom. | Regla clave |
|---|---|---|---|
| 51 | C | D1 | ML con mucha memoria en un nodo → Snowpark-optimized |
| 52 | A | D2 | Crear usuarios y roles con mínimo privilegio → USERADMIN |
| 53 | B | D3 | `STRIP_OUTER_ARRAY` |
| 54 | D | D4 | Las vistas materializadas siempre devuelven datos actuales |
| 55 | B | D1 | Aislamiento total → VPS |
| 56 | C | D2 | Rotación con `RSA_PUBLIC_KEY_2` |
| 57 | A | D3 | `MATCH_BY_COLUMN_NAME` |
| 58 | B | D1 | La compilación ocurre en Cloud Services |
| 59 | C | D5 | ✅ Renombrar y repetir `UNDROP` |
| 60 | A, C, E | D1 | Stage, file format y secuencia son objetos de esquema |
| 61 | D | D2 | Los grupos chicos se combinan en un grupo "resto" |
| 62 | B, D | D3 | `REFRESH` = 7 días; para lo anterior, COPY manual |
| 63 | A | D4 | `UNION ALL` |
| 64 | B, D | D1 | El cambio de tamaño afecta solo a las consultas nuevas o en cola |
| 65 | B | D2 | Tokens emitidos por Snowflake → Snowflake OAuth |
| 66 | C | D3 | `SHOW_INITIAL_ROWS` |
| 67 | D | D4 | SOS `EQUALITY` sobre una ruta de VARIANT |
| 68 | A, C | D1 | Iceberg: external volume + formato abierto |
| 69 | A | D2 | INFORMATION_SCHEMA no tiene latencia |
| 70 | D | D3 | Los stages de tabla no admiten transformaciones |
| 71 | B | D4 | Las columnas de `SHOW` van en minúscula y entre comillas |
| 72 | C | D1 | ECONOMY ahorra créditos aceptando cola |
| 73 | D | D2 | Sin la clave del cliente, los datos quedan inaccesibles |
| 74 | A, E | D3 | Sin `WAREHOUSE` + `EXECUTE MANAGED TASK` |
| 75 | C | D4 | Marco completo para `LAST_VALUE` |
| 76 | A | D1 | Maximized: 2 × 3 × 2 = 12 |
| 77 | B | D5 | `REFERENCE_USAGE` |
| 78 | C | D2 | Las alertas se crean suspendidas |
| 79 | B | D3 | `DOWNSTREAM` en las intermedias |
| 80 | D | D4 | Deduplicar el origen del MERGE |
| 81 | B, E | D1 | Ocultan la definición y desactivan algunas optimizaciones |
| 82 | A | D2 | Herencia de tags: el más específico gana |
| 83 | C | D3 | `PATTERN` es una expresión regular |
| 84 | A | D4 | `ASOF JOIN` |
| 85 | D | D1 | Transitoria: persiste entre sesiones y no tiene Fail-safe |
| 86 | A, D | D5 | El consumidor puede leer, copiar a lo suyo y otorgar a sus roles |
| 87 | B | D2 | Failover → Business Critical |
| 88 | C | D3 | External access integration |
| 89 | B | D4 | `QUERY_ACCELERATION_ELIGIBLE` |
| 90 | A, B, D | D1 | COUNT, MIN/MAX y SHOW se resuelven con metadatos |
| 91 | D | D5 | Público / privado / interno |
| 92 | A | D1 | ✅ Gen2 mejora DML y scans |
| 93 | C | D4 | `TRY_PARSE_JSON` |
| 94 | B | D1 | `AI_CLASSIFY` |
| 95 | D | D5 | Native App: en la cuenta del consumidor, código protegido |
| 96 | C | D2 | `BASE_OBJECTS_ACCESSED` |
| 97 | A | D4 | `GROUPING SETS` |
| 98 | C | D1 | Dynamic table = warehouse; vista materializada = serverless |
| 99 | D | D4 | `NOT IN` con NULL no devuelve filas → `NOT EXISTS` |
| 100 | A | D1 | Failover → Business Critical |

### Puntaje por dominio (Parte 2)
| Dominio | Preguntas | Tus aciertos |
|---|---|---|
| D1 | 51, 55, 58, 60, 64, 68, 72, 76, 81, 85, 90, 92, 94, 98, 100 (15) | __ / 15 |
| D2 | 52, 56, 61, 65, 69, 73, 78, 82, 87, 96 (10) | __ / 10 |
| D3 | 53, 57, 62, 66, 70, 74, 79, 83, 88 (9) | __ / 9 |
| D4 | 54, 63, 67, 71, 75, 80, 84, 89, 93, 97, 99 (11) | __ / 11 |
| D5 | 59, 77, 86, 91, 95 (5) | __ / 5 |
| **Total** | **50** | __ / 50 |

---

# 📊 RESULTADO FINAL (Parte 1 + Parte 2)

| Dominio | Peso | Preguntas | Aciertos | % |
|---|---|---|---|---|
| D1 Arquitectura | 31% | 31 | __ | __ |
| D2 Gobernanza | 20% | 20 | __ | __ |
| D3 Carga y conectividad | 18% | 18 | __ | __ |
| D4 Rendimiento | 21% | 21 | __ | __ |
| D5 Colaboración | 10% | 10 | __ | __ |
| **Total** | 100% | **100** | __ | __ |

**Diagnóstico de referencia:**
- **≥ 85%:** listo para rendir.
- **75–84%:** cerca: repasa las trampas de tus errores.
- **< 75%:** refuerza los dominios por debajo del 70%, empezando por D1 y los warehouses.