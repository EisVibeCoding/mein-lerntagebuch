# Tag 4 – Git und GitHub einrichten

**Datum:** 13.12.2026

Für mein Lerntagebuch brauchte ich ein eigenes Repository auf GitHub.

## Was habe ich gelernt?

- `git` speichert Versionen meiner Dateien auf meinem Rechner.
- `gh` ist das Kommandozeilen-Werkzeug von GitHub. Damit kann ich Repos und Pull Requests direkt aus dem Terminal anlegen.
- Mit `gh auth login` melde ich mich bei GitHub an. Die Anmeldung selbst passiert im Browser – das Passwort tippe ich nie ins Terminal.
- `gh --version` zeigt, ob ein Programm installiert ist und in welcher Version.

## Welches Problem hatte ich?

1. Auf meinem Mac war `gh` nicht installiert, und Homebrew gab es auch nicht. Das Terminal meldete `command not found: gh`.
2. Beim ersten `gh auth login` dachte ich, ich wäre fertig – der Befehl wartete aber noch auf meine erste Auswahl, und ich war nicht angemeldet.

## Wie habe ich es gelöst?

1. Den offiziellen Installer von GitHub heruntergeladen und mit `sudo installer -pkg …` installiert. Danach zeigte `gh --version` die Version an.
2. Die Fragen von `gh auth login` mit den Pfeiltasten und Enter durchgegangen (GitHub.com, HTTPS, Login with a web browser), den Code im Browser eingegeben – bis „Logged in as …“ kam.

Mein Merksatz: Erst prüfen, was installiert ist, und einen Befehl erst als fertig ansehen, wenn er es auch sagt.
