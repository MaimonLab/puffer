# puffer

A small solenoid-valve circuit that delivers brief, controllable air puffs.

> **Legacy design.** Parts and wiring below are transcribed from the original diagram and may not match what is currently sold or what is inside any given unit, so verify against a real unit before building another.

![Puffer wiring diagram and photos of two built units](docs/puffer_design_diagram.jpg)

## Components

| Part | Notes |
|---|---|
| Solenoid valve | Parker-Hannifin miniature solenoid valve |
| Valve driver board | From [NResearch](https://www.nresearch.com) |
| Airflow sensor | Honeywell AWM3300V |
| 7805 5 V linear regulator, TO-220 (x2) | One in the valve/driver supply path, one at the airflow sensor |
| Resistors, 10 Ω (x2) | Shown in the sensor/ground path |
| Momentary push button | Manual puff trigger |
| AC-DC wall adapter | TODO (check the adapter label on an existing unit) |
| BNC connector | Airflow sensor output |
| Clear plastic enclosure, tubing, fittings, hookup wire | Whatever fits |

## Assembly

Wire colors in diagram: red = power, black = ground, purple = signal, green = valve leads, pink = regulator/button connections. Check pinouts against the datasheets for the driver board and sensor before wirin/powering anything.