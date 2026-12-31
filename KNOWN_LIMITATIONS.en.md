# Known limitations of the beta

## Features

- Sorting uses the file's **modification date**, not the date a photo was taken.
- When copying or moving from the file search, files from subfolders end up
  together in the target folder.
- There is no undo. For moves, the move log helps.
- Sidecar files such as `.xmp` or `.aae` are not sorted along.
- `.sys`, `.dll`, `.drv` and `.efi` are not searched, copied or moved.
- Hidden and system files are not searched.
- Drive roots, Windows and program folders and `AppData` are blocked for moving
  and sorting.
- Content verification makes copying large files slower; very many small files or
  files with the same name take time.
- The setup is not signed: Windows SmartScreen asks at every update. Smart App
  Control can block the setup altogether.
- The update check at start cannot be switched off.
- Updating was tested with local test versions, not yet with a real release on
  GitHub.

## Minor issues found in acceptance

- The file search shows only “Error” on failures; the reason is in the log and in
  the error list.
- When moving to another drive, the move log contains the “being moved” line twice
  per file.
- After deleting the originals, the sorter card turns green even if some files
  could not be copied earlier. Check the number under “Errors”.
- Long status lines are cut off.

## Not tested yet

- Windows 10
- Shutting down while copying
- Display scaling of 125, 150 and 200 %, multiple monitors
- Reinstalling after uninstalling
- exFAT, network drives, physical USB sticks, online-only OneDrive files
- Review of the translations by native speakers

## Black or broken window

Close EmberTrace, change `software_rendering = False` to `True` in
`%LOCALAPPDATA%\PHX\EmberTrace\config.ini` and start it again.
