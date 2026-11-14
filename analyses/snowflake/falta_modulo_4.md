# Módulo 4 — Complemento: temas faltantes para el examen COF-C03

> **Peso del dominio:** **21%** (el segundo más pesado después del Dominio 1).

---

## 4.1 (complemento) Evaluar el rendimiento: lo que faltaba

### Operadores del Query Profile que hay que reconocer

| Operador | Qué hace | Señal de problema |
|---|---|---|
| `TableScan` | Lee micro-particiones de una tabla | *Partitions scanned* ≈ *Partitions total* con un filtro selectivo → **mal pruning** |
| `Filter` | Aplica un `WHERE` después de leer | Mucho tiempo acá en lugar de en el scan → el filtro **no se pudo empujar** al scan |
| `JoinFilter` | Filtro derivado del join (tipo Bloom) que descarta filas antes del join | Es una optimización buena, no un problema |
| `Join` | Une dos entradas | **Salida >> entradas** → join explosivo |
| `CartesianJoin` | Producto cartesiano | Falta la condición de join |
| `Aggregate` / `GroupingSets` | GROUP BY, DISTINCT, ROLLUP | Volcado a disco si hay muchísimos grupos |
| `Sort` / `SortWithLimit` | ORDER BY, ORDER BY + LIMIT | Volcado a disco; ordenar sin necesidad |
| `WindowFunction` | Funciones de ventana | Particiones enormes o una partición sin `PARTITION BY` |
| `ExternalScan` | Lee stages o tablas externas | Lento por naturaleza |
| `UnionAll` | Concatena | |
| `QUERY RESULT REUSE` | Se usó la **caché de resultados** | La consulta no usó warehouse |
| `Result` | Devuelve el resultado al cliente | |

**Paneles del perfil que hay que conocer:**
- **Most Expensive Nodes:** dónde se va el tiempo.
- **Profile Overview:** desglose en *Processing*, *Local Disk I/O*, *Remote Disk I/O*, *Network Communication*, *Synchronization* e *Initialization*.
- **Statistics:**
  - *Scan progress*, *Bytes scanned*, *Percentage scanned from cache* (caché del warehouse).
  - *Partitions scanned / total* (pruning).
  - *Bytes spilled to local / remote storage* (volcado a disco).
  - *Bytes sent over the network*.

- Snowsight conserva el **Query Profile** de las consultas recientes (del orden de 14 días: revisa el valor vigente).
- Para analizarlo en SQL: `SELECT * FROM TABLE(GET_QUERY_OPERATOR_STATS('<query_id>'));`

### Query Insights

- Snowflake detecta automáticamente patrones y los muestra en el perfil y en la vista `ACCOUNT_USAGE.QUERY_INSIGHTS`.
- Ejemplos: filtro no selectivo, join explosivo, volcado a disco, consulta en cola y pruning ineficiente, con una sugerencia de corrección.

### Columnas de tiempo de QUERY_HISTORY

| Columna | Qué mide |
|---|---|
| `COMPILATION_TIME` | Análisis y optimización en Cloud Services (alto con SQL enorme o muchísimas particiones) |
| `EXECUTION_TIME` | Ejecución en el warehouse |
| `QUEUED_PROVISIONING_TIME` | Espera mientras el warehouse **arranca o cambia de tamaño** |
| `QUEUED_OVERLOAD_TIME` | Espera por **concurrencia** (el warehouse está lleno) → multi-cluster |
| `QUEUED_REPAIR_TIME` | Espera mientras se reemplaza un nodo con fallas (es raro) |
| `TRANSACTION_BLOCKED_TIME` | Espera por un **bloqueo** de otra transacción (DML concurrente sobre la misma tabla) |
| `TOTAL_ELAPSED_TIME` | Total de punta a punta |

**Trampa:** si `TRANSACTION_BLOCKED_TIME` es alto, el problema son **bloqueos** entre DML sobre la misma tabla. **Ni un warehouse más grande ni multi-cluster lo resuelven.**

### Fuentes de historial de consultas

| Fuente | Retención | Latencia |
|---|---|---|
| `INFORMATION_SCHEMA.QUERY_HISTORY()` (y `_BY_USER`, `_BY_WAREHOUSE`, `_BY_SESSION`) | **7 días** | En tiempo real |
| `ACCOUNT_USAGE.QUERY_HISTORY` | **365 días** | Hasta 45 min |
| `ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY` | 365 días | Horas (créditos por consulta) |
| `ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY` | 365 días | Carga promedio de consultas en ejecución, en cola y bloqueadas |
| `ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE` | 365 días | Consultas que habrían sido elegibles para QAS |
| Snowsight → Query History | 14 días | En tiempo real |

### Causas típicas de mal pruning (pregunta de "¿por qué escanea todo?")

| Causa | Ejemplo | Corrección |
|---|---|---|
| Una función sobre la columna filtrada | `WHERE TO_CHAR(fecha,'YYYY') = '2026'` | `WHERE fecha >= '2026-01-01' AND fecha < '2027-01-01'` |
| Conversión implícita de tipos | `WHERE id_texto = 123` | Comparar con el mismo tipo |
| `LIKE` con comodín al inicio | `WHERE nombre LIKE '%perez'` | SOS con `SUBSTRING` |
| Datos desordenados respecto del filtro | Carga sin orden por fecha | Clustering key |
| Filtro en una columna de alta cardinalidad y búsqueda puntual | `WHERE email = 'x'` | SOS con `EQUALITY` |
| Filtro aplicado **después** de un join o de una vista compleja | Subconsultas mal escritas | Filtrar antes |

### Agrupar cargas de trabajo (workload management)

- **Un warehouse por tipo de carga:** ETL/carga, BI/dashboards, ad hoc/ciencia de datos, y servicio a aplicaciones.
- **Agrupar consultas parecidas en el mismo warehouse** aprovecha mejor la **caché del warehouse** y permite dimensionarlo bien.
- `QUERY_TAG` por job o equipo, para atribuir y analizar.
- **Parámetros de protección:**
  - `STATEMENT_TIMEOUT_IN_SECONDS`: cortar consultas desbocadas.
  - `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS`: no esperar indefinidamente en cola.
  - `MAX_CONCURRENCY_LEVEL`: menos consultas simultáneas con más recursos cada una, o más consultas con menos recursos.

---

## 4.2 (complemento) Optimizar: lo que faltaba

### Comparación completa de los 4 servicios

| Característica | QAS | SOS | Clustering (automático) | Vista materializada |
|---|---|---|---|---|
| **Edición** | Enterprise | Enterprise | Standard (para definir la clave) | Enterprise |
| Se configura en | **Warehouse** | **Tabla** (o columnas) | **Tabla** | Objeto nuevo |
| Cómputo | Serverless (al usarse) | Serverless (mantenimiento) | Serverless (reclustering) | Serverless (refresco) |
| Almacenamiento extra | No | **Sí** (estructura de búsqueda) | No (reorganiza) | **Sí** (resultado materializado) |
| Problema que resuelve | Consultas puntuales con scans enormes y filtros o agregaciones | Búsquedas puntuales, subcadenas, VARIANT, geoespaciales | Pruning en filtros por rango o igualdad de baja selectividad | Agregaciones o proyecciones repetidas sobre **una** tabla |
| Vista de costo | `QUERY_ACCELERATION_HISTORY` | `SEARCH_OPTIMIZATION_HISTORY` | `AUTOMATIC_CLUSTERING_HISTORY` | `MATERIALIZED_VIEW_REFRESH_HISTORY` |
| Estimar antes de activar | `SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>')` y la vista `QUERY_ACCELERATION_ELIGIBLE` | `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS('tabla')` | `SYSTEM$CLUSTERING_INFORMATION` | — |
| Privilegio | `MODIFY` sobre el warehouse | `OWNERSHIP` de la tabla + `ADD SEARCH OPTIMIZATION` en el esquema | `OWNERSHIP` de la tabla | `CREATE MATERIALIZED VIEW` + `SELECT` sobre la base |

### QAS: elegibilidad y parámetros

- **Elegibles:** consultas con **scans grandes** acompañados de **filtros selectivos o agregaciones** (también `INSERT ... SELECT` y `CTAS`). El trabajo de escaneo se reparte en cómputo serverless extra.
- **No elegibles (típicamente):**
  - Consultas sin filtros ni agregaciones (por ejemplo, `SELECT *` completo).
  - Consultas dominadas por **joins o sorts**, más que por scans.
  - Consultas con funciones no deterministas.
  - Scans chicos.
- `QUERY_ACCELERATION_MAX_SCALE_FACTOR`: multiplicador **máximo** de cómputo extra respecto del tamaño del warehouse. Hay un valor por defecto (revisa cuál es en la documentación vigente) y `0` significa **sin límite**.
- **Útil en warehouses con cargas mixtas:** muchas consultas chicas y algunas puntuales enormes. Evita tener que **agrandar todo el warehouse**.
- **QAS no reduce las colas por concurrencia** (para eso está multi-cluster) ni resuelve el volcado a disco por sí mismo.

```sql
SELECT SYSTEM$ESTIMATE_QUERY_ACCELERATION('01b2c3d4-...');
SELECT query_id, eligible_query_acceleration_time
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE
WHERE warehouse_name = 'ADHOC_WH' ORDER BY eligible_query_acceleration_time DESC;