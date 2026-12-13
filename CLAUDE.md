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
| `evenings` | `[{id, date 'YYYY-MM-DD', title, pids:[playerId], tracks:[Streckenname] (seit v2, Reihenfolge des Abends), races:[{id, track, results:[{pid, pos|null, dnf, pen Sek.}], awards:{dotd, overtakes, clean, fl, winner → pid} (seit v2)}], fun:{pid:{counterId:n}}, dotd: pid|null}]` |
| `settings` | `{points:[…], backupDays, tracks:[…] (seit v2), counters:[{id, emoji, name}]}` – Defaults in `DEF_SETTINGS`, Bereinigung in `normSettings()`, neue Felder immer mit Default |
| `champs` | `[{id:'ch_…', name, groupId}]` – benannte Meisterschaften (seit v4); Zuordnung über `ev.champId` |
| `groups` | `[{id:'g_…', name}]` – Gruppen/Kollegenrunden (seit v6); aktive Gruppe = `settings.groupId` |
| `lastBackup` | ISO-Datum der letzten Sicherung |

Seit v4 zusätzlich: `results[].start` (Startplatz 1–22 oder null), `ev.champId` (oder null).
Seit v6 zusätzlich: `groupId` an Fahrern, Abenden und Meisterschaften; `settings.groupId`, `settings.folds {key: bool}` (auf-/zugeklappte Abschnitte, Standard offen).

## Gruppen (seit v6)
- Getrennte Kollegenrunden: Jede Gruppe hat eigene Fahrer, Abende, Meisterschaften und Statistiken. Punktesystem, Strecken und Spasszähler sind global.
- Lesen immer über `GP()` / `GE()` / `GC()` (gefiltert auf die aktive Gruppe); Neues bekommt `groupId: settings.groupId`. `pById()` sucht über alle Fahrer.
- Erststart ohne Daten: zuerst Gruppe anlegen (Willkommensseite), dann Fahrer. Wechseln/Anlegen/Umbenennen über den Knopf oben rechts oder Fahrer & Mehr → Gruppe (Sheet `sheet-groups`). Löschen nur bei leeren Gruppen.
- `ensureGroups()` (Start und Import): alte Daten ohne Gruppe → Gruppe «Meine Runde». Backup enthält `groups`.

## Fachregeln
- Platz = Endergebnis im Rennen (nach Strafen), 1–22 (Lobby kann KI enthalten). Eindeutig pro Rennen (kein Platz doppelt).
- Fahrer ohne Platz und ohne DNF = in diesem Rennen nicht gefahren (zählt nirgends).
- Punkte: nur `settings.points[pos-1]`, DNF = 0. Kein Bonuspunkt. Punkte werden immer live berechnet → Änderungen am System wirken rückwirkend.
- Titel pro Rennen (`AWARDS`, Reihenfolge seit v6: Rennsieger, Schnellste Runde, Fahrer des Tages, Meiste Überholmanöver, Sauberster Fahrer): je ein Fahrer oder leer, manuell gewählt, geben **keine** Punkte. `AWARDS`-ids nie umbenennen.
- Sieg = Titel «Rennsieger», sonst Platz 1 (`raceWinner()`). Podest = echte Platz 1–3.
- Fahrer des Abends = automatisch, wer am Abend die meisten Punkte hat (Tiebreak Siege, dann bester Platz; `eveningWinner()`). Seit v3 keine manuelle Wahl mehr; das alte Feld `ev.dotd` bleibt in den Daten, wird aber nicht mehr verwendet. In der Wertung = Spalte 🏆.
- Rennformular: pro Fahrer Start / Ziel / Strafe in einer Zeile. Vergebene Start- und Zielplätze sind in den anderen Auswahllisten gesperrt (`updatePosOptions()`, DNF gibt den Zielplatz frei); `saveRace` prüft zusätzlich auf Doppelte. Start ohne Zielplatz ist ein Fehler.
- Schnelleingabe Zieleinlauf (seit v4): Fahrer-Chips in Zielreihenfolge antippen → nächster freier Zielplatz (`quickTap`); erneut tippen entfernt; bei DNF hebt der Tipp den Ausfall auf. «Zielplätze zurücksetzen».
- Pole = Startplatz 1. Gutgemachte Plätze = Start − Ziel (nur ohne DNF, nur mit Startplatz; `gained()`).
- Meisterschaften (seit v4): unter Fahrer & Mehr anlegen/umbenennen/entfernen (Entfernen löscht nur die Zuordnung). Im Abend-Formular wählbar, inkl. «＋ Neue …» per `prompt()`. Neuer Abend übernimmt die Meisterschaft des jüngsten Abends. Filter-Chips: Alle · 🏆 Meisterschaften (nur mit Abenden) · Saison Jahr; `state.season` = 'all' | '2026' | 'c:<id>'.
- Fahrerprofil (Sheet `sheet-profile`, aus Wertung-Zeile oder Fahrerliste, `profileData()`): 12 Kacheln (Punkte, Ø Punkte/Rennen, Bester Platz, Poles, Siege, Podeste, Ø Platz Quali = Ø Startplatz, Ø Platz Rennen, Ø Strafsek. pro Rennen, Rennen, Ausfälle, Fahrer des Abends); aufklappbar: Formkurve (letzte 10 Rennen, Linie Ziel rot + Linie Startplatz blau gestrichelt), Strecken (Tabelle Ø Quali, Ø Ziel, Ausfallquote %, Ø Strafsek.; sortiert nach Ø Zielplatz), Duelle, Titel, Spasswertung (Ø pro besuchtem Abend + gesamt). Nutzt den aktuellen Filter.
- Statistik (`statsData()`), alle Abschnitte aufklappbar: Punkteverlauf, Rekorde, Duelle, Titel, Strecken, Spasswertung.
  - Rekorde = Ø pro Abend (Summe ÷ Abende, an denen der Fahrer gefahren ist, `evRaced`): Punkte, Siege, Poles, Plätze gutgemacht, Bruchpilot (Ausfälle), Strafenkönig (Strafsek.), dazu Konstantester Fahrer = kleinste Standardabweichung der Zielplätze (mind. 3 Zielankünfte).
  - Titel: Top 3 je Titel, «Fahrer des Abends» als letzte Zeile. Strecken alphabetisch («Ohne Strecke» zuletzt) mit Top 3 Rennsiegen. Spasswertung Top 3 (Summen).
- Teilen als Bild und PDF (seit v6) für Abend, Fahrerprofil, Statistik und Wertung: ein Berichtsmodell `{sub, meta, foot, blocks}` (`eveningModel`, `profileModel`, `statsModel`, `wertungModel`) → `reportPdf()` (hell, Kopfband mit Zielflagge, Medaillen, Balken, Rennkarten mit P1–P3) oder `reportImage()` (Canvas 1080 px, dunkel; zweimal zeichnen: Höhe messen, dann echt; bei sehr langen Bildern verkleinert wegen iOS-Canvas-Grenze). Blocktypen: h, p, hero, tiles, table, kv, chart, race. `shareReport(what, fmt)` synchron im Tipp-Handler → `shareFile()`. Eigener PDF-Writer (`PdfDoc`, Helvetica/WinAnsi, Emojis fallen weg, Breiten geschätzt mit `pdfW`). Kein `window.print()`.
- Saisonrückblick (seit v7, App-Vergleich 12.2026): Karte oben im Tab Statistik, teilt Bild oder PDF (`recapModel()`, `shareReport('recap', …)`) für den aktuellen Filter (Saison, Meisterschaft oder alle Abende). Inhalt: Champion (meiste Punkte), Kacheln (Abende, Rennen, Fahrer, Strecken, Ausfälle, Strafsekunden, Summen der Spasszähler), Endstand, Highlights (Meiste Siege/Poles/Fahrer des Abends, Bester Abend, Meiste Plätze gutgemacht, Bruchpilot, Strafenkönig, Konstantester Fahrer, Meistgefahrene Strecke – alles Summen, keine Serien), Beste Strecke pro Fahrer (Ø Zielplatz), Titelsammler (Nr. 1 je Titel), Spass-Champions.
- Strafsekunden werden nur gezählt (Statistik «Strafenkönig»), verändern den Platz nicht.
- Spasszähler pro Abend und Fahrer, im Abend als kompakte Tabelle (Zeile = Fahrer, Spalte = Zähler, − / +; `funTable(ev)`); entfernte Zähler bleiben in den Daten, werden aber nicht mehr angezeigt.
- Seit v5 dieselbe Spass-Tabelle auch im Rennformular (Abschnitt «Spass während dem Rennen»): zählt auf den Abend (nicht pro Rennen), wird sofort gespeichert, bleibt auch bei «Abbrechen».
- Rennformular-Abschnitte «Spass während dem Rennen» und «Schnelleingabe Zieleinlauf» sind auf-/zuklappbar (`<details class="fold">`); Zustand in `settings.foldFun` / `settings.foldQuick` (Default offen).
- Strecken: Stammliste `settings.tracks` (Vorgabe `TRACKS`) unter Fahrer & Mehr, auf-/zuklappbar. Pro Abend `ev.tracks` in Reihenfolge (im Abend-Formular, ↑ und ✕). Beim neuen Rennen wird die erste noch nicht gefahrene Abend-Strecke vorgewählt; Auswahl = Abend-Strecken + übrige Stammliste. Umbenennen in der Stammliste ändert gefahrene Rennen nicht.

## Bewusst entfernt (nicht wieder einbauen)
- v2: Rundenzeit pro Fahrer im Rennformular, Streckenrekorde, +1 Punkt für schnellste Runde und «nur Top 10». Alte Daten mit `lap` werden beim Laden in `awards.fl` übernommen (`normEv`).
- v3: manuelle Wahl «Fahrer des Abends» (Stern-Knopf) – ist jetzt automatisch.
- v6: Erfolge/Badges überall; «Plätze gutgemacht» in den Profil-Titeln; «Strecken des Abends» im Abend-PDF; alte Rekorde (Siegesserie, Grösste Aufholjagd usw.) ersetzt durch Ø-pro-Abend-Rekorde.

## Backup-Format
`{app:'rennabend', version:1, exported, data:{players, evenings, settings}}`. Import prüft `app` und `version`, überspringt Abende ohne `id`/`date`/`races`, fragt vor dem Überschreiben. Export via `navigator.share({files})`, Rückfall Download; bei `NotAllowedError` Sheet «Sicherung» mit zweitem Tipp. Erinnerung auf der Startseite nach `backupDays` (14) Tagen.

## iOS-Layout
Rezept aus dem Skill app-handy-offline (Anhang A): fixe Kopf-/Fusszeile, Höhen per JS gemessen, Seite scrollt, Sheets auf `visualViewport`. `status-bar-style` = `default`.

## Offene Punkte / Ideen
- App-Vergleich 13.12.2026 (umgesetzt: Saisonrückblick), noch offen: Tippspiel pro Rennen (Sieger/Pole/SR tippen, Tippkönig); Abend als Datei an Kollegen weitergeben und importieren (ohne Server); «Rückgängig» nach Löschen; CSV-Export; Teamwertung (Konstrukteure); Live-Sync wäre Cloud → Grundsatzentscheid; Telemetrie aus F1 25 in einer PWA nicht möglich (UDP).
