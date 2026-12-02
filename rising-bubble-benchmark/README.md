# Interface capturing for two-phase flow: Level Set vs Phase Field on a rising-bubble benchmark

**With one fixed rule for its settings, the Level Set method reproduced all three benchmark quantities within 1.9% on the finer mesh. The Phase Field method did not hold up the same way. Its mobility tuning parameter χ = 0.01 matched the reference within 0.3% in circularity and centre of mass on the coarser mesh, but the same χ on the finer mesh over-predicted peak rise velocity by 9.5% and final centre-of-mass height by 2.4%.** The coarse-mesh agreement was therefore not mesh convergence. In COMSOL the Phase Field interface diffusivity scales with χ·ε·σ, so keeping χ fixed while the interface thickness ε halves with the mesh also halves the interface diffusion. A Phase Field mesh study needs χ re-scaled (χ ∝ 1/ε) or ε held fixed.

This is a **numerical verification** study. Every result is compared with published numerical reference values (Hysing et al., 2009). No experiment was performed, and nothing here establishes the accuracy of boiling or two-phase heat-transfer predictions.

## Why this case

The next step after the [single-phase cold plate](../README.md) is two-phase cooling. Boiling adds phase change, wetting and wall superheat at once, which makes errors hard to trace. This benchmark isolates the interface-tracking part: a single bubble rising under buoyancy with surface tension, for which several independent codes agree on quantitative reference values.

| Setting | Value |
| --- | --- |
| Domain and bubble | 1 × 2 box, bubble of radius 0.25 centred at (0.5, 0.5) |
| Liquid / bubble | density 1000 / 100, viscosity 10 / 1 (both ratios 10) |
| Surface tension, gravity | 24.5, 0.98 |
| Dimensionless groups | Re = 35, Eötvös (Bond) number Eo = 10, Morton number Mo = 6.0 × 10⁻⁴ |
| Walls | no slip at top and bottom, free slip at the sides |
| Meshes | uniform quadrilaterals, h = 1/40 and 1/80 (20 and 40 cells across the bubble diameter) |
| Interface parameters | thickness parameter ε = h/2 for both methods (the COMSOL default); Level Set reinitialisation 0.3; Phase Field mobility tuning parameter χ = 1 (COMSOL default), also 0.1 and 0.01 |

The model was built from scratch with the COMSOL Multiphysics 6.4 Java API and solved in batch mode on 2 cores.

## How the interface evolves

![Bubble outlines at t = 0, 1, 2 and 3 on the finer mesh for Level Set, Phase Field with χ = 1 and Phase Field with χ = 0.01, and an overlay of all six runs at t = 3.](figures/interface-evolution.png)

All methods produce the expected flat-bottomed cap. On the finer mesh both Phase Field runs stay nearly circular at t = 1, while the Level Set bubble has already flattened. Their outlines also carry small mesh-scale ripples that are absent from the Level Set outline on the same mesh. In the t = 3 overlay the coarse default Phase Field bubble sits visibly higher than the other five.

## Rise velocity, position and shape

![Mean rise velocity, centre of mass and aspect ratio against time for all six runs, with the published reference points.](figures/rise-velocity-and-shape.png)

| Quantity | Level Set 1/40 | Level Set 1/80 | Phase Field 1/40 | Phase Field 1/80 | Phase Field 1/40, χ = 0.01 | Phase Field 1/80, χ = 0.01 | Reference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Peak rise velocity | 0.2374 | **0.2418** | 0.2479 | 0.2690 | 0.2471 | 0.2647 | 0.2417 |
| relative to reference | −1.8% | +0.04% | +2.6% | +11.3% | +2.2% | +9.5% | |
| Time of peak | 0.95 | 0.95 | 0.95 | 1.20 | 0.90 | 1.25 | 0.92 |
| Minimum circularity | 0.8828 | 0.8912 | 0.9720 | 0.9289 | **0.9032** | 0.9131 | 0.9013 |
| relative to reference | −2.1% | −1.1% | +7.8% | +3.1% | +0.2% | +1.3% | |
| Centre of mass at t = 3 | 1.0913 | 1.1015 | 1.1481 | 1.1064 | **1.0844** | 1.1078 | 1.0813 |
| relative to reference | +0.9% | +1.9% | +6.2% | +2.3% | +0.3% | +2.4% | |
| Mean rise velocity, t = 2.5–3 | 0.1980 | 0.2077 | 0.2272 | 0.1908 | 0.1898 | 0.1932 | — |

Mesh sensitivity, coarse relative to fine:

| Method | Late-time mean rise velocity | Centre of mass at t = 3 | Centre-of-mass travel |
| --- | ---: | ---: | ---: |
| Level Set | −4.7% | −0.9% | −1.7% |
| Phase Field, χ = 1 | +19.1% | +3.8% | +6.9% |
| Phase Field, χ = 0.01 | −1.8% | −2.1% | −3.8% |

Capping the time step (Δt ≤ 0.002 for Level Set, ≤ 0.001 for Phase Field) changed every quantity by less than 0.1%, so the remaining differences are spatial and model-parameter effects. The Level Set centre-of-mass error did not decrease monotonically between the two meshes. A third mesh would be needed before claiming asymptotic convergence.

## Why the χ = 0.01 agreement did not survive refinement

COMSOL's Phase Field interface uses a mobility γ = χε² and a mixing energy density λ = 3εσ/(2√2). The diffusion coefficient in the Cahn–Hilliard equation is their combination:

D_pf = γλ/ε² = (3/(2√2)) · χ · ε · σ

With the default ε = h/2 the interface thickness halves when the mesh is refined from 1/40 to 1/80. At fixed χ the interface diffusivity halves with it (from 3.2 × 10⁻³ to 1.6 × 10⁻³ at χ = 0.01). Refining the mesh therefore changed the model as well as the resolution, and the χ = 0.01 fit on the coarse mesh cannot be read as a converged answer.

The data support three conclusions and leave one point open:

- **Level Set is more robust under a fixed parameter rule.** Its interface model has no mobility term. With ε = h/2 and reinitialisation 0.3 on both meshes, the peak rise velocity moved towards the reference with refinement (−1.8% → +0.04%), and area drift stayed below 0.03%.
- **Phase Field mesh studies must scale χ with ε.** Holding χ·ε constant (χ ∝ 1/ε_pf, i.e. χ = 0.02 at h = 1/80) or holding ε fixed while refining are the two consistent ways to separate the mesh error from the model change.
- **Phase Field χ must be calibrated per mesh.** A χ tuned on one mesh is not transferable to another under the default ε = h/2.
- **Open point: mobility alone does not explain the fine-mesh overshoot.** On the 1/80 mesh, cutting χ a hundredfold from 1 to 0.01 reduced the peak-velocity error only from +11.3% to +9.5%. Both fine-mesh Phase Field runs stay round until t ≈ 1 and peak late. That points to the thinner interface itself (ε/D halves) as a second contributor. The runs that would separate the two effects are χ = 0.02 on 1/80 (same χ·ε as the coarse fit) and ε fixed at 0.0125 on the 1/80 mesh.

## Conservation of bubble area

![Relative change of bubble area against time. Level Set stays within 0.03%; default Phase Field loses 0.2–0.3%; Phase Field with χ = 0.01 stays within 0.04% at t = 3 on both meshes.](figures/bubble-area-conservation.png)

| | Level Set 1/40 | Level Set 1/80 | Phase Field 1/40 | Phase Field 1/80 | Phase Field 1/40, χ = 0.01 | Phase Field 1/80, χ = 0.01 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Area change at t = 3 | +0.029% | −0.002% | −0.288% | −0.227% | +0.037% | −0.022% |
| Largest change during run | 0.030% | 0.005% | 0.505% | 0.329% | 0.155% | 0.094% |

The default Phase Field runs lost 0.23–0.29% by t = 3, most of it in the first output interval as the initial profile relaxed. With χ = 0.01 the drift fell to within 0.04% on both meshes. Phase Field conservation therefore depends on the mobility setting, not on the method alone.

## Cost

![Late-time rise velocity, final area change and solver time for each run.](figures/method-summary.png)

| Run | Unknowns solved | Time steps | Solver time (s) |
| --- | ---: | ---: | ---: |
| Level Set 1/40 | 13,284 | 310 | 97 |
| Level Set 1/80 | 52,164 | 661 | 684 |
| Phase Field 1/40 | 16,605 | 717 | 75 |
| Phase Field 1/80 | 65,205 | 1,352 | 704 |
| Phase Field 1/40, χ = 0.01 | 16,605 | 483 | 57 |
| Phase Field 1/80, χ = 0.01 | 65,205 | 851 | 292 |

## What this means for two-phase cooling work

- Level Set is the starting choice for the boiling-bubble model that follows, because its settings can stay fixed while the mesh is refined.
- A Phase Field result should be reported with its χ, its ε and the scaling rule used between meshes. Agreement on a single mesh is not evidence of accuracy.
- Gas-volume drift matters in boiling, where void fraction sets pressure drop. Bubble-area change should be monitored in every run.
- The water–steam density ratio at 1 atm is about 1600, against 10 here. Parasitic currents, time-step limits and film resolution will be much more demanding in a channel-boiling model.
- Any two-phase cold-plate prediction will still need bench calibration of heat-transfer coefficient and pressure drop.

## Status and next steps

Numerical verification against a published benchmark only; no measurements. Planned next: Phase Field at χ = 0.02 on the 1/80 mesh and at fixed ε, a third mesh (h = 1/160) for Level Set, then a heated-wall boiling bubble built on Level Set.

Reference: S. Hysing et al., "Quantitative benchmark computations of two-dimensional bubble dynamics", *International Journal for Numerical Methods in Fluids* 60 (2009) 1259–1288.
