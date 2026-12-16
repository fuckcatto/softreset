<img src="docs/readme/cover.svg" width="100%" alt="Softreset — project illustration">

<img src="docs/readme/access.svg" width="100%" alt="CLOSED SOURCE — Public workspace · restricted Windows console">

<p><a href="#workspace"><img src="docs/readme/action-0.svg" width="180" alt="Workspace"></a> <a href="docs/console.md"><img src="docs/readme/action-1.svg" width="180" alt="Console"></a> <a href="#project-rules"><img src="docs/readme/action-2.svg" width="180" alt="Restrictions"></a></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/overview-dark.svg"><source media="(prefers-color-scheme: light)" srcset="docs/readme/overview-light.svg"><img src="docs/readme/overview-dark.svg" width="100%" alt="Browser; restricted Windows console; In development; Closed source; Public workspace; restricted console; Guided diagnostics; Session records; Measured reports"></picture>

## Overview

One Softreset product family: a web-based technician workspace and a separate native Windows console. This repository is the main product overview.

## Workspace

The web workspace documents diagnostics, procedures and reports. It does not directly inspect or modify a PC.

## Console

The native console is the restricted Windows diagnostic component of Softreset; it is not for public use. [Read the console overview](docs/console.md). The historical console repository remains separate until its source and releases can be migrated safely.

<details><summary>Product boundary</summary>

The workspace and console are separate implementations of one product family. The web workspace may be used as intended. The Windows console is restricted to authorized users. Both implementations are proprietary.

</details>

## Project rules

- You may use the web workspace as intended. The Windows console is not authorized for public use, downloading or installation.
- Do not copy, modify, reuse, redistribute or repackage Softreset source code without permission.
- Only perform diagnostic or administrative changes on devices you own or are authorized to manage.

<details><summary>Workspace setup</summary>

For the web workspace, run `npm install` and `npm run dev` from the project directory. The workspace stores data locally in the browser and does not directly inspect or change a PC.

</details>

<details><summary><b>Development record &amp; technical information</b></summary>

Browser-based session workflow. Native Windows console is restricted and not for public use.

- Platform: Browser; restricted Windows console
- Source: Closed source
- Product: Public workspace; restricted console
- Published GitHub release: None at the December 16, 2026 snapshot.
- [Commit history](https://github.com/fuckcatto/softreset/commits) · [Release history](https://github.com/fuckcatto/softreset/releases) · [Social artwork](docs/readme/social-preview.svg)

</details>
