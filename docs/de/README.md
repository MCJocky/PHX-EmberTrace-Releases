# PHX EmberTrace 0.8 Beta

*[English version](../../README.md)*

PHX EmberTrace ist ein Windows-Programm zum Suchen von Dateien und zum Sortieren
von Bildern, Videos und Audiodateien.

> **Beta:** Unerwartete Fehler sind möglich. Probiere Verschieben, Sortieren und
> Löschen zuerst mit Kopien aus und behalte ein unabhängiges Backup.
>
> **Nicht digital signiert:** Windows und der Browser können vor dem Setup warnen.
> Siehe [Installation](INSTALLATION.de.md).

[**Windows-Installer herunterladen**](https://github.com/MCJocky/PHX-EmberTrace-Releases/releases/download/v0.8.0-beta.1/PHX-EmberTrace-Setup.exe) · [Release v0.8.0-beta.1](https://github.com/MCJocky/PHX-EmberTrace-Releases/releases/tag/v0.8.0-beta.1)

![Hauptfenster im Phoenix-Design](../../screenshots/de/01-hauptfenster-phoenix.png)

## Funktionen

- Dateien nach Name, Jahr und Dateityp suchen
- Treffer anzeigen, kopieren oder verschieben
- Medien nach Jahr oder in Monatsordner wie `01 Januar` sortieren
- Kopien prüfen, bevor Originale zum Löschen angeboten werden
- Bei vorhandenen Dateinamen fragen: ersetzen, überspringen, beide behalten oder abbrechen
- Verschiebeprotokoll mit Herkunft, Ziel und Ergebnis
- Beim Start nach neuen Versionen auf GitHub suchen; installiert wird nur nach deiner Zustimmung
- Designs Dunkel, Hell und Phoenix
- Deutsch, Englisch, Niederländisch, Französisch, Spanisch und Polnisch

| Dateisuche | Sortierung abgeschlossen |
| --- | --- |
| ![Dateisuche](../../screenshots/de/02-dateisuche.png) | ![Abgeschlossene Sortierung](../../screenshots/de/04-sortierung-abgeschlossen.png) |

Weitere Bilder liegen in [screenshots/de](../../screenshots/de/). Alle gezeigten Dateien sind künstliche Testdaten.

## Sicherheit beim Sortieren

EmberTrace kopiert Medien zuerst in den Zielordner und kontrolliert die Kopien.
Originale werden beim Sortieren nur nach deiner Bestätigung gelöscht, und nur wenn
Original und Kopie unmittelbar davor per SHA-256 übereinstimmen. **Das Löschen ist
endgültig** (kein Papierkorb).

Wählst du „Ersetzen“, wandert die alte Datei in den Unterordner `_ersetzt` (in
anderen Sprachen `_replaced`, `_vervangen`, `_remplace`, `_reemplazado`,
`_zastapione`). Suche und Sortierer überspringen diese Ordner.

Aus Laufwerksstämmen sowie Windows- und Programmordnern wird nicht verschoben
oder sortiert. Suchen und Kopieren von einem Laufwerksstamm bleiben möglich.

## Dokumente

- [Systemanforderungen](SYSTEMANFORDERUNGEN.de.md)
- [Installation und Deinstallation](INSTALLATION.de.md)
- [Bekannte Einschränkungen](BEKANNTE_EINSCHRAENKUNGEN.de.md)
- [Release Notes](RELEASE_NOTES.de.md) · [Änderungsverlauf](CHANGELOG.de.md)
- [Datenschutz](DATENSCHUTZ.de.md)
- [Lizenz](../../LICENSE.txt) (Englisch) · [Fremdkomponenten](../../THIRD-PARTY-NOTICES.txt)
- [SHA-256-Prüfsumme](../../SHA256SUMS.txt)

## Fehler melden

Schreibe an `phx.service@outlook.com` mit EmberTrace- und Windows-Version, deinen
Schritten, dem erwarteten und dem tatsächlichen Verhalten, wenn möglich mit
Bildschirmfoto und Protokollen (Menü mit den drei Punkten → Protokollordner öffnen).
**Protokolle enthalten Datei- und Ordnerpfade.** Prüfe sie vor dem Senden.

Copyright © 2026 MCJocky. Alle Rechte vorbehalten.
