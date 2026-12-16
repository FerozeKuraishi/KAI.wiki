<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-divider.svg" width="100%" alt="The manual">

`kai-verifier` packages the HTTP service with both worker images, so a host needs only Docker. Docker is the outer layer; every verification still enters its own per-run sandbox inside the container.

## In the image

- The KAI service on port 8000, running as uid 10001.
- `rootfs-m0-v1`: Ubuntu 24.04, CPython 3.12.8, Z3 4.13.4, OpenJML 21.0.30.
- `rootfs-m2-v1`: the same plus OPA 1.0.0.

## Build

The build needs four pinned artifacts in one directory (`~/.cache/kai-build` already holds them if `worker/build_rootfs.sh` has run). They are checked by SHA-256 and never copied into a layer.

- `ubuntu-noble-oci-amd64-root.tar.gz`
- `openjml-ubuntu-24.04-21.0.30.zip`
- `uv-x86_64-unknown-linux-gnu.tar.gz`
- `opa_linux_amd64_static`

```bash
docker build --build-context kai-build="$HOME/.cache/kai-build" -t kai-verifier:dev .
```

## Run

```bash
docker run -d --name kai -p 127.0.0.1:8000:8000 --security-opt seccomp=unconfined kai-verifier:dev
```

- `seccomp=unconfined` is required; without it every capability reports not ready.
- On hosts that enforce AppArmor, also add `--security-opt apparmor=unconfined` (untested on Docker Desktop, whose VM has no AppArmor).
- Never use `--privileged`. The container runs as a non-root user and needs no capabilities.
- Publish to `127.0.0.1` unless `KAI_API_TOKEN` is set.
- `docker compose up -d` starts the verifier on port 8000 and the workbench UI on port 8080.

## Check

```bash
curl -s http://127.0.0.1:8000/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/ready   # 200
```

## Limits

- The image is about 3.2 GB: OpenJML and two near-identical rootfs trees.
- Sandbox limits are per-process rlimits. Add `--memory`, `--cpus` and `--pids-limit` for a hard ceiling on the whole service.

Full guide: [docker/README.md](https://github.com/FerozeKuraishi/KAI/blob/main/docker/README.md).
