# CDC Arquitectura Completa: MariaDB → Debezium → Pub/Sub → Dataflow → Landing (GCS)

## Objetivo

Capturar cambios (CDC) de una base de datos MariaDB, publicarlos en Pub/Sub, procesarlos mediante Dataflow y almacenarlos en un Landing Bucket de Google Cloud Storage (GCS).

---

# Arquitectura General

```text
                     ┌─────────────────┐
                     │    MariaDB      │
                     └────────┬────────┘
                              │
                              │ Binlog
                              ▼
                     ┌─────────────────┐
                     │ Debezium / CDC  │
                     └────────┬────────┘
                              │
                              │ Publish
                              ▼
                     ┌─────────────────┐
                     │ Pub/Sub Topic   │
                     │ customer-cdc-   │
                     │ events          │
                     └────────┬────────┘
                              │
                              │ Subscription
                              ▼
                     ┌─────────────────┐
                     │ Pub/Sub Sub     │
                     │ customer-cdc-   │
                     │ dataflow-sub    │
                     └────────┬────────┘
                              │
                              │ Pull
                              ▼
                     ┌─────────────────┐
                     │ Dataflow Job    │
                     └────────┬────────┘
                              │
          ┌───────────────────┼─────────────────────┐
          │                   │                     │
          ▼                   ▼                     ▼
     Parse JSON         Validaciones          Enriquecimiento
                              │
                              ▼
                       Windowing / Batch
                              │
                              ▼
                     ┌─────────────────┐
                     │ Landing Bucket  │
                     │      (GCS)      │
                     └─────────────────┘
```

---

# Paso 1 - Cambios en MariaDB

Supongamos la siguiente tabla:

```sql
CREATE TABLE CUSTOMERS (
    ID INT,
    NAME VARCHAR(100),
    CITY VARCHAR(100)
);
```

Un usuario ejecuta:

```sql
UPDATE CUSTOMERS
SET CITY='Cordoba'
WHERE ID=100;
```

MariaDB registra ese cambio en el Binlog.

---

# Paso 2 - Debezium detecta el cambio

Debezium monitorea continuamente el Binlog.

Genera un evento CDC similar a:

```json
{
  "table": "CUSTOMERS",
  "op": "UPDATE",
  "before": {
    "id": 100,
    "city": "Rosario"
  },
  "after": {
    "id": 100,
    "city": "Cordoba"
  },
  "event_ts": "2026-09-17T10:00:00"
}
```

Donde:

```text
c = INSERT
u = UPDATE
d = DELETE
r = Snapshot
```

---

# Paso 3 - Crear Topic Pub/Sub

Crear el topic:

```bash
gcloud pubsub topics create customer-cdc-events
```

Resultado:

```text
customer-cdc-events
```

Todos los eventos CDC serán publicados en este topic.

---

# Paso 4 - Crear la Subscription

Dataflow consumirá desde esta suscripción.

```bash
gcloud pubsub subscriptions create customer-cdc-dataflow-sub \
  --topic=customer-cdc-events \
  --ack-deadline=60 \
  --message-retention-duration=7d \
  --expiration-period=never \
  --dead-letter-topic=cdc-dead-letter \
  --max-delivery-attempts=5
```

---

## Parámetros importantes

### ack-deadline

```bash
--ack-deadline=60
```

Dataflow tiene 60 segundos para procesar y confirmar el mensaje.

```text
Pub/Sub
   │
   ▼
Dataflow
   │
 ACK
```

Si no hay ACK:

```text
Redelivery
```

---

### message-retention-duration

```bash
--message-retention-duration=7d
```

Pub/Sub conserva mensajes durante 7 días.

Permite:

- Recuperación ante fallas.
- Replay.
- Reprocesamiento.

---

### expiration-period

```bash
--expiration-period=never
```

La suscripción nunca se elimina automáticamente.

---

### dead-letter-topic

```bash
--dead-letter-topic=cdc-dead-letter
```

Los mensajes problemáticos terminan en un DLQ.

```text
Topic
  │
  ▼
Subscription
  │
  └────► Dead Letter Topic
```

---

### max-delivery-attempts

```bash
--max-delivery-attempts=5
```

Después de 5 reintentos:

```text
Mensaje enviado al DLQ
```

---

# Paso 5 - Crear Landing Bucket

Crear bucket GCS:

```bash
gsutil mb gs://customer-landing-prod
```

Resultado:

```text
gs://customer-landing-prod
```

---

# Paso 6 - Dataflow

Dataflow es el consumidor de la suscripción.

No utiliza:

- Cloud Run
- Cloud Functions
- Webhooks

Simplemente mantiene un Job ejecutándose de forma continua.

---

## Flujo interno del Dataflow

```text
ReadFromPubSub
        │
        ▼
Parse JSON
        │
        ▼
Validar datos
        │
        ▼
Agregar metadata
        │
        ▼
Agrupar registros
        │
        ▼
WriteToGCS
```

---

# Ejemplo Pipeline Apache Beam (Python)

```python
import apache_beam as beam
import json

from apache_beam.options.pipeline_options import PipelineOptions


class ParseCDC(beam.DoFn):

    def process(self, element):

        record = json.loads(element.decode('utf-8'))

        yield json.dumps(record)


options = PipelineOptions(
    streaming=True,
    project="contact-center-prod",
    region="us-central1"
)

with beam.Pipeline(options=options) as p:

    (
        p
        | "Read PubSub" >> beam.io.ReadFromPubSub(
            subscription="projects/contact-center-prod/subscriptions/customer-cdc-dataflow-sub"
        )
        | "Parse CDC" >> beam.ParDo(ParseCDC())
        | "Write GCS" >> beam.io.WriteToText(
            "gs://customer-landing-prod/customers/output",
            file_name_suffix=".json"
        )
    )
```

---

# Despliegue del Job Dataflow

Instalar Beam:

```bash
pip install apache-beam[gcp]
```

Ejecutar:

```bash
python cdc_pipeline.py \
  --runner DataflowRunner \
  --project contact-center-prod \
  --region us-central1 \
  --temp_location gs://customer-landing-prod/temp \
  --staging_location gs://customer-landing-prod/staging
```

---

# ¿Qué hace Dataflow con cada mensaje?

Llega desde Pub/Sub:

```json
{
  "table":"CUSTOMERS",
  "op":"UPDATE",
  "id":100,
  "city":"Cordoba"
}
```

Dataflow:

1. Lee mensaje.
2. Deserializa JSON.
3. Valida estructura.
4. Aplica transformaciones.
5. Agrupa registros.
6. Escribe archivos en GCS.

---

# Windowing y generación de archivos

Dataflow normalmente NO genera un archivo por evento.

Mal ejemplo:

```text
evento1.json
evento2.json
evento3.json
```

Buen ejemplo:

```text
customers_0001.parquet
customers_0002.parquet
```

Cada archivo contiene miles de registros.

---

# Organización típica del Landing

```text
gs://customer-landing-prod/

customers/
 └── year=2026/
      └── month=09/
           └── day=17/
                ├── customers_0001.parquet
                ├── customers_0002.parquet

orders/
 └── year=2026/
      └── month=09/
           └── day=17/
                ├── orders_0001.parquet
                ├── orders_0002.parquet
```

---

# Flujo completo de un UPDATE

## 1. Usuario actualiza la base

```sql
UPDATE CUSTOMERS
SET CITY='Cordoba'
WHERE ID=100;
```

## 2. MariaDB registra el cambio

```text
Binlog
```

## 3. Debezium detecta el cambio

```text
CDC Event
```

## 4. Debezium publica en el Topic

```text
customer-cdc-events
```

## 5. La Subscription recibe el mensaje

```text
customer-cdc-dataflow-sub
```

## 6. Dataflow consume

```python
ReadFromPubSub()
```

## 7. Dataflow transforma

```json
{
  "table":"CUSTOMERS",
  "op":"UPDATE",
  "id":100,
  "city":"Cordoba"
}
```

## 8. Dataflow agrupa eventos

```text
Ventanas de tiempo
o
Tamaño de archivo
```

## 9. Dataflow escribe en GCS

```text
gs://customer-landing-prod/customers/year=2026/month=09/day=17/customers_0001.parquet
```

## 10. Fin del flujo

```text
MariaDB
   │
   ▼
Binlog
   │
   ▼
Debezium
   │
   ▼
Pub/Sub Topic
   │
   ▼
Subscription
   │
   ▼
Dataflow
   │
   ▼
Landing (GCS)
```

---

# Resumen de Componentes

| Componente | Función |
|------------|----------|
| MariaDB | Base de datos origen |
| Binlog | Registro de cambios |
| Debezium | Motor CDC |
| Pub/Sub Topic | Canal de eventos |
| Subscription | Punto de consumo |
| Dataflow | Procesamiento streaming |
| GCS Landing | Almacenamiento de archivos |

---

# Comandos Principales

## Topic

```bash
gcloud pubsub topics create customer-cdc-events
```

## Subscription

```bash
gcloud pubsub subscriptions create customer-cdc-dataflow-sub \
  --topic=customer-cdc-events \
  --ack-deadline=60 \
  --message-retention-duration=7d \
  --expiration-period=never \
  --dead-letter-topic=cdc-dead-letter \
  --max-delivery-attempts=5
```

## Bucket

```bash
gsutil mb gs://customer-landing-prod
```

## Dataflow

```bash
python cdc_pipeline.py \
  --runner DataflowRunner \
  --project contact-center-prod \
  --region us-central1 \
  --temp_location gs://customer-landing-prod/temp \
  --staging_location gs://customer-landing-prod/staging
```