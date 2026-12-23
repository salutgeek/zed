# Zed Dev (unofficial fork)

This is a personal fork of [Zed](https://github.com/zed-industries/zed) that makes long agent chats easier to read and gives the tabs a rounder look. It is not made or supported by Zed Industries. For the official editor, go to [zed.dev](https://zed.dev).

![Zed Dev with rounded window tabs, separate file tabs and a Claude chat with its question pinned at the top](./.github/readme/window.png)

## What it adds

| Feature | Setting in `agent` | Written by |
|---|---|---|
| Steps of the same kind fold into one row, such as "Ran 3 commands" | `"tool_call_display": "grouped"` | [johnseth97](https://github.com/johnseth97), for [pull request 66008](https://github.com/zed-industries/zed/pull/66008) |
| Your question stays at the top of the chat while you scroll | `"sticky_user_messages": true` | [ronharel02](https://github.com/ronharel02), for [pull request 57517](https://github.com/zed-industries/zed/pull/57517) |
| The pinned question shows in full, and an arrow folds it to one line | Comes with the setting above | [salutgeek](https://github.com/salutgeek) |
| Resting the mouse on a link in a chat shows its address | Always on | [salutgeek](https://github.com/salutgeek) |
| Window tabs look like the native macOS ones, and file tabs like those of VS Code | Always on; the colors come from your theme | [salutgeek](https://github.com/salutgeek) |

The two settings are off by default. Zed Dev shares its settings file with the official Zed, so put them in a `dev` section, which only Zed Dev reads:

```json
{
  "dev": {
    "agent": {
      "tool_call_display": "grouped",
      "sticky_user_messages": true
    }
  }
}
```

### The pinned question

It stays at the top while you scroll through the answer. The arrow on its right folds it to one line, and **Jump to Message** takes you back to it.

![The same chat with its pinned question shown in full, and folded to one line](./.github/readme/pinned-question.png)

### Folded steps

Click a row to see its steps.

<img src="./.github/readme/grouped-steps.png" alt="A chat where the steps are folded into rows such as Ran 4 commands and Read 1 file" width="640">

## Install

On a Mac with Apple silicon:

```sh
brew install --cask salutgeek/tap/zed-dev
```

The app is called **Zed Dev** and can be installed next to the official Zed. It is not signed by an Apple developer account, so macOS blocks it the first time you open it. To allow it, go to **System Settings → Privacy & Security** and click **Open Anyway**.

Zed Dev does not update itself. Run `brew upgrade --cask zed-dev` to get a newer build.

## Build it yourself

Install the [macOS dependencies](./docs/src/development/macos.md), then run:

```sh
script/build-zed-dev
```

The app ends up in `target/zed-dev`. `script/release-zed-dev` builds it and publishes it as a release of this fork without waiting for the weekly job.

## Staying up to date with Zed

A [daily job](./.github/workflows/sync-upstream.yml) merges Zed's `main` branch into this one. If Zed changed the same lines as this fork, the job fails without pushing anything, and the conflict has to be fixed by hand.

A [weekly job](./.github/workflows/release-zed-dev.yml) then tests that code, builds the app and publishes it as a [release](https://github.com/salutgeek/zed/releases). It publishes nothing if a test fails or if there is no new code. The Homebrew tap picks up new releases by itself.

## License

Same as Zed. See [Licensing](#licensing) below.

---

The rest of this page is Zed's original README.

# Zed

[![Zed](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/zed-industries/zed/main/assets/badge/v0.json)](https://zed.dev)
[![CI](https://github.com/zed-industries/zed/actions/workflows/run_tests.yml/badge.svg)](https://github.com/zed-industries/zed/actions/workflows/run_tests.yml)

Welcome to Zed, a high-performance, multiplayer code editor from the creators of [Atom](https://github.com/atom/atom) and [Tree-sitter](https://github.com/tree-sitter/tree-sitter).

![Zed screenshot](./assets/readme/screenshot.png)

---

### Installation

On macOS, Linux, and Windows you can [download Zed directly](https://zed.dev/download) or install Zed via your local package manager ([macOS](https://zed.dev/docs/installation#macos)/[Linux](https://zed.dev/docs/linux#installing-via-a-package-manager)/[Windows](https://zed.dev/docs/windows#package-managers)).

Other platforms are not yet available:

- Web ([tracking discussion](https://github.com/zed-industries/zed/discussions/26195))

### Developing Zed

- [Building Zed for macOS](./docs/src/development/macos.md)
- [Building Zed for Linux](./docs/src/development/linux.md)
- [Building Zed for Windows](./docs/src/development/windows.md)

### Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for ways you can contribute to Zed.

Also... we're hiring! Check out our [jobs](https://zed.dev/jobs) page for open roles.

### Licensing

Zed source code is licensed primarily under GPL-3.0-or-later, with Apache-2.0 components where marked.

License information for third party dependencies must be correctly provided for CI to pass.

We use [`cargo-about`](https://github.com/EmbarkStudios/cargo-about) to automatically comply with open source licenses. If CI is failing, check the following:

- Is it showing a `no license specified` error for a crate you've created? If so, add `publish = false` under `[package]` in your crate's Cargo.toml.
- Is the error `failed to satisfy license requirements` for a dependency? If so, first determine what license the project has and whether this system is sufficient to comply with this license's requirements. If you're unsure, ask a lawyer. Once you've verified that this system is acceptable add the license's SPDX identifier to the `accepted` array in `script/licenses/zed-licenses.toml`.
- Is `cargo-about` unable to find the license for a dependency? If so, add a clarification field at the end of `script/licenses/zed-licenses.toml`, as specified in the [cargo-about book](https://embarkstudios.github.io/cargo-about/cli/generate/config.html#crate-configuration).

## Sponsorship

Zed is developed by **Zed Industries, Inc.**, a for-profit company.

If you’d like to financially support the project, you can do so via GitHub Sponsors.
Sponsorships go directly to Zed Industries and are used as general company revenue.
There are no perks or entitlements associated with sponsorship.
