# Coverage-Matrix — konsolidiert (Bot 3 Output für Bot 5)

Stand nach Welle 1 (Bot 3). Diese Datei ist die autoritative Quelle für Anforderungs-Status. Bot 5 nutzt sie als Basis für das neue Evaluations-Kapitel.

## Anzahl

**31 Anforderungen** total (8 A + 19 B + 4 C). Kap. 5 und Kap. 8 sind ID-identisch. Die "32" in Kap. 8 war eine Auszählungs-Inkonsistenz, sie wurde auf 31 korrigiert. Die "32. Anforderung" wurde nicht gesucht — Chris hat das pragmatisch akzeptiert.

## Status-Verteilung (korrigiert)

| Status | Anzahl | Anforderungen |
|---|---|---|
| V — vollständig im Artefakt realisiert | 18 | A.1, A.2, A.4, A.6; B.1.1, B.1.2, B.1.3, B.2.1, B.2.2, B.2.3, B.2.4, B.3.1, B.3.3, B.4.1, B.6.1, B.6.2, B.6.3, B.7.2 |
| A — architektonisch verankert | 8 | A.3, A.5, A.8; B.4.2, B.7.1; C.1.1, C.2.1, C.3.2 |
| E — als Schema-Erweiterung im Konstruktionsprozess abgeleitet | 3 | B.3.2, B.5.1, B.5.2 |
| O — offen oder bewusst außerhalb | 2 | A.7 (administrative Prozesse), C.3.1 (strukturelle Einwilligungs-Abbildung) |

Summe: 18+8+3+2 = 31 ✓

Die Aussage in Kap. 8 nach der Coverage-Matrix wurde entsprechend umformuliert.

## Reflexion für das Eval-Kapitel (Empfehlung für Bot 5)

Drei Punkte, die im neuen Eval-Kapitel ausdrücklich besprochen werden sollten:

1. **Die drei E-markierten Anforderungen (B.3.2, B.5.1, B.5.2)** zeigen, dass die Konstruktion nicht alle Anforderungen vorab antizipiert hat. Das ist methodisch positiv — es zeigt, dass der Design Cycle (Kap. 4) seine Funktion erfüllt hat: Anforderungen wurden im Konstruktionsprozess geschärft.

2. **C.3.1 (Einwilligungs-Abbildung) bleibt offen.** Das ist ein bewusstes Limit der Modellierungstiefe und wird in Kap. 9 (Diskussion) als Limitation aufgegriffen. Der Eval-Reflexionsteil sollte das nicht doppeln, aber als bewusste Designentscheidung benennen.

3. **A.7 (administrative Prozesse) ist bewusst außerhalb des Modellkerns.** Begründung: das Modell adressiert den medizinischen Vereinsworkflow, nicht die Vereinsverwaltung (Vertrags-, Transfer-, Lohnverwaltung). Diese Abgrenzung sollte im Eval-Kapitel kurz benannt werden.

## Eingeführte Übersichtstabelle

In Kap. 5 (`sec:anf_uebersicht`) wurde eine neue `longtable` mit dem Label `tab:anf_uebersicht` eingefügt. Sie listet alle 31 Anforderungen mit Kurzbezeichnung und Kernanforderungs-Satz. Bot 5 kann von dieser Tabelle aus referenzieren statt die Anforderungen einzeln aufzuzählen.

## Verbleibende Querverweise

In Kap. 8 wurden vier Verweise korrigiert, die fälschlich auf `sec:anforderungsanalyse` als "Tabelle" zeigten — sie zeigen jetzt auf `tab:anf_uebersicht`. Bot 2 muss in seinem Pass die `tab:` vs `sec:`-Label-Konsistenz weiter prüfen.

## Defaults / Designentscheidungen

| Punkt | Entscheidung | Begründung |
|---|---|---|
| T-018 Kap. 6 ↔ Kap. 8 | **Variante A — Kap. 6 schlanker** | Bot 3 hat in diesem Pass die Kernobjekt-Tabelle in Kap. 6 nicht angetastet, weil die Tabelle bereits eine sinnvolle Trennung zwischen "fachliche Funktion / Beziehung / typische Merkmale" enthält und keine echten Implementierungsdetails. Die Doppelung mit Kap. 8 war ein Phase-1-Verdacht, der sich beim Re-Lesen relativiert. Empfehlung an Bot 5: keine Mapping-Tabelle Kap. 6 ↔ Kap. 8 ergänzen; stattdessen im Eval-Kapitel kurz erwähnen, dass die Modell-Tabelle in Kap. 6 die fachliche Sicht trägt und Kap. 8 die Realisierung. |
| Wellness-Verlauf | **Begründung verstärkt** | Verweis auf B.5.1 und B.5.2 mit konkreter Erklärung, wie die Anforderungen über Trägerbeziehung + Statusableitung erfüllt werden, in Kap. 6 ergänzt. |
| ICPC-2 systematisch eingeführt | **Erweitert** | Kap. 1 Aufzählung erweitert, Kap. 3 Kurzbegründung ergänzt, Kap. 8 Schema-Section mit Begründung für parallele Codierung ergänzt. |

## Empfehlung für Bot 5

Eval-Kapitel-Struktur:
- 9.1 Anforderungs-Walkthrough — auf `tab:anf_uebersicht` und `tab:coverage-matrix` verweisen; Reflexion der V/A/E/O-Verteilung.
- 9.2 Illustrative Demonstration — Hamstring-Verlauf (`tab:fall_hamstring`) methodisch verorten.
- 9.3 Prototypischer Lackmustest — FEDS-Quadrant "Technical Risk and Efficacy".

Coverage-Matrix selbst sollte in Kap. 8 verbleiben (sie ist Teil der Ergebnis-Beschreibung). Eval-Kapitel verweist darauf, kopiert sie nicht.
