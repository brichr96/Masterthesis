# Cross-Ref-Report (Bot 2)

Stand nach Welle 1. Status der Verweise und Labels im Repo.

## Behobene Verweise

| Item | Vorher | Nachher |
|---|---|---|
| T-025 | `Tabelle \ref{sec:anforderungsanalyse}` (Section als Tabelle) — 3 Stellen in `chapter8.tex` (L52, L1096, L1101) | `Tabelle~\ref{tab:anf_uebersicht}` — neue Tabelle in Kap. 5 |
| T-026 | `Kapitel~\ref{sec:anforderungsanalyse}` — 4 Stellen in `chapter6.tex` | `Kapitel~\ref{chap:anforderungen}` |
| T-027 | `Tabelle 5.2`, `Abschnitt 5.4.3`, `Abschnitt 7.6`, `Tabelle 7.5`, "in Kapitel 4 definierten Ziele" in `chapter4.tex:191–198` | Korrekte `\ref{}`-Verweise auf `tab:fall_hamstring`, `sec:ergebnis-prototyp`, `tab:coverage-matrix`, `chap:anforderungen` |
| T-028 | Evaluation-Zeile in `tab:methodik:mapping` zeigte auf `sec:ergebnis-prototyp` | jetzt `sec:ergebnis-coverage` (die echte Coverage-Matrix) |
| T-029 | "Berechtigungsmodell des Vereins (vgl.~Kapitel~\ref{chap:modell})" in `chapter8.tex:616` | `Abschnitt~\ref{sec:berechtigungen}` (Kap. 7) |
| T-016/T-017 (Cross-Ref-Teil) | `\ref{sec:ergebnis-prototyp}(Hier noch kapitel schreiben)` und `Kapitel (Hier reffen, kapteil fehlt noch!)` in `chapter4.tex` | beides durch saubere `Abschnitt~\ref{sec:ergebnis-prototyp}` ersetzt |
| T-047 | "Die vollständige Liste findet sich im Anhang." ohne `\ref{}` | `in Anhang~\ref{app:parameterliste}` ergänzt |

## Aufgelöste Doppel-Labels

| Item | Aktion |
|---|---|
| T-032 | `\label{fig:stakeholder}` + `\label{sec:stakeholder}` an Figure in Kap. 2 — `sec:stakeholder` wurde an die Section selbst verschoben |
| T-033 | `\label{sec:modul_gpm}` + `\label{sec:gesundheitsproblem_management}` in Kap. 3 — `sec:modul_gpm` entfernt, Section-Titel auf "Gesundheitsproblem-Management" mit Bindestrich korrigiert |
| T-034 | `\label{chap:anforderungen}` + `\label{sec:anforderungsanalyse}` in Kap. 5 — `sec:anforderungsanalyse` entfernt; alle Cross-Refs aus Kap. 6 vorher auf `chap:anforderungen` umgestellt |

## T-030 — Eval-Kapitel-Verweis in Kap. 9

**Status: aufgeschoben.** Wird erst aufgelöst, wenn Bot 5 das neue Eval-Kapitel angelegt hat. Aktuell zeigt `chapter9.tex:192–194` auf "Evaluations-Kapitel" ohne `\ref{}`; nach Bot 5 wird daraus `\ref{chap:evaluation}`.

## T-035 — 59 ungenutzte Labels

**Triage-Empfehlung: behalten.** Stichproben-Begründung:

- `chap:einleitung`, `chap:theoretischer_hintergrund`, `chap:prozesse`, `chap:methodik`, `chap:modell`, `chap:architektur`, `ch:ergebnis`, `chap:diskussion` — alle Kapitel-Labels werden teils nicht referenziert; behalten als Strukturanker, weil Folge-Bots (Bot 5) oder spätere Kapitelumarbeitung sie potentiell nutzen.
- Section-Labels wie `sec:einleitung_motivation`, `sec:strukturschicht`, `sec:inhaltsschicht` — sind Konvention im Repo (jede Section bekommt ein Label). Niedrige Kosten, hoher Nutzen für künftige Cross-Refs.

**Keine Streichung in Welle 1.** Sollten sie sich nach Welle 2 (Eval-Kapitel) als wirklich obsolet erweisen, kann Bot 1 in Welle 4 eine zweite Triage machen.

## Verifikation

```
Labels: 121; Refs: 169; Broken: 0
```

Stand: alle Verweise im Repo zeigen jetzt auf existierende Labels.

## Anmerkung — `chapter8.tex`-Reparatur

Während der Welle wurde festgestellt, dass das File auf Disk an einer Stelle abgeschnitten war (die letzten beiden Figures `fig:proto-anlass` und `fig:proto-rtp` fehlten ab Zeile ~1180). Die fehlenden Figure-Blöcke wurden direkt im Repo per Bash-Append rekonstruiert. Vermutete Ursache: Caching-Diskrepanz zwischen Edit-Tool und Disk-Mount. Erwähnenswert für Bot 1, der am Ende die Build-Verifikation macht.
