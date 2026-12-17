# Focus Veil

A macOS menu bar app that keeps the focused window clear and softly blurs and dims everything behind it.

- For people who get pulled away by busy windows in the background.
- Native AppKit app. No network access, no analytics.
- Needs only Accessibility access. No Screen Recording.

## Usage

- The menu bar control has an on/off toggle, an intensity slider and three background treatments.
- A deliberate left-right pointer shake also toggles the effect.
- The focused window gets a subtle animated edge and shadow so it sits above the veil.
- The veil is click-through, respects Reduce Motion and hides in Mission Control.

Background treatments:

- **Soft Frost** keeps more desktop color and detail.
- **Balanced** combines native blur with moderate dimming.
- **Deep Focus** adds stronger separation for distracting backgrounds.

## Install

There is no published release yet. Build and install from source (see [Install locally](#install-locally)).
When a release is out, download the DMG from [GitHub Releases](https://github.com/alialfredji/focus-veil/releases), open it and drag **Focus Veil** into **Applications**. Launch the app and grant Accessibility access when macOS asks.

## System requirements

- macOS 14 or later
- Apple Silicon (`arm64`) or Intel (`x86_64`)

No Screen Recording permission is required. Focus tracking and the pointer-shake gesture use Accessibility access; the app does not use screen capture.

## Build

Building from source requires Xcode command-line tools with Swift 6.2 or later.

From this directory:

```sh
./scripts/build-app.sh
```

The build script runs tests, creates a universal `arm64 + x86_64` executable, assembles `dist/Focus Veil.app`, signs it with the first installed Apple Development identity, verifies the signature, and creates both `dist/Focus-Veil-0.1.0.zip` and `dist/Focus-Veil-0.1.0.dmg`.

If no Apple Development identity is available, the script warns before using ad-hoc signing. In that case, macOS may request Accessibility approval again after rebuilding.

## Install locally

```sh
./scripts/install-local.sh
```

This builds first, refuses to replace a running Focus Veil process, installs the bundle at `/Applications/Focus Veil.app`, verifies its signature, and launches it. Use `--skip-build` only when `dist/Focus Veil.app` is already a verified build:

```sh
./scripts/install-local.sh --skip-build
```

## Permissions

Focus Veil asks only for Accessibility access. It never requests Screen Recording permission. If Accessibility access is unavailable or revoked, the effect fails open by showing no overlay.

## Current limitations

- No launch-at-login support, updater, analytics, or network access is included.
- Development builds are not notarized. Only DMGs published through `scripts/release-app.sh` are intended for distribution to other Macs.

## Docs

- [Publish a release](docs/RELEASING.md) (maintainers)

## Uninstall

Quit Focus Veil, then delete `/Applications/Focus Veil.app`. There are no helper processes, launch agents, or other files to remove.
