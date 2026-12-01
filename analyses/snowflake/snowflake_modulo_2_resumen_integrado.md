# Snowflake SnowPro Core — Módulo 2
## Resumen integrado: gestión de cuentas y gobernanza de datos

Este resumen integra el Dominio 2 de la guía SnowPro Core C03 con `snowflake linkedin_2.docx` y las secciones pertinentes de `notes.md`. Incluye los SQL que aparecen en los apuntes y ejemplos adicionales para aclarar cómo se relacionan los conceptos. Los SQL son ejemplos de estudio: adapta nombres, roles y permisos; no los ejecutes en una cuenta sin revisar el impacto.

> **Peso del dominio:** 20% según la guía SnowPro Core C03 utilizada para este resumen. Confirma la ponderación en la versión vigente de la guía.

## Alcance oficial

| Objetivo | Contenido que debes poder explicar o elegir |
|---|---|
| **2.1 Seguridad** | RBAC, jerarquía de objetos asegurables, DAC, network policies, MFA, autenticación federada/SSO, OAuth, key-pair, roles del sistema, funcionales, de cuenta, de base de datos, personalizados y secundarios; identificador de cuenta e inicio de sesión/seguimiento |
| **2.2 Gobernanza** | Enmascaramiento, seguridad por fila y columna, tags, políticas de privacidad, Trust Center, cifrado/rotación de claves, alertas/notificaciones, replicación/failover y linaje |
| **2.3 Supervisión y costos** | Resource monitors, consumo de warehouses, vistas `ACCOUNT_USAGE`, cost tags, budgets y supervisión de créditos |

---

## 2.1 Modelo y principios de seguridad

### Autenticación vs. autorización

- **Autenticación:** responde “¿quién eres?”. Verifica la identidad que inicia la sesión.
- **Autorización:** responde “¿qué puedes hacer?”. Snowflake la aplica principalmente mediante roles, privilegios y ownership.
- Tener credenciales válidas no implica tener permiso para consultar una tabla; tener un rol con privilegios tampoco reemplaza el proceso de autenticación.

### RBAC, DAC y ownership

- **RBAC (Role-Based Access Control):** los privilegios se conceden a roles; los roles se asignan a usuarios y pueden heredarse entre roles. Esto facilita administrar permisos por función en vez de otorgarlos usuario por usuario.
- **DAC (Discretionary Access Control):** el control que deriva de ser owner de un objeto y, dentro de las reglas de Snowflake, administrar su acceso. Snowflake combina la administración basada en roles con ownership; no son modelos mutuamente excluyentes.
- **OWNERSHIP:** privilegio de control del objeto. Cada objeto tiene un rol propietario. Transferir ownership es diferente de conceder `SELECT` o `USAGE`; revisa qué grants se conservan al transferirlo.
- Un usuario no recibe privilegios de objeto directamente en el patrón RBAC habitual: recibe roles; estos contienen los privilegios necesarios.

### Jerarquía de objetos asegurables (securable objects)

Los privilegios se conceden sobre objetos asegurables. Para la ruta común de consulta, piensa en esta cadena:

```text
Organization
└── Account
    └── Database
        └── Schema
            └── Table / View
```

Para consultar una tabla normalmente se requieren:

```text
USAGE en la database
+ USAGE en el schema
+ SELECT en la tabla o vista
```

Por ejemplo, tener `SELECT` sobre `SALES_DB.PUBLIC.SALES` no basta si al rol le falta `USAGE` sobre `SALES_DB` o `SALES_DB.PUBLIC`. Puede que la consulta falle o que el objeto no aparezca como esperas al explorar bajo ese rol.

```sql
GRANT USAGE ON DATABASE SALES_DB TO ROLE ANALYST;
GRANT USAGE ON SCHEMA SALES_DB.PUBLIC TO ROLE ANALYST;
GRANT SELECT ON TABLE SALES_DB.PUBLIC.SALES TO ROLE ANALYST;
```

Esta ruta es una guía para objetos dentro de una database; no significa que todos los objetos de Snowflake sean hijos de un schema. Warehouses, usuarios, shares y otros objetos tienen privilegios y ámbitos propios.

### Ejemplo: conceder acceso de solo lectura

```sql
CREATE ROLE ANALYST;

GRANT USAGE ON DATABASE SALES_DB
  TO ROLE ANALYST;

GRANT USAGE ON SCHEMA SALES_DB.PUBLIC
  TO ROLE ANALYST;

GRANT SELECT ON TABLE SALES_DB.PUBLIC.SALES
  TO ROLE ANALYST;

GRANT ROLE ANALYST
  TO USER PAULINO;
```

Para consultar la tabla, el rol necesita tanto `USAGE` sobre la database como `USAGE` sobre el schema, además de `SELECT` sobre la tabla. El grant del privilegio de tabla por sí solo no completa la cadena de acceso.

`USAGE` permite resolver/acceder al contenedor; no concede por sí mismo lectura de filas. `SELECT` permite leer una tabla o vista; `INSERT`, `UPDATE` y `DELETE` habilitan las operaciones correspondientes si también existe acceso al objeto y su contenedor.

### Roles y herencia

| Tipo de rol | Alcance |
|---|---|
| **Account role** | Se define en la cuenta y puede agrupar privilegios sobre objetos de esa cuenta. |
| **Database role** | Se define dentro de una database y su alcance se limita a esa database. Se concede a un account role; luego ese account role puede concederse al usuario. |
| **System-defined role** | Rol provisto por Snowflake, como `ACCOUNTADMIN`, `SYSADMIN`, `SECURITYADMIN`, `USERADMIN` y `PUBLIC`. |
| **Functional/custom role** | Rol creado para una función laboral o aplicación, como `ANALYST` o `ETL_SERVICE`. |
| **Secondary role** | Rol adicional activado en una sesión para sumar privilegios a los del rol primario. El comportamiento efectivo depende de qué roles están activos. |

```sql
CREATE DATABASE ROLE SALES_DB.REPORTING_ROLE;

GRANT USAGE ON SCHEMA SALES_DB.PUBLIC
  TO DATABASE ROLE SALES_DB.REPORTING_ROLE;

GRANT SELECT ON TABLE SALES_DB.PUBLIC.SALES
  TO DATABASE ROLE SALES_DB.REPORTING_ROLE;

GRANT DATABASE ROLE SALES_DB.REPORTING_ROLE
  TO ROLE ANALYST;

GRANT ROLE ANALYST TO USER PAULINO;
```

El rol de base de datos no se concede directamente al usuario en este patrón: se concede a un account role, que a su vez se concede al usuario.

Los roles pueden heredarse:

```sql
GRANT ROLE ANALYST TO ROLE SENIOR_ANALYST;
```

`SENIOR_ANALYST` hereda los privilegios de `ANALYST`. Esta cadena simplifica administración, pero también debe revisarse al investigar accesos inesperados.

Un privilegio concedido con `WITH GRANT OPTION` permite que el rol destinatario vuelva a conceder ese privilegio, dentro de las reglas de Snowflake. Limítalo a los roles responsables de administrar accesos y considera los efectos en cadena al revocarlo.

```sql
GRANT SELECT ON TABLE SALES_DB.PUBLIC.SALES
  TO ROLE DATA_STEWARD
  WITH GRANT OPTION;
```

Para comprobar los roles secundarios activos:

```sql
SELECT CURRENT_SECONDARY_ROLES();

USE SECONDARY ROLES NONE;
USE SECONDARY ROLES ALL;
```

`NONE` deja activos los privilegios del rol primario; `ALL` activa los roles secundarios concedidos. No asumas un valor predeterminado universal: verifica el contexto de la cuenta/sesión. Para diagnosticar acceso efectivo, confirma el rol primario y los secundarios activos.

Para operaciones de lectura/escritura, se consideran los privilegios del rol primario y de los roles secundarios activos. Para `CREATE` y la propiedad del objeto creado, se usa el rol primario activo: cambia al rol primario que tenga el privilegio `CREATE` requerido sobre el contenedor (por ejemplo, el schema). `DEFAULT_SECONDARY_ROLES` configura el comportamiento inicial de los roles secundarios para un usuario; su valor predeterminado puede variar entre cuentas y debe comprobarse, no asumirse.

### Roles del sistema que conviene distinguir

| Rol | Función principal | Atajo para elegir |
|---|---|---|
| **ACCOUNTADMIN** | Rol superior de administración de la cuenta; incluye responsabilidades financieras y administrativas amplias. | Operación de cuenta que exige privilegios superiores; evitarlo para trabajo rutinario. |
| **SECURITYADMIN** | Administración de roles, grants y responsabilidades de seguridad, según los privilegios concedidos. | Cambios de seguridad/acceso que no requieren tareas directas de usuario. |
| **USERADMIN** | Administración de usuarios y roles (por ejemplo, crear usuarios/roles cuando tiene los privilegios necesarios). | Crear o administrar identidades/roles. |
| **SYSADMIN** | Administración de warehouses y objetos de datos como databases, schemas y tablas. | Aprovisionar y administrar infraestructura/objetos de datos. |
| **PUBLIC** | Rol especial disponible para todos los usuarios de la cuenta. | No usarlo para distribuir acceso sensible o amplio sin una razón deliberada. |

Snowflake incluye una jerarquía de grants entre roles del sistema, pero no conviene reducirla a “un rol siempre puede hacer todo lo que hacen los roles inferiores”: los grants, la herencia y las facultades concretas deben verificarse para la tarea.

Como diagrama de memoria, `ACCOUNTADMIN` hereda las capacidades de `SECURITYADMIN` y `SYSADMIN`; `SECURITYADMIN` hereda de `USERADMIN`. `PUBLIC` está disponible para todos. `ORGADMIN`/`GLOBALORGADMIN` operan en el ámbito de organización, fuera de la jerarquía de roles de una cuenta. Es una jerarquía de grants, no una recomendación para usar `ACCOUNTADMIN` en tareas rutinarias.

Buenas prácticas de examen: mantener más de un usuario administrador de cuenta, protegerlos con MFA y evitar usar `ACCOUNTADMIN` como rol predeterminado. Los roles personalizados de administración de objetos suelen conectarse a `SYSADMIN` para que la jerarquía administrativa pueda heredar sus capacidades.

### Privilegios de warehouse

- `MONITOR`: consultar información de monitoreo/estado, según el objeto y el privilegio aplicable.
- `OPERATE`: operar el warehouse, por ejemplo suspenderlo o reanudarlo, sin conceder automáticamente administración completa de todos sus parámetros.
- `MODIFY`: modificar configuración del objeto cuando se concede sobre ese objeto.
- `OWNERSHIP`: control propietario del objeto.

Ejemplo de uso operativo:

```sql
ALTER WAREHOUSE COMPUTE_WH RESUME;
```

El SQL solo tendrá éxito si el rol activo tiene el privilegio requerido. `OPERATE` no equivale a `MODIFY`: uno permite operar el objeto; el otro, cambiar su configuración.

### Transferencia de ownership y managed access

El owner de un objeto normalmente puede administrar grants sobre ese objeto. En un **managed access schema**, las decisiones de grants quedan centralizadas en el owner del schema o en un rol con `MANAGE GRANTS`; los owners individuales de objetos no otorgan grants por su cuenta.

```sql
CREATE SCHEMA SALES_DB.VENTAS
  WITH MANAGED ACCESS;
```

Transferir ownership requiere atención a los grants existentes. Por ejemplo:

```sql
GRANT OWNERSHIP ON TABLE SALES_DB.PUBLIC.SALES
  TO ROLE DBA
  COPY CURRENT GRANTS;
```

`COPY CURRENT GRANTS` solicita conservar los grants existentes durante la transferencia. Si se usa otra opción o no se copian, el resultado sobre grants previos puede ser distinto. No presupongas que todos los accesos sobreviven automáticamente a un cambio de owner.

### Inspeccionar grants y diagnosticar acceso

```sql
SHOW GRANTS ON TABLE SALES_DB.PUBLIC.SALES;
SHOW GRANTS TO ROLE ANALYST;
SHOW GRANTS TO USER PAULINO;
SHOW GRANTS OF ROLE ANALYST;
SHOW FUTURE GRANTS IN SCHEMA SALES_DB.PUBLIC;
```

- `SHOW GRANTS ON ...`: grants asociados al objeto consultado.
- `SHOW GRANTS TO ROLE ...` o `TO USER ...`: grants/roles concedidos al destinatario.
- `SHOW GRANTS OF ROLE ...`: lugares o destinatarios a los que se otorgó ese rol.
- `SHOW FUTURE GRANTS ...`: grants configurados para objetos que se creen después en ese ámbito; no reemplaza los grants de objetos ya existentes.

Los grants masivos y los future grants atienden conjuntos distintos: `ON ALL` cubre objetos existentes y `ON FUTURE` los que se creen después. Si se necesitan ambos, configura ambos. Cuando hay future grants configurados a nivel de schema y database para el mismo tipo de objeto, los del schema tienen precedencia para ese schema. En un managed access schema, la administración de grants futuros corresponde al owner del schema o a un rol con `MANAGE GRANTS`.

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA SALES_DB.PUBLIC
  TO ROLE ANALYST;

GRANT SELECT ON FUTURE TABLES IN SCHEMA SALES_DB.PUBLIC
  TO ROLE ANALYST;
```

`REVOKE ... CASCADE` puede retirar grants que se hayan otorgado en cadena con `WITH GRANT OPTION`; comprueba el alcance antes de usarlo.

Secuencia práctica de diagnóstico:

1. Reproduce el problema bajo el rol de usuario correspondiente: `USE ROLE ANALYST;`.
2. Comprueba los roles concedidos y secundarios activos.
3. Revisa `USAGE` de database y schema y el privilegio sobre la tabla.
4. Consulta grants del objeto y del rol antes de solicitar permisos adicionales.
5. Si es un managed access schema, identifica quién puede administrar los grants.

### Autenticación

| Método | Qué resuelve | Uso típico |
|---|---|---|
| **Usuario/contraseña + MFA** | Verificación de identidad con más de un factor | Inicio interactivo; MFA añade un factor independiente a la contraseña. |
| **SSO / autenticación federada** | Confía en un Identity Provider (IdP) configurado para autenticar a la persona | Acceso corporativo centralizado mediante el proveedor de identidad. |
| **OAuth** | Acceso delegado mediante tokens, sin entregar la contraseña al cliente | Integraciones y aplicaciones que obtienen autorización delegada. |
| **Key-pair authentication** | El cliente demuestra posesión de una clave privada asociada a una clave pública registrada | Automatización, servicios, CI/CD y conectores; protege y rota la clave privada. |

No confundas SSO con autorización: SSO autentica al usuario; los roles de Snowflake siguen determinando qué puede hacer luego. OAuth usa tokens delegados; key-pair usa una pareja de claves criptográficas. No pongas contraseñas, tokens ni claves privadas en el SQL, el repositorio o los ejemplos de estudio.

#### Usuarios de personas y de servicios

| Tipo de usuario | Para qué sirve | Métodos típicos |
|---|---|---|
| **PERSON** | Usuario humano interactivo. | Inicio federado/contraseña con MFA, passkey u otros métodos permitidos por la política de autenticación. |
| **SERVICE** | Identidad no humana para aplicaciones, automatización y conectores. | Key-pair, OAuth o PAT, según el cliente y la configuración. |
| **LEGACY_SERVICE** | Compatibilidad con integraciones heredadas. | Conserva patrones antiguos; planifica su migración según la política vigente. |

El tipo disponible y los métodos permitidos dependen de la versión y políticas de la cuenta. Las authentication policies pueden restringir métodos de autenticación, tipos de cliente y requisitos de inscripción MFA; las password policies controlan requisitos de contraseñas. No confundas una política de contraseña con una política de autenticación.

Para rotar una clave pública sin interrumpir inmediatamente el servicio, se puede registrar una segunda clave, actualizar los clientes para usar la nueva pareja y luego retirar la anterior:

```sql
ALTER USER SVC_DBT SET RSA_PUBLIC_KEY_2 = '<nueva_clave_publica>';
-- Después de migrar y probar los clientes:
ALTER USER SVC_DBT UNSET RSA_PUBLIC_KEY;
```

Protege la clave privada fuera de Snowflake y no la escribas en archivos versionados.

#### SAML, SCIM y OAuth: distinguir el propósito

| Necesidad | Mecanismo |
|---|---|
| Autenticar usuarios mediante el proveedor de identidad corporativo | **SAML 2.0 / federación** |
| Aprovisionar y retirar usuarios/grupos desde el IdP | **SCIM** |
| Aplicación cliente que obtiene tokens OAuth de Snowflake | **Snowflake OAuth** |
| Tokens emitidos por un IdP externo y aceptados por Snowflake | **External OAuth** |

SAML resuelve inicio de sesión; SCIM sincroniza identidades y grupos. OAuth administra acceso con tokens y no es, por sí mismo, el mecanismo de aprovisionamiento de usuarios.

### Identificador de cuenta e historial de inicio de sesión

- El **account identifier** permite dirigir conexiones a la cuenta correcta. Puede expresarse con el identificador de organización/cuenta o con formatos de locator heredados, según la cuenta y el cliente.
- El formato `<organization_name>-<account_name>` suele ser preferible cuando está disponible, porque no depende del locator regional heredado. El host y formato exactos dependen del tipo de cuenta/conectividad.
- El nombre de usuario por sí solo no identifica de manera global una cuenta. En una conexión automatizada, configura endpoint/account, usuario y método de autenticación en el secreto seguro del runtime.
- **Login history** permite revisar cuándo y cómo los usuarios intentaron iniciar sesión y detectar patrones anómalos; los detalles y la retención dependen de la interfaz/vista.

```sql
SELECT
  EVENT_TIMESTAMP,
  USER_NAME,
  CLIENT_IP,
  REPORTED_CLIENT_TYPE,
  IS_SUCCESS,
  ERROR_MESSAGE
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
WHERE EVENT_TIMESTAMP >= DATEADD(DAY, -7, CURRENT_TIMESTAMP())
ORDER BY EVENT_TIMESTAMP DESC
LIMIT 100;
```

Consulta la vista con un rol que tenga permiso y considera su latencia; la ausencia de eventos recientes en `ACCOUNT_USAGE` no demuestra que nadie haya intentado iniciar sesión.

Para actividad reciente, `INFORMATION_SCHEMA.LOGIN_HISTORY()` y funciones relacionadas cubren una ventana corta. Para análisis histórico, usa `SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY`, teniendo en cuenta su latencia y retención; `ACCOUNT_USAGE.SESSIONS` sirve para analizar sesiones según los datos que expone la vista. Los periodos exactos varían por vista, así que verifica la documentación vigente.

#### Logging y tracing de código

Los mensajes de logging, trazas y métricas emitidos por procedimientos, UDFs y aplicaciones compatibles se consultan en una **event table**, no en `QUERY_HISTORY` ni en `LOGIN_HISTORY`. La cuenta puede usar la tabla de eventos provista por Snowflake o asociar una tabla configurada por el administrador.

Los parámetros principales incluyen `LOG_LEVEL`, `TRACE_LEVEL` y `METRIC_LEVEL`; sus ámbitos y valores aceptados dependen del tipo de objeto. Por ejemplo, `LOG_LEVEL` puede filtrar el nivel de mensajes y `TRACE_LEVEL` controla la captura de trazas. Verifica los valores admitidos por la versión vigente.

```sql
CREATE EVENT TABLE OBS.PUBLIC.MIS_EVENTOS;
ALTER ACCOUNT SET EVENT_TABLE = OBS.PUBLIC.MIS_EVENTOS;
ALTER PROCEDURE CARGAR_VENTAS() SET LOG_LEVEL = 'INFO';

SELECT TIMESTAMP, RECORD_TYPE, RECORD, VALUE
FROM OBS.PUBLIC.MIS_EVENTOS
WHERE RECORD_TYPE = 'LOG'
ORDER BY TIMESTAMP DESC;
```

### Network rules y network policies

- Una **network rule** describe ubicaciones/direcciones de red admitidas por una política.
- Una **network policy** aplica la decisión de permitir/bloquear y se asigna a una cuenta o usuario.
- Crear una rule no la aplica automáticamente: debe usarse desde una policy y la policy debe asignarse.
- Una policy asignada al usuario puede tener prioridad sobre una policy asignada a la cuenta. Revisa la precedencia documentada para la configuración concreta.
- Una regla de bloqueo puede prevalecer sobre una de permitidos dentro de la misma policy; al diseñar una allowlist revisa ambas listas y evita bloquear la dirección administrativa.
- Las rules son objetos de schema; las policies son objetos de cuenta. Las rules pueden describir direcciones IP y, según el modo, endpoints de ingreso/salida o identificadores de conectividad privada.

Ejemplo de allowlist IPv4 (usa rangos reales aprobados por tu administrador; el rango de abajo es solo ilustrativo):

```sql
CREATE NETWORK RULE SECURITY_DB.POLICIES.CORP_INGRESS
  MODE = INGRESS
  TYPE = IPV4
  VALUE_LIST = ('203.0.113.0/24');

CREATE NETWORK POLICY CORP_POLICY
  ALLOWED_NETWORK_RULE_LIST =
    ('SECURITY_DB.POLICIES.CORP_INGRESS');

ALTER ACCOUNT SET NETWORK_POLICY = CORP_POLICY;
-- O, si el alcance debe ser un usuario:
ALTER USER PAULINO SET NETWORK_POLICY = CORP_POLICY;
```

El bloque muestra el orden: definir direcciones → crear policy → asignarla. Evita aplicar una allowlist sin confirmar que la IP de administración esté incluida, para no bloquear el acceso. El rol o privilegio necesario depende de la operación; la creación y modificación de policies son tareas administrativas, no permisos concedidos a todos los usuarios.

---

## 2.2 Gobernanza de datos

Gobernanza organiza cómo se clasifican, descubren, protegen, auditan y rastrean los datos durante su ciclo de vida. No es una sola función ni equivale únicamente a seguridad.

### Row Access Policy vs. masking policy

| Requisito | Mecanismo | Qué cambia |
|---|---|---|
| Un usuario/rol solo debe ver filas autorizadas | **Row access policy** | Filas que devuelve la consulta |
| El usuario puede ver la fila, pero no el dato sensible de una columna | **Masking policy** | Valor de la columna |

Una row access policy filtra filas durante la consulta; los usuarios pueden ejecutar el mismo `SELECT`, pero ven filas distintas según el contexto. Una masking policy devuelve el valor original o uno enmascarado en tiempo de consulta. No elimina ni reemplaza el valor almacenado.

Como atajo de examen, la guía C03 utilizada aquí asocia varias capacidades avanzadas de gobernanza —como masking, row access policies, tagging/clasificación y `ACCESS_HISTORY`— con Enterprise; Tri-Secret Secure, conectividad privada y failover se asocian con Business Critical. La disponibilidad concreta depende de la función, región, cuenta y versión de la guía.

**Edición mínima de Dynamic Data Masking:** Enterprise. La capacidad se incluye bajo el conjunto de gobernanza avanzada de masking policies y row access policies.

Como regla general, una tabla o vista tiene una row access policy efectiva y una columna tiene una masking policy efectiva. Cuando ambas se aplican, la row access policy filtra las filas y luego la masking policy transforma los valores de las filas que siguen visibles. Para imponer “puede filtrar por la columna pero no verla”, evalúa una projection policy en lugar de tratar masking y row access como equivalentes.

#### Ejemplo de row access policy

```sql
CREATE OR REPLACE ROW ACCESS POLICY SALES_DB.SECURITY.SALES_TERRITORY
  AS (TERRITORY STRING)
  RETURNS BOOLEAN ->
    CASE
      WHEN IS_ROLE_IN_SESSION('SALES_ADMIN') THEN TRUE
      WHEN IS_ROLE_IN_SESSION('ANALYST_LATAM')
        AND TERRITORY = 'LATAM' THEN TRUE
      WHEN IS_ROLE_IN_SESSION('ANALYST_EMEA')
        AND TERRITORY = 'EMEA' THEN TRUE
      ELSE FALSE
    END;

ALTER TABLE SALES_DB.PUBLIC.SALES
  ADD ROW ACCESS POLICY SALES_DB.SECURITY.SALES_TERRITORY
  ON (TERRITORY);
```

`TRUE` permite que la fila pase el filtro y `FALSE` la excluye. `IS_ROLE_IN_SESSION` comprueba si el rol está activo en la sesión, incluida la jerarquía de roles aplicable. La policy debe tener firma compatible con las columnas a las que se aplica y no debe dejar filas visibles por error.

Para inspeccionar o encontrar dónde está aplicada una policy:

```sql
DESCRIBE ROW ACCESS POLICY SALES_DB.SECURITY.SALES_TERRITORY;
SELECT *
FROM TABLE(
  SALES_DB.INFORMATION_SCHEMA.POLICY_REFERENCES(
    POLICY_NAME => 'SALES_DB.SECURITY.SALES_TERRITORY'
  )
);
```

La sintaxis/visibilidad de `POLICY_REFERENCES` depende de si se consulta el scope de database o de cuenta; valida el nombre de la función de tabla y los permisos para ese alcance. `GET_DDL` también permite inspeccionar la definición DDL de un objeto:

```sql
SELECT GET_DDL(
  'ROW_ACCESS_POLICY',
  'SALES_DB.SECURITY.SALES_TERRITORY'
);
```

#### Ejemplo de masking policy

```sql
CREATE OR REPLACE MASKING POLICY SALES_DB.SECURITY.EMAIL_MASK
  AS (VAL STRING)
  RETURNS STRING ->
    CASE
      WHEN IS_ROLE_IN_SESSION('PII_ADMIN') THEN VAL
      ELSE '***MASKED***'
    END;

ALTER TABLE SALES_DB.PUBLIC.CUSTOMERS
  MODIFY COLUMN EMAIL
  SET MASKING POLICY SALES_DB.SECURITY.EMAIL_MASK;
```

El rol autorizado recibe el valor original; otros roles reciben una representación enmascarada. La policy se evalúa en tiempo de consulta. Asegúrate de que el tipo de argumento/retorno de la policy sea compatible con el tipo de la columna.

Una masking policy puede recibir columnas adicionales para aplicar enmascaramiento condicional (por ejemplo, según un campo de consentimiento). Se puede reutilizar en columnas compatibles; una columna tiene una política de masking efectiva a la vez. Para reemplazar una policy ya asignada, usa el flujo de `UNSET` y `SET` o la opción `FORCE` cuando sea aplicable.

Funciones de contexto útiles:

- `IS_ROLE_IN_SESSION()` considera roles activos en la sesión y la jerarquía de roles aplicable; suele ser más apropiada que `CURRENT_ROLE()` para decisiones de acceso por rol.
- `CURRENT_ROLE()` devuelve el rol primario actual.
- `INVOKER_ROLE()` puede ayudar a identificar el rol que invoca una vista/UDF en contextos compatibles.
- `CURRENT_ACCOUNT()` permite identificar la cuenta actual, por ejemplo en lógica de vistas compartidas.

Para un usuario que no debe ver una columna ni siquiera al seleccionarla, una **projection policy** puede ser más apropiada que masking si el caso encaja con sus reglas. No la confundas con masking: masking oculta/cambia el valor; projection restringe su proyección en resultados.

### Tags y clasificación

- Un **tag** es metadato clave/valor asociado a objetos, por ejemplo `SENSITIVITY = 'PII'`.
- Los tags facilitan búsqueda, clasificación, auditoría y asignación de costos; no filtran filas ni enmascaran valores por sí solos.
- Se pueden asociar tags a objetos y columnas. El mecanismo de propagación/propiedad depende del tipo de tag y del objeto; no supongas que todas las asignaciones se heredan de forma idéntica.
- **Tagging manual:** una persona asigna una clasificación conocida.
- **Data Classification:** herramientas de Snowflake pueden sugerir clasificaciones para ayudar a identificar datos sensibles; revisa resultados antes de automatizar decisiones.

**Pregunta probable del blueprint:** “¿Qué capacidad ayuda a detectar y clasificar/etiquetar automáticamente datos sensibles?” → **Data Classification**. No confundas las funciones:

| Capacidad | Papel |
|---|---|
| **Data Classification** | Analiza datos y ayuda a descubrir categorías sensibles y sus posibles etiquetas de clasificación. |
| **Tagging** | Asocia metadata/etiquetas a un objeto; puede ser manual o formar parte de un flujo de clasificación. Un tag solo no protege el dato. |
| **Masking policy** | Cambia el valor de una columna que ve el consumidor según la policy/contexto. |
| **Row access policy** | Decide qué filas puede ver una consulta. |

La clasificación puede producir sugerencias/resultados que requieren revisión y aplicación según el flujo configurado. No asumas que detectar una columna sensible equivale por sí solo a enmascararla, ni que cada etiqueta sugerida ya está aplicada.

```sql
CREATE TAG SALES_DB.GOVERNANCE.SENSITIVITY
  COMMENT = 'Sensitivity classification';

ALTER TABLE SALES_DB.PUBLIC.CUSTOMERS
  MODIFY COLUMN EMAIL
  SET TAG SALES_DB.GOVERNANCE.SENSITIVITY = 'PII';
```

Un tag de clasificación etiqueta el dato; no concede permisos y no aplica automáticamente una política a menos que se configure expresamente una política basada en tags. Ejemplo conceptual de tag-based masking:

```sql
ALTER TAG SALES_DB.GOVERNANCE.SENSITIVITY
  SET MASKING POLICY SALES_DB.SECURITY.EMAIL_MASK;
```

Antes de usar tag-based masking, verifica compatibilidad de tipos, alcance, edición y permisos. Esta asociación puede hacer que una policy se aplique a columnas con el tag correspondiente; no es lo mismo que asignar manualmente la policy a una sola columna.

La clasificación automática puede invocarse mediante capacidades de clasificación del sistema (por ejemplo, `SYSTEM$CLASSIFY`), pero el nombre del procedimiento no significa que cada clasificación sugerida quede aprobada o etiquetada sin revisión. Examina el resultado y aplica las decisiones de gobernanza explícitamente.

Snowflake puede clasificar datos usando categorías de privacidad (por ejemplo, identificadores directos, cuasi-identificadores y datos sensibles) y categorías semánticas (por ejemplo, email o número telefónico). Los tags de sistema pueden incluir `SNOWFLAKE.CORE.SEMANTIC_CATEGORY` y `SNOWFLAKE.CORE.PRIVACY_CATEGORY`. Un classification profile puede asociarse a una database o schema para respaldar flujos de clasificación y etiquetado automático; la clasificación detecta/etiqueta, pero no enmascara por sí sola.

Los tags pueden heredarse o propagarse desde contenedores a objetos/columnas según su configuración; el valor específico del objeto puede prevalecer sobre el heredado. `ALLOWED_VALUES` restringe valores aceptados para un tag. En tag-based masking, la policy debe ser compatible con el tipo de columna y una asignación directa a la columna puede tener precedencia sobre la asociación heredada del tag.

```sql
SELECT SYSTEM$GET_TAG(
  'GOVERNANCE_DB.PUBLIC.SENSITIVITY',
  'SALES_DB.PUBLIC.CUSTOMERS.EMAIL',
  'COLUMN'
);

SELECT *
FROM TABLE(
  SALES_DB.INFORMATION_SCHEMA.TAG_REFERENCES(
    'SALES_DB.PUBLIC.CUSTOMERS.EMAIL',
    'COLUMN'
  )
);
```

### Políticas de privacidad

Las políticas de privacidad protegen datos cuando usuarios consultan estadísticas o comparten resultados. Un ejemplo es una **aggregation policy**, que puede exigir un tamaño mínimo de grupo para que una consulta agregada devuelva resultados; esto reduce la posibilidad de inferir información personal a partir de grupos muy pequeños.

No son lo mismo que:

- una **row access policy**, que decide qué filas puede ver una consulta;
- una **masking policy**, que transforma el valor mostrado en una columna;
- un **tag**, que clasifica/metadocumenta el objeto.

Al estudiar una política de privacidad, identifica qué riesgo limita (por ejemplo, resultados agregados demasiado pequeños), a qué objeto se aplica y qué consultas puede restringir. No la describas como un filtro normal que simplemente elimina columnas o filas.

| Política | Qué limita |
|---|---|
| **Aggregation policy** | Consultas que no respetan el tamaño mínimo de grupo configurado. |
| **Projection policy** | Exposición de una columna en el conjunto de resultados, bajo sus reglas. |
| **Join policy** | Uso de una tabla sin las condiciones de join requeridas para el escenario habilitado. |
| **Differential privacy** | Inferencia sobre individuos mediante ruido y un presupuesto de privacidad. |

Estas políticas no son intercambiables con row access ni masking. Aprende el riesgo que controla cada una; detalles de sintaxis, disponibilidad y restricciones se deben confirmar en la documentación vigente.

### Preparación de privacidad para sharing y clean rooms

Las políticas de privacidad tienen usos relacionados, pero no cumplen exactamente la misma función:

- **Secure view + share:** comparte solo las filas o columnas que el proveedor autorizó. Es útil para data sharing entre cuentas conocidas; puede combinarse con `CURRENT_ACCOUNT()` para aplicar filtros por consumidor.
- **Projection, masking y row access policies:** pueden impedir ver una columna, enmascarar valores o limitar filas dentro del entorno compartido.
- **Aggregation, projection y join policies:** son útiles en **Data Clean Rooms** para requerir grupos mínimos, ocultar columnas y limitar columnas autorizadas para cruces.
- **Differential privacy:** añade ruido controlado a resultados agregados para reducir el riesgo de inferencia sobre individuos.

En un Data Clean Room, la preparación suele ser más estricta: el proveedor crea plantillas aprobadas y el consumidor puede ejecutar solo esas consultas. Ninguna parte recibe las filas individuales de la otra; el resultado se limita a datos agregados permitidos.

**Permisos habituales para crear y administrar un Data Clean Room:**

- **`ACCOUNTADMIN`:** suele utilizarse para instalar o activar la aplicación, crear recursos de cuenta y delegar la administración del clean room.
- **Permisos sobre objetos:** `CREATE DATABASE`, `CREATE SCHEMA`, `CREATE TABLE` y acceso de `USAGE`/`SELECT` a los datos que participarán.
- **Warehouse:** `USAGE` sobre el warehouse; `OPERATE` si el rol debe administrarlo o iniciarlo según el flujo.
- **Sharing:** privilegios para crear shares o listings y agregar las cuentas participantes.
- **Políticas de privacidad:** permisos para crear y aplicar aggregation, projection y join policies; requisitos adicionales si se usa privacidad diferencial.
- Las cuentas y roles exactos deben revisar los privilegios que solicita la aplicación o el proveedor, porque el rol propietario y el funcionamiento pueden variar según la edición y la configuración vigente.

**Cuadro de preparación de funcionalidades relacionadas:**

| Funcionalidad | Qué debe estar preparado antes de usarla |
|---|---|
| **Masking policy** | Definir la política, aplicarla a las columnas y verificar los roles que reciben el valor visible. |
| **Row access policy** | Definir la condición de acceso y asignarla a las tablas o vistas correspondientes. |
| **Privacy policy** | Configurar el tratamiento permitido y asociarlo al flujo o contexto de datos habilitado. |
| **Secure view + share** | Crear la vista segura, los grants y el share; probar el acceso simulado del consumidor. |
| **Data Clean Room** | Crear el room, preparar datos y políticas y aprobar las plantillas que puede ejecutar cada participante. |
| **Listing** | Preparar metadatos, términos, visibilidad y modalidad de acceso; configurar cumplimiento entre regiones si aplica. |
| **Replication / failover** | Crear los objetos replicados y los grupos; establecer la cuenta secundaria y los permisos de promoción. |

### Matriz de permisos de gobernanza

| Funcionalidad | Permisos o roles principales |
|---|---|
| **Crear usuarios/roles** | `USERADMIN` o privilegios delegados de `CREATE USER` y `CREATE ROLE`. |
| **Conceder/revocar grants** | `MANAGE GRANTS`/`SECURITYADMIN` sobre el ámbito correspondiente. |
| **Crear/administrar warehouses** | `CREATE WAREHOUSE` en la cuenta; los consumidores necesitan `USAGE` y las operaciones requieren `OPERATE`/`MODIFY`/`MONITOR`. |
| **Row access / masking / projection / aggregation / join policies** | Privilegios `CREATE` sobre políticas y permisos `APPLY` sobre tablas/columnas/vistas; la disponibilidad exacta depende del tipo y edición. |
| **Classification / tags** | Privilegios de creación y aplicación de tags; permisos de ejecución sobre el perfil o proceso de clasificación habilitado. |
| **Network policies** | `CREATE NETWORK POLICY` y privilegios de administración para aplicarlas a cuenta o usuario. |
| **Authentication / password policies** | Administración mediante roles habilitados, habitualmente `SECURITYADMIN` o `ACCOUNTADMIN`, según el ámbito. |
| **Resource monitor** | `CREATE RESOURCE MONITOR` y administración asociada a `ACCOUNTADMIN` o delegación vigente; asignar y suspender almacenes requiere control adecuado. |
| **Budget** | Permisos específicos del objeto de sistema o base de datos; un budget no otorga permisos sobre los recursos que monitorea. |
| **Trust Center** | Rol con acceso y permisos de supervisión para ejecutar análisis y revisar hallazgos. |
| **Alertas / notificaciones** | `CREATE ALERT` o privilegio equivalente, `EXECUTE ALERT`, warehouse o cómputo serverless y destinos verificados. |
| **Linaje / ACCOUNT_USAGE** | Rol con acceso a `SNOWFLAKE.ACCOUNT_USAGE` o database role de uso/vistas correspondientes. |

### Snowflake Horizon y linaje

Snowflake Horizon reúne capacidades de gobernanza, descubrimiento y cumplimiento. Para este dominio, recuerda las tareas que habilita: descubrir activos, clasificar datos, administrar políticas y comprender linaje.

- **Data lineage:** relaciona origen, transformaciones/dependencias y destinos; ayuda a evaluar impacto de cambios y auditar datos.
- La vista `SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES` puede ayudar a revisar dependencias entre objetos; no debe confundirse con un historial completo de cada fila o transformación SQL.
- Views como `ACCESS_HISTORY`, `LOGIN_HISTORY`, `GRANTS_TO_USERS` y `GRANTS_TO_ROLES` permiten análisis de acceso/auditoría, sujeto a permisos y latencia.
- Las vistas de `ACCOUNT_USAGE` son telemetría histórica con latencia; no son un panel operativo en tiempo real.

#### Qué se puede revisar con `ACCESS_HISTORY`

`SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY` registra actividad de acceso a objetos asociada con consultas y es útil para auditoría y linaje:

| Campo/estructura | Qué ayuda a investigar |
|---|---|
| `QUERY_ID`, `QUERY_START_TIME` | Identificar la consulta y cuándo ocurrió. |
| `USER_NAME` | Identificar qué usuario ejecutó la consulta. |
| `DIRECT_OBJECTS_ACCESSED` | Objetos referenciados directamente por la consulta. |
| `BASE_OBJECTS_ACCESSED` | Objetos base a los que se llegó a través de vistas u otras referencias. |
| `OBJECTS_MODIFIED` | Objetos modificados por la consulta, útil para revisar escrituras/cambios. |

Ejemplo de auditoría básica:

```sql
SELECT
  QUERY_ID,
  QUERY_START_TIME,
  USER_NAME,
  DIRECT_OBJECTS_ACCESSED,
  BASE_OBJECTS_ACCESSED,
  OBJECTS_MODIFIED
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
WHERE QUERY_START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
  AND USER_NAME = 'ANALYST_USER'
ORDER BY QUERY_START_TIME DESC;
```

**No confundir las fuentes:**

- `ACCESS_HISTORY`: qué objetos fueron accedidos o modificados por consultas; permite filtrar por usuario y estudiar linaje.
- `GRANTS_TO_USERS` / `GRANTS_TO_ROLES`: qué roles o privilegios fueron otorgados. No son el registro de consultas que el usuario ejecutó.
- `QUERY_HISTORY`: texto/estado/duración de consultas, incluyendo información para investigar ejecuciones fallidas; no reemplaza el linaje por objeto de `ACCESS_HISTORY`.
- `OBJECT_DEPENDENCIES`: dependencias entre objetos, no eventos de acceso ejecutados por usuarios.

Como regla de examen, si preguntan por consultas de un usuario o por objetos modificados mediante una consulta, `ACCESS_HISTORY` puede responder **ambas** (A y D en la pregunta de práctica). La disponibilidad y el detalle dependen de la edición, permisos y latencia de `ACCOUNT_USAGE`.

### Cifrado y gestión de claves

- Snowflake cifra datos en reposo y en tránsito; la plataforma administra la jerarquía y el uso de claves para el cifrado de datos.
- Conceptualmente hay claves de alto nivel que protegen claves inferiores, y claves de datos que cifran los datos. No memorices una implementación interna como si la cuenta administrara manualmente cada clave de micropartición.
- **Envelope encryption:** se protegen/rotan claves de cifrado en niveles superiores sin tener que volver a cifrar de cero todos los datos en cada rotación.
- La rotación hace que los datos nuevos usen la clave activa; las claves previas pueden seguir siendo necesarias para descifrar datos cifrados antes de la rotación.
- Las opciones de customer-managed keys / Tri-Secret Secure son funcionalidades específicas y pueden depender de edición/configuración; no son el comportamiento base de toda cuenta.

### Trust Center, privacidad, alertas y notificaciones

- **Trust Center:** ayuda a evaluar la postura de seguridad/compliance de la cuenta mediante hallazgos, recomendaciones y detecciones de riesgo. Si el escenario pregunta “¿dónde revisar la postura de seguridad/configuraciones riesgosas de la cuenta?”, la respuesta más directa es **Trust Center**.
- **`ACCOUNT_USAGE` y `ACCESS_HISTORY`:** fuentes para consultar evidencia histórica de uso/acceso; no sustituyen el panel de postura de seguridad de Trust Center.
- **Network policy:** controla los orígenes de conexión permitidos; no es un servicio que evalúe toda la postura de gobernanza de la cuenta.
- Trust Center puede distinguir configuraciones incorrectas persistentes y eventos puntuales cuando el hallazgo/producto presenta esas categorías.
- **Privacy policies:** gobiernan el procesamiento/uso de datos personales en los contextos habilitados; no son sinónimo de una masking policy ni de una row access policy.
- **Alerts:** evalúan una condición según una programación y realizan una acción cuando se cumple. Para alertas basadas en consulta hay que considerar la programación, el warehouse/ejecución y los privilegios del owner.
- **Notifications:** requieren la integración/configuración permitida y destinatarios válidos. Una alerta activada no garantiza por sí sola que el correo llegue: verifica la integración y que el destinatario esté validado.

No existe una única sentencia SQL aplicable a todo tipo de alerta o canal de notificación. Sigue la sintaxis y los privilegios de la integración específica antes de crearla. En una alerta programada, comprueba privilegios para crear/ejecutar la alerta y `USAGE` sobre el schema, el warehouse y los objetos que consulta; no asumas que `ACCOUNTADMIN` es el único rol que puede hacerlo si se conceden los privilegios requeridos.

Trust Center está disponible en Snowsight dentro de las áreas de gobernanza y seguridad. Los scanners pueden agruparse en paquetes como Security Essentials, benchmarks CIS y detecciones de amenazas; la disponibilidad, costo y contenido de cada paquete pueden cambiar. Sus roles de aplicación pueden incluir `SNOWFLAKE.TRUST_CENTER_ADMIN` y `SNOWFLAKE.TRUST_CENTER_VIEWER`. Trust Center no es sinónimo de `ACCOUNT_USAGE` y no se debe asumir que requiere Business Critical.

Las alertas tienen condición, programación y acción. Se crean suspendidas y se deben reanudar explícitamente. Las notificaciones pueden usar integraciones de email, queue o webhook; el correo puede requerir destinatarios verificados. Las funciones de envío y privilegios exactos dependen del canal elegido.

```sql
CREATE NOTIFICATION INTEGRATION EMAIL_INT
  TYPE = EMAIL
  ENABLED = TRUE
  ALLOWED_RECIPIENTS = ('seguridad@example.com');

-- Una alerta creada debe habilitarse explícitamente:
ALTER ALERT ALERTA_SEGURIDAD RESUME;
```

Resource monitors y budgets también notifican, pero se orientan al consumo; una alerta sirve para evaluar una condición programada que puede ser de negocio, seguridad u operativa.

#### Cifrado y claves: recordatorios de examen

Snowflake cifra datos en reposo y en tránsito; el cifrado base forma parte del servicio. AES-256 en reposo y TLS 1.2 o superior en tránsito son referencias comunes de estudio, sujetas a la documentación de plataforma y región.

- La rotación de claves administrada por Snowflake es automática; no confundas rotación de clave activa con re-cifrado de datos históricos.
- `PERIODIC_DATA_REKEYING` es una opción de re-cifrado periódico asociada a Enterprise en la guía utilizada. Verifica su disponibilidad y alcance actuales.
- **Tri-Secret Secure** combina una clave administrada por el cliente con la protección de Snowflake; revocar la clave del cliente puede impedir el acceso a los datos. Se asocia a Business Critical.
- Los stages admiten opciones de cifrado específicas; no memorices valores de cifrado como universales para todas las ubicaciones, integraciones y tipos de URL.

### Replicación y failover

- **Replication** copia objetos/datos seleccionados a una cuenta secundaria según la configuración y el grupo de replicación.
- **Failover** cambia qué cuenta/región actúa como primaria cuando el proceso de continuidad se inicia.
- No asumas que una réplica tiene sesiones, queries en ejecución, cachés de warehouse o estado operacional idéntico al de la cuenta primaria.
- Algunos objetos/configuraciones y tipos de datos pueden tener requisitos o limitaciones de replicación. Evalúa el alcance del grupo y el proceso de promoción antes de depender de él para recuperación.

Ejemplo conceptual de una base réplica:

```sql
CREATE DATABASE PROD_DB_REPLICA
  AS REPLICA OF PROD_ACCOUNT.PROD_DB;

ALTER DATABASE PROD_DB_REPLICA REFRESH;
```

Este patrón requiere que la replicación esté habilitada/configurada entre las cuentas y que `PROD_ACCOUNT` sea un identificador de cuenta apropiado; no basta con ejecutar el SQL en una cuenta sin habilitación. El scheduling y el failover suelen configurarse mediante estructuras/grupos de replicación, no con la sentencia de refresh sola.

Para diferenciar objetivos:

| Tipo | Objetivo | Promoción del secundario |
|---|---|---|
| **Replication group** | Replicar objetos seleccionados para distribución/lectura en otra cuenta. | No es el mecanismo de failover promovible descrito aquí. |
| **Failover group** | Recuperación ante desastres y conmutación de la cuenta primaria. | El secundario puede promoverse cuando se ejecuta el procedimiento de failover. |

El grupo secundario es de solo lectura antes de promoverse. El soporte por edición, los tipos de objetos replicables y la sintaxis se deben validar en la documentación vigente. Replicar puede incurrir en consumo serverless, transferencia entre regiones/nubes y almacenamiento en la cuenta secundaria. No asumas que se replican sesiones, historial de consultas o cachés.

**Client Redirect** usa un objeto `CONNECTION` para proporcionar un endpoint que puede apuntar a la cuenta primaria vigente; evita que aplicaciones tengan que cambiar manualmente de URL al cambiar de primaria. Su disponibilidad y requisitos de edición deben confirmarse en el blueprint vigente.

---

## 2.3 Supervisión y gestión de costos

### Qué genera costo y qué herramienta lo limita

- **Credits:** unidad de consumo de cómputo; su valor monetario depende del contrato, edición, cloud y región.
- **Warehouse:** consume créditos mientras está activo; tamaño, generación y tiempo activo determinan el consumo. La suspensión reduce el cómputo ocioso.
- **Serverless:** servicios como Snowpipe, algunas tareas, clustering y funciones AI pueden tener métricas/unidades de consumo propias.
- **Storage:** se factura separadamente según el uso de almacenamiento y el esquema tarifario vigente.
- **Costos de transferencia y Cloud Services** también pueden aplicar; consulta la tabla de consumo y la región para cifras actuales.

No concluyas el costo mensual a partir solo del tamaño de la tabla o el warehouse. Mira tiempo de uso, frecuencia, concurrencia, servicios serverless y edición/región.

### Resource monitors vs. budgets

| Control | Para qué sirve | Límite importante |
|---|---|---|
| **Resource monitor** | Monitorear/controlar consumo de créditos asociado a warehouses asignados; puede avisar o suspender al alcanzar umbrales configurados. | No sustituye una vista completa del gasto de servicios serverless ni del costo total de la cuenta. |
| **Budget** | Seguimiento más amplio del gasto/consumo de objetos y servicios compatibles, con alertas según el alcance configurado. | Revisa la compatibilidad del objeto/servicio y los permisos necesarios. |
| **ACCOUNT_USAGE** | Consultas históricas para analizar qué warehouse/consulta/usuario consumió recursos. | Vistas con latencia y acceso gobernado; no son la herramienta de bloqueo preventivo del warehouse. |

Si un warehouse alcanza el umbral y se suspende, los trabajos que dependan de él pueden fallar o quedar en espera. Diseña los triggers con atención y usa notificaciones antes de acciones de suspensión cuando el objetivo sea anticipar el límite.

| Necesidad | Mecanismo principal | Alcance / respuesta |
|---|---|---|
| Establecer cuotas, notificaciones o suspensión de warehouses | **Resource monitor** | Consumo de créditos de warehouses asignados; puede avisar, suspender o suspender inmediatamente según los triggers. |
| Seguir costo/consumo en un conjunto más amplio de objetos o servicios compatibles | **Budget** | Seguimiento y alertas de consumo para los objetos/servicios que admite la función. |
| Investigar cuánto se consumió históricamente | **`ACCOUNT_USAGE`** | Consultas sobre uso pasado, agregadas por warehouse o atribuidas a queries; es telemetría y puede tener latencia. |

Ejemplo orientativo para un resource monitor:

```sql
CREATE RESOURCE MONITOR MONTHLY_WH_LIMIT
  WITH CREDIT_QUOTA = 100
  FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS
    ON 75 PERCENT DO NOTIFY
    ON 90 PERCENT DO SUSPEND
    ON 100 PERCENT DO SUSPEND_IMMEDIATE;

ALTER WAREHOUSE ETL_WH
  SET RESOURCE_MONITOR = MONTHLY_WH_LIMIT;
```

`CREDIT_QUOTA` fija una cuota para el periodo; los triggers definen qué hacer al cruzar porcentajes. `NOTIFY` avisa; `SUSPEND` espera a que terminen las consultas activas; `SUSPEND_IMMEDIATE` puede interrumpirlas. El ejemplo se asigna a un warehouse: no es un budget que cubra automáticamente todo serverless/storage.

El resource monitor es un mecanismo de administración de consumo, no un warehouse ni un query. Su monitoreo/configuración no consume créditos de cómputo de warehouse como si ejecutara una carga analítica; los warehouses que monitorea sí consumen créditos normalmente mientras están activos.

#### Reglas de examen para resource monitors

- Los resource monitors controlan créditos de warehouses asignados; no controlan directamente todo el consumo serverless, almacenamiento o transferencia.
- Puede existir un monitor de cuenta y también monitores asignados a warehouses; si más de uno aplica, el que alcance primero su trigger puede suspender el warehouse.
- `FREQUENCY` define el ciclo de reinicio de la cuota; los triggers pueden enviar notificaciones, suspender al terminar consultas activas o suspender inmediatamente.
- Los triggers pueden configurarse por encima del 100% para permitir sobreconsumo antes de una acción. La cantidad de triggers por acción y los valores válidos dependen de las reglas vigentes.
- Un warehouse suspendido por un monitor no se reanuda normalmente hasta que cambie el periodo o se ajuste o quite la condición del monitor.
- La administración de resource monitors está restringida; `ACCOUNTADMIN` puede crearlos y la administración puede delegarse mediante privilegios compatibles. Confirma los privilegios actuales antes de asignar esta responsabilidad.

Un monitor puede tener más de un warehouse asignado; cada warehouse tiene un solo monitor directamente asignado, además del monitor de cuenta que pueda aplicar. `NOTIFY_USERS` y correo requieren usuarios/destinatarios configurados de forma válida.

#### Budgets

Los budgets permiten seguir y notificar consumo en un ámbito más amplio que un resource monitor, incluyendo categorías serverless u objetos compatibles según el tipo de budget. Pueden abarcar un conjunto de recursos y usarse con agrupación/tagging cuando esté soportado.

**Regla de examen:** un budget notifica/ayuda a administrar el gasto, pero no suspende warehouses. Para suspender warehouses al cruzar una cuota, utiliza resource monitors. El account budget y los custom budgets tienen objetos de sistema, permisos y sintaxis específicos; confirma la configuración para la cuenta antes de usar los ejemplos de API.

```sql
-- Ejemplos conceptuales: permisos y disponibilidad dependen de la cuenta.
CALL SNOWFLAKE.LOCAL.ACCOUNT_ROOT_BUDGET!ACTIVATE();
CALL SNOWFLAKE.LOCAL.ACCOUNT_ROOT_BUDGET!SET_SPENDING_LIMIT(5000);
```

### Consultas de costos desde `ACCOUNT_USAGE`

Las vistas viven en el database `SNOWFLAKE`, schema `ACCOUNT_USAGE`. Se requiere un rol con permisos de lectura adecuados, por ejemplo un database role de monitoreo disponible en la cuenta o privilegios importados apropiados. Las vistas se actualizan con retraso, que varía por vista.

#### Elegir la fuente según la ventana de análisis

| Fuente | Alcance | Cuándo conviene |
|---|---|---|
| `<DB>.INFORMATION_SCHEMA` | Database y funciones asociadas, con ventanas de historial cortas. | Consultas operativas recientes; algunas funciones ofrecen información cercana a tiempo real. |
| `SNOWFLAKE.ACCOUNT_USAGE` | Historial de la cuenta, normalmente con latencia y retención más amplia. | Análisis de meses, metadatos de objetos eliminados y auditoría histórica. |
| `SNOWFLAKE.ORGANIZATION_USAGE` | Uso consolidado entre cuentas de una organización. | Reportes a nivel organizacional; puede tener mayor latencia. |

No uses “tiempo real” o un número fijo de días como garantía para todas las vistas: la retención, latencia y acceso son específicos de cada vista o función. El acceso parcial a `ACCOUNT_USAGE` puede delegarse mediante database roles de Snowflake, como roles de observación de uso, gobierno o seguridad disponibles en la cuenta; no siempre es necesario conceder privilegios importados completos.

#### Otras vistas de costos que conviene reconocer

| Vista | Uso |
|---|---|
| `METERING_HISTORY` / `METERING_DAILY_HISTORY` | Uso de créditos por servicio y ajuste diario de Cloud Services. |
| `WAREHOUSE_LOAD_HISTORY` | Consultas ejecutándose, en cola o bloqueadas; ayuda a razonar sobre concurrencia. |
| `STORAGE_USAGE` / `DATABASE_STORAGE_USAGE_HISTORY` | Tendencia de almacenamiento por cuenta o database. |
| `TABLE_STORAGE_METRICS` | Bytes activos, de Time Travel, Fail-safe o retenidos por clones. |
| `STAGE_STORAGE_USAGE_HISTORY` | Almacenamiento en stages internos. |
| `PIPE_USAGE_HISTORY` | Consumo de Snowpipe. |
| `AUTOMATIC_CLUSTERING_HISTORY` | Créditos de Automatic Clustering. |
| `SERVERLESS_TASK_HISTORY` | Consumo de tasks serverless. |
| `MATERIALIZED_VIEW_REFRESH_HISTORY` | Mantenimiento de vistas materializadas. |
| `SEARCH_OPTIMIZATION_HISTORY` / `QUERY_ACCELERATION_HISTORY` | Consumo de SOS y QAS. |
| `REPLICATION_GROUP_USAGE_HISTORY` / `DATA_TRANSFER_HISTORY` | Consumo de replicación y transferencia. |

El almacenamiento facturable puede exceder el tamaño lógico que devuelve una consulta: Time Travel, Fail-safe y clones pueden mantener bytes adicionales. `TABLE_STORAGE_METRICS` ayuda a investigar estas categorías.

#### Consumo por warehouse durante los últimos siete días

```sql
SELECT
  WAREHOUSE_NAME,
  ROUND(SUM(CREDITS_USED), 3) AS CREDITS_7D
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE START_TIME >= DATEADD(DAY, -7, CURRENT_TIMESTAMP())
GROUP BY WAREHOUSE_NAME
ORDER BY CREDITS_7D DESC;
```

`WAREHOUSE_METERING_HISTORY` ayuda a comparar warehouses y tendencias; agrega consumo por intervalos, no atribuye cada crédito a una consulta individual.

#### Consultas con mayor costo atribuido

```sql
WITH QUERY_COST AS (
  SELECT
    QUERY_ID,
    MAX(WAREHOUSE_NAME) AS WAREHOUSE_NAME,
    SUM(CREDITS_ATTRIBUTED_COMPUTE) AS CREDITS_ATTRIBUTED_COMPUTE
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
  WHERE START_TIME >= DATEADD(DAY, -7, CURRENT_TIMESTAMP())
  GROUP BY QUERY_ID
)
SELECT
  LEFT(QH.QUERY_TEXT, 100) AS QUERY_PREVIEW,
  QC.WAREHOUSE_NAME,
  ROUND(QC.CREDITS_ATTRIBUTED_COMPUTE, 5) AS CREDITS,
  ROUND(QH.EXECUTION_TIME / 1000.0, 1) AS SECONDS,
  QH.QUERY_TYPE
FROM QUERY_COST QC
JOIN SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY QH
  ON QC.QUERY_ID = QH.QUERY_ID
ORDER BY QC.CREDITS_ATTRIBUTED_COMPUTE DESC
LIMIT 10;
```

`QUERY_ATTRIBUTION_HISTORY` aporta créditos atribuidos a la consulta; `QUERY_HISTORY` aporta texto y detalles de ejecución. Agrupar por `QUERY_ID` evita contar varias filas de atribución como consultas distintas, por ejemplo cuando una consulta se extiende a través de cambios de warehouse.

#### Etiquetar consultas para chargeback/cost allocation

```sql
ALTER SESSION SET QUERY_TAG = 'FINANCE_DAILY_LOAD';

-- Ejecutar aquí el trabajo que se desea identificar.
SELECT COUNT(*) FROM SALES_DB.PUBLIC.SALES;

ALTER SESSION UNSET QUERY_TAG;
```

La etiqueta se adjunta a las consultas posteriores de la sesión mientras esté configurada. Usa valores que identifiquen de forma consistente el trabajo/equipo, y elimina o cambia la etiqueta al cambiar de job para no atribuir consultas incorrectamente.

### Cost Center Tags vs. `QUERY_TAG`

- Un **cost-center tag** se aplica a un objeto Snowflake —por ejemplo, un warehouse— para asociarlo a un equipo/departamento y habilitar reporting financiero, showback o chargeback.
- **`QUERY_TAG`** es un parámetro de sesión que etiqueta las consultas ejecutadas durante esa sesión; es útil para atribución por job/pipeline.
- Son complementarios: el tag del warehouse responde “¿a qué centro de costo pertenece este recurso?”; `QUERY_TAG` responde “¿qué proceso originó esta consulta?”.
- Un tag por sí solo clasifica metadata: no mueve créditos, no impone un presupuesto y no garantiza que un reporte agregue gastos por ese tag; configura/consulta la herramienta de cost management correspondiente.

```sql
CREATE TAG GOVERNANCE_DB.COST_ALLOCATION.COST_CENTER
  COMMENT = 'Department responsible for warehouse consumption';

ALTER WAREHOUSE ETL_WH
  SET TAG GOVERNANCE_DB.COST_ALLOCATION.COST_CENTER = 'FINANCE';
```

Utiliza valores consistentes (por ejemplo, `FINANCE`, `MARKETING` o `DATA_PLATFORM`) y asegúrate de que el warehouse y el tag estén dentro del scope permitido. Los nombres de tags y su visibilidad deben ser coherentes con el modelo de chargeback/showback de la organización.

```sql
SELECT
  COALESCE(QUERY_TAG, '(no tag)') AS QUERY_TAG,
  COUNT(DISTINCT QUERY_ID) AS QUERIES,
  ROUND(SUM(CREDITS_ATTRIBUTED_COMPUTE), 5) AS TOTAL_CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE START_TIME >= DATEADD(DAY, -7, CURRENT_TIMESTAMP())
GROUP BY QUERY_TAG
ORDER BY TOTAL_CREDITS DESC
LIMIT 10;
```

Para revisar otras necesidades:

- `QUERY_HISTORY`: estado, duración, bytes y texto de consultas.
- `QUERY_ATTRIBUTION_HISTORY`: créditos atribuidos a queries.
- `WAREHOUSE_METERING_HISTORY`: consumo de warehouses.
- `LOGIN_HISTORY` / `ACCESS_HISTORY`: análisis de actividad/autorización, con el nivel de detalle disponible.
- `GRANTS_TO_USERS` / `GRANTS_TO_ROLES`: relación de grants.
- `CORTEX_AI_FUNCTIONS_USAGE_HISTORY`: seguimiento de consumo de funciones de IA cuando esté disponible.

Confirma los nombres de columnas y la latencia en la documentación vigente; vistas y métricas pueden evolucionar.

### Vistas `ACCOUNT_USAGE` de mayor prioridad

| Vista | Pregunta que responde |
|---|---|
| **`QUERY_HISTORY`** | ¿Qué consultas se ejecutaron y con qué estado, duración, warehouse y detalles disponibles? |
| **`QUERY_ATTRIBUTION_HISTORY`** | ¿Cuántos créditos de cómputo se atribuyeron a cada query? |
| **`WAREHOUSE_METERING_HISTORY`** | ¿Cuántos créditos consumió cada warehouse en el tiempo? |
| **`LOGIN_HISTORY`** | ¿Qué actividad de inicio de sesión se registró? |
| **`ACCESS_HISTORY`** | ¿Qué accesos/lecturas de objetos se registraron para auditoría? |

Si debes memorizar solo una diferencia de costos: `QUERY_ATTRIBUTION_HISTORY` es por query; `WAREHOUSE_METERING_HISTORY` agrega por warehouse. `QUERY_HISTORY` aporta detalles de ejecución, pero no es la vista de atribución de créditos por query.

### Inspección visual en Snowsight

**Admin → Cost Management** permite observar tendencias de consumo y presupuestos con filtros por servicio. **Query History** ayuda a investigar duración y uso de cada consulta. Para ver costo atribuido a una consulta individual, consulta `QUERY_ATTRIBUTION_HISTORY`; la vista agregada por warehouse no reemplaza ese análisis.

---

## Aclaraciones sobre apuntes que pueden inducir a error

1. **`SELECT` no basta para leer una tabla:** revisa también `USAGE` en la database y el schema.
2. **RBAC y DAC no se excluyen:** los grants se organizan por roles, y ownership también afecta quién administra el objeto y su acceso.
3. **OWNERSHIP no es un grant de lectura:** transferirlo es una operación distinta; decide explícitamente qué ocurre con grants existentes.
4. **Database roles no van directamente al usuario:** se conceden a account roles, y estos a usuarios.
5. **No asumas si los roles secundarios están activos:** revisa `CURRENT_SECONDARY_ROLES()` y configura `ALL`/`NONE` para aislar una prueba.
6. **Network rule no bloquea por sí sola:** la network policy la referencia y debe asignarse a account o user.
7. **Row access vs. masking:** row access filtra registros; masking cambia valores de columnas.
8. **Tag no es policy:** un tag clasifica/metadocumenta. Solo aplica masking si configuras expresamente una relación de política basada en tags.
9. **La clasificación automática es una sugerencia/ayuda:** inspecciona el resultado antes de considerar un dato “clasificado y protegido”.
10. **Resource monitor no es un presupuesto global:** su ámbito principal son warehouses; budgets y vistas de uso cubren preguntas más amplias, según compatibilidad.
11. **`ACCOUNT_USAGE` no es en tiempo real:** contempla latencia y permisos antes de concluir que no hubo actividad.
12. **No memorices detalles cambiantes como “OAuth token dura exactamente 10 minutos” o “esta policy solo existe desde una edición fija”** sin corroborar la guía vigente; duración, disponibilidad y edición dependen de la función/configuración.
13. **Jerarquía de acceso:** `SELECT` sobre la tabla no reemplaza `USAGE` sobre database y schema.
14. **Roles secundarios:** `USE SECONDARY ROLES NONE` ayuda a probar el rol primario; privilegios `CREATE` no se deben asumir heredados desde roles secundarios.
15. **Data Classification no es masking:** la primera detecta/clasifica; la segunda cambia el valor que ve el consumidor.
16. **Trust Center no es `ACCOUNT_USAGE`:** Trust Center evalúa postura/riesgo; `ACCOUNT_USAGE` permite consultar telemetría histórica.
17. **Resource monitor vs. budget:** monitor controla créditos de warehouses; budget sirve a seguimiento más amplio de consumo compatible; `ACCOUNT_USAGE` analiza lo ocurrido.
18. **Cost-center tag vs. `QUERY_TAG`:** el primero etiqueta un recurso/objeto para asignación financiera; el segundo, consultas de una sesión/job.

## Repaso rápido

- **Recuerdo:** ¿qué diferencia hay entre `SHOW GRANTS ON TABLE` y `SHOW GRANTS TO ROLE`?
  - **Respuesta esperada:** el primero inspecciona grants del objeto; el segundo, grants/privilegios concedidos al rol.
- **Aplicación:** el usuario debe ver únicamente ventas de su región, pero los valores permitidos de cada fila no cambian. ¿Qué mecanismo corresponde?
  - **Respuesta esperada:** row access policy, porque el requisito filtra filas según el contexto.
- **Aplicación:** seguridad pide que todos vean las filas, pero solo el rol PII autorizado vea el email real. ¿Qué mecanismo corresponde?
  - **Respuesta esperada:** masking policy; se aplica en tiempo de consulta y transforma el valor mostrado según el rol.
- **Aplicación:** finanzas requiere saber cuál consulta concreta gastó más créditos la semana pasada. ¿Qué vista revisarías?
  - **Respuesta esperada:** `QUERY_ATTRIBUTION_HISTORY`, posiblemente unida a `QUERY_HISTORY` para obtener texto y detalles.
- **Aplicación:** un rol tiene `SELECT` en una tabla, pero no puede descubrirla o consultarla. ¿Qué revisarías antes de otorgar más privilegios de tabla?
  - **Respuesta esperada:** `USAGE` sobre la database y el schema, además del rol activo y los grants efectivos.
- **Aplicación:** finanzas quiere clasificar los warehouses por departamento, además de etiquetar cada pipeline por ejecución. ¿Qué dos mecanismos usarías?
  - **Respuesta esperada:** cost-center tags en los warehouses y `QUERY_TAG` en cada sesión/job; son dos dimensiones distintas de atribución.
- **Recuerdo:** ¿dónde consultarías los logs emitidos por un procedimiento, y dónde buscarías auditoría histórica de inicios de sesión?
  - **Respuesta esperada:** logs en la event table; auditoría histórica en `SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY`. Para actividad reciente, revisa la función pertinente de `INFORMATION_SCHEMA`.
- **Aplicación:** una consulta debe requerir un grupo mínimo de personas antes de mostrar agregados. ¿Qué tipo de política investigarías?
  - **Respuesta esperada:** aggregation policy; una projection policy restringe columnas en los resultados y una row access policy filtra filas.
- **Aplicación:** necesitas vigilar créditos de warehouses y suspenderlos al superar una cuota, además de seguir consumo serverless. ¿Qué combinación corresponde?
  - **Respuesta esperada:** resource monitor para límites/acciones sobre warehouses y budget para observar consumo más amplio compatible; el budget no suspende warehouses.

## Fuentes integradas

- [Guía de estudio SnowPro Core C03 (PDF)](./SnowProCoreStudyGuideC03_ESP%20(1).pdf)
- [Resumen snowflake linkedin_2 (DOCX)](./snowflake%20linkedin_2.docx)
- [notes.md](./notes.md)
- [Complemento falta_modulo_2.md](./falta_modulo_2.md) (integrado selectivamente; los detalles variables se marcaron para validación contra documentación vigente).

Fuente	Retención	Latencia
INFORMATION_SCHEMA.LOGIN_HISTORY()	7 días	Casi en tiempo real
SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY	365 días	Hasta ~90 minutos

Objeto	Alcance
NETWORK POLICY	Account-level object
NETWORK RULE	Schema-level object

SHOW GRANTS TO ROLE → quién recibió el rol. ✅
SHOW GRANTS ON ROLE → privilegios sobre el objeto rol.

✅ Snowflake almacena únicamente la clave pública.

✅ La clave privada puede protegerse con passphrase.

Con Okta + SCIM, normalmente:

se sincronizan usuarios;
se sincronizan grupos;
esos grupos se materializan como roles en Snowflake.

Por eso:

✅ Se crea o sincroniza un rol como DATA_ANALYSTS y los usuarios reciben ese rol.

Al ejecutar:

SQL
ALTER ACCOUNT SET NETWORK_POLICY = np_vpn;

la nueva política reemplaza a la anterior.

No hace falta borrar primero la existente.