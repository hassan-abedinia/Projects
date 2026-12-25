# Sortierstation — Siemens S7-1200

[English](README.md) | [فارسی](README.fa.md)

![Simulation der Sortierstation in Factory I/O](images/sorting-station.jpg)

![Sortierung eines grünen Teils](images/sorting-green.jpg)

![Sortierung von Rohmaterial](images/sorting-raw.jpg)

![Bedienpult mit Zählern](images/operator-panel.jpg)

## Überblick

Dieses Projekt steuert eine in Factory I/O simulierte Sortierstation mit einer Siemens S7-1200, programmiert in TIA Portal (Ladder/KOP). Ein Vision-Sensor erkennt jedes Teil, und die SPS leitet es zu einem von drei Sortierern: Rohmaterial, Blau oder Grün. Es wird immer nur ein Teil gleichzeitig bearbeitet.

## Funktionsweise

1. Im Automatikbetrieb wird die Anlage mit dem Starttaster verriegelt eingeschaltet. Stopp und Not-Halt sind Öffner-Taster: Ein gedrückter Taster oder ein Drahtbruch stoppt die Anlage.
2. Das Einlaufband bringt das Teil unter den Vision-Sensor. Der Sensorwert klassifiziert das Teil:
   - `1` oder `4` → Sortierer 1 (Rohmaterial)
   - `3` → Sortierer 2 (Blau)
   - `6` → Sortierer 3 (Grün)
   - jeder andere Wert ungleich null → unbekanntes Teil: Kein Sortierer wird aktiviert, die Anlage stoppt und die Reset-Leuchte wird als Störanzeige gesetzt.
3. Sobald das Ziel bekannt ist, werden Drehung und Band dieses Sortierers sofort aktiviert — ein Laufzeit-Timer ist nicht nötig.
4. Das Einlaufband läuft weiter, bis das Teil den Vision-Sensor verlassen und das zweite Band erreicht hat. Dann stoppt es und hält das nächste Teil zurück, bis das aktuelle Teil ausgetragen ist.
5. Der Austrittssensor ist ein Öffner: Er wird FALSE, während das Teil vorbeiläuft, und wieder TRUE, wenn das Teil vollständig vorbei ist. Die steigende Flanke dieses Sensors setzt das Ziel zurück, fährt den Sortierer zurück und erhöht den Zähler dieses Sortierers genau einmal.
6. Nach dem Austragen startet das Einlaufband wieder und das nächste Teil wird bearbeitet.
7. Nach dem Entfernen des unbekannten Teils löscht Reset die Störung und die Reset-Leuchte sowie die Ziele und alle Zähler; mit Start läuft die Anlage wieder an.

## E/A-Liste

| Signal | Adresse | Typ |
|---|---|---|
| Austrittssensor | %I0.0 | Bool |
| Start | %I0.1 | Bool |
| Reset | %I0.2 | Bool |
| Stopp | %I0.3 | Bool |
| Not-Halt | %I0.4 | Bool |
| Automatik | %I0.5 | Bool |
| Hand | %I0.6 | Bool |
| Einlaufband | %Q0.0 | Bool |
| Stoppklinge (nicht verwendet) | %Q0.1 | Bool |
| Auslaufband | %Q0.2 | Bool |
| Sortierer 1 Drehung / Band | %Q0.3 / %Q0.4 | Bool |
| Sortierer 2 Drehung / Band | %Q0.5 / %Q0.6 | Bool |
| Sortierer 3 Drehung / Band | %Q0.7 / %Q1.0 | Bool |
| Start- / Reset- / Stopp-Leuchte | %Q1.1 / %Q1.2 / %Q1.3 | Bool |
| Vision-Sensor | %IW30 | Int |
| Zähler Roh / Blau / Grün | %QW30 / %QW32 / %QW34 | Int |

## Projektstruktur

- `plc/` — SPS-Programm als PDF (Main OB1 und die KOP-Netzwerke des FB `FB_Sorting_LAD`, S7-1200 CPU 1212C DC/DC/DC) und die E/A-Liste `io-list.csv`
- `eplan/` — EPLAN-Schaltschrankplanung (Schaltplan-PDF)
- `images/` — Screenshots der Simulation

## Werkzeuge

- Siemens TIA Portal V19, S7-PLCSIM
- Factory I/O (Szene „Sorting Station“)
- EPLAN Electric P8 / Pro Panel

## Status

Automatikbetrieb live in der Simulation getestet: korrekte Zuordnung aller drei Teiltypen, Anhalten des Einlaufbands, Austragserkennung über die steigende Flanke des Austrittssensors und genau ein Zählimpuls pro Teil. Der Handbetrieb ist bewusst nicht umgesetzt.
