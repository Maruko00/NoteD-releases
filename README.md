# NoteD

NoteD is a fast desktop app for three everyday jobs:

- **Log viewer**: opens multi-gigabyte log files instantly, follows them live (like `tail -f`), colours lines by level and filters with regex.
- **Compare**: side-by-side diff that understands moved lines, plus a key-based compare for config files (`.config`/XML, JSON, YAML, `.properties`, `.ini`, `.env`) so reordered keys are not reported as changes.
- **Editor**: a lightweight text editor with syntax highlighting and many encodings (UTF-8, UTF-16, Windows-874/TIS-620, Shift-JIS and more).

This repository only hosts the release downloads. Get them from **[Releases](https://github.com/Maruko00/NoteD-releases/releases)**.

## Downloads

| System | File |
| --- | --- |
| Windows 10/11 x64, Windows Server 2016–2025 (Desktop Experience) | `NoteD_<version>_x64_en-US.msi` (installer, needs admin) or `NoteD-portable-win-x64.zip` (no install) |
| macOS 11+ on Apple Silicon | `NoteD_<version>_macos-arm64.dmg` or `NoteD-portable-macos-arm64.zip` |

Check your download against `SHA256SUMS.txt` / `SHA256SUMS-macos.txt` in the same release.

## First launch

The builds are not code-signed yet, so the system warns you the first time:

- **Windows:** SmartScreen → **More info** → **Run anyway**.
- **macOS:** right-click `NoteD.app` → **Open**, or run `xattr -dr com.apple.quarantine /Applications/NoteD.app`.

## Portable mode

Keep the empty `portable.ini` next to `noted.exe` (Windows) or `NoteD.app` (macOS). Settings are then stored in a `NoteD-data` folder beside the app instead of your user profile.

## Privacy

NoteD works offline and collects no data. See [PRIVACY.md](PRIVACY.md).
