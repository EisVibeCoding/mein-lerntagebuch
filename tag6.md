# Tag 6 – Automatisch prüfen und veröffentlichen

**Datum:** 15.12.2026

Als Bonus habe ich mein Lerntagebuch automatisch prüfen lassen und als Webseite veröffentlicht.

## Was habe ich gelernt?

- **GitHub Actions** führt bei jedem Push automatisch Aufgaben aus. Das nennt man CI (Continuous Integration).
- Ein **Linter** prüft, ob Dateien sauber formatiert sind. Ich nutze markdownlint für meine Markdown-Dateien.
- Die Regeln des Linters kann ich in `.markdownlint.jsonc` anpassen – zum Beispiel die Regel für zu lange Zeilen ausschalten.
- **GitHub Pages** macht aus meinem Repo eine Webseite. Die README wird zur Startseite, `_config.yml` legt Titel und Design fest.

## Welches Problem hatte ich?

1. Ich wollte den Linter vorher auf meinem Rechner testen. Dafür hätte aber ein Paket aus dem Internet geladen werden müssen, und das wurde blockiert.
2. Direkt nach dem Einschalten zeigte die Pages-Seite noch nichts an, weil sie erst gebaut werden musste.

## Wie habe ich es gelöst?

1. Den Linter einfach direkt auf GitHub laufen lassen. Im Pull Request sah ich das Ergebnis: grün.
2. Ein paar Minuten gewartet und neu geladen – dann war die Seite da.

Mein Merksatz: Was ein Rechner jedes Mal prüfen kann, muss ich nicht jedes Mal selbst prüfen.
