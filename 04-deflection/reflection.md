# Reflection — beam deflection, hand calc vs. Inventor

## Carried forward from 02 and 03

- Plate width, b (mm):15.0
- Plate thickness, h (mm):2.0
- Material (CF or aluminum):Aluminum (6061-T6)
- P = T_hover (gf):128.20 (1.2572 N in Inventor)
- I = b h^3 / 12 (mm^4), from `03`:10.0

## Young's modulus

- E, from a datasheet or reference (GPa):68.9
- Source (link or citation):ASM Aerospace Specification Metals / MatWeb 6061-T6 Aluminum Datasheet (https://asm.matweb.com/search/SpecificMaterial.asp?bassnum=MA6061T6) and Autodesk Inventor Material Library (Aluminum 6061).
- E converted to gf/mm^2 (E_GPa x 101,972):7,025,870.8

## Hand calc

- EI (gf*mm^2):70,258,708.0
- y_hand = P L^3 / (3 E I), L = 120 mm (mm):1.0510 mm

## Inventor model and simulation

- Material assigned in Inventor (exact match, or closest substitute — say
  which):Aluminum 6061 (exact match)
- Constraint and load setup (brief description — confirms it matches the
  hand-calc assumptions):Applied a fixed constraint to the 15x20 mm rectangle root face at x=0mm and perpendicular upward force of 1.2575 N over the 15.0 x 2.0 mm tip face at x = 120. Gravity wasn't taken into account.
- y_fea, maximum displacement (mm):1.0320 mm
- % difference between y_fea and y_hand:-1.81%
- If the % difference is large (over ~25%), what did you check, and what
  did you find?

## Stress check: root vs. mid-span

- sigma_vM, root, top surface — hand value (from `03`) (gf/mm^2): 1480.08 (or 1538.40  without self-weight
- sigma_vM, root, top surface — Inventor probe (gf/mm^2):1713.13
- sigma_vM, mid-span (x = 60 mm), top surface — hand value (from `03`)
  (gf/mm^2): 754.62
- sigma_vM, mid-span, top surface — Inventor probe (gf/mm^2):768.87
- Which station's hand and FEA values agree more closely?: Mid-span (x = 60 mm) agrees much more closely
- Does this match the prediction you made in `03`'s "thinking ahead to
  FEA" section? If not, what do you think explains the difference? Yes, this matches our 03 Saint-Venant prediction. At x=60 the bending dominates.

## Anything still hard to pin down

The Inventor model has the root face rigid, when our actual convertible drone arm mounts via M3 fasteners and pivot bearings in a 3D-printed PA6-CF bracket, which will introduce slight rotational compliance at the root
