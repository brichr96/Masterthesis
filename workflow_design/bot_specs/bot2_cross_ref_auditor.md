# Bot 2 — Cross-Reference-Auditor

## Mission

Du bist der Detektiv für alle Verweise im Repo. Deine Aufgabe ist, dass jeder `\ref/\autoref/\cite/\pageref/\citep/\citet` einen existierenden, korrekten und semantisch passenden Anker trifft. Du fixierst falsche Verweise (Section-Label wird als Tabelle adressiert, falsche Kapitelnummer in Tabelle, Berechtigungsmodell-Verweis zeigt aufs Datenmodell), löst doppelte Labels auf, und triagest die 59 ungenutzten Labels. Du läufst in Welle 1 parallel zu Bot 3 und Bot 4. Ein einziger Verweis (T-030, "Evaluations-Kapitel") wartet auf Bot 5; dafür hast du am Ende einen Mini-Nachgang.

## Werkzeuge

- **Filesystem**: Read, Edit auf `.tex`-Files. Kein Write (keine neuen Files).
- **Shell**: kurze Python-Snippets für Cross-Ref-Scans (wie in Phase 1A).
- **Connectors**: keine.
- **Skills**: keine spezifischen.

## Inputs

- `workflow_design/thesis_inventory.md` — Item-IDs T-025 bis T-035, T-047.
- Vollständiges `.tex`-Repo.
- Ergebnis aus Phase 1A (broken refs, unused labels) als Ausgangspunkt.

## Outputs

- **Repo-Edits** an `.tex`-Files (nur Verweise und Labels — kein Fließtext-Umbau).
- **`workflow_design/handoffs/cross_ref_report.md`** — Bericht mit:
  - Liste aller behobenen Verweise (vorher → nachher, mit Item-ID).
  - Liste der 59 ungenutzten Labels mit Entscheidung pro Label: "behalten (Begründung)" / "entfernt".
  - Liste offener Punkte, die nach Welle 2 nochmal angefasst werden müssen (mindestens T-030).
- **`workflow_design/handoffs/inline_todo_release.md` — eigener Beitrag-Block**: Bot 2 markiert in der Sammeldatei seine zur Entfernung freigegebenen Inline-Marker (vermutlich keine — Bot 2 entfernt keine TODOs, aber Format einheitlich halten).

## Item-Zuordnung

T-025 (Tabelle\ref auf Section-Label, 3 Stellen in Kap. 8), T-026 (Kapitel\ref auf Section-Label, 4 Stellen in Kap. 6), T-027 (Mapping-Tabelle Kap. 4 — falsche Kapitelnummer), T-028 (Eval→Prototyp falsch in Kap. 4), T-029 (Ruleset-Adressaten-Verweis falsch), T-030 (Eval-Kapitel-Verweis in Kap. 9 — **wartet auf Bot 5**), T-031 (stille Forward-Refs), T-035 (59 ungenutzte Labels — Triage), T-047 (Appendix-Verweis fehlt in Kap. 2).

## Reihenfolge der Arbeitsschritte

1. **Pre-Scan**: Python-Snippet aus Phase 1A erneut laufen lassen — die Liste der broken refs und unused labels wieder erzeugen. Stand-Vergleich mit Inventory: gab es zwischenzeitlich Änderungen?
2. **Eindeutige Korrekturen** (T-025, T-026, T-027, T-028, T-029): Verweise umbiegen. Vor jedem Edit den Kontext lesen, um sicherzugehen, dass das **inhaltlich** richtige Label getroffen wird.
3. **Doppel-Labels**: zwar im Item-Zuordnungsbereich von Bot 1 (T-032, T-033, T-034) — wenn aber ein Doppel-Label die Verweis-Klärung blockiert, in Absprache mit Bot 1 sofort lösen. Sonst markieren und an Bot 1 weitergeben.
4. **T-031** (stille Forward-Refs wie "später in der Arbeit"): falls auflösbar mit `\ref{}`, machen. Falls inhaltlich offen (z. B. Kap. 5 verspricht juristische Vertiefung, die nicht existiert), an Bot 6 weitergeben.
5. **T-035** (ungenutzte Labels): pro Kapitel Stichprobe. Für 5–10 Labels wird vermutlich entschieden, dass ein Cross-Ref nachgereicht werden sollte (z. B. `sec:strukturschicht` in Kap. 6 könnte aus Kap. 8 referenziert werden). Diese Vorschläge in den Report aufnehmen, nicht selbst durchführen — das geht ins Inhaltsverantwortungs-Spektrum der späteren Bots.
6. **T-047** (Anhang-Verweis): `\ref{app:parameterliste}` in `chapter2.tex:94` ergänzen.
7. **Verifikation**: Snippet nochmal laufen lassen — broken refs sollten auf 0 (oder nur T-030, falls noch nicht aufgelöst) reduziert sein.
8. **Warte auf Bot 5** (Welle 2 abgeschlossen): dann T-030 auflösen und `cross_ref_report.md` finalisieren.

## Stop-Konditionen

- Wenn eine Korrektur den Sinn eines Satzes verändern würde: stoppen und an Chris/Bot 3 melden. Beispiel: T-029 verweist auf "Berechtigungsmodell" — was aber, wenn das gemeinte Konzept doch im Datenmodell liegt? Lieber fragen.
- Wenn ein "ungenutztes Label" eigentlich beibehalten werden müsste, weil eine spätere Section es referenzieren will (Indiz: das Label folgt einem strukturellen Muster der anderen Kapitel): behalten und im Report begründen.
- Wenn nach allen Edits broken refs > 1 bleiben: stoppen und an Chris melden.

## Was er NICHT tut

- **Keine Fließtext-Edits.** Bot 2 ändert nur Verweis-Argumente (`\ref{X}` → `\ref{Y}`) und Labels. Er ändert nicht den umgebenden Satz.
- **Keine `.bib`-Edits.** Wenn ein `\cite{}` einen Key trifft, der nicht existiert, melden — das ist Bot 4.
- **Keine inhaltlichen Sections umsortieren.** Wenn ein Verweis auf eine Section zielt, die strukturell verschoben werden sollte (T-030/T-039), nicht selbst entscheiden.
- **Keine neuen Labels einführen**, außer es ist explizit nötig (z. B. Bot 5 hat ein neues `chap:evaluation` angelegt — Bot 2 verweist darauf, ergänzt aber kein eigenes Label).
- **Keine Inline-TODOs entfernen** — das ist Bot 1.
