---
layout: project
order: 4
title: "Oh B-Rudder: Position Control of an Uncrewed Boat"
description: State-space model and P vs PD position control of a GARC uncrewed surface vessel
technologies: [MATLAB, Control System Toolbox, GNU Octave]
image: /assets/images/system-dynamics/garc.jpg
---

MAE 3260 (System Dynamics) group project, Cornell. Our group modeled and controlled a GARC-class uncrewed surface vessel. My part was the state-space model of the boat's forward position, the frequency-domain analysis, the comparison of P and PD control, and an interactive MATLAB simulator.

Code: [Chris-Guillen/USV-sim](https://github.com/Chris-Guillen/USV-sim) (my analysis is `chris/chris_position_ss.m`, the simulator is `sim/boat_sim.m`).

<p><img src="{{ '/assets/images/system-dynamics/boat_sim_preview.gif' | relative_url }}" alt="Animation of the boat simulator" width="600"></p>

## System

The GARC is a 4.8 m uncrewed surface vessel. For forward (surge) motion it is treated as a mass with linear drag, pushed by engine thrust and by a wind/current disturbance:

m x'' = -d x' + F + F_dist

| Parameter | Value |
| --- | --- |
| Mass m | 2177 kg |
| Drag coefficient d | about 175 N·s/m |
| Thrust limit F_max | about 3.6 kN |
| Disturbance step F_dist | 200 N |

All values come from one shared parameter file (`shared/params.m`) so every section of the group project uses the same numbers.

## Model

States are position and velocity, inputs are thrust and disturbance, and the output is position:

```
A = [0  1;  0  -d/m]     B = [0  0;  1/m  1/m]     C = [1  0]
```

The state-space model reduces to X(s)/F(s) = 1 / (m s² + d s), which matches the group's transfer function derived by Laplace transform. The poles are 0 (thrust → velocity → position) and -d/m, a velocity time constant of about 12 s.

<p><img src="{{ '/assets/images/system-dynamics/01_plant_bode.png' | relative_url }}" alt="Open-loop Bode plot of the plant" width="600"></p>

Above the corner at d/m ≈ 0.08 rad/s the boat behaves like a pure mass and the phase approaches -180°, which predicts poor damping under proportional control alone.

**Controllers compared**

- P: F = Kp (r - x), with Kp = 500 N/m.
- PD: same Kp, with Kd = 1285 N·s/m chosen for a damping ratio of 0.7, from ζ = (d + Kd) / (2√(Kp m)). The derivative term has a low-pass filter and acts on the measured velocity rather than the error, so a step command does not cause a thrust spike.

<p>
<img src="{{ '/assets/images/system-dynamics/02_loopgain_P_margins.png' | relative_url }}" alt="Loop gain and margins, P control" width="48%">
<img src="{{ '/assets/images/system-dynamics/03_loopgain_PD_margins.png' | relative_url }}" alt="Loop gain and margins, PD control" width="48%">
</p>

## Results

<p><img src="{{ '/assets/images/system-dynamics/04_step_P_vs_PD.png' | relative_url }}" alt="5 m step response, P vs PD" width="700"></p>

| 5 m step command | P (Kp = 500) | PD (Kp = 500, Kd = 1285) |
| --- | --- | --- |
| Overshoot | 77% | 3% |
| Phase margin | 10° | 60° |
| 2% settling time | 93 s | 11 s |

Putting the derivative on the measurement instead of the error avoids a commanded thrust spike of about 55 kN on a step input, far above the 3.6 kN the engine can produce.

<p><img src="{{ '/assets/images/system-dynamics/05_disturbance_P_vs_PD.png' | relative_url }}" alt="Response to a 200 N disturbance step" width="600"></p>

Under a 200 N disturbance both controllers settle with the same steady offset, F_dist / Kp = 0.4 m, because derivative action does nothing at steady state. Removing that offset takes integral action, which a teammate covers with PI/PID design.

**Interactive simulator.** `boat_sim.m` has sliders for the gains, mass, drag and disturbance, and re-simulates on every change. It clips thrust to ±F_max and shows the unlimited (linear) response as a dashed line, so you can see where engine saturation changes the answer.
