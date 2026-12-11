# Pineapple Solar Controller

**Repository:** Solar-controller  
**Project name / code name:** Pineapple Solar Controller  
**Status:** Under development

## Overview

Pineapple Solar Controller is an ESP32-based solar charge-controller project designed around a 36 V nominal solar panel and a 12.8 V (4S) LiFePO4 battery, with a target charging current of up to 10 A.

The current hardware design uses a buck-converter power stage and an ESP32-WROOM-32 for system monitoring and protection control. MPPT and CC/CV charging control are planned firmware features. The design also includes solar- and battery-side voltage/current sensing, relay-based fault handling, reverse-polarity protection, input fuses, and battery-powered auxiliary converters for 3.3 V and 10 V rails.

## Current development status

**This project is currently under development.** The schematic diagram and PCB design have been completed and their editable EasyEDA JSON exports are included here. This does not imply that the assembled hardware, firmware, charging algorithms, thermal behavior, or protection functions have been fully tested or validated. Design details may change as development continues.

Do not treat this revision as a production-ready battery charger. Electrical ratings, component suitability, PCB clearances, thermal performance, and protection behavior require appropriate engineering review and validation before hardware operation.

## Repository contents

- `Hardware/Schematic/Pineapple-Solar-Controller.json` — editable EasyEDA schematic source.
- `Hardware/PCB/Pineapple-Solar-Controller-PCB.json` — editable EasyEDA PCB source.
- Gerber manufacturing ZIP and schematic preview image were supplied with the project but are not yet included in this repository upload.

## Current design targets

| Parameter | Target |
|---|---|
| Solar panel | 36 V nominal |
| Battery | 12.8 V nominal, 4S LiFePO4 |
| Charging current | Up to 10 A |
| Main converter | Asynchronous buck in current revision |
| Controller | ESP32-WROOM-32 |
| Planned control features | MPPT and CC/CV |

## Planned future work

Future revisions are intended to further validate and refine the power stage, explore a synchronous-buck design, add transient protection and MOSFET temperature monitoring, consider cooling provisions, and add a TFT or web-based user interface.

## Feedback

Suggestions and issue reports are welcome. Please include the relevant hardware revision and test conditions when reporting a problem.
