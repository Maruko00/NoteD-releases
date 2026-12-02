# NoteD Privacy Policy

Effective date: December 2, 2026

NoteD is a desktop application for viewing log files, comparing files and editing text on Windows and macOS. This policy explains what NoteD does with your information.

## Summary

NoteD does not collect, send or share any personal data. It works entirely offline on your computer.

## Information NoteD does not collect

- NoteD has no accounts, no sign-in and no registration.
- NoteD contains no analytics, telemetry, advertising or crash-reporting code.
- NoteD does not connect to the internet. It does not upload your files, their contents or any information about your computer.
- NoteD does not check for updates automatically.

## Information stored on your computer

To remember your preferences, NoteD saves a small settings file (`settings.toml`) and your highlight profiles on your own computer. This data never leaves your device. It includes:

- the list of recently opened files (their file paths);
- the viewing mode chosen for each file (Log or Editor);
- display preferences such as font size, word wrap and follow mode;
- the window size and position.

Where it is stored:

- Windows: `%APPDATA%\NoteD`
- macOS: `~/Library/Application Support/NoteD`
- Portable version: the `NoteD-data` folder next to the application

You can delete this data at any time by deleting that folder. Uninstalling NoteD does not remove it automatically.

## Your files

NoteD reads and writes only the files you choose to open, compare or save. When you save, NoteD may briefly create a temporary file in the same folder, which it replaces or removes as part of the save. Your files are never copied or sent anywhere else.

## Clipboard

NoteD reads the clipboard only when you paste and writes to it only when you copy or cut.

## Communication between NoteD windows

When you open a file while NoteD is already running, the new instance passes the file path to the running one through a local channel on your computer (a named pipe on Windows, a local socket on macOS). This channel does not use the network.

## Children's privacy

NoteD does not collect personal information from anyone, including children under 13.

## Changes to this policy

If this policy changes, the new version will be published with the next release of NoteD, with an updated effective date.

## Contact

For questions about this policy, email loee1255@gmail.com.
