# zuraio Webseite

Die Seite wird über GitHub Pages ausgeliefert: https://cherrypicker77.github.io/zuraio-webseite/

| Zweig | Inhalt |
| --- | --- |
| `main` | neue Webseite (Stand Dezember 2026) |
| `alte-webseite` | bisherige Webseite, unverändert (Stand 7. August 2026) |

## Zwischen neuer und alter Webseite wechseln

1. Im Repository **Settings** öffnen, dann links **Pages**.
2. Unter **Build and deployment** bei **Branch** den gewünschten Zweig wählen, Ordner `/ (root)`.
3. **Save** drücken. Nach etwa ein bis zwei Minuten ist die gewählte Seite unter derselben Adresse sichtbar.

Es geht dabei nichts verloren, beide Zweige bleiben bestehen.

## Aufbau der neuen Webseite

- `index.html`: Inhalt, Gestaltung und Animationen
- `i18n.js`: alle Übersetzungen (DE, EN, FR, IT, BR-PT). Eine deutsche Textänderung gehört in `index.html` und in die erste Spalte von `i18n.js`.
- `particles.js`: Punktdaten für die Animationen
- `img/`, `fonts/`: Bilder und Schriften

Eine Sprache lässt sich direkt verlinken, zum Beispiel mit `?lang=fr`.
