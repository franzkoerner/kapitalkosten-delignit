# Kapitalkostenberechnung der Delignit AG

Seminararbeit zur Vorbereitung der Bachelorarbeit an der Martin-Luther-Universität Halle-Wittenberg (2026).

Die Arbeit ermittelt die Eigen- und Fremdkapitalkosten der Delignit AG zum Stichtag 01.01.2026 als Grundlage für eine DCF-Bewertung. Da die Aktie wenig liquide ist, wird das Beta über eine Vergleichsgruppe börsennotierter Unternehmen geschätzt.

Die Arbeit als PDF: [Delignit_AG_Bewertung.pdf](Delignit_AG_Bewertung.pdf)

## Ergebnisse

Der risikolose Zins liegt bei 3,25 %, die Fremdkapitalkosten bei 3,65 % und die Eigenkapitalkosten bei 7,13 % (Marktrisikoprämie 5,08 %). In der Sensitivitätsanalyse haben die Annahmen zur Marktrisikoprämie den größten Einfluss (6,86 % bis 10,93 %). Mit einer Size-Prämie für Micro-Caps steigen die Eigenkapitalkosten auf bis zu 11,13 %.

![Eigenkapitalkosten nach Marktrisikoprämie und Beta-Szenario](https://franzkoerner.com/projekte/kapitalkosten-delignit/matrix-eigenkapitalkosten.png)

*Eigenkapitalkosten nach Marktrisikoprämie und Beta-Szenario, Basiswert umrandet.*

## Daten

Die Aktienkurse werden beim Rendern über tidyquant von Yahoo Finance geladen. Da Yahoo historische Kurse nachträglich anpassen kann, können neu berechnete Werte leicht abweichen.

Die Zinsstrukturdaten stammen von der Deutschen Bundesbank (Reihe BBSIS.D.I.ZST.ZI.EUR.S1311.B.A604.R30XX.R.A.A.\_Z.\_Z.A) und werden als `datasets/zinsstrukturkurve_svensson_methode_30_jahre.csv` erwartet. Sie sind nicht im Repository enthalten.

Die Bilanzdaten der Vergleichsunternehmen stammen aus den Geschäftsberichten 2025 und stehen direkt im Code.

## Ausführen

Benötigt werden R, Quarto und die Pakete tidyverse, here, scales, knitr, kableExtra, modelsummary, patchwork, ggrepel, showtext und tidyquant.

```         
quarto render Delignit_AG_Bewertung.qmd
```