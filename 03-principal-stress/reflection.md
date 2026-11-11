# Reflection — principal stresses at two stations

## Carried forward from 02

- Plate width, b (mm): 15.0
- Plate thickness, h (mm): 2.0
- Material (CF or aluminum): Aluminum (6061)
- V(0), self-weight included, from `02` (gf): 118.48
- M(0), self-weight included, from `02` (gf·mm):14800.80
- V(60), self-weight included, from `02` (gf):123.34
- M(60), self-weight included, from `02` (gf·mm):7546.20

## Cross-section properties (same at both stations)

- Area, A = b h (mm²):30.0
- Moment of inertia, I = b h^3 / 12 (mm^4):10.0
- c = h / 2 (mm): 1.0

## Root (x = 0)

**Neutral axis**
- tau_xy = 1.5 V(0) / A (gf/mm²): 5.92
- sigma_1 (gf/mm²): 5.92
- sigma_2 (gf/mm²): -5.92
- theta_p (degrees): 45
- sigma_vM (gf/mm²): 10.26

**Top surface**
- sigma_x = 6 M(0) / (b h^2) (gf/mm²): 1480.08
- sigma_1 (gf/mm²): 1480.08
- theta_p (degrees): 0
- sigma_vM (gf/mm²): 1480.08

## Mid-span (x = 60 mm)

**Neutral axis**
- tau_xy = 1.5 V(60) / A (gf/mm²):6.17
- sigma_1 (gf/mm²):6.17
- sigma_2 (gf/mm²):-6.17
- theta_p (degrees):45.0
- sigma_vM (gf/mm²):10.68

**Top surface**
- sigma_x = 6 M(60) / (b h^2) (gf/mm²):754.62
- sigma_1 (gf/mm²):754.62
- theta_p (degrees): 0.0
- sigma_vM (gf/mm²):754.62

## Sanity checks

- Root neutral axis: does sigma_1 - sigma_2 equal 2 * tau_xy? (yes/no, and
  the two numbers):Yes, 5.92 - (-5.92) = 11.84 gf/mm² and 2 * 5.92 = 11.84 gf/mm² (exact: 11.85 gf/mm²). 
- Root top surface: does sigma_1 equal your sigma_x there? (yes/no): Ye
- Mid-span neutral axis: does sigma_1 - sigma_2 equal 2 * tau_xy? (yes/no):Yes
- Mid-span top surface: does sigma_1 equal your sigma_x there? (yes/no):Yes
- Did both top-surface sigma_vM values come out equal to their sigma_x?
  (yes/no):Yes

## Root vs. mid-span — thinking ahead to FEA

- Which of your four points has the largest sigma_vM, and does that match
  what you'd expect (the root generally carries more moment than
  mid-span)?
The root top surface has the largest sigma_vM (1480.08) which does match the expections because the beam under upward tip thrust carries its max bending moment at the base/ root.

- Given the Saint-Venant framing in the instructions: when you eventually
  check these hand-calc numbers against an FEA model of the same arm,
  which station do you expect to match more closely, and why? What
  specifically about the root makes it a worse fit for the beam-theory
  idealization than mid-span?
The mid-span station (x = 60 mm) will match the FEA model much more closely because it sits 60 mm (30 beam thicknesses) away from both the root constraint. The root is a worse fit a fixed 3D constraint prevents lateral Poisson contraction across the 15 mm width and creates sharp local stress at the corners, where the convertable drone's physical arm root will also have bolts and holes, hinge pins for the servo linkage which will add further stress.

- What would you actually be looking at in an FEA contour plot to make
  that comparison — the same sigma_vM number, or something else?
We will look directly at the von Mises stress around the tap face at the mid span (x=60mm mark) from the edges and compare to our calculated value of 754.62gf/mm.

## Anything still hard to pin down

Pivot Joint Stress Concentrations at the Root, in our calculations we tread the arms as a solid rectangle however for my actual drone the front arms will pivot on a hinge driven by the servo which will reduce the cross sectional area and expose those areas to stress concentration.

Also the mid air frame morph would change the bending moment, which we have not taken into account or have calculated yet.

Also this is all calculated on the assumption that the morphing/ moving of the arm will maintain it's balance mid air. Which I have not figured out yet :/
