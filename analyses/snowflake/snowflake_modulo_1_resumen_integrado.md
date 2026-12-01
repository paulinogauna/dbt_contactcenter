# Snowflake SnowPro Core — Módulo 1
## Resumen integrado: características y arquitectura de Snowflake AI Data Cloud

Este resumen combina el objetivo oficial del Dominio 1 de la guía SnowPro Core C03 con los apuntes de `snowflake- linkedin.docx` y `notes.md`. Está organizado para repasar los objetivos 1.1 a 1.6, no para cubrir los demás dominios del examen.

> **Peso del dominio:** 31% según la tabla de ponderaciones de la guía.

## Alcance del módulo

| Objetivo | Qué debes poder explicar o elegir |
|---|---|
| 1.1 Arquitectura | Capas de almacenamiento, cómputo y servicios en la nube; diferencias entre ediciones |
| 1.2 Interfaces | Snowsight, Snowflake CLI e integraciones de IDE como VS Code |
| 1.3 Jerarquía y objetos | Organización/cuenta, objetos de base de datos, tipos de tablas y vistas, variables y parámetros |
| 1.4 Virtual warehouses | Tipos, tamaño, escalado, políticas y configuración adecuada para cada carga |
| 1.5 Almacenamiento | Microparticiones, clustering y tipos de tablas/vistas |
| 1.6 Desarrollo de aplicaciones de IA/ML | Notebooks, Streamlit, Snowpark, Cortex y Snowflake ML |

---

## 1.1 Arquitectura de Snowflake

Snowflake separa almacenamiento, cómputo y servicios en la nube. Esta separación permite ampliar recursos de cómputo sin duplicar los datos ni escalar el almacenamiento y el cómputo como una sola unidad.

| Capa | Responsabilidad | Puntos clave |
|---|---|---|
| **Database Storage** | Persistir los datos | Snowflake organiza los datos en un formato columnar interno, comprimido y dividido en microparticiones. Los warehouses acceden al almacenamiento compartido. |
| **Compute** | Ejecutar consultas y transformaciones | Lo proporcionan los virtual warehouses. Cada warehouse tiene recursos de cómputo y caché local propios; los warehouses son independientes entre sí. |
| **Cloud Services** | Coordinar y administrar la plataforma | Incluye autenticación, control de acceso, metadatos, análisis/optimización de consultas y coordinación de transacciones. |

### Flujo mental de una consulta

1. Cloud Services valida la sesión, los permisos y los metadatos necesarios.
2. Un virtual warehouse ejecuta la consulta usando CPU y memoria.
3. El warehouse lee los datos que necesita desde el almacenamiento compartido.
4. Los metadatos de almacenamiento ayudan a omitir microparticiones irrelevantes.

### Las tres cachés/estructuras de reutilización: no confundirlas

| Tipo | Qué conserva o proporciona | ¿Depende del warehouse? | ¿Qué pasa al suspender el warehouse? |
|---|---|---|---|
| **Metadata de microparticiones** | Estadísticas como rangos, conteos y otra información que ayuda al pruning y al planificador. | No depende de la caché local de un warehouse. | Sigue disponible para que Snowflake planifique y descarte microparticiones. |
| **Query Result Cache** | El resultado de una consulta que Snowflake puede reutilizar. Puede evitar volver a ejecutar la consulta. | No requiere que un warehouse esté activo para servir un resultado reutilizable. | No se elimina por suspender el warehouse. |
| **Warehouse Cache (data cache)** | Datos leídos recientemente, guardados localmente para acelerar lecturas posteriores en ese warehouse. | Sí: es local a ese warehouse. Otro warehouse no comparte esa caché. | Se pierde cuando el warehouse se suspende; al reanudarlo, puede necesitar calentarse de nuevo. |

#### Query Result Cache: condiciones importantes

Snowflake puede reutilizar resultados por hasta 24 horas, sujeto a las reglas de elegibilidad y retención del servicio. Que dos consultas se vean iguales no garantiza por sí solo un hit: la consulta debe coincidir y los datos subyacentes, permisos/contexto y demás condiciones de reutilización deben permitirlo. Una vista no determinista, datos que cambiaron o diferencias en la consulta pueden impedir la reutilización.

Una reutilización exitosa puede extender la retención del resultado; la documentación describe un límite máximo de 31 días. Para una prueba comparativa que necesite evitar esta caché:

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;
```

La **caché de metadatos** también puede resolver algunas consultas sencillas sin iniciar un warehouse, por ejemplo ciertos `COUNT(*)` o `MIN`/`MAX` elegibles. No sustituye una lectura general de filas: agregaciones como `AVG`, `COUNT(DISTINCT ...)` o una consulta `SELECT *` normalmente requieren cómputo. La caché local del warehouse, por su parte, conserva datos leídos recientemente mientras ese warehouse siga activo.

**Atajos para preguntas de examen:**

- “¿Qué caché se pierde al suspender el warehouse?” → **Warehouse Cache**.
- “¿Qué puede devolver un resultado sin un warehouse activo?” → **Query Result Cache**, si el resultado sigue siendo elegible.
- “¿Qué ayuda a evitar leer microparticiones irrelevantes?” → **Metadata de microparticiones + pruning**.

> **Precisión:** a veces se llama “metadata cache” a la metadata usada para optimizar, pero no la confundas con la caché local de datos del warehouse ni con Query Result Cache. Para el examen, céntrate en qué información ayuda al pruning y qué estado se pierde al suspender un warehouse.

Dos warehouses pueden consultar el mismo almacenamiento al mismo tiempo, pero cada uno mantiene su propia warehouse cache. Suspenderlos ahorra cómputo ocioso a cambio de perder la caché local de cada uno.

### Consumo de Cloud Services

Cloud Services realiza tareas como autenticación, coordinación y administración de metadatos, y su consumo también se mide en créditos. La regla de facturación habitual es que, en el cálculo diario, se ajusta la parte que excede el 10% del consumo de créditos de warehouses de ese día. Por ejemplo, con 200 créditos de warehouse, un consumo de Cloud Services de 26 créditos deja 6 por encima del umbral. El detalle se puede investigar en `METERING_DAILY_HISTORY`, incluida la columna `CREDITS_ADJUSTMENT_CLOUD_SERVICES`; no confundas este ajuste con que Cloud Services sea siempre gratuito.

### Ediciones

La comparación exacta de funcionalidades puede cambiar con el tiempo y depende de la función. Para estudiar, recuerda el patrón general y verifica los detalles de licenciamiento en la documentación vigente.

| Edición | Enfoque y ejemplos de capacidades |
|---|---|
| **Standard** | Funcionalidad base de Snowflake, almacenamiento en microparticiones, warehouses estándar, Time Travel básico (por defecto, un día) y Zero-copy Cloning. |
| **Enterprise** | Añade opciones avanzadas de continuidad, gobernanza y rendimiento; los apuntes destacan Multi-cluster Warehouses, Materialized Views, Search Optimization, Automatic Clustering y retención extendida de Time Travel (hasta 90 días, según objeto/configuración). |
| **Business Critical** | Enfocada en requisitos más estrictos de seguridad, aislamiento, cumplimiento y continuidad; los apuntes mencionan Tri-Secret Secure, conectividad privada y failover/failback. |

**Regla de examen:** identifica primero qué capacidad requiere el escenario y luego la edición que la habilita. No asumas que una función está disponible en todas las ediciones ni que un nombre comercial implica que esté habilitada automáticamente.

### Impacto de la edición en costos y límites

| Afirmación | ¿Qué determina realmente? |
|---|---|
| **Costos unitarios de almacenamiento** | Sí pueden variar según edición, contrato, región y proveedor cloud. El almacenamiento incluye datos activos, clones, Time Travel y Fail-safe; las tarifas se revisan en el contrato vigente. |
| **Costos unitarios de créditos de cómputo** | Sí pueden variar según edición, tipo y tamaño del warehouse, generación, región y contrato. El cómputo no tiene una tarifa fija universal. |
| **Regiones disponibles para la cuenta** | No depende de elegir una edición; la región y el proveedor cloud se configuran al crear la cuenta. Para pasar datos a otra región o nube se pueden usar replicación, failover o listings con auto-fulfillment. |
| **Espacio máximo de almacenamiento** | La edición no establece normalmente un límite fijo de TB. Crecen según los datos guardados y las réplicas, clones, Time Travel y Fail-safe. |
| **Límite máximo de créditos de cómputo** | La edición no fija un límite mensual universal. Para controlar el consumo se usan resource monitors y budgets: los monitores pueden suspender warehouses, mientras que los budgets principalmente notificarán. |

- El coste mensual depende además de contratos, descuento por compromisos y consumo real.
- El tamaño del warehouse afecta a los créditos por hora: elegir Enterprise no convierte a cada warehouse en crédito fijo universal.
- Los límites comerciales o de cuotas deben verificarse en el contrato y en las herramientas administrativas; no se deben inferir de la edición.
- La edición se aplica a toda la cuenta, no a un warehouse, database, schema, tabla o usuario individual.
- Cambiar de edición habilita o deshabilita capacidades para toda la cuenta; no limita ni asigna automáticamente almacenamiento o créditos.
- Antes de bajar de edición, revisa si algún objeto o flujo depende de funciones exclusivas de la edición superior.
- Al bajar de Enterprise o Business Critical a Standard, pueden verse afectados:
  - Time Travel superior a un día.
  - Masking, row access, projection y otras políticas avanzadas.
  - Multi-cluster warehouses.
  - Vistas materializadas y Automatic Clustering.
  - Search Optimization y Query Acceleration Service.
  - Failover groups y funciones de continuidad avanzadas.
  - Tri-Secret Secure, PrivateLink y capacidades de cumplimiento propias de Business Critical.
- Business Critical puede imponer restricciones adicionales al compartir datos con cuentas de edición inferior.
- VPS no es solo una versión más potente de Enterprise: proporciona aislamiento dedicado y un modelo de operación y facturación distinto.
- Cambiar la edición no cambia automáticamente la región, el proveedor cloud ni el identificador de la cuenta.
- Las regiones disponibles o activas se configuran al crear/administrar la cuenta; cambiar región requiere replicación, failover o una estrategia de distribución/listings.

---

## 1.2 Interfaces y herramientas

| Herramienta | Uso principal |
|---|---|
| **Snowsight** | Interfaz web para trabajar con SQL en worksheets, consultar historial, observar uso/costos y acceder a experiencias como Notebooks y herramientas de Cortex. |
| **Snowflake CLI** | Interfaz de línea de comandos para ejecutar SQL, automatizar tareas y trabajar con objetos/proyectos desde scripts o procesos de desarrollo. |
| **IDE / VS Code** | Integración de desarrollo para editar SQL y código relacionado con Snowflake y conectarlo con flujos de trabajo del equipo. |

**Cómo elegir:** usa Snowsight para el trabajo interactivo en la plataforma; CLI para comandos repetibles y automatización; una integración de IDE para desarrollar dentro del editor y del flujo habitual de ingeniería.

Ejemplos de tu apunte de CLI (son comandos de terminal, no SQL):

```text
snow sql -q "SELECT CURRENT_USER();"
snow object deploy
```

`snow sql` ejecuta SQL desde la CLI. `snow object deploy` pertenece al flujo de despliegue de objetos y normalmente requiere la configuración/los argumentos del proyecto; no es una sentencia SQL completa.

### Herramientas y operaciones que se confunden

| Herramienta | Uso que conviene reconocer |
|---|---|
| **Snowflake CLI (`snow`)** | CLI actual para ejecutar SQL y automatizar flujos de desarrollo y despliegue. |
| **SnowSQL** | Cliente de línea de comandos anterior; puede aparecer en material heredado y ejemplos de `PUT`/`GET`. |
| **SnowCD** | Diagnostica conectividad de red hacia los endpoints de Snowflake; no ejecuta consultas ni carga datos por sí solo. |
| **Snowsight** | Interfaz web para consultas y administración; ofrece carga de archivos mediante las funciones de interfaz disponibles. |

`PUT` carga archivos locales a un **stage interno** y `GET` descarga archivos desde uno. No se ejecutan en una worksheet de Snowsight y no sirven para transferir archivos directamente a/desde un stage externo de S3, Azure o GCS; para esos objetos se usan las herramientas y permisos del proveedor de nube. `COPY INTO <tabla>` carga desde un stage y `COPY INTO @stage` descarga datos a un stage: `COPY INTO` no lee una ruta de archivo local.

Para diagnosticar la conectividad, `SYSTEM$ALLOWLIST()` y `SYSTEM$ALLOWLIST_PRIVATELINK()` pueden entregar información de endpoints para los entornos correspondientes; SnowCD permite probar la accesibilidad de esos endpoints. Los nombres, comandos del cliente y requisitos pueden variar con la versión de la cuenta y de la CLI, así que sigue la guía vigente para el entorno usado.

---

## 1.3 Jerarquía y tipos de objetos

### Jerarquía básica

```text
Organization
└── Account
    ├── objetos de cuenta (por ejemplo, warehouses y shares)
    └── Database
        └── Schema
            └── objetos del esquema (por ejemplo, tablas y vistas)
```

Una **database** agrupa schemas; un **schema** organiza objetos dentro de una database. No todos los objetos de Snowflake viven dentro de un schema: algunos, como warehouses y shares, se administran a nivel de cuenta.

### Objetos que conviene reconocer

- **Stages:** ubicaciones usadas para archivos que se cargan o descargan.
- **File formats:** describen cómo interpretar formatos de archivos.
- **Tables y views:** almacenan o presentan datos.
- **UDFs y stored procedures:** encapsulan lógica reutilizable.
- **Streams y sequences:** objetos para seguimiento de cambios y generación de valores secuenciales.
- **Shares:** permiten compartir datos entre cuentas según los permisos configurados.
- **ML models y applications:** objetos usados en experiencias de machine learning y aplicaciones.

La lista del examen es de reconocimiento: no memorices una jerarquía incorrecta en la que todos estos objetos sean hijos directos de un schema.

### Variables y parámetros de sesión

- Una variable de sesión guarda un valor para la sesión. Por ejemplo:

  ```sql
  SET COUNTRY = 'AR';

  SELECT *
  FROM CUSTOMERS
  WHERE COUNTRY = $COUNTRY;
  ```

- Las funciones de contexto permiten comprobar el contexto actual, por ejemplo `CURRENT_USER()`, `CURRENT_ROLE()`, `CURRENT_WAREHOUSE()`, `CURRENT_DATABASE()` y `CURRENT_SCHEMA()`.
- Un parámetro puede configurarse en distintos ámbitos. Para un mismo parámetro que admita esos ámbitos, el valor más específico prevalece; típicamente, la sesión prevalece sobre el usuario y la cuenta.
- No confundas una variable de sesión (`$COUNTRY`) con un parámetro de configuración ni con una variable de enlace de una aplicación.

Para inspeccionar o cambiar un parámetro de sesión, por ejemplo:

```sql
SHOW PARAMETERS LIKE 'AUTOCOMMIT' IN SESSION;
ALTER SESSION SET AUTOCOMMIT = FALSE;
```

La jerarquía cuenta/usuario/sesión de tus notas es una regla útil para parámetros que admiten esos ámbitos; no todos los parámetros pueden configurarse en todos los niveles.

### Precedencia y combinación de parámetros

Antes de asumir qué valor gana, confirma en qué ámbitos admite el parámetro:

| Caso | Regla |
|---|---|
| Parámetro de sesión compatible con varios ámbitos | Cuenta → usuario → sesión; el valor más específico prevalece. |
| Parámetro heredable de objetos de datos | Cuenta → database → schema → objeto; el valor más específico prevalece, sujeto a pisos o restricciones. |
| `STATEMENT_TIMEOUT_IN_SECONDS` entre session y warehouse | Gana el límite menor; no es simplemente el ámbito más específico. |
| Retención efectiva de una tabla | `MAX(DATA_RETENTION_TIME_IN_DAYS, MIN_DATA_RETENTION_TIME_IN_DAYS)`. |
| Stream vencido | `DATA_RETENTION_TIME_IN_DAYS` y `MAX_DATA_EXTENSION_TIME_IN_DAYS` no se suman; se toma el máximo aplicable. |
| Opciones de `COPY INTO` | Sentencia `COPY` → stage → tabla; la más específica prevalece. |
| Future grants | El grant del schema prevalece sobre el de la database dentro de ese schema. |
| Network policies | La política de usuario reemplaza a la de cuenta; las listas de bloqueo pueden prevalecer. |
| Resource monitors | Pueden aplicar el monitor de cuenta y uno asignado al warehouse; actúa el primero que alcanza el trigger. |
| Row access + masking | Primero se determina qué filas pasan y después cómo se muestran sus columnas. |
| Roles activos | Los roles primario y secundarios pueden sumar privilegios de lectura; `CREATE` y ownership dependen del rol primario. |

**No asumir universalidad:** no todos los parámetros tienen los mismos niveles, pisos, herencia o reglas de combinación. `SHOW PARAMETERS` ayuda a identificar el valor efectivo y el nivel que lo definió.

### SQL de contexto y exploración

Primero crea la base y los esquemas en los que tengas permiso para escribir:

```sql
CREATE DATABASE IF NOT EXISTS MY_DB;
CREATE SCHEMA IF NOT EXISTS MY_DB.SANDBOX;
CREATE SCHEMA IF NOT EXISTS MY_DB.STAGING;
```

`IF NOT EXISTS` evita el error si el objeto ya existe; no reemplaza ni borra ese objeto.

```sql
USE ROLE MY_ROLE;
USE WAREHOUSE MY_WH;
USE DATABASE MY_DB;
USE SCHEMA MY_DB.SANDBOX;

SELECT
    CURRENT_USER(),
    CURRENT_ROLE(),
    CURRENT_WAREHOUSE(),
    CURRENT_DATABASE(),
    CURRENT_SCHEMA();

SHOW SCHEMAS IN DATABASE MY_DB;
SHOW TABLES IN SCHEMA MY_DB.SANDBOX;
```

- `USE` establece el contexto predeterminado de la sesión; no crea ni modifica los objetos nombrados.
- `CURRENT_*()` ayuda a comprobar con qué usuario, rol, warehouse, database y schema se ejecutará el trabajo.
- `SHOW` lista objetos visibles para el contexto y los permisos actuales; un objeto que no aparece podría estar fuera del ámbito consultado o no ser visible con el rol actual.

### Ámbito de objetos y precedencia de parámetros

Como regla de orientación, usuarios, roles, warehouses, resource monitors, integraciones y shares son objetos de cuenta; tablas, vistas, stages con nombre, file formats, streams, tasks, sequences, UDFs y procedimientos se organizan dentro de bases de datos y esquemas. Verifica el alcance del objeto concreto: no asumas que todo objeto de Snowflake es hijo de un schema.

Hay dos jerarquías de parámetros que conviene distinguir:

- **Parámetros de sesión** que admiten varios ámbitos: cuenta → usuario → sesión; gana el valor más específico.
- **Parámetros de objetos de datos**: cuenta → database → schema → objeto; un valor establecido más cerca del objeto puede prevalecer sobre el heredado.

`STATEMENT_TIMEOUT_IN_SECONDS` es una excepción de examen importante: si está configurado tanto en la sesión como en el warehouse, se aplica el límite menor distinto de cero. `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` controla el tiempo permitido en cola. No todos los parámetros pueden definirse en todos los ámbitos.

Los nombres no calificados, como `VENTAS`, se resuelven usando la database y el schema actuales. Una tabla temporal con el mismo nombre que una tabla permanente puede ocultarla dentro de la sesión en que se creó; al finalizar esa sesión, la tabla temporal deja de existir.

En el nivel de organización, `ORGADMIN` administra la organización y puede trabajar con cuentas y uso consolidado. Las vistas de `SNOWFLAKE.ORGANIZATION_USAGE` permiten analizar uso a escala organizacional cuando el rol cuenta con los privilegios requeridos. No lo confundas con `ACCOUNTADMIN`, cuyo ámbito principal es una cuenta.

### UDF, procedimientos, sequences y streams

| Objeto | Cómo se usa | Diferencia esencial |
|---|---|---|
| **UDF** | Dentro de una expresión SQL, por ejemplo `SELECT mi_funcion(columna)`. | Devuelve un valor escalar por invocación. |
| **UDTF** | En la cláusula `FROM`, normalmente mediante `TABLE(...)`. | Devuelve cero o más filas. |
| **Stored procedure** | Se invoca con `CALL`. | Puede ejecutar una secuencia de instrucciones, incluido DDL/DML, según el lenguaje y los permisos. |

Las UDF/UDTF son adecuadas para lógica que se usa como parte de una consulta; un procedimiento es más apropiado para orquestar una operación o varias instrucciones. `EXECUTE AS OWNER` y `EXECUTE AS CALLER` determinan el contexto de privilegios del procedimiento.

Las **sequences** y las columnas `AUTOINCREMENT`/`IDENTITY` pueden producir huecos. Garantizan valores únicos según su configuración, no una numeración consecutiva sin faltantes.

Los **streams** registran cambios para procesarlos posteriormente. Un stream estándar expone cambios de inserción, actualización y eliminación; un `UPDATE` se representa como registros de borrado e inserción marcados con `METADATA$ISUPDATE`. `APPEND_ONLY = TRUE` limita el seguimiento a inserciones; `INSERT_ONLY` se usa en escenarios compatibles como ciertas tablas externas. Consultar el stream con `SELECT` no consume su offset: el offset avanza al procesar sus cambios mediante un DML confirmado.

```sql
SELECT METADATA$ACTION, METADATA$ISUPDATE, METADATA$ROW_ID, *
FROM mi_stream;

CREATE SEQUENCE seq_pedidos START = 1 INCREMENT = 1;
```

Los streams se estudian con mayor profundidad en el Dominio 3; aquí basta reconocer su finalidad y que una secuencia no es un contador sin huecos.

---

## 1.4 Configuración de virtual warehouses

Un virtual warehouse aporta recursos de cómputo para ejecutar consultas, cargar datos y realizar transformaciones. No es el lugar donde Snowflake almacena permanentemente las tablas.

### Tipos que exige reconocer la guía

| Tipo | Cuándo considerarlo |
|---|---|
| **Standard Gen1 / Gen2** | Cargas SQL generales. Gen2 usa una generación de hardware más reciente donde está disponible; compara rendimiento y tarifa para la carga real. |
| **Snowpark-optimized** | Cargas con alta demanda de memoria, como ciertos procesos de Python, machine learning o analítica avanzada. No es automáticamente mejor para SQL convencional. |
| **Warehouse predeterminado para Notebooks** | La guía indica que este tipo/función no se probaría hasta su disponibilidad generalizada. Para el examen, sigue la versión de la guía indicada en el curso. |

**Prioridad de estudio:** la guía enumera Standard Gen1, Standard Gen2, Snowpark-optimized y el warehouse predeterminado de Notebooks (con la salvedad de disponibilidad que indica esa versión de la guía). Otros nombres que aparecen en los apuntes —como Interactive o Adaptive— conviene reconocerlos a nivel general, pero no dedicarles el mismo tiempo mientras no aparezcan en el blueprint vigente.

- **Interactive warehouse:** nombre de una oferta orientada a cargas interactivas de baja latencia; confirma su disponibilidad y facturación en la documentación vigente.
- **Adaptive warehouse:** tipo con comportamiento de asignación/facturación diferente al tamaño fijo tradicional; no asumas que está disponible en toda región/cuenta.
- **SPCS compute pools:** recursos de Snowpark Container Services para aplicaciones/contenedores; no son un virtual warehouse para consultas SQL tradicionales.

### Escalado: vertical vs. horizontal

- **Escalado vertical (scale up/down):** cambiar el tamaño del warehouse. Útil cuando consultas complejas necesitan más recursos para ejecutarse.
- **Escalado horizontal (scale out/in):** usar un warehouse multi-cluster para atender más concurrencia y reducir colas. No equivale a hacer que una consulta individual sea más rápida.
- Los tamaños y tarifas dependen del tipo y generación del warehouse. En warehouses estándar, cada tamaño superior suele duplicar recursos de cómputo y consumo de créditos; valida siempre la tabla de tamaños aplicable.

### Políticas de escalado multi-cluster

- **STANDARD:** prioriza responder a la demanda y reducir la espera cuando aumenta la concurrencia.
- **ECONOMY:** intenta utilizar mejor los clusters existentes antes de añadir capacidad, aceptando más espera cuando corresponda.

La elección depende del equilibrio entre latencia/concurrencia y costo; no es una política de optimización de SQL.

### Configuraciones y costo

- **AUTO_SUSPEND:** suspende el warehouse tras un periodo sin actividad y evita pagar por cómputo ocioso.
- **AUTO_RESUME:** permite que el warehouse se reactive cuando llega trabajo.
- El cómputo del warehouse se factura según tamaño, tiempo activo y cantidad de clusters; el inicio tiene un mínimo de facturación y luego el consumo se calcula por segundo. No hay un costo horario único para todos los warehouses.
- Al suspenderse, se pierde la caché local del warehouse. Decide el tiempo de suspensión considerando tanto el costo como el posible efecto de volver a calentar la caché.
- Separar warehouses por equipos o tipos de carga puede ayudar a gestionar concurrencia, rendimiento y costos.

### Créditos, tamaños y multi-cluster

Para un **warehouse estándar Gen1**, la tabla de referencia tradicional de créditos por hora por cluster es:

| Tamaño | XS | S | M | L | XL | 2XL | 3XL | 4XL | 5XL | 6XL |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Créditos/hora | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 |

Cada tamaño duplica aproximadamente los recursos y créditos del anterior. Esta tabla no se debe aplicar automáticamente a Gen2 ni a Snowpark-optimized; usa la tarifa vigente del tipo, generación y región. Como estimación, créditos = tarifa por cluster × clusters activos × tiempo activo en horas. Por ejemplo, un warehouse Gen1 `LARGE` activo media hora consume aproximadamente 8 × 0,5 = 4 créditos, sin contar otros componentes facturables.

Cada reanudación tiene un mínimo de facturación de 60 segundos; después, el cómputo del warehouse se mide por segundo. El período inactivo hasta que actúa `AUTO_SUSPEND` sigue siendo tiempo activo facturable.

Los warehouses multi-cluster requieren Enterprise o superior. Con `MIN_CLUSTER_COUNT = MAX_CLUSTER_COUNT`, el modo maximized mantiene todos esos clusters activos mientras el warehouse está activo. Con `MIN_CLUSTER_COUNT < MAX_CLUSTER_COUNT`, el modo auto-scale agrega o quita clusters según la carga:

- **STANDARD** prioriza atender la concurrencia y reducir colas.
- **ECONOMY** intenta usar mejor los clusters existentes antes de añadir capacidad, favoreciendo el ahorro sobre la latencia.

Como regla mnemotécnica, ECONOMY espera una demanda que justifique el cluster durante varios minutos (aproximadamente seis en los ejemplos de estudio); no trates ese valor como un temporizador exacto garantizado.

`MAX_CONCURRENCY_LEVEL` controla la concurrencia por cluster. `STATEMENT_TIMEOUT_IN_SECONDS` limita la duración de la consulta y `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` cuánto puede esperar en cola. Aumentar el tamaño del warehouse no es lo mismo que añadir clusters: el primero ayuda a consultas individuales que necesitan más recursos; multi-cluster ayuda principalmente a atender más consultas simultáneas. Un tiempo alto de `QUEUED_PROVISIONING_TIME` apunta a aprovisionamiento o reanudación, no necesariamente a falta de concurrencia.

### SQL para crear y ajustar un warehouse

```sql
USE ROLE MY_ROLE;

CREATE WAREHOUSE IF NOT EXISTS MY_WH
  WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

USE WAREHOUSE MY_WH;

ALTER WAREHOUSE MY_WH SET WAREHOUSE_SIZE = MEDIUM;
```

- `WAREHOUSE_SIZE` elige la capacidad de cada cluster; aumentar el tamaño es escalado vertical.
- `AUTO_SUSPEND = 60` es un ejemplo de suspensión tras 60 segundos de inactividad, no un valor obligatorio para todos los casos.
- `AUTO_RESUME = TRUE` permite reanudarlo cuando llega trabajo; `INITIALLY_SUSPENDED` evita que empiece a consumir cómputo al crearlo.
- `USE WAREHOUSE` selecciona el warehouse para las consultas de la sesión. El warehouse debe existir y el rol activo debe tener los permisos necesarios.
- En un warehouse multi-cluster, `MIN_CLUSTER_COUNT` y `MAX_CLUSTER_COUNT` definen el rango de clusters y `SCALING_POLICY` el comportamiento ante concurrencia. No cambian el tamaño de cada cluster.

El cambio de generación anotado se expresa así; está sujeto a que Gen2 esté disponible para el warehouse y en la región:

```sql
ALTER WAREHOUSE MY_WH SET GENERATION = '2';
```

Snowpark-optimized prioriza memoria por nodo para cargas de Snowpark/ML que realmente la necesiten; no es una mejora automática para SQL tradicional. Reconoce el patrón de configuración, pero confirma los valores admitidos por región y tipo de warehouse:

```sql
CREATE WAREHOUSE ML_WH
  WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED'
  WAREHOUSE_SIZE = MEDIUM
  RESOURCE_CONSTRAINT = MEMORY_16X;
```

Al cambiar el tamaño de un warehouse, las consultas que ya están ejecutándose continúan con los recursos con los que comenzaron; las consultas nuevas o en cola pueden usar el tamaño nuevo. Por eso, un resize no implica que una consulta en curso se acelere retroactivamente.

### Elegir según la carga

| Escenario | Decisión inicial |
|---|---|
| Consultas ad hoc o exploración | Warehouse estándar pequeño; ajustar según latencia y consumo observados. |
| Carga de datos | Dimensionar según volumen y ventana de carga; el tamaño afecta el tiempo y el costo. |
| BI con muchos usuarios y colas | Considerar multi-cluster para concurrencia; revisar política y límites de clusters. |
| Consultas individuales complejas | Probar un tamaño mayor (escalado vertical) y comparar tiempos/costo. |
| Python/ML con alta presión de memoria | Evaluar Snowpark-optimized y validar con la carga real. |

**Matriz rápida de diagnóstico:** una consulta individual con spilling puede beneficiarse de escalar verticalmente; colas por muchos usuarios pueden justificar multi-cluster; consultas muy selectivas por igualdad pueden beneficiarse de Search Optimization; y una agregación costosa que se repite sobre datos relativamente estables puede ser candidata a una vista materializada. Compara siempre el costo de la optimización con el patrón real de consultas.

**Ejemplo de warehouse multi-cluster para estudiar la sintaxis:**

```sql
CREATE WAREHOUSE BI_WH
  WAREHOUSE_SIZE = LARGE
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 5
  SCALING_POLICY = STANDARD
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE;
```

`LARGE` y un máximo de cinco clusters no bastan para calcular un costo fijo. El consumo depende del tipo/generación, el tamaño, el tiempo activo y los clusters que efectivamente se ejecutan; se cobra con un mínimo al iniciar y luego por segundo. Adapta límites y tamaño al patrón de uso, la latencia objetivo y el presupuesto.

---

## 1.5 Conceptos de almacenamiento

### Microparticiones y pruning

- Snowflake divide automáticamente los datos en **microparticiones** comprimidas y columnares al cargarlos. Los apuntes usan como referencia aproximada **50–500 MB sin comprimir**.
- Snowflake mantiene metadatos por micropartición, como valores **mínimos y máximos**, número de filas, conteos de valores distintos y de valores `NULL`, junto con otras estadísticas.
- Al filtrar una consulta, Snowflake compara sus predicados con los metadatos y puede descartar microparticiones cuyo rango no puede contener resultados. Esto es **micro-partition pruning**.
- Mejor pruning puede reducir la cantidad de datos leídos; no requiere que el usuario administre manualmente cada micropartición.
- Las microparticiones son inmutables: un `UPDATE`, `DELETE` o `MERGE` produce nuevas versiones de los datos en vez de editar una micropartición en el lugar. Las versiones anteriores pueden permanecer disponibles durante la retención de Time Travel/Fail-safe correspondiente.

**Ejemplo mental:** si una micropartición tiene `ORDER_DATE` desde el 1 al 7 de enero, una consulta para fechas de marzo no necesita leerla. Snowflake puede omitirla a partir de metadata. Si el orden de carga mezcla fechas de muchos meses en las mismas microparticiones, ese filtro puede descartar menos datos.

```sql
SELECT SUM(AMOUNT)
FROM SALES_DB.PUBLIC.ORDERS
WHERE ORDER_DATE >= '2026-03-01'
  AND ORDER_DATE <  '2026-04-01';
```

La consulta no elige microparticiones explícitamente: el motor usa la metadata automáticamente. Los conteos de distintos/`NULL` son estadísticas que Snowflake puede usar en optimización; para el examen, el concepto central es que la metadata permite pruning y reducir lecturas.

### Clustering

Clustering describe cómo se agrupan/ordenan los datos en relación con columnas. Snowflake mantiene clustering natural durante la carga; una clave o servicio de clustering puede ser útil si las consultas repetidas muestran pruning deficiente.

**No memorices un umbral de tamaño fijo** (por ejemplo, “más de 1 TB”) como requisito. La decisión debe basarse en el patrón de filtros, el estado del clustering y el beneficio esperado frente al costo de mantenimiento.

Search Optimization es una capacidad distinta del clustering: puede ayudar a ciertos patrones de búsqueda selectiva, pero agrega estructuras y costo. No la presentes como una función automática ni como sinónimo de clustering.

Ejemplo de Search Optimization para búsquedas por igualdad:

```sql
ALTER TABLE MY_DB.SANDBOX.CUSTOMERS
  ADD SEARCH OPTIMIZATION ON EQUALITY(CUSTOMER_ID);
```

Esto configura una optimización para búsquedas selectivas sobre `CUSTOMER_ID`; no ordena la tabla ni sustituye una estrategia de clustering. Evalúa su costo y beneficio para las consultas reales.

### Tipos de tablas y vistas

| Objeto | Idea principal |
|---|---|
| **Permanent table** | Tabla persistente estándar. |
| **Transient table** | Tabla persistente sin las mismas características de recuperación que una permanent; suele usarse para datos transitorios. |
| **Temporary table** | Tabla disponible durante la sesión que la crea. |
| **External table** | Expone datos que permanecen en almacenamiento externo. |
| **Apache Iceberg table** | Tabla basada en el formato abierto Apache Iceberg, con consideraciones de administración/almacenamiento distintas de una tabla estándar. |
| **Dynamic table** | Define sus datos mediante una consulta y Snowflake los mantiene actualizados según la configuración de refresh. |
| **Standard view** | Guarda una definición de consulta, no una copia materializada de sus resultados. |
| **Materialized view** | Mantiene resultados materializados para acelerar consultas compatibles, con costo de almacenamiento/mantenimiento. |
| **Secure view** | Vista con protecciones adicionales para exponer datos/definiciones de forma controlada. |

### Retención y recuperación por tipo de tabla

| Tipo de tabla | Time Travel | Fail-safe | Persiste entre sesiones |
|---|---|---|---|
| **Permanente** | Normalmente de 0–1 día en Standard y configurable hasta 90 días en Enterprise o superior, según la cuenta/objeto. | 7 días, sujeto a las reglas de Snowflake. | Sí |
| **Transitoria** | Hasta 1 día. | No. | Sí |
| **Temporal** | Hasta 1 día. | No. | No; se elimina al terminar la sesión. |

Fail-safe no es consultable con `AT` o `BEFORE`; es una etapa de recuperación operada por Snowflake. El periodo efectivo depende de la edición, el objeto y la configuración. Al eliminar un objeto, la retención aplicable se determina según las propiedades vigentes en el momento de la eliminación; por eso cambiar después el parámetro del esquema no debe asumirse como una forma de acortar el historial ya retenido.

```sql
CREATE TRANSIENT TABLE STG_VENTAS (
  ID NUMBER,
  MONTO NUMBER
) DATA_RETENTION_TIME_IN_DAYS = 0;

SELECT *
FROM VENTAS AT (OFFSET => -3600);

UNDROP TABLE RAW.EVENTOS;
```

### Tablas externas e Iceberg

Una **external table** referencia archivos que permanecen en almacenamiento externo; no permite DML como una tabla nativa. Puede exponer una columna `VALUE` de tipo `VARIANT` y metadatos como `METADATA$FILENAME`. Sus metadatos se pueden refrescar automáticamente con notificaciones compatibles o manualmente. Particionado y vistas materializadas pueden ayudar en patrones de consulta apropiados.

### Operaciones permitidas en tablas externas

Las tablas externas son objetos de consulta de solo lectura sobre archivos externos:

| Operación | Resultado en una tabla externa |
|---|---|
| `SELECT` | Permitido |
| `JOIN` | Permitido |
| `INSERT` | No permitido |
| `UPDATE` | No permitido |
| `DELETE FROM` | No permitido |
| `MERGE` | No permitido |
| `ALTER EXTERNAL TABLE` | Permitido para operaciones de metadata, por ejemplo `REFRESH`, `ADD/REMOVE FILES`, `SET AUTO_REFRESH` y administración de particiones. No modifica los datos de los archivos. |
| `ALTER TABLE ... RENAME TO` | Renombrar es una operación DDL sobre el objeto, no DML sobre los archivos; requiere los privilegios de ownership y creación correspondientes. No lo confundas con insertar o modificar filas. |

Una tabla externa no modifica los archivos del proveedor cloud ni permite cargar filas directamente en ellos. También se pueden agregar, renombrar o quitar columnas virtuales mediante las variantes compatibles de `ALTER TABLE`. Para transformar o persistir filas, consulta la tabla externa y escribe el resultado en una tabla nativa con `INSERT`, `CTAS` u otro proceso admisible.

Las **tablas Apache Iceberg** usan un formato abierto basado en Parquet y metadatos Iceberg. Con catálogo Snowflake, Snowflake administra los metadatos y ofrece capacidades de escritura/DML compatibles; con catálogo externo, el catálogo y las capacidades de escritura dependen de la integración y del tipo de catálogo. No memorices que todo catálogo externo es estrictamente de solo lectura: revisa la compatibilidad vigente del catálogo concreto.

### Clustering y materialización: detalles para decidir

Si una tabla grande se poda mal, `SYSTEM$CLUSTERING_INFORMATION` muestra información como `average_depth` y solapamientos; un `average_depth` alto puede indicar que muchos rangos se superponen y que el pruning es menos eficaz. Automatic Clustering es un servicio administrado que consume créditos serverless. Considera una clustering key principalmente para tablas grandes, consultadas con frecuencia y con patrones de filtrado repetidos; DML frecuente puede aumentar el costo de mantenimiento. Usa columnas y expresiones que reflejen los filtros reales, no una regla rígida de tamaño o cardinalidad.

#### Elegir columnas de clustering

- Recomendar una clave para una columna que se usa con frecuencia en filtros selectivos o predicados combinados.
- Tener cardinalidad muy baja o muy alta no elimina por sí solo una columna: revisar si las consultas realmente filtran por ella y cómo se distribuyen los datos.
- Una clave con varias columnas debe reflejar el orden habitual de los filtros y puede usar expresiones compatibles, como `TO_DATE(ts)`, cuando ese predicado representa mejor las consultas.
- Un `VARIANT` completo no es automáticamente una buena clustering key: si se filtra una ruta semiestructurada, puede evaluarse una expresión sobre esa ruta cuando sea compatible.
- No elegir una clave solo por tamaño de tabla o cardinalidad. Confirmar el beneficio con pruning, `SYSTEM$CLUSTERING_INFORMATION` y el costo de mantenimiento.

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('MI_DB.PUBLIC.LOGS', '(EVENT_DATE)');
ALTER TABLE MI_DB.PUBLIC.LOGS CLUSTER BY (TO_DATE(EVENT_TS));
```

Una vista materializada puede acelerar consultas repetidas y elegibles sobre una tabla base; tiene costo de almacenamiento/mantenimiento, usa cómputo administrado por Snowflake y, para este caso de examen, no admite `JOIN`. El optimizador puede usarla sin que se la nombre explícitamente en la consulta. No la confundas con una dynamic table: esta última admite pipelines declarativos más amplios y se refresca con el warehouse configurado según `TARGET_LAG`.

En un pipeline de dynamic tables, `TARGET_LAG = DOWNSTREAM` permite que una tabla intermedia se refresque según la necesidad de las tablas posteriores; una tabla final suele definir la meta de frescura temporal. Si ninguna tabla establece una meta temporal efectiva, no hay una frescura periódica objetivo para el pipeline. El refresco ejecuta cómputo con el warehouse configurado y no equivale a la actualización administrada de una vista materializada.

```sql
CREATE DYNAMIC TABLE DT_SILVER
  TARGET_LAG = DOWNSTREAM
  WAREHOUSE = ETL_WH
AS
SELECT * FROM DT_BRONZE;

CREATE DYNAMIC TABLE DT_GOLD
  TARGET_LAG = '30 minutes'
  WAREHOUSE = ETL_WH
AS
SELECT * FROM DT_SILVER;
```

La tabla final establece la meta temporal y las intermedias pueden heredar la necesidad de actualización del downstream. `TARGET_LAG` es una meta de frescura, no un cron exacto ni una promesa de ejecución a intervalos fijos.

| Opción | Cuándo encaja mejor |
|---|---|
| **Materialized view** | Reutilizar una consulta elegible, normalmente sobre una tabla, con mantenimiento administrado y posible reescritura automática de consultas. |
| **Dynamic table** | Mantener el resultado de una transformación declarativa, incluso con joins compatibles, según una meta de frescura. |
| **Stream + task** | Implementar lógica procedural o personalizada, como CDC/SCD, con control explícito sobre el procesamiento y la programación. |

Las **secure views** ocultan la definición SQL a roles no propietarios y aplican protecciones frente a ciertos canales indirectos de exposición. Se utilizan para compartir vistas de forma segura mediante Secure Data Sharing; no convierten los datos en una copia ni reemplazan la administración de grants.

**Separación de alcance:** Time Travel, Fail-safe, replicación, cloning y retención aparecen en `notes.md`, pero no son el núcleo de los objetivos de almacenamiento listados para el Dominio 1 en esta guía. Las sentencias de Time Travel y cloning se incluyen abajo como repaso complementario porque tus notas las relacionan con almacenamiento y ediciones. La replicación y recuperación por Fail-safe quedan fuera de este resumen.

### SQL mínimo para reconocer tipos de objetos

```sql
CREATE TABLE MY_DB.SANDBOX.CUSTOMERS (
  CUSTOMER_ID NUMBER,
  COUNTRY VARCHAR
);

CREATE TRANSIENT TABLE MY_DB.SANDBOX.WORK_CUSTOMERS (
  CUSTOMER_ID NUMBER,
  COUNTRY VARCHAR
);

CREATE TEMPORARY TABLE SESSION_CUSTOMERS (
  CUSTOMER_ID NUMBER,
  COUNTRY VARCHAR
);

CREATE VIEW MY_DB.SANDBOX.CUSTOMER_COUNTRIES AS
SELECT CUSTOMER_ID, COUNTRY
FROM MY_DB.SANDBOX.CUSTOMERS;

CREATE SECURE VIEW MY_DB.SANDBOX.SECURE_CUSTOMER_COUNTRIES AS
SELECT CUSTOMER_ID, COUNTRY
FROM MY_DB.SANDBOX.CUSTOMERS;
```

- Una tabla creada sin modificador es permanente por defecto; `TRANSIENT` y `TEMPORARY` cambian su persistencia y el alcance de su ciclo de vida.
- Una vista estándar guarda la consulta, no una copia independiente de sus filas.
- Una vista `SECURE` protege la definición y el acceso a la vista según las reglas de seguridad; no significa que la consulta devuelva datos cifrados de otra manera.
- Los objetos externos, Iceberg y dinámicos tienen requisitos/configuración adicionales; no son equivalentes a crear una tabla estándar.

Ejemplo de tabla dinámica basado en el patrón de tus notas:

```sql
CREATE OR REPLACE DYNAMIC TABLE MY_DB.SANDBOX.MONTHLY_REVENUE
  TARGET_LAG = '1 hour'
  WAREHOUSE = MY_WH
  REFRESH_MODE = AUTO
AS
SELECT
  DATE_TRUNC('MONTH', ORDER_TS)::DATE AS ORDER_MONTH,
  SUM(TOTAL_AMOUNT) AS REVENUE
FROM MY_DB.SANDBOX.ORDERS
GROUP BY ORDER_MONTH;
```

Una **dynamic table** declara el resultado deseado con un `SELECT`; Snowflake administra sus refrescos. `TARGET_LAG` expresa cuán actualizado se espera que esté el resultado, no una hora fija de ejecución ni una garantía absoluta de frescura. Un lag más corto puede requerir más refrescos y cómputo. El warehouse indicado proporciona el cómputo para refrescarla.

### SQL complementario: Time Travel y Zero-copy Cloning

```sql
-- Consultar una tabla tal como estaba en un momento anterior
SELECT *
FROM MY_DB.SANDBOX.ORDERS
AT (TIMESTAMP => '2026-11-04 12:00:00'::TIMESTAMP);

-- Recuperar una tabla eliminada, si sigue dentro de su periodo de retención
UNDROP TABLE MY_DB.SANDBOX.CUSTOMERS;

-- Crear una base a partir de otra sin copiar de inmediato todos sus datos
CREATE DATABASE DEV_DB CLONE PROD_DB;
```

- Time Travel permite consultar o recuperar estados anteriores solo mientras el objeto y su edición/configuración conserven ese historial.
- `UNDROP` recupera un objeto eliminado dentro del periodo disponible; no es lo mismo que consultar filas antiguas con `AT`/`BEFORE`.
- Un zero-copy clone comparte inicialmente el almacenamiento existente. Si el origen o el clon cambian, se almacena el contenido que diverge; no es una copia independiente completa desde el primer instante.
- **Fail-safe** es una etapa de recuperación posterior para ciertos datos persistentes, operada por Snowflake. No es una extensión consultable por el usuario con `AT` o `BEFORE`.

---

## 1.6 Desarrollo de aplicaciones de IA/ML

| Capacidad | Para qué sirve |
|---|---|
| **Snowflake Notebooks** | Entorno interactivo para explorar datos y desarrollar con SQL/Python dentro del flujo de trabajo de Snowflake. |
| **Streamlit in Snowflake** | Crear aplicaciones de datos interactivas con Python y ejecutarlas en Snowflake. |
| **Snowpark** | Escribir transformaciones/aplicaciones con APIs de lenguajes como Python, Java o Scala y ejecutar el trabajo cerca de los datos en Snowflake. |
| **Snowflake Cortex — AI SQL functions** | Usar capacidades de IA generativa/LLM desde funciones disponibles en Snowflake. |
| **Cortex Search** | Recuperar información relevante de contenido textual/no estructurado mediante búsqueda. |
| **Cortex Analyst** | Consultar datos estructurados con lenguaje natural apoyándose en un modelo semántico. |
| **Snowflake ML** | Desarrollar y usar capacidades de machine learning en la plataforma. |

**Distinciones útiles:** Snowpark es una interfaz de desarrollo y ejecución; no es un tipo de warehouse. Streamlit construye la interfaz de una aplicación; no reemplaza el almacenamiento ni el motor SQL. Cortex Search y Cortex Analyst atienden tipos de búsqueda distintos.

### Diferencia entre UDF SQL, UDF Snowpark y External Function

| Tipo | Cómo se implementa | Contexto de ejecución |
|---|---|---|
| **SQL UDF** | Se escribe directamente en SQL. | Lógica ejecutada dentro de Snowflake, normalmente sin una biblioteca externa. |
| **Snowpark UDF** | Se escribe en Python, Java o Scala mediante las API de Snowpark. | La función se registra y ejecuta dentro de Snowflake cerca de los datos. |
| **External Function** | Invoca un endpoint externo mediante una API integration. | Snowflake envía la solicitud a un servicio externo; no es una UDF ordinaria que contiene toda la lógica dentro de Snowflake. |

Una UDF Python que necesite acceder directamente a un endpoint externo debe usar una External Access Integration con network rules y secrets autorizados. No confundirlo con una External Function, cuyo patrón habitual usa una API integration.

La respuesta de un examen puede pedir el lenguaje más directo para la pregunta:

- Si la opción es **Python** y dice que se usará la **API de Snowpark**, es correcta.
- Python, Java y Scala pueden utilizarse para Snowpark UDFs.
- SQL también permite crear UDFs, pero no es la API de Snowpark.
- Una External Function no reemplaza una UDF Snowpark ni una API integration reemplaza la ejecución local de Python dentro de Snowflake.

### Snowpark y Snowflake ML

En Snowpark, las transformaciones de DataFrame suelen ser *lazy*: construir operaciones como `filter`, `select` o `join` no necesariamente las ejecuta de inmediato. Una acción como `collect()`, `count()` o escribir el resultado en una tabla inicia la ejecución. Las operaciones compatibles se traducen y ejecutan cerca de los datos en Snowflake; recuperar filas al cliente, por ejemplo con `collect()`, sí puede trasladar resultados fuera de la plataforma. Snowpark se ejecuta en warehouses compatibles; no es en sí un tipo de warehouse.

```python
df = (
    session.table("VENTAS")
    .filter(col("PAIS") == "AR")
    .group_by("REGION")
    .agg(sum_("MONTO"))
)
df.write.save_as_table("VENTAS_AR_POR_REGION", mode="overwrite")
```

Snowflake ML reúne capacidades que conviene distinguir: **Model Registry** para registrar/versionar modelos y sus métricas; **Feature Store** para administrar y reutilizar features; y APIs de modelado/inferencia para desarrollar y servir modelos dentro del entorno. Las funciones ML integradas (por ejemplo, pronóstico o detección de anomalías) permiten ciertos análisis desde SQL sin que el usuario implemente todo el entrenamiento. Los nombres, disponibilidad y sintaxis dependen de la oferta vigente.

### Roles de base de datos de Cortex

Snowflake ofrece database roles de sistema que pueden gobernar el acceso a capacidades de Cortex, entre ellos `SNOWFLAKE.CORTEX_USER` y `SNOWFLAKE.AI_FUNCTIONS_USER`. El alcance de cada rol y la disponibilidad/forma de otorgarlo dependen de la capacidad y de la configuración vigente de la cuenta.

Como son **database roles**, el patrón es otorgarlos a un **account role** y después asignar ese account role al usuario:

```sql
GRANT DATABASE ROLE SNOWFLAKE.AI_FUNCTIONS_USER
  TO ROLE AI_ANALYST;

GRANT ROLE AI_ANALYST
  TO USER PAULINO;
```

No se concede el database role directamente al usuario. Usa el rol más acotado que habilite la tarea y comprueba los grants reales: no asumas que `CORTEX_USER` está habilitado para todos ni que un solo rol cubre todos los servicios Cortex.

### Cortex: elegir la capacidad correcta

| Capacidad | Caso de uso |
|---|---|
| **AI SQL functions** | Generación, clasificación, sentimiento, extracción o traducción de texto, según la función habilitada. Algunas se cobran según el uso de tokens. |
| **Cortex Search** | Búsqueda híbrida/semántica sobre texto para recuperar fragmentos relevantes, por ejemplo para RAG. |
| **Cortex Analyst** | Convertir preguntas en lenguaje natural sobre datos estructurados en SQL, usando un modelo semántico. |
| **Search Optimization Service** | Acelerar patrones selectivos de consultas SQL, como búsquedas de igualdad; no es búsqueda semántica. |

**Atajo de examen:** Analyst trabaja con datos estructurados y genera SQL; Search recupera contenido textual relevante. Cortex Search no es un alias de Search Optimization. La disponibilidad de modelos, funciones, regiones y roles requeridos evoluciona; comprueba la documentación vigente en lugar de memorizar una lista cerrada de funciones.

Ejemplo esquemático de un servicio de búsqueda sobre una columna de texto:

```sql
CREATE CORTEX SEARCH SERVICE MANUALES_SEARCH
  ON CONTENIDO
  WAREHOUSE = WH_CORTEX
  TARGET_LAG = '1 hour'
AS
SELECT CONTENIDO
FROM MANUALES_CHUNKS;
```

El servicio crea y mantiene una capacidad de búsqueda para el contenido configurado; requiere los privilegios y recursos correspondientes. Confirma la sintaxis vigente y las opciones de atributos/filtros para la versión de Cortex disponible en la cuenta.

### Preparación previa de servicios y objetos

Varias funcionalidades no están listas únicamente por existir en la cuenta: necesitan que se creen o configuren sus recursos antes de usarse.

| Funcionalidad | Preparación previa |
|---|---|
| **Data Clean Room** | Crear el room, preparar los datos y políticas, configurar participantes y aprobar las plantillas de análisis. |
| **Secure Data Sharing** | Crear el share, añadir objetos y preparar secure views o políticas cuando se requiera. |
| **Listings / Marketplace** | Preparar datos, metadatos, términos, visibilidad y tipo de acceso; configurar auto-fulfillment si atraviesa regiones o nubes. |
| **Cortex Search** | Crear el search service sobre texto y mantener actualizado el índice/servicio según el lag configurado. |
| **Cortex Analyst** | Crear y mantener un modelo o vista semántica con tablas, relaciones, métricas y descripciones. |
| **Dynamic Tables** | Definir la consulta, el warehouse y el `TARGET_LAG`. |
| **Streams** | Crear el stream sobre la tabla y habilitar change tracking cuando corresponda. |
| **Tasks** | Crear la programación o dependencia y configurar warehouse propio o serverless. |
| **External Tables** | Crear stage, integración o credenciales y definir el formato de archivo. |
| **Native Apps** | Preparar application package, manifest, setup script, versiones y permisos; distribuir mediante listing si se publica a terceros. |
| **Replicación / failover** | Crear los grupos, configurar cuentas permitidas y las frecuencias o procedimientos de promoción. |

### Permisos por servicio y funcionalidad

| Funcionalidad | Permisos o roles principales |
|---|---|
| **Warehouse** | `USAGE` para usarlo; `OPERATE` para reanudar/suspender; `MODIFY` para cambiarlo; `MONITOR` para inspeccionar carga. |
| **Tabla, vista o base de datos** | `USAGE` en la database y el schema, y `SELECT`/`INSERT`/`UPDATE`/`DELETE` según la operación. |
| **Dynamic table** | `CREATE DYNAMIC TABLE` en el schema, acceso de lectura a objetos origen y `USAGE` sobre el warehouse usado. |
| **Stream** | `CREATE STREAM` en el schema, acceso al objeto base y change tracking activado sobre él. |
| **UDF / stored procedure** | `CREATE FUNCTION` o `CREATE PROCEDURE` en el schema; privilegios sobre objetos accedidos por su código y warehouse si aplica. |
| **Snowpark** | Privilegios sobre tablas y schemas, warehouse con `USAGE` y privilegios para stages o paquetes según el workflow. |
| **Cortex Analyst** | Rol habilitado para Cortex, acceso a los objetos consultados y una vista semántica preparada con permisos adecuados. |
| **Cortex Search** | `CREATE CORTEX SEARCH SERVICE` en el schema y permisos sobre el texto/base de datos y el warehouse usado. |
| **Snowflake ML / Model Registry** | Permisos de creación y acceso a modelos, schemas, stages o warehouses según el workflow. |
| **Streamlit in Snowflake** | `CREATE STREAMLIT` en el schema y permisos sobre los objetos o secrets utilizados por la app. |
| **SPCS / compute pool** | Privilegios de `CREATE COMPUTE POOL`/servicios e imágenes; dependen del runtime y las integraciones. |

### SQL de ejemplo para funciones de Cortex

Tus notas nombran las funciones de IA SQL (`AI_SENTIMENT`, `AI_EXTRACT`, entre otras). Este ejemplo muestra su uso sobre una columna de texto:

```sql
WITH enriched AS (
  SELECT
    COMMENT,
    AI_SENTIMENT(COMMENT) AS SENTIMENT,
    AI_EXTRACT(
      COMMENT,
      ['product_mentioned', 'issue_type']
    ) AS DETAILS
  FROM MY_DB.SANDBOX.FEEDBACK
  WHERE COMMENT IS NOT NULL
)
SELECT
  COMMENT,
  SENTIMENT,
  DETAILS:response:product_mentioned::STRING AS PRODUCT_MENTIONED,
  DETAILS:response:issue_type::STRING AS ISSUE_TYPE
FROM enriched;
```

`AI_SENTIMENT` analiza el tono del texto. `AI_EXTRACT` intenta devolver campos estructurados definidos por sus nombres; el resultado es un objeto y los valores se leen con notación de ruta (`:`) y una conversión de tipo (`::STRING`). La extracción depende de la información presente y puede devolver valores vacíos o imprecisos, por lo que hay que revisar ejemplos y resultados. El acceso a Cortex también depende de los permisos y de la disponibilidad de la función en la cuenta/región.

### Streamlit y Notebooks

Las aplicaciones de **Streamlit in Snowflake** se ejecutan con el contexto de privilegios asociado a la aplicación (habitualmente *owner's rights*); revisa los derechos aplicables para la modalidad de ejecución y evita asumir que cada visitante opera con sus grants personales. El acceso a la app se administra con privilegios sobre el objeto, por ejemplo `USAGE`, además de los requisitos de ejecución.

Snowflake Notebooks permite trabajar con celdas SQL, Python y Markdown. Según la configuración y disponibilidad de la cuenta, pueden usar un runtime sobre warehouse o un container runtime de Snowpark Container Services; los compute pools/SPCS no son warehouses SQL tradicionales.

---

## Temas complementarios (no son el foco principal del Dominio 1)

Estos conceptos aparecen en tus apuntes y ayudan a conectar la arquitectura con otros dominios. Repásalos después de los objetivos oficiales 1.1–1.6; **data sharing/Marketplace pertenece principalmente a colaboración de datos**, y los formatos/ingesta se evalúan principalmente en carga y descarga.

### Marketplace y Zero-copy Data Sharing

- **Snowflake Marketplace:** catálogo para encontrar y acceder a ofertas de datos y otros productos; también existen listings privados para destinatarios invitados. La disponibilidad y el precio dependen del listing.
- **Data sharing:** el proveedor publica de forma controlada un share; el consumidor crea una base de datos a partir de ese share. El consumidor consulta los objetos compartidos sin que Snowflake copie los datos compartidos a su almacenamiento.
- **Datos actuales:** el consumidor ve las actualizaciones que publica el proveedor cuando consulta el share; no es una extracción programada del consumidor. La disponibilidad sigue estando bajo el control del proveedor.
- La base compartida es de solo lectura para el consumidor. El proveedor define qué comparte; el consumidor administra qué roles locales pueden acceder.

```sql
-- Lado proveedor: el proveedor publica un share.
CREATE SHARE PARTNER_SHARE;
GRANT USAGE ON DATABASE PROVIDER_DB TO SHARE PARTNER_SHARE;
GRANT USAGE ON SCHEMA PROVIDER_DB.PUBLIC TO SHARE PARTNER_SHARE;
GRANT SELECT ON TABLE PROVIDER_DB.PUBLIC.CATALOG TO SHARE PARTNER_SHARE;

-- Lado consumidor: crear la base desde el share recibido.
CREATE DATABASE SHARED_CATALOG
  FROM SHARE PROVIDER_ACCOUNT.PARTNER_SHARE;

-- Dar acceso de lectura del share a un rol local.
GRANT IMPORTED PRIVILEGES ON DATABASE SHARED_CATALOG
  TO ROLE ANALYST;
```

Los pasos y grants del proveedor para poner el share a disposición de una cuenta consumidora dependen de si es un share directo, un listing o una configuración por regiones. El ejemplo ilustra el principio, no un workflow de Marketplace completo. El consumidor no puede modificar las tablas compartidas ni conceder grants de tabla ordinarios sobre sus objetos como si fueran locales.

**No confundir con Zero-copy Cloning:** el sharing expone objetos que mantiene el proveedor; un clone crea objetos clonados en el entorno propio y puede divergir con cambios posteriores. Ambos evitan copiar físicamente todos los datos al inicio, pero resuelven necesidades distintas.

**Alternativas relacionadas según la necesidad de colaboración:**

| Necesidad | Preparación de Snowflake |
|---|---|
| Compartir datos sin copiarlos | **Secure Data Sharing** con tablas o **secure views** |
| Distribuir datos con metadatos, solicitudes o monetización | **Listing** privado, público o interno |
| Consultar datos de otra región o nube sin configurar replicación manual | **Listing** con **Cross-Cloud Auto-Fulfillment** |
| Analizar datos de varios participantes sin revelar filas individuales | **Data Clean Room** |
| Preparar un dataset actualizado antes de compartirlo | **Dynamic table** o pipeline de streams/tasks |

Para filtrar datos por cuenta consumidora, la vía más habitual es una secure view que compare `CURRENT_ACCOUNT()` con la cuenta autorizada. Las row access y masking policies pueden reforzar el acceso, pero no sustituyen el mecanismo de compartir ni hacen visible el dato al proveedor del otro participante.

### Datos estructurados, semiestructurados y no estructurados

| Tipo | Qué significa | Ejemplos |
|---|---|---|
| **Structured** | Esquema tabular definido con columnas y tipos. | Tablas relacionales con `NUMBER`, `VARCHAR`, fechas y booleanos. |
| **Semi-structured** | Estructura anidada o flexible que puede representarse en tipos Snowflake y consultarse con rutas. | JSON, XML, Avro; también datos de Parquet u ORC según el flujo y el formato de tabla. `VARIANT`, `OBJECT` y `ARRAY` son tipos de Snowflake para trabajar con estos datos. |
| **Unstructured** | Contenido que no se representa naturalmente como filas y columnas simples. | PDFs, imágenes, audio y video; los archivos suelen residir en stages y se leen/procesan con herramientas compatibles. |

Ejemplo de extracción de campos desde una columna `VARIANT` que contiene JSON:

```sql
SELECT
  RAW:EVENT_TYPE::STRING AS EVENT_TYPE,
  RAW:CUSTOMER:ID::NUMBER AS CUSTOMER_ID
FROM EVENTS;
```

`:` navega por las claves/paths del objeto semiestructurado; `::STRING` o `::NUMBER` convierte el valor extraído al tipo SQL esperado. Si una clave no existe o no se puede convertir, el resultado puede ser `NULL` o producir un error según la expresión/conversión.

Los archivos no estructurados se colocan en un **stage** interno o externo; el stage es una ubicación de archivos, no una columna `VARIANT` ni una tabla por sí mismo. Para analizar su contenido se requiere el mecanismo de carga o las funciones de procesamiento apropiadas.

### CoCo y CoWork

| Herramienta | Uso orientativo |
|---|---|
| **CoCo / Cortex Code** | Asistencia a usuarios técnicos para generar, explicar y depurar SQL/código. Revisa y valida siempre el resultado antes de ejecutarlo. |
| **CoWork** | Interfaz de lenguaje natural orientada a explorar datos y generar análisis para usuarios de negocio, con capacidades subyacentes que seleccionan herramientas según la configuración disponible. |

Son conceptos de producto útiles para reconocer, pero la guía del Dominio 1 no exige estudiar en profundidad cada flujo o nombre de skill.

## Errores frecuentes y precisiones de estos apuntes

1. **Storage y compute no son lo mismo:** los warehouses consumen cómputo; los datos persistentes están en la capa de almacenamiento.
2. **Escalar para concurrencia no es lo mismo que acelerar una consulta:** multi-cluster atiende mejor a varios usuarios; aumentar tamaño ayuda a una carga que necesita más recursos.
3. **Las cachés no son intercambiables:** suspender un warehouse elimina su caché local, no convierte el result cache en una caché de warehouse.
4. **No existe una regla universal de “1 TB para clustering”:** usa evidencia del patrón de consulta y del pruning.
5. **No uses una tarifa por hora fija:** el consumo depende del warehouse, su tamaño, tiempo activo y clusters.
6. **Las capacidades por edición y los detalles de producto cambian:** aprende el patrón de Standard/Enterprise/Business Critical y confirma el detalle en la guía aplicable.
7. **No mezcles dominios:** los apuntes también contienen seguridad/RBAC, Time Travel, Fail-safe, recuperación, replicación y objetos avanzados. Son temas válidos para SnowPro Core, pero no sustituyen los objetivos 1.1–1.6 aquí resumidos.
8. **`TARGET_LAG` no es un cron exacto:** define una meta de frescura para una dynamic table; no significa “ejecutar exactamente cada hora”.
9. **La variable `$COUNTRY` no es un parámetro de warehouse:** `SET COUNTRY = 'AR'` crea una variable de sesión; `AUTO_SUSPEND` es una propiedad de configuración del warehouse.
10. **Los nombres de campos extraídos por IA son una solicitud, no una garantía:** define campos claros y valida la respuesta estructurada antes de usarla como dato confiable.

## Repaso rápido

- **Cachés:** la caché local del warehouse se pierde al suspenderlo; el result cache puede responder sin warehouse si sigue siendo reutilizable; la metadata contribuye al pruning y puede resolver algunas consultas sencillas.
- **Costo:** distingue warehouse compute de Cloud Services; recuerda el ajuste diario del 10% para Cloud Services y que Gen1 tiene una tabla de créditos por tamaño distinta de Gen2/Snowpark-optimized.
- **Warehouse adecuado:** warehouse más grande para una consulta individual limitada por recursos; multi-cluster para concurrencia; Snowpark-optimized para cargas con alta demanda de memoria.
- **Almacenamiento:** las microparticiones son inmutables; clustering puede mejorar pruning, pero Automatic Clustering tiene costo; una vista materializada y una dynamic table resuelven necesidades distintas.
- **Objetos:** Time Travel no es Fail-safe; una secuencia puede tener huecos; el stream avanza al consumirse con DML confirmado, no por un `SELECT`.
- **IA:** Cortex Analyst convierte preguntas sobre datos estructurados en SQL; Cortex Search recupera contenido textual; Search Optimization acelera patrones selectivos de SQL y no es una búsqueda semántica.
- **Pregunta de recuerdo:** ¿qué capa administra la autenticación y los metadatos, y cuál ejecuta SQL?
  - **Respuesta esperada:** Cloud Services administra autenticación/metadatos y coordinación; Compute (virtual warehouse) ejecuta SQL.
- **Pregunta de aplicación:** un equipo ve colas porque muchos usuarios ejecutan dashboards al mismo tiempo. ¿Qué evaluarías primero: un warehouse más grande o multi-cluster?
  - **Respuesta esperada:** evaluar multi-cluster para escalar concurrencia; aumentar tamaño si la evidencia indica que las consultas individuales necesitan más cómputo.
- **Pregunta de aplicación:** una consulta filtra repetidamente una tabla grande, pero lee muchas microparticiones. ¿Qué revisarías antes de añadir clustering?
  - **Respuesta esperada:** filtros, metadatos/pruning y clustering observado; estimar el beneficio frente al costo. No decidir solo por el tamaño de la tabla.

## Fuentes integradas

- [Guía de estudio SnowPro Core C03 (PDF)](./SnowProCoreStudyGuideC03_ESP%20(1).pdf)
- [Resumen snowflake- linkedin (DOCX)](./snowflake-%20linkedin.docx)
- [notes.md](./notes.md)
- Complemento del Dominio 1: material proporcionado en `Pasted text #1.txt`.



| 15 | **B, D** | Las vistas seguras ocultan la definición y desactivan optimizaciones que podrían exponer datos. Son las vistas que **sí** se pueden compartir, y no cifran nada aparte. |
| 16 | **A, E** | Los DataFrames de Snowpark son *lazy*: `filter`, `select` y `join` solo arman el plan. Las acciones (`collect`, `save_as_table`, `show`, `count`) lo ejecutan. |
| 18 | **B** | `AI_FILTER` evalúa una condición en lenguaje natural y devuelve TRUE/FALSE, por eso se usa en el `WHERE`. `AI_CLASSIFY` requiere categorías y `AI_AGG` es una función de agregación. |
| 20 | **B** | Con owner's rights el procedimiento se aísla del contexto de quien lo llama, incluidas sus variables de sesión. Con `EXECUTE AS CALLER` (o pasando el valor como argumento) funciona. |
| 21 | **B, C, E** | `PUT` y `GET` funcionan solo con stages **internos**, se ejecutan desde clientes (CLI, SnowSQL, drivers) y nunca desde las hojas de trabajo de Snowsight, sin importar el rol. `PUT` comprime con gzip por defecto. |
| 23 | **B** | Snowflake CLI lee el proyecto `snowflake.yml` y despliega con `snow streamlit deploy`; `-c` elige la conexión de `config.toml`. SnowSQL es legacy y SnowCD solo diagnostica la red. |
| 29 | **A** | Una vista materializada **siempre** devuelve datos actuales: si el refresco va atrasado, completa el resultado con la tabla base. Una dynamic table puede estar desactualizada hasta su `TARGET_LAG`. |
| 30 | **B, D** | Iceberg gestionado por Snowflake requiere un **external volume**, guarda Parquet + metadatos Iceberg en tu bucket (otros motores lo pueden leer) y se consulta con SQL normal. |
COMANDOS STREAMLIT
Cortex Search es para texto no estructurado. |
INVOCAR MODELO DE ML | 33 | **C** | `MODEL(<modelo>, <versión>)!<método>` invoca una versión concreta. `modelo!PREDICT` usa la versión por defecto. |
| 35 | **D** | La GPU y los paquetes de `pip` arbitrarios requieren el **container runtime** sobre un compute pool (SPCS). Los warehouses no tienen GPU. |
| 37 | **B** | Una UDTF se invoca en el `FROM` con `TABLE(...)`, normalmente con un join lateral implícito con la tabla origen. |
| 51 | **C, E** | Una dynamic table usa **su warehouse**; una vista materializada usa **cómputo serverless**. Es una distinción clásica. |
| 52 | **B** | `snow sql -f <archivo> -c <conexión>` ejecuta un archivo SQL. `snow object` gestiona objetos y `snowcd` solo diagnostica la red. |
| 54 | **D** | El patrón RAG en Snowflake es: extraer el texto, dividirlo en fragmentos, indexar con **Cortex Search** y generar la respuesta con **AI_COMPLETE**. Cortex Analyst es para datos estructurados. |
| 55 | **C** | Entrenar es un proceso de un solo nodo, con estado y que escribe resultados: corresponde a un **stored procedure** (se puede invocar desde un task), idealmente en un warehouse Snowpark-optimized por la memoria. Una UDF se ejecuta fila por fila o por lotes, sin control del proceso. |
Si eliminas un esquema o una base de datos, los objetos hijos se retienen el mismo tiempo que el contenedor eliminado, aunque tengan una retención explícita distinta. Para respetar la de cada tabla, elimínalas antes de eliminar el contenedor.
| 65 | **B** | ✅ Verificado en la documentación: al eliminar un esquema, las tablas hijas se retienen el mismo tiempo que el esquema y no se respeta su retención explícita. A los 10 días, dentro de los 30, el `UNDROP` restaura todo. |
METERING_DAILY_HISTORY` muestra 40 créditos diarios de Cloud Services.
| 74 | **B, D** | El reclustering reescribe particiones (que son inmutables): las versiones anteriores ocupan Time Travel y Fail-safe. Es serverless y la tabla sigue disponible mientras tanto. |
| 76 | **D** | Las tablas externas admiten streams `INSERT_ONLY`. `APPEND_ONLY` es para tablas estándar. |
| 77 | **B** | `to_pandas()` y `collect()` **traen los datos al cliente**. Hay que transformar con Snowpark (push-down) y traer solo el resultado reducido. |

Sí. Si venís del mundo de datos tradicional, podés pensar que un Feature Store es una especie de "repositorio central de variables para Machine Learning".

La palabra feature en ML significa una variable de entrada que usa un modelo.

Snowflake no permite cambiar el tipo de una tabla con ALTER TABLE.

A. `REFRESH_MODE`: con `INCREMENTAL` (cuando la consulta lo admite), solo se procesan los cambios desde el último refresco, en lugar de un `FULL` que recalcula todo. en dynamic table

C. Otorgar al recurso compartido `REFERENCE_USAGE` sobre `ref_db` (`GRANT REFERENCE_USAGE ON DATABASE ref_db TO SHARE s_ventas;`), lo que permite que una vista segura compartida haga referencia a objetos de otra base de datos.

¿Qué tres objetos se pueden agregar directamente a un recurso compartido?

A. Una tabla

B. Una vista segura

D. Una UDF segura

B. Publicar un listado con Cross-Cloud Auto-Fulfillment, para que Snowflake replique automáticamente los datos a las regiones donde hay consumidores.

D. Como el proveedor paga el cómputo de las cuentas de lector, conviene crear almacenes virtuales pequeños con `AUTO_SUSPEND` bajo y asignarles monitores de recursos con cuotas y `SUSPEND`.

B. El proveedor paga la replicación (cómputo y transferencia) y el almacenamiento en cada región, y define la frecuencia de actualización de los datos replicados.

Los warehouses Gen2 **no están disponibles** en los tamaños X5LARGE y X6LARGE.

Snowflake Feature Store: permite definir una vez las entidades y las feature views, mantenerlas actualizadas y reutilizarlas de forma consistente en entrenamiento e inferencia.


La función de ML FORECAST (por ejemplo, CREATE SNOWFLAKE.ML.FORECAST ... y después llamar a su método de pronóstico), que entrena y pronostica sin escribir código de ML.