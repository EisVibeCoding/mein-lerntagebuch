# Tag 2 – Die richtige Wetter-API finden

**Datum:** 11.12.2026

Bevor die Surf-App Daten anzeigen konnte, musste ich erst eine passende Datenquelle finden.

## Was habe ich gelernt?

- Nicht jede Wetter-API kann alles. Wellenhöhe, Swell und Wassertemperatur sind Spezialdaten, die viele allgemeine Wetter-APIs gar nicht haben.
- Geocoding wandelt einen Ortsnamen in Koordinaten (Breite und Länge) um.
- Ortsnamen sind nicht eindeutig – denselben Namen gibt es oft mehrfach auf der Welt.

## Welches Problem hatte ich?

1. Ich habe mit OpenWeatherMap angefangen. Dort gibt es aber **keine Wellendaten** – für einen Surf-Forecast unbrauchbar.
2. Bei der Suche nach „Westerland“ hat das Geocoding einen Ort in den **Niederlanden** gefunden statt Westerland auf Sylt.

## Wie habe ich es gelöst?

1. Ich bin auf die **Stormglass-API** umgestiegen, die speziell Meeres- und Wellendaten liefert.
2. Statt den Ort per Namen suchen zu lassen, verwende ich jetzt **feste Koordinaten** für Westerland auf Sylt. So kann nichts mehr verwechselt werden.

Mein Merksatz: Vor dem Bauen prüfen, ob die API die Daten überhaupt hat, die ich brauche.
