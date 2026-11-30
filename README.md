# Printed Seaplane Drone

A 3D-printed fixed-wing seaplane drone that takes off from and lands on water, running ArduPilot.

Built for [Hack Club Fabricate](https://fabricate.hackclub.com/).

## What it is

- 1.4 m span, 0.30 m chord, single tractor motor with a large propeller on the nose
- Printed wing and tail in lightweight foaming PLA over a carbon spar
- Floats on its own hull, so no separate floats
- A sealed pod in the fuselage keeps the electronics dry
- Waterproof servos, and a cable gland on every wire that leaves the pod
- Matek H743-WING flight controller running ArduPilot, so once it flies by hand it can also fly waypoint missions over water

The motor, flight controller, GPS and battery come from my Forge bench-test project. This project is the airframe they go into.

## Status

| Stage | Status |
| --- | --- |
| Design targets set | Done |
| CAD: wing, tail, fuselage, pod | Not started |
| Print and assemble | Not started |
| Weight and balance check | Not started |
| Float and capsize tests | Not started |
| First flights over grass | Not started |
| Water take-offs and landings | Not started |

## Repository layout

| Folder | What goes in it |
| --- | --- |
| [`cad/`](cad/) | Airframe CAD: source files and exported STEP |
| [`print/`](print/) | Print-ready STL files and slicer settings |
| [`ardupilot/`](ardupilot/) | ArduPilot parameter files and setup notes |
| [`docs/`](docs/) | Design targets, test plan, safety rules |
| [`BOM.md`](BOM.md) | Parts list and costs |

## Done means

1. It floats level with the electronics dry.
2. It survives a capsize with the pod still dry.
3. Five water take-offs and landings in a row.

See [`docs/test-plan.md`](docs/test-plan.md).

## Safety

First flights are over grass at my local model flying club with an experienced pilot. Water flights always have an adult present. See [`docs/safety.md`](docs/safety.md).
