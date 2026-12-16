<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch03.svg" width="100%" alt="03 // The breaker stands apart: The caster cannot be the one who breaks the spell.">

A model that grades its own code is still inside its own technique, and so is a test suite written by the same hand. KAI doesn't trust the generator, the author of the tests, or itself.

<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-pipeline.svg" width="100%" alt="The caster submits an artifact and a spec with POST /v1/verifications. In a sealed run with fresh namespaces, no network, a read-only rootfs and a digest-pinned toolchain, the KAI API admits the request, an engine (Z3, OpenJML, OPA, sqlglot) decides, and every counterexample is replayed. The verdict report feeds a CI gate that exits 0, 1 or 2.">

## The four steps

1. **Admit.** `POST /v1/verifications` is validated against the `KAI-API-V1` contract and its size limits, then routed to a registered capability. Admission is bounded: when workers are saturated, the API answers `503` with `Retry-After` instead of queueing without limit.
2. **Decide.** The capability's engine runs in a fresh, single-use sandbox (see [[Isolation and Security]]). Z3, OpenJML, OPA and sqlglot do the reasoning. No language model ever decides a verdict.
3. **Replay.** Every counterexample is checked again, independently, before it is reported as `VIOLATED`. Warnings, skipped assertions, unmapped obligations and unsupported constructs block a `PROVEN`.
4. **Gate.** The report carries hashes of the artifact, spec, input bundle and worker image, and the [[CI Gate]] turns it into an exit code.

## What KAI checks against

Every obligation is evaluated relative to an admissible domain $A$, the implementation or declared model semantics $T$, and the approved property $P$. KAI looks for a witness of $A \land T \land \neg P$:

- none exists within the stated scope: `PROVEN`
- one exists and survives replay: `VIOLATED`
- the engine can't decide, or the preconditions are contradictory or vacuous: `INCONCLUSIVE`

Details: [ADR 0003, verification semantics and trust boundary](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0003-verification-semantics-and-trust-boundary.md).

Next: [[Verdicts]].
