<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-divider.svg" width="100%" alt="The manual">

[`ci/kai_ci_gate.py`](https://github.com/FerozeKuraishi/KAI/blob/main/ci/kai_ci_gate.py) sends one verification and turns the report into an exit code.

```bash
python3 ci/kai_ci_gate.py \
  --url http://127.0.0.1:8000 \
  --policy strict_deductive \
  --request evaluation/cases/dev_oj_01_auth_ok.json
```

| Option | Meaning |
|---|---|
| `--url` | Service URL; defaults to `KAI_API_URL`, then `http://127.0.0.1:8000` |
| `--token` | Bearer token; defaults to `KAI_API_TOKEN` |
| `--policy` | `strict_deductive` (default) or `allow_concrete_instance` |
| `--timeout-sec` | Request timeout; default 35 |

| Exit | Meaning |
|---|---|
| `0` | Policy satisfied |
| `1` | Policy not satisfied: a violation, a partial report, or an assurance class the policy doesn't allow |
| `2` | Transport error or timeout |

## GitHub Actions

[`ci/github-actions-kai-gate.yml`](https://github.com/FerozeKuraishi/KAI/blob/main/ci/github-actions-kai-gate.yml) calls an existing KAI service: set its URL in the repository variable `KAI_API_URL` and the token in the secret `KAI_API_TOKEN`. The workflow fails if the URL is unset or the service is not ready, so a missing verifier can never pass the gate.

It does not start KAI on a GitHub-hosted runner: the pinned worker images and unprivileged user namespaces aren't available there. Run KAI self-hosted or in a container you control. See [ADR 0004](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0004-container-packaging-and-self-hosted-ci.md).
