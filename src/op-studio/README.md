
# OP Studio (op-studio)

Install the OP Studio (formerly OpenPencil, ZSeven-W/op-studio) 'op' CLI and the headless 'openpencil-desktop' binary from GitHub Releases. Requires glibc 2.39 or later. This is not openpencil.dev.

## Example Usage

```json
"features": {
    "ghcr.io/P-manBrown/devcontainer-features/op-studio:1": {}
}
```

## Options

| Options Id | Description | Type | Default Value |
|-----|-----|-----|-----|
| version | Version to install: 'latest' or an exact release version (e.g. '0.11.1'). | string | latest |

## Which OP Studio

This Feature installs OP Studio by ZSeven-W ([ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio)), which was named OpenPencil (`ZSeven-W/openpencil`) before v0.10.0: the `op` CLI and the windowless `openpencil-desktop` binary from its GitHub Releases. It is not openpencil.dev (Danila Poyarkov) or the Homebrew core `openpencil` cask, which are different projects that share the former name. The desktop binary and `OPENPENCIL_DESKTOP_BIN` still use the former name upstream.

## Requirements

- glibc 2.39 or later, for example Ubuntu 24.04 or Debian 13 base images.
- x86_64 or aarch64 Linux.

Debian 12-based images (for example `node:22-bookworm`, glibc 2.36) fail at build time with a message that names the glibc found.

## Version

The `version` option defaults to `latest`, the newest stable release at build time. Set an exact version (for example `0.11.1`) for reproducible builds; prereleases such as `0.8.5` can only be selected this way. Each downloaded archive is checked against the Release's `SHA256SUMS.txt` before it is unpacked.

## Headless use

```bash
op start --headless --file design.op
op status
op tools
op <tool> key=value
op stop
```

`OPENPENCIL_DESKTOP_BIN` is preset to `/usr/local/share/op-studio/openpencil-desktop`, so `op start --headless` finds the desktop binary without extra setup.

## Conflicts

The 1Password CLI is also named `op`. The install fails if another `op` is present at `/usr/local/bin/op` or anywhere else on `PATH` (the 1Password apt package uses `/usr/bin/op`). The existing file is left unchanged. An `op` that is installed after this Feature is not detected.

## Licenses

The font notices shipped with `openpencil-desktop` are kept in `/usr/local/share/op-studio/font-notices/`.


---

_Note: This file was auto-generated from the [devcontainer-feature.json](https://github.com/P-manBrown/devcontainer-features/blob/main/src/op-studio/devcontainer-feature.json).  Add additional notes to a `NOTES.md`._
