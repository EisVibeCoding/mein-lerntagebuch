# Tag 1 – Surf-Forecast-App: Projekt anlegen und API-Limit

**Datum:** 10.12.2026

Ich habe mit Claude Code eine Next.js-App gebaut, die einen Surf-Forecast anzeigt:
Wellen, Swell, Wind, Wasser- und Lufttemperatur, Gezeiten und eine 3-Tage-Vorschau.
Die Daten kommen von der Stormglass-API.

## Was habe ich gelernt?

- Mit `create-next-app` lege ich in einem Schritt ein fertiges Projekt an – mit Next.js, TypeScript und Tailwind.
- Ein API-Key ist wie ein Passwort. Er gehört in die Datei `.env.local`, und die wird nicht committet. So landet er nie auf GitHub.
- Kostenlose APIs haben oft ein Limit, wie oft man sie pro Tag abfragen darf.
- Caching heißt: Die App merkt sich eine Antwort und fragt die API nicht bei jedem Neuladen erneut.

## Welches Problem hatte ich?

Der kostenlose Stormglass-Plan erlaubt nur **10 Abfragen pro Tag**.
Beim Entwickeln lädt man die Seite aber ständig neu – das Limit war schnell aufgebraucht,
und danach kamen keine Daten mehr.

## Wie habe ich es gelöst?

Claude Code hat die Abfrage mit `"use cache"` von Next.js zwischengespeichert.
Jetzt holt die App die Daten nur ab und zu neu und nutzt sonst die gespeicherte Antwort.
Damit bleibe ich unter dem Tageslimit.
Mein Merksatz: Erst ins Kleingedruckte der API schauen, dann loslegen.
