# Reflection — shear force, bending moment, and self-weight

## What changed since your last pass (01)

We used the same 128.20 gf from our 01.

P = 128.20 gf
Arm length, L = 120 mm
M(0) idealized = 15384.00 gf·mm

Analysis 1 — flat plate
Material: Aluminum
Part: Online Metals 6061 Aluminum Flat Bar
Width x thickness = 15.0 x 2.0 mm
Density = 2.70 g/cm³
Area, A = 30.0 mm²
w0 = 0.0810 gf/mm
Total arm self-weight = 9.72 gf
M(0) with self-weight = 14800.80 gf·mm
Change in M(0) = -3.79%

Analysis 2 — round tube
Material: Carbon Fiber
Part: DragonPlate 10mm OD Hollow Carbon Fiber Tube
Outer diameter x wall thickness = 10 mm OD x 1.35 mm wall
Density = 1.55 g/cm³
Area, A = 36.69 mm²
w0 = 0.0569 gf/mm
Total arm self-weight = 6.83 gf
M(0) with self-weight = 14974.58 gf·mm
Change in M(0) = -2.66%

## Comparing the two

- Which of your two candidates has the lower M(0) — the plate or the tube? The aluminum flat plate at 4800.80 gf·mm
- Your best guess as to why: It is mostly driven by the mass / self-weight magnitude, which comes down to a combination of both material density and cross-sectional area. Because the Aluminum plate has a higher self-weight it counteracts more of the upward motor thrust yielding a lower net bending moment
- Is self-weight actually negligible for a build this size?: Yes, for a small 120 mm drone arm, self-weight is largely negligible. For it to no longer become negligible we would need a longer arm, or a much heavier or denser material and a smaller motor thrust.

## Anything still hard to pin down

The manufacturing for an Aluminum plate is a caveat that we haven't tackled yet. I understand with the carbon fiber there's options such as 3D Printing filament (Which also has it's own disadvantages eg . layer height and instability) but it's much easier to get my hands on as opposed to a CNC machine and a plate of Aluminum to cut and source. The Idea Shop and The Fabrication center is known to have those machines but the Fabrication center is strictly off limits to any engineering students, and the Idea Shop's wood shop area remains closed. 
