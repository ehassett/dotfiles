# dotfiles

My dotfiles configured with [chezmoi](https://www.chezmoi.io).

# Contents

- [dotfiles](#dotfiles)
- [Contents](#contents)
- [Contributing](#contributing)
- [Installation](#installation)
  - [Mac Workstation](#mac-workstation)
  - [Persistent Source](#persistent-source)
  - [One-shot](#one-shot)
  - [Other](#other)
- [Managed configuration](#managed-configuration)
  - [Packages](#packages)
  - [Editor extensions](#editor-extensions)
  - [Runtime management](#runtime-management)
  - [Apply behavior](#apply-behavior)

# Contributing

- Follow [conventional commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) for commits _and_ PR titles.
- Follow [GitHub Flow](https://githubflow.github.io) for branching strategy and PR process.

# Installation

## Mac Workstation

Clones and keeps the full repo but replaces the binary with `brew`.

**Prerequisites:**

- `git`: can be installed the Xcode Command Line Tools - `xcode-select --install`

**Command:**

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --purge-binary --apply ehassett
```

## Persistent Source

Clones and keeps the full source.

**Prerequisites:**

- [Install](https://www.chezmoi.io/install/) chezmoi however you'd like.

**Command:**

```bash
chezmoi init --apply ehassett
```

## One-shot

Configures dotfiles then removes both the source and the tool.

**Command:**

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --one-shot --depth 1 --apply ehassett
```

## Other

For alternative install options and init flags, refer to the [chezmoi docs](https://www.chezmoi.io/install/).

# Managed configuration

The repository manages:

- Packages, global development runtimes, and npm tools.
- Zsh configuration and plugins, Starship, and eza.
- Git configuration, signing, and work-specific identity.
- Vim configuration and plugins, VS Code settings, and editor extensions.
- iTerm2 preferences and profiles, and fonts.
- Optional private work configuration and Kiro links, plus macOS Keychain
  checks driven by the private repository.

Machine-specific choices are collected during `chezmoi init`. Private work
configuration and secret values are not stored in this repository.

## Packages

Package lists live in [`.chezmoidata/packages.toml`](.chezmoidata/packages.toml).
Installation uses Homebrew on macOS and Apt on Linux. The package script runs
when its rendered contents change.

## Editor extensions

Manage shared, personal-only, and work-only extensions in
[`.chezmoidata/ide-extensions.toml`](.chezmoidata/ide-extensions.toml). On macOS,
`chezmoi apply` installs missing shared and personal extensions in VS Code, or
shared and work extensions in Kiro when `work_machine` is enabled. It retries
failed installations on the next apply and does not uninstall extensions.

## Runtime management

On macOS, each apply manages the asdf tools declared in
[`.chezmoidata/packages.toml`](.chezmoidata/packages.toml). Explicit versions
bootstrap missing global defaults while existing defaults in `~/.tool-versions`
are preserved. Interactive runs offer the latest patch or stable release
(Terraform stays on 1.5.x). Accepting an upgrade changes only the global
default, never project files or repository pins. Global npm packages are
installed for the global Node version and its shims are refreshed.

Pruning requires confirmation and protects global requirements plus every
`.tool-versions` file scanned beneath `~/Developer` and the configured company
directory. Git metadata, Node dependencies, Terraform caches and virtual
environments are excluded. Symlinked directories are not traversed. A failed
scan or unsupported requirement stops pruning. Projects elsewhere are not
protected. Without an interactive terminal, upgrades and prune candidates
are reported but neither is performed.

## Apply behavior

Package installation runs before runtime management, followed by managed file
updates. Afterward, scripts apply the iTerm profile, configure the system,
install editor extensions, link private work configuration, and finally verify
Keychain entries. Platform and work-machine conditions disable inapplicable
steps.

Packages, system configuration, and iTerm profile application use `onchange`:
they run only when their rendered script contents change since their last
successful execution. The iTerm script includes a profile checksum and fails
on missing prerequisites so the next apply retries. Runtime management, editor
extensions, work linking, and Keychain checks run on every applicable apply.
