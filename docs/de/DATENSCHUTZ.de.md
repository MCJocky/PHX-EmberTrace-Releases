# Datenschutz bei PHX EmberTrace

Stand: 30. Dezember 2026

PHX EmberTrace verarbeitet die ausgewählten Dateien lokal auf dem Computer.
Dateien oder Dateiinhalte werden nicht an einen Server des Entwicklers
übertragen. Die Anwendung enthält keine Telemetrie und keine automatische
Nutzungsanalyse.

Bei jedem Programmstart und auf Wunsch über „Update prüfen“ fragt EmberTrace bei
GitHub (`api.github.com`) die öffentlichen Versionsinformationen ab. Dabei erfährt
GitHub technisch bedingt deine IP-Adresse und dass die Anfrage von EmberTrace
kommt; Dateien, Dateinamen oder Einstellungen werden nicht mitgeschickt. Ein
Update wird erst nach deiner Zustimmung von GitHub heruntergeladen. Feedback und
Spenden öffnen den Standardbrowser beziehungsweise das E-Mail-Programm.

Einstellungen und Protokolle werden unter
`%LOCALAPPDATA%\PHX\EmberTrace` gespeichert. Protokolle können lokale
Dateipfade enthalten, ebenso die Liste noch unfertiger Kopien
(`unfinished-copies.txt`, bei Schäden auch `unfinished-copies.damaged.txt`).
Jedes Verschieben legt zusätzlich ein Protokoll `move_….txt` an, das Herkunft und
Ziel jeder Datei nennt. Prüfe diese Dateien, bevor du sie an andere Personen
sendest. Du kannst sie jederzeit löschen.

Das Setup speichert die gewählte Sprache unter
`HKEY_CURRENT_USER\Software\PHX\EmberTrace`.

Originaldateien werden nicht ohne deine Bestätigung entfernt. Beim Verschieben
bestätigst du das vor dem Start. Nach einem Sortierlauf muss
das Löschen ausdrücklich bestätigt werden; angeboten werden nur Dateien, deren
Zielkopie erfolgreich erstellt und erneut geprüft wurde.

Fragen zum Datenschutz können an `phx.service@outlook.com` gesendet werden.
