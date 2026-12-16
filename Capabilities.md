<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-divider.svg" width="100%" alt="The manual">

Each capability declares what it verifies, which engine and worker image it uses, how strong its assurance is, and exactly where its boundary lies. Anything past the boundary returns `UNSUPPORTED` or `INCONCLUSIVE`, never `PROVEN`.

| Capability | Artifact / spec | Engine (worker image) | Assurance |
|---|---|---|---|
| `z3_constraints` | `z3_expression` / `z3_typed_v1` | z3-solver 4.13.4 (`rootfs-m0-v1`) | `deductive` |
| `openjml` | `java` / `jml` | OpenJML 21.0.30 + Z3 (`rootfs-m0-v1`) | `deductive` |
| `sql` | `sql` / `sql_isolation_v1` | sqlglot 25.34.0 + z3-solver 4.13.4 (`rootfs-m0-v1`) | `deductive` |
| `orm_capture` | `orm_capture` / `orm_binding_v1` | the `sql` Z3 engine (`rootfs-m0-v1`) | `deductive` |
| `configuration` | `configuration` / `config_rules_v1` | ruamel.yaml 0.18.6 + jsonschema 4.23.0 (`rootfs-m0-v1`) | `instance_validation` |
| `terraform` | `terraform` / `tf_ingress_v1` | plan JSON evaluator (`rootfs-m0-v1`) | `instance_validation` |
| `rego` | `rego` / `rego_equiv_v1` | OPA 1.0.0 `check` + `eval` (`rootfs-m2-v1`) | `instance_validation` |

## Boundaries

**`z3_constraints`.** Verifies the typed expression model only (`math_int`, `int32` checked or wrapping, `bool`), never programming-language source. Witnesses are audited independently.

**`openjml`.** Deterministic Java 21 methods with external `.jml` specs (`code-math=safe`, `spec-math=bigint`, `check-feasibility=all`). Proof evidence must come from exactly one completed proof block for the entrypoint; a missing or ambiguous target returns `INCONCLUSIVE`. JVM `Error`s and non-termination are outside the claim.

**`sql`.** Single-table `SELECT` row-selection predicates over non-null columns, including empty strings. `NULL`/three-valued logic, CTEs, `JOIN`s, subqueries, aggregates and other clauses fail closed as `UNSUPPORTED`.

**`orm_capture`.** Verifies captured emitted SQL and bound parameters under verified caller-identity provenance; missing provenance returns `INCONCLUSIVE`. It covers the captured query path only.

**`configuration`.** Checks one concrete JSON or YAML 1.2 instance, rejecting duplicate keys, anchors and aliases, merge keys, custom tags and excessive nesting. Unknown placeholders return `INCONCLUSIVE`.

**`terraform`.** Checks an offline, resolved plan JSON for public database ingress (`0.0.0.0/0`, `::/0`, `publicly_accessible=true`). HCL is hashed context only; `after_unknown` controlling fields return `INCONCLUSIVE`.

**`rego`.** Evaluates a candidate policy against an approved decision or policy on one concrete input. Undefined outcomes return `INCONCLUSIVE` unless `undefined_interpretation` is modelled.

`GET /v1/capabilities` returns the live registry. Source: [README](https://github.com/FerozeKuraishi/KAI/blob/main/README.md#registered-capabilities-and-verified-boundaries-m1m4-release), [capabilities contract](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/capabilities-v1.md).
