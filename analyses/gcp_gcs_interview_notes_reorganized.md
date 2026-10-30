# GCP interview notes reorganized

## Cómo usar este documento
Este documento está reorganizado por servicio para que cada tema quede en un solo lugar.

Orden sugerido de lectura:
1. `GCS`
2. `BigQuery`
3. `Pub/Sub`
4. `Dataflow`
5. `Cloud Run`
6. `Cloud Functions`
7. `Eventarc`
8. `Artifact Registry`
9. `Terraform y Deployment Manager`
10. `Arquitecturas integradas y comparaciones`

---

## GCS

### Qué es
**GCS = Google Cloud Storage**. Es el servicio de almacenamiento de objetos de GCP.

### Equivalente en AWS
- **S3**

### Para qué sirve
- raw zone
- landing zone
- staging
- backups
- exports
- archivos JSON, CSV, Parquet, Avro

### Conceptos clave
- **bucket**
- **object**
- **location**
- **storage class**
- **uniform bucket-level access**
- **lifecycle rules**
- **versioning**

### Cuándo usarlo
- cuando necesitas guardar archivos
- cuando quieres una capa raw o landing
- cuando necesitas desacoplar ingesta y procesamiento
- cuando quieres retención o archive

### Cuándo no usarlo
- cuando necesitas analítica SQL interactiva
- cuando necesitas un data warehouse

### Ejemplo de arquitectura
```mermaid
flowchart LR
A[API o CDC] --> B[GCS landing/raw]
B --> C[BigQuery o Dataflow]
```

### Comandos realistas

#### Crear bucket raw
```bash
gcloud storage buckets create gs://contact-center-raw-api-prod \
  --project=contact-center-prod \
  --location=us-east1 \
  --default-storage-class=standard \
  --uniform-bucket-level-access
```

#### Crear bucket archive
```bash
gcloud storage buckets create gs://contact-center-archive-prod \
  --project=contact-center-prod \
  --location=us \
  --default-storage-class=archive \
  --uniform-bucket-level-access
```

#### Listar archivos
```bash
gcloud storage ls gs://contact-center-landing-prod/cdc/tickets/**
```

### Parámetros importantes
- `--location`: por ejemplo `us-central1`, `us-east1`, `europe-west1`
- `--default-storage-class`: `standard`, `nearline`, `coldline`, `archive`
- `--uniform-bucket-level-access`: permisos con IAM a nivel bucket

### Mover archivos entre buckets
Sí, se pueden copiar o mover entre buckets, por ejemplo de `STANDARD` a `ARCHIVE`.

Qué conviene decir:
> Si solo quiero bajar costo por antigüedad, evaluaría lifecycle rules antes de mover manualmente objetos entre buckets.

### Monitoreo
- uso del bucket
- errores de acceso
- volumen de objetos
- costos de storage y egress

### Troubleshooting
- permisos IAM
- región no alineada con otros servicios
- lifecycle mal configurado
- naming inconsistente

### Preguntas reales de entrevista
**¿Cuándo usarías GCS y cuándo no?**  
> Lo usaría para raw, staging, backups y archivos. No para analítica SQL interactiva; para eso usaría BigQuery.

**¿Cuándo no conviene guardar primero en GCS antes de BigQuery?**  
> Cuando el caso es simple, el volumen es manejable y no necesito raw retention, replay o desacople.

---

## BigQuery

### Qué es
**BigQuery = data warehouse serverless de GCP**.

### Equivalente aproximado en AWS
- Redshift como warehouse analítico
- aunque BigQuery tiene un modelo operativo distinto

### Para qué sirve
- analítica
- reporting
- datasets para BI
- base para dbt
- consultas SQL sobre grandes volúmenes

### Conceptos clave
- **project**
- **dataset**
- **table**
- **view**
- **partitioning**
- **clustering**

### Cuándo usarlo
- analítica
- reporting
- modelado con dbt
- datasets grandes

### Cuándo no usarlo
- OLTP
- serving transaccional de baja latencia
- patrón dominante de updates fila por fila

### Comandos realistas

#### Crear dataset
```bash
bq --location=US mk \
  --dataset \
  --description="Raw ingestion dataset for contact center" \
  contact-center-prod:raw
```

#### Crear tabla particionada y clusterizada
```bash
bq mk \
  --table \
  --time_partitioning_field=updated_at \
  --time_partitioning_type=DAY \
  --clustering_fields=account_id,status \
  contact-center-prod:raw.tickets \
  id:INT64,account_id:INT64,status:STRING,updated_at:TIMESTAMP,payload:STRING
```

#### Cargar JSON desde GCS
```bash
bq load \
  --source_format=NEWLINE_DELIMITED_JSON \
  --autodetect \
  contact-center-prod:raw.tickets \
  gs://contact-center-raw-api-prod/tickets/2026/09/17/*.json
```

### Parámetros importantes
- `--location`
- `--time_partitioning_field`
- `--clustering_fields`
- `--source_format`

### Buenas prácticas
- particionar por fecha
- clusterizar por columnas de filtro frecuente
- evitar `SELECT *`
- separar raw, staging y marts

### Monitoreo
- duración de queries
- bytes procesados
- errores de carga
- costos

### Troubleshooting
- schema mismatch
- queries lentas por falta de partición
- costos altos por escaneo excesivo

### Preguntas reales de entrevista
**¿Cuándo usarías BigQuery y cuándo no?**  
> Lo usaría para analítica y modelado con dbt. No como base transaccional OLTP.

**¿Cómo controlarías costos en BigQuery?**  
> Particionamiento, clustering, evitar `SELECT *`, revisar bytes procesados y modelar mejor las capas.

---

## Pub/Sub

### Qué es
**Pub/Sub = servicio de mensajería asíncrona de GCP**.

### Equivalente en AWS
- combinación conceptual de **SNS + SQS**

### Para qué sirve
- desacoplar productores y consumidores
- absorber picos
- streaming
- distribuir eventos
- integrar servicios event-driven

### Conceptos clave
- **topic**
- **subscription**
- **publisher**
- **subscriber**
- **pull** vs **push**
- **ack deadline**
- **dead letter topic**
- **message retention**

### Qué es publisher y qué es consumer
- **publisher**: proceso o aplicación que publica mensajes en un topic
- **consumer / subscriber**: proceso o servicio que consume mensajes desde una subscription

### Ejemplo simple publisher → topic → consumer
```mermaid
flowchart LR
A[Publisher] --> B[Pub/Sub topic]
B --> C[Subscription]
C --> D[Consumer]
```

### Cuándo usarlo
- eventos asíncronos
- varios consumidores
- near real-time
- desacople

### Cuándo no usarlo
- batch simple
- integraciones muy pequeñas y directas
- cuando GCS o carga directa resuelven con menos complejidad

### Arquitectura básica
```mermaid
flowchart LR
A[Producer] --> B[Pub/Sub topic]
B --> C[Subscription]
C --> D[Consumer o Dataflow]
```

### Comandos realistas

#### Crear topic
```bash
gcloud pubsub topics create contact-center-ticket-events \
  --project=contact-center-prod
```

#### Crear dead letter topic
```bash
gcloud pubsub topics create contact-center-dead-letter \
  --project=contact-center-prod
```

#### Crear subscription pull
```bash
gcloud pubsub subscriptions create contact-center-ticket-events-bq-sub \
  --project=contact-center-prod \
  --topic=contact-center-ticket-events \
  --ack-deadline=60 \
  --message-retention-duration=7d \
  --expiration-period=never \
  --dead-letter-topic=contact-center-dead-letter \
  --max-delivery-attempts=5
```

#### Crear push subscription hacia Cloud Run
```bash
gcloud pubsub subscriptions create contact-center-webhook-push-sub \
  --project=contact-center-prod \
  --topic=contact-center-ticket-events \
  --push-endpoint=https://ticket-consumer-abc123-uc.a.run.app/ingest \
  --push-auth-service-account=pubsub-invoker@contact-center-prod.iam.gserviceaccount.com \
  --ack-deadline=30
```

#### Publicar mensaje de prueba
```bash
gcloud pubsub topics publish sqlserver-cdc-tickets \
  --project=contact-center-prod \
  --message='{"source":"sqlserver-contact-center","table":"tickets","op":"UPDATE","event_ts":"2026-09-17T14:32:10Z","primary_key":{"ticket_id":12345},"after":{"ticket_id":12345,"status":"closed","priority":"high","updated_at":"2026-09-17T14:31:58Z"}}'
```

#### Consumir mensajes manualmente desde una subscription pull
```bash
gcloud pubsub subscriptions pull contact-center-ticket-events-bq-sub \
  --project=contact-center-prod \
  --limit=5 \
  --auto-ack
```

### Ejemplo realista de publisher en Python
```python
from google.cloud import pubsub_v1

project_id = "contact-center-prod"
topic_id = "contact-center-ticket-events"

publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path(project_id, topic_id)

message = b'{"ticket_id":12345,"status":"closed"}'
future = publisher.publish(topic_path, message, source="api", entity="tickets")
print(future.result())
```

### Ejemplo realista de consumer en Python
```python
from google.cloud import pubsub_v1

project_id = "contact-center-prod"
subscription_id = "contact-center-ticket-events-bq-sub"

subscriber = pubsub_v1.SubscriberClient()
subscription_path = subscriber.subscription_path(project_id, subscription_id)

def callback(message):
    print(message.data)
    message.ack()

streaming_pull_future = subscriber.subscribe(subscription_path, callback=callback)
print(f"Listening on {subscription_path}...")
streaming_pull_future.result()
```

#### Describir subscription
```bash
gcloud pubsub subscriptions describe sqlserver-cdc-tickets-dataflow-sub \
  --project=contact-center-prod
```

### Parámetros importantes
- `--ack-deadline`
- `--message-retention-duration`
- `--dead-letter-topic`
- `--max-delivery-attempts`
- `--push-endpoint`

### CDC con Pub/Sub
Pub/Sub no hace CDC por sí solo. Transporta eventos CDC generados por otro componente.

#### Flujo CDC realista
```mermaid
flowchart LR
A[SQL Database] --> B[CDC connector]
B --> C[Pub/Sub]
C --> D[Dataflow o consumer]
D --> E[GCS landing o BigQuery]
```

#### Ejemplo de mensaje CDC
```json
{
  "source": "sqlserver-contact-center",
  "table": "tickets",
  "op": "UPDATE",
  "event_ts": "2026-09-17T14:32:10Z",
  "primary_key": {
    "ticket_id": 12345
  },
  "after": {
    "ticket_id": 12345,
    "status": "closed",
    "priority": "high",
    "updated_at": "2026-09-17T14:31:58Z"
  }
}
```

### Monitoreo
- backlog
- tasa de publicación
- tasa de consumo
- reintentos
- errores push/pull

### Troubleshooting
- backlog creciente
- duplicados
- push endpoint fallando
- dead letter creciendo

### Preguntas reales de entrevista
**¿Cuándo usarías Pub/Sub y cuándo no?**  
> Lo usaría para desacople y eventos asíncronos. No para batch simple sin necesidad de mensajería.

**¿Qué problemas reales esperarías ver?**  
> Backlog, duplicados, consumidores lentos, errores de parsing y reintentos.

---

## Dataflow

### Qué es
**Dataflow = servicio administrado para procesamiento batch y streaming**, basado en Apache Beam.

### Qué es un Dataflow job
Sí. Un **Dataflow job** es la ejecución de un pipeline de datos.

Qué conviene decir:
> Un Dataflow job es una corrida de un pipeline batch o streaming. Ese job lee de un origen, aplica transformaciones y escribe en un destino.

Ejemplos:
- leer desde Pub/Sub y escribir en BigQuery
- leer desde GCS y cargar a BigQuery
- leer eventos CDC y escribir archivos en GCS landing

### Equivalente aproximado en AWS
- Glue para algunos casos ETL
- Kinesis Data Analytics / EMR en otros patrones
- no es un match 1 a 1 exacto

### Para qué sirve
- ETL/ELT distribuido
- batch
- streaming
- leer desde Pub/Sub, GCS, BigQuery
- escribir a BigQuery o GCS

### Cuándo usarlo
- procesamiento distribuido
- streaming
- transformaciones complejas
- pipelines que deben escalar

### Cuándo no usarlo
- transformaciones SQL simples que BigQuery resuelve mejor
- pipelines chicos donde un script o carga directa alcanza

### Arquitecturas típicas

#### Batch
```mermaid
flowchart LR
A[GCS raw files] --> B[Dataflow batch]
B --> C[BigQuery]
```

#### Streaming
```mermaid
flowchart LR
A[Pub/Sub] --> B[Dataflow streaming]
B --> C[BigQuery o GCS]
```

### Ejemplo conceptual de qué ejecuta un Dataflow job
1. toma mensajes o archivos de entrada
2. parsea y valida
3. transforma o enriquece
4. agrupa o windowea si hace falta
5. escribe en BigQuery o GCS

### Comandos realistas

#### Job batch GCS a BigQuery
```bash
gcloud dataflow jobs run contact-center-gcs-to-bq-batch-001 \
  --project=contact-center-prod \
  --region=us-central1 \
  --gcs-location=gs://dataflow-templates-us-central1/latest/GCS_Text_to_BigQuery \
  --staging-location=gs://contact-center-dataflow-staging/staging \
  --parameters=inputFilePattern=gs://contact-center-raw-api-prod/tickets/*.json,JSONPath=gs://contact-center-dataflow-config/tickets_schema.json,outputTable=contact-center-prod:raw.tickets,bigQueryLoadingTemporaryDirectory=gs://contact-center-dataflow-temp/bq_temp
```

#### Job streaming Pub/Sub a BigQuery
```bash
gcloud dataflow jobs run contact-center-pubsub-to-bq-stream \
  --project=contact-center-prod \
  --region=us-central1 \
  --gcs-location=gs://dataflow-templates-us-central1/latest/PubSub_to_BigQuery \
  --staging-location=gs://contact-center-dataflow-staging/staging \
  --parameters=inputTopic=projects/contact-center-prod/topics/contact-center-ticket-events,outputTableSpec=contact-center-prod:raw.ticket_events,inputSubscription=projects/contact-center-prod/subscriptions/contact-center-ticket-events-bq-sub
```

#### Flex Template CDC a GCS landing
```bash
gcloud dataflow flex-template run sqlserver-cdc-to-gcs-landing-001 \
  --project=contact-center-prod \
  --region=us-central1 \
  --template-file-gcs-location=gs://contact-center-dataflow-templates/cdc_to_gcs_landing.json \
  --staging-location=gs://contact-center-dataflow-staging/staging \
  --parameters=inputSubscription=projects/contact-center-prod/subscriptions/sqlserver-cdc-tickets-dataflow-sub,outputDirectory=gs://contact-center-landing-prod/cdc/tickets/,outputFormat=json,windowDuration=60s
```

#### Listar jobs
```bash
gcloud dataflow jobs list \
  --project=contact-center-prod \
  --region=us-central1
```

#### Describir job
```bash
gcloud dataflow jobs describe JOB_ID \
  --project=contact-center-prod \
  --region=us-central1
```

### Cómo explicarlo en entrevista
> Dataflow no es solo “un job que ejecuta algo” en abstracto. Es la ejecución administrada de un pipeline de datos. El job representa el pipeline corriendo con sus etapas, workers, métricas y estado.

### Parámetros importantes
- `--region`
- `--staging-location`
- `inputTopic` / `inputSubscription`
- `outputTableSpec`
- `outputDirectory`
- `windowDuration`

### Monitoreo
- estado del job
- throughput
- latencia
- uso de workers
- watermark
- errores por etapa

### Troubleshooting
- job no inicia por permisos o staging bucket
- atraso por backlog o hot keys
- schema drift
- costos altos por sobredimensionamiento

### Preguntas reales de entrevista
**¿Cuándo usarías Dataflow y cuándo no?**  
> Lo usaría para procesamiento distribuido y streaming. No para transformaciones simples que BigQuery o un script resuelven mejor.

**¿Qué revisarías si un job está atrasado?**  
> Backlog en Pub/Sub, métricas por etapa, autoscaling, skew de datos y cuellos de botella downstream.

---

## Cloud Run

### Qué es
**Cloud Run = servicio serverless para ejecutar contenedores**.

### Equivalente aproximado en AWS
- ECS/Fargate para contenedores serverless
- a veces se lo compara con Lambda, pero Cloud Run es más flexible por contenedor

### Para qué sirve
- APIs HTTP
- microservicios
- webhooks
- procesos backend
- jobs

### Cuándo usarlo
- cuando necesitas un contenedor completo
- cuando quieres exponer una API
- cuando necesitas más flexibilidad que Cloud Functions

### Cuándo no usarlo
- ETL distribuido pesado a escala tipo Dataflow
- funciones muy simples donde Cloud Functions basta

### Ejemplo paso a paso
1. crear app en Python
2. crear Dockerfile
3. subir imagen a Artifact Registry
4. desplegar en Cloud Run
5. monitorear logs y métricas

### Comando realista
```bash
gcloud run deploy ticket-api-service \
  --project=contact-center-prod \
  --region=us-central1 \
  --image=us-central1-docker.pkg.dev/contact-center-prod/contact-center-apps/ticket-api:1.0.0 \
  --service-account=cloud-run-ticket-api@contact-center-prod.iam.gserviceaccount.com \
  --allow-unauthenticated \
  --port=8080 \
  --memory=512Mi \
  --cpu=1 \
  --min-instances=0 \
  --max-instances=10 \
  --set-env-vars=ENV=prod,BQ_DATASET=raw,GCP_PROJECT=contact-center-prod
```

### Parámetros importantes
- `--image`
- `--service-account`
- `--port`
- `--memory`
- `--cpu`
- `--min-instances`
- `--max-instances`
- `--set-env-vars`

### Monitoreo
- requests
- latencia
- errores HTTP
- CPU y memoria
- logs de arranque

### Troubleshooting
- puerto incorrecto
- contenedor no arranca
- timeout
- permisos insuficientes
- memoria insuficiente

### Preguntas reales de entrevista
**¿Cuándo usarías Cloud Run y cuándo no?**  
> Lo usaría para APIs y servicios en contenedor. No para procesamiento distribuido pesado tipo Dataflow.

**¿Qué problemas típicos esperarías ver?**  
> Arranque del contenedor, puerto, timeouts, permisos y memoria.

---

## Cloud Functions

### Qué es
**Cloud Functions = function-as-a-service de GCP**.

### Equivalente en AWS
- **AWS Lambda**

### En qué se codifica
- Python
- Node.js
- Java
- Go
- C#
- Ruby
- PHP

### Para qué sirve
- lógica puntual
- eventos
- HTTP simple
- automatizaciones pequeñas

### Cuándo usarlo
- funciones simples event-driven
- lógica acotada
- menor necesidad de control del runtime

### Cuándo no usarlo
- cuando necesitas un contenedor completo
- cuando la app tiene dependencias o runtime más complejo
- cuando Cloud Run encaja mejor

### Qué decir en entrevista
> Cloud Functions es muy similar a AWS Lambda. Ambos siguen un modelo serverless y event-driven.

### Diferencia con Cloud Run
- Cloud Functions: subes una función
- Cloud Run: subes un contenedor

---

## Eventarc

### Qué es
**Eventarc = servicio de enrutamiento de eventos en GCP**.

### Equivalente en AWS
- **EventBridge**

### Para qué sirve
- disparar servicios por eventos
- conectar GCS, Pub/Sub y otros servicios con Cloud Run
- arquitecturas event-driven

### Cuándo usarlo
- cuando necesitas reaccionar a eventos entre servicios

### Cuándo no usarlo
- flujos síncronos simples
- batch sin eventos

### Comandos realistas

#### Trigger por evento de GCS
```bash
gcloud eventarc triggers create gcs-file-upload-trigger \
  --project=contact-center-prod \
  --location=us-central1 \
  --destination-run-service=file-processor-service \
  --destination-run-region=us-central1 \
  --event-filters="type=google.cloud.storage.object.v1.finalized" \
  --event-filters="bucket=contact-center-raw-api-prod" \
  --service-account=eventarc-trigger@contact-center-prod.iam.gserviceaccount.com
```

#### Trigger por Pub/Sub
```bash
gcloud eventarc triggers create pubsub-ticket-trigger \
  --project=contact-center-prod \
  --location=us-central1 \
  --destination-run-service=ticket-event-service \
  --destination-run-region=us-central1 \
  --transport-topic=projects/contact-center-prod/topics/contact-center-ticket-events \
  --service-account=eventarc-trigger@contact-center-prod.iam.gserviceaccount.com
```

### Parámetros importantes
- `--destination-run-service`
- `--destination-run-region`
- `--event-filters`
- `--transport-topic`
- `--service-account`

### Monitoreo
- triggers activos
- eventos entregados
- errores en destino
- logs del servicio destino

### Troubleshooting
- filtros mal definidos
- permisos insuficientes
- servicio destino inaccesible

### Preguntas reales de entrevista
**¿Cuándo usarías Eventarc y cuándo no?**  
> Lo usaría para arquitectura orientada a eventos. No para flujos directos y síncronos simples.

---

## Artifact Registry

### Qué es
**Artifact Registry = repositorio de artefactos de GCP**.

### Equivalente en AWS
- **ECR**

### Para qué sirve
- guardar imágenes Docker
- guardar otros artefactos
- alimentar despliegues de Cloud Run o GKE

### Cuándo usarlo
- cuando despliegas contenedores
- cuando necesitas versionar imágenes

### Cuándo no es el foco principal
- no es procesamiento de datos
- no es analítica

### Comandos realistas

#### Crear repositorio Docker
```bash
gcloud artifacts repositories create contact-center-apps \
  --project=contact-center-prod \
  --repository-format=docker \
  --location=us-central1 \
  --description="Docker images for contact center services"
```

#### Configurar Docker
```bash
gcloud auth configure-docker us-central1-docker.pkg.dev
```

#### Taggear imagen
```bash
docker tag ticket-api:1.0.0 \
  us-central1-docker.pkg.dev/contact-center-prod/contact-center-apps/ticket-api:1.0.0
```

#### Push de imagen
```bash
docker push us-central1-docker.pkg.dev/contact-center-prod/contact-center-apps/ticket-api:1.0.0
```

### Parámetros importantes
- `--repository-format=docker`
- `--location`
- naming de imagen y tag

### Troubleshooting
- imagen no encontrada
- permisos push/pull
- región incorrecta
- tag equivocado

### Preguntas reales de entrevista
**¿Para qué sirve Artifact Registry?**  
> Para almacenar imágenes Docker y artefactos que luego consumen servicios como Cloud Run.

---

## Terraform y Deployment Manager

### Terraform

#### Qué es
Herramienta de infraestructura como código multi-cloud.

#### Equivalente conceptual
- rol similar al de **CloudFormation** en AWS, aunque no sea nativa de GCP

#### Cuándo usarlo
- estandarizar ambientes
- versionar infraestructura
- CI/CD
- multi-cloud

#### Cuándo no es el foco principal
- pruebas muy pequeñas o cambios manuales puntuales

#### Comandos básicos
```bash
terraform init
```

```bash
terraform plan \
  -var="project_id=contact-center-prod" \
  -var="region=us-central1" \
  -var="environment=prod"
```

```bash
terraform apply \
  -var="project_id=contact-center-prod" \
  -var="region=us-central1" \
  -var="environment=prod"
```

#### Qué recursos desplegarías
- GCS
- BigQuery
- Pub/Sub
- Cloud Run
- IAM
- monitoreo

### Deployment Manager

#### Qué es
Opción nativa histórica de IaC en GCP.

#### Cuándo mencionarlo
- como equivalente nativo histórico a CloudFormation
- en entornos legacy

#### Comandos básicos
```bash
gcloud deployment-manager deployments create contact-center-prod-deployment \
  --project=contact-center-prod \
  --config=deployment.yaml
```

```bash
gcloud deployment-manager deployments update contact-center-prod-deployment \
  --project=contact-center-prod \
  --config=deployment.yaml
```

### Qué decir en entrevista
> Si en AWS usaban CloudFormation, en GCP hoy lo más común que esperaría ver es Terraform. Deployment Manager lo mencionaría como opción nativa histórica.

---

## Arquitecturas integradas y comparaciones

### AWS → GCP rápido
| AWS | GCP | Uso |
|---|---|---|
| S3 | GCS | object storage |
| CloudWatch | Cloud Monitoring + Cloud Logging | observabilidad |
| Lambda | Cloud Functions | funciones serverless |
| ECS/Fargate | Cloud Run | contenedores serverless |
| SNS + SQS | Pub/Sub | mensajería/eventos |
| Glue | Dataflow / BigQuery / Dataproc | data processing |
| EventBridge | Eventarc | event routing |
| ECR | Artifact Registry | imágenes |
| CloudFormation | Terraform / Deployment Manager | IaC |

### Pipeline CDC a landing zone
```mermaid
flowchart LR
A[SQL Database] --> B[CDC connector]
B --> C[Pub/Sub]
C --> D[Dataflow streaming]
D --> E[GCS landing zone]
```

### Qué diría en entrevista
> No elegiría servicios por moda. Intentaría usar la pieza más simple que resuelva bien el problema, considerando volumen, latencia, costo, complejidad operativa y mantenibilidad.
