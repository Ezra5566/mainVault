---
tags: [physics, university-intro, mechanics, thermodynamics, waves, eandm, reference]
aliases: [Physics, Physics MOC, University Physics]
domain: science
unit: "Physics — Introductory University Sequence"
level: undergraduate
status: reference
updated: 2026
parent: "[[Mathematics for ML]]"
focus: [vectors, kinematics, dynamics, energy-momentum, rotational-motion, thermodynamics, waves-eandm]
---

# Physics — Map of Content

> [!abstract] What this branch is
> Introductory university physics — the two-semester sequence most STEM degrees require: **Mechanics + Thermal & Waves** (semester 1) and **Electricity & Magnetism + Optics** (semester 2). These notes are built as self-contained references, not crib sheets: every principle gets its equation, its *physical* justification, the failure modes students hit, and runnable Python to check the arithmetic.
>
> The branch pairs with [[06-Learn-Math/Calculus]] (everything here is derivatives and integrals in disguise) and [[06-Learn-Math/Discrete]] (the proof discipline — conservation laws are proved, not asserted).

> [!tip] Study order
> **Unit 0 — the tool kit** (do this first, or everything after it feels like guessing)
> Mathematics refresher: vectors, units and dimensional analysis, calculus ingredients. See [[Vectors]].
>
> **Unit 1–4 — Mechanics**
> 1. [[Kinematics]] — *describe* motion: position, velocity, acceleration, projectiles.
> 2. [[Dynamics]] — *explain* motion: Newton's three laws, free-body diagrams, friction, circular motion, drag.
> 3. [[Energy & Momentum]] — the two conserved quantities that let you skip the forces entirely: work–energy, impulse–momentum, collisions.
> 4. [[Rotational Motion]] — the angular version of kinematics + dynamics: torque, moment of inertia, angular momentum, rolling.
>
> **Unit 5–7 — Thermal & Waves**
> 5. [[Thermodynamics]] — temperature, heat, the first law, entropy, engines, and the ideal gas.
> 6. [[Waves & E&M]] — oscillation, superposition, and the classical field-theory synthesis of the course (split where your syllabus does).

> [!info] Why a CS / AI student should care
> - **Vectors & kinematics** → robot arms, physics engines, trajectory planning, projectile-target lead trimming.
> - **Dynamics** → collision response, torque limits, grasp simulation.
> - **Energy & momentum** → the conservation-law *habit* powers optimisation, gradient descent, and physics-informed learning.
> - **Thermodynamics** → entropy is the same quantity as in information theory; Landauer's principle bounds erasure costs.
> - **Waves & E&M** → signals, Fourier analysis, optics in vision.

> [!tip] How to actually study this (the loop)
> 1. Read the note **once** for the big picture.
> 2. Answer every `> [!question]` **from memory** (cover the `Reveal:`), on paper, then reveal.
> 3. Do the `> [!example]` worked examples **by hand before** reading the solution.
> 4. Run the Python snippets and check the printed number against your hand answer.
> 5. Revisit a week later: spacing beats cramming ([[03-Resources/Knowledge Management System]]).

Go to [[Mathematics for ML]] for the continuous / linear-algebra side of the same content.

---

## The Standard Intro Unit, Mapped

| Block | Note | The one-sentence takeaway |
|---|---|---|
| **0. Tool kit** | [[Vectors]] | Every law of mechanics is a vector equation; the arithmetic of arrows is not the arithmetic of numbers. |
| **1. Describe motion** | [[Kinematics]] | With $\vec a$ constant, three equations answer *every* question; projectiles are just 2D with $a_y=-g$. |
| **2. Explain motion** | [[Dynamics]] | $\sum\vec F = m\vec a$ — draw the free body diagram first and the algebra is usually trivial. |
| **3. Bypass the forces** | [[Energy & Momentum]] | If forces are ugly but states are known, use energy or momentum; both come from Newton's laws. |
| **4. Extended bodies** | [[Rotational Motion]] | $\vec\tau = I\vec\alpha$, $\vec L = I\vec\omega$: same laws, every term multiplied by a lever arm. |
| **5. Heat** | [[Thermodynamics]] | $\Delta U = Q - W$; the second law (entropy) is what forbids your perpetual motion machine. |
| **6. Oscillation & fields** | [[Waves & E&M]] | Anything displaced from equilibrium oscillates; charges produce fields that obey Gauss's, Faraday's and Ampère's laws. |

---

## How the Topics Connect

```text
        Vectors  (unit 0: the language everything is written in)
           |
           v
      Kinematics ──(add cause)──> Dynamics
           |                        │
           │                        ├──(time-integrate force)──> Momentum
           │                        └──(space-integrate force)──> Energy
           v                        │
      Projectiles ───────────────────┴──> Rotational Motion (angular twins)
                                                │
                                                v
                          Thermodynamics  (statistics of many particles)
                                                │
                                                v
                     Waves  (coupled oscillators) ──> E&M  (fields oscillate)
```

Three deep unities:
1. **Conservation laws** (energy, momentum, angular momentum) all descend from Newton's laws for isolated systems; Noether's theorem shows they descend from symmetries more generally.
2. **Rotational motion is the same mechanics with angle for position**; moment of inertia is the rotational mass of each bit, $\sum mr^2$.
3. **Waves are oscillators coupled to their neighbours**; E&M is just the wave law when the neighbours are the fields themselves.

---

## What a Serious Student Should Be Able to Do (the exam bar)

> [!warning] "Recognising" is not "solving"
> - Convert a word problem into a free-body diagram, then into equations, with no lookup.
> - State which of $\vec F = m\vec a$, $W = \Delta K$, $\vec p$ conservation, and $\vec L$ conservation applies, and justify the choice (closed system? no external torque? constant $\vec a$?).
> - Decompose any vector along any axis and not confuse $\sin$/$\cos$.
> - Derive $\Delta x = v_0 t + \frac12 a t^2$ from the definition of acceleration.
> - Find the minimum coefficient of friction to stop a block on an incline, from rest.
> - Compute the final velocities of a two-body elastic collision, in 1D and in the centre-of-mass frame.
> - Explain *why* the second law forbids a perpetual engine, in terms of entropy, not in terms of "impossible".
> - Use an ideal-gas relation from any initial state to any final state, without needing the path.
> - State what an inductor does with $L\,dI/dt$ — and explain why it is not a resistor.

---

## Related Notes (across the vault)

- [[06-Learn-Math/Calculus]] — derivatives and integrals.
- [[06-Learn-Math/Discrete]] — proof logic; Noether's theorem and symmetry arguments.
- [[Mathematics for ML]] — linear algebra; the $n$-dimensional continuation of [[Vectors]].
- [[03-Resources/Knowledge Management System]] — the spaced-recall method these notes assume.
- [[Generative AI - Map of Content]] — wider study cluster.

---

Each topic note follows the same pattern: YAML frontmatter (`tags:`, `aliases:`, `unit:`, `level:`, `focus:`, `updated:`, `status:`, `parent:`); an opening `> [!abstract]`; numbered sections with symbol tables; collapsible `> [!question]` active-recall toggles whose answer is the following `>` block; `> [!example]` worked examples; and `> [!warning]` error catalogs. Runnable Python is fenced at document level (never inside a callout, where the `> ` prefix would break `ast.parse`).
