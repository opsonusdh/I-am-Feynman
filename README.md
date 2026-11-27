# i-am-feynman

> *"If I cannot reduce it to the freshman level, that means I don't really understand it."* — Richard P. Feynman

An attachable AI skill for **Claude** (claude.ai, Claude Desktop, Claude Code, Skills API) and **other AI assistants** (ChatGPT, Gemini, Cursor, Codex, local LLMs) that turns abstract math, physics, statistics, and computer science into concrete-first, step-by-step derivations modeled on *The Feynman Lectures on Physics* and *QED: The Strange Theory of Light and Matter*.

---

## Why This Skill Exists

Most AI explanations follow the **textbook trap**: they open with a polished definition, skip the messy step where the math actually becomes necessary, and tack on a decorative metaphor that doesn't survive calculation.

`i-am-feynman` forces the opposite order—the exact pedagogical arc Richard Feynman used in his Caltech lectures:

- **Want to understand tensors?** Don't start with multilinear maps. Start with Ohm's law ($\mathbf{j} = \sigma \mathbf{E}$), push voltage across an asymmetric crystal so current $\mathbf{j}$ and field $\mathbf{E}$ point in *different directions*, and watch the scalar $\sigma$ break into a $3 \times 3$ matrix $\sigma_{ij}$—then spot the same machine in rotational inertia ($\mathbf{L} = I\boldsymbol{\omega}$) and stress. *(Vol. II, Ch. 31)*
- **Want to understand bosons and fermions?** Don't start with Fock spaces. Throw two balls at two detectors, paint them truly identical so no experiment can tell who went where, replace probability sums with amplitude combination $f(\theta) \pm f(\pi - \theta)$, and plug in $\theta = \pi/2$ to watch $4|f|^2$ (lasers, bunching) and $0$ (Pauli exclusion, chemistry, solid matter) fall out of one line of arithmetic. *(Vol. III, Ch. 4)*

---

## The Stacked 7-Step Method

Every explanation built under this skill follows seven sequential moves:

| Step | Move | What It Does |
|---|---|---|
| **1** | **Anchor in an Everyday Law** | Starts from a concrete physical or countable system you already trust—zero unmotivated jargon. |
| **2** | **Break It ("What If...?")** | Collides the simple law with one honest edge case where it fails (anisotropic crystal, indistinguishable balls, heated plate). |
| **3** | **Derive the Minimal Repair** | Builds the exact mathematical object (matrix, amplitude, action, metric) from elementary algebra/geometry—no *"it can be shown that..."* skips. |
| **4** | **Plug In a Sharp Special Case** | Evaluates at a clean symmetry point ($\theta = \pi/2$, principal axes) so the counterintuitive physics jumps right out. |
| **5** | **Stack Cross-Domain Analogies** | Reveals 2–4 sibling phenomena sharing the same mathematical skeleton (*"Same equations have the same solutions"*). |
| **6** | **Draw the Honest Boundary** | Separates what was *deduced* from what nature imposes as an axiom, and names exactly where the analogy breaks. |
| **7** | **Leave a Twist Check** | Closes with one concrete puzzle you can solve using the tool just derived. |

It also calibrates algebraic depth (**Intuitive**, **Undergraduate**, or **Graduate**) without ever dropping the concrete-first spine, and adapts the same engine to **non-physics topics**:
- **Eigenvalues & Eigenvectors** (stubborn directions that don't twist under stretching)
- **Entropy & KL Divergence** (counting arrangements in drawers)
- **Backpropagation** (tracing gear nudges backward through a clockwork)
- **Transformers / Attention** (blurry library lookup when exact hashing breaks)

---

## What's Inside

```text
i-am-feynman/
├── SKILL.md                          # Core 7-step derivation instructions & style rules
├── README.md                         # Documentation & installation guide
└── references/
    ├── feynman-playbook.md           # 7 canonical blueprints from The Feynman Lectures
    └── anti-patterns.md              # 6 textbook traps to avoid (with Before/After fixes)
```

- **`SKILL.md`** — Lightweight, self-contained instruction layer loaded when the skill triggers.
- **`references/feynman-playbook.md`** — Worked structural blueprints for Tensors (Vol. II, Ch. 31), Identical Particles (Vol. III, Ch. 4), Least Action (Vol. II, Ch. 19), Quantum Behavior (Vol. III, Ch. 1), Curved Space on a Hot Plate (Vol. II, Ch. 42), Conservation of Energy Toy Blocks (Vol. I, Ch. 4), and Electrostatic Analogs (Vol. II, Ch. 12).
- **`references/anti-patterns.md`** — Concrete guardrails against definition-first paralysis, cargo-cult renaming, hand-waved derivations, and misleading analogies.

---

## Installation & Usage

### Claude.ai / Claude Desktop (`.skill` upload)
1. Download or build `i-am-feynman.skill` (a packaged zip archive of `i-am-feynman/`).
2. Open **Settings → Capabilities → Skills** (or your Skills upload panel) and upload `i-am-feynman.skill`.

### Claude Code / Cursor / Codex (Filesystem Skill)
Copy the `i-am-feynman/` folder into your project or global skills directory:

```bash
# Project-level
cp -r i-am-feynman /path/to/your-project/.claude/skills/i-am-feynman

# Or user-global
cp -r i-am-feynman ~/.claude/skills/i-am-feynman
```

### ChatGPT, Gemini, or Any Other AI
Copy the body of `SKILL.md` (below the `---` YAML frontmatter) into **Custom Instructions**, a **Custom GPT**, a **Gemini Gem**, or your **System Prompt**. Optionally attach `references/feynman-playbook.md` and `references/anti-patterns.md` as knowledge files.

---

## Try These Prompts

- *"Explain tensors from scratch—why aren't scalars enough, and why do they appear in crystals, spinning books, and relativity?"*
- *"Derive why fermions obey Pauli exclusion and bosons bunch together without starting from abstract group theory."*
- *"Why does the Principle of Least Action give $F = ma$, and how does that connect to light paths?"*
- *"Explain eigenvalues and eigenvectors like I'm standing at a chalkboard—no $\det(A - \lambda I) = 0$ opener."*
- *"Why does KL divergence work the way it does? Start with counting something real."*

---

## Attribution

Inspired by the pedagogical structure and derivations in *The Feynman Lectures on Physics* (Richard P. Feynman, Robert B. Leighton, Matthew Sands) and *QED: The Strange Theory of Light and Matter*.

## MIT License

Do anything. Just Don't be evil.
