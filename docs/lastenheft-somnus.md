# Lastenheft Somnus (Schlaf und Wecken)

> Stand 16.12.2026 · Status: abgestimmt (Review [prisma#287](https://github.com/levtos/prisma/issues/287) Runde 1 abgeschlossen) · Umsetzung: [prisma#286](https://github.com/levtos/prisma/issues/286)

## 1. Einordnung
Somnus wird ein **Kaleido-Plugin mit eigener Oberfläche** (Benni 16.12.2026, [control#74](https://github.com/Levtos/control/issues/74)). In Somnus stellt Benni Schlaf und Wecken ein; Somnus hat eigene Logiken. Die **Wahrheiten** (Schlafzustand, Weckplan) berechnet **Prisma** (Bereich 4). Dieses Dokument beschreibt bisher den **Prisma-Teil** (Umsetzung [prisma#286](https://github.com/levtos/prisma/issues/286)). Der Plugin-Teil (Oberfläche, eigene Logik) wird ergänzt. Die Folgen von Schlaf für Licht, Rollo und Medien übernehmen Luma, Umbra und Fabula.

## 2. Ziel
Somnus erkennt, wann Benni schlafen geht, auch auf der Couch, wann er wach ist, und weckt ihn. Dieses Lastenheft schärft Bereich 4 nach den Entscheidungen vom 15./16.12. nach und schafft damit die Voraussetzung für Luma (E6, L6.2).

## 3. Ausgangslage
- Bereich 4 ist seit 1.0.0b11 live ([prisma#61](https://github.com/levtos/prisma/issues/61)): Zustände `awake`, `pre_sleep`, `sleep`, `waking` mit Herkunft, Frist, Episode und Seit-Zeitpunkt; `sleep_context_active`; Weckplan `wake.plan` als 1:1-Port von `benni-core-state` / `ha_wake_planner` (Profile, Regeln, Feiertage, Urlaub, Kalendermarken `wake: hh:mm`, Skip-Titel `no-wake` / `schlaf aus`, früheres Wecken bei Terminen, Untergrenze, Mindestschlaf, 30-Tage-Horizont).
- Im Alltag laufen noch die Alt-Wege `benni-core-state` und Media Apply R24 ([control#79](https://github.com/Levtos/control/issues/79)). Sie werden hier nicht angefasst.
- Tagesphasen M9.2 ([#266](https://github.com/levtos/prisma/issues/266)): Die Architektur ist freigegeben, die Umsetzung steht noch aus.
- Luma wartet auf die Punkte 4 und 5 ([luma#19](https://github.com/levtos/luma/issues/19)).

## 4. Anforderungen an Prisma (Bereich 4)
**1. Freigabe des automatischen Pre-Sleep mit festen Uhrzeiten**
- Abend vor einem Arbeitstag: ab **23:00**. Alle anderen Abende: ab **00:00**. Beide Werte sind Standardwerte und in der Oberfläche änderbar (G3).
- Welcher Wert gilt, richtet sich nach dem **Betriebstag**. Ein Abend nach Mitternacht gehört zum Vortag; maßgeblich ist die Tagesart des Folgetags.
- Die Freigabe endet mit dem Ende der Phase **Frühmorgen** (M9.2). Solange [prisma#266](https://github.com/levtos/prisma/issues/266) nicht live ist, gilt das Ende von `early_morning`.
- Die übrigen Bedingungen bleiben unverändert: TV an, PC aus, eindeutig zuhause. Die Knöpfe wirken zu jeder Uhrzeit.
- Damit entfallen `early_night` als Standard und „Pre-Sleep erst ab Variante Nacht“.

**2. Weckzeit von Hand gilt immer**
- Eine von Hand gesetzte Weckzeit für einen Tag gilt genau so, auch sehr früh (z. B. 03:00). Für diesen Tag entfallen **Weck-Untergrenze** (heute 06:00) und **Mindestschlaf**.
- Der Weckbeginn ist an keine Tagesphase gebunden.
- Ist-Befund: `extensions/wake/operator.py` baut die Hand-Weckzeit über `_build_decision` mit Untergrenze; danach wird der Mindestschlaf noch aufgeschlagen.

**3. Freie Tage und Mindestschlaf**
- Der Mindestschlaf gilt an **jedem Tag ohne Arbeit** (Wochenende, Feiertag, Urlaub, krank). Heute sind Urlaub und Feiertag bereits über `is_holiday` abgedeckt (Feiertags-/Abwesenheitskalender, `vacation_pattern`, `manual_holiday_intervals`).
- `vacation_pattern` wird eine **Liste von Mustern**, Standard `*Urlaub*` und `*Krank*`, in der Oberfläche änderbar. Ein ganztägiger Termin „Krank“ zählt damit wie Urlaub: als freier Tag mit Mindestschlaf, und für Punkt 1 nicht als Arbeitstag.
- Gezählt wird wie bisher ab dem tatsächlichen `sleep`.

**4. Bettschalter, Knöpfe und Wach-Signale**
- „aus“ gedrückt halten = Schlaf-Knopf → `sleep` (Bestand). Vor-Schlaf-Knopf: Bestand.
- **„an“ gedrückt halten = Wach-Signal**: aus `sleep` und `waking` → `awake`. **Neu**, ersetzt M11-09. Hinweis für Luma: Im Wachzustand bedeutet „an“ lang dort Arbeitslicht. Bei „an“ lang während `sleep` wird Benni zuerst wach, danach gelten Lumas normale Regeln.
- Kurze Drücke ändern den Schlafzustand nicht. Prisma meldet sie nur als Tasterereignis; die Folgen (Nachtweg, Licht aus) legt Luma §5.4 fest.
- **iPhone-Schlaf-Fokus aus** = Wach-Signal aus `sleep` und `waking`. Das deckt auch den Wecker ab. **Fokus an hat keine Wirkung**, auch nicht auf Pre-Sleep, weil der Fokus nach Zeitplan angeht (werktags z. B. 23:45), auch wenn Benni noch wach ist. Der Weg: Ein iOS-Kurzbefehl auf den Auslöser „Schlaf-Fokus aus“ ruft `traber.send_command` auf ([prisma#61](https://github.com/levtos/prisma/issues/61) P3). Jedes Ereignis zählt einzeln und wird nie durch Neustart oder Wiederherstellung ausgelöst.
- **Zusätzliche optionale Wecksignale** aus `sleep` (übernommen aus `benni-core-state` [#59](https://github.com/Levtos/benni-core-state/issues/59), in [prisma#61](https://github.com/levtos/prisma/issues/61) nur nicht genannt): **Dusche/Warmwasser**, **Etagentür öffnen/aufschließen**, **Nintendo Switch aktiv** (verknüpft erst mit der geplanten Nintendo-Integration). Die PS5 bleibt gestrichen (P4-60).
- Für alle Wecksignale gilt: Nur eine frische Flanke nach Beginn des Zustands zählt. Fällt ein Sensor aus, blockiert das nichts ([prisma#61](https://github.com/levtos/prisma/issues/61) §3, Robustheit).

**5. Für Luma (E6)**
- Die vier Zustände bleiben unverändert. Luma behandelt `pre_sleep` neutral.
- Der **Beginn von Waking** wird als fester Zeitpunkt veröffentlicht. Er bleibt über Neustart und Wiederherstellung gleich und wird nicht neu gesetzt, solange `waking` dauert.
- Waking dauert **60 min** (P4-60, [prisma#61](https://github.com/levtos/prisma/issues/61)).

**6. Schlafnacht-Grenze (P4-27)**
- Eine Schlafnacht entspricht dem **Betriebstag** (Beginn Frühmorgen bis Beginn Frühmorgen des Folgetags). Es gibt keine eigene zweite Grenze.

**Nicht Teil dieses Issues**
- Einschlafablauf (TV-Warnung, Medien aus, Ambient-Sounds): Fabula ([benni_media#28](https://github.com/Levtos/benni_media/issues/28)).
- Das Somnus-Plugin selbst (Oberfläche, eigene Logik): folgt als eigener Teil dieses Lastenhefts.
- Ideen, nicht beschlossen: Bettsensor (Couch und Bett unterscheiden, Couch-Schläfer ins Bett wecken), Ende einer Folge als Schlafbeleg (Fabula), Schlafauswertung aus Apple Health (Vita, [control#81](https://github.com/Levtos/control/issues/81)).
- Änderungen an `benni-core-state`, Media Apply und an der Legacy-Integration `benni_core_contracts`.

## 5. Präzisierungen aus dem Review
Verbindlich; Details und Begründung in [#287](https://github.com/levtos/prisma/issues/287#issuecomment-7753677864).
- **Freigabe (S1, S2):** halboffenes Intervall [Abendbeginn, Ende Frühmorgen des Folgetags). Maßgeblich ist die Tagesart des Weckdatums. Das Ende liest die zentrale Tagesphase; die Kopie `phase_curves`/`end_phase` entfällt. Ist die Phase unbrauchbar, startet kein neuer automatischer Pre-Sleep. `HH:MM`-Validierung, DST-Tests.
- **Eine Tagesart-Wahrheit (S3, S4):** `day.context_at` datumsbezogen für Freigabe und Mindestschlaf, mit Kalender, Musterliste und manuellen Intervallen. Übernahme: alter Standard → neue Standardliste, individueller Wert bleibt als einziger Eintrag; ODER-Logik, normalisiert, ohne Duplikate, leere Liste erlaubt.
- **Hand-Weckzeit (S5–S7):** gewinnt für ihr Datum gegen Regeln, Kalender-Skip und Konflikte, ohne Untergrenze und Mindestschlaf. Sie weckt auch, wenn Kalender, Feiertagsquelle oder Schlafbeginn unbrauchbar sind; automatische Kandidaten bleiben dann `unknown`. Nicht existierende DST-Uhrzeit wird abgewiesen, bei doppelter gilt das erste Vorkommen. Gespeichert wird zusätzlich absolut in UTC. Eine Hand-Weckzeit in der Vergangenheit wird abgewiesen.
- **Verpasster Weckbeginn (S8):** Waking holt nur nach, solange der Zeitpunkt noch im eigenen 60-min-Fenster liegt und die Person im Schlafkontext ist, und zwar nur mit der Restzeit. Ältere Termine gelten als `missed`.
- **Mindestschlaf über Grenzen (S9):** Der verschobene Kandidat bleibt seinem Weckdatum zugeordnet. Es weckt nur der früheste Kandidat einer Schlafnacht.
- **Schlafnacht (S10):** nur Zuordnung, keine zweite Zustandsmaschine; am Übergang wird nichts zurückgesetzt.
- **Optionale Wecksignale (S11, S12):** gehören zur gemeinsamen Wecksignal-Gruppe (aus `sleep` und `waking`); nur kanonische Aktivitäts-Fakten und frische Flanken. Geste und Fokus laufen als Commands mit Request-ID.
- **Lange An-Geste (S14):** aus `sleep`/`waking` **nur wecken**; das Arbeitslicht braucht eine weitere lange Geste im Wachzustand.
- **Tasterweg (S15):** Abhängigkeit [#281](https://github.com/levtos/prisma/issues/281). Ein Druck hat genau eine Ereignis-ID und wird einmal als Command und einmal als Ereignis verarbeitet; nach Restore wird nichts wiederholt.
- **E6-Zeitpunkte (S16, S17):** `sleep.state_view.since_at` ist verbindlich und bleibt bei Restore stabil. Neu: `last_sleep_entered_at` (wiederherstellbar, mit Episode).
- **Übernahme (S18, S19):** Das Design entscheidet über die Übernahme laufender Episoden, sonst gilt ein Übernahmegate „Installation nur in `awake`“. Die Kandidatenidentität ist fachlich (Datum, effektiver Zeitpunkt, Quellart, ID der Hand-Ausnahme), nicht der Settings-Dump.
- **Abgrenzung (S20–S22):** Die PC-an-Flanke bleibt Bestand. Die Fabula-Schnittstelle bleibt erhalten. Der Drei-Jahres-Vergleich bleibt, geänderte Laufzeitentscheidungen werden einzeln belegt. ADR 0003 ist nachgeführt.
- **Wiedereintritt (S13, Benni 16.12.):** Nach einem Wach-Signal darf automatischer Pre-Sleep **sofort** wieder beginnen, wenn alle Bedingungen erfüllt sind. Keine Sperrzeit (bisheriges Verhalten, mit Test).

## 6. Abnahme
- Punkte 1–6 sind umgesetzt, die Vorlagen (`examples/sleep-templates-v1.json` und Weckplan-Parameter) sind angepasst, und es gibt Tests für jede Tabellenzeile mit synthetischen Daten. Dazu gehören: Freigabe 23:00/00:00 über Mitternacht, Hand-Weckzeit 03:00 an einem Wochenendtag, „Krank“-Termin als freier Tag, „an“ lang aus `sleep`/`waking`, Fokus aus und Fokus an, neue Wecksignale nur als frische Flanke, Waking-Beginn über einen Neustart stabil.
- Der Weckplan-Port weicht für alle bisherigen Fälle nicht vom bisherigen Ergebnis ab (Vergleichstest wie in [prisma#61](https://github.com/levtos/prisma/issues/61)). Bewusst geänderte Fälle (Punkte 2 und 3) sind einzeln belegt.
- Das private Importpaket (neue Quellen: Bettschalter „an“ lang, Fokus-Befehl, Dusche, Etagentür) liegt nur im Codex-Ausgabeordner, nie auf GitHub.
- CHANGELOG-Eintrag zur neuen Version, CI grün, Bericht als Kommentar hier.

## 7. Ideen (nicht beschlossen)
- Bettsensor: Couch und Bett unterscheiden, Couch-Schläfer ins Bett wecken.
- Ende einer Folge als Schlafbeleg (gehört zu Fabula).
- Schlafauswertung aus Apple Health: Vita ([control#81](https://github.com/Levtos/control/issues/81)).

## 8. Plugin-Teil (Kaleido), Stand 16.12.2026
Aufteilung (Benni 16.12.):
- **Prisma** berechnet die Wahrheiten: Schlafzustand und Weckplan (Abschnitte 4–5).
- **Somnus (Plugin)** ist die Oberfläche, in der Benni alles zu Schlaf und Wecken einstellt: Freigabezeiten, Weckzeiten und Ausnahmen, Mindestschlaf, Profile und Regeln, freie Tage (Musterliste), Bettschalter. Dazu trifft Somnus eigene Entscheidungen, die als **Signal** für andere Plugins herauskommen.
- **Luma, Fabula, Umbra** führen die Folgen an ihren eigenen Geräten aus. Dazu gehören auch der Einschlafablauf (Medien, Fabula) und der Weckablauf (Licht, Luma; Rollo, Umbra).

Bisher bekannte eigene Logik von Somnus:
- **Couch-Wecken (Idee):** Ist Benni auf der Couch eingeschlafen, entscheidet Somnus, dass er geweckt werden soll, damit er ins Bett geht. Daraus entsteht ein Signal, auf das z. B. Luma und Fabula reagieren. Voraussetzung: Couch und Bett müssen unterscheidbar sein (z. B. Bettsensor).

Technische Festlegungen (Claude):
- Plugins sprechen nicht direkt miteinander (Kaleido). Ein Somnus-Signal wird deshalb über Prisma bereitgestellt: Entweder rechnet Prisma es aus, wenn nur Prisma-Eingänge nötig sind, oder Somnus meldet es über den vorgesehenen Rückkanal (Kaleido M1′) an Prisma.
- Die Einstellungen bedient Benni nur in Somnus. Wo sie gespeichert werden, ist Technik. Liegen sie weiter in Prisma, braucht Somnus dafür eine Schreibberechtigung auf genau diese Parameter (heute liest Kaleido Prisma nur, K9). Das wird beim Plugin-Lastenheft gelöst und ändert nichts an prisma#286.
