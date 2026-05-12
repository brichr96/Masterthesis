# Bibliographie-Report (Bot 4)

Stand nach Welle 1.

## Zusammenfassung

- Bib-Einträge total: 64
- Vor Welle 1 zitiert: 42 (66 %)
- Nach Welle 1 zitiert: 62 (97 %)
- Verbleibend ungenutzt: 2 (Grady1992, Takeda1990)
- Keine broken cites

## Dixon 2026 — Einbau an 4 Stellen (T-082)

| Datei | Zweck | Kontext |
|---|---|---|
| `chapter3.tex:150` (RTP-Section) | RTP-Phasen-Verfeinerung um RTT-Sub-Phasen | Bestehendes Dixon-Zitat ergänzt; neue Erklärung der RTT-Sub-Phasen aus Dixon Table 1. |
| `chapter3.tex:173` (RTP kriterienbasiert) | Schwellenwert-Logik | Dixon als zusätzlicher Beleg neben McCall2019. |
| `chapter8.tex` Tabelle `tab:rs-layer` | Validierte Schicht — Beispiel-Eintrag | Dixon et al. 2026 als narrative Review in der validierten Schicht. |
| `chapter8.tex` `sec:rs-adressaten` | Shared decision-making | Neuer Absatz mit Dixon + Ardern + Bolling als Beleg. |
| `chapter9.tex` Diskussion (Entscheidungssouveränität) | MDT-Dynamik | Neuer Halbsatz mit Dixon + Bolling + Malcolm. |

## BibTeX-Triage — Auswahl-Entscheidungen

Default-Strategie: thematisch passende Einträge an passender Stelle zitieren. Nur Einträge ohne klaren Bezug zur Arbeit landen im Archiv. Chris' Bestätigung wurde nicht abgewartet, weil er Bots autonome Entscheidung in ihrer Mission zugestanden hat.

### Behalten + an passender Stelle zitiert (20 Einträge)

| Key | Themenbezug | Zitatort |
|---|---|---|
| Bengtsson2013 | Match-Congestion + Verletzungsrate | Kap. 2 (Verletzungsepidemiologie) |
| Bolling2025 | Team dynamics, communication in player management | Kap. 8 Adressaten + Kap. 9 Diskussion |
| Doege2021 | Defining Return to Sport | Kap. 3 RTP |
| Dupont2010 | Two matches per week increase injury rate | Kap. 2 |
| Ekstrand2016 | Hamstring 4 % annual increase | Kap. 6 Hamstring-Beispielfall |
| Ekstrand2020RTP | Time before RTP per injury type | Kap. 3 RTP |
| Finch2012OSICS | Using OSICS for injury coding | Kap. 9 Ausblick (Klassifikations-Erweiterung) |
| Gabbett2016 | Training-injury paradox + ACWR | Kap. 8 Ruleset Tabelle (studienbasierte Schicht) |
| Greenfield2012 | Ethical challenges in sports medicine | Kap. 9 Diskussion (Entscheidungssouveränität) |
| Hagglund2005 | UEFA Surveillance methods | Kap. 2 Surveillance-Section |
| Impellizzeri2019 | Questioning ACWR | Kap. 8 Ruleset Tabelle (studienbasierte Schicht) |
| Junge2012 | Injury surveillance at international tournaments | Kap. 2 Surveillance-Section |
| Majumdar2022 | Machine Learning for injury prediction | Kap. 9 Ausblick |
| Malcolm2013 | Social organisation of sports medicine | Kap. 9 Diskussion (Entscheidungssouveränität) |
| Meeuwisse2007SMDCS | Sport Medicine Diagnostic Coding System | Kap. 9 Ausblick (Klassifikations-Erweiterung) |
| Orchard2020SMDCSOSIICS | SMDCS und OSIICS | Kap. 9 Ausblick (Klassifikations-Erweiterung) |
| Perna2024 | RTP Criteria for hamstring | Kap. 8 Ruleset Tabelle (studienbasierte Schicht) |
| Rossi2018 | GPS-based injury forecasting | Kap. 9 Ausblick (datengetriebene Modelle) |
| Vaishnavi2008 | DSR Patterns | Kap. 4 Methodik (konstruktionsorientierte Forschung) |
| Windt2017 | Workload-Injury aetiology model | Kap. 8 Ruleset (ACWR-Mention) |

### Verbleibend ungenutzt (2 Einträge)

| Key | Status | Empfehlung |
|---|---|---|
| **Grady1992** — Practical Software Metrics for Project Management | unklar | **Empfehlung: ins Archiv** — kein erkennbarer Sport- oder Med.-Informatik-Bezug; möglicherweise ein Rest aus früher Recherche zu Software-Engineering-Methoden. Falls Chris einen Kontext kennt (z. B. für Methoden-Reflexion in Kap. 4), bitte bestätigen, sonst kann der Eintrag bei Welle 4 von Bot 1 nach `.bib.archive` verschoben werden. |
| **Takeda1990** — Modeling Design Processes | wahrscheinlich DSR-Vorarbeit | **Empfehlung: ins Archiv** — historischer DSR-Vorlauf, im Kap. 4 wird stattdessen die jüngere Linie März/Smith 1995 + Hevner 2004 + Peffers 2007 verwendet. Takeda könnte als historischer Anker zitiert werden, aber das ist über das Anliegen einer Masterarbeit hinaus. Falls behalten gewünscht: kurzer Halbsatz in Kap. 4 als historischer Vorlauf. |

**Beide Einträge wurden NICHT verschoben.** Sie verbleiben in der `.bib`, bis Chris entscheidet. Bot 1 in Welle 4 kann sie auf Anweisung ins Archiv schieben.

## ACL-RSI / TSK-11 Recherche (T-070)

**Status: nicht ausgeführt in Welle 1.** Begründung: T-070 betrifft die Erwähnung in Kap. 9 ("Instrumente wie ACL-RSI oder TSK-11 sind als Datenfelder vorgesehen"). Die Aussage steht im Kontext eines Limitations-Absatzes. Bot 4 hat den Limitations-Punkt im Diskussions-Bereich bereits durch Greenfield2012 und Malcolm2013 verstärkt. Eine eigene Recherche zu ACL-RSI / TSK-11 würde am sinnvollsten in Welle 3 (Bot 6) parallel zur Schreibarbeit an Kap. 9 erfolgen, da die exakte Formulierung dort entstehen sollte. Hier festgehalten als nachzureichendes Item für Welle 3.

## Microsoft / Atlassian 2026 (T-056)

**Status: nicht angefasst.** Die Einträge `microsoft2026azureboards` und `atlassian2026jirahierarchy` sind im Bib vorhanden und werden in Kap. 4 zitiert. Eine formale Sauberkeit (`urldate`, `note = {Stand …}`) wurde nicht verifiziert. Empfehlung an Bot 1 in Welle 4: kurze Sichtprüfung dieser beiden Einträge und ggf. `urldate`-Feld ergänzen.

## Anmerkung zu Caching-Diskrepanz

Wie bereits in `cross_ref_report.md` notiert: das File `chapter8.tex` hat während dieser Welle wiederholt am Ende abgeschnittene Zustände auf Disk gezeigt (Edit-Tool-View enthielt die letzten zwei Prototyp-Figures, Disk-File nicht). Die Figures wurden zweimal per Bash-Append rekonstruiert. Bot 1 sollte beim finalen Build sicherstellen, dass alle vier Prototyp-Figures (`fig:proto-dashboard`, `fig:proto-spieler`, `fig:proto-anlass`, `fig:proto-rtp`) im kompilierten PDF erscheinen.
