# Handoffs zwischen Bots

Dieser Ordner ist die einzige Schnittstelle, über die die Bots Information aneinander weiterreichen. Kein Bot redet direkt mit einem anderen — Übergaben laufen über Dateien hier.

## Konvention

- Bots **schreiben** in diesen Ordner (in der Welle, in der sie laufen).
- Bots **lesen** aus diesem Ordner, was vorgelagerte Bots geschrieben haben.
- Chris kann jederzeit reinschauen und sieht damit den Stand des Workflows.
- Dateien sind alle in Markdown, mit klaren Headern.

## Erwartete Dateien (chronologisch)

| Welle | Datei | Erzeuger | Zweck |
|---|---|---|---|
| 1 | `cross_ref_report.md` | Bot 2 | Welche Verweise gefixt, welche Labels gestrichen, was offen (T-030 wartet) |
| 1 | `coverage_matrix_resolved.md` | Bot 3 | Autoritative Anforderungsliste mit Status, Quelle der Wahrheit für Bot 5 |
| 1 | `bib_triage.md` | Bot 4 | 22 ungenutzte BibTeX-Einträge — Chris-Bestätigung nötig, dann Einbau |
| 1 | `bib_report.md` | Bot 4 | Dixon-Einbindungs-Diff, neue Einträge ACL-RSI / TSK-11, archivierte Einträge |
| 2 | `eval_chapter_spec.md` | Bot 5 | Entschiedene Kapitelposition, Coverage-Verteilung Eval-Kap. ↔ Kap. 8, openEHR-Entscheidung |
| 1–3 | `inline_todo_release.md` | Bot 3 + Bot 5 + Bot 6 | Sammeldatei — alle freigegebenen Inline-TODO-Stellen für Bot 1 |
| 4 | `final_compile_check.md` | Bot 1 | Edits-Liste, Compile-Ergebnis, überlebende Warnings |

## Wichtig

`inline_todo_release.md` ist die einzige Datei, in die mehrere Bots schreiben (additiv). Format: pro Eintrag eine Zeile mit Item-ID + Ort + "release: yes/no" + Begründung. Bot 1 entfernt nur Stellen mit `release: yes`.

Solange diese Datei unvollständig ist (irgendein vorgelagerter Bot fehlt), darf Bot 1 nicht starten.
