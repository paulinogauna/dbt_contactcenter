# Módulo 1 — Banco de preguntas ultra-difíciles (Tanda 1: P1–P20)
## Snowflake SnowPro Core COF-C03 · Dominio 1: Características y arquitectura (31%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 1** (1.1 Ediciones) [Selección única]
Una fintech está por firmar con Snowflake. Sus requisitos son: (1) poder recuperar tablas de producción hasta **45 días** después de un error de un analista, (2) que cada gerente regional vea solo las filas de su región sin mantener vistas por región, y (3) precalcular automáticamente una agregación de ventas que consultan 300 tableros. No manejan datos de salud ni de tarjetas, y el CFO pide la edición con **menor costo** que cumpla todo.
¿Qué edición deben contratar?
A. Standard
B. Enterprise
C. Business Critical
D. Virtual Private Snowflake (VPS)

---

**Pregunta 2** (1.1 Capa de servicios en la nube) [Selección única]
Durante tres días, una cuenta registró este consumo de créditos:

| Día | Warehouses | Cloud Services |
|---|---|---|
| Lunes | 100 | 15 |
| Martes | 200 | 10 |
| Miércoles | 50 | 8 |

¿Cuántos créditos de **Cloud Services** se facturan en total en esos tres días?
A. 0, porque en el total del periodo Cloud Services (33) no supera el 10% de los warehouses (35)
B. 8
C. 3
D. 33

---

**Pregunta 3** (1.4 Facturación) [Selección única]
El warehouse `REP_WH` (MEDIUM, 4 créditos/hora) tiene `AUTO_SUSPEND = 60` y `AUTO_RESUME = TRUE`. A lo largo de un día se reanuda **tres veces, en momentos muy separados**, y cada vez ejecuta una sola consulta de **20 segundos** y luego queda inactivo hasta suspenderse.
¿Cuántos créditos de cómputo consume aproximadamente en ese día?
A. 0,067
B. 0,200
C. 0,267
D. 4,000

---

**Pregunta 4** (1.4 Cambio de tamaño) [Seleccione 2 de 5]
`ETL_WH` (MEDIUM) está ejecutando 2 consultas largas y tiene 5 en cola. El administrador ejecuta `ALTER WAREHOUSE ETL_WH SET WAREHOUSE_SIZE = XLARGE;`.
¿Cuáles **dos** afirmaciones son correctas?
A. Las 2 consultas en ejecución se cancelan y se reinician con el nuevo tamaño.
B. Las 2 consultas en ejecución terminan con los recursos que tenían al comenzar.
C. Hay que suspender el warehouse antes de cambiar su tamaño.
D. Las consultas en cola y las nuevas usan el tamaño XLARGE cuando los recursos adicionales están disponibles.
E. Se factura retroactivamente la hora completa a tarifa XLARGE.

---

**Pregunta 5** (1.4 Multi-cluster) [Selección única]
Un warehouse SMALL (2 créditos/hora) se configura con `MIN_CLUSTER_COUNT = 3` y `MAX_CLUSTER_COUNT = 3`. Durante una ventana de reportes permanece **activo 2 horas** con una carga que, en promedio, mantiene ocupado a un solo cluster.
¿Cuántos créditos consume en esa ventana?
A. 6
B. 24
C. 4
D. 12

---

**Pregunta 6** (1.3 Precedencia de parámetros) [Selección única]
Hay estas configuraciones:
- Cuenta: `STATEMENT_TIMEOUT_IN_SECONDS = 7200`
- Usuario `ANA`: `STATEMENT_TIMEOUT_IN_SECONDS = 600`
- Warehouse `BI_WH`: `STATEMENT_TIMEOUT_IN_SECONDS = 900`
- Ana ejecuta en su sesión: `ALTER SESSION SET STATEMENT_TIMEOUT_IN_SECONDS = 1800;`

Ana lanza en `BI_WH` una consulta que necesita **20 minutos**.
¿Qué ocurre?
A. Se cancela a los 15 minutos.
B. Se cancela a los 10 minutos.
C. Termina, porque el valor de sesión (1800 s) reemplaza a los demás.
D. Termina, porque el valor de cuenta (7200 s) es el máximo permitido.

---

**Pregunta 7** (1.3 Precedencia / 1.5 Retención) [Selección única]
Cuenta Enterprise:
```sql
ALTER ACCOUNT SET DATA_RETENTION_TIME_IN_DAYS = 1;
ALTER ACCOUNT SET MIN_DATA_RETENTION_TIME_IN_DAYS = 14;
ALTER DATABASE dw SET DATA_RETENTION_TIME_IN_DAYS = 30;
-- El esquema dw.raw no tiene el parámetro definido
CREATE TABLE dw.raw.t1 (id INT) DATA_RETENTION_TIME_IN_DAYS = 7;
CREATE TABLE dw.raw.t2 (id INT);
```
¿Cuál es la retención de Time Travel **efectiva** de `t1` y de `t2`?
A. t1 = 7 días; t2 = 30 días
B. t1 = 14 días; t2 = 14 días
C. t1 = 14 días; t2 = 30 días
D. t1 = 7 días; t2 = 1 día

---

**Pregunta 8** (1.1 Caché de metadatos) [Seleccione 3 de 5]
El warehouse de la sesión está **suspendido** y tiene `AUTO_RESUME = FALSE`. La tabla `VENTAS` tiene las columnas `monto NUMBER`, `fecha_venta DATE` y `region VARCHAR`.
¿Cuáles **tres** sentencias se ejecutan con éxito?
A. `SELECT COUNT(*) FROM ventas;`
B. `SELECT AVG(monto) FROM ventas;`
C. `SELECT MAX(fecha_venta) FROM ventas;`
D. `SHOW TABLES LIKE 'VENTAS';`
E. `SELECT DISTINCT region FROM ventas;`

---

**Pregunta 9** (1.5 Micro-particiones) [Seleccione 2 de 5]
Una tabla permanente de 2 TB (Enterprise, retención de 30 días) recibe un `UPDATE` que modifica solo el **0,1% de las filas**, pero esas filas están repartidas en el **40% de las micro-particiones**.
¿Cuáles **dos** afirmaciones son correctas?
A. Snowflake modifica las filas en el lugar y el almacenamiento total no cambia.
B. Snowflake reescribe las micro-particiones afectadas (cerca del 40% de la tabla), por lo que el costo depende de las particiones tocadas y no de las filas.
C. El almacenamiento facturado crece temporalmente, porque las versiones anteriores de esas particiones quedan en Time Travel y luego en Fail-safe.
D. La operación no tiene costo de cómputo, porque solo modifica metadatos.
E. Después del UPDATE hay que ejecutar un comando de compactación manual para liberar espacio.

---

**Pregunta 10** (1.5 Clustering) [Selección única]
La tabla `EVENTOS` (80 TB) se consulta casi siempre con `WHERE region = ? AND event_ts BETWEEN ? AND ?`. `region` tiene 5 valores posibles; `event_ts` es un TIMESTAMP con precisión de milisegundos; `event_id` es un UUID.
¿Cuál es la clustering key **más adecuada** según las buenas prácticas?
A. `CLUSTER BY (event_ts, region)`
B. `CLUSTER BY (event_id)`
C. `CLUSTER BY (TO_DATE(event_ts), event_id)`
D. `CLUSTER BY (region, TO_DATE(event_ts))`

---

**Pregunta 11** (1.5 Clustering / SOS) [Selección única]
La tabla `TRANSACCIONES` (30 TB) tiene `CLUSTER BY (fecha)` y `SYSTEM$CLUSTERING_INFORMATION` devuelve un `average_depth` de **1,2**. Las consultas por rango de fecha son rápidas, pero un nuevo equipo de fraude ejecuta miles de veces por día `WHERE cliente_id = ?` (columna de altísima cardinalidad, devuelve unas 20 filas) y cada consulta escanea casi todas las micro-particiones.
¿Qué acción resuelve el problema **sin perjudicar** las consultas por fecha?
A. Escalar el warehouse a 2XLARGE.
B. Cambiar la clave a `CLUSTER BY (cliente_id)`.
C. `ALTER TABLE transacciones ADD SEARCH OPTIMIZATION ON EQUALITY(cliente_id);`
D. Crear una vista materializada con `ORDER BY cliente_id`.

---

**Pregunta 12** (1.5 Tipos de tabla) [Selección única]
Un ingeniero ejecuta en una cuenta Enterprise:
```sql
CREATE TRANSIENT DATABASE stg;
CREATE TABLE stg.public.carga_diaria (id INT, payload VARIANT);
ALTER TABLE stg.public.carga_diaria SET DATA_RETENTION_TIME_IN_DAYS = 30;
```
¿Qué ocurre?
A. La tabla se crea como transitoria y el `ALTER` falla, porque las tablas transitorias admiten como máximo 1 día de retención.
B. La tabla se crea como permanente, con 30 días de Time Travel y 7 de Fail-safe.
C. La tabla se crea como transitoria y queda con 30 días de Time Travel, pero sin Fail-safe.
D. El `CREATE TABLE` falla, porque en una base de datos transitoria hay que escribir explícitamente `TRANSIENT`.

---

**Pregunta 13** (1.5 Tablas temporales) [Selección única]
En `VENTAS.PUBLIC` existe la tabla permanente `CLIENTES` con 1.000.000 de filas. En una sesión se ejecuta:
```sql
USE SCHEMA ventas.public;
CREATE TEMPORARY TABLE clientes (id INT);
DROP TABLE clientes;
SELECT COUNT(*) FROM clientes;
```
¿Qué devuelve el `SELECT`?
A. Un error: la tabla no existe.
B. 0, porque se eliminó la tabla permanente y quedó la temporal.
C. Un error, porque `DROP` eliminó las dos tablas.
D. 1.000.000, porque el `DROP` eliminó la tabla temporal, que tenía prioridad en la sesión.

---

**Pregunta 14** (1.5 Tablas externas) [Selección única]
Un data lake en S3 guarda archivos Parquet que **deben seguir siendo la fuente de verdad en S3**. Hay una tabla externa sobre ellos, y 30 tableros la consultan cientos de veces por día con la misma agregación. Los archivos cambian pocas veces al día. La cuenta es Enterprise.
¿Qué opción mejora más el rendimiento cumpliendo el requisito?
A. Crear una vista materializada sobre la tabla externa.
B. Habilitar Search Optimization Service en la tabla externa.
C. Definir una clustering key en la tabla externa.
D. Escalar el warehouse a 4XLARGE.

---

**Pregunta 15** (1.5 Vistas seguras) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre las **vistas seguras** son correctas?
A. Cifran los datos con una clave distinta a la de la tabla base.
B. Un rol que no es propietario no puede ver la definición SQL en `SHOW VIEWS` ni con `GET_DDL`.
C. No se pueden incluir en un share.
D. Pueden ser más lentas que una vista estándar, porque el optimizador evita ciertas optimizaciones que podrían exponer datos.
E. Solo existen como vistas materializadas.

---

**Pregunta 16** (1.6 Snowpark) [Seleccione 2 de 5]
Un ingeniero escribe en Snowpark Python:
```python
df = session.table("ventas")
df2 = df.filter(col("pais") == "AR").select("region", "monto")
df3 = df2.join(session.table("regiones"), "region")
```
Hasta ese punto **no se ejecutó ninguna consulta** en Snowflake.
¿Cuáles **dos** llamadas siguientes **disparan** la ejecución en el warehouse?
A. `df3.collect()`
B. `df3.filter(col("monto") > 100)`
C. `df3.select("region")`
D. `df3.join(session.table("metas"), "region")`
E. `df3.write.save_as_table("ventas_ar")`

---

**Pregunta 17** (1.4 Tipos de warehouse) [Selección única]
¿Cuál de estas sentencias **falla**?
A. `CREATE WAREHOUSE w1 WAREHOUSE_SIZE = MEDIUM GENERATION = '2';`
B. `CREATE WAREHOUSE w2 WAREHOUSE_SIZE = MEDIUM RESOURCE_CONSTRAINT = STANDARD_GEN_2;`
C. `CREATE WAREHOUSE w3 WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED' WAREHOUSE_SIZE = MEDIUM RESOURCE_CONSTRAINT = MEMORY_16X;`
D. `CREATE WAREHOUSE w4 WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED' WAREHOUSE_SIZE = MEDIUM GENERATION = '2';`

---

**Pregunta 18** (1.6 Funciones de IA en SQL) [Selección única]
Un equipo de calidad tiene 2 millones de reseñas en `RESENAS.TEXTO`. Quiere quedarse **solo con las filas** que mencionan un defecto de fabricación, sin definir categorías previas ni entrenar modelos, y usando la condición directamente en el `WHERE`.
¿Qué función es la más adecuada?
A. `WHERE AI_SENTIMENT(texto) < 0`
B. `WHERE AI_FILTER(PROMPT('¿La reseña menciona un defecto de fabricación? {0}', texto))`
C. `WHERE AI_CLASSIFY(texto, ['defecto','otro']) = 'defecto'`
D. `WHERE AI_AGG(texto, 'defectos') IS NOT NULL`

---

**Pregunta 19** (1.3 Jerarquía de objetos) [Seleccione 3 de 5]
Un auditor pide listar los objetos que se crean **dentro de un esquema** (es decir, con nombre `base.esquema.objeto`).
¿Cuáles **tres** cumplen esa condición?
A. Stage interno con nombre
B. Network policy
C. File format
D. Resource monitor
E. Secuencia

---

**Pregunta 20** (1.3 Procedimientos) [Selección única]
Un usuario ejecuta `SET region = 'LATAM';` y luego `CALL reporte_region();`. El procedimiento está definido con `EXECUTE AS OWNER` y usa `$region` en su código. La llamada falla.
¿Cuál es la causa y la solución?
A. Falta `USAGE` sobre la variable; hay que otorgarlo al rol propietario.
B. Los procedimientos con owner's rights no pueden leer las variables de sesión de quien los llama; hay que usar `EXECUTE AS CALLER` o pasar el valor como argumento.
C. Hay que activar `USE SECONDARY ROLES ALL` antes del `CALL`.
D. Las variables de sesión solo existen en Snowsight; desde SnowSQL no se pueden usar.

---
---

# 🔑 Clave de respuestas — Tanda 1

| # | Resp. | Explicación |
|---|---|---|
| 1 | **B** | Time Travel de más de 1 día (hasta 90), row access policies y vistas materializadas requieren **Enterprise**. Business Critical y VPS también lo cubren, pero no son la opción más barata. |
| 2 | **B** | El ajuste del 10% se calcula **por día**. Lunes: 15 − 10 = 5. Martes: 10 < 20, no se factura. Miércoles: 8 − 5 = 3. Total: **8**. La opción A es la trampa de calcularlo sobre el total del periodo. |
| 3 | **C** | Cada reanudación factura 20 s de ejecución + 60 s inactivo = 80 s (ya supera el mínimo de 60 s). 3 × 80 = 240 s. 4 créditos/h × 240/3600 = **0,267**. |
| 4 | **B, D** | Cambiar el tamaño no afecta a las consultas en ejecución; las que están en cola y las nuevas usan el tamaño nuevo. No hace falta suspender el warehouse y no hay cobro retroactivo. |
| 5 | **D** | MIN = MAX es el modo **Maximized**: los 3 clusters están encendidos mientras el warehouse está activo, sin importar la carga. 2 créditos/h × 3 clusters × 2 h = **12**. |
| 6 | **A** | La sesión (1800) reemplaza al usuario (600). Entre warehouse (900) y sesión (1800) se aplica **el menor**: 900 s = **15 minutos**. |
| 7 | **C** | La retención efectiva es el máximo entre `DATA_RETENTION_TIME_IN_DAYS` y `MIN_DATA_RETENTION_TIME_IN_DAYS`. t1: máx(7, 14) = **14**. t2 hereda 30 de la base de datos: máx(30, 14) = **30**. |
| 8 | **A, C, D** | `COUNT(*)`, `MAX` sobre una columna de fecha y `SHOW` se resuelven con metadatos, sin warehouse. `AVG` y `DISTINCT` necesitan leer los datos. |
| 9 | **B, C** | Las micro-particiones son **inmutables**: se reescriben las afectadas y las versiones anteriores ocupan almacenamiento en Time Travel y Fail-safe. No hay compactación manual. |
| 10 | **D** | Columnas de **menor a mayor cardinalidad**, y una expresión (`TO_DATE`) para bajar la cardinalidad del timestamp. Un UUID o un timestamp crudo no sirven como clave. |
| 11 | **C** | Las búsquedas puntuales sobre una columna de alta cardinalidad se resuelven con **SOS**, que se combina con el clustering por fecha. Cambiar la clave perjudicaría las consultas por fecha y sería una mala clave por la cardinalidad. |
| 12 | **A** | Toda tabla en una base de datos transitoria **es transitoria** aunque no se indique. Su retención máxima es 1 día, así que el `ALTER` falla. |
| 13 | **D** | La temporal "tapa" a la permanente en la sesión, así que el `DROP` elimina **la temporal** y el `SELECT` vuelve a leer la permanente. |
| 14 | **A** | Una vista materializada sobre la tabla externa acelera las consultas repetidas y los datos siguen en S3. SOS y las clustering keys no se aplican a tablas externas. |
| 15 | **B, D** | Las vistas seguras ocultan la definición y desactivan optimizaciones que podrían exponer datos. Son las vistas que **sí** se pueden compartir, y no cifran nada aparte. |
| 16 | **A, E** | Los DataFrames de Snowpark son *lazy*: `filter`, `select` y `join` solo arman el plan. Las acciones (`collect`, `save_as_table`, `show`, `count`) lo ejecutan. |
| 17 | **D** | `GENERATION` solo se aplica a warehouses **estándar**; no se puede usar con Snowpark-optimized. Las otras tres son válidas. |
| 18 | **B** | `AI_FILTER` evalúa una condición en lenguaje natural y devuelve TRUE/FALSE, por eso se usa en el `WHERE`. `AI_CLASSIFY` requiere categorías y `AI_AGG` es una función de agregación. |
| 19 | **A, C, E** | Stages, file formats y secuencias son objetos de esquema. Las network policies y los resource monitors son objetos de cuenta. |
| 20 | **B** | Con owner's rights el procedimiento se aísla del contexto de quien lo llama, incluidas sus variables de sesión. Con `EXECUTE AS CALLER` (o pasando el valor como argumento) funciona. |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×3 · D ×4
# Módulo 1 — Banco de preguntas ultra-difíciles (Tanda 2: P21–P40)
## Snowflake SnowPro Core COF-C03 · Dominio 1: Características y arquitectura (31%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 21** (1.2 Herramientas / PUT y GET) [Seleccione 3 de 5]
Un equipo de analistas mezcla Snowsight, SnowSQL y Snowflake CLI para mover archivos entre sus laptops y Snowflake.
¿Cuáles **tres** afirmaciones sobre `PUT` y `GET` son correctas?
A. `PUT` puede subir un archivo local directamente a un stage externo que apunta a S3.
B. Por defecto, `PUT` comprime con gzip los archivos que no están comprimidos (`AUTO_COMPRESS = TRUE`).
C. `GET` descarga archivos solo desde stages **internos**.
D. `PUT` se puede ejecutar desde una hoja de trabajo SQL de Snowsight si el rol activo es ACCOUNTADMIN.
E. `PUT` y `GET` se ejecutan desde clientes como Snowflake CLI, SnowSQL o los drivers (JDBC, ODBC, Python).

---

**Pregunta 22** (1.2 SnowCD) [Selección única]
Un banco con cuenta Business Critical se conecta a Snowflake **solo por AWS PrivateLink**. Después de un cambio en el firewall, varios usuarios de un driver JDBC reciben timeouts intermitentes. El equipo de redes pide verificar, desde los servidores de aplicaciones, que **todos** los endpoints privados de Snowflake sean accesibles.
¿Cuál es el procedimiento correcto?
A. Ejecutar `SELECT SYSTEM$ALLOWLIST();`, guardar el JSON y pasárselo a SnowCD.
B. Ejecutar `SHOW NETWORK POLICIES;` y comparar las IP con las reglas del firewall.
C. Ejecutar `SELECT SYSTEM$ALLOWLIST_PRIVATELINK();`, guardar la salida JSON y ejecutar SnowCD con ese archivo en los servidores de aplicaciones.
D. Ejecutar `snow connection test` desde Snowflake CLI, que valida todos los endpoints privados.

---

**Pregunta 23** (1.2 Snowflake CLI) [Selección única]
Un equipo de DevOps mantiene un repositorio con un archivo `snowflake.yml` que define una app de Streamlit in Snowflake. Desde el pipeline de CI/CD quiere **desplegar o actualizar la app** con un solo comando, usando un perfil de conexión definido en `config.toml`.
¿Qué comando corresponde?
A. `snowsql -f deploy_streamlit.sql`
B. `snow streamlit deploy --replace -c prod`
C. `snowcd deploy --streamlit`
D. `snow sql -q "CREATE STREAMLIT ..."` en cada ejecución, porque la CLI no lee `snowflake.yml`

---

**Pregunta 24** (1.1 / 4.3 Cachés combinadas) [Seleccione 2 de 5]
Secuencia de eventos sobre la tabla `VENTAS`:
- **10:00:** Ana (rol `ANALISTA`) ejecuta la consulta Q en `WH1`. Tarda 40 s.
- **10:05:** Beto (también con rol `ANALISTA`) ejecuta **exactamente** la misma Q en `WH2`, que estaba suspendido.
- **10:30:** un proceso ejecuta un `INSERT` de 1.000 filas en `VENTAS`.
- **10:35:** Ana vuelve a ejecutar Q en `WH1`, que sigue encendido desde las 10:00.

¿Cuáles **dos** afirmaciones son correctas?
A. A las 10:05, Beto obtiene el resultado de la caché de resultados, sin que `WH2` tenga que ejecutar la consulta.
B. A las 10:05, `WH2` se reanuda y llena su caché local con los datos de Q.
C. A las 10:35, la caché de resultados se actualiza de forma incremental con las 1.000 filas nuevas y Q se responde sin ejecutarse.
D. A las 10:35, Q se vuelve a ejecutar, y `WH1` puede reaprovechar su caché local para las micro-particiones que no cambiaron.
E. A las 10:35, Q se responde desde la caché de metadatos, porque solo se agregaron filas.

---

**Pregunta 25** (1.4 AUTO_SUSPEND) [Selección única]
Para "ahorrar al máximo", un administrador junior ejecuta `ALTER WAREHOUSE ADHOC_WH SET AUTO_SUSPEND = 0;`, convencido de que así el warehouse se suspende apenas termina cada consulta. A fin de mes, `ADHOC_WH` aparece como el warehouse que más créditos consumió.
¿Qué explica el consumo?
A. `AUTO_SUSPEND = 0` suspende inmediatamente, pero cada reanudación cobra una hora completa.
B. `AUTO_SUSPEND = 0` aplica el valor por defecto de 600 segundos.
C. `AUTO_SUSPEND = 0` desactiva `AUTO_RESUME`, así que el warehouse queda encendido esperando reconexiones.
D. `AUTO_SUSPEND = 0` (o `NULL`) significa que el warehouse **nunca** se suspende automáticamente, así que factura todo el tiempo que queda encendido.

---

**Pregunta 26** (1.4 Warehouses para carga) [Selección única]
Un proceso nocturno ejecuta `COPY INTO` de **un único archivo CSV gzip de 40 GB** en un warehouse XLARGE. La carga tarda casi lo mismo que en un MEDIUM, y FinOps pregunta por qué el XLARGE no la acelera.
¿Cuál es la explicación y la solución recomendada?
A. Un archivo único no se reparte bien entre los hilos del warehouse; conviene dividirlo en archivos de unos 100–250 MB comprimidos para paralelizar la carga.
B. `COPY INTO` siempre usa un solo nodo; hay que usar Snowpipe Streaming.
C. El XLARGE necesita `MAX_CONCURRENCY_LEVEL = 1` para dedicar todos los recursos a la carga.
D. Hay que convertir el warehouse en multi-cluster para que cada cluster cargue una parte del archivo.

---

**Pregunta 27** (1.4 Multi-cluster) [Selección única]
`APP_WH` (MEDIUM, 4 créditos/hora) es multi-cluster con `MIN_CLUSTER_COUNT = 2`, `MAX_CLUSTER_COUNT = 6` y `SCALING_POLICY = STANDARD`. Por un error de configuración tiene `AUTO_SUSPEND = NULL`. Entre las 00:00 y las 06:00 **no se ejecuta ninguna consulta**.
¿Cuántos créditos consume `APP_WH` en esas 6 horas?
A. 0, porque sin consultas los clusters no consumen créditos.
B. 24, porque queda un solo cluster encendido.
C. 48, porque mientras el warehouse está encendido se mantienen al menos los 2 clusters mínimos.
D. 144, porque se encienden los 6 clusters al no poder suspenderse.

---

**Pregunta 28** (1.4 MAX_CONCURRENCY_LEVEL) [Selección única]
En `DS_WH` (LARGE, multi-cluster de 1 a 3) corren consultas de ciencia de datos muy pesadas y casi simultáneas que vuelcan a disco. El equipo quiere que **cada consulta reciba más recursos** del cluster, aunque eso signifique que haya más consultas esperando y se enciendan antes clusters adicionales.
¿Qué cambio cumple exactamente con esto?
A. Subir `MAX_CONCURRENCY_LEVEL` de 8 a 16.
B. Bajar `MAX_CONCURRENCY_LEVEL` (por ejemplo, de 8 a 2).
C. Cambiar `SCALING_POLICY` a ECONOMY.
D. Subir `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS`.

---

**Pregunta 29** (1.5 Vista materializada frente a dynamic table) [Selección única]
Un tablero regulatorio muestra `SUM(monto)` por sucursal sobre la tabla `OPERACIONES`, que recibe inserts **cada minuto**. Auditoría exige que el tablero **nunca** muestre un resultado desactualizado respecto de la tabla base. La consulta usa **una sola tabla** y la cuenta es Enterprise.
¿Qué objeto cumple el requisito?
A. Una vista materializada, porque al consultarla Snowflake combina el resultado materializado con los cambios recientes de la tabla base y siempre devuelve datos actuales.
B. Una dynamic table con `TARGET_LAG = '1 minute'`.
C. Una dynamic table con `TARGET_LAG = DOWNSTREAM`.
D. Una vista estándar con la caché de resultados activada.

---

**Pregunta 30** (1.5 Apache Iceberg) [Seleccione 2 de 5]
Una empresa crea tablas Iceberg **gestionadas por Snowflake** (`CATALOG = 'SNOWFLAKE'`) sobre su propio bucket de S3.
¿Cuáles **dos** afirmaciones son correctas?
A. Los archivos de datos se guardan en formato Avro dentro de Snowflake.
B. La tabla requiere un `EXTERNAL_VOLUME` que apunte a la ubicación del bucket.
C. Las tablas Iceberg no se pueden consultar con SQL estándar de Snowflake.
D. Motores externos como Spark pueden leer los datos, porque se escriben en formato abierto (Parquet + metadatos Iceberg).
E. Los datos solo se pueden cargar con Snowpipe Streaming.

---

**Pregunta 31** (1.6 Cortex Analyst) [Selección única]
Un banco quiere que sus gerentes pregunten en lenguaje natural ("¿cuál fue el margen neto por sucursal el último trimestre?") sobre **tablas estructuradas**, y que el SQL generado respete las definiciones de negocio (qué es "margen neto", qué columnas unen las tablas, sinónimos como "sucursal" = `BRANCH_ID`).
¿Qué artefacto es **imprescindible** para Cortex Analyst?
A. Un Cortex Search Service sobre las tablas.
B. Embeddings generados con `AI_EMBED` para cada columna.
C. Un Feature Store con las métricas de negocio.
D. Un modelo semántico (YAML en un stage) o una semantic view que describa tablas, métricas, dimensiones, relaciones y sinónimos.

---

**Pregunta 32** (1.6 Cortex Search) [Selección única]
Se crea este servicio:
```sql
CREATE CORTEX SEARCH SERVICE soporte_search
  ON contenido
  ATTRIBUTES producto, idioma
  WAREHOUSE = cortex_wh
  TARGET_LAG = '1 hour'
AS SELECT contenido, producto, idioma, url FROM manuales_chunks;
```
Se agregan 500 manuales nuevos a `manuales_chunks`.
¿Qué determina cuándo empiezan a aparecer en los resultados de búsqueda?
A. Hay que recrear el servicio para que indexe los cambios.
B. El `TARGET_LAG`: el servicio se refresca automáticamente para mantenerse dentro de 1 hora de desfase respecto de la consulta base.
C. Los `ATTRIBUTES`, que definen la frecuencia de indexación.
D. Un task que hay que crear manualmente para ejecutar `ALTER CORTEX SEARCH SERVICE ... REFRESH`.

---

**Pregunta 33** (1.6 Snowflake ML) [Selección única]
En el Model Registry existe el modelo `CHURN_MODEL` con las versiones `V1` (la que está por defecto) y `V2`. Un analista quiere ejecutar inferencia **con la V2** directamente desde SQL, sin cambiar la versión por defecto.
¿Qué sintaxis es correcta?
A. `SELECT CHURN_MODEL!PREDICT(...) FROM clientes;`
B. `SELECT PREDICT(CHURN_MODEL, 'V2', ...) FROM clientes;`
C. `SELECT MODEL(CHURN_MODEL, V2)!PREDICT(...) FROM clientes;`
D. `CALL CHURN_MODEL.V2.PREDICT(...);`

---

**Pregunta 34** (1.6 Streamlit in Snowflake) [Selección única]
El rol `APP_OWNER` es propietario de la app de Streamlit `FIN_DASH` y tiene `SELECT` sobre las tablas que usa. Se quiere que los usuarios con el rol `GERENTES` puedan **abrir y usar** la app, sin darles acceso directo a las tablas.
¿Qué privilegio hay que otorgar?
A. `GRANT USAGE ON STREAMLIT fin_dash TO ROLE gerentes;` (además de `USAGE` sobre la base de datos y el esquema que contienen la app).
B. `GRANT SELECT ON ALL TABLES IN SCHEMA fin TO ROLE gerentes;`
C. `GRANT OWNERSHIP ON STREAMLIT fin_dash TO ROLE gerentes;`
D. `GRANT OPERATE ON STREAMLIT fin_dash TO ROLE gerentes;`

---

**Pregunta 35** (1.6 Snowflake Notebooks) [Selección única]
Un equipo de ML quiere entrenar un modelo de PyTorch con **GPU**, instalando paquetes con `pip` que no están en el canal de Anaconda, todo desde un Snowflake Notebook.
¿Qué configuración corresponde?
A. Un notebook con runtime de warehouse sobre un warehouse Snowpark-optimized `MEMORY_64X`.
B. Un notebook con runtime de warehouse sobre un warehouse Gen2 4XLARGE.
C. Un notebook con runtime de warehouse y `QUERY_ACCELERATION_MAX_SCALE_FACTOR = 0`.
D. Un notebook con **container runtime**, ejecutándose sobre un **compute pool** con GPU (Snowpark Container Services).

---

**Pregunta 36** (1.1 Arquitectura) [Selección única]
Una consulta sobre una tabla de 900.000 micro-particiones muestra en `QUERY_HISTORY`: `COMPILATION_TIME` = 48 s, `EXECUTION_TIME` = 3 s, sin cola. El equipo propone subir el warehouse de MEDIUM a 2XLARGE.
¿Qué es correcto?
A. Subir el tamaño reduce el tiempo de compilación, porque el warehouse compila la consulta.
B. Conviene activar multi-cluster, porque la compilación ocurre en paralelo entre clusters.
C. La compilación la hace la **capa de servicios en la nube** (análisis, optimización y uso de metadatos), así que agrandar el warehouse prácticamente no la cambia.
D. La compilación depende de la caché del warehouse; hay que subir `AUTO_SUSPEND`.

---

**Pregunta 37** (1.3 UDTF) [Selección única]
Se creó una UDTF `split_items(pedido VARIANT)` que devuelve una fila por item.
¿Qué consulta la invoca correctamente para cada pedido de la tabla `PEDIDOS`?
A. `SELECT split_items(p.data) FROM pedidos p;`
B. `SELECT p.id, t.* FROM pedidos p, TABLE(split_items(p.data)) t;`
C. `CALL split_items(SELECT data FROM pedidos);`
D. `SELECT * FROM split_items JOIN pedidos;`

---

**Pregunta 38** (1.1 Ediciones / Time Travel) [Selección única]
En una cuenta **Standard**, un ingeniero ejecuta `ALTER TABLE ventas SET DATA_RETENTION_TIME_IN_DAYS = 7;` sobre una tabla permanente.
¿Qué ocurre?
A. La sentencia falla, porque en la edición Standard la retención máxima es 1 día.
B. La tabla queda con 7 días de Time Travel y 7 de Fail-safe.
C. La tabla queda con 1 día de Time Travel y los otros 6 días se suman al Fail-safe.
D. La tabla se convierte automáticamente en transitoria.

---

**Pregunta 39** (1.4 Privilegios de warehouse) [Seleccione 2 de 5]
Un rol de operaciones tiene que poder **suspender y reanudar** `ETL_WH` y **ver** su carga y sus consultas, pero **no** debe poder cambiar su tamaño ni otros parámetros.
¿Qué **dos** privilegios se le deben otorgar (y ninguno más)?
A. `MODIFY`
B. `OWNERSHIP`
C. `OPERATE`
D. `USAGE`, porque incluye suspender y reanudar
E. `MONITOR`

---

**Pregunta 40** (1.3 Objetos de organización) [Selección única]
Una empresa necesita crear una **nueva cuenta de Snowflake** para su subsidiaria en Europa, dentro de la misma organización, en otra región de la nube.
¿Qué rol puede hacerlo y con qué comando?
A. ACCOUNTADMIN de la cuenta principal, con `CREATE MANAGED ACCOUNT ... TYPE = READER`.
B. SYSADMIN, con `CREATE DATABASE ... REGION = 'eu-west-1'`.
C. SECURITYADMIN, con `CREATE ACCOUNT` (requiere `MANAGE GRANTS`).
D. ORGADMIN (o GLOBALORGADMIN en la cuenta de organización), con `CREATE ACCOUNT ... REGION = ... EDITION = ...`.

---
---

# 🔑 Clave de respuestas — Tanda 2

| # | Resp. | Explicación |
|---|---|---|
| 21 | **B, C, E** | `PUT` y `GET` funcionan solo con stages **internos**, se ejecutan desde clientes (CLI, SnowSQL, drivers) y nunca desde las hojas de trabajo de Snowsight, sin importar el rol. `PUT` comprime con gzip por defecto. |
| 22 | **C** | Con PrivateLink los endpoints son privados: se usa `SYSTEM$ALLOWLIST_PRIVATELINK()`. `SYSTEM$ALLOWLIST()` devuelve los públicos. SnowCD se ejecuta en las máquinas cliente con ese JSON. |
| 23 | **B** | Snowflake CLI lee el proyecto `snowflake.yml` y despliega con `snow streamlit deploy`; `-c` elige la conexión de `config.toml`. SnowSQL es legacy y SnowCD solo diagnostica la red. |
| 24 | **A, D** | La caché de resultados no depende del warehouse y se comparte entre usuarios con los mismos privilegios. El `INSERT` invalida el resultado, pero `WH1` puede reutilizar su caché local para las particiones que no cambiaron. No existe una actualización incremental de la caché de resultados. |
| 25 | **D** | `AUTO_SUSPEND = 0` o `NULL` = **nunca** se suspende. Es una trampa clásica: "0" no significa "inmediato". |
| 26 | **A** | La carga se paraleliza **por archivo**. Un archivo gigante no aprovecha el XLARGE. La buena práctica son archivos de 100–250 MB comprimidos. Multi-cluster es para concurrencia, no para paralelizar un archivo. |
| 27 | **C** | Mientras el warehouse está activo se mantienen encendidos los `MIN_CLUSTER_COUNT` clusters. 4 créditos/h × 2 clusters × 6 h = **48**. Sin `AUTO_SUSPEND` nunca se suspende. |
| 28 | **B** | Bajar `MAX_CONCURRENCY_LEVEL` reduce las consultas simultáneas por cluster, así que cada una recibe más recursos. Como contrapartida hay más cola y multi-cluster escala antes. |
| 29 | **A** | Una vista materializada **siempre** devuelve datos actuales: si el refresco va atrasado, completa el resultado con la tabla base. Una dynamic table puede estar desactualizada hasta su `TARGET_LAG`. |
| 30 | **B, D** | Iceberg gestionado por Snowflake requiere un **external volume**, guarda Parquet + metadatos Iceberg en tu bucket (otros motores lo pueden leer) y se consulta con SQL normal. |
| 31 | **D** | Cortex Analyst necesita un **modelo semántico o una semantic view**. Cortex Search es para texto no estructurado. |
| 32 | **B** | El servicio se refresca automáticamente según `TARGET_LAG`. `ATTRIBUTES` define columnas para filtrar, no la frecuencia. |
| 33 | **C** | `MODEL(<modelo>, <versión>)!<método>` invoca una versión concreta. `modelo!PREDICT` usa la versión por defecto. |
| 34 | **A** | Se otorga `USAGE` sobre la app (y sobre su base de datos y esquema). La app se ejecuta con owner's rights, así que los gerentes ven los datos a través de ella sin acceso directo a las tablas. |
| 35 | **D** | La GPU y los paquetes de `pip` arbitrarios requieren el **container runtime** sobre un compute pool (SPCS). Los warehouses no tienen GPU. |
| 36 | **C** | El tiempo de compilación corresponde a la capa de **servicios en la nube** (metadatos, optimización). El tamaño del warehouse solo afecta a la ejecución. |
| 37 | **B** | Una UDTF se invoca en el `FROM` con `TABLE(...)`, normalmente con un join lateral implícito con la tabla origen. |
| 38 | **A** | En Standard la retención máxima de Time Travel es **1 día**. Fail-safe siempre es de 7 días y no es configurable. |
| 39 | **C, E** | `OPERATE` permite suspender y reanudar; `MONITOR` permite ver la carga y las consultas. `MODIFY` permite cambiar el tamaño y `USAGE` solo permite usar el warehouse. |
| 40 | **D** | Crear cuentas es una tarea de la **organización** (ORGADMIN / GLOBALORGADMIN). `CREATE MANAGED ACCOUNT` crea reader accounts, que son otra cosa. |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×4 · D ×4
# Módulo 1 — Banco de preguntas ultra-difíciles (Tanda 3: P41–P60)
## Snowflake SnowPro Core COF-C03 · Dominio 1: Características y arquitectura (31%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 41** (1.4 / 4.2 Escenario → solución) [Selección única]
Una minorista (cuenta Enterprise) tiene cuatro problemas distintos:
1. A las 9:00, 150 usuarios abren tableros a la vez; cada consulta tarda 2 s, pero `QUEUED_OVERLOAD_TIME` es alto.
2. La consulta de cierre mensual hace varios JOIN y un ORDER BY, y vuelca 300 GB a **almacenamiento remoto**.
3. El equipo de fraude busca `WHERE card_number = ?` en una tabla de 50 TB; cada búsqueda devuelve unas 10 filas y escanea casi todas las particiones.
4. Un warehouse ad hoc atiende sobre todo consultas chicas, pero algunas veces por día alguien ejecuta un scan de varios TB con un filtro selectivo que demora a todos.

¿Qué combinación de soluciones es la correcta?
A. 1 = escalar verticalmente, 2 = multi-cluster, 3 = clustering key, 4 = vista materializada
B. 1 = multi-cluster, 2 = escalar verticalmente, 3 = Search Optimization, 4 = Query Acceleration Service
C. 1 = Query Acceleration Service, 2 = Search Optimization, 3 = multi-cluster, 4 = escalar verticalmente
D. 1 = multi-cluster, 2 = Query Acceleration Service, 3 = vista materializada, 4 = Search Optimization

---

**Pregunta 42** (1.1 Ediciones) [Selección única]
Una aseguradora necesita: (1) **masking dinámico** sobre columnas con datos de pacientes, (2) **Search Optimization** para búsquedas por número de póliza y (3) conectarse desde su VPC de Azure **sin pasar por internet público** (Azure Private Link). Quiere la edición más barata que cumpla todo.
¿Cuál es?
A. Standard
B. Enterprise
C. Business Critical
D. Virtual Private Snowflake (VPS)

---

**Pregunta 43** (1.1 Ediciones) [Seleccione 2 de 5]
Una startup contrató la edición **Standard** para reducir costos.
¿Cuáles **dos** funciones puede usar sin cambiar de edición?
A. Clonación zero-copy de bases de datos para entornos de desarrollo.
B. Warehouses multi-cluster para su portal de clientes.
C. Time Travel de 30 días en sus tablas de producción.
D. Secure Data Sharing con un socio que tiene su propia cuenta en la misma región.
E. Vistas materializadas para acelerar sus tableros.

---

**Pregunta 44** (1.4 Cálculo de créditos) [Selección única]
`BI_WH` (MEDIUM, 4 créditos/hora, multi-cluster en auto-scale de 1 a 4) estuvo activo así:
- 09:00–09:30: 1 cluster
- 09:30–10:00: 3 clusters
- 10:00–10:30: 2 clusters
- 10:30: se suspende

¿Cuántos créditos consumió?
A. 6
B. 12
C. 18
D. 24

---

**Pregunta 45** (1.4 Tamaño y costo) [Seleccione 2 de 5]
Un reporte que escala de forma **perfectamente lineal** tarda 64 minutos en un warehouse SMALL (2 créditos/hora). El equipo lo prueba en un LARGE (8 créditos/hora), donde tarda 16 minutos.
¿Cuáles **dos** afirmaciones son correctas?
A. En el LARGE cuesta 4 veces más, porque la tarifa por hora es 4 veces mayor.
B. En ambos warehouses cuesta aproximadamente lo mismo (unos 2,13 créditos), pero en el LARGE termina 4 veces antes.
C. Escalar verticalmente nunca reduce el tiempo de una consulta individual.
D. Para reducir el tiempo de esta consulta, multi-cluster sería igual de efectivo que un warehouse más grande.
E. En cargas que escalan bien, un warehouse más grande puede reducir el tiempo sin aumentar el costo total, porque se cobra por segundo de uso.

---

**Pregunta 46** (1.3 Parámetros) [Selección única]
Un auditor ve que la tabla `dw.raw.eventos` tiene una retención de 90 días, pero nadie recuerda haberla configurado en la tabla. Quiere saber **en qué nivel** (cuenta, base de datos, esquema o tabla) está definido el valor efectivo.
¿Qué comando le da esa información directamente?
A. `DESCRIBE TABLE dw.raw.eventos;`
B. `SELECT GET_DDL('TABLE', 'dw.raw.eventos');`
C. `SHOW TABLES LIKE 'EVENTOS' IN SCHEMA dw.raw;` (columna `retention_time`)
D. `SHOW PARAMETERS LIKE 'DATA_RETENTION_TIME_IN_DAYS' IN TABLE dw.raw.eventos;` y revisar la columna `level`

---

**Pregunta 47** (1.3 Jerarquía / contexto) [Selección única]
Una analista tiene un rol con `USAGE` sobre la base de datos `VENTAS`, `USAGE` sobre el esquema `VENTAS.PUBLIC` y `SELECT` sobre la tabla `ORDENES`. Ve la tabla en el explorador de Snowsight, pero al ejecutar `SELECT * FROM ventas.public.ordenes LIMIT 10;` recibe un error que indica que no hay un warehouse activo para la sesión.
¿Qué le falta?
A. `USAGE` sobre algún warehouse (y seleccionarlo con `USE WAREHOUSE` o tenerlo como `DEFAULT_WAREHOUSE`).
B. `OWNERSHIP` sobre la tabla.
C. `MONITOR` sobre la base de datos.
D. `SELECT` sobre el esquema.

---

**Pregunta 48** (1.5 Clustering y costo) [Selección única]
La tabla `SALDOS` (15 TB) tiene `CLUSTER BY (cuenta_id)` y recibe un `MERGE` cada 5 minutos que actualiza filas distribuidas al azar en toda la tabla. FinOps ve que `AUTOMATIC_CLUSTERING_HISTORY` consume más créditos que todos los warehouses juntos, y las consultas no mejoraron.
¿Cuál es la acción más razonable?
A. Subir el tamaño del warehouse que ejecuta el MERGE.
B. Crear una vista materializada sobre `SALDOS` con la misma clave.
C. Reevaluar la clave: suspender el reclustering (`ALTER TABLE saldos SUSPEND RECLUSTER`) o quitarla, porque en una tabla con DML constante y aleatorio el mantenimiento cuesta más de lo que aporta.
D. Ejecutar `ALTER TABLE saldos RECLUSTER` manualmente cada hora.

---

**Pregunta 49** (1.5 Tipos de tabla) [Selección única]
Una herramienta de ETL externa abre **una sesión nueva para cada paso** del pipeline. El paso 1 crea una tabla intermedia con `CREATE TEMPORARY TABLE stg_ventas ...` y el paso 2, en otra sesión, la lee. El paso 2 falla porque la tabla no existe. La tabla se puede reconstruir y no necesita Fail-safe.
¿Cuál es la mejor corrección?
A. Usar `CREATE TABLE` (permanente) con `DATA_RETENTION_TIME_IN_DAYS = 0`.
B. Crear una vista materializada en lugar de la tabla.
C. Subir `DATA_RETENTION_TIME_IN_DAYS` de la tabla temporal a 1.
D. Usar `CREATE TRANSIENT TABLE`: persiste entre sesiones y no tiene Fail-safe.

---

**Pregunta 50** (1.5 Vistas materializadas) [Seleccione 2 de 5]
¿Cuáles **dos** sentencias `CREATE MATERIALIZED VIEW` **fallan**?
A. `... AS SELECT region, SUM(monto) AS total FROM ventas GROUP BY region;`
B. `... AS SELECT v.region, c.segmento, v.monto FROM ventas v JOIN clientes c ON v.cliente_id = c.id;`
C. `... AS SELECT id, region, monto FROM ventas WHERE pais = 'AR';`
D. `... AS SELECT id, ROW_NUMBER() OVER (PARTITION BY region ORDER BY monto DESC) AS rn FROM ventas;`
E. `... AS SELECT region, APPROX_COUNT_DISTINCT(cliente_id) AS clientes FROM ventas GROUP BY region;`

---

**Pregunta 51** (1.5 Dynamic tables frente a vistas materializadas) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre el **cómputo** que usan son correctas?
A. Las vistas materializadas se refrescan con el warehouse que indica su propietario en `WAREHOUSE = ...`.
B. Las dynamic tables usan siempre cómputo serverless y no aceptan un parámetro `WAREHOUSE`.
C. El refresco de una dynamic table usa el warehouse indicado en su definición, que se factura como cualquier consumo de ese warehouse.
D. Ninguna de las dos consume créditos de cómputo, solo almacenamiento.
E. El mantenimiento de una vista materializada es **serverless** y se ve en `MATERIALIZED_VIEW_REFRESH_HISTORY`.

---

**Pregunta 52** (1.2 Snowflake CLI) [Selección única]
Un ingeniero quiere ejecutar desde su terminal el archivo `migracion_v3.sql`, que tiene 40 sentencias, usando la conexión `prod` definida en su `config.toml`.
¿Qué comando corresponde?
A. `snow object deploy migracion_v3.sql`
B. `snow sql -f migracion_v3.sql -c prod`
C. `snowcd migracion_v3.sql --connection prod`
D. `snow streamlit deploy -f migracion_v3.sql`

---

**Pregunta 53** (1.3 Contexto de sesión) [Selección única]
Un usuario con rol primario `ANALISTA` ejecuta `USE SECONDARY ROLES ALL;` (tiene asignados también `MKT` y `FINANZAS`) y luego `SELECT CURRENT_ROLE(), CURRENT_SECONDARY_ROLES();`.
¿Qué devuelve `CURRENT_ROLE()`?
A. `ANALISTA`, porque `CURRENT_ROLE()` siempre devuelve solo el rol primario.
B. `ANALISTA,MKT,FINANZAS`.
C. `ALL`.
D. El rol con más privilegios de la jerarquía.

---

**Pregunta 54** (1.6 Cortex: RAG sobre documentos) [Selección única]
Una empresa tiene 20.000 PDF de contratos en un stage interno y quiere un chatbot que responda preguntas citando los fragmentos relevantes, **todo dentro de Snowflake**.
¿Qué secuencia de componentes es la más adecuada?
A. `COPY INTO` de los PDF a una columna VARIANT → Search Optimization → `AI_SENTIMENT`.
B. Tabla externa sobre el stage → vista materializada → Cortex Analyst.
C. `AI_CLASSIFY` sobre los PDF → Feature Store → Model Registry.
D. `AI_PARSE_DOCUMENT` para extraer el texto → dividirlo en fragmentos en una tabla → **Cortex Search Service** sobre los fragmentos → `AI_COMPLETE` para generar la respuesta con los fragmentos recuperados.

---

**Pregunta 55** (1.6 Snowpark) [Selección única]
Un científico de datos quiere **entrenar** un modelo de scikit-learn con 30 millones de filas dentro de Snowflake y **guardar** el modelo resultante, invocando el proceso desde un task nocturno.
¿Qué objeto de Snowpark es el más adecuado para el entrenamiento?
A. Una UDF escalar de Python llamada en un `SELECT` sobre la tabla de entrenamiento.
B. Una external function que llame a un endpoint de entrenamiento.
C. Un **stored procedure** de Snowpark Python, ejecutado en un warehouse Snowpark-optimized.
D. Una vista segura con el código de entrenamiento.

---

**Pregunta 56** (1.4 Cargas de trabajo y caché) [Selección única]
Dos equipos de BI (Comercial y Marketing) consultan **las mismas tablas de hechos** con tableros parecidos, cada uno en su propio warehouse SMALL, que casi nunca supera el 30% de uso. Ambos ven valores bajos de *Percentage scanned from cache*.
¿Qué cambio es el más probable que mejore el rendimiento **y** reduzca el costo?
A. Consolidar ambos equipos en un mismo warehouse (eventualmente multi-cluster), porque las consultas parecidas aprovechan la misma caché local y se evita tener dos warehouses subutilizados.
B. Bajar `AUTO_SUSPEND` de ambos warehouses a 0.
C. Activar QAS en ambos warehouses.
D. Separarlos todavía más, creando un warehouse por usuario.

---

**Pregunta 57** (1.4 Escalado horizontal frente a vertical) [Selección única]
Un único reporte trimestral tarda 2 horas en un warehouse MEDIUM. El administrador lo configura como multi-cluster con `MAX_CLUSTER_COUNT = 10`, pero el reporte sigue tardando 2 horas.
¿Por qué?
A. Multi-cluster agrega clusters para atender **más consultas concurrentes**; una consulta individual se ejecuta en un solo cluster, así que no se acelera. Para eso hay que escalar verticalmente u optimizar la consulta.
B. Multi-cluster solo funciona con `SCALING_POLICY = ECONOMY`.
C. Falta poner `MIN_CLUSTER_COUNT = 10`, para que los 10 clusters ejecuten la consulta en paralelo.
D. Multi-cluster requiere Business Critical para paralelizar consultas.

---

**Pregunta 58** (1.6 Acceso a Cortex) [Selección única]
Seguridad descubre que **cualquier usuario** de la cuenta puede ejecutar `AI_COMPLETE` y generar consumo. Quiere que solo el rol `AI_ANALISTA` pueda usar las funciones de IA de Cortex.
¿Qué combinación de acciones corresponde?
A. Crear una network policy que bloquee los endpoints de Cortex.
B. Quitar el privilegio `USAGE` sobre los warehouses a todos los roles salvo `AI_ANALISTA`.
C. Revocar el rol de base de datos `SNOWFLAKE.CORTEX_USER` del rol `PUBLIC` y otorgarlo solo a `AI_ANALISTA`.
D. Poner `CORTEX_ENABLED_CROSS_REGION = 'DISABLED'`.

---

**Pregunta 59** (1.1 Capa de almacenamiento) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre la facturación de la **capa de almacenamiento** son correctas?
A. Se factura según el tamaño **sin comprimir** de los datos cargados.
B. Se factura por el promedio diario de TB almacenados en el mes, sobre el tamaño **comprimido**.
C. Los datos en Time Travel y Fail-safe no se facturan, porque son responsabilidad de Snowflake.
D. Los archivos en stages internos y los datos retenidos por clones también suman al almacenamiento facturado.
E. El almacenamiento se factura solo mientras algún warehouse está encendido.

---

**Pregunta 60** (1.1 Ediciones / 1.4) [Selección única]
En una cuenta **Standard**, un analista ejecuta `ALTER WAREHOUSE adhoc_wh SET ENABLE_QUERY_ACCELERATION = TRUE;` para acelerar unas consultas con scans enormes, y la sentencia falla.
¿Cuál es la causa y qué alternativa tiene **sin cambiar de edición**?
A. Le falta el privilegio `OPERATE`; con ese privilegio la sentencia funciona.
B. QAS solo funciona en warehouses Snowpark-optimized; debe cambiar el tipo de warehouse.
C. Hay que habilitar primero `QUERY_ACCELERATION_MAX_SCALE_FACTOR = 0`.
D. Query Acceleration Service requiere **Enterprise**; en Standard puede escalar verticalmente el warehouse (o usar uno más grande solo para esas consultas) y optimizar los filtros.

---
---

# 🔑 Clave de respuestas — Tanda 3

| # | Resp. | Explicación |
|---|---|---|
| 41 | **B** | Concurrencia → multi-cluster. Volcado a disco remoto → escalar verticalmente. Búsqueda puntual de alta cardinalidad → SOS. Scans grandes puntuales en un warehouse con carga mixta → QAS. Es el patrón más preguntado del dominio. |
| 42 | **C** | Masking y SOS requieren Enterprise, pero **Private Link** requiere **Business Critical**, que también incluye lo anterior. VPS cumple, pero no es la más barata. |
| 43 | **A, D** | La clonación zero-copy y Secure Data Sharing están en todas las ediciones. Multi-cluster, Time Travel de más de 1 día y vistas materializadas requieren Enterprise. |
| 44 | **B** | 4 créditos/h × (0,5 h × 1 + 0,5 h × 3 + 0,5 h × 2) = 4 × 3 = **12**. |
| 45 | **B, E** | SMALL: 2 × 64/60 ≈ 2,13 créditos. LARGE: 8 × 16/60 ≈ 2,13. Con facturación por segundo, si la consulta escala bien, el costo es el mismo y el resultado llega antes. Multi-cluster no acelera una consulta individual. |
| 46 | **D** | `SHOW PARAMETERS ... IN TABLE` muestra el valor efectivo y la columna `level` indica dónde está definido (ACCOUNT, DATABASE, SCHEMA o TABLE). |
| 47 | **A** | Para ver metadatos no hace falta un warehouse, pero para **ejecutar** la consulta sí: `USAGE` sobre un warehouse y tenerlo seleccionado en la sesión. |
| 48 | **C** | Una tabla con DML constante y aleatorio hace que Automatic Clustering reescriba particiones sin parar. Hay que reevaluar o suspender el reclustering. El `RECLUSTER` manual está deprecado. |
| 49 | **D** | Las tablas temporales solo existen en la sesión que las crea. Las transitorias persisten entre sesiones, sin Fail-safe. Una permanente con retención 0 igual tiene 7 días de Fail-safe. |
| 50 | **B, D** | Las vistas materializadas no admiten **JOIN** ni **funciones de ventana**. Las agregaciones con GROUP BY, los filtros y `APPROX_COUNT_DISTINCT` sí están permitidos. |
| 51 | **C, E** | Una dynamic table usa **su warehouse**; una vista materializada usa **cómputo serverless**. Es una distinción clásica. |
| 52 | **B** | `snow sql -f <archivo> -c <conexión>` ejecuta un archivo SQL. `snow object` gestiona objetos y `snowcd` solo diagnostica la red. |
| 53 | **A** | `CURRENT_ROLE()` devuelve el **primario**; los secundarios se ven con `CURRENT_SECONDARY_ROLES()`. Por eso las políticas deberían usar `IS_ROLE_IN_SESSION()`. |
| 54 | **D** | El patrón RAG en Snowflake es: extraer el texto, dividirlo en fragmentos, indexar con **Cortex Search** y generar la respuesta con **AI_COMPLETE**. Cortex Analyst es para datos estructurados. |
| 55 | **C** | Entrenar es un proceso de un solo nodo, con estado y que escribe resultados: corresponde a un **stored procedure** (se puede invocar desde un task), idealmente en un warehouse Snowpark-optimized por la memoria. Una UDF se ejecuta fila por fila o por lotes, sin control del proceso. |
| 56 | **A** | Agrupar cargas parecidas en un mismo warehouse mejora la caché local y la utilización. Separar por equipo solo conviene cuando las cargas compiten o tienen perfiles distintos. |
| 57 | **A** | Escalar horizontalmente sirve para la concurrencia; para acelerar una consulta individual hay que escalar verticalmente. Es una trampa muy frecuente. |
| 58 | **C** | El acceso a Cortex se controla con el rol de base de datos `SNOWFLAKE.CORTEX_USER`, que por defecto está otorgado a `PUBLIC`. Hay que revocarlo y otorgarlo solo a quien corresponda. |
| 59 | **B, D** | El almacenamiento se factura por el promedio mensual **comprimido**, e incluye stages, Time Travel, Fail-safe y datos retenidos por clones. No depende de los warehouses. |
| 60 | **D** | QAS es una función de **Enterprise**. En Standard, la alternativa es escalar verticalmente u optimizar la consulta. |

**Distribución de respuestas (selección única):** A ×4 · B ×3 · C ×4 · D ×4
Va la Tanda 4 del Módulo 1 (P61–P80), la última y más difícil: cada pregunta combina 2 o 3 conceptos.

⚠️ Antes: corrección de un error en el complemento del Módulo 1
Al preparar esta tanda verifiqué un dato y encontré que en el complemento del Módulo 1 escribí algo incorrecto, en la sección "Retención y Fail-safe por tipo de tabla". Dije que, al eliminar un esquema o una base de datos, las tablas hijas con retención explícita conservaban la suya. Es al revés: Snowflake no respeta la retención explícita de los objetos hijos. Las tablas hijas se retienen el mismo tiempo que el esquema o la base de datos eliminados. 1 Para que se respete la retención de cada tabla, hay que eliminarlas una por una antes de eliminar el esquema o la base de datos. 2

Reemplaza esa línea en tu material por:

Si eliminas un esquema o una base de datos, los objetos hijos se retienen el mismo tiempo que el contenedor eliminado, aunque tengan una retención explícita distinta. Para respetar la de cada tabla, elimínalas antes de eliminar el contenedor.

Ojo con esta tanda: solo verifiqué en la documentación las preguntas 65, 66 y 73. El resto lo escribí de memoria. Contrasta en especial:

Pregunta 62: qué se replica en un failover.
Pregunta 64: la caché por cluster en multi-cluster.
Pregunta 74: si el reclustering aumenta el almacenamiento de Time Travel y Fail-safe.
Pregunta 75: la recomendación de tamaño de warehouse para las funciones de IA.
MARKDOWN

# Módulo 1 — Banco de preguntas ultra-difíciles (Tanda 4: P61–P80)
## Snowflake SnowPro Core COF-C03 · Dominio 1: Características y arquitectura (31%)
### Nivel: ultra (cada pregunta combina 2 o 3 conceptos)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 61** (Clonación + caché de resultados + almacenamiento) [Seleccione 2 de 5]
A las 10:00 se ejecuta `SELECT region, SUM(monto) FROM prod.ventas GROUP BY region;` (tarda 50 s). A las 10:05 se ejecuta `CREATE TABLE prod.ventas_qa CLONE prod.ventas;` y a las 10:06 `SELECT region, SUM(monto) FROM prod.ventas_qa GROUP BY region;`. No hubo DML entre medio.
¿Cuáles **dos** afirmaciones son correctas?
A. El clon comparte las micro-particiones de `ventas`, así que no genera almacenamiento nuevo hasta que una de las dos tablas cambie.
B. La consulta de las 10:06 reutiliza la caché de resultados de las 10:00, porque los datos son idénticos.
C. El clon duplica de inmediato el almacenamiento, pero la consulta de las 10:06 sale de la caché de resultados.
D. La consulta de las 10:06 se ejecuta en el warehouse, porque la caché de resultados se asocia a la consulta exacta sobre `ventas`, no sobre `ventas_qa`.
E. La consulta de las 10:06 se resuelve con la caché de metadatos, porque el clon solo tiene metadatos.

---

**Pregunta 62** (Replicación + edición + warehouses/cachés) [Seleccione 2 de 5]
Una cuenta Business Critical replica con un **failover group** que incluye `DATABASES`, `ROLES`, `USERS` y `WAREHOUSES` hacia una cuenta secundaria en otra región. Hay una caída regional y se ejecuta `ALTER FAILOVER GROUP fg PRIMARY;` en la secundaria.
¿Cuáles **dos** afirmaciones son correctas?
A. Las consultas que estaban en ejecución en la primaria continúan en la secundaria desde el punto en que quedaron.
B. Los warehouses existen en la secundaria como definiciones replicadas, pero arrancan sin caché local: las primeras consultas leen desde el almacenamiento.
C. La caché de resultados de la primaria se replica, así que las consultas repetidas siguen saliendo de la caché.
D. Para aceptar escrituras en la secundaria no hace falta promoverla, porque las réplicas de un failover group siempre aceptan escrituras.
E. Los datos disponibles son los del **último refresco** replicado; los cambios hechos en la primaria después de ese refresco no están en la secundaria.

---

**Pregunta 63** (Clonación + tipos de tabla + Fail-safe) [Selección única]
Para ahorrar almacenamiento en desarrollo, un ingeniero ejecuta:
```sql
CREATE TRANSIENT DATABASE dev_db CLONE prod_db;
```
`prod_db` es permanente, con 30 días de retención en Enterprise.
¿Qué ocurre?
A. Falla: una base de datos permanente solo se puede clonar como permanente.
B. Se crea `dev_db`, pero sus tablas siguen siendo permanentes, con 30 días de Time Travel y 7 de Fail-safe.
C. Se crea `dev_db` como transitoria: sus tablas son transitorias, sin Fail-safe y con una retención máxima de 1 día.
D. Se crea `dev_db` como transitoria, y sus tablas conservan los 30 días de Time Travel pero sin Fail-safe.

---

**Pregunta 64** (Multi-cluster + caché del warehouse + cambio de tamaño) [Seleccione 2 de 5]
`BI_WH` es multi-cluster (auto-scale de 1 a 4). A las 9:00 hay 4 clusters encendidos con su caché local "caliente". A las 11:00, con poca carga, Snowflake apaga 3 clusters. A las 12:00, el administrador cambia el tamaño de MEDIUM a LARGE.
¿Cuáles **dos** afirmaciones son correctas?
A. Cada cluster tiene su propia caché local; al apagarse los 3 clusters, sus cachés se pierden.
B. Las cachés de los clusters que se apagan se transfieren al cluster que queda encendido.
C. Al pasar a LARGE, los recursos nuevos arrancan sin caché, así que hasta que se "calienten" las consultas pueden leer más desde el almacenamiento.
D. Cambiar el tamaño a LARGE vacía la caché de resultados de las consultas que corrieron en `BI_WH`.
E. Con multi-cluster, la caché local se comparte entre todos los clusters del warehouse.

---

**Pregunta 65** (Retención + DROP SCHEMA + UNDROP) [Selección única]
En una cuenta Enterprise:
- El esquema `dw.staging` tiene `DATA_RETENTION_TIME_IN_DAYS = 30`.
- La tabla `dw.staging.logs` tiene `DATA_RETENTION_TIME_IN_DAYS = 2` (explícito).
- El lunes se ejecuta `DROP SCHEMA dw.staging;` (sin eliminar antes la tabla).
- **10 días después** se ejecuta `UNDROP SCHEMA dw.staging;`.

¿Qué pasa con la tabla `logs`?
A. El esquema se restaura vacío, porque `logs` venció a los 2 días y pasó a Fail-safe.
B. El esquema se restaura con la tabla `logs`, porque al eliminar el esquema las tablas hijas se retienen el mismo tiempo que el esquema (30 días), sin respetar su retención explícita.
C. El `UNDROP` falla, porque uno de los objetos hijos ya no está en Time Travel.
D. El esquema se restaura y `logs` hay que recuperarla aparte, con el soporte de Snowflake.

---

**Pregunta 66** (Clonación + Time Travel + retención de hijos) [Selección única]
La base de datos `db1` tiene una retención de 7 días; la tabla `db1.public.t1` tiene una retención explícita de **1 día**. Un ingeniero ejecuta:
```sql
CREATE DATABASE db1_snapshot CLONE db1 AT (OFFSET => -60*60*48);   -- hace 2 días
```
¿Qué ocurre?
A. Se crea el clon con todas las tablas, y `t1` aparece vacía.
B. Se crea el clon sin `t1`, y con un aviso.
C. Se crea el clon y `t1` toma el estado más antiguo que tenga disponible (hace 1 día).
D. La clonación **falla**, porque los datos históricos de `t1` en ese punto ya no están en Time Travel.

---

**Pregunta 67** (Servicios serverless + vistas de costo) [Seleccione 3 de 5]
FinOps quiere armar un tablero con el costo de los servicios **serverless** de optimización y mantenimiento.
¿Qué **tres** vistas de `SNOWFLAKE.ACCOUNT_USAGE` debe usar?
A. `WAREHOUSE_METERING_HISTORY`
B. `AUTOMATIC_CLUSTERING_HISTORY`
C. `SEARCH_OPTIMIZATION_HISTORY`
D. `LOGIN_HISTORY`
E. `MATERIALIZED_VIEW_REFRESH_HISTORY`

---

**Pregunta 68** (Dynamic tables + warehouse + AUTO_SUSPEND) [Selección única]
Un ingeniero crea 5 dynamic tables con `TARGET_LAG = '1 minute'` sobre el warehouse `DT_WH` (MEDIUM, `AUTO_SUSPEND = 60`). Las tablas base reciben datos cada pocos segundos durante todo el día. A fin de mes, `DT_WH` facturó casi 24 horas diarias.
¿Cuál es la explicación más probable y qué se puede hacer?
A. Un `TARGET_LAG` tan bajo dispara refrescos casi constantes, así que el warehouse prácticamente nunca llega a estar 60 s inactivo. Hay que subir el `TARGET_LAG` hasta donde lo permita el negocio (o usar `DOWNSTREAM` en las tablas intermedias).
B. Las dynamic tables desactivan `AUTO_SUSPEND` del warehouse que usan.
C. Las dynamic tables siempre usan un warehouse dedicado de 24 horas.
D. Es un error de facturación: los refrescos de las dynamic tables son serverless.

---

**Pregunta 69** (Vistas seguras + vistas materializadas + sharing) [Selección única]
Un proveedor quiere compartir con sus clientes una **agregación costosa y precalculada** sobre una sola tabla de 40 TB, de modo que (1) la consulta sea rápida para los consumidores, (2) no puedan ver la lógica SQL y (3) se pueda incluir en un share.
¿Qué objeto debe crear?
A. Una vista estándar con `COMMENT = 'privada'`.
B. Una dynamic table con `TARGET_LAG = DOWNSTREAM`.
C. Una **vista materializada segura** (`CREATE SECURE MATERIALIZED VIEW`).
D. Una vista materializada estándar, porque las vistas materializadas ya ocultan su definición.

---

**Pregunta 70** (Tablas temporales + clonación) [Selección única]
Durante una sesión de análisis, un analista llena una tabla **temporal** `tmp_resultado` con 3 horas de cálculos. Antes de cerrar la sesión quiere conservar ese resultado como tabla **permanente** con el mínimo esfuerzo.
¿Qué opción funciona?
A. `CREATE TABLE resultado CLONE tmp_resultado;`
B. `ALTER TABLE tmp_resultado SET TABLE_TYPE = PERMANENT;`
C. `ALTER TABLE tmp_resultado SET DATA_RETENTION_TIME_IN_DAYS = 90;`
D. `CREATE TABLE resultado AS SELECT * FROM tmp_resultado;`, porque una tabla temporal no se puede clonar como permanente.

---

**Pregunta 71** (Cloud Services + metadatos + facturación) [Selección única]
Una herramienta de BI mal configurada consulta `INFORMATION_SCHEMA.TABLES` y ejecuta `SHOW` cada 5 segundos, todo el día. Los warehouses consumen 100 créditos diarios, y `METERING_DAILY_HISTORY` muestra 40 créditos diarios de Cloud Services.
¿Cuántos créditos de Cloud Services se facturan por día y por qué?
A. 0, porque las consultas a metadatos son gratuitas.
B. 30, porque se descuenta el 10% del cómputo de warehouses (10) y se factura el excedente.
C. 40, porque cuando se supera el 10% se factura el total.
D. 4, porque se factura solo el 10% de lo consumido.

---

**Pregunta 72** (Gen2 + tipo de carga) [Selección única]
Una empresa evalúa migrar sus warehouses a Gen2 y quiere empezar por la carga que **más se beneficia** de las mejoras de esta generación.
¿Cuál conviene elegir primero?
A. El warehouse de ETL que ejecuta muchos `MERGE`, `UPDATE` y `DELETE` sobre tablas grandes.
B. El warehouse que solo atiende consultas resueltas por la caché de resultados.
C. El warehouse Snowpark-optimized de entrenamiento de ML.
D. El warehouse de BI que más tiempo pasa suspendido.

---

**Pregunta 73** (UNDROP + nombres en conflicto) [Selección única]
El viernes se eliminó por error la base de datos `FINANZAS`. El lunes, sin saberlo, otro equipo creó una base de datos **nueva** también llamada `FINANZAS` y cargó datos en ella. Hay que recuperar la versión del viernes sin perder la nueva. La retención es de 30 días.
¿Cuál es el procedimiento correcto?
A. `UNDROP DATABASE finanzas;`: Snowflake detecta el conflicto y restaura la versión anterior con otro nombre.
B. Eliminar la base nueva y después hacer `UNDROP`.
C. Renombrar la base actual (`ALTER DATABASE finanzas RENAME TO finanzas_nueva;`) y después ejecutar `UNDROP DATABASE finanzas;`.
D. Pedir al soporte de Snowflake que la recupere desde Fail-safe.

---

**Pregunta 74** (Clustering + micro-particiones + almacenamiento) [Seleccione 2 de 5]
Se agrega `CLUSTER BY (fecha)` a una tabla permanente de 50 TB, muy desordenada, con 90 días de retención. En las semanas siguientes, Automatic Clustering reorganiza gran parte de la tabla.
¿Cuáles **dos** afirmaciones son correctas?
A. El reclustering modifica las micro-particiones en el lugar, sin crear versiones nuevas.
B. El reclustering escribe micro-particiones nuevas, y las anteriores quedan en Time Travel (y luego en Fail-safe), así que el almacenamiento facturado puede crecer bastante durante un tiempo.
C. El reclustering usa el warehouse del propietario de la tabla.
D. El reclustering consume créditos serverless, que se ven en `AUTOMATIC_CLUSTERING_HISTORY`.
E. Las consultas no pueden ejecutarse sobre la tabla mientras se reorganiza.

---

**Pregunta 75** (Funciones de IA + warehouses + costo) [Seleccione 2 de 5]
Un equipo ejecuta `AI_COMPLETE` sobre 5 millones de filas en un warehouse 4XLARGE "para que vaya más rápido", y el costo se dispara.
¿Cuáles **dos** afirmaciones son correctas?
A. El costo de las funciones de IA se basa principalmente en los **tokens** procesados, que se facturan aparte del warehouse.
B. El costo de la IA depende solo del tamaño del warehouse; los tokens no se cobran.
C. Las funciones de IA no necesitan warehouse y no se pueden llamar desde SQL.
D. Un 4XLARGE multiplica por 4 la velocidad de respuesta del modelo de lenguaje.
E. Snowflake recomienda warehouses chicos (no mayores que MEDIUM) para estas consultas, porque un warehouse más grande casi no acelera la inferencia y sí aumenta el costo.

---

**Pregunta 76** (Tablas externas + streams + CDC) [Selección única]
Un equipo necesita procesar **solo los archivos nuevos** que llegan a una tabla externa (con `AUTO_REFRESH = TRUE`) para cargarlos en una tabla interna con un task.
¿Qué tipo de stream corresponde?
A. Un stream estándar, que captura INSERT, UPDATE y DELETE de la tabla externa.
B. Un stream `APPEND_ONLY`, que es el único admitido en tablas externas.
C. No se pueden crear streams sobre tablas externas; hay que usar Snowpipe.
D. Un stream `INSERT_ONLY = TRUE`, que es el admitido para tablas externas.

---

**Pregunta 77** (Snowpark + cómputo) [Selección única]
Un desarrollador ejecuta `df = session.table("eventos").to_pandas()` sobre una tabla de 2.000 millones de filas, y su notebook local se queda sin memoria.
¿Qué recomendación es correcta?
A. Usar un warehouse más grande, porque el DataFrame de pandas se procesa en Snowflake.
B. Hacer las transformaciones con DataFrames de Snowpark (que se ejecutan en Snowflake con push-down) y traer al cliente solo el resultado reducido, o guardarlo con `save_as_table`.
C. Usar `collect()` en lugar de `to_pandas()`, porque `collect()` no trae datos al cliente.
D. Activar QAS en el warehouse de la sesión.

---

**Pregunta 78** (SnowCD + autenticación) [Selección única]
SnowCD informa que **todos** los endpoints son accesibles, pero un usuario sigue sin poder iniciar sesión desde esa máquina y recibe el error "IP not allowed".
¿Qué conclusión es correcta?
A. SnowCD solo valida la **conectividad de red** hacia los endpoints; el bloqueo viene de una **network policy** de Snowflake, que hay que revisar a nivel de cuenta o de usuario.
B. SnowCD es incorrecto; hay que volver a ejecutarlo con `SYSTEM$ALLOWLIST_PRIVATELINK()`.
C. El usuario necesita el rol ACCOUNTADMIN.
D. Hay que reinstalar el driver JDBC.

---

**Pregunta 79** (Caché de resultados + facturación + warehouse suspendido) [Selección única]
`REP_WH` está suspendido. Un usuario repite una consulta idéntica a una de hace 3 horas, sin cambios en los datos, y obtiene el resultado en 80 ms.
¿Qué se factura?
A. 60 segundos de `REP_WH`, por el mínimo de reanudación.
B. Nada, ni siquiera la capa de servicios en la nube.
C. No se reanuda `REP_WH` ni se consumen créditos de warehouse. Solo hay un uso mínimo de la capa de servicios en la nube, que se factura únicamente si se supera el 10% diario.
D. El tiempo que tardaría la consulta si se ejecutara completa.

---

**Pregunta 80** (Ediciones con 3 requisitos combinados) [Selección única]
Hoy una empresa usa la edición Standard. El directorio exige para el próximo trimestre: (1) **failover** de la cuenta a otra región ante desastres, con promoción del secundario; (2) **multi-cluster** para el portal de clientes y (3) **Time Travel de 30 días**.
¿Cuál es la edición **mínima**?
A. Standard
B. Enterprise
C. Virtual Private Snowflake (VPS)
D. Business Critical

---
---

# 🔑 Clave de respuestas — Tanda 4

| # | Resp. | Explicación |
|---|---|---|
| 61 | **A, D** | El clon comparte micro-particiones (zero-copy). La caché de resultados exige la consulta **exacta**: otra tabla es otra consulta, así que se ejecuta. |
| 62 | **B, E** | Se replican las **definiciones** de los warehouses, no su caché ni la caché de resultados. Los datos disponibles son los del último refresco. Las consultas en curso no se trasladan, y el secundario tiene que **promoverse** para aceptar escrituras. |
| 63 | **C** | Una base permanente se puede clonar como transitoria. Todas sus tablas pasan a ser transitorias, sin Fail-safe y con 1 día como máximo de Time Travel. |
| 64 | **A, C** | La caché local es **por cluster** y se pierde al apagarlo. Los recursos nuevos de un cambio de tamaño arrancan sin caché. La caché de resultados no depende del warehouse. |
| 65 | **B** | ✅ Verificado en la documentación: al eliminar un esquema, las tablas hijas se retienen el mismo tiempo que el esquema y no se respeta su retención explícita. A los 10 días, dentro de los 30, el `UNDROP` restaura todo. |
| 66 | **D** | ✅ Verificado: si un hijo tiene una retención más corta que el punto pedido, sus datos históricos ya salieron de Time Travel y la clonación **falla**. |
| 67 | **B, C, E** | Clustering, SOS y vistas materializadas son serverless y cada uno tiene su vista. `WAREHOUSE_METERING_HISTORY` es para warehouses, no para serverless. |
| 68 | **A** | La dynamic table usa **su warehouse**. Con un lag de 1 minuto y datos constantes, el warehouse nunca está 60 s inactivo. Subir el lag o usar `DOWNSTREAM` reduce los refrescos. |
| 69 | **C** | La vista materializada **segura** combina precálculo, ocultamiento de la definición y la posibilidad de compartirla. Una vista materializada no segura no se puede compartir y su definición se ve. |
| 70 | **D** | Una tabla temporal (o transitoria) **no se puede clonar como permanente**. CTAS crea la permanente. No existe `SET TABLE_TYPE`. |
| 71 | **B** | 40 − 10 (el 10% de 100) = **30** créditos. Las consultas intensivas a metadatos encarecen la capa de servicios en la nube. |
| 72 | **A** | ✅ Verificado: Gen2 mejora sobre todo DELETE, UPDATE, MERGE y los scans. Snowpark-optimized no es un warehouse estándar, así que Gen2 no se le aplica. |
| 73 | **C** | ✅ Verificado: se renombra la versión actual y luego se hace `UNDROP` de la anterior. `UNDROP` falla si existe un objeto con el mismo nombre. |
| 74 | **B, D** | El reclustering reescribe particiones (que son inmutables): las versiones anteriores ocupan Time Travel y Fail-safe. Es serverless y la tabla sigue disponible mientras tanto. |
| 75 | **A, E** | Las funciones de IA se cobran por **tokens**. Un warehouse grande no acelera el modelo de lenguaje; se recomienda que no supere MEDIUM. |
| 76 | **D** | Las tablas externas admiten streams `INSERT_ONLY`. `APPEND_ONLY` es para tablas estándar. |
| 77 | **B** | `to_pandas()` y `collect()` **traen los datos al cliente**. Hay que transformar con Snowpark (push-down) y traer solo el resultado reducido. |
| 78 | **A** | SnowCD diagnostica la red, no la autorización. "IP not allowed" indica una **network policy**. |
| 79 | **C** | La caché de resultados no reanuda el warehouse. Solo usa un mínimo de servicios en la nube, que se cubre con el ajuste del 10%. |
| 80 | **D** | El **failover** con promoción del secundario (failover groups) requiere **Business Critical**, que también incluye multi-cluster y Time Travel de hasta 90 días. VPS cumple, pero no es la mínima. |

**Distribución de respuestas (selección única):** A ×3 · B ×3 · C ×4 · D ×4
