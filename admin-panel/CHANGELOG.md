# Changelog

## [1.6.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.5.0...v1.6.0) - 2026-12-21

### Features

* update Admin-panel to 3.6.0 (#42) ([91fc941](https://github.com/WebSpellChecker/admin-panel-helm/commit/91fc941e290ec1dae87698e6d81fda8d0dae06ea))

## [1.5.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.4.0...v1.5.0) - 2026-12-10

### Features

* update Admin-panel to 3.5.0 (#39) ([902b539](https://github.com/WebSpellChecker/admin-panel-helm/commit/902b5397dae9e53326cf78cd2f03714ac50bc847))

## [1.4.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.3.1...v1.4.0) - 2026-11-30

### Features

* update Admin-panel to 3.4.0 (#35) ([bd11f20](https://github.com/WebSpellChecker/admin-panel-helm/commit/bd11f20c8553f53191e3d299525ade651f36938d))

### Bug fixes

* update Admin-panel to 3.4.1 (#36) ([b5cfe33](https://github.com/WebSpellChecker/admin-panel-helm/commit/b5cfe33762bd10809c300d4bbfed0e04e79c2ec5))

## [1.3.1](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.3.0...v1.3.1) - 2026-11-15

### Bug fixes

* update Admin-panel to 3.3.1 (#33) ([16c148c](https://github.com/WebSpellChecker/admin-panel-helm/commit/16c148cedc7dd9ec69ab8adfd3b23b4730e14462))

## [1.3.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.2.0...v1.3.0) - 2026-11-13

### Features

* update Admin-panel to 3.3.0 ([275f9a8](https://github.com/WebSpellChecker/admin-panel-helm/commit/275f9a84480e40b2108848561bff0c4eaff547f9))

## [1.2.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.1.2...v1.2.0) - 2026-11-05

### Features

* update Admin-panel to 3.2.1 (#28) ([002ca55](https://github.com/WebSpellChecker/admin-panel-helm/commit/002ca553638116d47783c8397b0b2f18c766ced0))

## [1.1.2](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.1.1...v1.1.2) - 2026-10-22

### Bug fixes

* update Admin-panel to 3.1.2 (#21) ([7a7aeff](https://github.com/WebSpellChecker/admin-panel-helm/commit/7a7aeff62b8ff581aeafc8d9cb06e319e6422415))

## [1.1.1](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.1.0...v1.1.1) - 2026-10-13

### Bug fixes

* update Admin-panel to 3.1.1 (#18) ([78896fe](https://github.com/WebSpellChecker/admin-panel-helm/commit/78896feb3ae3cbd2cc5dfde89f3fea8be5572c8f))

## [1.1.0](https://github.com/WebSpellChecker/admin-panel-helm/compare/v1.0.0...v1.1.0) - 2026-10-07

### Features

* update Admin-panel to 3.1.0 (#13) ([c9a7c9c](https://github.com/WebSpellChecker/admin-panel-helm/commit/c9a7c9c0f9d206c4e70154fa455ba13d38a854dd))

## [1.0.0](https://github.com/WebSpellChecker/admin-panel-helm/releases/tag/v1.0.0) - 2026-10-05

### Features

* first release of the chart for WProofreader Admin-panel 3.0.0
* web, queue worker, and scheduler workloads from one application image
* `pre-install,pre-upgrade` hook Job for database migrations
* Gateway API and Ingress routing, optional cert-manager certificates, and same-origin routes to WProofreader Server
* chart-managed Secret or an existing Secret
* S3-compatible object storage and an optional ReadWriteMany volume for uploads
* health probes, a Helm test, web autoscaling, a PodDisruptionBudget, per-role scheduling, and an optional NetworkPolicy
* strict values validation, including rejection of unknown options and managed environment-variable overrides
* non-root security contexts, runtime seccomp profiles, dropped capabilities, and no automatic service-account token mounts
* installation, configuration, routing, and operations guides
