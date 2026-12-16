<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch05.svg" width="100%" alt="05 // Break one yourself: Correct is not what you accept. It is what survives being questioned.">

With Docker, there's nothing else to install.

## 1. Build the image

From WSL, or any Linux shell with Docker, with the four pinned artifacts in `~/.cache/kai-build` (the [[Docker]] page lists them):

```bash
docker build --build-context kai-build="$HOME/.cache/kai-build" -t kai-verifier:dev .
```

## 2. Run it

```bash
docker run -d --name kai -p 127.0.0.1:8000:8000 --security-opt seccomp=unconfined kai-verifier:dev
curl -s http://127.0.0.1:8000/ready      # every capability reports ready
```

`seccomp=unconfined` is required: Docker's default profile blocks the `unshare`, `mount` and `pivot_root` calls the per-run sandbox needs. Never use `--privileged`.

## 3. Break one

```bash
curl -sS -X POST http://127.0.0.1:8000/v1/verifications \
  -H 'Content-Type: application/json' \
  -d @evaluation/cases/dev_z3_01_auth_ok.json
```

The request submits an `int32` expression model with a `z3_typed_v1` specification and one obligation, `OB-1`. The [frozen corpus](https://github.com/FerozeKuraishi/KAI/tree/main/evaluation/cases) has more cases to try, including ones that are meant to be `VIOLATED`.

## Without Docker

KAI also runs on Windows 11 with WSL2 Ubuntu: build the worker images with `bash worker/build_rootfs.sh`, then start the service with `bash scripts/serve.sh`. See [Prerequisites and worker images](https://github.com/FerozeKuraishi/KAI/blob/main/README.md#prerequisites-and-worker-images).

Next: [[See It Catch a Bug]] for a case that fails, or [[CI Gate]] to put KAI in a pipeline.
