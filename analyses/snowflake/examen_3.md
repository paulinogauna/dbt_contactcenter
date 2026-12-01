# Simulacro SnowPro Core (COF-C03) – Parte 1 (Preguntas 1–50)

> **Instrucciones:** Salvo que se indique "Seleccione DOS/TRES", elija UNA respuesta.
> Tiempo sugerido: 57 minutos (equivalente proporcional a 115 min / 100 preguntas).
> Distribución: Dominio 1 (16) · Dominio 2 (10) · Dominio 3 (9) · Dominio 4 (10) · Dominio 5 (5)

---

## Dominio 1 – Funciones y arquitectura de Snowflake AI Data Cloud

**1.** Un arquitecto de datos explica a su equipo que, cuando un usuario envía una consulta, antes de que cualquier almacén virtual procese datos, se realizan la autenticación, el análisis sintáctico, la optimización del plan y la determinación de qué microparticiones deben leerse. ¿En qué capa de la arquitectura de Snowflake ocurren estas operaciones?

- A. Capa de almacenamiento, porque allí residen los metadatos de las microparticiones
- B. Capa de cómputo, porque el almacén virtual compila el plan antes de ejecutarlo
- C. Capa de servicios en la nube
- D. Capa de cómputo, pero solo si el almacén virtual está en ejecución
- E. Una combinación de las capas de almacenamiento y cómputo, sin intervención de otra capa

**2.** Una entidad financiera regulada necesita: conectividad privada con su VPC de AWS, claves de cifrado administradas por el cliente combinadas con las claves de Snowflake, y soporte para datos sujetos a PHI/HIPAA. ¿Cuál es la edición MÍNIMA de Snowflake que cumple todos los requisitos?

- A. Standard
- B. Enterprise
- C. Enterprise con el complemento Tri-Secret Secure
- D. Virtual Private Snowflake (VPS)
- E. Business Critical

**3.** Un equipo de FinOps observa en `METERING_DAILY_HISTORY` que el consumo diario de la capa de servicios en la nube fue de 8 créditos, mientras que el consumo de los almacenes virtuales fue de 100 créditos. ¿Cuántos créditos de servicios en la nube se facturarán ese día?

- A. 0 créditos, porque el consumo no supera el 10% del consumo diario de los almacenes virtuales
- B. 8 créditos, porque los servicios en la nube siempre se facturan en su totalidad
- C. 0,8 créditos, porque solo se factura el 10% del consumo de servicios en la nube
- D. 2 créditos, correspondientes al excedente sobre un umbral fijo de 6 créditos
- E. 8 créditos, pero se descuentan del consumo de almacenamiento del mes

**4.** Un equipo de ingeniería quiere automatizar, desde su pipeline de CI/CD, el despliegue de aplicaciones Streamlit, procedimientos de Snowpark y paquetes de Native Apps utilizando archivos de definición de proyecto versionados en Git. ¿Qué herramienta está diseñada específicamente para este propósito?

- A. Hojas de trabajo de Snowsight con historial de versiones
- B. SnowSQL con scripts `!source`
- C. El controlador JDBC ejecutando instrucciones `PUT`
- D. Snowflake CLI (comando `snow`)
- E. La extensión de Snowflake para VS Code exclusivamente

**5.** ¿Cuáles de los siguientes son objetos a nivel de esquema? **(Seleccione TRES)**

- A. Flujo (stream)
- B. Almacén virtual
- C. Canalización (pipe)
- D. Monitor de recursos
- E. Formato de archivo

**6.** Un desarrollador crea, dentro de su sesión, una tabla temporal llamada `VENTAS` en el esquema `PUBLIC`, donde ya existe una tabla permanente llamada `VENTAS`. Luego ejecuta `SELECT COUNT(*) FROM PUBLIC.VENTAS;`. ¿Qué ocurre?

- A. Se produce un error porque no pueden coexistir dos objetos con el mismo nombre
- B. La consulta lee la tabla temporal, que tiene prioridad sobre la permanente dentro de esa sesión
- C. La consulta lee la tabla permanente porque las tablas temporales requieren el prefijo `TEMP.`
- D. La consulta devuelve la unión de ambas tablas
- E. La tabla permanente se convierte automáticamente en transitoria

**7.** Un almacén multiclúster está configurado con `MIN_CLUSTER_COUNT = 1`, `MAX_CLUSTER_COUNT = 6` y `SCALING_POLICY = 'ECONOMY'`. Durante un pico se acumulan consultas en cola. ¿Cuándo iniciará Snowflake un clúster adicional?

- A. Inmediatamente, en cuanto haya al menos una consulta en cola
- B. Después de 20 segundos de cola, sin importar la carga estimada
- C. Solo cuando todos los clústeres alcancen el 100% de uso de CPU
- D. Solo si el sistema estima que hay suficiente carga para mantener ocupado el nuevo clúster durante al menos 6 minutos
- E. Nunca, porque la política económica no inicia clústeres adicionales automáticamente

**8.** Un administrador ejecuta `ALTER WAREHOUSE WH_ETL SET WAREHOUSE_SIZE = 'XLARGE';` mientras el almacén (tamaño MEDIUM) ejecuta tres consultas largas. ¿Cuál es el comportamiento esperado?

- A. Las consultas en ejecución terminan con los recursos actuales; las nuevas consultas usan el tamaño nuevo
- B. Las consultas en ejecución se cancelan y se reinician automáticamente en XLARGE
- C. El cambio queda pendiente hasta que el almacén se suspenda
- D. Las consultas en ejecución se aceleran inmediatamente con los nuevos nodos
- E. El comando falla porque no se puede cambiar el tamaño de un almacén con consultas activas

**9.** Un científico de datos entrena un modelo con Snowpark ML en un procedimiento almacenado y recibe errores de memoria insuficiente en un almacén estándar 2XLARGE. ¿Cuál es la solución MÁS adecuada?

- A. Convertir el almacén en multiclúster con política estándar
- B. Habilitar el servicio de aceleración de consultas
- C. Aumentar `STATEMENT_TIMEOUT_IN_SECONDS`
- D. Ejecutar el entrenamiento desde un notebook en un almacén X-SMALL
- E. Usar un almacén optimizado para Snowpark, que ofrece más memoria por nodo

**10.** Todos los lunes a las 9:00, 300 analistas abren tableros simultáneamente y las consultas, individualmente rápidas, quedan en cola. Ninguna consulta muestra desbordamiento a disco. ¿Qué cambio resuelve el problema de forma MÁS eficiente?

- A. Escalar verticalmente el almacén de MEDIUM a 3XLARGE
- B. Habilitar el servicio de optimización de búsqueda en las tablas principales
- C. Configurar el almacén como multiclúster en modo de escalado automático
- D. Agregar claves de agrupación a todas las tablas consultadas
- E. Reducir `AUTO_SUSPEND` a 60 segundos

**11.** ¿Cuáles afirmaciones sobre las microparticiones son correctas? **(Seleccione DOS)**

- A. Son inmutables; las operaciones DML generan nuevas microparticiones
- B. Cada una contiene entre 50 y 500 MB de datos sin comprimir
- C. El usuario define su tamaño con el parámetro `PARTITION_SIZE`
- D. Cada una contiene exactamente 16 MB comprimidos
- E. Solo se crean si la tabla tiene una clave de agrupación definida

**12.** Un equipo crea una tabla de staging con `CREATE TRANSIENT TABLE` y configura `DATA_RETENTION_TIME_IN_DAYS = 1`. ¿Qué afirmación es correcta?

- A. La tabla tiene 1 día de Time Travel y 7 días de Fail-safe
- B. La tabla tiene como máximo 1 día de Time Travel y no tiene Fail-safe
- C. La tabla puede configurarse hasta con 90 días de Time Travel en Enterprise
- D. La tabla desaparece al cerrar la sesión
- E. La tabla no admite Time Travel en ningún caso

**13.** Un proveedor quiere compartir con otra cuenta datos filtrados por región, sin que el consumidor pueda ver la lógica de filtrado. ¿Qué tipo de objeto debe usar?

- A. Vista estándar, porque las vistas nunca exponen su definición
- B. Vista materializada estándar
- C. Tabla externa con política de acceso a filas
- D. Vista segura
- E. Tabla dinámica con `TARGET_LAG = DOWNSTREAM`

**14.** Un analista intenta crear una vista materializada que une `PEDIDOS` con `CLIENTES` y agrega ventas por cliente. El comando falla. ¿Cuál es la causa MÁS probable?

- A. Las vistas materializadas requieren la edición Business Critical
- B. Las vistas materializadas no pueden usar funciones de agregación
- C. Las vistas materializadas solo pueden consultar una única tabla; no admiten joins
- D. Las vistas materializadas deben definirse como seguras
- E. Las vistas materializadas solo pueden crearse sobre tablas externas

**15.** Un equipo de marketing necesita obtener, para cada reseña de producto, una puntuación numérica que indique si el texto es positivo o negativo, usando SQL y sin entrenar modelos. ¿Qué función de Cortex es la MÁS adecuada?

- A. `SNOWFLAKE.CORTEX.SENTIMENT`
- B. `SNOWFLAKE.CORTEX.TRANSLATE`
- C. `SNOWFLAKE.CORTEX.EMBED_TEXT_768`
- D. `SNOWFLAKE.CORTEX.SUMMARIZE`
- E. `SNOWFLAKE.CORTEX.EXTRACT_ANSWER`

**16.** Un desarrollador escribe en Snowpark Python: `df = session.table("VENTAS").filter(col("PAIS") == "AR").select("MONTO")`. ¿En qué momento se ejecuta la consulta en Snowflake?

- A. Al crear el objeto `df`, porque Snowpark descarga la tabla al cliente
- B. En cada transformación encadenada (`filter`, `select`)
- C. Al importar la sesión
- D. Nunca; Snowpark procesa los datos localmente en el cliente
- E. Solo cuando se invoca una acción como `collect()`, `show()` o `save_as_table()`

---

## Dominio 2 – Administración de cuentas y gobernanza de datos

**17.** En un esquema creado con `WITH MANAGED ACCESS`, el rol `ANALISTA_RW` es propietario de una tabla e intenta otorgar `SELECT` sobre ella al rol `REPORTES`. La operación falla. ¿Por qué?

- A. En un esquema de acceso administrado, los propietarios de los objetos no pueden otorgar privilegios; solo el propietario del esquema o un rol con `MANAGE GRANTS`
- B. En los esquemas de acceso administrado solo ACCOUNTADMIN puede otorgar privilegios
- C. El rol `REPORTES` debe ser secundario
- D. Las tablas de esquemas administrados no admiten el privilegio `SELECT`
- E. Primero debe transferirse la propiedad al rol PUBLIC

**18.** ¿Cuáles afirmaciones sobre el rol SECURITYADMIN son correctas? **(Seleccione DOS)**

- A. Tiene el privilegio global `MANAGE GRANTS`
- B. Es el rol recomendado para crear bases de datos y almacenes virtuales
- C. Es el rol de nivel más alto en la jerarquía definida por el sistema
- D. Hereda los privilegios del rol USERADMIN
- E. Es propietario de todos los objetos creados por SYSADMIN

**19.** Un usuario tiene como rol primario `ROL_A` y ejecuta `USE SECONDARY ROLES ALL;`. `ROL_B`, uno de sus roles secundarios, tiene `CREATE TABLE` en el esquema `S1`, pero `ROL_A` no. El usuario intenta crear una tabla en `S1`. ¿Qué ocurre?

- A. La tabla se crea y su propietario es `ROL_B`
- B. La tabla se crea y su propietario es `ROL_A`
- C. Falla, porque la autorización para crear objetos se evalúa solo con el rol primario
- D. La tabla se crea sin propietario
- E. Falla, porque los roles secundarios solo se aplican a privilegios de almacenes virtuales

**20.** Existe una política de red a nivel de cuenta que permite el rango `10.0.0.0/16`. Al usuario `ETL_SVC` se le asigna una política de red propia que permite solo `200.1.1.10`. ¿Desde dónde puede conectarse `ETL_SVC`?

- A. Desde ambos rangos, porque las políticas se combinan
- B. Desde ninguno, porque las políticas entran en conflicto
- C. Solo desde `10.0.0.0/16`, porque la política de cuenta prevalece
- D. Desde cualquier IP, porque las políticas de usuario anulan todas las restricciones
- E. Solo desde `200.1.1.10`, porque la política a nivel de usuario prevalece sobre la de cuenta

**21.** Una tabla tiene una política de acceso a filas y una de sus columnas tiene una política de enmascaramiento. ¿En qué orden se aplican al ejecutar una consulta?

- A. Primero la política de acceso a filas y luego la de enmascaramiento
- B. Primero la de enmascaramiento y luego la de acceso a filas
- C. Se aplican en paralelo y Snowflake elige la más restrictiva
- D. No pueden coexistir en la misma tabla
- E. El orden depende del rol que creó cada política

**22.** Un equipo de gobernanza quiere que toda columna etiquetada con `PII = 'EMAIL'` quede enmascarada automáticamente, incluidas las columnas que se creen en el futuro. ¿Qué enfoque cumple este requisito con el MENOR esfuerzo operativo?

- A. Crear una tarea que aplique políticas de enmascaramiento cada hora
- B. Crear vistas seguras sobre cada tabla
- C. Usar una política de acceso a filas basada en `CURRENT_ROLE()`
- D. Asignar la política de enmascaramiento a la etiqueta (enmascaramiento basado en etiquetas)
- E. Usar la clasificación de datos con `SYSTEM$CLASSIFY` en cada carga

**23.** ¿Qué afirmación sobre el cifrado en Snowflake es correcta?

- A. Los datos solo se cifran si se habilita Tri-Secret Secure
- B. Todos los datos se cifran con AES-256 mediante un modelo jerárquico de claves; las claves se rotan automáticamente y el recifrado periódico requiere Enterprise o superior
- C. El recifrado anual está habilitado por defecto en Standard
- D. Los datos de las etapas internas no se cifran
- E. El cliente debe rotar las claves manualmente cada 30 días

**24.** Un administrador crea un monitor de recursos con una cuota de 500 créditos y lo asigna a nivel de cuenta. ¿Qué consumo NO controlará este monitor?

- A. El consumo de los almacenes virtuales creados después de crear el monitor
- B. El consumo de los almacenes multiclúster
- C. El consumo de funciones sin servidor, como Snowpipe o la agrupación automática
- D. El consumo de los almacenes optimizados para Snowpark
- E. El consumo de los almacenes que también tienen su propio monitor

**25.** ¿Cuáles son diferencias reales entre `SNOWFLAKE.ACCOUNT_USAGE` e `INFORMATION_SCHEMA`? **(Seleccione DOS)**

- A. INFORMATION_SCHEMA conserva un año de historial
- B. ACCOUNT_USAGE incluye objetos eliminados; INFORMATION_SCHEMA no
- C. ACCOUNT_USAGE no tiene latencia
- D. INFORMATION_SCHEMA requiere ACCOUNTADMIN para consultarse
- E. ACCOUNT_USAGE tiene latencia (de 45 minutos a 3 horas, según la vista) y conserva hasta un año de historial

**26.** Un monitor de recursos tiene la acción `SUSPEND` al 90%. Al alcanzar ese umbral hay consultas en ejecución. ¿Qué ocurre?

- A. Las consultas se cancelan inmediatamente
- B. Solo se envía una notificación
- C. El almacén se redimensiona a X-SMALL
- D. Las consultas en ejecución terminan y luego el almacén se suspende; las nuevas no se aceptan
- E. El almacén se suspende al 100% y no al 90%

---

## Dominio 3 – Carga, descarga y conectividad de datos

**27.** Un ingeniero ejecuta `COPY INTO` con los mismos archivos que se cargaron correctamente hace 10 días. No se carga ninguna fila. Necesita recargarlos sin importar duplicados. ¿Qué opción usa?

- A. `FORCE = TRUE`
- B. `LOAD_UNCERTAIN_FILES = TRUE`
- C. `PURGE = TRUE`
- D. `ON_ERROR = CONTINUE`
- E. `VALIDATION_MODE = RETURN_ALL_ERRORS`

**28.** Un desarrollador sube archivos a la etapa de la tabla (`@%CLIENTES`) e intenta cargarlos con un `COPY INTO` que reordena columnas mediante un `SELECT`. ¿Cuál es la limitación relevante?

- A. Las etapas de tabla no admiten archivos comprimidos
- B. Las etapas de tabla solo admiten archivos JSON
- C. Las etapas de tabla pueden consultarse solo con `LIST`
- D. Las etapas de tabla requieren una integración de almacenamiento
- E. Las etapas de tabla no admiten transformaciones durante la carga

**29.** Un ingeniero quiere detectar errores en archivos sin cargar datos y ejecuta `COPY INTO ... VALIDATION_MODE = RETURN_ERRORS` con una transformación `SELECT $1, $2::DATE`. ¿Qué ocurre?

- A. Valida y carga las filas correctas
- B. Devuelve solo las primeras 10 filas
- C. Falla, porque `VALIDATION_MODE` no admite instrucciones COPY con transformaciones
- D. Carga todo ignorando los errores
- E. Valida solo los archivos ya cargados

**30.** Un equipo descarga una tabla grande a una etapa externa con `COPY INTO @etapa`. ¿Cuáles afirmaciones son correctas? **(Seleccione DOS)**

- A. Por defecto se genera siempre un único archivo
- B. `SINGLE = TRUE` genera un único archivo de salida
- C. La descarga solo admite formato CSV
- D. `MAX_FILE_SIZE` controla el tamaño máximo de cada archivo (por defecto, unos 16 MB)
- E. La descarga requiere Snowpipe

**31.** Una empresa recibe archivos en S3 de forma continua y quiere cargarlos en minutos sin administrar almacenes virtuales. ¿Qué solución es la MÁS adecuada?

- A. Snowpipe con ingesta automática mediante notificaciones de eventos de S3
- B. Una tarea que ejecute `COPY INTO` cada minuto en un almacén MEDIUM
- C. Snowpipe Streaming, que lee los archivos de S3
- D. Una tabla externa con actualización manual
- E. Un flujo sobre la etapa externa

**32.** Un flujo sobre una tabla con `DATA_RETENTION_TIME_IN_DAYS = 1` no se consume durante 10 días y no queda obsoleto. ¿Por qué?

- A. Los flujos nunca quedan obsoletos
- B. Los flujos de solo anexar no tienen desplazamiento
- C. Fail-safe mantiene el desplazamiento del flujo
- D. Snowflake extiende la retención de la tabla, hasta `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 días por defecto), para evitar que el flujo quede obsoleto
- E. El flujo se recrea automáticamente cada día

**33.** En un gráfico de tareas (DAG), un ingeniero modifica una tarea secundaria y el DAG deja de ejecutarla. ¿Qué afirmación es correcta?

- A. Cada tarea secundaria necesita su propio `SCHEDULE`
- B. Solo la tarea raíz tiene programación; para modificar el DAG debe suspenderse la tarea raíz, y las tareas secundarias deben reanudarse (por ejemplo, con `SYSTEM$TASK_DEPENDENTS_ENABLE`)
- C. Las tareas secundarias se reanudan solas al modificarse
- D. Un DAG solo admite tareas sin servidor
- E. Las tareas secundarias solo pueden tener un predecesor

**34.** Un pipeline tiene tres tablas dinámicas encadenadas: `DT_BRONCE` → `DT_PLATA` → `DT_ORO`. Solo `DT_ORO` necesita frescura de 10 minutos. ¿Cómo debe configurarse `TARGET_LAG` en las intermedias?

- A. 10 minutos en todas
- B. 1 minuto en las intermedias
- C. Sin `TARGET_LAG`; las intermedias usan tareas
- D. 1 día en las intermedias
- E. `DOWNSTREAM` en las intermedias, para que se actualicen según lo requieran las tablas dependientes

**35.** Un administrador quiere crear etapas externas en S3 sin almacenar claves de acceso en la definición de la etapa. ¿Qué objeto debe usar?

- A. Integración de API
- B. Integración de acceso externo
- C. Integración de almacenamiento
- D. Política de red
- E. Secreto con usuario y contraseña

---

## Dominio 4 – Rendimiento, consultas y transformación

**36.** El perfil de una consulta muestra "Bytes spilled to remote storage: 120 GB". ¿Cuál es la acción MÁS efectiva?

- A. Aumentar el tamaño del almacén virtual
- B. Convertir el almacén en multiclúster
- C. Habilitar la caché de resultados
- D. Reducir `AUTO_SUSPEND`
- E. Crear una vista segura

**37.** En el perfil de consulta, un operador Join recibe 1 millón de filas por cada entrada y produce 800 millones. ¿Cuál es el diagnóstico MÁS probable?

- A. Poda ineficiente
- B. Desbordamiento a disco local
- C. Caché de almacén fría
- D. Join explosivo por una condición de join incompleta o claves duplicadas
- E. Exceso de concurrencia

**38.** Una aplicación consulta una tabla de 5 mil millones de filas con `WHERE ID_CLIENTE = 'X123'` (alta cardinalidad) y necesita latencia de segundos. ¿Qué característica es la MÁS adecuada?

- A. Servicio de aceleración de consultas
- B. Servicio de optimización de búsqueda
- C. Clave de agrupación sobre `ID_CLIENTE`
- D. Almacén multiclúster
- E. Caché de resultados

**39.** ¿Cuáles afirmaciones sobre el servicio de aceleración de consultas (QAS) son correctas? **(Seleccione DOS)**

- A. Acelera cualquier consulta, incluidas las búsquedas puntuales
- B. Reemplaza el almacén virtual
- C. Descarga partes del procesamiento de consultas elegibles a recursos de cómputo sin servidor
- D. Está disponible en la edición Standard sin costo
- E. `QUERY_ACCELERATION_MAX_SCALE_FACTOR` limita cuánto cómputo adicional puede usarse

**40.** Una tabla de eventos de 20 TB se filtra casi siempre por día, pero la columna disponible es `EVENT_TS` (TIMESTAMP con precisión de milisegundos). ¿Qué clave de agrupación es la MÁS adecuada?

- A. `CLUSTER BY (EVENT_ID)`
- B. `CLUSTER BY (EVENT_TS)`
- C. `CLUSTER BY (EVENT_TS, EVENT_ID)`
- D. Ninguna; la agrupación solo funciona en columnas VARCHAR
- E. `CLUSTER BY (TO_DATE(EVENT_TS))`

**41.** Un usuario ejecuta la misma consulta dos veces con 5 minutos de diferencia, sin cambios en los datos, pero la segunda no usa la caché de resultados. ¿Cuál es la causa MÁS probable?

- A. La caché de resultados solo dura 1 minuto
- B. El almacén estaba suspendido
- C. La caché de resultados solo funciona en la edición Enterprise
- D. La consulta incluye una función no determinista como `CURRENT_TIMESTAMP()`
- E. Los resultados en caché se borran al cambiar de hoja de trabajo

**42.** ¿Qué consulta puede resolverse solo con la caché de metadatos, sin un almacén virtual en ejecución?

- A. `SELECT COUNT(*), MIN(FECHA), MAX(FECHA) FROM VENTAS;`
- B. `SELECT AVG(MONTO) FROM VENTAS;`
- C. `SELECT * FROM VENTAS LIMIT 10;`
- D. `SELECT DISTINCT CLIENTE FROM VENTAS;`
- E. `SELECT MONTO FROM VENTAS WHERE ID = 5;`

**43.** Un equipo configura `AUTO_SUSPEND = 60` para ahorrar créditos, pero sus tableros se vuelven más lentos en la primera consulta de cada ráfaga. ¿Por qué?

- A. La caché de resultados se pierde al suspender el almacén
- B. Al suspenderse el almacén se pierde su caché local (SSD), y los datos deben releerse del almacenamiento remoto
- C. La caché de metadatos se borra
- D. El optimizador recompila todas las vistas
- E. Las microparticiones se reorganizan

**44.** Un JSON tiene registros donde `items` es un arreglo vacío. Al usar `LATERAL FLATTEN(input => v:items)`, esos registros desaparecen del resultado. ¿Cómo se conservan?

- A. Usar `RECURSIVE => TRUE`
- B. Usar `MODE => 'OBJECT'`
- C. Usar `OUTER => TRUE`
- D. Convertir `v` a VARCHAR
- E. Usar `PATH => 'items'`

**45.** Un analista necesita obtener, para cada cliente, solo su compra más reciente, sin usar subconsultas. ¿Qué cláusula de Snowflake permite filtrar directamente sobre el resultado de una función de ventana?

- A. `HAVING`
- B. `WHERE`
- C. `GROUP BY ALL`
- D. `PIVOT`
- E. `QUALIFY`

---

## Dominio 5 – Colaboración de datos

**46.** Un ingeniero clona una tabla con `CREATE TABLE T2 CLONE T1;` y luego ejecuta sobre `T2` un `COPY INTO` con archivos que ya se habían cargado en `T1`. ¿Qué ocurre?

- A. Los archivos se cargan en `T2`, porque el clon no hereda los metadatos de carga de la tabla de origen
- B. No se carga nada, porque el clon hereda los metadatos de carga
- C. Falla, porque los clones son de solo lectura
- D. Los datos se cargan también en `T1`
- E. Se requiere `FORCE = TRUE`

**47.** Una tabla permanente con 1 día de Time Travel se eliminó hace 4 días. ¿Cómo se recupera?

- A. Con `UNDROP TABLE`
- B. Con `CREATE TABLE ... CLONE ... AT (OFFSET => -345600)`
- C. No es posible recuperarla
- D. Solicitándolo al soporte de Snowflake, ya que los datos están en Fail-safe (7 días)
- E. Desde la papelera de Snowsight

**48.** ¿Cuáles afirmaciones sobre las cuentas de lector son correctas? **(Seleccione DOS)**

- A. El consumidor paga el cómputo
- B. Permiten compartir datos con consumidores que no tienen cuenta de Snowflake
- C. El proveedor paga el cómputo que consume la cuenta de lector
- D. Pueden cargar datos propios y crear tablas libremente
- E. Pueden volver a compartir los datos con otras cuentas

**49.** Un proveedor en AWS us-east-1 quiere compartir datos con un consumidor en Azure West Europe usando un recurso compartido directo. ¿Qué afirmación es correcta?

- A. Los recursos compartidos directos funcionan entre cualquier región y nube
- B. El consumidor debe crear una cuenta de lector en us-east-1
- C. Solo se pueden compartir tablas externas entre nubes
- D. Hay que exportar los datos con `COPY INTO`
- E. Los recursos compartidos directos solo funcionan dentro de la misma región; entre regiones o nubes se requiere replicación o un listado con cumplimiento automático entre nubes

**50.** Un proveedor quiere ofrecer un conjunto de datos solo a tres socios específicos, en distintas regiones, sin publicarlo en el Marketplace. ¿Qué opción es la MÁS adecuada?

- A. Un listado privado dirigido a esas cuentas, con cumplimiento automático entre nubes
- B. Un listado público gratuito
- C. Un recurso compartido directo a cada socio
- D. Una cuenta de lector por socio en la región del proveedor
- E. Una sala limpia de datos obligatoriamente

---
---

# Respuestas y explicaciones – Parte 1

| # | Resp. | Obj. | Explicación |
|---|---|---|---|
| 1 | C | 1.1 | La capa de servicios en la nube gestiona la autenticación, el análisis sintáctico, la optimización, los metadatos y la poda. |
| 2 | E | 1.1 | Business Critical incluye PrivateLink, Tri-Secret Secure y cumplimiento con HIPAA/PHI. VPS supera los requisitos, pero no es la edición mínima. |
| 3 | A | 1.1 | Los servicios en la nube solo se facturan si superan el 10% del consumo diario de los almacenes virtuales. Como 8 < 10, no se factura nada. |
| 4 | D | 1.2 | Snowflake CLI gestiona proyectos de Streamlit, Snowpark y Native Apps con archivos de definición (`snowflake.yml`). |
| 5 | A, C, E | 1.3 | Los flujos, las canalizaciones y los formatos de archivo pertenecen a un esquema. Los almacenes virtuales y los monitores de recursos son objetos de cuenta. |
| 6 | B | 1.3 | Dentro de la sesión, la tabla temporal tiene prioridad sobre la permanente con el mismo nombre. |
| 7 | D | 1.4 | Con la política económica, Snowflake solo inicia un clúster si estima carga suficiente para mantenerlo ocupado al menos 6 minutos. |
| 8 | A | 1.4 | Las consultas en ejecución no se ven afectadas; el nuevo tamaño se aplica a las consultas nuevas o en cola. |
| 9 | E | 1.4 | Los almacenes optimizados para Snowpark ofrecen mucha más memoria por nodo, pensada para cargas de ML. |
| 10 | C | 1.4 | Las colas causadas por concurrencia se resuelven escalando horizontalmente con un almacén multiclúster; escalar verticalmente no ataca la concurrencia. |
| 11 | A, B | 1.5 | Las microparticiones son inmutables y contienen entre 50 y 500 MB sin comprimir. Snowflake las crea automáticamente, sin intervención del usuario. |
| 12 | B | 1.5 | Las tablas transitorias admiten 0 o 1 día de Time Travel y no tienen Fail-safe. |
| 13 | D | 1.5 | La vista segura oculta su definición a quien no es propietario y es el tipo de vista recomendado para compartir datos. |
| 14 | C | 1.5 | Las vistas materializadas consultan una sola tabla y no admiten joins. |
| 15 | A | 1.6 | `SENTIMENT` devuelve una puntuación entre -1 y 1. |
| 16 | E | 1.6 | Snowpark usa evaluación diferida: la consulta solo se ejecuta al invocar una acción. |
| 17 | A | 2.1 | En un esquema de acceso administrado, las concesiones las controla el propietario del esquema o un rol con `MANAGE GRANTS`. |
| 18 | A, D | 2.1 | SECURITYADMIN tiene `MANAGE GRANTS` y hereda USERADMIN. El rol de nivel más alto es ACCOUNTADMIN. |
| 19 | C | 2.1 | La autorización para `CREATE` se evalúa solo con el rol primario. |
| 20 | E | 2.1 | La política de red a nivel de usuario prevalece sobre la de cuenta. |
| 21 | A | 2.2 | Snowflake evalúa primero la política de acceso a filas y luego el enmascaramiento. |
| 22 | D | 2.2 | Con el enmascaramiento basado en etiquetas, toda columna con la etiqueta queda protegida automáticamente. |
| 23 | B | 2.2 | Todo se cifra con AES-256 en un modelo jerárquico con rotación automática; el recifrado periódico requiere Enterprise o superior. |
| 24 | C | 2.3 | Los monitores de recursos controlan los almacenes virtuales, no las funciones sin servidor. |
| 25 | B, E | 2.3 | ACCOUNT_USAGE incluye objetos eliminados, tiene latencia y conserva un año de historial. INFORMATION_SCHEMA no tiene latencia, pero su retención es menor. |
| 26 | D | 2.3 | `SUSPEND` deja terminar las consultas en ejecución; `SUSPEND_IMMEDIATE` las cancela. |
| 27 | A | 3.1 | Los metadatos de carga se conservan 64 días; `FORCE = TRUE` recarga los archivos aunque genere duplicados. |
| 28 | E | 3.1 | Las etapas de tabla no admiten transformaciones durante la carga. |
| 29 | C | 3.1 | `VALIDATION_MODE` no es compatible con COPY que incluya transformaciones. |
| 30 | B, D | 3.1 | Por defecto se generan varios archivos en paralelo; `SINGLE` genera uno solo y `MAX_FILE_SIZE` tiene un valor por defecto de 16 MB. |
| 31 | A | 3.2 | Snowpipe con ingesta automática usa cómputo sin servidor y se activa con notificaciones de eventos. |
| 32 | D | 3.2 | Snowflake extiende la retención hasta `MAX_DATA_EXTENSION_TIME_IN_DAYS` (14 días por defecto) para evitar que el flujo quede obsoleto. |
| 33 | B | 3.2 | Solo la tarea raíz tiene programación; hay que suspenderla para modificar el DAG y reanudar las tareas secundarias. |
| 34 | E | 3.2 | Con `DOWNSTREAM`, las tablas intermedias se actualizan solo cuando las dependientes lo necesitan. |
| 35 | C | 3.3 | La integración de almacenamiento delega la autenticación a una entidad IAM, sin guardar credenciales en la etapa. |
| 36 | A | 4.1 | El desbordamiento al almacenamiento remoto indica falta de memoria, que se resuelve escalando verticalmente. |
| 37 | D | 4.1 | Que las filas de salida superen ampliamente a las de entrada es la señal típica de un join explosivo. |
| 38 | B | 4.2 | La optimización de búsqueda está pensada para búsquedas puntuales selectivas. |
| 39 | C, E | 4.2 | QAS descarga partes del escaneo de consultas elegibles a cómputo sin servidor, limitado por el factor de escala. Requiere Enterprise. |
| 40 | E | 4.2 | Una expresión de menor cardinalidad que coincida con el filtro diario mejora la poda. |
| 41 | D | 4.3 | Las funciones no deterministas impiden reutilizar la caché de resultados, que de otro modo dura 24 horas. |
| 42 | A | 4.3 | `COUNT`, `MIN` y `MAX` se resuelven con los metadatos de las microparticiones. |
| 43 | B | 4.3 | La caché del almacén vive en el SSD local y se pierde al suspenderlo. |
| 44 | C | 4.4 | `OUTER => TRUE` genera una fila aunque el arreglo esté vacío. |
| 45 | E | 4.4 | `QUALIFY` filtra sobre el resultado de las funciones de ventana. |
| 46 | A | 5.1 | El clon no hereda el historial de carga, así que los archivos pueden volver a cargarse. |
| 47 | D | 5.1 | Pasado el Time Travel, los datos quedan 7 días en Fail-safe y solo el soporte de Snowflake puede recuperarlos. |
| 48 | B, C | 5.2 | Las cuentas de lector son para consumidores sin cuenta de Snowflake; el proveedor paga su cómputo y no pueden cargar datos ni volver a compartirlos. |
| 49 | E | 5.2 | Para compartir entre regiones o nubes se necesita replicación o un listado con cumplimiento automático entre nubes. |
| 50 | A | 5.3 | Un listado privado con cumplimiento automático entre nubes llega a cuentas específicas en distintas regiones. |

### Puntaje
- Aprobado de referencia: **38/50 (75%)**
- Las preguntas de selección múltiple solo cuentan si elegiste todas las opciones correctas y ninguna incorrecta.

# Simulacro SnowPro Core (COF-C03) – Parte 2 (Preguntas 51–100) · Nivel avanzado

> **Instrucciones:** Salvo que se indique "Seleccione DOS/TRES", elija UNA respuesta.
> Tiempo sugerido: 57 minutos.
> Distribución: Dominio 1 (15) · Dominio 2 (10) · Dominio 3 (9) · Dominio 4 (11) · Dominio 5 (5)

---

## Dominio 1 – Funciones y arquitectura de Snowflake AI Data Cloud

**51.** Un administrador suspende todos los almacenes virtuales de la cuenta para una ventana de mantenimiento. Los usuarios siguen trabajando. ¿Qué operaciones podrán completarse sin reanudar ningún almacén? **(Seleccione DOS)**

- A. `SHOW TABLES IN SCHEMA VENTAS.PUBLIC;`
- B. `INSERT INTO VENTAS.PUBLIC.T1 VALUES (1);`
- C. `COPY INTO VENTAS.PUBLIC.T1 FROM @etapa;`
- D. `CREATE TABLE VENTAS.PUBLIC.T2 (ID INT);`
- E. `SELECT MONTO FROM VENTAS.PUBLIC.T1 WHERE ID = 10;`

**52.** Una empresa tiene una tabla permanente de 10 TB comprimidos con 30 días de Time Travel. Todos los días se actualiza alrededor del 5% de las filas. Al revisar la factura, el costo de almacenamiento es mucho mayor que 10 TB. ¿Cuál es la explicación correcta?

- A. Snowflake factura el almacenamiento sin comprimir
- B. El almacenamiento se factura según el promedio diario de bytes comprimidos, incluidos los datos retenidos por Time Travel y Fail-safe de las microparticiones reemplazadas
- C. Las tablas permanentes duplican el almacenamiento por la replicación entre zonas de disponibilidad, y eso se factura
- D. La caché de resultados consume almacenamiento facturable
- E. Los metadatos de la capa de servicios en la nube se facturan como almacenamiento

**53.** Un analista abre dos hojas de trabajo en Snowsight. En la primera ejecuta `USE ROLE ANALISTA; USE WAREHOUSE WH_BI;`. En la segunda no ejecuta nada y lanza una consulta. ¿Qué contexto usa la segunda hoja de trabajo?

- A. El rol ANALISTA y el almacén WH_BI, porque el contexto se comparte entre todas las hojas de trabajo
- B. Siempre el rol ACCOUNTADMIN
- C. Su propio contexto, independiente de la primera hoja de trabajo (por defecto, el rol y el almacén predeterminados del usuario o los que se configuraron en esa hoja)
- D. Ninguno; las consultas fallan hasta que se ejecute `USE ROLE`
- E. El último contexto que se usó en SnowSQL

**54.** ¿Cuáles de los siguientes son objetos a nivel de cuenta (no contenidos en un esquema)? **(Seleccione TRES)**

- A. Rol
- B. Vista
- C. Integración de almacenamiento
- D. Secuencia
- E. Base de datos

**55.** Un desarrollador define la variable de sesión `SET region = 'LATAM';` y luego llama a un procedimiento almacenado creado con `EXECUTE AS OWNER` que referencia `$region`. El procedimiento falla. ¿Por qué?

- A. Las variables de sesión solo admiten valores numéricos
- B. El procedimiento debe declararse con `LANGUAGE SQL` para leer variables
- C. Las variables de sesión expiran tras 60 segundos
- D. Los procedimientos con derechos del propietario no pueden acceder a las variables de sesión del llamador; los procedimientos con derechos del llamador sí pueden
- E. Las variables de sesión deben declararse con `ALTER SESSION`

**56.** Un almacén X-SMALL con `AUTO_SUSPEND = 60` se reanuda para una consulta que dura 20 segundos y no recibe más trabajo. ¿Cuánto tiempo de cómputo se factura, aproximadamente?

- A. 20 segundos, porque la facturación es por segundo sin mínimos
- B. 1 hora completa
- C. 5 minutos, que es el mínimo por reanudación
- D. 20 segundos más el tiempo de la capa de servicios en la nube
- E. Unos 80 segundos: el mínimo de 60 segundos cubre la consulta, y después la facturación por segundo continúa hasta que se cumple el `AUTO_SUSPEND` de 60 segundos

**57.** Un almacén multiclúster está configurado con `MIN_CLUSTER_COUNT = 4` y `MAX_CLUSTER_COUNT = 4`. ¿Qué afirmación es correcta?

- A. Funciona en modo maximizado: al iniciarse el almacén se ejecutan los 4 clústeres
- B. Funciona en modo de escalado automático con política económica
- C. La configuración no es válida; MIN debe ser menor que MAX
- D. Inicia con 1 clúster y escala hasta 4 según la carga
- E. Solo es válida si `SCALING_POLICY = 'STANDARD'`

**58.** Un almacén LARGE ejecuta pocas consultas muy pesadas en paralelo, y cada una compite por recursos con las demás. El administrador quiere que cada consulta reciba más recursos sin cambiar el tamaño del almacén. ¿Qué parámetro debe ajustar?

- A. Aumentar `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS`
- B. Aumentar `MAX_CLUSTER_COUNT`
- C. Reducir `MAX_CONCURRENCY_LEVEL` (por defecto, 8)
- D. Reducir `AUTO_SUSPEND`
- E. Aumentar `QUERY_ACCELERATION_MAX_SCALE_FACTOR` a 0

**59.** `SYSTEM$CLUSTERING_INFORMATION` devuelve, para una tabla grande, `average_depth = 1.2` y un histograma concentrado en profundidades bajas. ¿Qué indica?

- A. La tabla está mal agrupada y requiere reagrupación urgente
- B. La tabla está bien agrupada para las columnas evaluadas; hay poco solapamiento entre microparticiones
- C. La tabla está vacía
- D. La agrupación automática está suspendida
- E. La clave de agrupación tiene cardinalidad demasiado alta

**60.** Una organización quiere que sus datos queden en su propio bucket, en formato abierto Parquet, legibles por Spark y otros motores, y aun así gestionarlos desde Snowflake con DML completo. ¿Qué opción es la MÁS adecuada?

- A. Tabla externa sobre el bucket
- B. Tabla transitoria con descarga diaria a Parquet
- C. Tabla híbrida
- D. Tabla Iceberg administrada por Snowflake (catálogo de Snowflake) sobre un volumen externo
- E. Tabla dinámica con `REFRESH_MODE = FULL`

**61.** ¿Cuáles afirmaciones sobre las tablas híbridas son correctas? **(Seleccione DOS)**

- A. Están optimizadas exclusivamente para escaneos analíticos masivos
- B. Requieren una clave primaria
- C. No admiten índices secundarios
- D. Almacenan los datos solo en microparticiones columnares
- E. Aplican las restricciones de clave primaria, unicidad y clave foránea

**62.** Un ingeniero ejecuta `CREATE TRANSIENT DATABASE STG;` y luego `CREATE TABLE STG.PUBLIC.T1 (ID INT);` sin la palabra clave TRANSIENT. ¿De qué tipo es `T1`?

- A. Transitoria, porque todas las tablas de una base de datos transitoria son transitorias
- B. Permanente, porque no se especificó TRANSIENT
- C. Temporal
- D. Permanente con Fail-safe de 1 día
- E. El comando falla porque falta TRANSIENT

**63.** Una aplicación de Streamlit en Snowflake consulta una tabla a la que el usuario que la visualiza no tiene acceso, y aun así funciona. ¿Por qué?

- A. Streamlit omite el control de acceso basado en roles (RBAC)
- B. Las aplicaciones usan siempre ACCOUNTADMIN
- C. Las aplicaciones de Streamlit en Snowflake se ejecutan con los derechos del propietario de la aplicación
- D. El visualizador hereda temporalmente el rol SYSADMIN
- E. Streamlit lee los datos desde la caché de resultados del propietario

**64.** Un equipo construye un asistente de preguntas y respuestas (RAG) sobre miles de documentos y necesita búsqueda híbrida (vectorial y por palabras clave) con actualización automática del índice, sin administrar embeddings manualmente. ¿Qué servicio usa?

- A. Cortex Analyst
- B. Servicio de optimización de búsqueda
- C. `SNOWFLAKE.CORTEX.COMPLETE` sobre una tabla
- D. Tabla externa con índice
- E. Cortex Search

**65.** Un científico de datos entrenó un modelo y quiere versionarlo, gobernarlo con RBAC e invocar sus predicciones desde SQL. ¿Qué componente de Snowflake ML usa?

- A. Feature Store
- B. Registro de modelos (Model Registry)
- C. Snowpark Container Services exclusivamente
- D. Cortex Fine-tuning
- E. Una etapa interna con el archivo pickle

---

## Dominio 2 – Administración de cuentas y gobernanza de datos

**66.** Hay que transferir la propiedad de una tabla del rol `DEV` al rol `PROD`, sin que los roles que hoy tienen `SELECT` sobre la tabla pierdan el acceso. ¿Qué comando corresponde?

- A. `GRANT OWNERSHIP ON TABLE T TO ROLE PROD REVOKE CURRENT GRANTS;`
- B. `ALTER TABLE T SET OWNER = PROD;`
- C. `GRANT ALL ON TABLE T TO ROLE PROD;`
- D. `GRANT OWNERSHIP ON TABLE T TO ROLE PROD COPY CURRENT GRANTS;`
- E. `GRANT ROLE DEV TO ROLE PROD;`

**67.** Se definieron concesiones futuras de `SELECT` sobre tablas a nivel de base de datos para el rol `R1`, y a nivel del esquema `S1` para el rol `R2`. Se crea una tabla nueva en `S1`. ¿Qué rol recibe `SELECT` automáticamente?

- A. Solo R2, porque las concesiones futuras a nivel de esquema tienen prioridad sobre las de base de datos
- B. R1 y R2
- C. Solo R1
- D. Ninguno; las concesiones futuras se excluyen mutuamente y generan error
- E. El propietario del esquema exclusivamente

**68.** Un proveedor quiere que el consumidor de un recurso compartido pueda controlar con granularidad qué roles de su propia cuenta ven qué objetos compartidos. ¿Qué debe usar el proveedor?

- A. Roles de cuenta compartidos en el recurso compartido
- B. Políticas de red
- C. Esquemas de acceso administrado
- D. Roles secundarios
- E. Roles de base de datos concedidos al recurso compartido

**69.** Un usuario creado con `TYPE = SERVICE` para un pipeline de ETL tiene las siguientes características. ¿Cuáles son correctas? **(Seleccione DOS)**

- A. Debe usar MFA en cada inicio de sesión
- B. Puede iniciar sesión en Snowsight con contraseña
- C. No puede autenticarse con contraseña
- D. Puede autenticarse con par de claves u OAuth
- E. Requiere SSO obligatorio

**70.** Una política de enmascaramiento usa `CURRENT_ROLE() = 'PII_READER'`. Un usuario cuyo rol primario hereda `PII_READER` sigue viendo los datos enmascarados. ¿Qué cambio lo soluciona?

- A. Usar `CURRENT_USER()`
- B. Usar `IS_ROLE_IN_SESSION('PII_READER')`, que considera la jerarquía de roles y los roles secundarios
- C. Definir la política como `EXEMPT_OTHER_POLICIES = TRUE`
- D. Convertir la política en una política de acceso a filas
- E. Asignarla a una vista segura

**71.** Se aplica una política de proyección a la columna `DNI`. ¿Qué consulta sigue siendo válida para un rol restringido?

- A. `SELECT DNI FROM CLIENTES;`
- B. `SELECT * FROM CLIENTES;`
- C. `SELECT NOMBRE FROM CLIENTES WHERE DNI = '123';`
- D. `CREATE TABLE X AS SELECT DNI FROM CLIENTES;`
- E. `SELECT UPPER(DNI) FROM CLIENTES;`

**72.** Una tabla tiene una política de agregación con un tamaño mínimo de grupo de 50. ¿Qué ocurre si un rol restringido ejecuta `SELECT REGION, COUNT(*) FROM T GROUP BY REGION;` y una región tiene 20 filas?

- A. Esa región se agrupa en una fila combinada (con REGION en NULL) junto con otros grupos que no alcanzan el mínimo, en lugar de mostrarse por separado
- B. La consulta falla por completo
- C. Se devuelven las 20 filas sin agregar
- D. Se devuelve el valor exacto, porque `COUNT(*)` está exento
- E. La región se muestra con COUNT = 50

**73.** El equipo de seguridad quiere evaluar automáticamente la cuenta frente a los benchmarks de CIS y detectar, por ejemplo, usuarios sin MFA. ¿Qué característica es la adecuada?

- A. Historial de acceso
- B. Clasificación de datos
- C. Monitores de recursos
- D. Políticas de red
- E. Trust Center con sus escáneres

**74.** Un analista compara la suma de `CREDITS_USED` en `WAREHOUSE_METERING_HISTORY` con la factura y no coinciden. ¿Qué vista muestra los créditos realmente facturados, con el ajuste de servicios en la nube?

- A. `QUERY_HISTORY`
- B. `WAREHOUSE_LOAD_HISTORY`
- C. `INFORMATION_SCHEMA.TABLES`
- D. `METERING_DAILY_HISTORY` (columna `CREDITS_BILLED`)
- E. `LOGIN_HISTORY`

**75.** Un equipo quiere recibir alertas cuando el gasto mensual de un grupo de objetos (almacenes, tareas sin servidor, Snowpipe) se acerque a un límite, sin suspender nada. ¿Qué característica es la MÁS adecuada?

- A. Monitor de recursos a nivel de cuenta
- B. Presupuestos (Budgets)
- C. Política de red
- D. `STATEMENT_TIMEOUT_IN_SECONDS`
- E. Alertas basadas en `INFORMATION_SCHEMA`

---

## Dominio 3 – Carga, descarga y conectividad de datos

**76.** Un archivo con un registro corrupto se carga primero con `COPY INTO` y luego mediante Snowpipe, sin especificar `ON_ERROR` en ningún caso. ¿Cuál es el comportamiento por defecto de cada uno?

- A. Ambos usan `CONTINUE`
- B. COPY usa `SKIP_FILE` y Snowpipe usa `ABORT_STATEMENT`
- C. COPY usa `ABORT_STATEMENT` y Snowpipe usa `SKIP_FILE`
- D. Ambos usan `ABORT_STATEMENT`
- E. Ambos usan `SKIP_FILE_10%`

**77.** Un equipo recibe archivos Parquet con 300 columnas cuyo orden cambia entre entregas. Quiere crear la tabla automáticamente a partir de los archivos y cargarla por nombre de columna. ¿Qué combinación usa?

- A. `VALIDATION_MODE` y `FORCE = TRUE`
- B. Una tabla externa con `AUTO_REFRESH`
- C. `STRIP_OUTER_ARRAY` y `PARSE_HEADER`
- D. Un flujo sobre la etapa
- E. `INFER_SCHEMA` con `CREATE TABLE ... USING TEMPLATE`, y `MATCH_BY_COLUMN_NAME` en el COPY

**78.** Un archivo se cargó hace 70 días y su `LAST_MODIFIED` también tiene más de 64 días. Se ejecuta COPY otra vez sin opciones especiales. ¿Qué ocurre y cómo se fuerza la evaluación?

- A. Snowflake no puede determinar si ya se cargó y lo omite; `LOAD_UNCERTAIN_FILES = TRUE` hace que lo intente cargar
- B. Se carga siempre, porque los metadatos expiraron
- C. Falla con un error de metadatos
- D. Se carga solo con `PURGE = TRUE`
- E. Se requiere recrear la etapa

**79.** Para maximizar el paralelismo de carga en COPY y en Snowpipe, ¿qué tamaño de archivo recomienda Snowflake?

- A. Un único archivo de 50 GB
- B. Archivos de 1 KB
- C. Archivos de exactamente 16 MB sin comprimir
- D. Archivos de unos 100–250 MB comprimidos
- E. El tamaño es irrelevante

**80.** ¿Cuáles afirmaciones sobre Snowpipe Streaming son correctas? **(Seleccione DOS)**

- A. Requiere preparar archivos en una etapa antes de la ingesta
- B. Ingiere filas directamente mediante el SDK o la API, sin archivos intermedios
- C. Solo admite cargas por lotes cada 24 horas
- D. Depende de las notificaciones de eventos de S3
- E. Está pensado para ingesta de baja latencia, por ejemplo desde Kafka

**81.** Se ejecuta un `UPDATE` sobre una fila de una tabla con un flujo estándar. ¿Cómo aparece ese cambio al consultar el flujo?

- A. Una fila con `METADATA$ACTION = 'UPDATE'`
- B. No aparece; los flujos estándar solo capturan inserciones
- C. Dos filas: una DELETE y una INSERT, ambas con `METADATA$ISUPDATE = TRUE`
- D. Una fila INSERT con `METADATA$ISUPDATE = FALSE`
- E. Tres filas: BEFORE, AFTER y DELTA

**82.** Un analista ejecuta varias veces `SELECT * FROM mi_flujo;` dentro de una transacción y luego hace `ROLLBACK`. ¿Qué pasa con el desplazamiento del flujo?

- A. No avanza; solo avanza cuando el flujo se consume en una instrucción DML que se confirma
- B. Avanza con cada SELECT
- C. Avanza al hacer ROLLBACK
- D. El flujo queda obsoleto
- E. Se reinicia al inicio de la tabla

**83.** Una tarea programada cada 5 minutos tiene `WHEN SYSTEM$STREAM_HAS_DATA('S1')` y usa un almacén administrado por el usuario. Durante horas el flujo no recibe datos. ¿Qué ocurre con el consumo?

- A. El almacén se reanuda cada 5 minutos y consume créditos
- B. La tarea se suspende automáticamente tras 3 omisiones
- C. Consume créditos de la tarea sin servidor
- D. La condición WHEN se evalúa en la capa de servicios en la nube; si es falsa, la tarea se omite y el almacén no se reanuda
- E. El flujo queda obsoleto tras la primera omisión

**84.** Un equipo quiere ejecutar scripts SQL versionados en GitHub directamente desde Snowflake. ¿Qué afirmación es correcta?

- A. El repositorio Git de Snowflake permite hacer push de cambios desde Snowflake
- B. Se crea una integración de API (y opcionalmente un secreto) y un objeto de repositorio Git; los archivos pueden ejecutarse con `EXECUTE IMMEDIATE FROM`
- C. Requiere Snowpipe Streaming
- D. Solo funciona con GitLab
- E. Se necesita una integración de almacenamiento sobre GitHub

---

## Dominio 4 – Rendimiento, consultas y transformación

**85.** Una consulta con `WHERE FECHA = '2026-10-01'` sobre una tabla de 10.000 microparticiones muestra en el perfil de consulta "Partitions scanned: 9.800". ¿Cuál es la causa MÁS probable y su solución?

- A. Desbordamiento a disco; aumentar el tamaño del almacén
- B. Concurrencia; habilitar multiclúster
- C. Caché fría; ejecutar la consulta dos veces
- D. Join explosivo; revisar la condición del join
- E. Poda ineficiente porque `FECHA` está dispersa entre microparticiones; definir una clave de agrupación por `FECHA`

**86.** Unos `UPDATE` tardan mucho, pero el almacén tiene poca carga. ¿Qué columna de `QUERY_HISTORY` confirma que estaban esperando bloqueos de otras transacciones?

- A. `QUEUED_OVERLOAD_TIME`
- B. `COMPILATION_TIME`
- C. `TRANSACTION_BLOCKED_TIME`
- D. `QUEUED_PROVISIONING_TIME`
- E. `BYTES_SPILLED_TO_LOCAL_STORAGE`

**87.** FinOps necesita conocer el costo en créditos de cómputo atribuido a cada consulta individual, para facturar internamente por equipo. ¿Qué vista de ACCOUNT_USAGE es la más directa?

- A. `QUERY_ATTRIBUTION_HISTORY`
- B. `WAREHOUSE_EVENTS_HISTORY`
- C. `LOGIN_HISTORY`
- D. `TABLE_STORAGE_METRICS`
- E. `ACCESS_HISTORY`

**88.** Unas consultas frecuentes del tipo `WHERE DESCRIPCION LIKE '%error 503%'` sobre una tabla enorme tardan minutos. ¿Qué configuración mejora el rendimiento?

- A. `CLUSTER BY (DESCRIPCION)`
- B. Una vista materializada con `LIKE`
- C. QAS con un factor de escala de 0
- D. `ALTER TABLE T ADD SEARCH OPTIMIZATION ON SUBSTRING(DESCRIPCION);`
- E. Un almacén multiclúster

**89.** Se crea una vista materializada que agrega `VENTAS` por día. Un usuario consulta directamente la tabla base con la misma agregación. ¿Qué puede ocurrir?

- A. Siempre se lee la tabla base
- B. El optimizador puede reescribir la consulta para usar la vista materializada de forma automática
- C. La consulta falla por ambigüedad
- D. Se usa la caché de resultados de la vista materializada exclusivamente
- E. La vista materializada se invalida

**90.** Antes de habilitar QAS, un administrador quiere saber si una consulta concreta se beneficiaría. ¿Qué función usa?

- A. `SYSTEM$CLUSTERING_INFORMATION`
- B. `SYSTEM$EXPLAIN_PLAN_JSON`
- C. `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS`
- D. `SYSTEM$WAIT`
- E. `SYSTEM$ESTIMATE_QUERY_ACCELERATION`

**91.** ¿Cuáles condiciones son NECESARIAS para que una consulta reutilice la caché de resultados? **(Seleccione DOS)**

- A. El rol que ejecuta la consulta tiene los privilegios necesarios sobre las tablas
- B. Se usa el mismo almacén virtual que en la ejecución original
- C. Los datos subyacentes (microparticiones) no cambiaron desde la ejecución anterior
- D. El almacén está en ejecución
- E. La consulta se ejecuta desde la misma hoja de trabajo

**92.** Un ingeniero compara el rendimiento de dos tamaños de almacén y ve tiempos de 50 ms en ambos. ¿Qué debe hacer para obtener una medición válida?

- A. Usar `EXPLAIN`
- B. Habilitar la optimización de búsqueda
- C. Reducir `AUTO_SUSPEND`
- D. Ejecutar `ALTER SESSION SET USE_CACHED_RESULT = FALSE;`
- E. Usar un almacén multiclúster

**93.** En un JSON, el campo `"descuento": null` se carga en una columna VARIANT. ¿Qué afirmación es correcta?

- A. Se almacena como SQL NULL
- B. Se almacena como un null JSON (VARIANT null), distinto de SQL NULL; `STRIP_NULL_VALUES = TRUE` lo elimina en la carga
- C. Se convierte en la cadena vacía `''`
- D. Provoca un error de carga
- E. Se almacena como 0

**94.** Un analista necesita un promedio móvil de 7 filas (la fila actual y las 6 anteriores), ordenado por fecha. ¿Qué cláusula de marco usa?

- A. `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`
- B. `RANGE BETWEEN 7 FOLLOWING AND CURRENT ROW`
- C. `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`
- D. `ROWS BETWEEN 7 PRECEDING AND 7 FOLLOWING`
- E. `PARTITION BY 7`

**95.** Una aplicación debe entregar a usuarios externos, sin cuenta de Snowflake, un enlace temporal para descargar un PDF almacenado en una etapa. ¿Qué función usa?

- A. `BUILD_SCOPED_FILE_URL`
- B. `BUILD_STAGE_FILE_URL`
- C. `GET_RELATIVE_PATH`
- D. `PARSE_JSON`
- E. `GET_PRESIGNED_URL`

---

## Dominio 5 – Colaboración de datos

**96.** Se clona una base de datos con `CREATE DATABASE DB2 CLONE DB1;`. ¿Qué ocurre con los privilegios?

- A. Los objetos secundarios clonados (esquemas, tablas) conservan los privilegios concedidos en el origen, pero la base de datos clonada no hereda los privilegios concedidos sobre `DB1`
- B. Se copian todos los privilegios, incluidos los de la base de datos
- C. No se copia ningún privilegio
- D. Solo se copian los privilegios de ACCOUNTADMIN
- E. Los privilegios se transfieren y el origen los pierde

**97.** Una empresa en edición Enterprise quiere replicar una base de datos a otra región y, ante un desastre, promover la réplica a principal. ¿Qué afirmación es correcta?

- A. La conmutación por error está disponible en todas las ediciones
- B. La replicación requiere Business Critical
- C. Solo es posible con VPS
- D. Puede replicar, pero la conmutación por error (grupos de conmutación por error y promoción a principal) requiere Business Critical o superior
- E. Basta con Time Travel de 90 días

**98.** Un proveedor agrega a un recurso compartido una vista segura de `DB_A` que referencia tablas de `DB_B`, y el consumidor recibe un error. ¿Qué falta?

- A. Convertir la vista en materializada
- B. Crear una cuenta de lector
- C. Conceder `REFERENCE_USAGE` sobre `DB_B` al recurso compartido
- D. Conceder `OWNERSHIP` de `DB_B` al consumidor
- E. Clonar `DB_B` dentro de `DB_A`

**99.** ¿Cuáles afirmaciones son correctas para el consumidor de un recurso compartido? **(Seleccione DOS)**

- A. Puede clonar la base de datos compartida
- B. No puede clonar los objetos compartidos
- C. Puede usar Time Travel sobre los datos compartidos
- D. Paga el almacenamiento de los datos compartidos
- E. Los objetos compartidos son de solo lectura

**100.** Un proveedor quiere distribuir lógica propietaria (procedimientos, una interfaz de Streamlit y datos) que se ejecute dentro de la cuenta del consumidor sin exponer el código fuente. ¿Qué debe usar?

- A. Native App Framework: crear un paquete de aplicación y publicarlo mediante un listado
- B. Un recurso compartido directo con UDF estándar
- C. Una cuenta de lector
- D. Repositorios Git compartidos
- E. Una sala limpia de datos con vistas estándar

---
---

# Respuestas y explicaciones – Parte 2

| # | Resp. | Obj. | Explicación |
|---|---|---|---|
| 51 | A, D | 1.1 | `SHOW` y DDL sin datos se resuelven en servicios en la nube. Las DML, COPY y SELECT con filtro necesitan un almacén. |
| 52 | B | 1.1 | Las microparticiones reemplazadas se retienen durante Time Travel y luego Fail-safe, y se facturan como almacenamiento comprimido promedio diario. |
| 53 | C | 1.2 | Cada hoja de trabajo tiene su propio contexto de sesión. |
| 54 | A, C, E | 1.3 | Los roles, las integraciones y las bases de datos son objetos de cuenta; las vistas y secuencias pertenecen a un esquema. |
| 55 | D | 1.3 | Los procedimientos con derechos del propietario no ven las variables de sesión del llamador. |
| 56 | E | 1.4 | La facturación es por segundo con un mínimo de 60 segundos por reanudación, y el almacén sigue facturando hasta suspenderse. |
| 57 | A | 1.4 | Si MIN = MAX (y mayor que 1), el almacén funciona en modo maximizado. |
| 58 | C | 1.4 | Con un `MAX_CONCURRENCY_LEVEL` menor, cada consulta recibe más recursos. |
| 59 | B | 1.5 | Una profundidad promedio cercana a 1 indica muy buena agrupación. |
| 60 | D | 1.5 | La tabla Iceberg administrada por Snowflake guarda Parquet en almacenamiento del cliente y admite DML completo. |
| 61 | B, E | 1.5 | Las tablas híbridas requieren clave primaria, aplican restricciones, admiten índices secundarios y están orientadas a transacciones. |
| 62 | A | 1.5 | En una base de datos transitoria, todos los esquemas y tablas son transitorios. |
| 63 | C | 1.6 | Streamlit en Snowflake se ejecuta con los derechos del propietario. |
| 64 | E | 1.6 | Cortex Search ofrece búsqueda híbrida administrada, pensada para RAG. |
| 65 | B | 1.6 | El registro de modelos versiona y gobierna los modelos, y permite invocarlos desde SQL o Python. |
| 66 | D | 2.1 | `COPY CURRENT GRANTS` conserva las concesiones existentes al transferir la propiedad. |
| 67 | A | 2.1 | Las concesiones futuras a nivel de esquema tienen prioridad sobre las de base de datos. |
| 68 | E | 2.1 | Los roles de base de datos pueden concederse a un recurso compartido, y el consumidor los asigna a sus propios roles. |
| 69 | C, D | 2.1 | Los usuarios `SERVICE` no usan contraseña ni MFA; se autentican con par de claves u OAuth. |
| 70 | B | 2.2 | `IS_ROLE_IN_SESSION` evalúa la jerarquía de roles y los roles secundarios; `CURRENT_ROLE()` solo compara el rol primario. |
| 71 | C | 2.2 | La política de proyección impide proyectar la columna, pero permite usarla en filtros y joins. |
| 72 | A | 2.2 | Los grupos menores al mínimo se combinan en un grupo "resto" con la dimensión en NULL. |
| 73 | E | 2.2 | Los escáneres del Trust Center evalúan la cuenta frente a CIS y otros paquetes de seguridad. |
| 74 | D | 2.3 | `CREDITS_BILLED` aplica el ajuste del 10% de servicios en la nube. |
| 75 | B | 2.3 | Los presupuestos monitorean el gasto, incluidas las funciones sin servidor, y notifican sin suspender. |
| 76 | C | 3.1 | Por defecto, COPY usa `ABORT_STATEMENT` y Snowpipe usa `SKIP_FILE`. |
| 77 | E | 3.1 | `INFER_SCHEMA`, `USING TEMPLATE` y `MATCH_BY_COLUMN_NAME` resuelven la creación de la tabla y el orden cambiante de columnas. |
| 78 | A | 3.1 | El estado de carga queda desconocido; con `LOAD_UNCERTAIN_FILES` Snowflake intenta cargar el archivo. |
| 79 | D | 3.1 | El tamaño recomendado es de 100 a 250 MB comprimidos. |
| 80 | B, E | 3.2 | Snowpipe Streaming ingiere filas sin archivos intermedios y con baja latencia (por ejemplo, con el conector de Kafka). |
| 81 | C | 3.2 | Un UPDATE aparece como DELETE más INSERT con `ISUPDATE = TRUE`. |
| 82 | A | 3.2 | El desplazamiento solo avanza con DML confirmada. |
| 83 | D | 3.2 | `SYSTEM$STREAM_HAS_DATA` se evalúa sin almacén. |
| 84 | B | 3.3 | Se necesitan una integración de API, un secreto opcional y un repositorio Git; el repositorio es de solo lectura desde Snowflake. |
| 85 | E | 4.1 | Escanear casi todas las particiones con un filtro selectivo indica mala poda. |
| 86 | C | 4.1 | `TRANSACTION_BLOCKED_TIME` mide la espera por bloqueos. |
| 87 | A | 4.1 | `QUERY_ATTRIBUTION_HISTORY` atribuye créditos de cómputo a cada consulta. |
| 88 | D | 4.2 | La optimización de búsqueda con `SUBSTRING` acelera los `LIKE` con comodines. |
| 89 | B | 4.2 | El optimizador puede reescribir la consulta automáticamente para usar la vista materializada. |
| 90 | E | 4.2 | `SYSTEM$ESTIMATE_QUERY_ACCELERATION` estima si una consulta es elegible para QAS. |
| 91 | A, C | 4.3 | Hacen falta privilegios y datos sin cambios. No se requiere el mismo almacén ni que esté en ejecución. |
| 92 | D | 4.3 | Hay que desactivar la caché de resultados para medir el cómputo real. |
| 93 | B | 4.4 | El null JSON (VARIANT null) es distinto de SQL NULL. |
| 94 | C | 4.4 | 6 filas anteriores más la actual suman 7 filas. |
| 95 | E | 4.4 | `GET_PRESIGNED_URL` genera un enlace temporal sin necesidad de autenticarse en Snowflake. |
| 96 | A | 5.1 | Los objetos secundarios conservan sus privilegios; el contenedor clonado no. |
| 97 | D | 5.1 | La replicación está disponible en todas las ediciones; la conmutación por error requiere Business Critical. |
| 98 | C | 5.2 | Para referenciar objetos de otra base de datos se necesita `REFERENCE_USAGE`. |
| 99 | B, E | 5.2 | El consumidor no puede clonar ni usar Time Travel; los datos son de solo lectura y no paga su almacenamiento. |
| 100 | A | 5.3 | Native App Framework protege la propiedad intelectual del proveedor y se ejecuta en la cuenta del consumidor. |

### Puntaje
- Aprobado de referencia: **38/50 (75%)**
- Si sumas las dos partes, necesitas **75/100**.
- Esta parte es más difícil que el examen promedio: con 70% o más vas bien encaminado.