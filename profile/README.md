# HD Software Labs

Software studio building custom business applications.

## BWAccountancy *(in development)*

Custom double-entry accounting platform built for **Beywood LLC**, a Ukraine-based wood
products manufacturer — designed for daily use by its accounting team.

**Backend** (`BWAccountancy-api`, private) — .NET 9 Web API · Clean Architecture ·
PostgreSQL · EF Core (Code First)

- Double-entry bookkeeping engine with invoice ↔ payment reconciliation
- Cash-account management with balance safeguards
- Partner capital & profit-share tracking, payroll/work-log accruals
- Localization-ready lookup design; xUnit test suite
- Strict one-way dependency rule between layers

**Frontend** (`BWAccountancy-client`, private) — React · TypeScript · Vite

### Data model (simplified)

Hand-designed relational schema (30+ tables); design hardened through adversarial
AI-assisted reviews. Simplified core:

```mermaid
erDiagram
    Companies ||--o{ CashAccounts : "owns"
    Companies ||--o{ Projects : "runs"
    Companies ||--o{ Invoices : "issues"
    Contacts ||--o{ Invoices : "party to"
    Contacts ||--o{ CashAccounts : "personal"
    Contacts ||--o{ WorkerProfiles : "employment"
    Projects ||--o{ Projects : "sub-projects"
    Projects ||--o{ ProjectWorkerAssignments : "staffing"
    Contacts ||--o{ ProjectWorkerAssignments : "assigned"
    Invoices ||--|{ InvoiceLines : "contains"
    Items ||--o{ InvoiceLines : "line item"
    Contacts ||--o{ SellerProducts : "catalog"
    Items ||--o{ SellerProducts : "priced as"
    CashAccounts ||--o{ Transactions : "movements"
    Invoices ||--o{ Transactions : "settled by"
    Projects ||--o{ Transactions : "project cash"
    ProjectWorkerAssignments ||--o{ WorkLogs : "accruals"
    Transactions ||--o{ WorkLogs : "pays"
```

Key principle: **invoicing ≠ payment.** Debt is created by invoices, money moves only
through transactions — partial settlements, receivables/payables aging and cash-balance
reconciliation fall out of this separation naturally.

### Product screenshots *(sample data, amounts redacted)*

| Dashboard | Cash Accounts |
|---|---|
| ![Dashboard](assets/bw_dashboard.png) | ![Cash Accounts](assets/bw_kasa.png) |

**Engineering practices:** domain-first schema design, optimistic concurrency,
soft delete with global query filters, auditing interceptors, UTC-everywhere date
discipline, AI-assisted development workflow (Claude Code).

> Source code is private (commercial product). Architecture walkthrough available
> in interviews.

## Other work

Multilingual corporate website for the same client: [beywood.org](https://beywood.org)
