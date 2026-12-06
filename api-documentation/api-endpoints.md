# API Endpoint Quick Reference

Supabase project: `bmcqjdbxbeiqksctllzh`

Base URLs:
```
Auth: https://bmcqjdbxbeiqksctllzh.supabase.co/auth/v1
REST: https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1
RPC:  https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/rpc/<function_name>
```

Header used on every request:
```
apikey: <SUPABASE_ANON_KEY>
Authorization: Bearer <JWT_ACCESS_TOKEN>   (for authenticated calls)
Content-Type: application/json
```

---

## Example 1 — Retailer signup

```bash
curl -X POST "https://bmcqjdbxbeiqksctllzh.supabase.co/auth/v1/signup" \
  -H "apikey: <ANON_KEY>" -H "Content-Type: application/json" \
  -d '{"email":"shop@example.com","password":"secret123",
       "data":{"role":"retailer","name":"Example Shop","city":"Tirupur"}}'
```

## Example 2 — Login

```bash
curl -X POST "https://bmcqjdbxbeiqksctllzh.supabase.co/auth/v1/token?grant_type=password" \
  -H "apikey: <ANON_KEY>" -H "Content-Type: application/json" \
  -d '{"email":"shop@example.com","password":"secret123"}'
```

## Example 3 — Browse catalogue

```bash
curl "https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/products?select=*&order=id" \
  -H "apikey: <ANON_KEY>"
```

## Example 4 — Place a bulk order (retailer only)

```bash
curl -X POST "https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/rpc/create_order" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <JWT>" \
  -H "Content-Type: application/json" \
  -d '{
    "p_order_info": {"retailerName":"Example Shop","retailerStore":"Example Boutique",
      "retailerCity":"Tirupur","retailerPhone":"9876543210",
      "shippingAddress":"Main Street, Tirupur","paymentMethod":"UPI",
      "paymentStatus":"Paid","transactionId":"TXN-123456"},
    "p_items": [{"id":"cart-1","product":{"id":"prod-1"},
      "sizes":{"S":0,"M":10,"L":10,"XL":0,"XXL":0},
      "selectedColor":"Blue","totalQuantity":20,"itemTotal":7600}]
  }'
```

## Example 5 — Read own orders

```bash
curl "https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/orders?select=*&order=created_at.desc" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <JWT>"
```

## Example 6 — Admin adjusts stock

```bash
curl -X POST "https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/rpc/adjust_stock" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ADMIN_JWT>" \
  -H "Content-Type: application/json" \
  -d '{"p_product_id":"prod-1","p_adjustment_type":"Stock In",
       "p_size":"M","p_quantity":50,"p_reason":"Fresh production batch"}'
```

## Example 7 — Submit an enquiry (public)

```bash
curl -X POST "https://bmcqjdbxbeiqksctllzh.supabase.co/rest/v1/enquiries" \
  -H "apikey: <ANON_KEY>" -H "Content-Type: application/json" \
  -d '{"name":"Ramesh","business_name":"Varma Apparels",
       "email":"buyer@example.com","message":"Need 500 shirts/month"}'
```

---

## Expected errors

| Scenario | Response |
|---|---|
| No session on `create_order` | `Authentication required to place an order` |
| Factory member tries to order | `Only authorized retailer accounts can place orders` |
| Quantity above available stock | `Insufficient size ... stock` |
| Unknown product ID | `Product ... not found in catalog` |
| Non-admin calls `adjust_stock` | `Unauthorized: only a separate Admin account can adjust stock` |
| Retailer reads another retailer's order | Empty result (RLS) |
