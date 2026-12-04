# VaultPay — Backend Development Guide

**Digital Wallet & Transaction System**  
Difficulty: 9/10 · Duration: 6–10 weeks (part-time) · Stack: .NET 11

You own the coding. Use this file as your roadmap, folder map, and technical checklist. Ask for help when you hit a module or pattern.

---

## Table of contents

1. [What you are building](#1-what-you-are-building)
2. [Architecture decisions](#2-architecture-decisions)
3. [Technology stack](#3-technology-stack)
4. [Prerequisites](#4-prerequisites)
5. [From scratch — set up .NET 11](#5-from-scratch--set-up-net-11)
6. [Solution & folder structure](#6-solution--folder-structure)
7. [Scaffold the entire solution (CLI)](#7-scaffold-the-entire-solution-cli)
8. [Project responsibilities](#8-project-responsibilities)
9. [Domain modules (bounded contexts)](#9-domain-modules-bounded-contexts)
10. [Core technical concepts](#10-core-technical-concepts)
11. [NuGet packages by project](#11-nuget-packages-by-project)
12. [Docker Compose (infrastructure)](#12-docker-compose-infrastructure)
13. [Configuration skeleton](#13-configuration-skeleton)
14. [API surface (high level)](#14-api-surface-high-level)
15. [Development phases](#15-development-phases)
16. [Testing strategy](#16-testing-strategy)
17. [Load testing targets](#17-load-testing-targets)
18. [When to ask for help](#18-when-to-ask-for-help)
19. [Useful commands cheat sheet](#19-useful-commands-cheat-sheet)

---

## 1. What you are building

VaultPay is a **digital banking / payment backend** with **simulated funds** (no real PSP initially).

| Module | Features |
|--------|----------|
| Authentication | JWT, refresh tokens, RBAC, 2FA |
| Wallet management | Multiple wallets, balances, freeze/unfreeze |
| Transactions | Deposits, withdrawals, transfers |
| Ledger | Double-entry accounting, immutable records |
| Concurrency | Prevent double spending / race conditions |
| Notifications | Email + real-time (SignalR) |
| Fraud detection | Suspicious activity, limits |
| Administration | User management, monitoring |
| Reporting | Statements, financial summaries |
| Audit logging | Sensitive operation trails |
| Scheduled payments | Recurring + future dated |
| Multi-currency | Conversion + exchange rates |

---

## 2. Architecture decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Shape | **Modular monolith** | Learn domain boundaries without microservice ops tax |
| Style | **Clean Architecture + Vertical Slices per module** | Clear layers + feature cohesion |
| Domain | **DDD** (aggregates, value objects, domain events) | Financial correctness |
| Reads/Writes | **CQRS** (commands vs queries) | EF for writes; Dapper for heavy reports |
| Messaging | **RabbitMQ + Transactional Outbox/Inbox** | Reliable events under failure |
| Cache / limits | **Redis** | Balance cache, rate limits, 2FA codes |
| Real-time | **SignalR** | In-app notifications |
| Workers | **Background workers** (same solution) | Consume queues, schedules, outbox |

Do **not** start with microservices. Extract later if you want.

```
┌─────────────────────────────────────────────────────────────┐
│                     VaultPay.Api (HTTP + SignalR)           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ Identity     │ Wallets      │ Ledger       │ Notifications  │
│ Transactions │ Fraud        │ Admin        │ Reporting      │
│ Schedules    │ Audit        │ Rates        │ …              │
├─────────────────────────────────────────────────────────────┤
│ Application (CQRS handlers, validators, outbox writers)     │
├─────────────────────────────────────────────────────────────┤
│ Domain (entities, VOs, domain events, invariants)           │
├─────────────────────────────────────────────────────────────┤
│ Infrastructure (EF, Dapper, Redis, RabbitMQ, Email, etc.)   │
├─────────────────────────────────────────────────────────────┤
│ Workers (outbox dispatcher, consumers, schedulers)          │
└─────────────────────────────────────────────────────────────┘
         │              │              │              │
    PostgreSQL        Redis        RabbitMQ      SMTP (dev)
```

---

## 3. Technology stack

| Technology | Purpose |
|------------|---------|
| C# / .NET 11 | Runtime & language |
| ASP.NET Core Web API | REST APIs |
| PostgreSQL | Source of truth for money |
| EF Core | ORM (writes, migrations) |
| Dapper | Fast reporting queries |
| RabbitMQ | Async event processing |
| Redis | Cache + rate limiting |
| SignalR | Real-time notifications |
| FluentValidation | Request validation |
| Serilog | Structured logging |
| OpenTelemetry | Distributed tracing |
| Prometheus + Grafana | Metrics + dashboards |
| Docker Compose | Local infra |
| xUnit + Testcontainers | Unit + integration tests |
| k6 or NBomber | Load tests |
| GitHub Actions | CI/CD |

---

## 4. Prerequisites

Install on Windows:

1. **[.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0)** (you already have `11.0.100`)
2. **Docker Desktop** (PostgreSQL, Redis, RabbitMQ, Prometheus, Grafana)
3. **IDE**: Visual Studio 2026 **or** VS Code / Cursor + C# Dev Kit
4. **Git**
5. Optional: **k6** or NBomber for load tests later

Verify:

```powershell
dotnet --version
# expect 11.x.x

docker --version
dotnet new list
```

---

## 5. From scratch — set up .NET 11

### 5.1 Create root folder

```powershell
cd "e:\dot_net e-wallet project"
mkdir VaultPay
cd VaultPay
```

### 5.2 Create solution

```powershell
dotnet new sln -n VaultPay
dotnet new gitignore
dotnet new editorconfig
```

SDK pin (match installed SDK):

```powershell
dotnet new globaljson --sdk-version 11.0.100 --roll-forward latestFeature
```

(Adjust `sdk-version` to whatever `dotnet --list-sdks` shows.)

### 5.3 Create projects

```powershell
# API host
dotnet new webapi -n VaultPay.Api -o src/VaultPay.Api --framework net11.0 --use-controllers false

# Worker host (background processing)
dotnet new worker -n VaultPay.Workers -o src/VaultPay.Workers --framework net11.0

# Layers
dotnet new classlib -n VaultPay.Domain -o src/VaultPay.Domain --framework net11.0
dotnet new classlib -n VaultPay.Application -o src/VaultPay.Application --framework net11.0
dotnet new classlib -n VaultPay.Infrastructure -o src/VaultPay.Infrastructure --framework net11.0
dotnet new classlib -n VaultPay.SharedKernel -o src/VaultPay.SharedKernel --framework net11.0
dotnet new classlib -n VaultPay.Contracts -o src/VaultPay.Contracts --framework net11.0

# Tests
dotnet new xunit -n VaultPay.UnitTests -o tests/VaultPay.UnitTests --framework net11.0
dotnet new xunit -n VaultPay.IntegrationTests -o tests/VaultPay.IntegrationTests --framework net11.0
dotnet new xunit -n VaultPay.ArchitectureTests -o tests/VaultPay.ArchitectureTests --framework net11.0
```

> If `webapi` prompts about OpenAPI / controllers: prefer **minimal APIs or controllers**—either works. Controllers are fine for a large modular API; keep endpoints thin.

### 5.4 Add projects to solution

```powershell
dotnet sln VaultPay.sln add `
  src/VaultPay.Api/VaultPay.Api.csproj `
  src/VaultPay.Workers/VaultPay.Workers.csproj `
  src/VaultPay.Domain/VaultPay.Domain.csproj `
  src/VaultPay.Application/VaultPay.Application.csproj `
  src/VaultPay.Infrastructure/VaultPay.Infrastructure.csproj `
  src/VaultPay.SharedKernel/VaultPay.SharedKernel.csproj `
  src/VaultPay.Contracts/VaultPay.Contracts.csproj `
  tests/VaultPay.UnitTests/VaultPay.UnitTests.csproj `
  tests/VaultPay.IntegrationTests/VaultPay.IntegrationTests.csproj `
  tests/VaultPay.ArchitectureTests/VaultPay.ArchitectureTests.csproj
```

### 5.5 Project references (dependency rule)

```
Api ──────────► Application ──► Domain ──► SharedKernel
 │                  │
 │                  ▼
 └──────────► Infrastructure ──► Application
                    │
Workers ────────────┘

Contracts ← referenced by Api / Application (DTOs, events schemas)
Tests → whatever they need
```

```powershell
dotnet add src/VaultPay.Domain/VaultPay.Domain.csproj reference src/VaultPay.SharedKernel/VaultPay.SharedKernel.csproj
dotnet add src/VaultPay.Application/VaultPay.Application.csproj reference src/VaultPay.Domain/VaultPay.Domain.csproj
dotnet add src/VaultPay.Application/VaultPay.Application.csproj reference src/VaultPay.Contracts/VaultPay.Contracts.csproj
dotnet add src/VaultPay.Infrastructure/VaultPay.Infrastructure.csproj reference src/VaultPay.Application/VaultPay.Application.csproj
dotnet add src/VaultPay.Api/VaultPay.Api.csproj reference src/VaultPay.Application/VaultPay.Application.csproj
dotnet add src/VaultPay.Api/VaultPay.Api.csproj reference src/VaultPay.Infrastructure/VaultPay.Infrastructure.csproj
dotnet add src/VaultPay.Workers/VaultPay.Workers.csproj reference src/VaultPay.Infrastructure/VaultPay.Infrastructure.csproj
dotnet add src/VaultPay.Workers/VaultPay.Workers.csproj reference src/VaultPay.Application/VaultPay.Application.csproj

dotnet add tests/VaultPay.UnitTests/VaultPay.UnitTests.csproj reference src/VaultPay.Domain/VaultPay.Domain.csproj
dotnet add tests/VaultPay.UnitTests/VaultPay.UnitTests.csproj reference src/VaultPay.Application/VaultPay.Application.csproj
dotnet add tests/VaultPay.IntegrationTests/VaultPay.IntegrationTests.csproj reference src/VaultPay.Api/VaultPay.Api.csproj
dotnet add tests/VaultPay.ArchitectureTests/VaultPay.ArchitectureTests.csproj reference src/VaultPay.Api/VaultPay.Api.csproj
```

**Rule:** Domain has **zero** EF/Redis/RabbitMQ packages. Infrastructure implements interfaces defined in Application/Domain.

### 5.6 First build

```powershell
dotnet build
dotnet run --project src/VaultPay.Api
```

Open Swagger / OpenAPI when the template exposes it. Confirm the empty API boots before adding features.

---

## 6. Solution & folder structure

Create folders as you go; this is the **target tree** for the backend.

```text
VaultPay/
├── VaultPay.sln
├── global.json
├── .editorconfig
├── .gitignore
├── Directory.Build.props              # shared MSBuild props (net11.0, nullable, etc.)
├── Directory.Packages.props            # optional Central Package Management
├── docker-compose.yml
├── docker-compose.override.yml
├── .env.example
├── README.md
├── VaultPay-Backend-Guide.md           # this file
│
├── src/
│   ├── VaultPay.Api/
│   │   ├── VaultPay.Api.csproj
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   ├── appsettings.Development.json
│   │   ├── Dockerfile
│   │   ├── Endpoints/                  # or Controllers/
│   │   │   ├── AuthEndpoints.cs
│   │   │   ├── WalletEndpoints.cs
│   │   │   ├── TransactionEndpoints.cs
│   │   │   ├── AdminEndpoints.cs
│   │   │   ├── ReportEndpoints.cs
│   │   │   └── HealthEndpoints.cs
│   │   ├── Hubs/
│   │   │   └── NotificationHub.cs
│   │   ├── Middleware/
│   │   │   ├── ExceptionHandlingMiddleware.cs
│   │   │   ├── CorrelationIdMiddleware.cs
│   │   │   └── IdempotencyMiddleware.cs
│   │   └── Extensions/
│   │       ├── AuthExtensions.cs
│   │       ├── ObservabilityExtensions.cs
│   │       └── SwaggerExtensions.cs
│   │
│   ├── VaultPay.Workers/
│   │   ├── VaultPay.Workers.csproj
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   ├── Dockerfile
│   │   ├── Outbox/
│   │   │   └── OutboxDispatcherWorker.cs
│   │   ├── Consumers/
│   │   │   ├── TransactionCompletedConsumer.cs
│   │   │   ├── SuspiciousTransactionConsumer.cs
│   │   │   ├── NotificationConsumer.cs
│   │   │   └── DeadLetterConsumer.cs
│   │   └── Schedulers/
│   │       ├── RecurringPaymentWorker.cs
│   │       └── ExchangeRateSyncWorker.cs
│   │
│   ├── VaultPay.SharedKernel/
│   │   ├── VaultPay.SharedKernel.csproj
│   │   ├── Results/
│   │   │   ├── Result.cs
│   │   │   ├── Error.cs
│   │   │   └── ErrorCodes.cs
│   │   ├── Primitives/
│   │   │   ├── Entity.cs
│   │   │   ├── AggregateRoot.cs
│   │   │   ├── ValueObject.cs
│   │   │   ├── DomainEvent.cs
│   │   │   └── IDomainEvent.cs
│   │   ├── Guards/
│   │   │   └── Ensure.cs
│   │   └── Time/
│   │       └── IClock.cs
│   │
│   ├── VaultPay.Contracts/
│   │   ├── VaultPay.Contracts.csproj
│   │   ├── Events/                     # integration event contracts
│   │   │   ├── WalletCreatedEvent.cs
│   │   │   ├── TransactionCompletedEvent.cs
│   │   │   ├── PaymentFailedEvent.cs
│   │   │   └── SuspiciousTransactionDetectedEvent.cs
│   │   └── Dtos/                       # shared API/event shapes if needed
│   │
│   ├── VaultPay.Domain/
│   │   ├── VaultPay.Domain.csproj
│   │   ├── Identity/
│   │   │   ├── Entities/
│   │   │   │   ├── User.cs
│   │   │   │   ├── Role.cs
│   │   │   │   ├── RefreshToken.cs
│   │   │   │   └── TwoFactorChallenge.cs
│   │   │   ├── Enums/
│   │   │   │   └── UserStatus.cs
│   │   │   └── Events/
│   │   │       └── UserRegisteredDomainEvent.cs
│   │   ├── Wallets/
│   │   │   ├── Entities/
│   │   │   │   └── Wallet.cs
│   │   │   ├── ValueObjects/
│   │   │   │   ├── Money.cs
│   │   │   │   └── Currency.cs
│   │   │   ├── Enums/
│   │   │   │   └── WalletStatus.cs      # Active, Frozen, Closed
│   │   │   └── Events/
│   │   │       ├── WalletCreatedDomainEvent.cs
│   │   │       ├── WalletFrozenDomainEvent.cs
│   │   │       └── BalanceChangedDomainEvent.cs
│   │   ├── Ledger/
│   │   │   ├── Entities/
│   │   │   │   ├── JournalEntry.cs       # header
│   │   │   │   └── LedgerLine.cs         # debit/credit lines
│   │   │   ├── Enums/
│   │   │   │   └── EntryType.cs          # Debit, Credit
│   │   │   └── Services/
│   │   │       └── DoubleEntryBookkeeper.cs  # domain service
│   │   ├── Transactions/
│   │   │   ├── Entities/
│   │   │   │   └── Transaction.cs
│   │   │   ├── Enums/
│   │   │   │   ├── TransactionType.cs    # Deposit, Withdrawal, Transfer
│   │   │   │   └── TransactionStatus.cs  # Pending, Completed, Failed, Reversed
│   │   │   ├── States/                   # State Pattern
│   │   │   │   ├── ITransactionState.cs
│   │   │   │   ├── PendingState.cs
│   │   │   │   ├── CompletedState.cs
│   │   │   │   └── FailedState.cs
│   │   │   └── Events/
│   │   │       ├── TransactionCompletedDomainEvent.cs
│   │   │       └── PaymentFailedDomainEvent.cs
│   │   ├── Fraud/
│   │   │   ├── Entities/
│   │   │   │   └── FraudAlert.cs
│   │   │   ├── Strategies/               # Strategy Pattern
│   │   │   │   ├── IFraudRule.cs
│   │   │   │   ├── VelocityRule.cs
│   │   │   │   ├── AmountLimitRule.cs
│   │   │   │   └── GeoAnomalyRule.cs
│   │   │   └── Events/
│   │   │       └── SuspiciousTransactionDetectedDomainEvent.cs
│   │   ├── Schedules/
│   │   │   ├── Entities/
│   │   │   │   └── ScheduledPayment.cs
│   │   │   └── Enums/
│   │   │       └── ScheduleStatus.cs
│   │   ├── Rates/
│   │   │   ├── Entities/
│   │   │   │   └── ExchangeRate.cs
│   │   │   └── Services/
│   │   │       └── CurrencyConverter.cs
│   │   ├── Notifications/
│   │   │   └── Entities/
│   │   │       └── Notification.cs
│   │   └── Audit/
│   │       └── Entities/
│   │           └── AuditLog.cs
│   │
│   ├── VaultPay.Application/
│   │   ├── VaultPay.Application.csproj
│   │   ├── DependencyInjection.cs
│   │   ├── Abstractions/
│   │   │   ├── Messaging/
│   │   │   │   ├── ICommand.cs
│   │   │   │   ├── ICommandHandler.cs
│   │   │   │   ├── IQuery.cs
│   │   │   │   ├── IQueryHandler.cs
│   │   │   │   └── IEventBus.cs
│   │   │   ├── Persistence/
│   │   │   │   ├── IUnitOfWork.cs
│   │   │   │   ├── IOutboxStore.cs
│   │   │   │   └── IIdempotencyStore.cs
│   │   │   ├── Identity/
│   │   │   │   ├── IJwtTokenService.cs
│   │   │   │   └── ICurrentUser.cs
│   │   │   ├── Caching/
│   │   │   │   └── ICacheService.cs
│   │   │   └── Time/
│   │   │       └── IClock.cs
│   │   ├── Common/
│   │   │   ├── Behaviors/                 # pipeline: validation, logging
│   │   │   ├── Exceptions/
│   │   │   └── Mappings/
│   │   ├── Identity/
│   │   │   ├── Commands/
│   │   │   │   ├── RegisterUser/
│   │   │   │   ├── Login/
│   │   │   │   ├── RefreshToken/
│   │   │   │   ├── Enable2Fa/
│   │   │   │   └── Verify2Fa/
│   │   │   └── Queries/
│   │   │       └── GetCurrentUser/
│   │   ├── Wallets/
│   │   │   ├── Commands/
│   │   │   │   ├── CreateWallet/
│   │   │   │   ├── FreezeWallet/
│   │   │   │   └── UnfreezeWallet/
│   │   │   └── Queries/
│   │   │       ├── GetWalletById/
│   │   │       └── GetUserWallets/
│   │   ├── Transactions/
│   │   │   ├── Commands/
│   │   │   │   ├── Deposit/
│   │   │   │   ├── Withdraw/
│   │   │   │   └── Transfer/             # idempotency key here
│   │   │   └── Queries/
│   │   │       └── GetTransactionById/
│   │   ├── Ledger/
│   │   │   └── Queries/
│   │   │       └── GetLedgerForWallet/
│   │   ├── Fraud/
│   │   │   └── Commands/
│   │   │       └── EvaluateTransaction/
│   │   ├── Schedules/
│   │   │   ├── Commands/
│   │   │   │   ├── CreateScheduledPayment/
│   │   │   │   └── CancelScheduledPayment/
│   │   │   └── Queries/
│   │   │       └── ListScheduledPayments/
│   │   ├── Admin/
│   │   │   ├── Commands/
│   │   │   │   ├── LockUser/
│   │   │   │   └── AdjustLimits/
│   │   │   └── Queries/
│   │   │       └── SearchTransactions/
│   │   ├── Reporting/
│   │   │   └── Queries/
│   │   │       ├── GetStatement/
│   │   │       └── GetFinancialSummary/
│   │   ├── Notifications/
│   │   │   └── Commands/
│   │   │       └── MarkNotificationRead/
│   │   └── Audit/
│   │       └── Queries/
│   │           └── GetAuditTrail/
│   │
│   └── VaultPay.Infrastructure/
│       ├── VaultPay.Infrastructure.csproj
│       ├── DependencyInjection.cs
│       ├── Persistence/
│       │   ├── AppDbContext.cs
│       │   ├── Configurations/           # EF Fluent API per entity
│       │   │   ├── UserConfiguration.cs
│       │   │   ├── WalletConfiguration.cs
│       │   │   ├── TransactionConfiguration.cs
│       │   │   ├── JournalEntryConfiguration.cs
│       │   │   ├── LedgerLineConfiguration.cs
│       │   │   ├── OutboxMessageConfiguration.cs
│       │   │   ├── InboxMessageConfiguration.cs
│       │   │   └── IdempotencyKeyConfiguration.cs
│       │   ├── Migrations/
│       │   ├── Repositories/
│       │   │   ├── WalletRepository.cs
│       │   │   ├── TransactionRepository.cs
│       │   │   └── UserRepository.cs
│       │   ├── Outbox/
│       │   │   ├── OutboxMessage.cs
│       │   │   └── OutboxStore.cs
│       │   ├── Inbox/
│       │   │   ├── InboxMessage.cs
│       │   │   └── InboxStore.cs
│       │   ├── Idempotency/
│       │   │   ├── IdempotencyRecord.cs
│       │   │   └── IdempotencyStore.cs
│       │   └── UnitOfWork.cs
│       ├── Reporting/
│       │   └── Dapper/
│       │   │   ├── DapperConnectionFactory.cs
│       │   │   ├── StatementQueries.cs
│       │   │   └── SummaryQueries.cs
│       ├── Messaging/
│       │   ├── RabbitMq/
│       │   │   ├── RabbitMqConnection.cs
│       │   │   ├── EventPublisher.cs
│       │   │   └── ConsumerBase.cs
│       │   └── Resilience/
│       │       ├── RetryPolicies.cs
│       │       └── CircuitBreakerPolicies.cs
│       ├── Caching/
│       │   └── RedisCacheService.cs
│       ├── Identity/
│       │   ├── JwtTokenService.cs
│       │   ├── PasswordHasher.cs
│       │   └── TotpService.cs            # 2FA
│       ├── Email/
│       │   ├── IEmailSender.cs
│       │   └── SmtpEmailSender.cs
│       ├── RateLimiting/
│       │   └── RedisRateLimiter.cs
│       ├── Observability/
│       │   ├── SerilogSetup.cs
│       │   └── OpenTelemetrySetup.cs
│       └── Time/
│           └── SystemClock.cs
│
├── tests/
│   ├── VaultPay.UnitTests/
│   │   ├── Domain/
│   │   │   ├── MoneyTests.cs
│   │   │   ├── WalletTests.cs
│   │   │   └── DoubleEntryTests.cs
│   │   └── Application/
│   │       └── TransferHandlerTests.cs
│   ├── VaultPay.IntegrationTests/
│   │   ├── Fixtures/
│   │   │   └── PostgresFixture.cs        # Testcontainers
│   │   ├── Auth/
│   │   ├── Wallets/
│   │   ├── Transfers/
│   │   │   ├── ConcurrentWithdrawTests.cs
│   │   │   └── IdempotentTransferTests.cs
│   │   └── Ledger/
│   │       └── LedgerBalanceInvariantTests.cs
│   └── VaultPay.ArchitectureTests/
│       └── LayerDependencyTests.cs       # NetArchTest / similar
│
├── deploy/
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   └── provisioning/
│   └── rabbitmq/
│       └── definitions.json              # optional
│
└── loadtests/
    ├── k6/
    │   ├── transfer.js
    │   ├── balance-lookup.js
    │   ├── idempotency-storm.js
    │   └── concurrent-withdraw.js
    └── README.md
```

Each vertical slice under Application typically looks like:

```text
Transfer/
├── TransferCommand.cs
├── TransferCommandValidator.cs         # FluentValidation
├── TransferCommandHandler.cs
└── TransferResult.cs
```

---

## 7. Scaffold the entire solution (CLI)

Run from `VaultPay/` after section 5. Create empty folders with PowerShell if you like:

```powershell
$dirs = @(
  "src/VaultPay.Api/Endpoints",
  "src/VaultPay.Api/Hubs",
  "src/VaultPay.Api/Middleware",
  "src/VaultPay.Api/Extensions",
  "src/VaultPay.Workers/Outbox",
  "src/VaultPay.Workers/Consumers",
  "src/VaultPay.Workers/Schedulers",
  "src/VaultPay.SharedKernel/Results",
  "src/VaultPay.SharedKernel/Primitives",
  "src/VaultPay.Domain/Identity/Entities",
  "src/VaultPay.Domain/Wallets/Entities",
  "src/VaultPay.Domain/Wallets/ValueObjects",
  "src/VaultPay.Domain/Ledger/Entities",
  "src/VaultPay.Domain/Transactions/Entities",
  "src/VaultPay.Domain/Fraud/Strategies",
  "src/VaultPay.Application/Abstractions/Messaging",
  "src/VaultPay.Application/Transactions/Commands/Transfer",
  "src/VaultPay.Infrastructure/Persistence/Configurations",
  "src/VaultPay.Infrastructure/Messaging/RabbitMq",
  "deploy/prometheus",
  "deploy/grafana",
  "loadtests/k6"
)
$dirs | ForEach-Object { New-Item -ItemType Directory -Force -Path $_ | Out-Null }
```

Suggested `Directory.Build.props`:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

---

## 8. Project responsibilities

| Project | Responsibility |
|---------|----------------|
| **Api** | HTTP, auth middleware, SignalR hub, maps requests → commands/queries |
| **Workers** | Outbox publisher, RabbitMQ consumers, scheduled jobs |
| **Application** | Use cases (CQRS), validation, orchestration, ports (interfaces) |
| **Domain** | Business rules, aggregates, invariants, domain events |
| **Infrastructure** | EF, Dapper, Redis, RabbitMQ, JWT, email, clock |
| **SharedKernel** | Result, Entity base, ValueObject, common primitives |
| **Contracts** | Integration event payloads (stable shapes for messaging) |

---

## 9. Domain modules (bounded contexts)

Implement in this order (dependencies flow downward):

```
1. SharedKernel + Identity
2. Wallets + Money/Currency
3. Ledger (double-entry)
4. Transactions (deposit/withdraw/transfer) + concurrency + idempotency
5. Outbox + RabbitMQ + Workers
6. Notifications (email + SignalR)
7. Fraud rules
8. Audit + Admin
9. Reporting (Dapper)
10. Scheduled payments
11. Multi-currency / FX
12. Observability + load tests + CI
```

### Suggested aggregate roots

| Aggregate | Invariants (examples) |
|-----------|------------------------|
| `User` | Unique email; roles assigned; 2FA secrets never logged |
| `Wallet` | Balance ≥ 0; frozen wallet rejects debits; currency immutable after create |
| `Transaction` | Valid state transitions only; amount > 0 |
| `JournalEntry` | Sum(debits) == Sum(credits); lines ≥ 2; immutable after post |
| `ScheduledPayment` | Next run in future; cancel only if not completed |

---

## 10. Core technical concepts

Build these deliberately — they are the project’s “stand out” features.

### 10.1 Double-entry ledger

Every money movement posts a **journal entry** with balanced lines.

Example: A transfers $200 to B:

| Account | Debit | Credit |
|---------|------:|-------:|
| Wallet A | 200 | |
| Wallet B | | 200 |

**Invariant:** total system liability before = after (for internal transfers).  
Never update balances without posting ledger lines in the **same DB transaction**.

### 10.2 Concurrency (no double spend)

Scenario: balance $100; two withdrawals of $80 at once → **only one** succeeds.

Approaches to learn and combine:

1. **PostgreSQL row-level lock**: `SELECT … FOR UPDATE` on wallet row inside a transaction  
2. **Optimistic concurrency**: `xmin` / EF `RowVersion` (`bytea` / `uint` version column)  
3. **Atomic update**: `UPDATE wallets SET balance = balance - @amount WHERE id = @id AND balance >= @amount`  
4. Proper **isolation level** (usually `Read Committed` + row locks is enough if you model carefully)

Integration test this with parallel `Task`s / k6.

### 10.3 Idempotency

Client sends header: `Idempotency-Key: <uuid>`.

- Store key + request hash + response in DB with **UNIQUE** constraint  
- Same key + same body → return saved response  
- Same key + different body → `409 Conflict`  
- Unique constraint also protects against concurrent duplicates

### 10.4 Transactional Outbox

```
Begin DB transaction
  → mutate wallets / ledger / transaction rows
  → insert OutboxMessage (same connection/transaction)
Commit
Worker later:
  → read pending outbox rows
  → publish to RabbitMQ
  → mark processed
```

If RabbitMQ is down, **business data still commits**; events catch up later.

### 10.5 Inbox (idempotent consumers)

Consumers record `MessageId` before side effects (or in same transaction as side effects). Duplicate deliveries become no-ops.

### 10.6 Event-driven flow (examples)

| Event | Typical consumers |
|-------|-------------------|
| `WalletCreated` | Audit, welcome email |
| `TransactionCompleted` | Notification, fraud evaluate, cache invalidate |
| `PaymentFailed` | Notify user, audit |
| `SuspiciousTransactionDetected` | Freeze wallet?, alert admin, email |

### 10.7 Resilience

- Retry + exponential backoff (Polly)  
- Circuit breaker around RabbitMQ / SMTP  
- Dead-letter queues (DLQ)  
- Idempotent consumers (Inbox)  
- Timeouts on external I/O  

### 10.8 Design patterns checklist

| Pattern | Where |
|---------|--------|
| Clean / Vertical Slice | Solution layout + Application folders |
| DDD | Domain aggregates & VOs |
| CQRS | Commands vs Queries |
| Outbox / Inbox | Infrastructure + Workers |
| Strategy | Fraud rules |
| State | Transaction lifecycle |
| DI | `Program.cs` + `DependencyInjection.cs` |
| Result | SharedKernel `Result` / `Error` |
| Domain Events | Raised on aggregates → mapped to outbox |

---

## 11. NuGet packages by project

Add versions compatible with **.NET 11** (prefer `11.0.*` for Microsoft packages).

### VaultPay.Api

```powershell
dotnet add src/VaultPay.Api package Serilog.AspNetCore
dotnet add src/VaultPay.Api package Swashbuckle.AspNetCore
dotnet add src/VaultPay.Api package AspNetCore.HealthChecks.NpgSql
dotnet add src/VaultPay.Api package AspNetCore.HealthChecks.Redis
dotnet add src/VaultPay.Api package AspNetCore.HealthChecks.Rabbitmq
dotnet add src/VaultPay.Api package OpenTelemetry.Extensions.Hosting
dotnet add src/VaultPay.Api package OpenTelemetry.Instrumentation.AspNetCore
dotnet add src/VaultPay.Api package prometheus-net.AspNetCore
```

### VaultPay.Application

```powershell
dotnet add src/VaultPay.Application package FluentValidation
dotnet add src/VaultPay.Application package FluentValidation.DependencyInjectionExtensions
dotnet add src/VaultPay.Application package Microsoft.Extensions.DependencyInjection.Abstractions
# MediatR optional — or hand-rolled ICommandHandler dispatcher
dotnet add src/VaultPay.Application package MediatR
```

### VaultPay.Infrastructure

```powershell
dotnet add src/VaultPay.Infrastructure package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add src/VaultPay.Infrastructure package Microsoft.EntityFrameworkCore.Design
dotnet add src/VaultPay.Infrastructure package Dapper
dotnet add src/VaultPay.Infrastructure package StackExchange.Redis
dotnet add src/VaultPay.Infrastructure package RabbitMQ.Client
dotnet add src/VaultPay.Infrastructure package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add src/VaultPay.Infrastructure package System.IdentityModel.Tokens.Jwt
dotnet add src/VaultPay.Infrastructure package Polly
dotnet add src/VaultPay.Infrastructure package Serilog
dotnet add src/VaultPay.Infrastructure package Otp.NET
```

### VaultPay.Workers

Same messaging/EF packages as needed via Infrastructure reference; add hosting packages if missing.

### Tests

```powershell
dotnet add tests/VaultPay.UnitTests package FluentAssertions
dotnet add tests/VaultPay.UnitTests package NSubstitute
dotnet add tests/VaultPay.IntegrationTests package Testcontainers.PostgreSql
dotnet add tests/VaultPay.IntegrationTests package Testcontainers.Redis
dotnet add tests/VaultPay.IntegrationTests package Testcontainers.RabbitMq
dotnet add tests/VaultPay.IntegrationTests package Microsoft.AspNetCore.Mvc.Testing
dotnet add tests/VaultPay.ArchitectureTests package NetArchTest.Rules
```

---

## 12. Docker Compose (infrastructure)

Create `docker-compose.yml` at repo root (sketch):

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: vaultpay
      POSTGRES_PASSWORD: vaultpay
      POSTGRES_DB: vaultpay
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: vaultpay
      RABBITMQ_DEFAULT_PASS: vaultpay

  prometheus:
    image: prom/prometheus
    volumes:
      - ./deploy/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus

volumes:
  pgdata:
```

```powershell
docker compose up -d
```

UIs: RabbitMQ http://localhost:15672 · Grafana http://localhost:3000 · Prometheus http://localhost:9090

---

## 13. Configuration skeleton

`appsettings.Development.json` (example keys only — never commit secrets):

```json
{
  "ConnectionStrings": {
    "Database": "Host=localhost;Port=5432;Database=vaultpay;Username=vaultpay;Password=vaultpay",
    "Redis": "localhost:6379"
  },
  "RabbitMq": {
    "Host": "localhost",
    "Username": "vaultpay",
    "Password": "vaultpay",
    "VHost": "/"
  },
  "Jwt": {
    "Issuer": "vaultpay",
    "Audience": "vaultpay",
    "AccessTokenMinutes": 15,
    "RefreshTokenDays": 7,
    "SigningKey": "REPLACE_WITH_LONG_RANDOM_SECRET_DEV_ONLY"
  },
  "Email": {
    "Host": "localhost",
    "Port": 1025,
    "From": "noreply@vaultpay.local"
  }
}
```

Use User Secrets for local JWT keys:

```powershell
dotnet user-secrets init --project src/VaultPay.Api
dotnet user-secrets set "Jwt:SigningKey" "your-dev-secret" --project src/VaultPay.Api
```

---

## 14. API surface (high level)

| Area | Methods (examples) |
|------|---------------------|
| Auth | `POST /api/auth/register`, `login`, `refresh`, `2fa/enable`, `2fa/verify` |
| Wallets | `POST /api/wallets`, `GET /api/wallets`, `GET /api/wallets/{id}`, `POST …/freeze`, `…/unfreeze` |
| Money | `POST /api/transactions/deposit`, `withdraw`, `transfer` (+ `Idempotency-Key`) |
| Ledger | `GET /api/wallets/{id}/ledger` |
| Schedules | `POST /api/schedules`, `GET`, `DELETE /api/schedules/{id}` |
| Reports | `GET /api/reports/statement`, `GET /api/reports/summary` |
| Admin | `GET /api/admin/users`, `GET /api/admin/transactions`, lock/unlock |
| Notifications | SignalR hub `/hubs/notifications` + REST list/read |
| Health | `GET /health`, `GET /metrics` |

Roles (RBAC): `User`, `Admin`, `Support` (adjust as needed).

---

## 15. Development phases

### Phase 0 — Skeleton (week 0–1)

- [ ] Install .NET 11 SDK + Docker  
- [ ] Create solution & project references  
- [ ] Docker Compose up  
- [ ] Serilog + health checks  
- [ ] `Result` / `Error` types  
- [ ] EF `AppDbContext` empty + first migration  

### Phase 1 — Identity

- [ ] Register / login  
- [ ] JWT access + refresh rotation  
- [ ] RBAC policies  
- [ ] 2FA (TOTP)  

### Phase 2 — Wallets + Money VO

- [ ] Create wallet(s) per user  
- [ ] `Money` + `Currency` value objects  
- [ ] Freeze / unfreeze  

### Phase 3 — Ledger + Transfers (hardest core)

- [ ] Journal entries + ledger lines  
- [ ] Deposit / withdraw / transfer  
- [ ] Row locking / optimistic concurrency  
- [ ] Idempotency keys  
- [ ] Integration tests for races & duplicates  

### Phase 4 — Outbox + messaging

- [ ] Outbox table + dispatcher worker  
- [ ] RabbitMQ publish/consume  
- [ ] Inbox + DLQ  
- [ ] Domain → integration event mapping  

### Phase 5 — Notifications + fraud

- [ ] Email sender  
- [ ] SignalR notifications  
- [ ] Fraud strategies + alerts  

### Phase 6 — Admin, audit, reporting

- [ ] Admin endpoints  
- [ ] Audit log on sensitive ops  
- [ ] Dapper statements / summaries  

### Phase 7 — Schedules + FX

- [ ] Recurring / future payments worker  
- [ ] Exchange rates + conversion  

### Phase 8 — Hardening

- [ ] OpenTelemetry + Prometheus + Grafana  
- [ ] Rate limiting (Redis)  
- [ ] Architecture tests  
- [ ] k6 load suite  
- [ ] GitHub Actions CI  

---

## 16. Testing strategy

| Layer | What to prove |
|-------|----------------|
| Unit | Money math, wallet invariants, state transitions, fraud rules |
| Integration | Real Postgres via Testcontainers; concurrent withdraw; idempotency; ledger balance |
| Architecture | Api ↛ Domain directly bypassing rules; Infrastructure not referenced by Domain |
| Load | Correctness under pressure (not just RPS) |

**Golden financial asserts**

- Duplicate financial transactions = **0**  
- Ledger inconsistencies = **0**  
- Never negative balance (unless you explicitly allow overdraft later)  

---

## 17. Load testing targets

Proposed targets (measure on your machine; adjust):

| Scenario | Target |
|----------|--------|
| Concurrent users | 1,000 |
| Transfer RPS | 100–500 |
| Balance lookup RPS | 2,000 |
| Duplicate transaction requests | 10,000 |
| Simultaneous withdrawals one wallet | 100 |
| Endurance | 60 minutes |
| Duplicate financial txs | **0** |
| Ledger inconsistencies | **0** |

Watch: throughput, p95/p99 latency, CPU, memory, DB connections, lock contention, RabbitMQ depth.

---

## 18. When to ask for help

Bring a question when you start (or get stuck on) any of these:

1. Solution/folder setup or DI wiring  
2. `Money` / double-entry model  
3. EF configurations + migrations  
4. Concurrent withdrawal design  
5. Idempotency middleware + table design  
6. Outbox dispatcher + RabbitMQ topology  
7. JWT + refresh + 2FA  
8. SignalR auth  
9. Testcontainers race tests  
10. CI pipeline / observability  

Paste: what you tried, error/output, and which phase you are in.

---

## 19. Useful commands cheat sheet

```powershell
# SDK
dotnet --info
dotnet --list-sdks

# Build / test / run
dotnet build
dotnet test
dotnet run --project src/VaultPay.Api
dotnet run --project src/VaultPay.Workers

# EF migrations (from Infrastructure, startup = Api)
dotnet ef migrations add InitialCreate `
  --project src/VaultPay.Infrastructure `
  --startup-project src/VaultPay.Api `
  --output-dir Persistence/Migrations

dotnet ef database update `
  --project src/VaultPay.Infrastructure `
  --startup-project src/VaultPay.Api

# Add package
dotnet add src/VaultPay.Infrastructure package Dapper

# Docker
docker compose up -d
docker compose logs -f postgres
docker compose down

# User secrets
dotnet user-secrets set "Jwt:SigningKey" "..." --project src/VaultPay.Api
```

Install EF tool once:

```powershell
dotnet tool install --global dotnet-ef
dotnet tool update --global dotnet-ef
```

---

## Quick start checklist (today)

1. Install .NET 11 SDK + Docker Desktop  
2. Run section **5** (create solution & projects)  
3. Run section **7** folder creation  
4. `docker compose up -d` (section **12**)  
5. Get Api to start with Serilog + `/health`  
6. Begin Phase 1 (Identity) when ready  

---

## Notes

- Simulated money only until you intentionally add a PSP.  
- Prefer **correctness** over premature microservices.  
- Every transfer path must be: **idempotent + transactional + ledger-balanced + concurrency-safe**.  

You build it. Use this guide as the map; ask when a phase needs deep implementation help.
