<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch04.svg" width="100%" alt="04 // What the seal reveals: Knowing where your sight ends is also a kind of sight.">

When the illusion breaks, KAI tells you only what it saw, and nothing it didn't.

<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-verdicts.svg" width="100%" alt="PROVEN: there was no illusion. VIOLATED: the seam is visible. CHECKED_INSTANCE: real, and only this. INCONCLUSIVE: sight ran out. UNSUPPORTED: outside its sight.">

## Per-obligation verdicts

| Verdict | Meaning |
|---|---|
| `PROVEN` | The property holds for every input within the stated scope. |
| `VIOLATED` | A concrete, independently validated counterexample exists. |
| `POTENTIAL_VIOLATION` | The tool found an abstract witness whose feasibility still needs justification. |
| `BOUNDED_VERIFIED` | No violation within the stated bound. The report states the bound and execution model. |
| `CHECKED_INSTANCE` | This concrete configuration, plan or policy input satisfies the rules. This is not a proof over all inputs. |
| `INCONCLUSIVE` | The engine could not decide, for example on a timeout, an unknown value or missing evidence. |
| `UNSUPPORTED` | The input is outside the capability's verified boundary, so KAI declines it instead of guessing. |
| `ERROR` | Invalid input, a broken tool invocation, or an adapter failure. Nothing is claimed. |

Each result also states its **assurance**: `deductive` (a proof over the modelled inputs) or `instance_validation` (a check of one concrete input).

## The overall status

A report's `overall_status` is the highest-priority status among its results:

```text
VIOLATED > ERROR > POTENTIAL_VIOLATION > UNSUPPORTED > INCONCLUSIVE > CHECKED_INSTANCE > BOUNDED_VERIFIED > PROVEN
```

A nominal proof with unmet evidence, warning or dependency requirements is downgraded to `INCONCLUSIVE` first.

## Release flags

- `all_requested_properties_proven` is `true` only when every obligation is `PROVEN` with `deductive` assurance, with no warnings, no unformalized assumptions and no unverified dependencies.
- `ordinary_test_suite_executed` is always `false`: KAI does not run your tests.

> *A verifier that always has an answer is just another genjutsu.* A `PROVEN` that wasn't earned would be KAI casting the very illusion it exists to break, so KAI fails closed.

Source: [API contract §4](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/api-v1.md#4-verdict-semantics-precedence-lattice-and-release-flags).
