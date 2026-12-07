# laser

Documentation for my lasers and the systems around them: machine setup, controller settings, upgrades, exhaust, cooling and automation.

## Machines

| Machine | Type | Controller | Docs |
|---------|------|------------|------|
| Monport MP-570 | 60W CO2, 28x20" bed | Ruida 6442G | [monport/](monport/) |
| K40 | ~40W CO2 | Smoothieware on a 3D printer board | [k40/](k40/) |

## Support systems

| System | Status | Docs |
|--------|--------|------|
| Exhaust and filtration | Design | [exhaust/](exhaust/) |

## Layout

```
exhaust/   filter box, EC fan, ESP32 control, sensors
monport/   Monport 60W: specs, condition, controller settings, upgrades
k40/       K40: Smoothieware conversion, config, operating notes
```
