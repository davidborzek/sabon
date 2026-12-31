# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/).

## [0.6.0](https://github.com/davidborzek/sabon/compare/v0.5.0...v0.6.0) (2026-12-31)


### Features

* add --target to the backup command ([#45](https://github.com/davidborzek/sabon/issues/45)) ([2f28b27](https://github.com/davidborzek/sabon/commit/2f28b27900fa4a1508755e979367e03599121d86))


### Bug Fixes

* **deps:** update module github.com/urfave/cli/v3 to v3.15.0 ([#67](https://github.com/davidborzek/sabon/issues/67)) ([c33fbbc](https://github.com/davidborzek/sabon/commit/c33fbbcaf80277b667712a0a97f5349262e8dbf7))
* **deps:** update module github.com/urfave/cli/v3 to v3.15.2 ([#68](https://github.com/davidborzek/sabon/issues/68)) ([a6d746d](https://github.com/davidborzek/sabon/commit/a6d746d954bd87d61672fe555b187d4a94038dca))
* **deps:** update module github.com/urfave/cli/v3 to v3.16.0 ([#69](https://github.com/davidborzek/sabon/issues/69)) ([a4d6823](https://github.com/davidborzek/sabon/commit/a4d682325df006892c8402ba74aca24b30872c83))
* **deps:** update module github.com/urfave/cli/v3 to v3.16.1 ([#70](https://github.com/davidborzek/sabon/issues/70)) ([7313b9a](https://github.com/davidborzek/sabon/commit/7313b9a83ef9749d1693ec251d762f8932ba4776))
* **deps:** update module github.com/urfave/cli/v3 to v3.16.2 ([#71](https://github.com/davidborzek/sabon/issues/71)) ([8837932](https://github.com/davidborzek/sabon/commit/88379321a667c56d21a0463d8ea910bf60f090f5))
* **deps:** update module github.com/urfave/cli/v3 to v3.16.3 ([#72](https://github.com/davidborzek/sabon/issues/72)) ([2579e03](https://github.com/davidborzek/sabon/commit/2579e0339fc12e0c50b2dd437c511644d1137c0f))
* **deps:** update module github.com/urfave/cli/v3 to v3.17.0 ([#74](https://github.com/davidborzek/sabon/issues/74)) ([d1f118e](https://github.com/davidborzek/sabon/commit/d1f118ec47d266118727abbb22ca3f219df651d5))
* **deps:** update module github.com/urfave/cli/v3 to v3.17.1 ([#75](https://github.com/davidborzek/sabon/issues/75)) ([5db25f5](https://github.com/davidborzek/sabon/commit/5db25f584abc4673ff99ab42cce757ca08c400c3))

## [0.5.0](https://github.com/davidborzek/sabon/compare/v0.4.0...v0.5.0) (2026-10-23)


### Features

* support multiple backups per container via named labels ([#41](https://github.com/davidborzek/sabon/issues/41)) ([5964906](https://github.com/davidborzek/sabon/commit/5964906a5912261cf8c5c565ba6138176b710a36))


### Bug Fixes

* **deps:** bump go to 1.26.10 for crypto/x509 fix ([#40](https://github.com/davidborzek/sabon/issues/40)) ([5a4110e](https://github.com/davidborzek/sabon/commit/5a4110ed74c6db84159c5f93bec91c565fc9d765))
* take one zfs snapshot per pool ([#39](https://github.com/davidborzek/sabon/issues/39)) ([65bfeee](https://github.com/davidborzek/sabon/commit/65bfeee09e891e8b9286a9eb6715326092441fb3))

## [0.4.0](https://github.com/davidborzek/sabon/compare/v0.3.2...v0.4.0) (2026-10-18)


### ⚠ BREAKING CHANGES

* the orchestrator image no longer contains restic or the 'sabon mover' subcommand. SABON_MOVER_IMAGE pointing at ghcr.io/davidborzek/sabon is rewritten to the matching mover tag; mirrors or forks of the orchestrator image must be replaced by a mover image.

### Features

* add generic read-only file mounts for targets ([#33](https://github.com/davidborzek/sabon/issues/33)) ([9894c8c](https://github.com/davidborzek/sabon/commit/9894c8ce95e6936cf8ede57f875a11d85d2ac326))
* run movers from a dedicated mover image ([#36](https://github.com/davidborzek/sabon/issues/36)) ([044b1e8](https://github.com/davidborzek/sabon/commit/044b1e8b690146c045287e8151d7ec337373e031))


### Bug Fixes

* mount target secret files as typed read-only binds ([#34](https://github.com/davidborzek/sabon/issues/34)) ([d0d48a2](https://github.com/davidborzek/sabon/commit/d0d48a27492d0741521607792b0ca9e95aaa2750))

## [0.3.2](https://github.com/davidborzek/sabon/compare/v0.3.1...v0.3.2) (2026-10-13)


### Bug Fixes

* **deps:** bump go to 1.26.9 for stdlib security fixes ([#32](https://github.com/davidborzek/sabon/issues/32)) ([5f2364d](https://github.com/davidborzek/sabon/commit/5f2364dc92b5d3cd92966f934e88ab01cc16d59b))
* **deps:** update module github.com/prometheus/client_golang to v1.25.0 ([#29](https://github.com/davidborzek/sabon/issues/29)) ([ed7d227](https://github.com/davidborzek/sabon/commit/ed7d22712368ee1e308b6c9a008c063468e3d298))
* **deps:** update module github.com/urfave/cli/v3 to v3.14.0 ([#27](https://github.com/davidborzek/sabon/issues/27)) ([c383696](https://github.com/davidborzek/sabon/commit/c383696dbaa508c52917c928380e054cf4bc1e76))
* resolve host zfs outside FHS dirs in snapshotter ([#31](https://github.com/davidborzek/sabon/issues/31)) ([205f239](https://github.com/davidborzek/sabon/commit/205f239bdfc30748c5e285cd264f368f47a26c7c))

## [0.3.1](https://github.com/davidborzek/sabon/compare/v0.3.0...v0.3.1) (2026-09-23)


### Bug Fixes

* **deps:** update module github.com/urfave/cli/v3 to v3.12.0 ([#24](https://github.com/davidborzek/sabon/issues/24)) ([3957bf1](https://github.com/davidborzek/sabon/commit/3957bf19d3cc8c8339e0a012feb4d8c105d8c966))
* **deps:** update module github.com/urfave/cli/v3 to v3.13.0 ([#26](https://github.com/davidborzek/sabon/issues/26)) ([01fda89](https://github.com/davidborzek/sabon/commit/01fda895247d91542faaae3c87b00d80e2c9c980))

## [0.3.0](https://github.com/davidborzek/sabon/compare/v0.2.0...v0.3.0) (2026-08-20)


### Features

* add healthcheck command ([#22](https://github.com/davidborzek/sabon/issues/22)) ([5cf4423](https://github.com/davidborzek/sabon/commit/5cf4423829693d44e7752050e6f996ba99d129d0))


### Bug Fixes

* **deps:** update module github.com/urfave/cli/v3 to v3.11.0 ([#20](https://github.com/davidborzek/sabon/issues/20)) ([db207e3](https://github.com/davidborzek/sabon/commit/db207e339cea4cf36ea337a8acbebf9569136f30))

## [0.2.0](https://github.com/davidborzek/sabon/compare/v0.1.0...v0.2.0) (2026-08-17)


### Features

* configurable custom labels on mover containers ([#17](https://github.com/davidborzek/sabon/issues/17)) ([7e967df](https://github.com/davidborzek/sabon/commit/7e967df8e0f13321b8d294969141444ebf323ec3))


### Bug Fixes

* **deps:** bump invopop/jsonschema and prometheus/client_golang ([3246853](https://github.com/davidborzek/sabon/commit/32468531413c5f851a56a0dfee5b528432785904))

## 0.1.0 (2026-07-28)

First public release of **sabon** — a label-driven [restic](https://restic.net)
backup orchestrator for Docker. Declare a backup next to each service and sabon
discovers it, backs it up on a schedule to its own repository, and restores it
with one command.

### Features

- **Label-driven discovery.** A container opts in with its own Compose labels
  (`sabon.enable` + a `sabon.backup` spec) — there is no central list of apps to
  maintain.
- **Per-app, per-target repositories.** Each `(app, target)` gets an isolated
  restic repository, so retention and restores stay independent and the blast
  radius is small. Back up to a local path and any restic-supported remote
  (S3, R2, WebDAV, …) — onsite, offsite, or both.
- **Ephemeral movers.** Every run spawns a throwaway container from sabon's own
  image (restic bundled), mounts the sources read-only, and runs `restic backup`
  then `restic forget`. Reclaiming space (`prune`) and integrity checks (`check`)
  run as separate, less frequent scheduled jobs.
- **Any volume.** Named volumes (any driver) and bind mounts are mounted by the
  mover, so nothing reaches into `/var/lib/docker`.
- **Consistency options.** Pre/post hooks in exec and one-shot run mode (e.g. a
  `pg_dump` before the backup), cold backups (`stop: true`), and atomic **ZFS
  snapshots** (`snapshot: zfs`, or `auto` to snapshot what's on ZFS and mount the
  rest live).
- **Restore & disaster recovery.** One-command restore into a staging directory
  or in place, path mapping, database-dump restore, and a bare-`restic` escape
  hatch for recovery when sabon itself is gone.
- **Docker Swarm support (experimental).** On a Swarm manager, sabon drives the
  cluster: it discovers services and runs each mover as a node-pinned one-shot
  service, with cold-backup quiescing. Validated by a single-node `docker swarm
  init` end-to-end test in CI; not yet validated against a multi-node cluster.
- **HTTP control API (optional, token-authenticated).** Trigger runs and browse
  durable run history — for dashboards and automation.
- **Observability.** Prometheus metrics, `/healthz` and `/readyz` endpoints,
  ready-made alert rules, Grafana dashboards, and failure notifications.
- **Timezone-aware scheduling.** Cron schedules and log timestamps honour `TZ`.

### Notes

- Pre-1.0 software: labels and configuration may change between minor releases.
- Distroless image with the `restic` binary bundled; movers reuse the same image,
  so a plain install pulls nothing else.
