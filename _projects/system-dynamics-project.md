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

Report: [MAE 3260 Final Group Work Report (PDF)]({{ '/assets/files/MAE3260_FinalGroupWork_Report.pdf' | relative_url }})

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

States are position and velocity, inputs are thrust and disturbance, and the outputs are position and velocity:

```
A = [0  1;  0  -d/m]     B = [0  0;  1/m  1/m]     C = I (2x2)     D = 0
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

<p><img src="{{ '/assets/images/system-dynamics/06_step_P_vs_PD_report.png' | relative_url }}" alt="5 m step response, P vs PD" width="700"></p>

| 5 m step command | P (Kp = 500) | PD (Kp = 500, Kd = 1285) |
| --- | --- | --- |
| Overshoot | 76.7% | 4.6% |
| Phase margin | 10° | 60° |
| Settling time | 93 s | 12.5 s |

Putting the derivative on the measurement instead of the error avoids a commanded thrust spike of about 55 kN on a step input, far above the 3.6 kN the engine can produce.

<p><img src="{{ '/assets/images/system-dynamics/05_disturbance_P_vs_PD.png' | relative_url }}" alt="Response to a 200 N disturbance step" width="600"></p>

Under a 200 N disturbance both controllers settle with the same steady offset, F_dist / Kp = 0.4 m, because derivative action does nothing at steady state. Removing that offset takes integral action, which a teammate covers with PI/PID design.

**Interactive simulator.** `boat_sim.m` has sliders for the gains, mass, drag and disturbance, and re-simulates on every change. It clips thrust to ±F_max and shows the unlimited (linear) response as a dashed line, so you can see where engine saturation changes the answer.

## My Part: State Space, P, and PD Control

What I had to do was find the state space function for the open-loop system. I then found a transfer function for P control and PD control. Adding proportional control to the boat caused ringing. The boat is heavy, so its forward momentum was not braked hard enough, which is why we decided to add derivative control. This decreased the overshoot significantly but did not reduce the steady-state error.

The governing equation for the open-loop model with a step input is as follows:

$$
m\ddot{x} + d\dot{x} = F_{\text{thrust}} + F_{\text{dist}}
$$

<figure>
  <img src="{{ '/assets/images/system-dynamics/State_Space.png' | relative_url }}" alt="Hand calculation of the state space matrices" width="600">
  <figcaption>Fig. 4. State space matrix hand calculation</figcaption>
</figure>

In order to get a state space model, we chose to model the surge as $$x$$ and $$\dot{x}$$ because both the position and the velocity of the boat are important to us, and it works great for our simulation in MATLAB.

$$
\dot{\mathbf{x}} = A\mathbf{x} + B\mathbf{u}, \qquad y = C\mathbf{x} + D\mathbf{u}
$$

$$
\mathbf{x} = \begin{bmatrix} x \ \dot{x} \end{bmatrix}, \qquad
\mathbf{u} = \begin{bmatrix} F_{\text{thrust}} \ F_{\text{dist}} \end{bmatrix}
$$

$$
A = \begin{bmatrix} 0 & 1 \ 0 & -\dfrac{d}{m} \end{bmatrix}, \qquad
B = \begin{bmatrix} 0 & 0 \ \dfrac{1}{m} & \dfrac{1}{m} \end{bmatrix}, \qquad
C = I_2, \qquad D = 0
$$

Deriving the transfer functions for P and PD control:

$$
\text{P:} \quad F_{\text{thrust}} = K_p(x_r - x)
\qquad\qquad
\text{PD:} \quad F_{\text{thrust}} = K_p(x_r - x) - K_d\dot{x}
$$

<figure>
  <img src="{{ '/assets/images/system-dynamics/P_TF.png' | relative_url }}" alt="Hand derivation of the P control transfer function" width="48%">
  <img src="{{ '/assets/images/system-dynamics/PD_TF.jpeg' | relative_url }}" alt="Hand derivation of the PD control transfer function" width="48%">
  <figcaption>Fig. 5. Calculation of transfer functions for P and PD control</figcaption>
</figure>

We chose $$m = 2177$$ kg from published GARC data [3], and estimated $$d = 175$$ N·s/m and $$F_{\text{dist}} = 200$$ N. We also chose $$K_p = 500$$ N/m because this value keeps the propeller thrust away from its saturation limit of 3.6 kN. We also set $$\zeta_{PD} = 0.7$$, which is considered a damping sweet spot, and got $$K_d = 1285$$ N·s/m. Setting the damping coefficient to 0.7 gave us the best trade-off between settling time and overshoot.

| Parameter | Value |
| --- | --- |
| Mass $$m$$ | 2177 kg |
| Drag coefficient $$d$$ | 175 N·s/m |
| Disturbance $$F_{\text{dist}}$$ | 200 N |
| Proportional gain $$K_p$$ | 500 N/m |
| Derivative gain $$K_d$$ | 1285 N·s/m |
| Thrust limit | 3.6 kN |

$$
\zeta_{PD} = \frac{d + K_d}{2\sqrt{mK_p}}
\quad\Longrightarrow\quad
K_d = 2\zeta_{PD}\sqrt{mK_p} - d
$$

$$
K_d = 2(0.7)\sqrt{(2177)(500)} - 175 = 1460.7 - 175 \approx 1285 \ \text{N}\cdot\text{s/m}
$$

$$
G_P(s) = \frac{X(s)}{\tilde{F}(s)} = \frac{1}{ms^2 + ds + K_p} = \frac{1}{2177s^2 + 175s + 500}
$$

$$
G_{PD}(s) = \frac{X(s)}{\tilde{F}(s)} = \frac{1}{ms^2 + (d + K_d)s + K_p} = \frac{1}{2177s^2 + 1460s + 500}
$$

where $$\tilde{F} = K_p x_r + F_{\text{dist}}$$.

The transfer function for P control gives the natural frequency of the system, which is the same for P and PD control:

$$
\omega_n = \sqrt{\frac{K_p}{m}} = \sqrt{\frac{500}{2177}} = 0.479 \ \text{rad/s}
$$

The proportional control essentially acts like a spring pulling the boat back. Now calculating the damping coefficients:

$$
\zeta = \frac{d + K_d}{2\sqrt{mK_p}}, \qquad
\zeta_P = \frac{d}{2\sqrt{mK_p}} = \frac{175}{2\sqrt{(2177)(500)}} = 0.084, \qquad
\zeta_{PD} = 0.700
$$

From the equation, we can tell that the proportional controller by itself had very little damping, so the settling time was 93 seconds and the maximum overshoot was 76.7% past our desired position. Proportional and derivative control increased the damping by a lot, reducing our overshoot to 4.6% and our settling time to 12.5 seconds. The poles tell the same story.

| | P | PD |
| --- | --- | --- |
| Maximum overshoot | 76.7% | 4.6% |
| Settling time | 93 s | 12.5 s |
| Steady-state error | 0.4 m | 0.4 m |

<figure>
  <img src="{{ '/assets/images/system-dynamics/06_step_P_vs_PD_report.png' | relative_url }}" alt="Position vs time for P and PD control" width="700">
  <figcaption>Fig. 6. Position vs time graph of P and PD control system</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/system-dynamics/07_poles_P_vs_PD.png' | relative_url }}" alt="Closed-loop poles for P and PD control" width="600">
  <figcaption>Fig. 7. P vs PD poles</figcaption>
</figure>

From Fig. 7, we can see that the real parts of the poles move further left, which means that the response decays a lot faster. The imaginary parts also decrease, which means that the boat oscillates less around its steady-state value. Now solving for the steady-state error:

$$
X(s) = \frac{1}{ms^2 + (d + K_d)s + K_p} \cdot \frac{F_{\text{dist}}}{s}
$$

$$
e_{ss} = \lim_{s \to 0} sX(s) = \lim_{s \to 0} \frac{F_{\text{dist}}}{ms^2 + (d + K_d)s + K_p} = \frac{F_{\text{dist}}}{K_p}
$$

$$
e_{ss} = \frac{200}{500} = 0.4 \ \text{m}
$$

Even with PD, we could not solve the steady-state error, as it only depends on the disturbance and the proportional gain, which is why we need integral control for maximum precision.

### MATLAB Sim

Based on all of our physics models, we had Claude generate a simulation of the control system's performance for the GARC using different values for the P, I, and D gains (see Fig. 10).

<figure>
  <img src="{{ '/assets/images/system-dynamics/10_matlab_sim.png' | relative_url }}" alt="MATLAB boat simulator showing cross-track error, rudder angle, and gain sliders" width="700">
  <figcaption>Fig. 10. MATLAB simulation (physics-based, generated with Claude)</figcaption>
</figure>

### References

[3] L. Reyes, "A 4,800-pound American drone boat opens one of four cases on its deck by remote…," Autonoción, Oct. 14, 2026. Accessed: Dec. 6, 2026. [Online]. Available: <https://www.autonocion.com/us/4800-pound-drone-boat-fiber-fpv/>
