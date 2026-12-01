# Snowflake SnowPro Core — Módulo 5
## Resumen integrado: protección de datos, colaboración y distribución

### Cuenta de laboratorio
- URL: https://mwb53626.snowflakecomputing.com
- Usuario: `LEARNER`

## 5.1 Protección de datos
### Alta disponibilidad, replicación y recuperación no son lo mismo
Snowflake mantiene redundancia de servicio dentro de una región. Eso ayuda a la disponibilidad de la plataforma, pero **no equivale a tener una copia de recuperación ante desastre en otra región**. Para continuidad entre cuentas/regiones se diseñan mecanismos de replicación y, si se requiere, failover.

| Mecanismo | Para qué sirve | Idea clave |
| Alta disponibilidad regional | Resiliencia de infraestructura dentro de una región. | Gestionada por Snowflake; no sustituye un plan regional de DR. |
| Time Travel / `UNDROP` | Consultar o recuperar estados históricos dentro de la retención. | Recuperación de datos a nivel de objeto. |
| Fail-safe | Protección de último recurso para objetos permanentes. | Recuperación gestionada por soporte, no una herramienta de autoservicio ni un plan de DR. |
| Replication group | Mantener una réplica secundaria, normalmente de solo lectura. | La réplica no se convierte en primaria sin una acción de failover. |
| Failover group | Continuidad entre cuentas autorizadas. | Permite promover la secundaria según la configuración y los permisos. |

Los detalles de regiones, nubes, ediciones, objetos replicables y costos dependen de la configuración vigente. La guía consultada asocia los failover groups con Business Critical o superior; valida ese requisito antes de diseñar el DR.

### Elección de edición y continuidad

- La edición pertenece a la cuenta completa. No se selecciona por warehouse, database, usuario o esquema.
- Cambiar de edición puede habilitar o deshabilitar funcionalidades sin cambiar automáticamente la región o el proveedor cloud.
- Antes de bajar de edición, identifica dependencias de Time Travel extendido, multi-cluster, vistas materializadas, SOS, QAS, masking/row access, failover groups, PrivateLink o Tri-Secret Secure.
- **Business Critical** puede restringir el uso compartido con cuentas de edición inferior; el proveedor puede desactivar esa restricción solo con el permiso y la configuración adecuados.
- **VPS** ofrece aislamiento dedicado y no debe confundirse con Enterprise o Business Critical: confirma disponibilidad, operación y contrato en la cuenta.
- La edición no fija un límite mensual universal de créditos ni un máximo fijo de TB. El consumo se controla con warehouses, recursos serverless, réplicas, Time Travel/Fail-safe y herramientas administrativas como resource monitors y budgets.

Snowflake cifra los datos almacenados en su plataforma; para un **external stage**, también hay que considerar la configuración y las claves de cifrado del proveedor cloud. El cifrado protege los datos, pero no sustituye los controles de acceso, Time Travel ni la planificación de recuperación.

### Time Travel: valores exactos
| Tipo de objeto | Standard | Enterprise o superior | Fail-safe |
| **Tabla permanente** | 0 o 1 día (por defecto 1) | **0 a 90 días** (por defecto 1) | **7 días** |
| **Tabla transitoria** | 0 o 1 día | 0 o 1 día | **No tiene** |
| **Tabla temporal** | 0 o 1 día (o hasta que termine la sesión) | 0 o 1 día | **No tiene** |
| Base de datos o esquema | Igual que su tipo | Igual que su tipo | Según su tipo |

- **Parámetro:** `DATA_RETENTION_TIME_IN_DAYS`, heredado de cuenta → base de datos → esquema → tabla.
- **Piso a nivel de cuenta:** `MIN_DATA_RETENTION_TIME_IN_DAYS`. La retención efectiva es el **máximo** de ambos.
- Un valor configurado en un objeto más específico prevalece sobre el heredado, sujeto al mínimo impuesto por la cuenta. `SHOW PARAMETERS` ayuda a ver dónde se fijó un valor; `INFORMATION_SCHEMA` puede mostrar la retención efectiva de cada objeto.
- La retención se mide como una ventana móvil desde el cambio, no como días calendario.
- **Bajar la retención:** los datos que quedan fuera de la nueva retención **pasan a Fail-safe** (si el objeto es permanente) en la siguiente ejecución del proceso de mantenimiento.
- **Subir la retención:** solo se aplica a datos que **todavía están** en Time Travel. Lo que ya pasó a Fail-safe no vuelve.
- **Retención al eliminar un objeto:** se conserva **la que tenía al momento del DROP**. Cambiar después la del esquema o la base de datos no la afecta.

### Sintaxis completa de Time Travel
-- Por timestamp
SELECT * FROM ventas AT (TIMESTAMP => '2026-11-01 09:00:00'::TIMESTAMP_LTZ);

-- Por desfase en SEGUNDOS (negativo = hacia atrás)
SELECT * FROM ventas AT (OFFSET => -60*60*2);         -- hace 2 horas

-- Antes de una sentencia (por ejemplo, el DELETE erróneo)
SELECT * FROM ventas BEFORE (STATEMENT => '01b2c3d4-...');

-- Restaurar datos dentro de la misma tabla
INSERT INTO ventas
SELECT * FROM ventas BEFORE (STATEMENT => '01b2c3d4-...')
MINUS SELECT * FROM ventas;
-- Reemplazar la tabla por su estado anterior (con un clon)
CREATE OR REPLACE TABLE ventas CLONE ventas BEFORE (STATEMENT => '01b2c3d4-...');

- `AT` **incluye** los cambios hechos en ese instante; `BEFORE` los **excluye**.
- Si el punto pedido está fuera de la retención, la consulta **falla con un error**. No devuelve datos parciales.
- `OFFSET` está en **segundos**, no en minutos.

### UNDROP: reglas
SHOW TABLES HISTORY LIKE 'ventas' IN SCHEMA dw.public;   -- muestra también las versiones eliminadas (columna dropped_on)
UNDROP TABLE dw.public.ventas;

- **Restaura la versión eliminada más reciente** con ese nombre.
- **Falla si ya existe un objeto con el mismo nombre.**
- **Patrón para recuperar una versión eliminada más antigua:** renombrar la tabla actual y volver a hacer `UNDROP`.

-- Se eliminó "ventas" dos veces: el lunes (v1) y el martes (v2). Se quiere recuperar v1.
UNDROP TABLE ventas;                 -- recupera v2 (la más reciente)
ALTER TABLE ventas RENAME TO ventas_v2;
UNDROP TABLE ventas;                 -- ahora recupera v1

- Funciona con **tablas, esquemas, bases de datos**, y también con otros objetos, por ejemplo `UNDROP DYNAMIC TABLE`, `UNDROP ICEBERG TABLE` y otros según el tipo.
- **No sirve** para objetos que ya están en Fail-safe ni para tablas temporales después de que termina la sesión.
- Requiere el privilegio `OWNERSHIP` sobre el objeto eliminado y `CREATE` en el contenedor.

### Fail-safe
- Dura **7 días**, es **fijo** (no se configura) y aplica **solo a objetos permanentes**.
- **Se cobra almacenamiento** por los datos en Fail-safe. Esa es la razón principal para usar **tablas transitorias** con datos que se pueden reconstruir.
- La recuperación la hace **solo el soporte de Snowflake**, con el **mejor esfuerzo** posible y puede tardar horas o días. No es un SLA de recuperación.
- **Ver el costo:** `ACCOUNT_USAGE.TABLE_STORAGE_METRICS`, con las columnas `ACTIVE_BYTES`, `TIME_TRAVEL_BYTES`, `FAILSAFE_BYTES` y `RETAINED_FOR_CLONE_BYTES`.
- Fail-safe no es la solución habitual para continuidad regional ni permite consultar los datos como si siguieran en Time Travel.

**Línea de tiempo completa (tabla permanente en Enterprise, retención de 30 días):**

DROP / cambio ── día 0 ──────────── día 30 ──────────── día 37 ─── purgado
                 | Time Travel (usuario)   | Fail-safe (soporte) |
                 | AT/BEFORE/UNDROP/CLONE  | no se puede consultar |

•	Si se pueden clonar:
Objetos de base de datos y esquema
Bases de datos , Esquemas, Tablas permanentes, Tablas transitorias (Transient)
Tablas temporales (Temporary)
Objetos de almacenamiento y metadatos
Stages externos
File Formats
Objetos de procesamiento
Streams
Tasks
Dynamic Tables
Objetos de definición
Vistas (Views)
Secuencias (Sequences)
Objetos de gobierno
Tags
Policies 
o	Masking Policies
o	Row Access Policies
o	etc.
Seguridad
Database Roles (cuando se clona una base de datos)

No se pueden clonar
Storage
•	Stages internos con nombre (Named Internal Stages)* 
o	Históricamente no se clonaban.
o	Conviene revisar la versión/documentación vigente.
Integraciones de carga
•	Pipes que apuntan a stages internos
Objetos externos
•	Tablas externas (External Tables) 
o	Dependiendo de la versión de Snowflake pueden no clonarse o requerir recreación.
Bases provenientes de Data Sharing
•	Bases de datos creadas desde un Share
Objetos de cuenta (Account Objects)
No pertenecen a una base de datos o esquema, por lo que no participan del clon.
•	Warehouses
•	Users
•	Roles de cuenta (Account Roles)
•	Resource Monitors
•	Shares
•	Integrations
•	Network Policies


**Reglas que se preguntan:**
Un **zero-copy clone** se crea inicialmente usando metadata y referencias a los datos existentes. Por eso puede ser rápido y no duplicar de inmediato el almacenamiento completo; a medida que el clon y el origen divergen, se almacena y cobra el espacio adicional correspondiente. No significa que el almacenamiento de los datos sea siempre gratuito.

1. **Privilegios:**
   - Al clonar una **base de datos o un esquema**, los objetos **hijos conservan sus privilegios**, pero el contenedor clonado **no hereda** los privilegios del original.
   - Al clonar una **tabla**, sus privilegios **no se copian**, salvo que se use `COPY GRANTS`.
   - El **propietario** del clon es el rol que lo creó.
2. **Tasks clonados:** quedan **suspendidos**; hay que reanudarlos.
3. **Streams clonados:** los registros que el stream original no había consumido **no se ven** en el clon (el stream clonado empieza en el momento de la clonación).
4. **Historial de carga:** la tabla clonada **no lo hereda**, así que un `COPY` sobre el clon **vuelve a cargar** archivos que ya se habían cargado en la original.
5. **Combinaciones de tipo:**
   - Permanente → se puede clonar como permanente o **transitoria**.
   - Transitoria → transitoria o **temporal**.
   - Temporal → temporal o transitoria.
   - **No se puede** clonar una transitoria o temporal **como permanente**.
6. **Retención:** los clones conservan los datos que comparten con el original. Si se elimina el original, el almacenamiento que todavía usa el clon **se sigue cobrando** (`RETAINED_FOR_CLONE_BYTES`).
7. **Clonar con Time Travel:** `CLONE ... AT/BEFORE (...)` requiere que ese punto esté dentro de la retención.
8. **DML en curso:** el clon toma el estado al **inicio** de la operación de clonación.
9. **No se puede clonar entre cuentas.** Para eso se usa **replicación** (copia física) o **sharing** (acceso sin copia).

CREATE DATABASE dev_db CLONE prod_db AT (OFFSET => -3600);
CREATE TRANSIENT TABLE ventas_tmp CLONE ventas;         -- de permanente a transitoria: válido
CREATE TABLE ventas_copia CLONE ventas COPY GRANTS;
ALTER TASK dev_db.etl.t_carga RESUME;                   -- los tasks clonados quedan suspendidos

### Clonación, replicación y sharing: cuándo usar cada una
| Necesidad | Mecanismo | ¿Copia física? | ¿Entre cuentas? | ¿Entre regiones? |
| Entorno de desarrollo o pruebas en **la misma cuenta** | **Clon** | No (al inicio) | No | No |
| Dar acceso de **lectura** a otra cuenta de la **misma región** | **Share directo** | No | Sí | **No** |
| Dar acceso en **otra región o nube** | **Listing con auto-fulfillment** o **replicación + share** | Sí (réplica) | Sí | Sí |
| DR: la cuenta secundaria pasa a ser primaria | **Failover group** (Business Critical) | Sí | Sí (misma organización) | Sí |
| Copia de solo lectura en otra región | **Replication group** | Sí | Sí (misma organización) | Sí |
| Recuperar un estado anterior | **Time Travel** / clon en un punto del tiempo | No | — | — |

**Replicación (resumen):**
- Replication groups → en **todas las ediciones**; el secundario es de **solo lectura**.
- Failover groups → **Business Critical**; el secundario se puede **promover**.
- Client redirect → `CONNECTION`.
- La replicación solo funciona **dentro de la misma organización**.
- Su costo incluye cómputo serverless, transferencia de datos y almacenamiento en la secundaria.

## 5.2 Secure Data Sharing
## Reglas del share (las más preguntadas)
| Regla | Detalle |
| **Una base de datos por share** | Un share apunta a **una** base de datos. Para una vista segura que usa tablas de **otras** bases de datos se otorga **`REFERENCE_USAGE`** sobre esas bases al share. |
| **Objetos que se pueden compartir** | Tablas; tablas dinámicas; tablas externas; tablas Apache Iceberg y Delta compatibles; vistas regulares, seguras y semánticas; **vistas materializadas seguras**; servicios Cortex Search; modelos `USER_MODEL`, `CORTEX_FINETUNED` y `DOC_AI`; UDF seguras o no seguras cuando su lenguaje de handler lo permita. |
| **No se comparten como objetos del share** | **External stages**, warehouses, tasks, streams y pipes. El consumidor usa su propio warehouse; no recibe integraciones, credenciales ni recursos de cuenta del proveedor. Puede crear su propio stream sobre una tabla compartida si se cumplen los requisitos de change tracking. |
| **Limitación importante** | Una vista materializada debe ser **segura**. La posibilidad de compartir una UDF depende del lenguaje de su handler. Las tablas Delta e Iceberg tienen requisitos de soporte/configuración. |
| **Región y nube** | Un share directo funciona **solo en la misma región y la misma nube**. |
| **Datos siempre al día** | El consumidor ve los cambios del proveedor **al instante**: no hay copia ni refresco. |
| **Costos** | **Proveedor: almacenamiento. Consumidor: cómputo** (su warehouse). Salvo en reader accounts. |
| **Compartir no tiene costo** | Crear un share no cobra nada: solo se paga el uso. |

**Zero-copy sharing** significa que el consumidor consulta los objetos que mantiene el proveedor, sin recibir una copia de sus datos. El proveedor sigue administrando y pagando el almacenamiento de origen; el consumidor usa su propio warehouse y paga ese cómputo. El acceso no requiere una carga nocturna ni una actualización manual de una copia local: las consultas usan el estado que el proveedor tenga disponible.

Esto conviene para catálogos de referencia o datos de socios que el proveedor mantiene. Si el consumidor necesita una copia independiente, puede materializar datos en sus propios objetos cuando tenga los privilegios necesarios y el uso esté permitido por el contrato.

**Actualización del listado:** la documentación vigente incluye también tablas dinámicas, tablas externas, vistas regulares y semánticas, entre otros. Por eso, no es correcto memorizar que solo se comparten objetos “seguros” ni que las vistas regulares o las UDF no seguras están siempre excluidas. Revisa [About Secure Data Sharing](https://docs.snowflake.com/en/user-guide/data-sharing-intro) para los tipos de UDF y formatos de tabla compatibles en la cuenta.
-- Proveedor: vista segura que filtra por cuenta consumidora
CREATE SECURE VIEW share_db.public.v_ventas AS
SELECT v.* FROM share_db.public.ventas v
JOIN share_db.public.mapa_cuentas m ON v.cliente_id = m.cliente_id
WHERE m.cuenta = CURRENT_ACCOUNT();

-- La vista usa una tabla de OTRA base de datos
GRANT REFERENCE_USAGE ON DATABASE ref_db TO SHARE s_ventas;
GRANT USAGE ON DATABASE share_db TO SHARE s_ventas;
GRANT USAGE ON SCHEMA share_db.public TO SHARE s_ventas;
GRANT SELECT ON VIEW share_db.public.v_ventas TO SHARE s_ventas;
ALTER SHARE s_ventas ADD ACCOUNTS = acme.cliente_a, acme.cliente_b;

-- Probar lo que verá un consumidor antes de compartir
ALTER SESSION SET SIMULATED_DATA_SHARING_CONSUMER = 'CLIENTE_A';
SELECT * FROM share_db.public.v_ventas;

SHOW SHARES;
DESC SHARE s_ventas;
SHOW GRANTS TO SHARE s_ventas;

**Trampas:**
- Para filtrar filas por consumidor dentro de una vista segura compartida se usa **`CURRENT_ACCOUNT()`**, no `CURRENT_ROLE()`, porque el rol es del consumidor y el proveedor no lo conoce.
- **Policies en shares:** las masking y row access policies del proveedor **se aplican** en la cuenta consumidora.

### Roles de base de datos en shares (acceso por niveles)
-- Proveedor
CREATE DATABASE ROLE share_db.lector_basico;
CREATE DATABASE ROLE share_db.lector_premium;
GRANT SELECT ON VIEW share_db.public.v_resumen  TO DATABASE ROLE share_db.lector_basico;
GRANT SELECT ON VIEW share_db.public.v_detalle  TO DATABASE ROLE share_db.lector_premium;
GRANT DATABASE ROLE share_db.lector_basico  TO SHARE s_ventas;
GRANT DATABASE ROLE share_db.lector_premium TO SHARE s_ventas;

-- Consumidor (en lugar de IMPORTED PRIVILEGES para todo)
GRANT DATABASE ROLE ventas_compartidas.lector_basico TO ROLE analistas;
GRANT DATABASE ROLE ventas_compartidas.lector_premium TO ROLE gerentes;

- `IMPORTED PRIVILEGES` da **todo** el contenido del share a un rol.
- Los **roles de base de datos** permiten repartir el acceso **por niveles** entre los roles del consumidor.

### Qué puede y qué no puede hacer el consumidor

| ✅ Puede | ❌ No puede |
| Consultar los objetos compartidos con **su** warehouse | Modificar datos (DML) en los objetos compartidos |
| Unir datos compartidos con datos propios | **Clonar** la base de datos compartida o sus objetos |
| Crear vistas o tablas (CTAS) **en sus propias bases de datos** a partir de los datos compartidos | Usar **Time Travel** sobre los objetos compartidos |
| Otorgar acceso a sus roles (`IMPORTED PRIVILEGES` o roles de base de datos) | **Volver a compartir libremente** la base recibida con cualquier cuenta |
| Crear **una sola** base de datos por share | Crear varias bases de datos desde el mismo share |
| Crear streams sobre tablas compartidas, **si** el proveedor activó el change tracking (revisa el soporte vigente) | Ver la definición de las vistas seguras |

- **Privilegios del consumidor:** `IMPORT SHARE` y `CREATE DATABASE` (ACCOUNTADMIN los tiene por defecto).
- **Privilegio del proveedor:** `CREATE SHARE` (ACCOUNTADMIN por defecto, se puede delegar).
- Si el proveedor **revoca** el acceso o elimina el share, la base de datos del consumidor **queda inaccesible al instante**.

**Resharing:**
- Un consumidor no debe asumir que puede republicar una base de datos recibida como un share directo a cualquier cuenta. La distribución a terceros depende de las reglas vigentes, la organización y el tipo de listing/share.
- Algunos flujos pueden permitir compartir dentro de la misma organización, pero eso no otorga permiso general para extender el acceso fuera de ella.
- Para compartir con una cuenta externa, la ruta más clara es que el **proveedor original** la agregue directamente o publique un listing con el alcance apropiado.
- Una copia CTAS en una base propia es un conjunto de datos separado y no una retransmisión del share; úsala solo si los grants, el contrato y las políticas lo permiten.

### Business Critical y SHARE_RESTRICTIONS (trampa del examen)
- **Por defecto**, una cuenta **Business Critical** **no puede compartir** datos con cuentas de edición **inferior** (Standard o Enterprise), para proteger los datos regulados.
- Para permitirlo, el proveedor desactiva la restricción en el share:
ALTER SHARE s_ventas ADD ACCOUNTS = acme.cliente_std SHARE_RESTRICTIONS = FALSE;

- Requiere el privilegio **`OVERRIDE SHARE RESTRICTIONS`** (ACCOUNTADMIN lo tiene por defecto).

### Reader accounts
-- Proveedor
CREATE MANAGED ACCOUNT ong_lectora
  ADMIN_NAME = 'admin_ong', ADMIN_PASSWORD = '********',
  TYPE = READER;
SHOW MANAGED ACCOUNTS;
ALTER SHARE s_ventas ADD ACCOUNTS = <locator_de_la_reader_account>;

**Dentro de la reader account:** el administrador crea **warehouses**, usuarios y roles, y la base de datos desde el share.

| ✅ Puede | ❌ No puede |
| Consultar los shares **del proveedor que la creó** | Recibir shares de **otros** proveedores |
| Crear warehouses, usuarios, roles, vistas y bases de datos propias | **Cargar datos** (COPY, Snowpipe), INSERT/UPDATE/DELETE en tablas propias |
| Usar resource monitors (los crea el proveedor) | Crear shares ni volver a compartir |
| | Usar Marketplace, integraciones u otras funciones avanzadas |

- **El proveedor paga todo** (cómputo y almacenamiento de la reader account). **Buena práctica:** asignarle un **resource monitor** para controlar el gasto.
- Monitoreo: `SNOWFLAKE.READER_ACCOUNT_USAGE` (vistas de uso de las reader accounts).

### Data Clean Rooms
- **Snowflake Data Clean Rooms** es una **Native App** gestionada por Snowflake, con una **interfaz web** sin código y una API para desarrolladores.
- **Roles:** el **proveedor** crea el clean room, define las **plantillas** de análisis permitidas (por ejemplo, superposición de audiencias o atribución) y comparte; el **consumidor** se une y ejecuta solo esas plantillas.
- **Se apoya en políticas de privacidad:** **aggregation policies** (grupos mínimos), **projection policies** (columnas que no se ven) y **join policies** (solo se cruzan por columnas autorizadas). Opcionalmente usa privacidad diferencial.
- Funciona **entre cuentas de distintas regiones o nubes** (con auto-fulfillment).
- Ninguna parte ve las filas del otro: solo **resultados agregados** permitidos.
- **Disponibilidad:** requiere **Enterprise** o superior (revisa los requisitos vigentes).

### Permisos para crear un Data Clean Room

- Usar o delegar desde **`ACCOUNTADMIN`** para instalar/activar la aplicación, administrar recursos de cuenta y preparar el entorno.
- El rol propietario necesita permisos suficientes para crear objetos (`CREATE DATABASE`, `CREATE SCHEMA`, `CREATE TABLE`) y acceso de `USAGE`/`SELECT` a los datos que participarán.
- También necesita `USAGE` sobre el warehouse; `OPERATE` es necesario si debe administrar su estado según el flujo configurado.
- Para compartir el room o invitar cuentas se requieren permisos de `CREATE SHARE` y/o administración de listings.
- Debe poder crear y aplicar las políticas de privacidad utilizadas: aggregation, projection y join policies. Privacidad diferencial puede tener requisitos adicionales.
- Una vez instalada, revisa los **application roles** y los privilegios solicitados por el clean room; no se deben asumir permisos adicionales ni ilimitados.

### Selección entre servicios y funcionalidades similares

| Necesidad | Funcionalidad preparada | Resultado |
|---|---|---|
| Dar acceso controlado a datos propios sin copiar | **Secure Data Sharing** | El consumidor consulta en lugar de almacenar una copia independiente. |
| Compartir solo filas o columnas autorizadas | **Secure view** y/o políticas de masking, row access o projection | El proveedor limita lo que puede devolverse al consumidor. |
| Distribuir con metadatos, solicitud de acceso o facturación | **Listing** privado, público o interno | El catálogo agrega descubrimiento, términos y alcance de distribución. |
| Alcanzar cuentas de otra región o nube | **Cross-Cloud Auto-Fulfillment** o replicación | Snowflake crea las réplicas necesarias según la configuración del proveedor. |
| Realizar análisis conjunto sin exponer registros individuales | **Data Clean Room** | Solo se ejecutan plantillas aprobadas y se devuelven resultados agregados protegidos. |
| Proteger aún más resultados agregados | **Differential privacy** | Se añade ruido y se controla un presupuesto de privacidad. |

La preparación es más simple para Secure Data Sharing: normalmente se crean vistas seguras, se controla el acceso por roles y shares y se prueban los resultados con `SIMULATED_DATA_SHARING_CONSUMER`. Un Data Clean Room requiere además plantillas de análisis y políticas de agregación, proyección y joins para controlar qué cruces y resultados son permitidos.

### Preparación previa de funcionalidades relacionadas

| Funcionalidad | Preparación requerida |
|---|---|
| **Data Clean Room** | Crear el room, cargar o vincular los datos, configurar políticas de privacidad y aprobar plantillas. |
| **Secure Data Sharing** | Crear el share, seleccionar objetos seguros y conceder acceso a las cuentas consumidoras. |
| **Listings / Marketplace** | Preparar el listing, metadatos, visibilidad, términos y modalidad de acceso. |
| **Cross-Cloud Auto-Fulfillment** | Configurar la distribución y la frecuencia de refresco; el proveedor paga replicación y almacenamiento. |
| **Cortex Search** | Crear el search service sobre la columna de texto y mantener actualizado el índice. |
| **Semantic View / Cortex Analyst** | Crear el modelo semántico con relaciones, métricas y descripciones antes de hacer consultas en lenguaje natural. |
| **Dynamic Tables** | Crear la consulta declarativa, el warehouse y el `TARGET_LAG`. |
| **Streams y Tasks** | Crear el stream o habilitar change tracking; crear tasks suspendidos y configurar su warehouse o ejecución serverless. |
| **External Tables** | Crear stages y formatos de archivo; configurar credenciales o una integración. |
| **Masking, Row Access y Privacy Policies** | Crear las políticas y asignarlas a columnas, tablas o contextos habilitados. |
| **Native Apps** | Preparar application package, manifest, setup script, roles y versiones; publicarla mediante listing si corresponde. |
| **Replication / Failover** | Crear grupos y cuentas secundarias antes de probar continuidad o promoción. |
| **Reader Account** | El proveedor crea la managed account y la agrega al share antes de que el consumidor pueda consultarlo. |

## 5.3 Marketplace, listings y Native Apps
### Listing frente a share directo
| Característica | Share directo | Listing |
| Región y nube | **Solo la misma** | Puede abarcar otras regiones/nubes mediante **Cross-Cloud Auto-Fulfillment**, si el listing y el proveedor lo admiten. |
| Metadatos (descripción, ejemplos, términos de uso) | No | **Sí** |
| Monetización (de pago, prueba) | No | **Sí** |
| Métricas de uso del consumidor | No | **Sí** |
| Público objetivo | Cuentas concretas | Cuentas concretas (**privado**), toda la organización (**interno**) o todo Snowflake (**público**) |
| Contenido | Datos | Datos **o Native Apps** |

### Tipos de listing

| Tipo | Visibilidad | Uso |
|---|---|---|
| **Público** | Snowflake Marketplace (todos los clientes) | Distribución amplia |
| **Privado** | Solo las cuentas invitadas | Socios y clientes concretos |
| **Interno de la organización** | Solo las cuentas de **tu organización** (catálogo interno) | Compartir entre unidades de negocio con metadatos y control |

**Modalidad de acceso:**
- **Gratuito**: acceso inmediato.
- **De pago**: por suscripción o por consulta; Snowflake gestiona la facturación.
- **Prueba limitada**.
- **Personalizado**: "Request": el proveedor aprueba y prepara datos específicos para el consumidor.

El Marketplace es un catálogo de datasets, aplicaciones y otros productos publicados por proveedores. Al obtener un listing de datos, Snowflake expone el contenido compartido como una base de datos consultable; no se copia automáticamente a almacenamiento del consumidor. El acceso requiere los privilegios apropiados para importar el share y crear la base de datos.

| Necesidad | Patrón |
|---|---|
| El proveedor mantiene datos que solo necesito consultar | Listing/share y consultas en el lugar, sin pipeline de ingestión propio. |
| Necesito una copia independiente para transformar o conservarla según mi ciclo | Cargar o materializar a objetos propios, evaluando almacenamiento, actualización y permisos. |
| Necesito distribuir un producto con descripción, acceso solicitado o monetización | Listing, en vez de un share directo básico. |

### Cross-Cloud Auto-Fulfillment

- El proveedor publica una vez y Snowflake **replica automáticamente** los datos a las regiones donde hay consumidores.
- El proveedor define la **frecuencia de refresco**.
- **El proveedor paga** la replicación (cómputo y transferencia) y el almacenamiento en cada región.
- Es la **respuesta** a: "¿cómo comparto con una cuenta de otra región o nube **sin configurar la replicación manualmente**?"

### Métricas para proveedores

- Snowsight → **Provider Studio**: crear y gestionar listings, ver solicitudes y analíticas.
- Vistas en `SNOWFLAKE.DATA_SHARING_USAGE` (revisa los nombres vigentes):
  - `LISTING_ACCESS_HISTORY`: qué objetos y columnas consultó cada consumidor.
  - `LISTING_CONSUMPTION_DAILY`: consumo diario.
  - `LISTING_TELEMETRY_DAILY`: acciones sobre el listing (vistas, solicitudes, instalaciones).
- **Trampa:** con un share directo, el proveedor **no** recibe métricas detalladas del consumidor; con un **listing**, sí.

### Native Apps: componentes y conceptos

| Componente | Qué es |
|---|---|
| **Application package** | El "contenedor" del proveedor: código, datos compartidos, versiones y parches |
| **`manifest.yml`** | Metadatos: versión, setup script, **privilegios que solicita** (`privileges`) y **referencias** a objetos del consumidor (`references`) |
| **Setup script** (`setup.sql`) | Se ejecuta al instalar o actualizar: crea esquemas, procedimientos, vistas y la interfaz de Streamlit dentro de la app |
| **Versiones y parches** | `ALTER APPLICATION PACKAGE ... ADD VERSION v1 / ADD PATCH`, con una **directiva de lanzamiento** (release directive) que indica qué versión reciben los consumidores |
| **Application roles** | Roles **definidos por la app** que el consumidor otorga a sus roles para usar la app |
| **References** | Mecanismo para que el consumidor **vincule** sus tablas o warehouses a la app (la app pide acceso y el consumidor lo aprueba) |
| **Event sharing** | El consumidor puede compartir logs y trazas de la app con el proveedor (soporte y monitoreo) |
| **Streamlit** | Interfaz de usuario de la app |
| **Contenedores (SPCS)** | Apps con contenedores (Snowpark Container Services) |

**Reglas de examen:**
- La app **se ejecuta en la cuenta del consumidor**, con **cómputo del consumidor**. Los datos del consumidor **no salen** de su cuenta.
- Al instalarla, se crea una instancia de aplicación aislada en la cuenta consumidora y se ejecuta el setup script para crear los objetos definidos por la aplicación.
- El **código del proveedor queda protegido**: el consumidor no ve los procedimientos ni la lógica interna.
- El consumidor **controla** qué privilegios otorga (por ejemplo, acceso a una tabla o a un warehouse).
- Se distribuye **mediante listings** (privados o públicos, gratuitos o de pago).

### Permisos por producto de colaboración

| Funcionalidad | Permisos o roles principales |
|---|---|
| **Share directo** | `CREATE SHARE`; `USAGE` en database/schema; `SELECT` sobre tablas/vistas seguras; `ADD ACCOUNTS` requiere rol con administración del share. |
| **Consumidor de un share** | `IMPORT SHARE` y `CREATE DATABASE`; acceso local a la base importada mediante `IMPORTED PRIVILEGES` o database roles. |
| **Secure view** | Crear la vista exige acceso a objetos base; compartirla requiere `REFERENCE_USAGE` si se refiere a otras databases y `SELECT` sobre el share. |
| **Reader account** | El proveedor usa `CREATE MANAGED ACCOUNT`/`ACCOUNTADMIN`; administra el resource monitor y agrega la reader account al share. |
| **Listing** | Rol de proveedor habilitado para crear/gestionar listings, privilegios sobre los objetos publicados y aprobación/administración desde Provider Studio. |
| **Obtener un listing** | Rol con `IMPORT SHARE` y `CREATE DATABASE` para datos; para una app, privilegios de creación/instancia de la aplicación según el listing. |
| **Cross-Cloud Auto-Fulfillment** | Privilegios de administración del listing/share y configuración de replicación; el proveedor paga la réplica y el refresco. |
| **Data Clean Room** | `ACCOUNTADMIN` o administración delegada, permisos de objetos/datos, warehouse, share/listing y políticas de privacidad; los app roles pueden ser obligatorios. |
| **Native App — proveedor** | Permisos de creación de application package, stages, listing y versiones/patches; administración de manifest y setup script. |
| **Native App — consumidor** | Permiso para crear/instalar la aplicación y conceder/aceptar sus application roles, refs y privilegios solicitados. |
- La release directive determina qué versión/parche se ofrece a los consumidores; el proceso y momento de actualización dependen de la configuración y del flujo vigente de la aplicación.

```sql
-- Proveedor
CREATE APPLICATION PACKAGE mi_app_pkg;
ALTER APPLICATION PACKAGE mi_app_pkg ADD VERSION v1 USING '@mi_app_pkg.code.stage/v1';
ALTER APPLICATION PACKAGE mi_app_pkg SET DEFAULT RELEASE DIRECTIVE VERSION = v1 PATCH = 0;

-- Consumidor (después de obtener el listing)
CREATE APPLICATION mi_app FROM LISTING '<listing>';        -- o desde Snowsight: "Get"
GRANT APPLICATION ROLE mi_app.app_user TO ROLE analistas;
```

### Data Exchange (legacy)

- Era un hub privado para un grupo de cuentas. Hoy lo **reemplazan** los **listings privados** y los **listings internos de la organización**.

---

## Hoja rápida de trampas del Dominio 5

1. Peso de referencia: **10%** según el material consultado; verifica la guía vigente.
2. Permanente: Time Travel de 0–1 día (Standard) o **0–90 días (Enterprise)** + **7 días de Fail-safe**. Transitoria y temporal: 0–1 día, **sin Fail-safe**.
3. La tabla eliminada conserva **la retención que tenía al eliminarla** (el caso de 90 días frente a 1 día).
4. Al **bajar** la retención, los datos pasan a Fail-safe; al **subirla**, no se recupera lo que ya pasó a Fail-safe.
5. `OFFSET` está en **segundos** (negativo). `AT` incluye el instante; `BEFORE` lo excluye.
6. Si el punto pedido está fuera de la retención → **error**.
7. `UNDROP` recupera la **más reciente** y **falla si el nombre existe**. Para versiones anteriores: renombrar y volver a hacer `UNDROP`. Con `SHOW TABLES HISTORY` se ven las versiones eliminadas.
8. Fail-safe: 7 días, solo el soporte, **mejor esfuerzo**, **se cobra almacenamiento**.
9. Clon: los hijos conservan sus privilegios y el contenedor no; en una tabla, solo con `COPY GRANTS`.
10. Los **tasks clonados quedan suspendidos**; el **historial de carga no se clona** (COPY vuelve a cargar).
11. Una transitoria o temporal **no se puede clonar como permanente**.
12. **No se clona entre cuentas** (se usa replicación o sharing). Una base de datos creada desde un share **no se clona**.
13. Share: **una base de datos por share**; `REFERENCE_USAGE` para otras bases de datos.
14. Sharing admite tablas, tablas dinámicas/externas, vistas regulares/seguras/semánticas y otros tipos actuales; las vistas materializadas deben ser **seguras**. No se comparte un external stage.
15. Share directo = **misma región y nube**; para otras → **listing con auto-fulfillment** o replicación.
16. Proveedor paga **almacenamiento**; consumidor paga **cómputo** (salvo en reader accounts, donde el proveedor paga todo).
17. Filtrar filas por consumidor en una vista compartida → **`CURRENT_ACCOUNT()`**. Probar antes con `SIMULATED_DATA_SHARING_CONSUMER`.
18. Consumidor: **sin DML ni Time Travel sobre el objeto compartido**; la republicación depende del tipo de distribución, la organización y las reglas vigentes.
19. `IMPORTED PRIVILEGES` = todo el share; **roles de base de datos** = acceso por niveles.
20. Business Critical → edición inferior: está **bloqueado por defecto**; `SHARE_RESTRICTIONS = FALSE` con `OVERRIDE SHARE RESTRICTIONS`.
21. Reader account: `CREATE MANAGED ACCOUNT ... TYPE = READER`; **sin carga de datos ni DML**, solo shares de su proveedor, y el proveedor paga (usar un resource monitor).
22. Clean rooms: Native App + **plantillas** + **aggregation, projection y join policies**; solo resultados agregados.
23. Listing frente a share: el listing agrega **metadatos, monetización, métricas y alcance entre regiones**.
24. Listing público = Marketplace; privado = cuentas invitadas; **interno** = solo tu organización.
25. Auto-fulfillment: lo **paga el proveedor** y el proveedor define la frecuencia de refresco.
26. Las métricas de uso del consumidor (`DATA_SHARING_USAGE`) existen **solo con listings**.
27. Native App: application package + `manifest.yml` + setup script + versiones y parches + application roles. Se instancia en la **cuenta del consumidor**, usa su cómputo, y el **código del proveedor queda protegido**.
