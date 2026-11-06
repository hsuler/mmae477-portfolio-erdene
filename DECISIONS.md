# Design Decision Log

Every consequential design decision gets a row **when it is made**, not
reconstructed later. This log is the backbone of every design review and
defense this semester, they ask exactly these questions.

| # | Date | Decision | Alternatives considered | Criteria used | Evidence (link) | Assumptions still uncertain |
|---|---|---|---|---|---|---|
| 1 | Sep 3 | Sizing track: Track B (human-piloted) over Track A | Track A (autonomous with companion computer, camera, GPS), Track B (human-piloted) | component availability, baseline mass budget, cost, build simplicity | `00-drone-sizing-exercise/sizing-table.csv` : Track B lands at 489.4 g onboard mass and $176.18 cost without autonomy overhead | how 489.4 g and $176.18 compare to final course structural and endurance limits, not yet tested |
| 2 | Sep 10 | Initial powertrain: EMAX ECO II 2207 (1700KV), SpeedyBee F405 V4 stack, 4S 1500mAh LiPo | 3S vs 6S LiPo, 1806/2004 motors, separate single ESCs | hover margin <= 35% of max thrust, published thrust datasheet, 30x30 mounting | `01-precision-sizing/sizing-table.csv` : W = 489.4 g gives T_hover = 122.35 gf per motor (~10.6% of 1150 gf max thrust) | EMAX datasheet omits throttle % and RPM at intermediate hover steps; real wiring mass is estimated at 20 g |
| 3 | Sep 17 | Arm cross-section & material: 10×1.35 mm carbon fiber tube and 12×2 mm 6061 aluminum flat bar | solid aluminum rod, thicker 3 mm aluminum bar, carbon flat plate | root bending moment M(0) with self-weight, density, machinability | `02-shear-moment/calc-table.csv` : carbon tube self-weight adds only 3.50% to M(0) vs 3.99% for aluminum plate | treats motor thrust as a pure point load at L = 120 mm; ignores motor mount hardware and wire mass along the arm |
| 4 | Sep 24 | Critical stress location: top surface at arm root (x = 0, y = c) | mid-span cross-section (x = L/2), neutral axis (y = 0) | maximum principal stress sigma_1 and von Mises stress under hover load P = 122.35 gf | `03-principal-stress/reflection.md` : root bending stress dominates transverse shear by more than 20x for L/h >> 1 | assumes uniform prismatic beam without stress concentrations from mounting bolts or root cutout transitions |
| 5 | Oct 1 | Arm stiffness check: 12×2 mm Al 6061 cantilever beam validated against 3D FEA | 15×2 mm flat bar, 12×3 mm flat bar, hollow rectangular tube | tip deflection <= 1.0 mm under hover load, agreement between Euler-Bernoulli hand calc and FEA | `04-deflection/deflection-table.csv` : FEA deflection (0.9749 mm) is within 2.28% of hand calc (0.9976 mm) | assumes perfectly rigid fixed wall at the arm root; real central hub compliance not yet included |
| 6 | Oct 8 | Arm-to-body junction: 2 mm root fillet over sharp 90° interior corner | sharp 90° corner, 1 mm fillet, 2 mm fillet | mesh convergence stability, peak von Mises stress at full throttle (FoS >= 2 on yield) | `05-frame-fea/fea-results.csv` : 2 mm fillet converges across mesh refinements while sharp corner diverges (singularity) | models frame as isotropic metal/plastic in Inventor; woven carbon fiber layup anisotropy not yet verified |
| 7 | Oct 22 | 3D arm loading & truss geometry: Pratt/Warren 2D truss and 3D combined bending + yaw torque check | solid rectangular beam, X-braced truss, unbraced frame | axial member force minimization, combined von Mises stress with reaction torque Q/T = 15 mm | `07-forces-moments/results.csv` : bending moment M_z = P·L dominates torsional shear from aerodynamic reaction torque Q | assumes Q/T = 15 mm at hover; actual propeller drag torque constant not yet measured on bench |
| 8 | Oct 29 | Final closed-loop powertrain: T-Motor Velox V2207 V3 (2550KV), T5143S-3 props, Tattu 4S 1550mAh 120C LiPo | EMAX ECO II 2207 (1700KV/2400KV), HQProp Ethix S5, generic 1500mAh 4S LiPo | T_hover/T_max <= 35%, hover throttle < 60%, ESC >= 1.2·I_max, battery >= 4·I_max, hover time >= 5 min | `08-motor-sizing/results.csv` : meets all 5 criteria at W = 481.8 g (10.22% margin, 16.2% throttle, 7.88 min hover) | hover current (2.36 A) is linearly interpolated below the 20% throttle table row; in-flight voltage sag not yet measured |

**A good row survives the question: "Why should I believe this was the right
call?"** If the evidence link is empty, the decision isn't defensible yet.
That's a to-do, and the last column says what must be modeled or measured
before it's settled.

> **Pairs (exercise 10):** both partners keep the same rows for the pair's
> decisions. A change from your earlier individual design (motor, KV,
> propeller, cell count, battery, ESC, frame material) needs a row.
