# Privacy in PHX EmberTrace

As of 30 December 2026. Translation of the German text in
[German privacy notice](docs/de/DATENSCHUTZ.de.md).

PHX EmberTrace processes the selected files locally on your computer. Files and
file contents are not transferred to a server of the developer. The application
contains no telemetry and no automatic usage analysis.

At every program start, and on request via “Check for updates”, EmberTrace asks
GitHub (`api.github.com`) for the public version information. GitHub necessarily
learns your IP address and that the request comes from EmberTrace; no files, file
names or settings are sent. An update is downloaded from GitHub only after you
agree. Feedback and donation links open your default browser or your e-mail
program.

Settings and logs are stored in `%LOCALAPPDATA%\PHX\EmberTrace`. Logs can contain
local file paths, as can the list of unfinished copies (`unfinished-copies.txt`,
and `unfinished-copies.damaged.txt` if damaged). Every move operation also creates
a log `move_….txt` naming the source and target of each file. Check these files
before sending them to others. You can delete them at any time.

The setup stores the selected language under
`HKEY_CURRENT_USER\Software\PHX\EmberTrace`.

Original files are not removed without your confirmation. When moving, you
confirm before the start. After a sorting run, deletion has to be confirmed
explicitly; only files whose target copy was created and checked again are
offered.

Privacy questions: `phx.service@outlook.com`.
