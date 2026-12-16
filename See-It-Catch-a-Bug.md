<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch02.svg" width="100%" alt="02 // The release: Ask what it would take to make it fail, and then look.">

A multi-tenant query must only return rows that belong to the caller's tenant. Here are three variants, verified through the HTTP API inside the container:

<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-catch.svg" width="100%" alt="Three versions of a multi-tenant query: the plain tenant filter is PROVEN; adding OR tenant_id = '' is VIOLATED with a witness; wrapping it in a CTE is UNSUPPORTED.">

```sql
SELECT id FROM orders WHERE tenant_id = :t
-- PROVEN        for every caller and every row

SELECT id FROM orders WHERE tenant_id = :t OR tenant_id = ''
-- VIOLATED      witness: caller 'A' receives a row owned by tenant ''

WITH orders AS (SELECT id, tenant_id FROM other_orders)
SELECT id FROM orders WHERE tenant_id = :t
-- UNSUPPORTED   CTEs are outside the verified boundary, so KAI refuses to guess
```

## The seam

The `VIOLATED` report carries the exact counterexample, already replayed against the query:

```json
{
  "status": "VIOLATED",
  "assurance": "deductive",
  "counterexamples": [{
    "input":    { "caller_tenant": "A", "bound_parameters": { "t": "A" },
                  "selected_row": { "id": 0, "tenant_id": "" } },
    "expected": { "row_tenant": "A" },
    "actual":   { "row_tenant": "" }
  }],
  "witness_validated": true,
  "reason": "Query selects row belonging to tenant '' when caller tenant is 'A'"
}
```

Full report: [sql_empty_string_bypass.container.json](https://github.com/FerozeKuraishi/KAI/blob/main/evidence/docker/build-20261212/review-cases/sql_empty_string_bypass.container.json).

## Why each answer is what it is

- **PROVEN.** For every caller tenant and every row over non-null columns, the `WHERE` clause only selects rows of the caller's tenant.
- **VIOLATED.** Z3 finds an assignment where the predicate is true but the row belongs to another tenant. KAI then evaluates that witness against the query again before reporting it (`witness_validated: true`).
- **UNSUPPORTED.** CTEs are outside the `sql` capability's verified boundary. Rather than guess, KAI declines. See [[Capabilities]].

Next: [[How It Works]].
