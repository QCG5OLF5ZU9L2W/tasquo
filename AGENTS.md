# AGENTS.md – Tasquo (Posteingang und Arbeitsvorbereitung für die Praxis)

Diese Datei hält fest, **was** gebaut wird und **welche Entscheidungen bereits gefallen sind**.
Wer an diesem Projekt arbeitet (Mensch oder Coding-Agent), hält sich daran. Abweichungen nur nach
Rücksprache mit dem Projektverantwortlichen. **Es wird erst gebaut, wenn der jeweilige Schritt definiert und
abgestimmt ist.**

Stand: 2026-12-04 (F1–F19; Pflichtenheft Fassung 1 → PFLICHTENHEFT.md; Quellen als Plugins → PLUGINS.md;
**nichts gebaut**)

---

## 1. Ziel

Ein **Posteingang für die ganze Praxis**, in dem alles landet, was jemand bearbeiten muss – egal, woher es
kommt: Papier vom Scanner, Fax, Mail, KIM, Telefon, Hinweise aus anderen Systemen. Zu jedem Eingang bereitet
ein Sprachmodell die **Aufgaben** vor, die es im Schriftstück erkennt (Arbeitsvorbereitung); ein Mensch prüft,
entscheidet und schließt ab.

Tasquo ersetzt keine Fachsysteme. Die Patientenakte bleibt im AIS (CGM), Termine bleiben in VisitPlan. Tasquo
ist der Ort, an dem die Arbeit zwischen diesen Systemen sichtbar wird und nicht vergessen werden kann.

## 2. Leitlinien

| # | Leitlinie |
|---|---|
| L1 | **Nichts geht verloren, nichts wird vergessen.** Jeder Eingang hat jederzeit genau einen sichtbaren Zustand und muss einen Abschluss erreichen. Was offen bleibt, meldet sich von selbst. |
| L2 | **Das Modell schlägt vor, der Mensch entscheidet.** Vorbereitete Aufgaben sind Vorschläge mit Beleg. Ausgeführt wird erst nach Bestätigung, automatisch nur, wo eine Stufe dafür ausdrücklich freigegeben ist. |
| L3 | **Einfach im Alltag.** Sichtbar ist, was für die tägliche Arbeit gebraucht wird; alles andere ist eingeklappt oder steckt im Menü. |
| L4 | **Abstrakt gegenüber den Quellen.** Tasquo kennt keine Quelle beim Namen. Jede Quelle ist ein eigenes Plugin, austauschbar und abschaltbar. |
| L5 | **Daten bleiben im Haus.** Selbst betrieben, keine Cloud, keine externe API, keine Telemetrie. Möglichst wenige Orte, an denen Patientendaten dauerhaft liegen. |
| L6 | **Messbar.** Jede Korrektur eines Vorschlags ist ein Urteil. Daraus ergibt sich je Aufgabenart, wie gut die Vorbereitung ist. |

## 3. Technische Festlegungen

| # | Festlegung |
|---|---|
| T1 | **Nextcloud-App**, eigenständig wie VisitPlan: Sie hängt nicht an John (johm, johp, johv) und läuft auch ohne jede Quelle (Vorgänge von Hand). |
| T2 | **Mehrsprachig** (Oberfläche, Meldungen, Fehlertexte). Erste Sprachen: Deutsch und Englisch. |
| T3 | **Im Haus betrieben**, auf der vorhandenen Nextcloud der Praxis. |
| T4 | **Quellen sind Plugins** mit Manifest (PLUGINS.md). Die App bringt einen festen Baukasten an Steuerelementen mit; Plugins beschreiben, was angezeigt wird, sie bringen keinen eigenen Oberflächen-Code in Nextcloud. |
| T5 | **Lizenz:** GNU Affero General Public License, Version 3 (`LICENSE`). |

Offen und zu entscheiden (P1): Sprache und Bauart der App – klassische Nextcloud-App (PHP, Vue) oder externe
App (AppAPI/ExApp, etwa Python wie John) – sowie Ort des Workflow-Kerns (in der App oder als eigener Dienst).

## 4. Getroffene fachliche Entscheidungen

| # | Entscheidung |
|---|---|
| F1 | **Name: Tasquo** (Vorgabe vom 2026-12-04: „der Name darf nicht deutsch sein und kann künstlich sein“ – „Tasquo!“). |
| F2 | **Eine abstrakte App wie VisitPlan, nicht an johp gebunden** (Vorgabe vom 2026-12-04: „ich hätte schon gern eine abstrakte App wie VisitPlan, die nicht an johp hängt“). |
| F3 | **Jede Quelle ist ein eigenes Plugin; die Datenquellen sind als Module konfigurierbar** (Vorgabe vom 2026-12-04). Die Quelle des Posteingangs ist damit abstrakt; der Scanner ist ein Eingang von vielen. |
| F4 | **Der Posteingang enthält alles.** Zu jedem Element gibt es eine aufklappbare Arbeitsfläche, geöffnet mit einem **kleinen Dreieck**. **Alle Elemente darin sind ebenfalls klappbar.** (Vorgaben vom 2026-12-04.) |
| F5 | **Konfiguration steckt hinter einem Menü.** Was nicht für die tägliche Arbeit gebraucht wird, muss nicht sofort sichtbar sein (Vorgabe vom 2026-12-04: „die GUI muss möglichst einfach sein“). |
| F6 | **Kontextabhängige Arbeitsfläche.** Was aufgeklappt erscheint, richtet sich danach, welche Aufgaben das Modell im Schriftstück erkannt hat (Vorgabe vom 2026-12-04: „das muss dann aber kontextabhängig kommen, je nachdem was das Modell an Aufgaben aus der Mail erkannt hat“). |
| F7 | **Aufgabenvorbereitung durch ein Sprachmodell** (Einschätzung vom 2026-12-04: „was du jetzt gezeigt hast, ist letztlich eine potentielle Aufgabenvorbereitung, die das LLM erzeugt und aus dem Text des Schriftstücks ableitet. Die Idee ist gut.“). Regeln dazu: PFLICHTENHEFT.md Abschnitt 5. |
| F8 | **Objekt und Aufgabe sind zweierlei.** Eine Mail bleibt eine Mail mit allen Funktionen einer Mail (antworten, weiterleiten, Original, Anhänge …), auch wenn ein Verarbeiter darin Aufgaben erkannt hat (Vorgabe vom 2026-12-04: „wenn es eine Mail ist, müssen auch die Funktionen einer Mail an sich verfügbar sein; johm prüft ja nur Mails auf das jeweilige Todo“). Dasselbe gilt für Dokumente und Anrufe. |
| F9 | **johm ist der Posteingang der Mails mit Verarbeitung und KI** – ein Eingang mit Verarbeiter, nicht der Eigentümer einer Vorgangsart (Klarstellung vom 2026-12-04). Termine kommen aus VisitPlan. |
| F10 | **Die Kalendervorschau folgt dem heutigen johm**: Wochen aufklappbar, Tagesspalten, freie Zeiten als Knöpfe mit Farbe je Ärztin, Vormittag und Nachmittag getrennt (Vorgabe vom 2026-12-04: „die Kalendervorschau ist beim derzeitigen johm besser gelöst“). |
| F11 | **Der Posteingang ist Arbeitsfläche, kein Archiv.** Die Patientenakte bleibt im AIS; Tasquo hält Dokumente nur, bis sie nachweislich abgelegt sind. |
| F12 | **Nextcloud als Ort ist vertretbar:** Dort liegen heute schon Patientendaten für die Termine (Auskunft vom 2026-12-04). Der Postkorb erweitert den Zweck eines bekannten Systems, er schafft keinen neuen Ort. Verarbeitungsverzeichnis und Rechte werden für den neuen Zweck nachgezogen. |
| F13 | **Der Scanner schreibt direkt in Nextcloud** (WebDAV, Epson DS-790WN; „einmal Windows weniger“, 2026-12-04). Die verarbeitende Quelle erfährt davon und beginnt sofort. |
| F14 | **Kein Trennblatt.** Ein Dokument je Scanauftrag; der Scanner ist am Touch schnell zu bedienen (2026-12-04). Landen doch zwei Personen in einem PDF, geht es in die manuelle Bearbeitung. |
| F15 | **Paperless wird derzeit nicht eingesetzt** (2026-12-04). Tasquo setzt kein DMS voraus. |
| F16 | **Mehrere Treffer führen zur manuellen Bearbeitung.** Eine automatische Erledigung gibt es nur bei eindeutigem Ergebnis (aus johp P14, 2026-12-04: „wir arbeiten ja an einer automatisierten Ablage. Mehrere Treffer führen zu einer manuellen Ablage.“). |
| F17 | **Der Postkorb ist auch zentraler Workflow** (Rückfrage vom 2026-12-04: „der Postkorb ist aber auch zentraler Workflow, oder?“ – bejaht). Vorgänge haben Schritte, Rollen und Fristen. Umfang und Bauart: P2. |
| F18 | **Fehlertoleranz und Ausfalltoleranz** sind Teil des Entwurfs (Vorgabe vom 2026-12-04: „das muss auf der einen Seite fehlerfrei funktionieren, auf der anderen Seite ist der Prozess grundsätzlich fehlertolerant und ggf. ausfalltolerant zu gestalten“). Fällt Tasquo aus, arbeitet die Praxis wie heute weiter; nach dem Wiederanlauf fehlt nichts. |
| F19 | **Gebaut wird nur nach Abstimmung** (Vorgabe vom 2026-12-04). Neue Schritte werden als Entwurf beschrieben, mit nummerierten Entscheidungen; die Entscheidung kommt nach Freigabe als neues F in diese Datei. |

## 5. Offene Punkte (in dieser Reihenfolge zu definieren)

| # | Punkt | Stand |
|---|---|---|
| P1 | **Bauart der App:** klassisch (PHP, Vue) oder extern (AppAPI/ExApp, Python); Nextcloud-Version der Praxis; Webhooks (`webhook_listeners`) verfügbar? | offen |
| P2 | **Workflow-Kern:** wenige fest beschriebene Vorgangsarten als Zustandsautomaten in Tasquo (Vorschlag) oder eine Prozess-Maschine wie Windmill (Open Core; Audit-Export nur kommerziell). | Vorschlag: eigener kleiner Kern |
| P3 | **Plugin-Vertrag:** Manifest, Objektarten, Aufgabenarten, Bausteine, Aktionen, Rückruf, Abschluss, Lebenszeichen → PLUGINS.md. | Entwurf, zur Freigabe |
| P4 | **Pflichtenheft Fassung 1** → PFLICHTENHEFT.md. | Entwurf, zur Freigabe |
| P5 | **Aufgabenarten der ersten Stufe** (Terminanfrage, Befundfrage, Rückruf, Dokument zuordnen, Befund abzeichnen, Erinnerung …) und ihre Felder. | zu beschreiben |
| P6 | **Rollen und Gruppen:** Rollen der Plugins (MFA, Empfang, Ärztin, Praxisleitung) auf Nextcloud-Gruppen abbilden; Restkorb-Dienst im Dienstplan. | zu beschreiben |
| P7 | **Grenze zum Medizinprodukt:** Tasquo organisiert, bewertet aber nichts Medizinisches selbst; Markierungen werden nur aus der Quelle übernommen. Festhalten und prüfen lassen. | zu klären |
| P8 | **Datenschutz:** Zweck im Verarbeitungsverzeichnis ergänzen, Rechtekonzept, Ausschluss vom Sync, Benachrichtigungen ohne Inhalt, Löschfristen. | zu beschreiben |
| P9 | **Rückprüfung im Labor:** Kopie des CGM-Bestands on prem als Labor; dort zuerst klären, wie Daten heraus- und hineinkommen (2026-12-04). Die Rückprüfung wird Quelle von Tasquo. | in Arbeit (außerhalb von Tasquo) |
| P10 | **Name des Prinzips** „Arbeitsvorbereitung“ (Vorschlag: „Prep“). | offen |

## 6. Projektschritte (Vorschlag)

| Schritt | Inhalt | Voraussetzung |
|---|---|---|
| 0 | **Definition:** P1–P8 entscheiden, Pflichtenheft und Plugin-Vertrag freigeben. | – |
| 1 | **Kern:** Posteingang, Vorgänge mit Zuständen, Verlauf, Zuständigkeit, Fristen, Menü mit Konfiguration, Vorgang von Hand. | 0 |
| 2 | **Plugin-Vertrag** mit einem Prüf-Plugin; Lebenszeichen je Quelle. | 1 |
| 3 | **Erstes echtes Plugin: johp** (Dokumente vom Scanner über Nextcloud). | 2 |
| 4 | **Plugin johm** (Mails mit Aufgaben) und **VisitPlan** (freie Termine) als Fähigkeit. | 2 |
| 5 | **Plugins johv, KIM, Fax, Rückprüfung.** | 2, P9 |
| 6 | **Auswertung:** Quoten je Aufgabenart aus den Korrekturen. | 3 |

## 7. Bezüge

- **nopaper/johp** (Repository `nopaper`, Ordner `johp/`): Lesen und Zuordnen von Dokumenten; liefert als Plugin an Tasquo.
- **nopaper/johm**: Mail-Posteingang mit KI; liefert als Plugin an Tasquo.
- **kumero** `ARBEITSVORRAT.md`: verwandtes Muster – ein abstrakter Posteingang, der keine Quelle beim Namen kennt, Beiträge je Quelle, Vertrag für Quellen. Tasquo überträgt das Muster von der Buchhaltung auf die ganze Praxis.
- **Mockups** (2026-12-04): Design-Fläche „Posteingang in Nextcloud – Mockup“, maßgeblich ist das Artboard „Posteingang – einfach“ und die Elemente darunter.

## 8. Grenzen (nicht verhandelbar)

- Daten nach Art. 9 DSGVO bleiben im Haus: keine Cloud, keine externe API, keine Telemetrie.
- Tests nur mit **synthetischen** Daten. Echte Dokumente, Mails, Namen oder Befunde kommen nie ins Repository, in Tests, Issues oder Chats.
- Protokolle enthalten keine Inhalte, nur Kennungen, Codes und Zeiten.
- Benachrichtigungen enthalten keine Patientendaten („3 Vorgänge im Posteingang“, nie ein Name).
- Keine Tokens, Schlüssel oder Zugangsdaten in Commits oder Chats.
- Sprache in Code, Doku und Commits: Deutsch; Oberfläche mehrsprachig (T2).
