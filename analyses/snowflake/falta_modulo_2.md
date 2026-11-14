Valores por defecto de seguridad: el valor de DEFAULT_SECONDARY_ROLES para usuarios nuevos y el calendario de la obligatoriedad de MFA.
Políticas: el orden en que se evalúan row access y masking, si el bloqueo gana en las network policies y el límite de tags por objeto.
Monitoreo: los rangos de latencia de ACCOUNT_USAGE, si los resource monitors cuentan Cloud Services y si las alertas se crean suspendidas.
Disponibilidad: qué funciones están disponibles en tu edición y región.
MARKDOWN

# Módulo 2 — Complemento: temas faltantes para el examen COF-C03

> **Corrección:** el peso del Dominio 2 es **20%** (el 21% corresponde al Dominio 4).

---

## 2.1 (complemento) Seguridad: lo que faltaba

### Jerarquía de roles de sistema (memorizar el diagrama)

```text
                 ACCOUNTADMIN
                /            \
       SECURITYADMIN        SYSADMIN
             |                  |
         USERADMIN      (roles personalizados)
             |
          PUBLIC  (se otorga a todos los usuarios y roles)

ORGADMIN / GLOBALORGADMIN → nivel organización (fuera de esta jerarquía)
Rol	Puede	Trampa de examen
ORGADMIN / GLOBALORGADMIN	Crear cuentas, ver ORGANIZATION_USAGE, habilitar la replicación entre cuentas	No administra objetos dentro de las cuentas.
ACCOUNTADMIN	Todo (hereda de SECURITYADMIN y SYSADMIN); facturación; crear resource monitors	Asignarlo a al menos 2 usuarios con MFA y no usarlo como rol por defecto.
SECURITYADMIN	Tiene MANAGE GRANTS: otorga o revoca cualquier privilegio sobre cualquier objeto; administra network policies	Hereda de USERADMIN.
USERADMIN	CREATE USER y CREATE ROLE; administra lo que crea	Es el mínimo privilegio para crear usuarios y roles.
SYSADMIN	Crear warehouses, bases de datos y objetos	Buena práctica: otorgar todos los roles personalizados a SYSADMIN para que el administrador pueda gestionar sus objetos.
PUBLIC	Lo que se otorgue a PUBLIC lo tienen todos	No otorgarle datos sensibles.
Grants masivos y future grants
SQL

-- Objetos EXISTENTES
GRANT SELECT ON ALL TABLES IN SCHEMA dw.ventas TO ROLE analista;

-- Objetos FUTUROS
GRANT SELECT ON FUTURE TABLES IN SCHEMA dw.ventas TO ROLE analista;
GRANT SELECT ON FUTURE TABLES IN DATABASE dw TO ROLE lector_dw;
ON ALL no cubre los objetos futuros, y ON FUTURE no cubre los existentes: suelen hacer falta ambos.
Precedencia: si hay future grants a nivel de esquema, tienen prioridad y los de base de datos se ignoran para ese esquema.
En un managed access schema, solo el propietario del esquema o un rol con MANAGE GRANTS puede definir future grants en él.
Revocar con efecto en cascada: REVOKE ... CASCADE (quita también lo que se otorgó en cadena con WITH GRANT OPTION).
Roles secundarios: reglas fijas
Operación	¿Qué rol se evalúa?
Leer o escribir (SELECT, INSERT, etc.)	Rol primario + secundarios
CREATE <objeto>	Solo el primario
Propiedad del objeto creado	Rol primario
SQL

USE SECONDARY ROLES ALL;            -- activa todos los roles otorgados
USE SECONDARY ROLES analista_mkt;   -- activa roles específicos
ALTER USER ana SET DEFAULT_SECONDARY_ROLES = ('ALL');
Los usuarios nuevos se crean con DEFAULT_SECONDARY_ROLES = ('ALL'): lo verifiqué para cuentas recientes, pero revísalo en la tuya.
En masking y row access policies usa IS_ROLE_IN_SESSION(), que contempla la jerarquía y los roles secundarios, en lugar de CURRENT_ROLE(), que solo mira el primario.
Tipos de usuario y autenticación
TYPE de usuario	Uso	Contraseña	MFA
PERSON (o NULL)	Humanos	Sí	Obligatoria según la política vigente
SERVICE	Procesos, CI/CD, conectores	No (key-pair, OAuth o PAT)	No aplica
LEGACY_SERVICE	Servicios antiguos con contraseña (en proceso de retiro)	Sí	No
SQL

CREATE USER svc_dbt TYPE = SERVICE DEFAULT_ROLE = etl_role RSA_PUBLIC_KEY = 'MIIBIjAN...';
MFA:

Snowflake viene eliminando el inicio de sesión con solo contraseña para usuarios humanos.
Métodos: Duo, passkeys y apps TOTP.
Se puede exigir con una authentication policy.
Authentication policies y password policies:

SQL

CREATE AUTHENTICATION POLICY ap_humanos
  MFA_ENROLLMENT = REQUIRED
  CLIENT_TYPES = ('SNOWFLAKE_UI', 'SNOWSQL', 'DRIVERS')
  AUTHENTICATION_METHODS = ('SAML', 'PASSWORD');
ALTER ACCOUNT SET AUTHENTICATION POLICY ap_humanos;

CREATE PASSWORD POLICY pp_corp PASSWORD_MIN_LENGTH = 14 PASSWORD_MAX_AGE_DAYS = 90 PASSWORD_MAX_RETRIES = 5;
ALTER ACCOUNT SET PASSWORD POLICY pp_corp;
Key-pair:

Claves RSA de 2048 bits como mínimo.
Para rotar sin interrupciones hay dos ranuras: RSA_PUBLIC_KEY y RSA_PUBLIC_KEY_2.
SQL

ALTER USER svc_dbt SET RSA_PUBLIC_KEY_2 = '<nueva>';  -- se migran los clientes
ALTER USER svc_dbt UNSET RSA_PUBLIC_KEY;              -- se retira la anterior
DESC USER svc_dbt;  -- RSA_PUBLIC_KEY_FP = huella de la clave
Programmatic Access Tokens (PAT): tokens de larga duración para servicios o herramientas, en lugar de contraseñas (ALTER USER ... ADD PROGRAMMATIC ACCESS TOKEN).

SSO, SCIM y OAuth: cuál elegir
Necesidad	Integración	Tipo
Iniciar sesión con el IdP corporativo (Okta, Entra ID, ADFS)	SAML2	CREATE SECURITY INTEGRATION ... TYPE = SAML2
Altas y bajas automáticas de usuarios y grupos desde el IdP	SCIM	TYPE = SCIM (con SCIM_CLIENT = 'OKTA' / 'AZURE' / 'GENERIC')
Una aplicación (Tableau, Looker, etc.) actúa en nombre del usuario con tokens emitidos por Snowflake	Snowflake OAuth	TYPE = OAUTH (OAUTH_CLIENT = TABLEAU_DESKTOP / CUSTOM ...)
Los tokens los emite tu IdP (Okta, Entra ID, PingFederate)	External OAuth	TYPE = EXTERNAL_OAUTH (EXTERNAL_OAUTH_TYPE = OKTA / AZURE / ...)
Trampa: SAML2 es para el inicio de sesión y SCIM para el aprovisionamiento. Son dos integraciones distintas y muchas veces se usan juntas. OAuth no aprovisiona usuarios.

Network policies: precedencia y tipos de reglas
Nivel de asignación	Precedencia
Usuario	La más específica: reemplaza a la de cuenta para ese usuario
Security integration (OAuth, SCIM)	Se aplica a esa integración
Cuenta	La general
Dentro de una política, la lista de bloqueo tiene prioridad sobre la de permitidos (BLOCKED_NETWORK_RULE_LIST le gana a ALLOWED_...).
Una política vacía o sin reglas "permitidas" bloquea todo.
Solo puede haber una network policy activa por cuenta y una por usuario.
Tipos de network rule: IPV4, AWSVPCEID, AZURELINKID, GCPPSCID (conectividad privada, ingreso) y HOST_PORT (salida, MODE = EGRESS, para external access integrations).
Las network rules son objetos de esquema; las network policies son objetos de cuenta.
Crear y asignar políticas requiere SECURITYADMIN o un rol con CREATE NETWORK POLICY y ATTACH POLICY.
Identificadores de cuenta
Formato	Ejemplo	Comentario
<orgname>-<account_name> (preferido)	acme-finanzas_prod	Estable: no cambia si la cuenta se mueve o se replica
Account locator (legacy)	xy12345.us-east-2.aws	Depende de la región
URL	acme-finanzas_prod.snowflakecomputing.com	
PrivateLink	acme-finanzas_prod.privatelink.snowflakecomputing.com	
SQL

SELECT CURRENT_ORGANIZATION_NAME(), CURRENT_ACCOUNT_NAME(), CURRENT_ACCOUNT(), CURRENT_REGION();
Logging and tracing (lo que la guía llama "Inicio de sesión y seguimiento") — ESTABA AUSENTE
Event table: una tabla especial que guarda logs, trazas (spans) y métricas de UDF, procedimientos, Streamlit, Native Apps y SPCS.
Por defecto existe SNOWFLAKE.TELEMETRY.EVENTS; se puede crear una propia y asociarla a la cuenta o a una base de datos.
Parámetros (con jerarquía cuenta → base de datos → esquema → objeto → sesión):
LOG_LEVEL: OFF, TRACE, DEBUG, INFO, WARN, ERROR, FATAL.
TRACE_LEVEL: OFF, ALWAYS, ON_EVENT.
METRIC_LEVEL: ALL, NONE.
Desde el código se emiten con logging (Python), SYSTEM$LOG('info', 'msg') (Snowflake Scripting) o con la API de telemetría.
SQL

CREATE EVENT TABLE obs.public.mis_eventos;
ALTER ACCOUNT SET EVENT_TABLE = obs.public.mis_eventos;
ALTER PROCEDURE cargar_ventas() SET LOG_LEVEL = 'INFO';
ALTER SESSION SET TRACE_LEVEL = 'ON_EVENT';

SELECT TIMESTAMP, RECORD_TYPE, RECORD:severity_text::STRING, VALUE
FROM obs.public.mis_eventos
WHERE RECORD_TYPE = 'LOG' ORDER BY TIMESTAMP DESC;
Trampa: "¿Dónde ves los mensajes de log que emite un stored procedure de Python?" → en la event table, no en QUERY_HISTORY ni en LOGIN_HISTORY.

Auditoría de inicios de sesión: la fuente correcta
Necesidad	Fuente	Retención
Logins de los últimos 7 días, en casi tiempo real	INFORMATION_SCHEMA.LOGIN_HISTORY() / LOGIN_HISTORY_BY_USER()	7 días
Auditoría o análisis forense de meses	SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY	365 días (con unas 2 h de latencia)
Sesiones abiertas, cliente y método de autenticación	ACCOUNT_USAGE.SESSIONS	365 días
2.2 (complemento) Gobernanza: lo que faltaba
Ediciones de las funciones de gobernanza
Función	Edición mínima
Masking (dinámico y basado en tags), row access policies, object tagging, clasificación, ACCESS_HISTORY, aggregation y projection policies	Enterprise
Tri-Secret Secure, PrivateLink, failover groups	Business Critical
Masking policies: detalles evaluados
Una sola masking policy por columna.
Se pueden reutilizar en muchas columnas del mismo tipo.
Masking condicional: la política recibe columnas adicionales como argumentos.
SQL

CREATE MASKING POLICY mp_email_cond AS (email STRING, consentimiento BOOLEAN) RETURNS STRING ->
  CASE WHEN IS_ROLE_IN_SESSION('PII_ADMIN') OR consentimiento THEN email ELSE '***' END;
ALTER TABLE clientes MODIFY COLUMN email SET MASKING POLICY mp_email_cond USING (email, consentimiento);
Funciones de contexto útiles:
IS_ROLE_IN_SESSION(): contempla la jerarquía y los roles secundarios.
CURRENT_ROLE(): solo el rol primario.
INVOKER_ROLE(): el rol que ejecuta la vista o la UDF.
CURRENT_ACCOUNT(): útil cuando los datos se comparten.
External tokenization: la política llama a una external function para tokenizar o destokenizar (con un proveedor externo).
La política viaja con los datos: se aplica también en vistas, clones y shares.
Para cambiar la política de una columna: UNSET y después SET, o SET MASKING POLICY ... FORCE.
Row access policies: detalles evaluados
Una row access policy por tabla o vista.
Patrón escalable: una tabla de mapeo (rol o usuario → valores permitidos) consultada desde la política.
SQL

CREATE ROW ACCESS POLICY rap_region AS (region STRING) RETURNS BOOLEAN ->
  IS_ROLE_IN_SESSION('VENTAS_ADMIN')
  OR EXISTS (SELECT 1 FROM seguridad.mapeo_regiones m
             WHERE m.rol = CURRENT_ROLE() AND m.region = region);
Orden de evaluación: primero la row access (filtra filas) y después la masking (enmascara los valores de las filas que quedan).
Para administrar políticas: CREATE ROW ACCESS POLICY en el esquema y APPLY ROW ACCESS POLICY a nivel de cuenta (o ser propietario de la tabla).
Políticas de privacidad: las tres que hay que distinguir
Política	Qué hace	Ejemplo
Aggregation policy	Obliga a que las consultas agreguen con un tamaño mínimo de grupo (MIN_GROUP_SIZE); los grupos más chicos se juntan en un grupo "resto"	CREATE AGGREGATION POLICY ap AS () RETURNS AGGREGATION_CONSTRAINT -> AGGREGATION_CONSTRAINT(MIN_GROUP_SIZE => 5);
Projection policy	Impide que una columna aparezca en el resultado (SELECT col), pero permite usarla en WHERE y JOIN	CREATE PROJECTION POLICY pp AS () RETURNS PROJECTION_CONSTRAINT -> PROJECTION_CONSTRAINT(ALLOW => false);
Join policy	Exige que la tabla se use siempre en un JOIN (por ciertas columnas)	Uso típico en clean rooms
(Differential privacy)	Agrega ruido para proteger a los individuos (con un presupuesto de privacidad)	Es avanzado; basta con reconocerlo
Trampa: "Filtrar por DNI sin poder verlo nunca" → projection policy, no masking.

Tags: detalles evaluados
Herencia de tags: un tag en una base de datos, esquema o tabla se propaga a los objetos hijos y a las columnas. El valor más específico gana.
ALLOWED_VALUES limita los valores posibles: CREATE TAG cost_center ALLOWED_VALUES 'FIN','MKT','DATA';.
Hay un límite de tags por objeto (del orden de 50): revisa el valor en la documentación vigente.
Consultas:
SQL

SELECT * FROM TABLE(dw.INFORMATION_SCHEMA.TAG_REFERENCES('dw.public.clientes.email', 'COLUMN'));
SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.TAG_REFERENCES WHERE TAG_NAME = 'COST_CENTER';
SELECT SYSTEM$GET_TAG('gov.tags.pii', 'dw.public.clientes.email', 'COLUMN');
Tag-based masking: el tag puede tener una política por tipo de dato (una STRING, una NUMBER, etc.). Una política asignada directamente a la columna gana sobre la heredada por el tag.
Clasificación (Data Classification): detalles evaluados
Categorías de privacidad: IDENTIFIER (identifica directamente: email, DNI), QUASI_IDENTIFIER (combinado con otros datos puede identificar: edad, código postal) y SENSITIVE (salario, salud).
Categorías semánticas: EMAIL, NAME, PHONE_NUMBER, NATIONAL_IDENTIFIER, etc.
Tags de sistema: SNOWFLAKE.CORE.SEMANTIC_CATEGORY y SNOWFLAKE.CORE.PRIVACY_CATEGORY.
Clasificación automática: se define un classification profile y se asocia a una base de datos o esquema; Snowflake reclasifica periódicamente y puede aplicar tags automáticamente (auto_tag) y mapearlos a tus propios tags.
SQL

CALL SYSTEM$CLASSIFY('dw.public.clientes', {'auto_tag': true});
SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.DATA_CLASSIFICATION_LATEST;
Trampa: la clasificación no enmascara. Para que proteja hay que combinarla con tag-based masking.
Trust Center: detalles
Está en Snowsight, en Governance & Security → Trust Center.
Ejecuta scanners agrupados en paquetes:
Security Essentials (gratis, por defecto): MFA y network policies.
CIS Snowflake Benchmarks.
Threat Intelligence: usuarios riesgosos, logins anómalos.
Los escáneres de pago consumen créditos serverless.
Muestra hallazgos (findings) por gravedad, con recomendaciones de remediación.
Acceso mediante los roles de aplicación SNOWFLAKE.TRUST_CENTER_ADMIN y SNOWFLAKE.TRUST_CENTER_VIEWER.
No requiere Business Critical.
Cifrado y claves: datos concretos
AES-256 en reposo; TLS 1.2 o superior en tránsito. Todo se cifra siempre: no se puede desactivar.
Jerarquía de claves de 4 niveles: clave raíz (HSM) → claves maestras de cuenta → claves maestras de tabla → claves de archivo.
Rotación automática: las claves activas rotan cada 30 días (en todas las ediciones). Las claves retiradas solo descifran.
Re-cifrado periódico (PERIODIC_DATA_REKEYING = TRUE): vuelve a cifrar los datos con claves de más de 1 año. Requiere Enterprise.
Tri-Secret Secure: la clave maestra combina la clave del cliente (KMS del proveedor de nube) y la de Snowflake. Si el cliente revoca su clave, los datos quedan inaccesibles. Requiere Business Critical.
Stages: el cifrado SNOWFLAKE_FULL (lado del cliente) es el valor por defecto en los stages internos; SNOWFLAKE_SSE (lado del servidor) permite usar URLs prefirmadas.
Alertas y notificaciones: sintaxis y reglas
SQL

-- 1) Integración de notificación (los correos deben estar VERIFICADOS en Snowflake)
CREATE NOTIFICATION INTEGRATION email_int TYPE = EMAIL ENABLED = TRUE
  ALLOWED_RECIPIENTS = ('seguridad@acme.com');

-- 2) Alerta (con warehouse, o serverless si se omite WAREHOUSE)
CREATE ALERT alerta_logins_fallidos
  WAREHOUSE = mon_wh
  SCHEDULE = '10 MINUTE'                -- o 'USING CRON 0 * * * * UTC'
  IF (EXISTS (
        SELECT 1 FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
        WHERE IS_SUCCESS = 'NO'
          AND EVENT_TIMESTAMP > DATEADD(MINUTE, -10, CURRENT_TIMESTAMP())
        HAVING COUNT(*) > 5))
  THEN CALL SYSTEM$SEND_EMAIL('email_int', 'seguridad@acme.com',
                              'Alerta', 'Más de 5 logins fallidos');

-- 3) Las alertas se crean SUSPENDIDAS (igual que los tasks)
ALTER ALERT alerta_logins_fallidos RESUME;
Historial: INFORMATION_SCHEMA.ALERT_HISTORY() y ACCOUNT_USAGE.ALERT_HISTORY.
Privilegios: EXECUTE ALERT a nivel de cuenta, CREATE ALERT en el esquema y USAGE sobre el warehouse.
Tipos de notification integration:
EMAIL.
QUEUE: AWS SNS, Azure Event Grid, GCP Pub/Sub. Se usa también para los errores de Snowpipe y de tasks con ERROR_INTEGRATION.
WEBHOOK: Slack, Teams, PagerDuty.
Funciones: SYSTEM$SEND_EMAIL() y SYSTEM$SEND_SNOWFLAKE_NOTIFICATION().
Trampa: los resource monitors y los budgets también notifican, pero solo sobre consumo. Para una condición de negocio o de seguridad cualquiera, la herramienta es la alerta.
Replicación y failover: el modelo actual (reemplaza la sintaxis antigua)
Característica	Replication group	Failover group
Edición	Todas	Business Critical
Secundario	Solo lectura	Solo lectura hasta que se promueve
Se puede promover a primario	No	Sí (ALTER FAILOVER GROUP ... PRIMARY)
Uso	Distribución de datos, lectura en otra región	Recuperación ante desastres (DR)
Objetos replicables (OBJECT_TYPES): DATABASES, SHARES, USERS, ROLES, WAREHOUSES, INTEGRATIONS (algunos tipos), NETWORK POLICIES, RESOURCE MONITORS, ACCOUNT PARAMETERS.

SQL

-- 0) ORGADMIN habilita la replicación en las cuentas
SELECT SYSTEM$GLOBAL_ACCOUNT_SET_PARAMETER('acme.prod', 'ENABLE_ACCOUNT_DATABASE_REPLICATION', 'true');

-- 1) Primario (cuenta acme.prod)
CREATE FAILOVER GROUP fg_dr
  OBJECT_TYPES = DATABASES, USERS, ROLES, WAREHOUSES, NETWORK POLICIES
  ALLOWED_DATABASES = dw, finanzas
  ALLOWED_ACCOUNTS = acme.dr_west
  REPLICATION_SCHEDULE = '10 MINUTE';

-- 2) Secundario (cuenta acme.dr_west)
CREATE FAILOVER GROUP fg_dr AS REPLICA OF acme.prod.fg_dr;
ALTER FAILOVER GROUP fg_dr REFRESH;     -- refresco manual

-- 3) Ante un desastre: promover el secundario
ALTER FAILOVER GROUP fg_dr PRIMARY;
Client Redirect (Business Critical): un objeto CONNECTION con una URL única que se redirige a la cuenta primaria vigente, así las aplicaciones no cambian de URL.

SQL

CREATE CONNECTION conn_prod;  -- URL: acme-conn_prod.snowflakecomputing.com
ALTER CONNECTION conn_prod PRIMARY;  -- se ejecuta en la cuenta que pasa a ser primaria
Costos de la replicación: cómputo serverless del refresco + transferencia de datos entre regiones o nubes + almacenamiento en la secundaria.

Qué NO se replica: stages internos temporales, tablas temporales, el historial de consultas, la caché de resultados y las sesiones. Los warehouses se replican como definición, no con su estado.

Linaje: fuentes concretas
Necesidad	Fuente
Qué columnas leyó un usuario (incluso a través de vistas) y qué se escribió desde dónde	ACCOUNT_USAGE.ACCESS_HISTORY: DIRECT_OBJECTS_ACCESSED, BASE_OBJECTS_ACCESSED y OBJECTS_MODIFIED (Enterprise)
Qué objeto depende de cuál (una vista depende de una tabla)	ACCOUNT_USAGE.OBJECT_DEPENDENCIES
Grafo de linaje visual de columnas y tablas	Snowsight → Catalog → Lineage
Qué políticas están aplicadas y dónde	POLICY_REFERENCES
2.3 (complemento) Supervisión y costos: lo que faltaba
Resource monitors: reglas fijas
Solo ACCOUNTADMIN puede crearlos. Después se puede delegar MONITOR o MODIFY sobre el monitor a otros roles.
Nivel cuenta: hay uno como máximo (ALTER ACCOUNT SET RESOURCE_MONITOR = ...) y controla todos los warehouses.
Nivel warehouse: un warehouse tiene un solo monitor asignado, pero un monitor puede controlar varios warehouses.
Si un warehouse tiene un monitor propio y además hay uno de cuenta, se aplican los dos (el que se active primero suspende).
FREQUENCY: DAILY, WEEKLY, MONTHLY (por defecto), YEARLY, NEVER. La cuota se reinicia al empezar cada periodo.
Los triggers pueden ser mayores al 100% (por ejemplo, ON 110 PERCENT DO SUSPEND_IMMEDIATE).
Hay como máximo un SUSPEND y un SUSPEND_IMMEDIATE, y varios NOTIFY.
No controlan el cómputo serverless (Snowpipe, Automatic Clustering, tasks serverless, SOS, MV, QAS), el almacenamiento ni la transferencia de datos. Para eso se usan los budgets.
Revisa en la documentación vigente cómo se tratan los créditos de Cloud Services dentro de la cuota.
No consumen créditos.
Notificación por correo a usuarios no administradores: NOTIFY_USERS = (ana, juan). Los usuarios deben tener el correo verificado.
Un warehouse suspendido por un monitor no se reanuda hasta que empieza el siguiente periodo, se sube la cuota o se quita el monitor.
Budgets: detalles
Tipo	Alcance
Account budget (SNOWFLAKE.LOCAL.ACCOUNT_ROOT_BUDGET)	Todo el consumo de créditos de la cuenta, incluido el serverless
Custom budgets	Un conjunto de objetos (warehouses, bases de datos, tablas, pipes, tasks, etc.), también agrupados por tag
Se define un límite mensual de créditos (SPENDING_LIMIT) y Snowflake notifica cuando se proyecta superarlo (por correo, cola o webhook).
Los budgets NO suspenden nada: solo avisan. Para cortar el consumo de un warehouse hace falta un resource monitor.
SQL

CALL SNOWFLAKE.LOCAL.ACCOUNT_ROOT_BUDGET!ACTIVATE();
CALL SNOWFLAKE.LOCAL.ACCOUNT_ROOT_BUDGET!SET_SPENDING_LIMIT(5000);
CREATE SNOWFLAKE.CORE.BUDGET finanzas.budgets.b_mkt();
CALL finanzas.budgets.b_mkt!SET_SPENDING_LIMIT(800);
CALL finanzas.budgets.b_mkt!ADD_RESOURCE(SYSTEM$REFERENCE('WAREHOUSE', 'mkt_wh', 'SESSION', 'APPLYBUDGET'));
Resource monitor	Budget
Solo warehouses	Warehouses + serverless + otros objetos
Puede suspender	Solo notifica
Lo crea ACCOUNTADMIN	Se puede delegar con roles de aplicación de budgets
Cuota y frecuencia configurables	Límite mensual
ACCOUNT_USAGE, INFORMATION_SCHEMA y ORGANIZATION_USAGE
Característica	SNOWFLAKE.ACCOUNT_USAGE	<db>.INFORMATION_SCHEMA	SNOWFLAKE.ORGANIZATION_USAGE
Alcance	Toda la cuenta	Una base de datos (más algunas funciones de cuenta)	Todas las cuentas de la organización
Latencia	De 45 min a 3 h según la vista	Ninguna (tiempo real)	Hasta 24 h en algunas vistas
Retención	365 días	De 7 días a 6 meses según la vista o función (por ejemplo, QUERY_HISTORY: 7 días; COPY_HISTORY: 14 días)	365 días
Objetos eliminados	Sí (columna DELETED)	No	Sí
Acceso	IMPORTED PRIVILEGES sobre la base SNOWFLAKE o roles de base de datos	Cualquier rol con acceso a los objetos	ORGADMIN o roles delegados
Roles de base de datos de SNOWFLAKE (para dar acceso parcial a ACCOUNT_USAGE):

OBJECT_VIEWER: metadatos de objetos.
USAGE_VIEWER: uso y consumo.
GOVERNANCE_VIEWER: políticas, tags y accesos.
SECURITY_VIEWER: usuarios, roles y logins.
SQL

GRANT DATABASE ROLE SNOWFLAKE.USAGE_VIEWER TO ROLE finops;
-- Acceso completo:
GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE TO ROLE auditor;
Regla de deducción del examen:

"Tiempo real" o "últimos minutos" → INFORMATION_SCHEMA.
"Último año", "objetos eliminados" o "toda la cuenta" → ACCOUNT_USAGE.
"Todas las cuentas de la organización" → ORGANIZATION_USAGE.
Vistas de ACCOUNT_USAGE para costos (además de las de tu resumen)
Vista	Qué responde
METERING_HISTORY	Créditos por hora de todos los servicios (warehouses, serverless, Cloud Services)
METERING_DAILY_HISTORY	Créditos por día, con el ajuste del 10% de Cloud Services (CREDITS_ADJUSTMENT_CLOUD_SERVICES)
WAREHOUSE_LOAD_HISTORY	Carga promedio: consultas en ejecución, en cola y bloqueadas (para dimensionar o activar multi-cluster)
STORAGE_USAGE	Almacenamiento total diario de la cuenta (bases de datos + stages + Fail-safe)
DATABASE_STORAGE_USAGE_HISTORY	Almacenamiento por base de datos, incluido el de Fail-safe
TABLE_STORAGE_METRICS	Bytes activos, de Time Travel, de Fail-safe y retenidos por clones por tabla
STAGE_STORAGE_USAGE_HISTORY	Almacenamiento de los stages internos
PIPE_USAGE_HISTORY	Créditos de Snowpipe
AUTOMATIC_CLUSTERING_HISTORY	Créditos de Automatic Clustering
SERVERLESS_TASK_HISTORY	Créditos de los tasks serverless
MATERIALIZED_VIEW_REFRESH_HISTORY	Créditos de mantenimiento de las vistas materializadas
SEARCH_OPTIMIZATION_HISTORY	Créditos de SOS
QUERY_ACCELERATION_HISTORY	Créditos de QAS
REPLICATION_GROUP_USAGE_HISTORY	Créditos y bytes transferidos por la replicación
DATA_TRANSFER_HISTORY	Transferencia de datos entre regiones o nubes
CORTEX_FUNCTIONS_USAGE_HISTORY (y variantes)	Tokens y créditos de las funciones de IA
Componentes del costo:

Cómputo: warehouses + serverless + Cloud Services por encima del 10%.
Almacenamiento: promedio mensual de TB, incluidos Time Travel y Fail-safe.
Transferencia de datos: salida hacia otras regiones o nubes. La entrada (ingress) no se cobra.
Trampa: "¿Por qué la tabla ocupa mucho más de lo que muestra SELECT?" → por Time Travel, Fail-safe y clones: revisa TABLE_STORAGE_METRICS.

Atribución de costos: tabla resumen
Pregunta	Herramienta
¿Cuánto gastó cada warehouse?	WAREHOUSE_METERING_HISTORY
¿Cuánto gastó cada consulta (sin tiempo inactivo)?	QUERY_ATTRIBUTION_HISTORY
¿Cuánto gastó cada job o pipeline?	QUERY_TAG + QUERY_ATTRIBUTION_HISTORY
¿Cuánto gastó cada departamento (objetos)?	Tags de centro de costo + TAG_REFERENCES + vistas de consumo (o un custom budget por tag)
¿Cuánto gastó cada usuario?	QUERY_ATTRIBUTION_HISTORY agrupado por USER_NAME
Warehouse compartido entre equipos	QUERY_TAG o tags sobre usuarios + atribución por consulta
Hoja rápida de trampas del Dominio 2
El peso del dominio es 20%.
Crear usuarios y roles con mínimo privilegio → USERADMIN. Otorgar cualquier privilegio → SECURITYADMIN (MANAGE GRANTS).
Los roles personalizados se otorgan a SYSADMIN.
ACCOUNTADMIN: al menos 2 usuarios, con MFA, y nunca como rol por defecto.
Los future grants de esquema ganan sobre los de base de datos.
ON ALL no cubre los objetos futuros y ON FUTURE no cubre los existentes.
Managed access → solo el propietario del esquema o MANAGE GRANTS otorgan privilegios.
Roles secundarios: leer = primario + secundarios; CREATE y propiedad = solo el primario.
En las políticas usa IS_ROLE_IN_SESSION(), no CURRENT_ROLE().
Rotación de key-pair → RSA_PUBLIC_KEY_2.
SAML2 = login; SCIM = aprovisionamiento; Snowflake OAuth = Snowflake emite el token; External OAuth = lo emite tu IdP.
Network policy de usuario > de cuenta; la lista de bloqueo > la de permitidos.
Identificador preferido: orgname-account_name.
Logging/tracing → event table, LOG_LEVEL, TRACE_LEVEL.
Logins de 6 meses → ACCOUNT_USAGE.LOGIN_HISTORY; de 7 días → la función de INFORMATION_SCHEMA.
Masking, row access, tags, clasificación y ACCESS_HISTORY → Enterprise.
Una masking policy por columna; una row access policy por tabla.
Row access se evalúa antes que masking.
Filtrar sin ver → projection policy; grupos mínimos → aggregation policy.
La clasificación etiqueta pero no enmascara (se combina con tag-based masking).
Evaluar la postura de seguridad → Trust Center (no requiere Business Critical).
Claves: rotación cada 30 días (todas las ediciones); rekeying anual → Enterprise; Tri-Secret → Business Critical.
Alertas: condición + acción + horario; se crean suspendidas; el correo requiere una notification integration y destinatarios verificados.
Failover → failover group (Business Critical); replication group = solo lectura (todas las ediciones). Client redirect → CONNECTION.
Resource monitor: lo crea solo ACCOUNTADMIN, no controla serverless, puede suspender y no consume créditos.
Budget: incluye serverless, solo notifica y tiene límite mensual.
ACCOUNT_USAGE: latencia de 45 min a 3 h, 365 días, incluye objetos eliminados. INFORMATION_SCHEMA: tiempo real, de 7 días a 6 meses.
Costo por consulta → QUERY_ATTRIBUTION_HISTORY; por warehouse → WAREHOUSE_METERING_HISTORY; ajuste del 10% → METERING_DAILY_HISTORY.
Almacenamiento "fantasma" (Time Travel, Fail-safe, clones) → TABLE_STORAGE_METRICS.

---

¿Seguimos con el **resumen del Módulo 3**? También puedo generarte **30 preguntas ultra-difíciles** solo sobre estos temas nuevos del Dominio 2.




