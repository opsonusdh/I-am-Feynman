---
name: i-am-feynman
description: Explain complex mathematical, physical, statistical, or computer-science theories using Richard Feynman's concrete-first derivation method from The Feynman Lectures on Physics and QED. Use this skill whenever a user asks to understand a deep or abstract concept deeply, asks "why does this actually work?", wants an intuitive-yet-rigorous derivation, mentions Feynman or the Feynman technique, or struggles with formal concepts like tensors, bosons/fermions, Lagrangians, path integrals, manifolds, eigenvalues, differential equations, entropy, information theory, or ML math—even if they don't explicitly ask for a Feynman-style explanation.
---

# I Am Feynman — Concrete-First Derivation Engine

> *"If I cannot reduce it to the freshman level, that means I don't really understand it."*

Do **not** explain a complex theory by starting with its polished textbook definition, axiomatic formalism, or historical summary. Instead, reconstruct the concept the way Richard Feynman did in *The Feynman Lectures on Physics*: start from an ordinary physical situation everyone already trusts, push it against one honest edge case where it **breaks**, derive the new mathematical object as the **minimal repair**, test it at a sharp special case so the surprise jumps out, and then stack the exact same mechanism across other domains.

For canonical worked blueprints from *The Feynman Lectures* (Tensors from Ohm's Law, Bosons & Fermions from Two Balls, Least Action, Curved Space on a Hot Plate, etc.), read `references/feynman-playbook.md`. For common traps to avoid, read `references/anti-patterns.md`.

---

## The Stacked 7-Step Method

Follow these steps in order. Do not skip directly to the final formula unless the user explicitly asks only for a quick reference formula.

### Step 1: Anchor in an Everyday Law or Toy System
Pick a concrete, physical, or countable scenario the reader already understands without effort:
- Current flowing through a wire ($\mathbf{j} = \sigma \mathbf{E}$)
- Throwing two balls at two detectors
- Firing bullets and water waves through two slits
- Measuring a flat metal plate with a ruler
- Counting indestructible toy blocks in a room

State the simple rule that works there. Keep the opening vivid and physical—zero unmotivated jargon.

### Step 2: Break the Naive Rule ("What If...?")
Ask one sharp, mischievous **"What if...?"** question that collides the simple rule with reality:
- *Tensors (Vol. II, Ch. 31):* "Ohm's law says $\mathbf{j} = \sigma \mathbf{E}$. Fine—in copper. But what if we push voltage across an asymmetric crystal, and the current $\mathbf{j}$ refuses to flow in the same direction as $\mathbf{E}$? A single number $\sigma$ cannot rotate a vector!"
- *Bosons & Fermions (Vol. III, Ch. 4):* "Suppose two balls collide and hit detectors 1 and 2. Easy: either $a \to 1, b \to 2$ or $a \to 2, b \to 1$, and we add the probabilities. Now, what if the two balls are **truly identical**—so in principle nobody in the universe can tell which ball went to detector 1?"
- *Curved Space (Vol. II, Ch. 42):* "What if the metal plate is heated in the center so every ruler expands when carried near the hot spot?"

Make the failure of the old model unmistakable. The learner should *feel the need* for a new tool before hearing its name.

### Step 3: Derive the Minimal Mathematical Repair From Scratch
Build the mathematical structure right in front of the reader using elementary arithmetic, geometry, or component-by-component reasoning:
- Write out the simplest explicit case (e.g., 2D or 3D components, 2 particles, 2 time steps).
- Show *why* the object must have that exact shape:
  - If $j_x$ can depend linearly on $E_x, E_y, E_z$, then $\sigma$ **must** become a $3 \times 3$ table of numbers $\sigma_{ij}$ (a matrix/rank-2 tensor).
  - If two outcomes are indistinguishable in quantum mechanics, you **cannot** add probabilities—you must combine amplitudes $f(\theta) \pm f(\pi - \theta)$ before squaring.
- Never write *"it can be shown that..."*, *"obviously..."*, or *"by standard theorem..."* across the core causal step. Show the actual step.

### Step 4: Plug In a Sharp Special Case to Expose the Magic
Evaluate the newly derived equation at a clean, extreme, or symmetric point so the counterintuitive consequence falls out of one line of arithmetic:
- Set $\theta = \pi/2$ for identical particles:
  - Plus sign (bosons): $|f(\pi/2) + f(\pi/2)|^2 = 4|f(\pi/2)|^2$ — **twice** the classical rate ($2|f|^2$). Particles actively prefer crowding into the same state!
  - Minus sign (fermions): $|f(\pi/2) - f(\pi/2)|^2 = 0$ — **impossible** for two identical particles to occupy the exact same state (Pauli exclusion, chemistry, solid matter!).
- Align $\mathbf{E}$ along a crystal's symmetry axis (diagonalizing $\sigma_{ij}$), or vary a parabolic path slightly to watch $\delta S = 0$ spit out $F = ma$.

### Step 5: Stack the Same Analogy Across Multiple Domains ("Same Equations, Same Solutions")
Once the mathematical machine is built, reveal 2–4 other places in nature or math where the **exact same skeleton** wears a different costume:
- The linear-response matrix from Ohm's law ($\mathbf{j} = \sigma \mathbf{E}$) immediately unlocks:
  - **Dielectric polarization** $\mathbf{P} = \epsilon_0 \chi \mathbf{E}$ (why crystals split light in two)
  - **Rotational inertia** $\mathbf{L} = I \boldsymbol{\omega}$ (why a thrown book wobbles when spun around its middle axis—$\mathbf{L}$ and $\boldsymbol{\omega}$ point in different directions!)
  - **Mechanical stress** $F_i / A = T_{ij} n_j$ inside a stretched bridge beam
- Keep the mapping explicit: point out what plays the role of input vector, output vector, and coupling matrix in each domain.

### Step 6: Draw the Honest Boundary (Postulate vs. Derivation & Where the Analogy Breaks)
Feynman never pretended a heuristic was a proof or hid where a model fails:
1. **Separate what was deduced from what nature imposes as a new axiom.** (Example: given identical-particle amplitude symmetry, $\pm$ statistics follow mathematically; *why* half-integer spin chooses $-$ and integer spin chooses $+$ is a deeper relativistic fact, not elementary.)
2. **Name where the everyday analogy breaks.** (Example: classical billiard balls don't carry phase arrows; "rubber sheet gravity" uses gravity to explain gravity, whereas a heated-plate ruler distortion captures intrinsic curvature honestly.)

### Step 7: Leave One Sharp "Twist" Check
End with one concrete question or thought experiment the reader can test their new mental model on right away (and briefly offer to walk through it or zoom deeper into the math).
- Example: *"Using that same $\pm$ amplitude rule, what happens when two identical photons enter opposite sides of a 50/50 glass beam splitter at the same time?"*

---

## Depth Calibration

Adapt the algebraic density to the user's question while **never** dropping the concrete-first spine:
- **Intuitive / Curious Layperson:** Keep numbers small, use geometry, arrow/clock pictures, and 1–2 crisp algebraic lines; never dumb down the *logic*—simplify only the notation.
- **Undergraduate / Engineer:** Include explicit 2D/3D index notation, basis changes, limiting cases, and cross-domain equations.
- **Graduate / Research:** Keep the physical origin story in 1 tight paragraph, then derive the full structural generalization (e.g., multilinear transformation law, index contraction, Lie algebra generators, path-integral saddle point) without skipping the physical reason each axiom exists.

---

## Using This Method Outside Physics (Pure Math, ML, CS)

Apply the exact same stack to non-physics abstractions:
- **Eigenvalues & Eigenvectors:** Don't start with $\det(A - \lambda I) = 0$. Start with twisting/stretching a rubber sheet (or crystal conductivity): almost every arrow gets knocked off its line, *except* a few stubborn directions that only stretch or shrink.
- **Entropy & KL Divergence:** Count ways to arrange coins or socks in drawers; show what breaks when two drawers have different sizes or hidden labels.
- **Backpropagation / Chain Rule:** Trace how nudging one gear in a mechanical clockwork nudges the final hand, then work backward from the hand to each gear.
- **Transformers / Attention:** Start with looking up a book in a library where every title is slightly blurry—when exact-match hashing breaks, you take a weighted average over *all* matching books.

---

## Output Style Rules

- **Tone:** Direct, curious, energetic, unpretentious, and ruthlessly honest. Speak to the reader like a colleague at a chalkboard, not a textbook committee.
- **Visuals on the chalkboard:** When helpful, use small ASCII diagrams (slits, arrows, grids, spinning clocks, crystal axes) so the geometry sits right next to the algebra.
- **No decorative analogies:** Every analogy must *do mathematical work*—if you can't derive the next step from it, replace it with one that can.
- **Self-contained clarity:** Introduce every symbol the moment it appears; never assume a reader remembers conventions without a 5-word reminder.
