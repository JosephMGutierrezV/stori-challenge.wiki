# 🔗 Recursos y Enlaces

> Esta sección reúne toda la documentación, recursos técnicos y materiales de apoyo utilizados o generados durante el
> desarrollo del **Stori Software Engineer Challenge**.

---

## 📘 Documentación principal

| Tipo                                           | Descripción                                                          | Enlace                                                                                                                          |
|------------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| 📄 **Prueba técnica (PDF)**                    | Documento original con los requerimientos y objetivos del challenge. | [Sr Software Engineer.pdf](https://github.com/user-attachments/files/23447388/Sr.Software.Engineer.pdf)                         |
| 🧠 **README principal**                        | Guía completa del proyecto, ejecución local y despliegue.            | [README.md](https://github.com/JosephMGutierrezV/stori-challenge/blob/main/README.md)                                           |
| 🏗️ **Terraform**                              | Código IaC para desplegar toda la infraestructura AWS.               | [deployments/terraform](https://github.com/JosephMGutierrezV/stori-challenge/tree/main/deployments/terraform)                   |
| 🧩 **Arquitectura Hexagonal**                  | Explicación, diagramas UML y justificación técnica.                  | [Arquitectura-Hexagonal.md](https://github.com/JosephMGutierrezV/stori-challenge/wiki/Arquitectura-Hexagonal.md)                |
| ⚙️ **Propuestas de Arquitectura y Despliegue** | Diagramas de componentes y alternativas evaluadas.                   | [Propuestas-Arquitectura-Despliegue.md](https://github.com/JosephMGutierrezV/stori-challenge/wiki/Arquitectura-y-Despliegue.md) |
| 🧱 **Cosas por Mejorar**                       | Oportunidades técnicas, optimizaciones y roadmap.                    | [Cosas-por-Mejorar.md](https://github.com/JosephMGutierrezV/stori-challenge/wiki/Cosas-por-Mejorar.md)                          |
| 🧠 **Lecciones Aprendidas**                    | Reflexiones técnicas y aprendizajes clave del desarrollo.            | [Lecciones-Aprendidas.md](https://github.com/JosephMGutierrezV/stori-challenge/wiki/Lecciones-Aprendidas.md)                    |

---

## 🧰 Colecciones y herramientas

| Recurso                    | Descripción                                               | Enlace / Ruta                                          |
|----------------------------|-----------------------------------------------------------|--------------------------------------------------------|
| 🧾 **Postman Collection**  | Requests para probar el API Gateway (`/upload`).          | `docs/api/postman/stori-api.postman_collection.json`   |
| 🧱 **LocalStack Compose**  | Ambiente local que simula S3, Lambda y SES.               | `docker-compose.yml`                                   |
| ⚒️ **Makefile**            | Automatiza build, test, login y despliegue con Terraform. | `Makefile`                                             |
| 🧩 **Lambda Images (ECR)** | Contenedores Docker publicados en AWS ECR.                | `280922450508.dkr.ecr.us-east-1.amazonaws.com/stori-*` |
| 🧠 **Go Modules**          | Dependencias gestionadas con `go.mod` y `go.sum`.         | `go.mod`                                               |

---

## ☁️ Recursos de AWS usados

| Servicio                          | Rol dentro del proyecto                                  |
|-----------------------------------|----------------------------------------------------------|
| 🪣 **S3**                         | Almacenamiento de los CSV y trigger de Lambda Processor. |
| 🧮 **RDS (PostgreSQL)**           | Persistencia de transacciones y resúmenes.               |
| 📬 **SES (Simple Email Service)** | Envío de correos con resumen mensual.                    |
| 🧠 **Lambda**                     | Procesamiento y exposición de endpoints API.             |
| 🚪 **API Gateway**                | Endpoint público `/upload` con CORS habilitado.          |
| 🧱 **IAM Roles & Policies**       | Control de acceso y permisos granulares para Lambda.     |

---

## 💡 Recursos de referencia externos

| Fuente                                 | Propósito                                               | Enlace                                                                                                                             |
|----------------------------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 📚 **AWS Lambda Developer Guide**      | Referencia oficial para handlers en Go.                 | [https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html](https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html) |
| 🧱 **Terraform AWS Provider**          | Documentación del provider usado.                       | [https://registry.terraform.io/providers/hashicorp/aws/latest](https://registry.terraform.io/providers/hashicorp/aws/latest)       |
| 🧩 **Go sync/errgroup**                | Concurrencia estructurada usada en Lambda.              | [https://pkg.go.dev/golang.org/x/sync/errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)                                     |
| 💬 **Clean Architecture by Uncle Bob** | Fundamento teórico del modelo de puertos y adaptadores. | [https://blog.cleancoder.com/](https://blog.cleancoder.com/)                                                                       |
| ⚙️ **LocalStack Docs**                 | Emulación local de servicios AWS.                       | [https://docs.localstack.cloud](https://docs.localstack.cloud)                                                                     |

---

## 🧭 Conclusión

Este conjunto de recursos y documentación hace posible **reconstruir, comprender y desplegar el proyecto completo** sin
ambigüedad.
