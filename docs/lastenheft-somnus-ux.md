# Somnus · UX-Lastenheft für Schlaf und Wecken

Stand 19.12.2026 · Entwurf zur Prüfung · Bennis Entscheidung vom 19.12.2026 ist in § 10 festgehalten.

## 1. Ziele und Geltung

Ein Kind von sechs bis zehn Jahren soll ohne Hilfe erkennen, wann und warum es geweckt wird, für einen Morgen ausschlafen und die Änderung wieder aufheben können. Eine wiederkehrende Regel soll genauso verständlich sein wie eine einzelne Ausnahme.

**Verbindliche Rollen.** Prisma bestimmt Tagesart, Schlafzustand, Weckplan, Fristen und tatsächliche Wirkung. Persönliche Termine stammen ausschließlich aus dem Hauptkalender bei mailbox.org über MBO. Der lokale Feiertagsbestand bleibt Grundlage für gesetzliche Feiertage. Die Monatsansicht zeigt Prismas Plan. Somnus führt keinen Schlafkalender, bearbeitet keine Termine und rechnet keine fehlenden Tage selbst aus.

Somnus ist die Bedienoberfläche in Kaleido und führt Regie beim Einschlafen und Wecken. Alle Wünsche und Rückmeldungen laufen über Prisma. Fabula, Luma und Umbra behalten ihre Geräte und Schutzregeln. Kaleido entscheidet keine fachlichen Konflikte.

**Maßstab für alle Ansichten**

- Sprich das Kind mit „du“ an. Kurze Sätze, vertraute Wörter, lokale Uhrzeiten und ausgeschriebene Tage. Ein Symbol oder eine Farbe allein reicht nie. Auch „Warum?“ und Fehlermeldungen zeigen keine Kennungen, Feldnamen, Formeln oder Rohdaten.
- Alle Felder starten mit den gespeicherten Werten oder einem brauchbaren Vorschlag. Seltene Einstellungen stehen unter „Mehr“. Einheiten und erlaubte Werte stehen beim Feld. „Standard wiederherstellen“ zeigt erst die Änderungen. Bestehende eigene Werte bleiben beim Öffnen, Aktualisieren und Importieren erhalten.
- Auf dem Handy und mit der Tastatur sind dieselben Aufgaben möglich. Nach „Zurück“ bleibt der gewählte Tag oder die bearbeitete Regel im Blick. Änderungen gelten erst nach § 6. Sofortaktionen wie „Länger wach bleiben“ sind klar als solche erkennbar.
- **Übergreifende Abnahme** – Ein Kind der Zielgruppe findet ohne Erklärung die nächste Weckzeit samt Grund, lässt nur morgen aus, stellt den Plan wieder her und legt eine Montagsregel an. Es kann vor dem Speichern sagen, was sich ändert. Eine technische Eingabe oder Hilfe bei einem dieser Schritte verfehlt das Ziel.

### So liest du die Grundrisse

Die Skizzen folgen [Kaleido UX-01](https://github.com/Levtos/kaleido/issues/8), [PR #9](https://github.com/Levtos/kaleido/pull/9) und dem [UI-Kit](https://github.com/Levtos/kaleido/blob/main/docs/ux/README.md). Auf dem Handy öffnet das Menü die Modulauswahl als Dialog. Am Desktop steht links die einklappbare Modulleiste. In beiden Breiten liegen die waagerechten Reiter über dem Inhalt. Die Skizzen zeigen den Inhalt darunter. Lies jede Spalte von oben nach unten. „Links“ und „Rechts“ liegen am Desktop nebeneinander. Eckige Klammern markieren Schaltflächen.

Somnus übernimmt die gewählte Darstellung von Kaleido (Poppy One oder Graphit, System/Hell/Dunkel). Eine Hauptüberschrift, ruhige Flächen und feine Trennlinien gliedern die Seite. Glas bleibt auf die Navigation beschränkt. Einfarbige Lucide-Symbole stehen beim Statuswort. Listen, Tabellen, Dialoge, Zeitfelder, Häkchen, Schalter und Hinweise folgen dem UI-Kit. Hinweise zu Fehlern oder Sperren stehen direkt bei der betroffenen Aktion und bleiben auch bei geschlossenem „Mehr“ sichtbar.

## 2. Startseite · „Heute“

**Grundriss · Heute**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Du bist wach • seit 07:10 | **Kopf über beide Spalten** · Du bist wach • seit 07:10 | |
| Morgen um 05:55 Uhr wecke ich dich, weil du arbeitest.<br>[Tag ansehen] · [Warum?]<br>[Monat] [Regeln] [Einstellungen]<br>Abläufe · Verlauf | Morgen um 05:55 Uhr wecke ich dich, weil du arbeitest.<br>[Tag ansehen] · [Warum?] | [Monat] [Regeln] [Einstellungen]<br>Abläufe · Verlauf |
| **Mehr** · Herkunft des Zustands und Frist | **Mehr unter beiden Spalten** · Herkunft des Zustands und Frist | |

![Heute – Desktop, hell](ux/mockups/heute-hell.png)

[Desktop dunkel](ux/mockups/heute-dunkel.png) · [Handy hell](ux/mockups/heute-handy.png)

Ganz oben stehen der aktuelle Zustand und ein Satz zum nächsten Wecken. Die vier Zustände heißen „Du bist wach“, „Du machst dich bereit zum Schlafen“ (Vor-Schlaf), „Du schläfst“ und „Du wachst gerade auf“. Bei einer Vermutung steht etwa „Du machst dich wohl bereit zum Schlafen.“ Beginn und verbleibende Zeit erscheinen nur, wenn Prisma sie kennt.

> Morgen um 05:55 Uhr wecke ich dich, weil du arbeitest.

„Warum?“ zeigt die entscheidende Regel, Ausnahme oder Verschiebung in Alltagssprache. Tippen auf die Zeit öffnet genau diesen Tag. Ist morgen ausgelassen, bleiben Auslassung und nächster echter Wecktermin erkennbar. Ist der geprüfte Zeitraum leer, steht dort etwa „Bis zum 31. Mai wecke ich dich nicht, weil alle Regeln aus sind.“ Bei unklarer Planung gilt § 7. „Monat“, „Regeln“, „Einstellungen“, „Abläufe“ und „Verlauf“ sind direkt erreichbar.

**Tagesleiste und Schlafzeilen.** Unter dem Kopf steht der gemeinsame Baustein „Tagesleiste“ aus dem Prisma-UX-Lastenheft §7.2a: Tagesphase jetzt, nächster Wechsel, Leiste Frühmorgen → Frühmorgen mit Sonnenauf- und -untergang, Jetzt-Strich mit Personenfigur, antippbare Phasen mit ‹ ›, [Alle 12 Phasen] [Warum?]. Darunter drei Schlafzeilen:

| Zeile | Beispiel |
| --- | --- |
| Zustand | „Wach seit 07:04 Uhr · zuletzt als Schlaf erkannt 00:14–07:04 Uhr“ |
| Vor-Schlaf | „Vor-Schlaf möglich · heute ab 23:00 Uhr · wenn die Bedingungen passen“ |
| Nächstes Wecken | „Morgen um 05:55 Uhr · Arbeitstag“ |

Die Personenfigur zeigt den Zustand an der Figur (zu Hause, weg, schläft) und ist für weitere Personen vorbereitet. Schlaf und Wecken je weitere Person sind noch nicht Teil von Somnus.

**Abnahme**

- Bei allen vier Zuständen erkennt das Kind auf den ersten Blick, was gerade passiert. Ein Wechsel und eine anderswo geänderte Weckzeit erscheinen ohne Neuladen.
- Bei einer Handzeit steht „Morgen um 03:00 Uhr wecke ich dich, weil du diese Zeit gewählt hast.“ Bei fehlender Grundlage erscheint keine erfundene Uhrzeit.
- Nach Wiederanlauf bleiben Beginn und Ende des laufenden Aufwachens gleich. Eine verpasste Weckzeit erscheint nicht als nächstes Wecken.

## 3. Monat und einzelner Tag

### 3.1 „Mein Monat“

**Grundriss · Mein Monat**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Mai 2026 · [Zurück] [Heute] [Weiter] | **Kopf über beide Spalten** · Mai 2026 · [Zurück] [Heute] [Weiter] | |
| Tagesliste mit Datum, Tagesart, Zeit und Grund<br>[Tag öffnen] · Auswahl und Tagesgrund | Monatsraster mit Tagesart, Zeit und Grund | Gewählter Tag · [Tag öffnen] |
| **Mehr** · Weitere Gründe und Abdeckung des Monats | **Mehr unter beiden Spalten** · Weitere Gründe und Abdeckung des Monats | |

![Mein Monat – Desktop, hell](ux/mockups/monat-hell.png)

[Desktop dunkel](ux/mockups/monat-dunkel.png) · [Handy hell](ux/mockups/monat-handy.png)

„Zurück“, „Heute“ und „Weiter“ wechseln den Zeitraum. Jeder Tag zeigt Datum, Tagesart, Uhrzeit oder „Kein Wecken“ und einen kurzen Grund. Auf schmalen Bildschirmen darf die Darstellung untereinander stehen. Heute, Auswahl und „Nur für diesen Tag“ sind unterscheidbar. Die Beispiele zeigen voneinander unabhängige Tage im Mai 2026.

| Tag | Tagesart | Wecken | Warum? |
| --- | --- | --- | --- |
| Mo, 4. Mai | Arbeitstag | 05:55 Uhr | Du arbeitest. |
| Sa, 9. Mai | Wochenende | 09:30 Uhr, vorläufig | Du darfst länger schlafen. |
| Do, 14. Mai | Feiertag | 08:00 Uhr | Du hast die Zeit gewählt. |
| Mo, 18. Mai | Urlaub | Kein Wecken | Du lässt diesen Tag aus. |
| Di, 19. Mai | Krank | 10:00 Uhr | Du hast für Krankheit 10:00 Uhr gewählt. |
| Mi, 20. Mai | Abwesend | Kein Wecken | Du bist nicht zu Hause. |

Prisma unterscheidet Arbeitstag, Wochenende, Feiertag, Urlaub, Krank und Abwesend. Fehlt eine verlässliche Tagesart, steht „Noch offen“. Bei „Abwesend“ steht schon im Plan „Kein Wecken – du bist nicht zu Hause“, auch wenn eine Regel eine Uhrzeit vorsieht. Bei mehreren Gründen zeigt „Warum?“ die von Prisma gemeldeten Gründe und die ausschlaggebende Entscheidung. Private Termintitel bleiben verborgen. Vorläufige Zeiten bleiben erkennbar, bis der Schlafbeginn feststeht. Bei Verschiebung über Mitternacht stehen ursprünglicher Tag und tatsächliches Weckdatum zusammen.

**Abnahme**

- Bei drei Wochen mit einem passenden ganztägigen Reiseeintrag zeigt jeder betroffene Tag „Abwesend“ und „Kein Wecken“. Auch bei ausgefallener Anwesenheitserkennung startet kein automatischer Vor-Schlaf. „Heute“ überspringt diese Tage beim nächsten Wecktermin. Der erste Tag nach der Reise folgt wieder seinem eigenen Plan.
- In einem Monat mit 31 Tagen sind auch der erste und letzte Tag erreichbar. Beim Monatswechsel bleiben Lücken ausdrücklich offen. Ein Monat ohne Termine kann trotzdem Arbeitstage und Weckzeiten haben.
- Bei gleichem Ergebnis zeigen Start und Monat dieselbe Uhrzeit und denselben Grund. Eine Verschiebung durch Mindestschlaf erscheint am ursprünglichen Tag mit dem neuen Ziel und erzeugt keinen zweiten Wecker.

### 3.2 „Nur für diesen Tag“

**Grundriss · Nur für diesen Tag**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Samstag, 9. Mai · Wochenende | **Kopf über beide Spalten** · Samstag, 9. Mai · Wochenende | |
| Bisher 09:30 Uhr · Mindestschlaf<br>[Zeit wählen] [Wecken auslassen]<br>[Wieder nach Plan]<br>[Zur Vorschau] · [Zurück] | Bisher 09:30 Uhr · Mindestschlaf<br>[Zeit wählen] [Wecken auslassen] | [Wieder nach Plan]<br>[Zur Vorschau] · [Zurück] |
| **Mehr** · Zeitumstellung und Wirkung der Ausnahme | **Mehr unter beiden Spalten** · Zeitumstellung und Wirkung der Ausnahme | |

![Nur für diesen Tag – Desktop, hell](ux/mockups/tag-hell.png)

[Desktop dunkel](ux/mockups/tag-dunkel.png) · [Handy hell](ux/mockups/tag-handy.png)

Oben stehen Wochentag, Datum, bisheriger Plan und Grund. „Zeit wählen“ schlägt die geplante Zeit vor, sonst eine noch gültige Zeit aus Prisma. „Wecken auslassen“ braucht keine Uhrzeit. Es gilt immer nur eine der beiden Ausnahmen für dieses Datum. „Wieder nach Plan“ hebt sie auf und zeigt vorab den jetzt gültigen Plan, auch wenn dieser inzwischen geändert wurde. Andere Tage und die Regel bleiben unangetastet.

Eine Handzeit gewinnt für ihr Datum auch gegen einen gewöhnlichen Kalenderhinweis zum Auslassen, Terminkonflikte, die Freigabe ab Frühmorgen und den Mindestschlaf. Sie gewinnt auch gegen „Abwesend“: Ohne Handzeit zeigt die Tagesansicht an solchen Tagen „Kein Wecken – du bist nicht zu Hause“. Mit Handzeit, etwa nach früherer Rückkehr, gilt die gewählte Zeit (Bennis Entscheidung vom 15.12.2026: eine von Hand gesetzte Weckzeit gilt immer). Geweckt wird trotzdem nur aus dem Schlaf zu Hause. Bei Bedarf steht vor der Bestätigung bei Bedarf „Ich wecke dich um 03:00 Uhr, auch wenn du erst kurz geschlafen hast.“ Das gilt auch bei fehlendem Kalender oder Schlafbeginn, solange Prisma die Eingabe bestätigen kann.

**Abnahme**

- Am freien Samstag 03:00 wählen, speichern und neu öffnen. Auch nach Neustart bleibt 03:00 erhalten. Danach auslassen und wieder aufheben. Am nächsten Samstag gilt weiterhin die normale Regel.
- Eine vergangene oder bei der Zeitumstellung übersprungene Zeit wird mit „Wähle eine spätere Uhrzeit“ beziehungsweise „Diese Uhrzeit gibt es an diesem Tag nicht – wähle eine andere“ abgewiesen. Bei doppelter Stunde nennt die Vorschau das erste Vorkommen.
- Bei Ausfall des Kalenders bleibt die bestätigte Handzeit sichtbar. Nach ihrem Widerruf kann „Noch offen“ richtig sein. Ein bereits verbrauchtes Wecken derselben Schlafnacht beginnt kein zweites Mal.

## 4. Regeln · „Wann soll ich dich wecken?“

**Grundriss · Regeln**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Wann soll ich dich wecken? · [Regel anlegen] | **Kopf über beide Spalten** · Wann soll ich dich wecken? · [Regel anlegen] | |
| Regeln in Reihenfolge · An/Aus · Ziehen<br>[Bearbeiten] [Nach oben] [Nach unten]<br>Passender Beispieltag und Grund<br>[Zur Vorschau] | Regeln in Reihenfolge · An/Aus · Ziehen<br>[Bearbeiten] [Nach oben] [Nach unten] | Passender Beispieltag und Grund<br>[Zur Vorschau] |
| **Mehr** · Sonderregeln und Entfernen | **Mehr unter beiden Spalten** · Sonderregeln und Entfernen | |

![Regeln – Desktop, hell](ux/mockups/regeln-hell.png)

[Desktop dunkel](ux/mockups/regeln-dunkel.png) · [Handy hell](ux/mockups/regeln-handy.png)

**Grundriss · Regel anlegen**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Regel anlegen · An/Aus | **Kopf über beide Spalten** · Regel anlegen · An/Aus | |
| Wochentage mit Häkchen · [Alle Tage]<br>Sechs Tagesarten mit Häkchen<br>[Uhrzeit] oder [Kein Wecken]<br>Regel als Satz · [Zur Vorschau] [Zurück] | Wochentage mit Häkchen · [Alle Tage]<br>Sechs Tagesarten mit Häkchen | [Uhrzeit] oder [Kein Wecken]<br>Regel als Satz · [Zur Vorschau] [Zurück] |
| **Mehr** · Name ändern und bestehende Zusatzbedingungen | **Mehr unter beiden Spalten** · Name ändern und bestehende Zusatzbedingungen | |

![Regel anlegen – Desktop, hell](ux/mockups/regel-anlegen-hell.png)

[Desktop dunkel](ux/mockups/regel-anlegen-dunkel.png) · [Handy hell](ux/mockups/regel-anlegen-handy.png)

Die Liste zeigt je Regel einen vorlesbaren Satz, An/Aus und die Reihenfolge. Vorbelegt sind „An Arbeitstagen wecke ich dich um 05:55 Uhr“ und „An freien Tagen lasse ich dich mindestens so lange schlafen, wie du gewählt hast“. Die zweite Regel umfasst Wochenende, Feiertag, Urlaub und Krank. Bei der zweiten Regel stehen die freie Weckzeit und die Dauer aus Prisma direkt dabei. Eine neue Einrichtung braucht für beide einen konkreten Vorschlag. Die Beispielwerte 09:30 Uhr und acht Stunden in diesem Dokument legen dafür keinen neuen Standard fest. Vorhandene persönliche Werte haben Vorrang.

**„Regel anlegen“** öffnet einen vorausgefüllten Entwurf. Der Name ergibt sich aus der Auswahl und kann geändert werden.

1. „An welchen Tagen?“ bietet Häkchen für Montag bis Sonntag und „Alle Tage“.
2. „Was für ein Tag ist es?“ bietet sechs einzelne Häkchen für Arbeitstag, Wochenende, Feiertag, Urlaub, Krank und Abwesend. Mindestens ein gewählter Wochentag und eine gewählte Tagesart müssen passen. Bei „Abwesend“ erklärt ein Hinweis „Wenn du nicht zu Hause bist, wecke ich dich nicht.“ Bei gemischter Auswahl gilt die Uhrzeit nur für die übrigen passenden Tage.
3. „Um wie viel Uhr?“ öffnet ein Uhrzeitfeld. Alternativ lässt sich „Kein Wecken“ wählen. An/Aus bestimmt, ob die Regel mitmacht. Ein Satz liest die Auswahl vor, etwa „Montags wecke ich dich um 07:00 Uhr, wenn du arbeitest.“
4. Ziehen oder „Nach oben“ und „Nach unten“ ändern die Reihenfolge. Unter den eingeschalteten Regeln gewinnt im Zielbild die erste passende Regel. Die Anzeige erklärt „Diese Regel steht weiter oben.“ Prisma berücksichtigt danach die gültigen Kalender- und Schutzregeln sowie den Vorrang der Tagesausnahme.

Bearbeiten, Ausschalten und Entfernen zeigen ihre Auswirkungen vorab. Bei leerer Auswahl nennt das Feld den nächsten Schritt. Bestehende Sonderregeln, etwa ein Zweiwochenrhythmus, bleiben verständlich erkennbar und beim Ändern anderer Regeln vollständig erhalten.

**Abnahme**

- Eine Montagsregel für Arbeitstage trifft weder einen freien Montag noch einen Dienstag. Bei zwei Treffern wechseln nach dem Verschieben die maßgebliche Regel und das Beispiel im Plan. Ausschalten erhält die Auswahl.
- Ein gewöhnlicher Arbeitstag ohne weitere Einflüsse ergibt 05:55 Uhr. Automatisches Wecken ist ab Beginn des Frühmorgens am Weckdatum erlaubt. Beginnt er um 05:35 Uhr, wird eine Regel für 05:00 Uhr frühestens um 05:35 Uhr wirksam. 05:55 Uhr bleibt 05:55 Uhr. Eine Handzeit um 03:00 Uhr bleibt von der Grenze unberührt.
- Bei gleichem Wochentag sind etwa 09:00 Uhr im Urlaub und 10:00 Uhr bei Krankheit getrennt wählbar. Auch die oberste Regel mit allen sechs Häkchen löst bei „Abwesend“ kein Wecken aus.
- Ein freier Tag mit späterem Schlafbeginn zeigt die Verschiebung samt Grund. Ohne bekannten Beginn gibt es keine erfundene Mindestschlafrechnung. Die Regel lässt sich vollständig ohne Formeln oder Prioritätszahlen anlegen.

## 5. Einstellungen · „Schlafen und Aufwachen“

**Grundriss · Einstellungen**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Schlafen und Aufwachen | **Kopf über beide Spalten** · Schlafen und Aufwachen | |
| Vor-Schlaf vor Arbeit und frei · Mindestschlaf<br>Urlaub, Krank, Abwesend · je Liste [Hinzufügen] [Ändern] [Entfernen]<br>Wecksignale · Schalter · [Wecksignale importieren]<br>[Zur Vorschau] | Vor-Schlaf vor Arbeit und frei · Mindestschlaf<br>Urlaub, Krank, Abwesend · je Liste [Hinzufügen] [Ändern] [Entfernen] | Wecksignale · Schalter · [Wecksignale importieren]<br>[Zur Vorschau] |
| **Mehr** · Frühmorgen erklärt · Profile · Termine · freie Zeiträume · [Standard wiederherstellen] | **Mehr unter beiden Spalten** · Frühmorgen erklärt · Profile · Termine · freie Zeiträume · [Standard wiederherstellen] | |

![Einstellungen – Desktop, hell](ux/mockups/einstellungen-hell.png)

[Desktop dunkel](ux/mockups/einstellungen-dunkel.png) · [Handy hell](ux/mockups/einstellungen-handy.png)

### 5.1 Zeiten und Tagesarten

- „Ab wann darf deine Schlafenszeit beginnen?“ hat zwei Uhrzeitfelder. Vor einem Arbeitstag gilt zunächst 23:00 Uhr am Vorabend, vor einem freien Tag 00:00 Uhr am Wecktag. Ein Beispiel mit beiden Daten erklärt Mitternacht. Das ist die früheste automatische Freigabe. Der Fernseher muss an, der PC aus und die Person sicher zu Hause sein. Bei „Abwesend“ entfällt der automatische Start unabhängig vom Anwesenheitssignal. Die Freigabe endet mit dem Frühmorgen. Eine fehlende Tagesphase verhindert einen neuen automatischen Start. Die Knöpfe bleiben jederzeit nutzbar.
- „Wie lange möchtest du mindestens schlafen?“ zeigt Stunden und Minuten. Gezählt wird ab dem ersten tatsächlichen Einschlafen dieser Schlafepisode, auch am Wochenende, Feiertag, im Urlaub und bei Krankheit. Die Zeit der Vorbereitung zählt nicht mit. Unter „Mehr“ steht „Ich wecke dich frühestens, wenn der Frühmorgen beginnt.“ Diese Erklärung ersetzt das Uhrzeitfeld für die Untergrenze. Dort stehen außerdem Weckprofile, Zeit für das Fertigmachen, Umgang mit frühen Terminen, Kalenderhinweise und von Hand eingetragene freie Zeiträume. Diese Zeiträume ändern keinen Termin.
- „Woran erkenne ich den Tag?“ zeigt drei getrennte Suchlisten für „Urlaub“, „Krank“ und „Abwesend“, jeweils mit „Hinzufügen“, „Ändern“ und „Entfernen“. Für Urlaub und Krank sind „enthält Urlaub“ und „enthält Krank“ vorbelegt. Unter „Abwesend“ steht etwa „Füge ein Wort für Reisen hinzu, bei denen du nicht zu Hause bist.“ Ein einfaches Wort genügt. Gesucht wird im Namen ganztägiger Termine. Ein Treffer genügt. Bei vorhandenen Mustern erklärt „Ein Stern steht für beliebigen Text“ die Bedeutung. Eigene Suchmuster bleiben erhalten. Gleiche Wörter mit anderer Großschreibung oder äußeren Leerzeichen erscheinen je Liste nur einmal.

**Abnahme**

- Freitag vor einem freien Samstag zeigt Samstag 00:00 Uhr. Sonntag vor einem Arbeitsmontag zeigt Sonntag 23:00 Uhr. Allein das Erreichen der Uhrzeit startet keinen Vor-Schlaf. Bei einem leeren Zeitfenster steht „Wähle eine frühere Zeit, damit du noch vor dem Ende des Frühmorgens starten kannst.“
- Bei beispielhaft acht Stunden und Einschlafen um 02:00 Uhr an einem gewöhnlichen freien Tag ist 10:00 Uhr die früheste automatische Zeit. Bei Zeitumstellung zählen tatsächlich vergangene Stunden. Ein erneuter Schlafknopfdruck verschiebt den Schlafbeginn nicht.
- „Krank“ als ganztägiger Termin macht den Tag frei, ein kurzer Arzttermin mit demselben Wort nicht. Bei mehrtägiger Abwesenheit bleibt der erste Tag nach ihrem Ende unberührt. Beim Wechsel von der alten Standardliste landen „Urlaub“ und „Krank“ jeweils in ihrer Liste. Fehlte im alten Standard „Krank“, wird es einmalig ergänzt. Eigene Suchwörter bleiben erhalten. Bei unklarer Zuordnung fragt die Vorschau, zu welcher Liste das Wort gehört. Beim Leeren einer Liste erklärt sie, dass nur diese Erkennung entfällt. Die übrigen Listen, Wochenenden und Feiertage bleiben erhalten. Leer bleibt auch nach Neustart leer.
- Steht „Auslandsreise“ in der Liste „Abwesend“, sperrt der passende ganztägige Termin Wecken und automatischen Vor-Schlaf. Ein kurzer Termin mit diesem Wort tut das nicht. Urlaub zu Hause allein löst diese Sperre ebenfalls nicht aus.

### 5.2 „Woran merke ich, dass du wach bist?“

„Wecksignale“ erklärt „Wenn du zum Beispiel duschst, weiß ich, dass du wach bist.“ Dusche/Warmwasser, Etagentür öffnen oder aufschließen und Nintendo Switch aktiv haben eigene Schalter. Neue, noch nicht zugeordnete Signale sind aus. Bei fehlender Verbindung steht der Grund daneben. Die Switch bleibt bis zur verfügbaren Anbindung als „Noch nicht verfügbar“ erkennbar. Fenster, Terrassentür, Kaffeemaschine, PC, langes „An“ am Bett und ausgeschalteter Schlaf-Fokus sind als bestehende Signale erklärt. Die PS5 gehört nicht dazu.

**„Wecksignale importieren“** steht als normale Schaltfläche direkt bei den Signalen. „Wähle die Datei, die deine Dusche und deine Tür zuordnet.“ Erst ein Druck öffnet die Auswahl. Abbrechen behält den bisherigen Stand. Nach erfolgreicher Prüfung folgt § 6. Zuordnen und Einschalten sind getrennt erkennbar.

**Abnahme**

- Eine neue Zuordnung zeigt nur die betroffenen Namen. Dieselbe Datei ein zweites Mal ändert nichts. Eine ungeeignete Datei lässt alle bisherigen Zuordnungen bestehen. Ein rohes Dateifeld oberhalb der Seite fällt durch.
- Nur ein neues gültiges Signal nach Beginn von Schlaf oder Aufwachen zählt. Einschalten des Schalters bei bereits laufender Dusche, erneutes Verbinden, doppelte Meldung und Neustart machen niemanden wach. Ein defektes Signal blockiert kein anderes.
- Im Vor-Schlaf beendet die Dusche nichts. Schlaf-Fokus an ändert nichts. Fokus aus oder langes „An“ während Schlaf oder Aufwachen macht wach. Arbeitslicht braucht ein weiteres langes „An“ im Wachzustand. Ein kurzer Druck ändert keinen Schlafzustand.

## 6. Vorschau · „Was ändert sich?“

**Grundriss · Vorschau**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Was ändert sich? | **Kopf über beide Spalten** · Was ändert sich? | |
| Nur neue, geänderte und entfernte Punkte<br>Neue Reihenfolge, falls geändert<br>Folgen für betroffene Tage<br>[Speichern] [Zurück] [Verwerfen] | Nur neue, geänderte und entfernte Punkte<br>Neue Reihenfolge, falls geändert | Folgen für betroffene Tage<br>[Speichern] [Zurück] [Verwerfen] |
| **Mehr** · Weitere betroffene Tage in Klartext | **Mehr unter beiden Spalten** · Weitere betroffene Tage in Klartext | |

![Vorschau – Desktop, hell](ux/mockups/vorschau-hell.png)

[Desktop dunkel](ux/mockups/vorschau-dunkel.png) · [Handy hell](ux/mockups/vorschau-handy.png)

Vor dem Speichern sieht das Kind ausschließlich die Unterschiede und deren tatsächliche Folgen. Jeder geänderte Punkt erhält eine Zeile. Beispiele für verschiedene Änderungen:

- **Neu** – Regel 3 weckt dich montags um 07:00 Uhr, wenn du arbeitest.
- **Geändert** – Am Montag wecke ich dich um 07:00 statt um 05:55 Uhr.
- **Verschoben** – „Montag“ steht jetzt vor „Arbeitstage“.
- **Entfernt** – Am Samstag gilt wieder dein normaler Plan.
- **Neu verbunden** – Dusche mit „Dusche im Bad“ und Etagentür mit „Eingangstür im Flur“.

„Zurück“ erhält den Entwurf, „Verwerfen“ lässt alles wie bisher, „Speichern“ übernimmt die geprüften Änderungen nach Bestätigung durch die zuständige Stelle. Erst der bestätigte Stand erscheint als gespeichert. Auch ein Zurücksetzen, ein Import oder das Löschen einer Regel durchläuft die Vorschau. Aufklappen zeigt höchstens weitere betroffene Tage in Klartext.

**Abnahme**

- Bei zwei neuen Verbindungen und zwanzig unveränderten zeigt die Vorschau genau zwei neue Verbindungen. Beim Verschieben einer Regel erscheinen keine scheinbar gelöschten und neu angelegten Regeln.
- Ein wirkungsloser Entwurf zeigt „Alles ist wie vorher – geh zurück, um etwas zu ändern.“ Speichern ist dann nicht möglich. Die Vorschau löst weder Wecken noch Geräteaktionen aus.
- Hat sich der Ausgangsstand inzwischen geändert, bleibt der Entwurf erhalten. „Der Plan hat sich geändert – prüfe die Änderungen noch einmal.“ Erst nach erneutem Vergleich ist Speichern möglich. Bei unklarer Bestätigung wird der Stand geprüft, bevor derselbe Auftrag erneut möglich ist.

## 7. Fehler und leere Ansichten

Jede betroffene Ansicht nennt in einem verständlichen Satz die Lage und den nächsten Schritt. Verfügbare Teile bleiben bedienbar. Die folgenden Zeiten sind Beispiele und dürfen nur mit einer von Prisma bestätigten Frist erscheinen.

| Situation | Sichtbarer Satz |
| --- | --- |
| Laden | „Ich hole deinen Weckplan – warte kurz.“ |
| Kalender erfolgreich leer | „Du hast keine Termine – schau unter Regeln nach deinen Weckzeiten.“ |
| Abruf fehlgeschlagen, letzter passender Stand noch gültig | „Dein Kalender ist gerade nicht erreichbar – prüfe ihn vor 14:00 Uhr noch einmal, denn bis dahin gilt der letzte Stand.“ |
| Frist abgelaufen oder Datum nicht abgedeckt | „Für diesen Tag fehlt dein Kalender – wähle selbst eine Weckzeit.“ |
| Prisma nicht erreichbar | „Ich kann deinen Plan gerade nicht prüfen – versuche es später noch einmal.“ |
| Zustand unbekannt | „Ich weiß gerade nicht, ob du schläfst – prüfe die Verbindung.“ |
| Keine Regeln | „Du hast noch keine Regel – tippe auf ‚Regel anlegen‘.“ |
| Noch kein Verlauf | „Ich kenne noch keine Schlafzeiten – schau nach deiner nächsten Nacht wieder nach.“ |
| Datei ungeeignet | „Diese Datei passt nicht – wähle die Datei für deine Wecksignale.“ |
| Schreibrecht fehlt | „Du kannst den Plan hier nur ansehen – öffne die Einstellungen in Prisma.“ |
| Speichern unklar | „Ich weiß noch nicht, ob dein Plan gespeichert ist – prüfe den aktuellen Plan.“ |

**Abnahme** – Laden, erfolgreich leer, gültiger letzter Stand, unbekannt und bewusst ausgelassen sind unterscheidbar. Bei Fristende wechselt nur die betroffene Automatik auf „Noch offen“. „Kein Wecken“ verlangt eine bestätigte Entscheidung. Ein erneuter Abruf verlängert bei Fehler die Frist nicht. Bei fehlender Verbindung zu Prisma wird keine erfolgreiche Handänderung versprochen.

## 8. Regie und Rückblick

### 8.1 „Einschlafen und Aufwachen“

**Grundriss · Einschlafen und Aufwachen**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Aktueller Zustand · Restzeit · nächster Schritt | **Kopf über beide Spalten** · Aktueller Zustand · Restzeit · nächster Schritt | |
| [Vor-Schlaf starten] [Schlafen] oder [Länger wach bleiben]<br>Einschlafen · Warnung · Medien · Regen<br>Aufwachen · Musik · Licht · Rollo · Schrittstatus<br>[Reihenfolge ändern] [Zur Vorschau] | [Vor-Schlaf starten] [Schlafen] oder [Länger wach bleiben]<br>Einschlafen · Warnung · Medien · Regen | Aufwachen · Musik · Licht · Rollo · Schrittstatus<br>[Reihenfolge ändern] [Zur Vorschau] |
| **Mehr** · Vorlauf, Zeiten je Schritt und Gründe für Sperren | **Mehr unter beiden Spalten** · Vorlauf, Zeiten je Schritt und Gründe für Sperren | |

![Einschlafen und Aufwachen – Desktop, hell](ux/mockups/ablaeufe-hell.png)

[Desktop dunkel](ux/mockups/ablaeufe-dunkel.png) · [Handy hell](ux/mockups/ablaeufe-handy.png)

Beim Einschlafen zeigt Somnus die verbleibende Zeit und den nächsten Schritt. Ein manueller Start von Vor-Schlaf oder Schlaf ist als bewusste Aktion erkennbar. „Länger wach bleiben“ verlängert den Vor-Schlaf. Die Warnung am Fernseher, ihr Vorlauf, Medien aus und Einschlafgeräusche wie Regen sind mit Zeiten und Reihenfolge einstellbar. Für das Aufwachen lassen sich etwa Musik, Licht und Rollo auswählen, verschieben und zeitlich am geplanten Weckbeginn ausrichten. Zu jedem Schritt ist erkennbar, wann er dran ist und ob er noch aussteht, angefragt, gesendet, bestätigt, verhindert, abgebrochen oder abgelaufen ist.

**Abnahme**

- Vor-Schlaf hat regulär 45 Minuten. Eine erlaubte Verlängerung gibt wieder volle 45 Minuten, ohne den Beginn zu ändern. Nach Ablauf folgt Schlaf ohne neue Frist. Bewusstes „Schlafen“ gibt 45 Minuten, deren Ende den Schlaf nicht beendet. Das Ausschalten des Fernsehers allein beendet den Vor-Schlaf nicht. Bei vorübergehend unbekanntem TV oder PC läuft die Uhr weiter und Prisma prüft die Fälligkeit bei Rückkehr.
- Nach dem Aufwachen darf bei wieder erfüllten Bedingungen sofort ein neuer Vor-Schlaf beginnen. Ein neuer bewusster Vor-Schlaf aus dem Schlaf eröffnet eine neue Episode. Der Wechsel des Betriebstags allein setzt nichts zurück.
- Geplant 06:00 Uhr, Rückkehr 06:20 Uhr im Schlafkontext ergibt höchstens 40 verbleibende Minuten. Ab 07:00 Uhr ist der Beginn verpasst. Ohne Schlafkontext gibt es kein Nachholen. Ein laufendes Aufwachen behält seinen tatsächlichen Beginn. Nur der früheste wirksame Termin einer Schlafnacht weckt.
- „Das Fenster ist offen – schließe es, wenn du das Rollo senken möchtest“ erklärt eine Sperre. Ein gesendeter Wunsch belegt keine Bewegung. Nach Abbruch, Fristende oder Neustart werden alte Warnungen und Einmalaktionen nicht nachgespielt.

### 8.2 „Meine Nächte“

**Grundriss · Meine Nächte**

| Handy | Desktop links | Desktop rechts |
| --- | --- | --- |
| **Oben** · Nacht auswählen · [Zurück] [Weiter] | **Kopf über beide Spalten** · Nacht auswählen · [Zurück] [Weiter] | |
| Zustand · damals nächstes Wecken<br>Zeitfolge mit Schlaf und Unterbrechungen<br>Geplant und tatsächlich aufgewacht<br>[Warum?] | Zustand · damals nächstes Wecken<br>Zeitfolge mit Schlaf und Unterbrechungen | Geplant und tatsächlich aufgewacht<br>[Warum?] |
| **Mehr** · Gründe und einzelne Schritte der gewählten Nacht | **Mehr unter beiden Spalten** · Gründe und einzelne Schritte der gewählten Nacht | |

![Meine Nächte – Desktop, hell](ux/mockups/naechte-hell.png)

[Desktop dunkel](ux/mockups/naechte-dunkel.png) · [Handy hell](ux/mockups/naechte-handy.png)

Eine Nacht zeigt als zusammenhängenden Verlauf, wann und warum sich etwas geändert hat. Oben stehen Zustand und nächstes Wecken zum betrachteten Zeitpunkt. Darunter folgen Einschlafen, Unterbrechungen, geplantes und tatsächliches Aufwachen. „Warum?“ zeigt bei Bedarf die zugehörigen Schritte mit verständlichen Gründen. Die Schlafnacht reicht vom Beginn des Frühmorgens bis zum nächsten Beginn des Frühmorgens.

**Abnahme** – Eine Nacht mit zwei Schlafabschnitten zeigt beide mit der Unterbrechung dazwischen. Der letzte Schlafbeginn ersetzt nicht den ersten für den Mindestschlaf. Ein Neustart erzeugt keinen neuen Eintrag. Fehlende Zeiten bleiben offen. Einzelverläufe interner Felder erscheinen auch in den Details nicht.

## 9. Voraussetzungen für die Abnahme

**Abgleich mit dem Bestand.** K9 sieht zunächst Lesen vor. Der Prisma-Entwurf 1.2.0 schließt Somnus-Schreibrechte ausdrücklich aus. Der Rückkanal für Ablaufwünsche allein genügt dafür nicht. Die folgenden Listen benennen Bedarf nach E+7, erteilen keine Rechte und ändern keine Fremdprojekte. Die Fachnamen in der Tabelle dienen ausschließlich der Abgrenzung für die Projekte.

### Was Kaleido dafür können muss

- **Ansichten (#11, #14)** – Alle beschriebenen Ansichten im gemeinsamen Erscheinungsbild anbieten, einschließlich Tagesdetails, Auswahl, Sortieren, verständlicher Vorschau, Import, Zurücksetzen, Fehlern und „Warum?“. Das Fehlen einer Ansicht darf andere Plugins nicht beeinträchtigen.
- **Live-Aktualisierung** – Änderungen an Zustand, Frist, Plan, Kalendergültigkeit, Signalverfügbarkeit und Schritten ohne Neuladen gemeinsam anzeigen. Entwürfe erhalten und Konflikte kenntlich machen. Nach Verbindungsverlust erst mit vollständigem aktuellem Stand wieder handeln. Keine eigene Bewertung der Datengültigkeit und keine zweite Schlafhistorie.
- **Begrenzte Bedienrechte (#14)** – Nur die folgenden Änderungen an Prisma für Somnus zulassen. Je Zeile gelten Vorschau, Prüfung und Bestätigung. Nicht angebotene Rechte bleiben gesperrt.

| Bereich | Genau benötigter Änderungsumfang |
| --- | --- |
| Automatischer Vor-Schlaf | `before_workday`, `before_free_day` |
| Zusätzliche Signale | `hot_water_enabled`, `floor_door_enabled`, `nintendo_enabled` |
| Tagesarten | Drei getrennte Musterlisten für Urlaub, Krank und Abwesend anstelle der gemeinsamen Liste `vacation_pattern` sowie `manual_holiday_intervals`. Die Schreibrechte für die Listen umfassen nur Hinzufügen, Ändern und Entfernen von Suchmustern je Tagesart. |
| Weckprofile | Für `weekday` und `weekend` nur `label`, `wake_time`, `wake_window_minutes`, `minimum_sleep_minutes`, `provisional_lead_minutes` |
| Regeln | In `rules` anlegen, ändern, entfernen und sortieren. Bearbeitbar sind `name`, `enabled`, `weekdays`, `wake_time`, `action`, Reihenfolge über `priority` und die sechs einzeln wählbaren Tagesarten aus § 10. Das bisherige `on_holiday` allein deckt die gewünschte Auswahl nicht ab. Weitere bestehende Bedingungen bleiben erhalten. |
| Automatische Planung | `routine_duration_minutes`, `calendar_conflict_behavior`, `calendar_skip_titles`, `calendar_wake_pattern`. Kalenderhinweise werden als einfache Wörter und Uhrzeiten bedient. |
| Tagesausnahme, getrennt von Einstellungen | Für das gewählte lokale Datum eine Uhrzeit setzen, auslassen oder die Ausnahme widerrufen. Kein Zugriff auf interne Zeitberechnung, Kennungen oder Verbrauch. |

- **Getrennte Aktionen** – Vor-Schlaf, Schlaf und Verlängerung bei Prisma anfordern. Für den Import nur die geprüfte Zuordnung unterstützter Wecksignale durch Prisma anstoßen. Kein allgemeines Ändern von Quellen, Geräten, Kalenderbindungen, Berechtigungen, Zuständen, Fristen oder vollständigen Parametersätzen. Die zeitliche Gestaltung der Ablaufschritte gehört Somnus. Die laufende Zustandsfrist gehört Prisma.
- **Regie (#24)** – Wünsche je Episode und Schritt samt Gültigkeit, Rücknahme, Abbruch und Ablauf über Prisma vermitteln. Nach Neustart Bedarf neu bewerten. Gewünscht, gesendet und nachweislich eingetreten getrennt ausweisen. Fehlend, deaktiviert, gestört, gesund und unbekannt unterscheiden. Ein fehlender Status beweist keinen Ausfall.

### Was Prisma dafür liefern muss

- Für mindestens 31 aufeinanderfolgende lokale Tage und jeden angezeigten Monat je Datum die Tagesart, erkennbare Gründe, Arbeits- oder Freistatus, passende Regel, Ausnahme, geplante und wirksame Zeit mit Datum oder bestätigtes Auslassen, Verschiebung, Konflikt, Vorläufigkeit und Datenqualität liefern. Nicht abgedeckte Tage einzeln kennzeichnen. Der bisher beschriebene 30-Tage-Horizont allein garantiert keinen vollständigen angezeigten Monat.
- Nächstes Wecken mit Grund, geprüften Zeitraum, Kalenderabdeckung, letzten erfolgreichen Abruf, Gültigkeitsende und Fehler getrennt liefern. Keine Termininhalte für Erklärungen voraussetzen. Dieselbe Tagesart bestimmt automatischen Vor-Schlaf und Mindestschlaf.
- Die automatische Weckuntergrenze ist der Beginn der zentralen Tagesphase „Frühmorgen“ am Weckdatum gemäß [M9.2, Prisma #266](https://github.com/Levtos/prisma/issues/266#issuecomment-7740721768). Sie ersetzt die feste Untergrenze (`wake_floor` entfällt als Schreibparameter). Die Jahrestabelle reicht von 04:12 bis 05:35 Uhr. Damit ist 05:55 Uhr durchgehend zulässig. Prisma legt bei unbekannter Phase den sicheren Rückfallwert fest und liefert die wirksame Grenze samt Grund. Somnus setzt keinen Ersatzwert. Handzeiten bleiben von beiden Grenzen unberührt. Für den automatischen Vor-Schlaf bleibt bei fehlender Phase der Start gesperrt.
- Wirksame Vorgaben für die Ersteinrichtung liefern. Die freie Standardzeit und die Mindestdauer brauchen sinnvolle Vorgaben aus Prisma. Für Bestandsnutzer keine stillen Änderungen.
- Prisma liefert je Datum die sechs Tagesarten Arbeitstag, Wochenende, Feiertag, Urlaub, Krank und Abwesend einzeln unterscheidbar und wertet Regeln nach diesen Tagesarten, Wochentagen und Reihenfolge aus. Es erklärt Treffer und Ergebnis auch bei Überschneidungen. Die drei Musterlisten gelten für ganztägige Termine im Hauptkalender. „Abwesend“ verhindert Wecken und automatischen Vor-Schlaf auch bei gleichzeitigem Urlaub oder fehlender Anwesenheitsmeldung. Die tatsächliche Anwesenheit bleibt zusätzlicher Schutz. Somnus leitet keine Tagesart selbst ab.
- Die aufgeführten Änderungen und Einzelaktionen gezielt prüfen und bestätigen oder verständlich ablehnen. Vorschau und gespeicherter Plan müssen auf derselben Entscheidung beruhen. Zwischenzeitliche Änderungen erkennen. Beim Import ausschließlich zulässige Signalzuordnungen prüfen und deren Unterschiede mit lesbaren Namen melden.
- Zustand, Herkunft, Verlässlichkeit, Episode, Beginn, ersten und letzten tatsächlichen Schlafbeginn, Frist, geplanten und tatsächlichen Weckbeginn, Restzeit, verpasste und verbrauchte Termine sowie Verlauf mit Gründen liefern. Nach Wiederherstellung keine neuen Eintritte erfinden. Neue Signale von alten Meldungen unterscheiden.
- Wünsche und Rücknahmen den zuständigen Plugins zugänglich machen und Wirkung, Sperrgrund und Verfügbarkeit getrennt zurückmelden. Bei fehlendem Beleg bleibt die Wirkung unbekannt.

## 10. Entscheidung · Sechs Tagesarten

[Benni, 19.12.2026](https://github.com/levtos/somnus/pull/1#issuecomment-7858194847) hat Variante B um „Abwesend“ erweitert. Die Regel kann jede Tagesart einzeln auswählen.

| Tagesart | Folge für den Plan |
| --- | --- |
| Arbeitstag | Standardmäßig um 05:55 Uhr wecken. |
| Wochenende | Eigene Regel mit Mindestschlaf. |
| Feiertag | Eigene Regel mit Mindestschlaf, auch unter der Woche. |
| Urlaub | Eigene Regel mit Mindestschlaf, etwa um 09:00 Uhr. |
| Krank | Eigene Regel mit Mindestschlaf, etwa um 10:00 Uhr. |
| Abwesend | Du bist nicht zu Hause. Kein Wecken und kein automatischer Vor-Schlaf. |

Die bisherigen gemeinsamen Regeln für freie Tage umfassen weiterhin Wochenende, Feiertag, Urlaub und Krank. „Abwesend“ wird über eine eigene Suchliste für ganztägige Termine erkannt. Dadurch ist schon vor einer Reise der Plan richtig. Ein Ausfall der Anwesenheitserkennung hebt die Sperre nicht auf. Umgekehrt ersetzt ein fehlender Kalendereintrag keine bestätigte Anwesenheit. Die Anwesenheitserkennung schützt weiterhin zusätzlich.

## 11. Grundlagen und Abgrenzung

- [Somnus §§ 2–8](lastenheft-somnus.md) und [Prisma 1.2.0](https://github.com/Levtos/prisma/blob/main/docs/beta/bereich-4/somnus-1.2.0.md) für Zustände, Zeitregeln, Wiederherstellung und Regie.
- [Prisma #294](https://github.com/Levtos/prisma/issues/294) – U1 in § 5.2, U2 in § 6, U3 in § 8.2. Die strengere Vorgabe für Somnus schließt Rohdaten auch in aufklappbaren Details aus.
- [Kaleido-Lastenheft](https://github.com/Levtos/kaleido/blob/main/docs/lastenheft.md) und [Entscheidungsakte](https://github.com/Levtos/kaleido/blob/main/docs/entscheidungsakte.md), insbesondere P0.2, G1, G3, K7, K9, K13, K21 und E+7. Siehe [#11](https://github.com/Levtos/kaleido/issues/11), [#14](https://github.com/Levtos/kaleido/issues/14) und [#24](https://github.com/Levtos/kaleido/issues/24).
- Der frühere Weckplaner und die frühere Mediensteuerung sind Bestand. Die überholte Zuordnung der Einschlafregie an Fabula gilt nicht mehr. Schlafplatzerkennung, gezieltes Couch-Wecken und Gesundheitsauswertung sind keine Abnahmekriterien.
