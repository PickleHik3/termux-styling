# Termux:Styling

> **Fork notice — [Termux Launcher](https://github.com/PickleHik3/termux-launcher) companion builds.**
> This fork publishes Termux:Styling releases in three editions matching the launcher's editions:
>
> - **Termux edition** (`com.termux.styling`, plain release tags, e.g. `v0.32.1`) — pairs with the `com.termux` launcher edition.
> - **Trmx edition** (`io.trmx.tl.styling`, `trmx-` release tags, e.g. `trmx-v0.32.3`) — pairs with the `io.trmx.tl` launcher edition and installs alongside official Termux and official Termux:Styling.
> - **VAJ edition** (`io.vaj.tl.styling`, `-vaj` release tags, e.g. `v0.32.1-vaj`) — pairs with the `io.vaj.tl` launcher edition and installs alongside official Termux and official Termux:Styling.
>
> Install the release whose tag matches your launcher edition. Add-ons must share the launcher's signing key and package family, so official F-Droid builds will not pair with the launcher.

[![Build status](https://github.com/termux/termux-styling/workflows/Build/badge.svg)](https://github.com/termux/termux-styling/actions)
[![Join the chat at https://gitter.im/termux/termux](https://badges.gitter.im/termux/termux.svg)](https://gitter.im/termux/termux)

A [Termux](https://termux.org) add-on app to customize the terminal font and
color theme.

When developing (or packaging), note that this app needs to be signed with the
same key as the main Termux app in order to have the permission to modify the
required font or color files.

## Installation

Termux:Styling application can be obtained from [F-Droid](https://f-droid.org/en/packages/com.termux.styling/).

Additionally we provide per-commit debug builds for those who want to try
out the latest features or test their pull request. This build can be obtained
from one of the workflow runs listed on [Github Actions](https://github.com/termux/termux-styling/actions/workflows/github_action_build.yml?query=branch%3Amaster+event%3Apush)
page.

Signature keys of all offered builds are different. Before you switch the
installation source, you will have to uninstall the Termux application and
all currently installed plugins. Check https://github.com/termux/termux-app#Installation for more info.

## How to use

1. When inside Termux, long press anywhere on the terminal.
2. Select `More...` in the resulting dialog.
3. Select `Style` in the next dialog.
4. Click either `CHOOSE COLOR` or `CHOOSE FONT` depending on what you want to customize.
