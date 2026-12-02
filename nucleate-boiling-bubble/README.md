# Single-bubble nucleate boiling on a superheated wall (COMSOL 6.4, 2D axisymmetric)

**A Level Set model with an interface-restricted Lee phase-change term reproduced the first growth–necking–departure cycle of a water bubble at 1 atm. Raising the wall superheat from 6 K to 10 K brought departure forward from 24.5 ms to 15.0 ms at an almost unchanged departure diameter (1.05 → 1.11 mm).** The departure diameter is about half the Fritz correlation value (2.34 mm for a 45° contact angle) and depends on the mesh, so the trend is the result, not the absolute numbers.

This is a **numerical study only**. The Lee coefficient was calibrated against a qualitative target (the bubble must depart and latent heat must stay at 0.1–1 W), not against measurements.

## Why this case

The [rising-bubble benchmark](../rising-bubble-benchmark/README.md) showed that Level Set interface tracking holds up under mesh refinement. Two-phase cold plates also need phase change, wall superheat and wetting. This case adds all three to a single bubble before any channel geometry.

| Setting | Value |
| --- | --- |
| Domain | 2D axisymmetric, r × z = 5 × 10 mm; heated wall at z = 0, open top at T_sat |
| Fluid | saturated water and steam at 1 atm, constant properties (density ratio about 1600) |
| Wall | T_w = T_sat + 6 K or + 10 K; 45° liquid-side contact angle |
| Start | 0.3 mm seed bubble on the axis, 0.4 mm linear superheated liquid layer |
| Physics | laminar flow + Level Set + heat transfer; phase change written by hand (Lee model inside the interface band, volume expansion in the continuity equation, interface-advance source in the Level Set equation, latent heat sink) |
| Mesh | uniform 80 µm quadrilaterals (Lee coefficient r_i = 7.8 1/s) |

## Growth, necking and departure

![Interface and temperature at 0, 8, 14, 18 and 22 ms for 10 K superheat](figures/bubble-evolution-dT10.png)

![Equivalent diameter, dry-spot radius and lift-off height for 6 K and 10 K superheat](figures/growth-and-departure.png)

| | ΔT = 6 K | ΔT = 10 K |
| --- | ---: | ---: |
| Time from seed to departure | 24.5 ms | 15.0 ms |
| Departure diameter | 1.05 mm | 1.11 mm |
| Departure diameter ÷ Fritz (2.34 mm) | 0.45 | 0.48 |
| Latent heat before departure, mean / peak | 0.027 / 0.078 W | 0.055 / 0.149 W |
| Wall-averaged Nusselt number before departure | 6.23 | 6.24 |

Before departure the wall-averaged Nusselt number equals the pure-conduction value through the initial layer (l_c/δ = 6.26). A single small bubble barely changes the average over a 5 mm radius. The enhancement is local, under and beside the bubble, and appears later when the wake brings cooler liquid to the wall.

![Wall-averaged Nusselt number and local heat transfer coefficient](figures/wall-heat-transfer.png)

## What went wrong first

The first evaporation model combined an interface heat-flux term with a relaxation term that pulled hot cells back to saturation temperature. It passed every conservation check on a coarse mesh. On the finer production mesh it turned the bubble into a vapour film that covered the whole wall within 27 ms and carried about 35 W of latent heat, roughly a hundred times too much. The relaxation term had no liquid-fraction limit, so wherever vapour touched the fixed-temperature wall it converted the wall heat into evaporation without bound.

![First model: vapour film filling the domain, 8 K superheat, 60 µm mesh](figures/first-model-film-runaway.png)

Conservation checks prove that a source term is implemented consistently. They do not prove the physics is right, so bubble shape and latent heat have to be checked alongside them.

## Limitations

- The Lee coefficient is a tuning parameter. It was calibrated at one superheat and one mesh, and the departure diameter changes with the mesh (1.46 mm on a 125 µm mesh, about 1.1 mm on 80 µm).
- After the first departure the model is not reliable: spurious small bubbles nucleate in the superheated layer and the dry spot spreads again. Only the first cycle is reported.
- Parasitic velocities reach 1–1.6 m/s inside the vapour, above the real rise velocity of about 0.2–0.3 m/s.
- No microlayer model and no conjugate wall conduction.

## Next steps

Mesh study at fixed r_i, a sharper interface-temperature condition to replace the Lee calibration, then comparison with published bubble-growth measurements before any use in two-phase cold-plate design.
