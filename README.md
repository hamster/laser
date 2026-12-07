# laser

Documentation for the lasers in Hamster's garage shop: machine setup, controller settings, upgrades, and the support systems around them (exhaust, cooling, air assist, automation).

## Machines

| Machine | Type | Controller | Status | Docs |
|---------|------|------------|--------|------|
| Monport MP-570 | 60W CO2, 28x20" bed | Ruida 6442G | Primary machine. Bought used Dec 2026 and being set up. | [monport/](monport/) |
| K40 | ~40W CO2, small-format | SKR 1.4 running Smoothieware | Existing machine | [k40/](k40/) |

## Support systems

| System | Serves | Status | Docs |
|--------|--------|--------|------|
| Exhaust and filtration | Monport | Design | [exhaust/](exhaust/) |

Planned or possible future sections: chiller/cooling, air assist (compressor + solenoid), LightBurn camera, network/controller isolation, and the Coherent SL400 RF laser project.

## Repo layout

```
README.md          this file
exhaust/           filtered roof exhaust: filter box, EC fan, ESP32 control, sensors
monport/           Monport 60W: specs, as-bought condition, controller settings, upgrade plan
k40/               K40: Smoothieware conversion, config notes, known issues
```

## Shop context

- Garage with open rafters, no ceiling and no insulation. Utah winters mean freeze and condensation risk for both coolant and ducting.
- LightBurn is the software for both lasers. The Monport needs a DSP (Ruida) license, and the K40 uses G-code (Smoothieware).
- Home Assistant is the hub for monitoring and alerts.
- The Monport sits back-to-back with the X-Carve CNC table.

## Safety basics (all machines)

- Never leave a job cutting unattended.
- Keep a CO2 extinguisher within reach.
- Leave the lid/door and water-protect interlocks enabled.
- Never cut PVC, vinyl, or anything else containing chlorine.
