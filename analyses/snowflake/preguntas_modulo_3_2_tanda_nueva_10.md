# Módulo 3.2 — Tanda nueva de 10 preguntas

## Snowflake SnowPro Core COF-C03

> Elegí una opción en las preguntas de selección única. En las preguntas de selección múltiple se indica cuántas opciones elegir.

---

**Pregunta 1** (Ingesta automatizada) [Selección única]

Una empresa recibe archivos CSV en una etapa externa y necesita procesarlos en cuanto llegan, sin asignar ni administrar un Almacén virtual. Durante el diseño descubre que la cola de notificaciones ya recibió eventos, pero la canalización permanece detenida.

¿Cuál es la causa más probable y la acción correcta?

A. Se olvidó definir `SCHEDULE` en la canalización; hay que agregar `SCHEDULE = '1 MINUTE'`.

B. La canalización está pausada por `PIPE_EXECUTION_PAUSED = TRUE`; hay que reanudarla con `ALTER PIPE ... SET PIPE_EXECUTION_PAUSED = FALSE`.

C. Hay que convertir la canalización a una Tabla dinámica.

D. Los eventos solo funcionan si la canalización usa `WAREHOUSE = ETL_WH`.

---

**Pregunta 2** (Flujos) [Selección única]

En una tabla `VENTAS`, un proceso lee un Flujo y ejecuta una inserción masiva en `VENTAS_AUDITORIA`. La sentencia termina correctamente, pero en el siguiente ciclo el proceso vuelve a procesar las mismas filas.

¿Cuál es la explicación más probable?

A. El Flujo siempre conserva sus cambios hasta que se elimina manualmente.

B. La inserción consumió las filas, pero se hizo fuera de una transacción explícita con el productor.

C. El Desplazamiento del Flujo avanza solo cuando las operaciones que consumen sus filas se confirman en la misma transacción.

D. Hace falta recrear el Flujo como `APPEND_ONLY`.

---

**Pregunta 3** (Captura de datos modificados) [Seleccione 2 de 5]

Una vista sobre una tabla se usa como fuente de un Flujo. Algunas filas existentes necesitan representar cambios de actualización, mientras que otras se actualizarán o eliminarán con frecuencia.

¿Cuáles dos configuraciones o acciones son necesarias o correctas?

A. Activar seguimiento de cambios en las tablas base de la vista.

B. Crear el Flujo sobre una etapa; los Flujos no admiten vistas.

C. Confirmar que la vista y las tablas base sean compatibles con la definición del Flujo.

D. Convertir obligatoriamente la vista en una Tabla dinámica.

E. Usar `APPEND_ONLY = TRUE`, aunque se esperen actualizaciones y eliminaciones.

---

**Pregunta 4** (Tareas) [Selección única]

Una Tarea nueva tiene un horario configurado, pero la operación que inspecciona el grafo muestra que no tiene ejecuciones. El propietario ha revisado que el SQL sea correcto y que existan los privilegios sobre los objetos.

¿Qué condición falta verificar primero?

A. Que la Tarea haya sido reanudada con `ALTER TASK ... RESUME`.

B. Que la Tarea tenga `ALLOW_OVERLAPPING_EXECUTION = TRUE`.

C. Que la Tarea esté convertida en Tarea sin servidor.

D. Que se haya ejecutado `CREATE OR REPLACE PIPE`.

---

**Pregunta 5** (Gráfico de tareas) [Selecciona 2 de 5]

Una Tarea raíz ejecuta una carga y dos tareas secundarias consumen distintos resultados. Una tercera Tarea debe ejecutarse solo después de que terminen correctamente las dos tareas secundarias.

¿Qué dos afirmaciones son correctas?

A. Cada Tarea secundaria debe depender de la Tarea raíz mediante `AFTER`.

B. La tercera Tarea debe definir `AFTER` con ambas tareas secundarias.

C. La tercera Tarea se ejecutará si termina correctamente cualquiera de las tareas secundarias.

D. Todas las tareas deben tener su propio horario independiente.

E. Una Tarea que usa `AFTER` puede depender de más de una Tarea predecesora.

---

**Pregunta 6** (Tareas y costos) [Selección única]

Una Tarea usa un Almacén virtual, tiene una condición basada en `SYSTEM$STREAM_HAS_DATA(...)` y está programada cada cinco minutos. No se producen cambios durante dos horas.

¿Cuándo se esperan créditos de cómputo del Almacén?

A. Cada vez que se evalúa el horario, aunque no haya cambios.

B. Cuando la condición encuentra datos pendientes y se ejecuta el SQL de la Tarea.

C. Solamente al crear la Tarea.

D. Siempre que se evalúe `SYSTEM$STREAM_HAS_DATA`, incluso si el flujo está vacío.

---

**Pregunta 7** (Snowpipe Streaming) [Selección única]

Una aplicación genera eventos de pagos uno por uno y requiere que estén disponibles en Snowflake en segundos. Los eventos no se agrupan en archivos y la aplicación utiliza el SDK compatible.

¿Qué método es el más apropiado?

A. Snowpipe, porque todas las cargas automáticas usan un canalización.

B. Snowpipe Streaming, porque ingiere registros o filas directamente con baja latencia.

C. Carga masiva con `COPY INTO`, porque ofrece mejor latencia por evento.

D. Una etapa externa con `SCHEDULE = '1 MINUTE'`.

---

**Pregunta 8** (Tabla dinámica) [Selección única]

Una Tabla dinámica agrupa pedidos por cliente. Su configuración usa `TARGET_LAG = '30 minutes'`. Un analista observa que los datos no están siempre disponibles exactamente a los 30 minutos desde cada creación o actualización.

¿Cuál es la interpretación correcta?

A. El `TARGET_LAG` garantiza que cada fila se actualice exactamente cada 30 minutos.

B. El `TARGET_LAG` representa el objetivo máximo de frescura, no un horario exacto ni una garantía de ejecución.

C. La Tabla dinámica necesita cambiar a `REFRESH_MODE = FULL` para respetar el retraso.

D. El `TARGET_LAG` solo tiene efecto si la Tabla dinámica usa `CHANGE_TRACKING`.

---

**Pregunta 9** (Modos de actualización de tablas dinámicas) [Seleccione 2 de 5]

Se diseña una Tabla dinámica que depende de varias tablas intermedias. La consulta admite actualizaciones incrementales, pero una sección de la lógica no es compatible con procesamiento incremental.

¿Qué opciones pueden ser correctas durante el diseño o la operación?

A. Usar `REFRESH_MODE = INCREMENTAL` si toda la consulta cumple las restricciones aplicables.

B. Usar `REFRESH_MODE = FULL` si el modo incremental no puede utilizarse o no está soportado.

C. Configurar `TARGET_LAG = DOWNSTREAM` para delegar la meta de frescura a una tabla dependiente.

D. Desactivar `TARGET_LAG`; las Tablas dinámicas no permiten ninguna meta de frescura.

E. Implementar obligatoriamente una Tarea nueva para cada refresco, aunque sea una Tabla dinámica.

---

**Pregunta 10** (Flujo obsoleto) [Selección única]

Un proceso suspende el consumo de un Flujo durante varios días. Cuando vuelve a leerlo, Snowflake indica que el Flujo está obsoleto.

¿Qué implica esto y qué solución suele corresponder?

A. El Flujo contiene demasiadas filas; hay que reducirlo con `DELETE`.

B. El Desplazamiento del Flujo ya no está dentro del período de retención disponible de la fuente; hay que recrear el Flujo y ejecutar nuevamente la sincronización necesaria.

C. El Flujo necesita cambiarse a `APPEND_ONLY`.

D. El Flujo quedó obsoleto porque el Almacén virtual estuvo suspendido; hay que cambiar a cómputo serverless.

---
