# Tag 1 – Surf-Forecast-App

Ich habe mit Claude Code eine Next.js-App gebaut, die einen Surf-Forecast anzeigt:
Wellen, Swell, Wind, Wasser- und Lufttemperatur, Gezeiten und eine 3-Tage-Vorschau.
Die Daten kommen von der Stormglass-API.

## Was habe ich gelernt?

- Ein Projekt mit `create-next-app` anlegen (Next.js, TypeScript, Tailwind).
- Einen API-Key in `.env.local` ablegen, damit er nicht auf GitHub landet.
- Kostenlose APIs haben oft ein Limit, wie oft man sie pro Tag abfragen darf.
- Mit Caching speichert die App eine Antwort und fragt die API nicht bei jedem Neuladen erneut.

## Welches Problem hatte ich?

Der kostenlose Stormglass-Plan erlaubt nur **10 Abfragen pro Tag**.
Beim Entwickeln lädt man die Seite aber ständig neu – das Limit war schnell aufgebraucht,
und danach kamen keine Daten mehr.

## Wie habe ich es gelöst?

Ich habe die Abfrage mit `"use cache"` von Next.js zwischengespeichert.
So holt die App die Daten nur ab und zu neu und nutzt sonst die gespeicherte Antwort.
Damit bleibe ich unter dem Tageslimit.
