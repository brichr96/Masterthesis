# Workflow & Abhängigkeiten — Phase 3

Stand: 2026-05-12. Basiert auf `bot_clusters.md` (6 Bots) und `thesis_inventory.md` (85 Items).

---

## Abhängigkeitsdiagramm

```mermaid
flowchart TD
    Start([Start: Repo-Stand wie Phase 1])

    subgraph Welle1["Welle 1 — parallel, read-mostly"]
      B2[Bot 2: Cross-Ref-Auditor]
      B3[Bot 3: Modell-Konsistenz]
      B4[Bot 4: Bibliographie-Kurator]
    end

    subgraph Welle2["Welle 2 — strukturelle Schreibarbeit"]
      B5[Bot 5: DSR-Methodik-Stratege]
    end

    subgraph Welle3["Welle 3 — inhaltliche Schreibarbeit"]
      B6[Bot 6: Schreib-Aufpolierer]
    end

    subgraph Welle4["Welle 4 — finale Pflege"]
      B1[Bot 1: LaTeX-Hausmeister]
    end

    End([Ziel: Rohfassung abgabefähig])

    Start --> B2
    Start --> B3
    Start --> B4

    B3 -.Coverage-Matrix sauber.-> B5
    B3 -.Anforderungs-Übersichtstabelle.-> B6
    B4 -.Dixon eingebunden, .bib sauber.-> B5
    B4 -.Quellen verfügbar.-> B6
    B5 -.Eval-Kapitel + Fazit stehen.-> B6
    B2 -.Refs gefixt.-> B1
    B5 -.T-030 Eval-Verweis aufgelöst.-> B2

    B6 --> B1
    B2 --> B1
    B1 --> End
```

Legende: durchgezogene Pfeile = harte Reihenfolge, gestrichelte Pfeile = Übergabe-Artefakt.

---

## Ablauflogik

### Welle 1 — parallel, drei Bots starten gleichzeitig

Die drei Bots lesen das Repo und arbeiten an drei disjunkten Bereichen. Keiner blockiert die anderen, weil ihre Edits unterschiedliche Files / unterschiedliche Stellen betreffen.

**Bot 2 (Cross-Ref-Auditor)** kann 8 von 9 Items autonom abarbeiten. Nur T-030 (Verweis auf "Evaluations-Kapitel" in Kap. 9) muss warten, bis Bot 5 das Eval-Kapitel angelegt hat — dann kann Bot 2 in einem Mini-Nachgang den Verweis auf das echte neue Kapitel-Label umbiegen.

**Bot 3 (Modell-Konsistenz)** beginnt mit einem **Klärungs-Dialog mit dir**: T-018 (Kap. 6 ↔ Kap. 8 Doppelung) ist eine offene Designentscheidung. Bot 3 stellt dir zwei klar formulierte Varianten zur Wahl (Kap. 6 konzeptionell-schlank halten vs. Mapping-Tabelle einbauen). Erst nach dieser Entscheidung führt Bot 3 die Konsistenz-Edits durch. Parallel: Coverage-Matrix-Diskrepanz (T-036/T-037/T-085) auflösen, Anforderungs-Übersichtstabelle in Kap. 5 bauen (T-038), ICPC-2 systematisch in Kap. 1/5/7/8 einführen (T-083), Wellness-Verlauf-Argumentation in Kap. 6 verstärken (T-060).

**Bot 4 (Bibliographie-Kurator)** startet mit der `.bib`-Triage der 22 ungenutzten Einträge (T-006) — für jeden Eintrag eine Entscheidung "behalten + zitieren wo" oder "entfernen". Triage wird vor irgendeinem Edit als Liste an dich gegeben. Parallel: Dixon 2026 an die 4 Stellen einbauen (T-082), die "2026"-Online-Quellen verifizieren (T-056), Belege für ACL-RSI / TSK-11 nachreichen (T-070, jetzt mit Literatur-Recherche).

### Welle 2 — Bot 5 wartet auf Welle 1

**Bot 5 (DSR-Methodik-Stratege)** kann erst loslegen, wenn Bot 3 die Coverage-Matrix konsolidiert hat und Bot 4 die für die Evaluation nötigen Quellen verfügbar gemacht hat. Bot 5 macht:
- T-079/T-084: openEHR-Entscheidung im Dialog mit dir. Wenn rein, dann kurz in Kap. 8 Standards verzahnen; wenn raus, dann Einleitung und Methodik knapp anpassen.
- T-055: DSRM-Demonstrationsstufe 2 ergänzen in Kap. 4 (verweisen auf Prototyp).
- T-078: FEDS-Quadranten pro Eval-Bestandteil explizit verorten.
- **T-080: Evaluations-Kapitel** — neues Kapitel (vermutlich neues `chapter_eval.tex` zwischen Kap. 8 und Kap. 9; oder `chapter9.tex` wird zu "Evaluation" und Diskussion wandert zu Kap. 10). Inhalt: dreistufige DSR-Evaluation (Anforderungs-Walkthrough = Coverage-Matrix; Illustrative Demonstration = Hamstring-Fall; Prototypischer Lackmustest). Eingebaute Reflexion gegen die Eval-Strategie aus Kap. 4.
- T-081: Fazit-Section am Schluss.
- T-039/T-040: alle Querverweise aus Kap. 1, Kap. 4, Kap. 9 nachziehen, sodass das neue Eval-Kapitel als Versprechen erfüllt erscheint.

### Welle 3 — Bot 6 nach struktureller Fixierung

**Bot 6 (Schreib-Aufpolierer)** wartet, bis Bot 3 und Bot 5 die Struktur fixiert haben (sonst muss das Abstract zweimal geschrieben werden). Bot 6 macht:
- T-003: Abstract + Kurzfassung (max. 4 Seiten gem. deinen Notizen).
- T-042: `sec:decision_processes` ausbauen.
- T-046: Parameter-Tabelle Kap. 2 — Quellen-Header erweitern (jetzt mit den von Bot 4 nachgereichten Hägglund/Waldén-Einträgen).
- T-023: Prototyp-Section-Einstieg neu schreiben.
- T-064: Berechtigungsmatrix-Vorgespräch in Kap. 7 straffen.
- T-069: mCODE-Analogie in Kap. 8 verzahnen.
- T-001 / T-002 / T-014 als Autor-Entscheidungen (Titel, Dedication, ob Hevner-Grafik überarbeitet wird) bündelt Bot 6 in einer kurzen Dialog-Runde mit dir.

### Welle 4 — Bot 1 zum Schluss

**Bot 1 (LaTeX-Hausmeister)** läuft als letzter. Er bekommt von Bot 3, Bot 5 und Bot 6 jeweils eine **Liste mit "zu entfernenden Inline-Markern"** als Übergabe-Artefakt: die Inline-TODOs T-013–T-024, die bis dahin entweder durch echte Inhalts-Edits ersetzt oder explizit als irrelevant freigegeben wurden, werden dann pauschal gesäubert. Plus alle mechanischen Items: hardcoded line breaks, Bildnamen, Bindestrich-Konsistenz, Citation-Stil-Vereinheitlichung, doppelte Labels, Terminologie-Pauschalkorrektur. Schluss-Verifikation: PDF compileable, kein "TODO"-Muster mehr im Output.

---

## Übergabe-Artefakte

Jeder Pfeil im Diagramm hat ein konkretes Artefakt, das den Übergang trägt. Diese Artefakte liegen alle in `workflow_design/handoffs/` (Bots schreiben dort, nicht ins Repo).

| Übergabe | Artefakt | Erzeuger | Empfänger |
|---|---|---|---|
| Coverage-Matrix sauber | `coverage_matrix_resolved.md` mit Liste aller 31 oder 32 Anforderungen, deren Status (V/A/E/O) und der Begründung | Bot 3 | Bot 5 |
| Anforderungs-Übersichtstabelle | direkt im Repo (`chapter5.tex` — neue Tabelle nach `sec:anf_uebersicht`) | Bot 3 | Bot 6 (für Abstract) |
| Dixon-Einbindung | Update-Diff über 4 Kapitel + erweiterte `.bib` | Bot 4 | Bot 5 + Bot 6 |
| BibTeX-Triage-Liste | `bib_triage.md` mit 22 Einträgen, je Entscheidung "behalten + Zitatort vorschlagen" oder "streichen" | Bot 4 | dich zur Bestätigung, dann Bot 4 selbst |
| Eval-Kapitel angelegt | neues `chapter_evaluation.tex` (oder Umnummerierung) + Label `chap:evaluation` | Bot 5 | Bot 2 (für T-030) und Bot 6 (für Abstract-Inhalt) |
| Inline-TODO-Freigabeliste | `inline_todo_release.md` mit allen markierten Stellen + "entfernen erlaubt" | Bot 3, Bot 5, Bot 6 | Bot 1 |
| Final-Diff | `final_compile_check.md` — Liste aller Edits + PDF-Build-Verifikation | Bot 1 | dich |

---

## Wer entscheidet was im Dialog mit dir?

Diese Punkte verlangen deine Inhalts-Entscheidung **bevor** der jeweilige Bot weiterarbeitet:

| Punkt | Bot | Wann |
|---|---|---|
| T-018: Kap. 6 ↔ Kap. 8 — schlanker konzeptionell oder Mapping-Tabelle einbauen? | Bot 3 | direkt zu Beginn |
| BibTeX-Triage: welche der 22 Einträge behalten? | Bot 4 | nach erster Triage-Liste |
| ACL-RSI / TSK-11 — neue Bib-Einträge OK? Quellen aus Recherche zur Bestätigung | Bot 4 | nach Recherche |
| openEHR-Frage entscheiden | Bot 5 | zu Beginn Welle 2 |
| Eval-Kapitel: als Kap. 9 (Diskussion verschiebt sich auf Kap. 10) oder zwischen Kap. 8 und Kap. 9 eingeschoben? | Bot 5 | zu Beginn Welle 2 |
| Hevner-Grafik überarbeiten oder so lassen? | Bot 6 | zu Beginn Welle 3 |
| Titel der Arbeit | Bot 6 | zu Beginn Welle 3 |
| Dedication-Inhalt oder weglassen | Bot 6 | zu Beginn Welle 3 |

Wir haben damit 8 Entscheidungspunkte auf 6 Bots verteilt, mit klarer Reihenfolge — keine Entscheidung wird "in der Mitte" verlangt.

---

## Parallelitäts-Gewinn

Sequenziell wären die 27–39 h Bot-Arbeit etwa zwei volle Arbeitstage. Mit der Wellen-Struktur:
- Welle 1 (Bot 2 + 3 + 4 parallel): max-Bot ist Bot 3 mit 4–6 h.
- Welle 2 (Bot 5 allein): 8–12 h. Größter Schreib-Block.
- Welle 3 (Bot 6 allein): 6–8 h.
- Welle 4 (Bot 1 allein): 4–6 h.

Wenn jede Welle in einer Sitzung läuft, sind das ~22–32 h wallclock — gegenüber 27–39 h sequenziell. Der eigentliche Gewinn ist nicht die Zeit, sondern die **klare Konsolidierungsphase nach jeder Welle**, in der du den Stand bewerten kannst.

---

## Risiken & Gegenmaßnahmen

| Risiko | Gegenmaßnahme |
|---|---|
| Bot 5 muss Eval-Kapitel schreiben, aber die Demonstration in Kap. 4/Kap. 6 ist noch unfertig | T-055 (DSRM-Stufe 2) löst Bot 5 selbst zu Beginn — sonst stoppt er und meldet zurück |
| Bot 6 schreibt Abstract zu früh und muss nochmal | Reihenfolge erzwingt Abstract NACH Bot 5; explizit in der `inline_todo_release`-Liste |
| Bot 1 wischt Inline-TODOs weg, die noch hätten bleiben sollen | Übergabe-Liste mit jeder einzelnen Stelle freigegeben durch den verantwortlichen Bot |
| openEHR-Entscheidung blockiert Bot 5 | Bot 5 stellt die Frage direkt zu Beginn; Default-Fallback "raus" wenn du nicht antwortest |
| BibTeX-Triage löscht Quelle, die später wieder gebraucht wird | Bot 4 schreibt entfernte Einträge in `.bib.archive` statt zu löschen |
| Cross-Refs in Bot 2 brechen, weil neue Kapitelnummer durch Eval-Kapitel | Bot 2 wartet mit T-030; alle anderen Refs sind labels-basiert und stabil |

---

## Offene Punkte für Phase 4

Phase 4 nimmt diese Workflow-Skizze und detailliert pro Bot die Spec:
1. exakte Werkzeug-Liste (welche MCP-Connectors, welche Skills)
2. konkrete Inputs (welche Files / Sektionen liest er)
3. konkrete Outputs (welche Files / Sektionen schreibt er, in welchem Format)
4. Stop-Konditionen
5. Was er NICHT tut

Output: `workflow_design/bot_specs/<bot_name>.md` pro Bot.
