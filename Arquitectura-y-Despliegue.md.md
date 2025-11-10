
# 🧱 Propuestas de Arquitectura y Despliegue

Esta sección documenta las distintas propuestas de arquitectura consideradas para el **Stori Challenge**, junto con los motivos técnicos y económicos detrás de la elección final.

---

## ⚙️ Arquitectura Seleccionada: Lambda + S3 + RDS + SES

Se eligió una arquitectura **serverless** donde:

- Una **Lambda API** recibe el archivo CSV (subida desde Postman o frontend).
- El archivo se guarda automáticamente en **Amazon S3**.
- Un evento `ObjectCreated` dispara una segunda **Lambda Processor**, la cual:
  - Lee el archivo desde S3.
  - Procesa las transacciones.
  - Guarda los datos en **Amazon RDS (PostgreSQL)**.
  - Envía un resumen al usuario a través de **Amazon SES**.

Esta decisión prioriza **simplicidad, bajo costo y alta escalabilidad** sin sobreingeniería.

### 🧩 Diagrama de Componentes

```mermaid
C4Component
    title Arquitectura Seleccionada (Lambda + S3 + RDS + SES)

    Person(user, "Usuario / Postman", "Envía archivo CSV al sistema")

    Container(apiLambda, "Lambda API Handler", "Go + AWS Lambda", "Recibe archivo y lo sube a S3")
    Container(s3, "Amazon S3", "Storage", "Almacena archivos CSV")
    Container(procLambda, "Lambda Processor", "Go + AWS Lambda", "Procesa archivo desde evento S3")
    Container(db, "Amazon RDS", "PostgreSQL", "Guarda transacciones y resúmenes")
    Container(ses, "Amazon SES", "Email Service", "Envía resumen por correo")

    Rel(user, apiLambda, "POST /upload")
    Rel(apiLambda, s3, "PutObject()")
    Rel(s3, procLambda, "Evento S3:ObjectCreated")
    Rel(procLambda, db, "Insert transacciones / resumen")
    Rel(procLambda, ses, "SendEmail()")
```

---

## 🧭 Alternativa 1 – Procesamiento directo en RDS

Otra opción fue subir directamente el CSV a la base de datos, dividiéndolo en **dos tablas**:
- `branch_summary`: resumen por sucursal o mes.  
- `transactions`: detalle de cada transacción.

Al finalizar la carga, un trigger o evento en base de datos dispararía una cola o función Lambda encargada del envío del correo.

### Ventajas
- Permite control transaccional total desde la base de datos.  
- Reducción de dependencias entre servicios.

### Desventajas
- Aumenta el tiempo de ingestión.  
- Mayor complejidad en triggers y orquestación.  
- Escalabilidad limitada si el archivo es grande.

### Diagrama

```mermaid
C4Component
    title Alternativa 1: Procesamiento directo en RDS

    Person(user, "Usuario / Postman")
    Container(apiLambda, "Lambda API", "Go + AWS Lambda", "Recibe CSV y sube datos a RDS")
    Container(db, "Amazon RDS", "PostgreSQL", "Procesa tablas branch_summary y transactions")
    Container(ses, "Amazon SES", "Email Service", "Envía correo con resumen")

    Rel(user, apiLambda, "POST /upload")
    Rel(apiLambda, db, "Insert masivo CSV")
    Rel(db, ses, "Trigger o evento tras carga")
```

---

## 🧮 Alternativa 2 – Flujo con SQS

También se consideró usar **Amazon SQS** como capa de desacoplamiento entre Lambdas:  
La API subiría los mensajes a una cola, y la Lambda Processor los consumiría uno a uno.

### Ventajas
- Garantiza procesamiento de alto volumen sin pérdida de mensajes.  
- Permite control fino del *throughput*.

### Desventajas
- Costos adicionales por SQS y complejidad extra.  
- Necesidad de manejar duplicados y reintentos.  

### Diagrama

```mermaid
C4Component
    title Alternativa 2: Flujo con SQS

    Person(user, "Usuario / Frontend")
    Container(apiLambda, "Lambda API", "Go", "Envía mensajes con información de archivo")
    Container(sqs, "Amazon SQS", "Queue", "Cola de eventos de procesamiento")
    Container(procLambda, "Lambda Processor", "Go", "Procesa mensajes y carga a RDS")
    Container(db, "Amazon RDS", "PostgreSQL", "Guarda transacciones")
    Container(ses, "Amazon SES", "Email Service", "Envía resumen")

    Rel(user, apiLambda, "POST /upload")
    Rel(apiLambda, sqs, "SendMessage()")
    Rel(sqs, procLambda, "Evento MessageReceived")
    Rel(procLambda, db, "Insert transacciones / resumen")
    Rel(procLambda, ses, "SendEmail()")
```

---

## 🧩 Comparativa General

| Criterio | Lambda + S3 | Directo a RDS | Con SQS |
|-----------|--------------|----------------|----------|
| **Costo** | ✅ Muy bajo | ⚠️ Medio | ⚠️ Medio |
| **Escalabilidad** | ✅ Alta (eventos S3) | ⚠️ Limitada | ✅ Alta |
| **Complejidad** | ✅ Baja | ❌ Alta | ⚠️ Media |
| **Durabilidad de datos** | ✅ Alta (S3 versionado) | ✅ Alta | ✅ Alta |
| **Desacoplamiento** | ✅ Natural | ❌ Bajo | ✅ Alto |
| **Mantenimiento** | ✅ Simple | ❌ Requiere DB Admin | ⚠️ Medio |

> 🔹 Se seleccionó **Lambda + S3** porque logra el mejor equilibrio entre **simplicidad**, **rendimiento** y **costo** para un entorno de desarrollo y pruebas.

---

## 🧑‍💻 Desarrollo Local y Terraform

Durante el desarrollo se usó **LocalStack** para emular los servicios de AWS en entorno local, lo que permitió:

- Probar Lambdas y S3 sin conexión a internet.  
- Validar la integración de eventos y variables de entorno.  
- Reducir el tiempo y costo de despliegue.

Además, toda la infraestructura se desplegó mediante **Terraform**, garantizando:

- **Reproducibilidad total** entre entornos (`dev`, `prod`).  
- **Versionamiento de infraestructura** junto al código.  
- **Despliegues consistentes y seguros.**

