# Agent notes

- This repository is a Docker Compose deployment, not an app codebase; there is no automated test/lint suite. `Test/` contains alternate deployment/image experiments.
- Production configuration comes from `.env` (start with `env.example`). Persistent volumes bind-mount under `NC_VOL`; run `./init-voldir.sh` to create directories and set required ownership/permissions.
- The production stack integrates with external Traefik infrastructure. The README recommends deploying through `MyDockerApps`; a standalone `docker compose up -d` assumes the required Traefik service/network already exists.
- Use `./occ.sh <occ arguments>` to run Nextcloud CLI commands in `nc-nextcloud`.
- `./build.sh` sources `.env`, builds `d4void/nextcloud:${NEXTCLOUD_TAG}`, and pushes it to Docker Hub; it is not build-only.
- Backup/restore require external Plakar tooling. `./nc-backup.sh` removes contents of `BKP_DIR` after the snapshot; `./nc-restore.sh` can replace `data`, `config`, and `custom_apps` after moving current directories to `.old`.
- `.github/copilot-instructions.md` has additional project context; reconcile it with current Compose files and scripts, which are the executable source of truth.
