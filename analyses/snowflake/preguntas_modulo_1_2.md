# Módulo 1 — Banco de preguntas ultra-difíciles (Tandas 5 y 6: P81–P120)
## Snowflake SnowPro Core COF-C03 · Dominio 1: Características y arquitectura (31%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---
# TANDA 5 (P81–P100)
---

**Pregunta 81** (1.1 Separación de cómputo y almacenamiento) [Seleccione 2 de 5]
`ETL_WH` ejecuta un `MERGE` pesado sobre `VENTAS` mientras, al mismo tiempo, `BI_WH` ejecuta consultas de lectura sobre la misma tabla.
¿Cuáles **dos** afirmaciones son correctas?
A. Los dos warehouses comparten CPU y memoria, así que el MERGE frena directamente a las consultas de BI.
B. Cada warehouse tiene sus **propios recursos de cómputo**: el MERGE no consume CPU ni memoria de `BI_WH`.
C. Los dos warehouses leen del mismo almacenamiento centralizado, y los metadatos de las micro-particiones los gestiona la capa de **servicios en la nube**.
D. Para que BI no espere, hay que copiar la tabla a un almacenamiento propio de `BI_WH`.
E. `BI_WH` solo puede leer la tabla cuando `ETL_WH` está suspendido.

---

**Pregunta 82** (1.1 Capa de almacenamiento) [Selección única]
Un arquitecto de seguridad pregunta dónde y cómo se guardan físicamente las tablas permanentes de una cuenta estándar (no Iceberg).
¿Qué es correcto?
A. En los discos locales de los warehouses, mientras están encendidos.
B. En el bucket S3 propio del cliente, que este puede navegar con la consola de AWS.
C. En una base de datos relacional tradicional administrada por Snowflake.
D. En el almacenamiento de objetos del proveedor de nube de la región de la cuenta, administrado por Snowflake, en formato columnar comprimido y cifrado. El cliente **no** accede directamente a esos archivos; solo los ve a través de Snowflake.

---

**Pregunta 83** (1.1 Ediciones) [Selección única]
¿Cuál de estas funciones es la **única** que requiere como mínimo **Business Critical** (las demás están en Enterprise)?
A. Tri-Secret Secure (clave gestionada por el cliente combinada con la de Snowflake)
B. Re-cifrado periódico de datos (`PERIODIC_DATA_REKEYING`)
C. Warehouses multi-cluster
D. Search Optimization Service

---

**Pregunta 84** (1.1 VPS) [Selección única]
Un organismo gubernamental exige que su entorno de Snowflake **no comparta ningún recurso** (incluidos el almacén de metadatos y el cómputo de servicios) con otras cuentas de Snowflake.
¿Qué edición corresponde?
A. Business Critical con PrivateLink.
B. Enterprise con network policies.
C. **Virtual Private Snowflake (VPS)**, un entorno completamente aislado y dedicado.
D. Business Critical con Tri-Secret Secure.

---

**Pregunta 85** (1.2 Snowsight) [Seleccione 2 de 5]
¿Cuáles **dos** acciones se pueden hacer desde **Snowsight**, sin otro cliente?
A. Ejecutar `PUT file:///C:/datos/x.csv @stage;` desde una hoja de trabajo.
B. Subir archivos a un stage interno o cargar un archivo en una tabla con la interfaz de carga de datos.
C. Ver el **Query Profile** gráfico de una consulta ejecutada.
D. Ejecutar `GET @stage/x.csv file:///tmp/;` desde una hoja de trabajo.
E. Ejecutar SnowCD.

---

**Pregunta 86** (1.2 Snowflake CLI) [Selección única]
Un desarrollador quiere listar las conexiones que tiene configuradas en Snowflake CLI y probar si la conexión `dev` funciona.
¿Qué comandos corresponden?
A. `snowsql --list` y `snowsql -c dev --test`
B. `snow connection list` y `snow connection test -c dev`
C. `snowcd list` y `snowcd test dev`
D. `snow sql -q "SHOW CONNECTIONS"`

---

**Pregunta 87** (1.2 Integración con el IDE) [Selección única]
Un equipo de ingeniería quiere escribir y ejecutar SQL, explorar bases de datos y esquemas y trabajar con código de Snowpark **sin salir de su editor**, conectado a Snowflake.
¿Qué opción corresponde?
A. La **extensión de Snowflake para VS Code**.
B. SnowCD.
C. Una reader account.
D. El conector de Spark.

---

**Pregunta 88** (1.3 Nombres calificados) [Selección única]
La sesión tiene `USE DATABASE ventas; USE SCHEMA ventas.public;`. Un ingeniero necesita leer un archivo del stage `carga` que está en la base de datos `raw`, en el esquema `landing`, dentro de la carpeta `2026/11/`.
¿Qué referencia es correcta?
A. `@carga/2026/11/`
B. `@landing.carga/2026/11/`, que se resuelve con la base de datos actual.
C. `@raw.landing.carga/2026/11/`
D. `@~/raw/landing/carga/2026/11/`

---

**Pregunta 89** (1.3 Variables de sesión como identificadores) [Selección única]
Un script recibe el nombre de una tabla en una variable de sesión: `SET tabla = 'ventas.public.pedidos_2026';`.
¿Qué consulta usa correctamente esa variable **como nombre de objeto**?
A. `SELECT COUNT(*) FROM $tabla;`
B. `SELECT COUNT(*) FROM '$tabla';`
C. `SELECT COUNT(*) FROM TABLE($tabla);`
D. `SELECT COUNT(*) FROM IDENTIFIER($tabla);`

---

**Pregunta 90** (1.3 Variables frente a parámetros) [Selección única]
Un analista ejecuta `SET TIMEZONE = 'America/Buenos_Aires';` y espera que `CURRENT_TIMESTAMP()` se muestre en hora de Buenos Aires, pero no cambia nada.
¿Por qué?
A. `SET` crea una **variable de sesión** llamada `TIMEZONE`, no cambia el parámetro. Para cambiar el parámetro hay que ejecutar `ALTER SESSION SET TIMEZONE = 'America/Buenos_Aires';`.
B. El parámetro `TIMEZONE` solo se puede cambiar a nivel de cuenta.
C. `CURRENT_TIMESTAMP()` siempre devuelve UTC, sin importar el parámetro.
D. Hay que reiniciar el warehouse.

---

**Pregunta 91** (1.3 Precedencia cuenta → usuario → sesión) [Selección única]
`ALTER ACCOUNT SET TIMEZONE = 'UTC';` · `ALTER USER ana SET TIMEZONE = 'America/Bogota';` · Ana abre una sesión nueva y no ejecuta ningún `ALTER SESSION`.
¿Qué zona horaria tiene la sesión de Ana?
A. UTC, porque gana la cuenta.
B. America/Bogota, porque el valor del usuario reemplaza al de la cuenta en sus sesiones.
C. La zona horaria del sistema operativo de su laptop.
D. Ninguna, porque hay que definirla en cada sesión.

---

**Pregunta 92** (1.3 Parámetros de objeto) [Selección única]
Un ingeniero quiere ver **todos** los parámetros que se pueden definir a nivel de la base de datos `dw`, con su valor actual y el nivel de origen.
¿Qué comando corresponde?
A. `DESCRIBE DATABASE dw;`
B. `SHOW DATABASES LIKE 'DW';`
C. `SHOW PARAMETERS IN DATABASE dw;`
D. `SELECT * FROM dw.INFORMATION_SCHEMA.PARAMETERS;`

---

**Pregunta 93** (1.4 Crear sin consumir) [Selección única]
Un administrador crea por script 15 warehouses nuevos para distintos equipos, que recién se van a usar la semana próxima. Quiere que **no consuman créditos** hasta el primer uso y que después arranquen solos.
¿Qué opciones corresponden?
A. `AUTO_SUSPEND = 0` y `AUTO_RESUME = FALSE`
B. `INITIALLY_SUSPENDED = TRUE` y `AUTO_RESUME = TRUE`
C. `WAREHOUSE_SIZE = XSMALL` sin más opciones, porque un XSMALL no consume créditos cuando está inactivo.
D. `MAX_CLUSTER_COUNT = 0`

---

**Pregunta 94** (1.4 AUTO_RESUME) [Selección única]
`REP_WH` tiene `AUTO_RESUME = FALSE` y está suspendido. Un usuario con `USAGE` sobre el warehouse ejecuta una consulta que no se puede resolver con ninguna caché.
¿Qué ocurre?
A. La consulta falla, porque el warehouse está suspendido y no se reanuda automáticamente: alguien con `OPERATE` tiene que ejecutar `ALTER WAREHOUSE rep_wh RESUME;`.
B. El warehouse se reanuda igual, porque `USAGE` incluye reanudarlo.
C. La consulta queda en cola hasta que alguien lo reanude, sin límite de tiempo.
D. Snowflake usa automáticamente otro warehouse disponible.

---

**Pregunta 95** (1.4 Cargas concurrentes) [Selección única]
Cincuenta jobs de carga **pequeños e independientes** (cada uno con un `COPY` de pocos archivos chicos) se disparan al mismo tiempo cada hora en `LOAD_WH` (SMALL). Muchos quedan en cola, aunque cada carga individual tarda pocos segundos.
¿Qué cambio es el más adecuado?
A. Escalar a 4XLARGE.
B. Combinar todos los archivos en uno solo de varios GB.
C. Convertir `LOAD_WH` en **multi-cluster** (auto-scale), para atender más cargas concurrentes sin agrandar cada cluster.
D. Activar Search Optimization en las tablas destino.

---

**Pregunta 96** (1.4 Multi-cluster de un solo cluster) [Selección única]
Un warehouse se crea con `MIN_CLUSTER_COUNT = 1` y `MAX_CLUSTER_COUNT = 1` en una cuenta Enterprise.
¿Cómo se comporta?
A. Como un warehouse multi-cluster en modo Maximized.
B. Como un warehouse **de un solo cluster**: nunca escala horizontalmente, aunque haya cola.
C. Escala hasta 10 clusters cuando hay cola.
D. Da error, porque `MAX_CLUSTER_COUNT` tiene que ser al menos 2.

---

**Pregunta 97** (1.4 Snowpark-optimized y costo) [Seleccione 2 de 5]
Un equipo propone pasar **todos** sus warehouses (BI, ETL y ad hoc) a Snowpark-optimized "porque tienen más memoria".
¿Cuáles **dos** afirmaciones son correctas?
A. Los warehouses Snowpark-optimized tienen una tarifa de créditos por hora **mayor** que un warehouse estándar del mismo tamaño.
B. Snowpark-optimized acelera cualquier consulta SQL en la misma proporción que su memoria extra.
C. Los warehouses Snowpark-optimized no consumen créditos cuando ejecutan SQL estándar.
D. Conviene reservarlos para cargas con **mucha memoria por proceso** (entrenamiento de ML en un solo nodo, UDF o procedimientos de Python pesados). Para SQL de BI típico no se justifica el costo extra.
E. Solo existen en tamaño 6XLARGE.

---

**Pregunta 98** (1.4 Gen2: disponibilidad) [Selección única]
Un administrador intenta `CREATE WAREHOUSE w_x6 WAREHOUSE_SIZE = X6LARGE GENERATION = '2';` y la sentencia falla.
¿Por qué?
A. `GENERATION` solo admite el valor `'1'`.
B. Gen2 requiere Business Critical.
C. El valor tiene que ir sin comillas.
D. Los warehouses Gen2 **no están disponibles** en los tamaños X5LARGE y X6LARGE.

---

**Pregunta 99** (1.4 AUTO_SUSPEND según la carga) [Seleccione 2 de 5]
¿Cuáles **dos** configuraciones siguen las buenas prácticas?
A. Un warehouse de **ETL batch** que ejecuta un job por hora con `AUTO_SUSPEND` bajo (por ejemplo, 60 s), porque entre jobs no hay consultas y conviene no pagar tiempo inactivo.
B. Un warehouse de ETL batch con `AUTO_SUSPEND = 0`, para no perder la caché entre jobs.
C. Un warehouse de **BI** con consultas repetidas cada pocos minutos y `AUTO_SUSPEND` algo mayor (por ejemplo, de 5 a 10 minutos), para conservar la caché local entre consultas.
D. Todos los warehouses con `AUTO_SUSPEND = 1` para minimizar el costo.
E. Los warehouses de BI con `AUTO_RESUME = FALSE`, para controlar el costo.

---

**Pregunta 100** (1.4 Reanudar un multi-cluster) [Selección única]
`APP_WH` tiene `MIN_CLUSTER_COUNT = 3`, `MAX_CLUSTER_COUNT = 6`, está suspendido y llega una sola consulta liviana.
¿Cuántos clusters se encienden al reanudarse?
A. 1, porque solo hay una consulta.
B. 3, porque al reanudarse arranca con el **mínimo de clusters** configurado.
C. 6, porque arranca siempre con el máximo.
D. 0, porque la consulta liviana se resuelve con la capa de servicios en la nube.

---
# TANDA 6 (P101–P120)
---

**Pregunta 101** (1.5 Metadatos de micro-particiones) [Seleccione 3 de 5]
¿Qué **tres** datos guarda Snowflake por cada micro-partición, para optimizar las consultas?
A. El rango de valores (mínimo y máximo) de cada columna.
B. La cantidad de valores distintos.
C. El texto de las consultas que la leyeron.
D. La cantidad de valores NULL.
E. El usuario que cargó cada fila.

---

**Pregunta 102** (1.5 Profundidad de clustering) [Selección única]
`SYSTEM$CLUSTERING_INFORMATION('ventas', '(fecha)')` devuelve un `average_depth` de **1,0** sobre una tabla de 20 TB.
¿Qué significa?
A. La tabla está muy mal agrupada y conviene agregar una clustering key.
B. Solo hay una micro-partición.
C. Las micro-particiones prácticamente **no se superponen** en `fecha`: es el mejor valor posible para el pruning por esa columna.
D. Automatic Clustering está desactivado.

---

**Pregunta 103** (1.5 Clustering natural) [Selección única]
Una tabla de 30 TB se carga todos los días con los datos del día anterior, **siempre en orden cronológico**, y casi todas las consultas filtran por `fecha`. El pruning ya es excelente.
¿Qué recomendación es correcta?
A. Definir igual `CLUSTER BY (fecha)`, porque toda tabla grande la necesita.
B. Definir `CLUSTER BY (id)`.
C. Activar Search Optimization en `fecha`.
D. **No definir** una clustering key: la carga cronológica ya produce un clustering natural por fecha, y agregar una clave solo sumaría costo de Automatic Clustering.

---

**Pregunta 104** (1.5 Clustering sobre expresiones) [Selección única]
La tabla `eventos` guarda la fecha dentro de un VARIANT: `raw:event_date` (texto `YYYY-MM-DD`). Las consultas filtran por esa fecha.
¿Qué clustering key es válida y adecuada?
A. `CLUSTER BY (raw)`
B. `CLUSTER BY (raw:event_date::DATE)`
C. `CLUSTER BY (TYPEOF(raw))`
D. No se puede agrupar por datos de un VARIANT.

---

**Pregunta 105** (1.5 Tablas temporales) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre las **tablas temporales** son correctas?
A. Otras sesiones del mismo usuario pueden verlas.
B. Solo existen en la sesión que las creó y se eliminan automáticamente al terminar esa sesión.
C. Tienen 7 días de Fail-safe.
D. No tienen Fail-safe, y su Time Travel es como máximo de 1 día (o hasta que termina la sesión).
E. Se pueden compartir con un share.

---

**Pregunta 106** (1.5 Cambiar el tipo de una tabla) [Selección única]
Un equipo quiere convertir la tabla **permanente** `stg_logs` (2 TB) en **transitoria** para ahorrar Fail-safe.
¿Qué opción funciona?
A. `ALTER TABLE stg_logs SET TRANSIENT = TRUE;`
B. `ALTER TABLE stg_logs SET DATA_RETENTION_TIME_IN_DAYS = 0;`, que la convierte en transitoria.
C. `ALTER TABLE stg_logs SET FAIL_SAFE = FALSE;`
D. El tipo de tabla **no se puede cambiar** con `ALTER`: hay que crear una tabla transitoria (por ejemplo, `CREATE TRANSIENT TABLE stg_logs_t CLONE stg_logs;` o un CTAS), cambiar las referencias y eliminar la original.

---

**Pregunta 107** (1.5 Tablas externas) [Seleccione 2 de 5]
Se crea una tabla externa sobre archivos Parquet en `s3://lake/ventas/anio=2026/mes=11/...`.
¿Cuáles **dos** afirmaciones son correctas?
A. Admite `UPDATE` y `DELETE` sobre los archivos de S3.
B. Es de **solo lectura**, y expone los datos en la columna `VALUE` (VARIANT) más pseudocolumnas como `METADATA$FILENAME`.
C. Los datos se copian al almacenamiento de Snowflake al crearla.
D. Se pueden definir **columnas de partición** a partir de la ruta de los archivos (por ejemplo, `anio` y `mes`), para que las consultas filtradas por ellas lean menos archivos.
E. Tiene 7 días de Fail-safe.

---

**Pregunta 108** (1.5 Iceberg y facturación) [Selección única]
Una empresa migra 500 TB a tablas Iceberg gestionadas por Snowflake, sobre un external volume en su propio bucket de S3.
¿Quién factura el **almacenamiento** de esos datos?
A. Snowflake, como cualquier tabla permanente.
B. Snowflake y AWS por partes iguales.
C. Nadie, porque Iceberg no tiene costo de almacenamiento.
D. El **proveedor de nube** (AWS), porque los archivos están en el bucket del cliente. Snowflake factura el cómputo que se usa para consultar y mantener las tablas.

---

**Pregunta 109** (1.5 Modo de refresco de las dynamic tables) [Selección única]
Una dynamic table agrega ventas por día sobre una tabla de 10.000 millones de filas, que recibe pocas filas nuevas por hora. El ingeniero ve que cada refresco **recalcula todo** y tarda 40 minutos.
¿Qué configuración conviene revisar?
A. `REFRESH_MODE`: con `INCREMENTAL` (cuando la consulta lo admite), solo se procesan los cambios desde el último refresco, en lugar de un `FULL` que recalcula todo.
B. Bajar el `TARGET_LAG` a 1 minuto.
C. Cambiar el warehouse a Snowpark-optimized.
D. Convertirla en una vista estándar.

---

**Pregunta 110** (1.5 Vistas estándar) [Selección única]
Un analista cree que la vista estándar `v_resumen`, que agrega 5 TB, "guarda el resultado" y por eso debería ser rápida. Sin embargo, cada consulta a la vista tarda varios minutos.
¿Qué es correcto?
A. Una vista estándar guarda el resultado, pero solo durante 24 horas.
B. Una vista estándar **solo guarda la definición**: cada consulta ejecuta la consulta subyacente. Para precalcular habría que usar una vista materializada o una dynamic table (o aprovechar la caché de resultados si la consulta se repite idéntica).
C. Las vistas estándar no se pueden consultar con un warehouse chico.
D. Hay que convertirla en vista segura para que se precalcule.

---

**Pregunta 111** (1.5 Objetos seguros) [Selección única]
Un proveedor quiere compartir una **función** que calcula una puntuación de riesgo con una fórmula propietaria, de modo que los consumidores puedan usarla en SQL **sin ver su código**.
¿Qué objeto debe crear?
A. Una UDF estándar con un comentario.
B. Un stored procedure con `EXECUTE AS OWNER`.
C. Una **UDF segura** (`CREATE SECURE FUNCTION`), que oculta su definición y se puede incluir en un share.
D. Una vista materializada.

---

**Pregunta 112** (1.6 Snowflake Notebooks) [Selección única]
Un equipo de ciencia de datos tiene un notebook que prepara features y quiere que se **ejecute todos los días a las 6:00**, sin abrirlo a mano.
¿Qué opción corresponde?
A. Exportar el notebook a PDF y ejecutarlo con SnowSQL.
B. Programar el notebook (desde Snowsight o con un task que ejecute `EXECUTE NOTEBOOK ...`).
C. Convertirlo en una vista materializada.
D. Los notebooks no se pueden programar.

---

**Pregunta 113** (1.6 Streamlit in Snowflake) [Selección única]
Una app de Streamlit in Snowflake se usa mucho, y FinOps quiere saber **qué warehouse** paga las consultas que la app ejecuta sobre los datos.
¿Qué es correcto?
A. Cada usuario paga con su warehouse por defecto.
B. Las consultas de la app son serverless.
C. Las apps de Streamlit no ejecutan consultas.
D. Las consultas de la app usan el **warehouse que se define para la app** (por ejemplo, con `QUERY_WAREHOUSE`), y se facturan como consumo de ese warehouse.

---

**Pregunta 114** (1.6 UDF vectorizadas de Snowpark) [Selección única]
Una UDF escalar de Python procesa 500 millones de filas **una por una** y tarda horas. La lógica se puede expresar con operaciones de pandas sobre columnas completas.
¿Qué mejora corresponde?
A. Convertirla en una **UDF vectorizada** (que recibe lotes de filas como DataFrames o Series de pandas), para procesar en lotes con menos sobrecarga por fila.
B. Convertirla en una UDF de JavaScript.
C. Ejecutarla en un warehouse multi-cluster.
D. Activar QAS.

---

**Pregunta 115** (1.6 Lenguajes de Snowpark) [Selección única]
¿En qué lenguajes se pueden escribir DataFrames, UDF y procedimientos con **Snowpark**?
A. Solo Python.
B. Python, Java y Scala.
C. Python, R y Go.
D. Solo SQL y JavaScript.

---

**Pregunta 116** (1.6 Funciones de IA en SQL) [Seleccione 2 de 5]
Un equipo de soporte multilingüe necesita (1) **traducir** al español los tickets que llegan en otros idiomas y (2) **generar una respuesta sugerida** para cada ticket a partir de un prompt.
¿Qué **dos** funciones corresponden?
A. `AI_TRANSLATE(texto, '', 'es')`, para traducir (con idioma de origen automático).
B. `AI_SENTIMENT(texto)`, para traducir.
C. `AI_COMPLETE(modelo, prompt)`, para generar la respuesta.
D. `AI_EMBED(texto)`, para generar la respuesta.
E. `AI_CLASSIFY(texto, ['es'])`, para traducir.

---

**Pregunta 117** (1.6 Cortex Analyst) [Selección única]
Un equipo quiere integrar Cortex Analyst en su **portal web interno**, para que los gerentes hagan preguntas en lenguaje natural sobre datos estructurados.
¿Cómo se integra Cortex Analyst en una aplicación?
A. Con un Cortex Search Service sobre las tablas.
B. Con `AI_COMPLETE` y el texto de las tablas en el prompt.
C. Mediante su **API REST**, enviando la pregunta y el modelo semántico o semantic view. La API devuelve el SQL generado (y la interpretación), y la app lo ejecuta para mostrar los resultados.
D. Con una vista materializada.

---

**Pregunta 118** (1.6 ML Functions) [Selección única]
Un analista de negocio **sin conocimientos de ML** necesita pronosticar las ventas diarias de los próximos 90 días por tienda, directamente en SQL.
¿Qué opción corresponde?
A. Un notebook con PyTorch en GPU.
B. Una external function hacia SageMaker.
C. Cortex Search.
D. La función de ML **`FORECAST`** (por ejemplo, `CREATE SNOWFLAKE.ML.FORECAST ...` y después llamar a su método de pronóstico), que entrena y pronostica sin escribir código de ML.

---

**Pregunta 119** (1.6 Model Registry) [Selección única]
Un científico de datos entrenó un modelo de XGBoost en un notebook de Snowflake y quiere **registrarlo** con nombre, versión y métricas, para que otros equipos lo invoquen desde SQL.
¿Qué hace?
A. Usa la API de Python del **Model Registry** (por ejemplo, `Registry(...).log_model(modelo, model_name=..., version_name=..., metrics=...)`), que crea un objeto de modelo en un esquema.
B. Guarda el archivo `.pkl` en un stage y lo comparte por correo.
C. Crea una vista materializada con las predicciones.
D. Lo registra en Feature Store.

---

**Pregunta 120** (1.6 Feature Store) [Selección única]
Tres equipos de ML calculan por separado las mismas variables de clientes (gasto de 30 días, frecuencia de compra, etc.), con definiciones distintas y resultados inconsistentes.
¿Qué componente de Snowflake ML resuelve el problema?
A. Model Registry.
B. **Snowflake Feature Store**: permite definir una vez las entidades y las *feature views*, mantenerlas actualizadas y reutilizarlas de forma consistente en entrenamiento e inferencia.
C. Cortex Analyst.
D. Una reader account.

---
---

# 🔑 Clave de respuestas — Tandas 5 y 6 (P81–P120)

| # | Resp. | Explicación |
|---|---|---|
| 81 | **B, C** | Cómputo y almacenamiento están separados: cada warehouse tiene sus recursos, y todos leen el mismo almacenamiento. Los metadatos los gestiona la capa de servicios en la nube. |
| 82 | **D** | Los datos se guardan en el almacenamiento de objetos administrado por Snowflake, en formato columnar, comprimido y cifrado. El cliente no accede directamente a los archivos. |
| 83 | **A** | Tri-Secret Secure requiere **Business Critical**. Rekeying, multi-cluster y SOS están en Enterprise. |
| 84 | **C** | VPS es el entorno **completamente aislado**, sin recursos compartidos con otras cuentas. |
| 85 | **B, C** | Snowsight permite cargar archivos por la interfaz y ver el Query Profile. `PUT` y `GET` no se ejecutan desde las hojas de trabajo, y SnowCD es una herramienta aparte. |
| 86 | **B** | Comandos de la CLI: `snow connection list` y `snow connection test`. |
| 87 | **A** | La extensión para VS Code integra SQL, el explorador de objetos y Snowpark en el editor. |
| 88 | **C** | Para un objeto de otra base de datos y otro esquema se usa el nombre **completo**: `@base.esquema.stage/ruta`. |
| 89 | **D** | `IDENTIFIER($var)` usa el valor de una variable como **nombre de objeto**. |
| 90 | **A** | `SET` crea una **variable**; los parámetros se cambian con `ALTER SESSION`. Es una trampa clásica. |
| 91 | **B** | El valor del usuario reemplaza al de la cuenta en sus sesiones, y la sesión reemplaza a ambos. |
| 92 | **C** | `SHOW PARAMETERS IN DATABASE` muestra cada parámetro con su valor y su nivel (`level`). |
| 93 | **B** | `INITIALLY_SUSPENDED = TRUE` evita consumir al crear el warehouse, y `AUTO_RESUME = TRUE` lo enciende en el primer uso. |
| 94 | **A** | Sin `AUTO_RESUME`, el warehouse no se enciende solo. Reanudarlo requiere `OPERATE`; `USAGE` no alcanza. |
| 95 | **C** | Muchas cargas chicas al mismo tiempo son un problema de **concurrencia** → multi-cluster. |
| 96 | **B** | MIN = MAX = 1 es un warehouse de **un solo cluster**. |
| 97 | **A, D** | Los warehouses Snowpark-optimized tienen una **tarifa mayor**, y se justifican solo en cargas que necesitan mucha memoria. |
| 98 | **D** | ✅ Verificado: Gen2 no está disponible en **X5LARGE ni X6LARGE**. |
| 99 | **A, C** | ETL batch → suspender rápido. BI con consultas frecuentes → un `AUTO_SUSPEND` algo mayor para conservar la caché. |
| 100 | **B** | Al reanudarse, un multi-cluster arranca con `MIN_CLUSTER_COUNT` clusters. |
| 101 | **A, B, D** | Mínimo y máximo, cantidad de valores distintos y cantidad de NULL, entre otros. No guarda las consultas ni los usuarios. |
| 102 | **C** | Una profundidad de alrededor de 1 significa que las particiones casi no se superponen: el clustering ideal. |
| 103 | **D** | El **clustering natural** por orden de carga ya da buen pruning. Una clave solo sumaría costo. |
| 104 | **B** | Las clustering keys admiten **expresiones**, incluidas rutas de un VARIANT con cast. |
| 105 | **B, D** | Las tablas temporales viven solo en su sesión, no tienen Fail-safe y su Time Travel es de 1 día como máximo. No se comparten. |
| 106 | **D** | El tipo de tabla **no se cambia con `ALTER`**. Hay que recrearla (con un clon o CTAS). Una permanente con retención 0 sigue teniendo Fail-safe. |
| 107 | **B, D** | Las tablas externas son de solo lectura (columna `VALUE` y pseudocolumnas `METADATA$`) y admiten columnas de partición derivadas de la ruta. |
| 108 | **D** | En Iceberg con external volume, el almacenamiento lo factura el **proveedor de nube**; Snowflake factura el cómputo. |
| 109 | **A** | `REFRESH_MODE = INCREMENTAL` procesa solo los cambios. `FULL` recalcula todo. |
| 110 | **B** | Una vista estándar **no guarda resultados**: se ejecuta en cada consulta. |
| 111 | **C** | La **UDF segura** oculta el código y se puede compartir. |
| 112 | **B** | Los notebooks se pueden programar, por ejemplo con un task que ejecute `EXECUTE NOTEBOOK`. |
| 113 | **D** | Las consultas de la app usan el warehouse configurado para la app. |
| 114 | **A** | Las **UDF vectorizadas** procesan por lotes con pandas y reducen la sobrecarga por fila. |
| 115 | **B** | Snowpark admite **Python, Java y Scala**. |
| 116 | **A, C** | `AI_TRANSLATE` traduce y `AI_COMPLETE` genera texto a partir de un prompt. |
| 117 | **C** | Cortex Analyst se integra mediante una **API REST** que devuelve el SQL generado. |
| 118 | **D** | La función de ML `FORECAST` permite pronosticar desde SQL, sin código de ML. |
| 119 | **A** | Se registra con `Registry.log_model` (nombre, versión y métricas) y queda como un objeto de modelo. |
| 120 | **B** | **Feature Store** centraliza y reutiliza las definiciones de features. |

**Distribución de respuestas (selección única):** A ×7 · B ×7 · C ×7 · D ×9