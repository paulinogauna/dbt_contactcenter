# Módulo 2 — Banco de preguntas ultra-difíciles (Tandas 4 y 5: P61–P100)
## Snowflake SnowPro Core COF-C03 · Dominio 2: Gestión de cuentas y gobernanza (20%)

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---
# TANDA 4 (P61–P80) · Foco: 2.1 Seguridad
---

**Pregunta 61** (2.1 Rol PUBLIC) [Selección única]
Un desarrollador ejecutó por error `GRANT SELECT ON TABLE rrhh.public.salarios TO ROLE PUBLIC;` (y PUBLIC ya tenía `USAGE` sobre la base de datos y el esquema).
¿Cuál es el impacto?
A. Ninguno, porque PUBLIC es un rol vacío que no se asigna a usuarios.
B. Solo ACCOUNTADMIN puede ver la tabla.
C. **Todos los usuarios** de la cuenta (y todos los roles, porque PUBLIC está en la base de la jerarquía) pueden leer la tabla de salarios, siempre que tengan un warehouse.
D. Solo los usuarios creados después del grant pueden verla.

---

**Pregunta 62** (2.1 ORGADMIN frente a ACCOUNTADMIN) [Selección única]
Una organización con 8 cuentas quiere que un equipo central pueda **crear cuentas nuevas y ver el consumo de todas**, pero **sin** administrar los datos ni los usuarios dentro de cada cuenta.
¿Qué rol corresponde?
A. **ORGADMIN** (o GLOBALORGADMIN en la cuenta de organización), que opera a nivel de organización y no administra los objetos internos de cada cuenta.
B. ACCOUNTADMIN en cada una de las 8 cuentas.
C. SECURITYADMIN en la cuenta principal.
D. SYSADMIN con roles secundarios.

---

**Pregunta 63** (2.1 Buenas prácticas con ACCOUNTADMIN) [Seleccione 2 de 5]
¿Cuáles **dos** son buenas prácticas recomendadas para el rol ACCOUNTADMIN?
A. Asignarlo como **rol por defecto** de los administradores, para que no tengan que cambiar de rol.
B. Asignarlo a **al menos dos usuarios**, para no perder el acceso si uno no está disponible.
C. Usarlo para crear todos los objetos de datos, para centralizar la propiedad.
D. Exigir **MFA** a todos los usuarios que lo tengan.
E. Otorgarlo a los usuarios de servicio para simplificar los permisos.

---

**Pregunta 64** (2.1 Dirección de la herencia) [Selección única]
Un administrador ejecuta `GRANT ROLE analista TO ROLE gerente;`.
¿Qué ocurre?
A. `analista` hereda todos los privilegios de `gerente`.
B. Los dos roles comparten los privilegios en ambos sentidos.
C. Los usuarios con `analista` pasan a tener también `gerente`.
D. `gerente` **hereda** todos los privilegios de `analista` (el rol otorgado queda "debajo" del que lo recibe).

---

**Pregunta 65** (2.1 Grants circulares) [Selección única]
Ya existe `GRANT ROLE a TO ROLE b;`. Un administrador intenta `GRANT ROLE b TO ROLE a;`.
¿Qué ocurre?
A. Se crea una jerarquía circular, y los dos roles quedan con los mismos privilegios.
B. **Falla**: Snowflake no permite grants que generen un ciclo en la jerarquía de roles.
C. Se reemplaza el grant anterior.
D. Funciona solo si lo ejecuta ACCOUNTADMIN.

---

**Pregunta 66** (2.1 Comandos SHOW GRANTS) [Selección única]
Un auditor quiere saber **a qué usuarios y roles se otorgó** el rol `FINANZAS_LECTOR`.
¿Qué comando corresponde?
A. `SHOW GRANTS TO ROLE finanzas_lector;`
B. `SHOW GRANTS ON ROLE finanzas_lector;`
C. `SHOW GRANTS OF ROLE finanzas_lector;`
D. `SHOW ROLES LIKE 'FINANZAS_LECTOR';`

---

**Pregunta 67** (2.1 WITH GRANT OPTION y revocación) [Selección única]
`DATA_OWNER` otorgó `SELECT ... WITH GRANT OPTION` al rol `STEWARD`, y `STEWARD` a su vez otorgó ese `SELECT` a `ANALISTA`. Ahora `DATA_OWNER` quiere quitarle el privilegio a `STEWARD` **y** a todos los que lo recibieron a través de él.
¿Qué opción corresponde?
A. `REVOKE SELECT ON TABLE t FROM ROLE steward CASCADE;`
B. `REVOKE SELECT ON TABLE t FROM ROLE steward RESTRICT;`, que también revoca a los demás.
C. `DROP ROLE steward;`, que es la única forma.
D. No se puede revocar un privilegio otorgado con `GRANT OPTION`.

---

**Pregunta 68** (2.1 Propiedad de objetos) [Selección única]
¿Qué afirmación sobre el privilegio `OWNERSHIP` es correcta?
A. Un objeto puede tener varios roles propietarios a la vez.
B. Un usuario puede ser propietario de un objeto sin pasar por un rol.
C. `OWNERSHIP` se otorga junto con `SELECT` automáticamente.
D. Cada objeto tiene **un solo rol propietario**, y la propiedad se transfiere con `GRANT OWNERSHIP ... TO ROLE ...`.

---

**Pregunta 69** (2.1 DAC) [Selección única]
El rol `MKT_ENG` creó la tabla `campanas` en un esquema **normal** (sin managed access) y, sin consultar a nadie, otorga `SELECT` sobre ella al rol `VENTAS`.
¿Qué modelo de control de acceso explica que pueda hacerlo?
A. RBAC, porque los privilegios están en roles.
B. **DAC (Discretionary Access Control)**: el propietario de un objeto decide a quién darle acceso.
C. ABAC.
D. MAC, porque Snowflake asigna los permisos por etiquetas.

---

**Pregunta 70** (2.1 Managed access y future grants) [Selección única]
En el esquema `fin.reportes`, con **managed access**, el ingeniero `ETL_DEV` (propietario de varias tablas del esquema) intenta `GRANT SELECT ON FUTURE TABLES IN SCHEMA fin.reportes TO ROLE bi;` y la sentencia falla.
¿Quién puede definir ese future grant?
A. Cualquier rol con `CREATE TABLE` en el esquema.
B. Solo ACCOUNTADMIN.
C. El **propietario del esquema** o un rol con **`MANAGE GRANTS`** (por ejemplo, SECURITYADMIN).
D. El propietario de la base de datos, siempre que no sea el del esquema.

---

**Pregunta 71** (2.1 Aislar el rol primario) [Selección única]
Un usuario tiene varios roles secundarios activos y no sabe si una consulta funciona **gracias a su rol primario** o a alguno de los secundarios. Quiere probarlo solo con el primario.
¿Qué hace?
A. Ejecuta `USE SECONDARY ROLES NONE;` y repite la consulta.
B. Cierra la sesión, porque no se pueden desactivar.
C. Ejecuta `USE ROLE NONE;`.
D. Ejecuta `ALTER USER ... UNSET DEFAULT_ROLE;`.

---

**Pregunta 72** (2.1 Alcance de los roles de base de datos) [Selección única]
Un administrador crea `CREATE DATABASE ROLE ventas.lectores;` e intenta `GRANT SELECT ON TABLE finanzas.public.pagos TO DATABASE ROLE ventas.lectores;`, y falla.
¿Por qué?
A. Los roles de base de datos no pueden tener privilegios `SELECT`.
B. Falta `USAGE` sobre la base de datos `finanzas`.
C. Los roles de base de datos solo se pueden otorgar a shares.
D. Un rol de base de datos solo puede tener privilegios sobre objetos **de su propia base de datos** (`ventas`), no de otra.

---

**Pregunta 73** (2.1 Exigir MFA) [Selección única]
Seguridad quiere que **todos los usuarios humanos** que entran a Snowsight con contraseña queden **obligados** a registrar y usar MFA.
¿Qué mecanismo corresponde?
A. Una network policy.
B. Una **authentication policy** con `MFA_ENROLLMENT = REQUIRED` (y los métodos y tipos de cliente que correspondan), asignada a la cuenta o a los usuarios.
C. Una password policy con `PASSWORD_MIN_LENGTH = 20`.
D. Una security integration de tipo SCIM.

---

**Pregunta 74** (2.1 Password policies) [Selección única]
Auditoría pide: contraseñas de 14 caracteres como mínimo, renovación cada 90 días y bloqueo después de 5 intentos fallidos.
¿Qué objeto corresponde?
A. Una authentication policy.
B. Una network policy con un límite de intentos.
C. Una **password policy** (por ejemplo, `PASSWORD_MIN_LENGTH = 14`, `PASSWORD_MAX_AGE_DAYS = 90`, `PASSWORD_MAX_RETRIES = 5`) asignada a la cuenta o a los usuarios.
D. Un resource monitor.

---

**Pregunta 75** (2.1 Key-pair) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre la autenticación con key-pair son correctas?
A. En Snowflake se registra **solo la clave pública** del usuario (`RSA_PUBLIC_KEY`). La clave privada queda en el cliente y nunca se envía a Snowflake.
B. La clave privada se guarda en Snowflake con `ALTER USER ... SET RSA_PRIVATE_KEY`.
C. Key-pair solo funciona en Snowsight.
D. Un usuario puede tener hasta 5 claves públicas activas.
E. La clave privada se puede **cifrar con una frase de contraseña**, que el cliente usa para descifrarla localmente al conectarse.

---

**Pregunta 76** (2.1 Elegir la integración de identidad) [Selección única]
Tres necesidades:
1. Los empleados entran a Snowsight con las credenciales de **Entra ID** (Azure AD).
2. Power BI se conecta con **tokens emitidos por Entra ID**.
3. Los usuarios y grupos de Entra ID se **crean y dan de baja automáticamente** en Snowflake.

¿Qué combinación es la correcta?
A. 1 = SCIM, 2 = SAML2, 3 = External OAuth
B. 1 = Snowflake OAuth, 2 = SCIM, 3 = SAML2
C. 1 = External OAuth, 2 = SAML2, 3 = key-pair
D. 1 = **SAML2** (SSO), 2 = **External OAuth** (`EXTERNAL_OAUTH_TYPE = AZURE`), 3 = **SCIM**

---

**Pregunta 77** (2.1 SCIM y roles) [Selección única]
Con SCIM configurado desde Okta, el equipo de identidades **empuja el grupo** `DATA_ANALYSTS` a Snowflake.
¿Qué suele ocurrir en Snowflake?
A. Se crea (o se sincroniza) un **rol** llamado como el grupo, y los usuarios del grupo reciben ese rol. Los privilegios del rol los sigue administrando Snowflake.
B. Se crea un esquema con ese nombre.
C. Se crea una network policy para el grupo.
D. Okta otorga automáticamente privilegios sobre las tablas.

---

**Pregunta 78** (2.1 Network policies activas) [Selección única]
Una cuenta tiene `NP_OFICINA` asignada a nivel de cuenta. Un administrador ejecuta `ALTER ACCOUNT SET NETWORK_POLICY = np_vpn;`.
¿Qué ocurre?
A. Las dos políticas quedan activas y se combinan.
B. `NP_VPN` **reemplaza** a `NP_OFICINA` como la política activa de la cuenta: solo puede haber una por cuenta.
C. Falla, porque primero hay que eliminar `NP_OFICINA`.
D. `NP_VPN` se aplica solo a los usuarios nuevos.

---

**Pregunta 79** (2.1 Dirección de las network rules) [Selección única]
Un equipo crea `CREATE NETWORK RULE r_api MODE = EGRESS TYPE = HOST_PORT VALUE_LIST = ('api.proveedor.com:443');` y la agrega a una network policy de la cuenta, esperando que **solo** se pueda entrar a Snowflake desde ese host. No funciona.
¿Por qué?
A. Falta `ENABLED = TRUE`.
B. `HOST_PORT` solo admite direcciones IP.
C. Una regla `EGRESS` / `HOST_PORT` describe **destinos de salida** (para external access integrations), no orígenes de **entrada**. Para restringir el ingreso se usan reglas `INGRESS` (por ejemplo, `IPV4` o identificadores de conectividad privada).
D. Hay que usar `MODE = BOTH`.

---

**Pregunta 80** (2.1 Leer logs de una event table) [Selección única]
Un equipo quiere ver los mensajes de error que emitió en la última hora un procedimiento de Python, en la event table de la cuenta.
¿Qué consulta es la más adecuada?
A. `SELECT * FROM ACCOUNT_USAGE.QUERY_HISTORY WHERE ERROR_MESSAGE IS NOT NULL;`
B. `SELECT * FROM ACCOUNT_USAGE.LOGIN_HISTORY WHERE IS_SUCCESS = 'NO';`
C. `SHOW LOGS IN PROCEDURE ...;`
D. `SELECT TIMESTAMP, RECORD:severity_text::STRING, VALUE FROM <event_table> WHERE RECORD_TYPE = 'LOG' AND RECORD:severity_text::STRING = 'ERROR' AND TIMESTAMP > DATEADD(HOUR, -1, CURRENT_TIMESTAMP());`

---
# TANDA 5 (P81–P100) · Foco: 2.2 Gobernanza + 2.3 Costos
---

**Pregunta 81** (2.2 Masking y vistas) [Selección única]
La columna `clientes.email` tiene una masking policy. Un analista sin privilegios de PII consulta la vista `v_clientes_marketing`, que hace `SELECT email, nombre FROM clientes`.
¿Qué ve?
A. El email real, porque las vistas no heredan las masking policies.
B. El email **enmascarado**, porque la política se aplica sobre la columna de la tabla y se evalúa en cada consulta, también a través de las vistas.
C. Un error, porque no se pueden crear vistas sobre columnas enmascaradas.
D. El email real si la vista es segura.

---

**Pregunta 82** (2.2 Tipos de las masking policies) [Selección única]
Un ingeniero crea `CREATE MASKING POLICY mp_num AS (val NUMBER) RETURNS STRING -> '***';` e intenta aplicarla a la columna `salario NUMBER`, y falla.
¿Por qué?
A. El tipo de retorno de la masking policy tiene que ser **el mismo** que el de su argumento (y el de la columna): una columna NUMBER necesita una política que devuelva NUMBER (por ejemplo, `0` o `NULL`).
B. Las masking policies no se pueden aplicar a columnas numéricas.
C. Falta `USING` en el `ALTER TABLE`.
D. Las masking policies solo devuelven `'***'` en columnas VARCHAR.

---

**Pregunta 83** (2.2 Gobierno centralizado de políticas) [Selección única]
Una empresa quiere que **solo el equipo de gobierno** (rol `GOV_ADMIN`) pueda asignar y quitar masking policies en **cualquier** tabla de la cuenta, aunque no sea propietario de esas tablas.
¿Qué privilegio corresponde?
A. `OWNERSHIP` sobre todas las tablas.
B. `MANAGE GRANTS`.
C. El privilegio de cuenta **`APPLY MASKING POLICY`**, otorgado a `GOV_ADMIN`.
D. `MODIFY` sobre cada esquema.

---

**Pregunta 84** (2.2 Row access con tabla de mapeo) [Seleccione 2 de 5]
Se define:
```sql
CREATE ROW ACCESS POLICY rap_region AS (region STRING) RETURNS BOOLEAN ->
  IS_ROLE_IN_SESSION('VENTAS_ADMIN')
  OR EXISTS (SELECT 1 FROM gov.mapeo_regiones m
             WHERE m.rol = CURRENT_ROLE() AND m.region = region);
```
¿Cuáles **dos** afirmaciones son correctas?
A. Para cambiar qué regiones ve cada rol, hay que recrear la política.
B. Para cambiar qué regiones ve cada rol, alcanza con modificar las filas de `gov.mapeo_regiones`, sin tocar la política.
C. El rol `VENTAS_ADMIN` (o un rol que lo herede) ve todas las filas.
D. La política filtra columnas, no filas.
E. Un usuario cuyo rol no figura en la tabla de mapeo ve todas las filas.

---

**Pregunta 85** (2.2 Valores permitidos de un tag) [Selección única]
El equipo de gobierno quiere que el tag `sensibilidad` solo pueda tomar los valores `PUBLICO`, `INTERNO`, `CONFIDENCIAL` y `RESTRINGIDO`, para evitar errores de tipeo.
¿Qué sentencia corresponde?
A. `CREATE TAG sensibilidad CHECK (valor IN (...));`
B. `CREATE TAG sensibilidad TYPE = ENUM;`
C. Una masking policy sobre el tag.
D. `CREATE TAG gov.tags.sensibilidad ALLOWED_VALUES 'PUBLICO', 'INTERNO', 'CONFIDENCIAL', 'RESTRINGIDO';`

---

**Pregunta 86** (2.2 Consultar el valor de un tag) [Selección única]
Un auditor necesita saber, **para una columna concreta**, qué valor tiene el tag `gov.tags.pii` (incluido el caso en que lo hereda de la tabla).
¿Qué función corresponde?
A. `SELECT SYSTEM$GET_TAG('gov.tags.pii', 'dw.public.clientes.email', 'COLUMN');`
B. `SELECT GET_DDL('TAG', 'gov.tags.pii');`
C. `SHOW TAGS IN COLUMN dw.public.clientes.email;`
D. `SELECT * FROM ACCOUNT_USAGE.LOGIN_HISTORY;`

---

**Pregunta 87** (2.2 De la clasificación a la protección) [Selección única]
La clasificación etiqueta automáticamente miles de columnas con `SNOWFLAKE.CORE.SEMANTIC_CATEGORY = 'EMAIL'`. Gobierno quiere que **todas** esas columnas queden enmascaradas, incluidas las que se clasifiquen en el futuro.
¿Qué diseño corresponde?
A. Asignar una masking policy a mano a cada columna clasificada.
B. Mapear la clasificación a un **tag propio** (por ejemplo, `pii = 'email'`) y asignar a ese tag una masking policy (**tag-based masking**), para que las columnas que reciban el tag queden protegidas automáticamente.
C. Ejecutar `SYSTEM$CLASSIFY` con `auto_mask = true`.
D. Crear una row access policy sobre el tag de sistema.

---

**Pregunta 88** (2.2 Elegir la política de privacidad) [Selección única]
Un equipo de análisis externo puede consultar `COMPRAS`, pero solo para obtener **estadísticas de grupos de al menos 25 personas**, nunca filas individuales.
¿Qué política corresponde?
A. Projection policy
B. Masking policy
C. **Aggregation policy** con `MIN_GROUP_SIZE => 25`
D. Row access policy

---

**Pregunta 89** (2.2 Trust Center) [Selección única]
¿Qué afirmación sobre **Trust Center** es correcta?
A. Requiere la edición Business Critical.
B. Solo analiza los logins fallidos.
C. Reemplaza a las network policies.
D. Ejecuta **escáneres** que evalúan la configuración de seguridad de la cuenta y muestra **hallazgos** con su gravedad y la remediación recomendada. El paquete básico (Security Essentials) viene incluido.

---

**Pregunta 90** (2.2 Cifrado) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre el cifrado en Snowflake son correctas?
A. Los datos en reposo se cifran siempre con **AES-256**, en todas las ediciones.
B. El cifrado en reposo es opcional y se activa por base de datos.
C. Las conexiones de los clientes pueden ser sin cifrar si se desactiva TLS en el driver.
D. Las conexiones de los clientes a Snowflake viajan cifradas con **TLS**.
E. Snowflake guarda las claves en texto plano junto con los datos.

---

**Pregunta 91** (2.2 Alertas serverless) [Selección única]
Una alerta revisa una condición cada 2 minutos y casi nunca dispara una acción. El equipo no quiere mantener un warehouse encendido ni pagar el mínimo de 60 segundos en cada ejecución.
¿Qué opción corresponde?
A. Poner `AUTO_SUSPEND = 1` en el warehouse de la alerta.
B. Crear la alerta **sin el parámetro `WAREHOUSE`**, para que use **cómputo serverless**.
C. Usar un resource monitor en lugar de la alerta.
D. Las alertas no pueden ejecutarse con esa frecuencia.

---

**Pregunta 92** (2.2 Notificaciones a Slack) [Selección única]
Operaciones quiere que una alerta envíe un mensaje directamente a un **canal de Slack** mediante un webhook.
¿Qué configuración corresponde?
A. Una notification integration de tipo `EMAIL` con la dirección del canal.
B. Una API integration con `API_PROVIDER = slack`.
C. Una notification integration de tipo **`WEBHOOK`** (con un secret para la URL del webhook), usada desde la acción de la alerta con `SYSTEM$SEND_SNOWFLAKE_NOTIFICATION`.
D. Una storage integration hacia Slack.

---

**Pregunta 93** (2.2 Habilitar la replicación) [Selección única]
Un administrador intenta crear un replication group hacia otra cuenta de la organización y recibe un error que indica que la replicación no está habilitada para esa cuenta.
¿Quién lo habilita y cómo?
A. El **ORGADMIN** (o la cuenta de organización), habilitando la replicación en las cuentas involucradas (por ejemplo, con el parámetro `ENABLE_ACCOUNT_DATABASE_REPLICATION`).
B. El ACCOUNTADMIN de la cuenta secundaria, con `ALTER ACCOUNT SET REPLICATION = TRUE;`.
C. El soporte de Snowflake, con un ticket.
D. SECURITYADMIN, con `GRANT REPLICATE`.

---

**Pregunta 94** (2.2 Failover groups) [Seleccione 2 de 5]
Una cuenta Business Critical configura `CREATE FAILOVER GROUP fg ... ALLOWED_ACCOUNTS = acme.dr REPLICATION_SCHEDULE = '10 MINUTE';`.
¿Cuáles **dos** afirmaciones son correctas?
A. La cuenta secundaria recibe los cambios de forma continua, en tiempo real.
B. Desde la secundaria se pueden modificar los objetos replicados sin promoverla.
C. La secundaria se crea con `CREATE FAILOVER GROUP fg AS REPLICA OF acme.prod.fg;` y se refresca según el horario (o con `REFRESH` manual).
D. Los failover groups solo replican bases de datos.
E. Ante una caída, la secundaria se puede **promover** a primaria con `ALTER FAILOVER GROUP fg PRIMARY;`.

---

**Pregunta 95** (2.2 Linaje de escritura) [Selección única]
Un auditor necesita saber **qué consultas escribieron** en la tabla `rpt.kpi_mensual` el mes pasado y **desde qué tablas** se tomaron esos datos.
¿Qué fuente y qué columna corresponden?
A. `ACCOUNT_USAGE.QUERY_HISTORY`, columna `ROWS_INSERTED`.
B. `ACCOUNT_USAGE.TABLES`, columna `LAST_ALTERED`.
C. `ACCOUNT_USAGE.OBJECT_DEPENDENCIES`.
D. `ACCOUNT_USAGE.ACCESS_HISTORY`, columna **`OBJECTS_MODIFIED`** (qué se escribió y desde qué columnas de origen), junto con `BASE_OBJECTS_ACCESSED`.

---

**Pregunta 96** (2.3 Frecuencia de los resource monitors) [Selección única]
Un monitor se crea el **15 de marzo** con `FREQUENCY = MONTHLY START_TIMESTAMP = IMMEDIATELY` y una cuota de 1.000 créditos.
¿Cuándo se reinicia el consumo acumulado?
A. El 1 de abril, porque los monitores mensuales siempre se reinician el día 1.
B. A intervalos mensuales **desde la fecha de inicio** (el 15 de abril, el 15 de mayo, etc.).
C. Nunca: hay que reiniciarlo a mano.
D. Cada 30 días exactos desde la primera notificación.

---

**Pregunta 97** (2.3 Notificaciones de resource monitors) [Selección única]
Un monitor tiene `TRIGGERS ON 80 PERCENT DO NOTIFY` y `NOTIFY_USERS = (finops_lead)`. El usuario `finops_lead` nunca recibe el correo, aunque el monitor llegó al 85%.
¿Cuál es la causa más probable?
A. El usuario `finops_lead` no tiene una **dirección de correo verificada** en Snowflake (o no tiene las notificaciones habilitadas).
B. Los triggers `NOTIFY` solo avisan a ACCOUNTADMIN.
C. `NOTIFY` solo funciona al 100%.
D. Los resource monitors no envían correos.

---

**Pregunta 98** (2.3 Elegir la herramienta de control de costos) [Selección única]
Tres necesidades:
1. **Cortar** el uso de `ADHOC_WH` cuando llegue a 200 créditos en el mes.
2. Recibir un aviso si el gasto **total** de la cuenta (incluido el serverless) **va a superar** 5.000 créditos este mes.
3. Saber **qué consultas** consumieron más créditos la semana pasada.

¿Qué combinación es la correcta?
A. 1 = budget, 2 = resource monitor, 3 = `WAREHOUSE_METERING_HISTORY`
B. 1 = alerta, 2 = `QUERY_HISTORY`, 3 = resource monitor
C. 1 = **resource monitor** con `SUSPEND`, 2 = **account budget**, 3 = **`QUERY_ATTRIBUTION_HISTORY`**
D. 1 = network policy, 2 = Trust Center, 3 = `LOGIN_HISTORY`

---

**Pregunta 99** (2.3 ACCOUNT_USAGE) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre `SNOWFLAKE.ACCOUNT_USAGE` son correctas?
A. Sus vistas se actualizan en tiempo real.
B. Las vistas conservan alrededor de **365 días** de historial.
C. Solo incluye los objetos que existen actualmente.
D. Las vistas tienen **latencia** (desde minutos hasta unas horas, según la vista) e incluyen los objetos **eliminados**.
E. Cualquier rol puede consultarlas sin grants.

---

**Pregunta 100** (2.3 Costo de almacenamiento) [Selección única]
FinOps quiere el **almacenamiento diario total de la cuenta**, separado en bases de datos, stages y Fail-safe, para un gráfico de tendencia mensual.
¿Qué vista corresponde?
A. `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY`
B. `ACCOUNT_USAGE.QUERY_HISTORY`, columna `BYTES_SCANNED`
C. `INFORMATION_SCHEMA.TABLES`, columna `BYTES`
D. `ACCOUNT_USAGE.STORAGE_USAGE` (con columnas como `STORAGE_BYTES`, `STAGE_BYTES` y `FAILSAFE_BYTES` por día)

---
---

# 🔑 Clave de respuestas — Tandas 4 y 5 (P61–P100)

| # | Resp. | Explicación |
|---|---|---|
| 61 | **C** | PUBLIC lo tienen **todos** los usuarios y roles: lo que se le otorga queda disponible para toda la cuenta. |
| 62 | **A** | ORGADMIN gestiona la organización (crear cuentas, ver el consumo global) sin administrar el contenido de cada cuenta. |
| 63 | **B, D** | ACCOUNTADMIN: al menos 2 usuarios, con MFA, **no** como rol por defecto y no para el trabajo diario. |
| 64 | **D** | `GRANT ROLE x TO ROLE y` hace que **y herede de x**. Es una trampa típica de dirección. |
| 65 | **B** | La jerarquía de roles **no admite ciclos**. |
| 66 | **C** | `SHOW GRANTS OF ROLE` muestra a quién se otorgó el rol. `TO ROLE` muestra qué privilegios tiene el rol. |
| 67 | **A** | `CASCADE` revoca también los grants que se hicieron en cadena con la opción de otorgar. |
| 68 | **D** | Un solo rol propietario por objeto, y la propiedad se transfiere con `GRANT OWNERSHIP`. |
| 69 | **B** | **DAC**: el propietario decide el acceso. Snowflake combina DAC con RBAC. |
| 70 | **C** | En un esquema con managed access, solo el propietario del esquema o `MANAGE GRANTS` pueden otorgar, incluidos los future grants. |
| 71 | **A** | `USE SECONDARY ROLES NONE` deja activo solo el rol primario. |
| 72 | **D** | Un rol de base de datos solo puede tener privilegios sobre objetos de **su** base de datos. |
| 73 | **B** | Las **authentication policies** exigen MFA y controlan los métodos y los clientes permitidos. |
| 74 | **C** | Largo, vencimiento y reintentos se configuran con una **password policy**. |
| 75 | **A, E** | Snowflake guarda solo la **clave pública** (hasta 2 ranuras para rotar). La privada queda en el cliente y se puede cifrar con una frase de contraseña. |
| 76 | **D** | Login → SAML2. Tokens del IdP → External OAuth. Altas y bajas → SCIM. |
| 77 | **A** | SCIM sincroniza los grupos como **roles** y los asigna a los usuarios. Los privilegios siguen en Snowflake. |
| 78 | **B** | Solo hay **una** network policy activa por cuenta (y una por usuario): la nueva reemplaza a la anterior. |
| 79 | **C** | `EGRESS` / `HOST_PORT` es para tráfico de **salida**. El ingreso se controla con reglas `INGRESS`. |
| 80 | **D** | Los logs están en la event table, con `RECORD_TYPE = 'LOG'` y la gravedad en `RECORD`. |
| 81 | **B** | La masking policy se aplica a la columna en **cualquier** consulta, incluso a través de vistas. |
| 82 | **A** | Los tipos de entrada y de salida de una masking policy tienen que coincidir. |
| 83 | **C** | `APPLY MASKING POLICY` (privilegio de cuenta) permite asignar y quitar políticas de forma centralizada. |
| 84 | **B, C** | Con una tabla de mapeo, el acceso se administra con datos, sin tocar la política. Si el rol no figura y no es admin, la condición es FALSE y **no ve filas**. |
| 85 | **D** | `ALLOWED_VALUES` limita los valores posibles de un tag. |
| 86 | **A** | `SYSTEM$GET_TAG` devuelve el valor de un tag para un objeto o columna, incluido el heredado. |
| 87 | **B** | Clasificación → tag propio → **tag-based masking**. La clasificación sola no enmascara. |
| 88 | **C** | Las estadísticas solo sobre grupos mínimos se logran con una **aggregation policy**. |
| 89 | **D** | Trust Center usa escáneres y muestra hallazgos. Security Essentials está incluido y no requiere Business Critical. |
| 90 | **A, D** | AES-256 en reposo y TLS en tránsito, siempre y en todas las ediciones. |
| 91 | **B** | Una alerta sin `WAREHOUSE` usa **cómputo serverless**. |
| 92 | **C** | Slack, Teams y similares se integran con una notification integration de tipo **`WEBHOOK`**. |
| 93 | **A** | La replicación entre cuentas la habilita el **ORGADMIN** en las cuentas involucradas. |
| 94 | **C, E** | La secundaria se crea como réplica, se refresca según el horario o a mano, y se **promueve** con `PRIMARY`. Es de solo lectura hasta entonces y no recibe cambios en tiempo real. |
| 95 | **D** | `ACCESS_HISTORY.OBJECTS_MODIFIED` registra las escrituras y su origen (linaje de escritura). |
| 96 | **B** | La frecuencia se cuenta **desde `START_TIMESTAMP`**, no desde el día 1 del mes. |
| 97 | **A** | Las notificaciones requieren que el usuario tenga un **correo verificado** y las notificaciones habilitadas. |
| 98 | **C** | Cortar → resource monitor. Proyectar el gasto total → budget. Costo por consulta → `QUERY_ATTRIBUTION_HISTORY`. |
| 99 | **B, D** | ACCOUNT_USAGE: unos 365 días, con latencia, incluye objetos eliminados y requiere grants. |
| 100 | **D** | `STORAGE_USAGE` muestra el almacenamiento diario de la cuenta, separado en bases de datos, stages y Fail-safe. |

**Distribución de respuestas (selección única):** A ×8 · B ×8 · C ×9 · D ×9