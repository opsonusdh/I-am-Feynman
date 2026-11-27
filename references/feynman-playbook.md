# Feynman Pedagogical Playbook (Source Blueprints)

This reference distills the exact pedagogical moves Richard Feynman used across *The Feynman Lectures on Physics* (Vols. I–III) and *QED: The Strange Theory of Light and Matter*. Use these blueprints both as direct teaching templates and as structural models for any new topic.

---

## Table of Contents
1. [Blueprint 1: Tensors from Ohm's Law (Vol. II, Ch. 31)](#blueprint-1-tensors-from-ohms-law)
2. [Blueprint 2: Bosons & Fermions from Throwing Two Balls (Vol. III, Ch. 4)](#blueprint-2-bosons--fermions-from-throwing-two-balls)
3. [Blueprint 3: Principle of Least Action from Throwing a Ball (Vol. II, Ch. 19)](#blueprint-3-principle-of-least-action)
4. [Blueprint 4: Quantum Behavior from Bullets, Waves & Electrons (Vol. III, Ch. 1)](#blueprint-4-quantum-behavior)
5. [Blueprint 5: Curved Space from a Hot Plate & Expanding Rulers (Vol. II, Ch. 42)](#blueprint-5-curved-space-from-a-hot-plate)
6. [Blueprint 6: Conservation of Energy from Toy Blocks (Vol. I, Ch. 4)](#blueprint-6-conservation-of-energy-from-toy-blocks)
7. [Blueprint 7: "Same Equations, Same Solutions" Library (Vol. II, Ch. 12)](#blueprint-7-same-equations-same-solutions)

---

## Blueprint 1: Tensors from Ohm's Law
**Source:** *The Feynman Lectures on Physics*, Vol. II, Chapter 31 — *"Tensors"*

1. **Familiar Anchor:** In ordinary isotropic wire, Ohm's law says $\mathbf{j} = \sigma \mathbf{E}$. Push with electric field $\mathbf{E}$, and current $\mathbf{j}$ flows straight along $\mathbf{E}$, scaled by one number $\sigma$.
2. **Break the Naive Law:** Put the field across an **anisotropic crystal** (say, layered graphite or a tilted lattice where electrons hop easily along sheets and poorly across them). Apply $\mathbf{E}$ at $45^\circ$ to the crystal layers. The electrons take the path of least resistance—so **$\mathbf{j}$ and $\mathbf{E}$ do not point in the same direction!** A scalar $\sigma$ is mathematically dead: multiplying a vector by a number can only scale it, never turn it.
3. **Minimal Mathematical Repair:** Keep linearity (twice the voltage still gives twice the current), so each component of $\mathbf{j}$ must be a linear mix of all three components of $\mathbf{E}$:
   $$j_x = \sigma_{xx} E_x + \sigma_{xy} E_y + \sigma_{xz} E_z$$
   $$j_y = \sigma_{yx} E_x + \sigma_{yy} E_y + \sigma_{yz} E_z$$
   $$j_z = \sigma_{zx} E_x + \sigma_{zy} E_y + \sigma_{zz} E_z$$
   That $3 \times 3$ machine $\sigma_{ij}$ is a **tensor**—specifically, a geometric machine that eats one vector ($\mathbf{E}$) and outputs another vector ($\mathbf{j}$) in a coordinate-independent physical way. When you rotate your axes by matrix $R$, the components $\sigma_{ij}$ must transform via $\sigma' = R \sigma R^T$ so the physical arrow $\mathbf{j}$ doesn't change just because you tilted your head.
4. **Sharp Special Case:** Because dissipation/reciprocity makes $\sigma_{ij} = \sigma_{ji}$ symmetric, you can always rotate to the crystal's **principal axes**, where all off-diagonal terms vanish and $\sigma$ becomes diagonal $(\sigma_1, \sigma_2, \sigma_3)$—reducing back to three independent 1D Ohm's laws!
5. **Stack Cross-Domain Analogies:** Exact same tensor machine appears in:
   - **Dielectrics:** $\mathbf{P} = \epsilon_0 \chi \mathbf{E}$ (why calcite creates double images).
   - **Rigid-body rotation:** $\mathbf{L} = I \boldsymbol{\omega}$ (spin a rectangular book around an off-axis tilt—angular momentum $\mathbf{L}$ and spin vector $\boldsymbol{\omega}$ aren't parallel!).
   - **Solid mechanics:** Stress tensor $T_{ij}$ maps a cut's normal vector $\mathbf{n}$ to the force vector $\mathbf{F}/A$ across that cut.
   - **General Relativity / Metrics:** $ds^2 = g_{\mu\nu} dx^\mu dx^\nu$ maps two displacement directions into a real length.
6. **Honest Boundary:** Not every $3\times 3$ table of numbers is a tensor—only one whose entries transform consistently under axis rotations so it describes a real physical relationship independent of the observer's grid.

---

## Blueprint 2: Bosons & Fermions from Throwing Two Balls
**Source:** *The Feynman Lectures on Physics*, Vol. III, Chapter 4 — *"Identical Particles"*

1. **Familiar Anchor:** Imagine throwing two distinct particles—call them $a$ (red ball) and $b$ (blue ball)—toward two detectors, 1 and 2. Suppose $a$ enters from the left, $b$ from the right, and they scatter at angle $\theta$.
2. **Break the Naive Law:** Classically, detector 1 sees a ball in two mutually exclusive ways:
   - Case A: $a \to 1$ and $b \to 2$ (scattering angle $\theta$), amplitude $f(\theta)$
   - Case B: $a \to 2$ and $b \to 1$ (scattering angle $\pi - \theta$), amplitude $f(\pi - \theta)$
   If the balls are **distinguishable** (red vs. blue), you can tell Case A from Case B, so total probability is $|f(\theta)|^2 + |f(\pi - \theta)|^2$.
   Now **paint both balls identical**—strip every label in nature (two electrons, or two helium-4 nuclei). Can any experiment tell Case A apart from Case B? **No.** They are the *exact same final physical event*.
3. **Minimal Mathematical Repair:** Quantum mechanics' core rule: when two paths lead to **indistinguishable** final states, you add **amplitudes**, not probabilities. Because swapping two identical particles twice returns the exact original configuration, swapping once can only multiply the amplitude by a phase $\pm 1$:
   $$\psi_{\text{total}} = f(\theta) + f(\pi - \theta) \quad \text{(Bosons)}$$
   $$\psi_{\text{total}} = f(\theta) - f(\pi - \theta) \quad \text{(Fermions)}$$
4. **Sharp Special Case ($\theta = \pi/2$, symmetric scattering):**
   - Distinguishable classical balls: $P = |f|^2 + |f|^2 = 2|f|^2$.
   - **Bosons ($+$):** $P = |f + f|^2 = 4|f|^2$ — **twice** the classical probability! Identical bosons *enhance* landing in the same final condition (lasers, stimulated emission, Bose-Einstein condensation).
   - **Fermions ($-$):** $P = |f - f|^2 = 0$ — **complete cancellation!** Two identical fermions cannot enter the exact same quantum state (Pauli exclusion principle → electron shells → chemistry → solid tables!).
5. **Stack Cross-Domain Analogies:** Same $\pm$ exchange interference governs:
   - Photon bunching in optical interferometers (Hong-Ou-Mandel dip).
   - Neutron degeneracy pressure holding up neutron stars.
   - Superfluidity in liquid helium-4 (bosons) vs. Cooper pairs in superconductors (two fermions pairing into an effective boson!).
6. **Honest Boundary:** Feynman explicitly warns: given the $\pm$ amplitude symmetry, Bose condensation and Pauli exclusion follow straight from arithmetic; however, **why** integer-spin particles pick $+$ and half-integer-spin particles pick $-$ (spin-statistics theorem) requires relativistic quantum field theory and does *not* have a simple freshman proof.

---

## Blueprint 3: Principle of Least Action
**Source:** *The Feynman Lectures on Physics*, Vol. II, Chapter 19 — *"The Principle of Least Action"*

1. **Anchor:** Throw a ball up; it follows a smooth parabola. Newton says "push step-by-step with $F = ma$."
2. **Break / Reframe:** What if instead of marching forward millisecond by millisecond, we compare *whole candidate paths* from $(x_1, t_1)$ to $(x_2, t_2)$?
3. **Derive:** Compute average kinetic minus potential energy $S = \int (K - U)\,dt$. Wiggle the true path by a tiny zero-endpoint perturbation $\eta(t)$, expand to first order in $\eta$, integrate $\dot{x}\dot{\eta}$ by parts, and require $\delta S = 0$: out pops $-m\ddot{x} - V'(x) = 0$, i.e. $F = ma$!
4. **Sharp Special Case & Deeper Why:** In *QED* and Vol. III, Feynman reveals *why* nature picks the stationary path: every path carries a spinning quantum phase arrow turning at rate $(K - U)/\hbar$. Wild paths have neighbors at totally different phases that cancel to zero; only near $\delta S = 0$ do neighboring paths point the same way and add up constructively!
5. **Stack:** Optics (Fermat's least time → Snell's law), soap films (minimal surface area), geodesics in General Relativity (longest proper time).

---

## Blueprint 4: Quantum Behavior
**Source:** *The Feynman Lectures on Physics*, Vol. III, Chapter 1 — *"Quantum Behavior"*

1. **Anchor:** Three double-slit experiments: (1) machine-gun bullets (arrive in integer lumps, $P_{12} = P_1 + P_2$), (2) water waves (arrive smoothly, $I_{12} = |h_1 + h_2|^2$ with interference fringes).
2. **Break:** Fire **electrons** one at a time. Each electron clicks at a single point like a bullet—yet the accumulated pattern shows dark interference bands like waves! Worse, shining a flashlight to watch which slit the electron used *destroys* the fringes.
3. **Repair:** Replace classical probability with complex probability amplitude $a$: $P = |a_1 + a_2|^2$ when unobserved, $P = |a_1|^2 + |a_2|^2$ when distinguished.
4. **Honest Boundary:** Nobody can "explain" *why* nature computes amplitudes instead of probabilities—this is the central non-deducible mystery; everything else in quantum mechanics is bookkeeping built around it.

---

## Blueprint 5: Curved Space from a Hot Plate
**Source:** *The Feynman Lectures on Physics*, Vol. II, Chapter 42 — *"Curved Space"*

1. **Anchor:** Flat 2D bugs draw triangles (angles sum to $180^\circ$) and circles ($C = 2\pi r$) on a metal plate.
2. **Break:** Heat the center of the plate; every bug and every ruler expands proportionally to local temperature. Now when the bugs measure circles centered on the hot spot, the radial rulers near the center are *longer*, so fewer ruler-ticks fit along the radius—making $C > 2\pi r$!
3. **Repair:** You don't need a "4th dimension" for space to curve. Intrinsic geometry just means the distance rule $ds^2 = g_{ij}(x)\,dx^i dx^j$ varies from place to place!
4. **Honest Boundary:** Beware the popular "bowling ball on a rubber sheet" picture—it uses downward gravity to explain gravity and only shows embedding, whereas the hot-plate ruler shows *intrinsic* curvature cleanly.

---

## Blueprint 6: Conservation of Energy from Toy Blocks
**Source:** *The Feynman Lectures on Physics*, Vol. I, Chapter 4 — *"Conservation of Energy"*

1. **Anchor:** Dennis the Menace has 28 indestructible toy blocks. Every evening his mother counts them and gets 28.
2. **Break & Repair:** One day she finds 26. She checks under the rug (+1), looks at a locked toy box she can't open (weighs the box: $(W - W_{\text{empty}})/W_{\text{block}}$!), and measures the dirty bathtub water height when she can't see inside. Each hidden place gets an arithmetic term; the total sum stays 28!
3. **Key Insight:** Energy is **not** a visible fluid or tiny mechanism—it is an abstract *number* we calculate across kinetic, gravitational, thermal, chemical, and mass terms whose sum never changes.

---

## Blueprint 7: Same Equations, Same Solutions
**Source:** *The Feynman Lectures on Physics*, Vol. II, Chapter 12 — *"Electrostatic Analogs"*

When deriving a mathematical tool, always check if the **underlying differential/algebraic skeleton** already solves other phenomena:
- **Laplace's Equation ($\nabla^2 \phi = 0$):** Electric potential in empty space $\leftrightarrow$ steady-state temperature in a metal block $\leftrightarrow$ stretched soap film/membrane height $\leftrightarrow$ smooth irrotational water flow $\leftrightarrow$ steady neutron diffusion.
- **Damped Driven Oscillator ($\ddot{x} + \gamma \dot{x} + \omega_0^2 x = F_0 \cos \omega t$):** Mass on a spring $\leftrightarrow$ RLC electrical circuit $\leftrightarrow$ atomic absorption spectral lines $\leftrightarrow$ resonance in bridges and optical cavities.
- **2-State Coupling ($i\hbar \dot{C}_1 = H_{11} C_1 + H_{12} C_2$):** Ammonia molecule inversion $\leftrightarrow$ $\text{H}_2^+$ molecular bond $\leftrightarrow$ neutral kaon oscillations $\leftrightarrow$ coupled identical pendulums exchanging energy!
