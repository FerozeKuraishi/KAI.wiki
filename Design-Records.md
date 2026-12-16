<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-divider.svg" width="100%" alt="The manual">

## Architecture decisions

| ADR | Decision |
|---|---|
| [0001](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0001-project-identity-and-naming.md) | Project identity and naming: why KAI, and what the name does and does not promise |
| [0002](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0002-isolation-runtime-and-worker-boundary.md) | Isolation runtime and the ephemeral worker boundary |
| [0003](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0003-verification-semantics-and-trust-boundary.md) | Verification semantics, exception coverage and the trust boundary |
| [0004](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0004-container-packaging-and-self-hosted-ci.md) | Container packaging, nested user namespaces and self-hosted CI |

## Contracts

| Contract | Covers |
|---|---|
| [API v1](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/api-v1.md) | Endpoints, limits, request schema, verdict precedence, release flags |
| [Capabilities v1](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/capabilities-v1.md) | How a capability declares its engine, image, assurance and limits |
| [Bundle hashing](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/bundle-hashing.md) | How inputs are hashed into evidence |
| [Cache key](https://github.com/FerozeKuraishi/KAI/blob/main/docs/contracts/cache-key.md) | What makes two runs the same run |

## Project documents

- [GENESIS.md](https://github.com/FerozeKuraishi/KAI/blob/main/GENESIS.md): the story and the creed
- [KAI_PROJECT_IDENTITY.md](https://github.com/FerozeKuraishi/KAI/blob/main/KAI_PROJECT_IDENTITY.md): the naming decision and north star
- [KAI_IMPLEMENTATION_PLAN.md](https://github.com/FerozeKuraishi/KAI/blob/main/KAI_IMPLEMENTATION_PLAN.md): status, approval gates and tickets
- [Technical brief v0.4](https://github.com/FerozeKuraishi/KAI/blob/main/FormalVerify_API_PROJECT_HYPOTHESIS_v0.4.md): the technical baseline (the file keeps its pre-rename name)
