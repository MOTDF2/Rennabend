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
| `players` | `[{id, name, color, archived, groupIds:[groupId]}]` (groupIds seit v10, vorher ein `groupId`) – global, Fahrer mit Resultaten werden nur ausgeblendet, nie gelöscht |
| `evenings` | `[{id, date 'YYYY-MM-DD', title, pids:[playerId], tracks:[Streckenname] (seit v2, Reihenfolge des Abends), races:[{id, track, results:[{pid, pos|null, dnf, pen Sek.}], awards:{dotd, overtakes, clean, fl, winner → pid} (seit v2)}], dotd: pid|null}]` |
| `settings` | `{points:[…], backupDays, tracks:[…] (seit v2)}` – Defaults in `DEF_SETTINGS`, Bereinigung in `normSettings()`, neue Felder immer mit Default |
| `champs` | `[{id:'ch_…', name, groupId}]` – benannte Meisterschaften (seit v4); Zuordnung über `ev.champId` |
| `groups` | `[{id:'g_…', name}]` – Gruppen/Kollegenrunden (seit v6); aktive Gruppe = `settings.groupId` |
| `lastBackup` | ISO-Datum der letzten Sicherung |

Seit v4 zusätzlich: `results[].start` (Startplatz 1–22 oder null), `ev.champId` (oder null).
Seit v6 zusätzlich: `groupId` an Abenden und Meisterschaften (Fahrer seit v10: `groupIds`); `settings.groupId`, `settings.folds {key: bool}` (auf-/zugeklappte Abschnitte, Standard offen).
Seit v9 zusätzlich: `races[].open` (true = zwischengespeichert, noch ohne Ziel), `results[].qdnf` (true = Ausfall im Qualifying). Seit v13 zusätzlich `races[].step` (Schritt eines offenen Rennens, beim fertigen Speichern entfernt). `ev.pids` = wer aktuell mitfährt (nicht mehr: alle, die je gefahren sind; dafür `evPids(ev)`).

## Gruppen (seit v6)
- Getrennte Kollegenrunden: Jede Gruppe hat eigene Abende, Meisterschaften und Statistiken. Punktesystem, Strecken und (seit v10) Fahrer sind global.
- Fahrer einmal erfassen und beliebig vielen Gruppen zuordnen: pro Gruppe im Sheet `sheet-gp` («Fahrer zuordnen», jeder Tipp speichert) oder beim Fahrer (Chips). Abwählen löscht keine Resultate. Statistik zählt immer nur die Abende der aktiven Gruppe. Namen sind global eindeutig.
- Doppelte aus der Zeit vor v10: `dupNames()` zeigt in Fahrer & Mehr einen Hinweis, `mergePlayers()` führt nach Rückfrage zusammen (gesperrt, wenn beide am selben Abend dabei sind). Nie automatisch.
- Lesen immer über `GP()` / `GE()` / `GC()` (gefiltert auf die aktive Gruppe); neue Abende und Meisterschaften bekommen `groupId: settings.groupId`, neue Fahrer `groupIds`. `pById()` sucht über alle Fahrer.
- Erststart ohne Daten: zuerst Gruppe anlegen (Willkommensseite), dann Fahrer. Wechseln/Anlegen/Umbenennen über den Knopf oben rechts oder Fahrer & Mehr → Gruppe (Sheet `sheet-groups`). Löschen nur bei Gruppen ohne Abende, die Fahrer bleiben.
- `ensureGroups()` (Start und Import): alte Daten ohne Gruppe → Gruppe «Meine Runde». Backup enthält `groups`.

## Fachregeln
- Platz = Endergebnis im Rennen (nach Strafen), 1–22 (Lobby kann KI enthalten). Eindeutig pro Rennen (kein Platz doppelt).
- Fahrer ohne Platz und ohne DNF = in diesem Rennen nicht gefahren (zählt nirgends).
- Punkte: nur `settings.points[pos-1]`, DNF = 0. Kein Bonuspunkt. Punkte werden immer live berechnet → Änderungen am System wirken rückwirkend.
- Titel pro Rennen (`AWARDS`, Reihenfolge seit v6: Rennsieger, Schnellste Runde, Fahrer des Tages, Meiste Überholmanöver, Sauberster Fahrer): je ein Fahrer oder leer, manuell gewählt (ausser Rennsieger, seit v13 automatisch), geben **keine** Punkte. `AWARDS`-ids nie umbenennen.
- Sieg = Platz 1 (`raceWinner()`, seit v13 automatisch, nicht mehr im Formular wählbar). Hat keiner der Fahrer Platz 1 (KI-Sieg), gilt bei älteren Rennen weiterhin der gespeicherte `awards.winner`. Rennkarten zeigen «Rennsieger» nur in diesem Sonderfall (`raceAwards()`). Podest = echte Platz 1–3.
- Fahrer des Abends = automatisch, wer am Abend die meisten Punkte hat (Tiebreak Siege, dann bester Platz; bei völligem Gleichstand mehrere: `eveningWinners()`). Seit v3 keine manuelle Wahl mehr; das alte Feld `ev.dotd` bleibt in den Daten, wird aber nicht mehr verwendet.
- Rennformular (seit v9, Zustand in `state.rf`) in drei Schritten: 1 Qualifying (Strecke, «Wer fährt mit?», Startplätze, Quali-DNF), 2 Titel, 3 Ziel & Strafe. Schritte frei antippbar. Fahrer-Karten zweispaltig (`.two`, seit v10). Bei neuen/offenen Rennen speichert seit v13 jede Eingabe (`touchRace()` → `flushDraft()`, 250 ms, ohne Neuzeichnen), jeder Schrittwechsel und «Schliessen» das Rennen als `open`; «Sichern» ohne Ziel ebenso. Neue Eingaben im Formular müssen `touchRace()` aufrufen. Bei fertigen Rennen fragt «Abbrechen» vor dem Verwerfen. Beim fertigen Speichern braucht jeder Mitfahrende Ziel oder DNF. Vergebene Plätze sind gesperrt (`placeSelect()`).
- Offene Rennen zählen nirgends: Auswertungen immer über `racesOf(ev)`, nie `ev.races`. Im Abend: Knopf «Rennen N fortsetzen».
- Später dazu / früher weg (seit v9): «Wer fährt mit?» im neuesten Rennen ändert auch `ev.pids` und gilt damit für die nächsten Rennen; bei älteren Rennen nur für dieses Rennen. Im Abend-Formular abgewählte Fahrer mit Resultaten bleiben in der Abendwertung, erscheinen aber nicht in neuen Rennen.
- Quali-DNF: Startplatz bleibt wählbar, zählt nicht als Renn-Ausfall; Anzeige im Abend, im Abend-Bericht und als «Ausfälle (+n Quali)» in der Fahrer-Kachel.
- Schnelleingabe (seit v4 Ziel, seit v9 auch Start): Fahrer-Chips der Reihe nach antippen → nächster freier Platz (`quickTap`); erneut tippen entfernt; beim Ziel hebt der Tipp ein DNF auf.
- Pole = Startplatz 1. Gutgemachte Plätze = Start − Ziel (nur ohne DNF, nur mit Startplatz; `gained()`).
- Meisterschaften (seit v4): unter Fahrer & Mehr anlegen/umbenennen/entfernen (Entfernen löscht nur die Zuordnung). Im Abend-Formular wählbar, inkl. «＋ Neue …» per `prompt()`. Neuer Abend übernimmt die Meisterschaft des jüngsten Abends. Filter-Chips: Alle · 🏆 Meisterschaften (nur mit Abenden) · Saison Jahr; `state.season` = 'all' | '2026' | 'c:<id>'.
- Tab Statistik (seit v9): ein Filter, zwei Ansichten (`state.view`): Rangliste (`blocksHtml(wertungModel().blocks)`, seit v12 inkl. Bestenliste und Saisonrückblick) und Fahrer (`profileHtml`, Fahrer-Chips, `state.profId`). Teilen-Knopf teilt direkt die aktuelle Ansicht als Bild (`VIEW_REPORT`). «Fahrer & Mehr» verwaltet nur, ohne Statistik.
- Gleichstand: Abendwertung und Rangliste setzen `rank` über `ranked()` (seit v13; völlig Gleichstehende teilen den Platz). `top3()` gibt gleichen Zahlen denselben Platz (1, 1, 3), Highlights und Strecken nennen alle Besten (`bestOf()`). Titel «Rennsieger» zählt überall wie Siege (`titleCount()`).
- Ansicht Fahrer (`profileData()`): 12 Kacheln (Punkte, Ø Punkte/Rennen, Bester Platz, Poles, Siege, Podeste, Ø Platz Quali = Ø Startplatz, Ø Platz Rennen, Ø Strafsek. pro Rennen, Rennen, Ausfälle, Fahrer des Abends); aufklappbar: Formkurve (letzte 20 Rennen, seit v11, Linie Ziel rot + Linie Startplatz blau gestrichelt), Strecken (Tabelle Ø Quali, Ø Ziel, Ausfallquote %, Ø Strafsek.; sortiert nach Ø Zielplatz), Duelle, Titel. Nutzt den aktuellen Filter.
- Rangliste (`wertungModel()`, dasselbe Modell für App und Bild; Titel und Strecken aus `statsData()`), Abschnitte aufklappbar, in dieser Reihenfolge:
  - «Führend» und Kacheln Fahrer, Abende, Rennen, Ausfälle.
  - Tabelle mit Punktebalken, Ø Punkte pro gefahrenem Rennen, Siege, Podeste, Ø Platz; Spalten mit `x:true` (Pole, DNF, R.) nur im Bild. Tipp auf Zeile → Ansicht Fahrer. Danach Punkteverlauf.
  - Highlights: Meiste Siege/Poles/Fahrer des Abends, Bester Abend = Abendsieger mit höchstem Punkteschnitt pro Rennen, Plätze gutgemacht, Bruchpilot = Ø Ausfälle pro Rennen, Strafenkönig = Ø Strafsek. pro Rennen, Konstantester Fahrer = kleinste Standardabweichung der Zielplätze (mind. 3 Zielankünfte). Seit v13 Bruchpilot und Strafenkönig erst ab `MIN_RACES` = 5 Rennen, «Bester Schnitt» bei Strecken ab `MIN_TRACK` = 2 Zielankünften.
  - Titel Top 3 («Fahrer des Abends» zuletzt), Duelle (Tabelle), Strecken alphabetisch («Ohne Strecke» zuletzt): Anzahl Rennen, Top 3 Rennsiege, bester Ø Zielplatz, Ø Strafsek. pro Fahrer und Rennen.
- Teilen nur als Bild (PDF in v11 entfernt) für Abend, Fahrer, Rangliste: Berichtsmodell `{sub, meta, blocks}` (`eveningModel`, `profileModel`, `wertungModel`) → `reportImage()` (Canvas 1080 px, dunkel; zweimal zeichnen: Höhe messen, dann echt; bei sehr langen Bildern verkleinert wegen iOS-Canvas-Grenze). Blocktypen: h, p, hero, tiles, table, kv, top (Top 3 mit Medaillen), chart, race. `shareReport(what)` synchron im Tipp-Handler → `shareFile()`. **App und Bild sollen inhaltlich gleich bleiben.**
- Rennkarte in Abend und Bild (`raceRows()`): pro Fahrer Endposition (P1/DNF), Farbpunkt + Name, Qualifying-Platz (Q1, bei Quali-Ausfall «Q1 DNF»), darunter die Titel. Knopf «Bild teilen» steht oben neben «Rennen erfassen».
- Duell-Farben überall über `duelColor()`: besser grün, schlechter rot, gleich weiss.
- Kommazahlen immer mit Punkt anzeigen (`f1()`, seit v10); Eingabe akzeptiert Punkt und Komma.
- Strafsekunden werden nur gezählt (Statistik «Strafenkönig»), verändern den Platz nicht.
- Rennformular-Abschnitt «Schnelleingabe» ist auf-/zuklappbar (`<details class="fold">`); Zustand in `settings.foldQuick` (Default offen).
- Strecken: Stammliste `settings.tracks` (Vorgabe `TRACKS`) unter Fahrer & Mehr, auf-/zuklappbar. Pro Abend `ev.tracks` in Reihenfolge (im Abend-Formular, ↑ und ✕). Beim neuen Rennen wird die erste noch nicht gefahrene Abend-Strecke vorgewählt; Auswahl = Abend-Strecken + übrige Stammliste. Umbenennen in der Stammliste ändert gefahrene Rennen nicht.

## Bewusst entfernt (nicht wieder einbauen)
- v2: Rundenzeit pro Fahrer im Rennformular, Streckenrekorde, +1 Punkt für schnellste Runde und «nur Top 10». Alte Daten mit `lap` werden beim Laden in `awards.fl` übernommen (`normEv`).
- v3: manuelle Wahl «Fahrer des Abends» (Stern-Knopf) – ist jetzt automatisch.
- v6: Erfolge/Badges überall; «Plätze gutgemacht» in den Profil-Titeln; «Strecken des Abends» im Abend-PDF; alte Rekorde (Siegesserie, Grösste Aufholjagd usw.) ersetzt durch Ø-pro-Abend-Rekorde.
- v8: Spasswertung komplett (Spasszähler Getränke/Crashes/Wutausbrüche im Abend und Rennformular, Einstellungen, Statistik, Profil, Rückblick, Bild/PDF). `normEv` löscht alte `ev.fun`, `normSettings` löscht `counters`/`foldFun`.
- v9: Tab Wertung, Liste «Fahrer des Abends» in der Wertung (steht im Tab Abende), Profil-Sheet, Statistik-Zeile in der Fahrerliste.
- v11: PDF-Export komplett (eigener PDF-Writer), Teilen-Auswahl `sheet-pick`, eigene Ansicht Bestenliste; im Rückblick Kacheln Strecken/Strafsekunden, Meistgefahrene Strecke, Beste Strecke pro Fahrer; auf der Rennkarte Punkte und gewonnene Plätze pro Fahrer.
- v13: Rennsieger im Rennformular wählen (ergibt sich aus Platz 1).
- v12: eigene Ansicht/Bild Saisonrückblick (in die Rangliste verschmolzen), Rekorde «Ø pro Abend».

## Speichern (seit v13)
- `Storage.setMany()` schreibt alles in einer Transaktion und öffnet die Verbindung bei Fehlern einmal neu. Lesen (`getMany`) wirft bei Fehlern: dann Fehlerseite, `loadFailed` = true, es wird nie gespeichert.
- `save()` merkt nicht gespeicherte Bereiche in `dirty`, zeigt die rote Meldung `#saveerr` und unterdrückt Erfolgs-Toasts, bis das Speichern klappt.
- Speichern/Löschen läuft über `ONCE` nie doppelt (Doppeltipp); neue solche Aktionen dort eintragen und in `onAct` mit `await` aufrufen.
- Rückgängig nach jedem Löschen: `snapshot()` vor dem Löschen, `offerUndo()` danach (8 Sekunden, verfällt beim nächsten Speichern).

## Backup-Format
`{app:'rennabend', version:1, exported, data:{players, evenings, settings, champs, groups}}`. Import prüft `app` und `version`, überspringt Abende ohne `id`/`date`/`races`, fragt vor dem Überschreiben. Export via `navigator.share({files})`, Rückfall Download; bei `NotAllowedError` Sheet «Sicherung» mit zweitem Tipp. Erinnerung auf der Startseite nach `backupDays` (14) Tagen.

## iOS-Layout
Rezept aus dem Skill app-handy-offline (Anhang A): fixe Kopf-/Fusszeile, Höhen per JS gemessen, Seite scrollt, Sheets auf `visualViewport`. `status-bar-style` = `default`.

## Offene Punkte / Ideen
- App-Vergleich 13.12.2026 (umgesetzt: Saisonrückblick), noch offen: Tippspiel pro Rennen (Sieger/Pole/SR tippen, Tippkönig); Abend als Datei an Kollegen weitergeben und importieren (ohne Server); CSV-Export; Teamwertung (Konstrukteure); Live-Sync wäre Cloud → Grundsatzentscheid; Telemetrie aus F1 25 in einer PWA nicht möglich (UDP).
