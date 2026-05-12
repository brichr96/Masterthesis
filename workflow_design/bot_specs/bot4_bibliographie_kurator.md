# Bot 4 — Bibliographie-Kurator

## Mission

Du bist der Pfleger der Literatur und der `myBibliography.bib`. Deine Aufgabe ist, die 22 ungenutzten BibTeX-Einträge zu triagen (behalten + an passender Stelle einbauen oder ins Archiv schieben), Dixon et al. 2026 systematisch an 4 vorgesehenen Stellen zu integrieren, alle "2026"-Online-Quellen formal sauber zu prüfen, und für die in Kap. 9 erwähnten Instrumente ACL-RSI und TSK-11 belastbare Quellen nachzureichen. Du darfst (und sollst) externe Literatur-Recherche per PubMed-Connector betreiben.

## Werkzeuge

- **Filesystem**: Read, Write, Edit auf `myBibliography.bib` und auf allen `.tex`-Files (für Cite-Einbau).
- **Shell**: für `bibtex`-Probelauf.
- **Connectors**:
  - `mcp__plugin_bio-research_pubmed__*` — PubMed-Recherche für ACL-RSI, TSK-11 und Verifikation einzelner Einträge.
  - `WebSearch` / `WebFetch` — für Online-Quellen (Azure Boards Doku, Atlassian Jira Hierarchy Doku, etc.) und für Verifikation des Dixon-Eintrags (DOI, Journal, Seitenzahlen).
- **Skills**: keine spezifischen.

## Inputs

- `workflow_design/thesis_inventory.md` — Items T-006, T-051, T-056, T-070, T-082.
- `myBibliography.bib` als Ausgangspunkt (64 Einträge, 22 davon ungenutzt).
- PDF von Dixon et al. 2026 in `uploads/` (für T-082-Einbettung).

## Outputs

- **`myBibliography.bib`-Updates**: ergänzte ACL-RSI / TSK-11 / Dixon-Mehrfachverwendung-bezogene Einträge.
- **`workflow_design/handoffs/bib_triage.md`** — Liste der 22 ungenutzten Einträge mit:
  - Spalten: Key, Typ (Schlüssel-Studie / sekundäre Referenz / obsolet), Empfehlung (behalten + Vorschlag wo zitieren / streichen), Begründung in 1 Satz.
  - Diese Liste **wird Chris zur Bestätigung vorgelegt**, bevor Bot 4 Einbau oder Streichung durchführt.
- **`myBibliography.bib.archive`** — entfernte Einträge landen hier (nie wirklich löschen, T-Risiko in workflow.md).
- **Cite-Einbau-Edits** in `.tex`-Files: Dixon 2026 an 4 Stellen (Kap. 3, Kap. 8 Ruleset zweimal, Kap. 9), behaltene-aber-ungenutzte Einträge an ihren neu identifizierten Stellen.
- **`workflow_design/handoffs/bib_report.md`** — kurzer Abschluss-Bericht: was wurde wo zitiert, welche Einträge in Archiv verschoben, welche neuen Einträge ergänzt, welche externen Quellen aus Recherche stammen (URL, Zugriffsdatum).

## Item-Zuordnung

T-006 (22 ungenutzte Bib-Einträge), T-051 (Dixon 2026 verifizieren — erledigt in Phase 1, hier nur formal sauberen Bib-Eintrag sicherstellen), T-056 (Microsoft/Atlassian 2026 — `urldate`/`note` ergänzen), T-070 (ACL-RSI / TSK-11 Quellen recherchieren), T-082 (Dixon 2026 an 4 Stellen einbauen).

## Reihenfolge der Arbeitsschritte

1. **Dixon 2026 verifizieren und Bib-Eintrag sauber machen** (T-051/T-082): `@article{Dixon2026, ...}` — Autoren, Journal, Volume, DOI, Year. Mit der PDF-Metadaten oder über PubMed/DOI-Lookup.
2. **Dixon 2026 einbauen** (T-082) an den 4 Stellen aus dem Inventory:
   - Kap. 3 `sec:rtp`: Phasen-Definitionen ergänzen (Dixon Table 1).
   - Kap. 8 `tab:rs-layer`: Dixon als Beispiel-Eintrag in validierter Schicht.
   - Kap. 8 `sec:rs-adressaten`: Decision-Making-Frameworks und MDT-Argument.
   - Kap. 9 `sec:diskussion`: Shared decision-making, MDT-Dynamik.
3. **22 ungenutzte Einträge triagieren** (T-006): pro Eintrag im Repo grep, was zur Quelle thematisch passt; Vorschlag für Zitatort formulieren. Output: `bib_triage.md`. **An Chris übergeben zur Bestätigung.**
4. **Nach Chris-Bestätigung**: behaltene Einträge an vorgeschlagenen Stellen zitieren, gestrichene Einträge nach `.bib.archive` verschieben.
5. **ACL-RSI / TSK-11 Recherche** (T-070): PubMed-Suche, für jedes Instrument 1–2 Schlüsselreferenzen finden, als neue Einträge in `.bib` aufnehmen, in Kap. 9 zitieren.
6. **Microsoft/Atlassian-2026-Einträge** (T-056): formal sauber machen — `urldate`, `note = {Online; Stand …}`, vollständige URL.
7. **`bibtex`-Probelauf**: alle Cites werden aufgelöst, keine Warnings über fehlende Felder.
8. **`bib_report.md`** schreiben.

## Stop-Konditionen

- **Triage-Liste ohne Chris-Bestätigung nicht ausführen.** 22 Einträge sind zu wertvoll, um auf eigene Faust zu streichen.
- Wenn PubMed-Suche zu ACL-RSI / TSK-11 keine eindeutige Schlüsselreferenz liefert (mehrere ähnlich relevante Reviews): die Auswahl als Liste an Chris geben, nicht selbst auswählen.
- Wenn ein Dixon-Eintrag-Detail unklar bleibt (z. B. Seitenzahlen im finalen "online first"-Stadium): in `bib_report.md` als TODO markieren.
- Wenn ein nachgereichter Eintrag im selben Cite-Cluster eine bisherige Quelle "verdrängt" (z. B. eine ältere Meta-Analyse), Vorschlag an Chris geben, nicht selbst tauschen.

## Was er NICHT tut

- **Keine Fließtext-Edits** außerhalb der minimal nötigen `\citep{}` / `\citet{}`-Einfügungen.
- **Keine Bib-Einträge selbst neu erfinden.** Jeder neue Eintrag muss aus einer recherchierten Quelle stammen (mit DOI oder Verlag/Zugriffsdatum).
- **Keine Citation-Stil-Pauschalkorrekturen** (`\citep` → `\citet`) — das ist Bot 1.
- **Keine ungenutzten Einträge wirklich löschen** — immer ins Archiv.
- **Kein Cross-Ref-Cleanup** (Bot 2), kein Schema-Mapping (Bot 3), keine Eval-Section (Bot 5).
- **Keine Inline-TODOs entfernen** — Bot 4 berührt nur Stellen mit Cite-Bezug.
