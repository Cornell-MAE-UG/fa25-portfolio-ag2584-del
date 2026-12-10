---
layout: default
title: MAE 3270
image: /assets/images/3270/wrench_cad.png
permalink: /projects/3270project
---

# Beam Torque Wrench Design: MAE 3270 Design Project

The final project for MAE 3270 (Mechanics of Engineering Materials) was the design of a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The design goal was to maximize the deflection of the handle at the rated torque, which sets the sensitivity of the wrench. The project combined materials selection, static strength, fracture mechanics, fatigue, hand calculations, CAD and finite element analysis (ANSYS).

My final design is a one-piece **AISI 4340 steel** wrench (oil quenched and tempered at 205 °C, powder coated). It deflects **1.06 in** at 600 in-lbf (FEM), 2.5 times the 0.42 in of the provided baseline. It meets every required safety factor, including a fatigue life of 5 × 10^5 cycles (5 times the required 10^5), and was quoted at **$78 per wrench** for a batch of 100. Titanium scored best on the material indices, but it lost on cost and on galling against hardened sockets, as described below.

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
| Ti-6Al-4V (annealed) | 16.5 | 128 | 55 | 80 | 53.3 | Fatigue | 4.85e-3 | 1077 | ~9 |
| M42 steel (baseline) | 32.0 | 370 | 15 | 150 | 18.9 | Fracture | 4.69e-3 | 38 | 6 |
| **4340 steel (OQ&T 205 °C, Granta)** | 29.7 | 241.6 | 45.5 | 129.0 | 57.3 | Fracture | 4.34e-3 | 390 | ~0.6 |
| 17-4PH stainless (H1025) | 28.5 | 155 | 80 | 85 | 56.7 | Fatigue | 2.98e-3 | 400 | ~2.2 |
| 7075-T6 aluminum | 10.4 | 73 | 26 | 30 | 20.0 | Fatigue | 2.88e-3 | 381 | ~1.7 |

M42 has a high strength-to-stiffness ratio, but its very low fracture toughness limits it to 18.9 ksi. This is why the baseline fails the crack growth requirement. Ti-6Al-4V has the highest M1 and by far the highest M3, so it gives the most deflection for the least weight. It also has excellent corrosion resistance and is recyclable. Its drawbacks are cost and poor machinability. Hardened 4340 has the second-highest M1, a fraction of titanium's cost, and good machinability, and its corrosion weakness is solved with a coating. The final choice between the two is made in the design iterations below. Polymers and composites were excluded because of creep (the zero point of the wrench would drift) and limited fatigue data.

## Baseline Design (M42 steel, h = 0.45 in, b = 0.50 in)

**FEM setup:** the provided baseline geometry was analyzed in ANSYS Mechanical as a linear static structural model. Material: M42 steel, E = 32 Msi, ν = 0.29. The upper 0.4 in of the drive was fixed (it is clamped by the socket). A 37.5 lbf lateral force (600 in-lbf / 16 in) was applied at the end of the handle. The mesh was multizone (hex) elements, with a global size of 0.25 in and 0.06 in on the drive. The hand calculation treats the handle as an Euler-Bernoulli cantilever rigidly clamped at the drive.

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

### Design iterations

The design went through three versions. Each one was analyzed by hand and in FEM:

| Version | Material | Handle (h × b) | FEM deflection | Outcome |
| --- | --- | --- | --- | --- |
| 1 | Ti-6Al-4V (aged) | 0.30 × 0.80 in | 1.65 in | Passes everything, but production cost is about 3 times higher (over the quoting limit for 100 parts), and titanium galls against steel sockets |
| 2 | 4340 steel | 0.30 × 0.80 in | 0.88 in | Cheap, but fails the 1 in deflection requirement |
| **3 (final)** | **4340 steel** | **0.28 × 0.80 in** | **1.06 in** | **Passes every requirement at $78 per wrench** |

Going from titanium to steel roughly halved the deflection, because steel is 1.8 times stiffer. Narrowing the handle from 0.30 to 0.28 in brought the deflection back over 1 in. The width could not go much lower: the crack growth check caps the handle stress at 57 ksi in 4340, and narrowing raises the stress. The final design sits close to both limits, with crack growth governing.

<img src="{{ '/assets/images/3270/iter1_ti_deformation.png' | relative_url }}" alt="Version 1, Ti-6Al-4V: 1.65 in deflection" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/iter2_4340_deformation.png' | relative_url }}" alt="Version 2, 4340 at 0.30 in width: 0.88 in deflection" style="max-width:100%;" />

### Final geometry

<img src="{{ '/assets/images/3270/wrench_cad.png' | relative_url }}" alt="CAD model of the wrench" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/wrench_dimensions.png' | relative_url }}" alt="CAD sketch with key dimensions" style="max-width:100%;" />

| Feature | Dimension |
| --- | --- |
| Drive center to load point, L | 16.0 in |
| Handle width (in-plane), h | 0.28 in, from the load point to 15.5 in |
| Handle thickness, b | 0.80 in |
| Head block | 0.50 in wide × 1.0 in long × 0.80 in thick, centered on the drive (15.5 to 16.5 in) |
| Drive square | 3/8 × 3/8 in, 0.50 in tall |
| Overall length | 16.5 in |
| Fillet, drive to head | r = 0.03 in |
| Fillet, handle to head step | r = 0.25 in (both sides) |

The head block is 1.0 in long, centered on the drive. It gives the 3/8 in drive material on every side, and it keeps the highest handle stress at the step, 0.5 in from the drive, instead of at the drive itself.

### Material: AISI 4340, oil quenched and tempered at 205 °C

| Property (Ansys Granta) | Value |
| --- | --- |
| Young's modulus, E | 29.7 Msi |
| Yield strength, σ_y | 241.6 ksi |
| Ultimate strength, σ_u | 261.9 ksi |
| Fatigue strength, R = −1, at 10^5 / 5 × 10^5 / 10^7 cycles | 129.0 / 116.1 / 95.2 ksi |
| Fracture toughness, K_IC | 45.5 ksi√in (50 MPa√m) |
| Density | 0.2836 lb/in³ |

<img src="{{ '/assets/images/3270/material_4340.png' | relative_url }}" alt="Ansys Granta record for 4340 tempered at 205 C" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/sn_4340.png' | relative_url }}" alt="S-N curve for 4340, R = -1" style="max-width:100%;" />

Why 4340 instead of titanium:

- **Cost.** A batch of 100 one-piece 4340 wrenches was quoted on Xometry at $7,818, or **$78.18 each**, including a powder coat finish. The same batch in titanium exceeded Xometry's $20,000 online order limit, roughly 3 times the cost per wrench.
- **Galling and wear at the drive.** The drive is the only part that touches the socket, and sockets are hardened, chrome-plated alloy steel. Titanium galls and wears against steel under repeated sliding contact, and I have seen this firsthand: on my Baja SAE team's steering rack, the titanium rack wore down against the steel pinion. A hardened 4340 drive is as hard as the socket, so it holds its corners.
- **Corrosion.** Titanium's main remaining advantage is corrosion resistance. Here the powder coat protects the steel.
- **Strength.** Tempered at 205 °C, 4340 is very strong (σ_y = 242 ksi). That strength also covers the drive torsion, which a titanium drive could not carry at a safety factor of 2.

<img src="{{ '/assets/images/3270/xometry_quote.png' | relative_url }}" alt="Xometry quote: 100 wrenches in 4340, $78.18 each" style="max-width:100%;" />

### Hand calculations

The handle is 0.28 in wide up to the step at 15.5 in, and the 0.50 in head runs from there to the drive. Integrating the bending moment over the two sections gives the deflection:

**δ = (P / E) [ (15.5³ / 3) / I_handle + ((16³ − 15.5³) / 3) / I_head ] = 1.09 in**

The highest handle stress is at the step, where the moment is P × 15.5 = 581 in-lbf:

**σ = 6M / (b h²) = 6 × 581 / (0.80 × 0.28²) = 55.6 ksi**

The drive square carries the full torque in torsion:

**τ = T / (0.208 a³) = 600 / (0.208 × 0.375³) = 54.7 ksi**, which is a von Mises stress of √3 τ = 94.7 ksi.

### FEM setup

The top face of the drive was fixed, and a 37.5 lbf force (600 in-lbf / 16 in) was applied laterally on the end face of the handle. The model is one body in 4340, meshed with tetrahedral elements and refined at both fillets.

<img src="{{ '/assets/images/3270/design_bcs.png' | relative_url }}" alt="Loads and boundary conditions" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_mesh.png' | relative_url }}" alt="Mesh" style="max-width:100%;" />

Fillets were added at both sharp corners. A sharp corner is a stress singularity in linear elasticity: its peak keeps rising as the mesh is refined, as the baseline showed. The 0.25 in radius at the step is the larger of the two because the highest handle stress occurs there; it keeps the stress concentration factor to about 1.1. The drive fillet is limited to about 0.04 in by the 0.0625 in of head on each side of the drive.

### Results

| Quantity | Hand calculation | FEM | Requirement |
| --- | --- | --- | --- |
| Load point deflection (in) | 1.09 | **1.065** (−2.3%) | at least 1.0 ✓ |
| Sensitivity (in per 100 in-lbf) | 0.182 | 0.178 | |
| Normal stress on the handle at the step (ksi) | ±55.6 | −33 to −57 (compression face contour band) | |
| Max normal stress anywhere (ksi) | — | 108.5 / −103.8 (few nodes at the drive fillet) | |
| Max von Mises stress anywhere (ksi) | — | 191.1 (few nodes at the drive fillet) | |
| Weight (lb) | 1.12 | | |

<img src="{{ '/assets/images/3270/design_deformation.png' | relative_url }}" alt="Total deformation: 1.065 in" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_normal_z.png' | relative_url }}" alt="Normal stress along the handle axis near the drive" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_von_mises.png' | relative_url }}" alt="Von Mises stress near the drive" style="max-width:100%;" />

The FEM deflection is within 2.3% of the hand calculation. The handle stress near the step matches the hand value. The extreme values sit on a few nodes at the 0.03 in drive fillet, with sharp jumps from one element to the next. As the mesh refinement section shows, they do not converge, so they are not used for the design checks.

## Safety Factor Summary

| Check | Location | Stress | Strength | Safety factor | Required |
| --- | --- | --- | --- | --- | --- |
| Yield (ductile, von Mises) | Handle at step | 55.6 ksi | σ_y = 241.6 ksi | **4.35** | 2.0 ✓ |
| Yield (ductile, von Mises) | Drive, torsion | 94.7 ksi | σ_y = 241.6 ksi | **2.55** | 2.0 ✓ |
| Crack growth, a = 0.04 in | Handle at step | K_I = 22.1 ksi√in | K_IC = 45.5 ksi√in | **2.06** | 2.0 ✓ |
| Crack growth, a = 0.04 in | Drive, torsion | K_I = 21.7 ksi√in | K_IC = 45.5 ksi√in | **2.10** | 2.0 ✓ |
| Fatigue, 10^5 cycles | Handle at step | 55.6 ksi | 129.0 ksi | **2.32** | 1.5 ✓ |
| Fatigue, 10^5 cycles | Drive (max principal = τ) | 54.7 ksi | 129.0 ksi | **2.36** | 1.5 ✓ |
| Fatigue, 5 × 10^5 cycles | Handle at step | 55.6 ksi | 116.1 ksi | **2.09** | 1.5 ✓ |
| Fatigue, 5 × 10^5 cycles | Drive (max principal = τ) | 54.7 ksi | 116.1 ksi | **2.12** | 1.5 ✓ |

## Fracture and Crack Growth

The requirement assumes a 0.04 in (1 mm) edge crack at the most highly stressed surface. For an edge crack in a plate under tension or bending:

**K_I = 1.12 σ √(πa)**, with √(π × 0.04) = 0.354

- **Handle at the step:** K_I = 1.12 × 55.6 × 0.354 = 22.1 ksi√in, so X_K = 45.5 / 22.1 = **2.06**.
- **Drive:** the maximum principal stress in torsion equals τ, and it acts on a plane at 45°. Treating that plane as a crack face under 54.7 ksi gives K_I = 21.7 ksi√in, so X_K = **2.10**.

Crack growth is the governing requirement for this design. It caps the handle stress at K_IC / (2 × 1.12 × 0.354) = 57.3 ksi, and that cap set the minimum handle width of 0.28 in. Tempering 4340 at 205 °C gives very high strength but only moderate toughness. A higher temper, around 425 °C, would raise K_IC at the cost of some strength and would add margin here. The result depends directly on K_IC, so it should be confirmed with measured toughness data for the actual heat-treated stock.

## Fatigue

### Design life

The assignment requires 10^5 fully reversed cycles at ±600 in-lbf. A longer design life was also checked, based on how a wrench like this is used. A 0–600 in-lbf wrench mainly tightens sealing, interior engine and camshaft fasteners. A hand tool warranty covers about 30 years. A mechanic doing about 8 such jobs a day, 250 days a year, applies the wrench about 250 × 8 × 30 = 60,000 times. Applying a factor of 5 gives 300,000 cycles. This was rounded up to a **design life of 5 × 10^5 cycles at full rated torque, 5 times the required 10^5**, which also allows for several fasteners per job.

Treating every cycle as fully reversed at full torque is conservative. In use, a torque wrench is loaded mostly in one direction (0 to 600 in-lbf, R = 0), and many pulls are below the full rating.

### Fatigue strength and safety factors

Fatigue strengths come from the Granta S-N curve for 4340 at R = −1: 129.0 ksi at 10^5 cycles, and 116.1 ksi at 5 × 10^5 (interpolated between 3.16 × 10^5 and 10^6 on the log scale).

| Location | Stress amplitude | X_S at 10^5 cycles | X_S at 5 × 10^5 cycles |
| --- | --- | --- | --- |
| Handle at step (normal stress) | 55.6 ksi | 2.32 | 2.09 |
| Drive (max principal = τ) | 54.7 ksi | 2.36 | 2.12 |
| Drive (von Mises, √3 τ) | 94.7 ksi | 1.36 | 1.23 |

The handle and the drive both meet X_S = 1.5 at 5 times the required life, on the maximum normal stress basis used throughout this project. On the more conservative von Mises basis, the drive falls below 1.5. Shot peening the drive, or a larger fillet at its base, would add margin there. Commercial drives are typically shot peened for this reason.

### Ansys fatigue tool

The Ansys fatigue tool was run with constant-amplitude, fully reversed loading. No mean stress correction was used, which is correct for R = −1. It used the Granta 4340 S-N curve. The predicted life is above 10^8 cycles on the handle and the head. Lives below 10^5 appear only on a few isolated nodes along the 0.03 in drive fillet, the same nodes that carry the unconverged stress peaks. The minimum safety factor, 1.26, is also on those nodes. The handle near the step shows safety factors between 1.26 and 5, consistent with the hand value of 2.1.

<img src="{{ '/assets/images/3270/design_fatigue_loading.png' | relative_url }}" alt="Fatigue tool loading: fully reversed, no mean stress correction" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_fatigue_life.png' | relative_url }}" alt="Fatigue life at the drive fillet" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/design_fatigue_sf.png' | relative_url }}" alt="Fatigue safety factor" style="max-width:100%;" />

## Weight, Cost and Sustainability

| Item | Value |
| --- | --- |
| Weight | 1.12 lb (baseline 1.04 lb) |
| Production cost | $78.18 per wrench, CNC machined in 4340 with powder coat (Xometry, 100 pieces, $7,818 total) |
| Titanium version, same geometry | over Xometry's $20,000 limit for 100 pieces, about 3 times the cost per wrench |
| Recyclability | Steel is recyclable and widely recycled |
| Corrosion resistance | Poor uncoated; powder coat protects it |
| Machinability | Average; quoted as CNC machined |

The final design is 8% heavier than the baseline. In exchange it has 2.5 times the deflection, passes the crack growth requirement that the baseline fails, and costs well under the $250 target.

## Mesh Refinement

The model was solved on two meshes, with Ansys convergence tracking on the maximum normal stress and the maximum von Mises stress:

| Solution | Nodes | Elements | Max normal stress (ksi) | Change | Max von Mises (ksi) | Change |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 15,614 | 8,451 | 66.0 | | 160.9 | |
| 2 | 33,550 | 20,372 | 108.5 | +48.8% | 191.1 | +17.2% |

<img src="{{ '/assets/images/3270/convergence_normal.png' | relative_url }}" alt="Convergence of the maximum normal stress" style="max-width:100%;" />

<img src="{{ '/assets/images/3270/convergence_von_mises.png' | relative_url }}" alt="Convergence of the maximum von Mises stress" style="max-width:100%;" />

Both maxima are at the 0.03 in drive fillet, and neither converges: refinement raised them by 49% and 17%. The fillet is smaller than the elements around it, so each refinement resolves more of its curvature and the peak keeps climbing. These maxima sit on single nodes, with sharp jumps across one element. Away from the fillet, the handle stress agrees with beam theory and the deflection agrees with the hand calculation to 2.3%. These are the quantities the design checks rely on. A dedicated fine sizing on the drive fillet faces (about 0.005 in) would be needed to converge the local peak.

## Reflection

**What other environmental, economic, safety or aesthetic factors would you consider?** For safety: how the wrench fails under overload (gradually rather than by snapping), a grip that keeps the hand off the beam, scale readability, and calibration drift over the wrench's life. For economics: batch size, and whether forging or near-net-shape bar would lower cost below the $78 machined quote. For the environment: the powder coat must hold up over decades of shop use, and steel's easy recycling makes recovery at end of life simple. Ergonomics and appearance also matter, along with accuracy standards such as ISO 6789.

**What additional information, knowledge and skills would you need?** Lot-specific material data (fatigue curves, notch sensitivity, surface finish effects), manufacturing knowledge (heat treating 4340 without distortion, shot peening the drive, coating adhesion), tolerancing and GD&T, cost estimating from real supplier quotes, calibration and fatigue testing of prototypes, and product liability requirements.

**Beyond searching online, how would you acquire that knowledge?** By learning from experienced engineers and machinists; getting quotes and process guidance directly from material suppliers and machine shops; using handbooks and standards such as the ASM Handbooks, MMPDS, Shigley's, Roark's and ISO 6789; taking apart and testing competitors' tools; taking short courses in GD&T and machining; and building and testing prototypes.

**Why is lifelong learning essential for engineers?** Materials, manufacturing methods, software and standards all change over a career, and a design is only as good as what its engineer knows about the current options. This project showed it at a small scale: the material that looked best on paper (titanium) lost to steel once a real quote and hands-on experience with galling were considered, and the drive turned out to be a failure location that the simple beam model missed. I plan to keep learning through hands-on project work, professional societies, the FE exam, and mentors who have spent years in industry.

*Hand calculations were performed with a Python design script; FEM was performed in ANSYS Mechanical 2026 R1; CAD was modeled in SolidWorks.*