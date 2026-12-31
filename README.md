# PHX EmberTrace 0.8 Beta

*[German documentation](docs/de/README.md)*

PHX EmberTrace is a Windows application for finding files and for sorting
pictures, videos and audio files.

> **Beta:** Unexpected errors are possible. Try moving, sorting and deleting with
> copies first and keep an independent backup.
>
> **Not digitally signed:** Windows and your browser may warn about the installer.
> See [Installation](INSTALLATION.en.md).

[**Download for Windows**](https://github.com/MCJocky/PHX-EmberTrace-Releases/releases/download/v0.8.0-beta.1/PHX-EmberTrace-Setup.exe) · [Release v0.8.0-beta.1](https://github.com/MCJocky/PHX-EmberTrace-Releases/releases/tag/v0.8.0-beta.1)

![Main window, Phoenix theme](screenshots/en/01-main-window-phoenix.png)

## Features

- Search files by name, year and file type
- Show, copy or move the matches
- Sort media by year or into month folders
- Verify copies before originals are offered for deletion
- When a file name already exists, ask: replace, skip, keep both or cancel
- Move log with source, target and result
- Look for new versions on GitHub at start; installs only after you agree
- Dark, Light and Phoenix themes
- German, English, Dutch, French, Spanish and Polish

| File search | Sorting completed |
| --- | --- |
| ![File search](screenshots/en/02-file-search.png) | ![Completed sorting run](screenshots/en/04-sorting-completed.png) |

More pictures are in [screenshots/en](screenshots/en/). All files shown are artificial test data.

## Safety when sorting

EmberTrace first copies media to the target folder and checks the copies.
When sorting, originals are deleted only after your confirmation, and only if the
original and the copy match by SHA-256 immediately before. **Deletion is
permanent** (not the Recycle Bin).

If you choose “Replace”, the old file is moved to a `_replaced` subfolder
(`_ersetzt`, `_vervangen`, `_remplace`, `_reemplazado`, `_zastapione` in other
languages). Search and sorter skip these folders.

Moving and sorting from drive roots and from Windows or program folders is
blocked. Searching and copying from a drive root remain possible.

## Documents

- [System requirements](SYSTEM_REQUIREMENTS.en.md)
- [Installation and uninstallation](INSTALLATION.en.md)
- [Known limitations](KNOWN_LIMITATIONS.en.md)
- [Release notes](RELEASE_NOTES.en.md) · [Changelog](CHANGELOG.en.md)
- [Privacy](PRIVACY.en.md)
- [License](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
- [SHA-256 checksum](SHA256SUMS.txt)

## Reporting problems

Write to `phx.service@outlook.com` with your EmberTrace and Windows version, the
steps you took, what you expected and what happened, if possible with a screenshot
and the logs (three-dot menu → open the log folder).
**Logs contain file and folder paths.** Check them before sending.

Copyright © 2026 MCJocky. All rights reserved.
