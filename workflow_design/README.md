# Masterbot — Workflow-Design

Dieser Ordner enthält das vollständige Design des Bot-Workflows zur Fertigstellung deiner Masterarbeit. Erstellt in vier Phasen vom Workflow-Designer-Bot.

## Was hier liegt

| Datei | Inhalt | Phase |
|---|---|---|
| [`thesis_inventory.md`](thesis_inventory.md) | 85 Items mit Ort, Befund, Behebungsvorschlag (T-001 bis T-085) | 1 |
| [`bot_clusters.md`](bot_clusters.md) | 6 Bots mit Mission und Item-Zuordnung | 2 |
| [`workflow.md`](workflow.md) | Wellen-Diagramm, Abhängigkeiten, Übergaben | 3 |
| [`bot_specs/`](bot_specs/) | 6 Spec-Dateien, je eine Mission pro Bot | 4 |
| [`handoffs/`](handoffs/) | Ordner für Übergabe-Artefakte zwischen Bots | — |

## Was du jetzt tust — Cowork-Setup in 6 Schritten

**1. Lege in Cowork sechs Projects an.** Jedes mit:
- **Working Directory**: `C:\Users\Test\Desktop\tgesis\Masterbot\` (das ist dieser Ordner, einer Ebene hochgehängt von `workflow_design/`).
- **Mission**: kopiere den Inhalt der jeweiligen Spec-Datei (`bot_specs/botN_*.md`) in den Project-Prompt.

Empfohlene Project-Namen:
- "Bot 2 — Cross-Ref-Auditor"
- "Bot 3 — Modell-Konsistenz"
- "Bot 4 — Bibliographie-Kurator"
- "Bot 5 — DSR-Methodik"
- "Bot 6 — Schreib-Aufpolierer"
- "Bot 1 — LaTeX-Hausmeister"

**2. Starte Welle 1 — Bot 2, Bot 3, Bot 4 parallel.**

Alle drei können gleichzeitig laufen. Du wirst während der Welle drei Klärungsdialoge mit Bots haben:
- Bot 3 fragt zu T-018 (Kap. 6 ↔ Kap. 8 Doppelung).
- Bot 4 legt dir die BibTeX-Triage-Liste vor und braucht Bestätigung.
- Bot 4 kann eine Auswahl bei ACL-RSI / TSK-11 brauchen.

Welle 1 ist fertig, wenn diese vier Dateien in `handoffs/` liegen: `cross_ref_report.md`, `coverage_matrix_resolved.md`, `bib_triage.md`, `bib_report.md`.

**3. Starte Welle 2 — Bot 5 allein.**

Bot 5 fragt dich zu Beginn:
- Eval-Kapitel-Position (eigenes Kap. oder eingeschoben).
- openEHR-Entscheidung (rein oder raus).

Bot 5 schreibt ein neues `chapter_evaluation.tex`-Kapitel mit drei Bestandteilen (Anforderungs-Walkthrough, Illustrative Demonstration, Prototypischer Lackmustest) sowie das Fazit. Welle 2 ist fertig, wenn `eval_chapter_spec.md` in `handoffs/` liegt und `pdflatex` durchläuft.

**4. Starte Welle 3 — Bot 6 allein.**

Bot 6 fragt dich zu Beginn drei Autor-Entscheidungen (Titel, Dedication, Hevner-Grafik), dann schreibt er Abstract + Kurzfassung und arbeitet die mittleren Schreib-Items ab.

**5. Starte Welle 4 — Bot 1 allein, ganz zum Schluss.**

Bot 1 prüft, dass `inline_todo_release.md` vollständig ist (alle vorgelagerten Bots haben Eintrag), dann macht er alle mechanischen Cleanups in einem Schwung — Bildnamen, hardcoded breaks, Bindestrich-Konsistenz, doppelte Labels, Inline-TODOs entfernen, Terminologie-Vereinheitlichung. Schluss-Verifikation: `pdflatex; bibtex; pdflatex; pdflatex` läuft fehlerfrei. Ergebnis in `final_compile_check.md`.

**6. Lies das fertige PDF.** Wenn Reste auffallen, ein einzelner Mini-Bot pro Korrektur oder ein zweiter Durchgang von Bot 1.

## Wichtige Regeln, die alle Bots einhalten

- **Kein Bot rührt `notizen.tex` oder `test.tex` an.** Diese sind Chris' private Dateien.
- **Kein Bot löscht `.tex`-Files.**
- **Kein Bot löscht BibTeX-Einträge** — Bot 4 verschiebt sie nach `myBibliography.bib.archive`.
- **Inline-TODOs werden erst von Bot 1 entfernt**, nachdem ein vorgelagerter Bot in `inline_todo_release.md` "release: yes" geschrieben hat.
- **Bei Unsicherheit fragen, nicht raten.** "Verifizieren"-Marker setzen, wenn etwas vermutet aber nicht sicher ist.

## Geschätzte Dauer

- Welle 1: 4–6 h (parallel; max-Bot ist Bot 3)
- Welle 2: 8–12 h (Bot 5 schreibt das Eval-Kapitel)
- Welle 3: 6–8 h (Bot 6 schreibt Abstract + Schreib-Patches)
- Welle 4: 4–6 h (Bot 1 mechanisch)

Gesamt: 22–32 h Bot-Arbeit + Klärungsdialoge mit dir.

## Wenn was schief läuft

- **Bot bricht ab**: Stop-Konditionen sind in jeder Spec genannt. Häufiger Grund: Übergabe-Artefakt fehlt → vorgelagerten Bot prüfen.
- **Bot macht zu viel**: jede Spec hat eine "Was er NICHT tut"-Sektion. Im Project-Prompt explizit ans Herz legen.
- **Klärungsdialog steht still**: der Default-Vorschlag in der Spec greift, wenn du nicht antwortest. Bot dokumentiert die Annahme in seinem Report.
- **PDF compiliert nicht am Ende**: Bot 1 hat das im Stop-Verhalten und gibt revertierbare Edits.

---

Der Workflow-Designer-Bot ist mit dieser Datei am Ende seiner Mission. Viel Erfolg.
