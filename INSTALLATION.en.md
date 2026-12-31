# Installation and uninstallation

## 1. Check the checksum

Download the setup from the official release page only. In PowerShell:

```powershell
Get-FileHash .\PHX-EmberTrace-Setup.exe
```

The value must match (upper or lower case does not matter):

`c0d6713cd9c0d087ae9e1df270976a00438f6b94960b5e58a34f869b1dea357d`

If it does not match, do not run the file.

## 2. Warnings because the setup is unsigned

The setup is **not digitally signed**; the publisher is shown as unknown.

- In testing, Microsoft Edge reported that the file isn't commonly downloaded.
  To keep it: **⋯ → Keep → Keep anyway**. No further warning appeared when the
  setup was started afterwards in that test.
- Depending on your Windows settings, SmartScreen may also appear on start:
  **More info → Run anyway**.

Only do this if the checksum matches. Do not switch off any protection for it.

## 3. Install

1. Start `PHX-EmberTrace-Setup.exe` and choose a language
   (German, English, Dutch, French, Spanish, Polish).
2. Read and accept the license.
3. Confirm the folder. Default: `%LOCALAPPDATA%\Programs\PHX EmberTrace`.
   A folder of your own must be empty; system folders and directory links are
   rejected.
4. Optionally select a desktop shortcut, then install.

EmberTrace starts in the language chosen in the setup. A tutorial is shown on the
first start.

## Updates

EmberTrace asks GitHub for a newer version at every start. If you agree, it
downloads the setup and checks size, SHA-256 and file version. **Windows
SmartScreen** then asks, because the setup is not signed:
**More info → Run anyway**. The update is installed and EmberTrace starts again.
Your settings are kept.

If you choose **Don't run**, the installed version stays unchanged and EmberTrace
keeps running. If **Smart App Control** is switched on in Windows, it can block
unsigned programs altogether.

## Uninstall

Windows Settings → **Apps → Installed apps → PHX EmberTrace → Uninstall**.

This removes the program, the Start menu entry and the desktop shortcut. Your
files and the settings and logs in `%LOCALAPPDATA%\PHX\EmberTrace` **are kept**.
Delete that folder yourself if you no longer need it.

Reinstalling after uninstalling was not tested in the acceptance.
