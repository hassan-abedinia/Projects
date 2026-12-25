# Sorting Station — Siemens S7-1200

[فارسی](README.fa.md) | [Deutsch](README.de.md)

![Sorting Station simulation in Factory I/O](images/sorting-station.jpg)

![Green item sorting](images/sorting-green.jpg)

![Raw material sorting](images/sorting-raw.jpg)

![Operator panel with counters](images/operator-panel.jpg)

## Overview

This project controls a sorting station simulated in Factory I/O with a Siemens S7-1200 PLC programmed in TIA Portal (Ladder). A vision sensor identifies each item, and the PLC routes it to one of three sorters: raw material, blue, or green. One item is processed at a time.

## How it works

1. In Auto mode, pressing Start latches the line on. Stop and Emergency Stop are normally-closed pushbuttons, so a pressed button or a broken wire stops the line.
2. The entry conveyor brings an item under the vision sensor. The sensor value classifies the item:
   - `1` or `4` → Sorter 1 (raw material)
   - `3` → Sorter 2 (blue)
   - `6` → Sorter 3 (green)
   - any other non-zero value → unknown item: no sorter is activated, the line stops, and the reset light is set as the fault indication
3. As soon as the destination is known, that sorter's turn and belt are activated immediately — no travel-delay timer is needed.
4. The entry conveyor keeps running until the item has left the vision sensor and reached the second conveyor, then it stops and holds the next item until the current item is discharged.
5. The exit sensor is normally closed: it goes FALSE while the item passes and returns to TRUE when the item has fully left. The rising edge of this sensor resets the destination, returns the sorter, and increments that sorter's counter exactly once.
6. After discharge, the entry conveyor restarts and the next item is processed.
7. After removing the unknown item, Reset clears the fault and the reset light and also clears the destinations and all counters; Start then resumes the line.

## I/O list

| Signal | Address | Type |
|---|---|---|
| At exit | %I0.0 | Bool |
| Start | %I0.1 | Bool |
| Reset | %I0.2 | Bool |
| Stop | %I0.3 | Bool |
| Emergency stop | %I0.4 | Bool |
| Auto | %I0.5 | Bool |
| Manual | %I0.6 | Bool |
| Entry conveyor | %Q0.0 | Bool |
| Stop blade (not used) | %Q0.1 | Bool |
| Exit conveyor | %Q0.2 | Bool |
| Sorter 1 turn / belt | %Q0.3 / %Q0.4 | Bool |
| Sorter 2 turn / belt | %Q0.5 / %Q0.6 | Bool |
| Sorter 3 turn / belt | %Q0.7 / %Q1.0 | Bool |
| Start / Reset / Stop light | %Q1.1 / %Q1.2 / %Q1.3 | Bool |
| Vision sensor | %IW30 | Int |
| Counter Raw / Blue / Green | %QW30 / %QW32 / %QW34 | Int |

## Project structure

- `plc/` — PLC program PDF (Main OB1 and the Ladder networks of FB `FB_Sorting_LAD`, S7-1200 CPU 1212C DC/DC/DC) and the I/O list `io-list.csv`
- `eplan/` — EPLAN control-panel design (schematics PDF)
- `images/` — simulation screenshots

## Tools

- Siemens TIA Portal V19, S7-PLCSIM
- Factory I/O (Sorting Station scene)
- EPLAN Electric P8 / Pro Panel

## Status

Automatic mode tested live in simulation: correct routing of all three item types, entry-conveyor holding, discharge detection on the rising edge of the exit sensor, and one count per item. Manual mode is intentionally not implemented.
