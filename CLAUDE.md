# Rennabend – Statistik für F1-Abende auf der PS5 (PWA, iPhone)

Private Offline-PWA für Formel-1-Abende mit Kollegen (Online-Lobby, PS5). Ein Handy erfasst alles. Kein Login, keine Cloud, Daten nur auf dem Gerät (IndexedDB). Design dunkel, Akzent Rot `#FF3B30`.

- Hosting: GitHub Pages (öffentliches Repo `MOTDF2/Rennabend`, Branch `main`, Root), URL: https://motdf2.github.io/Rennabend/
- Arbeitsweise: Claude arbeitet in `D:\CLAUDE-CODE\f1-statistik` (Git-Arbeitskopie): vor Änderungen `git pull`, danach Commit (deutsch, mit Version) und `git push`. Commit-Identität: `motdf2 <motdf2@users.noreply.github.com>`. `gh` ist nicht installiert; Push läuft über die Git-Anmeldung.
- Sprache: Deutsch (Schweiz, `ss` statt `ß`)

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | gesamte App (HTML/CSS/JS inline, keine externen Abhängigkeiten) |
| `manifest.json` | PWA-Manifest |
| `sw.js` | Service Worker (network-first für HTML, cache-first für PNG) |
| `icon-192.png`, `icon-512.png` | Icons («P1» + roter Streifen + Zielflagge), erzeugt mit PowerShell/System.Drawing |

## Pflichtschritte bei jeder Änderung
1. `CACHE_NAME` in `sw.js` hochzählen (`rennabend-vN`). Die App zeigt die Version unter Fahrer & Mehr → Info.
2. Keine externen Ressourcen (CDN, Fonts) einbauen.
3. Diese Datei nachführen.
4. Auf diesem PC gibt es weder Python noch Node: JS-Syntax und Funktion im Browser-Fenster testen (lokaler Server per PowerShell `HttpListener`).

## Datenmodell (IndexedDB `rennabend-db`, Store `kv`) – Namen nie ändern
| Key | Inhalt |
|---|---|
| `players` | `[{id, name, color, archived}]` – Fahrer mit Resultaten werden nur ausgeblendet, nie gelöscht |
| `evenings` | `[{id, date 'YYYY-MM-DD', title, pids:[playerId], races:[{id, track, results:[{pid, pos|null, dnf, lap ms|null, pen Sek.}]}], fun:{pid:{counterId:n}}, dotd: pid|null}]` |
| `settings` | `{points:[…], flPoint, flTop10, backupDays, counters:[{id, emoji, name}]}` – Defaults in `DEF_SETTINGS`, neue Felder immer mit Default |
| `lastBackup` | ISO-Datum der letzten Sicherung |

## Fachregeln
- Platz = Endergebnis im Rennen (nach Strafen), 1–22 (Lobby kann KI enthalten). Eindeutig pro Rennen (kein Platz doppelt).
- Fahrer ohne Platz und ohne DNF = in diesem Rennen nicht gefahren (zählt nirgends).
- Punkte: `settings.points[pos-1]`, DNF = 0. Schnellste Runde = schnellste **erfasste** Zeit unter den Kollegen (DNF ausgeschlossen); +1 Punkt wenn `flPoint` und (bei `flTop10`) Platz ≤ 10. Punkte werden immer live berechnet → Änderungen am System wirken rückwirkend.
- Sieg = Platz 1, Podest = Platz 1–3 (echte Rennposition, nicht «bester unter uns»).
- Abendsieger = meiste Punkte am Abend (Tiebreak Siege, dann bester Platz).
- Strafsekunden werden nur gezählt (Statistik «Strafenkönig»), verändern den Platz nicht.
- Spasszähler pro Abend und Fahrer; entfernte Zähler bleiben in den Daten, werden aber nicht mehr angezeigt.
- Streckenliste `TRACKS` ist nur ein Vorschlag (Datalist); freie Eingabe möglich.

## Backup-Format
`{app:'rennabend', version:1, exported, data:{players, evenings, settings}}`. Import prüft `app` und `version`, überspringt Abende ohne `id`/`date`/`races`, fragt vor dem Überschreiben. Export via `navigator.share({files})`, Rückfall Download; bei `NotAllowedError` Sheet «Sicherung» mit zweitem Tipp. Erinnerung auf der Startseite nach `backupDays` (14) Tagen.

## iOS-Layout
Rezept aus dem Skill app-handy-offline (Anhang A): fixe Kopf-/Fusszeile, Höhen per JS gemessen, Seite scrollt, Sheets auf `visualViewport`. `status-bar-style` = `default`.

## Offene Punkte / Ideen
- Qualifying/Pole-Position erfassen
- Teams/Autos
- CSV-Export
