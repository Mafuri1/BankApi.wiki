# Bank Account Withdrawal – Improved Implementation (ASP.NET Core 8)

> This repository addresses the “bank account withdrawal + event notification” improvement exercise and keeps the core business behavior intact while substantially upgrading the solution’s architecture, reliability, and operability. The scope explicitly invites improvements across structure, efficiency, maintainability, testability, observability, auditability, fault tolerance, and more — while preserving functionality.

---

## Table of Contents

- [What’s in this repo](#whats-in-this-repo)
- [Why choose ASP.NET Core over the provided Java snippet](#why-choose-aspnet-core-over-the-provided-java-snippet)
- [Architecture](#architecture)
- [Key improvements](#key-improvements)
- [Project structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting started](#getting-started)
- [API](#api)
- [Data model](#data-model)
- [Troubleshooting](#troubleshooting)
- [Out of scope](#out-of-scope)
- [License](#license)

---

## What’s in this repo

- **ASP.NET Core 8 Web API** (C#) implementing `POST /v1/bank/withdraw`
- **Domain ledger + running balance** (no race conditions)
- **Transactional Outbox** → **AWS SNS (FIFO)** publisher (exactly-once, ordered per account)
- **Idempotency** via `Idempotency-Key` header
- **EF Core** data access (SQL Server)
- **Swagger/OpenAPI** with pre-populated examples
- **Health checks** (DB + SNS)
- **Integration tests** with **Testcontainers** (SQL Server + LocalStack SNS/SQS)
- **One-shot SQL** schema + sample seeds

---

## Why choose ASP.NET Core over the provided Java snippet

1. **Tight SQL Server/Windows alignment** – First‑class EF Core & SqlClient support; simpler ops on Windows estates and Azure DevOps pipelines common in enterprise Microsoft stacks.
2. **Background workers out‑of‑the‑box** – `BackgroundService` for the Outbox dispatcher is trivial and robust; no external scheduler needed.
3. **Minimal runtime & performance** – Kestrel is fast; the hosting model is lean; great throughput and low overhead.
4. **Observability & Health** – Built‑in health checks and easy OpenTelemetry wiring; consistent logs/metrics/traces.
5. **Testability** – Mature ecosystem for **Testcontainers** integration tests; LocalStack works smoothly with the AWS .NET SDK.
6. **Team & ecosystem fit** – If your organization runs .NET (BizTalk/SQL Server/Azure DevOps), ASP.NET reduces cognitive and operational load versus introducing a parallel Spring/JDBC stack.
7. **Cross‑platform** – Runs on Linux/Windows/containers just like Spring; you keep portability without splitting stacks.

> The original Java snippet is fine as a sketch, but it: (a) reads then updates (race risk), (b) publishes inline (possible lost events), (c) mixes concerns in a controller, and (d) returns plain strings without contracts. The .NET solution fixes all of that.

---

## Architecture

**Write path**
1. API receives request.
2. **Atomic SQL update** (`UPDATE ... WHERE balance >= @amount`) prevents overdrafts and races.
3. Append immutable **LedgerEntry**.
4. Insert an **Outbox** row in the **same transaction**.

**Publish path**
- Background **OutboxDispatcher** reads `Pending` rows and publishes to **SNS FIFO** with:
  - `MessageGroupId = accountId` (per‑account ordering)
  - `MessageDeduplicationId = outboxId` (exactly‑once semantics)
- Marks rows **Sent** (or retries/parks as **Dead** after max attempts).

**Idempotency**
- `(AccountId, IdempotencyKey)` unique index.
- Retries return the original result, not a double debit.

---

## Key improvements

- **Correctness**
  - Single‑statement conditional debit avoids read‑then‑write race conditions.
  - Immutable **LedgerEntries** preserve history; **Accounts.RunningBalance** provides fast reads.
- **Reliability / Exactly‑once**
  - **Transactional Outbox**: DB changes + event emission cannot diverge; safe retries.
  - **SNS FIFO**: ordered, deduplicated events per account.
- **API & Contracts**
  - Structured DTOs with examples; RFC7807 ProblemDetails for errors (`400` invalid input, `409` insufficient funds).
- **Idempotency**
  - `Idempotency-Key` header (GUID) with unique index → safe client retries.
- **Observability & Operability**
  - Health checks (`/healthz`, `/readyz`) for SQL + SNS.
  - Log correlation and account context (PII‑safe).
- **Testability**
  - **Integration tests** spin real SQL Server + LocalStack SNS/SQS via Testcontainers and exercise the full path (DB, outbox, publish, queue receive).
- **Maintainability**
  - Clean seams: Controller → Service → DbContext; background publisher isolated.
  - Config‑driven (`appsettings.json`) for connection strings, AWS region/topic.
- **Governance & Audit**
  - Ledger is the audit trail; Outbox captures event history and delivery state.
- **Portability & Cost**
  - Runs in containers or Windows services; simple infra; efficient retries.

---

## Project structure

```
src/BankApi
  ├─ Controllers/BankAccountController.cs
  ├─ Contracts/ (WithdrawRequest/Response DTOs, Swagger examples)
  ├─ Domain/ (Account, LedgerEntry, OutboxMessage)
  ├─ Data/BankDbContext.cs
  ├─ Services/ (IWithdrawalService, WithdrawalService)
  ├─ Background/OutboxDispatcher.cs
  ├─ Health/ (SnsHealthCheck, InsufficientFundsException)
  ├─ Program.cs, appsettings.json
tests/BankApi.Tests
  ├─ Containers/ (SQL + LocalStack fixtures)
  ├─ Integration/WithdrawalIntegrationTests.cs
db/schema.sql  (tables + indexes)
```

---

## Prerequisites

- **.NET 8 SDK**
- **SQL Server** (Developer/Express/Container) and a connection string in `appsettings.json`
- **Docker** (to run the integration tests)
- **AWS credentials** for a real SNS topic **or** LocalStack for tests

---

## Getting started

### 1) Configure DB & AWS
- `appsettings.json` → `ConnectionStrings:BankDb` (SQL Server)
- `AWS:Region`, `Sns:TopicArn` (real ARN for dev/prod; LocalStack ARN in tests)

### 2) Create schema & seeds
```bash
sqlcmd -S . -d BankDb -i db/schema.sql
```
Optionally apply the seed script you use for local testing.

### 3) Run API
```bash
dotnet run --project src/BankApi
```
- Swagger UI at **https://localhost:<port>/** (or `/swagger` if configured)

### 4) Run tests (Docker required)
```bash
dotnet test tests/BankApi.Tests
```
- Brings up SQL Server & LocalStack, applies schema, seeds an account, performs withdrawals, publishes SNS, and asserts SQS delivery.

---

## API

### `POST /v1/bank/withdraw`

**Headers**
- `Idempotency-Key: <guid>` (optional; server will generate if omitted)

**Request**
```json
{ "accountId": 123456, "amount": 150.00, "currency": "ZAR" }
```

**Responses**
- `200 OK`
  ```json
  { "transactionId": "123456-42", "accountId": 123456, "newBalance": 850.00, "status": "SUCCESS" }
  ```
- `400 Bad Request` – invalid amount
- `409 Conflict` – insufficient funds

---

## Data model

- `Accounts(AccountId PK, Currency, RunningBalance, RowVersion)`
- `LedgerEntries(LedgerEntryId PK, AccountId FK, Amount, Currency, OccurredAtUtc, IdempotencyKey, UQ(AccountId, IdempotencyKey))`
- `Outbox(OutboxMessageId PK, AggregateType, AggregateId, EventType, PayloadJson, CreatedAtUtc, PublishedAtUtc, PublishAttempts, Status, IX(Status, CreatedAtUtc))`

> EF Core maps `OutboxMessage` → **dbo.Outbox** explicitly to match the schema. If you see “Invalid object name 'OutboxMessages'”, ensure the `ToTable("Outbox")` mapping exists in `BankDbContext`.

---

## Troubleshooting

- **`ERR_EMPTY_RESPONSE` at `/swagger`** → likely hitting HTTPS with HTTP. Open **https://localhost:<port>/** or set `RoutePrefix = "swagger"` and browse **https://localhost:<port>/swagger**.
- **`EnableAnnotations` missing** → add `Swashbuckle.AspNetCore.Annotations` and `using Swashbuckle.AspNetCore.Annotations;`.
- **`AddDbContextCheck` missing** → add `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` or register a custom `IHealthCheck`.
- **`Invalid object name 'OutboxMessages'`** → map with `.ToTable("Outbox")` or rename the SQL table.

---

## Out of scope

Security hardening (authN/authZ, KMS keys, PII policy) is not implemented here; configuration points are present to add these later.

---

## License

Internal technical assessment artifact. Adapt freely within your organization.
