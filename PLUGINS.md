# PLUGINS.md – Quellen als Plugins (Entwurf, Fassung 1, zur Freigabe)

Stand: 2026-12-04. Bezug: F2, F3, F4, F6, F8, F9, T4, P3.

Vorgabe des Verantwortlichen vom 2026-12-04: **Jede Quelle ist ein eigenes Plugin. Die Datenquellen müssen als
Module konfigurierbar sein.** Tasquo kennt keine Quelle beim Namen; es kennt nur den Vertrag, den jedes Plugin
erfüllt.

**Status: Entwurf, nichts gebaut.** Die Q-Nummern sind Vorschläge zur Freigabe.

---

## 1. Das Bild

```
 Eingänge             Plugins (Verarbeiter)          Tasquo (Nextcloud-App)
 ─────────            ─────────────────────          ──────────────────────
 Scanner ──────────▶  johp   Dokument lesen,   ─┐
 Fax ──────────────▶         zuordnen, ablegen  │
 Mail ─────────────▶  johm   Mail verstehen,    ├──▶  Posteingang · Vorgänge · Schritte
                             Entwurf, senden    │     Zuständigkeit · Fristen · Verlauf
 Telefon ──────────▶  johv   Anliegen notieren  │     Baukasten der Steuerelemente
 KIM ──────────────▶  kim    Nachricht, Befund  │     Menü: Plugins, Vorgangsarten, Rollen
 CGM-Kopie (Labor) ▶  rueckpruefung            ─┤
                      visitplan  freie Termine ─┘ (Fähigkeit, kein Eingang)
 von Hand ─────────▶  (in Tasquo selbst)
```

Drei Ebenen (F3, F9):

| Ebene | Was | Beispiele |
|---|---|---|
| **Eingang** | Kanal, über den etwas hereinkommt | Scanner, Fax, Mail, KIM, Telefon, Upload |
| **Plugin** | versteht den Inhalt, bereitet Aufgaben vor, führt Aktionen aus | johp, johm, johv, kim, rueckpruefung, visitplan |
| **Tasquo** | hält die Vorgänge, steuert, wer dran ist, zeigt alles in einer Liste | die App |

Ein Plugin kann Eingang und Verarbeiter zugleich sein (johm), nur Verarbeiter (johp liest Dokumente aus
mehreren Eingängen) oder nur eine **Fähigkeit** liefern, ohne eigene Vorgänge (visitplan: freie Termine,
buchen).

## 2. Begriffe

| Begriff | Bedeutung |
|---|---|
| **Objekt** | was hereinkam: Mail, Dokument, Anruf, KIM-Nachricht. Jede **Objektart** bringt ihre Standardfunktionen mit (F8). |
| **Aufgabe** | was ein Plugin im Objekt erkannt hat und vorbereitet: Terminanfrage, Befundfrage, Rückruf, Dokument zuordnen … Jede **Aufgabenart** hat ein festes Schema. |
| **Vorgang** | die Zeile im Posteingang: ein Objekt mit seinen Aufgaben, Zustand, Zuständigkeit, Frist und Verlauf. |
| **Fähigkeit** | was ein Plugin auf Anfrage kann, ohne selbst einen Vorgang zu liefern (freie Termine nennen, Patientin suchen, Mail senden, in CGM ablegen). |
| **Baustein** | ein Steuerelement aus dem festen Baukasten von Tasquo (Abschnitt 5). |

## 3. Was ein Plugin mitbringt (Manifest)

| # | Teil des Manifests | Inhalt |
|---|---|---|
| Q1 | **Kennung, Name, Fassung** | z. B. `johp`, „Dokumente“, `0.10.73`; Fassung des Plugin-Vertrags, die es erfüllt |
| Q2 | **Eingänge** | welche Kanäle es bedient (`scanner`, `fax`, `mail` …); leer bei reinen Fähigkeiten |
| Q3 | **Objektarten** | welche Objekte es liefert, je mit ihren Standardfunktionen (Abschnitt 4) |
| Q4 | **Aufgabenarten** | die Aufgaben, die es erkennen kann, je mit Schema (Felder, Pflichtfelder), Bausteinen und Aktionen |
| Q5 | **Fähigkeiten** | was andere Plugins oder Tasquo von ihm abfragen dürfen (`termine.frei`, `person.suchen`, `mail.senden`, `cgm.ablegen` …) |
| Q6 | **Rollen** | welche Rollen seine Aufgaben brauchen (MFA, Empfang, Ärztin …); die Praxis ordnet sie Nextcloud-Gruppen zu |
| Q7 | **Zusatzspalten** | was es zur Liste beisteuern darf (z. B. Betreff, Seiten) – sparsam, eingeklappt nach F5 |
| Q8 | **Adresse und Zugang** | Rückruf-Adresse, technisches Konto, Schlüssel für signierte Rückrufe |
| Q9 | **Lebenszeichen** | wie oft es sich meldet; ab wann es als „still“ gilt, legt die Praxis fest |

**Die Praxis legt fest, nicht das Plugin:** Ein- und Ausschalten je Plugin und je Aufgabenart, Zuordnung der
Rollen zu Gruppen, Fristen und Eskalation, Lebenszeichen-Grenzen. Das alles steckt im Menü (F5).

## 4. Objektarten und ihre Standardfunktionen (F8)

| Objektart | Immer sichtbar | Unter „Mehr“ |
|---|---|---|
| Mail | Antworten, Allen antworten, Weiterleiten, Original anzeigen, Anhänge | Kopfzeilen, in Ordner verschieben, ungelesen, drucken, Spam |
| Dokument | Blättern, Drehen, Herunterladen, Drucken | Seiten trennen, Seite löschen, Original-Scan, Fehlscan |
| Anruf | Zurückrufen, Nummer kopieren, Aufnahme | Mitschrift, Nummer sperren |
| KIM-Nachricht | Antworten über KIM, Weiterleiten, Original, Anhänge | Signatur prüfen, Kopfdaten, drucken |

Ein Anhang einer Mail kann als eigenes Objekt an ein anderes Plugin gehen („als Dokument an johp“).

## 5. Baukasten der Steuerelemente (T4)

Tasquo bringt die Bausteine mit; ein Plugin beschreibt, welche es für eine Aufgabe zeigt und womit sie gefüllt
werden. Jeder Baustein ist klappbar (F4).

| Baustein | wofür | genutzt von (Beispiele) |
|---|---|---|
| Nachrichtenverlauf | Mails, Notizen | johm |
| Dokumentvorschau | Seiten blättern | johp, kim, Fax |
| Felder mit Prüf-Chips | gelesene Werte und ihre Sicherheit | johp, kim |
| Bezugssuche | Patientin suchen und wählen | alle |
| Terminwahl | Wochen, Tagesspalten, freie Zeiten (F10) | Fähigkeit von visitplan |
| Texteditor mit Senden | Antwortentwurf | johm |
| Auswahl | Dokumentart, Folge, Ergebnis | alle |
| Checkliste | Teilschritte abhaken | Befund abzeichnen |
| Chat | Rückfrage an das Modell | johm, johp |
| Aktionsleiste | Knöpfe mit Bestätigung | alle |

Braucht ein Plugin einen neuen Baustein, kommt er in Tasquo, für alle. Für den Übergang darf ein Plugin einen
eigenen Bereich in einem abgeschotteten Rahmen einblenden; das ist die Ausnahme, nicht die Regel.

## 6. Der Vertrag zur Laufzeit

| # | Richtung | Was |
|---|---|---|
| Q10 | Plugin → Tasquo | **Vorgang einliefern:** Objekt, erkannte Aufgaben mit Beleg (Textstelle), Sicherheit je Aufgabe (`sicher` / `zu_pruefen` / `unbekannt`, Text dazu von der Quelle), Vorschlag, Daten für die Bausteine |
| Q11 | Plugin → Tasquo | **Ändern, Schritt abschließen, Abschluss melden.** Erledigt ist ein Vorgang, wenn die Quelle es meldet, nicht durch den Klick (L1). |
| Q12 | Tasquo → Plugin | **Aktion ausgelöst** (signierter Rückruf). Das Plugin führt aus und meldet das Ergebnis. |
| Q13 | Tasquo → Plugin | **Fähigkeit abfragen** (freie Termine, Personensuche); fehlt das Plugin, fehlt nur das, was von ihm kommt. |
| Q14 | Plugin → Tasquo | **Lebenszeichen**, mit Zahl der wartenden Eingänge. |
| Q15 | beide | **Ausfall:** Ist das Plugin weg, bleibt die Aktion als „wartet auf …“ stehen und wird wiederholt. Ist Tasquo weg, sammelt das Plugin und liefert nach. |
| Q16 | beide | **Kennung je Objekt** (Prüfsumme oder Kennung der Quelle), damit derselbe Inhalt über zwei Eingänge (Fax und Papier) als ein Vorgang erkannt wird. |
| Q17 | Plugin | **Rechte:** Ein Plugin sieht und ändert nur seine eigenen Vorgänge und die Aufgabenarten, für die es freigegeben ist. |

## 7. Die bekannten Plugins

| Plugin | Eingänge | Aufgabenarten (Beispiele) | Fähigkeiten | Stand |
|---|---|---|---|---|
| **johp** | Scanner, Fax, Mail-Anhang | Dokument zuordnen, Dokumentart, Ablage | `person.lesen`, `cgm.ablegen` | johp im Repository nopaper; Plugin nicht gebaut |
| **johm** | Mail | Terminanfrage, Absage, Befundfrage, Rezeptwunsch, Nachrücker-Zusage | `mail.senden` | johm im Repository nopaper; Plugin nicht gebaut |
| **johv** | Telefon | Rückruf, Anliegen | `anruf.zurueckrufen` | nicht gebaut |
| **visitplan** | – | – | `termine.frei`, `termin.buchen`, `nachrueckliste` | VisitPlan vorhanden; Anbindung zu beschreiben |
| **kim** | KIM | Befund abzeichnen | `kim.antworten` | nicht beschrieben |
| **rueckpruefung** | CGM-Kopie | Verdacht falsche Akte | – | P9, Labor |
| *von Hand* | – | Erinnerung, beliebiger Vorgang | – | Teil von Tasquo |

## 8. Entscheidungen zur Freigabe

| # | Vorschlag |
|---|---|
| Q-A | Plugins **beschreiben** (Manifest, Bausteine), sie bringen keinen Oberflächen-Code in Nextcloud. |
| Q-B | **Vorgangsarten gehören Tasquo**; sie setzen sich aus Aufgaben und Fähigkeiten mehrerer Plugins zusammen (eine Terminanfrage braucht johm und visitplan). |
| Q-C | **Abschluss meldet die Quelle.** |
| Q-D | **Jede Aufgabe trägt einen Beleg** aus dem Schriftstück; ohne Beleg keine Aufgabe. |
| Q-E | **Sicherheit in drei festen Stufen**, Text dazu von der Quelle. |
| Q-F | **Rückrufe signiert**, je Plugin eigener Schlüssel und eigenes technisches Konto. |
