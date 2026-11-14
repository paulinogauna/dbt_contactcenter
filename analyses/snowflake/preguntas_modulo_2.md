# Módulo 2 — Banco de preguntas ultra-difíciles (Tanda 1: P1–P20)
## Snowflake SnowPro Core COF-C03 · Dominio 2: Gestión de cuentas y gobernanza (20%)
### Foco: 2.1 Modelo de seguridad

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 1** (2.1 Roles de sistema) [Selección única]
Por una auditoría, hay que crear una **network policy** y asignarla a nivel de cuenta. La política de la empresa prohíbe usar ACCOUNTADMIN para tareas que pueda hacer un rol con menos privilegios.
¿Qué rol de sistema es el **mínimo** adecuado?
A. USERADMIN
B. SECURITYADMIN
C. SYSADMIN
D. PUBLIC

---

**Pregunta 2** (2.1 Jerarquía de roles) [Selección única]
El equipo de datos creó el rol personalizado `DATA_ENG`, que es propietario de 300 tablas. Un administrador con el rol **SYSADMIN** necesita modificar una de esas tablas y recibe un error de privilegios. Nadie otorgó explícitamente nada a SYSADMIN.
¿Cuál es la causa más probable según las buenas prácticas de Snowflake?
A. SYSADMIN nunca puede modificar tablas; hace falta ACCOUNTADMIN.
B. Las tablas están en un esquema con managed access.
C. SYSADMIN necesita roles secundarios activos.
D. `DATA_ENG` no fue otorgado a SYSADMIN: la buena práctica es que los roles personalizados cuelguen de SYSADMIN para que este herede sus privilegios.

---

**Pregunta 3** (2.1 Future grants) [Selección única]
El administrador ejecutó:
```sql
GRANT SELECT ON FUTURE TABLES IN DATABASE ventas TO ROLE lector;
GRANT SELECT ON FUTURE TABLES IN SCHEMA ventas.staging TO ROLE qa;
```
Luego un ingeniero crea `ventas.reportes.resumen_mensual` (en el esquema `reportes`, **no** en `staging`).
¿Qué rol recibe automáticamente SELECT sobre la tabla nueva?
A. `lector`, porque en `reportes` no hay future grants a nivel de esquema y se aplica el de la base de datos.
B. `qa`, porque los future grants de esquema siempre ganan.
C. Los dos roles.
D. Ninguno, porque los future grants de base de datos quedan anulados en cuanto existe uno de esquema en la misma base de datos.

---

**Pregunta 4** (2.1 Grants masivos) [Seleccione 2 de 5]
El esquema `fin.reportes` ya tiene 80 tablas, y cada semana se crean tablas nuevas. El rol `AUDITOR` necesita leer **todas, las actuales y las futuras**.
¿Qué **dos** sentencias hacen falta (además de `USAGE` sobre la base de datos y el esquema)?
A. `GRANT SELECT ON SCHEMA fin.reportes TO ROLE auditor;`
B. `GRANT SELECT ON ALL TABLES IN SCHEMA fin.reportes TO ROLE auditor;`
C. `GRANT OWNERSHIP ON SCHEMA fin.reportes TO ROLE auditor;`
D. `GRANT SELECT ON FUTURE TABLES IN SCHEMA fin.reportes TO ROLE auditor WITH GRANT OPTION;` (obligatorio para objetos futuros)
E. `GRANT SELECT ON FUTURE TABLES IN SCHEMA fin.reportes TO ROLE auditor;`

---

**Pregunta 5** (2.1 Managed access) [Seleccione 2 de 5]
El esquema `rrhh.nomina` se creó con `WITH MANAGED ACCESS`. Su propietario es el rol `RRHH_ADMIN`. El rol `ANALISTA_RRHH` crea allí la tabla `bonos`, de la que es propietario.
¿Cuáles **dos** afirmaciones son correctas?
A. `ANALISTA_RRHH` **no** puede otorgar `SELECT` sobre `bonos` a otro rol, aunque sea su propietario.
B. `ANALISTA_RRHH` puede otorgar privilegios sobre `bonos` con `WITH GRANT OPTION`.
C. `RRHH_ADMIN` (propietario del esquema) o un rol con `MANAGE GRANTS` pueden otorgar privilegios sobre `bonos`.
D. En un esquema con managed access, ningún rol puede crear tablas.
E. Managed access solo se puede definir a nivel de base de datos.

---

**Pregunta 6** (2.1 Transferencia de propiedad) [Selección única]
La vista `v_ventas` pertenece al rol `DEV` y tiene `SELECT` otorgado a 5 roles distintos. Un administrador ejecuta `GRANT OWNERSHIP ON VIEW v_ventas TO ROLE prod_owner;` sin ninguna cláusula adicional.
¿Qué ocurre?
A. La propiedad se transfiere y los 5 grants se conservan automáticamente.
B. La propiedad se transfiere y los 5 grants se eliminan sin aviso.
C. La sentencia falla: como el objeto tiene grants hacia otros roles, hay que indicar `COPY CURRENT GRANTS` (conservarlos) o `REVOKE CURRENT GRANTS` (eliminarlos).
D. La propiedad queda compartida entre `DEV` y `prod_owner`.

---

**Pregunta 7** (2.1 Roles secundarios) [Selección única]
Una usuaria tiene como primario el rol `LECTURA`, que solo tiene `SELECT`. Su rol secundario `DESARROLLO` tiene `CREATE TABLE` en `dev.sandbox`. Ejecuta `USE SECONDARY ROLES ALL;` y luego `CREATE TABLE dev.sandbox.prueba (id INT);`.
¿Qué ocurre?
A. La tabla se crea y queda como propietario `DESARROLLO`.
B. La tabla se crea y queda como propietario `LECTURA`.
C. La tabla se crea con propiedad compartida entre los dos roles.
D. Falla: la autorización para crear objetos se evalúa **solo con el rol primario**, que no tiene `CREATE TABLE`.

---

**Pregunta 8** (2.1 Roles de base de datos) [Selección única]
Un administrador crea `CREATE DATABASE ROLE ventas.lectores;`, le otorga SELECT sobre varias vistas y quiere que la usuaria Ana la use.
¿Qué secuencia es correcta?
A. `GRANT DATABASE ROLE ventas.lectores TO USER ana;` y Ana ejecuta `USE ROLE ventas.lectores;`.
B. `GRANT DATABASE ROLE ventas.lectores TO ROLE analista;` y `GRANT ROLE analista TO USER ana;`. Ana trabaja con `USE ROLE analista;`.
C. Ana ejecuta `USE DATABASE ROLE ventas.lectores;` sin necesidad de grants.
D. `GRANT USAGE ON DATABASE ROLE ventas.lectores TO USER ana;`

---

**Pregunta 9** (2.1 Jerarquía de roles en políticas) [Selección única]
La masking policy de `EMAIL` usa `WHEN CURRENT_ROLE() = 'PII_READER' THEN val`. El rol `PII_READER` está otorgado al rol `SENIOR_ANALYST`, y Juan trabaja con `USE ROLE SENIOR_ANALYST;` (sin roles secundarios). Juan ve `***`.
¿Qué cambio hace que Juan vea el email **sin otorgarle roles nuevos**?
A. Cambiar la condición a `IS_ROLE_IN_SESSION('PII_READER')`, que es verdadera cuando el rol está en la jerarquía activa de la sesión.
B. Cambiar la condición a `CURRENT_USER() = 'PII_READER'`.
C. Darle a Juan `OWNERSHIP` sobre la política.
D. Recrear la columna como VARIANT.

---

**Pregunta 10** (2.1 Usuarios de servicio) [Selección única]
Para un pipeline de Airflow se crea `CREATE USER svc_airflow TYPE = SERVICE;`. El ingeniero intenta asignarle una contraseña y conectarse con usuario y contraseña, y no puede.
¿Por qué y cómo debe autenticarse?
A. Hay que habilitar MFA para el usuario de servicio.
B. Debe usar SSO con SAML2.
C. Los usuarios `TYPE = SERVICE` no admiten contraseña; se autentican con métodos como **key-pair**, OAuth o tokens de acceso programático.
D. Hay que cambiarlo a `TYPE = PERSON` y desactivar la network policy.

---

**Pregunta 11** (2.1 Key-pair) [Selección única]
Durante una rotación, `svc_dbt` tiene cargadas `RSA_PUBLIC_KEY` (la anterior) y `RSA_PUBLIC_KEY_2` (la nueva). Seguridad quiere confirmar **qué clave pública** está registrada en cada ranura antes de retirar la anterior.
¿Qué consulta da esa información?
A. `SHOW GRANTS TO USER svc_dbt;`
B. `SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY WHERE USER_NAME = 'SVC_DBT';`
C. `SHOW NETWORK POLICIES;`
D. `DESC USER svc_dbt;` y comparar las columnas `RSA_PUBLIC_KEY_FP` y `RSA_PUBLIC_KEY_2_FP` (huellas) con las de las claves de los clientes.

---

**Pregunta 12** (2.1 SSO y aprovisionamiento) [Selección única]
Una empresa configuró SSO con Okta (SAML2). Un empleado fue dado de baja en Okta, pero Seguridad descubre que todavía puede entrar a Snowflake con **usuario y contraseña** locales, que se habían creado antes del SSO.
¿Qué medida resuelve el problema de raíz?
A. Crear una network policy que bloquee la IP del empleado.
B. Configurar **SCIM** para que las bajas en Okta deshabiliten automáticamente los usuarios en Snowflake (y quitar o deshabilitar las contraseñas locales con una authentication policy).
C. Cambiar la security integration SAML2 por External OAuth.
D. Volver a ejecutar `CREATE SECURITY INTEGRATION ... TYPE = SAML2` con `ENABLED = TRUE`.

---

**Pregunta 13** (2.1 OAuth) [Selección única]
Una empresa usa Tableau Server y quiere que cada usuario se conecte a Snowflake **con su propia identidad**, sin guardar contraseñas en Tableau, y que **Snowflake** sea quien emita los tokens. No tienen un servidor de autorización externo.
¿Qué integración corresponde?
A. Snowflake OAuth (`TYPE = OAUTH`, con `OAUTH_CLIENT = TABLEAU_SERVER`).
B. External OAuth con `EXTERNAL_OAUTH_TYPE = OKTA`.
C. SCIM.
D. Un usuario de servicio compartido con key-pair.

---

**Pregunta 14** (2.1 Network policies) [Selección única]
La network policy de la cuenta usa:
- `ALLOWED_NETWORK_RULE_LIST`: una regla con `10.0.0.0/16`
- `BLOCKED_NETWORK_RULE_LIST`: una regla con `10.0.5.0/24`

Un usuario sin network policy propia se conecta desde la IP `10.0.5.8`.
¿Qué ocurre?
A. Se permite, porque la IP está dentro del rango permitido `/16`.
B. Se permite solo si el usuario es ACCOUNTADMIN.
C. Se **bloquea**, porque la lista de bloqueo tiene prioridad sobre la de permitidos.
D. Se bloquea, porque las reglas con rangos superpuestos invalidan toda la política.

---

**Pregunta 15** (2.1 Network rules) [Selección única]
Un ingeniero ejecuta:
```sql
CREATE NETWORK RULE seg.reglas.oficina MODE = INGRESS TYPE = IPV4 VALUE_LIST = ('203.0.113.0/24');
```
y espera que desde ese momento solo se pueda entrar desde ese rango. Una hora después siguen entrando usuarios desde cualquier IP.
¿Qué falta?
A. Ejecutar `ALTER NETWORK RULE seg.reglas.oficina SET ENABLED = TRUE;`.
B. Cambiar `MODE` a `EGRESS`.
C. Esperar 24 horas a que se propague.
D. Crear una **network policy** que referencie la regla en `ALLOWED_NETWORK_RULE_LIST` y **asignarla** a la cuenta o a los usuarios.

---

**Pregunta 16** (2.1 Network rules con conectividad privada) [Selección única]
Una cuenta Business Critical en AWS quiere permitir el acceso **solo desde un VPC endpoint específico** de PrivateLink, no desde rangos de IP.
¿Qué tipo de network rule corresponde?
A. `TYPE = IPV4` con la IP privada del endpoint.
B. `TYPE = AWSVPCEID` con el ID del VPC endpoint.
C. `TYPE = HOST_PORT` con `MODE = EGRESS`.
D. `TYPE = AZURELINKID`.

---

**Pregunta 17** (2.1 Identificadores de cuenta) [Selección única]
Un equipo de conectividad quiere armar la URL de conexión de la cuenta usando el formato **preferido** por Snowflake.
¿Qué consulta devuelve las partes de ese identificador?
A. `SELECT CURRENT_ORGANIZATION_NAME() || '-' || CURRENT_ACCOUNT_NAME();`
B. `SELECT CURRENT_ACCOUNT() || '.' || CURRENT_REGION();`
C. `SELECT CURRENT_USER() || '@' || CURRENT_ACCOUNT();`
D. `SELECT SYSTEM$ALLOWLIST();`

---

**Pregunta 18** (2.1 Logging and tracing) [Selección única]
Un stored procedure de Python usa `logger.info("procesadas %s filas", n)`. Después de varias ejecuciones, el equipo no encuentra esos mensajes en ningún lado.
¿Dónde deberían aparecer y qué hay que revisar?
A. En `ACCOUNT_USAGE.QUERY_HISTORY`, columna `QUERY_TEXT`.
B. En `ACCOUNT_USAGE.LOGIN_HISTORY`.
C. En la **event table** asociada a la cuenta (por defecto, `SNOWFLAKE.TELEMETRY.EVENTS`). Hay que revisar que `LOG_LEVEL` (en el procedimiento, el esquema, la base de datos o la cuenta) no esté en `OFF` y permita el nivel `INFO`.
D. En el resultado del `CALL`, como una columna adicional.

---

**Pregunta 19** (2.1 Auditoría de inicios de sesión) [Selección única]
Para una investigación forense, Seguridad necesita todos los intentos de inicio de sesión **fallidos de los últimos 4 meses**, con la IP de origen, el cliente usado y el motivo del error.
¿Qué fuente es la adecuada?
A. `TABLE(INFORMATION_SCHEMA.LOGIN_HISTORY())`
B. `SNOWFLAKE.ACCOUNT_USAGE.SESSIONS`
C. `SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY`
D. `SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY`, filtrando `IS_SUCCESS = 'NO'` (con columnas como `CLIENT_IP`, `REPORTED_CLIENT_TYPE` y `ERROR_MESSAGE`).

---

**Pregunta 20** (2.1 Tracing) [Selección única]
Un equipo quiere registrar trazas (spans) de sus UDF de Python **solo cuando el código agrega eventos** explícitamente, para no llenar la event table con trazas de cada ejecución.
¿Qué valor de `TRACE_LEVEL` corresponde?
A. `ON_EVENT`
B. `ALWAYS`
C. `OFF`
D. `INFO`

---
---

# 🔑 Clave de respuestas — Tanda 1 (Módulo 2)

| # | Resp. | Explicación |
|---|---|---|
| 1 | **B** | SECURITYADMIN gestiona los grants y la seguridad de la cuenta, incluidas las network policies. USERADMIN solo crea usuarios y roles. |
| 2 | **D** | Los roles personalizados deben otorgarse a SYSADMIN para que este herede el acceso a sus objetos. Si no, quedan "huérfanos" y fuera de la jerarquía. |
| 3 | **A** | Los future grants de esquema tienen prioridad **solo en ese esquema**. En `reportes`, que no tiene future grants propios, se aplica el de la base de datos. |
| 4 | **B, E** | `ON ALL` cubre las tablas existentes y `ON FUTURE` las futuras: hacen falta las dos. No existe `SELECT ON SCHEMA` para leer tablas, y `WITH GRANT OPTION` no es necesario. |
| 5 | **A, C** | En un esquema con managed access, los propietarios de los objetos **pierden** la capacidad de otorgar privilegios; solo el propietario del esquema o un rol con `MANAGE GRANTS` pueden hacerlo. Se define a nivel de esquema. |
| 6 | **C** | Si el objeto tiene grants hacia otros roles, `GRANT OWNERSHIP` exige indicar `COPY CURRENT GRANTS` o `REVOKE CURRENT GRANTS`. |
| 7 | **D** | La creación de objetos se autoriza **solo con el rol primario**. Los secundarios suman privilegios para operar sobre objetos existentes (leer, escribir). |
| 8 | **B** | Los roles de base de datos se otorgan a **roles de cuenta** (u otros roles de base de datos o shares), no se activan con `USE ROLE`. Se usan a través de un rol de cuenta. |
| 9 | **A** | `CURRENT_ROLE()` compara solo el nombre del rol activo. `IS_ROLE_IN_SESSION()` considera la jerarquía heredada y los roles secundarios. |
| 10 | **C** | Los usuarios `TYPE = SERVICE` no tienen contraseña ni MFA. Se autentican con key-pair, OAuth o tokens programáticos. |
| 11 | **D** | `DESC USER` muestra las huellas (`RSA_PUBLIC_KEY_FP`, `RSA_PUBLIC_KEY_2_FP`) de las dos ranuras de clave. |
| 12 | **B** | SAML2 solo autentica; no da de baja usuarios. **SCIM** sincroniza altas y bajas. Además conviene impedir el login con contraseña local mediante una authentication policy. |
| 13 | **A** | Si los tokens los emite Snowflake, se usa **Snowflake OAuth**. External OAuth es cuando los emite un IdP externo. |
| 14 | **C** | Dentro de una network policy, la lista de **bloqueo gana** sobre la de permitidos. |
| 15 | **D** | Una network rule sola no hace nada: tiene que estar referenciada en una network policy y esa política tiene que estar **asignada**. |
| 16 | **B** | Para AWS PrivateLink se usa `AWSVPCEID`. `AZURELINKID` es para Azure. `HOST_PORT` con `EGRESS` es para salida (external access). |
| 17 | **A** | El formato preferido es `orgname-account_name`. El account locator con región es el formato legacy. |
| 18 | **C** | Los logs van a la **event table**. Si `LOG_LEVEL` está en `OFF` o por encima de `INFO` (por ejemplo, `WARN`), los mensajes `info` no se registran. |
| 19 | **D** | Para 4 meses se necesita **ACCOUNT_USAGE** (365 días). La función de INFORMATION_SCHEMA solo cubre 7 días. ACCESS_HISTORY registra el acceso a datos, no los logins. |
| 20 | **A** | `ON_EVENT` registra spans solo cuando el código agrega eventos; `ALWAYS` registra todos los spans. `INFO` es un valor de `LOG_LEVEL`, no de `TRACE_LEVEL`. |

**Distribución de respuestas (selección única):** A ×5 · B ×4 · C ×4 · D ×5
# Módulo 2 — Banco de preguntas ultra-difíciles (Tanda 2: P21–P40)
## Snowflake SnowPro Core COF-C03 · Dominio 2: Gestión de cuentas y gobernanza (20%)
### Foco: 2.2 Gobernanza de datos

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 21** (2.2 Elegir el mecanismo) [Selección única]
Un hospital (cuenta Business Critical) tiene tres requisitos sobre la tabla `PACIENTES`:
1. Cada médico ve **solo los pacientes de su servicio**.
2. Todos ven la fila, pero el **DNI** solo se muestra completo al rol `ADMISION`; el resto ve `****1234`.
3. El equipo de investigación puede **cruzar** por `historia_clinica_id` con otras tablas, pero **nunca** debe poder ver esa columna en el resultado.

¿Qué combinación es la correcta?
A. 1 = masking policy, 2 = row access policy, 3 = aggregation policy
B. 1 = vista segura por servicio, 2 = tag, 3 = masking policy
C. 1 = row access policy, 2 = masking policy, 3 = projection policy
D. 1 = row access policy, 2 = projection policy, 3 = masking policy

---

**Pregunta 22** (2.2 Masking condicional) [Selección única]
La tabla `CLIENTES` tiene las columnas `email` y `acepta_marketing BOOLEAN`. El email debe mostrarse completo si el rol es `CRM_ADMIN` **o** si el cliente dio su consentimiento; en los demás casos se enmascara.
¿Qué implementación es correcta?
A.
```sql
CREATE MASKING POLICY mp_email AS (email STRING, consent BOOLEAN) RETURNS STRING ->
  CASE WHEN IS_ROLE_IN_SESSION('CRM_ADMIN') OR consent THEN email ELSE '***' END;
ALTER TABLE clientes MODIFY COLUMN email SET MASKING POLICY mp_email USING (email, acepta_marketing);
```
B. Una row access policy sobre `acepta_marketing`.
C. Dos masking policies sobre la columna `email`: una por el rol y otra por el consentimiento.
D. Una masking policy sobre `acepta_marketing` que devuelva el email.

---

**Pregunta 23** (2.2 Masking: una política por columna) [Selección única]
La columna `salario` ya tiene asignada la masking policy `mp_salario_v1`. Un ingeniero ejecuta `ALTER TABLE empleados MODIFY COLUMN salario SET MASKING POLICY mp_salario_v2;` y recibe un error.
¿Por qué, y cuál es la forma de reemplazarla?
A. Las masking policies no se pueden cambiar; hay que recrear la tabla.
B. Falta `USAGE` sobre `mp_salario_v2`; con ese privilegio la sentencia funciona.
C. Se pueden asignar varias políticas a una columna, pero en orden alfabético.
D. Una columna admite **una sola** masking policy: hay que hacer `UNSET MASKING POLICY` y después `SET` la nueva, o usar `SET MASKING POLICY mp_salario_v2 FORCE` para reemplazarla en un solo paso.

---

**Pregunta 24** (2.2 Tag-based masking: precedencia) [Selección única]
El tag `pii` tiene asignada la masking policy `mp_tag_string`. La columna `clientes.email` tiene el tag `pii = 'email'` **y además** tiene asignada directamente la masking policy `mp_email_especial`.
¿Qué política se aplica sobre `email`?
A. `mp_tag_string`, porque las políticas basadas en tags tienen prioridad.
B. `mp_email_especial`, porque la política asignada directamente a la columna tiene prioridad sobre la heredada del tag.
C. Las dos, en cadena.
D. Ninguna, porque el conflicto desactiva el masking.

---

**Pregunta 25** (2.2 Tag-based masking) [Seleccione 2 de 5]
Un equipo de gobierno quiere que **todas** las columnas con el tag `pii` (que hay de tipo STRING, NUMBER y DATE) queden enmascaradas automáticamente, incluidas las columnas nuevas.
¿Cuáles **dos** afirmaciones son correctas?
A. Se puede asignar al tag **una masking policy por tipo de dato** (por ejemplo, una para STRING, otra para NUMBER y otra para DATE).
B. Un tag admite una sola masking policy para todos los tipos de datos.
C. Las columnas nuevas solo quedan protegidas si se les asigna la política manualmente.
D. Cualquier columna nueva que reciba el tag `pii` queda protegida automáticamente por la política del tipo que corresponda.
E. El tag-based masking solo funciona en la edición Standard.

---

**Pregunta 26** (2.2 Herencia de tags) [Selección única]
Se asigna el tag `cost_center = 'FINANZAS'` al **esquema** `dw.finanzas`. El esquema tiene 40 tablas, ninguna con ese tag asignado directamente. La tabla `dw.finanzas.pagos` tiene asignado directamente `cost_center = 'TESORERIA'`.
¿Qué valor de `cost_center` tienen las tablas?
A. Todas valen `FINANZAS`, porque el tag del esquema reemplaza a los de las tablas.
B. Ninguna tiene el tag, porque los tags no se heredan.
C. Las 39 tablas sin tag propio heredan `FINANZAS`, y `pagos` mantiene `TESORERIA`, porque el valor más específico gana.
D. Todas valen `TESORERIA`, porque se toma el último valor asignado.

---

**Pregunta 27** (2.2 Clasificación) [Seleccione 2 de 5]
Cumplimiento ejecuta `CALL SYSTEM$CLASSIFY('dw.public.clientes', {'auto_tag': true});`.
¿Cuáles **dos** afirmaciones son correctas?
A. Desde ese momento, las columnas detectadas quedan enmascaradas automáticamente.
B. Las columnas detectadas reciben los tags de sistema `SNOWFLAKE.CORE.SEMANTIC_CATEGORY` y `SNOWFLAKE.CORE.PRIVACY_CATEGORY`.
C. La clasificación solo analiza los nombres de las columnas, no su contenido.
D. `PRIVACY_CATEGORY` solo admite los valores `PUBLIC` y `PRIVATE`.
E. Una columna con fecha de nacimiento suele clasificarse como `QUASI_IDENTIFIER`: combinada con otros datos permite identificar a una persona.

---

**Pregunta 28** (2.2 Row access policies) [Selección única]
La tabla `VENTAS` ya tiene la row access policy `rap_region`. Un ingeniero intenta agregar otra, `rap_canal`, para filtrar también por canal, y la sentencia falla.
¿Cuál es la solución correcta?
A. Una tabla admite **una sola** row access policy: hay que combinar ambas condiciones (región **y** canal) en una única política, por ejemplo consultando una tabla de mapeo.
B. Crear una vista segura sobre `VENTAS` con `rap_canal`, porque las vistas admiten varias políticas.
C. Usar `ADD ROW ACCESS POLICY rap_canal FORCE`.
D. Convertir `rap_canal` en una masking policy.

---

**Pregunta 29** (2.2 Row access + masking juntas) [Seleccione 2 de 5]
La tabla `EMPLEADOS` tiene una row access policy (cada gerente ve solo su área) y una masking policy sobre `salario` (solo `RRHH` ve el valor real). Una gerente de Ventas, sin el rol `RRHH`, ejecuta `SELECT * FROM empleados;`.
¿Cuáles **dos** afirmaciones son correctas?
A. Ve todas las filas, con el salario enmascarado.
B. Ve solo las filas de Ventas, con el salario real.
C. Primero se evalúa la row access policy (qué filas se devuelven) y después la masking policy (cómo se muestran los valores de esas filas).
D. Ve solo las filas de su área, con `salario` enmascarado.
E. La consulta falla, porque una tabla no puede tener los dos tipos de política.

---

**Pregunta 30** (2.2 Aggregation policy) [Selección única]
La tabla `TRANSACCIONES` tiene una aggregation policy con `MIN_GROUP_SIZE => 10`. Un analista ejecuta:
```sql
SELECT ciudad, COUNT(*) FROM transacciones GROUP BY ciudad;
```
Una de las ciudades tiene solo 4 transacciones.
¿Qué ocurre con esa ciudad?
A. La consulta falla por completo.
B. Se muestra con su conteo real (4).
C. Se muestra con el conteo redondeado a 10.
D. No aparece como grupo propio: sus filas se combinan en un grupo "resto" (con la clave en NULL), para que ningún grupo tenga menos de 10 filas.

---

**Pregunta 31** (2.2 Projection policy) [Selección única]
La columna `dni` de `CLIENTES` tiene una projection policy con `ALLOW => false` para el rol `MARKETING`.
¿Cuál de estas consultas, ejecutada con `MARKETING`, **funciona**?
A. `SELECT dni, nombre FROM clientes;`
B. `SELECT nombre FROM clientes WHERE dni IN (SELECT dni FROM lista_negra);`
C. `SELECT * FROM clientes;`
D. `SELECT UPPER(dni) FROM clientes;`

---

**Pregunta 32** (2.2 Trust Center) [Selección única]
Un CISO quiere evaluar la cuenta contra los **CIS Snowflake Benchmarks** y recibir hallazgos con su gravedad y recomendaciones de remediación, sin escribir consultas a mano.
¿Qué debe hacer?
A. Habilitar en **Trust Center** el paquete de escáneres de CIS Benchmarks.
B. Consultar `ACCOUNT_USAGE.ACCESS_HISTORY` y comparar con el benchmark.
C. Crear una network policy y una authentication policy.
D. Ejecutar `SYSTEM$CLASSIFY` en todas las bases de datos.

---

**Pregunta 33** (2.2 Cifrado) [Seleccione 2 de 5]
Un CISO revisa el cifrado de una cuenta **Enterprise**.
¿Cuáles **dos** afirmaciones son correctas?
A. Snowflake rota automáticamente las claves activas (aproximadamente cada 30 días); las claves retiradas solo se usan para descifrar.
B. Tri-Secret Secure está incluido en Enterprise.
C. Con `PERIODIC_DATA_REKEYING = TRUE`, Snowflake vuelve a cifrar los datos protegidos con claves de más de un año.
D. Los datos se guardan sin cifrar, salvo que se active un parámetro.
E. El cifrado en tránsito es opcional y se habilita por usuario.

---

**Pregunta 34** (2.2 Tri-Secret Secure) [Selección única]
Un banco con Tri-Secret Secure (Business Critical) sufre un incidente, y su equipo de seguridad **revoca** el acceso de Snowflake a la clave gestionada por el cliente en AWS KMS.
¿Qué ocurre?
A. Nada, porque Snowflake conserva su propia clave y sigue descifrando.
B. Solo se bloquean las cargas nuevas; las consultas siguen funcionando.
C. Los datos pasan automáticamente a Fail-safe.
D. Los datos de la cuenta quedan **inaccesibles** hasta que se restablezca el acceso a la clave, porque la clave maestra combinada necesita las dos partes.

---

**Pregunta 35** (2.2 Alertas) [Selección única]
Un ingeniero crea una alerta con `CREATE ALERT a_saldos WAREHOUSE = mon_wh SCHEDULE = '15 MINUTE' IF (EXISTS (...)) THEN CALL SYSTEM$SEND_EMAIL(...);`. Pasa un día, la condición se cumple varias veces y no llega ningún correo. `ALERT_HISTORY` no muestra ninguna ejecución.
¿Cuál es la causa más probable?
A. Las alertas solo se ejecutan con warehouses serverless.
B. `SYSTEM$SEND_EMAIL` solo funciona dentro de tasks.
C. Las alertas se crean **suspendidas**: falta `ALTER ALERT a_saldos RESUME;` (y que el propietario tenga el privilegio `EXECUTE ALERT`).
D. `SCHEDULE` no admite intervalos en minutos.

---

**Pregunta 36** (2.2 Notificaciones) [Selección única]
Una alerta ejecuta `SYSTEM$SEND_EMAIL('email_int', 'externo@proveedor.com', ...)` y falla. La notification integration `email_int` existe y está habilitada.
¿Cuál es la causa más probable?
A. `SYSTEM$SEND_EMAIL` solo envía a dominios de Snowflake.
B. El destinatario tiene que ser un correo **verificado** de un usuario de la cuenta y estar incluido en `ALLOWED_RECIPIENTS` de la integración.
C. Las notification integrations de tipo EMAIL requieren Business Critical.
D. Hay que usar una API integration en lugar de una notification integration.

---

**Pregunta 37** (2.2 Replicación y failover) [Selección única]
Una empresa con cuenta **Enterprise** configuró un **replication group** con sus bases de datos hacia otra región. Ante una caída, intenta promover la secundaria a primaria para seguir escribiendo, y no puede.
¿Qué explica la situación?
A. Las replication groups crean secundarios de **solo lectura**; para promover una secundaria a primaria se necesita un **failover group**, que requiere **Business Critical**.
B. Hay que ejecutar `ALTER REPLICATION GROUP ... PRIMARY;` como ORGADMIN.
C. Hay que esperar el siguiente refresco programado.
D. La replicación entre regiones requiere VPS.

---

**Pregunta 38** (2.2 Qué se replica) [Seleccione 3 de 5]
Un failover group incluye `OBJECT_TYPES = DATABASES, USERS, ROLES, WAREHOUSES`.
¿Qué **tres** elementos estarán disponibles en la cuenta secundaria después de un refresco?
A. Los usuarios y sus roles asignados.
B. Los datos de las bases de datos incluidas, al momento del refresco.
C. El historial de consultas de la cuenta primaria.
D. Las definiciones de los warehouses (tamaño, multi-cluster, etc.).
E. Las tablas temporales de las sesiones abiertas en la primaria.

---

**Pregunta 39** (2.2 Linaje) [Selección única]
Una analista consulta la vista `v_salarios`, que lee la columna `salario` de la tabla `rrhh.empleados`. Un auditor quiere saber **qué columnas de qué tablas base** se leyeron realmente con esa consulta, no solo la vista.
¿Dónde debe mirar?
A. `ACCOUNT_USAGE.QUERY_HISTORY`, columna `QUERY_TEXT`.
B. `ACCOUNT_USAGE.OBJECT_DEPENDENCIES`.
C. `ACCOUNT_USAGE.ACCESS_HISTORY`, columna `DIRECT_OBJECTS_ACCESSED`.
D. `ACCOUNT_USAGE.ACCESS_HISTORY`, columna `BASE_OBJECTS_ACCESSED`, que muestra las tablas y columnas base que se leyeron a través de la vista.

---

**Pregunta 40** (2.2 Políticas + sharing) [Selección única]
Un proveedor comparte la tabla `CLIENTES`, que tiene una masking policy sobre `email` basada en `IS_ROLE_IN_SESSION('PII_ADMIN')`. En la cuenta consumidora, un usuario con un rol que se llama `PII_ADMIN` consulta la tabla compartida.
¿Qué ve?
A. El email real, porque su rol se llama igual.
B. El email real, porque los shares ignoran las masking policies.
C. El email **enmascarado**: la política del proveedor se aplica en la cuenta consumidora y los roles del consumidor no se corresponden con los del proveedor. Para condicionar por consumidor, el proveedor debería usar, por ejemplo, `CURRENT_ACCOUNT()` o roles de base de datos compartidos.
D. Un error, porque las tablas con masking policies no se pueden compartir.

---
---

# 🔑 Clave de respuestas — Tanda 2 (Módulo 2)

| # | Resp. | Explicación |
|---|---|---|
| 21 | **C** | Filtrar filas → **row access**. Enmascarar el valor → **masking**. Usar la columna sin verla → **projection**. Es el patrón central del 2.2. |
| 22 | **A** | Masking **condicional**: la política recibe columnas adicionales con `USING (...)`. Se usa `IS_ROLE_IN_SESSION` por la jerarquía de roles. |
| 23 | **D** | Una sola masking policy por columna. Se reemplaza con `UNSET` + `SET`, o con `SET ... FORCE`. |
| 24 | **B** | Una política asignada **directamente** a la columna tiene prioridad sobre la del tag. |
| 25 | **A, D** | Un tag puede tener una política **por tipo de dato**, y las columnas nuevas que reciben el tag quedan protegidas automáticamente. Requiere Enterprise. |
| 26 | **C** | Los tags se **heredan** por la jerarquía de objetos, y el valor más específico (el de la tabla) gana. |
| 27 | **B, E** | La clasificación analiza el contenido y aplica los tags de sistema de categoría semántica y de privacidad. **No enmascara.** Las categorías de privacidad son IDENTIFIER, QUASI_IDENTIFIER y SENSITIVE. |
| 28 | **A** | Una tabla admite **una sola** row access policy: hay que unificar la lógica en una política. |
| 29 | **C, D** | Primero se filtran las filas con la row access policy y después se enmascaran los valores con la masking policy. |
| 30 | **D** | La aggregation policy combina los grupos más chicos que `MIN_GROUP_SIZE` en un grupo "resto" con la clave en NULL. |
| 31 | **B** | La projection policy impide **mostrar** la columna, aunque esté dentro de una función, pero permite usarla en `WHERE` y `JOIN`. |
| 32 | **A** | Trust Center ejecuta paquetes de escáneres (Security Essentials, CIS Benchmarks, Threat Intelligence) y muestra los hallazgos. |
| 33 | **A, C** | La rotación cada unos 30 días está en todas las ediciones; el rekeying periódico requiere Enterprise. Tri-Secret Secure requiere **Business Critical**. Todo se cifra siempre. |
| 34 | **D** | Con Tri-Secret Secure, sin la clave del cliente **no se puede descifrar**: los datos quedan inaccesibles. |
| 35 | **C** | Las alertas, igual que los tasks, se crean **suspendidas**. Además, el propietario necesita `EXECUTE ALERT`. |
| 36 | **B** | `SYSTEM$SEND_EMAIL` envía solo a correos **verificados** de usuarios de la cuenta, y la integración puede limitar los destinatarios con `ALLOWED_RECIPIENTS`. |
| 37 | **A** | Replication group → solo lectura (todas las ediciones). **Failover group** → se puede promover (Business Critical). |
| 38 | **A, B, D** | Se replican los objetos y los datos de los tipos incluidos. El historial de consultas y los objetos temporales de sesión no se replican. |
| 39 | **D** | `BASE_OBJECTS_ACCESSED` muestra las tablas y columnas base. `DIRECT_OBJECTS_ACCESSED` muestra lo que se nombró en la consulta (la vista). Requiere Enterprise. |
| 40 | **C** | Las políticas del proveedor **viajan con el share** y se evalúan en el contexto del consumidor, cuyos roles no son los del proveedor. Para condicionar se usa `CURRENT_ACCOUNT()` o roles de base de datos compartidos. |

**Distribución de respuestas (selección única):** A ×4 · B ×3 · C ×4 · D ×4
# Módulo 2 — Banco de preguntas ultra-difíciles (Tanda 3: P41–P60)
## Snowflake SnowPro Core COF-C03 · Dominio 2: Gestión de cuentas y gobernanza (20%)
### Foco: 2.3 Supervisión y gestión de costos

> Instrucciones: elegí la opción correcta. En las de selección múltiple se indica cuántas elegir.
> La clave de respuestas está al final del archivo.

---

**Pregunta 41** (2.3 Resource monitors: triggers) [Selección única]
```sql
CREATE RESOURCE MONITOR rm_bi WITH CREDIT_QUOTA = 500 FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS ON 80 PERCENT DO NOTIFY
           ON 100 PERCENT DO SUSPEND
           ON 110 PERCENT DO SUSPEND_IMMEDIATE;
ALTER WAREHOUSE bi_wh SET RESOURCE_MONITOR = rm_bi;
```
El día 20, `bi_wh` llega a 500 créditos mientras ejecuta una consulta larga que necesita 40 minutos más, y que consume en ese tiempo 60 créditos adicionales (por varias consultas concurrentes).
¿Qué ocurre?
A. Al llegar a 500 se cancelan todas las consultas en curso.
B. Al llegar a 500 el warehouse no acepta consultas nuevas, pero deja terminar las que están en curso. Si el consumo llega a 550 (110%), las que siguen ejecutándose se cancelan.
C. Al llegar a 500 solo se envía una notificación; la suspensión ocurre recién al 110%.
D. Los triggers de más de 100% no son válidos, así que la sentencia `CREATE` falla.

---

**Pregunta 42** (2.3 Monitores de cuenta y de warehouse) [Selección única]
La cuenta tiene un resource monitor a nivel de cuenta con una cuota de 2.000 créditos mensuales. Además, `etl_wh` tiene asignado su propio monitor, `rm_etl`, con cuota de 300 y `SUSPEND` al 100%. A mitad de mes, `etl_wh` llevaba 300 créditos y la cuenta en total, 900.
¿Qué ocurre con `etl_wh`?
A. Sigue funcionando, porque el monitor de cuenta todavía no llegó a su cuota.
B. Sigue funcionando, porque cuando hay monitor de cuenta se ignoran los monitores de warehouse.
C. Se suspende solo si el monitor de cuenta tiene un trigger de `SUSPEND` en 45%.
D. Se **suspende**, porque llegó al 100% de su propio monitor: los dos monitores se aplican, y el primero que alcanza su límite actúa.

---

**Pregunta 43** (2.3 Privilegios de resource monitors) [Selección única]
El líder de FinOps (rol `FINOPS`, sin ACCOUNTADMIN) tiene que **crear** resource monitors para los warehouses de su área.
¿Qué es correcto?
A. Solo **ACCOUNTADMIN** puede crear resource monitors. Después de crearlos, puede otorgar `MONITOR` (ver) o `MODIFY` (cambiar la cuota y los triggers) sobre cada monitor al rol `FINOPS`.
B. Basta con otorgar `CREATE RESOURCE MONITOR ON SCHEMA` al rol `FINOPS`.
C. SYSADMIN puede crearlos, porque es propietario de los warehouses.
D. Cualquier rol con `MODIFY` sobre un warehouse puede crear un monitor para él.

---

**Pregunta 44** (2.3 Alcance de los resource monitors) [Seleccione 2 de 5]
Un monitor a nivel de cuenta con `SUSPEND_IMMEDIATE` al 100% llegó a su cuota. La cuenta también usa Snowpipe, Automatic Clustering y tasks serverless.
¿Cuáles **dos** afirmaciones son correctas?
A. Snowpipe y Automatic Clustering también se detienen.
B. El monitor consumió créditos adicionales por cada acción que disparó.
C. Solo se suspenden los **warehouses administrados por el usuario**; los servicios serverless siguen consumiendo.
D. El monitor detiene también el almacenamiento facturado.
E. Para seguir y recibir alertas del gasto **total**, incluido el serverless, conviene usar **budgets**.

---

**Pregunta 45** (2.3 Después de una suspensión) [Selección única]
El día 25, `rm_bi` (cuota mensual de 500, `SUSPEND` al 100%) suspendió `bi_wh`. El CEO necesita un reporte urgente hoy. Un administrador ejecuta `ALTER WAREHOUSE bi_wh RESUME;` y el warehouse vuelve a suspenderse enseguida.
¿Qué opciones permiten volver a usar `bi_wh` antes de que empiece el próximo mes?
A. Esperar 24 horas, porque los monitores se reinician cada día.
B. Ejecutar `ALTER WAREHOUSE bi_wh RESUME FORCE;`.
C. **Subir la cuota** del monitor (`ALTER RESOURCE MONITOR rm_bi SET CREDIT_QUOTA = 700;`) o **quitar el monitor** del warehouse.
D. Cambiar el tamaño del warehouse, porque el monitor se reinicia con cada cambio de tamaño.

---

**Pregunta 46** (2.3 Budgets) [Seleccione 2 de 5]
FinOps activa el account budget con un límite de 5.000 créditos mensuales.
¿Cuáles **dos** afirmaciones son correctas?
A. El budget incluye el consumo **serverless** (Snowpipe, clustering, tasks serverless, etc.), además de los warehouses.
B. Al llegar al límite, el budget suspende todos los warehouses.
C. El budget solo controla un warehouse por vez.
D. El budget **notifica** cuando Snowflake **proyecta** que el gasto va a superar el límite, pero **no suspende** nada.
E. El budget se puede configurar con frecuencia diaria, semanal o anual.

---

**Pregunta 47** (2.3 Budgets personalizados) [Selección única]
El área de Marketing tiene warehouses, bases de datos y pipes etiquetados con `cost_center = 'MKT'`. FinOps quiere recibir alertas cuando el gasto **mensual de todos esos objetos** se proyecte por encima de 800 créditos, sin listar los objetos uno por uno.
¿Qué solución corresponde?
A. Un resource monitor asignado a cada warehouse de Marketing.
B. Un **custom budget** que incluya los objetos mediante el tag `cost_center = 'MKT'`, con un límite de 800 créditos.
C. Una alerta sobre `WAREHOUSE_METERING_HISTORY`.
D. El account budget con un filtro por rol.

---

**Pregunta 48** (2.3 Latencia de ACCOUNT_USAGE) [Selección única]
Un analista ejecutó una consulta problemática **hace 5 minutos** y no la encuentra en `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY`.
¿Qué explica la situación y dónde puede verla ya?
A. Las vistas de `ACCOUNT_USAGE` tienen latencia (para QUERY_HISTORY, hasta unos 45 minutos). Puede verla en tiempo real con `TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())` o en Query History de Snowsight.
B. La consulta falló, por eso no aparece.
C. `ACCOUNT_USAGE` solo registra las consultas de ACCOUNTADMIN.
D. Hay que ejecutar `ALTER ACCOUNT REFRESH ACCOUNT_USAGE;`.

---

**Pregunta 49** (2.3 Objetos eliminados) [Selección única]
Un auditor necesita la lista de **todas las tablas eliminadas en los últimos 6 meses** de cualquier base de datos de la cuenta, con la fecha de eliminación.
¿Qué fuente corresponde?
A. `<db>.INFORMATION_SCHEMA.TABLES` de cada base de datos.
B. `SHOW TABLES` en cada esquema.
C. `ACCOUNT_USAGE.QUERY_HISTORY`, filtrando por `DROP`.
D. `SNOWFLAKE.ACCOUNT_USAGE.TABLES`, filtrando por la columna `DELETED IS NOT NULL`, porque las vistas de ACCOUNT_USAGE incluyen los objetos eliminados y tienen 365 días de retención.

---

**Pregunta 50** (2.3 Organización) [Selección única]
El CFO quiere un único reporte con el **consumo de créditos de las 15 cuentas** de la organización, distribuidas en varias regiones y nubes.
¿Qué fuente es la más directa?
A. `ACCOUNT_USAGE.METERING_HISTORY` en cada cuenta, uniendo los resultados a mano.
B. `READER_ACCOUNT_USAGE`.
C. `SNOWFLAKE.ORGANIZATION_USAGE` (por ejemplo, `USAGE_IN_CURRENCY_DAILY` o `METERING_DAILY_HISTORY`), con un rol que tenga acceso a nivel de organización.
D. `INFORMATION_SCHEMA.WAREHOUSE_METERING_HISTORY()`.

---

**Pregunta 51** (2.3 Acceso a ACCOUNT_USAGE con mínimo privilegio) [Selección única]
El rol `FINOPS` tiene que consultar las vistas de **consumo y facturación** de `ACCOUNT_USAGE`, pero **no** las de seguridad (logins, grants) ni las de gobierno.
¿Qué grant cumple con el mínimo privilegio?
A. `GRANT IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE TO ROLE finops;`
B. `GRANT DATABASE ROLE SNOWFLAKE.USAGE_VIEWER TO ROLE finops;`
C. `GRANT ROLE ACCOUNTADMIN TO ROLE finops;`
D. `GRANT SELECT ON ALL VIEWS IN SCHEMA SNOWFLAKE.ACCOUNT_USAGE TO ROLE finops;`

---

**Pregunta 52** (2.3 Cálculo de créditos) [Selección única]
En un día, una cuenta consume:
- `etl_wh` (MEDIUM, 4 créditos/hora) activo 3 horas
- Automatic Clustering: 5 créditos
- Cloud Services: 2 créditos

¿Cuántos créditos de **cómputo** se facturan ese día?
A. 19
B. 17
C. 12
D. 17,8

---

**Pregunta 53** (2.3 Atribución por consulta) [Selección única]
FinOps suma `CREDITS_ATTRIBUTED_COMPUTE` de `QUERY_ATTRIBUTION_HISTORY` para `bi_wh` en octubre y obtiene 820 créditos. `WAREHOUSE_METERING_HISTORY` muestra 1.050 créditos para el mismo warehouse y el mismo periodo.
¿Qué explica la diferencia?
A. `QUERY_ATTRIBUTION_HISTORY` **no incluye el tiempo inactivo** del warehouse (por ejemplo, el tiempo antes de que actúe `AUTO_SUSPEND`), y `WAREHOUSE_METERING_HISTORY` sí.
B. `QUERY_ATTRIBUTION_HISTORY` solo incluye las consultas de ACCOUNTADMIN.
C. La diferencia corresponde al almacenamiento.
D. Es un error: las dos vistas siempre coinciden.

---

**Pregunta 54** (2.3 Chargeback en un warehouse compartido) [Selección única]
Cinco equipos comparten `shared_wh`, y FinOps tiene que repartir el costo de cómputo **por equipo** según lo que realmente consumió cada uno, no en partes iguales.
¿Qué estrategia es la más precisa?
A. Asignar un tag de centro de costo a `shared_wh` y dividir el total por 5.
B. Crear un resource monitor por equipo sobre el mismo warehouse.
C. Que cada equipo use un `QUERY_TAG` propio (por sesión o por usuario) y agrupar `QUERY_ATTRIBUTION_HISTORY` por ese tag (o por usuario).
D. Usar `WAREHOUSE_METERING_HISTORY` agrupando por `USER_NAME`.

---

**Pregunta 55** (2.3 Tags de centro de costo) [Selección única]
Cada warehouse tiene el tag `gov.tags.cost_center` con el departamento al que pertenece. FinOps quiere el total de créditos mensuales **por departamento**.
¿Qué consulta lo resuelve?
A. `SELECT cost_center, SUM(credits_used) FROM ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY GROUP BY cost_center;`, porque la vista ya incluye la columna del tag.
B. Unir `ACCOUNT_USAGE.TAG_REFERENCES` (con `DOMAIN = 'WAREHOUSE'` y el nombre del tag) con `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` por el nombre del warehouse, y agrupar por `TAG_VALUE`.
C. `SELECT SYSTEM$GET_TAG(...) FROM ACCOUNT_USAGE.LOGIN_HISTORY;`
D. `SHOW TAGS` y sumar a mano.

---

**Pregunta 56** (2.3 Almacenamiento "oculto") [Seleccione 2 de 5]
Un pipeline ejecuta todos los días `CREATE OR REPLACE TABLE stg_ventas AS SELECT ...` (2 TB, tabla permanente, retención de 7 días en Enterprise). FinOps ve en `TABLE_STORAGE_METRICS` que `stg_ventas` acumula decenas de TB en `TIME_TRAVEL_BYTES` y `FAILSAFE_BYTES`, aunque la tabla activa ocupa 2 TB.
¿Cuáles **dos** afirmaciones son correctas?
A. Es un error de la vista: `CREATE OR REPLACE` no genera historial.
B. Cada `CREATE OR REPLACE` elimina la versión anterior, que queda en Time Travel (7 días) y luego en Fail-safe (7 días): hay unas 14 copias de 2 TB facturándose.
C. Bajar la retención de Time Travel a 0 elimina también el Fail-safe de la tabla permanente.
D. Usar una tabla temporal resuelve el problema, porque persiste entre ejecuciones del pipeline.
E. Convertir la tabla de staging en **transitoria** (y bajar su retención a 0 o 1 día) elimina el costo de Fail-safe y reduce el de Time Travel.

---

**Pregunta 57** (2.3 Almacenamiento retenido por clones) [Selección única]
Se clona `prod.ventas` (10 TB) en `dev.ventas`. Una semana después se elimina `prod.ventas`, y pasa el periodo de Time Travel y de Fail-safe. FinOps sigue viendo unos 10 TB facturados.
¿Por qué?
A. El `DROP` no se completó.
B. Los clones duplican el almacenamiento en el momento de crearse.
C. Fail-safe se extiende automáticamente cuando hay clones.
D. Las micro-particiones que comparte el clon siguen existiendo mientras el clon las use. Se ven como `RETAINED_FOR_CLONE_BYTES` de la tabla original en `TABLE_STORAGE_METRICS`.

---

**Pregunta 58** (2.3 Costos de transferencia de datos) [Seleccione 2 de 5]
¿Cuáles **dos** afirmaciones sobre los costos de **transferencia de datos** son correctas?
A. Descargar datos (`COPY INTO @stage_externo`) hacia un bucket de **otra región o de otra nube** puede generar un cargo por transferencia.
B. La carga de datos (*ingress*) desde cualquier región se cobra por TB transferido.
C. La replicación hacia una cuenta de otra región genera costos de transferencia, además del cómputo y el almacenamiento.
D. Compartir datos con un share directo en la misma región genera cargos por transferencia.
E. La transferencia de datos se incluye en el ajuste del 10% de Cloud Services.

---

**Pregunta 59** (2.3 Diagnóstico con ACCOUNT_USAGE) [Selección única]
FinOps quiere decidir con datos si `bi_wh` necesita **multi-cluster** o un **tamaño mayor**. En `WAREHOUSE_LOAD_HISTORY` observa, en el horario pico, `AVG_RUNNING` estable y `AVG_QUEUED_LOAD` alto. En `QUERY_HISTORY`, cada consulta individual es rápida y no vuelca a disco.
¿Qué indica?
A. Falta capacidad para la **concurrencia**: conviene multi-cluster (auto-scale), no un warehouse más grande.
B. Las consultas son complejas: conviene escalar verticalmente.
C. Hay bloqueos de transacciones: conviene QAS.
D. El warehouse está sobredimensionado: conviene achicarlo.

---

**Pregunta 60** (2.3 Ajuste de Cloud Services) [Selección única]
FinOps quiere verificar **cuánto descontó Snowflake cada día** por la regla del 10% de Cloud Services, para conciliar la factura.
¿Qué vista y qué columna usa?
A. `WAREHOUSE_METERING_HISTORY.CREDITS_USED_CLOUD_SERVICES`
B. `QUERY_HISTORY.CREDITS_USED_CLOUD_SERVICES`
C. `ACCOUNT_USAGE.METERING_DAILY_HISTORY`, columna `CREDITS_ADJUSTMENT_CLOUD_SERVICES` (junto con `CREDITS_BILLED`).
D. `ACCOUNT_USAGE.STORAGE_USAGE`

---
---

# 🔑 Clave de respuestas — Tanda 3 (Módulo 2)

| # | Resp. | Explicación |
|---|---|---|
| 41 | **B** | `SUSPEND` deja terminar las consultas en curso y no admite nuevas. `SUSPEND_IMMEDIATE` cancela las que siguen en ejecución. Los triggers de más de 100% son válidos y sirven como red de seguridad. |
| 42 | **D** | El monitor de cuenta y el de warehouse **se aplican los dos**: actúa el primero que llega a su límite. |
| 43 | **A** | Crear resource monitors es exclusivo de **ACCOUNTADMIN**. Después se puede delegar `MONITOR` o `MODIFY`. |
| 44 | **C, E** | Los resource monitors solo controlan los **warehouses del usuario**. El gasto serverless se sigue con **budgets**. Los monitores no consumen créditos. |
| 45 | **C** | Mientras se mantenga la cuota agotada, el warehouse vuelve a suspenderse. Hay que subir la cuota o quitar el monitor; si no, se reanuda al empezar el próximo periodo. |
| 46 | **A, D** | Los budgets incluyen el serverless, **solo notifican** (no suspenden) y su límite es **mensual**. |
| 47 | **B** | Los **custom budgets** pueden agrupar objetos por **tag**, así se sigue el gasto de un departamento sin listar los objetos. |
| 48 | **A** | ACCOUNT_USAGE tiene **latencia**. Para ver la actividad reciente se usa la función de INFORMATION_SCHEMA o Snowsight. |
| 49 | **D** | Solo `ACCOUNT_USAGE` incluye los objetos eliminados (columna `DELETED`) y conserva 365 días. INFORMATION_SCHEMA y `SHOW` muestran solo los objetos actuales. |
| 50 | **C** | `ORGANIZATION_USAGE` consolida todas las cuentas de la organización. |
| 51 | **B** | El rol de base de datos `USAGE_VIEWER` da acceso solo a las vistas de uso y costo. `IMPORTED PRIVILEGES` da acceso a **todo** ACCOUNT_USAGE. |
| 52 | **D** | Warehouses: 4 × 3 = 12. Clustering: 5. Cloud Services: 2 − (10% × 12 = 1,2) = 0,8. Total: 12 + 5 + 0,8 = **17,8**. El 10% se calcula sobre el cómputo de **warehouses**. |
| 53 | **A** | La atribución por consulta **excluye el tiempo inactivo**; la medición del warehouse lo incluye. |
| 54 | **C** | `QUERY_TAG` (o el usuario) + `QUERY_ATTRIBUTION_HISTORY` permite repartir por uso real. `WAREHOUSE_METERING_HISTORY` no tiene el detalle por usuario. |
| 55 | **B** | Los tags no aparecen como columnas en las vistas de consumo: hay que **unir** `TAG_REFERENCES` con la vista de medición. |
| 56 | **B, E** | Cada `CREATE OR REPLACE` deja la versión anterior en Time Travel y luego en Fail-safe. Las tablas **transitorias** no tienen Fail-safe. Una permanente con retención 0 **igual tiene** 7 días de Fail-safe. Las tablas temporales no persisten entre sesiones. |
| 57 | **D** | Las particiones compartidas con el clon se siguen facturando (`RETAINED_FOR_CLONE_BYTES`). |
| 58 | **A, C** | La **salida** de datos hacia otra región o nube y la replicación entre regiones generan costos de transferencia. La entrada no se cobra, y un share directo en la misma región no mueve datos. |
| 59 | **A** | Mucha cola con ejecución estable y consultas rápidas indica falta de **concurrencia** → multi-cluster. |
| 60 | **C** | `METERING_DAILY_HISTORY` muestra el ajuste diario (`CREDITS_ADJUSTMENT_CLOUD_SERVICES`) y lo facturado (`CREDITS_BILLED`). |

**Distribución de respuestas (selección única):** A ×4 · B ×4 · C ×4 · D ×4