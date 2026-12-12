---
tags: [physics, math-foundations, vectors, mechanics, undergraduate, reference]
aliases: [Vectors, Vector Algebra, Scalars and Vectors]
unit: "Physics — Unit 0: Mathematical Foundations"
level: undergraduate
focus: [cartesian-basis, magnitude, dot-product, cross-product, unit-vectors, decomposition, directional-cosines]
updated: 2026
status: reference
parent: "[[Physics - Map of Content]]"
---

# Vectors

> [!abstract] Why this is Unit 0
> Physics is full of quantities that are **not just a number**. "5 m forward" and "5 m backward" have the same size and opposite effects; "40 N along the rope" and "40 N into the ground" are different problems. The mathematical object that carries **magnitude *and* direction** is the **vector**, and nearly every law in introductory physics — $\sum\vec{F}=m\vec{a}$, $\vec{p}=m\vec{v}$, $\vec{\tau}=\vec{r}\times\vec{F}$, $\vec{F}=q\vec{v}\times\vec{B}$, $\vec{E}=-\nabla V$ — is a *vector equation*.
>
> If you can't add, subtract, dot, cross, and decompose vectors fluently, mechanics stops being reasoning and becomes guesswork about signs. This note is the tool kit: every later note assumes it.
>
> **CS / engineering payoff:** the same operations drive 3D graphics (surface normals from cross products, Lambert shading from dot products), game physics engines (impulse resolution along contact normals), robotics (Jacobians, wrench/force decomposition), and ML (norms in every regulariser, cosine similarity between embeddings).

---

## 1. Scalars vs Vectors

| Kind | Defines | Examples | Notation |
|---|---|---|---|
| **Scalar** | magnitude only | mass, time, temperature, charge, energy, pressure, speed, work | italic $m,\ t,\ T,\ \rho$ |
| **Vector** | magnitude **and** direction | displacement, velocity, acceleration, force, momentum, torque, electric & magnetic field | bold $\mathbf{A}$ or arrow $\vec{A}$ |

> [!warning] "Direction" is not an afterthought
> A vector is *drawn*: the arrow length encodes magnitude, the arrow head encodes direction. In a free-body diagram **the arrow is the physics** — a force you haven't drawn is a force you will forget to include in the sum. Never work a vector problem purely in symbols.

There is a third object worth naming now, because it trips people up in rotational motion: a **pseudovector** (axial vector) such as torque, angular velocity, and magnetic field. It transforms like a vector under rotations, but *flips sign* under a mirror reflection. This is why $\vec{\tau} = \vec r\times\vec F$ has a genuinely different character from $\vec{F} = m\vec{a}$ — and why the "right-hand rule" exists at all.

---

## 2. Representation in Cartesian Coordinates

Take an **orthonormal basis**: three unit vectors $\hat{\imath},\hat{\jmath},\hat{k}$ along $x,y,z$. "Orthonormal" = mutually perpendicular, each of length 1, right-handed ($\hat\imath\times\hat\jmath=\hat k$).

$$\vec{A} = A_x\,\hat\imath + A_y\,\hat\jmath + A_z\,\hat k \qquad\equiv\qquad (A_x,\ A_y,\ A_z)$$

- $A_x, A_y, A_z$ are the **components**: *signed* scalars. Negative components are not "small" — they point along the negative axis.
- The vector itself is an arrow in space; its components are a *description relative to a chosen frame*.
- **Rotate the axes and the components change, but the vector does not.** Confusing these two is the root of most sign errors in rotating-frame problems. See §3.5.

### 2.1 Magnitude (norm)

$$\lVert\vec A\rVert = A = \sqrt{A_x^2 + A_y^2 + A_z^2}$$

This is a 3D Pythagorean theorem: you move $A_x$ along $x$, $A_y$ along $y$, $A_z$ along $z$, and the straight-line distance is the square root of the sum of squared perpendicular displacements. (In 4D with a time component this needs a **minus** sign — that's the Minkowski metric of special relativity, and the basis of the spacetime distance in [[06-Learn-Math/Physics/Waves & E&M]].)

> [!question] Magnitude and signs
> True or false: keeping the magnitude $\lVert\vec A\rVert$ fixed, you may change the signs of any subset of the components without changing the magnitude.
> *(click to reveal)*
>
> **True** — squaring removes the signs. **But** those sign flips *do* change the direction: $(3,-4)$ and $(-3,4)$ are opposite vectors, and $(-3,-4)$ is a different direction from $(3,4)$ (it points into the third quadrant).

### 2.2 Position vector and displacement

- **Position vector** of a point $P$: $\vec r = x\hat\imath + y\hat\jmath + z\hat k$, measured from whichever origin you chose. It is a *bookkeeping* object; it has no physical meaning without an origin.
- **Displacement** from $P_1$ to $P_2$: $\Delta\vec r = \vec r_2 - \vec r_1$. Subtract **components**, not magnitudes.

> [!question] Why displacement is the "real" vector
> You slide your origin 3 m to the right. How do $\vec r_1$, $\vec r_2$, and $\Delta\vec r$ change?
> *(click to reveal)*
>
> **Reveal:** Both $\vec r_1$ and $\vec r_2$ shift by $-\,(3\,\text{m})\hat\imath$ — so each of them changed. But the difference is unchanged: $\Delta\vec r' = (\vec r_2 - 3\hat\imath) - (\vec r_1 - 3\hat\imath) = \Delta\vec r$. Position is frame-dependent; **displacement is invariant** under a change of origin.
>
> This "frame-dependence" distinction keeps reappearing: velocity is frame-dependent (Galilean transform $\vec v' = \vec v - \vec V_{\text{frame}}$), acceleration is **not** (for inertial frames) — which is exactly why $\vec F = m\vec a$ works in any inertial frame but $\vec p = m\vec v$ does not.

---

## 3. Vector Algebra

### 3.1 Addition and subtraction

**Component rule** (always use this):

$$\vec A \pm \vec B = (A_x \pm B_x)\,\hat\imath + (A_y \pm B_y)\,\hat\jmath + (A_z \pm B_z)\,\hat k$$

**Geometric views:**

- **Tip-to-tail** — translate $\vec B$ so its tail sits at $\vec A$'s tip; the sum runs from $\vec A$'s tail to $\vec B$'s tip.
- **Parallelogram** — put the tails together; the sum is the diagonal.
- **Triangle inequality** — $\lVert\vec A + \vec B\rVert \le \lVert\vec A\rVert + \lVert\vec B\rVert$, equality **iff** they are parallel and same-direction (Scalar multiples with $c\ge 0$).

> [!warning] Taxicab fallacy
> "The resultant is $10 + 10 = 20$ N" is **wrong** unless the two $10$ N vectors are parallel. Two perpendicular $10$ N forces give $\sqrt{100+100} = 14.1$ N. Two anti-parallel give $0$. The sum of magnitudes is always $\ge$ the magnitude of the sum, and **equality is rare**.

### 3.2 Scalar multiplication

$c\vec A = (cA_x)\hat\imath + (cA_y)\hat\jmath + (cA_z)\hat k$.

- $c > 0$: same direction, length scaled by $c$.
- $c < 0$: opposite direction (a true 180° flip).
- $c = 0$: the **zero vector** $\vec 0$ — magnitude $0$, *direction undefined*.

**Unit vector:** $\hat A = \dfrac{\vec A}{\lVert\vec A\rVert}$, so $\lVert\hat A\rVert = 1$ and $\vec A = A\,\hat A$. The unit vector is the *pure direction* of $\vec A$.

> [!example] Worked example — unit vector
> $\vec A = (3, -4, 12)$. Then $\lVert\vec A\rVert = \sqrt{9+16+144} = \sqrt{169} = 13$, and $\hat A = (3/13,\ -4/13,\ 12/13) \approx (0.231,\ -0.308,\ 0.923)$.
>
> Check: any unit vector satisfies $A_x^2+A_y^2+A_z^2 = 1$, i.e. its head lies on the unit sphere. For $\hat A$: $0.231^2 + 0.308^2 + 0.923^2 \approx 0.053 + 0.095 + 0.852 = 1.000$ ✓.

### 3.3 Properties (stated — linear algebra is the *why*)

For all vectors $\vec A,\vec B,\vec C$ and scalars $c,d$:

| Property | Statement |
|---|---|
| Closure under $+$ | $\vec A + \vec B$ is a vector |
| Commutativity | $\vec A + \vec B = \vec B + \vec A$ |
| Associativity | $(\vec A+\vec B)+\vec C = \vec A+(\vec B+\vec C)$ |
| Additive identity | $\vec A + \vec 0 = \vec A$ |
| Additive inverse | $\vec A + (-\vec A) = \vec 0$ |
| Distributivity (vector) | $c(\vec A+\vec B) = c\vec A + c\vec B$ |
| Distributivity (scalar) | $(c+d)\vec A = c\vec A + d\vec A$ |
| Associativity (scalar) | $(cd)\vec A = c(d\vec A)$ |
| Unitary scalar | $1\vec A = \vec A$ |

**Do vectors have a "division"?** Yes — a scalar division, by a nonzero *number*: dividing by $c$ means multiplying by $1/c$. Dividing a vector by a vector is **undefined** *unless* your problem allows one of the two products to be inverted (which physics problems almost never do). There is no multiplicative inverse of a vector.

> [!question] Does $\vec A = 3$ make sense?
> *(click to reveal)*
>
> **Reveal:** No. A vector is never "equal to a number." If you write $\vec A = 3$ you have likely dropped a unit vector or meant magnitude $A = 3$. A vector is an arrow, the number is either its length or its component.

### 3.4 Two different multiplications: dot and cross

Neither is ordinary multiplication: $\vec A\vec{B}$ is **not valid**. There are exactly two standard products.

|| | **Dot product** $\vec A\cdot\vec B$ | **Cross product** $\vec A\times\vec B$ |
|---|---|---|---|
| 1 | Result | **Scalar** (number) | **Vector** |
| 2 | Formula (angles) | $\lVert\vec A\rVert\lVert\vec B\rVert\cos\theta$ | $\lVert\vec A\rVert\lVert\vec B\rVert\sin\theta\,\hat n$ |
| 3 | Formula (components) | $A_xB_x+A_yB_y+A_zB_z$ | $(A_yB_z-A_zB_y)\hat\imath-(A_xB_z-A_zB_x)\hat\jmath+(A_xB_y-A_yB_x)\hat k$ |
| 4 | Geometric meaning | how much of $\vec A$ lies **along** $\vec B$ (signed), times $B$ | area of the parallelogram spanned by $\vec A,\vec B$ |
| 5 | Zero when | $\vec A\perp\vec B$ | $\vec A\parallel\vec B$ (incl. same or opposite) |
| 6 | Max when | $\vec A\parallel\vec B$ | $\vec A\perp\vec B$ |
| 7 | Angle extraction | $\cos\theta = \dfrac{\vec A\cdot\vec B}{AB}$ | $\sin\theta = \dfrac{\lVert\vec A\times\vec B\rVert}{AB}$ |
| 8 | Commutative? | yes, $\vec A\cdot\vec B=\vec B\cdot\vec A$ | **no**, $\vec A\times\vec B=-\vec B\times\vec A$ (anticommutative) |
| 9 | Distributive | yes | yes |
| 10 | Associative? | — | only for scalars: $(c\vec A)\times\vec B=c(\vec A\times\vec B)$ |
| 11 | Physical use | work, power, flux, projections, KE, closeness (cosine similarity) | torque, angular momentum, magnetic force, surface normal, area |

> [!tip] Mnemonic
> **Dot = "do it"** — how much one vector *acts along* the other; that's **work**. **Cross = "turn it"** — how much one *twists around* the other; that's **torque / rotation / deflection**.

### 3.5 Rotation transforms components, not the vector

Rotate an *orthonormal basis* by $\varphi$ about $z$; the **components of the same vector** change as (2D slice):

$$\begin{pmatrix}A_x'\\A_y'\end{pmatrix}
=\begin{pmatrix}\cos\varphi & \sin\varphi\\-\sin\varphi & \cos\varphi\end{pmatrix}
\begin{pmatrix}A_x\\A_y\end{pmatrix}
\quad\text{(components in the new, rotated basis)}$$

These are the same transformation rules you will meet again in [[Mathematics for ML]] as **change of basis**, and they explain the invariance statements you need in physics:

| Quantity | Invariant under rotation? | Comment |
|---|---|---|
| Magnitude $\lVert\vec A\rVert$ | ✓ | rotation preserves length |
| Dot product $\vec A\cdot\vec B$ | ✓ | $\cos\theta$ is geometric |
| Angle $\theta$ between vectors | ✓ | obviously |
| Cross product $\lVert\vec A\times\vec B\rVert$ | ✓ | it *is* the dot product of a pseudovector with an axial direction |
| Component $A_x$ | ✗ | frame-dependent |

**Strategic rule:** if the problem has a symmetry (a wheel, a circular orbit, a projectile with no drag), **choose the axes that kill the most terms**. Align $x$ with the motion so $a_y = 0$; that is not cheating, it's the whole point of vectors being free objects.

---

## 4. Decomposition — the skill everything depends on

Given a vector at angle $\theta$ **measured from $+x$ towards $+y$**:

$$\boxed{A_x = A\cos\theta \qquad A_y = A\sin\theta \qquad A = \sqrt{A_x^2 + A_y^2} \qquad \theta = \operatorname{atan2}(A_y,\ A_x)}$$

$\operatorname{atan2}$ (not $\arctan$) is the right inverse because it returns the correct **quadrant**. $\arctan(A_y/A_x)$ only gives an angle in $(-\pi/2, \pi/2)$ and cannot tell $(1,1)$ from $(-1,-1)$.

> [!warning] The #1 exam error: where $\theta$ is measured from
> $A_x = A\cos\theta$ holds **only** when $\theta$ is measured from the $+x$ axis. If the problem's angle is from the **vertical**, from a **slope**, or is given as an **elevation**/**depression**, the sine and cosine **swap**.
>
> **Question-free rule:** sketch the vector, sketch the two perpendicular legs, then ask *"which leg is **adjacent** to this angle?"* Adjacent → $\cos$; opposite → $\sin$. $\cos 0 = 1$ and $\sin 0 = 0$ is your sanity check: as $\theta \to 0$ the component you'd call "horizontal" should approach the full length.

### 4.1 The classic trap: gravity on an incline

A block rests on a **frictionless** incline with incline angle $\theta$ measured from the **horizontal** (this is always what "incline of angle $\theta$" means unless stated). The normal force is perpendicular to the surface; the slope direction is parallel to it.

Gravity $\vec w$ has magnitude $mg$ and points **straight down**, which is *not* along either axis of the tilted frame. Resolve it:

| Component | Magnitude | Direction |
|---|---|---|
| Along the slope | $mg\sin\theta$ | down the slope |
| Into the surface | $mg\cos\theta$ | perpendicular, *into* the incline |

This gives the famous frictionless-incline acceleration $a = g\sin\theta$ (not $g$, and not $g\cos\theta$).

> [!question] Sanity-check the incline decomposition
> Check the formula at $\theta = 0^\circ$ and at $\theta = 90^\circ$, then explain *why* each limit is right.
> *(click to reveal)*
>
> **Reveal:**
> - $\theta = 0^\circ$ (flat ground): along-slope $= mg\sin 0 = 0$ (no reason to slide sideways on a flat floor ✓); into-surface $= mg\cos 0 = mg$ (the full weight presses on the floor ✓).
> - $\theta = 90^\circ$ (vertical wall): along-slope $= mg\sin 90 = mg$ (the block falls straight down at $g$ ✓); into-surface $= mg\cos 90 = 0$ (a vertical wall carries no normal load from a block merely touching it ✓).
>
> The two limits are **swapped** relative to a naive guess, which is exactly why this decomposition is mis-remembered as $mg\cos\theta$ "down the slope". If your formula gives zero downhill pull on a *vertical* wall, it's wrong.

> [!tip] How to never mix up $\sin$ and $\cos$ on an incline
> The angle between **gravity** (vertical) and the **normal** (perpendicular to the surface) equals the incline angle $\theta$. A component *along a line* is the length times the **cosine of the angle between the vector and that line**. So gravity's component along the **normal** is $mg\cos\theta$; along the **slope** (which is $90^\circ$ away from the normal) it is $mg\sin\theta$. Derive it once; never memorise it.

---

## 5. Vectors throughout the course (a lookup table)

| Quantity | Definition | Operation | Trap |
|---|---|---|---|
| **Displacement** | $\Delta\vec r = \vec r_2-\vec r_1$ | subtract components | never subtract magnitudes |
| **Velocity** | $\vec v = d\vec r/dt$ | tangent to path | *speed* is $\lVert\vec v\rVert$; direction may change at constant speed |
| **Acceleration** | $\vec a = d\vec v/dt$ | need not be parallel to $\vec v$ | circular motion at constant speed has $a\ne 0$ |
| **Net force** | $\vec F_{\text{net}} = \sum \vec F_i$ | add components | $\lVert\sum F\rVert \ne \sum\lVert F\rVert$ |
| **Work** | $W = \int \vec F\cdot d\vec r$ | dot | $\vec F \perp \vec d$ ⇒ $W = 0$; can be negative |
| **Power** | $P = \vec F\cdot\vec v$ | dot | zero when moving perpendicular to the force |
| **Torque** | $\vec\tau = \vec r\times\vec F$ | cross | sign gives rotation sense; $\vec\tau\perp$ plane of $\vec r,\vec F$ |
| **Angular momentum** | $\vec L = \vec r\times\vec p$ | cross | pseudovector; conserved when $\vec\tau_{\text{ext}} = 0$ |
| **Magnetic force** | $\vec F = q\,\vec v\times\vec B$ | cross | zero when $\vec v \parallel \vec B$; does **no work** |
| **Flux** | $\Phi = \vec E\cdot\vec A$ | dot | $\theta$ is to the **normal**, not the surface |

> [!warning] The magnitude-arithmetic trap, stated once
> $\lVert\sum_i \vec F_i\rVert = \sum_i \lVert\vec F_i\rVert$ only in the case where every force points the same way. Two $10$ N forces: $90^\circ$ apart → $14.1$ N; $120^\circ$ apart → $10$ N; $180^\circ$ apart → $0$ N; $0^\circ$ apart → $20$ N. **Draw the diagram before you add.**

---

## 6. Worked examples (runnable Python)

> [!example] 1 — Displacement, magnitude, unit direction
> A drone moves from $(2,\,-1,\,3)$ m to $(6,\,3,\,1)$ m. Find its displacement, its magnitude, and its direction.
```python
import numpy as np

p1 = np.array([2.0, -1.0, 3.0])
p2 = np.array([6.0,  3.0, 1.0])
d  = p2 - p1

print("displacement =", d, "m")                        # [ 4.  4. -2.] m
print("magnitude    =", f"{np.linalg.norm(d):.3f} m")  # 6.000 m
print("unit vector  =", np.round(d / np.linalg.norm(d), 3))
# unit vector  = [ 0.667  0.667 -0.333]
```
> Check: $16+16+4 = 36$, $\sqrt{36}=6$ ✓. Note that summing component sizes gives $|\Delta x|+|\Delta y|+|\Delta z| = 4+4+2 = 10$ m, not $6$ m: **adding components is not the same as taking the magnitude** — that is the single most common error in vector arithmetic.

> [!example] 2 — Dot product = work done
> A force $\vec F = (3,\,4,\,-2)$ N acts while the object moves $\vec d = (2,\,-1,\,5)$ m in a straight line. Find the work.
```python
import numpy as np

F = np.array([3.0, 4.0, -2.0])
d = np.array([2.0, -1.0, 5.0])

W = F @ d
print(f"W = {W:.1f} J")   # W = -8.0 J
```
> $W = 3(2) + 4(-1) + (-2)(5) = 6 - 4 - 10 = -8$ J. **Negative** work means the force removed kinetic energy along that path — consistent with friction-like behaviour (note $\sin$, not a mistake).
>
> Angle check: $\cos\theta = W/(Fd) = -8/(\sqrt{29}\cdot\sqrt{30}) \approx -0.271$ ⇒ $\theta \approx 105.7^\circ$ — the force is partly *against* the motion.

> [!example] 3 — Cross product = torque and its direction
> A force $\vec F = (0,\,6,\,0)$ N is applied at $\vec r = (2,\,0,\,0)$ m from a pivot. Find the torque.
```python
import numpy as np

r = np.array([2.0, 0.0, 0.0])
F = np.array([0.0, 6.0, 0.0])

tau = np.cross(r, F)
print("tau =", tau, "N*m")                # [ 0.  0. 12.]
print("|tau| =", np.linalg.norm(tau))     # 12.0
```
> The object tends to rotate **counter-clockwise** when seen from $+z$ looking down: $\hat\imath\times\hat\jmath = \hat k$, so there is a right-hand-rule thumb up the $z$-axis. **Reverse** the order ($\vec F\times\vec r$) and you get $-12\hat k$ — the opposite tendency, which is the anticommutativity in action.

> [!example] 4 — Angle between two vectors
```python
import numpy as np

u = np.array([1.0, 2.0, 2.0])
v = np.array([-1.0, 0.0, 1.0])

cos_t = (u @ v) / (np.linalg.norm(u) * np.linalg.norm(v))
theta = np.degrees(np.arccos(np.clip(cos_t, -1.0, 1.0)))
print(f"theta = {theta:.1f} deg")   # theta = 76.4 deg
```
> Verify by hand: $\vec u\cdot\vec v = -1 + 0 + 2 = 1$; $\lVert u\rVert = \sqrt{9} = 3$; $\lVert v\rVert = \sqrt{2}$; $\cos\theta = 1/(3\sqrt2) \approx 0.2357$ ⇒ $\theta \approx 76.4^\circ$ ✓.
> (The `clip` guards against a floating-point value of $1.0000000002$, which would make `arccos` return `nan`.)

---

## 7. Common errors, and the fix

| Error | Why it's wrong | Fix |
|---|---|---|
| $F_{\text{net}} = \sum \lVert\vec F_i\rVert$ | Ignores relative direction | Add **components**, then take the norm |
| Adding magnitudes for displacement | Displacement isn't path length | $\Delta\vec r = \sum \Delta\vec r_i$, signed components |
| $\theta$ from horizontal ⇒ $A_y = A\cos\theta$ | Cosine goes with **adjacent** | Sketch; adjacent leg gets $\cos$ |
| Incline: "down-slope $= mg\cos\theta$" | True only if $\theta$ is from **vertical** | From horizontal: $mg\sin\theta$ down-slope. Test $\theta=90^\circ$ |
| $\vec A\times\vec B = \vec B\times\vec A$ | Anticommutative | $\vec A\times\vec B = -\,\vec B\times\vec A$ |
| "$\vec F\perp \vec d$ so something's wrong with $W=0$" | $W$ is a *scalar*; zero is a real answer | Centripetal force does zero work — that's why speed is constant |
| $\vec v\parallel\vec a$ assumed always | Only true for straight-line motion | Circular motion: $\vec a \perp \vec v$ at constant speed |
| Units of a vector equation | Vectors with different units can't be **added** | Add forces to forces, m to m — never N to m |
| Dividing a vector by a vector | Undefined | Divide by a **scalar** (magnitude or component) |

> [!question] Spot the error
> "A $30^\circ$ incline is frictionless and supports a block of $5$ kg. The normal force is $mg\cos 30^\circ = 42.5$ N and the block accelerates down the slope at $g\cos 30^\circ = 8.5$ m/s²."
> *(click to reveal)*
>
> **Reveal:** Two errors. (1) The **normal force** is fine: $n = mg\cos\theta = 5\cdot9.81\cdot0.866 \approx 42.5$ N ✓. (2) The **acceleration is wrong**: with no friction the only force along the slope is the gravity component $mg\sin\theta$, so $a = g\sin\theta = 9.81\cdot 0.5 \approx 4.9$\,m/s$^2$, not $8.5$. Note the mismatch is a sine/cosine swap, and that $g\cos\theta \approx 8.5$\,m/s$^2$ is an *acceleration* — quoting it as a force is wrong by a factor of $m$.

---

## 8. Derivations to be able to reproduce

> [!question] (a) Law of cosines from the vector difference
> Let $\theta$ be the angle between $\vec A$ and $\vec B$. Expand $\lVert\vec A - \vec B\rVert^2$.
> *(click to reveal)*
>
> **Reveal:**
> $$\lVert\vec A-\vec B\rVert^2 = (\vec A-\vec B)\cdot(\vec A-\vec B)
> = \vec A\cdot\vec A - 2\vec A\cdot\vec B + \vec B\cdot\vec B
> = A^2 + B^2 - 2AB\cos\theta .$$
> This is the law of cosines with $AB\cos\theta$ rewritten as the product of the two sides times the cosine of their included angle. It **proves** the geometric theorem from the algebraic definition of the dot product — and conversely shows the dot product definition is forced if you want perpendicular-length geometry to work.

> [!question] (b) Cross-product area
> Show $\lVert\vec A\times\vec B\rVert$ equals the area of the parallelogram with sides $\vec A$ and $\vec B$.
> *(click to reveal)*
>
> **Reveal:** Choose axes so $\vec A = A\hat\imath$ and $\vec B$ lies in the $xy$-plane at angle $\theta$, i.e. $\vec B = (B\cos\theta,\ B\sin\theta,\ 0)$. Then
> $$\vec A\times\vec B = (0,\,0,\,AB\sin\theta),\quad \lVert\vec A\times\vec B\rVert = AB\sin\theta.$$
> The parallelogram's base is $A$ and its perpendicular height is $B\sin\theta$, so its area is $AB\sin\theta$. ✓ The cross product's **direction** ($\pm\hat k$) is the normal to that plane, which is why a surface's area vector is written $\vec A = A\hat n$ with $\hat n$ from the right-hand rule.

> [!question] (c) Lagrange identity
> Prove $\lVert\vec A\times\vec B\rVert^2 = A^2B^2 - (\vec A\cdot\vec B)^2$, and explain why it makes the $\sin$/$\cos$ relation inevitable.
> *(click to reveal)*
>
> **Reveal:** Write both sides componentwise in an orthonormal basis. The left side expands to
> $$\lVert\vec A\times\vec B\rVert^2 = (A_yB_z-A_zB_y)^2+(A_zB_x-A_xB_z)^2+(A_xB_y-A_yB_x)^2,$$
> and the right side expands to
> $$A^2B^2-(\vec A\cdot\vec B)^2 = \left(A_x^2+A_y^2+A_z^2\right)\left(B_x^2+B_y^2+B_z^2\right)-(A_xB_x+A_yB_y+A_zB_z)^2.$$
> Expand both, grouping by component pairs. Each has six squared cross terms:
> $$\sum_{\text{pairs}} 2A_x^2B_y^2,\quad 2A_y^2B_x^2,\quad 2A_x^2B_z^2,\quad 2A_z^2B_x^2,\quad 2A_y^2B_z^2,\quad 2A_z^2B_y^2,$$
> and each has the same six **mixed** terms $-2A_xA_yB_xB_y,\ \dots$ The mixed terms cancel against each other in pairs (e.g. the $A_x^2B_y^2$ term plus the $A_y^2B_x^2$ term gives $(A_xB_y-A_yB_x)^2$ — a perfect square, no cross term survives). Regrouping the survivors gives
> $$\lVert\vec A\rVert^2\lVert\vec B\rVert^2-(\vec A\cdot\vec B)^2 = A^2B^2 - (AB\cos\theta)^2 = A^2B^2\sin^2\theta,$$
> which is exactly $\lVert\vec A\times\vec B\rVert^2$ using the angle formula. Equivalently, each of the three squared components on the left is $(AB\sin\theta)^2$ times a direction cosine of the normal, and the three direction cosines squared sum to 1. The identity is therefore an identity — not a coincidence — and it shows the component cross-product formula is *forced* by the area interpretation.
> $$A^2B^2(\sin^2\theta) = A^2B^2(1-\cos^2\theta).$$
> Dividing by $A^2B^2$ gives $\sin^2\theta = 1-\cos^2\theta$, the Pythagorean identity. So **the cross-product component formula is forced** by requiring the parallelogram area to be $AB\sin\theta$ — you can derive one from the other, and neither is arbitrary. It also shows why the "middle term" of the determinant needs a minus sign: without the minus the expansion would not reproduce $1-\cos^2\theta = \sin^2\theta$.

---

## 9. Spaced recall — answer from memory

> [!question] 1. Scalar vs vector, two examples each
> *(click to reveal)*
>
> **Reveal:** Scalar = magnitude only: mass, temperature. Vector = magnitude + direction: force, velocity, displacement.

> [!question] 2. Why is velocity a vector but speed a scalar?
> *(click to reveal)*
>
> **Reveal:** Velocity = rate of change of **displacement**, which is a vector. Speed = rate of change of **distance**, i.e. the magnitude $\lVert\vec v\rVert$ (and it is never negative).

> [!question] 3. When is $\vec A\cdot\vec B$ negative? zero? maximal?
> *(click to reveal)*
>
> **Reveal:** Negative when $\theta > 90^\circ$ (partly opposed). Zero when $\theta = 90^\circ$ (perpendicular). Max $AB$ when $\theta = 0$ (same direction); min $-AB$ when $\theta = 180^\circ$.

> [!question] 4. Geometric meaning of $\vec A\times\vec B$?
> *(click to reveal)*
>
> **Reveal:** A vector normal to the plane spanned by $\vec A, \vec B$, with magnitude equal to the parallelogram's area ($AB\sin\theta$), direction given by the right-hand rule ($\hat\imath \times \hat\jmath = \hat k$).

> [!question] 5. Compute $\lVert( 3,\,-4)\rVert$
> *(click to reveal)*
>
> **Reveal:** $\sqrt{9+16} = 5$.

> [!question] 6. Two forces, $3$ N and $4$ N, at $90^\circ$. Resultant magnitude and direction?
> *(click to reveal)*
>
> **Reveal:** $\sqrt{3^2+4^2} = 5$ N, at $\arctan(4/3) \approx 53.13^\circ$ from the $3$ N force toward the $4$ N force.

> [!question] 7. Work done by gravity over one full ballistic flight returning to launch height?
> *(click to reveal)*
>
> **Reveal:** Zero. $W = \vec F_g\cdot\Delta\vec r$ and $\Delta\vec r$ has zero vertical displacement over a closed trip. (The *path length* is nonzero — work is not path length. This is the point of a conservative force.)

> [!question] 8. Direction of $\vec\tau = \vec r\times\vec F$?
> *(click to reveal)*
>
> **Reveal:** Perpendicular to both $\vec r$ and $\vec F$, i.e. along the rotation axis; the right-hand rule puts the thumb along the rotation axis and the fingers curl in the direction of rotation.

> [!question] 9. If $\vec F \perp \vec d$, what is $W$?
> *(click to reveal)*
>
> **Reveal:** Zero ($\cos 90^\circ = 0$). The force is doing no work along the displacement — e.g. centripetal force, which changes direction of velocity but never its magnitude, so kinetic energy stays constant.

> [!question] 10. Why $\vec A\times\vec A = \vec 0$ and $\vec A\cdot\vec A = A^2$?
> *(click to reveal)*
>
> **Reveal:** $\theta = 0$ gives $\sin\theta = 0$ (cross) and $\cos\theta=1$ (dot). $\lVert\vec A\times\vec A\rVert = A^2\sin 0 = 0$; $\vec A\cdot\vec A = A^2\cos 0 = A^2$. The zero cross product is why you **can't solve** $\vec A\times\vec x = \vec B$ when $\vec A$ is parallel to itself; you can when $\vec A\cdot\vec B = 0$ — a cute fact worth knowing in mechanics.

---

## 10. Related notes

- [[Physics - Map of Content]] — the hub; where these operations are used.
- [[Kinematics]] — position, velocity and acceleration as vectors; projectile decomposition.
- [[Dynamics]] — forces are vectors; free-body diagrams sum them.
- [[Energy & Momentum]] — work is a **dot** product; momentum is a vector and conserves componentwise.
- [[Rotational Motion]] — torque and angular momentum are **cross** products.
- [[Waves & E&M]] — fields are vectors; $\vec F = q\vec v\times\vec B$.
- [[06-Learn-Math/Calculus]] — derivatives and integrals of vector-valued functions.
- [[Mathematics for ML]] — the $n$-dimensional continuation of these ideas (linear algebra, norms, projections).
- [[03-Resources/Knowledge Management System]] — the spaced-recall schedule that makes these stick.