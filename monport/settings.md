# Ruida settings

Factory configuration, from the LightBurn backup (Edit → Machine Settings → Save). The `.lbset` file goes in `backups/` (TODO).

The `.lbset` doesn't include the panel IP settings or some vendor-only autofocus parameters. Those are recorded from the panel separately.

## Planned changes

| Setting | Current | Plan |
|---------|---------|------|
| Laser 1 max power | 98% | Cap at the % that gives ~20 mA, measured with the mA meter. |
| Enable air-assist output | Off | Enable once the air solenoid is wired to the Ruida air output (per-layer air control). |

## Current values

| Setting | Current | Notes |
|---------|---------|-------|
| Laser 1 frequency | 100,000 Hz | PWM to the PSU. Ruida default is 20 kHz; fall back to that if low-power grayscale is uneven. |
| Laser 2 | Enabled, no tube | Multi-Tube Enable is off. Candidate channel for the SL400. |
| Pre-ignition | 5 kHz / 0.5% | RF tickle. Ignored while Tube Type = Glass Tube. |
| Water protect | Enabled | |
| Door protect | Enabled | |

## Axes

| Axis | Notes |
|------|-------|
| X | 12.74 µm step length, 7000 mm/s² accel (lighter gantry) |
| Y | 25.43 µm step length, 2000 mm/s² accel |
| Z | 150 mm travel, 13.5 mm home offset, 4 mm/s max speed |
| U | Placeholder values. Rotary disabled. |
