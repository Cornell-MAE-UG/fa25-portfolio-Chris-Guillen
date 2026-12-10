---
layout: project
order: 6
title: Torque Wrench Project
description: Designing a torque wrench for Mechanics of Materials
technologies: Ansys Discovery, Ansys Mechanical, Fusion 360, Granta, GoodNotes
image: /assets/images/Torque Wrench/Wrench.png
imagealt: Final torque wrench design
hide_header_image: true
---

## Introduction

This project was to design a 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The first step was to analyze the baseline design shown in Figure 1 by hand and with FEM, then use those results to design an improved wrench that meets the following requirements: deflection of at least 1 in at the rated torque, $$X_o \geq 2$$ for strength, $$X_K \geq 2$$ for crack growth from a 0.04 in crack, and $$X_S \geq 1.5$$ for fatigue at $$10^5$$ cycles of fully reversed loading.

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Generic_Design.png' | relative_url }}" alt="Schematic of the baseline torque wrench" width="600">
  <figcaption>Figure 1: Schematic of the baseline torque wrench.</figcaption>
</figure>

### Abstract

| | Baseline (M42) | Final design (AISI 4340) | Requirement | Final design Pass/Fail |
|:---|:---:|:---:|:---:|:---:|
| Load-point deflection | 0.421 in (**Fail**) | 1.08 in hand / 1.10 in FEM (**Pass**) | ≥ 1 in | **Pass** |
| $$X_o$$ (strength) | 10.4 | 3.88 | ≥ 2 | **Pass** |
| $$X_K$$ (crack growth) | 1.06 (**Fail**) | 3.95 | ≥ 2 | **Pass** |
| $$X_S$$ (fatigue, nominal) | 4.22 | 1.64 at $$10^7$$ cycles, 1.95 at $$10^5$$ cycles | ≥ 1.5 | **Pass** |
| Weight / material cost | 1.04 lb / $6.26 | 1.48 lb / $1.32 | — | — |

The final design meets every requirement on the nominal stresses used in the hand calculations. FEM analysis shows a stress concentration at the handle fillet where the fatigue safety factor is 1.38, which I discuss in the FEM and Conclusion sections.

## Baseline Hand Calculations

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Cantilever_Beam_Representation.png' | relative_url }}" alt="Top-view free body diagram of the handle as a cantilever" width="600">
  <figcaption>Figure 2: Top-view free body diagram. The handle is modeled as a cantilever clamped at the drive, with lateral load P at x = L and reaction force R<sub>y</sub> and reaction torque T at the drive.</figcaption>
</figure>

### Assumptions

- Linear elastic
- Small deflections
- Plane sections remain plane
- Drive rigidly clamped
- Only the stress in the handle is considered (no stress concentrations)
- Point load at distance L
- Uniform rectangular cross-section
- Fully reversible loading
- Crack modeled as an edge crack in bending (Dowling Fig. 8.13a), with $$K_I = S F \sqrt{\pi a}$$ where S is the nominal bending stress. With $$\alpha = a/h = 0.04/0.45 = 0.089$$, the chart gives $$F \approx 1.05$$; the shallow-crack limit $$F = 1.12$$ is used as a conservative value. For the round handle, Fig. 8.13a is an approximation.

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Fig_8.13_Dow.png' | relative_url }}" alt="Dowling Fig. 8.13: stress intensity factor F versus a/b for an edge crack in bending" width="600">
  <figcaption>Figure 3: Dowling Fig. 8.13, stress intensity factor F for an edge crack in bending. Curve (a) is used. The chart's b is the depth in the bending plane, which is h for the wrench.</figcaption>
</figure>

### Equilibrium

If you model the wrench as a cantilevered beam:

You get

$$\sum F_y = 0 = P - R_y$$

Which gives you

$$R_y = P$$

Summing the moments around the extrusion (the drive):

$$\sum M_0 = T - PL = 0$$

Which gives you

$$T = PL \quad \text{or} \quad P = \frac{T}{L}$$

The internal moment is

$$M(x) = P(L - x)$$

with its maximum at x = 0:

$$M_{max} = PL = T$$

### Section Properties

For the rectangular cross-section:

$$I = \frac{b h^3}{12}, \qquad y_{max} = \frac{h}{2}$$

### Maximum Normal Stress

$$\sigma = -\frac{My}{I}, \qquad \sigma_{max} = \frac{M_{max} \, y_{max}}{I}$$

### Deflection

$$\frac{d^2u}{dx^2} = \frac{M(x)}{EI} \quad \Rightarrow \quad EI u'' = P(L - x)$$

$$EI u' = P\left(Lx - \frac{x^2}{2}\right) + C_1, \qquad u'(0) = 0 \Rightarrow C_1 = 0$$

$$EI u = P\left(\frac{L x^2}{2} - \frac{x^3}{6}\right) + C_2, \qquad u(0) = 0 \Rightarrow C_2 = 0$$

$$\delta = u(L) = \frac{P L^3}{3EI}$$

### Safety Factors

Strength:

$$X_o = \frac{\sigma_u}{\sigma_{max}}$$

(brittle failure criterion: $$X \equiv \sigma_u / \max(|\sigma_1|, |\sigma_2|)$$, which reduces to this for uniaxial bending).

Crack growth (edge crack in bending, Dowling Fig. 8.13a), where S is the nominal bending stress (the stress without a crack, $$S = \sigma_{max}$$ from beam theory) and F = 1.12 from Dowling Fig. 8.13a:

$$K_I = S F \sqrt{\pi a}, \qquad X_K = \frac{K_{IC}}{K_I}$$

Fatigue: the loading is fully reversed: $$R = \sigma_{min}/\sigma_{max} = -1$$, so $$\sigma_m = 0$$ and $$\hat{\sigma}_a = \sigma_{max}$$.

$$X_S = \frac{\sigma_a}{\hat{\sigma}_a}$$

where $$\hat{\sigma}_a$$ is the service stress amplitude and $$\sigma_a$$ is the fatigue strength (stress amplitude) at the required life $$\hat{N} = 10^5$$ cycles, from Granta at R = −1.

### Weight and Cost

$$W = \rho b h L, \qquad \text{Cost} = W \times (\$/\text{lb})$$

### Results

| Quantity | Value | Requirement | Pass/Fail |
|---|---|---|---|
| $$P$$ | 37.5 lbf | — | — |
| $$I$$ | 3.797e-3 in<sup>4</sup> | — | — |
| $$\sigma_{max}$$ | 35.56 ksi | — | — |
| $$\delta$$ | 0.421 in | >= 1 in | Fail |
| $$X_o$$ | 10.4 | >= 2 | Pass |
| $$K_I$$ | 14.1 ksi*sqrt(in) | — | — |
| $$X_K$$ | 1.06 | >= 2 | Fail |
| $$X_S$$ | 4.22 | >= 1.5 | Pass |
| Weight | 1.04 lb | — | — |
| Cost | $6.26 | — | — |

These values match the sample output provided in the assignment, which verifies the calculations.

### Baseline Hand Calculation Code

The script below implements the equations above and reproduces the results table.

```python
from math import sqrt, pi

# ---- Inputs (M42 steel) ----
name = "M42 Steel"
M = 600.0        # max torque (lbf-in)
L = 16.0         # length from drive to where load is applied (in)
h = 0.45         # thickness in the bending plane (in)
b = 0.5          # width (in)
E = 32e6         # Young's modulus (psi)
su = 370e3       # ultimate tensile strength (psi)
KIC = 15e3       # fracture toughness (psi * sqrt(in))
sfatigue = 150e3 # fatigue strength from Granta, 10^5 cycles, R = -1 (psi)
a = 0.04         # assumed crack depth (in)

# ---- Beam properties ----
I = b * h**3 / 12   # second moment of area (in^4)
c = h / 2           # distance from neutral axis to outer fiber (in)

# ---- Stress and deflection ----
P = M / L                              # force at the handle end (lbf)
sigma_max = M * c / I                  # max bending stress (psi)
deflection = P * L**3 / (3 * E * I)    # cantilever tip deflection (in)

# ---- Safety factors ----
X_strength = su / sigma_max
K_I = 1.12 * sigma_max * sqrt(pi * a)  # stress intensity
X_crack = KIC / K_I
X_fatigue = sfatigue / sigma_max

# ---- Printing results ----
print("Material:", name)
print("Stress and deflection analysis")
print("  load at handle end =", round(P, 1), "lbf")
print("  load point deflection =", round(deflection, 3), "in")
print("  max normal stress =", round(sigma_max / 1000, 2), "ksi")
print("Safety factor results")
print("  safety factor for strength =", round(X_strength, 2))
print("  safety factor for crack growth =", round(X_crack, 2))
print("  safety factor for fatigue =", round(X_fatigue, 2))
```

*Code variables: su = $$\sigma_u$$, sfatigue = $$\sigma_a$$ at the required life, sigma_max = $$\hat{\sigma}_a$$ = nominal $$\sigma_{max}$$, c = $$y_{max}$$.*

Output:

```text
Material: M42 Steel
Stress and deflection analysis
  load at handle end = 37.5 lbf
  load point deflection = 0.421 in
  max normal stress = 35.56 ksi
Safety factor results
  safety factor for strength = 10.41
  safety factor for crack growth = 1.06
  safety factor for fatigue = 4.22
```

## Baseline FEM Analysis

The baseline geometry was set up in Ansys Discovery and transferred to Ansys Mechanical for solving and probing. The handle uses M42 properties (E = 32 Msi). The drive faces are fixed, representing the clamped drive, and a 37.5 lbf lateral force (x direction) is applied to the end face at L = 16 in. The mesh used a fixed sizing with a 0.06 in maximum face size and a 1.2 growth rate, giving several elements across the 0.45 in width. Results reported are the normal stress along the handle axis (z) and the directional deformation in the load direction (x).

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Baseline_Ansys_Stress.png' | relative_url }}" alt="Ansys Mechanical normal stress along the handle of the baseline wrench" width="600">
  <figcaption>Figure 4: Normal stress along the handle (z axis). The probe just outside the drive reads 34,031 psi; the 95,591 psi maximum occurs at the sharp corner where the handle meets the drive.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Baseline_Ansys_Deformation.png' | relative_url }}" alt="Ansys Mechanical directional deformation of the baseline wrench in the load direction" width="600">
  <figcaption>Figure 5: Directional deformation in the load direction (x). The load point deflects 0.473 in.</figcaption>
</figure>

## Comparison of Hand Calculations and FEM

| Quantity | Hand calc | FEM | Difference |
|:---|---:|---:|---:|
| Normal stress near the drive | 35.56 ksi | 34.03 ksi (probe) | −4.3% |
| Peak normal stress | 35.56 ksi | 95.59 ksi (drive corner) | — |
| Load-point deflection | 0.421 in | 0.473 in | +12.4% |

**Stress.** The hand calculation predicts the nominal bending stress, $$\sigma_{max} = M\,y_{max}/I$$, not the local stress at geometric discontinuities, so it should be compared with the FEM stress on the handle away from the drive, not with the FEM maximum. Away from the drive, the FEM normal stress agrees with $$\sigma_{max} = M\,y_{max}/I$$ to within about 4%. Part of the difference is the probe location: it sits just outside the drive, where the bending moment $$M = P(L - x)$$ is slightly lower than the $$M = T$$ used in the hand calculation. The FEM maximum of 95.6 ksi occurs at the sharp re-entrant corner where the handle meets the fixed drive. Beam theory does not capture this stress concentration, and at a perfectly sharp corner the FEM stress keeps rising as the mesh is refined, so this peak is a numerical singularity rather than a physical design stress. A real wrench would fillet this corner, and the handle stress is the appropriate value to design against.

**Deflection.** The FEM deflection is 12.4% larger than the hand calculation. Beam theory assumes a perfectly rigid clamp at the drive and ignores shear deformation. In the FEM, the region around the drive flexes slightly and the beam deforms in shear, both of which add deflection, therefore this difference expected for the short, deep section clamped through the small drive.

## Improved Design

### Design Approach

The baseline failed the deflection and crack growth requirements. The approach was to choose a concept geometry, select a material for that geometry, and then verify the design with hand calculations and FEM.

### Concept Geometry

I chose a basic cylindrical design for my torque wrench due to how easy it is to manufacture, and is also easier to grip. It is a solid body torque wrench with a flatter rectangular section at the top for the drive, similar how wrenches have a different shaped drive head. Here is a schematic of my design:

<figure>
  <img src="{{ '/assets/images/Torque Wrench/My_Torque_Wrench.png' | relative_url }}" alt="Sketch of the improved torque wrench design: rectangular block at the drive with a round handle" width="600">
  <figcaption>Figure 6: Sketch of my design</figcaption>
</figure>

Using this design and the same assumptions as earlier, I modeled this lever as a cantilevered beam:

<figure>
  <img src="{{ '/assets/images/Torque Wrench/MyWrench_Cantilever.jpeg' | relative_url }}" alt="Cantilever beam model of the improved design" width="600">
  <figcaption>Figure 7: Cantilever beam model of my torque wrench design</figcaption>
</figure>

The starting dimensions are:

- Handle length increased from L = 16 in to L = 24 in, since deflection scales with L², while keeping a usable wrench length.
- Block widened from h = 0.45 in to h = 0.75 in (b = 0.5 in), since the bending moment is largest at the drive (M = T).
- Round handle with d = 0.5 in, matching the block thickness b so it sits flush; it is easy to grip and machine, and it is the part designed to flex.

### Material Selection

The baseline M42 wrench fails because its deflection is too small and its crack safety factor is too low, and both problems come down to the material. Combining the deflection of the cantilever, $$\delta = \frac{M L^2}{3EI}$$, with the bending stress, $$\sigma_{max} = \frac{M\,y_{max}}{I}$$, gives the deflection in terms of the maximum stress:

$$\delta = \frac{\sigma_{max} L^2}{3 E\, y_{max}}$$

The crack requirement limits how high that stress can go, with the nominal stress $$S = \sigma_{max}$$ and F = 1.12:

$$S \leq \frac{K_{IC}}{X_K F \sqrt{\pi a}} = \frac{K_{IC}}{2 (1.12) \sqrt{\pi (0.04)}} \approx 1.26 \, K_{IC}$$

For a fixed geometry, the deflection we can reach is therefore limited by the material index $$K_{IC}/E$$ (Ashby), so we want a material with high fracture toughness relative to its stiffness. M42 has $$K_{IC} \approx 15$$ ksi√in and E = 32 Msi, which is why it fails the crack requirement.

I selected 4 candidate materials in Granta EduPack using the Level 3 database, restricting it to metals. I then plotted fracture toughness against the Young's modulus on log-log axes, and applied various limiting stages to filter the candidates. Ranking on the material index $$K_{IC}/E$$ alone at first only selected soft solders, which have a high $$K_{IC}/E$$ but almost no strength, so I added strength limits.

| Constraint | Limit | Reason |
|---|---|---|
| Recyclable | Yes | Environmental requirement |
| Fresh-water durability | Acceptable or Excellent | Corrosion resistance (M42 is "acceptable") |
| Price | ≤ 5 $/lb | Low cost |
| Yield strength | >= 80 ksi | $$X_o = 2$$ at the required handle stress |
| Fracture toughness | >= 35 ksi√in | $$X_K = 2$$ for a 0.04 in crack |
| Fatigue strength, $$\sigma_a$$ at $$10^7$$ cycles | >= 60 ksi | $$X_S = 1.5$$ ($$10^7$$-cycle data is conservative for the $$10^5$$-cycle requirement) |

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Granta_Material_Selection.png' | relative_url }}" alt="Granta EduPack chart of fracture toughness vs. Young's modulus for metals" width="600">
  <figcaption>Figure 8: Fracture toughness vs. Young's modulus for metals (Granta EduPack, Level 3). Teal points pass all selection constraints. The four labeled candidates were selected for hand-calculation comparison.</figcaption>
</figure>

Almost all of the materials that passed every constraint were steels. I chose four materials that spanned all across the leftover candidate materials:

- Stainless steel, martensitic, 15-5PH, H1150M
- Iron-base superalloy, A-286, solution treated and aged
- Low alloy steel, AISI 4340, oil quenched and tempered at 425°C
- Tool steel, low carbon, AISI P20 (mold)

Granta gives a range for each property, so I used the low range of each property for my hand calculations.

### Candidate Check at the Concept Geometry

Each candidate was evaluated at the concept geometry (L = 24 in, d = 0.5 in, maximum stress 45.8 ksi at the step). Only AISI 4340 passes every requirement.

| Material | $$\delta$$ (in) | $$X_o$$ | $$X_K$$ | $$X_S$$ | Weight (lb) | Result |
|:---|---:|---:|---:|---:|---:|:---:|
| **AISI 4340, Q&T 425°C** | **1.08** | **3.88** | **3.95** | **1.64** | **1.48** | **Pass** |
| A-286, solution treated & aged | 1.10 | 1.87 | 9.01 | 1.29 | 1.51 | **Fail** (yield, fatigue) |
| 15-5PH, H1150M | 1.12 | 1.64 | 13.63 | 1.15 | 1.49 | **Fail** (yield, fatigue) |
| P20 (mold) | 1.08 | 2.27 | 1.32 | 0.68 | 1.48 | **Fail** (crack, fatigue) |
| *Requirement* | *≥ 1* | *≥ 2* | *≥ 2* | *≥ 1.5* | — | — |

4340 offers the best overall combination of yield strength, fracture toughness and fatigue strength among the candidates, at the lowest price. Fatigue is its limiting requirement.

### Final Design Hand Calculations

The final design uses the same assumptions as the baseline, with two changes: the cross-section is a rectangular block from the drive to the step and a round handle from the step to the load point, and the stress concentration at the step is neglected in the hand calculation (it is examined with FEM below). The edge-crack factor F = 1.12 is used as an approximation for the round handle.

Section properties:

$$I_{flat} = \frac{b h^3}{12}, \quad y_{max,flat} = \frac{h}{2}, \qquad I_{round} = \frac{\pi c^4}{4}, \quad c = \frac{d}{2}, \quad y_{max,round} = c = \frac{d}{2}$$

where c is the radius of the round handle.

Loads (P = T/L = 600/24 = 25 lbf):

$$M_{drive} = PL = T, \qquad M_{step} = P\,(L - L_{flat})$$

Stress, checked at both locations:

$$\sigma_{flat} = \frac{M_{drive}\,y_{max,flat}}{I_{flat}}, \qquad \sigma_{round} = \frac{M_{step}\,y_{max,round}}{I_{round}}, \qquad \sigma_{max} = \max(\sigma_{flat}, \sigma_{round})$$

Deflection: integrate $$\frac{d^2u}{dx^2} = \frac{M(x)}{EI(x)}$$ with $$M(x) = P(L - x)$$ and $$u(0) = u'(0) = 0$$ over the two sections, which gives

$$\delta = \frac{P}{3E}\left[\frac{L^3 - (L - L_{flat})^3}{I_{flat}} + \frac{(L - L_{flat})^3}{I_{round}}\right]$$

This reduces to $$\delta = PL^3/3EI$$ when $$L_{flat} = 0$$.

Safety factors use the same formulas as the baseline with $$\sigma_{max}$$. For the strength safety factor, the baseline used ultimate strength $$\sigma_u$$ because M42 is brittle and fails by fracture with little yielding. 4340 is ductile, and for a torque wrench any permanent bend would ruin the calibration, so the relevant failure mode is yielding and the strength safety factor uses the tensile yield strength $$\sigma_0$$:

$$X_o = \frac{\sigma_0}{\sigma_{vm}} = \frac{\sigma_0}{\sigma_{max}}$$

since for the uniaxial bending stress at the surface, $$\sigma_{vm} = |\sigma_{max}|$$.

The script below implements these equations with the 4340 Granta low-end values.

```python
# Torque wrench design check for MAE 3270 final project
# Design: flat rectangular section at the drive, round handle after that
# Units: inches, psi, lbf

from math import sqrt, pi

# ---- Material inputs (Granta low-end values) ----
name = "AISI 4340, oil quenched & tempered at 425C"
E = 29.7e6          # Young's modulus (psi)
su = 178e3          # yield strength (psi)
KIC = 71.9e3        # fracture toughness (psi * sqrt(in))
sfatigue = 75.3e3   # fatigue strength at 10^7 cycles, R = -1 (psi)
rho = 0.283         # density (lb/in^3)
cost_per_lb = 0.889   # high end of Granta range, $/lb (conservative)

# ---- Geometry inputs ----
M = 600.0           # rated torque (lbf-in)
L = 24.0            # length from drive to where load is applied (in)
L_flat = 1.5        # drive center to the step where the handle turns round (in)
b = 0.5             # block thickness (in)
h = 0.75            # block width in the bending plane (in)
d = 0.5             # round handle diameter (in)
block_back = 0.5    # block length behind the drive center (in)
drive = 0.375       # square drive size (in)
drive_h = 0.44      # drive height above the block (in)

# ---- Requirements ----
a = 0.04            # assumed crack depth (in)
X_strength_req = 2.0
X_crack_req = 2.0
X_fatigue_req = 1.5
deflection_req = 1.0

# ---- Section properties ----
I_flat = b * h**3 / 12      # flat section (in^4)
c_flat = h / 2
I_round = pi * d**4 / 64    # round section (in^4)
c_round = d / 2

# ---- Loads ----
P = M / L                       # force at the load point (lbf)
M_drive = P * L                 # moment at the drive, inside the flat section
M_step = P * (L - L_flat)       # moment where the handle turns round

# ---- Stresses (sigma = M c / I) ----
sigma_flat = M_drive * c_flat / I_flat
sigma_round = M_step * c_round / I_round
sigma_max = max(sigma_flat, sigma_round)

# ---- Load point deflection for a two-part cantilever ----
deflection = P / (3 * E) * ((L**3 - (L - L_flat)**3) / I_flat + (L - L_flat)**3 / I_round)

# ---- Safety factors (use the worst stress) ----
X_strength = su / sigma_max
K_I = 1.12 * sigma_max * sqrt(pi * a)
X_crack = KIC / K_I
X_fatigue = sfatigue / sigma_max

# ---- Weight and cost ----
volume_block = b * h * (block_back + L_flat)
volume_drive = drive * drive * drive_h
volume_handle = pi * d**2 / 4 * (L - L_flat)
volume = volume_block + volume_drive + volume_handle
weight = rho * volume
cost = weight * cost_per_lb


def check(value, required):
    if value >= required:
        return "pass"
    else:
        return "FAIL"


# ---- Print results ----
print("Material:", name)
print("Stress and deflection")
print("  stress in flat section =", round(sigma_flat / 1000, 2), "ksi")
print("  stress in round handle =", round(sigma_round / 1000, 2), "ksi")
print("  load point deflection =", round(deflection, 3), "in", check(deflection, deflection_req))
print("Safety factors")
print("  strength =", round(X_strength, 2), check(X_strength, X_strength_req))
print("  crack growth =", round(X_crack, 2), check(X_crack, X_crack_req))
print("  fatigue =", round(X_fatigue, 2), check(X_fatigue, X_fatigue_req))
print("Weight and cost")
print("  weight =", round(weight, 2), "lb")
print("  material cost = $", round(cost, 2))
```

*Code variables: su = $$\sigma_0$$, sfatigue = $$\sigma_a$$ at $$10^7$$ cycles, sigma_max = $$\hat{\sigma}_a$$ = nominal $$\sigma_{max}$$, c_flat and c_round = $$y_{max}$$ of each section.*

Output:

```text
Material: AISI 4340, oil quenched & tempered at 425C
Stress and deflection
  stress in flat section = 12.8 ksi
  stress in round handle = 45.84 ksi
  load point deflection = 1.081 in pass
Safety factors
  strength = 3.88 pass
  crack growth = 3.95 pass
  fatigue = 1.64 pass
Weight and cost
  weight = 1.48 lb
  material cost = $ 1.32
```

| Requirement | Result | Target | Pass/Fail |
|:---|---:|:---:|:---:|
| Load-point deflection | 1.08 in | ≥ 1 in | **Pass** |
| Strength, $$X_o$$ | 3.88 | ≥ 2 | **Pass** |
| Crack growth, $$X_K$$ | 3.95 | ≥ 2 | **Pass** |
| Fatigue, $$X_S$$ | 1.64 | ≥ 1.5 | **Pass** |
| Max normal stress (at step) | 45.8 ksi | — | — |
| Weight | 1.48 lb | — | — |
| Material cost | $1.32 (baseline M42: $6.26) | — | — |

### Weight, Cost and Environmental Summary

| | Baseline (M42) | Final design (AISI 4340, Q&T 425°C) |
|:---|:---:|:---:|
| Weight | 1.04 lb | 1.48 lb |
| Material price | ≈ $6/lb | $0.63–0.89/lb |
| Material cost | $6.26 | $1.32 |
| Recyclable | Yes | Yes (also functionally recyclable) |
| Fresh-water durability | Acceptable | Acceptable |
| Recycled fraction in current supply | — | 40% |

The final design is 0.44 lb heavier than the baseline because the handle is longer, but its material cost is about one fifth of the baseline's ($1.32 vs. $6.26) because low-alloy 4340 is far cheaper than M42 tool steel. 4340 is recyclable and functionally recyclable, meaning it can be recycled back into the same grade, and about 40% of current supply is recycled material. Its fresh-water durability is rated acceptable, the same as the baseline; for use in a shop environment the wrench would be given a corrosion-resistant finish such as black oxide or chrome plating, as is standard for steel hand tools. 4340 forms well (hot and cold forming are rated excellent), but in the quenched and tempered condition its recommended machining speed is low (34 sfm), so in production the handle would be machined or forged before the final heat treatment.

### How the Wrench Indicates Torque

Like a classic beam-type torque wrench, this design would use a separate pointer rod fixed to the drive block that runs parallel to the handle but carries no load, so it stays straight while the handle bends. A scale mounted on the handle near the grip moves past the pointer tip, and the user reads torque from the pointer's position on the scale. Because the deflection is linear in the torque ($$\delta \propto T$$), the scale is linear: the handle deflects about 1.08 in at 600 in-lbf, or about 0.18 in per 100 in-lbf. The 1 in minimum deflection requirement makes sure the graduations are far enough apart to read. The pointer and scale were not modeled in CAD or FEM because they carry no load and do not affect the handle's stress or deflection.

## CAD Model

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Wrench.png' | relative_url }}" alt="Fusion 360 CAD model of the final torque wrench design" width="600">
  <figcaption>Figure 9: CAD model of the final design in Fusion 360. The handle ends at the load point (x = L) for analysis; a production wrench would extend past L to form a grip. The drive is modeled as a 3/8 in square prism; a production drive would add edge chamfers and a detent ball.</figcaption>
</figure>

| Feature | Variable | Value |
|:---|:---:|---:|
| Material | — | AISI 4340, oil quenched & tempered at 425°C |
| Drive center to load point | $$L$$ | 24 in |
| Block length behind drive center | $$L_{back}$$ | 0.5 in |
| Drive center to step | $$L_{flat}$$ | 1.5 in |
| Block width (bending plane) | $$h$$ | 0.75 in |
| Block thickness | $$b$$ | 0.5 in |
| Round handle diameter | $$d$$ | 0.5 in |
| Fillet radius at step | $$r_f$$ | 0.06 in |
| Square drive size | $$a$$ | 0.375 in (3/8 in) |
| Drive height above block | $$H_d$$ | 0.44 in |
| Total length (drive center to handle end) | — | 24 in |
| Weight | $$W$$ | 1.48 lb |

## FEM of Improved Design

The final design was imported into Ansys Discovery as a STEP file from Fusion 360, set up, and transferred to Ansys Mechanical. The material is AISI 4340 with E = 29.7 Msi. The drive faces are fixed and a 25 lbf lateral force (y direction) is applied to the handle end face at L = 24 in. The mesh uses a 0.05 in element size with quadratic elements. Results are the normal stress along the handle (x) and the directional deformation in the load direction (y), shown at true scale.

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Boundary_Conditions_My_Wrench.png' | relative_url }}" alt="Boundary conditions for the final design in Ansys Mechanical" width="600">
  <figcaption>Figure 10: FEM boundary conditions: (A) fixed drive faces, (B) 25 lbf lateral force on the handle end face at L = 24 in.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/Torque Wrench/My_Design_Stress.png' | relative_url }}" alt="Normal stress in the final design" width="600">
  <figcaption>Figure 11: Normal stress along the handle (x axis). The probe at the step reads 45,172 psi; the 64,684 psi maximum occurs at the fillet where the round handle meets the block.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/Torque Wrench/My_Design_Deformation.png' | relative_url }}" alt="Directional deformation of the final design at true scale" width="600">
  <figcaption>Figure 12: Directional deformation in the load direction (y) at true scale, with the undeformed outline. The load point deflects 1.104 in.</figcaption>
</figure>

| Quantity | Hand calc | FEM | FEM location | Difference |
|:---|:---:|:---:|:---:|:---:|
| Normal stress at step | 45.84 ksi | 45.17 ksi | Probe at step | −1.5% |
| Peak normal stress | 45.84 ksi | 64.68 ksi | Fillet | — |
| Load-point deflection | 1.081 in | 1.104 in | Load point | +2.2% |

The FEM confirms the design. The stress at the step and the load-point deflection agree with the hand calculations within 2.2%, and the deflection exceeds the 1 in requirement. The agreement is closer than for the baseline because the long, slender round handle behaves more like an ideal Euler-Bernoulli beam, so shear deformation and drive flexibility contribute less.

Unlike the baseline, the peak stress here is not a singularity: the 0.06 in fillet gives the corner a finite radius, so the 64.7 ksi peak is a physical stress concentration with $$K_t \approx 64.7/45.8 = 1.41$$. At the peak, the strength and crack safety factors still pass ($$X_o = 178/64.7 = 2.75$$, $$X_K = 2.80$$). Fatigue cracks start at stress concentrations, so the peak was also checked against fatigue. Using $$\sigma_a$$ at $$10^7$$ cycles (75.3 ksi) gives $$X_S = 1.16$$, but the requirement is only $$\hat{N} = 10^5$$ cycles. The 4340 fatigue strength, $$\sigma_a$$ at $$\hat{N} = 10^5$$ cycles (R = −1, Granta low end), is 89.4 ksi. At the nominal handle stress this gives $$X_S = 89.4/45.8 = 1.95$$ (nominal), comfortably above 1.5, but at the fillet peak it gives $$X_S = 89.4/64.7 = 1.38$$ (fillet), slightly below the requirement. The fillet is therefore the fatigue-critical location. Increasing the fillet radius to about 0.125 in would reduce $$K_t$$ to roughly 1.25 and bring the fillet $$X_S$$ above 1.5, so a production version of this wrench would use the larger fillet.

## Conclusion

The baseline M42 wrench failed the deflection requirement (0.42 in) and the crack growth requirement ($$X_K = 1.06$$). Both failures came from M42's low fracture toughness relative to its stiffness, which limits how much stress, and therefore deflection, the handle can safely carry.

The improved design fixes this by switching to AISI 4340, which has nearly five times the fracture toughness of M42, and by lengthening the handle to 24 in with a round section so it bends more. On nominal stresses, the final design meets every requirement: 1.08 in of deflection (1.10 in in FEM), $$X_o = 3.88$$, $$X_K = 3.95$$ and $$X_S = 1.64$$ at $$10^7$$ cycles. It also costs about one fifth as much as the baseline.

The main remaining limitation is the stress concentration at the fillet between the handle and the block. FEM shows a 64.7 ksi peak there, giving a fatigue safety factor of 1.38 at $$10^5$$ cycles, slightly below the 1.5 requirement. A production version would increase the fillet radius to about 0.125 in to bring this above 1.5, and would add a mesh convergence check at the fillet to confirm the peak value.

## Reflection Questions
**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

The wrench cannot look chopped because otherwise people would not buy it. The original square form factor is terrible ergonomically, which is why I changed mine to cylindrical. It also needs to look similar to other tools people have used in the past so they are not discouraged when they buy it. Safety wise, the material needs to be predictable when it seems like it is about to fail, and should only be allowed to fail in a safe manner. If we have a torque wrench and lets say it cracks because of overloading, it needs to be a safe crack that doesn't create an explosion of the material that could hurt someone. We don't want it to get there in the first place so ideally you can tell when the tool needs to be repaired or replaced. 

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would like to be able to create proper engineering drawings so that the manufacturer does not have to make any guesses as to what my intended design was. 

<!-- TODO: expand this answer -->

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

It is very important to talk to engineers and senior engineers around you who have been there longer. Collaborating on a design always brings new information and ideas that you may not have ever even thought about. I would also read into the design for similar tools, as some of the design choices for them were driven by the same constraints. 

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is crucial because you will never be able to understand everything in its entirety, and having multiple ideas to pull from is important to be able to create new things or create systems between ideas you may have never even thought possible.

<!-- TODO: expand this answer -->
