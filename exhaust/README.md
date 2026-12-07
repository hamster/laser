# Exhaust and filtration

Filtered, monitored exhaust for the Monport 60W CO2 laser. Smoke passes through a plywood filter box with particulate and carbon stages, then an ESP32-controlled EC inline fan, and vents through the roof.

Status: **design**

## Goals

- Keep the laser cabinet under negative pressure and clear smoke during cuts
- Strip particulate and most odor before venting
- Measure filter loading and airflow, so filters get changed on data instead of a guess
- Fail safe: losing control never leaves the laser running without exhaust

## System overview

```mermaid
flowchart LR
    L["Laser cabinet<br/>metal grate at outlet<br/>stock fan removed"] -->|"6 in aluminum flex, ~8 ft rise"| IN["6 in inlet flange"]
    subgraph BOX["Plywood filter box (negative pressure)"]
        IN --> PL["Inlet plenum<br/>aluminum tape lined"]
        PL --> PF["Pre-filter<br/>20x20x1"]
        PF --> M13["MERV 13<br/>20x20x4"]
        M13 --> CC["Carbon chamber<br/>Vivosun 8x20 canister"]
    end
    CC -->|"8 in to 6 in reducer"| FAN["Vivosun AeroZesh<br/>VSV-AZT6 6 in EC fan"]
    FAN -->|"6 in duct (positive pressure)"| RJ["Roof jack<br/>backdraft flapper"]
    ESP["ESP32 controller"] -.->|PWM| FAN
    DP(("dP sensors")) -.-> ESP
    T1(("Temp")) -.-> ESP
```

Everything upstream of the fan runs under negative pressure, so leaks pull room air in. Everything downstream runs under positive pressure, so leaks push fumes out. That side gets sealed carefully.

## Airflow path

| # | Element | Notes |
|---|---------|-------|
| 1 | Laser outlet | Metal grate. Stock exhaust fan removed. |
| 2 | 6" aluminum flex duct | About an 8 ft climb to the box in the rafters. Kept as straight and short as practical. |
| 3 | 6" plastic inlet flange | Into the box. |
| 4 | Inlet plenum | Lined with aluminum tape. A few inches between the inlet and the pre-filter let the jet spread across the full 20x20 face. |
| 5 | Pre-filter, 20x20x1 | Sacrificial. Catches coarse debris and soot. |
| 6 | MERV 13, 20x20x4 | Fine particulate. Face velocity is ~145 fpm at ~400 CFM, so pressure drop stays low. |
| 7 | Carbon chamber | Vivosun 8x20 canister inside the box. Air flows outside-in through the bed and exits the canister flange through the box wall. |
| 8 | 8" to 6" reducer | Small loss. The larger canister gives lower bed velocity, better adsorption, lower drop and longer life. |
| 9 | Vivosun AeroZesh VSV-AZT6 | 6" EC inline fan. Nameplate: 408 CFM free air, 110-240 VAC, 35 W average. |
| 10 | 6" duct to roof jack | Positive pressure. Semi-rigid aluminum with foil-taped joints. |
| 11 | Roof jack | Backdraft flapper prevents backflow when the fan is off. |

### Filtration notes

- MERV 13 only needs to be ≥50% efficient at 0.3-1 µm, which is where much laser smoke sits. Some fine particulate passes.
- Much of the tar leaves the cut as hot vapor. It passes the paper stages and adsorbs or condenses on the carbon, so cut volume sets carbon life.
- A HEPA stage can be added later if needed, at the cost of more static pressure.

## Filter box construction

- 1/4" plywood panels
- 1"x1" corner sticks fasten the panels
- Stiffener across the middle
- Interior painted with latex. The inlet section is lined with aluminum tape.
- Every seam caulked
- Foam gasket on every filter seat to stop edge bypass
- Gasketed, latched access door for filter changes, placed so box suction pulls it closed
- Barbed pressure taps into each chamber (see [Sensors](#sensors))

Panel loading is negligible: 1" WC is only ~5 psf.

TODO: dimensioned drawing, chamber spacing, door location, canister mounting.

## Fan and control

### Fan interface

The ESP32 replaces the stock GrowHub E12 controller (12 V DC, 0.5 W, PWM output). The starting point is [lcoppenr/esphome-vivosun-t8-fan](https://github.com/lcoppenr/esphome-vivosun-t8-fan), written for the AeroZesh T8 from the same family.

From that project (to be verified on the AZT6):

- The connector is USB-C shaped but not USB. Reported pinout: red = +12 V (from the fan), black = GND, blue = control, white = tach.
- The fan pulls the control line up to 12 V internally, so a floating line means full speed. If the controller fails, the fan runs at 100%.
- Drive: a low-side MOSFET module pulls the control line down (open-drain), at about 12 kHz PWM. No level shifter.
- ESPHome: `inverted: true`, `zero_means_zero: true`, `min_power: ~0.35`.
- Minimum start duty is ~35% (hysteresis down to ~27%). Below that the fan holds a flat minimum speed.
- Tach over-reads at low speed. It's only useful as a "spinning" check.
- The ESP32 runs from the fan's 12 V through a buck converter (MP1584 or similar), with a common ground.

[billjuv/EC_Fan_ESPHome](https://github.com/billjuv/EC_Fan_ESPHome) targets 10 V clip fans and is reported not to work with the AeroZesh T8.

**Verify before building:** AZT6 pinout and the control pin's open-circuit voltage (meter), and the GrowHub PWM at several settings (scope).

### Control logic

- **Start:** laser running/idle status arrives over the network, and the fan starts with each job.
- **Interlock:** the ESP32 opens a Ruida protect input unless the fan is commanded on *and* ΔP shows flow above a minimum.
- **Run-on:** 1-2 minutes after each job to purge the cabinet and duct.
- **Speed:** normally 60-100%, with optional idle purge at minimum speed.
- **Alarms (local + Home Assistant):**
  - Low flow while the laser is enabled
  - High ΔP across the pre-filter or MERV 13 (change the filter)
  - Inlet temperature high or rising fast
  - Tach stall

## Sensors

### Differential pressure

Filter drops are tens to low hundreds of Pa. That's too small to resolve as the difference of two barometric sensors, so these are true differential sensors.

- Candidates: Sensirion SDP810-500Pa or SDP3x (I²C)
- If I²C addresses collide: TCA9548A mux, or the ESP32's second I²C bus

| Tap | Location |
|-----|----------|
| A | Inlet plenum (before pre-filter) |
| B | Between pre-filter and MERV 13 |
| C | Carbon chamber (after MERV 13) |
| D | Carbon outlet / fan inlet |

| Measurement | Use |
|-------------|-----|
| A-B | Pre-filter loading |
| B-C | MERV 13 loading |
| C-D | Carbon ΔP as a flow proxy. Carbon barely loads with particulate when the upstream stages work. |

**Flow calibration:** anemometer readings at several fan speeds, fitted as CFM against carbon ΔP. Re-checked periodically.

### Temperature

- DS18B20 at the box inlet
- Optional second sensor downstream of the carbon

## Ducting and roof

- Downstream of the fan: semi-rigid aluminum, foil-taped joints, no loose flex.
- Cold weather: warm, damp exhaust condenses in a cold duct, and the flapper can ice shut.
  - Insulate the fan-to-roof run, or slope it to drain away from the fan
  - Inspect the flapper after hard freezes

## TODO

- [ ] Confirm AZT6 pinout and control voltage
- [ ] Choose the ESP32 board and MOSFET module
- [ ] Choose and source ΔP sensors; resolve I²C addressing
- [ ] Ruida protect input for the interlock: which input, NO or NC?
- [ ] Dimensioned filter box drawing
- [ ] Static pressure at full speed with clean filters (baseline)
- [ ] ESPHome config: fan, sensors, interlock, alarms, HA entities
- [ ] Filter change thresholds from the clean baseline
- [ ] Roof jack selection and condensate handling

## References

- [lcoppenr/esphome-vivosun-t8-fan](https://github.com/lcoppenr/esphome-vivosun-t8-fan)
- [billjuv/EC_Fan_ESPHome](https://github.com/billjuv/EC_Fan_ESPHome)
