# 🧭 Stori Challenge – Documentación Técnica

Bienvenido a la wiki técnica del proyecto **Stori Challenge**, una solución desarrollada con **Golang** bajo una
arquitectura **serverless y hexagonal**, desplegada íntegramente en **AWS**.

Esta documentación explica las decisiones técnicas, la arquitectura, las estrategias de despliegue y las oportunidades
de mejora pensadas para evolución futura.

---

## 📚 Índice

1. [🧱 Propuestas de Arquitectura y Despliegue](./Arquitectura-y-Despliegue.md)
2. [🧩 Arquitectura Hexagonal](./Arquitectura-Hexagonal.md)
3. [🚀 Cosas por Mejorar](./Cosas-por-Mejorar.md)
4. [🧠 Lecciones Aprendidas](./Lecciones-Aprendidas.md)
5. [🔗 Recursos y Enlaces](./Recursos.md)

---

## 🌐 Descripción General

El sistema procesa **archivos CSV de transacciones financieras**, calculando resúmenes y enviando reportes automáticos
por correo electrónico.  
Todo el flujo está orquestado mediante **servicios administrados de AWS** para lograr un balance entre simplicidad,
costo y rendimiento.

### Flujo General del Sistema

```mermaid
flowchart TD
    A[Usuario / Postman] --> B[API Gateway]
    B --> C[Lambda: stori-api-handler]
    C --> D[S3 Bucket: uploads/]
    D --> E[Lambda: s3-processor]
    E --> F[(RDS PostgreSQL)]
    E --> G[SES Email Report]
    subgraph AWS["AWS Cloud"]
        B
        C
        D
        E
        F
        G
    end
```

---

## 🧰 Stack Tecnológico

| Categoría          | Tecnología / Servicio        |
|--------------------|------------------------------|
| Lenguaje principal | Go (Golang 1.22+)            |
| Infraestructura    | AWS Lambda + Terraform       |
| Almacenamiento     | Amazon S3                    |
| Base de datos      | Amazon RDS (PostgreSQL)      |
| Email service      | Amazon SES                   |
| API pública        | API Gateway                  |
| CI/CD              | Docker + ECR + Terraform     |
| Arquitectura       | Hexagonal (Ports & Adapters) |

---

## 🧭 Principios de Diseño

- **Simplicidad:** cada componente cumple un rol único y claramente definido.
- **Escalabilidad:** preparada para crecer hacia EventBridge o SQS sin modificar el dominio.
- **Mantenibilidad:** interfaces limpias (Ports) y bajo acoplamiento.
- **Infraestructura como código:** Terraform gestiona todos los recursos.
- **Costo optimizado:** solo se paga por uso real gracias al modelo serverless.

---

## 🧩 Mapa Conceptual

```mermaid
graph TB
    A[Lambda API Handler] -->|Sube CSV| B[S3 Bucket]
    B -->|Evento creado| C[Lambda Processor]
    C --> D[(RDS PostgreSQL)]
    C --> E[SES Email Report]
```

---

## 🧑‍💻 Autores y Créditos

**Desarrollado por:**  
Joseph Mauricio Gutiérrez Valero  
*Software Engineer – Golang & AWS*

**Repositorio procesador:** [GitHub: stori-challenge](https://github.com/JosephMGutierrezV/stori-challenge)

**Repositorio api:** [GitHub: stori-api](https://github.com/JosephMGutierrezV/stori-api)

