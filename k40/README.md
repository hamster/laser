# K40

Small-format CO2 laser, converted from the stock controller to a 3D printer board running Smoothieware.

## Setup

| Item | Value |
|------|-------|
| Controller | 3D printer board (pinout matches BTT SKR 1.4), Smoothieware |
| Software | LightBurn, device type Smoothieware |
| Host | Dedicated Windows 11 mini PC |
| Connection | USB serial, shielded cable with ferrite clamps |

## Config (`config.txt`)

Set:

- `msd_disable true`. Turns off USB mass storage, a known cause of serial stalls on Windows.

To do:

- [ ] `panel.enable false` (no GLCD attached)
- [ ] Fire the laser with `laser_module_ttl_pin` instead of `switch.laserfire`
- [ ] Lower `laser_module_minimum_power` from 0.13, unless the tube doesn't mark at that level
- [ ] Slow the homing slow-pass from 25 mm/s to ~5 mm/s
- [ ] After changes: reboot, `M119`, homing cycle
- [ ] Commit `config.txt` to this folder

LightBurn device settings that must match:

- Origin **top-left**. Y homes to min at the back (`beta_dir_pin 0.20!`). The wrong origin mirrors the output.
- **S value max = 1**, matching `laser_module_maximum_s_value 1.0`

Endstops:

- X on 1.29 and Y on 1.28, both with `^` pull-ups
- `M119` reads 0 clear, 1 triggered
- Homes to min, so `alpha_max`/`beta_max` don't apply to homing

## Operating notes

- **Pause, not Stop.** Stop sends Ctrl-X, and Smoothieware latches `ALARM: Abort during cycle`. Clear it with `$X` or `M999`.
- **Send, not Start.** Send uploads the job to the SD card over serial and runs it locally, so a USB drop can't kill the job. This works with `msd_disable true`.
  - List files: `ls /sd`
  - Run: `play /sd/<file>.gc`, or LightBurn's File List
- The origin at 30,30 is set manually.

## Known issue: USB disconnects mid-job

The serial link randomly drops during jobs.

In place:

- Shielded cable with ferrites
- Everything grounded
- `msd_disable`
- USB selective suspend disabled
- Send-to-SD workflow

Diagnostics:

- `usb-watch.ps1` logs COM port and USB device changes with millisecond timestamps. Run it with `-ExecutionPolicy Bypass`.
- Correlate drops with power-monitoring data.
- Scope the controller supply rail for brownouts.
- Measure AC volts between the PC case and the machine frame (ground loop).
- Isolate variables: laptop on battery, USB isolator, each machine and vac running alone.
