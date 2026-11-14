# Módulo 4 — Banco de preguntas ultra-difíciles (Tanda 1: P1–P20)
## Snowflake SnowPro Core COF-C03 · Dominio 4: Rendimiento, consultas y transformación (21%)
### Foco: 4.1 Evaluar el rendimiento + 4.2 Optimizar

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 1** (4.1 Colas) [Selección única]
Todos los lunes a las 8:00, las primeras consultas del día en `REP_WH` (con `AUTO_SUSPEND = 300`, suspendido desde el viernes) tardan entre 10 y 20 segundos más de lo normal. `QUERY_HISTORY` muestra `QUEUED_PROVISIONING_TIME` alto y `QUEUED_OVERLOAD_TIME = 0`. Durante el resto del día no hay colas.
¿Qué indica?
A. Falta concurrencia: conviene configurar multi-cluster de 1 a 5.
B. Las consultas esperaron a que el warehouse **se aprovisionara al reanudarse**; no es un problema de concurrencia. Si esa espera importa, se puede reanudar el warehouse antes (por ejemplo, con un task a las 7:55).
C. Las consultas son complejas: conviene escalar verticalmente.
D. Hay bloqueos por DML concurrente.

---

**Pregunta 2** (4.1 Bloqueos) [Selección única]
Diez procesos ejecutan, en paralelo, `UPDATE` sobre la **misma tabla** `SALDOS` en `ETL_WH` (XLARGE, multi-cluster de 1 a 4). Muchos tardan minutos. `QUERY_HISTORY` muestra `TRANSACTION_BLOCKED_TIME` alto, poco tiempo de ejecución y ninguna cola por concurrencia.
¿Qué acción ataca la causa?
A. Escalar a 4XLARGE.
B. Subir `MAX_CLUSTER_COUNT` a 10.
C. Activar QAS.
D. Rediseñar el proceso para evitar DML concurrentes sobre la misma tabla, por ejemplo consolidando los cambios en un único `MERGE` o serializando las actualizaciones. La espera se debe a **bloqueos de transacciones**, no a falta de cómputo.

---

**Pregunta 3** (4.1 Volcado a disco) [Seleccione 2 de 5]
El Query Profile de una consulta con varios JOIN y un `ORDER BY` muestra "Bytes spilled to local storage: 180 GB" y "Bytes spilled to remote storage: 60 GB". El pruning es bueno y no hay cola.
¿Cuáles **dos** acciones son razonables?
A. **Escalar verticalmente** el warehouse, para tener más memoria y más disco local por consulta.
B. Activar multi-cluster, para que la consulta se reparta entre clusters.
C. Agregar Search Optimization a las tablas.
D. **Reducir el volumen intermedio** (filtrar antes, proyectar solo las columnas necesarias, revisar joins que multiplican filas) para que los datos entren en memoria.
E. Bajar `AUTO_SUSPEND` para limpiar el disco local.

---

**Pregunta 4** (4.1 Join explosivo) [Selección única]
`PEDIDOS` (8 millones de filas) se une con `ENVIOS` (9 millones de filas) por `cliente_id`. El operador Join del Query Profile produce **2.100 millones de filas**, y la consulta tarda 50 minutos. Cada cliente tiene muchos pedidos y muchos envíos.
¿Cuál es el diagnóstico y la corrección?
A. Falta caché: hay que ejecutarla dos veces.
B. Falta clustering en `cliente_id`.
C. Es un **join explosivo** (muchos a muchos): la clave de unión no identifica la relación correcta. Hay que unir por la clave adecuada (por ejemplo, `pedido_id`) o agregar alguno de los lados antes del join.
D. El warehouse es chico: hay que escalar a 4XLARGE.

---

**Pregunta 5** (4.1 Pruning) [Selección única]
La tabla `EVENTOS` (60 TB) está bien agrupada por `fecha` (`average_depth` ≈ 1,5). Esta consulta escanea casi todas las particiones:
```sql
SELECT COUNT(*) FROM eventos WHERE TO_CHAR(fecha, 'YYYY-MM') = '2026-10';
```
¿Qué reescritura recupera el pruning?
A. `WHERE fecha >= '2026-10-01' AND fecha < '2026-11-01'`
B. `WHERE YEAR(fecha) = 2026 AND MONTH(fecha) = 10`
C. `WHERE CAST(fecha AS VARCHAR) LIKE '2026-10%'`
D. Agregar `SAMPLE (10)`.

---

**Pregunta 6** (4.1 Operadores) [Selección única]
En el Query Profile aparece un operador `CartesianJoin` que produce 400 millones de filas a partir de dos entradas de 20.000 filas cada una.
¿Qué significa?
A. Es la forma normal en que Snowflake ejecuta los LEFT JOIN.
B. Se aplicó un JoinFilter que optimizó el join.
C. Se usó la caché de resultados.
D. Falta (o es insuficiente) la **condición de join**, así que se genera un producto cartesiano: cada fila de un lado se combina con todas las del otro.

---

**Pregunta 7** (4.1 Métricas del Query Profile) [Seleccione 2 de 5]
Un ingeniero quiere saber, para una consulta concreta, (1) si el **pruning** funcionó y (2) cuánto se aprovechó la **caché del warehouse**.
¿Qué **dos** métricas del panel Statistics del Query Profile debe mirar?
A. `Bytes sent over the network`
B. `Partitions scanned` frente a `Partitions total`
C. `Compilation time`
D. `Bytes written to result`
E. `Percentage scanned from cache`

---

**Pregunta 8** (4.1 Análisis de operadores con SQL) [Selección única]
Un equipo de plataforma quiere detectar **automáticamente**, sin abrir Snowsight, las consultas de un job cuyo operador Join produjo muchas más filas que sus entradas.
¿Qué función usa para obtener las estadísticas por operador de una consulta?
A. `SYSTEM$EXPLAIN_PLAN_JSON('<query_id>')`
B. `SELECT * FROM TABLE(GET_QUERY_OPERATOR_STATS('<query_id>'));`
C. `SELECT * FROM TABLE(RESULT_SCAN('<query_id>'));`
D. `SYSTEM$CLUSTERING_INFORMATION('<query_id>')`

---

**Pregunta 9** (4.1 Fuentes de historial) [Selección única]
Un analista necesita ver **ahora mismo** las consultas que ejecutó en `ADHOC_WH` durante la última hora, incluidas las de hace 2 minutos.
¿Qué fuente corresponde?
A. `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY`
B. `SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY`
C. `TABLE(INFORMATION_SCHEMA.QUERY_HISTORY_BY_WAREHOUSE(WAREHOUSE_NAME => 'ADHOC_WH'))`, que no tiene latencia (cubre los últimos 7 días).
D. `ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY`

---

**Pregunta 10** (4.1 Gestión de cargas) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre las buenas prácticas de **gestión de cargas de trabajo** son correctas?
A. Conviene **agrupar cargas parecidas** (por ejemplo, todos los tableros de BI) en un mismo warehouse, para aprovechar su caché local y dimensionarlo de forma coherente.
B. Conviene juntar ETL pesado y BI interactivo en el mismo warehouse para maximizar su uso.
C. Conviene **separar** las cargas con perfiles muy distintos (ETL, BI, ciencia de datos) en warehouses diferentes, para que no compitan entre sí.
D. Un único warehouse 6XLARGE para toda la empresa es lo más eficiente.
E. `QUERY_TAG` impide que las cargas compitan por recursos.

---

**Pregunta 11** (4.2 Elegibilidad de QAS) [Selección única]
Antes de activar QAS en `ADHOC_WH`, FinOps quiere una lista de las consultas de los últimos días que **habrían sido elegibles**, ordenadas por el tiempo que podrían ahorrar.
¿Qué fuente usa?
A. `ACCOUNT_USAGE.QUERY_ACCELERATION_HISTORY`
B. `ACCOUNT_USAGE.SEARCH_OPTIMIZATION_HISTORY`
C. `SYSTEM$CLUSTERING_DEPTH`
D. `ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE` (columna `ELIGIBLE_QUERY_ACCELERATION_TIME`). Para una consulta puntual también existe `SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>')`.

---

**Pregunta 12** (4.2 Factor de escala de QAS) [Selección única]
Un administrador configura `ALTER WAREHOUSE adhoc_wh SET ENABLE_QUERY_ACCELERATION = TRUE QUERY_ACCELERATION_MAX_SCALE_FACTOR = 4;` en un warehouse MEDIUM.
¿Qué significa el valor 4?
A. Que QAS puede usar como máximo cómputo serverless adicional equivalente a **4 veces** el tamaño del warehouse para acelerar una consulta. Con `0` no hay límite.
B. Que el warehouse escala automáticamente a 4XLARGE.
C. Que se aceleran como máximo 4 consultas al mismo tiempo.
D. Que se agregan 4 clusters, como en multi-cluster.

---

**Pregunta 13** (4.2 Límites de QAS) [Selección única]
Con QAS activado, una consulta que une dos tablas grandes y ordena el resultado (dominada por el Join y el Sort, con un scan moderado y sin filtros selectivos) no muestra ninguna aceleración.
¿Por qué?
A. QAS solo funciona en warehouses Snowpark-optimized.
B. QAS requiere `MAX_SCALE_FACTOR = 0`.
C. QAS acelera sobre todo el trabajo de **scans grandes con filtros o agregaciones** que se pueden repartir. Una consulta dominada por joins y ordenamientos sin ese perfil puede no ser elegible.
D. QAS solo acelera las consultas en cola.

---

**Pregunta 14** (4.2 Predicados que acelera SOS) [Seleccione 2 de 5]
La tabla `TICKETS` (12.000 millones de filas) tiene Search Optimization con `EQUALITY` y `SUBSTRING` en las columnas usadas.
¿Cuáles **dos** consultas se benefician más?
A. `SELECT * FROM tickets WHERE fecha BETWEEN '2026-01-01' AND '2026-06-30';` (devuelve el 50% de la tabla)
B. `SELECT * FROM tickets WHERE ticket_id = 'TK-99812734';`
C. `SELECT estado, COUNT(*) FROM tickets GROUP BY estado;`
D. `SELECT * FROM tickets WHERE descripcion ILIKE '%reembolso duplicado%';`
E. `SELECT * FROM tickets ORDER BY fecha DESC LIMIT 100;`

---

**Pregunta 15** (4.2 SOS sobre VARIANT) [Selección única]
La columna `payload` (VARIANT) de `LOGS` contiene `device_id`. Las consultas frecuentes son `WHERE payload:device_id::STRING = 'ABC-123'`.
¿Qué sentencia habilita la optimización para ese patrón?
A. `ALTER TABLE logs CLUSTER BY (payload);`
B. `ALTER TABLE logs ADD SEARCH OPTIMIZATION ON EQUALITY(payload:device_id);`
C. `CREATE INDEX ON logs(payload:device_id);`
D. `ALTER TABLE logs SET SEARCH_OPTIMIZATION = 'VARIANT';`

---

**Pregunta 16** (4.2 Clustering + SOS) [Selección única]
`TRANSACCIONES` (40 TB) recibe dos tipos de consulta frecuentes: (1) totales por **rango de fechas** de varios meses y (2) búsqueda de **todas las transacciones de una tarjeta** (`card_id`, de altísima cardinalidad, unas 30 filas por tarjeta).
¿Qué combinación optimiza las dos sin perjudicar ninguna?
A. `CLUSTER BY (card_id)`, que también sirve para los rangos de fecha.
B. Dos vistas materializadas, una por patrón.
C. `CLUSTER BY (fecha)` para los rangos, y **Search Optimization** con `EQUALITY(card_id)` para las búsquedas por tarjeta.
D. `CLUSTER BY (fecha, card_id)`.

---

**Pregunta 17** (4.2 Reescritura con vistas materializadas) [Selección única]
Existe `mv_ventas_dia` (`SELECT fecha, region, SUM(monto) FROM ventas GROUP BY fecha, region`). Un tablero ejecuta `SELECT region, SUM(monto) FROM ventas WHERE fecha >= '2026-10-01' GROUP BY region;` **sobre la tabla base**, y el Query Profile muestra que se leyó `mv_ventas_dia`.
¿Qué ocurrió?
A. El optimizador **reescribió** la consulta para usar la vista materializada, porque puede responderla de forma más eficiente, aunque la consulta no la nombre.
B. Es un error: el optimizador nunca cambia la tabla de una consulta.
C. Se usó la caché de resultados de la vista materializada.
D. La vista materializada reemplazó a la tabla base de forma permanente.

---

**Pregunta 18** (4.2 Costo de las vistas materializadas) [Selección única]
Un equipo crea una vista materializada sobre `CLICKS`, que recibe miles de inserts **por minuto**, para un tablero que se consulta **dos veces por día**. A fin de mes, `MATERIALIZED_VIEW_REFRESH_HISTORY` muestra un costo alto.
¿Qué recomendación es la más razonable?
A. Escalar el warehouse del tablero.
B. Agregar Search Optimization a la vista materializada.
C. Bajar `AUTO_SUSPEND` del warehouse que refresca la vista.
D. Reevaluar la vista: con DML tan frecuente y consultas tan poco frecuentes, el mantenimiento serverless continuo cuesta más de lo que ahorra. Conviene una dynamic table con un `TARGET_LAG` amplio, una tabla que se recalcule con un task, o simplemente consultar la tabla base.

---

**Pregunta 19** (4.2 Elegir la técnica) [Selección única]
Tres necesidades:
1. Un tablero repite **exactamente la misma consulta** cada 5 minutos sobre una tabla que cambia una vez al día.
2. Varias consultas distintas agregan sobre **una sola tabla** grande, y el resultado tiene que estar **siempre al día**.
3. Un resultado que **une 4 tablas** tiene que estar disponible con un desfase de hasta 30 minutos.

¿Qué combinación es la correcta?
A. 1 = vista materializada, 2 = dynamic table, 3 = caché de resultados
B. 1 = **caché de resultados** (sin costo adicional), 2 = **vista materializada**, 3 = **dynamic table** con `TARGET_LAG = '30 minutes'`
C. 1 = dynamic table, 2 = caché de resultados, 3 = vista materializada
D. 1 = SOS, 2 = QAS, 3 = clustering

---

**Pregunta 20** (4.2 Estimar costos antes de activar) [Selección única]
Antes de activar Search Optimization en una tabla de 80 TB, el CFO pide una **estimación** del costo de construcción y del mantenimiento continuo.
¿Qué debe ejecutar el equipo?
A. `SELECT SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS('dw.public.tickets', 'EQUALITY(ticket_id)');`
B. `SELECT SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>');`
C. `DESCRIBE SEARCH OPTIMIZATION ON dw.public.tickets;`
D. `SELECT * FROM ACCOUNT_USAGE.SEARCH_OPTIMIZATION_HISTORY;`, que ya muestra la estimación antes de activar.

---
---

# 🔑 Clave de respuestas — Tanda 1 (Módulo 4)

| # | Resp. | Explicación |
|---|---|---|
| 1 | **B** | `QUEUED_PROVISIONING_TIME` es la espera mientras el warehouse se reanuda o cambia de tamaño. `QUEUED_OVERLOAD_TIME` es la espera por concurrencia, y acá es 0. |
| 2 | **D** | `TRANSACTION_BLOCKED_TIME` alto indica **bloqueos** entre DML sobre la misma tabla. Ni un warehouse más grande ni multi-cluster lo resuelven. |
| 3 | **A, D** | El volcado a disco se ataca con **más memoria** (escalar verticalmente) o con **menos volumen intermedio**. Multi-cluster no reparte una consulta. |
| 4 | **C** | Que salgan muchas más filas de las que entran indica un **join explosivo** (muchos a muchos): hay que corregir la clave o agregar antes de unir. |
| 5 | **A** | Una función sobre la columna filtrada impide el pruning. Un rango sobre la columna sin transformar lo recupera. B también aplica funciones sobre la columna. |
| 6 | **D** | `CartesianJoin` indica que falta o es incompleta la condición de join. |
| 7 | **B, E** | El pruning se ve en *Partitions scanned* frente a *Partitions total*, y la caché local en *Percentage scanned from cache*. |
| 8 | **B** | `GET_QUERY_OPERATOR_STATS` devuelve, en SQL, las estadísticas de cada operador del perfil de una consulta. |
| 9 | **C** | Las funciones de INFORMATION_SCHEMA no tienen latencia (cubren 7 días). ACCOUNT_USAGE tiene hasta unos 45 minutos de latencia. |
| 10 | **A, C** | Agrupar cargas **parecidas** y **separar** las que tienen perfiles distintos. `QUERY_TAG` solo etiqueta consultas, no aísla recursos. |
| 11 | **D** | `QUERY_ACCELERATION_ELIGIBLE` lista las consultas elegibles y el tiempo que podrían ahorrar. `QUERY_ACCELERATION_HISTORY` muestra el uso cuando QAS ya está activo. |
| 12 | **A** | El factor de escala es el **máximo de cómputo extra** respecto del tamaño del warehouse; `0` significa sin límite. No cambia el tamaño ni agrega clusters. |
| 13 | **C** | QAS reparte el trabajo de **scans grandes con filtros o agregaciones**. Una consulta dominada por joins y sorts puede no ser elegible. |
| 14 | **B, D** | SOS acelera búsquedas **puntuales** (`EQUALITY`) y por **subcadena** (`SUBSTRING`). Los rangos amplios se resuelven con clustering, y las agregaciones con vistas materializadas. |
| 15 | **B** | SOS admite `EQUALITY` sobre rutas de un VARIANT. En Snowflake no existe `CREATE INDEX` para tablas estándar. |
| 16 | **C** | **Clustering para rangos + SOS para búsquedas puntuales** se combinan sin conflicto. Una clave que empieza por `card_id` arruinaría el pruning por fecha. |
| 17 | **A** | El optimizador puede **reescribir automáticamente** las consultas sobre la tabla base para usar una vista materializada compatible. |
| 18 | **D** | El mantenimiento de una vista materializada es continuo y serverless. Con mucho DML y pocas consultas, no conviene. |
| 19 | **B** | La misma consulta exacta → **caché de resultados**. Una sola tabla, siempre al día → **vista materializada**. Varias tablas con un desfase tolerable → **dynamic table**. |
| 20 | **A** | `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS` estima el costo de construcción y mantenimiento antes de activar SOS. |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×4 · D ×4
# Módulo 4 — Banco de preguntas ultra-difíciles (Tanda 2: P21–P40)
## Snowflake SnowPro Core COF-C03 · Dominio 4: Rendimiento, consultas y transformación (21%)
### Foco: 4.3 Cachés + 4.4 Datos semiestructurados y no estructurados

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 21** (4.3 Caché de resultados) [Selección única]
Un tablero ejecuta cada 5 minutos:
```sql
SELECT region, SUM(monto) AS total, CURRENT_TIMESTAMP() AS generado_en
FROM ventas GROUP BY region;
```
La tabla `ventas` cambia una vez por día, pero **todas** las ejecuciones consumen warehouse.
¿Por qué?
A. La caché de resultados solo dura 5 minutos.
B. El tablero usa un rol distinto en cada ejecución.
C. `CURRENT_TIMESTAMP()` es una función que se evalúa en cada ejecución: la consulta no puede reutilizar la caché de resultados. Si se quita (o se agrega la marca de tiempo en el tablero), se puede reutilizar.
D. Las agregaciones nunca usan la caché de resultados.

---

**Pregunta 22** (4.3 Medir el rendimiento "en frío") [Seleccione 2 de 5]
Un ingeniero quiere comparar el rendimiento real de una consulta en MEDIUM y en LARGE, **sin que ninguna caché** distorsione la medición.
¿Cuáles **dos** acciones son necesarias?
A. `ALTER SESSION SET USE_CACHED_RESULT = FALSE;` para evitar la caché de resultados.
B. Cambiar de rol entre ejecuciones.
C. `ALTER WAREHOUSE ... SET AUTO_SUSPEND = 0;`
D. **Suspender y reanudar** el warehouse (o usar uno recién reanudado) antes de cada prueba, para vaciar la caché local, que no se controla con `USE_CACHED_RESULT`.
E. Ejecutar `ALTER ACCOUNT CLEAR CACHE;`.

---

**Pregunta 23** (4.3 RESULT_SCAN) [Selección única]
Un administrador ejecuta `SHOW WAREHOUSES;` y quiere quedarse solo con los warehouses que **no tienen** `auto_suspend` configurado.
¿Qué consulta funciona?
A. `SELECT name FROM SHOW WAREHOUSES WHERE auto_suspend IS NULL;`
B. `SELECT "name" FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())) WHERE "auto_suspend" IS NULL;`
C. `SELECT NAME FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())) WHERE AUTO_SUSPEND IS NULL;`
D. `SELECT * FROM INFORMATION_SCHEMA.SHOW_WAREHOUSES WHERE auto_suspend = 0;`

---

**Pregunta 24** (4.3 Caché de metadatos) [Selección única]
El warehouse de la sesión está **suspendido** y tiene `AUTO_RESUME = FALSE`.
¿Cuál de estas consultas puede responderse **sin** warehouse?
A. `SELECT COUNT(*) FROM ventas WHERE region = 'AR';`
B. `SELECT AVG(monto) FROM ventas;`
C. `SELECT COUNT(DISTINCT cliente_id) FROM ventas;`
D. `SELECT COUNT(*), MIN(id_venta), MAX(fecha_venta) FROM ventas;` (sin `WHERE`, sobre columnas numéricas y de fecha)

---

**Pregunta 25** (4.3 Duración de la caché de resultados) [Selección única]
Un resultado se generó el día 1 a las 9:00 y se reutiliza **todos los días** a las 9:00 sin cambios en los datos.
¿Hasta cuándo puede seguir reutilizándose?
A. Cada reutilización renueva la vigencia por 24 horas, pero hay un límite máximo de **31 días** desde la ejecución original. Después, la consulta se vuelve a ejecutar.
B. Indefinidamente, mientras los datos no cambien.
C. Solo 24 horas desde la primera ejecución.
D. 7 días.

---

**Pregunta 26** (4.3 Caché del warehouse) [Seleccione 2 de 5]
Ana ejecuta una consulta pesada en `WH_A`. Inmediatamente después, Beto ejecuta **otra** consulta (no idéntica) sobre las mismas tablas en `WH_B`.
¿Cuáles **dos** afirmaciones son correctas?
A. La consulta de Beto aprovecha la caché local de `WH_A`, porque las cachés de los warehouses se comparten.
B. La consulta de Beto **no** aprovecha la caché local de `WH_A`: cada warehouse tiene su propia caché.
C. La consulta de Beto sale de la caché de resultados.
D. Si `WH_A` se suspende, su caché local se transfiere al almacenamiento remoto y queda disponible para otros warehouses.
E. Si Beto ejecutara su consulta en `WH_A` (que sigue encendido), podría leer de la caché local los datos que ya leyó Ana.

---

**Pregunta 27** (4.4 VARIANT: mayúsculas y minúsculas) [Selección única]
La columna `raw` (VARIANT) contiene `{"Cliente": {"Nombre": "Ana"}}`. Un analista ejecuta:
```sql
SELECT raw:cliente.nombre::STRING AS nombre FROM eventos;
```
y obtiene NULL.
¿Por qué?
A. Hay que usar `::VARCHAR` en lugar de `::STRING`.
B. La notación con punto no funciona con objetos anidados.
C. En un VARIANT, los nombres de las **claves distinguen mayúsculas y minúsculas**: hay que escribir `raw:Cliente.Nombre` (o `raw['Cliente']['Nombre']`).
D. Hay que hacer FLATTEN primero.

---

**Pregunta 28** (4.4 Cast de VARIANT) [Selección única]
`SELECT raw:pais FROM eventos;` devuelve `"AR"` (con comillas) y `WHERE raw:pais = 'AR'` no da los resultados esperados en una herramienta de BI.
¿Cuál es la práctica correcta?
A. Hacer el cast explícito: `raw:pais::STRING`, en la proyección y en el filtro (`WHERE raw:pais::STRING = 'AR'`), para obtener texto SQL sin comillas.
B. Usar `REPLACE(raw:pais, '"', '')`.
C. Guardar los JSON como VARCHAR en lugar de VARIANT.
D. Usar `PARSE_JSON(raw:pais)`.

---

**Pregunta 29** (4.4 null de JSON frente a NULL de SQL) [Seleccione 2 de 5]
La columna `raw` (VARIANT) contiene, en distintas filas, `{"email": null}` y `{}` (sin la clave).
¿Cuáles **dos** afirmaciones son correctas?
A. En los dos casos, `raw:email IS NULL` es TRUE.
B. `{"email": null}` y `{}` son idénticos para Snowflake.
C. En `{"email": null}`, `raw:email` devuelve un **null de JSON** (un VARIANT), y `raw:email IS NULL` es **FALSE**.
D. `IS_NULL_VALUE()` no existe en Snowflake.
E. `IS_NULL_VALUE(raw:email)` es TRUE para `{"email": null}`. En `{}` (sin la clave), `raw:email` devuelve un **NULL de SQL**.

---

**Pregunta 30** (4.4 FLATTEN sobre objetos) [Selección única]
La columna `attrs` contiene `{"color": "rojo", "talle": "M", "material": "algodon"}` y hay que convertir **cada atributo en una fila**, con el nombre del atributo y su valor.
¿Qué consulta es correcta?
A. `SELECT f.index, f.value FROM productos, LATERAL FLATTEN(INPUT => attrs) f;`
B. `SELECT attrs:key, attrs:value FROM productos;`
C. `SELECT f.path FROM productos, LATERAL FLATTEN(INPUT => attrs, MODE => 'ARRAY') f;`
D. `SELECT f.key AS atributo, f.value::STRING AS valor FROM productos, LATERAL FLATTEN(INPUT => attrs) f;`

---

**Pregunta 31** (4.4 FLATTEN OUTER) [Selección única]
`PEDIDOS` tiene 1.000 filas, de las cuales 100 tienen `data:items` vacío (`[]`). Esta consulta devuelve filas solo de 900 pedidos:
```sql
SELECT p.id, i.value:sku::STRING
FROM pedidos p, LATERAL FLATTEN(INPUT => p.data:items) i;
```
El reporte tiene que mostrar **los 1.000 pedidos**, con `sku` nulo para los que no tienen items.
¿Qué cambio corresponde?
A. `RECURSIVE => TRUE`
B. `OUTER => TRUE`
C. `MODE => 'BOTH'`
D. Reemplazar `LATERAL` por `LEFT JOIN` sin cambiar nada más.

---

**Pregunta 32** (4.4 FLATTEN anidado) [Selección única]
`data` contiene: `{"id": 1, "items": [{"sku": "A", "tags": ["promo","nuevo"]}, {"sku": "B", "tags": ["outlet"]}]}`
Hay que obtener una fila por **combinación de sku y tag** (A-promo, A-nuevo, B-outlet).
¿Qué consulta lo logra?
A. `SELECT i.value:sku, i.value:tags FROM pedidos, LATERAL FLATTEN(INPUT => data:items) i;`
B. `SELECT data:items:sku, data:items:tags FROM pedidos;`
C.
```sql
SELECT i.value:sku::STRING AS sku, t.value::STRING AS tag
FROM pedidos,
LATERAL FLATTEN(INPUT => data:items) i,
LATERAL FLATTEN(INPUT => i.value:tags) t;
```
D. `SELECT f.value FROM pedidos, LATERAL FLATTEN(INPUT => data, RECURSIVE => FALSE) f;`

---

**Pregunta 33** (4.4 FLATTEN RECURSIVE) [Selección única]
Un equipo de gobierno quiere **inventariar todas las rutas** (todas las claves, en cualquier nivel de anidamiento) que existen en un JSON muy anidado de estructura desconocida.
¿Qué consulta es la más adecuada?
A. `SELECT DISTINCT f.path FROM eventos, LATERAL FLATTEN(INPUT => raw, RECURSIVE => TRUE) f;`
B. `SELECT DISTINCT f.key FROM eventos, LATERAL FLATTEN(INPUT => raw) f;`, que ya recorre todos los niveles.
C. `SELECT OBJECT_KEYS(raw) FROM eventos;`, que devuelve las claves de todos los niveles.
D. `SELECT TYPEOF(raw) FROM eventos;`

---

**Pregunta 34** (4.4 JSON inválido) [Selección única]
La columna `payload_txt` (VARCHAR) tiene 50 millones de filas de JSON en texto, y unas pocas están mal formadas. `SELECT PARSE_JSON(payload_txt) FROM logs_raw;` falla por completo.
¿Qué opción permite procesar todo y detectar las filas malas?
A. `SELECT TO_VARIANT(payload_txt)`, que interpreta el texto como JSON.
B. `ALTER SESSION SET JSON_ERRORS = IGNORE;`
C. Cargar la tabla otra vez con `ON_ERROR = CONTINUE`.
D. `SELECT TRY_PARSE_JSON(payload_txt) AS v FROM logs_raw;`, que devuelve NULL en las filas inválidas. Se pueden listar con `WHERE TRY_PARSE_JSON(payload_txt) IS NULL AND payload_txt IS NOT NULL`.

---

**Pregunta 35** (4.4 OBJECT_CONSTRUCT) [Selección única]
Se descarga una tabla a JSON con `COPY INTO @st/out/ FROM (SELECT OBJECT_CONSTRUCT(*) FROM clientes) FILE_FORMAT = (TYPE = JSON);`. El sistema que recibe los archivos se queja de que **faltan claves** en algunos registros: las de las columnas que tenían NULL.
¿Qué explica el comportamiento y cómo se corrige?
A. Es un error del COPY de descarga.
B. `OBJECT_CONSTRUCT` **omite** los pares clave-valor cuyo valor es NULL de SQL. Para conservarlos, se usa `OBJECT_CONSTRUCT_KEEP_NULL(*)`.
C. Hay que usar `STRIP_NULL_VALUES = FALSE` en el file format.
D. Hay que convertir cada columna a VARCHAR antes.

---

**Pregunta 36** (4.4 Arrays y listas) [Seleccione 2 de 5]
Un analista necesita, por cliente, la lista de productos comprados: (1) como un **array** para procesarlo en otra consulta y (2) como un **texto separado por comas** para un reporte.
¿Cuáles **dos** expresiones corresponden?
A. `ARRAY_AGG(producto) WITHIN GROUP (ORDER BY producto)`, que devuelve un ARRAY.
B. `LISTAGG(producto, ', ')`, que devuelve un ARRAY.
C. `ARRAY_AGG(producto)`, que devuelve un VARCHAR separado por comas.
D. `LISTAGG(producto, ', ') WITHIN GROUP (ORDER BY producto)`, que devuelve un VARCHAR.
E. `OBJECT_AGG(producto)`, que devuelve un texto.

---

**Pregunta 37** (4.4 Arrays: índices y tipos) [Selección única]
`raw` contiene `{"telefonos": ["111", "222", "333"]}`.
¿Qué expresión devuelve el **primer** teléfono como texto?
A. `raw:telefonos[1]::STRING`
B. `raw:telefonos.first::STRING`
C. `raw:telefonos[0]::STRING`
D. `GET(raw:telefonos, 'first')::STRING`

---

**Pregunta 38** (4.4 URLs de archivos no estructurados) [Seleccione 2 de 5]
Una app tiene que dar acceso a PDF de un stage interno.
¿Cuáles **dos** afirmaciones son correctas?
A. `BUILD_STAGE_FILE_URL` genera una URL que expira a las 24 horas.
B. `BUILD_SCOPED_FILE_URL` genera una URL **temporal** (unas 24 horas), pensada para dar acceso a través de UDF, procedimientos o vistas con los privilegios de quien la genera.
C. `GET_PRESIGNED_URL(@stage, 'archivo.pdf', 3600)` genera una URL que vale **3.600 segundos** y que se puede abrir **sin autenticarse** en Snowflake (por ejemplo, desde un navegador).
D. Las URLs prefirmadas no se pueden usar con stages internos.
E. `BUILD_STAGE_FILE_URL` permite que cualquier persona, sin cuenta de Snowflake, descargue el archivo.

---

**Pregunta 39** (4.4 Procesar archivos en una UDF) [Selección única]
Un equipo escribe una UDF de **Python** que recibe la URL de un PDF de un stage y extrae el número de páginas con una librería de Python.
¿Cómo debe leer el archivo dentro de la UDF?
A. Con `GET @stage/archivo.pdf` dentro de la UDF.
B. Con `open('/stage/archivo.pdf')`, porque los stages se montan como discos.
C. Con un COPY dentro de la UDF.
D. Con `SnowflakeFile.open(file_url, 'rb')` (de `snowflake.snowpark.files`), pasando una URL de archivo, por ejemplo una generada con `BUILD_SCOPED_FILE_URL`.

---

**Pregunta 40** (4.4 IA sobre documentos) [Selección única]
Un equipo ejecuta `AI_PARSE_DOCUMENT(TO_FILE('@docs_stage', 'contrato_001.pdf'), {'mode': 'LAYOUT'})` sobre un stage interno creado con las opciones por defecto, y la función devuelve un error de acceso al archivo.
¿Cuál es la causa más probable?
A. El stage interno usa el cifrado por defecto (`SNOWFLAKE_FULL`). Estas funciones necesitan que el stage use **cifrado del lado del servidor** (`ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')`), así que hay que crear el stage con esa opción y volver a subir los archivos.
B. `AI_PARSE_DOCUMENT` solo acepta texto, no PDF.
C. Falta un directory table con `AUTO_REFRESH`.
D. Hay que cargar primero el PDF en una columna VARIANT.

---
---

# 🔑 Clave de respuestas — Tanda 2 (Módulo 4)

| # | Resp. | Explicación |
|---|---|---|
| 21 | **C** | Las funciones que se evalúan en cada ejecución, como `CURRENT_TIMESTAMP()`, impiden reutilizar la caché de resultados. |
| 22 | **A, D** | `USE_CACHED_RESULT = FALSE` evita la caché de resultados, pero **no** la caché local del warehouse: para vaciarla hay que suspender y reanudar el warehouse. No existe un comando para "limpiar la caché". |
| 23 | **B** | La salida de `SHOW` en `RESULT_SCAN` tiene columnas en **minúscula**, que se escriben entre comillas dobles. Sin comillas, Snowflake las pasa a mayúscula y no las encuentra. |
| 24 | **D** | `COUNT(*)` sin filtro y `MIN`/`MAX` sobre columnas numéricas o de fecha se resuelven con metadatos. Un `WHERE`, `AVG` o `COUNT DISTINCT` requieren leer los datos. |
| 25 | **A** | 24 horas que se renuevan con cada reutilización, hasta un máximo de **31 días**. |
| 26 | **B, E** | La caché local es **de cada warehouse**: no se comparte y se pierde al suspenderlo. |
| 27 | **C** | Las claves de un VARIANT **distinguen mayúsculas y minúsculas**. |
| 28 | **A** | El cast `::STRING` convierte el VARIANT en texto SQL. Es una buena práctica tanto en la proyección como en los filtros. |
| 29 | **C, E** | El null de JSON es un **valor VARIANT**, no un NULL de SQL. `IS_NULL_VALUE()` lo detecta. Una clave inexistente devuelve un NULL de SQL. |
| 30 | **D** | Al expandir un **objeto**, FLATTEN devuelve el nombre en `KEY` y el valor en `VALUE`. `INDEX` es para arrays. |
| 31 | **B** | `OUTER => TRUE` conserva las filas con arrays vacíos o NULL, como un LEFT JOIN. |
| 32 | **C** | Un FLATTEN encadenado: el segundo recibe `i.value:tags` del primero. |
| 33 | **A** | `RECURSIVE => TRUE` recorre todos los niveles, y `PATH` da la ruta completa de cada elemento. Sin `RECURSIVE` solo se expande el primer nivel. |
| 34 | **D** | `TRY_PARSE_JSON` devuelve NULL en lugar de fallar, así se procesa todo y se pueden encontrar las filas inválidas. |
| 35 | **B** | `OBJECT_CONSTRUCT` **omite** las claves con valor NULL; `OBJECT_CONSTRUCT_KEEP_NULL` las conserva. |
| 36 | **A, D** | `ARRAY_AGG` → ARRAY; `LISTAGG` → VARCHAR. Las dos admiten `WITHIN GROUP (ORDER BY ...)`. |
| 37 | **C** | Los índices de los arrays **empiezan en 0**. |
| 38 | **B, C** | Scoped URL = temporal, con los privilegios de quien la genera. Prefirmada = `expiration_time` en segundos y sin autenticación (en stages internos requiere SSE). File URL = permanente y requiere privilegios. |
| 39 | **D** | Dentro de una UDF o un procedimiento, los archivos se leen con `SnowflakeFile.open()` a partir de una URL de archivo. |
| 40 | **A** | Las funciones que leen archivos de stages internos requieren el cifrado **`SNOWFLAKE_SSE`**. El cifrado por defecto (`SNOWFLAKE_FULL`) no sirve. |

**Distribución de respuestas (selección única):** A ×4 · B ×3 · C ×4 · D ×4
# Módulo 4 — Banco de preguntas ultra-difíciles (Tanda 3: P41–P60)
## Snowflake SnowPro Core COF-C03 · Dominio 4: Rendimiento, consultas y transformación (21%)
### Foco: 4.4 Agregaciones, funciones de ventana y SQL para optimizar

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 41** (4.4 ROLLUP) [Selección única]
La tabla `VENTAS` tiene 3 regiones, y cada región vende exactamente 2 productos (6 combinaciones distintas en total).
```sql
SELECT region, producto, SUM(monto) FROM ventas GROUP BY ROLLUP (region, producto);
```
¿Cuántas filas devuelve?
A. 6
B. 9
C. 10
D. 12

---

**Pregunta 42** (4.4 Elegir el tipo de agrupación) [Selección única]
Un reporte necesita **solo** estos tres niveles de totales, en una sola consulta: (1) por región, (2) por canal y (3) el total general. **No** quiere la combinación región + canal.
¿Qué cláusula corresponde?
A. `GROUP BY GROUPING SETS ((region), (canal), ())`
B. `GROUP BY ROLLUP (region, canal)`
C. `GROUP BY CUBE (region, canal)`
D. `GROUP BY region, canal`

---

**Pregunta 43** (4.4 La función GROUPING) [Selección única]
En un `GROUP BY ROLLUP (region, producto)`, algunas ventas tienen `region` en NULL en los datos originales. En el resultado aparecen filas con `region = NULL` que a veces son **subtotales** y a veces son datos reales sin región.
¿Cómo se distinguen?
A. Con `COALESCE(region, 'TOTAL')`.
B. Con `IS_NULL_VALUE(region)`.
C. Con `NULLIF(region, NULL)`.
D. Con `GROUPING(region)`, que vale **1** cuando la fila es un subtotal (la columna fue "agregada") y **0** cuando el NULL viene de los datos.

---

**Pregunta 44** (4.4 Orden lógico de ejecución) [Seleccione 2 de 5]
Un analista escribe:
```sql
SELECT cliente_id, fecha, ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha DESC) AS rn
FROM pedidos
WHERE rn = 1;
```
y recibe un error.
¿Cuáles **dos** afirmaciones son correctas?
A. El error es de sintaxis en `ROW_NUMBER()`, que necesita un argumento.
B. Las funciones de ventana se evalúan **después** del `WHERE`, así que `rn` todavía no existe al filtrar.
C. Se corrige con `HAVING rn = 1`.
D. Se corrige con `QUALIFY ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha DESC) = 1` (o `QUALIFY rn = 1`).
E. Se corrige con `WHERE ROW_NUMBER() OVER (...) = 1`.

---

**Pregunta 45** (4.4 HAVING frente a WHERE) [Selección única]
Hay que listar las regiones cuya **suma** de ventas de 2026 supera 1 millón, considerando solo las ventas con `estado = 'CONFIRMADA'`.
¿Qué consulta es correcta y eficiente?
A. `SELECT region, SUM(monto) FROM ventas WHERE SUM(monto) > 1000000 AND estado = 'CONFIRMADA' GROUP BY region;`
B. `SELECT region, SUM(monto) FROM ventas WHERE estado = 'CONFIRMADA' AND fecha >= '2026-01-01' AND fecha < '2027-01-01' GROUP BY region HAVING SUM(monto) > 1000000;`
C. `SELECT region, SUM(monto) FROM ventas GROUP BY region HAVING estado = 'CONFIRMADA' AND SUM(monto) > 1000000;`
D. `SELECT region, SUM(monto) FROM ventas GROUP BY region QUALIFY SUM(monto) > 1000000;`

---

**Pregunta 46** (4.4 Marco de ventana por defecto) [Selección única]
```sql
SELECT cliente_id, fecha, monto,
       SUM(monto) OVER (PARTITION BY cliente_id ORDER BY fecha) AS acumulado
FROM pagos;
```
El cliente 7 tiene tres pagos: 2026-01-01 (100), **2026-01-05 (50)** y **2026-01-05 (30)**.
¿Qué valores de `acumulado` se obtienen para el cliente 7?
A. 100, 150, 180
B. 180, 180, 180
C. 100, 180, 180
D. 100, 50, 30

---

**Pregunta 47** (4.4 La trampa de LAST_VALUE) [Selección única]
```sql
SELECT cliente_id, fecha,
       LAST_VALUE(estado) OVER (PARTITION BY cliente_id ORDER BY fecha) AS ultimo_estado
FROM eventos;
```
El objetivo era ver en **cada fila** el último estado del cliente, pero `ultimo_estado` muestra el estado de esa misma fila.
¿Qué corrección corresponde?
A. Indicar el marco completo: `... ORDER BY fecha ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
B. Reemplazar `LAST_VALUE` por `LAG`.
C. Quitar `PARTITION BY`.
D. Agregar `IGNORE NULLS`.

---

**Pregunta 48** (4.4 Funciones de ranking) [Selección única]
Los montos de una categoría, ordenados de mayor a menor, son 100, 90, 90, 80.
¿Qué valores devuelven `RANK()`, `DENSE_RANK()` y `ROW_NUMBER()` (con `ORDER BY monto DESC`)?
A. RANK: 1, 2, 3, 4 · DENSE_RANK: 1, 2, 2, 3 · ROW_NUMBER: 1, 2, 2, 4
B. RANK: 1, 2, 2, 3 · DENSE_RANK: 1, 2, 2, 4 · ROW_NUMBER: 1, 2, 3, 4
C. RANK: 1, 2, 2, 2 · DENSE_RANK: 1, 2, 2, 2 · ROW_NUMBER: 1, 2, 3, 4
D. RANK: 1, 2, 2, 4 · DENSE_RANK: 1, 2, 2, 3 · ROW_NUMBER: 1, 2, 3, 4

---

**Pregunta 49** (4.4 Top N por grupo) [Selección única]
Un tablero tiene que mostrar **exactamente 3 productos** por categoría (los de mayor venta), aunque haya empates. Los empates se deciden de cualquier forma, pero nunca deben aparecer más de 3 filas por categoría.
¿Qué condición corresponde?
A. `QUALIFY RANK() OVER (PARTITION BY categoria ORDER BY ventas DESC) <= 3`
B. `QUALIFY ROW_NUMBER() OVER (PARTITION BY categoria ORDER BY ventas DESC) <= 3`
C. `QUALIFY DENSE_RANK() OVER (PARTITION BY categoria ORDER BY ventas DESC) <= 3`
D. `WHERE ventas IN (SELECT TOP 3 ventas FROM ...)`

---

**Pregunta 50** (4.4 LAG) [Selección única]
Hay que calcular la diferencia de cada medición con la **anterior medición no nula** del mismo sensor, y usar 0 cuando no hay ninguna anterior.
¿Qué expresión corresponde?
A. `valor - LEAD(valor) OVER (PARTITION BY sensor ORDER BY ts)`
B. `valor - FIRST_VALUE(valor) OVER (PARTITION BY sensor ORDER BY ts)`
C. `valor - LAG(valor, 1, 0) IGNORE NULLS OVER (PARTITION BY sensor ORDER BY ts)`
D. `valor - LAG(valor) OVER (ORDER BY ts)`

---

**Pregunta 51** (4.4 Promedio móvil) [Selección única]
Con **una fila por día** por tienda, hay que calcular el promedio móvil de ventas de los **últimos 7 días, incluido el día actual**.
¿Qué expresión es correcta?
A. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`
B. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN 7 PRECEDING AND CURRENT ROW)`
C. `AVG(ventas) OVER (PARTITION BY tienda)`
D. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN CURRENT ROW AND 6 FOLLOWING)`

---

**Pregunta 52** (4.4 Rendimiento de las funciones de ventana) [Selección única]
Esta consulta sobre una tabla de 5.000 millones de filas vuelca cientos de GB a disco en el operador `WindowFunction`:
```sql
SELECT *, ROW_NUMBER() OVER (ORDER BY fecha) AS rn FROM eventos;
```
¿Cuál es la causa principal?
A. `ROW_NUMBER()` no se puede usar en tablas grandes.
B. Falta Search Optimization en `fecha`.
C. La caché de resultados está desactivada.
D. Sin `PARTITION BY`, toda la tabla es **una sola partición de ventana**, y ese ordenamiento global no se puede repartir bien. Si el caso lo permite, conviene particionar (por ejemplo, por cliente o por día) o filtrar antes.

---

**Pregunta 53** (4.4 MERGE no determinista) [Selección única]
```sql
MERGE INTO dim_cliente d USING stg_cliente s ON d.cliente_id = s.cliente_id
WHEN MATCHED THEN UPDATE SET d.email = s.email
WHEN NOT MATCHED THEN INSERT (cliente_id, email) VALUES (s.cliente_id, s.email);
```
`stg_cliente` tiene **dos filas** para el `cliente_id = 15` (con emails distintos), y el `MERGE` falla.
¿Qué explica el fallo y cómo se corrige?
A. `MERGE` no admite `UPDATE` e `INSERT` juntos.
B. Varias filas del origen coinciden con la misma fila del destino, así que el `UPDATE` sería **no determinista**, y por defecto (`ERROR_ON_NONDETERMINISTIC_MERGE = TRUE`) Snowflake da error. Hay que **deduplicar el origen**, por ejemplo con `QUALIFY ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY updated_at DESC) = 1`.
C. Falta una clave primaria en `dim_cliente`.
D. Hay que usar `MERGE ... FORCE`.

---

**Pregunta 54** (4.4 Recargar una tabla) [Seleccione 2 de 5]
Un proceso recarga todos los días la tabla de reportes `rpt_ventas`, en la que varios roles tienen privilegios de `SELECT`. Hoy usa `CREATE OR REPLACE TABLE rpt_ventas AS SELECT ...`, y después de cada ejecución los usuarios pierden el acceso.
¿Cuáles **dos** afirmaciones son correctas?
A. `INSERT OVERWRITE INTO rpt_ventas SELECT ...` reemplaza el contenido de forma atómica y **conserva** la tabla, con sus privilegios y su historial de Time Travel.
B. `CREATE OR REPLACE` conserva siempre los privilegios.
C. `TRUNCATE` + `INSERT` es más atómico que `INSERT OVERWRITE`.
D. `INSERT OVERWRITE` elimina la tabla y la vuelve a crear.
E. `CREATE OR REPLACE` crea una tabla **nueva**: los privilegios se pierden, salvo que se use `COPY GRANTS`.

---

**Pregunta 55** (4.4 ASOF JOIN) [Selección única]
Hay que asignar a cada **operación** (con `ts_operacion`) la **cotización vigente** del instrumento: la última cotización con `ts_cotizacion <= ts_operacion`. Un join con desigualdad y `MAX()` genera una explosión de filas.
¿Qué construcción corresponde?
A. `CROSS JOIN` con `QUALIFY`.
B. `LEFT JOIN ... ON o.ts_operacion = c.ts_cotizacion`.
C. `ASOF JOIN cotizaciones c MATCH_CONDITION (o.ts_operacion >= c.ts_cotizacion) ON o.instrumento = c.instrumento`
D. `LATERAL FLATTEN` sobre las cotizaciones.

---

**Pregunta 56** (4.4 UNION frente a UNION ALL) [Selección única]
Una vista combina `ventas_2025` y `ventas_2026`. Por diseño, no puede haber filas duplicadas entre ambas tablas. El Query Profile muestra un operador `Aggregate` costoso al final, que no aparece en ninguna de las dos consultas por separado.
¿Qué cambio reduce el trabajo sin alterar el resultado?
A. Agregar `DISTINCT` en cada `SELECT`.
B. Agregar un `ORDER BY` antes del `UNION`.
C. Convertir la vista en una vista segura.
D. Reemplazar `UNION` por `UNION ALL`, porque `UNION` elimina duplicados con un paso de agregación innecesario en este caso.

---

**Pregunta 57** (4.4 Conteo aproximado y combinable) [Selección única]
Un equipo calcula todas las noches los **usuarios únicos diarios** sobre miles de millones de eventos, y quiere obtener los únicos **mensuales** combinando esos resultados diarios, **sin volver a leer** todos los eventos del mes. Acepta un pequeño margen de error.
¿Qué técnica corresponde?
A. Guardar el estado diario con `HLL_ACCUMULATE(usuario_id)` y combinarlo con `HLL_COMBINE`, para después estimar con `HLL_ESTIMATE`.
B. Sumar los `COUNT(DISTINCT)` diarios.
C. Usar `APPROX_TOP_K` diario.
D. Usar `COUNT(DISTINCT)` sobre una vista materializada mensual con JOIN.

---

**Pregunta 58** (4.4 Sintaxis de SQL moderno) [Seleccione 2 de 5]
¿Cuáles **dos** sentencias son válidas en Snowflake?
A. `SELECT * EXCEPT (password) FROM usuarios;`
B. `SELECT region, canal, SUM(monto) FROM ventas GROUP BY 1, 2 HAVING ALL;`
C. `SELECT * EXCLUDE (password, token) FROM usuarios;`
D. `SELECT region, canal, SUM(monto) FROM ventas GROUP BY ALL;`
E. `SELECT TOP 10 PERCENT * FROM ventas;`

---

**Pregunta 59** (4.4 Agregación condicional) [Selección única]
Hay que calcular, en **una sola pasada** sobre `PEDIDOS`, cuántos pedidos tiene cada región en estado `ENTREGADO` y cuántos en estado `CANCELADO`.
¿Qué consulta es la más eficiente y correcta?
A. Dos consultas con `WHERE estado = ...` unidas con `UNION`.
B. `SELECT region, COUNT_IF(estado = 'ENTREGADO') AS entregados, COUNT_IF(estado = 'CANCELADO') AS cancelados FROM pedidos GROUP BY region;`
C. `SELECT region, COUNT(estado = 'ENTREGADO'), COUNT(estado = 'CANCELADO') FROM pedidos GROUP BY region;`
D. `SELECT region, estado, COUNT(*) FROM pedidos GROUP BY region QUALIFY estado IN ('ENTREGADO','CANCELADO');`

---

**Pregunta 60** (4.4 ORDER BY en subconsultas) [Selección única]
Un ingeniero ve esta consulta en un pipeline:
```sql
WITH base AS (SELECT * FROM ventas ORDER BY fecha),
     filtrado AS (SELECT * FROM base WHERE region = 'AR' ORDER BY monto)
SELECT cliente_id, SUM(monto) FROM filtrado GROUP BY cliente_id ORDER BY 2 DESC;
```
¿Qué mejora corresponde?
A. Agregar `LIMIT` en cada CTE para que el ORDER BY se aplique.
B. Convertir las CTE en tablas temporales ordenadas.
C. Quitar los `ORDER BY` de las CTE: no garantizan el orden del resultado final y pueden agregar un trabajo de ordenamiento innecesario. Solo hace falta el `ORDER BY` final.
D. Mover todos los `ORDER BY` a un `QUALIFY`.

---
---

# 🔑 Clave de respuestas — Tanda 3 (Módulo 4)

| # | Resp. | Explicación |
|---|---|---|
| 41 | **C** | ROLLUP = detalle (6) + subtotal por región (3) + total general (1) = **10**. |
| 42 | **A** | `GROUPING SETS` arma solo las combinaciones pedidas. ROLLUP incluiría región + canal, y CUBE todas las combinaciones. |
| 43 | **D** | `GROUPING()` distingue el NULL de un subtotal (1) del NULL de los datos (0). |
| 44 | **B, D** | Las funciones de ventana se evalúan después del WHERE, GROUP BY y HAVING. Para filtrar por ellas existe **QUALIFY**. |
| 45 | **B** | Las filas se filtran con **WHERE** (antes de agregar) y los grupos con **HAVING**. Un agregado no puede ir en el WHERE. |
| 46 | **C** | Con ORDER BY y sin marco explícito, el marco por defecto es `RANGE ... CURRENT ROW`: los **empates entran juntos**, así que las dos filas del 05/01 muestran 180. Con `ROWS` sería 100, 150, 180. |
| 47 | **A** | Con el marco por defecto, `LAST_VALUE` devuelve la fila actual (o la última del grupo de empates). Hay que extender el marco hasta `UNBOUNDED FOLLOWING`. |
| 48 | **D** | RANK deja huecos (1, 2, 2, **4**), DENSE_RANK no (1, 2, 2, **3**) y ROW_NUMBER da números únicos. |
| 49 | **B** | **ROW_NUMBER** garantiza N filas como máximo por grupo. RANK y DENSE_RANK pueden devolver más filas cuando hay empates. |
| 50 | **C** | `LAG(valor, 1, 0)` usa 0 como valor por defecto, e `IGNORE NULLS` salta los nulos. LEAD trae el valor siguiente. |
| 51 | **A** | 6 filas anteriores + la actual = 7 días. Con `7 PRECEDING` serían 8. |
| 52 | **D** | Una ventana **sin PARTITION BY** sobre toda la tabla obliga a un ordenamiento global en una sola partición. |
| 53 | **B** | Un MERGE con varias coincidencias en el origen es no determinista y da error por defecto. Hay que deduplicar con QUALIFY. |
| 54 | **A, E** | `INSERT OVERWRITE` conserva el objeto y sus privilegios. `CREATE OR REPLACE` crea una tabla nueva (salvo con `COPY GRANTS`). |
| 55 | **C** | `ASOF JOIN` con `MATCH_CONDITION` toma la coincidencia más cercana en el tiempo, sin join explosivo. |
| 56 | **D** | `UNION ALL` evita el paso de eliminar duplicados cuando no hace falta. |
| 57 | **A** | Las funciones HLL guardan un estado **combinable**: se acumulan los días y se estiman los totales mensuales. Sumar los conteos distintos diarios cuenta varias veces a los mismos usuarios. |
| 58 | **C, D** | Snowflake usa `EXCLUDE` (no `EXCEPT`) y admite `GROUP BY ALL`. `HAVING ALL` y `TOP n PERCENT` no son válidos. |
| 59 | **B** | `COUNT_IF` cuenta según una condición en una sola pasada. `COUNT(expresión booleana)` cuenta todas las filas no nulas, sea TRUE o FALSE. |
| 60 | **C** | Un `ORDER BY` en una CTE o subconsulta no garantiza el orden final y puede sumar costo. Solo hace falta el `ORDER BY` final. |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×5 · D ×4