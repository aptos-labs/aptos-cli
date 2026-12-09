# Changelog

All notable changes to `@aptos-labs/aptos-cli` npm package will be documented in this file.

## [3.0.2] - 2026-12-09

### Fixed

- **Windows CLI zip extraction**: Extract downloaded Windows archives with `tar.exe` via `execFileSync` instead of PowerShell `Expand-Archive`, and fail loudly if the extracted binary is missing ([#49](https://github.com/aptos-labs/aptos-cli/pull/49)).

### Changed

- **Dependencies & tooling**: Updated `commander` (`^15.1.0`), `@biomejs/biome` (`^2.6.8`), `@types/node` (`^26.6.6`), `vitest` (`^5.1.1`), and `pnpm` (`12.23.0`), and migrated overrides to `pnpm-workspace.yaml` ([#43](https://github.com/aptos-labs/aptos-cli/pull/43), [#48](https://github.com/aptos-labs/aptos-cli/pull/48)).
- **CI/CD publishing**: Standardized npm publishing in `.github/workflows/publish.yml` with OIDC trusted publishing (`environment: npm-publish`) and pnpm Staged Publishing ([#42](https://github.com/aptos-labs/aptos-cli/pull/42), [#50](https://github.com/aptos-labs/aptos-cli/pull/50), [#51](https://github.com/aptos-labs/aptos-cli/pull/51), [#52](https://github.com/aptos-labs/aptos-cli/pull/52)).

## [3.0.1] - 2026-10-16

### Changed

- **Node.js 22.12 or newer**: The engine range now matches Commander 15.
- **Dependencies**: Commander 15, TypeScript 7, Vitest 5, and Biome 2.5. Transitive Vite, PostCSS, and Picomatch floors are raised to patched releases.
- **Documentation**: Added CLI usage examples (`--help` and `move compile`) to README.md.

## [3.0.0] - 2026-04-14

### Breaking

- **Major version bump**: 2.0.0 → 3.0.0
- **Removed deprecated `getOS()`**: All callers migrated to `getPlatformInfo()`.

### Added

- **Checksum verification**: Downloads are verified against SHA256 digests from the GitHub API before extraction. Gracefully skips if digest is unavailable.
- **Windows ARM64 support**: Falls through to x86_64 binary, which runs via Windows built-in emulation.
- **Platform restrictions**: Added `os` and `cpu` fields to package.json to signal Node.js-only, supported architectures (x64, arm64).

### Changed

- **ESM clean script**: Replaced CJS `require()` workaround in the `clean` script with ESM `import()`.
- **tsconfig cleanup**: Removed unnecessary `esModuleInterop` and `preserveConstEnums` options; added explicit `types: ["node"]`.
- **Build output**: Test files (`*.test.ts`) are no longer compiled to `dist/` or shipped in the npm package.
- **Shell injection hardening**: Unix install uses `execFileSync` with argument arrays instead of shell-interpolated strings.
- **Robust version parsing**: Uses regex extraction instead of fragile string splitting.
- **Consistent `node:` prefix**: All `vi.mock()` calls in tests use the `node:` protocol prefix.

## [2.0.0] - 2026-03-26

### Breaking

- **Node.js 22+ required**: Minimum engine version raised from Node 18 to Node 22.
- **ESM-only package**: Package is now `"type": "module"` with no CommonJS fallback.

### Changed

- **Biome for linting/formatting**: Replaced ESLint + Prettier with Biome.
- **CI/CD improvements**: Added GitHub Actions workflows for testing, linting, and publishing.
- **CLAUDE.md**: Added project documentation for Claude Code.

## [1.2.0] - 2026-01-27

### Added

- **Custom binary path support**: Added `--binary-path` option to use an existing Aptos CLI binary instead of downloading one ([#26](https://github.com/aptos-labs/aptos-cli/pull/26))
- **Specific version installation**: Added support for `APTOS_CLI_VERSION` environment variable to install or update to a specific CLI version ([#30](https://github.com/aptos-labs/aptos-cli/pull/30))
- **CI/CD artifact support**: Added example Move project and GitHub Actions workflow for building Move artifacts (publish/upgrade payloads) in CI/CD pipelines ([#29](https://github.com/aptos-labs/aptos-cli/pull/29))

### Fixed

- **Exit code piping**: Non-zero exit codes from the Aptos CLI are now properly forwarded to the parent process ([#28](https://github.com/aptos-labs/aptos-cli/pull/28))

### Improved

- **Cross-platform compatibility**: Major improvements to support more platforms ([#27](https://github.com/aptos-labs/aptos-cli/pull/27))
  - Added proper architecture detection (x86_64 vs ARM64) for macOS and Linux
  - Added support for macOS ARM64 (Apple Silicon) with `macos-arm64` target
  - Added support for Linux ARM64 with `Linux-aarch64` target
  - Detect Ubuntu version from `/etc/os-release` (22.04, 24.04, or generic Linux)
  - Aligned installation with official Aptos install scripts from aptos.dev
  - Fixed Windows temp directory handling (uses `%TEMP%` instead of hardcoded path)
  - Added cleanup of temporary files after installation
  - Improved error handling for network errors

## [1.1.0]

- Initial stable release with Homebrew support on macOS
- GitHub direct download for Linux and Windows
- Auto-upgrade functionality via `--update` flag
- Auto-install functionality via `--install` flag
