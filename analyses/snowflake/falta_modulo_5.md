# Snowflake SnowPro Core — Módulo 5 (Complemento)
## Temas faltantes para el examen COF-C03: colaboración y protección de datos

> **Peso del dominio:** **10%** según la guía. En la experiencia del examen real aparecieron **10 o más preguntas**: no subestimarlo.

---

## 5.1 (complemento) Protección de datos

### Time Travel: valores exactos

| Tipo de objeto | Standard | Enterprise o superior | Fail-safe |
|---|---|---|---|
| **Tabla permanente** | 0 o 1 día (por defecto 1) | **0 a 90 días** (por defecto 1) | **7 días** |
| **Tabla transitoria** | 0 o 1 día | 0 o 1 día | **No tiene** |
| **Tabla temporal** | 0 o 1 día (o hasta que termine la sesión) | 0 o 1 día | **No tiene** |
| Base de datos o esquema | Igual que su tipo | Igual que su tipo | Según su tipo |

- **Parámetro:** `DATA_RETENTION_TIME_IN_DAYS`, heredado de cuenta → base de datos → esquema → tabla.
- **Piso a nivel de cuenta:** `MIN_DATA_RETENTION_TIME_IN_DAYS`. La retención efectiva es el **máximo** de ambos.
- **Bajar la retención:** los datos que quedan fuera de la nueva retención **pasan a Fail-safe** (si el objeto es permanente) en la siguiente ejecución del proceso de mantenimiento.
- **Subir la retención:** solo se aplica a datos que **todavía están** en Time Travel. Lo que ya pasó a Fail-safe no vuelve.
- **Retención al eliminar un objeto:** se conserva **la que tenía al momento del DROP**. Cambiar después la del esquema o la base de datos no la afecta.

### Sintaxis completa de Time Travel

```sql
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
```

- `AT` **incluye** los cambios hechos en ese instante; `BEFORE` los **excluye**.
- Si el punto pedido está fuera de la retención, la consulta **falla con un error**. No devuelve datos parciales.
- `OFFSET` está en **segundos**, no en minutos.

### UNDROP: reglas

```sql
SHOW TABLES HISTORY LIKE 'ventas' IN SCHEMA dw.public;   -- muestra también las versiones eliminadas (columna dropped_on)
UNDROP TABLE dw.public.ventas;
```

- **Restaura la versión eliminada más reciente** con ese nombre.
- **Falla si ya existe un objeto con el mismo nombre.**
- **Patrón para recuperar una versión eliminada más antigua:** renombrar la tabla actual y volver a hacer `UNDROP`.

```sql
-- Se eliminó "ventas" dos veces: el lunes (v1) y el martes (v2). Se quiere recuperar v1.
UNDROP TABLE ventas;                 -- recupera v2 (la más reciente)
ALTER TABLE ventas RENAME TO ventas_v2;
UNDROP TABLE ventas;                 -- ahora recupera v1
```

- Funciona con **tablas, esquemas, bases de datos**, y también con otros objetos, por ejemplo `UNDROP DYNAMIC TABLE`, `UNDROP ICEBERG TABLE` y otros según el tipo.
- **No sirve** para objetos que ya están en Fail-safe ni para tablas temporales después de que termina la sesión.
- Requiere el privilegio `OWNERSHIP` sobre el objeto eliminado y `CREATE` en el contenedor.

### Fail-safe

- Dura **7 días**, es **fijo** (no se configura) y aplica **solo a objetos permanentes**.
- **Se cobra almacenamiento** por los datos en Fail-safe. Esa es la razón principal para usar **tablas transitorias** con datos que se pueden reconstruir.
- La recuperación la hace **solo el soporte de Snowflake**, con el **mejor esfuerzo** posible y puede tardar horas o días. No es un SLA de recuperación.
- **Ver el costo:** `ACCOUNT_USAGE.TABLE_STORAGE_METRICS`, con las columnas `ACTIVE_BYTES`, `TIME_TRAVEL_BYTES`, `FAILSAFE_BYTES` y `RETAINED_FOR_CLONE_BYTES`.

**Línea de tiempo completa (tabla permanente en Enterprise, retención de 30 días):**

```text
DROP / cambio ── día 0 ──────────── día 30 ──────────── día 37 ─── purgado
                 | Time Travel (usuario)   | Fail-safe (soporte) |
                 | AT/BEFORE/UNDROP/CLONE  | no se puede consultar |
```

### Clonación: reglas concretas

**Qué se puede clonar:**

| Se clona | No se clona (o tiene limitaciones) |
|---|---|
| Bases de datos, esquemas, tablas (permanentes, transitorias, temporales) | **Stages internos con nombre** (históricamente no se clonaban; revisa el comportamiento vigente) |
| Tablas dinámicas, secuencias, file formats | **Tablas externas** dentro de una base de datos o esquema clonado (según la versión) |
| **Stages externos** | Pipes que apuntan a un stage **interno** |
| Streams, tasks, vistas, políticas, tags | Bases de datos creadas **desde un share** (no se pueden clonar) |
| Roles de base de datos (al clonar una base de datos) | Objetos de cuenta (warehouses, usuarios, roles de cuenta) |

**Reglas que se preguntan:**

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

```sql
CREATE DATABASE dev_db CLONE prod_db AT (OFFSET => -3600);
CREATE TRANSIENT TABLE ventas_tmp CLONE ventas;         -- de permanente a transitoria: válido
CREATE TABLE ventas_copia CLONE ventas COPY GRANTS;
ALTER TASK dev_db.etl.t_carga RESUME;                   -- los tasks clonados quedan suspendidos
```

### Clonación, replicación y sharing: cuándo usar cada una

| Necesidad | Mecanismo | ¿Copia física? | ¿Entre cuentas? | ¿Entre regiones? |
|---|---|---|---|---|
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

---

## 5.2 (complemento) Secure Data Sharing

### Reglas del share (las más preguntadas)

| Regla | Detalle |
|---|---|
| **Una base de datos por share** | Un share apunta a **una** base de datos. Para una vista segura que usa tablas de **otras** bases de datos se otorga **`REFERENCE_USAGE`** sobre esas bases al share. |
| **Objetos que se pueden compartir** | Tablas, **vistas seguras**, **vistas materializadas seguras**, **UDF seguras**, tablas externas, tablas dinámicas e Iceberg (según el soporte vigente). |
| **No se pueden compartir** | **Vistas no seguras**, UDF no seguras, stages, warehouses, tasks, streams, pipes. |
| **Región y nube** | Un share directo funciona **solo en la misma región y la misma nube**. |
| **Datos siempre al día** | El consumidor ve los cambios del proveedor **al instante**: no hay copia ni refresco. |
| **Costos** | **Proveedor: almacenamiento. Consumidor: cómputo** (su warehouse). Salvo en reader accounts. |
| **Compartir no tiene costo** | Crear un share no cobra nada: solo se paga el uso. |

```sql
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
```

**Trampas:**
- Para filtrar filas por consumidor dentro de una vista segura compartida se usa **`CURRENT_ACCOUNT()`**, no `CURRENT_ROLE()`, porque el rol es del consumidor y el proveedor no lo conoce.
- **Policies en shares:** las masking y row access policies del proveedor **se aplican** en la cuenta consumidora.

### Roles de base de datos en shares (acceso por niveles)

```sql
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
```

- `IMPORTED PRIVILEGES` da **todo** el contenido del share a un rol.
- Los **roles de base de datos** permiten repartir el acceso **por niveles** entre los roles del consumidor.

### Qué puede y qué no puede hacer el consumidor

| ✅ Puede | ❌ No puede |
|---|---|
| Consultar los objetos compartidos con **su** warehouse | Modificar datos (DML) en los objetos compartidos |
| Unir datos compartidos con datos propios | **Clonar** la base de datos compartida o sus objetos |
| Crear vistas o tablas (CTAS) **en sus propias bases de datos** a partir de los datos compartidos | Usar **Time Travel** sobre los objetos compartidos |
| Otorgar acceso a sus roles (`IMPORTED PRIVILEGES` o roles de base de datos) | **Volver a compartir** la base de datos compartida con terceros |
| Crear **una sola** base de datos por share | Crear varias bases de datos desde el mismo share |
| Crear streams sobre tablas compartidas, **si** el proveedor activó el change tracking (revisa el soporte vigente) | Ver la definición de las vistas seguras |

- **Privilegios del consumidor:** `IMPORT SHARE` y `CREATE DATABASE` (ACCOUNTADMIN los tiene por defecto).
- **Privilegio del proveedor:** `CREATE SHARE` (ACCOUNTADMIN por defecto, se puede delegar).
- Si el proveedor **revoca** el acceso o elimina el share, la base de datos del consumidor **queda inaccesible al instante**.

**Resharing:**
- Un consumidor **no puede volver a compartir** una base de datos que recibió.
- La forma de hacerlo es copiar los datos (CTAS) a una base de datos propia y compartir esa (si el contrato lo permite).
- La alternativa limpia es que el **proveedor original** comparta directamente con el tercero.

### Business Critical y SHARE_RESTRICTIONS (trampa del examen)

- **Por defecto**, una cuenta **Business Critical** **no puede compartir** datos con cuentas de edición **inferior** (Standard o Enterprise), para proteger los datos regulados.
- Para permitirlo, el proveedor desactiva la restricción en el share:

```sql
ALTER SHARE s_ventas ADD ACCOUNTS = acme.cliente_std SHARE_RESTRICTIONS = FALSE;
```

- Requiere el privilegio **`OVERRIDE SHARE RESTRICTIONS`** (ACCOUNTADMIN lo tiene por defecto).

### Reader accounts

```sql
-- Proveedor
CREATE MANAGED ACCOUNT ong_lectora
  ADMIN_NAME = 'admin_ong', ADMIN_PASSWORD = '********',
  TYPE = READER;
SHOW MANAGED ACCOUNTS;
ALTER SHARE s_ventas ADD ACCOUNTS = <locator_de_la_reader_account>;
```

**Dentro de la reader account:** el administrador crea **warehouses**, usuarios y roles, y la base de datos desde el share.

| ✅ Puede | ❌ No puede |
|---|---|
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

---

## 5.3 (complemento) Marketplace, listings y Native Apps

### Listing frente a share directo

| Característica | Share directo | Listing |
|---|---|---|
| Región y nube | **Solo la misma** | **Cualquiera**, con **Cross-Cloud Auto-Fulfillment** |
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
- El **código del proveedor queda protegido**: el consumidor no ve los procedimientos ni la lógica interna.
- El consumidor **controla** qué privilegios otorga (por ejemplo, acceso a una tabla o a un warehouse).
- Se distribuye **mediante listings** (privados o públicos, gratuitos o de pago).
- Al actualizar la versión, los consumidores **se actualizan automáticamente** según la release directive.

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

1. Peso: **10%**, pero aparecen **10 o más preguntas**.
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
14. Se comparten **solo objetos seguros** (vistas, vistas materializadas y UDF seguras) además de tablas.
15. Share directo = **misma región y nube**; para otras → **listing con auto-fulfillment** o replicación.
16. Proveedor paga **almacenamiento**; consumidor paga **cómputo** (salvo en reader accounts, donde el proveedor paga todo).
17. Filtrar filas por consumidor en una vista compartida → **`CURRENT_ACCOUNT()`**. Probar antes con `SIMULATED_DATA_SHARING_CONSUMER`.
18. Consumidor: **sin DML, sin clonar, sin Time Travel y sin volver a compartir**; una sola base de datos por share.
19. `IMPORTED PRIVILEGES` = todo el share; **roles de base de datos** = acceso por niveles.
20. Business Critical → edición inferior: está **bloqueado por defecto**; `SHARE_RESTRICTIONS = FALSE` con `OVERRIDE SHARE RESTRICTIONS`.
21. Reader account: `CREATE MANAGED ACCOUNT ... TYPE = READER`; **sin carga de datos ni DML**, solo shares de su proveedor, y el proveedor paga (usar un resource monitor).
22. Clean rooms: Native App + **plantillas** + **aggregation, projection y join policies**; solo resultados agregados.
23. Listing frente a share: el listing agrega **metadatos, monetización, métricas y alcance entre regiones**.
24. Listing público = Marketplace; privado = cuentas invitadas; **interno** = solo tu organización.
25. Auto-fulfillment: lo **paga el proveedor** y el proveedor define la frecuencia de refresco.
26. Las métricas de uso del consumidor (`DATA_SHARING_USAGE`) existen **solo con listings**.
27. Native App: application package + `manifest.yml` + setup script + versiones y parches + application roles. Se ejecuta en la **cuenta y con el cómputo del consumidor**, y el **código del proveedor queda protegido**.