---
layout: project
order: 5
title: Torque Wrench Project
description: Designing a torque wrench for Mechanics of Materials
technologies: Ansys Mechanical, Fusion 360, Granta, GoodNotes
image: /assets/images/Torque Wrench/torque-wrench.svg
---

## Introduction

<figure>
  <img src="{{ '/assets/images/Torque Wrench/Generic_Design.png' | relative_url }}" alt="Schematic of the baseline torque wrench" width="600">
  <figcaption>Figure 1: Schematic of the baseline torque wrench. The drive sits at the origin, the handle runs along x, and the user applies a lateral load P in the y direction at distance L, producing torque T about z. The handle has thickness b and width h (the dimension in the bending plane).</figcaption>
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
- Crack modeled as an edge crack in bending with F = 1.12

### Equilibrium

If you take the thing to be a cantilevered beam:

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
| $$P$$ | 37.5 lbf | | |
| $$I$$ | 3.797e-3 in<sup>4</sup> | | |
| $$\sigma_{max}$$ | 35.56 ksi | | |
| $$\delta$$ | 0.421 in | >= 1 in | Fail |
| $$X_o$$ | 10.4 | >= 2 | Pass |
| $$K_I$$ | 14.1 ksi*sqrt(in) | | |
| $$X_K$$ | 1.06 | >= 2 | Fail |
| $$X_S$$ | 4.22 | >= 1.5 | Pass |
| Weight | 1.04 lb | | |
| Cost | $6.26 | | |

These values match the sample output provided in the assignment, which verifies the calculations.

### Baseline Hand Calculation Code

The script below implements the equations above and reproduces the results table.

```python
# Torque wrench calculations for MAE 3270
# Units: inches, psi, lbf

from math import sqrt, pi

# ---- Inputs (M42 steel) ----
name = "M42 Steel"
M = 600.0           # max torque (lbf-in)
L = 16.0            # length from drive to where load is applied (in)
h = 0.45            # thickness in the bending plane (in)
b = 0.5             # width (in)
E = 32e6            # Young's modulus (psi)
su = 370e3          # ultimate tensile strength (psi)
KIC = 15e3          # fracture toughness (psi * sqrt(in))
sfatigue = 150e3    # fatigue strength from Granta, 10^5 cycles, R = -1 (psi)
a = 0.04            # assumed crack depth (in)

# ---- Beam properties ----
I = b * h**3 / 12   # second moment of area (in^4)
c = h / 2           # distance from neutral axis to outer fiber (in)

# ---- Stress and deflection ----
P = M / L                              # force at the handle end (lbf)
sigma_max = M * c / I                  # max bending stress (psi)
deflection = P * L**3 / (3 * E * I)    # cantilever tip deflection (in)

# ---- Safety factors ----
X_strength = su / sigma_max
K_I = 1.12 * sigma_max * sqrt(pi * a)  # stress intensity, edge crack in bending
X_crack = KIC / K_I
X_fatigue = sfatigue / sigma_max

# ---- Print results ----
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

<!-- TODO: insert torque_wrench.py code block and output -->

## Baseline FEM Analysis

## Comparison of Hand Calculations and FEM

## Improved Design

I chose a basic cylindrical design for my torque wrench due to how easy it is to manufacture. It is a solid body torque wrench with a flatter rectangular section at the top for the connecting 

## CAD Model

## FEM of Improved Design



## My Design Analysis

TBD

## Testing and Results

TBD


## Reflection Questions
**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

The wrench cannot look chopped because otherwise people would not buy it. The original square form factor is terrible ergonomically, which is why I changed mine to cylindrical. It also needs to look similar to other tools people have used in the past so they are not discouraged when they buy it. Safety wise, the material needs to be predictable when it seems like it is about to fail, and should only be allowed ot fail in a safe manner. If we have a torque wrench and lets say it cracks because of overloading, it needs to be a safe crack that doesn't create an explosion of the material that could hurt someone. We don't want it to get there in the first place so idealy you can tell when the tool needs to be repaired or replaced. 

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would like to be able to create proper engineering drawings so that the manufacturers does not have to make any guesses as to what my intended design was. 

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

It is very important to talk to engineers and senior engineers aroud you who have been there longer. Collaborating on a design always brings new information and ideas that you may not have every even thought about. I would also read into the desing for similar tools, as some of the design choices for them were driven by the same contraints. 

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is crucial because you will never be abe to understand everything in its entirety, and having multiple ideas to pull from important to be able to create new things or create systems between ideas you may have never even thought possible.