# CLAUDE.md – MicroTrack (Supplement-Tracker)

Single-File-PWA der mvs2-App-Familie unter `/MicroTrack/` auf GitHub Pages. Supplements nach Plan einnehmen und abhaken,
Abstände (z. B. Eisen ↔ Kaffee/Magnesium) als Hinweis, Vorrat mit Nachkauf-Hinweis, Verlauf, Laborwerte und Kontrolltermine.
Kein Build, kein npm: reines HTML/CSS/JS, Alpine.js + supabase-js per CDN. Sprache in UI, Kommentaren, Commits: Deutsch.

## Arbeitsweise (Token-Effizienz)
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- Nicht das ganze Repo einlesen. `index.html` (~1700 Zeilen) per `grep -n` anspringen (Karte unten).
- Vor dem Push selbst prüfen: JS-Syntax (Inline-Skripte), Alpine-Bindings ↔ Methoden, IDs, Tokens hell + dunkel, alle drei Anzeigearten.
- Bei Änderung an Architektur, Dateistruktur oder Schema diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Nur der öffentliche Publishable Key (`sb_publishable_…`) ist erlaubt; niemals `service_role`/secret Key.
- **Repo ist öffentlich: keine persönlichen Daten** (Plan, Laborwerte, Befunde) in Code, Tests oder Doku. Sie kommen nur per In-App-Import in die DB.
- Bei jeder Änderung an gecachten Dateien Cache-Version in `sw.js` hochzählen (`V=P+"vNN"`, aktuell `v10`).

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: `<style>`, Konstanten, Markup, Alpine-Komponente `microTrack()` |
| `sw.js` | Service Worker: eigene Dateien Netz zuerst (4 s), CDN aus Cache, **Supabase nie cachen**; Push-Anzeige + Klick (→ Heute) |
| `manifest.json`, `icon.svg`, `icon.png`, `apple-touch-icon.png`, `icons/` | PWA, Icons: zweifarbige Kapsel mit 45°-Langschatten auf Bernstein `#d9822b` (Stil der Dashboard-Logos); PNGs aus `icon.svg` gerendert |
| `shared/ios-nav.js` | **Kopie** aus `mvs2-bot.github.io/shared/` – nur dort ändern, dann hierher kopieren |

## Karte `index.html` (per grep verifizieren)
| Bereich | Suchbegriff |
| --- | --- |
| Theme vor Render (`html.dark` aus `localStorage['overall-theme']`) | `overall-theme` |
| Tokens `:root` / `.dark`, Breakpoints 768 / 1024 / 1600, `(pointer: coarse)` | `:root {`, `@media` |
| Konstanten `SUPABASE_URL`, `APP_ID='microtrack'`, `IC` (Linien-Symbole), `LAB_GROUPS`/`LAB_CODES` (Laborbereich je Code), `daysText`, `isoDow`, `DEFAULT_SLOTS`, `SCHEDULES`, `LAB_STATUS` | `const APP_ID` |
| Views `loading` / `auth` / `noaccess` / App | `view ===` |
| Tabs: `today`, `stock`, `hist` (ab 768 px zusammen als „Übersicht“ in Spalten), `labs`, `plan`, `profile` (nur Handy) | `tab ===`, `show(` |
| Dialoge (`<dialog>`): Bearbeiten `dlgEdit` (mit Produktdetails + Einnahme-Details), Nachgefüllt `dlgRefill`, Laborwert `dlgLab`, Regel/Termin/Befund/Labortest `dlgInfo` (`openInfo(kind, i)`, `saveInfo`, `deleteInfo`), Import `dlgImport` | `Dialog:` |
| Start, Login, Zugang (`microtrack_is_member`), Kontomenü `menuHtml` | `async init`, `checkAccess`, `menuHtml` |
| Laden/Speichern: `q()` (Timeout, Sync-Punkt, Meldung), `loadAll`, `saveSettings` | `async q(`, `loadAll` |
| Zeitfenster je Tag `slotAt`/`slotView`/`allSlots(d)` (Grundwerte + `changes` mit `from`), `offSlots` | `slotAt(` |
| Fälligkeit `dueOn` → `active` → `appliesOn` (Version `validOn`, Wochentage `days`, Fenster an), `groups`, `prog`, `gProg` | `dueOn(` |
| Wochenplan `planOn(d)`, `planDayGroups`, `weekDates`, `planChanges` | `planOn(` |
| Regeln/Abstände aus `settings.rules` (`min_gap`, `before_food`) ab echter Einnahmezeit: `blocks`, `blockUntil`, `activeBlocks` | `blocks() {` |
| Abhaken `toggle`, Menge `setDose`, Bedarf `takeNeeded`/`undoNeeded`, Start `setStart` | `async toggle` |
| Vorrat `perDay`, `stockRows`, Gruppen `stockGroups` (Nachkaufen · Reicht noch · Ohne Reichweite), `lowStock`, Einkaufsliste, Nachgefüllt | `stockRows()`, `.sk {` |
| Verlauf je Eintrag über alle Versionen `histRows`/`chainRoot`, `cell(r, d)`, `adherence`, `streak`, `mostMissed`; Termine `followups` | `histRows(`, `followups() {` |
| Labor-Detail `dlgLab`: Kopfzahl + Bereichsbalken + Verlauf, Einordnung `labVerdict` (Abstand zur Grenze × Ernst `LAB_INFO.s` → `SEV` Meist harmlos/Beobachten/Ärztlich klären), Erklärung `labInfo` (Katalog `LAB_INFO` je Code + eigene Texte in `settings.info.lab_info[code]`, bearbeitbar unter „Test bearbeiten“) | `LAB_INFO`, `labVerdict(` |
| Labor `labGroups` (Bereiche), Filter-Symbol `labSt`/`labGrp` (`LAB_FILTERS`), Lupe `labQ`, `labBar` (Bereichsbalken: Min 25 %, Max 75 %, eine Grenze 50 %), `labTrend`, `labCounts`, `sparkline` (im Dialog), `saveLab` | `labGroups(` |
| Bearbeiten `openEdit`/`saveEdit` (Versionen: `planChanged`, „Gilt ab“ `ed.from`, nie genommen `edFresh` → „Start ab“ verschiebt den Beginn, Wochenende anders `ed.we`), `deleteEdit` (beendet statt löschen), Zeitfenster `saveSlots` (Änderung ab heute), Import `runImport`, Sicherung `exportJson` | `saveEdit()` |
| Push-Erinnerungen: Karte im Plan-Tab, `pushInit`, `pushToggle` (Abo + `microtrack_save_push_subscription`), `savePush` | `pushToggle(` |

## Supabase-Anbindung
- Gemeinsames Core-Projekt, supabase-js `2.45.4`, Alpine `3.14.1` (jsDelivr). **Schema liegt ausschließlich im Repo `supabase-core`**
  (Migrationen `20261211120000_microtrack_core`, `20261211140000_microtrack_weekplan` mit Tests). Schemaänderung = dort neue Migration mit Test.
- Präfix `microtrack_`, alles strikt privat (`user_id = auth.uid()` + Rolle `member`; auch Admins sehen nichts Fremdes):
  - `microtrack_products` – Produkt, `ext_id` (Import-Schlüssel, für Regeln), `unit`, `stock` (null = nicht zählen), `pack_size`, `reorder_days`, `url`, `ingredients`.
  - `microtrack_plan` – `product_id`, `slot` (ID aus `settings.slots`), `dose`/`dose_max`, `schedule` + `schedule_n`, `start_date` (Tag 0 bei alle n Tage), `until`, `optional`, `paused`, `conditions` (jsonb),
    `days` (1=Mo…7=So, null = alle), **Versionen** `valid_from`/`valid_to`/`prev_id`: Änderung = alte Zeile endet am Vortag, neue ab „Gilt ab“; Einnahmen ab dem Stichtag wandern mit. Nie rückwirkend ändern.
  - `microtrack_intakes` – `taken_on` (lokales Datum), `taken_at`, `amount`; Plan-Einnahme max. 1 je Tag, Bedarf mit `plan_id null`. **Trigger bucht den Vorrat** (insert/update/delete); die App spiegelt das nur lokal.
  - `microtrack_settings` – `info.lab_info` (eigene Erklärungen je Laborcode: `w`, `lo`, `hi`, `m`, `s`), `slots` (`id`, `label`, `time`, `time_we` Sa/So, `days`, `off`, `changes: [{ from, time, time_we, days, off }]`), `rules`, `followups` (mit `done_on`), `info`.
  - `microtrack_lab_tests` (je `code`, `category` = Bereich) + `microtrack_lab_values` (je Datum, `value_num` oder `value_text`, `status`).
- Push (V1.1, Migration `20261211130000_microtrack_push`): `microtrack_push_settings` (`slots_off`, `free_enabled`, `late_enabled`/`late_time`, `timezone`),
  `microtrack_push_subscriptions`; Edge Function `microtrack-push` (GET = VAPID-Key, Cron alle 5 min → `microtrack_push_claim`, Text kommt fertig vom Server).
- RPCs: `microtrack_is_member()`, `overall_app_role(p_app)`. Fälligkeit in der DB: `microtrack_due(user, tag)` (Push + Kachel) – Logik gleich halten mit `dueOn`. Kachel-KPI im Dashboard: `overall_tile_kpis` → `microtrack: { open, low }`.
- Alles aus dem Import ist in der App bearbeitbar (Produkt, Einnahme-Details `conditions`, Regeln `RULE_TYPES`, Termine, Befunde, Labortests).
- Import-Format: `supplements.json` Schema 1.0 (products, time_slots, intake_plan, rules, followups, findings, not_supplemented, labs); erneuter Import aktualisiert per `ext_id`/`code`, Vorrat bleibt.

## Design-Tokens (`:root`, Dark über `.dark` auf `<html>`)
- Flächen `--bg #f2f2f7`, `--card #fff`, `--well`, `--hover`, `--line`, `--sep`; Text `--ink`, `--text`, `--mute`.
- Akzent Bernstein `--p1 #b5601a` (dunkel `#f2a65a`), `--p1-soft`, `--on-p1`; Status `--ok`, `--warn`, `--danger` (+ `-soft`).
- Zeitfenster-Töne `--s-am`, `--s-meal`, `--s-pm` (+ `-soft`); `--radius 18px`, `--shadow`, `--pop`, `--scrim`, `--font` (nur Systemschrift, Optik wie QuestLog).
- Bausteine: Kennzahl-Kacheln `.tiles .stat` (mit `.si`-Symbol), `.banner`, Ring je Zeitfenster `.mring`, iOS-Schalter (`.tog input`, `input.switch`), `.wdays` (Wochentage).
- Schriftstufen `--fs-2xs 11.5` · `--fs-xs 12.5` · `--fs-s 13.5` · `--fs 15` · `--fs-m 16` · `--fs-h 17` px (wie TravelBase), am Handy je ~0,5–1 px größer; Eingaben fest 16 px. Neues nur mit diesen Stufen.
- Aliasse für `ios-nav.js`: `--border`, `--accent`, `--card-hover`, `--muted`. Neue Farben immer in `:root` **und** `.dark`.

## Listen & Knöpfe (Regeln aus TravelBase, gelten in allen Bereichen; neue Teile genauso bauen)
- Gruppieren statt Endlos-Liste: je Gruppe eine `.card` mit Kopf `.grp-h` (Symbol-Kachel 28 px in Statusfarbe soft, Titel `--fs-m` 700, darunter Anzahl `--fs-xs` grau, Gruppen-Aktion rechts). Leere Gruppen ausblenden.
- Einträge mit Status (Vorrat `.sk`, Labor `.lrow`) als eigene umrandete Karte (1 px `--line`, Radius 12, Padding 8–10) mit Statusstreifen links 3 px (`ok`/`low`/`crit` bzw. `ok`/`warn`/`danger`), kein extra Punkt. Abhak- und Navigationslisten (Heute, Plan, Termine, Regeln) bleiben Zeilen mit Trennlinie `--sep` (wie TravelBase To-Dos/Route).
- Kopf-Symbole immer als 28-px-Kachel (`.grp-h .gi`, `.slot-ic`, `.card-h h3 > span` mit Symbol): Statusfarbe bzw. `--p1-soft`.
- Aufbau: Zeile 1 Name (`--fs` 600, Ellipse, antippen = bearbeiten) + Kennzahl rechts (Zahl `--fs-m` fett, Einheit `--fs-s` grau, Statusfarbe); Zeile 2 Details `--fs-xs` grau; Fortschritt 4 px.
- Aktionen immer am selben Ort: Fußzeile `.sk-f` (Trennlinie `--sep`) – links Info `--fs-xs`, rechts Symbol-Knöpfe `.ib` (30 px, grau, kein Hintergrund) und genau eine Text-Pille `.pbtn` (30 px, `--well`, Text `--p1`). Keine großen Vollbreite-Knöpfe je Zeile.
- Hauptaktion einer Gruppe/Seite als gefüllte Pille `.pbtn.fill` oben im Kopf (nie unten, wo die Tab-Leiste verdeckt); „+ Neu“ als `.pbtn` mit Plus-Symbol neben der Überschrift bzw. rechts im Kartenkopf (nie als blauer Textlink); Bearbeiten in Zeilen = `.ib` mit Stift, Zurücknehmen = `.ib` mit `IC.undo`.
- Touch: Knöpfe optisch klein lassen, Tippfläche per `::after` auf ≥ 44 px erweitern (wie TravelBase); Hover nur bei feinem Zeiger.
- Schmale Spalten per Container-Abfrage (`.c-stock { container-type: inline-size }`, ≤ 345 px): erst Doppeltes weglassen (Stift, Symbol in der Pille, Text der Kopf-Pille), nie Text in mehrere Zeilen quetschen; kurze Datumsformate (`12.12.`).

## Anzeigearten (Handy · Tablet · Desktop)
- Verbindlich: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px: Tabs + schwebende Tab-Leiste (Heute, Vorrat, Verlauf, Labor, Profil), Dialoge als Blatt.
- Plan: Handy Tagesleiste Mo–So + Plan des Tages; ab 768 px Wochenraster `.wk` (nächste 7 Tage).
- Ab 768 px Kopf-Navigation Übersicht · Labor · Plan; Übersicht zwei Spalten (Heute | Vorrat, Verlauf darunter), ab 1024 px drei Spalten, ab 1600 px max. 1520 px.
- Touch (`pointer: coarse`): Tippflächen ≥ 44 px; Hover nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright, Daten-Aufrufe im Test durch ein Test-Doppel ersetzen): 390×844 · 834×1194 und 1194×834 mit Touch · 1470×830 und 2560×1440, hell + dunkel.
