# Analyse der Lastverschiebungspotenziale von Wärmepumpen im Niederspannungsnetz

Dieses Projekt entstand im Rahmen einer Bachelorarbeit. Es untersucht, wie die zusätzliche Netzlast durch Wärmepumpen mithilfe von Lastmanagement geglättet werden kann, um eine Überlastung der Ortsnetztransformatoren zu vermeiden.

## Projektübersicht

Der Kern dieses Skripts ist ein Simulationsmodell, das gemessene Lastprofile von Haushalten und Wärmepumpen analysiert, skaliert und optimiert. Es wird untersucht, wie viel Leistung durch zeitliche Verschiebung des WP-Betriebs an kritischen Wintertagen eingespart werden kann.

## Zentrale Funktionen
* **Datenaufbereitung:** Bereinigung und Reindizierung von 15-Minuten-Lastgängen (Pandas).
* **Peak-Shaving-Algorithmus:** Simulation einer Top-Down-Drosselung (z.B. auf 95% oder 90% der Jahreshöchstlast).
* **Energieerhaltende Lastverschiebung:** Implementierung eines Pufferspeichermodells (Rebound-Effekt), das sicherstellt, dass die benötigte thermische Energie zeitversetzt nachgeholt wird.
* **Skalierbarkeit:** Hochrechnung der Profile auf Clustergrößen von n=46 bis n=10.000 Haushalte unter Berücksichtigung von Gleichzeitigkeitsfaktoren.

## Datenbasis
* **Quelle:** [tbrumue/heapo](https://github.com/tbrumue/heapo)
* **Inhalt:** Hochaufgelöste Monitoring-Daten von Wärmepumpenanlagen und Haushaltsstromverbräuchen.


##  Verwendete Technologien
* **Sprache:** Python 
* **Bibliotheken:** `pandas`, `numpy`, `matplotlib` (Visualisierung), `matplotlib.dates`

