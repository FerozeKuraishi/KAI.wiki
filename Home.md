<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-hero.svg" width="100%" alt="KAI: The Genjutsu Breaker. AI generates. KAI verifies. A passing test suite is cracked by one counterexample and sealed with 解. Break the illusion of correctness.">

<div align="center">

**A formal verification service for code and configuration.**<br>
Send an artifact and a specification. Get back a proof, a concrete counterexample, or an honest *"can't tell"*,<br>
with the scope and assumptions of every answer spelled out.

</div>

> *Every illusion is built from what you already believe. That is why it holds.*

AI-generated code arrives fluent and confident. The tests pass, the reviewer nods, and the diff looks like every other diff that turned out fine. Tests show that code works on the inputs someone thought to try. KAI checks it against a specification for **every input the model covers**, and when the property fails, it hands back the input that breaks it.

> [!TIP]
> **🎧 Listen first.** The [KAI notebook](https://notebook.google.com/notebook/e49a6123-6b1e-4ebe-b119-1fb961f686d8) has an audio overview of the project and more detail on its sources, in NotebookLM.

## The path

| | Chapter | Read |
|---|---|---|
| **01** | The illusion | [[Genesis]]: why KAI exists, and the creed behind it |
| **02** | The release | [[See It Catch a Bug]]: one query, proven, violated and refused |
| **03** | The breaker stands apart | [[How It Works]]: the sealed run, from request to verdict |
| **04** | What the seal reveals | [[Verdicts]]: what each result does and does not claim |
| **05** | Break one yourself | [[Quick Start]]: run KAI in Docker and send a verification |

## The manual

| Page | What's in it |
|---|---|
| [[Capabilities]] | The seven registered capabilities and the exact boundary of each |
| [[API Reference]] | Endpoints, auth, limits and the report format |
| [[CI Gate]] | Turning a report into a pipeline exit code |
| [[Docker]] | Building and running the `kai-verifier` image |
| [[Isolation and Security]] | What each per-run sandbox does, and why |
| [[Status and Scope]] | What is done, what is self-assessed, what is not supported |
| [[Design Records]] | ADRs and contracts |

<sub>This wiki is a guided tour. The repository is the source of truth: when they differ, trust the [README](https://github.com/FerozeKuraishi/KAI/blob/main/README.md) and the [contracts](https://github.com/FerozeKuraishi/KAI/tree/main/docs/contracts).</sub>
