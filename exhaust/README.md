# Exhaust and filtration

Filtered, monitored exhaust for the [Monport 60W](../monport/). The smoke runs through a plywood filter box with particulate and carbon stages, then an ESP32-controlled EC inline fan, and vents out through the roof.

Status: **design / planning**

## Goals

- Pull enough air to keep the laser cabinet under negative pressure and clear smoke during cuts
- Strip particulate and most odor before venting, so the exhaust is not a nuisance outdoors
- Measure filter loading and airflow instead of guessing when to change filters
- Fail safe: losing control must never leave the laser running with no exhaust

## System overview

```mermaid
flowchart LR
    L[Laser cabinet<br/>metal grate at outlet<br/>stock fan removed] -->|6&quot; aluminum flex<br/>~8' vertical rise| IN[6&quot; inlet flange]
    subgraph BOX[Plywood filter box - negative pressure]
        IN --> PL[Inlet plenum<br/>aluminum tape lined]
        PL --> PF[Pre-filter<br/>20x20x1]
        PF --> M13[MERV 13<br/>20x20x4]
        M13 --> CC[Carbon chamber<br/>Vivosun 8x20 canister]
    end
    CC -->|8&quot; to 6&quot; reducer| FAN[Vivosun AeroZesh<br/>VSV-AZT6 6&quot; EC fan]
    FAN -->|6&quot; duct - POSITIVE pressure| RJ[Roof jack<br/>backdraft flapper]
    ESP[ESP32 controller] -.PWM.-> FAN
    P1((ΔP)) -.-> ESP
    T1((T)) -.-> ESP
```

Everything upstream of the fan is under negative pressure, so leaks there pull shop air in. Everything downstream is under positive pressure, so leaks there push fumes into the rafters. Seal that side carefully.

## Airflow path

| # | Element | Notes |
|---|---------|-------|
| 1 | Laser outlet | Metal grate. Stock exhaust fan removed. |
| 2 | 6" aluminum flex duct | About 8 ft climb to the box in the rafters. Keep it as straight and short as practical, because flex duct is high-friction. |
| 3 | 6" plastic inlet flange | Into the box. |
| 4 | Inlet plenum | Lined with aluminum tape. Leave a few inches between the inlet and the pre-filter so the 6" jet spreads across the full 20x20 face. |
| 5 | Pre-filter, 20x20x1 | Cheap and sacrificial. Catches coarse debris and soot. |
| 6 | MERV 13, 20x20x4 | Fine particulate. At ~400 CFM the face velocity is only ~145 fpm, so pressure drop stays low and the filter lasts a long time. |
| 7 | Carbon chamber | Vivosun 8x20 canister inside the box. Air goes from outside to inside through the bed and out the canister flange through the box wall. |
| 8 | 8" to 6" reducer | Small loss. The large canister is worth it, because the bigger bed means slower air through the carbon, better adsorption, lower drop and longer life. |
| 9 | AeroZesh VSV-AZT6 | 6" EC inline fan, 408 CFM free air (nameplate), 110-240 VAC, 35 W average. |
| 10 | 6" duct to roof jack | Positive pressure. Use semi-rigid aluminum with foil-taped joints, not loose flex. |
| 11 | Roof jack | Backdraft flapper stops backflow when the fan is off. |

### Filtration notes

- Pre-filter + MERV 13 catch most particles, but MERV 13 is only ≥50% efficient at 0.3-1 µm, which is where much laser smoke sits.
- Much of the "tar" leaves the cut as hot vapor. It passes the paper stages and condenses or adsorbs on the carbon. That is the carbon's job, but it means **cut volume sets carbon life**, especially for acrylic and plywood.
- A HEPA stage could close the fine-particle gap later if it's needed, at the cost of more static pressure.
- **Never cut PVC or vinyl.** No filter stage helps with chlorine/HCl, and it destroys the laser.

## Filter box construction

- 1/4" plywood panels
- 1"x1" sticks in the corners to fasten the panels
- Stiffener across the middle of the box
- Interior painted with latex paint. The inlet section is lined with aluminum tape.
- Caulk every seam. A leak anywhere bypasses filtration.
- Gaskets:
  - Foam gasket on every filter frame seat, so air can't slip around the filter edges
  - Gasketed, latched access door for filter changes. Put it where box suction pulls it closed.
- Pressure taps: small barbed fittings through the walls into each chamber (see Sensors).

Panel loading is negligible. Even 1" WC on the box is only ~5 psf.

TODO: dimensioned drawing, chamber spacing, door location, how the canister mounts.

## Fan and control

### Fan interface

The AeroZesh's stock GrowHub E12 controller (12 V DC, 0.5 W, "PWM signal" output) gets replaced by the ESP32. Starting point:
[lcoppenr/esphome-vivosun-t8-fan](https://github.com/lcoppenr/esphome-vivosun-t8-fan) (AeroZesh T8, same family).

From that project (verify on the AZT6 before trusting it):

- The connector is USB-C shaped but not USB. Reported pinout: red = +12 V (from the fan), black = GND, blue = control, white = tach.
- The control line is pulled up to 12 V inside the fan, so **a floating line means full speed**. That's a good fail-safe: if the ESP dies or the wire comes off, the fan runs at 100%.
- Drive: a low-side MOSFET module pulls the blue wire down (open-drain). No level shifter needed. About 12 kHz PWM.
- ESPHome: `inverted: true`, `zero_means_zero: true`, `min_power: ~0.35`.
- Minimum start duty is ~35% (hysteresis down to ~27%). Below that it's a flat minimum-speed shelf.
- The tach over-reads badly at low speed, so it's only good for a "fan is spinning" check, not for measuring flow.
- The ESP is powered from the fan's 12 V through a buck converter (MP1584 or similar), with all grounds common.

Note: [billjuv/EC_Fan_ESPHome](https://github.com/billjuv/EC_Fan_ESPHome) targets 10 V clip fans and reportedly did not work on the AeroZesh T8.

**Before building:** use a meter and scope to confirm the AZT6 pinout and the control pin's open-circuit voltage, and capture the GrowHub's PWM at a few settings.

### Control logic

- **Laser status:** the planned laser-side network proxy (see [monport](../monport/README.md#network-and-pc)) publishes running/idle. The ESP32 starts the fan when a job starts.
- **Laser interlock:** the ESP32 opens the laser's interlock unless the fan is commanded on *and* the measured ΔP shows flow above a minimum. TODO: decide which Ruida protect input to use (water and door protect are both already in use).
- **Run-on:** after a job ends, keep the fan running for 1-2 minutes to purge the cabinet and duct.
- **Speed:** normally 60-100%. Possibly an "idle purge" at minimum speed.
- **Alarms (local + Home Assistant):**
  - Low flow (ΔP across the carbon below threshold) while the laser is enabled
  - High ΔP across the pre-filter or MERV: time to change it
  - Inlet temperature over threshold or rising fast: possible fire in the laser
  - Tach shows a stall

## Sensors

### Differential pressure

Filter drops are only tens to low hundreds of Pa, which is too small to resolve as the difference of two absolute (barometric) sensors. Use true differential sensors.

- Candidate: Sensirion SDP810-500Pa or SDP3x (I²C)
- Check the I²C address options. Use a TCA9548A mux, or the ESP32's second I²C bus, if addresses collide.

Pressure taps:

| Tap | Location |
|-----|----------|
| A | Inlet plenum (before pre-filter) |
| B | Between pre-filter and MERV 13 |
| C | Between MERV 13 and carbon (carbon chamber) |
| D | Carbon outlet / fan inlet |

| Measurement | Use |
|-------------|-----|
| A-B | Pre-filter loading |
| B-C | MERV 13 loading |
| C-D | Carbon ΔP, used as a **flow proxy** (carbon barely loads with particulate if the upstream stages work) |

**Flow calibration:** measure duct velocity with an anemometer at several fan speeds and fit CFM against carbon ΔP. Re-check occasionally.

### Temperature

- DS18B20 (or a thermistor) at the box inlet. Cheap early warning of a fire inside the laser pulling hot gas up the duct.
- Optional: second sensor downstream of the carbon. Carbon beds can self-heat.

### Optional

- Smoke detector near the box
- Current sensing on the laser to start and stop the fan automatically

## Ducting and roof

- Downstream of the fan is positive pressure: semi-rigid aluminum duct, foil-taped joints, no loose flex.
- Utah winters: warm, damp exhaust will condense in a cold duct, and the flapper can ice shut.
  - Insulate the fan-to-roof run, or slope it so condensate drains away from the fan
  - Check the flapper after cold nights. Consider a damper that's easy to inspect.

## Open questions / TODO

- [ ] Confirm the AZT6 pinout and control voltage (meter/scope)
- [ ] Choose the ESP32 board (C3 vs. DevKit) and the MOSFET module
- [ ] Choose and source the ΔP sensors. Resolve the I²C addressing.
- [ ] Ruida protect input for the exhaust interlock: which input, NO or NC?
- [ ] Filter box drawing with dimensions
- [ ] Measure the static pressure budget at full speed with clean filters
- [ ] ESPHome config: fan package, sensors, interlock, alarms, HA entities
- [ ] Set the filter change thresholds after the clean-filter baseline
- [ ] Roof jack choice and condensate handling

## References

- [lcoppenr/esphome-vivosun-t8-fan](https://github.com/lcoppenr/esphome-vivosun-t8-fan)
- [billjuv/EC_Fan_ESPHome](https://github.com/billjuv/EC_Fan_ESPHome)
