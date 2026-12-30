<div align="center">

<img src="frontend/public/hero.png" alt="Pastil ni Liling — Filipino Heritage Franchise Platform" width="560" />

<h1>Pastil ni Liling</h1>

<p><strong>Full-stack multi-hub Filipino food franchise ERP, omnichannel POS, commissary logistics, and direct-to-consumer storefront.</strong></p>

<table>
  <tr>
    <td><img src="frontend/public/products/original_chicken_pastil.webp" alt="Original Chicken Pastil" height="135" /></td>
    <td><img src="frontend/public/products/beef_pastil_overload.webp" alt="Beef Pastil Overload" height="135" /></td>
    <td><img src="frontend/public/products/bottled_chicken_pastil.webp" alt="Bottled Chicken Pastil" height="135" /></td>
  </tr>
</table>

</div>

---

**Pastil ni Liling** combines a warm, modern Filipino heritage storefront with a multi-tenant **Hub-and-Spoke Franchise Operations Platform**. Built as a decoupled **Laravel 13 headless REST API** + **Next.js 16 App Router** frontend, it powers customer ordering, walk-in/aggregator POS counters, FIFO commissary batching, shift-gated cashier access, payroll commissions, and HQ financial analytics from one codebase.

## Split-Stack Architecture

```mermaid
flowchart LR
  subgraph Frontend["frontend/ — Next.js 16 + React 19 + Tailwind v4"]
    Store["Consumer Storefront<br/>/menu · /about · /checkout · /franchise"]
    POS["Franchise & Cashier Console<br/>/franchise/dashboard"]
    HQ["HQ Admin Portal<br/>/admin (Analytics, Hubs, Payroll, QC)"]
  end

  subgraph Backend["backend/ — Laravel 13 + PHP 8.3 + Sanctum + Spatie RBAC"]
    Ctrl["Slim REST Controllers<br/>(Admin · Analytics · Compliance · Franchise · Payroll)"]
    Svc["Domain Services<br/>Order · InventoryBatch · Commissary · Payroll · Analytics · GeoRouting"]
    DB[("Relational DB<br/>Strict hub_id Multi-Tenant Scoping + Soft Deletes")]
  end

  Store & POS & HQ -->|SWR + Bearer Token| Ctrl --> Svc --> DB
```

## Multi-Tenant Hub Operations

Every franchise branch operates as an isolated **Hub** (`hub_id`). Cross-hub data leaks are prevented at the query, policy, and Form Request levels and verified by dedicated adversarial multi-tenant test suites (`AdversarialMultiTenantTest`, `MultiTenantIsolationTest`).

| Role | Scope | Core Capabilities |
| :--- | :--- | :--- |
| **Customer** | Public / Own orders | Browse official menu (Budbod, Pastilog, Pastil Overload, Bottled Pastil, Chili Garlic Oil), geo-routed checkout, franchise inquiry application |
| **Branch Cashier** | Single `hub_id` (clock-in gated) | Multi-channel POS (`walk_in`, `grab`, `foodpanda`, `shopee`, `tiktok`, `e_commerce`), idempotent offline sync with `PosSyncAnomaly` capture, micro-expense logging, clock-in/break tracking |
| **Franchise Partner** | Owned `hub_id` | Commissary restock orders (`CommissaryOrderService`), FIFO ingredient batches (`InventoryBatchService`), staff shifts & payroll, branch net sales, QC compliance |
| **Super Admin (HQ)** | All Hubs + Central HQ | Master product & recipe catalog, franchise application approvals, nationwide net-sales & waste analytics (`InvalidatesAnalyticsCache`), website CMS settings, compliance audits |

### Financial & Inventory Invariants
- **Net Sales Formula:** `Net Sales = Gross POS & Online Revenue - Recorded Operational Expenses` (`materials`, `utilities`, `rent`, `salary`, `marketing`, `logistics`, `other`).
- **Cashier Shift Security:** Cashiers cannot access POS modules or sign out improperly without an active verified shift, and commissions aggregate directly from cashier-attributed orders inside ACID `DB::transaction()` payroll runs.
- **Additive Schema Discipline:** Soft deletes across core business entities (`orders`, `products`, `expenses`, `hubs`) and hub-scoped order idempotency keys.

## Heritage Brand System

Defined in [`frontend/app/globals.css`](frontend/app/globals.css) with `Outfit` display headers, `Plus Jakarta Sans` UI copy, `@phosphor-icons/react` icons, and minimum 44px mobile touch targets:

| Token | Hex | Heritage Name |
| :--- | :--- | :--- |
| `--background` | `#fcfaf6` | Steamed Jasmine White |
| `--foreground` | `#171211` | Mindanao Charcoal |
| `--brand-green` | `#7ca33a` | Young Sprout Lime |
| `--brand-yellow` | `#d1a340` | Toasted Garlic Gold |
| `--brand-earth` | `#1b2d16` | Banana Leaf Dark |
| `--brand-red` | `#a82e1a` | Toasted Chili Red |
| `--brand-gray` | `#efebe4` | Steamed Rice Bone Gray |

## Local Development

### Prerequisites
- PHP `8.3+`, Composer, MySQL or SQLite
- Node.js `20+` & npm

### Quick Start

```bash
git clone https://github.com/kurtstanleydev/pastil-ni-liling.git
cd pastil-ni-liling

# 1. Backend setup (Laravel 13 API)
cd backend
composer setup
php artisan db:seed

# 2. Frontend setup (Next.js 16)
cd ../frontend
npm install
```

Start both servers together on Windows via [`dev.ps1`](dev.ps1), or run them side by side:

```bash
# Terminal 1 — Laravel API (:8000)
cd backend && php artisan serve

# Terminal 2 — Next.js App (:3000)
cd frontend && npm run dev
```

### Verification

```bash
# Backend PHPUnit 12 feature, isolation & stress test suites
cd backend && php artisan test

# Frontend lint & production build
cd frontend && npm run lint && npm run build
```

### Production Topology
Deploy `frontend/` to **Vercel** (Next.js App Router edge/SSR) and `backend/` to a persistent **PHP 8.3 FPM host** (Laravel Forge, Railway, Render, Fly.io, or VPS) for connection pooling, queue workers, and scheduled tasks.
