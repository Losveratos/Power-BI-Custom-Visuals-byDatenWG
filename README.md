# Power BI Custom Visuals · byDatenWG

Fertige `.pbiviz`-Pakete zum direkten Import in Power BI — zum einfachen Teilen.
Quellcode, Doku und Changelogs liegen in den jeweiligen Entwicklungs-Repos;
hier liegt immer die **aktuelle finale Version** jedes Visuals.

## Visuals

| Visual | Version | Stand | Was es kann |
| --- | --- | --- | --- |
| [ChartKitchen byDatenWG](chartkitchen/) | 1.55.0.0 | 21.11.2026 | IBCS-Komplettpaket in einem Visual: 14 Chart-Modi inkl. Scatter/Bubble und Bestand & Fluss (Säulen, Balken, Linien, Waterfall/GuV-Brücke, GuV-Statement, IBCS-Tabelle & Matrix, Pareto, KPI-Kacheln u. v. m.), Szenario-Notation AC/PY/PL/FC, Δ-Panels, Small Multiples, In-Chart-Buttons, Kommentare, Dark Mode (Auto/Hell/Dunkel) inkl. dunklem Tooltip, eigener Leer-Zustands-Text, IBCS-Achsenschnitt im Wasserfall per Button, Cross-Interaktion immer als Filter, KPI-Karten mit Trend-Sparklines/-Säulen, Brücken-Ausrichtung wählbar, Auto-Aufklappen der Hierarchie, Scatter-Ausbau 1.48 (SM-Kacheln, Gruppen-Färbung, PY→AC-Pfeile, Trend+R², Log-Skala, Rechteck-Auswahl, Punktformen, Min/Max, Größen-Legende, Play-Modus), 1.49: IBCS-Vorlagen C01–C13 als Presets, Daten-Nachladen bis 30k Zeilen, Lesezeichen-Wiederherstellung, Feld-Intro, echter Hochkontrast, 1.50: Start-Hub (Tour, Template-Galerie mit Vorschauen, Demo, Feld-Intro), 4 Sprachen, 1.52: IBCS-Skalierung als Standard (Δ in Basisskala, markierte Lupe, Breiten 2/3, höchstens 3 Ziffern, gleiche Skala über Karten und Small Multiples, Brückenanker mit Bruchzeichen, Einheit nur im Titel, Bedienmenü ☰), 1.54: Vorlagen C14–C19 (Rangfolgen gegen Plan, Jahressäule mit eigener Skala, Kategorie-Brücke waagerecht, Abweichungs-Scatter), Sortierung nach \|Δ\|, Δ, Δ % oder AC mit fester Rest-Zeile, Szenario-Notation im Stapel, Ellipsen-Hervorhebung. Überblick mit Use Cases als PDF: [DE](https://github.com/Losveratos/PowerBI-Kitchen-/blob/main/chartkitchen-byDatenWG.pdf) · [EN](https://github.com/Losveratos/PowerBI-Kitchen-/blob/main/chartkitchen-byDatenWG_en.pdf) |
| [P&L Statement byDatenWG](pnl-statement/) | 1.8.3.0 | 22.11.2026 | IBCS-GuV/P&L-Statement: unbalancierte Konten-Hierarchie (Parent-Child) aus einer Dimensionstabelle, Zwischensummen- und Formelzeilen (EBITDA, Margen), Vorzeichenkonventionen mit Varianz-Invert für Kostenzeilen, Szenarien AC/PY/PL/FC mit Δ-Balken und Δ%-Pins gegen eine wählbare Referenz, persistiertes Auf-/Zuklappen, k/m-Skalierung, 3-zeiliger IBCS-Titelblock, Treiberbaum mit Tidy-Tree-Layout und Kachel-Zoom, periodengerechte YTD, Selektion/Cross-Filtering + natives Kontextmenü (Drillthrough-Einstieg), ab 1.0: Mega-Table mit IBCS-Templates T01–T04 + 12A als Presets (Varianzspalten, Zellbalken/Pins, integrierter Wasserfall, Wert-Kaskaden, Monat/_YTD-Blöcke, Schwellen-Fußzeile), 4 Sprachen, Smart-Start-Demo, Dark Mode; 1.1: komplette IBCS-Template-Serie inkl. 12G/12H, Tooltips, Σ-treue Rundung, Klammern-Negativ, Hausbegriffe, Filter-Fußzeile, Hervorheben/Wesentlichkeit, Leser-Szenario-Buttons, Skalen-Sync, Tastatur, Virtualisierung; 1.3: Start-Hub (Tour, Template-Galerie T01A–12H mit Vorschauen, ☰-Overlay, ↺ Zum Template zurück); 1.5: IBCS-Skalierung als Standard (eine Skala über alle Blöcke, Ausreißerzone mit Bruchzeichen, Skalenhinweis ×n nur für Δ gegen Kaskade, feste Skala über Reiter), einklappbare Bedienleisten, Margen in pp, Fußnoten mehrspaltig; 1.6: Sankey als fünfte Ansicht, Ansichten je Bericht anbieten; 1.7: Bestand & Fluss mit Bilanz (T05A) und Cashflow (T05B), ⚡ Nur Ausnahmen, ganze Kachel nutzen, Toolbar-Farben, Cross-Highlight im Sankey; 1.7.1: Kachel-Zoom maßstabsgetreu (eigene Abweichungszone mit Skalierungshinweis), Bestände in der Kachel als Stände, Ist = 0 in ungebuchten Monaten verdeckt den Forecast nicht mehr. 1.8: Templates T01C, T01D, T02D und ROI-Baum 11A, Gesamtzeile über mehrere Wurzeln, Sortierung nach Δ%, KPI-Format Faktor/Betrag, Jahre als Periode, Blattnotation (pp oder %p, Δ%-Dezimalen wie im Blatt). 1.8.1: ROI-Baum wie im Blatt 11A (Division als „:“, Nettoumsatz als eine Karte). 1.8.2: Ellipse um die Δ-Zahl hervorgehobener Zeilen (12G/12H), relative Änderung der Margen (T03), Margen-Δ an der Achse abschaltbar (T04), Hervorhebung aus anderen Visuals rund doppelt so schnell, Sicherheits-Audit ohne Auffälligkeiten. 1.8.3: Notation wie im Referenzblatt für 11A, 12G und 12H (Köpfe YTD/Jahr, PL 2026, Margenwerte in der Wertkaskade, ROI-Baum mit Trennlinie Ist/Plan und Blattfarben). Überblick als PDF: [DE](https://github.com/Losveratos/PowerBI-Kitchen-/blob/main/pnl-statement-byDatenWG.pdf) · [EN](https://github.com/Losveratos/PowerBI-Kitchen-/blob/main/pnl-statement-byDatenWG_en.pdf) |
| [DataKitchen Gantt](gantt/) | 1.15.0.0 | 23.10.2026 | Projektplan-Gantt: mehrstufige Hierarchie (Projekt + bis zu 5 Klappebenen, 30.000 Zeilen virtualisiert), Basisplan Plan vs. Ist mit Δ-Spalte und Verzugs-Markierung, Meilensteinübersicht auf der Projektzeile, Statusdatum-Linie, Zeitachsen-Zoom Tage bis Jahre (Ansichts-Zustand inkl. Klapp-Status bleibt beim Schließen erhalten), eigener Leer-Zustands-Text, dunkler Tooltip im Dunkel-Theme, MS-Project-Export-tauglich, Gruppenzeile überall klickbar (auch bei skaliertem Visual) |
| [Wärmestreifen 3D](warming-stripes-3d/) | 1.5.0.0 | 30.07.2026 | 3D-Wärmestreifen (X = Zeit, Z = Ort, Y = Abweichung): vier Darstellungsformen (Säulenfeld, Relief, Bänder, klassische Streifen-Tafeln), kuratierte Kameraperspektiven, Orbit-Steuerung, Aufbau-Animation, dynamische Referenzperiode, Glättung und Sortierung — inkl. Tooltips und Cross-Filtering |

## Installation

1. Gewünschte `.pbiviz`-Datei aus dem jeweiligen Ordner herunterladen
   (Datei anklicken → „Download raw file").
2. In Power BI Desktop: **Visualisierungen → „…" → Visual aus einer Datei importieren**.
3. Datei auswählen — fertig. Ein bestehendes Visual gleicher Herkunft wird
   beim Import automatisch auf die neue Version aktualisiert (gleiche GUID).

> Hinweis: Beim Import erscheint der übliche Power-BI-Warnhinweis für
> benutzerdefinierte Visuals. Alle Visuals hier sind quelloffen (MIT),
> telefonieren nicht nach Hause und speichern keine Daten außerhalb des Berichts.

## Kontakt

Michael Tenner · [Daten-WG](https://www.youtube.com/@Daten-WG) ·
michael.tenner84@gmail.com

Lizenz: [MIT](LICENSE)
