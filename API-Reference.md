<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-divider.svg" width="100%" alt="The manual">

Contract: `KAI-API-V1`, `contract_version: "1.0"`. Full text: [api-v1.md](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/api-v1.md).

## Endpoints

| Endpoint | Auth | What it does |
|---|---|---|
| `POST /v1/verifications` | bearer, if set | Runs a synchronous verification in an isolated worker and returns the report |
| `GET /v1/capabilities` | bearer, if set | Lists capabilities, pinned engine and adapter versions, worker rootfs digests, assurance classes and limitations |
| `GET /health` | none | Liveness |
| `GET /ready` | none | Starts each capability's worker image and checks its tools; `503` with `not_ready_capabilities` if any is missing |

## Responses from `POST /v1/verifications`

| Code | Meaning |
|---|---|
| `200` | Report delivered (whatever the verdict) |
| `401` | Missing or invalid token |
| `413` | Payload limit exceeded |
| `422` | Validation or version error |
| `503` + `Retry-After` | Worker admission is saturated |

## Authentication

Set `KAI_API_TOKEN` and the `/v1` endpoints require `Authorization: Bearer <token>`. Set it whenever the service listens beyond `127.0.0.1`.

## Limits

| Setting | Default |
|---|---|
| `KAI_MAX_ACTIVE_WORKERS` | 2 |
| `KAI_MAX_WAITING_REQUESTS` | 4 |
| `KAI_ADMISSION_WAIT_MS` | 2000 |

Fixed in code: request 2 MiB, expanded bundle 4 MiB, single file 1 MiB, 64 files, path depth 8, JSON nesting depth 32, `Retry-After` 5 seconds.

## The report

Abbreviated, from the M1 release run:

```json
{
  "verification_id": "kai-c2c51ce2e39d",
  "contract_version": "1.0",
  "overall_status": "PROVEN",
  "results": [{
    "id": "AUTH-001",
    "status": "PROVEN",
    "assurance": "deductive",
    "scope": "Java source Authorization.approve under JML auth_v1_lightweight (...)",
    "counterexamples": [],
    "reason": "Discharged by OpenJML ESC (Authorization.jml:3) with feasible precondition and reachable normal return"
  }],
  "all_requested_properties_proven": true,
  "ordinary_test_suite_executed": false,
  "evidence": {
    "artifact_hash": "sha256:ca19f2bb…",
    "spec_hash": "sha256:cd2bb2a1…"
  }
}
```

How `overall_status` and the flags are decided: [[Verdicts]].
