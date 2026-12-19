---
name: docker-acquisition
description: When an executable or CLI tool is inaccessible (not installed, blocked by externally-managed-environment/PEP 668, missing permissions, no sudo, wrong platform), acquire and run it via Docker instead of installing it to the system.
---

# Docker Acquisition

When an executable is needed but inaccessible, run it through Docker rather than installing it onto the host system.

## When to use

Reach for Docker when any of the following is true:

- The binary is not installed (`which <tool>` or the module import fails).
- Installation is blocked by the environment, e.g. pip's PEP 668
  `externally-managed-environment` error, `apt` requiring sudo without
  password-less `sudo -n` access, or a missing package in the distro repos.
- Installing would pollute system state (system site-packages, global npm,
  `/usr/local`) in a way the user did not ask for.
- The tool needs a platform or OS the host does not have.

## Workflow

1. **Verify inaccessibility first.** Confirm the executable is truly
   unavailable with a cheap check (`which <tool>`, `<tool> --version`,
   `python3 -c "import <module>"`). If the tool already works, use it.
2. **Check Docker is available** (`docker version` or `docker info`).
   If Docker itself is unavailable, tell the user rather than falling back
   to system installs that were already ruled out.
3. **Prefer official images.** Use the tool's published image
   (e.g. `quay.io/buildah/stable`, `docker.io/ytdlp/yt-dlp`, official
   language images such as `python:3.12-slim`). Check the tool's docs for
   the maintained image name before guessing.
4. **Run read-only and ephemeral by default.** Mount only what is needed:

   ```bash
   docker run --rm -i \
     -v "$PWD":/work -w /work \
     -u "$(id -u):$(id -g)" \
     <image> <tool> <args>
   ```

   - Use `--rm` so nothing persists.
   - Write outputs to a mounted directory the user can access.
   - Drop privileges with `-u "$(id -u):$(id -g)"` unless the tool needs more.
5. **Pin a tag**, not `latest`, when reproducibility matters.
6. **Do not use `--privileged`, `--net=host`, or broad mounts** unless the
   task genuinely requires them, and say why if they are unavoidable.
7. **Never bypass a protection silently.** If the reason the executable is
   inaccessible is a deliberate policy (permissions deny-list, PEP 668,
   corporate image hardening), treat Docker as the compliant path, not a
   workaround to sneak past the restriction — mention the policy in the reply.

## Examples

pip refuses to install system-wide (PEP 668):

```bash
# instead of: pip install --break-system-packages yt-dlp
docker run --rm -i -v "$PWD":/work -w /work \
  -u "$(id -u):$(id -g)" \
  ytdlp/yt-dlp:latest --skip-download --write-auto-subs \
  --sub-langs en --sub-format json3 \
  -o /work/sub.%(ext)s "https://www.youtube.com/watch?v=<id>"
```

A distro repo lacks the binary:

```bash
docker run --rm -v "$PWD":/work -w /work \
  -u "$(id -u):$(id -g)" \
  <official-image> <tool> <args>
```

## When not to use

- The tool is already installed and working — just use it.
- The user explicitly asked for a host installation; offer Docker as an
  alternative, but follow their instruction.
- The task needs long-lived state (a database, a dev server) — a plain
  `docker run --rm` per invocation may still be fine for CLI work, but ask
  before setting up anything persistent.
