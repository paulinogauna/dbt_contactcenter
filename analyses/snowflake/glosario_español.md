# Glosario bilingüe SnowPro Core (COF-C03)

> Terminología basada en la documentación de Snowflake en español.
> La sintaxis SQL y los nombres de producto normalmente se mantienen en inglés.

---

## Dominio 1 – Funciones y arquitectura de Snowflake AI Data Cloud (31%)

### 1.1 Arquitectura y ediciones
| Inglés | Español |
|---|---|
| Cloud Services layer | Capa de servicios en la nube |
| Compute layer / Query processing | Capa de cómputo / Procesamiento de consultas |
| Storage layer | Capa de almacenamiento |
| Shared-disk / Shared-nothing | Disco compartido / Nada compartido |
| Multi-cluster shared data | Datos compartidos multiclúster |
| Edition (Standard, Enterprise, Business Critical, VPS) | Edición (Standard, Enterprise, Business Critical, VPS) |
| Region / Cloud provider | Región / Proveedor de nube |
| Query optimizer | Optimizador de consultas |
| Metadata | Metadatos |

### 1.2 Interfaces y herramientas
| Inglés | Español |
|---|---|
| Snowsight | Snowsight |
| Worksheet | Hoja de trabajo |
| Snowflake CLI / SnowSQL | Snowflake CLI / SnowSQL |
| Dashboard | Panel |
| IDE integration (VS Code) | Integración con IDE |

### 1.3 Jerarquía de objetos
| Inglés | Español |
|---|---|
| Organization | Organización |
| Account | Cuenta |
| Database / Schema | Base de datos / Esquema |
| Table / View | Tabla / Vista |
| Stage | Etapa (stage) |
| File format | Formato de archivo |
| Sequence | Secuencia |
| User-defined function (UDF) | Función definida por el usuario (UDF) |
| Stored procedure | Procedimiento almacenado |
| Session variable | Variable de sesión |
| Context function | Función de contexto |
| Fully qualified name | Nombre completamente calificado |

### 1.4 Almacenes virtuales
| Inglés | Español |
|---|---|
| Virtual warehouse | Almacén virtual |
| Warehouse size (X-Small…6X-Large) | Tamaño del almacén |
| Standard / Snowpark-optimized warehouse | Almacén estándar / optimizado para Snowpark |
| Multi-cluster warehouse | Almacén multiclúster |
| Scaling policy (Standard / Economy) | Política de escalado (Estándar / Económica) |
| Scale up / Scale out | Escalado vertical / Escalado horizontal |
| Auto-suspend / Auto-resume | Suspensión automática / Reanudación automática |
| Maximized / Auto-scale mode | Modo maximizado / Modo de escalado automático |
| Queuing | Puesta en cola |
| Concurrency | Concurrencia |
| Credit | Crédito |

### 1.5 Almacenamiento
| Inglés | Español |
|---|---|
| Micro-partition | Micropartición |
| Pruning | Poda (pruning) |
| Clustering / Clustering key | Agrupación en clústeres / Clave de agrupación |
| Clustering depth | Profundidad de agrupación |
| Automatic Clustering | Agrupación automática |
| Permanent / Transient / Temporary table | Tabla permanente / transitoria / temporal |
| External table | Tabla externa |
| Iceberg table | Tabla Iceberg |
| Hybrid table | Tabla híbrida |
| Dynamic table | Tabla dinámica |
| Standard / Secure / Materialized view | Vista estándar / segura / materializada |
| Columnar storage | Almacenamiento columnar |

### 1.6 IA/ML y desarrollo de aplicaciones
| Inglés | Español |
|---|---|
| Snowflake Notebooks | Notebooks de Snowflake |
| Streamlit in Snowflake | Streamlit en Snowflake |
| Snowpark (DataFrame) | Snowpark (DataFrame) |
| Cortex AI / LLM functions | Cortex AI / Funciones LLM |
| Cortex Search / Cortex Analyst | Cortex Search / Cortex Analyst |
| Snowflake ML / Model Registry | Snowflake ML / Registro de modelos |
| Feature Store | Almacén de características |

---

## Dominio 2 – Administración de cuentas y gobernanza de datos (20%)

### 2.1 Seguridad
| Inglés | Español |
|---|---|
| Role-based access control (RBAC) | Control de acceso basado en roles |
| Discretionary access control (DAC) | Control de acceso discrecional |
| Privilege / Grant | Privilegio / Concesión |
| Ownership | Propiedad |
| Role hierarchy | Jerarquía de roles |
| System-defined roles (ACCOUNTADMIN, SECURITYADMIN, SYSADMIN, USERADMIN, PUBLIC) | Roles definidos por el sistema |
| Custom role | Rol personalizado |
| Database role | Rol de base de datos |
| Secondary roles | Roles secundarios |
| Future grants | Concesiones futuras |
| Managed access schema | Esquema de acceso administrado |
| Network policy / Network rule | Política de red / Regla de red |
| Multi-factor authentication (MFA) | Autenticación multifactor |
| Key-pair authentication | Autenticación por par de claves |
| Single sign-on (SSO) / SAML | Inicio de sesión único |
| OAuth | OAuth |
| Service user | Usuario de servicio |
| Private connectivity (PrivateLink) | Conectividad privada |

### 2.2 Gobernanza
| Inglés | Español |
|---|---|
| Dynamic data masking | Enmascaramiento dinámico de datos |
| Masking policy | Política de enmascaramiento |
| Row access policy | Política de acceso a filas |
| Projection policy | Política de proyección |
| Aggregation policy | Política de agregación |
| Object tagging / Tag | Etiquetado de objetos / Etiqueta |
| Tag-based masking | Enmascaramiento basado en etiquetas |
| Data classification | Clasificación de datos |
| Differential privacy | Privacidad diferencial |
| Trust Center | Trust Center (Centro de confianza) |
| Encryption / Key rotation / Rekeying | Cifrado / Rotación de claves / Recifrado |
| Tri-Secret Secure | Tri-Secret Secure |
| Access history / Data lineage | Historial de acceso / Linaje de datos |

### 2.3 Monitoreo y costos
| Inglés | Español |
|---|---|
| Resource monitor | Monitor de recursos |
| Credit quota | Cuota de créditos |
| Notify / Suspend / Suspend immediately | Notificar / Suspender / Suspender inmediatamente |
| Budget | Presupuesto |
| ACCOUNT_USAGE schema | Esquema ACCOUNT_USAGE |
| INFORMATION_SCHEMA | INFORMATION_SCHEMA |
| Latency / Data retention | Latencia / Retención de datos |
| Serverless features | Funciones sin servidor |
| Cost management | Administración de costos |

---

## Dominio 3 – Carga, descarga y conectividad de datos (18%)

### 3.1 Carga y descarga
| Inglés | Español |
|---|---|
| Bulk loading | Carga masiva |
| Internal stage (User, Table, Named) | Etapa interna (de usuario, de tabla, con nombre) |
| External stage | Etapa externa |
| Directory table | Tabla de directorio |
| PUT / GET | PUT / GET |
| COPY INTO | COPY INTO |
| Load metadata | Metadatos de carga |
| Validation mode | Modo de validación |
| Error handling (ON_ERROR) | Manejo de errores |
| Unloading | Descarga |
| Compression | Compresión |
| Transformation during load | Transformación durante la carga |

### 3.2 Ingesta automatizada
| Inglés | Español |
|---|---|
| Snowpipe / Pipe | Snowpipe / Canalización (pipe) |
| Auto-ingest | Ingesta automática |
| Event notification | Notificación de eventos |
| Snowpipe Streaming | Snowpipe Streaming |
| Stream | Flujo (stream) |
| Change data capture (CDC) | Captura de datos modificados |
| Standard / Append-only / Insert-only stream | Flujo estándar / solo anexar / solo inserción |
| Offset | Desplazamiento (offset) |
| Stale stream | Flujo obsoleto |
| Task / Task graph (DAG) | Tarea / Gráfico de tareas |
| Root task / Child task | Tarea raíz / Tarea secundaria |
| Serverless task | Tarea sin servidor |
| Target lag | Retraso objetivo |
| Incremental / Full refresh | Actualización incremental / completa |

### 3.3 Conectores e integraciones
| Inglés | Español |
|---|---|
| Driver (JDBC, ODBC, Python, Go, Node.js) | Controlador |
| Connector (Kafka, Spark, Python) | Conector |
| Storage integration | Integración de almacenamiento |
| API integration | Integración de API |
| Git integration / Git repository | Integración con Git / Repositorio Git |
| External function | Función externa |
| External access integration | Integración de acceso externo |
| Secret | Secreto |
| Openflow | Openflow |

---

## Dominio 4 – Rendimiento, consultas y transformación (21%)

### 4.1 Evaluación de rendimiento
| Inglés | Español |
|---|---|
| Query Profile | Perfil de consulta |
| Query Insights | Información de consultas |
| Query History | Historial de consultas |
| Operator | Operador |
| Spilling (local / remote) | Desbordamiento a disco (local / remoto) |
| Exploding join | Join explosivo |
| Partitions scanned / total | Particiones escaneadas / totales |
| Workload management | Administración de cargas de trabajo |
| Statement timeout | Tiempo de espera de instrucción |

### 4.2 Optimización
| Inglés | Español |
|---|---|
| Query Acceleration Service (QAS) | Servicio de aceleración de consultas |
| Scale factor | Factor de escala |
| Search Optimization Service | Servicio de optimización de búsqueda |
| Point lookup | Búsqueda puntual |
| Materialized view | Vista materializada |
| Reclustering | Reagrupación |

### 4.3 Caché
| Inglés | Español |
|---|---|
| Query result cache | Caché de resultados de consultas |
| Metadata cache | Caché de metadatos |
| Warehouse cache / Local disk cache | Caché del almacén / de disco local |
| Persisted query results | Resultados de consultas persistentes |

### 4.4 Transformación
| Inglés | Español |
|---|---|
| Structured / Semi-structured / Unstructured data | Datos estructurados / semiestructurados / no estructurados |
| VARIANT / OBJECT / ARRAY | VARIANT / OBJECT / ARRAY |
| FLATTEN / LATERAL | FLATTEN / LATERAL |
| Dot / Bracket notation | Notación de punto / de corchetes |
| Casting | Conversión de tipos |
| Aggregate function | Función de agregación |
| Window function | Función de ventana |
| Scalar / Table function (UDTF) | Función escalar / Función de tabla |
| Scoped URL / Pre-signed URL / File URL | URL con ámbito / prefirmada / de archivo |
| Sampling | Muestreo |
| Estimation functions (HLL) | Funciones de estimación |

---

## Dominio 5 – Colaboración de datos (10%)

### 5.1 Protección de datos
| Inglés | Español |
|---|---|
| Time Travel | Time Travel |
| Fail-safe | Fail-safe |
| Data retention period | Período de retención de datos |
| UNDROP | UNDROP |
| Zero-copy cloning | Clonación de copia cero |
| Replication / Failover / Failback | Replicación / Conmutación por error / Recuperación |
| Replication group / Failover group | Grupo de replicación / Grupo de conmutación por error |
| Client redirect | Redirección de clientes |
| Business continuity / Disaster recovery | Continuidad del negocio / Recuperación ante desastres |

### 5.2 Uso compartido de datos
| Inglés | Español |
|---|---|
| Secure Data Sharing | Uso compartido seguro de datos |
| Share | Recurso compartido |
| Provider / Consumer | Proveedor / Consumidor |
| Reader account | Cuenta de lector |
| Direct share | Recurso compartido directo |
| Data exchange | Intercambio de datos |
| Data clean room | Sala limpia de datos |
| Cross-region / Cross-cloud sharing | Uso compartido entre regiones / nubes |

### 5.3 Marketplace y listados
| Inglés | Español |
|---|---|
| Snowflake Marketplace | Snowflake Marketplace |
| Listing (Private / Public) | Listado (privado / público) |
| Free / Paid / Personalized listing | Listado gratuito / de pago / personalizado |
| Cross-Cloud Auto-Fulfillment | Cumplimiento automático entre nubes |
| Native App Framework | Native App Framework |
| Application package | Paquete de aplicación |

---

**Consejo:** si una traducción te resulta rara (por ejemplo, "recurso compartido" por *share*), piensa en el término en inglés y en su sintaxis SQL (`CREATE SHARE`, `ALTER FAILOVER GROUP`) para reconocer el concepto.