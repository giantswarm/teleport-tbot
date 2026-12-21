# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update tbot to upstream version `v18.11.18`.
- Update tbot to upstream version `v18.11.13`.
- Update tbot to v18.11.18 (giantswarm/teleport-tbot#161)

## [0.5.1] - 2026-11-18

### Added

- Add `architecture`, `nodeSelector` and `tolerations` values so the tbot Deployment and the kubeconfig cleanup CronJob can run on arm64 node pools.

### Changed

- Bump the cleanup CronJob's `docker-kubectl` image from 1.31.0 (amd64-only) to the multi-arch 1.36.4.

## [0.5.0] - 2026-11-14

### Changed

- Render tbot's `credential_ttl` instead of the deprecated `certificate_ttl`. This requires tbot 17.3.0 or newer (`teleport.teleportVersion`): an older tbot refuses to start on the new key. New value `credential_ttl`; `certificate_ttl` is still honoured when `credential_ttl` is empty.

### Deprecated

- The `certificate_ttl` value is deprecated in favour of `credential_ttl`.

### Removed

- The old inline `zz_generated.update_chart.yaml`: it pushed with the shared taylorbot token, align-files does not manage it (no `installUpdateChart` in the team-file entry) and it never ran. Syncing the chart by hand stays as it is (giantswarm/giantswarm#2280).
- Remove `push-to-app-collection` jobs from `.circleci/config.yml`.

## [0.4.1] - 2026-02-25

### Added

- Add `io.giantswarm.application.audience` and `io.giantswarm.application.managed` chart annotations for Backstage visibility.

### Changed

- Fix kubernetes version label syntax when using Flux deployments.
- Migrate chart metadata annotations to OCI-compatible format.

## [0.4.0] - 2025-11-20

### Changed

- Use teleport v18.4.0

## [0.3.1] - 2025-05-08

### Changed

- Change ownership to Team Shield

## [0.3.0] - 2024-08-22

### Added

- Supports enabling cronjob by setting `cronjob.enabled`. Disabled by default.

### Removed

- Remove duplicate default identity output entry

## [0.2.0] - 2024-08-22

### Added

- Add cronjob to cleanup leftover teleport-kubeconfigs for deleted clusters.
- Improve README.

## [0.1.1] - 2024-08-21

### Added

- Label to Kubernetes secret created by teleport-tbot.

## [0.1.0] - 2024-08-21

### Changed

- Use teleport v16.1.4

## [0.0.9] - 2024-08-20

### Fixed

- Fixes an issue in tbot config file that caused tbot pod to CrashLoopBackOff.

## [0.0.8] - 2024-08-20

### Changed

- Outputs is now configurable.
- Certificate TTL value increased and configurable.

## [0.0.7] - 2024-08-19

### Added

- Added enabled flag to conditionally deploy helm chart.

### Changed

- Push to app catalog and app collection (CAPZ).

### Fixed

- Fixed potential vulnerability on `devctl` generated `github-workflows`.

## [0.0.6] - 2024-05-06

### Fixed

- Fixed cilium network policy, added `cluster` entity to egress rule.

### Changed

- Remove push to app catalog: default, control plane, app collections
- Switched to use recommended `proxy_server` over `auth_server` in tbot config.

## [0.0.5] - 2024-03-21

### Changed

- Removed chart tests
- Use standalone tbot-distroless image v15.1.7

## [0.0.4] - 2024-02-29

### Changed

- Rename identity output secret name

## [0.0.3] - 2024-02-28

### Fixed

- Chart to use `.Release.Namespace` namespace

## [0.0.2] - 2024-02-27

### Fixed

- Image `gsoci.azurecr.io/giantswarm/teleport-tbot:14.1.3` not found
- Duplicate `-tbot` in resource name

## [0.0.1] - 2024-02-22

- added: initial commits for teleport-tbot

[Unreleased]: https://github.com/giantswarm/teleport-tbot/compare/v0.5.1...HEAD
[0.5.1]: https://github.com/giantswarm/teleport-tbot/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/teleport-tbot/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/giantswarm/teleport-tbot/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/teleport-tbot/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/teleport-tbot/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/teleport-tbot/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/teleport-tbot/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/giantswarm/teleport-tbot/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.9...v0.1.0
[0.0.9]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.8...v0.0.9
[0.0.8]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/giantswarm/teleport-tbot/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/giantswarm/teleport-tbot/releases/tag/v0.0.1
