# Defaulter

[日本語](README.ja.md)

A Unity Editor tool for batch-switching Write Defaults settings across Animator Controllers.

## Overview

- **Unity Version:** 6000.0.67f1
- **Menu:** `nur_ieren > Defaulter`

## Features

- **Target selection** — Specify Animator Controllers directly or select a GameObject hierarchy.
- **Multiple-file selection** — Drag and drop multiple Animator Controllers or Animator Override Controllers, or add them through object fields.
- **Automatic Animator Controller detection** — Searches Animator components and scans serialized references on all components in the specified hierarchy for Animator Controller references.
- **Batch Write Defaults switching** — Changes target states to ON or OFF.

## How to use

1. Copy the files in this repository to `Assets/nur_ieren/Defaulter` in your Unity project.
2. Open `nur_ieren > Defaulter`.
3. Specify how to select targets.
   - **File selection** — Drag and drop Animator Controllers or Animator Override Controllers, or add them directly through object fields.
   - **GameObject selection** — Specify a GameObject and search its hierarchy for references to Animator Controllers. Any found Animator Override Controllers are resolved to their underlying Animator Controllers.
4. Select the new Write Defaults value.
   - `Set ON (1 / true)`
   - `Set OFF (0 / false)`
5. Click `Preview` to check the target Animator Controllers and the number of states that need to be changed.
6. Click `Run Batch Switch` and confirm in the confirmation dialog.

## Important notes

- Controllers in read-only locations, such as packages, cannot be modified and are skipped with a note in the preview and log.
- Canceling an operation stops further processing, but controllers already processed remain changed.

## Author

- nur_ieren
- vor_ges

## License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (SPDX: `PolyForm-Noncommercial-1.0.0`).

- Noncommercial use, modification, and redistribution are permitted for personal use, hobbies, research, educational institutions, nonprofit organizations, and public institutions.
- Commercial use, including use for business purposes by companies, is not permitted.
- When redistributing this software, you must include a copy of the license terms (or the URL above) and the following `Required Notice` line.
- This is a source-available license, not an open-source license as defined by the Open Source Initiative (OSI).

`Required Notice: Copyright (C) 2026 vor_ges and nur_ieren`
