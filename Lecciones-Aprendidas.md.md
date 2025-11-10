# 🧠 Lecciones Aprendidas

> Reflexiones técnicas y personales derivadas del desarrollo del **Stori Challenge**, abarcando desde decisiones
> arquitectónicas hasta aprendizajes de despliegue y buenas prácticas en Go y AWS.

---

## 🧩 1. La simplicidad vence a la sobreingeniería

Durante el diseño inicial se plantearon varias arquitecturas: con SQS, orquestadores y pipelines complejos.  
Finalmente se optó por una solución **minimalista con dos Lambdas**, priorizando claridad sobre complejidad.

> “La arquitectura más elegante es la que resuelve el problema sin añadir peso innecesario.”

Esta decisión demostró que **reducir dependencias** mejora el mantenimiento, el tiempo de entrega y la estabilidad.

---

## ⚙️ 2. Go brilla cuando se respeta su filosofía

Trabajar con Go reforzó varios principios esenciales:

- Las **interfaces pequeñas** son más potentes que las abstracciones complejas.
- La **concurrencia estructurada** (`errgroup`, `context`) permite paralelismo seguro sin caos.
- Evitar frameworks y confiar en la **estandar library** da más control y menos deuda técnica.

> 🧠 “Go no busca magia, busca claridad.”

---

## ☁️ 3. AWS Lambda es poderosa, pero requiere diseño consciente

Cada Lambda tiene límites (tiempo, memoria, tamaño de payload).  
Se aprendió que:

- **Separar responsabilidades** entre Lambdas mejora la escalabilidad.
- **Concurrencia controlada** dentro de Lambda reduce latencia sin saturar RDS.
- **Logs estructurados con Zap** facilitan trazabilidad y debugging en producción.

> 🚀 La clave está en usar Lambda como microservicio stateless, no como script temporal.

---

## 🧰 4. Terraform acelera, pero obliga a disciplina

Infraestructura como código (IaC) con Terraform fue esencial para reproducir entornos.  
Sin embargo, también mostró que:

- Pequeños cambios mal gestionados pueden destruir infraestructura.
- Mantener variables bien documentadas y versionadas evita sorpresas.
- El uso de **outputs claros** simplifica la integración con los Lambdas.

> 🧩 “Terraform enseña humildad: no hay entorno idéntico si no está codificado.”

---

## 📦 5. La arquitectura hexagonal es más práctica de lo que parece

Implementarla mostró que:

- No es un diagrama académico, sino una forma pragmática de aislar dependencias.
- Permite testear casos de uso sin levantar servicios externos.
- Hace evidente qué parte del sistema pertenece al dominio y cuál es infraestructura.

> 🔁 La arquitectura hexagonal no evita errores, los **expone temprano**.

---

## 🧠 6. El testing como brújula, no como castigo

Durante el desarrollo, los tests ayudaron a descubrir dependencias ocultas.  
Se comprobó que los mejores tests no validan *qué hace* el código, sino *por qué lo hace*.

- Pruebas unitarias para dominio y casos de uso.
- Pruebas de integración usando **LocalStack**.
- Smoke tests para validar infraestructura mínima en Lambda.

> ✅ “Probar temprano es documentar para el futuro.”

---

## 🧩 7. El valor de la infraestructura local (LocalStack)

Simular S3, SES y RDS en LocalStack permitió iterar rápido sin costos de AWS.  
Esto reforzó la importancia de **entornos de desarrollo reproducibles**, incluso en contextos serverless.

> 🧰 “Desarrollar offline no es un lujo; es un requisito para la velocidad.”

---

## 📈 8. La observabilidad no es opcional

Incorporar logs estructurados con `zap` y métricas simples en CloudWatch demostró que:

- No se puede optimizar lo que no se mide.
- Un log limpio vale más que cien prints.
- La trazabilidad completa (desde S3 hasta SES) evita retrabajo en producción.

> 🔍 “Logging no es ver lo que pasa, es entender por qué pasó.”

---

## 🔒 9. Seguridad desde el principio

El manejo de credenciales y políticas IAM fue uno de los temas más críticos:

- Menos privilegios = menos riesgo.
- Usar roles por servicio simplifica auditoría.
- No exponer secretos en `.env` ni en Terraform.

> 🔐 “La seguridad no se agrega al final; se diseña desde el principio.”

---

## 🚀 10. Lo que haría diferente

Si se rehiciera el proyecto desde cero:

- Dividiría las Lambdas en **paquetes Go reutilizables** para tests y CI.
- Añadiría **tracing distribuido (AWS X-Ray)** desde el día uno.
- Usaría **Make + GitHub Actions** para pipeline CI/CD.
- Crearía una **CLI interna** para pruebas locales.

> 💡 Cada iteración deja un sistema más sólido, pero también un desarrollador más consciente.

---

## 🧩 Conclusión general

El proyecto no fue solo un reto técnico, sino un ejercicio de diseño limpio, disciplina y priorización.

- Se reafirma que **Go + AWS + Terraform** es una combinación potente para soluciones modernas.
- La arquitectura hexagonal, bien aplicada, da flexibilidad sin sacrificar simplicidad.
- La experiencia de desarrollo fue tanto **un aprendizaje técnico como una lección de enfoque**.

---
