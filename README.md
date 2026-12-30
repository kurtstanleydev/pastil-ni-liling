<div align="center">

<img src="frontend/public/hero.png" alt="Pastil ni Liling — Filipino Heritage Franchise Platform" width="560" />

<h1>Pastil ni Liling</h1>

<p><em>Mindanao-inspired comfort food on the plate. A multi-hub franchise ERP, omnichannel POS, and commissary engine behind the counter.</em></p>

<table>
  <tr>
    <td><img src="frontend/public/products/original_chicken_pastil.webp" alt="Original Chicken Pastil" height="135" /></td>
    <td><img src="frontend/public/products/beef_pastil_overload.webp" alt="Beef Pastil Overload" height="135" /></td>
    <td><img src="frontend/public/products/bottled_chicken_pastil.webp" alt="Bottled Chicken Pastil" height="135" /></td>
  </tr>
</table>

</div>

---

Growing a local Filipino food brand from a single stall to a multi-branch franchise breaks spreadsheets fast — walk-in cash sales clash with GrabFood/Foodpanda tickets, bottled pastil jars sell on Shopee/TikTok, commissary stock runs dry mid-rush, and branch owners need clean net-sales visibility without peeking into another franchisee's books.

**Pastil ni Liling** runs the entire business on a decoupled **Laravel 13 REST API** + **Next.js 16 App Router** stack designed around strict **Hub-and-Spoke multi-tenancy**.

## From Kalan to Ledger: Anatomy of an Order

```text
  Customer / Counter Order  (walk_in · grab · foodpanda · shopee · tiktok · e_commerce)
            │
            ├──► Hub-Scoped Isolation (hub_id verified; zero cross-branch leakage)
            ├──► Idempotent POS Sync (offline batch conflicts logged to PosSyncAnomaly)
            ├──► FIFO Ingredient Deduction (InventoryBatchService -> Commissary restock trigger)
            ├──► Cashier Shift Attribution (clock-in gated -> ACID payroll commission rollup)
            └──► Real-Time Analytics Cache Invalidation (Gross Revenue - Expenses = Net Sales)
```

## Four Perspectives, One Platform

| Role | What They Live In | Guardrails & Capabilities |
| :--- | :--- | :--- |
| **Customer** | Storefront (`/menu`, `/about`, `/checkout`, `/franchise`) | Official menu (Budbod, Pastilog, Pastil Overload, Bottled Pastil, Chili Garlic Oil), geo-routed hub fulfillment, franchise application form |
| **Branch Cashier** | Clock-in Gated POS (`/franchise/dashboard`) | Omnichannel counter & delivery logging, micro-expense entries, mandatory active shift check before POS access, foolproof break/clock-out rules |
| **Franchise Partner** | Branch Ops (`hub_id` scoped) | Commissary procurement (`CommissaryOrderService`), FIFO batch inventory, branch staff payroll, local expenses, QC compliance |
| **Super Admin (HQ)** | Command Portal (`/admin`) | Master product & recipe catalog, franchise approvals, nationwide Net Sales & waste analytics, CMS settings, compliance audits |

### Heritage Brand Palette

Defined in [`frontend/app/globals.css`](frontend/app/globals.css) with `Outfit` display headers, `Plus Jakarta Sans` UI copy, `@phosphor-icons/react` icons, and 44px mobile touch targets:

- `#fcfaf6` **Steamed Jasmine White** (`--background`)
- `#171211` **Mindanao Charcoal** (`--foreground`)
- `#7ca33a` **Young Sprout Lime** (`--brand-green`)
- `#d1a340` **Toasted Garlic Gold** (`--brand-yellow`)
- `#1b2d16` **Banana Leaf Dark** (`--brand-earth`)
- `#a82e1a` **Toasted Chili Red** (`--brand-red`)
- `#efebe4` **Steamed Rice Bone Gray** (`--brand-gray`)

## Split-Stack Architecture

```mermaid
flowchart LR
  subgraph FE["frontend/ — Next.js 16 · React 19 · Tailwind v4 · SWR"]
    Store["Consumer Storefront"]
    Franchise["Franchise & Cashier POS"]
    Admin["HQ Analytics & Governance"]
  end

  subgraph BE["backend/ — Laravel 13 · PHP 8.3 · Sanctum · Spatie RBAC"]
    API["Slim Controllers (<50 LOC/method) + Dedicated Form Requests"]
    Svc["Domain Services (Order · InventoryBatch · Commissary · Payroll · GeoRouting)"]
    DB[("Relational DB · hub_id Isolation · Soft Deletes · Additive Migrations")]
  end

  Store & Franchise & Admin -->|Bearer Auth + SWR| API --> Svc --> DB
```

- **Hard Multi-Tenant Tests:** Backed by adversarial feature tests (`AdversarialMultiTenantTest`, `MultiTenantIsolationTest`, `ChallengerM3AdversarialStressTest`) verifying that no branch cashier or franchisee can read or mutate another hub's records.
- **Net Sales Accounting:** `Net Sales = Gross POS & Online Revenue - Recorded Operational Expenses` (`materials`, `utilities`, `rent`, `salary`, `marketing`, `logistics`, `other`).

## Run Locally

```bash
git clone https://github.com/kurtstanleydev/pastil-ni-liling.git
cd pastil-ni-liling

# Backend (Laravel 13 · PHP 8.3+)
cd backend && composer setup && php artisan db:seed

# Frontend (Next.js 16 · Node 20+)
cd ../frontend && npm install
```

Start both together on Windows with [`dev.ps1`](dev.ps1), or run in two terminals (`cd backend && php artisan serve` and `cd frontend && npm run dev`).

```bash
cd backend && php artisan test      # PHPUnit 12 isolation, domain & stress tests
cd frontend && npm run lint         # ESLint & React purity checks
```

> **Production Topology:** `frontend/` deploys to Vercel; `backend/` runs on a persistent PHP 8.3 FPM host (Forge, Railway, Render, Fly.io, or VPS) for DB pooling and queue workers.
