# Monport Ruida settings notes

Notes from the factory configuration as backed up from LightBurn (Edit → Machine Settings → Save). The `.lbset` file itself should go in `backups/` (TODO).

A `.lbset` file doesn't capture everything. The panel's IP settings and some vendor-only autofocus parameters aren't in it, so photograph those screens on the panel.

## Worth changing

| Setting | Current | Plan |
|---------|---------|------|
| Laser 1 max power | 98% | Effectively uncapped. Once the mA meter is in, find the % that gives ~20 mA and cap it there, so no LightBurn layer can overdrive the tube. |
| Enable air-assist output | Off | Turn on when the compressor and solenoid are wired to the Ruida air output, so per-layer air in LightBurn actually switches. |

## Fine as is

| Setting | Current | Notes |
|---------|---------|-------|
| Laser 1 frequency | 100,000 Hz | PWM to the PSU. The common Ruida default is 20 kHz. Only try 20 kHz, changing nothing else, if faint grayscale engraving comes out uneven. |
| Laser 2 | Enabled, no tube | Harmless while Multi-Tube Enable is off. Could be used for the SL400. |
| Pre-ignition | 5 kHz / 0.5% | RF tickle. Ignored while Tube Type = Glass Tube. |
| Water protect | Enabled | Leave on. |
| Door protect | Enabled | Leave on. |

## Axes

| Axis | Notes |
|------|-------|
| X | 12.74 µm step length, 7000 mm/s² accel (lighter gantry) |
| Y | 25.43 µm step length, 2000 mm/s² accel |
| Z | 150 mm travel, 13.5 mm home offset, 4 mm/s max speed. An odd Z reading on the panel should clear after homing or autofocus. |
| U | Placeholder values. Rotary disabled. |
