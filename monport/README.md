# Monport 60W CO2 (MP-570)

## Specs

| Item | Value |
|------|-------|
| Model | Monport MP-570, 60W CO2 glass tube |
| Built | April 2024 |
| Acquired | December 2026, used |
| Work area | 28" x 20" (~700 x 500 mm) |
| Pass-through | 700 x 95 mm |
| Controller | Ruida RDLC 6442G |
| Mainboard firmware | RDLC-V8.00.71 |
| Z | Motorized bed with autofocus probe, 150 mm travel |
| Base | Wheeled, removable |
| Software | LightBurn (DSP license; the 60W+ Monports don't support G-code) |

## Condition at acquisition

Ruida counters at acquisition, used as the tube-hour baseline.

| Counter | Value | Meaning |
|---------|-------|---------|
| Total laser-on time | **158:48** | Tube firing time |
| Total job processing | 176:31 | Laser-on time plus travel during jobs |
| Total powered-on time | 487:22 | Power on, including idle |
| Job count | 1,335 | Average ~8 min per job |

- Rated tube life: ~2,000 h (conservative Monport figure). Under 10% used.
- Tube sealed ~early 2024. Glass tubes lose gas slowly with age, whether or not they're used.
- Coolant spec: 60-70°F (16-21°C).

## History (per previous owner)

- Used mostly for stencil work, at around 18% power.
- Cooled with a water bucket. Ice was added when the water reached about 85°F.
- Came with a filter box for 10" square flat filter elements.

## Controller settings

See [settings.md](settings.md).

## Setup checklist

- [x] Read counters from the panel
- [x] Back up machine settings (LightBurn: Edit → Machine Settings → Save)
- [ ] Commit the `.lbset` backup to `backups/`
- [ ] Photograph the panel IP config and autofocus screens (not in the `.lbset`)
- [ ] Copy old jobs off (panel: File → Memory file → Copy to Udisk), then clear controller memory
- [ ] Ethernet with a static IP
- [ ] Confirm the LightBurn license covers DSP
- [ ] Calibrate the autofocus offset and the red-dot pointer offset, and run a focus ramp test
- [ ] Verify the lid interlock
- [ ] Check for a mA meter
- [ ] Freeze protection until the chiller is in (heated location or laser-safe antifreeze)

## Upgrade plan

In rough priority order:

1. **mA meter** in the tube return line. Find the power % that gives ~20 mA and cap Laser 1 max power there.
2. **Chiller.** CW-5200 for the 60W tube, or a CW-6000-class unit to also cover the SL400.
3. **Exhaust.** See [exhaust/](../exhaust/).
4. **Air assist.** Compressor plus a 24V solenoid on the Ruida air output, with "Enable air-assist output" turned on.
5. **Optics.** A quality ZnSe lens (II-VI/Coherent or CVD-grade), a second focal length (~1.5" for engraving, ~2.5-4" for thick cuts), and Mo or gold-coated Si mirrors. Measure lens diameter and mirror sizes first.
6. **LightBurn camera** in the lid. USB to the PC; the Ruida doesn't pass video.
7. **Water monitoring.** Temperature and flow probes on the water-protect input and in Home Assistant.
8. **Automatic exhaust and air.** Fan and compressor start with each job.
9. **Rotary.**
10. **Bed.** Pin or knife-blade bed to reduce flashback.
11. **Fire detection.** Heat or flame sensor that alarms or trips a protect input.

## Firmware

Current: V8.00.71. No update planned.

- Flash with RDWorks (`.rdf`), not LightBurn. The panel (HMI) firmware is updated separately.
- Get the file from Monport support. They may have customized the autofocus/Z configuration.
- The file must match the board variant (6442G). A wrong file or a dropped connection can brick the board.
- Back up settings first. Some vendor values don't restore cleanly.

## Network

- Ethernet to the Ruida.
- Planned: a laser-mounted proxy box, so the Ruida isn't exposed directly on the network. It also publishes running/idle status for automation.

## Future: Coherent SL400 RF source

Planned replacement for the glass tube when it wears out. I can acquire SL400 units.

- Coherent SL400 RF-excited CO2 slab laser, with power supply and RF amps. Nominally 60-80W, ~150W at best. Water-cooled, PL-259 RF connectors.
- The beam is astigmatic and needs correction to be round:
  - Characterize with mode burns at several distances
  - Spatial filter for the side lobes
  - Cylindrical optics
- Ruida drive: set tube type to RF and use pre-ignition (currently 5 kHz / 0.5%; ignored for glass tubes). Laser 2 is also an option.
