# K40

Small-format CO2 laser, converted from the stock controller to a 3D printer board running Smoothieware.

## Setup

| Item | Value |
|------|-------|
| Controller | 3D printer board (pinout matches BTT SKR 1.4) running Smoothieware |
| Software | LightBurn, device type Smoothieware (G-code) |
| PC | Dedicated Windows 11 mini PC, planned to move to the Monport |
| Connection | USB serial, shielded cable with ferrite clamps |
| Camera | Spare USB camera bought for it, never installed. Planned for the Monport instead. |

## Config notes (`config.txt`)

Already set:

- `msd_disable true`. Turns off the USB mass-storage side, which is a known cause of serial stalls on Windows.

Recommended changes from the config review:

- [ ] Set `panel.enable false` if no GLCD is attached (possible source of instability)
- [ ] Fire the laser with `laser_module_ttl_pin` instead of `switch.laserfire`
- [ ] Lower `laser_module_minimum_power` from 0.13, unless the tube is confirmed not to mark at that level
- [ ] Slow the homing slow-pass rate from 25 mm/s to about 5 mm/s for repeatability
- [ ] After changes, reboot, then run `M119` and a homing cycle as a baseline

LightBurn device settings must match the config:

- Origin **top-left**. Y homes to min at the back (`beta_dir_pin 0.20!`). If it's set wrong, output comes out mirrored.
- **S value max = 1**, to match `laser_module_maximum_s_value 1.0`
- Endstops: X on 1.29, Y on 1.28, both with `^` pull-ups. `M119` should read 0 when clear and 1 when triggered.
- Homing to min, so `alpha_max`/`beta_max` are ignored during homing.

## Operating notes

- **Use Pause, not Stop.** LightBurn's Stop sends Ctrl-X, and Smoothieware locks into `ALARM: Abort during cycle` (unlike Grbl). Clear it with `$X` or `M999`.
- **Use Send, not Start.** Send uploads the job to the SD card over serial and runs it from there, so a USB hiccup can't kill the job. This still works with `msd_disable true`.
  - Check with `ls /sd`
  - Run with `play /sd/<file>.gc`, or from LightBurn's File List
- Position 30,30 is a manually set origin, not a homing artifact.

## Known issue: USB disconnects mid-job

The K40 and the X-Carve (on a separate PC) both randomly lose USB/serial during jobs.

Already in place:

- Shielded USB cables with ferrites
- Everything grounded
- `msd_disable`
- USB selective suspend disabled
- Send-to-SD workflow

Diagnostics:

- `usb-watch.ps1` logs COM port and USB device changes with millisecond timestamps (run with `-ExecutionPolicy Bypass`). Sync clocks on both PCs so logs line up.
- Compare drop times against Emporia Vue power data in Home Assistant.
- Scope the controller's supply rail for brownouts.
- Measure AC volts between the PC case and the machine frame (ground loop).
- Isolate variables: a laptop on battery, a USB isolator, and running the laser, router and vac each on their own.

The Monport's Ruida runs jobs from its own memory and will connect over Ethernet, so this problem mostly goes away once work moves to it.

TODO: add `config.txt` to this folder.
