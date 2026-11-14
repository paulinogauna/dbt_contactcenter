# Módulo 4 — Banco de preguntas ultra-difíciles (Tandas 4 y 5: P61–P100)
## Snowflake SnowPro Core COF-C03 · Dominio 4: Rendimiento, consultas y transformación (21%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---
# TANDA 4 (P61–P80) · Foco: 4.1 Evaluar · 4.2 Optimizar · 4.3 Cachés
---

**Pregunta 61** (4.1 Por dónde empezar en el Query Profile) [Selección única]
Una consulta con 14 operadores tarda 18 minutos, y el ingeniero no sabe por dónde empezar a analizar el Query Profile.
¿Qué panel le indica **rápidamente** qué operadores consumieron la mayor parte del tiempo?
A. Query History, columna `TOTAL_ELAPSED_TIME`.
B. El texto SQL de la consulta.
C. El panel **Most Expensive Nodes**, que ordena los operadores por porcentaje del tiempo total.
D. `SHOW WAREHOUSES`.

---

**Pregunta 62** (4.1 Remote Disk I/O) [Selección única]
Después de reanudar el warehouse por la mañana, la primera ejecución de un tablero muestra en Profile Overview un porcentaje alto de **Remote Disk I/O** y *Percentage scanned from cache* cerca de 0%. La segunda ejecución de consultas parecidas es mucho más rápida, con un porcentaje alto leído desde la caché. No hay volcado a disco.
¿Qué explica la diferencia?
A. En la primera ejecución, el warehouse recién reanudado tenía la **caché local vacía** y leyó los datos del almacenamiento remoto; después, los datos quedaron en el SSD local.
B. La primera consulta volcó datos a almacenamiento remoto.
C. La segunda usó la caché de resultados.
D. Se activó Search Optimization entre las dos.

---

**Pregunta 63** (4.1 Tráfico de red entre nodos) [Selección única]
En el Query Profile de un join entre dos tablas muy grandes, el desglose muestra mucho tiempo en *Network Communication* y una métrica alta de *Bytes sent over the network*.
¿Qué indica?
A. Que el cliente descarga demasiados resultados.
B. Que la caché de resultados está desactivada.
C. Que el warehouse está suspendido.
D. Que hubo mucho **intercambio de datos entre los nodos** del warehouse (por ejemplo, para redistribuir filas en el join). Reducir los datos antes del join (filtros, proyecciones, agregaciones previas) baja ese costo.

---

**Pregunta 64** (4.1 JoinFilter) [Selección única]
En el Query Profile aparece un operador `JoinFilter` antes de un `Join`, que reduce 1.200 millones de filas a 30 millones.
¿Cómo hay que interpretarlo?
A. Es un error del plan, que agrega un filtro innecesario.
B. Es una **optimización** de Snowflake que descarta temprano las filas del lado grande que no pueden coincidir con el otro lado del join.
C. Es el producto cartesiano de las dos tablas.
D. Indica que falta una clustering key.

---

**Pregunta 65** (4.1 Duplicados por join) [Selección única]
Un reporte devuelve totales **inflados**. El Query Profile muestra que el join entre `ventas` (por `producto_id`) y `precios_historicos` produce más filas que `ventas`, porque cada producto tiene varias filas de precio. Un analista propone agregar `DISTINCT` al final.
¿Qué recomendación es correcta?
A. Agregar `DISTINCT`, que corrige el problema y lo hace más rápido.
B. Escalar el warehouse.
C. Corregir la **condición del join** (por ejemplo, unir también por el rango de vigencia del precio o elegir el precio vigente con un `ASOF JOIN` o `QUALIFY`), porque `DISTINCT` oculta el error y suma costo.
D. Activar QAS.

---

**Pregunta 66** (4.1/4.2 Selectividad y técnica) [Selección única]
En una tabla de 25 TB agrupada por `fecha`, la consulta `WHERE estado = 'PENDIENTE'` escanea el 100% de las particiones. `estado` tiene 5 valores posibles y `PENDIENTE` es el **30%** de las filas.
¿Qué conclusión es correcta?
A. La consulta **no es selectiva**: tiene que leer gran parte de la tabla de todos modos. SOS no aporta casi nada para un 30% de las filas; conviene revisar si hace falta filtrar también por fecha, o precalcular (por ejemplo, con una vista materializada).
B. Hay que activar SOS con `EQUALITY(estado)`, que reduce el scan al 30%.
C. Hay que cambiar la clustering key a `estado`.
D. Hay que activar QAS para que deje de escanear.

---

**Pregunta 67** (4.1 Analizar por carga) [Selección única]
FinOps quiere comparar el tiempo de ejecución y el volumen escaneado de los distintos **jobs** que comparten `ETL_WH`, para saber cuál optimizar primero.
¿Qué práctica facilita ese análisis?
A. Crear un warehouse por consulta.
B. Activar QAS en `ETL_WH`.
C. Usar `RESULT_SCAN` en cada job.
D. Que cada job defina un **`QUERY_TAG`** propio, y después agrupar `QUERY_HISTORY` (y `QUERY_ATTRIBUTION_HISTORY`) por esa etiqueta.

---

**Pregunta 68** (4.1 Carga bloqueada) [Selección única]
En `WAREHOUSE_LOAD_HISTORY`, `ETL_WH` muestra valores altos de **`AVG_BLOCKED`** y valores bajos de `AVG_QUEUED_LOAD`.
¿Qué indica y qué conviene revisar?
A. Que falta concurrencia, y conviene multi-cluster.
B. Que hay consultas **bloqueadas por transacciones** (bloqueos sobre las mismas tablas): conviene revisar los DML concurrentes, no el tamaño del warehouse.
C. Que las consultas vuelcan a disco.
D. Que el warehouse está sobredimensionado.

---

**Pregunta 69** (4.2 QAS y tamaño del warehouse) [Seleccione 2 de 5]
Un warehouse `ADHOC_WH` en 2XLARGE se dimensionó así solo por unas pocas consultas enormes por día; el resto de su carga es liviana.
¿Cuáles **dos** afirmaciones son correctas?
A. Con QAS se podría **bajar el tamaño de base** del warehouse (por ejemplo, a MEDIUM) y dejar que el servicio agregue cómputo serverless solo para las consultas grandes y elegibles.
B. QAS reemplaza a multi-cluster para la concurrencia.
C. QAS hace gratis las consultas aceleradas.
D. El costo de QAS es **serverless** y se puede seguir en `QUERY_ACCELERATION_HISTORY`, así que hay que compararlo con el ahorro de tener un warehouse más chico.
E. QAS solo está disponible en warehouses Snowpark-optimized.

---

**Pregunta 70** (4.2 Ver el consumo de QAS) [Selección única]
Después de un mes con QAS activado en tres warehouses, FinOps quiere saber cuántos créditos consumió el servicio por warehouse.
¿Qué vista corresponde?
A. `ACCOUNT_USAGE.QUERY_ACCELERATION_ELIGIBLE`
B. `ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY`
C. `ACCOUNT_USAGE.QUERY_ACCELERATION_HISTORY`
D. `ACCOUNT_USAGE.SEARCH_OPTIMIZATION_HISTORY`

---

**Pregunta 71** (4.2 SOS y tablas con muchos cambios) [Selección única]
Se activa Search Optimization en `EVENTOS`, que recibe **millones de inserts y updates por hora**, para unas pocas búsquedas por semana. A fin de mes, `SEARCH_OPTIMIZATION_HISTORY` muestra un costo muy alto.
¿Qué explica el costo?
A. SOS cobra por cada consulta que lo usa.
B. SOS tiene que **mantener su estructura de búsqueda** con cada cambio de la tabla (cómputo serverless), además de su almacenamiento. Con muchos cambios y pocas consultas, el costo no se justifica.
C. SOS usa el warehouse de la consulta para mantenerse.
D. SOS duplica la tabla cada día.

---

**Pregunta 72** (4.2 SOS sobre toda la tabla) [Selección única]
Un administrador ejecuta `ALTER TABLE clientes ADD SEARCH OPTIMIZATION;`, sin especificar columnas ni métodos.
¿Qué se activa?
A. Los métodos `SUBSTRING` y `GEO` en todas las columnas.
B. Solo la columna de la clave primaria.
C. Nada: hay que especificar columnas.
D. La optimización de búsqueda por **igualdad** en las columnas admitidas de la tabla. Para otros métodos (`SUBSTRING`, `GEO`), o para limitar las columnas, hay que usar `ON ...`.

---

**Pregunta 73** (4.2 Construcción de SOS) [Selección única]
Recién activada la optimización de búsqueda en una tabla de 60 TB, las búsquedas por igualdad todavía no se aceleran.
¿Cómo se sabe si la estructura terminó de construirse?
A. Con `SHOW TABLES` (o `DESCRIBE SEARCH OPTIMIZATION`), revisando la columna **`SEARCH_OPTIMIZATION_PROGRESS`**: el beneficio completo llega cuando el progreso alcanza el 100%.
B. Con `SYSTEM$CLUSTERING_INFORMATION`.
C. Con `SHOW WAREHOUSES`.
D. La construcción es instantánea, así que el problema es otro.

---

**Pregunta 74** (4.2 Búsquedas geoespaciales) [Selección única]
Una app de logística busca miles de veces por hora los puntos de entrega que están **dentro de un polígono**, con `ST_INTERSECTS` sobre una columna `GEOGRAPHY`, en una tabla de 10.000 millones de filas.
¿Qué optimización corresponde?
A. Clustering por `ST_AREA(ubicacion)`.
B. Una vista materializada con `ORDER BY`.
C. `ALTER TABLE entregas ADD SEARCH OPTIMIZATION ON GEO(ubicacion);`
D. Escalar el warehouse a 6XLARGE.

---

**Pregunta 75** (4.2 Clustering en vistas materializadas) [Selección única]
`mv_ventas_dia` agrega ventas por `fecha` y `tienda` y tiene 3.000 millones de filas. Las consultas sobre la vista filtran casi siempre por `tienda` y escanean casi todas sus particiones.
¿Qué opción mejora el pruning **de la vista materializada**?
A. Agregar una clustering key a la **tabla base**, porque la vista no se puede agrupar.
B. Definir una **clustering key en la vista materializada** (por ejemplo, `ALTER MATERIALIZED VIEW mv_ventas_dia CLUSTER BY (tienda);`).
C. Convertirla en una vista estándar.
D. Activar QAS en la vista materializada.

---

**Pregunta 76** (4.2 Estado de las vistas materializadas) [Selección única]
Un ingeniero sospecha que el mantenimiento de una vista materializada va **atrasado** respecto de la tabla base, después de una carga masiva.
¿Qué comando muestra cuánto va atrasada?
A. `DESCRIBE TABLE mv_ventas;`
B. `SELECT * FROM mv_ventas AT (OFFSET => 0);`
C. `SHOW WAREHOUSES;`
D. `SHOW MATERIALIZED VIEWS LIKE 'MV_VENTAS';`, revisando columnas como `behind_by`. Aunque vaya atrasada, las consultas igual devuelven resultados actuales.

---

**Pregunta 77** (4.3 Caché de resultados y roles) [Selección única]
El rol `ANALISTA_A` ejecuta una consulta sobre `ventas`. Un minuto después, un usuario con el rol `ANALISTA_B` (que también tiene `SELECT` sobre `ventas`) ejecuta **exactamente** la misma consulta, y los datos no cambiaron.
¿Puede reutilizar la caché de resultados?
A. Sí: la reutilización requiere que la consulta coincida, que los datos no hayan cambiado y que el rol tenga **los privilegios necesarios** sobre los objetos, cosa que `ANALISTA_B` cumple.
B. No: la caché de resultados es exclusiva del usuario que ejecutó la consulta.
C. No: la caché de resultados es exclusiva del rol que ejecutó la consulta.
D. Solo si los dos usan el mismo warehouse.

---

**Pregunta 78** (4.3 Invalidación de la caché de resultados) [Selección única]
Un tablero consulta `SELECT SUM(monto) FROM ventas WHERE region = 'AR';`. Un proceso inserta 10 filas en `ventas`, todas de `region = 'CL'`. Después se repite la consulta del tablero.
¿Se reutiliza la caché de resultados?
A. Sí, porque las filas nuevas no cumplen el filtro.
B. Sí, si el warehouse sigue encendido.
C. **No**: cualquier cambio en las micro-particiones de una tabla de la consulta invalida su resultado en caché, aunque las filas nuevas no afecten al filtro.
D. Solo si la consulta se ejecuta antes de 5 minutos.

---

**Pregunta 79** (4.3 Comandos sin warehouse) [Selección única]
No hay ningún warehouse encendido en la cuenta.
¿Cuál de estas sentencias se ejecuta igual?
A. `SELECT * FROM ventas LIMIT 1;`
B. `SHOW TABLES IN SCHEMA dw.public;` (y `DESCRIBE TABLE dw.public.ventas;`), porque se resuelven con metadatos en la capa de servicios en la nube.
C. `SELECT AVG(monto) FROM ventas;`
D. `INSERT INTO log VALUES (1);`

---

**Pregunta 80** (4.3 Combinación de cachés) [Seleccione 2 de 5]
Sin cambios en los datos, se ejecuta tres veces la misma consulta en `BI_WH`, que no se suspende en ese lapso:
- 1.ª ejecución: 40 s
- 2.ª ejecución, **idéntica**: 60 ms
- 3.ª ejecución, con `USE_CACHED_RESULT = FALSE`: 9 s

¿Cuáles **dos** afirmaciones son correctas?
A. La 2.ª ejecución leyó todo desde la caché local del warehouse.
B. La 2.ª ejecución usó la **caché de resultados**.
C. La 3.ª ejecución usó la caché de metadatos.
D. Las tres ejecuciones leyeron todo desde el almacenamiento remoto.
E. La 3.ª ejecución no pudo usar la caché de resultados, pero aprovechó la **caché local del warehouse** (los datos ya leídos en la 1.ª ejecución), y por eso tardó 9 s en lugar de 40.

---
# TANDA 5 (P81–P100) · Foco: 4.4 Transformación
---

**Pregunta 81** (4.4 Acceso por ruta) [Selección única]
La ruta de un campo dentro de un VARIANT llega como texto en una columna (`ruta = 'cliente.direccion.ciudad'`) y cambia según la fila.
¿Qué función permite extraer el valor usando esa ruta dinámica?
A. `raw:ruta`
B. `raw[ruta]::STRING`
C. `PARSE_JSON(ruta)`
D. `GET_PATH(raw, ruta)`

---

**Pregunta 82** (4.4 Claves de un objeto) [Selección única]
Un analista quiere saber **qué claves de primer nivel** tiene cada objeto JSON de la columna `raw`, como un array.
¿Qué función corresponde?
A. `OBJECT_KEYS(raw)`
B. `ARRAY_SIZE(raw)`
C. `TYPEOF(raw)`
D. `FLATTEN(raw)`, en el SELECT sin LATERAL.

---

**Pregunta 83** (4.4 Funciones de arrays) [Selección única]
`raw:tags` es un array de textos. Hay que filtrar los registros que tienen **más de 3 tags** e incluyen el tag `'premium'`.
¿Qué condición es correcta?
A. `WHERE COUNT(raw:tags) > 3 AND raw:tags LIKE '%premium%'`
B. `WHERE LENGTH(raw:tags) > 3 AND 'premium' IN raw:tags`
C. `WHERE ARRAY_SIZE(raw:tags) > 3 AND ARRAY_CONTAINS('premium'::VARIANT, raw:tags)`
D. `WHERE raw:tags[3] IS NOT NULL AND raw:tags = 'premium'`

---

**Pregunta 84** (4.4 PARSE_JSON frente a TO_VARIANT) [Selección única]
La columna `texto` (VARCHAR) contiene `'{"a": 1}'`.
¿Qué diferencia hay entre `PARSE_JSON(texto)` y `TO_VARIANT(texto)`?
A. Son equivalentes.
B. `PARSE_JSON` **interpreta el texto como JSON** y devuelve un objeto (con `:a` se obtiene 1). `TO_VARIANT` guarda el **texto tal cual** como un VARIANT de tipo string, sin interpretarlo.
C. `TO_VARIANT` interpreta el JSON y `PARSE_JSON` lo deja como texto.
D. `PARSE_JSON` solo funciona con arrays.

---

**Pregunta 85** (4.4 XML) [Selección única]
La columna `doc` (VARIANT) se cargó desde XML y contiene `<pedido><cliente>ACME</cliente>...</pedido>`.
¿Qué expresión devuelve el texto `ACME`?
A. `doc:pedido.cliente::STRING`
B. `PARSE_JSON(doc):cliente`
C. `doc['cliente']::STRING`
D. `XMLGET(doc, 'cliente'):"$"::STRING`

---

**Pregunta 86** (4.4 Privilegios sobre URLs de archivos) [Selección única]
Un usuario recibió una **file URL** (`BUILD_STAGE_FILE_URL`) de un PDF en un stage interno, y al abrirla recibe un error de acceso.
¿Qué le falta típicamente?
A. Privilegios sobre el **stage** (por ejemplo, `READ` en un stage interno), además de estar autenticado en Snowflake: las file URL son permanentes, pero respetan los privilegios.
B. Nada: las file URL son públicas.
C. Que el stage tenga un directory table con `AUTO_REFRESH`.
D. Que la URL se genere con `GET_PRESIGNED_URL`, porque las file URL vencen a la hora.

---

**Pregunta 87** (4.4 NTILE) [Selección única]
Hay que clasificar a los clientes en **deciles** según su gasto anual, dentro de cada país.
¿Qué expresión corresponde?
A. `RANK() OVER (PARTITION BY pais ORDER BY gasto DESC) / 10`
B. `PERCENT_RANK() OVER (ORDER BY gasto) * 10`
C. `NTILE(10) OVER (PARTITION BY pais ORDER BY gasto DESC)`
D. `ROW_NUMBER() OVER (PARTITION BY pais) % 10`

---

**Pregunta 88** (4.4 Participación en el total) [Selección única]
Hay que mostrar, en cada fila de ventas por producto, **qué porcentaje** representa del total de su categoría, sin colapsar las filas.
¿Qué expresión es la más directa?
A. `monto / SUM(monto)` con `GROUP BY categoria`.
B. `RATIO_TO_REPORT(monto) OVER (PARTITION BY categoria)`
C. `PERCENT_RANK() OVER (PARTITION BY categoria ORDER BY monto)`
D. `CUME_DIST() OVER (PARTITION BY categoria ORDER BY monto)`

---

**Pregunta 89** (4.4 Detectar cambios de estado) [Selección única]
En una tabla de lecturas ordenadas por tiempo, hay que **numerar los tramos** en los que el estado de un sensor se mantiene igual (por ejemplo, ON, ON, OFF, OFF, ON → tramos 0, 0, 1, 1, 2).
¿Qué función corresponde?
A. `DENSE_RANK() OVER (ORDER BY estado)`
B. `LAG(estado) OVER (ORDER BY ts)`
C. `COUNT(DISTINCT estado) OVER (PARTITION BY sensor)`
D. `CONDITIONAL_CHANGE_EVENT(estado) OVER (PARTITION BY sensor ORDER BY ts)`

---

**Pregunta 90** (4.4 QUALIFY con un agregado de ventana) [Selección única]
Hay que listar **todas las ventas** (cada fila) de los clientes cuyo gasto total supera 10.000, sin una subconsulta.
¿Qué consulta lo logra?
A. `SELECT * FROM ventas QUALIFY SUM(monto) OVER (PARTITION BY cliente_id) > 10000;`
B. `SELECT * FROM ventas GROUP BY cliente_id HAVING SUM(monto) > 10000;`
C. `SELECT * FROM ventas WHERE SUM(monto) OVER (PARTITION BY cliente_id) > 10000;`
D. `SELECT * FROM ventas HAVING SUM(monto) > 10000;`

---

**Pregunta 91** (4.4 ANY_VALUE) [Selección única]
Una consulta agrupa por `cliente_id` y necesita mostrar también `nombre_cliente`, que es **igual en todas las filas** de cada cliente. Agregarlo al `GROUP BY` suma costo de agrupación sin aportar nada.
¿Qué opción corresponde?
A. Usar `MAX(nombre_cliente)`, que es la única alternativa.
B. Usar `LISTAGG(nombre_cliente)`.
C. Usar `ANY_VALUE(nombre_cliente)`, que devuelve cualquier valor del grupo sin agregarlo a la agrupación.
D. Quitar `nombre_cliente`, porque no se puede mostrar.

---

**Pregunta 92** (4.4 Percentiles exactos y aproximados) [Selección única]
Un tablero muestra en tiempo real la mediana del tiempo de respuesta sobre 30.000 millones de registros, y acepta un error pequeño a cambio de velocidad. Un reporte regulatorio mensual necesita la mediana **exacta**.
¿Qué combinación corresponde?
A. Tablero = `MEDIAN`; reporte = `APPROX_PERCENTILE`.
B. Tablero = `APPROX_PERCENTILE(tiempo, 0.5)`; reporte = `MEDIAN(tiempo)` (o `PERCENTILE_CONT(0.5)`).
C. Los dos con `APPROX_COUNT_DISTINCT`.
D. Los dos con `AVG`.

---

**Pregunta 93** (4.4 MERGE con borrado) [Selección única]
Un `MERGE` desde `stg_productos` debe: actualizar los productos existentes, insertar los nuevos y **eliminar** del destino los que llegan con `baja = TRUE`.
¿Qué estructura es correcta?
A. Tres sentencias separadas, porque `MERGE` no admite `DELETE`.
B. `MERGE ... WHEN MATCHED THEN DELETE WHERE baja = TRUE ...`
C. `MERGE ... WHEN NOT MATCHED AND s.baja THEN DELETE ...`
D. `MERGE INTO productos d USING stg_productos s ON d.id = s.id WHEN MATCHED AND s.baja = TRUE THEN DELETE WHEN MATCHED THEN UPDATE SET ... WHEN NOT MATCHED AND s.baja = FALSE THEN INSERT ...`

---

**Pregunta 94** (4.4 Insertar en varias tablas) [Selección única]
Un proceso lee `stg_eventos` y tiene que repartir las filas en `eventos_web`, `eventos_app` y `eventos_otros` según la columna `canal`, en **una sola pasada** sobre el origen.
¿Qué sentencia corresponde?
A. `INSERT FIRST WHEN canal = 'WEB' THEN INTO eventos_web WHEN canal = 'APP' THEN INTO eventos_app ELSE INTO eventos_otros SELECT * FROM stg_eventos;` (un INSERT multi-tabla condicional).
B. Tres `INSERT INTO ... SELECT ... WHERE canal = ...`, que es la única forma.
C. Un `MERGE` con tres destinos.
D. `COPY INTO` con `PARTITION BY canal`.

---

**Pregunta 95** (4.4 Conversiones seguras) [Seleccione 2 de 5]
La columna `monto_txt` (VARCHAR) trae valores como `'123.45'`, `'N/A'` y `''`. Hay que sumar solo los valores numéricos válidos, sin que la consulta falle.
¿Qué **dos** expresiones funcionan?
A. `SUM(monto_txt::NUMBER(10,2))`
B. `SUM(CAST(monto_txt AS NUMBER))`
C. `SUM(TRY_TO_NUMBER(monto_txt, 10, 2))`
D. `SUM(TO_NUMBER(monto_txt))`
E. `SUM(TRY_CAST(monto_txt AS NUMBER(10,2)))`

---

**Pregunta 96** (4.4 NOT IN con NULL) [Selección única]
```sql
SELECT * FROM clientes WHERE id NOT IN (SELECT cliente_id FROM bajas);
```
`bajas.cliente_id` tiene **algunos NULL**, y la consulta devuelve **0 filas**, aunque hay clientes que no están en `bajas`.
¿Por qué y cómo se corrige?
A. Es un error de Snowflake.
B. Con un NULL en la lista, `id NOT IN (...)` nunca es verdadera (la comparación con NULL da desconocido), así que no devuelve filas. Se corrige con `NOT EXISTS (SELECT 1 FROM bajas b WHERE b.cliente_id = c.id)` o filtrando los NULL de la subconsulta.
C. Hay que usar `NOT IN` con `DISTINCT`.
D. `NOT IN` no admite subconsultas.

---

**Pregunta 97** (4.4 LIMIT sin ORDER BY) [Selección única]
Un proceso toma "los primeros 1.000 registros" con `SELECT * FROM eventos LIMIT 1000;` para una muestra de control, y cada ejecución devuelve filas distintas.
¿Qué explica el comportamiento?
A. La caché de resultados está desactivada.
B. `LIMIT` siempre devuelve filas aleatorias.
C. La tabla cambia en cada ejecución.
D. Sin `ORDER BY`, el orden de las filas **no está garantizado**: `LIMIT` devuelve las primeras filas que produce la ejecución, que pueden variar. Para un resultado determinista hay que agregar un `ORDER BY` sobre una clave única.

---

**Pregunta 98** (4.4 Muestras reproducibles) [Selección única]
Un científico de datos necesita una muestra de alrededor del 1% de una tabla de 10.000 millones de filas, y que la **misma muestra** se pueda repetir en ejecuciones futuras (con los mismos datos).
¿Qué cláusula corresponde?
A. `SAMPLE (1)` sin más opciones, porque siempre devuelve las mismas filas.
B. `LIMIT 100000000`
C. `SAMPLE (1) SEED (42)` (o `REPEATABLE (42)`), que fija la semilla para reproducir la muestra.
D. `WHERE RANDOM() < 0.01`

---

**Pregunta 99** (4.4 PIVOT con valores dinámicos) [Selección única]
Un reporte pivota las ventas por mes, pero los meses disponibles cambian, y el equipo no quiere escribir a mano la lista de valores en `PIVOT ... IN (...)`.
¿Qué opción admite Snowflake?
A. `PIVOT (SUM(monto) FOR mes IN (ANY ORDER BY mes))`, que toma los valores presentes en los datos.
B. `PIVOT (SUM(monto) FOR mes IN (*))`
C. `PIVOT` solo admite listas fijas: hay que usar SQL dinámico siempre.
D. `UNPIVOT (SUM(monto) FOR mes)`

---

**Pregunta 100** (4.4 UNPIVOT y nulos) [Selección única]
Una tabla ancha tiene las columnas `ene`, `feb` y `mar`, y algunas celdas son NULL. Después de un `UNPIVOT`, faltan las filas de los meses con NULL, y el negocio las necesita para mostrar "sin dato".
¿Qué opción corresponde?
A. `UNPIVOT (valor FOR mes IN (ene, feb, mar)) WHERE valor IS NULL`
B. `UNPIVOT INCLUDE NULLS (valor FOR mes IN (ene, feb, mar))`, que conserva las filas con valor NULL (por defecto se excluyen).
C. `PIVOT` en lugar de `UNPIVOT`.
D. `COALESCE` dentro del `UNPIVOT`.

---
---

# 🔑 Clave de respuestas — Tandas 4 y 5 (P61–P100)

| # | Resp. | Explicación |
|---|---|---|
| 61 | **C** | **Most Expensive Nodes** muestra qué operadores consumen la mayor parte del tiempo. |
| 62 | **A** | Un warehouse recién reanudado tiene la caché vacía y lee del almacenamiento remoto; después aprovecha el SSD local. |
| 63 | **D** | Mucho tráfico de red indica intercambio de datos entre nodos. Se reduce enviando menos datos al join. |
| 64 | **B** | `JoinFilter` es una optimización que descarta temprano las filas que no van a coincidir. |
| 65 | **C** | Hay que corregir la condición del join; `DISTINCT` tapa el error y agrega costo. |
| 66 | **A** | Un filtro que devuelve el 30% de las filas no es selectivo: SOS sirve para búsquedas muy selectivas. |
| 67 | **D** | `QUERY_TAG` permite agrupar y comparar el rendimiento y el costo por job. |
| 68 | **B** | `AVG_BLOCKED` indica bloqueos de transacciones, no falta de capacidad. |
| 69 | **A, D** | QAS permite tener un warehouse de base más chico y agregar cómputo solo cuando hace falta. Su costo serverless se ve en `QUERY_ACCELERATION_HISTORY`. |
| 70 | **C** | `QUERY_ACCELERATION_HISTORY` muestra los créditos que consumió QAS. `QUERY_ACCELERATION_ELIGIBLE` sirve para estimar antes de activar. |
| 71 | **B** | SOS mantiene su estructura con cada cambio: con mucho DML y pocas consultas, no conviene. |
| 72 | **D** | `ADD SEARCH OPTIMIZATION` sin `ON` activa la búsqueda por **igualdad** en las columnas admitidas. |
| 73 | **A** | `SEARCH_OPTIMIZATION_PROGRESS` indica el avance de la construcción. |
| 74 | **C** | Las búsquedas geoespaciales se aceleran con SOS **`GEO`**. |
| 75 | **B** | Las vistas materializadas admiten su **propia clustering key**. |
| 76 | **D** | `SHOW MATERIALIZED VIEWS` muestra el atraso (`behind_by`), aunque los resultados sigan siendo actuales. |
| 77 | **A** | La caché de resultados se puede reutilizar entre roles distintos si tienen los privilegios necesarios. |
| 78 | **C** | Cualquier DML sobre una tabla de la consulta invalida su resultado en caché. |
| 79 | **B** | `SHOW` y `DESCRIBE` se resuelven con metadatos, sin warehouse. |
| 80 | **B, E** | La 2.ª ejecución usó la caché de resultados y la 3.ª aprovechó la caché local del warehouse. |
| 81 | **D** | `GET_PATH` acepta una ruta como texto (dinámica). La notación `:` necesita una ruta fija. |
| 82 | **A** | `OBJECT_KEYS` devuelve las claves de primer nivel como un array. |
| 83 | **C** | `ARRAY_SIZE` y `ARRAY_CONTAINS` (con el valor convertido a VARIANT). |
| 84 | **B** | `PARSE_JSON` interpreta el JSON; `TO_VARIANT` guarda el texto tal cual. |
| 85 | **D** | `XMLGET` obtiene el elemento y `:"$"` su contenido. |
| 86 | **A** | Las file URL son permanentes pero requieren estar autenticado y tener privilegios sobre el stage. |
| 87 | **C** | `NTILE(10)` divide en deciles, en este caso por país. |
| 88 | **B** | `RATIO_TO_REPORT` calcula la proporción de cada fila sobre el total de su partición. |
| 89 | **D** | `CONDITIONAL_CHANGE_EVENT` aumenta el contador cada vez que cambia el valor. |
| 90 | **A** | QUALIFY puede filtrar por un **agregado de ventana** sin colapsar las filas. |
| 91 | **C** | `ANY_VALUE` evita agrupar por columnas que dependen de la clave. |
| 92 | **B** | `APPROX_PERCENTILE` es rápido para tableros; `MEDIAN` o `PERCENTILE_CONT` dan el valor exacto. |
| 93 | **D** | `MERGE` admite varias cláusulas `WHEN MATCHED`/`NOT MATCHED` con condiciones, incluido `DELETE`. Las cláusulas se evalúan en orden. |
| 94 | **A** | `INSERT FIRST` / `INSERT ALL` reparten las filas en varias tablas en una sola pasada. |
| 95 | **C, E** | `TRY_TO_NUMBER` y `TRY_CAST` devuelven NULL en lugar de fallar, y `SUM` ignora los NULL. |
| 96 | **B** | `NOT IN` con NULL en la lista no devuelve filas. `NOT EXISTS` es la forma segura. |
| 97 | **D** | Sin `ORDER BY`, `LIMIT` no es determinista. |
| 98 | **C** | `SEED` o `REPEATABLE` permiten reproducir la muestra. |
| 99 | **A** | `PIVOT ... IN (ANY ...)` toma los valores presentes en los datos. |
| 100 | **B** | `UNPIVOT INCLUDE NULLS` conserva las filas con valor NULL, que por defecto se excluyen. |

**Distribución de respuestas (selección única):** A ×9 · B ×10 · C ×9 · D ×9