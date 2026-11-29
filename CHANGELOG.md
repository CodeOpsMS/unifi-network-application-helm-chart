# Changelog

## 1.0.6 — 2026-11-29 (unreleased)

- Update the LinuxServer image from `10.6.109-ls154` to `10.6.109-ls156` and pin its verified AMD64/ARM64 index digest. UniFi remains at 10.6.109.
- Include OpenJDK 25, glibc and APT fixes documented in [USN-9157-1](https://ubuntu.com/security/notices/USN-9157-1), [USN-9065-1](https://ubuntu.com/security/notices/USN-9065-1) and [USN-8996-1](https://ubuntu.com/security/notices/USN-8996-1), plus Perl and base-files package updates.
- Preserve the values API, templates, database configuration, ports, probes, persistence and Java heap settings after comparing unchanged upstream Dockerfiles, startup scripts and OCI runtime configuration.
- Align runtime image expectations and document the [ls156 compatibility review](docs/unifi-ls156-review.md). Update published installation examples to release 1.0.5.
- Wait for newly created GitHub release drafts to become visible before uploading assets. Bound retries to 60 seconds, preserve the original tested archive, and reject API errors or already-published releases.
- Add regressions for delayed and permanently missing drafts, API errors, and publication during draft lookup.

## 1.0.5 — 2026-11-17

- Update the LinuxServer image from `10.6.109-ls153` to `10.6.109-ls154` and pin its verified AMD64/ARM64 index digest. UniFi remains at 10.6.109.
- Include OpenJDK 25, PCRE2 and CA certificate package updates documented in [USN-9004-1](https://ubuntu.com/security/notices/USN-9004-1), [USN-8974-1](https://ubuntu.com/security/notices/USN-8974-1) and [USN-9001-1](https://ubuntu.com/security/notices/USN-9001-1).
- Preserve the values API, templates, external MongoDB, ports, storage, probes and Java heap settings after comparing unchanged Dockerfiles, startup scripts and OCI runtime configuration.
- Update the integration runner's expected image digests and document the [image compatibility review](docs/unifi-ls154-review.md). Runtime evidence for ls153 does not certify ls154.
- Align published installation examples with release 1.0.4 while preparing 1.0.5 for the existing automatic release workflow after merge.

## 1.0.4 — 2026-11-04

- Update UniFi Network Application from 10.6.106 to 10.6.109 and the LinuxServer image from `10.6.106-ls150` to `10.6.109-ls153`, pinning the verified AMD64/ARM64 index digest.
- Include the revocation of compromised eMudhra CA certificates documented in the [UniFi 10.6.109 release notes](https://community.ui.com/releases/UniFi-Network-Application-10-6-109/772020d5-1426-4015-bbd6-631d28803933), plus updated base-image packages.
- Preserve the values API, external MongoDB, ports, persistence, probes and Java heap settings after reviewing unchanged upstream Dockerfiles, startup scripts and OCI runtime configuration.
- Align runtime version/digest assertions and required release evidence with 10.6.109. Reject runtime reports from the previously published application version and document the [compatibility review](docs/unifi-10.6.109-review.md).
- Automate new chart releases after merges to `main`, including isolated Kubernetes integration tests, tag and release creation, GHCR publication and GitHub Pages deployment. Preserve exact tested archives and reject changed charts without a version bump.

## 1.0.3 — 2026-10-21

- Update the LinuxServer image from `10.6.106-ls147` to `10.6.106-ls150` and pin its verified AMD64/ARM64 index digest. UniFi remains at 10.6.106.
- Include updated curl, OpenSSL and SQLite packages with fixes documented in [USN-8820-1](https://ubuntu.com/security/notices/USN-8820-1), [USN-8861-1](https://ubuntu.com/security/notices/USN-8861-1) and [USN-8775-1](https://ubuntu.com/security/notices/USN-8775-1). The image also updates rust-coreutils.
- Preserve the values API, templates, database configuration, ports, probes, storage and Java heap settings; upstream Dockerfiles and application startup scripts are unchanged.
- Update the integration runner's expected index and AMD64 image digests and document the [image compatibility review](docs/unifi-ls150-review.md). The 1.0.2 runtime evidence does not certify this new image.

## 1.0.2 — 2026-09-25

- Update UniFi Network Application from 10.6.101 to 10.6.106 and the LinuxServer image from `10.6.101-ls145` to `10.6.106-ls147`, pinning its verified AMD64/ARM64 index digest.
- Include OpenJDK 25 and curl security updates from the image package inventory: [USN-8783-1](https://ubuntu.com/security/notices/USN-8783-1) and [USN-8670-3](https://ubuntu.com/security/notices/USN-8670-3). Mark the chart as containing security updates.
- Preserve the values API, external MongoDB configuration, persistent storage, ports, probes and Java heap settings; the upstream Dockerfiles and application startup scripts have not changed.
- Align runtime version/digest assertions and required release evidence with 10.6.106. Add regressions against inconsistent image metadata and evidence from the previous application version.
- Document upstream changes, image verification and explicit image-pin handling during upgrades in the [10.6.106 review](docs/unifi-10.6.106-review.md).
- Publish the exact archive after successful Helm 3/4 validation and all 13 SUSE-AI integration checks, including cleanup of the test namespace and five volumes.

## 1.0.1 — 2026-09-11

- Reject CPU requests above CPU limits, including equivalent millicore and core quantities, and reject generated Service names invalid on supported Kubernetes versions.
- Keep local health checks direct when proxy environment variables are configured. Allow the same NodePort number for TCP and UDP while rejecting duplicates within one protocol.
- Expand render, negative-diagnostic, actual probe-command and Kubernetes 1.25/1.34 schema coverage.
- Bind validation and runtime evidence to the actual committed source and a private immutable test-package copy. Require complete, strictly typed release evidence even under Python optimization.
- Add offline regressions for release gates, source changes, archive identity and test ownership. Verify local UniFi login and a protected API in fresh sessions after setup, restarts and upgrade.
- Add an optional disposable browser-review runner with verified package provenance, bounded forwarding and cleanup.

## 1.0.0

- Initial CodeOpsMS release for the LinuxServer UniFi Network Application image and separately operated MongoDB.
- Single application Deployment with Recreate updates, configurable probes requiring UniFi's `meta.up` status, configurable Java heap, persistent `/config`, and PVC retention.
- Existing-Secret database credentials, explicit database connection settings, and schema validation.
- Mixed TCP/UDP Service with optional portal, speed-test, and syslog ports; optional TLS Ingress with an HTTPS backend.
- Helm checks, an opt-in isolated cluster smoke test, Pages/OCI release workflow, installation examples, and a German operations and migration guide.

Deployment and migration validation are reported per run; this changelog does not certify a particular cluster or a source-controller restore.
