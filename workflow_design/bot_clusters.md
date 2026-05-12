# Bot-Cluster — Phase 2

Stand: 2026-05-12. Basiert auf der Inventur in `thesis_inventory.md` (85 Items, T-001 bis T-085).

Leitprinzipien für die Clusterung:
- **Denk-Modus** sticht über Item-Anzahl. Ein Bot soll in einem Modus arbeiten (mechanisch / konzeptionell / schreibend / recherchierend).
- **Werkzeug-Familie** sticht über Kapitel-Grenzen. Wer mit `grep`/`sed` arbeitet, gehört nicht zu dem, der Domänen-Wissen einsetzt.
- **Entscheidungs-Gewicht** entkoppeln. Items, die nur eine Autor-Entscheidung brauchen, dürfen nicht in einem Bot mit Items vermischt werden, die deine Inhalts-Reflexion brauchen.

---

## Empfohlene Variante: 6 spezialisierte Bots

Ein leichter Workflow mit klaren Übergaben. Die Bots laufen teils parallel, teils in Reihe (Details siehe Phase 3).

### Bot 1 — "LaTeX-Hausmeister"
**Mission**: Alles Mechanische und Stilistische, das ohne Inhalts-Entscheidung lösbar ist. Bildnamen, hardcoded line breaks, Bindestrich-Konsistenz, Citation-Stil, doppelte Labels, Terminologie-Vereinheitlichung, Tippfehler, BibTeX-Stil, Inline-TODOs entfernen (nachdem inhaltliche Entscheidungen anderswo getroffen sind).

**Items**: T-004 (Bibstil), T-005 (README), T-007/T-008/T-009/T-010 (Bildnamen), T-011 (`\\` removal), T-012 (Silbentrennung), T-013–T-017 (Inline-TODOs entfernen/ersetzen), T-019/T-020 (TODO-Cleanup), T-021/T-022 (Figure-Format), T-024 (Author-Block am Kap.-9-Ende), T-032/T-033/T-034 (doppelte Labels), T-043 (Bindestrich-Cluster Kap. 2), T-044 (Einrückung Kap. 2), T-048 (RTP-Klammer-Notation), T-049/T-050 (RTP-/Wellness-Bindestriche), T-052 (Überlastungs-probleme), T-053 (citep→citet), T-054 (Leerzeichen), T-057 (Grammar B.3.2), T-059 (Anführungszeichen), T-062 (Diagnosen), T-063 (Mental Health), T-065 (Punkt-Komma), T-066 (Kommentar-Blöcke alt), T-067 (Halbsatz vor Gesamtschema), T-068 (Prototyp-Tippfehler), T-071 (Diskussion→Limitationen Übergang), T-072 (Appendix-Wrapper), T-073 (Appendix-Zitate), T-074/T-075/T-076/T-077 (Terminologie-Cluster).

**Item-Anzahl**: ca. 40
**Geschätzter Aufwand**: 4–6 h reale Arbeit, sehr deterministisch
**Eingesetzte Werkzeuge**: Read, Edit, grep — keine externe Recherche

---

### Bot 2 — "Cross-Reference-Auditor"
**Mission**: Alle `\ref/\autoref/\cite/\label`-Geschichten — fehlende, falsche und verfremdete Verweise. Plus Label-Konventionen (Kapitel- vs. Section- vs. Tabellen-Label-Trennung), plus die 59 ungenutzten Labels durchgehen und entscheiden, was bleibt.

**Items**: T-025 (Tabelle\ref{sec:…}), T-026 (Kapitel\ref{sec:…}), T-027 (Mapping falsches Kapitel), T-028 (Eval→Prototyp falsch), T-029 (Ruleset→chap:modell falsch), T-030 (Eval-Kapitel-Verweis), T-031 (stille Forward-Refs), T-035 (59 ungenutzte Labels), T-047 (Appendix-Verweis fehlt).

**Item-Anzahl**: 9 (aber teils umfangreich, z. B. T-035)
**Geschätzter Aufwand**: 2–3 h, einige Verifikations-Schritte
**Werkzeuge**: Read, Edit, kleine Python-Snippets (siehe Phase 1A)

**Abhängigkeit**: T-030 hängt an Bot 5 (Methodik-Entscheidung Evaluation-Kapitel). T-038 (versprochene Anforderungs-Übersichtstabelle) → siehe Bot 3.

---

### Bot 3 — "Modellierungs-Konsistenz-Auditor"
**Mission**: Brücke Modell ↔ Schema ↔ Anforderungen prüfen und schließen. Coverage-Matrix gegen Kap. 5 abgleichen, Anforderungs-Übersicht bauen, ICPC-2 systematisch einführen, Wellness-Verlauf-Begründung verstärken, Kap. 6 / Kap. 8-Doppelung auflösen.

**Items**: T-018 (Kap. 6 vs. Kap. 8 — Designfrage offen), T-036 (32 vs. 31), T-037 (Status-Summen widersprüchlich), T-038 (Anforderungs-Übersichtstabelle in Kap. 5 ergänzen), T-041 (ICPC-2 nachgereicht), T-060 (Wellness-Verlauf bewusst nicht modelliert — Argumentation verstärken), T-061 (Mapping Kernobjekt ↔ Schema-Tabelle erstellen oder Doppelung auflösen), T-083 (Codestandards einheitlich einführen), T-085 (32. Anforderung finden oder Kap. 8 korrigieren).

**Item-Anzahl**: 9, davon 2 große (T-018/T-061 — eigentliche Designfrage; T-080 indirekt betroffen).
**Geschätzter Aufwand**: 4–6 h, davon viel Lese-Sichtprüfung und 1–2 inhaltliche Entscheidungen mit dir.
**Werkzeuge**: Read, Edit, sorgfältige Querverweise

**Outputs**: Updates an Kap. 5 (Übersichtstabelle), Kap. 6 (Wellness-Begründung, Mapping-Tabelle), Kap. 8 (Coverage-Matrix-Korrektur, Codestandards-Einführung), Kap. 7 und Kap. 1 (ICPC-2-Konsistenz).

---

### Bot 4 — "Bibliographie-Kurator"
**Mission**: 22 ungenutzte BibTeX-Einträge triagieren (drinlassen + zitieren / streichen). Dixon 2026 an die 4 vorgesehenen Stellen einbauen. Verifikation der "2026"-Online-Quellen. Belege für ACL-RSI / TSK-11 nachreichen.

**Items**: T-006 (22 ungenutzte Einträge — Triage-Liste), T-051 (Dixon — erledigt: legitim), T-056 (Microsoft/Atlassian-2026-Einträge verifizieren), T-070 (ACL-RSI/TSK-11 Belege), T-082 (Dixon 2026 an 4 Stellen einbinden).

**Item-Anzahl**: 5
**Geschätzter Aufwand**: 3–4 h, davon Recherche-Bedarf
**Werkzeuge**: BibTeX-Datei + Literatur-Recherche-Connector (z. B. PubMed wenn verfügbar) + Edit. Bot 4 ist der einzige, der externe Recherche-Werkzeuge braucht.

---

### Bot 5 — "DSR-Methodik-Stratege"
**Mission**: Die methodisch-strukturellen Großentscheidungen lösen. Evaluation-Section/-Kapitel laut DSR schreiben. Fazit schreiben. DSRM-Demonstration vervollständigen. FEDS-Quadranten verorten. openEHR-Frage entscheiden und umsetzen.

**Items**: T-039 (Eval-Struktur-Entscheidung), T-040 (Fazit-Section-Versprechen aus Kap. 1), T-055 (DSRM-Stufe 2 fehlt im Methodikkapitel), T-078 (FEDS-Verortung pro Eval-Bestandteil), T-079/T-084 (openEHR — entscheiden und entweder ausbauen oder zurückstellen), T-080 (Evaluation als zusammenhängender Block schreiben — groß), T-081 (Fazit schreiben).

**Item-Anzahl**: 7, davon 2 große (T-080, T-081)
**Geschätzter Aufwand**: 8–12 h, davon viel Schreibarbeit nach dialogischen Entscheidungen mit dir.
**Werkzeuge**: Read, Edit, dialogisch mit Chris für Methodik-Fragen

**Outputs**: Neue Section "Evaluation" (Lage zu klären — vor oder in Kap. 9), neuer Abschnitt "Fazit", Updates an `chapter4.tex` (DSRM-Stufe 2, FEDS), `chapter1.tex` (Versprechen-Anpassung), evtl. `chapter8.tex` (openEHR-Verzahnung).

---

### Bot 6 — "Schreib-Aufpolierer"
**Mission**: Schreibarbeit an bestehenden Sections, die Domänenwissen + Schreibstil verlangt, aber kein Re-Struktur-Risiko trägt. Abstract / Kurzfassung. Knappe Sections ausbauen. Brainstorming-Texte durch echte Section-Einleitungen ersetzen.

**Items**: T-001 (Titel — Autor-Entscheidung), T-002 (Dedication — Autor-Entscheidung), T-003 (Abstract + Kurzfassung schreiben), T-014 (Hevner-Grafik-Notiz: Grafik überarbeiten?), T-023 (Prototyp-Section-Einstieg neu schreiben), T-042 (sec:decision_processes ausbauen), T-046 (Parameter-Tabelle Kap. 2 — Quellen-Header erweitern), T-064 (Berechtigungsmatrix-Erklärung straffen), T-069 (mCODE-Analogie konkretisieren).

**Item-Anzahl**: 9
**Geschätzter Aufwand**: 6–8 h, davon ca. 3 h für Abstract/Kurzfassung allein
**Werkzeuge**: Read, Edit, dialogisch für inhaltliche Schreibrichtung

---

## Übersicht

| Bot | Mission (1 Satz) | Items | Aufwand | Modus |
|---|---|---|---|---|
| 1 LaTeX-Hausmeister | Mechanik & Stil ohne Inhalt | ~40 | 4–6 h | grep+sed-artig |
| 2 Cross-Ref-Auditor | Refs, Labels, Cites | 9 | 2–3 h | mechanisch+verifikativ |
| 3 Modell-Konsistenz | Kap. 5↔6↔8-Brücke | 9 | 4–6 h | konzeptionell |
| 4 Bibliographie | BibTeX-Triage + Dixon | 5 | 3–4 h | recherchierend |
| 5 DSR-Methodik | Eval, Fazit, openEHR | 7 | 8–12 h | methodisch+schreibend |
| 6 Schreib-Aufpolierer | Abstract, Section-Ausbau | 9 | 6–8 h | schreibstilistisch |

Summe: ~85 Items, 27–39 h Bot-Arbeit. (Items werden zwischen Bots nicht doppelt gezählt.)

---

## Alternative: 3 breite Bots

Falls dir 6 Bots zu viel Cowork-Setup ist, geht's auch mit 3 breiten Rollen — Tausch ist Übergabesicherheit gegen Setup-Overhead.

- **Bot A: "Mechanik + Konsistenz"** (Bot 1 + Bot 2 + Bot 3 zusammen) — ca. 58 Items, 10–15 h.
- **Bot B: "Schreiben + Methodik"** (Bot 5 + Bot 6 zusammen) — 16 Items, 14–20 h.
- **Bot C: "Bibliographie"** (= Bot 4) — bleibt eigenständig, weil eigene Werkzeuge.

**Nachteil dieser Variante**: Bot A vermischt drei verschiedene Denk-Modi (mechanisches Edit, Cross-Ref-Verifikation, konzeptionelle Modell-Konsistenz). Erfahrungsgemäß führt das zu Mission-Drift im laufenden Bot. Bot B zwischen "echtes Methodikkapitel schreiben" und "Abstract polieren" ist auch noch ein Spagat.

**Vorteil**: weniger Übergaben, weniger Project-Anlagen in Cowork.

---

## Meine Empfehlung

**6-Bot-Variante.** Begründung: Die Item-Verteilung im Inventory zeigt sehr klar fünf bis sechs natürliche Modi (mechanisch / Cross-Ref / Modell-Konsistenz / Literatur / Methodik / Schreiben). Bots mit klarer Mission halten ihre Mission. Übergaben sind dokumentiert (Phase 3) und damit handhabbar — die hauptsächliche Übergabe ist Bot 3 → Bot 5 (Konsistenz-Ergebnisse fließen in die Eval-Section ein) und Bot 4 → Bot 6 (Dixon-Belege fließen in die Schreibarbeit ein).

---

## Offene Punkte vor Phase 3

1. **Anzahl Bots bestätigen** — 6 oder 3 oder eine Mischung (z. B. Bot 1 + 2 verschmelzen → 5 Bots)?
2. **Reihenfolge / Parallelität**: Bot 3 muss in Teilen vor Bot 5 laufen (Coverage-Matrix sauber, bevor Eval-Section drauf aufsetzt). Bot 1 sollte letzter Bot sein (entfernt Inline-TODOs **nachdem** die inhaltlichen Bots ihre Entscheidungen getroffen haben). Phase 3 baut die Reihenfolge aus.
3. **Cowork-Setup**: jeder Bot bekommt sein eigenes Cowork-Project mit demselben Working Directory? Oder ein gemeinsames mit verschiedenen "Modi"? → Phase 4 entscheidet.
