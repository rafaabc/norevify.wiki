# Expense Domain Rules

This page documents the validation rules and business constraints applied by the Drive Ledger API when creating or updating expenses.

---

## Categories

Expenses must belong to one of the following predefined categories:

| Category | Description |
|---|---|
| `Fuel` | Fuel purchases — amount is auto-calculated |
| `Maintenance` | Repairs, oil changes, servicing |
| `Insurance` | Insurance premiums |
| `Parking` | Parking fees |
| `Toll` | Motorway or bridge tolls |
| `Tax` | Vehicle taxes and licensing fees |
| `Other` | Any vehicle-related expense not covered above |

Free-text categories are not accepted — the value must match one of the above exactly (case-sensitive).

---

## Amount Rules

### Non-Fuel expenses

Provide `amount` as a positive number greater than zero.

```json
{
  "date": "2025-03-10",
  "category": "Maintenance",
  "amount": 120.00
}
```

Do **not** pass `litres` or `price_per_litre` — they are ignored for non-Fuel categories.

### Fuel expenses

Do **not** pass `amount`. Provide `litres` and `price_per_litre` instead. The API calculates `amount = litres × price_per_litre` (rounded to 2 decimal places).

```json
{
  "date": "2025-03-10",
  "category": "Fuel",
  "litres": 40.5,
  "price_per_litre": 1.85
}
```

Passing `amount` alongside `litres`/`price_per_litre` returns a **400 error**.

### Updating a Fuel expense (PUT / PATCH)

`amount` is ignored in the request body. Only changes to `litres` and/or `price_per_litre` will affect the stored amount, which is always recalculated from those two fields.

---

## Date Rules

- `date` must be today or in the past. Future dates return a **400 error**.
- Format: `YYYY-MM-DD`.

---

## Summary Rules

`GET /api/expenses/summary` requires the `?year=` query parameter.

- `year` must not be in the future.
- `?month=` is optional (1–12). When provided, totals are scoped to that month.
- `?category=` is optional. When provided, only that category is returned.
- Categories with no expenses in the requested period are returned with `0` — no category is omitted from the response.

---

## General Constraints

- Monetary values are stored and returned as-is. Currency formatting or conversion is a client responsibility.
- Duplicate records are allowed — two entries with the same date, category, and amount are valid.
