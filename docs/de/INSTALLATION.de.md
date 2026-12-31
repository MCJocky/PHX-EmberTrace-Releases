# Installation und Deinstallation

## 1. Prüfsumme kontrollieren

Lade das Setup nur von der offiziellen Release-Seite. In PowerShell:

```powershell
Get-FileHash .\PHX-EmberTrace-Setup.exe
```

Der Wert muss diesem entsprechen (Groß- und Kleinschreibung egal):

`c0d6713cd9c0d087ae9e1df270976a00438f6b94960b5e58a34f869b1dea357d`

Stimmt er nicht, starte die Datei nicht.

## 2. Warnungen wegen fehlender Signatur

Das Setup ist **nicht digital signiert**, der Herausgeber wird als unbekannt
angezeigt.

- Microsoft Edge meldete beim Test, die Datei werde nicht häufig heruntergeladen.
  Behalten: **⋯ → Beibehalten → Trotzdem beibehalten** (englisch: Keep → Keep anyway).
  Beim anschließenden Start erschien im Test keine weitere Meldung.
- Je nach Windows-Einstellung kann beim Start zusätzlich SmartScreen erscheinen:
  **Weitere Informationen → Trotzdem ausführen**.

Tu das nur, wenn die Prüfsumme stimmt. Schalte dafür keinen Schutz ab.

## 3. Installieren

1. `PHX-EmberTrace-Setup.exe` starten und die Sprache wählen
   (Deutsch, Englisch, Niederländisch, Französisch, Spanisch, Polnisch).
2. Lizenz lesen und annehmen.
3. Zielordner bestätigen. Vorgabe: `%LOCALAPPDATA%\Programs\PHX EmberTrace`.
   Ein eigener Ordner muss leer sein; Systemordner und Verzeichnisverknüpfungen
   werden abgelehnt.
4. Optional eine Desktopverknüpfung wählen und installieren.

EmberTrace startet in der im Setup gewählten Sprache. Beim ersten Start erscheint
ein Tutorial.

## Updates

EmberTrace fragt bei jedem Start bei GitHub nach einer neueren Version. Stimmst du
zu, lädt es das Setup herunter und prüft Größe, SHA-256 und Dateiversion. Danach
fragt **Windows SmartScreen** nach, weil das Setup nicht signiert ist:
**Weitere Informationen → Trotzdem ausführen** (englisch: More info → Run anyway).
Anschließend installiert sich das Update und EmberTrace startet neu. Einstellungen
bleiben erhalten.

Wählst du **Nicht ausführen**, bleibt die installierte Version unverändert und
EmberTrace läuft weiter. Ist in Windows **Smart App Control** eingeschaltet, kann
es unsignierte Programme ganz blockieren.

## Deinstallieren

Windows-Einstellungen → **Apps → Installierte Apps → PHX EmberTrace → Deinstallieren**.

Entfernt werden Programm, Startmenüeintrag und Desktopverknüpfung. **Erhalten
bleiben** deine Dateien sowie Einstellungen und Protokolle unter
`%LOCALAPPDATA%\PHX\EmberTrace`. Wenn du sie nicht mehr brauchst, lösche diesen
Ordner selbst.

Eine Neuinstallation nach Deinstallation wurde in der Abnahme nicht getestet.
