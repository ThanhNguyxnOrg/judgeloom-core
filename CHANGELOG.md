# Changelog

All notable changes to **JudgeLoom** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-05-17

### Added
- Initial scaffolding of the JudgeLoom platform — Django 5.1, Django Ninja, Channels, Celery, Pydantic v2.
- Domain apps: `accounts`, `contests`, `problems`, `submissions`, `judge`, `ratings`, `content`, `tags`, `tickets`, `organizations`.
- Service-layer architecture and `core.events` pub/sub bus.
- Native contest formats: ICPC, IOI, AtCoder, ECOO, Default.
- Health endpoints and baseline CI (lint, typecheck, tests).
- Community health files: `LICENSE` (AGPL-3.0), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`.
- GitHub issue templates (bug, feature, question), pull request template, `CODEOWNERS`, `FUNDING.yml`, `dependabot.yml`.
- CodeQL static analysis workflow.
- Release workflow that publishes a GitHub Release on every `v*.*.*` tag.
- `.editorconfig` and `.gitattributes` for consistent cross-platform formatting.

### Changed
- Hardened the CI workflow with explicit `permissions`, concurrency cancellation, and `workflow_dispatch`.
- Refreshed `README.md` badges and links to point at the canonical organization repository.

[Unreleased]: https://github.com/ThanhNguyxnOrg/judgeloom-core/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/ThanhNguyxnOrg/judgeloom-core/releases/tag/v0.1.0

## [0.1.1] - 2026-11-10

### Bug Fixes and Performance

- constrain python-dateutil to Celery-compatible 2.x ([44e8bc8](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/44e8bc81dd239e717aa81d9cb7efc86814d3ba3b))
- use Django 6.1-compatible celery-beat source revision ([d4fb46a](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/d4fb46abf137eeceabbae342a6cf85a7f07a104e))

## [0.1.2] - 2026-11-21

### Bug Fixes and Performance

- probe the worker, scheduler, and Flower independently (#82) ([e4d3067](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/e4d30679748e5c91d39fd495ab87645fc4bece36))
- serve WebSocket feeds through the production TLS proxy (#83) ([b2f6f27](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/b2f6f27d3d62b7f1b7d459ab9097fcd6cd4bc499))

## [0.1.3] - 2026-11-23

### Bug Fixes and Performance

- read DJANGO_SECRET_KEY literally (#86) ([f707ed7](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/f707ed7f058125b4320c423195ace4a9d0123333))

### Other changes

- chore(deps)(deps-dev): update ruff requirement (#85) ([d70c91d](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/d70c91db5ad99a16bf10eb16f6f9c657599577c2))

## [0.1.4] - 2026-12-07

### Bug Fixes and Performance

- keep python-dateutil<3.0 for celery 5.7.0 compatibility ([296da9a](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/296da9a4e8757f4520b0e088b551ee6bbab66c72))

### Other changes

- build(docker)(deps): bump criyle/go-judge (#88) ([fecde16](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/fecde1647aa4a5fe8e5378831b49fd35028d04f7))
- chore(deps)(deps-dev): update ipython requirement (#90) ([b9149e4](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/b9149e41474f90a68ea753234c2651aac7da2c80))
- chore(deps)(deps): bump the python-production group in /requirements with 6 updates (#89) ([689ef6c](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/689ef6c60ae636fd756bbe439ceb4442e42b05f2))
- chore(deps)(deps): bump the python-production group ([f30454a](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/f30454a423b7bd34ec2025b3fb1fe68aff43316a))

## [0.1.5] - 2026-12-14

### Other changes

- chore(deps)(deps-dev): bump the python-development group (#95) ([3c079ee](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/3c079eeab77bcc1af3fc0f73664c43e9513ef73c))
- chore(dependabot): ignore python-dateutil major updates (#97) ([63c4950](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/63c495057b7b5153ce890619ca41b7c2d350cde7))
- chore(deps)(deps): bump the python-production group (#98) ([8794892](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/8794892bfe4deb4efdab8d84a6ca6b31c2b602be))

## [0.1.6] - 2026-12-21

### Other changes

- chore(deps)(deps): bump the python-production group (#99) ([4311126](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/43111263125082930ed78b2bc88dc3a5d67d780d))
- chore(deps)(deps-dev): bump the python-development group (#100) ([c418a8b](https://github.com/ThanhNguyxnOrg/judgeloom-core/commit/c418a8b8f269436eb8a92cf6f06a690485a84b75))

