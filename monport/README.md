# Monport 60W CO2 (MP-570)

Bought used in December 2026 for $1,300. It's now the primary laser.

## Specs

| Item | Value |
|------|-------|
| Model | Monport MP-570, 60W CO2 glass tube |
| Built | April 2024 |
| Work area | 28" x 20" (~700 x 500 mm) |
| Pass-through | 700 x 95 mm (front/back slot) |
| Controller | Ruida RDLC 6442G |
| Mainboard firmware | RDLC-V8.00.71 |
| Z | Motorized bed with autofocus probe. 150 mm Z travel configured. |
| Base | Wheeled and removable, which makes moving it easier |
| Software | LightBurn (needs a DSP license; Monport's 60W+ machines don't support G-code) |

## As-bought condition

Counters read from the Ruida at purchase. **Your own tube hours start from this baseline.**

| Counter | Value | Meaning |
|---------|-------|---------|
| Total laser-on time | **158:48** | Actual tube firing time, about 159 h |
| Total job processing | 176:31 | Laser-on time plus travel moves during jobs |
| Total powered-on time | 487:22 | Machine switched on, including idle |
| Job count | 1,335 | Mostly the previous owner's stencil work, about 8 min per job |

- The previous owner ran it mostly at about 18% power, which is easy on the tube.
- Tube life: Monport's own figures vary (one page says ~2,000 h, another ~12,000 h). Plan on the low number. By that figure, under 10% of tube life has been used.
- Calendar age counts too. Glass tubes lose gas slowly even when unused, and this one has been sealed since about early 2024.
- Cooling under the previous owner was a bucket with ice added when the water reached about 85°F. Monport specifies 60-70°F (16-21°C).
- The previous owner also included a filter box that takes 10" square flat filters. The new [exhaust design](../exhaust/) replaces it.

## Controller settings

See [settings.md](settings.md) for notes on the factory Ruida configuration and what to change.

## Setup checklist

- [x] Read tube hours/counters from the panel
- [x] Back up machine settings from LightBurn (Edit → Machine Settings → Save)
- [ ] Commit the `.lbset` backup to `monport/backups/`
- [ ] Photograph the panel's IP config and autofocus settings screens. These aren't in the `.lbset`.
- [ ] Copy the previous owner's jobs off with the panel (File → Memory file → Copy to Udisk), then clear controller memory
- [ ] Connect over Ethernet with a static IP, not USB
- [ ] Confirm the LightBurn license covers DSP
- [ ] Calibrate: autofocus offset, red-dot pointer offset, focus ramp test
- [ ] Confirm the lid interlock works
- [ ] Check whether it has a mA meter (some Monports ship without one)
- [ ] Freeze protection until a chiller is in place (heated location or laser-safe antifreeze)

## Upgrade plan

In rough priority order:

1. **mA meter** in the tube's return line. Find the power % that gives about 20 mA, then cap **Laser 1 max power** there (currently 98%; see [settings.md](settings.md)).
2. **Chiller.** A CW-5200 covers the 60W. A CW-6000-class unit would also cover the SL400 project.
3. **Exhaust.** Filtered roof vent: see [exhaust/](../exhaust/).
4. **Air assist.** Compressor plus a 24V solenoid on the Ruida air output, then turn on "Enable air-assist output". Fits with the planned shop-wide air system.
5. **Optics.** A good ZnSe lens (II-VI/Coherent or CVD-grade), a second focal length (~1.5" engrave, ~2.5-4" thick cuts), and Mo or gold-coated Si mirrors. Measure lens diameter and mirror sizes first.
6. **LightBurn camera.** The spare USB camera originally bought for the K40. It connects to the PC over USB, not through the Ruida.
7. **Water monitoring.** Temperature and flow probes on the Ruida water-protect input and in Home Assistant.
8. **Automatic exhaust and air.** Start the fan and compressor with each job, using the Ruida output relay or laser status over the network.
9. **Rotary**, if needed.
10. **Bed.** Pin or knife-blade bed to reduce flashback.
11. **Fire detection.** Heat or flame sensor that alarms or trips the Ruida protect input.

## Firmware

Leave V8.00.71 alone unless a specific bug needs fixing.

- Updates are flashed from RDWorks (`.rdf` file), not LightBurn. The panel (HMI) firmware is updated separately.
- Get files from Monport support. They may have customized the autofocus/Z configuration.
- The file must exactly match the board variant (6442G). A wrong file or a dropped connection can brick the board.
- Back up settings first. Some vendor values don't restore cleanly.

## Network and PC

- Plan: move the K40's mini PC (the nicer one) over to run the Monport.
- Plan: a small proxy box mounted on the laser, so the Ruida isn't exposed directly on the shop network. The proxy would also publish laser status (running/idle) for the exhaust controller and Home Assistant.

## Future: higher-power tube / Coherent SL400

When the glass tube wears out, the plan is to replace it with a higher-power source.

- Free Coherent SL400 RF-excited CO2 slab lasers, with power supplies and RF amps, are available. They're nominally 60-80W, around 150W at best. Water-cooled, PL-259 RF connectors, docs and driver available.
- The beam needs correction to be round (slab output is astigmatic). Characterize it with mode burns at several distances, then use a spatial filter and cylindrical optics.
- The Ruida can drive it with tube type set to RF, using pre-ignition (currently 5 kHz / 0.5%, ignored while set to glass tube). It could also run as Laser 2.
- Plan: get one and store it until the Monport tube wears out.
