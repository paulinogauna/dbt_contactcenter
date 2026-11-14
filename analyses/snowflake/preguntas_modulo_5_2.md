# Módulo 5 — Banco de preguntas ultra-difíciles (Tandas 3 y 4: P41–P80)
## Snowflake SnowPro Core COF-C03 · Dominio 5: Colaboración de datos (10%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---
# TANDA 3 (P41–P60) · Foco: 5.1 Protección de datos
---

**Pregunta 41** (5.1 Retención por defecto) [Selección única]
En una cuenta **Enterprise** recién creada, sin ningún parámetro de retención configurado, un ingeniero crea una tabla permanente.
¿Qué retención de Time Travel tiene?
A. 0 días, hasta que se configure.
B. **1 día**, el valor por defecto en todas las ediciones. En Enterprise se puede subir hasta 90 días.
C. 90 días, porque es Enterprise.
D. 7 días, igual que Fail-safe.

---

**Pregunta 42** (5.1 Retención a nivel de cuenta) [Selección única]
En una cuenta Enterprise, el ACCOUNTADMIN ejecuta `ALTER ACCOUNT SET DATA_RETENTION_TIME_IN_DAYS = 90;`. Después se crean una tabla permanente y una tabla transitoria, sin indicar retención.
¿Qué retención tienen?
A. Las dos tienen 90 días.
B. Las dos tienen 1 día, porque el parámetro de cuenta solo afecta a las tablas existentes.
C. La permanente 90 días y la transitoria 90 días sin Fail-safe.
D. La permanente hereda **90 días**; la transitoria queda como máximo en **1 día**, porque es el límite de su tipo.

---

**Pregunta 43** (5.1 UNDROP SCHEMA) [Selección única]
Se ejecutó por error `DROP SCHEMA dw.marketing;`, que contenía 25 tablas y 10 vistas, dentro de la retención.
¿Qué hace `UNDROP SCHEMA dw.marketing;`?
A. Restaura el esquema **con todos los objetos** que contenía al momento del DROP.
B. Restaura el esquema vacío; las tablas se recuperan una por una.
C. Restaura solo las tablas; las vistas hay que recrearlas.
D. Falla, porque solo se pueden recuperar tablas con `UNDROP`.

---

**Pregunta 44** (5.1 Recuperar después de un TRUNCATE) [Selección única]
A las 11:00 se ejecutó `TRUNCATE TABLE pagos;` (query ID `01b6-...`) sobre una tabla permanente con 7 días de retención.
¿Cómo se recuperan los datos?
A. Con `UNDROP TABLE pagos;`, porque `TRUNCATE` equivale a un DROP.
B. No se pueden recuperar: `TRUNCATE` no deja historial.
C. Con Time Travel, por ejemplo `INSERT INTO pagos SELECT * FROM pagos BEFORE (STATEMENT => '01b6-...');`, o con un clon en ese punto.
D. Solo pidiéndolos al soporte de Snowflake desde Fail-safe.

---

**Pregunta 45** (5.1 CREATE OR REPLACE) [Selección única]
Un ingeniero ejecutó por error `CREATE OR REPLACE TABLE clientes (id INT);` sobre una tabla permanente `clientes` que tenía 5 millones de filas, y la tabla quedó vacía.
¿Cómo se recupera la versión anterior?
A. Con `SELECT * FROM clientes AT (OFFSET => -600);` sobre la tabla nueva.
B. `CREATE OR REPLACE` **elimina** la tabla anterior y crea una nueva, así que la versión anterior queda como tabla eliminada: hay que renombrar la actual (por ejemplo, `ALTER TABLE clientes RENAME TO clientes_vacia;`) y ejecutar `UNDROP TABLE clientes;`.
C. Con `UNDROP TABLE clientes;` directamente, sin renombrar.
D. No se puede recuperar.

---

**Pregunta 46** (5.1 Almacenamiento de Time Travel) [Seleccione 2 de 5]
Una tabla de 10 TB con 30 días de retención recibe un `UPDATE` diario que modifica alrededor del 2% de sus micro-particiones.
¿Cuáles **dos** afirmaciones son correctas?
A. Time Travel guarda solo las **versiones anteriores de las micro-particiones modificadas**, no una copia completa de la tabla por día.
B. Time Travel guarda una copia completa de 10 TB por cada día de retención.
C. El almacenamiento de Time Travel no se factura.
D. Cuanto **más DML** y más días de retención, más almacenamiento de Time Travel (y luego de Fail-safe) se acumula y se factura.
E. Bajar la retención a 0 elimina también el Fail-safe de la tabla.

---

**Pregunta 47** (5.1 Fail-safe después de un DROP DATABASE) [Selección única]
Una base de datos permanente con 3 días de retención se eliminó hace **6 días**. El equipo intenta `UNDROP DATABASE` y falla.
¿Qué opciones tiene?
A. Ninguna: los datos ya se purgaron.
B. Ejecutar `UNDROP DATABASE ... FROM FAILSAFE;`.
C. La base de datos está en **Fail-safe** (días 4 a 10 desde el DROP): solo se puede intentar recuperar con el **soporte de Snowflake**, con el mejor esfuerzo posible.
D. Restaurarla desde Time Travel con `AT (OFFSET => ...)`.

---

**Pregunta 48** (5.1 Retención 0 en una tabla permanente) [Selección única]
Un ingeniero pone `DATA_RETENTION_TIME_IN_DAYS = 0` en una tabla **permanente** para "no pagar historial".
¿Qué ocurre?
A. La tabla deja de tener Time Travel (no se puede usar `AT`/`BEFORE` ni `UNDROP`), pero **sigue teniendo 7 días de Fail-safe** (y su costo), porque es permanente.
B. La tabla se convierte en transitoria.
C. La tabla deja de tener Time Travel y Fail-safe.
D. La sentencia falla, porque las tablas permanentes requieren al menos 1 día.

---

**Pregunta 49** (5.1 Independencia del clon) [Selección única]
Se crea `CREATE TABLE ventas_dev CLONE ventas;`. Después, un desarrollador borra el 50% de las filas de `ventas_dev`.
¿Qué pasa con `ventas`?
A. Pierde el mismo 50% de las filas, porque comparte las micro-particiones.
B. Queda bloqueada hasta que se elimine el clon.
C. Se marca como modificada.
D. **No cambia**: el clon es un objeto independiente. Los cambios en uno no afectan al otro, aunque compartan las micro-particiones que no se modificaron.

---

**Pregunta 50** (5.1 Almacenamiento de un clon) [Seleccione 2 de 5]
`prod.ventas` (8 TB) se clona en `dev.ventas`. En la semana siguiente, en `prod.ventas` se modifica el 5% de las micro-particiones y en `dev.ventas` el 10%.
¿Cuáles **dos** afirmaciones son correctas?
A. El clon ocupa 8 TB desde el primer momento.
B. Las micro-particiones **sin cambios** se siguen compartiendo entre las dos tablas, sin almacenamiento duplicado.
C. Los cambios en `prod.ventas` se ven en `dev.ventas`.
D. El almacenamiento total es siempre 16 TB.
E. Los cambios de cada tabla generan **micro-particiones nuevas** propias de esa tabla, que suman almacenamiento.

---

**Pregunta 51** (5.1 Clonar con privilegios) [Selección única]
Se quiere reemplazar la tabla `rpt.resumen` por un clon de `stg.resumen_nuevo`, conservando los `SELECT` que tienen 6 roles sobre `rpt.resumen`.
¿Qué sentencia corresponde?
A. `CREATE OR REPLACE TABLE rpt.resumen CLONE stg.resumen_nuevo;`, que conserva los grants automáticamente.
B. `CREATE TABLE rpt.resumen CLONE stg.resumen_nuevo WITH GRANTS;`
C. `CREATE OR REPLACE TABLE rpt.resumen CLONE stg.resumen_nuevo COPY GRANTS;`, que copia los privilegios de la tabla que se reemplaza.
D. No se puede: hay que volver a otorgar los privilegios a mano.

---

**Pregunta 52** (5.1 Restaurar con un clon y SWAP) [Selección única]
Un `UPDATE` erróneo corrompió `catalogo`. El equipo creó `catalogo_ok` con `CLONE catalogo BEFORE (STATEMENT => '...')` y quiere **intercambiar** las dos tablas de forma atómica, para que las aplicaciones sigan apuntando a `catalogo`.
¿Qué sentencia corresponde?
A. `RENAME TABLE catalogo_ok TO catalogo;`
B. `ALTER TABLE catalogo SWAP WITH catalogo_ok;`
C. `UNDROP TABLE catalogo;`
D. `INSERT OVERWRITE INTO catalogo SELECT * FROM catalogo;`

---

**Pregunta 53** (5.1 Bases de datos secundarias) [Selección única]
En la cuenta secundaria de un replication group, un analista intenta `CREATE TABLE dw_replica.public.tmp (id INT);` dentro de la base de datos **replicada**, y falla.
¿Por qué?
A. Le falta `CREATE TABLE` en el esquema.
B. Hay que hacer un `REFRESH` antes.
C. Las cuentas secundarias no tienen warehouses.
D. Las bases de datos **secundarias** son de **solo lectura**: no se pueden crear ni modificar objetos en ellas. Puede trabajar en una base de datos local de esa cuenta.

---

**Pregunta 54** (5.1 Replicación entre nubes) [Selección única]
Una organización tiene la cuenta primaria en **AWS** us-east-1 y quiere una cuenta secundaria en **Azure** East US 2.
¿Qué es correcto?
A. La replicación funciona **entre regiones y entre proveedores de nube**, siempre que las cuentas estén en la **misma organización**.
B. La replicación solo funciona dentro del mismo proveedor de nube.
C. La replicación solo funciona dentro de la misma región.
D. Hay que exportar los datos con COPY e importarlos en Azure.

---

**Pregunta 55** (5.1 Costos de la replicación) [Seleccione 2 de 5]
¿Cuáles **dos** costos genera la replicación de una base de datos de 20 TB hacia otra región?
A. Un costo fijo por la creación del replication group.
B. Créditos de los warehouses de la cuenta primaria por cada consulta de los usuarios.
C. **Transferencia de datos** entre regiones (o nubes) en cada refresco.
D. **Cómputo** (serverless) para los refrescos y **almacenamiento** de la copia en la cuenta secundaria.
E. Nada: la replicación está incluida en la licencia.

---

**Pregunta 56** (5.1 Client Redirect) [Selección única]
Después de configurar Client Redirect, las aplicaciones se conectan con `acme-conn_prod.snowflakecomputing.com`.
¿Qué representa esa URL?
A. El account locator de la cuenta primaria.
B. La URL de un objeto **`CONNECTION`**: siempre apunta a la cuenta que está como primaria. Al promover otra cuenta con `ALTER CONNECTION ... PRIMARY`, las aplicaciones se redirigen sin cambiar su configuración.
C. Una URL de PrivateLink.
D. La URL de una reader account.

---

**Pregunta 57** (5.1/5.2 Replicación frente a sharing) [Selección única]
Una empresa tiene la cuenta en AWS us-east-1 y quiere que **su propia** cuenta en Europa (de la misma organización) tenga una **copia física** de una base de datos para que los usuarios de Europa la consulten con baja latencia.
¿Qué mecanismo corresponde?
A. Un share directo, que funciona entre regiones.
B. Un clon de la base de datos.
C. Un **replication group** (o la replicación de la base de datos) hacia la cuenta de Europa, que mantiene una copia de solo lectura actualizada con refrescos.
D. Una reader account en Europa.

---

**Pregunta 58** (5.1/5.2 Replicar shares) [Selección única]
Un proveedor tiene un share directo con clientes de us-east-1, y quiere ofrecer **el mismo share** a clientes de eu-west-1 **sin usar listings**.
¿Qué opción corresponde?
A. Agregar las cuentas de eu-west-1 al share directo.
B. Crear un clon del share.
C. Crear reader accounts en eu-west-1.
D. Replicar la base de datos **y el share** (con un replication group que incluya `DATABASES` y `SHARES`) hacia una cuenta propia en eu-west-1, y desde ahí agregar a los consumidores de esa región.

---

**Pregunta 59** (5.1 Elegir el mecanismo) [Selección única]
Tres incidentes:
1. Un analista borró filas por error hace **2 horas**.
2. Una tabla permanente se eliminó hace **12 días** y tenía 3 días de retención.
3. Se cayó la región de AWS donde está la cuenta.

¿Qué mecanismo corresponde a cada uno?
A. 1 = **Time Travel** (`AT`/`BEFORE`), 2 = **ya no es recuperable** (pasaron Time Travel y los 7 días de Fail-safe), 3 = **failover** a otra región (failover group).
B. 1 = Fail-safe, 2 = UNDROP, 3 = clon
C. 1 = replicación, 2 = Fail-safe, 3 = Time Travel
D. 1 = UNDROP, 2 = Time Travel, 3 = reader account

---

**Pregunta 60** (5.1 Privilegios para UNDROP) [Selección única]
Un analista con el rol `ANALISTA` (que solo tenía `SELECT` sobre la tabla) intenta `UNDROP TABLE ventas.public.pedidos;` y recibe un error de privilegios.
¿Qué se necesita?
A. Solo `SELECT` sobre la tabla eliminada.
B. El rol ACCOUNTADMIN, obligatoriamente.
C. `OWNERSHIP` sobre la tabla eliminada y el privilegio de crear tablas en el esquema.
D. `MONITOR` sobre el esquema.

---
# TANDA 4 (P61–P80) · Foco: 5.2 Sharing + 5.3 Marketplace y Native Apps
---

**Pregunta 61** (5.2 Crear shares) [Selección única]
El líder de datos (rol `DATA_PROD`) tiene que crear shares hacia socios, sin usar ACCOUNTADMIN.
¿Qué privilegio necesita?
A. El privilegio de cuenta **`CREATE SHARE`** (que tiene ACCOUNTADMIN por defecto y se puede otorgar), además de la propiedad o los privilegios necesarios para otorgar sobre los objetos que va a compartir.
B. `IMPORT SHARE`.
C. `CREATE DATABASE`.
D. `MANAGE GRANTS`, obligatoriamente.

---

**Pregunta 62** (5.2 Consumir un share) [Selección única]
En la cuenta consumidora, el rol `DATA_CONSUMER` tiene que crear la base de datos a partir de un share recibido.
¿Qué privilegios necesita?
A. `CREATE SHARE`.
B. `OWNERSHIP` sobre el share.
C. `USAGE` sobre el share del proveedor.
D. **`IMPORT SHARE`** y **`CREATE DATABASE`** (a nivel de cuenta). ACCOUNTADMIN los tiene por defecto.

---

**Pregunta 63** (5.2 Shares entrantes y salientes) [Selección única]
Un administrador ejecuta `SHOW SHARES;` en una cuenta que comparte datos y también los recibe.
¿Cómo distingue unos de otros?
A. Por el nombre: los entrantes empiezan con `IN_`.
B. Por la columna **`kind`**: `OUTBOUND` para los shares que crea la cuenta e `INBOUND` para los que recibe de otros proveedores.
C. Hay que ejecutar `SHOW INBOUND SHARES` y `SHOW OUTBOUND SHARES` por separado.
D. No se puede distinguir.

---

**Pregunta 64** (5.2 Una base de datos por share) [Selección única]
Un consumidor creó `prov_v1` desde el share `PROV.S_DATOS`, e intenta crear otra base de datos, `prov_v2`, desde el **mismo** share para separar el acceso de dos equipos.
¿Qué ocurre?
A. Se crea, y las dos bases de datos son independientes.
B. Se crea, pero de solo lectura.
C. **Falla**: desde cada share se puede crear **una sola** base de datos. Para separar el acceso, se usan roles (o roles de base de datos del share).
D. Se crea, y la anterior se elimina.

---

**Pregunta 65** (5.2 Datos al día) [Selección única]
A las 10:00, el proveedor inserta 50.000 filas nuevas en una tabla compartida. A las 10:01, un consumidor consulta esa tabla desde su base de datos compartida.
¿Qué ve?
A. Las filas nuevas, porque el consumidor lee **directamente** los datos del proveedor: no hay copia ni refresco.
B. Los datos de ayer, hasta el refresco nocturno.
C. Los datos de la última replicación.
D. Las filas nuevas, solo si ejecuta `ALTER DATABASE ... REFRESH`.

---

**Pregunta 66** (5.2 Objetos seguros en shares) [Seleccione 2 de 5]
Un proveedor quiere agregar varios objetos a un share.
¿Qué **dos** se pueden agregar?
A. Una vista materializada **no segura**.
B. Una **vista materializada segura**.
C. Una **tabla** (incluidas tablas transitorias o dinámicas, según el soporte vigente).
D. Un stored procedure.
E. Un stage interno con archivos.

---

**Pregunta 67** (5.2 Agregar consumidores) [Selección única]
Un proveedor en AWS us-east-1 ejecuta `ALTER SHARE s_ventas ADD ACCOUNTS = socio_org.socio_cuenta;`, y la cuenta del socio está en AWS us-west-2.
¿Qué ocurre?
A. Funciona, porque es el mismo proveedor de nube.
B. Funciona, pero con una latencia de 24 horas.
C. Snowflake crea una réplica automáticamente.
D. No funciona como share directo: los shares directos solo llegan a cuentas de la **misma región**. Para us-west-2 se usa un **listing con auto-fulfillment** o la replicación hacia una cuenta propia en esa región.

---

**Pregunta 68** (5.2 Reader accounts) [Seleccione 2 de 5]
Un proveedor creó la reader account `rd_cliente`.
¿Cuáles **dos** afirmaciones son correctas?
A. El administrador de la reader account puede crear **warehouses, usuarios y roles** dentro de ella para consultar los datos compartidos.
B. La reader account puede obtener listings del Marketplace.
C. La reader account puede cargar sus propios datos con Snowpipe.
D. La reader account puede volver a compartir los datos con otra cuenta.
E. El **proveedor** paga el cómputo y el almacenamiento que use la reader account.

---

**Pregunta 69** (5.2 Monitorear reader accounts) [Selección única]
Un proveedor quiere saber cuántos créditos consumió **cada** una de sus 25 reader accounts el mes pasado, para cobrárselo a sus clientes.
¿Dónde lo consulta?
A. En `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` de cada reader account, con su propio rol.
B. En las vistas de **`SNOWFLAKE.READER_ACCOUNT_USAGE`** (por ejemplo, el historial de medición de warehouses), desde la cuenta del proveedor.
C. En `ORGANIZATION_USAGE`, porque las reader accounts son cuentas de la organización.
D. No se puede saber.

---

**Pregunta 70** (5.2 Share o clean room) [Selección única]
Una aseguradora y un banco quieren calcular **cuántos clientes en común** tienen. Ninguna de las dos partes puede ver las filas de la otra, y ninguna quiere que la otra pueda hacer consultas libres sobre sus datos.
¿Qué opción corresponde?
A. Un share directo en los dos sentidos, con vistas seguras.
B. Una reader account para cada parte.
C. Un **data clean room**, con análisis aprobados (plantillas) y controles de privacidad que solo devuelven resultados agregados.
D. Una replicación cruzada entre las dos cuentas.

---

**Pregunta 71** (5.2 Controles de un clean room) [Selección única]
En un clean room, el proveedor quiere que el consumidor solo pueda **cruzar** los datos por `email_hash`, y nunca por otras columnas, como `telefono` o `direccion`.
¿Qué tipo de política corresponde?
A. Una masking policy sobre `telefono`.
B. Una aggregation policy con `MIN_GROUP_SIZE`.
C. Una row access policy.
D. Una **join policy**, que define por qué columnas se puede unir la tabla.

---

**Pregunta 72** (5.3 Modalidades de los listings) [Selección única]
Un proveedor quiere que los consumidores puedan **probar** su dataset por un tiempo limitado antes de pagar, y después cobrar una suscripción mensual que Snowflake facture.
¿Qué opción corresponde?
A. Un **listing de pago** (con un plan de suscripción) que ofrezca una **prueba limitada** (*trial*).
B. Un share directo con una reader account.
C. Un listing gratuito, cobrando por fuera.
D. Un clean room.

---

**Pregunta 73** (5.3 Listings personalizados) [Selección única]
En un listing público, el proveedor no quiere dar acceso inmediato: cada consumidor tiene que **solicitarlo**, y el proveedor prepara un dataset **específico** para cada uno (por ejemplo, solo su región).
¿Qué tipo de listing corresponde?
A. Un listing gratuito estándar.
B. Un listing **personalizado** (por solicitud): el consumidor pide el acceso y el proveedor lo aprueba y entrega los datos.
C. Un listing interno de la organización.
D. Un share directo.

---

**Pregunta 74** (5.3 Obtener un listing) [Selección única]
Un analista encuentra en el Marketplace un listing gratuito de datos meteorológicos y hace clic en **Get**.
¿Qué ocurre en su cuenta?
A. Se copian los datos a una tabla propia, que se cobra como almacenamiento.
B. Se crea una reader account.
C. Se crea una **base de datos** (de solo lectura) con los datos del proveedor, y se elige qué roles pueden acceder. Los datos no se copian a su almacenamiento.
D. Se descarga un archivo CSV.

---

**Pregunta 75** (5.3 Frescura de los datos con auto-fulfillment) [Selección única]
Un consumidor en Azure West Europe ve datos de un listing con **un día de atraso**, mientras los consumidores de la región del proveedor ven los datos al instante.
¿Qué lo explica?
A. Es un error del listing.
B. El consumidor tiene que ejecutar `REFRESH`.
C. Los listings siempre tienen un día de atraso.
D. Con **Cross-Cloud Auto-Fulfillment**, los datos se **replican** a las otras regiones según la **frecuencia de refresco** que define el proveedor (en este caso, diaria). En la región del proveedor, el acceso es directo.

---

**Pregunta 76** (5.3 Distribuir una Native App) [Selección única]
Un proveedor terminó su Native App y quiere que **cualquier cliente** de Snowflake la pueda encontrar e instalar.
¿Cómo la distribuye?
A. Publicando un **listing** (público, en el Marketplace) asociado a su **application package**.
B. Con un share directo de la base de datos con el código.
C. Enviando el setup script por correo.
D. Con una reader account por cliente.

---

**Pregunta 77** (5.3 Acceso de una Native App a los datos del consumidor) [Selección única]
Una Native App necesita leer la tabla de transacciones del consumidor, cuyo nombre varía según el cliente.
¿Cómo obtiene ese acceso?
A. Lee automáticamente cualquier tabla de la cuenta.
B. La app declara en su `manifest.yml` una **referencia** (por ejemplo, a "una tabla de transacciones"), y el **consumidor** la vincula a su tabla real y le otorga el privilegio necesario, normalmente desde la interfaz de la app.
C. El proveedor recibe un share con la tabla del consumidor.
D. El consumidor tiene que darle ACCOUNTADMIN a la app.

---

**Pregunta 78** (5.3 Versiones de una Native App) [Selección única]
Un proveedor corrigió un error en su Native App y quiere que los consumidores instalados reciban la corrección **sin reinstalar**.
¿Qué hace?
A. Les pide a los consumidores que eliminen y vuelvan a crear la app.
B. Crea un listing nuevo.
C. Agrega un **parche** (o una versión nueva) al application package y actualiza la **release directive**, para que los consumidores se actualicen automáticamente a esa versión.
D. Modifica directamente los objetos en la cuenta de cada consumidor.

---

**Pregunta 79** (5.3 Diagnóstico de una Native App) [Selección única]
Un proveedor necesita ver los **logs y trazas** de errores que genera su Native App en las cuentas de los consumidores, para darles soporte.
¿Qué mecanismo corresponde?
A. Consultar el `QUERY_HISTORY` de las cuentas de los consumidores.
B. Pedir a cada consumidor un share de su `ACCOUNT_USAGE`.
C. Instalar SnowCD en las cuentas de los consumidores.
D. **Event sharing**: el consumidor habilita compartir los eventos (logs y trazas) de la app, que llegan a la event table del proveedor.

---

**Pregunta 80** (5.3 Catálogo interno de la organización) [Selección única]
Una multinacional con 12 cuentas quiere que las unidades de negocio **publiquen y descubran** datasets **solo dentro de la organización**, con descripción, dueño, documentación y solicitudes de acceso, sin exponerlos en el Marketplace público.
¿Qué opción corresponde?
A. **Listings internos de la organización** (un catálogo o Marketplace interno).
B. Un listing público con restricción por país.
C. Reader accounts entre las cuentas.
D. Clones entre las cuentas.

---
---

# 🔑 Clave de respuestas — Tandas 3 y 4 (P41–P80)

| # | Resp. | Explicación |
|---|---|---|
| 41 | **B** | El valor por defecto es **1 día** en todas las ediciones; Enterprise permite subirlo hasta 90. |
| 42 | **D** | Las tablas heredan la retención de la cuenta, pero las transitorias tienen un máximo de 1 día. |
| 43 | **A** | `UNDROP SCHEMA` restaura el esquema con todos sus objetos. |
| 44 | **C** | `TRUNCATE` es un DML: los datos se recuperan con Time Travel (`BEFORE`) o con un clon. |
| 45 | **B** | `CREATE OR REPLACE` elimina la versión anterior. Se recupera renombrando la actual y haciendo `UNDROP`. |
| 46 | **A, D** | Time Travel guarda solo las particiones modificadas, y su costo crece con el DML y con la retención. Una permanente con retención 0 sigue teniendo Fail-safe. |
| 47 | **C** | Pasado Time Travel, durante 7 días solo la puede recuperar el **soporte** desde Fail-safe. |
| 48 | **A** | Una tabla permanente con retención 0 no tiene Time Travel, pero sí 7 días de **Fail-safe**. |
| 49 | **D** | El clon es independiente: los cambios en uno no afectan al otro. |
| 50 | **B, E** | Las particiones sin cambios se comparten; cada tabla paga por las particiones que modifica. |
| 51 | **C** | `COPY GRANTS` conserva los privilegios de la tabla que se reemplaza. |
| 52 | **B** | `ALTER TABLE ... SWAP WITH` intercambia las tablas de forma atómica. |
| 53 | **D** | Las bases de datos secundarias son de **solo lectura**. |
| 54 | **A** | La replicación funciona entre regiones **y entre nubes**, dentro de la misma organización. |
| 55 | **C, D** | Transferencia de datos + cómputo serverless de los refrescos + almacenamiento en la secundaria. |
| 56 | **B** | La URL de un objeto `CONNECTION` (Client Redirect) siempre apunta a la cuenta primaria vigente. |
| 57 | **C** | Una copia física en otra región para **tu propia** cuenta se logra con replicación. Los shares no copian datos ni cruzan regiones. |
| 58 | **D** | Para compartir en otra región sin listings, se replica la base de datos y el share hacia una cuenta propia de esa región. |
| 59 | **A** | 2 horas → Time Travel. Eliminada hace 12 días con 3 de retención → pasaron 3 + 7 días, ya no se puede recuperar. Caída regional → failover. |
| 60 | **C** | `UNDROP` requiere `OWNERSHIP` sobre el objeto y poder crear objetos en el contenedor. |
| 61 | **A** | Crear shares requiere el privilegio de cuenta `CREATE SHARE`, que se puede delegar. |
| 62 | **D** | El consumidor necesita `IMPORT SHARE` y `CREATE DATABASE`. |
| 63 | **B** | La columna `kind` de `SHOW SHARES` distingue `INBOUND` de `OUTBOUND`. |
| 64 | **C** | Una sola base de datos por share en cada cuenta consumidora. |
| 65 | **A** | No hay copia: el consumidor ve los cambios del proveedor al instante. |
| 66 | **B, C** | Se comparten tablas y objetos **seguros**. No se comparten vistas materializadas no seguras, procedimientos ni stages. |
| 67 | **D** | Los shares directos funcionan solo dentro de la misma región. Para otra región: listing con auto-fulfillment o replicación. |
| 68 | **A, E** | La reader account puede crear warehouses, usuarios y roles, y el **proveedor** paga su consumo. No usa el Marketplace, no carga datos y no vuelve a compartir. |
| 69 | **B** | `READER_ACCOUNT_USAGE` muestra el consumo de las reader accounts desde la cuenta del proveedor. |
| 70 | **C** | Análisis conjunto sin exponer filas ni permitir consultas libres → **clean room**. |
| 71 | **D** | Las **join policies** restringen por qué columnas se puede unir una tabla. |
| 72 | **A** | Un listing de pago con plan de suscripción y prueba limitada. |
| 73 | **B** | Un listing **personalizado** requiere solicitud y aprobación del proveedor. |
| 74 | **C** | **Get** crea una base de datos de solo lectura, sin copiar los datos. |
| 75 | **D** | Con auto-fulfillment, la frescura en otras regiones depende de la **frecuencia de refresco** que define el proveedor. |
| 76 | **A** | Las Native Apps se distribuyen con **listings** asociados a un application package. |
| 77 | **B** | Las **referencias** del manifest permiten que el consumidor vincule sus objetos y apruebe el acceso. |
| 78 | **C** | Versiones y parches + **release directive** actualizan a los consumidores sin reinstalar. |
| 79 | **D** | El **event sharing** envía los logs y trazas de la app (con la aprobación del consumidor) al proveedor. |
| 80 | **A** | Los listings internos crean un catálogo dentro de la organización. |

**Distribución de respuestas (selección única):** A ×9 · B ×8 · C ×9 · D ×9