# PFLICHTENHEFT.md – Tasquo (Fassung 1, Entwurf zur Freigabe)

Stand: 2026-12-04. Bezug: AGENTS.md (L1–L6, T1–T5, F1–F19), PLUGINS.md.
**Status: Entwurf, nichts gebaut.** Die A-Nummern sind Anforderungen zur Freigabe; nach Freigabe werden sie
als F in AGENTS.md übernommen.

---

## 1. Ausgangslage

Heute sind Scannen und Ablegen in der Praxis faktisch ein Schritt: Wer scannt, weiß, wessen Blatt es ist, und
legt es ab. Mit maschineller Zuordnung (johp) und Mailverarbeitung (johm) zerfällt das in **Eingang – Warten –
Rest von Hand bearbeiten**. Daraus folgen zwei Anforderungen (F18): Das Automatische muss fehlerfrei sein, und
der Prozess muss fehler- und ausfalltolerant sein. Rückwärts geprüft wird heute praktisch nicht; wie oft von
Hand falsch abgelegt wird, weiß niemand.

Gleichzeitig kommen Aufgaben über viele Kanäle herein (Papier, Fax, Mail, KIM, Telefon) und hängen bis zur
Erledigung oft am Gedächtnis einzelner Menschen. Tasquo macht diese Arbeit an einer Stelle sichtbar und
bereitet sie vor.

## 2. Rollen

| Rolle | Arbeitet in Tasquo | Sieht |
|---|---|---|
| MFA (Dienst am Posteingang) | arbeitet die offenen Vorgänge ab, ordnet zu, legt ab | Vorgänge ihrer Gruppen |
| Empfang | Terminanfragen, Rückrufe, Absagen | Vorgänge ihrer Gruppe |
| Ärztin | Befunde abzeichnen, Rückfragen entscheiden | Vorgänge, die ihr zugewiesen sind |
| Praxisleitung | Eskalationen, Auswertung, Verdacht aus der Rückprüfung | alles, Konfiguration |
| Administrator | Plugins, Vorgangsarten, Rollen und Gruppen, Fristen | Konfiguration, keine Inhalte nötig |

Die Rollen werden auf Nextcloud-Gruppen abgebildet (P6).

## 3. Der Posteingang (Oberfläche)

| # | Anforderung |
|---|---|
| A1 | **Eine Liste für alles** (F4): je Zeile Eingang, Vorgang mit Bezug, Sicherheit, Fälligkeit, wer dran ist. Älteste bzw. fällige zuerst; Überfälliges hervorgehoben. |
| A2 | **Oben nur das Nötigste:** Titel mit Zahl der offenen und überfälligen Vorgänge, Suche, Filter „Meine / Alle“, Menüknopf. |
| A3 | **Das kleine Dreieck** klappt einen Vorgang in der Liste auf (F4); mehrere dürfen offen sein. Tastatur: Pfeile zum Wandern, Enter oder Leertaste zum Auf- und Zuklappen. |
| A4 | **Alles in der Arbeitsfläche ist klappbar** (F4): Objekt, jede Aufgabe, Antwort, Rückfrage an das Modell, Verlauf. Selten Gebrauchtes ist zunächst zu (Rückfrage, Verlauf). Der Zustand bleibt je Nutzer erhalten. |
| A5 | **Kontextabhängig** (F6): Die Arbeitsfläche zeigt eine Karte je erkannter Aufgabe; was nicht erkannt wurde, erscheint nicht (eine reine Absage zeigt keinen Kalender). |
| A6 | **Objektleiste** (F8): Oben in der Arbeitsfläche stehen die Standardfunktionen der Objektart (PLUGINS.md Abschnitt 4), Seltenes unter „Mehr“. |
| A7 | **Kalendervorschau wie im heutigen johm** (F10): Wochen aufklappbar, Tagesspalten mit „x frei“, Zeiten als Knöpfe mit Farbbalken je Ärztin, Vormittag und Nachmittag getrennt; Wünsche aus dem Schriftstück sichtbar (ausgegraut, was nicht passt); der Vorschlag des Modells hervorgehoben. |
| A8 | **Menü für alles Weitere** (F5): Plugins und Quellen, Vorgangsarten, Rollen und Fristen, Auswertung, Vorgang von Hand anlegen. Ein Punkt am Menüknopf zeigt, wenn eine Quelle hakt. |
| A9 | **Zum selben Bezug:** Gehören mehrere offene Vorgänge zur selben Person, verweisen sie aufeinander. |
| A10 | **Mehrsprachig** (T2); barrierearm (Tastatur, Kontraste, Beschriftungen). |

Mockups: Design-Fläche „Posteingang in Nextcloud – Mockup“ (2026-12-04), Artboard „Posteingang – einfach“ und
die Artboards unter „Jedes Element aufgeklappt“.

## 4. Vorgänge, Zustände, Abschluss

| # | Anforderung |
|---|---|
| A11 | **Zustände:** `eingegangen` → `in_vorbereitung` (Plugin arbeitet) → `offen` → `in_arbeit` → `erledigt` oder `verworfen`; dazu `wartet_auf_quelle`, wenn eine Aktion bei einem Plugin hängt. |
| A12 | **Abschluss meldet die Quelle** (L1, PLUGINS.md Q11): Ein Dokument ist erledigt, wenn es nachweislich im AIS liegt, eine Antwort, wenn sie verschickt ist – nicht durch den Klick. |
| A13 | **Zuständigkeit und Frist** je Vorgang aus der Vorgangsart; Eskalation nach Frist an eine festgelegte Gruppe. |
| A14 | **Verlauf mit Herkunft:** Jeder Eintrag nennt, wer ihn erzeugt hat (Eingang, Plugin mit Fassung, Mensch, Tasquo). |
| A15 | **Vorgang von Hand:** Jeder Berechtigte kann einen Vorgang anlegen (Erinnerung, Notiz, Bezug, Frist, Zuständig). Tasquo ist auch ohne Plugin nutzbar. |
| A16 | **Dubletten:** Derselbe Inhalt über zwei Eingänge (Fax und Papier) wird über eine Kennung zu einem Vorgang zusammengeführt (PLUGINS.md Q16). |
| A17 | **Mehrere Treffer oder Personen** führen zur Bearbeitung von Hand (F16, F14). |

## 5. Aufgabenvorbereitung durch das Modell (F7)

| # | Anforderung |
|---|---|
| A18 | **Feste Aufgabenarten mit festem Schema.** Das Modell wählt aus der Liste der freigegebenen Aufgabenarten, es erfindet keine. Die Ausgabe ist strukturiert und prüfbar. |
| A19 | **Jede Aufgabe mit Beleg:** die Textstelle, aus der sie abgeleitet ist, sichtbar an der Aufgabe. Ohne Beleg keine Aufgabe. |
| A20 | **Das Modell schlägt vor, der Code holt Fakten, der Mensch entscheidet** (L2): Termine, Befundstatus und Personen kommen aus den Fachsystemen über Fähigkeiten der Plugins, nie aus dem Modell. Das Modell formuliert nur Entwürfe aus diesen Fakten. |
| A21 | **Korrigierbar:** „Nicht zutreffend“ an jeder Aufgabe, „+ Aufgabe ergänzen“ am Objekt. Entwürfe passen sich an. |
| A22 | **Korrekturen sind Urteile** (L6): Je Aufgabenart wird gezählt, wie oft richtig, übersehen oder zu viel erkannt wurde; Quote mit 95-%-Bereich. |
| A23 | **Kennzeichnung:** Was das Modell vorbereitet hat, ist als Vorschlag erkennbar; nach außen gehende Texte tragen den KI-Hinweis (wie johm J43). |
| A24 | **Keine medizinische Bewertung** (P7): Tasquo und die Plugins übernehmen Markierungen aus der Quelle (etwa die des Labors), bewerten aber selbst nichts Medizinisches und ordnen nicht nach medizinischer Dringlichkeit. Antwortentwürfe enthalten keine Befundwerte. |
| A25 | **Automatisch nur mit Freigabe:** Eine Aufgabenart darf ohne Klick erledigt werden, wenn sie dafür ausdrücklich freigegeben ist und die Quelle eindeutig sicher ist (z. B. Barcode, eindeutiger Treffer im AIS). |

## 6. Fehler- und Ausfalltoleranz (F18)

| # | Anforderung |
|---|---|
| A26 | **Nichts verschwindet:** Jeder Eingang bekommt beim Eintreffen eine Kennung; die Rechnung *eingegangen = abgeschlossen + offen* muss jederzeit aufgehen. |
| A27 | **Ersatzweg:** Fällt Tasquo oder ein Plugin aus, bleibt der Eingang (Nextcloud-Ordner, Postfach) der Notfall-Posteingang; die Praxis arbeitet wie heute. Nach dem Wiederanlauf wird nachgeholt. |
| A28 | **Lebenszeichen je Quelle** mit Grenze, ab wann sie als still gilt; Meldung an eine festgelegte Gruppe. Ein **Wächter außerhalb** prüft, ob Tasquo selbst lebt. |
| A29 | **Altersgrenzen:** offen länger als ein Arbeitstag → Erinnerung an den Dienst; länger als zwei → Meldung an die Praxisleitung; Eingang älter als zwei Stunden → Tasquo oder Plugin steht. Die Grenzen legt die Praxis fest. |
| A30 | **Morgenmeldung** an den Dienst: offene, überfällige, Verdachtsfälle – ohne Inhalte. |
| A31 | **Wiederholbar:** Jeder Schritt ist so gebaut, dass ein Abbruch mittendrin beim nächsten Lauf sauber fortgesetzt wird, ohne doppelte Ablage oder doppelte Mail. |

## 7. Rückprüfung

| # | Anforderung |
|---|---|
| A32 | **Rückprüfung als Quelle:** Ein Plugin vergleicht abgelegte Dokumente mit der Akte, in der sie liegen, und liefert nur Fälle, in denen ein sicheres Lesen der Akte widerspricht („Verdacht falsche Akte“). Unklares wird gezählt, nicht gemeldet. |
| A33 | **Herkunft je Ablage:** Zu jedem abgelegten Dokument hält Tasquo fest, auf welcher Stufe, mit welchen Plugins und Fassungen, wann und von wem es abgelegt wurde – ohne Patientendaten (Prüfsumme, Kennung im AIS). So lassen sich Ablagen später gezielt nachprüfen. |
| A34 | **Labor:** Die Rückprüfung wird zuerst an einer Kopie des Bestands im Haus erprobt (P9). |

## 8. Datenschutz und Sicherheit

| # | Anforderung |
|---|---|
| A35 | Patientendaten liegen nur in der Nextcloud der Praxis und in den Fachsystemen; Tasquo hält Dokumente nur bis zur nachweisbaren Ablage, danach nach kurzer Kontrollfrist gelöscht (auch aus Papierkorb und Versionen). |
| A36 | Eigener Gruppenordner für Tasquo, **vom Desktop- und Handy-Sync ausgeschlossen**; gearbeitet wird im Browser. |
| A37 | Benachrichtigungen und Protokolle ohne Inhalte (AGENTS.md Abschnitt 8). |
| A38 | Jedes Plugin mit eigenem technischen Konto und eigenem Schlüssel für Rückrufe; es sieht nur seine eigenen Vorgänge (PLUGINS.md Q17). |
| A39 | Verarbeitungsverzeichnis und Rechtekonzept werden für den neuen Zweck ergänzt (F12, P8). |

## 9. Abgrenzung

- Tasquo ist **kein Archiv und kein DMS** (F11, F15).
- Tasquo **bucht keine Termine selbst** und **legt nicht selbst im AIS ab**; das tun die Plugins über ihre Fähigkeiten.
- Tasquo **bewertet nichts Medizinisches** (A24).
- **Kein Prozess-Baukasten** zum Zusammenklicken; Vorgangsarten sind fest beschrieben und werden bei Bedarf ergänzt (P2).

## 10. Abnahme der ersten Stufe (Vorschlag)

1. Ein Vorgang von Hand lässt sich anlegen, zuweisen, mit Frist versehen und abschließen; der Verlauf zeigt alles.
2. Ein Prüf-Plugin liefert Vorgänge mit zwei Aufgaben; die Arbeitsfläche zeigt genau diese zwei Karten, alles klappbar.
3. Ein Plugin, das nicht antwortet, wird nach der eingestellten Zeit als still gemeldet; die Aktion bleibt „wartet auf …“ und wird nachgeholt.
4. Ein Abbruch während einer Aktion führt nach dem Neustart weder zu Verlust noch zu doppelter Ausführung.
5. Oberfläche in Deutsch und Englisch.
