# Módulo 5 — Banco de preguntas ultra-difíciles (Tanda 1: P1–P20)
## Snowflake SnowPro Core COF-C03 · Dominio 5: Colaboración de datos (10%)
### Foco: 5.1 Protección de datos (Time Travel, UNDROP, Fail-safe, clonación, replicación)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 1** (5.1 Rangos de Time Travel) [Selección única]
En una cuenta **Enterprise**, un ingeniero ejecuta:
```sql
CREATE TRANSIENT TABLE stg.eventos (id INT) DATA_RETENTION_TIME_IN_DAYS = 30;
```
¿Qué ocurre?
A. Se crea con 30 días de Time Travel y sin Fail-safe.
B. Falla (o no admite el valor), porque las tablas **transitorias** admiten como máximo **1 día** de Time Travel en cualquier edición.
C. Se crea con 30 días de Time Travel y 7 de Fail-safe.
D. Se crea como permanente, porque la retención supera 1 día.

---

**Pregunta 2** (5.1 Sintaxis de OFFSET) [Selección única]
Un analista quiere ver la tabla `precios` tal como estaba **hace 30 minutos**.
¿Qué consulta es correcta?
A. `SELECT * FROM precios AT (OFFSET => -30);`
B. `SELECT * FROM precios AT (OFFSET => 30*60);`
C. `SELECT * FROM precios BEFORE (TIMESTAMP => -1800);`
D. `SELECT * FROM precios AT (OFFSET => -60*30);`

---

**Pregunta 3** (5.1 AT frente a BEFORE) [Selección única]
A las 10:15 se ejecutó por error `DELETE FROM clientes WHERE pais = 'AR';` (query ID `01b4-...`). Hay que recuperar el estado **inmediatamente anterior** a ese DELETE, sin incluir sus efectos.
¿Qué cláusula es la más precisa?
A. `SELECT * FROM clientes BEFORE (STATEMENT => '01b4-...');`
B. `SELECT * FROM clientes AT (STATEMENT => '01b4-...');`
C. `SELECT * FROM clientes AT (TIMESTAMP => '10:15'::TIMESTAMP);`
D. `SELECT * FROM clientes AT (OFFSET => 0);`

---

**Pregunta 4** (5.1 Fuera de la retención) [Selección única]
La tabla `logs` tiene 3 días de retención. Un analista ejecuta `SELECT * FROM logs AT (TIMESTAMP => DATEADD(DAY, -10, CURRENT_TIMESTAMP()));`.
¿Qué ocurre?
A. Devuelve el estado más antiguo disponible (de hace 3 días).
B. Devuelve los datos desde Fail-safe.
C. **Falla con un error**, porque el punto pedido está fuera del periodo de Time Travel.
D. Devuelve una tabla vacía.

---

**Pregunta 5** (5.1 Cambiar la retención) [Seleccione 2 de 5]
La tabla permanente `ventas` (Enterprise) tiene 30 días de retención. El lunes se baja a **2 días**, y el jueves alguien la vuelve a subir a **30**.
¿Cuáles **dos** afirmaciones son correctas?
A. Al bajarla a 2 días, los datos históricos de más de 2 días **salen de Time Travel** y pasan a Fail-safe (por ser una tabla permanente).
B. Al volver a subirla a 30, se recupera en Time Travel todo el historial de los 30 días anteriores.
C. Cambiar la retención no tiene efecto sobre el almacenamiento facturado.
D. Al subirla a 30, solo se extiende la retención de los datos que **todavía estaban** en Time Travel; lo que ya había pasado a Fail-safe no vuelve.
E. Al bajar la retención se borran también los datos de Fail-safe.

---

**Pregunta 6** (5.1 UNDROP de versiones anteriores) [Selección única]
La tabla `pedidos` se eliminó tres veces: el lunes (v1), el martes (v2) y el miércoles (v3). Entre medio se volvió a crear con el mismo nombre. Hoy existe una tabla `pedidos` vigente (v4), y hay que recuperar la **v2** sin perder la v4. La retención cubre todas las versiones.
¿Qué secuencia es correcta?
A. `UNDROP TABLE pedidos VERSION 2;`
B. Renombrar la actual (`ALTER TABLE pedidos RENAME TO pedidos_v4;`), hacer `UNDROP TABLE pedidos;` (recupera la v3), renombrarla (`ALTER TABLE pedidos RENAME TO pedidos_v3;`) y volver a hacer `UNDROP TABLE pedidos;` (recupera la v2).
C. `UNDROP TABLE pedidos;` directamente, porque restaura todas las versiones con sufijos.
D. Pedir la v2 al soporte de Snowflake desde Fail-safe.

---

**Pregunta 7** (5.1 UNDROP con conflicto de nombres) [Selección única]
Se eliminó el esquema `dw.finanzas` y, sin saberlo, otro equipo creó un esquema nuevo `dw.finanzas`. Un administrador ejecuta `UNDROP SCHEMA dw.finanzas;`.
¿Qué ocurre?
A. Se combinan los dos esquemas.
B. Se restaura el esquema eliminado y se renombra automáticamente el nuevo.
C. **Falla**, porque ya existe un objeto con ese nombre. Primero hay que renombrar el esquema actual.
D. Se reemplaza el esquema nuevo por el eliminado.

---

**Pregunta 8** (5.1 DROP DATABASE y retención de los hijos) [Selección única]
- La base de datos `crm` tiene 14 días de retención.
- La tabla `crm.public.auditoria` tiene una retención **explícita de 60 días**.
- Se ejecuta `DROP DATABASE crm;` sin eliminar antes la tabla.

¿Durante cuánto tiempo se puede recuperar `auditoria` con Time Travel?
A. 60 días, porque se respeta la retención explícita de la tabla.
B. 74 días (14 + 60).
C. 7 días, el periodo de Fail-safe.
D. **14 días**: al eliminar una base de datos, la retención explícita de los objetos hijos no se respeta y se retienen el mismo tiempo que la base de datos. Para respetar los 60 días habría que eliminar la tabla por separado antes.

---

**Pregunta 9** (5.1 Fail-safe) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre **Fail-safe** son correctas?
A. Se puede consultar con `AT (OFFSET => ...)` una vez que vence Time Travel.
B. Dura **7 días**, no se puede configurar y aplica solo a objetos **permanentes**.
C. Las tablas transitorias tienen 1 día de Fail-safe.
D. El usuario puede recuperar los datos con `UNDROP` durante Fail-safe.
E. La recuperación desde Fail-safe la hace **solo el soporte de Snowflake**, con el mejor esfuerzo posible. El almacenamiento en Fail-safe **se factura**.

---

**Pregunta 10** (5.1 Elegir el tipo de tabla por costo) [Selección única]
Un pipeline genera todos los días una tabla intermedia de 5 TB que se puede reconstruir completa desde el origen, y que tienen que leer varios procesos en sesiones distintas. FinOps detecta que se pagan TB de Fail-safe por estas tablas.
¿Qué cambio reduce más el costo sin romper el pipeline?
A. Crearla como **transitoria** (y con retención de 0 o 1 día), porque persiste entre sesiones y no tiene Fail-safe.
B. Crearla como **temporal**.
C. Mantenerla permanente con `DATA_RETENTION_TIME_IN_DAYS = 0`.
D. Mantenerla permanente y ejecutar `ALTER TABLE ... DROP FAIL_SAFE;`.

---

**Pregunta 11** (5.1 Clon en un punto del tiempo) [Selección única]
Un `UPDATE` erróneo (query ID `01b5-...`) corrompió la columna `precio` de `catalogo`. El equipo quiere una **copia de la tabla tal como estaba justo antes**, para comparar y restaurar, sin tocar la tabla actual y sin duplicar almacenamiento de entrada.
¿Qué sentencia corresponde?
A. `CREATE TABLE catalogo_bkp AS SELECT * FROM catalogo;`
B. `UNDROP TABLE catalogo;`
C. `CREATE TABLE catalogo_bkp CLONE catalogo BEFORE (STATEMENT => '01b5-...');`
D. `CREATE TABLE catalogo_bkp CLONE catalogo AT (OFFSET => 0);`

---

**Pregunta 12** (5.1 Clonación y retención de los hijos) [Selección única]
La base de datos `ventas_db` tiene 10 días de retención, y su tabla `ventas_db.public.tmp_calc` tiene una retención explícita de **1 día**. Un ingeniero ejecuta:
```sql
CREATE DATABASE ventas_snap CLONE ventas_db AT (TIMESTAMP => DATEADD(DAY, -3, CURRENT_TIMESTAMP()));
```
¿Qué ocurre?
A. Se crea el clon sin `tmp_calc`.
B. **Falla**, porque los datos históricos de `tmp_calc` de hace 3 días ya no están en Time Travel.
C. Se crea el clon, y `tmp_calc` queda con su estado de hace 1 día.
D. Se crea el clon, y `tmp_calc` se recupera desde Fail-safe.

---

**Pregunta 13** (5.1 Tipos de tabla al clonar) [Seleccione 2 de 5]
¿Cuáles **dos** operaciones de clonación son **válidas**?
A. `CREATE TABLE perm_copia CLONE tabla_transitoria;` (de transitoria a permanente)
B. `CREATE TABLE perm_copia CLONE tabla_temporal;` (de temporal a permanente)
C. `CREATE TRANSIENT TABLE trans_copia CLONE tabla_permanente;` (de permanente a transitoria)
D. `CREATE DATABASE copia CLONE base_compartida;` (sobre una base de datos creada desde un share)
E. `CREATE TEMPORARY TABLE tmp_copia CLONE tabla_transitoria;` (de transitoria a temporal)

---

**Pregunta 14** (5.1 Clonación y privilegios) [Selección única]
La base de datos `prod` tiene `USAGE` otorgado al rol `ANALISTA`, y su tabla `prod.public.ventas` tiene `SELECT` otorgado a `ANALISTA`. El rol `DEV_ADMIN` ejecuta `CREATE DATABASE dev CLONE prod;`.
¿Qué privilegios tiene `ANALISTA` sobre el clon?
A. Todos los de `prod`, incluido `USAGE` sobre `dev`, porque la clonación copia todos los privilegios.
B. Ninguno, porque la clonación nunca copia privilegios.
C. Solo `USAGE` sobre `dev`.
D. Los objetos hijos clonados (como `dev.public.ventas`) **conservan** sus privilegios (`SELECT` para `ANALISTA`), pero la **base de datos clonada no hereda** los privilegios de `prod`: `ANALISTA` no tiene `USAGE` sobre `dev` hasta que se le otorgue.

---

**Pregunta 15** (5.1 Efectos de clonar una base de datos) [Seleccione 2 de 5]
Se clona `prod_db`, que tiene tasks en ejecución y tablas cargadas con `COPY INTO` desde un stage externo.
¿Cuáles **dos** afirmaciones son correctas?
A. Los tasks clonados quedan **suspendidos**: hay que reanudarlos para que se ejecuten en el clon.
B. Las tablas clonadas **no heredan** los metadatos de carga: un `COPY` sobre ellas desde el mismo stage puede volver a cargar archivos que ya se habían cargado en el original.
C. Los tasks clonados empiezan a ejecutarse de inmediato con el mismo horario.
D. Clonar la base de datos duplica de inmediato todo el almacenamiento.
E. Los tasks clonados siguen escribiendo en las tablas de `prod_db`.

---

**Pregunta 16** (5.1 Clonación y shares) [Selección única]
Un consumidor creó `prov_datos` desde un share de un proveedor, e intenta `CREATE DATABASE prov_datos_dev CLONE prov_datos;` para probar transformaciones.
¿Qué ocurre y qué alternativa tiene?
A. Falla: las bases de datos creadas desde un share **no se pueden clonar**. Si necesita una copia propia, puede usar CTAS para copiar los datos a sus propias tablas (si los términos del proveedor lo permiten).
B. Funciona: el clon es una copia propia y editable.
C. Funciona, pero el clon es de solo lectura.
D. Funciona solo si el proveedor y el consumidor son Business Critical.

---

**Pregunta 17** (5.1 Elegir el mecanismo de protección) [Selección única]
Tres necesidades:
1. Un entorno de **pruebas** con los datos de producción de hoy, en la **misma cuenta**, sin duplicar almacenamiento al inicio.
2. Recuperar una tabla eliminada **ayer** por error.
3. Seguir operando con escrituras en **otra región** si la región principal cae.

¿Qué combinación es la correcta?
A. 1 = replicación, 2 = Fail-safe, 3 = clon
B. 1 = share directo, 2 = clon, 3 = Time Travel
C. 1 = **clon zero-copy**, 2 = **`UNDROP`** (Time Travel), 3 = **failover group** (Business Critical)
D. 1 = clon, 2 = replicación, 3 = replication group de solo lectura

---

**Pregunta 18** (5.1 Failover y redirección de clientes) [Selección única]
Un banco necesita que, ante una caída regional, (1) la cuenta secundaria pase a **aceptar escrituras** y (2) las aplicaciones sigan conectándose a **la misma URL** sin cambiar su configuración.
¿Qué combinación corresponde?
A. Un replication group (todas las ediciones) y cambiar el DNS a mano.
B. Un clon de la cuenta y una network policy.
C. Un share directo hacia la cuenta secundaria.
D. Un **failover group** (Business Critical), que se promueve con `ALTER FAILOVER GROUP ... PRIMARY`, más **Client Redirect** con un objeto `CONNECTION`, que se promueve con `ALTER CONNECTION ... PRIMARY`.

---

**Pregunta 19** (5.1 Replicación: frecuencia y estado de la secundaria) [Seleccione 2 de 5]
Un replication group tiene `REPLICATION_SCHEDULE = '30 MINUTE'` hacia una cuenta secundaria.
¿Cuáles **dos** afirmaciones son correctas?
A. La secundaria refleja los cambios de la primaria al instante, como un share.
B. Las bases de datos de la secundaria son de **solo lectura** mientras sean secundarias.
C. Desde la secundaria se pueden ejecutar `INSERT` que luego vuelven a la primaria.
D. Los datos de la secundaria corresponden al **último refresco** completado: puede haber hasta unos 30 minutos (más la duración del refresco) de cambios que todavía no se replicaron.
E. La replicación no consume créditos.

---

**Pregunta 20** (5.1 Almacenamiento de Time Travel y Fail-safe) [Selección única]
FinOps quiere saber, **por tabla**, cuántos bytes corresponden a datos activos, a Time Travel, a Fail-safe y a datos retenidos por clones, incluidas las tablas eliminadas que todavía ocupan almacenamiento.
¿Qué vista usa?
A. `ACCOUNT_USAGE.STORAGE_USAGE`
B. `ACCOUNT_USAGE.TABLE_STORAGE_METRICS` (columnas `ACTIVE_BYTES`, `TIME_TRAVEL_BYTES`, `FAILSAFE_BYTES` y `RETAINED_FOR_CLONE_BYTES`).
C. `ACCOUNT_USAGE.DATABASE_STORAGE_USAGE_HISTORY`
D. `INFORMATION_SCHEMA.TABLES`, columna `BYTES`

---
---

# 🔑 Clave de respuestas — Tanda 1 (Módulo 5)

| # | Resp. | Explicación |
|---|---|---|
| 1 | **B** | Las tablas transitorias y temporales admiten **0 o 1 día** de Time Travel, en cualquier edición. |
| 2 | **D** | `OFFSET` está en **segundos** y es **negativo**: −60 × 30 = −1800. La opción A serían 30 segundos. |
| 3 | **A** | `BEFORE (STATEMENT => ...)` da el estado inmediatamente anterior a esa sentencia. `AT` incluye sus efectos. |
| 4 | **C** | Pedir un punto fuera de la retención da **error**. No se devuelven datos parciales ni de Fail-safe. |
| 5 | **A, D** | Al bajar la retención, lo que queda fuera pasa a Fail-safe. Al subirla, no se recupera lo que ya salió de Time Travel. |
| 6 | **B** | ✅ Verificado: `UNDROP` restaura **la versión más reciente** y falla si el nombre existe. Hay que renombrar y repetir el `UNDROP` hasta llegar a la versión buscada. |
| 7 | **C** | `UNDROP` **falla** si ya existe un objeto con ese nombre. |
| 8 | **D** | ✅ Verificado: al eliminar una base de datos (o un esquema), los hijos se retienen **el mismo tiempo que el contenedor**; su retención explícita no se respeta. |
| 9 | **B, E** | Fail-safe dura 7 días, es fijo, solo aplica a objetos permanentes, lo recupera solo el soporte y se factura. No se puede consultar ni usar con `UNDROP`. |
| 10 | **A** | Una tabla **transitoria** persiste entre sesiones y no tiene Fail-safe. Una permanente con retención 0 igual tiene 7 días de Fail-safe, y una temporal no sirve entre sesiones. |
| 11 | **C** | Un clon con `BEFORE (STATEMENT => ...)` es zero-copy y conserva el estado anterior al error. |
| 12 | **B** | ✅ Verificado: si un hijo tiene una retención más corta que el punto pedido, la clonación **falla**. |
| 13 | **C, E** | De permanente se puede clonar a transitoria, y de transitoria a temporal. **No** se puede pasar de transitoria o temporal a permanente, ni clonar una base de datos de un share. |
| 14 | **D** | Los hijos conservan sus privilegios, pero el **contenedor** clonado no hereda los suyos. |
| 15 | **A, B** | Los tasks clonados quedan **suspendidos** y las tablas clonadas **no heredan** los metadatos de carga. Un clon no duplica el almacenamiento al inicio. |
| 16 | **A** | Las bases de datos compartidas **no se clonan**. La alternativa es copiar los datos con CTAS a objetos propios. |
| 17 | **C** | Pruebas en la misma cuenta → clon. Tabla eliminada ayer → `UNDROP`. DR con escrituras → failover group (Business Critical). |
| 18 | **D** | El failover requiere un **failover group (Business Critical)**, y Client Redirect usa un objeto **`CONNECTION`** para mantener la URL. |
| 19 | **B, D** | La secundaria es de **solo lectura** y tiene los datos del **último refresco**. La replicación consume cómputo serverless y genera costos de transferencia. |
| 20 | **B** | `TABLE_STORAGE_METRICS` separa, por tabla, los bytes activos, de Time Travel, de Fail-safe y retenidos por clones. |

**Distribución de respuestas (selección única):** A ×3 · B ×4 · C ×4 · D ×4
# Módulo 5 — Banco de preguntas ultra-difíciles (Tanda 2: P21–P40)
## Snowflake SnowPro Core COF-C03 · Dominio 5: Colaboración de datos (10%)
### Foco: 5.2 Secure Data Sharing + 5.3 Marketplace, listings y Native Apps

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 21** (5.2 Una base de datos por share) [Selección única]
Un proveedor quiere compartir la vista segura `share_db.public.v_ventas`, que hace JOIN con la tabla `ref_db.public.monedas` (de **otra** base de datos). Agregó al share `USAGE` sobre `share_db` y su esquema, y `SELECT` sobre la vista. El consumidor recibe un error al consultarla.
¿Qué falta?
A. Agregar `ref_db` como segunda base de datos del share con `GRANT USAGE ON DATABASE ref_db TO SHARE ...`.
B. Convertir la vista en una vista estándar.
C. Otorgar al share **`REFERENCE_USAGE`** sobre `ref_db` (`GRANT REFERENCE_USAGE ON DATABASE ref_db TO SHARE s_ventas;`), que permite que una vista segura del share haga referencia a objetos de otra base de datos.
D. Clonar `ref_db.public.monedas` en el consumidor.

---

**Pregunta 22** (5.2 Objetos que se pueden compartir) [Seleccione 3 de 5]
¿Qué **tres** objetos se pueden agregar directamente a un share?
A. Una tabla
B. Una vista segura
C. Una vista estándar (no segura)
D. Una UDF segura
E. Un warehouse

---

**Pregunta 23** (5.2 Filtrar filas por consumidor) [Selección única]
Un proveedor comparte el mismo share con 40 clientes, y cada uno debe ver **solo sus propias filas** de `pedidos`. Los roles de cada cliente tienen nombres distintos que el proveedor no conoce.
¿Qué diseño corresponde?
A. Una masking policy con `IS_ROLE_IN_SESSION('CLIENTE_X')`.
B. 40 shares distintos, cada uno con una tabla filtrada.
C. Una vista segura filtrada con `CURRENT_ROLE()`.
D. Una vista segura que una `pedidos` con una tabla de mapeo (cliente → identificador de cuenta) y filtre con `WHERE m.cuenta = CURRENT_ACCOUNT()`.

---

**Pregunta 24** (5.2 Probar lo que verá el consumidor) [Selección única]
Antes de agregar una cuenta consumidora, el proveedor quiere **ver exactamente qué filas** devolverá la vista segura para el cliente `ACME_AR`, desde su propia cuenta.
¿Qué hace?
A. `ALTER SESSION SET SIMULATED_DATA_SHARING_CONSUMER = 'ACME_AR';` y consulta la vista.
B. `USE ROLE acme_ar;` y consulta la vista.
C. Crea una reader account de prueba.
D. Consulta `ACCOUNT_USAGE.ACCESS_HISTORY` después de compartir.

---

**Pregunta 25** (5.2 Roles de base de datos en shares) [Selección única]
Un proveedor quiere que, **dentro de un mismo share**, el consumidor pueda dar a algunos de sus roles acceso solo a las vistas resumidas, y a otros acceso también a las vistas de detalle.
¿Qué mecanismo corresponde?
A. Que el consumidor otorgue `IMPORTED PRIVILEGES` a cada rol y después revoque `SELECT` sobre las vistas de detalle.
B. Crear en la base de datos compartida **roles de base de datos** (por ejemplo, `lector_basico` y `lector_premium`), otorgarles las vistas que correspondan y agregarlos al share. El consumidor otorga cada rol de base de datos a sus roles de cuenta.
C. Crear dos shares.
D. Usar masking policies sobre las vistas de detalle.

---

**Pregunta 26** (5.2 Capacidades del consumidor) [Seleccione 2 de 5]
Una cuenta consumidora creó `prov_db` desde un share.
¿Cuáles **dos** acciones **puede** hacer?
A. `UPDATE prov_db.public.precios SET ...`
B. `SELECT * FROM prov_db.public.precios AT (OFFSET => -3600);`
C. `CREATE TABLE mi_db.public.precios_enriquecidos AS SELECT p.*, m.margen FROM prov_db.public.precios p JOIN mi_db.public.margenes m ON ...;`
D. `CREATE DATABASE prov_db_copia CLONE prov_db;`
E. `GRANT IMPORTED PRIVILEGES ON DATABASE prov_db TO ROLE analistas;`

---

**Pregunta 27** (5.2 Volver a compartir) [Selección única]
Una consultora recibe por un share directo los datos de un proveedor y quiere compartirlos tal cual, mediante otro share, con su cliente final.
¿Qué ocurre?
A. Puede hacerlo con `GRANT USAGE ON DATABASE prov_db TO SHARE s_cliente;`.
B. Puede hacerlo si los dos son Business Critical.
C. Puede hacerlo después de clonar la base de datos compartida.
D. No puede: un consumidor **no puede volver a compartir** objetos recibidos por un share directo. El proveedor original tendría que compartir directamente con el cliente final (o ella tendría que copiar los datos a objetos propios, si el contrato lo permite).

---

**Pregunta 28** (5.2/5.3 Compartir entre regiones) [Selección única]
Un proveedor en AWS us-east-1 quiere compartir datos con clientes en **Azure West Europe** y **GCP us-central1**, sin configurar a mano la replicación hacia cada región.
¿Qué opción corresponde?
A. Agregar las cuentas a un share directo con `ALTER SHARE ... ADD ACCOUNTS`.
B. Publicar un **listing** (privado o público) con **Cross-Cloud Auto-Fulfillment**, para que Snowflake replique automáticamente los datos a las regiones donde hay consumidores.
C. Crear reader accounts en cada región.
D. Descargar los datos con `COPY INTO` a buckets de cada región.

---

**Pregunta 29** (5.2 Quién paga qué) [Seleccione 2 de 5]
En un **share directo** entre dos cuentas de la misma región (el consumidor tiene su propia cuenta):
¿Cuáles **dos** afirmaciones son correctas?
A. El **proveedor** paga el **almacenamiento** de los datos compartidos.
B. El consumidor paga el almacenamiento de una copia de los datos.
C. Crear el share tiene un costo mensual fijo para el proveedor.
D. El **consumidor** paga el **cómputo** de sus consultas, con sus propios warehouses.
E. El proveedor paga el cómputo de las consultas del consumidor.

---

**Pregunta 30** (5.2 Revocar el acceso) [Selección única]
Un proveedor ejecuta `ALTER SHARE s_ventas REMOVE ACCOUNTS = acme.cliente_b;`. El consumidor `cliente_b` tenía tableros que consultaban la base de datos creada desde ese share.
¿Qué ocurre?
A. El consumidor conserva una copia de los datos hasta el próximo refresco.
B. El consumidor conserva el acceso durante 7 días (Fail-safe).
C. El acceso se pierde **de inmediato**: las consultas sobre esa base de datos fallan, porque el consumidor nunca tuvo una copia de los datos.
D. El consumidor puede recuperar el acceso con `UNDROP DATABASE`.

---

**Pregunta 31** (5.2 Business Critical y ediciones inferiores) [Selección única]
Un proveedor con cuenta **Business Critical** intenta agregar a un share una cuenta consumidora de edición **Enterprise**, y la operación es rechazada.
¿Qué explica la situación y cómo se resuelve, si el proveedor lo aprueba?
A. Por defecto, Snowflake **impide** compartir desde Business Critical hacia ediciones inferiores, para proteger los datos regulados. El proveedor puede permitirlo explícitamente con `SHARE_RESTRICTIONS = FALSE` al agregar la cuenta (con el privilegio `OVERRIDE SHARE RESTRICTIONS`).
B. Las cuentas Enterprise nunca pueden recibir shares.
C. Hay que crear una reader account en lugar del share.
D. Hay que bajar la cuenta del proveedor a Enterprise.

---

**Pregunta 32** (5.2 Reader accounts) [Seleccione 2 de 5]
Un proveedor quiere compartir datos con una ONG que **no tiene cuenta de Snowflake**.
¿Cuáles **dos** afirmaciones son correctas?
A. La ONG tiene que contratar su propia cuenta de Snowflake para recibir el share.
B. El proveedor crea la cuenta con `CREATE MANAGED ACCOUNT ong ADMIN_NAME = ..., ADMIN_PASSWORD = ..., TYPE = READER;` y luego la agrega al share.
C. La reader account solo puede consultar los shares del **proveedor que la creó**; no puede cargar sus propios datos ni recibir shares de otros proveedores.
D. La reader account puede volver a compartir los datos con terceros.
E. La ONG paga el cómputo que usa la reader account.

---

**Pregunta 33** (5.2 Controlar el costo de las reader accounts) [Selección única]
Un proveedor tiene 30 reader accounts para clientes chicos. A fin de mes descubre que una de ellas dejó un warehouse LARGE encendido varios días.
¿Qué medida es la más adecuada para evitarlo?
A. Pedirle al cliente que pague la diferencia.
B. Convertir la reader account en un share directo.
C. Eliminar todos los warehouses de las reader accounts.
D. Como el **proveedor paga** el cómputo de las reader accounts, conviene crear warehouses chicos con `AUTO_SUSPEND` bajo y asignarles **resource monitors** con cuotas y `SUSPEND`.

---

**Pregunta 34** (5.2 Data clean rooms) [Selección única]
Una cadena de supermercados y una marca de bebidas quieren medir **cuántos clientes en común** tienen y el efecto de una campaña, sin que ninguna de las dos vea los registros individuales de la otra, y limitando qué análisis se pueden ejecutar.
¿Qué opción corresponde?
A. Un share directo de las tablas de clientes en los dos sentidos.
B. Una reader account para la marca.
C. **Snowflake Data Clean Rooms**: plantillas de análisis aprobadas y controles de privacidad (por ejemplo, aggregation, projection y join policies), de modo que solo se obtienen resultados agregados.
D. Una vista segura con masking sobre el email.

---

**Pregunta 35** (5.3 Listing frente a share directo) [Seleccione 2 de 5]
¿Qué **dos** capacidades ofrece un **listing** que **no** ofrece un share directo?
A. Compartir datos sin copiarlos.
B. **Monetización** (listings de pago o con prueba) y metadatos como la descripción, consultas de ejemplo y términos de uso.
C. Dar acceso de solo lectura.
D. Usar vistas seguras.
E. **Alcance entre regiones y nubes** con auto-fulfillment, y **métricas de uso** de los consumidores para el proveedor.

---

**Pregunta 36** (5.3 Tipos de listing) [Selección única]
Tres necesidades:
1. Ofrecer un dataset de clima **a cualquier cliente de Snowflake** que lo busque.
2. Ofrecer un dataset de precios **solo a 5 socios** específicos.
3. Publicar datasets entre **unidades de negocio de la misma organización**, con descripción, dueño y control de acceso, en un catálogo interno.

¿Qué combinación es la correcta?
A. 1 = listing **público** en Snowflake Marketplace, 2 = listing **privado** para esas cuentas, 3 = listing **interno de la organización**
B. 1 = share directo, 2 = listing público, 3 = reader accounts
C. 1 = listing privado, 2 = listing público, 3 = share directo
D. 1 = reader account, 2 = clean room, 3 = replicación

---

**Pregunta 37** (5.3 Costo del auto-fulfillment) [Selección única]
Un proveedor publicó un listing con Cross-Cloud Auto-Fulfillment, y tiene consumidores en 4 regiones distintas de la suya.
¿Quién paga la replicación hacia esas regiones y qué controla el proveedor?
A. Cada consumidor paga la replicación hacia su región.
B. El **proveedor** paga la replicación (cómputo y transferencia) y el almacenamiento en cada región, y define la **frecuencia de refresco** de los datos replicados.
C. Snowflake no cobra el auto-fulfillment.
D. El costo se divide en partes iguales entre el proveedor y los consumidores.

---

**Pregunta 38** (5.3 Métricas para proveedores) [Selección única]
Un proveedor quiere saber **qué objetos y columnas consultan** sus consumidores y cuántas veces, para priorizar mejoras en su producto de datos.
¿Qué opción se lo permite?
A. Un share directo, consultando `ACCOUNT_USAGE.ACCESS_HISTORY` de su propia cuenta.
B. Pedirle a cada consumidor su `QUERY_HISTORY`.
C. Distribuir los datos con un **listing**, y consultar las vistas de uso de listings para proveedores (en `SNOWFLAKE.DATA_SHARING_USAGE`) o las analíticas de Provider Studio.
D. Crear una alerta sobre el share.

---

**Pregunta 39** (5.3 Componentes de una Native App) [Seleccione 2 de 5]
Un proveedor está construyendo su primera Native App.
¿Cuáles **dos** afirmaciones sobre sus componentes son correctas?
A. El **application package** contiene el código de la app (setup script, procedimientos, Streamlit, etc.), sus versiones y parches, y opcionalmente datos compartidos.
B. El archivo `manifest.yml` contiene los datos que se comparten con el consumidor.
C. El setup script se ejecuta en la cuenta del proveedor cada vez que un consumidor consulta la app.
D. El `manifest.yml` declara, entre otras cosas, el setup script, la versión y los **privilegios** y **referencias** a objetos del consumidor que la app necesita.
E. Las Native Apps solo pueden contener vistas seguras.

---

**Pregunta 40** (5.3 Ejecución de una Native App) [Selección única]
Una empresa instala desde el Marketplace una Native App de detección de fraude que tiene que analizar **sus propias** tablas de transacciones.
¿Qué afirmación es correcta?
A. La app copia las transacciones del consumidor a la cuenta del proveedor para analizarlas.
B. El proveedor paga todo el cómputo que use la app en la cuenta del consumidor.
C. El consumidor puede ver y modificar todo el código de los procedimientos de la app.
D. La app se ejecuta **en la cuenta del consumidor**, con su cómputo. Sus datos no salen de su cuenta: el consumidor le da acceso a sus tablas mediante privilegios o referencias que él aprueba, y el **código del proveedor queda protegido**.

---
---

# 🔑 Clave de respuestas — Tanda 2 (Módulo 5)

| # | Resp. | Explicación |
|---|---|---|
| 21 | **C** | Un share apunta a **una** base de datos. Para que una vista segura use objetos de otra base de datos, se otorga **`REFERENCE_USAGE`** sobre esa base al share. |
| 22 | **A, B, D** | Se comparten tablas y objetos **seguros** (vistas, vistas materializadas y UDF seguras). Las vistas no seguras y los warehouses no se comparten. |
| 23 | **D** | `CURRENT_ACCOUNT()` identifica la cuenta consumidora. Los roles del consumidor no los conoce el proveedor. |
| 24 | **A** | `SIMULATED_DATA_SHARING_CONSUMER` simula, en la cuenta del proveedor, lo que verá ese consumidor. |
| 25 | **B** | Los **roles de base de datos** en el share permiten repartir el acceso por niveles. `IMPORTED PRIVILEGES` da todo el contenido. |
| 26 | **C, E** | El consumidor puede consultar, unir con sus datos, copiar resultados a sus propias bases de datos y otorgar acceso a sus roles. **No** puede hacer DML, Time Travel ni clonar sobre los objetos compartidos. |
| 27 | **D** | Los consumidores **no pueden volver a compartir** objetos recibidos por un share directo. |
| 28 | **B** | Un share directo funciona solo en la misma región y nube. Para otras regiones, un **listing con auto-fulfillment**. |
| 29 | **A, D** | El proveedor paga el **almacenamiento**; el consumidor, el **cómputo**. Crear un share no tiene costo. |
| 30 | **C** | Como no hay copia, quitar al consumidor **corta el acceso al instante**. |
| 31 | **A** | Compartir desde Business Critical hacia una edición inferior está **bloqueado por defecto**; se habilita con `SHARE_RESTRICTIONS = FALSE`. |
| 32 | **B, C** | La reader account la crea el proveedor (`TYPE = READER`), solo consume los shares de ese proveedor, no carga datos y **el proveedor paga su cómputo**. |
| 33 | **D** | El proveedor paga el cómputo de las reader accounts, así que conviene controlarlo con warehouses chicos, `AUTO_SUSPEND` y **resource monitors**. |
| 34 | **C** | Los clean rooms permiten análisis conjunto con plantillas y políticas de privacidad, sin exponer registros individuales. |
| 35 | **B, E** | Los listings agregan monetización, metadatos, alcance entre regiones y métricas. Compartir sin copia, solo lectura y vistas seguras también existen en los shares directos. |
| 36 | **A** | Público = Marketplace. Privado = cuentas invitadas. Interno = catálogo dentro de la organización. |
| 37 | **B** | El auto-fulfillment lo **paga el proveedor**, y el proveedor define la frecuencia de refresco. |
| 38 | **C** | Las métricas de uso de los consumidores existen **con listings**. Con un share directo, el proveedor no ve la actividad del consumidor. |
| 39 | **A, D** | Application package = código, versiones y datos. `manifest.yml` = configuración, privilegios y referencias que solicita la app. El setup script se ejecuta al **instalar o actualizar**, en la cuenta del consumidor. |
| 40 | **D** | Una Native App se ejecuta en la **cuenta y con el cómputo del consumidor**, con acceso que él aprueba, y el código del proveedor queda protegido. |

**Distribución de respuestas (selección única):** A ×3 · B ×3 · C ×4 · D ×4