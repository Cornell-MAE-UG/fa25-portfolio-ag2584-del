---
layout: default
title: MAE 3270
image: /assets/images/3270/wrench_cad.png
permalink: /projects/3270project
---

# Beam Torque Wrench Design: MAE 3270 Design Project

The final project for MAE 3270 (Mechanics of Engineering Materials) was the design of a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The design goal was to maximize the deflection of the handle at the rated torque, which sets the sensitivity of the wrench. The project combined materials selection, static strength, fracture mechanics, fatigue, hand calculations, CAD and finite element analysis (ANSYS).

My final design uses a **Ti-6Al-4V** handle and deflects about **1.6 in** at 600 in-lbf, nearly 4 times the 0.42 in of the provided baseline. It meets every safety factor and weighs about **0.67 lb**, compared with 1.04 lb for the baseline.

## Requirements

| Requirement | Value |
| --- | --- |
| Load point deflection at 600 in-lbf | at least 1.0 in (objective: maximize) |
| Yield / brittle failure safety factor | at least 2.0 |
| Crack growth safety factor (0.04 in edge crack) | at least 2.0 |
| Fatigue safety factor (±600 in-lbf, 10^5 cycles, R = −1) | at least 1.5 |
| Secondary goals | low cost, machinability, low weight, recyclable, corrosion resistant |

The handle is modeled as a cantilever clamped at the drive, with a lateral load P = T / L applied at L = 16 in from the drive. For a rectangular section of thickness b and in-plane width h:

- I = b h³ / 12
- σ_max = 6 T / (b h²)
- δ = P L³ / (3 E I)
- K_I = 1.12 σ_max √(πa), with a = 0.04 in

These relations were coded in a Python script used for all design iterations. The script reproduces the baseline numbers given in the assignment exactly (0.421 in, 35.56 ksi, safety factors 10.4 / 1.06 / 4.22).

## Material Selection

Substituting the bending stress into the deflection eliminates I:

**δ = (2/3) (σ_allow / E) (L² / h)**

At a fixed geometry, deflection is maximized by maximizing the material index **M1 = σ_f / E**, where σ_f is the governing failure strength. Repeating the argument with the fracture limit gives **M2 = K_IC / E**. Any material can reach 1 in of deflection if the handle is made thin enough. What the material decides is how large and heavy the handle must be to get there. Eliminating b and h from the mass m = ρbhL gives:

**m = 9 T δ ρ E / (σ_allow² L)**, so the mass index is **M3 = σ_allow² / (ρE)**

The allowable stress for each material is the smallest of σ_y / 2, σ_f / 1.5 and K_IC / (2 × 1.12 √(πa)).

| Material | E (Msi) | σ_y (ksi) | K_IC (ksi√in) | σ_f at 10^5 (ksi) | σ_allow (ksi) | Governs | M1 = σ_f/E | M3 (relative) | Cost ($/lb) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Ti-6Al-4V (annealed)** | 16.5 | 128 | 55 | 80 | 53.3 | Fatigue | 4.85e-3 | 1077 | ~9 |
| M42 steel (baseline) | 32.0 | 370 | 15 | 150 | 18.9 | Fracture | 4.69e-3 | 38 | 6 |
| 4340 steel (Q&T) | 29.7 | 200 | 55 | 95 | 63.3 | Fatigue | 3.20e-3 | 476 | ~0.6 |
| 17-4PH stainless (H1025) | 28.5 | 155 | 80 | 85 | 56.7 | Fatigue | 2.98e-3 | 400 | ~2.2 |
| 7075-T6 aluminum | 10.4 | 73 | 26 | 30 | 20.0 | Fatigue | 2.88e-3 | 381 | ~1.7 |

M42 has a high strength-to-stiffness ratio, but its very low fracture toughness limits it to 18.9 ksi. This is why the baseline fails the crack growth requirement. Ti-6Al-4V has the highest M1 and by far the highest M3, so it gives the most deflection for the least weight. It also has excellent corrosion resistance and is recyclable. Its drawbacks are cost and poor machinability. 17-4PH stainless is the best low-cost alternative, at about 1.19 in of deflection. Polymers and composites were excluded because of creep (the zero point of the wrench would drift) and limited fatigue data.

## Baseline Design (M42 steel, h = 0.45 in, b = 0.50 in)

| Quantity | Hand calculation | FEM |
| --- | --- | --- |
| Maximum normal stress (ksi) | 35.56 (handle root, outer fiber) | 67.2 tension / −66.7 compression (where the drive meets the handle) |
| Normal stress on handle faces near the drive (ksi) | ±33–35.6 | about ±22–37 |
| Maximum von Mises stress (ksi) | — | 176.9 (where the drive meets the handle) |
| Load point deflection (in) | 0.421 | 0.467 |
| Safety factor, strength | 10.4 | 2.09 at the von Mises peak |
| Safety factor, crack growth | 1.06 (fails) | |
| Safety factor, fatigue | 4.22 | |
| Weight / material cost | 1.04 lb / $6.26 | |

<img src="{{ '/assets/images/3270/baseline_deformation.png' | relative_url }}" alt="Baseline total deformation" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/baseline_normal_z.png' | relative_url }}" alt="Baseline normal stress along the handle axis" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/baseline_von_mises.png' | relative_url }}" alt="Baseline von Mises stress" style="max-width:100%;" />

### How do the FEM and hand-calculated maximum normal stresses compare?

The FEM maximum normal stress (67.2 ksi) is about 1.9 times the hand calculation (35.56 ksi), and the von Mises peak (176.9 ksi) is about 5 times. The two are not measuring the same thing, for three reasons:

1. **A sharp corner.** The FEM peak sits at the sharp 90° corner where the drive meets the handle. In linear elasticity this is a stress singularity: the peak keeps rising as the mesh is refined, so it reflects this particular mesh rather than a real material stress. A fillet would give a finite value.
2. **Torsion in the drive.** The drive square carries the full 600 in-lbf in torsion: τ = T / (0.208a³) = 54.7 ksi, a nominal von Mises stress of 94.7 ksi. Beam theory treats the drive as a rigid clamp and never sees this.
3. **A small load path.** The load passes into the handle through the 3/8 in footprint of the drive on its top face, creating a 3D stress state that beam theory (plane sections remain plane) cannot capture.

Away from the drive the two methods agree. The handle faces show about ±22–37 ksi of bending stress, in tension on one side and compression on the other, consistent with the hand calculation.

### How do the FEM and hand-calculated displacements compare?

The FEM deflection (0.467 in) is 11% larger than the hand calculation (0.421 in). The hand calculation clamps the handle rigidly across its full section at the drive. In the FEM only the top 0.4 in of the drive is fixed, so the root of the handle can move:

1. **Drive twist.** The 0.1 in of drive between the fixed region and the handle twists by about 0.0017 rad. That rotation adds about 0.028 in at the load point.
2. **Local root rotation.** The handle is attached only through the 3/8 in drive footprint, so its root section deforms and rotates locally. This accounts for most of the remaining 0.02 in.

Shear deformation is negligible (L/h ≈ 36). A coarse mesh would make the model stiffer, not softer, so refining the mesh would not close the gap.

## My Design

<img src="{{ '/assets/images/3270/wrench_cad.png' | relative_url }}" alt="CAD model of the improved design" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/wrench_dimensions.png' | relative_url }}" alt="CAD sketch with key dimensions" style="max-width:100%;" />

| Feature | Dimension |
| --- | --- |
| Drive center to load point, L | 16.0 in |
| Handle width (in-plane), h | 0.30 in, from the load point to 15.5 in |
| Handle thickness, b | 0.80 in |
| Head block | 0.50 in wide × 1.0 in long × 0.80 in thick, centered on the drive (15.5 to 16.5 in) |
| Drive square | 3/8 × 3/8 in, 0.50 in tall |
| Overall length | 16.5 in |

*Note on the head block:* the hand-calculation design assumed a 0.5 in long head. The CAD head was lengthened to 1.0 in, partly for appearance and partly to give the 3/8 in drive more material around it. Because more of the 16 in arm is now the stiff head, the predicted deflection drops from 1.72 in to 1.60 in. The handle stress at the step drops from 50.0 ksi to 48.4 ksi. All requirements are still met. The hand-calculation results below are for the geometry as modeled in CAD.

### Material

The design uses annealed **Ti-6Al-4V (Grade 5)**: E = 16.5 Msi, ν = 0.34, σ_y = 128 ksi, K_IC = 55 ksi√in, fatigue strength about 80 ksi at 10^5 cycles (R = −1), density 0.160 lb/in³. It was chosen for having the highest strength-to-stiffness ratio of the candidates, for its fracture toughness (3.7 times that of M42), and for its corrosion resistance.

The drive square sees a torsional stress of 54.7 ksi at rated torque, whatever the handle is made of. In Ti-6Al-4V this gives a von Mises yield safety factor of only 1.35. A production version should use a hardened 4340 steel drive insert, which gives a safety factor of 2.11, as commercial wrenches do. For simplicity, the FEM model uses Ti-6Al-4V for every body.

### Results

| Quantity | Hand calculation | Requirement | FEM |
| --- | --- | --- | --- |
| Load point deflection (in) | 1.60 | at least 1.0 | TBD |
| Sensitivity (in per 100 in-lbf) | 0.267 | | TBD |
| Max normal stress in the handle (ksi) | 48.4 (at the step to the head) | | TBD |
| Safety factor, strength | 2.64 | at least 2.0 | |
| Safety factor, crack growth | 2.86 | at least 2.0 | |
| Safety factor, fatigue | 1.65 | at least 1.5 | |

### FEM setup

The top face of the drive was fixed. A 37.5 lbf force (600 in-lbf / 16 in) was applied laterally (+X in ANSYS) on the end face of the handle. All bodies were assigned Ti-6Al-4V, and the mesh used a global element size of 0.1 in.

<img src="{{ '/assets/images/3270/design_bcs.png' | relative_url }}" alt="Loads and boundary conditions" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_normal_z.png' | relative_url }}" alt="Normal stress contour of the improved design" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_deformation.png' | relative_url }}" alt="Total deformation of the improved design" style="max-width:100%;" />

### Weight, cost and sustainability

| Item | Value |
| --- | --- |
| Weight | about 0.67 lb (baseline 1.04 lb) |
| Material cost | about $6.00 at about $9/lb for Ti-6Al-4V |
| Recyclability | Recyclable |
| Fresh water corrosion resistance | Excellent |
| Machinability | Poor: needs slow speeds, sharp carbide tooling and flood coolant |

Most of the cost of this design is machining rather than material. The handle is a simple bar, so most of it can be cut from standard flat stock, with only the head machined.

## Reflection

**What other environmental, economic, safety or aesthetic factors would you consider?** For safety: how the wrench fails under overload (gradually rather than by snapping), a grip that keeps the hand off the beam, scale readability, and calibration drift over the wrench's life. For economics: machining time and tool wear in titanium, batch size, and whether forging or near-net-shape bar would lower cost. For the environment: titanium's high embodied energy, which makes long service life and recovery at end of life important. Ergonomics and appearance also matter, along with accuracy standards such as ISO 6789.

**What additional information, knowledge and skills would you need?** Lot-specific material data (fatigue curves, notch sensitivity, surface finish effects), manufacturing knowledge (titanium machining, press fits, heat treatment and plating of the drive), tolerancing and GD&T, cost estimating from real supplier quotes, calibration and fatigue testing of prototypes, and product liability requirements.

**Beyond searching online, how would you acquire that knowledge?** By learning from experienced engineers and machinists; getting quotes and process guidance directly from material suppliers and machine shops; using handbooks and standards such as the ASM Handbooks, MMPDS, Shigley's, Roark's and ISO 6789; taking apart and testing competitors' tools; taking short courses in GD&T and machining; and building and testing prototypes.

**Why is lifelong learning essential for engineers?** Materials, manufacturing methods, software and standards all change over a career, and a design is only as good as what its engineer knows about the current options. This project showed it at a small scale: the first-cut design depended on property data, on a failure mode in the drive that the simple beam model missed, and on cost and sustainability data that no single course covers. I plan to keep learning through hands-on project work, professional societies, the FE exam, and mentors who have spent years in industry.

*Hand calculations were performed with a Python design script; FEM was performed in ANSYS Mechanical 2026 R1; CAD was modeled in SolidWorks.*