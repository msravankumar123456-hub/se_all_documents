# Source Code Snippets

Representative source code from the **Loopmex / Clothing Management System** implementation.

## `frontend/`

| File | What it demonstrates |
|---|---|
| `AppContext.tsx` | Global state, retailer/factory/admin login, session restore, cart, `placeOrder`, `adjustStock`, Supabase data loading and realtime sync |
| `supabase.ts` | Supabase client setup and database ↔ application data mappers |
| `types/index.ts` | TypeScript domain models (`Product`, `Order`, `AuthUser`, etc.) |
| `App.tsx` | Routing between landing, auth, retailer, factory and admin views |
| `CheckoutModal.tsx` | Cart summary, payment method selection and order placement UI |
| `ProductDetailModal.tsx` | Size breakdown, MOQ validation and add-to-cart |
| `AdminPortal.tsx` | Factory admin sections including Stock Adjust and order details |
| `mockData.ts` | Seed catalogue used before/during database setup |

## `database/`

All SQL migrations, in execution order:

| File | Purpose |
|---|---|
| `20261117000000_init_loopmex_schema.sql` | Tables, RLS and the original order RPC |
| `20261117000001_security_and_rpc.sql` | Security helpers and atomic order processing |
| `20261120000001_restrict_order_creation_to_retailers.sql` | Retailer-only purchase enforcement |
| `20261122000000_admin_system.sql` | Admin/staff roles, permissions and activity logs |
| `20261122000001_remove_retailer_rpc.sql` | Safe retailer account removal |
| `20261122000002_stock_adjustments.sql` | Stock history table and adjustment RPC |
| `20261122000003_admin_separation_and_stock_adjust.sql` | Separate `admin_accounts` table |
| `20261122000004_admin_data_access_fix.sql` | Restores admin data access after separation |
| `20261122000005_payment_gateway_and_orders.sql` | Payment fields and enhanced `create_order` |
| `20261122000006_add_sarees_and_dresses.sql` | Catalogue expansion |
| `20261122000007_add_blazers_pants_dresses.sql` | Catalogue expansion |
| `20261122000008_add_shirts_and_kurtis.sql` | Catalogue expansion |

> All migrations are idempotent (`IF NOT EXISTS` / `OR REPLACE` / `DROP POLICY IF EXISTS`) and can be re-run safely.
