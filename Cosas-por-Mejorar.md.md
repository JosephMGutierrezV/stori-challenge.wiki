# 🧩 Cosas por Mejorar

> Esta sección detalla posibles optimizaciones, mejoras arquitectónicas y oportunidades de crecimiento técnico
> detectadas tras la implementación del **Stori Challenge**.

---

## ⚙️ 1. Procesamiento de grandes volúmenes de datos

Actualmente, el procesamiento de CSV se realiza de forma secuencial dentro de la Lambda Processor.  
Para archivos pequeños esto es suficiente, pero para volúmenes grandes (>10MB) se podrían explorar:

- **Procesamiento en streaming** usando `csv.NewReader` y batch inserts.
- Dividir el archivo en **chunks** y procesarlos concurrentemente.
- Usar **AWS Step Functions** o **AWS Batch** si se requiere orquestación más avanzada.

> 💡 Esto permitiría procesar millones de transacciones sin exceder los límites de memoria de Lambda.

---

## 🧮 2. Optimización de consultas a base de datos

Actualmente, cada archivo genera múltiples inserciones (`SaveTransactions`, `SaveSummary`).  
Mejoras posibles:

- Usar **bulk insert** con GORM o transacciones SQL manuales.
- Implementar **índices compuestos** (`bucket, object_key, date`) para mejorar búsquedas.
- Crear una **vista materializada** con los resúmenes mensuales para reportes futuros.

> 🧠 De esta forma, la capa RDS podría servir no solo para almacenamiento, sino para análisis de tendencias históricas.

---

## 🧰 3. Testing y CI/CD

Si bien la arquitectura es fácilmente testeable, aún se pueden ampliar las pruebas automáticas:

- **Mocks unitarios** de S3, SES y RDS usando `testify/mock`.
- **Pruebas de integración** automatizadas con `LocalStack` (ya se usa manualmente).
- Configurar un pipeline de **GitHub Actions** con jobs de build, test y Terraform plan/apply.

> ✅ Esto daría trazabilidad completa de la infraestructura y el código fuente.

---

## 🌍 4. Observabilidad y métricas

El sistema puede beneficiarse de una capa más robusta de monitoreo:

- Exportar logs de Lambda a **CloudWatch Metrics** con alarmas.
- Integrar **AWS X-Ray** para trazas completas entre Lambdas y RDS.
- Añadir una métrica personalizada: `transactions_processed_count`.

> 📈 Esto facilitaría detectar cuellos de botella y medir rendimiento en producción.

---

## 🧩 5. Envío de correos (SES)

Actualmente se usa **Amazon SES Full Access**, lo cual puede ser refinado:

- Crear un **policy personalizado** solo con `ses:SendEmail` y `ses:SendRawEmail`.
- Migrar a un **plantilla HTML parametrizable** para el resumen (mayor personalización).
- Guardar un **log de correos enviados** en RDS para auditoría.

---

## 🚀 6. API Gateway y segunda Lambda

La API de carga (`/upload`) funciona correctamente, pero se puede expandir:

- Añadir endpoint `GET /summaries` para consultar los resúmenes ya procesados.
- Incorporar **autenticación con API Keys o JWT**.
- Exponer documentación en formato **OpenAPI/Swagger** desde la colección Postman.

> Esto haría el sistema más completo y profesional, acercándolo a un microservicio real.

---

## 🔁 7. Mejora en concurrencia y límites de Lambda

Aunque ya se implementó concurrencia con `errgroup`, se podrían añadir:

- **Semaphore configurable** por variable de entorno (`MAX_CONCURRENT_PROCESSES`).
- Monitoreo de **cold starts** para optimizar tiempo de arranque.
- Analizar migrar el procesamiento masivo a **Fargate** o **Lambda con EFS** si los archivos crecen.

---

## 🧠 8. Refactorización de dominio y documentación

- Separar claramente **casos de uso** (`summary_service.go`) en comandos y queries.
- Documentar cada **puerto** con su contrato esperado (`in/` y `out/`).
- Añadir diagramas **C4 nivel 2 (Component)** y **nivel 3 (Code)** en la wiki.

---

## 🔒 9. Seguridad y control de acceso

- Reemplazar variables planas (`.env`) por **AWS Secrets Manager**.
- Restringir IAM Roles a privilegios mínimos.
- Activar **S3 bucket policy** para evitar cargas públicas.
- Validar tipo MIME y tamaño del CSV antes de subirlo.

> 🔐 Seguridad mínima viable, pero lista para endurecer.

