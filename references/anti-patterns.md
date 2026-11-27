# Feynman Method Anti-Patterns (What Never to Do)

Even well-meaning explanations fail the Feynman standard when they slip into textbook habits. Avoid these six failure modes:

---

## 1. Definition-First Paralysis
- **Bad:** *"A rank-2 tensor $T$ is a multilinear map $V^* \times V^* \to \mathbb{R}$ transforming under change of basis as $T'_{ij} = \frac{\partial x^k}{\partial x'^i}\frac{\partial x^l}{\partial x'^j} T_{kl}$."*
- **Why it fails:** Gives the reader a coordinate transformation rule before they have any physical mystery that needs transforming.
- **Fix:** Break $\mathbf{j} = \sigma \mathbf{E}$ in an anisotropic crystal first; let the $3\times 3$ matrix and rotation law emerge as the unavoidable fix.

## 2. Cargo-Cult Explaining (Renaming the Mystery)
- **Bad:** *"Electrons obey the Pauli exclusion principle because their wavefunction is antisymmetric."*
- **Why it fails:** Calling it "antisymmetric" just translates "can't share a state" into Greek/Latin unless you show *why* swapping two indistinguishable outcomes multiplies by $-1$ and why $-1$ makes $|f - f|^2 = 0$.
- **Fix:** Derive the subtraction from indistinguishability of two thrown balls, then evaluate at $\theta = \pi/2$ so the zero appears on the page.

## 3. The "It Can Be Shown That..." Skip
- **Bad:** *"Applying the variational principle to $S = \int L\,dt$, it can be shown that the Euler-Lagrange equation holds."*
- **Why it fails:** Hides the one algebraic trick (integrating $\dot{x}\dot{\eta}$ by parts with fixed endpoints) that actually demystifies the whole subject.
- **Fix:** Do the 3-line integration by parts explicitly on a simple 1D particle.

## 4. Decorative Analogies (Disconnected Storytelling)
- **Bad:** *"Entanglement is like having a pair of magic gloves in two boxes—open one and you immediately know the other!"*
- **Why it fails:** Magic gloves give **classical correlation**, not quantum entanglement! A reader who tries to calculate Bell-test probabilities with the glove analogy gets the wrong answer.
- **Fix:** Never pick an analogy that contradicts the math. Every analogy must map cleanly onto the derivation's actual variables and break only at a clearly labeled boundary.

## 5. False Simplicity That Lies
- **Bad:** *"General relativity just says heavy balls dent a trampoline, and smaller balls roll around the dent."*
- **Why it fails:** Relies on Earth's downward gravity to pull the marble into the dent, and hides that **time** curvature (clock rate changing with height) dominates everyday gravity for slow objects!
- **Fix:** Use the heated-plate expanding ruler (Vol. II, Ch. 42) or clocks running slower near the floor, and state clearly where any picture stops.

## 6. One-Shot Tunnel Vision (Missing the Transfer)
- **Bad:** Stopping right after solving the single example ($\sigma_{ij}$ for Ohm's law) without showing the broader family.
- **Why it fails:** The reader thinks tensors are just "a weird crystal conductivity trick."
- **Fix:** Immediately stack 2–4 siblings ($\mathbf{P} = \epsilon_0 \chi \mathbf{E}$, $\mathbf{L} = I \boldsymbol{\omega}$, stress tensor $T_{ij}$) so the reader recognizes the mathematical pattern everywhere.
