# Belayan Mart Product Sales REST API

This document covers only the REST endpoints used by
`src/app/mart-product-sales` and its rendered child components. It is based on
the current Next.js client and the matching Laravel route, controller, request,
model, and feature-test code.

## Scope

| Method | Endpoint | Page use |
| --- | --- | --- |
| `GET` | `/api/marts/products` | Load the product picker and current stock |
| `GET` | `/api/marts/products/sales/users` | Load customer choices |
| `GET` | `/api/marts/products/sales/cashes` | Load payment-account choices |
| `POST` | `/api/marts/products/sales` | Create or queue a sale |
| `GET` | `/api/marts/products/sales/datatable` | Load paginated sale history |
| `GET` | `/api/marts/products/sales/balance-in-summary` | Summarize incoming balances by cash account |
| `GET` | `/api/marts/products/sales/report` | Load sale and margin report data |

`/api/marts/products/sales/qty-per-day-data` exists in the backend but is not
used by this page, so it is intentionally excluded. Global auth bootstrap calls
such as `/sanctum/csrf-cookie` and `/current-auth-info` are also outside this
page-specific scope.

## Common transport and authentication

- Base URL: `NEXT_PUBLIC_BACKEND_URL`.
- The frontend Axios interceptor inserts `/api` before all endpoint paths.
- Requests use `Authorization: Bearer <token>` when a token exists.
- Requests also use cookies (`withCredentials`) and Laravel XSRF support.
- SWR serializes query parameters with `qs.stringify`, so nested DataTables
  parameters use bracket notation.
- Successful SWR requests resolve to the JSON body directly, not an Axios
  response wrapper.
- All endpoints require a Sanctum-authenticated, active user.

Common error statuses:

| Status | Meaning |
| --- | --- |
| `401` | Missing or invalid authentication |
| `403` | Inactive account or missing endpoint permission |
| `422` | Laravel validation failure |
| `500` | Unhandled server failure |

Laravel validation errors follow this shape:

```json
{
    "message": "The given data was invalid.",
    "errors": {
        "field": ["Validation message"]
    }
}
```

## Shared response objects

The examples below show the fields consumed by this page. Eloquent endpoints
may currently serialize additional database fields; clients should not depend
on undocumented fields.

### Product

```json
{
    "id": 12,
    "code": "BRG-012",
    "barcode_reg_id": "8990000000123",
    "name": "Example product",
    "unit": "PCS",
    "category_name": "General",
    "description": null,
    "low_number": 5,
    "deleted_at": null,
    "is_in_opname": false,
    "warehouses": [
        {
            "warehouse": "main",
            "qty": 20,
            "cost_rp_per_unit": 8000,
            "default_sell_price": 10000,
            "margin": 1.25
        }
    ]
}
```

`code`, `barcode_reg_id`, `description`, `low_number`, and `deleted_at` may be
`null`. The page sells only from the `main` warehouse. A product is disabled in
the UI when it is soft-deleted, has no stock, or `is_in_opname` is `true`.

### Sale movement

The history and report endpoints return sale movements. The page relies on this
shape:

```json
{
    "uuid": "01900000-0000-7000-8000-000000000001",
    "short_uuid": "00000001",
    "at": "2026-06-23 10:30:00",
    "type": "sale",
    "warehouse": "main",
    "by_user_uuid": "01900000-0000-7000-8000-000000000002",
    "finished_at": "2026-06-23 10:30:01",
    "grand_total_rp": -21000,
    "costs": [
        {
            "name": "Delivery",
            "rp": 1000
        }
    ],
    "details": [
        {
            "id": 1,
            "product_id": 12,
            "qty": -2,
            "rp_per_unit": 10000,
            "cost_rp_per_unit": 500,
            "product_state": {
                "id": 12,
                "name": "Example product",
                "unit": "PCS"
            },
            "warehouse_state": {
                "warehouse": "main",
                "qty": 20,
                "cost_rp_per_unit": 8000,
                "default_sell_price": 10000
            }
        }
    ],
    "sale": {
        "buyer_user_uuid": null,
        "no": 123,
        "total_payment": 25000,
        "buyer_user": null
    },
    "transaction": {
        "cashable": {
            "uuid": "99dc93ae-578d-42a8-af0b-c2388212efb0",
            "name": "Kas di Tangan"
        }
    },
    "by_user": {
        "uuid": "01900000-0000-7000-8000-000000000002",
        "name": "Cashier name"
    }
}
```

Sale quantities are stored as negative movement quantities. The page therefore
uses `-qty` or `Math.abs(qty)` when displaying sold quantities.

## `GET /api/marts/products`

Loads the complete product catalog for the product picker.

### Authorization

Requires an authenticated, active user. There is no product or sale permission
middleware on this route.

### Query parameters

None.

### Success response

Status: `200 OK`

```json
{
    "fetched_at": "2026-06-23T10:00:00.000000Z",
    "data": [
        {
            "id": 12,
            "code": "BRG-012",
            "barcode_reg_id": "8990000000123",
            "name": "Example product",
            "unit": "PCS",
            "category_name": "General",
            "description": null,
            "low_number": 5,
            "deleted_at": null,
            "is_in_opname": false,
            "warehouses": [
                {
                    "warehouse": "main",
                    "qty": 20,
                    "cost_rp_per_unit": 8000,
                    "default_sell_price": 10000,
                    "margin": 1.25
                }
            ]
        }
    ]
}
```

The backend intentionally includes soft-deleted products and every warehouse,
then orders active products first and sorts by name. The client refreshes this
endpoint every 15 minutes, on reconnect, and seven seconds after a sale is
queued.

## `GET /api/marts/products/sales/users`

Loads the customer list used by the optional customer autocomplete.

### Authorization

Requires `create mart product sale`.

### Query parameters

None. Searching is entirely client-side and starts after more than three input
characters.

### Success response

Status: `200 OK`

```json
[
    {
        "id": 42,
        "nickname": "Budi",
        "name": "Budi Example",
        "uuid": "01900000-0000-7000-8000-000000000042"
    }
]
```

The backend returns every user ordered by name and caches the result for one
hour under `marts/products/sales/users`.

## `GET /api/marts/products/sales/cashes`

Loads the fixed payment-account choices displayed by the sale form.

### Authorization

Requires `create mart product sale`.

### Query parameters

None.

### Success response

Status: `200 OK`

```json
[
    {
        "uuid": "99dc93ae-578d-42a8-af0b-c2388212efb0",
        "name": "Kas di Tangan"
    },
    {
        "uuid": "9e2f45a9-2d0a-46ff-860e-d0b491a05c62",
        "name": "Bank BRI (Minimarket)"
    },
    {
        "uuid": "9e82131a-878d-4d6c-bda9-919b862cfe81",
        "name": "Bank Mandiri (Minimarket)"
    }
]
```

These UUIDs are hard-coded in the backend controller. Missing matching cash
records are simply omitted.

## `POST /api/marts/products/sales`

Creates a sale, deducts stock, records the sale movement and costs, creates the
cash transaction, and transfers the value into the Belayan Mart business-unit
cash account. The operation is wrapped in a database transaction.

### Authorization

Requires `create mart product sale`.

The route is exempt from CSRF verification because a service worker may replay
the request. Sanctum authentication is still required.

### Canonical request body

```json
{
    "at": "2026-06-23 10:30:00",
    "paid": "2026-06-23 10:30:00",
    "cashable_uuid": "99dc93ae-578d-42a8-af0b-c2388212efb0",
    "buyer_user_uuid": "01900000-0000-7000-8000-000000000042",
    "total_payment": 25000,
    "details": [
        {
            "product_id": 12,
            "qty": 2,
            "rp_per_unit": 10000
        }
    ],
    "costs": [
        {
            "name": "Delivery",
            "rp": 1000
        }
    ]
}
```

### Body fields

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `at` | datetime string | Yes | Page sends `YYYY-MM-DD HH:mm:ss` |
| `paid` | datetime string | Yes | Exact format `YYYY-MM-DD HH:mm:ss` |
| `cashable_uuid` | UUID | Yes in this flow | Must exist in `cashes.uuid` |
| `buyer_user_uuid` | UUID or `null` | No | When present, must exist in `users.uuid` |
| `total_payment` | number | Yes | `1..1,000,000,000` and not below the calculated grand total |
| `details` | array | Yes | At least one item |
| `details[].product_id` | integer | Yes | Existing, distinct Mart product ID |
| `details[].qty` | number | Yes | Minimum `1`; fractional quantities are accepted by the backend |
| `details[].rp_per_unit` | number | Yes | Minimum `1` |
| `costs` | array or `null` | No | The page sends an empty array when unused |
| `costs[].name` | string | Yes per item | Required and distinct within `costs` |
| `costs[].rp` | number | Yes per item | May be negative, allowing a discount |

The server derives `type = sale`, `warehouse = main`, `by_user_uuid`,
`finished_at`, and the receipt number. Clients must not send or control those
fields.

The minimum accepted `total_payment` is:

```text
sum(details[].qty * details[].rp_per_unit) + sum(costs[].rp)
```

The backend also rejects the sale when any selected product is in an unfinished
opname. It does not currently validate available stock before decrementing it.

The current page sends extra presentation data inside the request:
`cashable_name`, `buyer_user`, and a full `product` object in each detail. The
backend does not need those fields. External clients should omit them.

### Direct backend success response

Status: `201 Created`

```json
null
```

### Background-sync response

In production, the service worker intercepts every `POST` to this path and
stores the original request in its Mart sales queue instead of sending it
immediately.

Status: `200 OK`

```json
{
    "message": "Request queued for background sync"
}
```

The background-sync queue, or a manual `FORCE_SYNC`, later replays the original
request. A response with status `400` or greater remains queued with the server
error message. Queue retention is configured for two months. This
service-worker messaging is internal and is not an additional REST endpoint.

### Validation example

Status: `422 Unprocessable Content`

```json
{
    "message": "The given data was invalid.",
    "errors": {
        "details": ["Terdapat produk yang sedang dalam proses aktif"],
        "total_payment": ["Jumlah bayar kurang dari total belanja"]
    }
}
```

The global duplicate-submission middleware may return `208 Already Reported`
when the authenticated user repeats an identical successful non-GET request.

## `GET /api/marts/products/sales/datatable`

Loads the server-side paginated history table. The page mounts this table even
while the history dialog is closed, so this request normally occurs on initial
page load.

### Authorization

Requires `read mart product sale`.

### Query parameters

The endpoint follows the DataTables server-side protocol.

| Parameter | Type | Page default | Meaning |
| --- | --- | --- | --- |
| `draw` | integer | `1` | Request sequence/page marker |
| `start` | integer | `0` | Zero-based row offset |
| `length` | integer | `10` | Rows per page |
| `search[value]` | string | Empty | Global search text |
| `search[regex]` | boolean | `false` | Regex search flag |
| `order[0][column]` | integer | `2` | Index of the `at` column |
| `order[0][dir]` | string | `desc` | `asc` or `desc` |
| `columns[n][data]` | string | Varies | Field path for column `n` |
| `columns[n][name]` | string | Varies | Field path for column `n` |
| `columns[n][searchable]` | boolean | Varies | Whether column search is allowed |
| `columns[n][orderable]` | boolean | Varies | Whether sorting is allowed |
| `columns[n][search][value]` | string | Optional | Per-column filter |
| `columns[n][search][regex]` | boolean | `false` | Per-column regex flag |

The page sends columns in this order:

1. `sale.no`
2. `short_uuid`
3. `at`
4. `by_user.name` (not searchable or orderable)
5. `sale.buyer_user.name` (not searchable or orderable)
6. `grand_total_rp`
7. `transaction.cashable.name` (not searchable or orderable)
8. `uuid`

Example abbreviated query:

```text
?draw=1&start=0&length=10
&search[value]=&search[regex]=false
&order[0][column]=2&order[0][dir]=desc
&columns[0][data]=sale.no&columns[0][name]=sale.no
&columns[0][searchable]=true&columns[0][orderable]=true
```

When exporting the table, the page calls the same endpoint with `start=0` and
omits `length` to request all matching rows.

### Success response

Status: `200 OK`

```json
{
    "draw": 1,
    "recordsTotal": 125,
    "recordsFiltered": 125,
    "data": [
        {
            "uuid": "01900000-0000-7000-8000-000000000001",
            "short_uuid": "00000001",
            "at": "2026-06-23 10:30:00",
            "grand_total_rp": -21000,
            "details": [],
            "costs": [],
            "sale": {
                "no": 123,
                "total_payment": 25000,
                "buyer_user": null
            },
            "transaction": {
                "cashable": {
                    "name": "Kas di Tangan"
                }
            },
            "by_user": {
                "name": "Cashier name"
            }
        }
    ]
}
```

`error` may also be present when DataTables reports a server-side query error.

## `GET /api/marts/products/sales/balance-in-summary`

Groups sale value by destination cash account within a datetime range.

### Authorization

Requires `create mart product sale`.

### Query parameters

| Parameter | Type | Required | Format |
| --- | --- | --- | --- |
| `from_at` | datetime string | Yes | `YYYY-MM-DD HH:mm` |
| `to_at` | datetime string | Yes | `YYYY-MM-DD HH:mm` |

Both bounds are inclusive because the backend uses `whereBetween(at, ...)`.

Example:

```text
?from_at=2026-06-23%2008:00&to_at=2026-06-23%2018:00
```

### Success response

Status: `200 OK`

```json
[
    {
        "cash_name": "Bank BRI (Minimarket)",
        "summary_rp": 150000
    },
    {
        "cash_name": "Kas di Tangan",
        "summary_rp": 275000
    }
]
```

Rows are sorted by `cash_name`. An empty range returns `[]`. A sale with a
broken transaction relation is grouped under `⚠️ [Transaksi Bermasalah]`.

### Validation example

Status: `422 Unprocessable Content`

```json
{
    "message": "The from at field is required.",
    "errors": {
        "from_at": ["The from at field is required."],
        "to_at": ["The to at field is required."]
    }
}
```

## `GET /api/marts/products/sales/report`

Loads unpaginated sale movements for the detailed sales and margin report.

### Authorization

The UI shows this tab only to users with `read mart product sale report`.
However, the backend route currently has no matching permission middleware; it
only requires an authenticated, active user.

### Query parameters

| Parameter | Type | Required | Format |
| --- | --- | --- | --- |
| `from_at` | date string | Yes | `YYYY-MM-DD` |
| `to_at` | date string | Yes | `YYYY-MM-DD` |

The range is inclusive by calendar date.

Example:

```text
?from_at=2026-06-01&to_at=2026-06-30
```

### Success response

Status: `200 OK`

```json
[
    {
        "uuid": "01900000-0000-7000-8000-000000000001",
        "at": "2026-06-23 10:30:00",
        "details": [
            {
                "product_id": 12,
                "qty": -2,
                "rp_per_unit": 10000,
                "cost_rp_per_unit": 500,
                "product_state": {
                    "name": "Example product"
                },
                "warehouse_state": {
                    "cost_rp_per_unit": 8000
                },
                "product": {
                    "id": 12,
                    "name": "Example product"
                }
            }
        ],
        "costs": [
            {
                "name": "Delivery",
                "rp": 1000
            }
        ],
        "sale": {
            "no": 123,
            "total_payment": 25000,
            "buyer_user": null
        },
        "transaction": {
            "cashable": {
                "name": "Kas di Tangan"
            }
        },
        "by_user": {
            "name": "Cashier name"
        }
    }
]
```

Results are ordered by `at` ascending and are not paginated.

## Findings and risks

### Critical

1. **The report permission is UI-only.**
   `/api/marts/products/sales/report` lacks backend enforcement for
   `read mart product sale report`. Hiding a tab is not authorization. Any
   authenticated active user can call the endpoint directly and retrieve sales,
   margin, cost, customer, cashier, and cash-account data.

2. **Sale creation can report success without creating a sale.**
   The backend tries `Cache::lock('store-mart-product-sale', 10)->get()`. When
   lock acquisition fails, it skips all database work but still returns
   `201 Created`. Under concurrent cashier traffic, this is silent data loss.

### High

3. **Production `POST` semantics do not match the REST contract.**
   The production service worker queues every sale request, including while
   online, and immediately returns synthetic `200`. The UI then marks the form
   submitted and enables receipt printing even though the backend has not
   accepted the sale. A queued validation failure can therefore surface only
   later in the sync panel.

4. **The product endpoint exposes more data than this page needs.**
   Any authenticated active user can download all products, including
   soft-deleted rows, all warehouses, stock levels, and cost prices. The route
   has no `read mart product` or `create mart product sale` permission check and
   no pagination.

### Medium

5. **The report parameter guard contains a typo.**
   `isParamsValid` checks `fromAtQuery && fromAtQuery`, never `toAtQuery`. A URL
   containing only `fromAt` can trigger a request with a missing `to_at`, which
   correctly receives `422` from Laravel.

6. **The balance-summary refresh button does not revalidate.**
   It calls `mutate(rows)`, which writes the existing rows back into the SWR
   cache. It does not issue a new GET request, despite being labeled “Segarkan”.

7. **The sale payload is unnecessarily large and trusts stale display data.**
   The page posts complete product and buyer objects plus cash and buyer names.
   Laravel currently ignores these fields, but they increase offline queue size
   and blur the actual API contract. Submit only IDs, quantities, prices, costs,
   timestamps, and payment amount.

8. **Available stock is not enforced by the store request.**
   The UI disables out-of-stock products based on the last fetched catalog, but
   the backend only checks product existence and active opname state. Stale or
   concurrent requests can drive warehouse quantity below zero.
