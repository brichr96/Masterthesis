# Inline-TODO-Release-Liste

Sammeldatei für Bot 1 (Welle 4). Bot 1 entfernt nur Stellen mit `release: yes`.

Format pro Eintrag:
- **Item-ID + Datei:Zeile + Original-Text-Fragment**
- `release: yes/no`
- `Erzeuger: BotN`
- `Begründung: <warum freigegeben oder warum nicht>`

---

## Block Bot 3 (Welle 1)

### T-018 — Doppelung Kap. 6 ↔ Kap. 8

- Original: keine sichtbare TODO-Markierung im Body, war Phase-1-Verdacht
- `release: n/a` — Designentscheidung war "Variante A — keine Änderung an Kap. 6"; nichts zu entfernen
- Erzeuger: Bot 3

### T-019 — `Muss ich noch fertig und komplett sauber ausarbeiten` in `chapter6.tex` vor `tab:fall_hamstring`

- `release: yes`
- Erzeuger: Bot 3
- Begründung: Die Hamstring-Tabelle ist inhaltlich ausgearbeitet (mit Zitation Heiderscheit2010, Ekstrand2019, Ekstrand2023, Ekstrand2016). Inline-Hinweis kann entfernt werden.

### T-060 — Wellness-Begründung in `chapter6.tex:178+`

- Original: knappe 4-Zeilen-Begründung
- `release: n/a` — Bot 3 hat die Begründung um 6 Zeilen erweitert (Verweis auf B.5.1/B.5.2 + Trägerbeziehung + Statusableitung); keine TODO-Marker zu entfernen
- Erzeuger: Bot 3

---

## Block Bot 2 (Welle 1)

### T-016 — `(Hier noch kapitel schreiben)` in `chapter4.tex:229`

- `release: yes` — bereits durch Bot 2 ersetzt durch `Abschnitt~\ref{sec:ergebnis-prototyp}`, kein Inline-Marker mehr im Text
- Erzeuger: Bot 2

### T-017 — `(Hier reffen, kapteil fehlt noch!)` in `chapter4.tex:282`

- `release: yes` — bereits durch Bot 2 ersetzt durch `Abschnitt~\ref{sec:ergebnis-prototyp}`
- Erzeuger: Bot 2

---

## Block Bot 4 (Welle 1)

Bot 4 hat keine Inline-TODO-Stellen direkt berührt. Beiträge: rein Bib-Einbau.

---

## Noch offene Inline-TODOs (für Welle 2/3/4)

Diese Stellen sind in Welle 1 nicht entfernt worden und warten auf vorgelagerte Bots:

| Item | Ort | Wartet auf |
|---|---|---|
| T-013 | `chapter2.tex:53` — `//Caption ist verweiß, unsicher` | Bot 1 (Welle 4) — rein mechanisch entfernen |
| T-014 | `chapter4.tex:108` — `**Würde noch gerne die grafik überarbeiten…**` | Bot 6 (Welle 3) — Autor-Entscheidung Hevner-Grafik |
| T-015 | `chapter4.tex:144` — `//Noch die verlaufslogik bauen` | Bot 5 (Welle 2) — DSRM-Demonstration vervollständigen |
| T-020 | `chapter6.tex:504–510` — RTP-Verlaufsgrafik mit Inline-Notiz | Bot 6 (Welle 3) — Section-Position klären |
| T-021 | `chapter6.tex:506–510` — Figure ohne Caption + `fig:placeholder` | Bot 6 (Welle 3) — Caption schreiben oder Figure entfernen |
| T-022 | `chapter6.tex:508` — `width=1.5\linewidth` | Bot 1 (Welle 4) — auf `\textwidth` reduzieren |
| T-023 | `chapter8.tex:1154` — Prototyp-Section-Einstieg Brainstorming | Bot 6 (Welle 3) — echten Einstieg schreiben |
| T-024 | `chapter9.tex:198–205` — Author-TODO-Block am Kap.-9-Ende | Bot 5 (Welle 2) oder Bot 6 (Welle 3) — entfernen |
