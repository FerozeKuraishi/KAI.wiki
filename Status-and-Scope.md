<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch04.svg" width="100%" alt="04 // What the seal reveals: Knowing where your sight ends is also a kind of sight.">

KAI is **pre-release**. This page says where its sight ends.

## Done

Tickets M0-01 through M4-01 are recorded `DONE` in the [`evidence/`](https://github.com/FerozeKuraishi/KAI/tree/main/evidence) handoffs. Every gate review so far was performed by an agent role; no named person has recorded an approval yet. See [Status](https://github.com/FerozeKuraishi/KAI/blob/main/KAI_IMPLEMENTATION_PLAN.md#status) and [Human approval gates](https://github.com/FerozeKuraishi/KAI/blob/main/KAI_IMPLEMENTATION_PLAN.md#human-approval-gates) in the plan.

## Self-assessed

The M3 corpus (46 cases: 12 development, 34 labelled held-out) was written by the same agent that wrote the adapters, in the same commit. Its results (0 false proofs, 15/15 held-out defects detected, 18/18 valid witnesses) are a **self-assessed** development evaluation until an independently authored held-out corpus is evaluated (planned ticket M3-02). Report: [M3 evaluation](https://github.com/FerozeKuraishi/KAI/blob/main/evidence/m3/evaluation_report.md).

## Not supported

- PL/SQL and PL/pgSQL (M2-06 not started)
- Symbolic Rego over unbounded inputs
- SQL `NULL`/three-valued logic, `JOIN`s, subqueries and aggregates (these fail closed as `UNSUPPORTED`)
- End-to-end ORM repository proof
- Asynchronous jobs (`202` and `GET /v1/verifications/{id}`)

## What KAI never claims

The guarantee is always subject to the correctness of the specification, the model and the assumptions. KAI never implies that arbitrary software is universally correct, that every failure has been enumerated, or that conventional tests can always be replaced.

Plan and tickets: [KAI_IMPLEMENTATION_PLAN.md](https://github.com/FerozeKuraishi/KAI/blob/main/KAI_IMPLEMENTATION_PLAN.md).
