# 🧩 Arquitectura Hexagonal

> Parte de la solución al **Stori Software Engineer Technical Challenge** desarrollada por **Joseph Mauricio Gutiérrez
Valero**.

---

## 🔁 Visión general

La aplicación se diseñó bajo el patrón **Hexagonal Architecture (Ports & Adapters)**, también conocido como **Clean
Architecture**.

### Objetivo

Separar la **lógica de negocio (dominio)** de las **dependencias externas** como S3, SES o RDS, de modo que el núcleo
sea **independiente y testeable**.

### Beneficios

- Fácil de mantener y extender (por ejemplo, reemplazar SES por SendGrid).
- Permite ejecutar el dominio localmente sin necesidad de AWS.
- Fomenta la concurrencia segura: las goroutines se usan en el borde, no en el núcleo.

---

## 🧱 Estructura de carpetas

```text
📁 stori-challenge
├── cmd/
│   └── lambda_api/
│       └── main.go                # Entrypoint Lambda (S3Event → SummaryService)
├── configs/
│   └── .env                       # Configuración local (variables de entorno)
├── deployments/
│   └── terraform/                 # Infraestructura como código (AWS)
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── terraform.tfvars
├── internal/
│   ├── core/                      # Dominio puro + casos de uso
│   │   ├── application/
│   │   │   └── summary_service.go
│   │   ├── domain/
│   │   │   ├── transaction.go
│   │   │   └── summary.go
│   │   └── ports/
│   │       └── in/
│   │           └── summary_port.go
│   ├── infra/                     # Infraestructura transversal
│   │   ├── config/
│   │   ├── database/
│   │   └── logger/
│   └── interfaces/                # Adaptadores (S3, SES, RDS, etc.)
│       ├── out/
│       │   ├── csvreader/
│       │   ├── email/
│       │   └── rds/
│       └── in/
│           └── (futuros handlers API/CLI)
└── migrations/
```

---

## 🧩 Diagrama general Hexagonal

```mermaid
flowchart LR
    subgraph Core["Dominio y Casos de Uso"]
        SummaryService
        Transaction
        AccountSummary
    end

    subgraph Ports["Ports"]
        TxFileReader["TransactionFileReader (out)"]
        TxRepo["TransactionRepo (out)"]
        EmailSender["EmailSender (out)"]
        SummaryUseCase["SummaryUseCase (in)"]
    end

    subgraph Adapters["Adapters"]
        S3CSVReader["S3 CSV Reader"]
        RdsRepo["RDS Repository (GORM/Postgres)"]
        SesEmail["SES Email Sender"]
        LambdaHandler["Lambda S3 Handler"]
    end

    LambdaHandler --> SummaryUseCase
    SummaryUseCase --> SummaryService
    SummaryService --> TxFileReader
    SummaryService --> TxRepo
    SummaryService --> EmailSender
    TxFileReader --> S3CSVReader
    TxRepo --> RdsRepo
    EmailSender --> SesEmail
```

---

## 🧠 Dominio puro

Los modelos de dominio no dependen de ningún framework ni librería externa.

```go
// domain/transaction.go
type Transaction struct {
    Date   time.Time
    Amount float64
}
```

```go
// domain/summary.go
type MonthlySummary struct {
    MonthName           string
    TransactionsCount   int
    AverageDebitAmount  float64
    AverageCreditAmount float64
}

type AccountSummary struct {
    TotalBalance float64
    ByMonth      []MonthlySummary
}
```

Estos structs son **inmutables** y **no conocen la base de datos ni AWS**.

---

## 🧩 Modelos de base de datos

Los modelos de persistencia se mantienen aparte en `internal/interfaces/out/rds/models`.

```go
type AccountSummary struct {
    ID           uint   `gorm:"primaryKey"`
    Bucket       string `gorm:"size:255;index"`
    ObjectKey    string `gorm:"size:512;index"`
    TotalBalance float64
    RawSummary   string `gorm:"type:text"`
    CreatedAt    time.Time
}

func (as *AccountSummary) TableName() string {
    return "transactions.account_summaries"
}
```
```go
type Transaction struct {
	ID        uint      `gorm:"primaryKey"`
	Bucket    string    `gorm:"size:255;index"`
	ObjectKey string    `gorm:"size:512;index"`
	Date      time.Time `gorm:"index"`
	Amount    float64   `gorm:"type:numeric(15,2)"`
	CreatedAt time.Time `gorm:"autoCreateTime"`
}

func (tx *Transaction) TableName() string {
	return "transactions.transactions"
}

```

El diseño mantiene **trazabilidad completa** entre el archivo S3 (`Bucket`, `ObjectKey`) y los registros insertados.

---

## 🔄 Mappers – frontera entre dominio y persistencia

Los mappers convierten entre entidades de dominio y modelos GORM.

```go
func ToTransactionModels(bucket, key string, txs []domain.Transaction) []models.Transaction {
    result := make([]models.Transaction, 0, len(txs))
    for _, t := range txs {
        result = append(result, models.Transaction{
            Bucket:    bucket,
            ObjectKey: key,
            Date:      t.Date,
            Amount:    t.Amount,
        })
    }
    return result
}
```

Los mappers aseguran que el **dominio siga limpio** y que la **infraestructura pueda cambiar libremente**.

---

## ⚙️ Concurrencia en el handler Lambda

El `main.go` usa `errgroup.WithContext` para ejecutar la carga concurrente de varios objetos S3:

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(4)

for _, rec := range evt.Records {
    r := rec
    g.Go(func() error {
        return processS3Record(ctx, r)
    })
}

if err := g.Wait(); err != nil {
    logger.Logger.Error("falló procesamiento concurrente", zap.Error(err))
    return err
}
```

### Justificación

- **La concurrencia está fuera del dominio**, en la capa de entrada (Lambda handler).
- Cada `processS3Record` es **aislado**, sin estados compartidos.
- `errgroup` ofrece **cancelación temprana y control de errores centralizado**.

Esto convierte la Lambda en un **mini-orquestador concurrente**, ideal para procesar múltiples eventos de S3 en paralelo
sin afectar el diseño limpio del dominio.

---

## 🧬 Diagrama UML del flujo de dominio

```mermaid
sequenceDiagram
    participant S3 as S3 (Evento)
    participant Lambda as Lambda Processor
    participant SummaryService as SummaryService (Caso de Uso)
    participant RDS as PostgreSQL
    participant SES as SES Email

    S3->>Lambda: Evento ObjectCreated
    Lambda->>SummaryService: ProcessTransactionsFromObject(bucket, key)
    SummaryService->>S3: ReadTransactionsFromObject()
    SummaryService->>SummaryService: buildAccountSummary()
    SummaryService->>RDS: SaveTransactions(), SaveSummary()
    SummaryService->>SES: SendSummaryEmail()
    SES-->>Lambda: Confirmación
```

---

## 🧩 Conclusión

- La **arquitectura hexagonal** permitió un dominio puro, fácilmente testeable y extensible.
- Los **ports** definen contratos estables y los **adapters** son reemplazables.
- La **concurrencia** en la capa Lambda mejora el rendimiento sin afectar la consistencia.
- Cada capa tiene una única responsabilidad, alineándose con los principios **SOLID**.