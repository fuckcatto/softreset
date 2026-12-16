<img src="docs/readme/cover.svg" width="100%" alt="Softreset — project illustration">

<img src="docs/readme/access.svg" width="100%" alt="CLOSED SOURCE — Use the products as intended · source modification restricted">

<p><a href="#workspace"><img src="docs/readme/action-0.svg" width="180" alt="Workspace"></a> <a href="docs/console.md"><img src="docs/readme/action-1.svg" width="180" alt="Console"></a> <a href="#project-rules"><img src="docs/readme/action-2.svg" width="180" alt="Restrictions"></a></p>

## Overview

One Softreset product family: a web-based technician workspace and a separate native Windows console. This repository is the main product overview.

## Workspace

The web workspace documents diagnostics, procedures and reports. It does not directly inspect or modify a PC.

## Console

The native console is the Windows diagnostic component of Softreset. [Read the console overview](docs/console.md). The historical console repository remains separate until its source and releases can be migrated safely.

<details><summary>Product boundary</summary>

The workspace and console are separate implementations of one product family. Available builds may be used as intended; the underlying source is proprietary.

</details>

## Project rules

- You may use available Softreset products as intended.
- Do not copy, modify, reuse, redistribute or repackage Softreset source code without permission.
- Only perform diagnostic or administrative changes on devices you own or are authorized to manage.

<details><summary>Workspace setup</summary>

For the web workspace, run `npm install` and `npm run dev` from the project directory. The workspace stores data locally in the browser and does not directly inspect or change a PC.

</details>
