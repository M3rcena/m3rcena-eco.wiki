# 🏗️ Architecture & Storage Adapters

This document details the internal design, ledger system, storage adapters, and event lifecycle of **`@m3rcena/eco`**.

---

## 🏛️ System Architecture

`@m3rcena/eco` is structured into decoupled domain modules managed by the master orchestrator, `EcoManager`:

```text
 ┌─────────────────────────────────────────────────────────────┐
 │                         EcoManager                          │
 └──────────────────────────────┬──────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
 ┌──────────────┐        ┌──────────────┐        ┌──────────────┐
 │ Real Economy │        │ Progression  │        │ High Stakes  │
 │  • Bank      │        │  • Careers   │        │  • Casino    │
 │  • Vaults    │        │  • Shop      │        │  • Stocks    │
 │  • Loans     │        │  • Inventory │        │  • Heists    │
 │  • Bills/Tax │        │  • Business  │        │  • Pets      │
 └──────┬───────┘        └──────┬───────┘        └──────┬───────┘
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │               Pluggable Storage Layer (EcoStorage)          │
 │   • MemoryAdapter  • JsonFileAdapter  • SQLite / MongoDB    │
 └─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ `EcoManager` Options Reference

```typescript
import { EcoManager } from "@m3rcena/eco";

const eco = new EcoManager({
  currencySymbol: "🪙",
  startingBalance: 1000,
  startingBankBalance: 0,
  taxRatePercent: 5,
  taxIntervalHours: 24,
  billIntervalHours: 48,
  interestIntervalHours: 24,
  maxWalletCap: 10_000_000,
  storage: myCustomStorageAdapter,
});
```

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `currencySymbol` | `string` | `"🪙"` | Display symbol for the primary currency. |
| `startingBalance` | `number` | `500` | Initial cash given to new players. |
| `startingBankBalance` | `number` | `0` | Initial balance deposited into standard checking account. |
| `taxRatePercent` | `number` | `5` | Baseline municipal tax rate. |
| `taxIntervalHours` | `number` | `24` | Frequency of tax assessment in hours. |
| `billIntervalHours` | `number` | `48` | Frequency of utility bill generation in hours. |
| `interestIntervalHours`| `number` | `24` | Frequency of compound vault interest payouts. |
| `maxWalletCap` | `number` | `Infinity` | Maximum cash allowed in physical wallet before forcing vault deposit. |
| `storage` | `EcoStorage` | `MemoryAdapter`| Persistence layer adapter. |

---

## 💾 Pluggable Storage Adapters

All player ledgers, loans, vault records, stock portfolios, and items are managed via the `EcoStorage` interface:

```typescript
export interface EcoStorage {
  getUser(userId: string): Promise<EcoUserData | null>;
  setUser(userId: string, data: EcoUserData): Promise<void>;
  updateUser(userId: string, patch: Partial<EcoUserData>): Promise<EcoUserData>;
  getAllUsers(): Promise<EcoUserData[]>;
  deleteUser(userId: string): Promise<boolean>;
}
```

### 1. Built-in Native SQLite (`node:sqlite`) (Zero-Dependency)
Node.js 22+ native SQLite engine with WAL mode and indexing:
```typescript
import { EcoManager } from "@m3rcena/eco";

const eco = new EcoManager({
  database: "sqlite", // Creates ./eco.sqlite automatically
  // Or with custom path:
  database: {
    type: "sqlite",
    path: "./data/economy.sqlite",
  },
});
```

### 2. Built-in Prisma ORM Integration (`PrismaEcoStorage`)
Pass your existing `PrismaClient` instance. If your database hasn't compiled models yet, `@m3rcena/eco` automatically creates the tables and executes queries seamlessly:
```typescript
import { PrismaClient } from "@prisma/client";
import { EcoManager, applyPrismaEcoModel } from "@m3rcena/eco";

const prisma = new PrismaClient();

// Optional: Programmatically append EcoAccount model to your schema.prisma
applyPrismaEcoModel();

const eco = new EcoManager({
  database: {
    type: "prisma",
    client: prisma,
    autoMigrate: true, // Auto-creates table if not already migrated
  },
});
```

#### Prisma Schema Snippet:
```prisma
model EcoAccount {
  userId    String
  guildId   String   @default("")
  wallet    Float    @default(0)
  bank      Float    @default(0)
  level     Int      @default(1)
  data      String   // Complete JSON payload of account state
  updatedAt DateTime @updatedAt

  @@id([userId, guildId])
  @@index([guildId])
}
```

### 3. Built-in `JsonEcoStorage`
Persists state safely to disk in a human-readable JSON database with atomic writes:
```typescript
import { EcoManager, JsonEcoStorage } from "@m3rcena/eco";

const eco = new EcoManager({
  database: "json", // or storage: new JsonEcoStorage("./data/economy.json")
});
```

### 4. Custom Database Adapter (PostgreSQL, MongoDB)
Implement `EcoStorageAdapter` with your preferred database:
```typescript
import { EcoStorageAdapter, UserAccount } from "@m3rcena/eco";

export class CustomMongoStorage implements EcoStorageAdapter {
  async getAccount(userId: string, guildId?: string): Promise<UserAccount | null> { /* ... */ }
  async saveAccount(account: UserAccount): Promise<void> { /* ... */ }
  async getTopAccounts(sortBy: "netWorth" | "wallet" | "bank" | "level", limit?: number, guildId?: string): Promise<UserAccount[]> { /* ... */ }
  async getAllAccounts(guildId?: string): Promise<UserAccount[]> { /* ... */ }
}
```

---

## 📡 Lifecycle Events

`EcoManager` is an `EventEmitter` providing strongly typed hooks into every economic transaction:

```typescript
// Balance changes
eco.on("balanceChange", (event) => {
  console.log(`User ${event.userId}: ${event.type} ${event.amount} ${eco.options.currencySymbol}`);
});

// Vault upgrades
eco.on("vaultUpgrade", (event) => {
  console.log(`User ${event.userId} upgraded vault to Tier ${event.newTier}!`);
});

// Loan approvals & defaults
eco.on("loanApproved", (loan) => {
  console.log(`Loan #${loan.id} approved for ${loan.userId}: $${loan.principal}`);
});

eco.on("loanDefaulted", (event) => {
  console.warn(`DEBT ALERT: User ${event.userId} defaulted on loan #${event.loanId}! Garnish wages.`);
});

// Tax assessments
eco.on("taxCollected", (event) => {
  console.log(`Tax revenue collected: $${event.taxPaid} from user ${event.userId}`);
});
```
