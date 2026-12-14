# Tag 3 – Fehlermeldungen beim Starten der App

**Datum:** 12.12.2026

Heute ging es darum, die App überhaupt zum Laufen zu bringen.

## Was habe ich gelernt?

- `npm run dev` startet den Entwicklungsserver – aber nur in dem Ordner, in dem die `package.json` des Projekts liegt.
- Mit `cd` wechsle ich in den richtigen Ordner, mit `ls` sehe ich, welche Dateien dort liegen.
- Next.js baut manche Seiten schon vorher fertig (Prerendern). Dinge wie die aktuelle Uhrzeit passen da nicht hinein, weil sie sich bei jedem Aufruf ändern.

## Welches Problem hatte ich?

1. Ich habe `npm run dev` im falschen Ordner gestartet. Die Fehlermeldung sagte, dass die `package.json` nicht gefunden wurde.
2. Next.js hat einen Fehler gemeldet, weil im Code `Date.now()` stand und die Seite beim Prerendern schon die aktuelle Zeit abfragen wollte.

## Wie habe ich es gelöst?

1. Mit `cd` in den Projektordner gewechselt und `npm run dev` dort noch einmal gestartet – dann lief der Server.
2. Claude Code hat vor der Zeitabfrage `await io()` eingefügt. Damit weiß Next.js, dass dieser Teil erst beim Aufruf der Seite berechnet wird und nicht schon beim Bauen.

Mein Merksatz: Fehlermeldungen genau lesen – sie sagen meistens schon, wo das Problem liegt.
