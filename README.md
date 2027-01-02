# Büro-App im Design von Fabi

Die Büro-App des Kulturzentrums mit allen Funktionen, im Aussehen von Fabis Entwurf
(Zweig `Test-Design-Fabi` in `buero-app-entwurf`, Stand 24.12.2026).

**Klick-Entwurf:** Alle Personen und Zahlen sind erfunden. Nichts wird gespeichert, neu laden setzt alles zurück.

## Öffnen

`index.html` im Browser öffnen. Es muss nichts installiert werden.

## Was von Fabi kommt

- Farben, Karten, runde Marken, Reiter mit Strich, helle und dunkle Ansicht
- Menü links mit Symbolen und Zahlen, am PC mit „Menü ausblenden“ auf die Symbole verkleinerbar, untere Leiste am Handy mit Symbolen
- Begrüßung, Hinweiszeilen und Zahlenkacheln auf der Startseite
- Kopf der Veranstaltung mit Datumsblatt und „Auf einen Blick“
- Inventar als Karten mit Suche und Filtern
- Schnellsuche mit Strg + K und die Seite zum Anmelden

## Wie es gebaut ist

Die Gestaltung liegt in zwei Dateien: `css/fabi.css` und `js/fabi.js`. Beide werden zuletzt geladen.
In der App selbst sind nur zwei Stellen anders: `index.html` lädt die zwei Dateien,
`js/views/inventar.js` zeigt immer Karten statt der Tabelle.
Funktionen, Rechte und Rechnungen sind die der Büro-App, Stand `5a34d5b` vom 31.12.2026.

Der Aufbau der App steht in `AUFBAU.md`.

## Noch nicht übernommen

- Speichern im Browser, Export und Import: Dafür müsste die Datenhaltung der App umgebaut werden.
- Fabis zentrale Rechteprüfung: Die Büro-App hat ihre eigene, geprüfte Regelung.
