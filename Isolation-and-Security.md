<img src="https://github.com/FerozeKuraishi/KAI/raw/main/docs/assets/kai-ch03.svg" width="100%" alt="03 // The breaker stands apart: The caster cannot be the one who breaks the spell.">

KAI parses and reasons about untrusted artifacts. The engines are trusted to reason; nothing is trusted to escape. Every verification runs in a fresh, single-use Linux sandbox, and the API server and launcher stay outside it.

## Each run gets

- **Its own namespaces.** `unshare --user --map-root-user --mount --net --pid --ipc --uts --fork --mount-proc`: an isolated PID tree and no network at all (loopback down).
- **Read-only inputs.** The artifact bundle is streamed in over `stdin` to a `tmpfs`, then remounted `ro,noexec,nosuid,nodev`. No host directories are bind-mounted and no host secrets are visible.
- **A sealed toolchain.** The worker rootfs is bind-mounted read-only and `pivot_root`ed into; the old root is unmounted, so host paths such as `~/.ssh` don't exist inside. The rootfs is pinned by digest in [`worker/image-lock.json`](https://github.com/FerozeKuraishi/KAI/blob/main/worker/image-lock.json).
- **No privileges.** All capabilities dropped, `no_new_privs` set.
- **Hard limits.** CPU time, memory and JVM heap, process count, file size, a wall-clock deadline and bounded output capture. Namespaces are cleaned up on success, failure or timeout.
- **Bounded scratch space.** 64 MiB `tmpfs` at `/tmp` and `/work/scratch`.

## Evidence you can trace

Reports carry hashes of the artifact, the spec, the input bundle and the worker image, so a result can be traced back to exactly what was checked, in exactly which toolchain. Witnesses are replayed before a `VIOLATED` is reported. *Even the breaker has to show its work.*

## In a container

Docker adds an outer layer; it does not replace the sandbox. The container needs `seccomp=unconfined` for the namespace calls, and never `--privileged` or a Docker socket. See [[Docker]].

Design records: [ADR 0002, isolation runtime](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0002-isolation-runtime-and-worker-boundary.md), [ADR 0004, container packaging](https://github.com/FerozeKuraishi/KAI/blob/main/docs/adr/0004-container-packaging-and-self-hosted-ci.md).
