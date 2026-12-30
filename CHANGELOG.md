# Changelog

## Unreleased · 1.2.4 (macOS build 7, Windows preview 1)

- Move [Codex Cloud Archive](https://github.com/worsonjack-lang/codex-cloud-archive) to its own repository. Existing desktop installations need no changes.

- License original desktop code under MIT. Include the license in new Mac and Windows packages.

- Warn users to save drafts and finish tasks before approving a restart on both platforms.
- Filter malformed proxy host fields on macOS before display or launch. Use ASCII DNS names, IPv4 or unscoped IPv6. Use punycode for internationalized hostnames.
- Validate Windows launch paths and bind proxy settings to the specific process started by the helper. Treat other instances as unverified.
- Create Dist when packaging Windows first. Add bilingual setup, verification and reporting instructions.

## [Windows 1.2.3 preview 1](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3-windows.1)

First self-contained x64 WinForms preview. Manual proxy detection, endpoint checks, normal close requests and window recovery. Native Windows validation pending.

## [macOS 1.2.3 build 6](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.3)

Check foreground window visibility, retry opening the existing instance and stop requesting focus when the user switches apps.

## [macOS 1.2.2 build 5](https://github.com/worsonjack-lang/codex-link/releases/tag/v1.2.2)

Apple Silicon desktop helper with Swift source and isolated launcher tests.
