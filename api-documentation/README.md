# APIs Developed or Used

This document lists every external API and every custom backend API (database function/RPC) used in the Clothing Management System (Loopmex).

---

## 1. Supabase Authentication API

Base URL: `https://<project-ref>.supabase.co/auth/v1`

| Endpoint | Method | Purpose |
|---|---|---|
| `/signup` | POST | Register a retailer with email, password and `user_metadata` (role, name, phone, city, pincode) |
| `/token?grant_type=password` | POST | Sign in and receive a JWT access token |
| `/user` | GET | Get the currently authenticated user |
| `/recover` | POST | Send a password-reset email |

Client-side equivalent used in `src-snippets/frontend/AppContext.tsx`:

```ts
await supabase.auth.signUp({ email, password, options: { data: { role: 'retailer', ... } } });
await supabase.auth.signInWithPassword({ email, password });
await supabase.auth.resetPasswordForEmail(email, { redirectTo });
await supabase.auth.signOut();
```

---

## 2. Supabase REST (PostgREST) API

Base URL: `https://<project-ref>.supabase.co/rest/v1`

| Table | Operations | Who can access |
|---|---|---|
| `products` | SELECT (public), INSERT/UPDATE/DELETE (factory + admin) | Everyone reads; factory manages |
| `retailers` | SELECT/UPDATE/INSERT | Own profile; factory/admin all |
| `factory_members` | SELECT/UPDATE/DELETE | Own row; admin manages all |
| `admin_accounts` | SELECT | Separate admin identity only |
| `orders` | SELECT/INSERT/UPDATE | Retailer own orders; factory/admin manage |
| `invoices` | SELECT/INSERT/UPDATE/DELETE | Retailer own; factory/admin manage |
| `payments` | SELECT/INSERT | Linked to retailer's orders; factory/admin |
| `enquiries` | INSERT (public), SELECT (submitter/factory) | Public submit; restricted read |
| `suppliers`, `fabric_inventory`, `production_runs`, `size_chart`, `shipping_zones` | SELECT/UPDATE | Factory/admin |
| `stock_adjustments` | SELECT/INSERT | Admin only |
| `factory_activity_logs` | SELECT/INSERT | Admin read; staff insert |

All access is enforced by PostgreSQL **Row Level Security** policies. See `src-snippets/database/`.

---

## 3. Custom Database Functions (RPCs)

### 3.1 `create_order(p_order_info JSONB, p_items JSONB) → JSONB`
**Developed in this project.** Atomic order placement.

- Verifies the caller with `auth.uid()` (trusted JWT).
- Verifies the caller has a real retailer profile and is **not** an active factory member.
- Validates every cart item, checks stock with `FOR UPDATE` locking, and recomputes prices server-side.
- Decrements stock, inserts the order, inserts the GST invoice, records the payment and updates retailer totals — all in one transaction.
- Returns the full order as JSON (camelCase keys).

```ts
const { data, error } = await supabase.rpc('create_order', {
  p_order_info: { retailerName, retailerStore, retailerCity, retailerPhone,
                  shippingAddress, paymentMethod, paymentStatus, transactionId },
  p_items: cart,
});
```

### 3.2 `adjust_stock(p_product_id, p_adjustment_type, p_size, p_quantity, p_reason) → JSONB`
**Developed in this project.** Admin-only stock correction.

- Authorizes against the separate `admin_accounts` table via `is_admin()`.
- Supports `Stock In`, `Stock Out` and `Set Stock` for a single size or proportional `TOTAL`.
- Rejects negative resulting stock and missing reasons.
- Writes a full audit row into `stock_adjustments`.

### 3.3 Authorization helpers
| Function | Purpose |
|---|---|
| `is_admin()` | True only for an active row in `admin_accounts` |
| `is_factory_admin()` | Alias of `is_admin()` — keeps older policies working |
| `is_factory_member()` | Active `factory_members` row **or** a separate admin (data access only) |
| `is_factory_staff()` | Active factory member except admins |
| `is_retailer()` | Real retailer profile and not an active factory member |

### 3.4 `remove_retailer_account(p_retailer_id UUID) → JSONB`
Admin-only. Preserves historical orders/invoices by detaching the retailer ID, deletes the profile and revokes login.

---

## 4. Payment Integration

The checkout captures payment details before calling `create_order`:

- Payment methods: **UPI / Cards (Razorpay-style)**, **NEFT / RTGS**, **Factory Credit (15 days)**
- A `transactionId` is generated and stored in `orders.transaction_id` and `payments.transaction_id`
- `payment_status` and `paid_at` are recorded server-side
- An order confirmation screen is shown after successful settlement

```ts
await placeOrder({
  retailerName, retailerStore, retailerCity, retailerPhone,
  shippingAddress, paymentMethod: 'UPI', paymentStatus: 'Paid', transactionId: txnId,
});
```

---

## 5. Deployment API / Hosting

- **Render** hosts the static Vite build (`npm run build` → `dist/`), served over HTTPS.
- Environment variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.
- Supabase Auth URL configuration must include the Render domain and redirect URLs.

---

## 6. Security Notes

- The **service-role key is never exposed** in frontend code — not in this repository.
- Every authorization decision is made from the trusted JWT and database tables, never from values supplied by the browser.
- A `BEFORE INSERT` trigger on `orders` guarantees that no route (RPC or direct REST call) can create an order for a non-retailer.
