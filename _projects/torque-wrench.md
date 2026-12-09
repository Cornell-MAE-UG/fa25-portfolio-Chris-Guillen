---
layout: project
order: 6
title: Torque Wrench Project
description: Designing a torque wrench for Mechanics of Materials
technologies: Ansys Discovery, Ansys Mechanical, Fusion 360, Granta, GoodNotes
image: /assets/images/Torque Wrench/Wrench.png
---

## Introduction

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Generic_Design.png' | relative_url }}" alt="Schematic of the baseline torque wrench" width="600">
  <figcaption>Figure 1: Schematic of the baseline torque wrench.</figcaption>
</figure>

The project is to design a 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The first step is to analyze the baseline design shown above (M42 steel, L = 16 in, b = 0.5 in, h = 0.45 in) by hand and with FEM, then use those results to design an improved wrench that meets every requirement: deflection of at least 1 in at the rated torque, $$X_o \geq 2$$ for strength, $$X_K \geq 2$$ for crack growth from a 0.04 in crack, and $$X_S \geq 1.5$$ for fatigue at $$10^5$$ cycles of fully reversed loading.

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
- Fully reversed loading, so $$\sigma_a = \sigma_{max}$$ and $$\sigma_m = 0$$
- Crack modeled as an edge crack in bending (Dowling Fig. 8.13a). With $$\alpha = a/h = 0.04/0.45 = 0.089$$, the chart gives $$F \approx 1.05$$; the shallow-crack limit $$F = 1.12$$ is used as a conservative value. For the round handle, Fig. 8.13a is an approximation.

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

$$I = \frac{b h^3}{12}, \qquad c = \frac{h}{2}$$

### Maximum Normal Stress

$$\sigma_{max} = \frac{M_{max} \, c}{I}$$

### Deflection

$$EI u'' = P(L - x)$$

$$EI u' = P\left(Lx - \frac{x^2}{2}\right) + C_1, \qquad u'(0) = 0 \Rightarrow C_1 = 0$$

$$EI u = P\left(\frac{L x^2}{2} - \frac{x^3}{6}\right) + C_2, \qquad u(0) = 0 \Rightarrow C_2 = 0$$

$$\delta = u(L) = \frac{P L^3}{3EI}$$

### Safety Factors

Strength:

$$X_o = \frac{s_u}{\sigma_{max}}$$

Crack growth (edge crack in bending, Dowling Fig. 8.13a):

$$K_I = 1.12 \, \sigma_{max} \sqrt{\pi a}, \qquad X_K = \frac{K_{IC}}{K_I}$$

Fatigue, where $$\sigma_f$$ is the Granta fatigue strength at $$10^5$$ cycles, R = -1:

$$X_S = \frac{\sigma_f}{\sigma_a}$$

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

**Stress.** Away from the drive, the FEM normal stress agrees with $$\sigma = Mc/I$$ to within about 4%. Part of the difference is the probe location: it sits just outside the drive, where the bending moment $$M = P(L - x)$$ is slightly lower than the $$M = T$$ used in the hand calculation. The FEM maximum of 95.6 ksi occurs at the sharp re-entrant corner where the handle meets the fixed drive. Beam theory does not capture this stress concentration, and at a perfectly sharp corner the FEM stress keeps rising as the mesh is refined, so this peak is a numerical singularity rather than a physical design stress. A real wrench would fillet this corner, and the handle stress is the appropriate value to design against.

**Deflection.** The FEM deflection is 12.4% larger than the hand calculation. Euler-Bernoulli beam theory assumes a perfectly rigid clamp at the drive and ignores shear deformation. In the FEM, the region around the drive flexes slightly and the beam deforms in shear, both of which add deflection. A difference of this size is expected for a short, deep section clamped through a small drive.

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

The baseline M42 wrench fails because its deflection is too small and its crack safety factor is too low, and both problems come down to the material. Combining the deflection of the cantilever, $$\delta = \frac{M L^2}{3EI}$$, with the bending stress, $$\sigma = \frac{Mc}{I}$$, gives the deflection in terms of the maximum stress:

$$\delta = \frac{\sigma_{max} L^2}{3 E c}$$

The crack requirement limits how high that stress can go:

$$\sigma_{max} \leq \frac{K_{IC}}{X_K (1.12) \sqrt{\pi a}} = \frac{K_{IC}}{2 (1.12) \sqrt{\pi (0.04)}} \approx 1.26 \, K_{IC}$$

For a fixed geometry, the deflection we can reach is therefore limited by $$K_{IC}/E$$, so we want a material with high fracture toughness relative to its stiffness. M42 has $$K_{IC} \approx 15$$ ksi√in and E = 32 Msi, which is why it fails the crack requirement.

I selected 4 candidate materials in Granta EduPack using the Level 3 database, restricting it to metals. I then plotted fracture toughness against the Young's modulus on log-log axes, and applied various limiting stages to filter the candidates. Ranking on $$K_{IC}/E$$ alone at first only selected soft solders, which have a high $$K_{IC}/E$$ but almost no strength, so I added strength limits.

| Constraint | Limit | Reason |
|---|---|---|
| Recyclable | Yes | Environmental requirement |
| Fresh-water durability | Acceptable or Excellent | Corrosion resistance (M42 is "acceptable") |
| Price | [PRICE LIMIT] $/lb | Low cost |
| Yield strength | >= 80 ksi | $$X_o = 2$$ at the required handle stress |
| Fracture toughness | >= 35 ksi√in | $$X_K = 2$$ for a 0.04 in crack |
| Fatigue strength at $$10^7$$ cycles | >= 60 ksi | $$X_S = 1.5$$ ($$10^7$$-cycle data is conservative for the $$10^5$$-cycle requirement) |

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
| A-286, solution treated & aged | 1.10 | [yield ÷ 45.8] | 9.01 | 1.29 | 1.51 | **Fail** (fatigue) |
| 15-5PH, H1150M | 1.12 | 1.64 | 13.63 | 1.15 | 1.49 | **Fail** (yield, fatigue) |
| P20 (mold) | 1.08 | 2.27 | 1.32 | 0.68 | 1.48 | **Fail** (crack, fatigue) |
| *Requirement* | *≥ 1* | *≥ 2* | *≥ 2* | *≥ 1.5* | — | — |

### Final Design Hand Calculations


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

## CAD Model


## FEM of Improved Design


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
