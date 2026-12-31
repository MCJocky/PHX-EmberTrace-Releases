# Bekannte Einschränkungen der Beta

## Funktionen

- Sortiert wird nach dem **Änderungsdatum** der Datei, nicht nach dem Aufnahmedatum.
- Beim Kopieren und Verschieben mit der Dateisuche landen Dateien aus
  Unterordnern gemeinsam im Zielordner.
- Es gibt kein „Rückgängig“. Beim Verschieben hilft das Verschiebeprotokoll.
- Begleitdateien wie `.xmp` oder `.aae` werden nicht mitsortiert.
- `.sys`, `.dll`, `.drv` und `.efi` werden nicht gesucht, kopiert oder verschoben.
- Versteckte Dateien und Systemdateien werden nicht durchsucht.
- Laufwerksstämme, Windows- und Programmordner sowie `AppData` sind zum
  Verschieben und Sortieren gesperrt.
- Die Inhaltsprüfung macht das Kopieren großer Dateien langsamer; sehr viele
  kleine oder gleichnamige Dateien brauchen Zeit.
- Das Setup ist nicht signiert: Bei jedem Update fragt Windows SmartScreen nach.
  Smart App Control kann das Setup ganz blockieren.
- Die Suche nach Updates beim Start lässt sich nicht abschalten.
- Das Update wurde mit lokalen Test-Versionen geprüft, noch nicht mit einem
  echten Release auf GitHub.

## Kleine Fehler aus der Abnahme

- Die Dateisuche zeigt bei Fehlern nur „Fehler“; der Grund steht im Protokoll und
  in der Fehlerliste.
- Beim Verschieben auf ein anderes Laufwerk steht „wird verschoben“ je Datei
  doppelt im Verschiebeprotokoll.
- Nach dem Löschen der Originale wird die Karte im Sortierer grün, auch wenn
  vorher Dateien nicht kopiert werden konnten. Beachte die Zahl bei „Fehler“.
- Lange Statuszeilen werden abgeschnitten.

## Noch nicht geprüft

- Windows 10
- Herunterfahren während des Kopierens
- Bildschirmskalierung 125, 150 und 200 %, mehrere Monitore
- Neuinstallation nach Deinstallation
- exFAT, Netzlaufwerke, physische USB-Sticks, nur online liegende OneDrive-Dateien
- Sprachqualität durch Muttersprachler

## Hilfe bei schwarzem oder fehlerhaftem Fenster

EmberTrace schließen, in `%LOCALAPPDATA%\PHX\EmberTrace\config.ini`
`software_rendering = False` auf `True` ändern und neu starten.
