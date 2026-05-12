# Thesis Inventory — Phase 1

Stand: 2026-05-12. Erstellt durch Workflow-Designer im Read-only-Modus (keine `.tex`-Edits).
Quelle: vollständiges LaTeX-Repo in `Masterbot/`; `notizen.tex` und `test.tex` explizit ausgenommen.

---

## Legende

- **Typ**: Platzhalter, Inline-TODO, Cross-Ref, Inhaltslücke, Quelle, Methodik, Argument, Struktur, Terminologie, Konsistenz (Modell↔Schema↔Anforderungen), Standard, Stil/Mechanik, Sonstige.
- **Komplexität**: klein / mittel / groß.
- **Kompetenz**: kurze Markierung, was die Behebung verlangt. Mehrfachnennung möglich.

---

## A. Globale / dokumentweite Befunde

### T-001  Titel der Arbeit ist Platzhalter
- **Typ**: Platzhalter
- **Ort**: `thesis.tex:102`
- **Befund**: `\title{Fußball titel}` — der Arbeitstitel ist literal "Fußball titel". Erscheint auf Titelblatt, in PDF-Metadaten und im automatisierten Eintrag der FH-Verwaltung.
- **Behebung**: Endgültigen Titel setzen.
- **Komplexität**: klein
- **Kompetenz**: Autor-Entscheidung

### T-002  Englische Dedication (Template-Rest)
- **Typ**: Platzhalter
- **Ort**: `thesis.tex:118–125`
- **Befund**: `\dedication{}` enthält den englischen Template-Text "Here you can write your own emotional dedication. … ‚To the one I love' …". Sollte entweder eine echte Widmung oder ein leerer `\dedication{}` werden.
- **Behebung**: Widmung formulieren oder Dedication-Block entfernen.
- **Komplexität**: klein
- **Kompetenz**: Autor-Entscheidung

### T-003  Abstract komplett Lorem ipsum (EN + DE)
- **Typ**: Platzhalter
- **Ort**: `abstract.tex:3–32`
- **Befund**: Sowohl der englische Abstract als auch die deutsche "Kurzfassung" bestehen aus Lorem-ipsum-Text. Zusätzlich ist die Überschrift fehlerhaft als `KurzfassungXX` benannt (Tippfehler im `\renewcommand`-Argument).
- **Behebung**: Abstract und Kurzfassung schreiben. Inhalt: Hintergrund, Problem, Methodik, Artefakt, Beitrag. (Notizen-Inhalt deines `notizen.tex` zeigt: max. 4 Seiten, Evaluation Prototyp.)
- **Komplexität**: mittel
- **Kompetenz**: Schreibstil, Domänen-Synthese

### T-004  BibTeX-Stil widerspricht Sprache der Arbeit
- **Typ**: Stil/Mechanik
- **Ort**: `thesis.tex:217` (`\bibliographystyle{apalike}` aktiv, `apalike-de` auskommentiert)
- **Befund**: Doku ist auf Deutsch (`ngerman`-Babel), Bibliographie-Stil ist aber Englisch (`apalike`). README weist ausdrücklich auf `apalike-de` für deutsche Arbeiten hin. Folge: "und" wird zu "and", "Hrsg." zu "ed." etc. im Literaturverzeichnis.
- **Behebung**: Auf `apalike-de` umstellen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-005  README erwähnt obsoletes `bibtex www`
- **Typ**: Stil/Mechanik (niedrige Priorität)
- **Ort**: `README:5–9`
- **Befund**: README beschreibt einen `bibtex www`-Schritt, das `multibib`-Setup ist aber in `thesis.tex` auskommentiert (laut FH ab 2023 nicht mehr vorgeschrieben). README ist veraltet.
- **Behebung**: README an aktuellen Build anpassen oder Hinweis ergänzen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-006  22 ungenutzte BibTeX-Einträge
- **Typ**: BibTeX-Konsistenz
- **Ort**: `myBibliography.bib`
- **Befund**: 22 von 64 Einträgen (34 %) sind nirgends zitiert: `Bengtsson2013, Bolling2025, Doege2021, Dupont2010, Ekstrand2016, Ekstrand2020RTP, Finch2012OSICS, Gabbett2016, Grady1992, Greenfield2012, Hagglund2005, Impellizzeri2019, Junge2012, Majumdar2022, Malcolm2013, Meeuwisse2007SMDCS, Orchard2020SMDCSOSIICS, Perna2024, Rossi2018, Takeda1990, Vaishnavi2008, Windt2017`. Einige sind Schlüsselwerke deiner Domäne — möglich, dass Belege fehlen, wo sie eigentlich hingehören (z. B. `Hagglund2005` in Appendix-Kontext, `Finch2012OSICS`/`Orchard2020SMDCSOSIICS` in Klassifikations-Diskussion).
- **Behebung**: Pro Eintrag entscheiden: in Text einbauen oder aus `.bib` entfernen. Nicht "raus mit allen", weil das Belege opfert.
- **Komplexität**: mittel
- **Kompetenz**: Domänenwissen, Schreibstil

### T-007  Windows-8.3-Kurznamen in Image-Pfaden
- **Typ**: Stil/Mechanik, Konsistenz
- **Ort**: `chapter8.tex:1087, 1160, 1167, 1174, 1181`
- **Befund**: 5 Includegraphics-Pfade lauten `Images/REFERE~1.PNG`, `Images/PROTOT~1.PNG…PROTOT~4.PNG`. Das sind Windows-8.3-Shortnames, kein vergebbarer Originalname. Files existieren so auch im `Images/`-Ordner, vermutlich durch Drag-and-Drop aus einem Windows-Explorer kopiert.
- **Behebung**: Image-Files in `Images/` umbenennen (z. B. `referenzmodell.png`, `prototyp_dashboard.png`, …) und Pfade in `chapter8.tex` aktualisieren.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-008  Bildname-Tippfehler `reulsetzusammen.png`
- **Typ**: Stil/Mechanik
- **Ort**: `Images/reulsetzusammen.png`, referenziert in `chapter8.tex:701`
- **Befund**: Dateiname enthält Tippfehler `reulset` statt `ruleset`. Funktioniert, ist aber unsauber.
- **Behebung**: Datei umbenennen, Referenz anpassen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-009  Bildname-Tippfehler `diagnsedb.pdf`
- **Typ**: Stil/Mechanik
- **Ort**: `Images/diagnsedb.pdf`, referenziert in `chapter8.tex:166`
- **Befund**: `diagnse` statt `diagnose` im Dateinamen.
- **Behebung**: Datei umbenennen, Referenz anpassen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-010  Ungenutzte Bild-Doubletten im `Images/`-Ordner
- **Typ**: Stil/Mechanik (niedrige Priorität)
- **Ort**: `Images/`
- **Befund**: Mehrere Doubletten/Altversionen: `hevner_three_cycle.pdf` + `.png` + `_1.pdf` (nur `_1.pdf` wird genutzt); `treatdb.pdf` + `treatdb.png` (`.png` wird genutzt); `kernobjekte_schichten.png` (ohne `_osi`, ungenutzt); `Model_prototyp.png` + `.svg` (ungenutzt); `Fallbeispiel_prozess.png` (ungenutzt). `Strukturschicht.png` liegt im Repo-Root statt in `Images/` und ist ungenutzt.
- **Behebung**: Aufräumen — ungenutzte Files in `Images/_archiv/` oder löschen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-011  Hardcoded line breaks (`\\`) mitten in Fließtext-Absätzen
- **Typ**: Stil/Mechanik
- **Ort**: u. a. `chapter2:72`, `chapter4:331`, `chapter5:117, 397`, `chapter6:113 (ch8)`, `chapter7:75, 79, 100, 113, 115`, `chapter8:113, 522, 542, 605, 971, 998, 1046, 1156`
- **Befund**: Mindestens 14 Stellen mit `\\` direkt im Fließtext, die im Final-PDF Zeilenumbrüche erzwingen — vermutlich Workaround für aktuelle Layoutwünsche oder aus Editing-Sessions übriggeblieben. Beispiele: `Trainerstab und \\Vereinsführung`, `Implementierungs \\Entscheidung` (das letzte erzeugt sogar einen falschen Wortabstand ohne Bindestrich).
- **Behebung**: Pauschal entfernen, ggf. echte Worttrennung über `\-` setzen, falls nötig.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik, Schreibstil

### T-012  Manuelle Silbentrennung mit hartem Bindestrich (`Wort\-Trennung`)
- **Typ**: Stil/Mechanik
- **Ort**: `chapter4:377` ("Übertrag-barkeit"), `chapter5:208` ("Reinjury-Wahrscheinlich-keit"), `chapter6:283, 293, 301, 368, 370` (in Tabelle und Fließtext)
- **Befund**: Manuell mit `-` (nicht `\-`) gesetzte Silbentrennung im Wort, die auch im Druck als sichtbarer Bindestrich erscheint, wenn der Umbruch nicht trifft. Plus mehrere `\-`-Trennungen in der Kernobjekt-Tabelle, die durch Spaltenbreiten-Anpassung obsolet werden könnten.
- **Behebung**: Bei `-` durch korrektes `\-` ersetzen; Tabellenbreiten ggf. anpassen, damit `\-` unnötig wird.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

---

## B. Inline-TODOs des Autors im LaTeX-Body

Folgende Items sind **nicht in `%`-Kommentaren** versteckt, sondern stehen im Fließtext und würden im PDF erscheinen.

### T-013  `//Caption ist verweiß, unsicher`
- **Typ**: Inline-TODO
- **Ort**: `chapter2.tex:53`
- **Befund**: Slash-Kommentar (unwirksam, LaTeX ignoriert `//` nicht!) direkt vor `\begin{figure}` der Stakeholder-Grafik. Erscheint im PDF als Text. Plus Tippfehler "verweiß" statt "verweist"/"verweise".
- **Behebung**: Zeile entfernen oder zu `%`-Kommentar umwandeln.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-014  `**Würde noch gerne die grafik überarbeiten…**`
- **Typ**: Inline-TODO
- **Ort**: `chapter4.tex:108`
- **Befund**: `\textbf{Würde noch gerne die grafik überarbeiten und neugestalten,damit sie besser lesbar und übersichtlicher ist.}` — fett gesetzte Selbst-Notiz direkt nach der Hevner-3-Zyklen-Abbildung.
- **Behebung**: Entscheiden, ob Grafik überarbeitet wird; Notiz entfernen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Grafik-Überarbeitung (optional), Schreibstil

### T-015  `//Noch die verlaufslogik bauen`
- **Typ**: Inline-TODO
- **Ort**: `chapter4.tex:144`
- **Befund**: Slash-Kommentar mitten in der DSR-Demonstrationsbeschreibung. Plus das Folgekonstrukt ist syntaktisch defekt: "zweistufig realisiert: //Noch die verlaufslogik bauen In Kapitel … durchgespielt;" — der Doppelpunkt bleibt unverlöst, die zweite Stufe fehlt.
- **Behebung**: Zweite Demonstrationsstufe ergänzen (vermutlich Verweis auf den Prototyp in Kap. 8) oder Aussage umformulieren.
- **Komplexität**: mittel
- **Kompetenz**: Methodik, Schreibstil

### T-016  `(Hier noch kapitel schreiben)` im Cross-Ref-Argument
- **Typ**: Inline-TODO, Cross-Ref
- **Ort**: `chapter4.tex:229`
- **Befund**: `Der in Kapitel~\ref{sec:ergebnis-prototyp}(Hier noch kapitel schreiben) entwickelte Prototyp ist eine \emph{Instantiation}` — Selbst-Notiz direkt hinter dem Cross-Ref-Argument.
- **Behebung**: Entfernen — `sec:ergebnis-prototyp` existiert (Kap. 8); kein zusätzliches Kapitel nötig.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-017  `(Hier reffen, kapteil fehlt noch!)` in Demonstrationssatz
- **Typ**: Inline-TODO, Cross-Ref
- **Ort**: `chapter4.tex:282`
- **Befund**: `Mit dem in Kapitel (Hier reffen, kapteil fehlt noch!) dokumentierten Prototyp` — Selbst-Notiz statt Cross-Ref.
- **Behebung**: Durch `\ref{sec:ergebnis-prototyp}` ersetzen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-018  `Dies werde ich wahrscheinlich mit dem Schema verbinden, sonst kommt es 2x vor...`
- **Typ**: Inline-TODO, Konsistenz Modell↔Schema
- **Ort**: `chapter6.tex:185`
- **Befund**: Fett gesetzte Notiz DIREKT vor `\section{Kernobjekte des Modells}` — sie deutet auf eine erkannte Doppelung an: die Kernobjekt-Tabelle in Kap. 6 listet Objekte, die in Kap. 8 (Schema) als Tabellen wiederkehren. Das ist eine echte Designentscheidung, nicht nur Tippfehler-Behebung.
- **Behebung**: Entweder Kap.-6-Tabelle straffen (nur fachliche Entitäten + Funktion, ohne typische Merkmale), oder Kap.-8-Schemabeschreibung von der Funktionsbeschreibung in Kap. 6 absetzen. Designentscheidung mit Folgen für beide Kapitel.
- **Komplexität**: mittel–groß
- **Kompetenz**: Modellierungs-Konsistenz, Schreibstil

### T-019  `Muss ich noch fertig und komplett sauber ausarbeiten`
- **Typ**: Inline-TODO
- **Ort**: `chapter6.tex:416`
- **Befund**: Steht direkt vor dem `\begin{table}` mit dem Verkürzten Beispielfall Hamstring-Strain (`tab:fall_hamstring`). Die Tabelle selbst sieht ausgearbeitet aus — die Notiz scheint sich auf inhaltliche Konsistenz und Beleg der Tagangaben zu beziehen.
- **Behebung**: Notiz entfernen, falls Tabelle als final betrachtet wird; sonst eine Überprüfung des Verlaufs gegen Heiderscheit-Protokoll vornehmen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Domänenwissen, Schreibstil

### T-020  `Oder hier die klassische RTP Verlaufsgrafik, weiß die position nicht genau…`
- **Typ**: Inline-TODO, Struktur
- **Ort**: `chapter6.tex:504–510`
- **Befund**: Im Fließtext: "Oder hier die klassische RTP Verlaufsgrafik, weiß die position nicht genau, würde da gerne noch bisschen die struktur ändern im kapitel 4 / Designtechnisch muss ich noch schauen wie ich das mache!!!" gefolgt von Figure-Block mit `\includegraphics[width=1.5\linewidth]{Images/rtp_process.pdf}` (>1.0!), keinem `\caption{}` und `\label{fig:placeholder}`.
- **Behebung**: Mehrere Sub-Items, siehe T-021 und T-022.
- **Komplexität**: mittel
- **Kompetenz**: LaTeX-Mechanik, Strukturentscheidung

### T-021  Figure ohne Caption + Platzhalter-Label `fig:placeholder`
- **Typ**: Platzhalter, Stil/Mechanik
- **Ort**: `chapter6.tex:506–510`
- **Befund**: Im Abbildungsverzeichnis erscheint ein Eintrag ohne Beschreibung. Label heißt buchstäblich `fig:placeholder`.
- **Behebung**: Caption schreiben oder Figure entfernen; Label umbenennen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik, Schreibstil

### T-022  `\includegraphics[width=1.5\linewidth]` (Überlauf)
- **Typ**: Stil/Mechanik
- **Ort**: `chapter6.tex:508`
- **Befund**: Bildbreite > Textbreite → Bild ragt über den Satzspiegel hinaus.
- **Behebung**: Auf `\textwidth` oder kleiner setzen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-023  `Hier hab ich einfach mal begonnen…` als Prototyp-Einstiegssatz
- **Typ**: Inline-TODO, Argumentation
- **Ort**: `chapter8.tex:1154`
- **Befund**: Erster Satz nach `\section{Prototyp}`: "Hier hab ich einfach mal begonnen, aber würde da gerne noch das prinzip mehr ändern: \\Also zb ein spieler verletzt, wird diagnoisiert -> RTP autoamtisch + guide + infos wann/wie wo was (mit quelle dann referenzieren) vielleicht einen prototypen…" — Brainstorming-Text mit Tippfehlern.
- **Behebung**: Durch echte Sektions-Einleitung ersetzen (kurzer Übergang vom Schema zum Prototyp; Zweck der Mockups; Reihenfolge der Abbildungen).
- **Komplexität**: klein–mittel
- **Kompetenz**: Schreibstil

### T-024  Author-TODO-Block am Ende von Kapitel 9
- **Typ**: Inline-TODO (PDF-relevant!)
- **Ort**: `chapter9.tex:198–205`
- **Befund**: Sieben Zeilen Brainstorming am Ende des `\section{Ausblick}` — würden im PDF gedruckt: "Communitydriven: im prototyp…eigentlich schon beschrieben bei prototyp / Abstract, ackm, kurzfassung!!!! / Mehr strukture und sauberer format/fehler ausbessern! / Kommentare aus den alten rausschieben, Evalutation (vlt KI) / Ganze Arbeit nochmals lesen … / Mittwoch bis 12 Kurzfassung + Abstract / Grafiken anpassen… / Rohfassung: bis 18.05.… ALSO Sonntag Nacht".
- **Behebung**: Komplett entfernen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

---

## C. Cross-References — fehlerhafte oder verfremdete Verweise

### T-025  `Tabelle \ref{sec:anforderungsanalyse}` — Section als Tabelle adressiert
- **Typ**: Cross-Ref
- **Ort**: `chapter8.tex:52, 1096, 1101`
- **Befund**: An drei Stellen wird "Tabelle \ref{sec:anforderungsanalyse}" geschrieben, aber `sec:anforderungsanalyse` ist eine Section-Label aus Kap. 5. Im PDF erscheint das als "Tabelle 5" (oder 5.0) — irreführend.
- **Behebung**: Wenn auf eine Anforderungs-Übersichtstabelle verwiesen werden soll, **muss diese Tabelle existieren** (siehe T-038). Falls auf das Kapitel verwiesen ist, "Kapitel" statt "Tabelle" schreiben und Label-Typ klären.
- **Komplexität**: mittel (hängt mit T-038 zusammen)
- **Kompetenz**: LaTeX-Mechanik, Modellierungs-Konsistenz

### T-026  `Kapitel~\ref{sec:anforderungsanalyse}` — wieder Section-Label als Kapitel
- **Typ**: Cross-Ref (Stil)
- **Ort**: `chapter6.tex:6, 29, 63, 142`
- **Befund**: 4× wird mit "Kapitel" auf `sec:anforderungsanalyse` (Section-Label) referenziert. Funktional sind beide Labels (`chap:anforderungen` und `sec:anforderungsanalyse`) auf nahezu derselben Zeile in Kap. 5 definiert, aber die Konvention ist inkonsistent.
- **Behebung**: Auf `chap:anforderungen` umstellen für alle "Kapitel"-Verweise; doppeltes Section-Label `sec:anforderungsanalyse` in Kap. 5 ggf. entfernen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-027  Tabellen-Mapping in Methodik referenziert auf falsches Kapitel
- **Typ**: Cross-Ref (inhaltlich falsch!)
- **Ort**: `chapter4.tex:196` (in Tabelle `tab:methodik:mapping`)
- **Befund**: Evaluation-Zeile: "Anforderungs-Walkthrough gegen die in Kapitel 4 definierten Ziele". Kap. 4 ist aber die Methodik — die Anforderungen werden in Kap. 5 (`chap:anforderungen`) definiert. Plus mehrere harte Verweise wie "Tabelle 5.2", "Abschnitt 5.4.3", "Abschnitt 7.6", "Tabelle 7.5" anstelle von `\ref{}`-Verweisen.
- **Behebung**: Falsche Kapitelnummer korrigieren; harte Verweise durch `\ref{}` ersetzen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-028  Tabelle-Mapping: Evaluation-Cell verweist auf Prototyp-Section
- **Typ**: Cross-Ref (inhaltlich)
- **Ort**: `chapter4.tex:195` (`tab:methodik:mapping`)
- **Befund**: Evaluation → `\ref{sec:ergebnis-prototyp}`. Die eigentliche Evaluation steht aber in `sec:ergebnis-coverage` (Anforderungsabdeckung) in Kap. 8. `sec:ergebnis-prototyp` ist der Mockup-Auszug.
- **Behebung**: Auf `sec:ergebnis-coverage` umbiegen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik, methodische Sauberkeit

### T-029  Ruleset-Adressaten-Satz verweist auf `chap:modell` statt Berechtigungsmodell
- **Typ**: Cross-Ref (inhaltlich falsch!)
- **Ort**: `chapter8.tex:616`
- **Befund**: "Welche Rollen eine Empfehlung erreicht, ergibt sich nicht aus dem Ruleset selbst, sondern aus dem Berechtigungsmodell des Vereins (vgl.~Kapitel~\ref{chap:modell})". Das Berechtigungsmodell steht in Kap. 7 (`sec:berechtigungen` / `chap:architektur`), nicht im Datenmodell-Kapitel.
- **Behebung**: Auf `sec:berechtigungen` oder `chap:architektur` umbiegen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-030  Kapitel 9 verweist auf "Evaluations-Kapitel", das nicht existiert
- **Typ**: Cross-Ref, Struktur
- **Ort**: `chapter9.tex:192–194`
- **Befund**: "Eine systematische Bewertung des Artefakts gegen die in Kapitel~\ref{chap:anforderungen} formulierten Anforderungen folgt im Evaluations-Kapitel." Die Coverage-Matrix steht aber in Kap. 8 (`sec:ergebnis-coverage`); ein eigenes Evaluations-Kapitel existiert nicht.
- **Behebung**: Satz umformulieren oder auf `sec:ergebnis-coverage` verweisen. Alternativ: Struktur ändern und eine eigene Evaluations-Section in Kap. 9 anlegen — siehe T-039.
- **Komplexität**: klein–mittel
- **Kompetenz**: Struktur, Schreibstil

### T-031  Stille Vorausverweise ohne `\ref{}`
- **Typ**: Cross-Ref
- **Ort**: `chapter5.tex:420` ("Eine genauere juristische Betrachtung folgt später in der Arbeit."), `chapter9.tex:198+` (mehrere implizite Verweise im TODO-Block)
- **Befund**: "später in der Arbeit" — eine entsprechende vertiefte juristische Betrachtung existiert in der Arbeit nicht (Kap. 9 hat allgemeine Limitations- und Ausblick-Punkte, aber keine eigene Rechts-Vertiefung).
- **Behebung**: Entweder Vertiefung ergänzen oder die Verheißung kassieren.
- **Komplexität**: mittel
- **Kompetenz**: Schreibstil, Domänenwissen (rechtlich)

### T-032  Doppel-Label am Stakeholder-Figure (`fig:` + `sec:` zugleich)
- **Typ**: Cross-Ref (Stil)
- **Ort**: `chapter2.tex:58–59`
- **Befund**: `\label{fig:stakeholder}` und unmittelbar danach `\label{sec:stakeholder}` — beides für eine Figure. `sec:stakeholder` wird in Kap. 3 (`chapter3.tex:112`), Kap. 5 (`chapter5.tex:310`) und Kap. 6 (`chapter6.tex` indirekt) referenziert — und gibt dort "Abbildung 2.1" oder ähnlich aus, was als "Abschnitt" missverstanden würde.
- **Behebung**: `sec:stakeholder` aus der Figure entfernen und stattdessen ein echtes `\label{sec:stakeholder}` an die Section setzen, **oder** die Cross-Refs auf `fig:stakeholder` umstellen, **oder** sec-Label durch ein Label an der Section ersetzen. Konsistenz mit dem ersetzen-Label-Konzept.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-033  Doppel-Label am Gesundheitsproblem-Section
- **Typ**: Cross-Ref (Stil)
- **Ort**: `chapter3.tex:27–28`
- **Befund**: `\label{sec:modul_gpm}` und direkt danach `\label{sec:gesundheitsproblem_management}` auf derselben Section. Nur das zweite wird referenziert; `sec:modul_gpm` ist tote Last.
- **Behebung**: `sec:modul_gpm` entfernen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-034  Doppel-Label `chap:anforderungen` + `sec:anforderungsanalyse`
- **Typ**: Cross-Ref (Stil)
- **Ort**: `chapter5.tex:2–3`
- **Befund**: Kap.-Start hat `\label{chap:anforderungen}` und unmittelbar danach `\label{sec:anforderungsanalyse}`. Beide werden referenziert (Kap. 8 und Kap. 6 nutzen beide Varianten). Verwirrung in der "Kapitel/Tabelle"-Frage (siehe T-025, T-026).
- **Behebung**: `sec:anforderungsanalyse` entfernen und alle Cross-Refs auf `chap:anforderungen` umstellen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-035  59 ungenutzte Section/Fig-Labels insgesamt
- **Typ**: Cross-Ref (Stil, niedrige Priorität)
- **Ort**: Alle Kapitel, siehe Phase-1A-Scan
- **Befund**: 59 Labels sind definiert, aber nie referenziert (z. B. `chap:einleitung`, `sec:einleitung_motivation`, `sec:strukturschicht`, `sec:inhaltsschicht`, `sec:kernobjekte`, `sec:hierarchie`, …). Das ist im Thesis-Kontext nicht zwingend ein Defekt (Labels für mögliche spätere Verweise vorhalten), aber 59 ist auffällig viel.
- **Behebung**: **Nicht** pauschal löschen. Eine Stichprobe pro Kapitel prüfen, ob noch ein Verweis nachgereicht werden sollte (z. B. Hierarchie- und Strukturschicht-Verweise könnten sinnvoll in Kap. 8 ergänzt werden).
- **Komplexität**: mittel
- **Kompetenz**: Modellierungs-Konsistenz, LaTeX-Mechanik

---

## D. Konsistenz Anforderungen ↔ Coverage-Matrix (Kap. 5 vs. Kap. 8)

### T-036  Anzahl-Diskrepanz: 31 Anforderungen in Kap. 5 vs. "32" in Kap. 8
- **Typ**: Konsistenz Anforderungen↔Schema
- **Ort**: `chapter5.tex` (Kap. 5 als Ganzes) ↔ `chapter8.tex:1096, 1149`
- **Befund**: Kapitel 5 definiert: A.1–A.8 (8), B.1.1–B.7.2 (3+4+3+2+2+3+2 = 19), C.1.1+C.2.1+C.3.1+C.3.2 (4) = **31 Anforderungen**. Kapitel 8 spricht zweimal von "32 Anforderungen" und die Coverage-Matrix hat ebenfalls 31 Zeilen — die Zahl "32" stimmt nirgends.
- **Behebung**: Entweder fehlt in Kap. 5 eine Anforderung (Verifizieren — etwa A.7 administrative Prozesse weiter zu differenzieren?), oder Kap. 8 muss auf 31 korrigiert werden.
- **Komplexität**: klein–mittel
- **Kompetenz**: Modellierungs-Konsistenz

### T-037  Status-Summen in Kap. 8 widersprechen der Matrix selbst
- **Typ**: Konsistenz (intern)
- **Ort**: `chapter8.tex:1149`
- **Befund**: Aussage am Ende: "19 V, 9 A, 3 E, 1 O" (Summe 32). Eigene Auszählung der Matrix-Zellen (L1114–1146): **18 V, 8 A, 3 E, 2 O** (Summe 31). Differenz: 1 Eintrag fehlt komplett, und ein als "O" markierter Eintrag wurde übersehen.
- **Behebung**: Matrix-Zellen neu auszählen; Summen-Aussage am Ende neu schreiben. Verifizieren ob C.3.1 _und_ A.7 beide als "O" zählen (das wäre 2 × O).
- **Komplexität**: klein
- **Kompetenz**: Modellierungs-Konsistenz

### T-038  Versprochene Anforderungs-Übersichtstabelle in Kap. 5 existiert nicht
- **Typ**: Inhaltslücke, Cross-Ref
- **Ort**: `chapter5.tex:52` (Versprechen) ↔ `chapter5.tex:426–end` (Erfüllung)
- **Befund**: Kap. 5 Einleitung sagt: "Eine zusammenfassende Übersicht aller Anforderungen folgt in Abschnitt~\ref{sec:anf_uebersicht}." Die Section `sec:anf_uebersicht` enthält aber **keine Übersichtstabelle**, nur zwei Fließtext-Absätze als Zwischenfazit. Die "Tabelle \ref{sec:anforderungsanalyse}"-Verweise aus Kap. 8 (T-025) zielen vermutlich genau auf diese fehlende Tabelle.
- **Behebung**: Anforderungs-Übersichtstabelle in Kap. 5 ergänzen — vermutlich kompakte Liste aller IDs mit Kurztitel und Quellabschnitt. Dann von Kap. 8 dorthin verweisen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Schreibstil, Modellierungs-Konsistenz

### T-039  Strukturelle Schief­lage: Evaluation ist in Kap. 8 statt Kap. 9
- **Typ**: Struktur, Methodik
- **Ort**: Übergreifend — `chapter1.tex:184` (verspricht Evaluation als Abschluss), `chapter8.tex:1093+` (Coverage-Matrix), `chapter9.tex:192+` (verweist auf "Evaluations-Kapitel"), `chapter4.tex:195` (Mapping-Tabelle)
- **Befund**: Die Anforderungs-Coverage-Matrix ist in Kap. 8 (Ergebnis), nicht in einem separaten Evaluations-Kapitel. Sowohl die Einleitung als auch das Methodik-Mapping und die Diskussion in Kap. 9 sprechen aber von einer eigenen "Evaluation"/"Evaluations-Kapitel". Das ist eine echte Struktur-Frage, kein Tippfehler.
- **Behebung**: Zwei Optionen — entweder (A) "Evaluation" als eigene Section in Kap. 9 (vor Limitationen) anlegen und Inhalte aus Kap. 8 dorthin verschieben/duplizieren, oder (B) alle Querverweise auf die Coverage-Matrix in Kap. 8 umstellen und Sprache der Einleitung/Methodik/Kap. 9 anpassen. Entscheidung für den Workflow-Designer wichtig.
- **Komplexität**: groß
- **Kompetenz**: Methodik, Struktur, Schreibstil

---

## E. Kapitel 1 — Einleitung

### T-040  Versprochener Aufbau (Fazit + weiterführende Forschungsfragen) wird nicht eingelöst
- **Typ**: Struktur, Konsistenz
- **Ort**: `chapter1.tex:184–186` ↔ `chapter9.tex` (keine Fazit-Section)
- **Befund**: Einleitung sagt: "Den Abschluss bilden die Evaluation des Artefakts gegen die formulierten Anforderungen, die Diskussion der Limitationen und weiterführenden Forschungsfragen sowie ein Fazit." Kap. 9 hat aber nur Diskussion, Limitationen, Ausblick — kein "Fazit", und kein eigener Abschnitt zu "weiterführenden Forschungsfragen" (das ist ein Teilaspekt des Ausblicks).
- **Behebung**: Entweder Kap.-9-Struktur ergänzen oder Einleitung an die tatsächliche Struktur anpassen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Struktur, Schreibstil

### T-041  ICD/ICD-11/ICPC-2 inkonsistent eingeführt
- **Typ**: Terminologie, Standard
- **Ort**: `chapter1.tex:60` (nur "ICD"), `chapter3.tex:97` ("ICD10 beziehungsweise ICD11"), `chapter7.tex:99` ("ICD-10, ICD-11, SNOMED CT, ICPC-2, LOINC und ATC"), `chapter8.tex:117, 869, 884` (ICPC-2 als gleichberechtigtes drittes Diagnose-Codesystem)
- **Befund**: ICPC-2 taucht in der Standards-Aufzählung der Einleitung **nicht** auf, in der Methodik nicht, in der Anforderungs-Diskussion nicht — dann plötzlich in der Architektur (Kap. 7) und in der Schema-/Standards-Sektion (Kap. 8) als drittes paralleles Diagnose-Codesystem. Auswirkung: Leser:in trifft ICPC-2 in Kap. 7 erstmals ohne Vorbereitung.
- **Behebung**: Entweder ICPC-2 in Kap. 1 und Kap. 5 mit aufnehmen (begründen, warum drei Codesysteme parallel), oder ICPC-2 streichen.
- **Komplexität**: mittel
- **Kompetenz**: Domänenwissen Med. Informatik

---

## F. Kapitel 2 — Theoretischer Hintergrund

### T-042  Section `sec:decision_processes` ist sehr knapp
- **Typ**: Inhaltslücke
- **Ort**: `chapter2.tex:42–48`
- **Befund**: Die Section "Nutzung medizinischer Informationen in interdisziplinären Entscheidungsprozessen" hat nur 2 Absätze (~ 6 Sätze). Sie wird in Kap. 5 (Anforderung B.4.1) und Kap. 8 mehrfach als Grundlage referenziert, trägt also Argumentationsgewicht. Im Verhältnis zur tragenden Rolle wirkt sie ausgedünnt.
- **Behebung**: Section ausbauen — konkrete Beispiele für interdisziplinäre Entscheidungen (z. B. RTP-Entscheidung als kollektiver Prozess Arzt/Physio/Athletik), Literaturbelege (z. B. `Creighton2010`, `Ardern2016` bereits vorhanden, evtl. plus organisatorische Studien).
- **Komplexität**: mittel
- **Kompetenz**: Schreibstil, Domänenwissen

### T-043  Tippfehler-Cluster im Verbund-Bereich (Bindestriche, "timelossDefinition", "Returnto Play")
- **Typ**: Stil/Mechanik
- **Ort**: `chapter2.tex:6, 8, 18, 20, 36, 42`
- **Befund**: Wiederholte fehlende Bindestrich-Ergänzung in deutschen Wortverbindungen: "Spiel und Trainingsbetriebs" (sollte "Spiel- und Trainingsbetriebs"), "Trainings oder Spielbetrieb" (`Trainings-`), "Trainings und Spielzeiten" (`Trainings-`), "Trainings und Wettkampfbelastung" (`Trainings-`), "Verletzungsverläufen und Rehabilitationsmaßnahmen" (vs. evtl. gewünscht). Plus zwei harte Tippfehler: `timelossDefinition` (sollte `time-loss-Definition`) und `Returnto Play` (Leerzeichen fehlt).
- **Behebung**: Pauschalprüfung; in Deutsch zusammengesetzte Substantive mit `und` oder `oder` brauchen Ergänzungsbindestrich.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-044  Erste Kapitel-Zeilen mit unsauberer Einrückung
- **Typ**: Stil/Mechanik
- **Ort**: `chapter2.tex:1–21`
- **Befund**: `\chapter`, `\label`, `\section` mit führenden 4 Spaces eingerückt — funktional egal, aber stilistisch inkonsistent zu den anderen Kapiteln (Kap. 1, 3 starten bündig).
- **Behebung**: Einrückung entfernen für stilistische Sauberkeit.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-045  Stakeholder-Section: Figure vor Erklärung, keine Verbindung Text↔Bild
- **Typ**: Struktur
- **Ort**: `chapter2.tex:53–60` (Figure) vs. `:62–72` (erklärender Text)
- **Befund**: Die Stakeholder-Figure (`fig:stakeholder`) steht VOR dem Text, der ihre Akteursgruppen beschreibt. Der Text verweist nicht explizit auf die Figure (kein "wie in Abbildung~\ref{fig:stakeholder} dargestellt"). Plus T-013 (`//Caption ist verweiß…` Kommentar).
- **Behebung**: Figure verschieben oder im Text auf sie referenzieren.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik, Schreibstil

### T-046  Tabelle Parametervergleich nennt 5 Quellen, Text führt nur 3 davon ein
- **Typ**: Konsistenz, Quelle
- **Ort**: `chapter2.tex:82–87` (Text), `:113` (Tabellenkopf)
- **Befund**: Text erwähnt "Die betrachteten Arbeiten \citep{Fuller2006, Clarsen2014, Bahr2020}" — drei Quellen. Die folgende Tabelle hat aber fünf Spalten: Fuller, Hägglund, Waldén, Bahr, Clarsen. Hägglund und Waldén werden im Text nicht eingeführt.
- **Behebung**: Quellenangabe im Text erweitern: `\citep{Fuller2006, Hagglund2005, Walden2023, Bahr2020, Clarsen2014}`. Auch ungenutzter Bib-Eintrag `Hagglund2005` (siehe T-006) wäre damit aufgenommen.
- **Komplexität**: klein
- **Kompetenz**: Domänenwissen, Schreibstil

### T-047  Verweis auf Anhang ohne `\ref{}`
- **Typ**: Cross-Ref
- **Ort**: `chapter2.tex:94`
- **Befund**: "Die vollständige Liste findet sich im Anhang." — kein `\ref{app:parameterliste}`, obwohl das Label im Appendix existiert.
- **Behebung**: `\ref{app:parameterliste}` ergänzen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

---

## G. Kapitel 3 — Medizinische Prozesse

### T-048  RTP-Akronym in eckigen Klammern eingeführt
- **Typ**: Terminologie (Stil)
- **Ort**: `chapter3.tex:145`
- **Befund**: "Der Return-to-Play-Prozess [RTP] ist von allen fünf Modulen am stärksten fußballspezifisch geprägt." Eckige Klammern für die Akronym-Einführung sind unüblich; Standard ist `(RTP)`.
- **Behebung**: Auf runde Klammern umstellen.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-049  Bindestrich-Inkonsistenz "RTP Prozess" vs. "RTP-Prozess"
- **Typ**: Terminologie
- **Ort**: `chapter3.tex:173, 179, 207, 218, 232` ("RTP Prozess", "RTP Phase", "RTP Kriterien")
- **Befund**: Im Deutschen verbindet sich ein Akronym mit einem Substantiv durch Bindestrich (`RTP-Prozess`). Kap. 3 hat mehrere Stellen ohne Bindestrich; ab Kap. 5 und 6 ist es korrekt.
- **Behebung**: Pauschalkorrektur in Kap. 3.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-050  "Wellness Parameter"/"Wellness Fragebögen" ohne Bindestrich
- **Typ**: Terminologie
- **Ort**: `chapter3.tex:207, 209, 211`
- **Befund**: Englisches Substantiv + deutsches Substantiv → braucht Bindestrich ("Wellness-Parameter").
- **Behebung**: Korrigieren, auch in Schreibvarianten in Kap. 8.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-051  Verifizieren: `Dixon2026` als Quelle
- **Typ**: Quelle
- **Ort**: `chapter3.tex:172` (`\citep{Dixon2026, McCall2019}`)
- **Befund**: Jahr "2026" — kann legitim sein (in press / forthcoming), kann aber auch ein Tippfehler für `Dixon2016` sein. Im `.bib`-File ist der Eintrag vorhanden; ich habe nicht geprüft, wie er aufgelöst wird.
- **Behebung**: Eintrag in `myBibliography.bib` prüfen; falls Tippfehler, korrigieren.
- **Komplexität**: klein
- **Kompetenz**: Literatur-Recherche (Verifikation)

### T-052  Überlastungs-probleme (Bindestrich mit Kleinschreibung)
- **Typ**: Stil/Mechanik
- **Ort**: `chapter3.tex:64`
- **Befund**: `Überlastungs-probleme` — falsche Bindestrich-Schreibweise. Entweder `Überlastungsprobleme` (zusammen) oder `Überlastungs-Probleme` (mit Groß).
- **Behebung**: Korrigieren.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

---

## H. Kapitel 4 — Methodik

### T-053  `\citep{Autor}` statt `\citet{Autor}` für inline-Autoren
- **Typ**: Stil/Mechanik (häufig)
- **Ort**: `chapter4.tex:55, 113, 114, 167, 215, 245, 248, 287, 309, 337, 387` — ca. 11 Stellen
- **Befund**: Stellen wie "\citep{Hevner2007} ordnet Design Science Research in drei …" geben im Druck `(Hevner, 2007)` mit Klammern, obwohl der Autor inline genannt sein soll — bei dem Konstrukt würde `\citet{Hevner2007}` "Hevner (2007) ordnet …" liefern, was die intendierte Form ist.
- **Behebung**: Pauschalprüfung `\citep` vs. `\citet`: wenn der Autor als grammatisches Subjekt fungiert, `\citet` nutzen.
- **Komplexität**: klein–mittel
- **Kompetenz**: LaTeX-Mechanik, Schreibstil

### T-054  Fehlender Leerzeichen nach Satzpunkt
- **Typ**: Stil/Mechanik
- **Ort**: `chapter4.tex:10` ("Fußball-MIS zu entwickeln.Dieses")
- **Befund**: Direkte Satz-Konkatenation ohne Leerzeichen.
- **Behebung**: Korrigieren.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-055  DSRM-Demonstrationsstufe 2 fehlt nach Doppelpunkt
- **Typ**: Inhaltslücke, Argumentation
- **Ort**: `chapter4.tex:140–147`
- **Befund**: "Diese Aktivität wird zweistufig realisiert: //Noch die verlaufslogik bauen In Kapitel~\ref{chap:modell} wird ein illustrativer Hamstring-Verlauf am Modell durchgespielt;" — nur die erste Stufe wird genannt, dann Semikolon, dann keine zweite. Methodisch heißt das: die Demonstration ist nicht vollständig dokumentiert.
- **Behebung**: Zweite Stufe ergänzen (vermutlich der Prototyp aus Kap. 8) und korrekt mit `\ref{}` verlinken.
- **Komplexität**: mittel
- **Kompetenz**: Methodik, Schreibstil

### T-056  Verifizieren: `microsoft2026azureboards` und `atlassian2026jirahierarchy`
- **Typ**: Quelle
- **Ort**: `chapter4.tex:337`
- **Befund**: Beide Quellen mit Jahr 2026. Plausibel als aktuelle Doku-Snapshots, aber Bib-Einträge sollten klar zeigen, dass es sich um Online-Quellen mit Zugriffsdatum handelt.
- **Behebung**: BibTeX-Einträge prüfen — `urldate`, `note = {Stand …}` etc.
- **Komplexität**: klein
- **Kompetenz**: Literatur-Recherche (Verifikation)

---

## I. Kapitel 5 — Anforderungen

### T-057  Anforderung B.3.2 — Grammar im "nicht … sondern müssen"-Konstrukt
- **Typ**: Schreibstil (Mikro)
- **Ort**: `chapter5.tex:202–204`
- **Befund**: "Rückkehrprozesse dürfen damit nicht als singuläre Entscheidung, sondern müssen als verlaufsbezogene Abfolge dokumentierbarer Zustandswechsel modelliert werden." — Vermischung "dürfen nicht" / "müssen als" liest sich gestelzt.
- **Behebung**: Umformulieren, z. B. "Rückkehrprozesse müssen als verlaufsbezogene Abfolge dokumentierbarer Zustandswechsel modelliert werden und nicht als singuläre Entscheidung."
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-058  Anforderungs-Übersicht fehlt — siehe T-038
- (Referenz, kein neuer Befund)

---

## J. Kapitel 6 — Datenmodell

### T-059  Anführungszeichen-Trennung in "Erfassungs\"-ereignisse"
- **Typ**: Stil/Mechanik
- **Ort**: `chapter6.tex:98–99`
- **Befund**: Konstrukt `Erfassungs"-ereignisse` — vermutlich gewollte Silbentrennung mit `"=` aus dem `babel`-Trennsatz, aber syntaktisch unsauber zusammengesetzt.
- **Behebung**: Korrekte `babel`-Trennung `"=` (= weicher Bindestrich) oder einfach `Erfassungsereignisse` ohne Trennung.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-060  Wellness-Verlauf nicht modelliert — bewusste Designentscheidung, Begründung knapp
- **Typ**: Argumentation
- **Ort**: `chapter6.tex:178–181`
- **Befund**: "Bewusst nicht modelliert wurde ein \textit{Wellness-Verlauf}: Wellness-Einträge bilden zwar eine Zeitreihe, sind jedoch nicht in Phasen oder Übergängen organisiert und benötigen daher keinen eigenen Verlaufsträger." — die Negativ-Entscheidung ist knapp begründet, aber B.5.2 (Kap. 5) und Coverage-Matrix in Kap. 8 (B.5.1, B.5.2 als E markiert) zeigen, dass das Thema später schwerer wiegt.
- **Behebung**: Begründung in Kap. 6 etwas ausführen, da B.5.x später als "E" (Schema-Erweiterung) markiert werden — Konsistenzcheck.
- **Komplexität**: klein
- **Kompetenz**: Modellierungs-Konsistenz, Schreibstil

### T-061  Konsistenz-Frage: Kernobjekt-Tabelle in Kap. 6 vs. Schema-Beschreibung in Kap. 8
- **Typ**: Konsistenz Modell↔Schema (groß)
- **Ort**: `chapter6.tex:185–303` ↔ `chapter8.tex:54–328`
- **Befund**: T-018 hat diese Doppelung schon markiert. Eigene Beobachtung: Kap. 6 listet z. B. "Diagnose, Befund, Maßnahme, Messung / Test, Medikation, Impfung, Wellness-Eintrag" mit Funktion/Beziehung/Merkmale. Kap. 8 nimmt dieselben Objekte und beschreibt sie nochmal als `injury`, `condition`, `finding`, `diagnosis`, `measurement` etc. mit zusätzlichen Implementierungsdetails. Die Bezeichnungen sind teils anders (Kap. 6: "Diagnose"; Kap. 8: `injury`+`condition`+`diagnosis` parallel). Leser:in vermisst eine klare Brücke.
- **Behebung**: Entweder Mapping-Tabelle "Kernobjekt aus Kap. 6 ↔ Schema-Tabelle in Kap. 8" einfügen, oder Kap. 6 als rein konzeptionell halten und Implementierungsbezug konsequent erst in Kap. 8 einführen.
- **Komplexität**: mittel–groß
- **Kompetenz**: Modellierungs-Konsistenz, Schreibstil

---

## K. Kapitel 7 — Architektur-Voraussetzungen

### T-062  Tippfehler "zugrundeliegende Diagnosen"
- **Typ**: Stil/Mechanik
- **Ort**: `chapter7.tex:46`
- **Befund**: "nicht aber die zugrundeliegende Diagnosen" — Genus/Numerus-Inkongruenz. Sollte "zugrundeliegenden Diagnosen".
- **Behebung**: Korrigieren.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-063  "Mental Health Problem" englisch in deutschem Satz
- **Typ**: Terminologie
- **Ort**: `chapter7.tex:88`
- **Befund**: "Jede Abfrage auf Diagnose, Befund, Mental Health Problem oder Wellness" — englischer Begriff mitten in deutscher Aufzählung. Inkonsistent zu "Mentales Gesundheitsproblem" / "mentale Gesundheit" in Kap. 3 und Kap. 6.
- **Behebung**: Ersetzen durch "mentales Gesundheitsproblem" oder analog.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-064  Berechtigungsmatrix-Vorgespräch sehr lang
- **Typ**: Schreibstil
- **Ort**: `chapter7.tex:46`
- **Befund**: Ein einziger Absatz von 19 Zeilen erklärt die Berechtigungsmatrix vor der Tabelle (Legende: L, E, B, L*, Rollen, Inhaltsbereiche). Dichte ist hoch, Layoutpraxis empfiehlt Legende als kompakte Liste unter der Tabelle.
- **Behebung**: Vorgespräch kürzen, Legende unter der Tabelle führen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Schreibstil

---

## L. Kapitel 8 — Ergebnis

### T-065  Punkt-Komma-Typo `im Schema ab.,`
- **Typ**: Stil/Mechanik
- **Ort**: `chapter8.tex:88`
- **Befund**: Satzende mit Punkt und überflüssigem Komma.
- **Behebung**: Komma entfernen.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-066  Zwei Blöcke alter Kommentar-Headers mit obsoletem Abschnittsschema (7.3, 7.4)
- **Typ**: Stil/Mechanik
- **Ort**: `chapter8.tex:332–369, 824–834`
- **Befund**: Zwei (!) Block-Kommentare "Abschnitt 7.3: Ruleset" — einer dupliziert — und ein "Abschnitt 7.4: Standardisierung" verwenden die alte Nummerierung, als das Ergebnis-Kapitel noch Kap. 7 war.
- **Behebung**: Doppelten Block löschen, Nummerierung aktualisieren oder ganz weglassen.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-067  Übergangssatz vor Gesamtschema-Subsection ist ein Halbsatz
- **Typ**: Stil
- **Ort**: `chapter8.tex:316–317`
- **Befund**: "Zur vollständigen Übersicht, das ganze Schema:" gefolgt direkt von `\subsection{Gesamtschema}`. Liest sich abgebrochen.
- **Behebung**: Satz ausformulieren oder weglassen.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-068  Tippfehler `diagnoisiert`, `autoamtisch` im Prototyp-Einstieg
- **Typ**: Stil/Mechanik (in T-023 mit-erfasst, hier explizit)
- **Ort**: `chapter8.tex:1154`
- **Befund**: Im Author-TODO-Block: "wird diagnoisiert -> RTP autoamtisch + guide".
- **Behebung**: Mit T-023 zusammen behoben.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-069  Standards-Reflexion: mCODE als Vorbild gut etabliert, aber Profil-Skizze sehr abstrakt
- **Typ**: Argumentation
- **Ort**: `chapter8.tex:966–1073`
- **Befund**: Die Argumentation "mCODE für die Onkologie → analog sportmed-Profil" ist tragfähig, aber das Profil-Listing (`lst:sportmed-profil`) ist eine vereinfachte StructureDefinition in YAML, keine echte FHIR-StructureDefinition. Kap. 8 schließt mit "Anspruch und Grenze" und benennt das, was gut ist. Verbesserungsfrage: könnte die Argumentation an mCODE noch ein, zwei konkrete Übertragungs-Punkte verdichten?
- **Behebung**: Optional — mCODE-Analogie an einer Stelle konkret verzahnen ("In mCODE wird X über Y abgebildet, analog hier Z über W").
- **Komplexität**: mittel
- **Kompetenz**: Domänenwissen Med. Informatik

---

## M. Kapitel 9 — Diskussion und Ausblick

### T-070  ACL-RSI / TSK-11 ohne Einführung und ohne Quelle
- **Typ**: Quelle, Terminologie
- **Ort**: `chapter9.tex:127`
- **Befund**: "Instrumente wie ACL-RSI oder TSK-11 sind als Datenfelder vorgesehen" — beide Akronyme tauchen nirgends vorher auf und haben keine Zitation. Plus die Aussage "sind als Datenfelder vorgesehen" ist im Schema (Kap. 8) so nicht explizit belegbar.
- **Behebung**: Akronyme einführen und belegen, **oder** Aussage abschwächen ("Psychometrische Instrumente wie ACL-RSI \citep{...} sind in der Wellness-Sektion vorgesehen, jedoch nicht durchgängig modelliert.").
- **Komplexität**: klein–mittel
- **Kompetenz**: Domänenwissen, Literatur

### T-071  Diskussion → Limitationen — Übergang ist ein Halbsatz
- **Typ**: Schreibstil
- **Ort**: `chapter9.tex:99–103`
- **Befund**: "Mehrere Punkte der Diskussion sind im engeren Sinn Grenzen der Arbeit, andere kommen hinzu." — knapper Auftakt für die Limitations-Section, klingt wie Notiz.
- **Behebung**: Auftakt-Absatz ausformulieren.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

---

## N. Anhang & Bibliografie

### T-072  Appendix beginnt mit `\section{}` ohne `\chapter{}`-Wrapper
- **Typ**: Struktur, LaTeX-Mechanik
- **Ort**: `appendix1.tex:1`
- **Befund**: `appendix1.tex` startet mit `\section{Vollständige Liste extrahierter Parameter}`. Nach `\appendix` in `thesis.tex` würde man üblicherweise einen `\chapter{}` erwarten, der dann den Anhang-Kapitelbuchstaben (A) bekommt. Mit nur `\section` wird der Anhang vermutlich an die letzte Kapitelnummerierung gehängt — Verifizieren beim nächsten Build.
- **Behebung**: `\chapter{Anhang: Vollständige Parameterliste}` als Wrapper, darunter die `\subsection{}`-Studien.
- **Komplexität**: klein
- **Kompetenz**: LaTeX-Mechanik

### T-073  Studien-Header im Anhang ohne BibTeX-Zitation
- **Typ**: Stil/Quelle
- **Ort**: `appendix1.tex:9, 31, 47, 70, 99`
- **Befund**: Subsections heißen "Fuller et al. (2006)", "Hägglund et al. (2005)" etc. ohne `\citep{}`. Quellenangaben werden im Text auf den Haupttext zurückgegeben (`Fuller2006`, `Bahr2020`, …), im Anhang aber nicht.
- **Behebung**: `\subsection{Fuller et al. (2006) \citep{Fuller2006}}` o. ä. — wertet den Anhang als belastbare Quelle auf.
- **Komplexität**: klein
- **Kompetenz**: Literatur-Recherche, LaTeX-Mechanik

---

## O. Terminologie-Cluster (Doppelarbeit zur Vereinheitlichung)

### T-074  `time loss` / `time-loss` / `timelossDefinition`
- **Typ**: Terminologie
- **Ort**: `chapter2.tex:8, 18`, `appendix1.tex:60, 76, 87`
- **Befund**: Vier verschiedene Schreibweisen für denselben sportmedizinischen Fachbegriff.
- **Behebung**: Auf eine Schreibweise vereinheitlichen — gängig ist im englischen Original `time-loss`, oder konsequent in italics `\textit{time loss}`.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-075  `SNOMED` vs. `SNOMED CT`
- **Typ**: Terminologie, Standard
- **Ort**: querbeet, 16× "SNOMED", 14× "SNOMED CT"
- **Befund**: Beide Schreibweisen kommen vor. Im engeren Sinn ist "SNOMED" ohne `CT` veraltet; das aktuelle Codesystem heißt SNOMED CT (ehemals SNOMED Clinical Terms).
- **Behebung**: Pauschal auf "SNOMED CT" — bis auf wenige Stellen, wo nur die Organisation SNOMED International gemeint ist.
- **Komplexität**: klein
- **Kompetenz**: Domänenwissen Med. Informatik

### T-076  `Ruleset` / `ruleset`
- **Typ**: Terminologie
- **Ort**: querbeet, 37× "Ruleset", 5× "ruleset"
- **Befund**: Im Deutschen wird "Ruleset" mehrheitlich groß geschrieben (als Substantiv). Fünf Kleinschreibungen sind vermutlich Editing-Reste.
- **Behebung**: Auf "Ruleset" vereinheitlichen.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

### T-077  `ICD11` / `ICD-11` / `ICD-10/11`
- **Typ**: Terminologie
- **Ort**: `chapter3.tex:97` ("ICD10 beziehungsweise ICD11"), andernorts "ICD-10/11", "ICD-11"
- **Befund**: Drei Schreibweisen. Korrekt ist "ICD-10" und "ICD-11" mit Bindestrich.
- **Behebung**: Pauschalkorrektur.
- **Komplexität**: klein
- **Kompetenz**: Schreibstil

---

## P. Methodische Befunde

### T-078  Implizite Annahme: Hevner-Bezugsrahmen + Peffers-Vorgehensmodell als Tandem
- **Typ**: Methodik (positiv, nur Verifizieren)
- **Ort**: `chapter4.tex:52–166`
- **Befund**: Die Kombination Hevner 2007 (Drei Zyklen) + Peffers 2007 (DSRM-Prozessmodell) wird sauber begründet. Hevner steht für die statische Verortung, Peffers für die dynamische Aktivitätenfolge. Das Mapping in Tabelle `tab:methodik:mapping` ist tragfähig. Einziger Schwachpunkt: Die Bewertung gemäß Venable 2016 FEDS (siehe `sec:methodik:evaluation`) wäre noch klarer, wenn pro Evaluations-Bestandteil das FEDS-Quadrant explizit benannt würde (eines schon: "Technical Risk and Efficacy").
- **Behebung**: Optional verdichten — jedes der drei Eval-Bausteine einem FEDS-Quadranten zuordnen.
- **Komplexität**: klein–mittel
- **Kompetenz**: Methodik

### T-079  "Exaptation"-Argument trägt — aber Bezug auf die Wirtschaftsinformatik-Reife unsicher
- **Typ**: Argumentation, Methodik
- **Ort**: `chapter4.tex:330–351`
- **Befund**: "Die vorliegende Arbeit ist im Quadranten \emph{Exaptation} einzuordnen. Die eingesetzten Lösungsbausteine sind reif: das EHR-System-Funktionsmodell, die Standards der medizinischen Informatik wie HL7 FHIR und openEHR sowie die in der Software-Architektur etablierten Hierarchie-Pattern, die etwa in Werkzeugen wie Azure Boards oder Jira als Konstruktionsprinzip eingesetzt werden." — Der Sprung von "EHR-System-Funktionsmodell" + "FHIR" + "openEHR" zu "Hierarchie-Pattern in Azure Boards / Jira" hängt etwas in der Luft. openEHR wird im Methodikkapitel als Wissensbasis-Quelle genannt, aber **im Rest der Arbeit kaum eingesetzt** (Kap. 8 erwähnt openEHR nicht; das Profil setzt auf FHIR R4 + IPS auf).
- **Behebung**: openEHR-Bezug entweder im Ergebnis-Teil belegen (warum wurde es nicht aufgegriffen?) oder hier zurückstellen.
- **Komplexität**: mittel
- **Kompetenz**: Methodik, Domänenwissen

---

# Zusammenfassung

## Typ-Verteilung

| Typ | Anzahl | % |
|---|---|---|
| Stil/Mechanik (LaTeX, Tippfehler) | 24 | 30 % |
| Inline-TODO (Author-Notizen im Body) | 12 | 15 % |
| Cross-Ref (broken / verfremdet / fehlend) | 11 | 14 % |
| Terminologie / Akronym-Schreibweise | 8 | 10 % |
| Inhaltslücke / Argumentation | 7 | 9 % |
| Konsistenz Modell↔Schema↔Anforderungen | 6 | 8 % |
| Struktur (Kapitelschnitt, Reihenfolge) | 5 | 6 % |
| Quelle (Beleg fehlt / Eintrag verifizieren) | 4 | 5 % |
| Platzhalter / Template-Rest | 3 | 4 % |
| Methodik | 2 | 3 % |
| **Summe** | **79** | |

(Mehrfachzählung möglich, weil manche Items mehrere Typen tragen — die Tabelle zählt das Hauptmerkmal.)

## Hotspots pro Kapitel

- **Kapitel 8 (Ergebnis)** — größtes Kapitel mit den meisten Items (Schema-Kapitel, Coverage-Matrix, Prototyp-Section, Standardisierung). Etwa 18 Items. Die schwersten: T-007/T-008/T-009 (Bildnamen), T-018 (Doppelung zu Kap. 6), T-023 (Prototyp-Einstieg), T-036/T-037 (32-vs-31, Status-Summen).
- **`thesis.tex` + `abstract.tex`** — viel Template-Rest. T-001 (Titel), T-002 (Dedication), T-003 (Abstract). Niedrig komplex, aber blockierend für jede Druckversion.
- **Kapitel 6 (Datenmodell)** — vier inline-TODOs (T-018, T-019, T-020, T-021/T-022) plus zentrale Konsistenzfrage T-061 mit Kap. 8.
- **Kapitel 4 (Methodik)** — überraschend viele Mikro-Items (Citation-Stil T-053, broken/falsche Refs T-027/T-028, unvollständiger Eval-Satz T-055).
- **Kapitel 9 (Diskussion)** — Author-TODO-Block am Ende (T-024) und Verweis auf nicht-existentes "Evaluations-Kapitel" (T-030/T-039).

## Überraschungen / Beobachtungen

1. **Kapitel 7 ist nicht das vermutete schwache Glied.** Beim ersten Größenvergleich (119 Zeilen) hatte ich es als Template-Verdacht eingestuft. Tatsächlich ist es ein knapp, aber sauber argumentierter Architektur-Hand-out. Wenige Items.
2. **Die Coverage-Matrix-Konsistenz (T-036, T-037) ist die einzige sachliche Diskrepanz mit direkter Auswirkung auf die Verteidigung.** "32 vs. 31 Anforderungen" und die Statussummen, die in der Matrix nicht aufgehen, sind sofort prüfbar und müssen vor Abgabe stimmen.
3. **Es gibt eine echte Struktur-Frage** (T-039 / T-030 / T-040): Soll Evaluation als eigenes Kapitel/Section in Kap. 9 stehen, oder bleibt sie als "Anforderungsabdeckung" in Kap. 8? Davon hängen mehrere Cross-Refs, das Einleitungs-Versprechen und das Methodik-Mapping ab. **Das ist die wichtigste Bot-übergreifende Entscheidung** und sollte vor Phase 2 mit Chris geklärt werden.
4. **Inline-TODOs im Body** (T-013 bis T-024, T-068) sind die größte unmittelbare PDF-Gefahr. 12 Stellen würden in der nächsten Compile-Version sichtbar — auch ohne irgendeine Inhaltsarbeit könnten die in einem "Strukturschicht-Cleanup-Bot" alle auf einmal abgearbeitet werden.
5. **22 ungenutzte BibTeX-Einträge** (T-006) lassen vermuten, dass es mindestens zwei "Generationen" von Literatur gibt: ältere Belege, die mit Umstrukturierungen weggefallen sind, und Schlüssel-Studien, die noch eingebunden werden sollen. Eine systematische Bib-Triage hat eigenständigen Wert.
6. **openEHR wird einmal als Wissensbasis genannt** (T-079), spielt aber im Schema- und Standard-Teil keine Rolle. Mögliche methodische Schwäche, die im Diskussionsteil aufgegriffen werden müsste.
7. **ICPC-2 taucht spät und unvermittelt auf** (T-041). Erste Erwähnung in Kap. 7, dann in Kap. 8 als dritte Diagnose-Codierung neben ICD-10/11. Wenn ICPC-2 ein bewusster Bestandteil der Standardisierungsstrategie ist, muss es in Kap. 1 / Kap. 5 mit eingeführt werden.

## Offene Fragen an Chris (Innensicht) — Stand nach Klärungs-Runde

| Frage | Item | Antwort von Chris |
|---|---|---|
| Status der "Evaluation" | T-039 | **Eigene Evaluation gemäß DSR muss geschrieben werden** — bezogen auf den Prototyp. → siehe T-080 |
| Betreuer-Kommentare | — | Bewusst auslassen (Versionen veraltet). |
| Kap. 6 ↔ Kap. 8 Doppelung | T-018/T-061 | **Offen** — vom Modellierungs-Bot zu entscheiden. |
| `Dixon2026` | T-051 | **Legitim** (PDF nachgereicht: Dixon, Alexander, Harper 2026, IJSSC). Siehe T-082 zur Aufwertung. |
| ICPC-2 | T-041 | **Bewusst dabei** (deckt hausärztlichen Bereich ab). Konsistenz-Forderung: alle Codestandards gleich einführen. → T-083 |
| openEHR | T-079 | **Unsicher** — Bot soll prüfen, ob Mehrwert generierbar ist; sonst zurückstellen. |
| Anzahl Anforderungen | T-036 | "Anscheinend" eine fehlt — Bot muss verifizieren. |
| Fazit-Section | T-040 | **Schreiben.** → T-081 |

---

# Ergänzungen aus der Klärungs-Runde

## T-080  Evaluation des Artefakts (laut DSR) als eigener Block fehlt
- **Typ**: Inhaltslücke, Methodik, Struktur (groß)
- **Ort**: aktuell verstreut: `chapter8.tex:1093+` (Coverage-Matrix als de-facto-Eval), `chapter4.tex:242–299` (Eval-Strategie methodisch festgelegt)
- **Befund**: Methodik (Abschnitt `sec:methodik:evaluation`) hat dreistufige Eval definiert: Anforderungs-Walkthrough, Illustrative Demonstration (Hamstring), prototypische Umsetzung. Nur Bestandteil 1 (Coverage-Matrix) ist im Ergebnis sichtbar, und auch der ist nicht als "Evaluation" deklariert, sondern als "Anforderungsabdeckung" mitten in Kap. 8. Eine zusammenhängende Eval-Sektion mit den drei Bestandteilen und einer reflektierten Bewertung des Artefakts gegen die DSR-Kriterien fehlt.
- **Behebung**: Eigene Section `\section{Evaluation}` (vermutlich als 9.1 vor Diskussion, oder als eigenes Kap. 9 mit Verschiebung der Diskussion nach 10) anlegen. Inhaltlich drei Bestandteile aus `sec:methodik:evaluation` durchgehen, jeden mit Ergebnis und Reflexion. Coverage-Matrix kann inhaltlich aus Kap. 8 referenziert oder verschoben werden.
- **Komplexität**: **groß**
- **Kompetenz**: Methodik, Schreibstil, Modellierungs-Konsistenz

## T-081  Fazit-Section fehlt
- **Typ**: Inhaltslücke, Struktur
- **Ort**: `chapter1.tex:184–186` (versprochen) ↔ `chapter9.tex` (fehlt)
- **Befund**: Einleitung verspricht ein Fazit als Abschluss. Kap. 9 endet mit "Ausblick" und einem Author-TODO-Block (T-024); ein konsolidierender Schluss-Absatz fehlt.
- **Behebung**: `\section{Fazit}` an das Ende von Kap. 9 (oder als Kap. 10) ergänzen. Inhaltlich: kompakter Rückblick auf Problem, Konstruktion, Beitrag, Anschlussforschung.
- **Komplexität**: klein–mittel
- **Kompetenz**: Schreibstil

## T-082  Dixon et al. 2026 systematisch einbinden
- **Typ**: Quelle (Aufwertung), Argumentation
- **Ort**: aktuell nur 1 Vorkommen — `chapter3.tex:172` (`\citep{Dixon2026, McCall2019}`)
- **Befund**: Verifiziert: Dixon, Alexander, Harper (2026) — *Evaluating rehabilitation and return to play procedures in male professional football: A narrative review*, International Journal of Sports Science & Coaching. Hoch relevante Quelle in mehreren Bereichen der Arbeit, aktuell nur ein einziges Mal zitiert:
  - **Tabelle 1 (Phasen-Definitionen)** liefert konsolidierte Definitionen von Return to Participation, RTS, RTT (inkl. Subphasen Partial Team Interaction, Team Interaction, Non-contact Modification, Contact Modification, Full Integration), RTP und RTPerf. Direkt einsetzbar in **Kap. 3 (`sec:rtp`)** als Ergänzung/Aufwertung der aktuellen RTP-Definition.
  - **Tabelle 2 (Aetiological Models)** überblickt Ettema 1973, van Mechelen 1987, Meeuwisse 2007, Bittencourt 2016, Windt/Gabbett 2017, O'Brien 2019, Kalkhoven 2020, Liveris 2025 — als kompakter Aufhänger für **Kap. 2** im Verletzungsmodell-Kontext.
  - **Tabelle 3 (Decision-Making Frameworks)** und Sektion "Shared decision-making" — tragend für **Kap. 5 (B.4.x)** und **Kap. 8 Ruleset (`sec:rs-aufgabe`, `sec:rs-adressaten`)**.
  - **Criterion-Based decision-making**: paradigm shift mit Belegen, dass kriterienbasierte RTP reinjury-Rate senkt — direkt anschlussfähig an Chris' **Ruleset (validierte Schicht)** und an **Kap. 9 (Diskussion)**.
- **Behebung**: Quelle an mindestens 4 Stellen einbauen: Kap. 3 RTP-Definitionen, Kap. 8 Ruleset validierte Schicht (als Beispieleintrag in Tabelle `tab:rs-layer`), Kap. 8 Ruleset Adressaten-Section, Kap. 9 Diskussion (Shared decision-making, MDT-Dynamik).
- **Komplexität**: mittel
- **Kompetenz**: Literatur-Auswertung, Schreibstil, Domänenwissen

## T-083  Codestandards einheitlich einführen (ICPC-2 explizit dazu)
- **Typ**: Standard, Terminologie, Konsistenz
- **Ort**: Übergreifend — `chapter1.tex:60` (Einführungs-Aufzählung), `chapter5.tex` (Anforderungs-Kontext), `chapter7.tex:99` (Architektur), `chapter8.tex:117, 869, 884` (Schema/Standards)
- **Befund**: ICPC-2 (International Classification of Primary Care, 2. Auflage — hausärztlicher Bereich) ist als drittes Diagnose-Codesystem **bewusst gesetzt**, aber erst ab Kap. 7 sichtbar. Die Aufzählung der etablierten Codesysteme in Kap. 1 (ICD, SNOMED CT, LOINC, ATC) muss um ICPC-2 erweitert werden. Forderung von Chris: alle Codestandards (ICD-10, ICD-11, ICPC-2, SNOMED CT, LOINC, ATC, UCUM) gleich behandeln — also entweder alle in Kap. 1 nennen und in Kap. 5 als Anforderung verankern, oder einheitlich erst in Kap. 7/8 einführen.
- **Behebung**: Konsistente Standards-Aufzählung in Kap. 1, Kap. 5 (Anforderungen) und Kap. 7/8 (Anwendung). UCUM (in Kap. 8 für Einheiten genutzt) braucht ggf. ebenfalls eine kurze Einführung. Begründungssatz für ICPC-2 ("hausärztlicher Bereich, ergänzt klinische ICD-Codierung") spätestens in Kap. 5 oder Kap. 8 `sec:std-anwendung`.
- **Komplexität**: mittel
- **Kompetenz**: Domänenwissen Med. Informatik, Schreibstil

## T-084  openEHR-Bezug klären (relevant oder rausnehmen?)
- **Typ**: Methodik, Standard
- **Ort**: `chapter1.tex:118`, `chapter4.tex:83`, `chapter4.tex:333`, an keiner Stelle danach
- **Befund**: openEHR wird in Einleitung und Methodik mehrfach als Element der Wissensbasis genannt, taucht in Kap. 5–9 nicht mehr auf. FHIR R4 + IPS hingegen ist im Standards-Teil (Kap. 8) systematisch behandelt. Diskrepanz: gleichberechtigte Methodik-Erwähnung vs. praktische Marginalisierung im Ergebnis.
- **Behebung**: Drei Optionen — (A) openEHR im Standards-Teil als zweite Modellierungs-Alternative kurz behandeln und begründen, warum FHIR+IPS gewählt wurde; (B) openEHR aus Einleitung und Methodik streichen, wenn keine Auseinandersetzung erfolgt; (C) im Diskussionsteil als alternative Architektur kurz aufgreifen. Chris' Anmerkung: unsicher, ob Mehrwert generiert wird. Entscheidung mit dem Standards-Bot.
- **Komplexität**: klein–mittel
- **Kompetenz**: Domänenwissen Med. Informatik, Methodik

## T-085  Anforderungsanzahl: 32. Anforderung suchen
- **Typ**: Konsistenz (Verifikation)
- **Ort**: Kap. 5 (Quelle), Kap. 8 (Coverage)
- **Befund**: Chris bestätigt: "anscheinend" fehlt eine Anforderung. Bot muss in Kap. 5 systematisch suchen, ob z. B. eine versteckte Anforderung im rechtlichen Teil (C-Block) oder im EHR-Funktionsmodell (A-Block) übersehen wurde. Alternativ kann Kap. 8 auf 31 korrigiert werden.
- **Behebung**: Cross-Check der Coverage-Matrix-Zeilen gegen Kap.-5-`\paragraph{Anforderung X.Y.Z}`-Header. Inkonsistenz beseitigen.
- **Komplexität**: klein
- **Kompetenz**: Modellierungs-Konsistenz
