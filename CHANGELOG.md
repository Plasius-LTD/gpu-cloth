# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project adheres to SemVer.

## [Unreleased]

## [0.1.14] - 2026-12-02

- Patch the compatible development process-launcher lock entry and retain installed argument-parser/child-process regressions (#46).

- Align the tokenless publication client, final main check and isolated npm configuration with the Schema release contract (#46).

## [0.1.13] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

## [0.1.12] - 2026-11-17

### Fixed

- Restore automatic schema-template npm publication and validate renewed trusted publishing with a sealed package inventory.

- **Changed**
  - Refreshed compatible @plasius/* lockfile resolutions to the latest published releases.
 - Routed reviewed CI through the organisation's quarantined public runner group while retaining explicit platform labels.
  - Updated the runtime `@plasius/gpu-shared` baseline to `^1.1.1` and refreshed the fixed esbuild resolution.
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - Enabled exact-head manual CI dispatch for reviewed release validation.

- **Fixed**
  - Disabled package-manager caching on self-hosted CI to prevent cache-save
    cleanup stalls from blocking the validation queue.

- **Security**
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.

## [0.1.11] - 2026-07-01

- **Added**

- **Changed**
  - Updated the runtime `@plasius/gpu-shared` dependency baseline to
    `^1.0.2`.

- **Fixed**

- **Security**

## [0.1.10] - 2026-06-29

- **Added**

- **Changed**
  - Updated `@plasius/gpu-shared` to the latest stable `1.x` baseline and
    regenerated the package lockfile from a clean install.

- **Fixed**

- **Security**

## [0.1.9] - 2026-06-22

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.8] - 2026-06-22

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.7] - 2026-06-16

- **Added**
  - Added deterministic cloth material descriptors to cloth representation
    plans so renderer integrations can carry sheen, roughness, normal-detail,
    and double-sided surface intent per band.
  - Added `createClothWavefrontSceneSourceAdapter(...)` so cloth geometry can
    emit wavefront-compatible mesh, material, and representation-band metadata.

- **Changed**

- **Fixed**

- **Security**

## [0.1.4] - 2026-05-13

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.3] - 2026-05-13

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.2] - 2026-04-02

- **Added**
  - Contract tests that lock the browser demo to the public
    `@plasius/gpu-shared` package surface.

- **Changed**
  - Updated the README to clarify that the cloth harbor demo consumes the
    shared runtime through the published package surface.

- **Fixed**
  - Removed the cloth demo's deep import of `@plasius/gpu-shared` internals in
    favor of an import-map-backed package import.

- **Security**

## [0.1.1] - 2026-03-23

- **Added**

- **Changed**

- **Fixed**

- **Security**

## [0.1.0] - 2026-03-21

### Added

- A browser-based 3D harbor demo focused on cloth continuity.

### Changed

- `gpu-cloth/demo/` now delegates its 3D harbor scene to the shared
  `@plasius/gpu-shared` showcase runtime instead of carrying a package-local copy
  of the renderer and loader logic.
- `npm run demo` still serves the browser demo, while `npm run demo:example`
  keeps the original console example path.
- The harbor runtime now renders stronger near-field shadow projection and
  reflection accents so cloth continuity is shown under a more ray-traced
  lighting look.

## [0.1.0] - 2026-03-19

### Added

- Initial `@plasius/gpu-cloth` package scaffold.
- Cloth representation-band planning for near, mid, far, and horizon ranges.
- Continuity envelope contracts for shared silhouette and motion identity across
  range changes.
- Stable snapshot and worker-manifest planning compatible with
  `@plasius/gpu-worker` and `@plasius/gpu-performance`.
- ADRs, TDRs, design documentation, demo example, and contract/unit tests.

[0.1.0]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.0
[0.1.1]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.4
[0.1.7]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.11

[Unreleased]: https://github.com/Plasius-LTD/gpu-cloth/compare/v0.1.14...HEAD
[0.1.12]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/gpu-cloth/releases/tag/v0.1.14
