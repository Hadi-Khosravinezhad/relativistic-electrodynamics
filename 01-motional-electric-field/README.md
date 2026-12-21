# 01: Charged Particle Deflection — Two Observers, One Reality

An analytical and computational study of a charged particle moving through a uniform static magnetic field, viewed from both the laboratory frame ($S$) and the co-moving frame ($S'$).

---

## 📌 Problem Setup

In the laboratory reference frame ($S$), consider a uniform, static magnetic field pointing into the page and zero electric field:

- For $x < 0$: $\mathbf{B} = 0, \quad \mathbf{E} = 0$
- For $x \ge 0$: $\mathbf{B} = -B_0 \hat{\mathbf{z}} \quad (\otimes), \quad \mathbf{E} = 0$

A positive charge ($q > 0$) moves horizontally from left to right with initial velocity $\mathbf{v} = v \hat{\mathbf{x}}$ and crosses into the field at $x = 0$. Throughout this analysis, we work in the low-velocity limit ($v \ll c$), so that the Lorentz factor satisfies $\gamma \approx 1$ and $t' \approx t$. *(Note: in a field confined to $x \ge 0$, the particle completes a semicircle and exits at $x = 0, y = 2R$; for full periodic trajectories below, we extend the uniform field across the entire region.)*

---

## 🧭 Step 1: Laboratory Frame ($S$) — Purely Magnetic Deflection

In frame $S$, there is no electric field. The Lorentz force law,

$$\mathbf{F} = q \left( \mathbf{E} + \mathbf{v} \times \mathbf{B} \right),$$

reduces solely to the magnetic term:

```math
\mathbf{F}_{\mathrm{mag}} = q \left( v \hat{\mathbf{x}} \times (-B_0 \hat{\mathbf{z}}) \right) = -q v B_0 (\hat{\mathbf{x}} \times \hat{\mathbf{z}}) = +q v B_0 \hat{\mathbf{y}}
```

### Key Results in Frame $S$
- **Trajectory:** The force stays perpendicular to $\mathbf{v}$, bending the path into a circular arc of radius $R = \frac{mv}{qB_0}$ with cyclotron frequency $\omega = \frac{qB_0}{m}$.
- **Zero Work:** Because $\mathbf{F}_{\mathrm{mag}} \perp \mathbf{v}$ at all times,

  ```math
  dW = \mathbf{F}_{\mathrm{mag}} \cdot d\mathbf{r} = (\mathbf{F}_{\mathrm{mag}} \cdot \mathbf{v}) \, dt = 0
  ```

  The particle's speed $v$ and kinetic energy remain strictly constant.

### Numerical Simulation ($S$)
Integrating Newton's equation $m \frac{d\mathbf{v}}{dt} = q \mathbf{v} \times \mathbf{B}$ gives:

https://github.com/user-attachments/assets/32432c11-d852-474e-af70-518de70ce2ff

---

## 📦 Step 2: The Co-Moving Box ($S'$) — The Dilemma

Now introduce an inertial frame ($S'$) moving alongside the particle at the exact same initial horizontal velocity:

$$\mathbf{v}_{\mathrm{box}} = v \hat{\mathbf{x}}, \qquad \mathbf{v}_{\mathrm{particle}} = v \hat{\mathbf{x}}$$

Relative to an observer inside the box, the particle starts completely at rest:

$$\mathbf{v}' = \mathbf{v}_{\mathrm{particle}} - \mathbf{v}_{\mathrm{box}} = \mathbf{0}$$

As the box enters the magnetic field region, both observers see the particle accelerate upward. Yet inside $S'$, the magnetic force vanishes identically:

$$\mathbf{F}'_{\mathrm{mag}} = q(\mathbf{v}' \times \mathbf{B}') = q(\mathbf{0} \times \mathbf{B}') = \mathbf{0}$$

A magnetic field alone cannot initiate motion from rest.

https://github.com/user-attachments/assets/2efe91bd-7c4b-47c9-9a4e-0b2b1e757cd2

---

## ⚡ Step 3: Inside Frame $S'$ — Emergence of the Electric Field

To account for the upward force $\mathbf{F}' \approx \mathbf{F} = +q v B_0 \hat{\mathbf{y}}'$ acting on a stationary charge, the internal observer must conclude that an **electric field** is present inside the box:

$$\mathbf{F}' = q \mathbf{E}' \implies \mathbf{E}' = +v B_0 \hat{\mathbf{y}}'$$

> **Note:** For arbitrary speeds $v$, the exact Lorentz transformation gives $\mathbf{E}' = \gamma v B_0 \hat{\mathbf{y}}'$ and $\mathbf{B}' = -\gamma B_0 \hat{\mathbf{z}}'$, reducing to the expressions used here when $v \ll c$.

What frame $S$ attributes to a velocity-dependent magnetic force, frame $S'$ experiences directly as an electric field pulling the charge upward:

https://github.com/user-attachments/assets/dd98e731-110f-45dc-bfac-66a2edc85440

---

## 🌀 Step 4: After Liftoff — Both Fields Act Together in $S'$

In the low-velocity limit, the magnetic field transforms nearly unchanged:

$$\mathbf{B}' \approx \mathbf{B} = -B_0 \hat{\mathbf{z}}'$$

So frame $S'$ actually contains **both** fields:
- $\mathbf{E}' = +v B_0 \hat{\mathbf{y}}'$ (pulls upward)
- $\mathbf{B}' = -B_0 \hat{\mathbf{z}}'$ (deflects any moving charge)

As soon as $\mathbf{E}'$ accelerates the charge upward ($\mathbf{v}' = v'_y \hat{\mathbf{y}}'$ with $v'_y > 0$), the magnetic force switches on:

$$\mathbf{F}'_{\mathrm{mag}} = q\left(v'_y \hat{\mathbf{y}}' \times (-B_0 \hat{\mathbf{z}}')\right) = -q v'_y B_0 \hat{\mathbf{x}}'$$

This pushes the particle **backward** ($-\hat{\mathbf{x}}'$) toward the rear wall of the box.

### Equations of Motion in $S'$
With the full Lorentz force $\mathbf{F}' = q\mathbf{E}' + q(\mathbf{v}' \times \mathbf{B}')$, the components of Newton's second law are:

$$\frac{dv'_x}{dt'} = -\omega v'_y, \qquad \frac{dv'_y}{dt'} = \omega(v + v'_x),$$

where $\omega = \frac{qB_0}{m}$ and $R = \frac{v}{\omega} = \frac{mv}{qB_0}$. Integrating with $\mathbf{r}'(0) = \mathbf{0}$ and $\mathbf{v}'(0) = \mathbf{0}$ yields:

$$x'(t') = R\big(\sin(\omega t') - \omega t'\big)$$

$$y'(t') = R\big(1 - \cos(\omega t')\big)$$

---

## 🎡 Step 5: The Cycloidal Trajectory

The equations above describe a **cycloid**—the path traced by a point on the rim of a rolling wheel.

https://github.com/user-attachments/assets/07c297e5-1234-478a-8156-8dc18dfa00c1

### Motion Cycle in Frame $S'$
1. **Lift-off ($\omega t' = 0$):** Starts at rest on the floor; only $\mathbf{E}'$ acts, accelerating the particle upward.
2. **Backward Deflection ($0 < \omega t' < \pi$):** Rising vertical speed activates $\mathbf{B}'$, pulling the particle backward ($-\hat{\mathbf{x}}'$).
3. **Crest ($\omega t' = \pi$):** Reaches maximum height $y'_{\max} = 2R$ with $v'_y = 0$ and peak backward velocity $v'_x = -2v$.
4. **Descent & Cusp ($\pi < \omega t' < 2\pi$):** Because $v'_x < 0$, the vertical magnetic force points downward (overcoming $\mathbf{E}'$ whenever $|v'_x| > v$), guiding the particle back to rest on the floor at $\omega t' = 2\pi$ before repeating.

### Full Simulation in Frame $S'$
https://github.com/user-attachments/assets/ae8dfc3d-776a-402a-a520-42b263a23ab8

---

## ⚖️ Comparing the Two Frames

| Feature | Laboratory Frame ($S$) | Co-Moving Frame ($S'$) |
| :--- | :--- | :--- |
| **Fields** | $\mathbf{E} = 0, \quad \mathbf{B} = -B_0 \hat{\mathbf{z}}$ | $\mathbf{E}' = +v B_0 \hat{\mathbf{y}}', \quad \mathbf{B}' = -B_0 \hat{\mathbf{z}}'$ |
| **Active Force** | $q(\mathbf{v} \times \mathbf{B})$ | $q\mathbf{E}' + q(\mathbf{v}' \times \mathbf{B}')$ |
| **Trajectory** | Circular Motion | Cycloidal Motion |
| **Why It Lags Behind** | Turning upward reduces $v_x$ below $v$, so the box moves ahead. | Upward speed produces a backward magnetic force $-q v'_y B_0 \hat{\mathbf{x}}'$. |
| **Horizontal Position** | $x(t) = R \sin(\omega t)$ | $x'(t') = R(\sin(\omega t') - \omega t')$ |
| **Vertical Position** | $y(t) = R(1 - \cos(\omega t))$ | $y'(t') = R(1 - \cos(\omega t'))$ |

---

## ⚡ Work and Energy Are Frame-Dependent

- **In Frame $S$:** The magnetic force does **zero work** ($W = 0$), keeping kinetic energy constant at $K = \frac{1}{2}mv^2$.
- **In Frame $S'$:** The induced electric field $\mathbf{E}'$ does **real work**, oscillating the kinetic energy between $0$ (at the floor cusps) and $2mv^2$ (at the crest, where $|v'_x| = 2v$).

Work and kinetic energy therefore depend on the observer's frame, transforming consistently across inertial frames as part of the energy–momentum four-vector $p^\mu$.

---

## 🏁 Conclusion: The Unity of Electromagnetism

This thought experiment mirrors the moving magnet and conductor dilemma that motivated Einstein's 1905 formulation of Special Relativity, leading to two core insights:

1. **Fields Are Observer-Dependent:** Electric and magnetic fields are not separate absolute entities—they are frame-dependent 3D projections of a single four-dimensional **electromagnetic field tensor**:

```math
F^{\mu\nu} = \begin{pmatrix}
0 & -E_x/c & -E_y/c & -E_z/c \\
E_x/c & 0 & -B_z & B_y \\
E_y/c & B_z & 0 & -B_x \\
E_z/c & -B_y & B_x & 0
\end{pmatrix}
```

2. **Physical Events Remain Invariant:** Although the trajectories differ geometrically (a circle in $S$ versus a cycloid in $S'$), both observers agree on every physical event—the maximum height ($y_{\max} = 2R$), the periodic return to the floor ($t = nT$), and the exact relative position between the particle and the box walls.

> **Takeaway:** Electrodynamics and Special Relativity are inseparable. Regardless of which inertial frame you choose, the underlying physical reality remains strictly invariant.
   
2. **Physical Events Remain Invariant:** Although the trajectories differ geometrically (a circle in $S$ versus a cycloid in $S'$), both observers agree on every physical event—the maximum height ($y_{\max} = 2R$), the periodic return to the floor ($t = nT$), and the exact relative position between the particle and the box walls.

> **Takeaway:** Electrodynamics and Special Relativity are inseparable. Regardless of which inertial frame you choose, the underlying physical reality remains strictly invariant.
