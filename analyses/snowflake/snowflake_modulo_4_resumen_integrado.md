# Snowflake SnowPro Core — Módulo 4
## Resumen integrado: rendimiento, consultas y transformación

Este resumen integra el Dominio 4 de la guía SnowPro Core C03 con `snowflake dominio 4.docx` y las secciones pertinentes de `notes.md`. Está organizado según los objetivos oficiales 4.1–4.4. Incluye ejemplos SQL de estudio; no se ejecutaron contra Snowflake.

## Alcance oficial

| Objetivo | Qué debes poder explicar o elegir |
|---|---|
| **4.1 Evaluar el rendimiento de consultas** | Query Profile/Query Insights, spilling a almacenamiento, pruning insuficiente, joins explosivos, colas, Query History y vistas de `ACCOUNT_USAGE`, gestión de cargas de trabajo. |
| **4.2 Optimizar consultas** | Query Acceleration Service, Search Optimization Service, clustering keys y materialized views. |
| **4.3 Usar cachés** | Query Result Cache, Metadata Cache y Warehouse Cache. |
| **4.4 Aplicar técnicas de transformación** | Datos estructurados, semiestructurados y no estructurados; agregaciones; SQL para optimización; funciones de ventana. |

> **Peso de referencia:** el complemento indica **21%** para el Dominio 4. Confirma la ponderación en la versión vigente de la guía del examen.

---

## 4.1 Evaluar el rendimiento de consultas

### Query History, Query Profile y Query Insights

- **Query History** responde qué consulta se ejecutó, cuándo, con qué estado, warehouse y duración. Es el punto de partida para localizar una consulta lenta o costosa.
- **Query Profile** muestra cómo se ejecutó: operadores del plan, flujo de filas, lecturas, joins, agregaciones, repartición y dónde se consumió tiempo o memoria.
- **Query Insights** puede resaltar patrones o posibles causas, pero una recomendación automática no reemplaza la interpretación del perfil ni el conocimiento de la carga.

El perfil sirve para encontrar el cuello de botella antes de cambiar tamaño de warehouse o agregar servicios. Sigue el flujo desde las lecturas hasta los operadores de mayor costo y revisa volumen de filas, bytes, particiones y tiempo por operador.

| Señal | Qué puede indicar | Qué revisar primero |
|---|---|---|
| Muchas particiones escaneadas frente al total | Pruning bajo; el filtro no reduce lecturas o la organización física no ayuda. | Predicados, selectividad y clustering de los datos. |
| Muchos bytes leídos | Lectura amplia o consulta sobre muchas columnas/filas. | Columnas necesarias, filtros, tamaño de tabla y plan. |
| Salida de un join mucho mayor que sus entradas | Join explosivo o cardinalidad inesperada. | Claves, duplicados, condición de join y granularidad. |
| Bytes derramados a almacenamiento local/remoto | Los datos intermedios no caben cómodamente en memoria disponible. | Joins, sorts, agregaciones, volumen intermedio y tamaño/concurrencia del warehouse. |
| Tiempo alto en cola | El trabajo espera compute o recursos disponibles. | Concurrencia, cluster provisioning, aislamiento y escalado del warehouse. |
| Muchas filas en operadores de sort/window | Ordenamiento o particiones de ventana costosas. | Reducir filas antes del operador y confirmar que el cálculo sea necesario. |

#### Operadores y paneles del Query Profile

Reconoce estos operadores como pistas para investigar, no como diagnósticos automáticos:

| Operador | Qué representa | Señal a investigar |
|---|---|---|
| `TableScan` | Lectura de una tabla y sus microparticiones. | Muchas particiones leídas ante un filtro muy selectivo puede indicar pruning insuficiente. |
| `Filter` | Aplicación de un predicado. | Un filtro costoso o tardío puede señalar que se procesaron demasiadas filas antes de reducirlas. |
| `JoinFilter` | Filtro derivado de un join para descartar filas antes de operadores posteriores. | Suele ser una optimización; no lo confundas con un join explosivo. |
| `Join` / `CartesianJoin` | Combinación de entradas. | Salida inesperadamente grande; un producto cartesiano suele ameritar revisar la condición de join. |
| `Aggregate` / `GroupingSets` | Agregación, `DISTINCT` o agrupación. | Muchas filas/grupos intermedios o spill. |
| `Sort` / `SortWithLimit` | Ordenamiento, a veces limitado por `LIMIT`. | Ordenamiento innecesario o spill. |
| `WindowFunction` | Cálculo de funciones de ventana. | Particiones muy grandes o una ventana global no intencional. |
| `ExternalScan` | Lectura de datos externos. | Revisar el origen, volumen, formato y costos de acceso externo. |
| `UnionAll` | Concatenación de resultados. | Confirmar que todas las ramas sean necesarias y compatibles. |
| `QUERY RESULT REUSE` | Reutilización de un resultado cacheado. | Puede evitar ejecutar el plan en un warehouse para esa consulta. |

En **Most Expensive Nodes**, localiza operadores que concentran costo; en **Profile Overview**, revisa categorías como procesamiento, I/O, red y sincronización; en **Statistics**, relaciona bytes/particiones leídas, porcentaje de datos desde caché, filas y bytes volcados a almacenamiento. Los nombres y paneles visibles pueden variar según la versión de Snowsight y la consulta.

### Consultar historial y métricas de rendimiento

`SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY` contiene atributos útiles para investigar consultas y puede tener latencia. El acceso depende de los privilegios; no esperes siempre que la actividad más reciente aparezca de inmediato.

```sql
SELECT
  QUERY_ID,
  START_TIME,
  EXECUTION_STATUS,
  WAREHOUSE_NAME,
  TOTAL_ELAPSED_TIME,
  BYTES_SCANNED,
  PARTITIONS_SCANNED,
  PARTITIONS_TOTAL,
  BYTES_SPILLED_TO_LOCAL_STORAGE,
  BYTES_SPILLED_TO_REMOTE_STORAGE,
  QUEUED_OVERLOAD_TIME,
  QUEUED_PROVISIONING_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
  AND QUERY_TYPE = 'SELECT'
ORDER BY TOTAL_ELAPSED_TIME DESC
LIMIT 50;
```

Lectura de métricas:

- `PARTITIONS_SCANNED` frente a `PARTITIONS_TOTAL` ayuda a detectar pruning limitado. El porcentaje por sí solo no prueba que exista un problema: una consulta que necesita leer toda la tabla puede escanear todas las particiones correctamente.
- `BYTES_SPILLED_TO_LOCAL_STORAGE` indica spill a almacenamiento local del warehouse; `BYTES_SPILLED_TO_REMOTE_STORAGE` indica spill remoto, normalmente con impacto de latencia mayor.
- `QUEUED_OVERLOAD_TIME` refleja espera por sobrecarga/concurrencia; `QUEUED_PROVISIONING_TIME` puede reflejar espera mientras se aprovisiona compute. Diagnostica la causa de la cola, no solo el tiempo total de la consulta.
- `TOTAL_ELAPSED_TIME` incluye más que el tiempo puro de ejecución; compáralo con los tiempos de ejecución y cola en el perfil/historial.

Para atribución de créditos por consulta, usa `QUERY_ATTRIBUTION_HISTORY`; `QUERY_HISTORY` aporta detalles de ejecución, no sustituye la vista dedicada a costo atribuido.

#### Desglosar tiempos y elegir la fuente de historial

| Campo/fuente | Qué indica o cuándo conviene usarla |
|---|---|
| `COMPILATION_TIME` | Análisis y optimización de la consulta antes de ejecutar. |
| `EXECUTION_TIME` | Tiempo de ejecución en el warehouse. |
| `QUEUED_PROVISIONING_TIME` | Espera asociada al aprovisionamiento o cambio de tamaño del warehouse. |
| `QUEUED_OVERLOAD_TIME` | Espera asociada a la concurrencia/capacidad disponible. |
| `QUEUED_REPAIR_TIME` | Espera relacionada con la reparación o reemplazo de recursos. |
| `TRANSACTION_BLOCKED_TIME` | Tiempo bloqueado por otra transacción; no se resuelve simplemente con un warehouse mayor o multicluster. |
| `TOTAL_ELAPSED_TIME` | Tiempo total transcurrido; interprétalo junto con ejecución y colas. |
| `INFORMATION_SCHEMA.QUERY_HISTORY()` | Consultas recientes con baja latencia; la ventana habitual es de hasta 7 días. |
| `ACCOUNT_USAGE.QUERY_HISTORY` | Historial de cuenta de mayor duración; la referencia habitual es hasta 365 días, con latencia que puede llegar a decenas de minutos. |
| `ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY` | Atribución de créditos por consulta; puede tener latencia mayor que el historial operacional. |
| `ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY` | Tendencias de carga y consultas en ejecución, en cola o bloqueadas. |
| `ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE` | Identifica consultas candidatas a evaluar para QAS; elegibilidad no garantiza mejora. |
| Snowsight → Query History | Interfaz para revisar consultas recientes; la ventana visible depende de la experiencia vigente. |

Los periodos de retención y latencia son referencias de estudio y pueden cambiar. Para analizar operadores en SQL, también puede usarse `GET_QUERY_OPERATOR_STATS` con el identificador de consulta, sujeto a privilegios y disponibilidad:

```sql
SELECT *
FROM TABLE(GET_QUERY_OPERATOR_STATS('<query_id>'));
```

Snowflake puede mostrar **Query Insights** en el perfil y en vistas de historial disponibles para la cuenta, como `ACCOUNT_USAGE.QUERY_INSIGHTS`. Úsalos para detectar patrones como filtros poco selectivos, joins explosivos, spill, colas o pruning deficiente; valida la causa con el perfil y las características del workload.

### Pruning y microparticiones

Snowflake mantiene metadata de microparticiones, como rangos y estadísticas de valores, y puede omitir particiones que no podrían satisfacer el filtro. A esto se le llama **micro-partition pruning**.

```sql
SELECT
  QUERY_ID,
  PARTITIONS_SCANNED,
  PARTITIONS_TOTAL,
  BYTES_SCANNED
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('day', -1, CURRENT_TIMESTAMP())
  AND PARTITIONS_TOTAL > 0
ORDER BY PARTITIONS_SCANNED DESC
LIMIT 50;
```

Ideas prácticas:

- Filtra con predicados selectivos sobre columnas relevantes y tipos compatibles.
- Evita leer columnas que no se necesitan; `SELECT *` puede aumentar datos leídos y transferidos.
- Mantén visible el predicado sobre la columna filtrada; transformaciones innecesarias sobre esa columna pueden dificultar optimizaciones.
- No concluyas que un scan completo es malo sin conocer la consulta: una agregación total o un reporte de toda la tabla quizá necesite todos los datos.

| Causa posible de pruning limitado | Ejemplo | Qué evaluar |
|---|---|---|
| Función o transformación aplicada a la columna filtrada | `WHERE TO_CHAR(ORDER_DATE, 'YYYY') = '2026'` | Filtrar con un rango sobre la columna original, si conserva la semántica. |
| Tipos incompatibles o conversiones implícitas | Comparar una columna de texto con un número | Alinear tipos explícitamente y revisar el plan. |
| Comodín inicial en una búsqueda textual | `WHERE NAME LIKE '%perez'` | Considerar SOS si el patrón y el caso de uso son compatibles; no esperar que clustering lo resuelva. |
| Organización física poco favorable al patrón de consulta | Filtros de rango que abarcan muchas microparticiones | Evaluar clustering solo si el volumen, patrón y frecuencia justifican mantenimiento. |
| Búsqueda puntual por valor de alta cardinalidad | `WHERE EMAIL = 'x@example.com'` | Evaluar SOS para búsquedas selectivas compatibles. |
| Reducción de filas tardía tras joins/vistas complejas | Filtros aplicados después de unir grandes conjuntos | Confirmar semántica y plan; aplicar filtros antes cuando sea equivalente. |

```sql
-- Un rango de fechas puede ser más favorable que transformar la columna.
SELECT ORDER_ID, ORDER_DATE
FROM SALES_DB.ANALYTICS.ORDERS
WHERE ORDER_DATE >= '2026-01-01'
  AND ORDER_DATE <  '2027-01-01';
```

### Joins explosivos

Un **exploding join** produce muchas más filas que las esperadas. Una causa común es unir dos lados con claves duplicadas o no incluir toda la condición de relación; el resultado puede acercarse a una multiplicación many-to-many.

```sql
-- Antes del JOIN, comprueba la cardinalidad de la clave en cada lado.
SELECT CUSTOMER_ID, COUNT(*) AS ROWS_PER_KEY
FROM SALES_DB.ANALYTICS.ORDERS
GROUP BY CUSTOMER_ID
HAVING COUNT(*) > 1
ORDER BY ROWS_PER_KEY DESC
LIMIT 20;
```

Al investigar en Query Profile compara filas de entrada y salida de cada operador JOIN. Verifica la granularidad esperada, claves completas, duplicados y filtros; no agregues `DISTINCT` como parche sin entender si las filas repetidas son correctas.

### Spilling a almacenamiento

Cuando operadores intermedios necesitan más memoria de la disponible, parte de sus datos puede derramarse a almacenamiento local o remoto. Un warehouse mayor puede aportar recursos adicionales, pero primero confirma que el spill sea el cuello de botella y que la consulta no esté procesando un volumen innecesario.

Posibles medidas:

1. Reducir filas/columnas antes de sorts, joins y agregaciones cuando sea semánticamente correcto.
2. Corregir joins de cardinalidad inesperada y filtros tardíos evitables.
3. Revisar concurrencia y warehouse compartido por cargas distintas.
4. Probar un warehouse de mayor tamaño si el perfil muestra que compute/memoria son el límite.
5. Evaluar QAS únicamente si la consulta y el workload son elegibles.

Un spill remoto suele ser más preocupante que uno local; no es una instrucción automática de “duplicar el tamaño del warehouse”.

### Colas y administración de cargas de trabajo

Las colas pueden aparecer cuando muchas consultas compiten por capacidad, cuando un warehouse debe aprovisionar/reanudar, o por límites y configuración de la carga.

- Agrupa cargas de trabajo similares y separa workloads con perfiles de concurrencia distintos cuando necesiten aislamiento.
- Si la causa es concurrencia, evalúa escalado horizontal/multicluster o un warehouse separado, no solo aumentar el tamaño del cluster.
- Si una consulta individual requiere más compute, un warehouse mayor puede ayudar al escalar verticalmente.
- Considera horarios, límites y tiempos de suspensión/reanudación; revisa siempre costo frente a la mejora observada.

### Workload management

Separar ETL, BI interactivo y exploración ad hoc puede evitar que una clase de trabajo afecte a otra. El diseño debe responder a métricas reales: concurrencia, tamaño de consulta, tolerancia a cola y ventanas de ejecución.

| Síntoma dominante | Palanca que conviene evaluar |
|---|---|
| Consultas individuales pesadas, poca concurrencia | Tamaño vertical del warehouse y optimización de la consulta. |
| Muchas consultas simultáneas, buena ejecución individual | Escalado horizontal/multicluster o separación de workloads. |
| ETL retrasa dashboards | Warehouses o políticas/workloads separados, más programación. |
| Consultas repetidas idénticas | Cache de resultados y reducción de ejecuciones redundantes. |

Buenas prácticas complementarias:

- Agrupa workloads similares para dimensionarlos y observar su comportamiento de forma consistente; separar cada consulta en un warehouse distinto puede reducir reutilización de la caché local.
- Usa `QUERY_TAG` para atribuir consultas a aplicaciones, equipos o procesos.
- Evalúa `STATEMENT_TIMEOUT_IN_SECONDS` para limitar consultas de larga duración y `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` para acotar espera en cola.
- `MAX_CONCURRENCY_LEVEL` afecta cuántas consultas procesa simultáneamente el warehouse; cambiarlo implica un compromiso entre concurrencia y recursos por consulta. Mide antes y después, y verifica el alcance del parámetro en la documentación vigente.

---

## 4.2 Optimizar consultas

### Permisos por servicio de optimización

| Funcionalidad | Permisos principales |
|---|---|
| **Query Profile / Query History** | Permisos de monitoreo sobre la cuenta/warehouse y acceso a las vistas o funciones de historial habilitadas. |
| **Query Acceleration Service** | Privilegios para modificar el warehouse y habilitar `ENABLE_QUERY_ACCELERATION`; el rol que consulta solo necesita acceso normal a sus objetos. |
| **Search Optimization Service** | Privilegio `ADD SEARCH OPTIMIZATION` sobre la tabla y acceso/privilegios de administración que permita crear y mantener la estructura. |
| **Clustering / Automatic Clustering** | Privilegio para alterar la tabla y aplicar el clustering key; mantenimiento serverless sujeto a permisos y edición/configuración. |
| **Materialized view** | `CREATE MATERIALIZED VIEW` en el schema y acceso de lectura a los objetos base; puede requerir warehouse o cómputo serverless según el refresco. |
| **Views estándar** | `CREATE VIEW` en el schema y privilegios de lectura sobre las tablas referenciadas. |
| **User-defined SQL/Python functions** | `CREATE FUNCTION` y permisos sobre los objetos o paquetes usados; los UDF deben satisfacer las restricciones de edición y lenguaje. |
| **Stored procedures** | `CREATE PROCEDURE` en el schema y, según owner/caller rights, privilegios sobre warehouse y objetos ejecutados dentro del procedimiento. |

### Técnicas SQL básicas antes de servicios especializados

Antes de habilitar servicios o agregar clustering:

- Selecciona solo las columnas necesarias y filtra con anticipación cuando no cambie la semántica.
- Revisa los predicados y la cantidad de particiones/bytes escaneados.
- Confirma que los joins representan la relación y granularidad buscadas.
- Evita sorts, ventanas o agregaciones sobre filas que podrían haberse reducido antes.
- Analiza consultas repetidas y distingue costo de una ejecución individual del costo acumulado por alta frecuencia.

El optimizador de Snowflake puede reordenar y transformar planes. No asumas que reescribir una consulta en más líneas o dividirla en CTE garantiza mejor rendimiento; compara perfiles con resultados equivalentes.

### Query Acceleration Service (QAS)

QAS puede descargar en compute serverless partes elegibles de ciertas consultas, como grandes scans y algunos filtros, agregaciones o joins. Puede ser útil ante consultas con trabajo paralelizable e impredecible, sin sobredimensionar permanentemente el warehouse.

```sql
ALTER WAREHOUSE ANALYTICS_WH
  SET ENABLE_QUERY_ACCELERATION = TRUE
      QUERY_ACCELERATION_MAX_SCALE_FACTOR = 4;
```

- Es un servicio opcional; disponibilidad y requisitos pueden depender de la edición/configuración vigente.
- Puede generar consumo serverless adicional cuando se usa; no es “aceleración gratis”.
- No todas las consultas se aceleran. Confirma elegibilidad, beneficio y costo con Query Profile e historial.
- No es una solución universal para falta de pruning, joins mal formados o cualquier consulta lenta.
- Configurarlo requiere el privilegio apropiado para modificar el warehouse; operar/reanudarlo no basta.
- `QUERY_ACCELERATION_MAX_SCALE_FACTOR` limita cuánto compute adicional puede usar QAS en relación con el warehouse. El valor `0` se documenta como ilimitado; confirma el valor por defecto y los límites vigentes antes de fijarlo.
- QAS no es la palanca principal para resolver colas por concurrencia (evalúa multicluster/aislamiento) ni garantiza eliminar spills.

La elegibilidad depende del plan y de los patrones soportados por Snowflake. Los scans grandes con filtros selectivos o agregaciones son ejemplos para evaluar, no una garantía; consultas dominadas por joins/sorts, scans pequeños o expresiones no compatibles pueden no beneficiarse. No descartes ni habilites QAS basándote únicamente en una regla memorizada: comprueba la elegibilidad y el resultado medido.

```sql
SELECT SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>');

SELECT QUERY_ID, ELIGIBLE_QUERY_ACCELERATION_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE
WHERE WAREHOUSE_NAME = 'ADHOC_WH'
ORDER BY ELIGIBLE_QUERY_ACCELERATION_TIME DESC;
```

### Search Optimization Service (SOS)

SOS mantiene una estructura de acceso para ayudar a resolver búsquedas selectivas sobre tablas grandes sin escanear todas las microparticiones. Suele ser más relevante para consultas que buscan pocos registros o valores concretos; no está diseñado como acelerador general de scans que necesitan leer la mayor parte de la tabla.

```sql
ALTER TABLE SALES_DB.ANALYTICS.CUSTOMERS
  ADD SEARCH OPTIMIZATION ON EQUALITY(CUSTOMER_ID);
```

- Puede beneficiar búsquedas selectivas compatibles, según columnas y patrones de consulta.
- Mantener la estructura implica almacenamiento y compute/costo de servicio.
- La configuración no garantiza que toda consulta vaya a usar la optimización; inspecciona el perfil y mide antes/después.
- Evalúa si la frecuencia y latencia de las consultas justifican el costo de mantenimiento.

**Regla de elección:** si una consulta devuelve una fracción pequeña de filas por igualdad/búsqueda selectiva, evalúa SOS; si el problema es paralelizar scans grandes elegibles, evalúa QAS; si las mismas consultas analíticas se repiten con resultados agregados, considera materialización.

### Clustering keys y Automatic Clustering

El clustering describe cómo se agrupan físicamente los datos en microparticiones. Una **clustering key** define expresiones/columnas que Snowflake puede usar para organizar una tabla grande cuando el orden natural de carga no favorece las consultas importantes.

```sql
ALTER TABLE SALES_DB.ANALYTICS.ORDERS
  CLUSTER BY (ORDER_DATE, REGION);

SELECT SYSTEM$CLUSTERING_INFORMATION(
  'SALES_DB.ANALYTICS.ORDERS',
  '(ORDER_DATE, REGION)'
);
```

- Busca columnas usadas de forma frecuente en filtros selectivos, rangos, agrupaciones o joins relevantes.
- Columnas usadas frecuentemente en filtros selectivos o predicados combinados son candidatas recomendables.
- No descartes o elijas una columna solo por su cardinalidad. Revisa el patrón real de consultas y la distribución física.
- Un `VARIANT` completo no es automáticamente una buena clave; una expresión sobre una ruta semiestructurada puede ser más representativa si se usa en filtros.
- No añadas una clave por defecto a cada tabla. Tablas pequeñas o consultas que leen todo pueden no beneficiarse.
- Una clave mal elegida o demasiado compleja puede aumentar costo de mantenimiento sin mejorar los scans.
- **Automatic Clustering** puede reorganizar microparticiones para mantener el clustering, usando compute serverless con costo asociado.
- Mide clustering y pruning con consultas representativas; la profundidad no sustituye la prueba con el perfil real.

Funciones útiles para inspección:

```sql
SELECT SYSTEM$CLUSTERING_DEPTH(
  'SALES_DB.ANALYTICS.ORDERS',
  '(ORDER_DATE, REGION)'
);
```

### Materialized Views

Una **materialized view** guarda físicamente el resultado precomputado de una consulta compatible y Snowflake la mantiene conforme cambian los datos base. Puede acelerar consultas repetidas que se benefician de ese resultado, a cambio de almacenamiento y mantenimiento.

```sql
CREATE MATERIALIZED VIEW SALES_DB.ANALYTICS.DAILY_SALES_MV AS
SELECT
  ORDER_DATE,
  REGION,
  SUM(AMOUNT) AS TOTAL_AMOUNT
FROM SALES_DB.ANALYTICS.ORDERS
GROUP BY ORDER_DATE, REGION;
```

- Es útil cuando varias consultas repiten una transformación o agregación compatible y costosa.
- Consume almacenamiento y requiere mantenimiento; no equivale a una vista estándar, que normalmente solo almacena la definición de consulta.
- Tiene restricciones de definición y uso; no todas las consultas pueden materializarse ni todas las consultas consumidoras se beneficiarán automáticamente.
- Comprueba la elegibilidad, el perfil y el costo total antes de adoptarla.

| Recurso | Problema al que apunta | Costo/consideración |
|---|---|---|
| **QAS** | Trabajo elegible y paralelizable de consultas, p. ej., scans grandes. | Compute serverless adicional; no aplica a toda consulta. |
| **SOS** | Búsquedas selectivas sobre una tabla grande. | Mantenimiento/almacenamiento de la estructura de búsqueda. |
| **Clustering** | Pruning deficiente por organización física poco favorable. | Reorganización/mantenimiento; Automatic Clustering consume compute. |
| **Materialized View** | Consultas repetidas que pueden reutilizar resultados precomputados. | Almacenamiento y mantenimiento de la vista. |

#### Comparación para elegir una optimización

| Opción | Se configura en | Mejor encaje | Costos/telemetría que conviene revisar |
|---|---|---|---|
| **QAS** | Warehouse | Acelerar trabajo elegible y paralelizable de una consulta. | Compute serverless; `QUERY_ACCELERATION_HISTORY`; estimación con `SYSTEM$ESTIMATE_QUERY_ACCELERATION` y elegibilidad en `QUERY_ACCELERATION_ELIGIBLE`. |
| **SOS** | Tabla/columnas | Búsquedas selectivas, por ejemplo igualdad o ciertos patrones de texto, VARIANT y geoespaciales soportados. | Estructura de búsqueda y mantenimiento; `SEARCH_OPTIMIZATION_HISTORY`; estimación con `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS`. |
| **Clustering / Automatic Clustering** | Tabla | Mejorar pruning para patrones repetidos de filtros/rangos cuando la organización física lo justifica. | Mantenimiento/reclustering; `AUTOMATIC_CLUSTERING_HISTORY`; inspección con `SYSTEM$CLUSTERING_INFORMATION`. |
| **Materialized View** | Objeto separado | Proyecciones o agregaciones repetidas y compatibles sobre una tabla base. | Almacenamiento y refresco; `MATERIALIZED_VIEW_REFRESH_HISTORY`. |

La disponibilidad por edición, requisitos de configuración y privilegios difieren entre servicios y pueden cambiar. Como orientación de examen, SOS, QAS y Materialized Views suelen asociarse a Enterprise o superior; las capacidades de clustering no equivalen a que Automatic Clustering esté incluido en cualquier edición. Verifica edición, grants y costos en la guía vigente antes de implementarlos. En todos los casos, habilitar una función no garantiza que el optimizador la use ni que el costo total disminuya.

---

## 4.3 Cachés de Snowflake

| Caché | Qué conserva | ¿Necesita warehouse activo al responder? | Qué recordar |
|---|---|---|---|
| **Metadata Cache** | Metadata y estadísticas de objetos/microparticiones, útiles para planificar y hacer pruning. | No depende de la caché local de un warehouse. | Ayuda a decidir qué leer; no es el resultado de la consulta. |
| **Query Result Cache** | Resultado de una consulta elegible ya ejecutada. | Puede responder sin warehouse activo. | Reutiliza el resultado si los datos, permisos y condiciones siguen siendo elegibles. |
| **Warehouse Cache** (data/local disk cache) | Datos recientemente leídos, en la caché local del warehouse. | Sí: pertenece al warehouse. | Se pierde al suspender el warehouse y no se comparte como caché local entre warehouses distintos. |

### Query Result Cache

El resultado de una consulta elegible puede reutilizarse durante su ventana de validez, normalmente hasta 24 horas. Una consulta que vuelve a reutilizarse puede extender la ventana, sujeta al límite máximo de retención documentado por Snowflake (hasta 31 días desde la ejecución original en el comportamiento descrito actualmente). Una repetición puede evitar compute de warehouse mientras se devuelve un resultado todavía válido.

La reutilización depende de elegibilidad, no solo de que el texto “se parezca”:

- La consulta debe coincidir para ser candidata a reutilizar el resultado; que dos consultas sean semánticamente parecidas no garantiza un hit.
- Los objetos subyacentes no deben haber cambiado de forma que invalide ese resultado.
- Los privilegios/rol deben permitir acceder a los mismos datos.
- Funciones no deterministas, cambios de contexto u otras condiciones pueden impedir reutilización.

**No memorices “misma query = siempre cache hit”**: revisa condiciones de elegibilidad y el indicador de cache en el historial/perfil.

### Warehouse Cache

Es una caché local de datos leídos recientemente por el warehouse. Acelera consultas repetidas que vuelven a leer datos similares mientras el warehouse permanece activo.

- Está vinculada al warehouse que la llenó; no es una caché compartida global entre warehouses.
- Al suspender el warehouse, la caché local se descarta.
- Mantener un warehouse activo puede conservarla, pero implica costo de cómputo mientras está activo.

**Pregunta clásica:** “¿Qué caché se pierde al suspender un warehouse?” → **Warehouse Cache**.

### Metadata Cache

Snowflake mantiene metadata sobre objetos, particiones y estadísticas que permite planificar consultas y descartar datos innecesarios. No es el SSD del warehouse ni un conjunto de resultados previamente calculados.

**Pregunta clásica:** “¿Qué mecanismo ayuda al pruning sin depender del warehouse activo?” → **Metadata y estadísticas de microparticiones**, no Warehouse Cache.

---

## 4.4 Transformación de datos

### Structured, semi-structured y unstructured

| Tipo | Forma usual | Trabajo en Snowflake |
|---|---|---|
| **Structured** | Tablas con columnas y tipos definidos. | SQL relacional, joins, filtros, agregaciones y ventanas. |
| **Semi-structured** | JSON, Avro, Parquet, ORC o XML con estructura flexible/anidada. | Cargar en `VARIANT`, extraer/castear rutas y expandir arrays con `FLATTEN`. |
| **Unstructured** | PDFs, imágenes, audio o video. | Mantener archivos en stages y acceder/procesarlos con funciones/servicios compatibles; el archivo no se vuelve una tabla relacional automáticamente. |

Para semi-estructurados:

```sql
SELECT
  RAW:event_type::STRING AS EVENT_TYPE,
  RAW:customer.id::NUMBER AS CUSTOMER_ID
FROM SALES_DB.RAW.EVENTS;
```

`FLATTEN` convierte elementos de un array/objeto en filas para analizarlos relacionalmente:

```sql
SELECT
  E.RAW:event_id::STRING AS EVENT_ID,
  ITEM.VALUE:product_id::NUMBER AS PRODUCT_ID,
  ITEM.VALUE:quantity::NUMBER AS QUANTITY
FROM SALES_DB.RAW.EVENTS AS E,
LATERAL FLATTEN(INPUT => E.RAW:items) AS ITEM;
```

Usa rutas y casts explícitos para exponer un esquema estable. Los datos no estructurados suelen requerir una etapa previa de lectura/extracción; no los confundas con `VARIANT`, que representa datos semiestructurados.

### Agregaciones exactas y aproximadas

Las agregaciones reducen varias filas a resultados por grupo. `GROUP BY` define la granularidad de salida; `HAVING` filtra grupos después de agregar.

```sql
SELECT
  REGION,
  COUNT(*) AS ORDER_COUNT,
  SUM(AMOUNT) AS TOTAL_SALES,
  AVG(AMOUNT) AS AVG_SALE
FROM SALES_DB.ANALYTICS.ORDERS
WHERE ORDER_DATE >= '2026-01-01'
GROUP BY REGION
HAVING SUM(AMOUNT) > 10000;
```

#### `LISTAGG`

`LISTAGG` concatena los valores de varias filas en una cadena, opcionalmente separados por un delimitador. Se usa con `GROUP BY` cuando se necesita una lista de valores por grupo; no suma valores numéricos ni conserva cada valor como una fila independiente.

```sql
SELECT
  CATEGORY,
  LISTAGG(PRODUCT_NAME, ', ')
    WITHIN GROUP (ORDER BY PRODUCT_NAME) AS PRODUCT_LIST
FROM SALES_DB.ANALYTICS.PRODUCTS
GROUP BY CATEGORY;
```

- `', '` es el delimitador insertado entre los valores.
- `WITHIN GROUP (ORDER BY ...)` define el orden de los elementos concatenados; no es el orden de las filas finales de la consulta.
- Los valores `NULL` de la expresión se omiten.
- Se puede usar `LISTAGG(DISTINCT PRODUCT_NAME, ', ')` si el requisito es eliminar duplicados; especifica el orden que deseas para la lista.

Para análisis exploratorio de alto volumen, algunas funciones aproximadas pueden reducir tiempo/recursos a cambio de un resultado estimado:

| Función/familia | Uso |
|---|---|
| `APPROX_COUNT_DISTINCT(expr)` | Estimar cantidad de valores distintos; alternativa cuando no se requiere exactitud de `COUNT(DISTINCT ...)`. |
| `APPROX_PERCENTILE(expr, p)` | Estimar un percentil; útil en análisis de distribución donde la aproximación es aceptable. |
| `APPROX_TOP_K(expr)` | Estimar los valores más frecuentes (si está disponible para el uso/configuración esperados). |
| `MINHASH` / estimación de similitud | Técnica de firma/resumen para comparar conjuntos de forma aproximada; tema complementario, no reemplaza una intersección exacta. |

No uses aproximaciones para métricas financieras o reglas que exigen exactitud sin aprobación explícita. Verifica la función y sus límites en la documentación vigente.

### Funciones de ventana

Una función de ventana calcula sobre un conjunto de filas relacionadas sin colapsarlas en una fila por grupo. `PARTITION BY` define grupos de cálculo; `ORDER BY` define el orden dentro de cada grupo.

| Familia | Ejemplos | Uso |
|---|---|---|
| Ranking | `ROW_NUMBER`, `RANK`, `DENSE_RANK` | Numerar/ordenar filas dentro de cada grupo. |
| Navegación | `LAG`, `LEAD` | Comparar una fila con una fila anterior o posterior. |
| Valor de ventana | `FIRST_VALUE`, `LAST_VALUE` | Obtener un valor del marco/orden de filas definido. |
| Agregación de ventana | `SUM(...) OVER (...)`, `AVG(...) OVER (...)` | Calcular acumulados/promedios conservando detalle de filas. |

```sql
SELECT
  CUSTOMER_ID,
  ORDER_ID,
  ORDER_DATE,
  ROW_NUMBER() OVER (
    PARTITION BY CUSTOMER_ID
    ORDER BY ORDER_DATE DESC, ORDER_ID DESC
  ) AS RN
FROM SALES_DB.ANALYTICS.ORDERS
QUALIFY RN = 1;
```

`QUALIFY` filtra el resultado de funciones de ventana y evita una subconsulta adicional en muchos patrones. Añade un desempate al `ORDER BY` si necesitas que la selección sea determinista cuando hay fechas iguales.

Diferencias de ranking:

- `ROW_NUMBER()` da un número distinto a cada fila.
- `RANK()` asigna el mismo rango a empates y deja huecos en la secuencia siguiente.
- `DENSE_RANK()` asigna el mismo rango a empates, sin dejar huecos.

### SAMPLE

`SAMPLE`/`TABLESAMPLE` sirve para analizar una muestra, no para garantizar que se procesaron todas las filas. El muestreo por porcentaje produce una fracción aproximada/aleatoria; `ROWS` pide una cantidad de filas.

```sql
-- Muestra por porcentaje de filas.
SELECT *
FROM SALES_DB.ANALYTICS.ORDERS
SAMPLE (10);

-- Muestra por cantidad de filas.
SELECT *
FROM SALES_DB.ANALYTICS.ORDERS
SAMPLE (100 ROWS);
```

Puedes usar una semilla cuando corresponda para hacer una muestra reproducible conforme a la semántica soportada. Una muestra no sustituye un cálculo exacto de producción.

### PIVOT y UNPIVOT

- **`PIVOT`** transforma valores de una columna en columnas de salida y agrega otra columna.
- **`UNPIVOT`** convierte varias columnas en pares de nombre/valor en filas.

```sql
SELECT *
FROM SALES_DB.ANALYTICS.MONTHLY_SALES
PIVOT (
  SUM(AMOUNT)
  FOR MONTH_NAME IN ('JAN', 'FEB', 'MAR')
);
```

```sql
SELECT REGION, MONTH_NAME, AMOUNT
FROM SALES_DB.ANALYTICS.MONTHLY_SALES_WIDE
UNPIVOT (
  AMOUNT FOR MONTH_NAME IN (JAN, FEB, MAR)
);
```

Los valores de `PIVOT ... IN (...)` determinan las columnas de salida en SQL estático; para valores desconocidos o cambiantes, se necesita una estrategia dinámica (por ejemplo, SQL dinámico).

### CTE y expresiones reutilizables

Una CTE (`WITH`) da nombre a un resultado intermedio y mejora la legibilidad/modularidad. No garantiza por sí sola que Snowflake materialice o acelere el resultado; revisa el plan y evita repetir transformaciones innecesarias.

```sql
WITH RECENT_ORDERS AS (
  SELECT CUSTOMER_ID, ORDER_DATE, AMOUNT
  FROM SALES_DB.ANALYTICS.ORDERS
  WHERE ORDER_DATE >= DATEADD('day', -30, CURRENT_DATE())
)
SELECT CUSTOMER_ID, SUM(AMOUNT) AS SALES_30D
FROM RECENT_ORDERS
GROUP BY CUSTOMER_ID;
```

### Funciones definidas por usuario y procedimientos

Como referencia complementaria:

- Una **UDF escalar** devuelve un valor por cada invocación/fila procesada; se usa dentro de expresiones SQL.
- Una **UDF tabular** devuelve un conjunto de filas y puede participar en `FROM`.
- Un **stored procedure** ejecuta lógica/procedimientos con control de flujo y puede orquestar varias sentencias; no es sinónimo de una UDF.

Son conceptos relacionados con transformación/desarrollo, pero para el objetivo 4 prioriza la lectura del plan, la elección de optimización y las funciones de ventana/agregación especificadas en la guía.

---

## Guía de decisión rápida

| Síntoma o necesidad | Qué evaluar |
|---|---|
| Profile indica `Filter` tardío o pocas particiones podadas | Predicados, tipos, transformaciones de columna y ubicación del filtro. |
| Consulta lee casi toda la tabla aunque usa un filtro | Pruning, selectividad, microparticiones y posible clustering. |
| Búsqueda selectiva de pocos valores en tabla grande | Search Optimization Service, si el patrón es compatible. |
| Scan grande y trabajo paralelizable en consulta elegible | Query Acceleration Service. |
| Join genera muchas filas inesperadas | Cardinalidad, duplicados y predicado del join. |
| Spill elevado | Volumen intermedio, joins/sorts/agregaciones, concurrencia y memoria disponible. |
| Consultas esperando en cola | Concurrencia, tamaño de cluster, multicluster y separación de workloads. |
| Consultas agregadas repetitivas | Materialized View, tras comparar ahorro con mantenimiento/almacenamiento. |
| Repetición elegible de la misma consulta | Query Result Cache. |
| Relectura de datos recientes en el mismo warehouse activo | Warehouse Cache. |
| Derivar el último registro por entidad | Función de ventana (`ROW_NUMBER`) y `QUALIFY`. |
| Tiempo elevado en `TRANSACTION_BLOCKED_TIME` | Bloqueos/transacciones concurrentes; no escalar warehouse como primera respuesta. |

## Confusiones frecuentes del examen

1. **Query History y Query Profile no son equivalentes:** historial identifica consultas; perfil explica sus operadores y ejecución.
2. **Particiones escaneadas no son un veredicto aislado:** depende de cuántas necesita realmente la consulta.
3. **Spill local y remoto son síntomas de presión de recursos/intermedios:** revisa el plan antes de aumentar warehouse.
4. **Cola no siempre significa warehouse pequeño:** puede ser concurrencia, aprovisionamiento o configuración de workload.
5. **QAS no es SOS:** QAS acelera partes elegibles de consultas; SOS apunta a búsquedas selectivas.
6. **Clustering no es una optimización gratis:** Automatic Clustering implica mantenimiento y costo serverless.
7. **Materialized View no es una vista estándar:** almacena resultados y cuesta mantenerlos.
8. **Result Cache no es Warehouse Cache:** el resultado elegible puede servirse sin warehouse; la caché local pertenece al warehouse y se pierde al suspenderlo.
9. **Metadata Cache no es una cache de resultados:** ayuda con metadata/pruning, no devuelve filas ya calculadas.
10. **Funciones aproximadas no garantizan exactitud:** úsalas solo si toleras estimación.
11. **Ventanas conservan filas; agregaciones con `GROUP BY` las colapsan:** elige según la granularidad de salida requerida.
12. **`QUALIFY` filtra ventanas:** no reemplaza `WHERE` para filtrar filas antes de las ventanas.
13. **QAS no es un acelerador universal:** mide elegibilidad, beneficio y costo; para concurrencia, evalúa multicluster o separación de cargas.
14. **Un `JoinFilter` no es lo mismo que un join explosivo:** inspecciona el número de filas de entrada y salida del operador `Join`.
15. **Tiempo en cola no siempre es tiempo de ejecución:** separa aprovisionamiento, sobrecarga, reparación y bloqueos antes de elegir una solución.

## Hoja de memorización

- **Evaluar:** Query History → Query Profile → operador/señal → hipótesis → validar cambio con métricas.
- **Tiempos:** `EXECUTION_TIME` = ejecutar; `QUEUED_OVERLOAD_TIME` = concurrencia; `QUEUED_PROVISIONING_TIME` = aprovisionamiento; `TRANSACTION_BLOCKED_TIME` = bloqueo.
- **Spill:** local/remoto = datos intermedios fuera de memoria; encuentra el operador antes de cambiar tamaño.
- **Pruning:** menos particiones/bytes leídos es mejor solo si la consulta no necesita todo el conjunto.
- **Join explosivo:** comprueba claves, duplicados, cardinalidad y filas de entrada/salida.
- **Optimizar:** QAS = scans paralelizables elegibles; SOS = búsquedas selectivas; clustering = organización física/pruning; MV = resultado precomputado.
- **Elegir el historial:** Information Schema = reciente/baja latencia; Account Usage = mayor retención/latencia; las ventanas exactas dependen de la documentación vigente.
- **Cachés:** Metadata = estadísticas; Result = salida reutilizable sin warehouse; Warehouse = datos locales, se pierde al suspender.
- **Transformar:** agregación reduce filas; ventana conserva detalle; `QUALIFY` filtra el resultado de ventanas.

## Repaso rápido

- **Aplicación:** el Query Profile muestra un join cuya salida contiene muchas más filas que ambas entradas. ¿Qué investigarías primero?
  - **Respuesta esperada:** cardinalidad/granularidad, claves y duplicados en ambos lados, condición del join y filtros; no aplicar `DISTINCT` a ciegas.
- **Aplicación:** una consulta muestra un `TRANSACTION_BLOCKED_TIME` alto y poco tiempo de ejecución. ¿Qué cambiarías primero?
  - **Respuesta esperada:** investigar transacciones/bloqueos concurrentes sobre los objetos; un warehouse mayor o multicluster no elimina el bloqueo.
- **Aplicación:** una consulta escanea pocas filas pero lee muchísimas particiones de una tabla grande por búsqueda de igualdad. ¿Qué servicio podrías evaluar?
  - **Respuesta esperada:** Search Optimization Service, si el patrón y los predicados son compatibles; confirmar beneficio/costo con el perfil.
- **Aplicación:** eventos de BI repiten consultas y deben poder obtener resultados sin warehouse activo. ¿Qué caché importa?
  - **Respuesta esperada:** Query Result Cache, si el resultado sigue siendo elegible; Warehouse Cache no sirve sin warehouse activo.
- **Recuerdo:** ¿qué diferencia hay entre `RANK()` y `DENSE_RANK()` cuando hay empates?
  - **Respuesta esperada:** ambos asignan igual rango a empates; `RANK()` deja huecos y `DENSE_RANK()` no.
- **Aplicación:** quieres mostrar solo la compra más reciente por cliente sin colapsar las filas de otros clientes. ¿Qué patrón SQL considerarías?
  - **Respuesta esperada:** `ROW_NUMBER() OVER (PARTITION BY CUSTOMER_ID ORDER BY ORDER_DATE DESC, ORDER_ID DESC)` y `QUALIFY ... = 1`.

## Fuentes integradas

- [Guía de estudio SnowPro Core C03 (PDF)](./SnowProCoreStudyGuideC03_ESP%20(1).pdf)
- [Apuntes snowflake dominio 4 (DOCX)](./snowflake%20dominio%204.docx)
- [notes.md](./notes.md)
- [Complemento falta_modulo_4.md](./falta_modulo_4.md) (integrado selectivamente; retenciones, latencias, ediciones, elegibilidad y costos pueden cambiar y deben verificarse en documentación vigente).


| 5 | **A** | Una función sobre la columna filtrada impide el pruning. Un rango sobre la columna sin transformar lo recupera. B también aplica funciones sobre la columna. |

| 23 | **B** | La salida de `SHOW` en `RESULT_SCAN` tiene columnas en **minúscula**, que se escriben entre comillas dobles. Sin comillas, Snowflake las pasa a mayúscula y no las encuentra. |
Las columnas devueltas por los comandos SHOW aparecen con nombres sensibles al caso y normalmente deben referenciarse entre comillas dobles, por ejemplo:

| 24 | **D** | `COUNT(*)` sin filtro y `MIN`/`MAX` sobre columnas numéricas o de fecha se resuelven con metadatos. Un `WHERE`, `AVG` o `COUNT DISTINCT` requieren leer los datos. |

| 29 | **C, E** | El null de JSON es un **valor VARIANT**, no un NULL de SQL. `IS_NULL_VALUE()` lo detecta. Una clave inexistente devuelve un NULL de SQL. |
| 30 | **D** | Al expandir un **objeto**, FLATTEN devuelve el nombre en `KEY` y el valor en `VALUE`. `INDEX` es para arrays. |

Truco para memorizar
Existe la clave → IS_NULL_VALUE()
No existe la clave → IS NULL

| 31 | **B** | `OUTER => TRUE` conserva las filas con arrays vacíos o NULL, como un LEFT JOIN. |
| 32 | **C** | Un FLATTEN encadenado: el segundo recibe `i.value:tags` del primero. |
| 33 | **A** | `RECURSIVE => TRUE` recorre todos los niveles, y `PATH` da la ruta completa de cada elemento. Sin `RECURSIVE` solo se expande el primer nivel. |
| 34 | **D** | `TRY_PARSE_JSON` devuelve NULL en lugar de fallar, así se procesa todo y se pueden encontrar las filas inválidas. |
| 35 | **B** | `OBJECT_CONSTRUCT` **omite** las claves con valor NULL; `OBJECT_CONSTRUCT_KEEP_NULL` las conserva. |
| 36 | **A, D** | `ARRAY_AGG` → ARRAY; `LISTAGG` → VARCHAR. Las dos admiten `WITHIN GROUP (ORDER BY ...)`. |
| 38 | **B, C** | Scoped URL = temporal, con los privilegios de quien la genera. Prefirmada = `expiration_time` en segundos y sin autenticación (en stages internos requiere SSE). File URL = permanente y requiere privilegios. |
| 39 | **D** | Dentro de una UDF o un procedimiento, los archivos se leen con `SnowflakeFile.open()` a partir de una URL de archivo. |
| 40 | **A** | Las funciones que leen archivos de stages internos requieren el cifrado **`SNOWFLAKE_SSE`**. El cifrado por defecto (`SNOWFLAKE_FULL`) no sirve. |

Sí. Estas cuatro funcionalidades están relacionadas porque permiten generar agregaciones en múltiples niveles en una sola consulta, evitando escribir varios GROUP BY y combinar resultados con UNION ALL.

1. GROUP BY ROLLUP

ROLLUP genera subtotales siguiendo una jerarquía de izquierda a derecha.

Sintaxis
SQL
SELECT region,
country,
SUM(sales)
FROM sales
GROUP BY ROLLUP(region, country);
 

Equivale a:

SQL
GROUPING SETS (
(region, country),
(region),
()
)
Ejemplo

Tabla:

REGION	COUNTRY	SALES
Americas	USA	100
Americas	Canada	50
Europe	Spain	80
Europe	France	70

Consulta:

SQL
SELECT region,
country,
SUM(sales) total_sales
FROM sales
GROUP BY ROLLUP(region, country)
ORDER BY 1,2;

Resultado:

REGION	COUNTRY	TOTAL_SALES
Americas	Canada	50
Americas	USA	100
Americas	NULL	150
Europe	France	70
Europe	Spain	80
Europe	NULL	150
NULL	NULL	300
Interpretación
Plain Text
Region + Country → detalle
Region → subtotal
() → total general
 

El orden importa:

SQL
ROLLUP(region, country)

No es igual a:

SQL
ROLLUP(country, region)

porque la jerarquía cambia.

2. GROUP BY CUBE

CUBE calcula todas las combinaciones posibles de agregación.

Sintaxis
SQL
GROUP BY CUBE(region, country)

Con 2 columnas genera:

SQL
GROUPING SETS (
(region,country),
(region),
(country),
()
)
Ejemplo
SQL
SELECT region,
country,
SUM(sales)
FROM sales
GROUP BY CUBE(region, country);
 

Resultado conceptual:

REGION	COUNTRY	SUM
Americas	USA	100
Americas	Canada	50
Europe	Spain	80
Europe	France	70
Americas	NULL	150
Europe	NULL	150
NULL	USA	100
NULL	Canada	50
NULL	Spain	80
NULL	France	70
NULL	NULL	300
Cantidad de agrupaciones

Para N columnas:

Plain Text
CUBE = 2^N grouping sets

Ejemplos:

Columnas	Sets
2	4
3	8
4	16
5	32

Por eso puede crecer muy rápido.

3. GROUPING SETS

Es la forma más flexible.

Permite definir exactamente qué agrupaciones quieres.

Sintaxis
SQL
GROUP BY GROUPING SETS (
(region, country),
(region),
()
)
Ejemplo

Supongamos que quieres:

detalle por región y país
subtotal por región
total general

pero NO subtotal por país.

Entonces:

SQL
SELECT region,
country,
SUM(sales)
FROM sales
GROUP BY GROUPING SETS (
(region,country),
(region),
()
);

Es exactamente equivalente al ROLLUP anterior.

Otro ejemplo:

SQL
GROUP BY GROUPING SETS(
(region),
(product),
()
)
 

Genera:

Plain Text
ventas por región
ventas por producto
total general

sin generar ninguna combinación extra.

4. Función GROUPING

Aquí aparece un problema.

Cuando usas ROLLUP/CUBE/GROUPING SETS, Snowflake introduce valores NULL para representar subtotales.

Pero:

SQL
NULL

puede significar dos cosas:

el dato realmente era NULL
es una fila agregada por ROLLUP/CUBE

Para distinguirlos se usa GROUPING().

Sintaxis
SQL
GROUPING(columna)

Retorna:

Valor	Significado
0	Columna presente en el grupo
1	Columna agregada por ROLLUP/CUBE
Ejemplo
SQL
SELECT region,
country,
SUM(sales),
GROUPING(region) AS g_region,
GROUPING(country) AS g_country
FROM sales
GROUP BY ROLLUP(region,country);

Resultado conceptual:

REGION	COUNTRY	SUM	G_REGION	G_COUNTRY
Americas	USA	100	0	0
Americas	Canada	50	0	0
Americas	NULL	150	0	1
Europe	NULL	150	0	1
NULL	NULL	300	1	1
Uso típico

Etiquetar subtotales:

SQL
SELECT
CASE
WHEN GROUPING(region)=1 THEN 'TOTAL'
ELSE region
END AS region_label,
SUM(sales)
FROM sales
GROUP BY ROLLUP(region);

Resultado:

Plain Text
Americas 150
Europe 150
TOTAL 300
Comparación rápida
Función	Qué genera
ROLLUP	Jerarquía de subtotales
CUBE	Todas las combinaciones posibles
GROUPING SETS	Las combinaciones que tú indiques
GROUPING()	Identifica si una fila es subtotal/total
Truco para examen SnowPro

Memoriza:

Plain Text
ROLLUP = jerarquía
CUBE = potencia (2^N combinaciones)
GROUPING SETS = control total
GROUPING() = distinguir filas agregadas

Y una equivalencia muy preguntada:

SQL
GROUP BY ROLLUP(a,b,c)

es igual a:

SQL
GROUP BY GROUPING SETS (
(a,b,c),
(a,b),
(a),
()
)

mientras que

SQL
GROUP BY CUBE(a,b,c)

es igual a:

SQL
GROUP BY GROUPING SETS (
(a,b,c),
(a,b),
(a,c),
(b,c),
(a),
(b),
(c),
()
)

Es decir, ROLLUP genera N+1 agrupaciones, mientras que CUBE genera 2^N agrupaciones, una diferencia muy importante para rendimiento y para preguntas de certificación.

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
 C?

 | 47 | **A** | Con el marco por defecto, `LAST_VALUE` devuelve la fila actual (o la última del grupo de empates). Hay que extender el marco hasta `UNBOUNDED FOLLOWING`. |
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

| 50 | **C** | `LAG(valor, 1, 0)` usa 0 como valor por defecto, e `IGNORE NULLS` salta los nulos. LEAD trae el valor siguiente. |

**Pregunta 51** (4.4 Promedio móvil) [Selección única]
Con **una fila por día** por tienda, hay que calcular el promedio móvil de ventas de los **últimos 7 días, incluido el día actual**.
¿Qué expresión es correcta?
A. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`
B. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN 7 PRECEDING AND CURRENT ROW)`
C. `AVG(ventas) OVER (PARTITION BY tienda)`
D. `AVG(ventas) OVER (PARTITION BY tienda ORDER BY fecha ROWS BETWEEN CURRENT ROW AND 6 FOLLOWING)`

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

**Pregunta 55** (4.4 ASOF JOIN) [Selección única]
Hay que asignar a cada **operación** (con `ts_operacion`) la **cotización vigente** del instrumento: la última cotización con `ts_cotizacion <= ts_operacion`. Un join con desigualdad y `MAX()` genera una explosión de filas.
¿Qué construcción corresponde?
A. `CROSS JOIN` con `QUALIFY`.
B. `LEFT JOIN ... ON o.ts_operacion = c.ts_cotizacion`.
C. `ASOF JOIN cotizaciones c MATCH_CONDITION (o.ts_operacion >= c.ts_cotizacion) ON o.instrumento = c.instrumento`
D. `LATERAL FLATTEN` sobre las cotizaciones.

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



funciona en snowflake
SELECT * EXCLUDE (...)
SELECT * REPLACE (...)
SELECT * RENAME (...)
GROUP BY ALL

count_if()

Una función de tabla devuelve filas y se invoca en el FROM mediante TABLE(...), usando los datos de cada pedido. La opción D no proporciona la sintaxis necesaria para pasarle esa columna.