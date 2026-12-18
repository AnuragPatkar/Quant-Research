# Quantitative Finance Mathematics — Calculus III, Lesson 5

**Topic:** Multiple Integrals, Change of Variables, and Jacobians  
**Priority:** CORE  
**Mode:** Full Syllabus  
**Status:** Completed  
**Prerequisites:** Single-variable integration, partial derivatives, basic matrix determinants  
**Next Milestone:** Calculus I–III Mastery Audit  
**Purpose:** Build the mathematical foundation for multidimensional probability, transformations of random variables, and numerical integration used in quantitative research.

---

## 1. Why This Lesson Matters for a Quant Researcher

Quantitative research frequently deals with more than one random variable at a time:

- Joint distributions of asset returns.
- Probability of simultaneous market events (e.g., joint crashes or tail risk).
- Portfolio outcomes involving multiple risk factors.
- Transformations such as total return ($R_A + R_B$), spread/relative return ($R_A - R_B$), and log-returns to prices ($S_T = S_0 e^X$).
- Multidimensional integration for probabilities, expectations, and option pricing.

A single integral accumulates over a one-dimensional domain (length). A double integral accumulates over a two-dimensional domain (area). A triple integral accumulates over a three-dimensional domain (volume).

The physical or financial meaning of the result depends on the integrand:

- Integrating a height function over a 2D region gives **volume**.
- Integrating a joint probability density over a region gives **probability**.

> **Hinglish Intuition:** Ek dimension mein line ke along values add karte hain. Do dimensions mein tiny area elements ($dA$) par values add karte hain. Teen dimensions mein tiny volume elements ($dV$) par values add karte hain.

---

## 2. Foundation Recap: PDF vs. CDF (Essential Before Jacobians)

Before transforming probability distributions, it is essential to distinguish between a **PDF** and a **CDF**:

1. **Probability Density Function (PDF) — $f_X(x)$:**
   - For a continuous random variable, the probability of hitting an exact single point is $0$. Instead, $f_X(x)$ measures **probability density** (concentration/height).
   - **Area = Probability:** $P(a \le X \le b) = \int_a^b f_X(x)\,dx$.
   - **Normalization:** Total area under the PDF curve must equal $1$.

2. **Cumulative Distribution Function (CDF) — $F_X(x)$:**
   - Measures the accumulated probability up to $x$:

   $$
   F_X(x) = P(X \le x) = \int_{-\infty}^x f_X(t)\,dt
   $$

3. **The Calculus Link:**
   - Differentiating the CDF gives the PDF:

   $$
   \frac{d}{dx} F_X(x) = f_X(x)
   $$

---

## 3. Double Integrals: The Core Idea

For a function of two variables, the double integral over a region $R$ is:

$$
\iint_R f(x,y)\,dA
$$

Here:

- $f(x,y)$ is the function value (height/density) at location $(x,y)$.
- $dA$ is a tiny area element.
- $R$ is the two-dimensional integration region.

For a rectangular region $a \le x \le b$ and $c \le y \le d$, the area element is $dA = dx\,dy$, and the iterated integral is written:

$$
\int_a^b \int_c^d f(x,y)\,dy\,dx
$$

The **inner integral** is evaluated first: integrate with respect to $y$ while treating $x$ as a constant, then integrate the result with respect to $x$.

### 3.1 Worked Example

Evaluate:

$$
\int_0^2 \int_0^1 (x+y)\,dy\,dx
$$

1. **Inner integral (with respect to $y$, holding $x$ constant):**

   $$
   \int_0^1 (x+y)\,dy = \left[xy + \frac{y^2}{2}\right]_0^1 = x + \frac{1}{2}
   $$

2. **Outer integral (with respect to $x$):**

   $$
   \int_0^2 \left(x + \frac{1}{2}\right)dx = \left[\frac{x^2}{2} + \frac{x}{2}\right]_0^2 = (2 + 1) - 0 = 3
   $$

**Important Distinction:** $f(x,y)$ is the function value (height), while $dx\,dy$ is the tiny area. The product $f(x,y)\,dx\,dy$ is the small contribution being accumulated.

### 3.2 Hinglish Intuition

Socho ek rectangular plot ko bahut chhote tiles mein divide kiya gaya hai. Har tile ka area $dx\,dy$ hai aur us par height $f(x,y)$ hai. Har tile ka contribution $f(x,y)\,dx\,dy$ hai. Double integral sab tiles ke contributions ko add karta hai.

---

## 4. Integration Order and Fubini's Theorem

For continuous functions over suitable regions, the order of integration can be reversed (**Fubini's Theorem**):

$$
\int_a^b \int_c^d f(x,y)\,dy\,dx = \int_c^d \int_a^b f(x,y)\,dx\,dy
$$

- **Rectangular region:** Reversing the order does not change the limits.
- **Non-rectangular region:** Reversing the order requires rewriting the limits to describe the exact same geometric region.

### Example: Triangular Region

Suppose $R = \{(x,y) : 0 \le x \le 1,\ 0 \le y \le x\}$.

- Integrating in order $dy\,dx$:

  $$
  \int_0^1 \int_0^x f(x,y)\,dy\,dx
  $$

- Describing the same triangle in order $dx\,dy$ ($0 \le y \le 1$ and $y \le x \le 1$):

  $$
  \int_0^1 \int_y^1 f(x,y)\,dx\,dy
  $$

> **Hinglish Note:** Order reverse karte waqt sirf $dx$ aur $dy$ swap nahi karne hote—region ko dobara sketch karke limits rewrite karni padti hain. Galat limits ka matlab galat area integrate karna.

---

## 5. Double Integrals in Probability

If $X$ and $Y$ have a joint probability density function $f_{X,Y}(x,y)$, then:

$$
P((X,Y) \in R) = \iint_R f_{X,Y}(x,y)\,dA
$$

A valid joint density must satisfy two axioms:

1. **Non-negativity:** $f_{X,Y}(x,y) \ge 0$ on its support.
2. **Normalization (Total probability = 1):**

   $$
   \iint_{\text{support}} f_{X,Y}(x,y)\,dA = 1
   $$

### Worked Example: Uniform Joint Density

Suppose the joint density is constant ($c$) on the square $0 \le x \le 2,\ 0 \le y \le 2$ (area $= 4$).

1. **Find $c$ using normalization:**

   $$
   \int_0^2 \int_0^2 c\,dy\,dx = 4c = 1 \implies c = \frac{1}{4}
   $$

2. **Find $P(0 \le X \le 1,\ 0 \le Y \le 1)$:**

   $$
   P(0 \le X \le 1,\ 0 \le Y \le 1) = \int_0^1 \int_0^1 \frac{1}{4}\,dy\,dx = \frac{1}{4}
   $$

*Key Rule: The density value $f_{X,Y}(x,y)$ is not itself a probability; probability is density integrated over a region.*

---

## 6. Non-Rectangular Regions

A non-rectangular region requires variable integration limits. For the triangular region $0 \le x \le 1,\ 0 \le y \le x$ with $f(x,y) = 2x$:

$$
\int_0^1 \int_0^x 2x\,dy\,dx = \int_0^1 \Big[2xy\Big]_{y=0}^{y=x}\,dx = \int_0^1 2x^2\,dx = \left[\frac{2x^3}{3}\right]_0^1 = \frac{2}{3}
$$

Always sketch or reason through the boundary inequalities before setting limits.

---

## 7. Triple Integrals

A triple integral accumulates a function over a three-dimensional region $V$:

$$
\iiint_V f(x,y,z)\,dV
$$

In Cartesian coordinates, $dV = dx\,dy\,dz$. When $f(x,y,z) = 1$, the triple integral gives the volume of $V$.

### Worked Example: Rectangular Box

For a box with dimensions $2 \times 3 \times 4$:

$$
\int_0^2 \int_0^3 \int_0^4 1\,dz\,dy\,dx = \int_0^2 \int_0^3 4\,dy\,dx = \int_0^2 12\,dx = 24
$$

For a three-dimensional joint density $f_{X,Y,Z}(x,y,z)$:

$$
P((X,Y,Z) \in A) = \iiint_A f_{X,Y,Z}(x,y,z)\,dV
$$

---

## 8. Change of Variables: Why We Need It

Sometimes a region or joint distribution is awkward in Cartesian coordinates $(x,y)$ but simple in another coordinate system $(u,v)$:

- Circular regions simplify in polar coordinates.
- Correlated asset returns simplify under sum-and-difference transformations.
- Generating Normal random variables from Uniform random variables requires a 2D coordinate transformation (Box-Muller).

When coordinates change, the area element $dA$ must also change because the transformation can stretch, shrink, or rotate local space.

> **Hinglish Analogy:** Map par ek chhota square lo. Agar coordinate transformation us square ko stretch karke bada rectangle bana de, toh area bhi badhega. **Jacobian** batata hai ki local area kitne factor se multiply hua.

---

## 9. The Jacobian Determinant in Two Dimensions

Suppose $x = x(u,v)$ and $y = y(u,v)$. The **Jacobian matrix** is:

$$
\frac{\partial(x,y)}{\partial(u,v)} = \begin{bmatrix} \frac{\partial x}{\partial u} & \frac{\partial x}{\partial v} \\ \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v} \end{bmatrix}
$$

The **Jacobian determinant** is:

$$
J = \det\left(\frac{\partial(x,y)}{\partial(u,v)}\right) = \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u}
$$

For a locally invertible transformation, the absolute determinant gives the local area-scaling factor:

$$
dA_{xy} = \vert J \vert\,du\,dv
$$

The absolute value $\vert J \vert$ is mandatory because area (and probability density) cannot be negative, even if the transformation flips orientation (yielding a negative determinant).

### 9.1 Worked Example: Simple Scaling

Let $x = 2u$ and $y = 3v$:

$$
J = \begin{vmatrix} 2 & 0 \\ 0 & 3 \end{vmatrix} = 6
$$

A small area in $(u,v)$ coordinates becomes $6$ times larger in $(x,y)$ coordinates.

---

## 10. Polar Coordinates and the Polar Jacobian

For circular regions, we substitute:

$$
x = r\cos\theta, \qquad y = r\sin\theta
$$

The Jacobian matrix and determinant are:

$$
J = \begin{vmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{vmatrix} = r\cos^2\theta + r\sin^2\theta = r(\cos^2\theta + \sin^2\theta) = r
$$

Therefore:

$$
dA = r\,dr\,d\theta
$$

The factor $r$ accounts for the fact that a polar patch has radial thickness $dr$ and arc length $r\,d\theta$.

### 10.1 Unit-Circle Area

For a unit circle ($0 \le r \le 1$, $0 \le \theta \le 2\pi$):

$$
A = \int_0^{2\pi} \int_0^1 r\,dr\,d\theta = \int_0^{2\pi} \left[\frac{r^2}{2}\right]_0^1 d\theta = \int_0^{2\pi} \frac{1}{2}\,d\theta = \pi
$$

---

## 11. Transforming Probability Densities

### 11.1 One-Dimensional Transformation & Derivation

Suppose $Y = g(X)$ is differentiable and strictly monotonic (one-to-one) with inverse $X = x(Y) = g^{-1}(Y)$.

**Derivation via CDF and Chain Rule:**

1. Start with the CDF of $Y$ (assuming $g$ is increasing):

   $$
   F_Y(y) = P(Y \le y) = P(g(X) \le y) = P(X \le x(y)) = F_X(x(y))
   $$

2. Differentiate both sides with respect to $y$ using the Chain Rule:

   $$
   f_Y(y) = \frac{d}{dy} F_Y(y) = \frac{d}{dy}\big[F_X(x(y))\big] = f_X(x(y)) \cdot \frac{dx}{dy}
   $$

3. Including decreasing functions (which introduce a minus sign when reversing the inequality) gives the general 1D transformation formula:

   $$
   f_Y(y) = f_X(x(y))\left\vert\frac{dx}{dy}\right\vert
   $$

> **Hinglish Intuition:** Agar same probability mass double width mein spread hota hai, toh density half ho jayegi taaki total probability $1$ conserve rahe.

#### Example 1: $X \sim \operatorname{Uniform}(0,1)$, $Y = 2X$

- Original density: $f_X(x) = 1$ for $0 \le x \le 1$.
- Inverse & derivative: $x = \frac{y}{2} \implies \frac{dx}{dy} = \frac{1}{2}$.
- New support: $0 \le y \le 2$.
- Transformed density:

  $$
  f_Y(y) = 1 \cdot \left\vert\frac{1}{2}\right\vert = \frac{1}{2}, \qquad 0 \le y \le 2
  $$

- Normalization check: $\int_0^2 \frac{1}{2}\,dy = 1$.

#### Example 2: $X \sim \operatorname{Uniform}(2,6)$, $Y = 2X$

- Original density: $f_X(x) = \frac{1}{6-2} = \frac{1}{4}$ for $2 \le x \le 6$.
- Inverse & derivative: $x = \frac{y}{2} \implies \left\vert\frac{dx}{dy}\right\vert = \frac{1}{2}$.
- New support: $4 \le y \le 12$.
- Transformed density: $f_Y(y) = \frac{1}{4} \times \frac{1}{2} = \frac{1}{8}$ on $(4,12)$.

### 11.2 Two-Dimensional Transformation

If $(U,V)$ is a one-to-one differentiable transformation of $(X,Y)$ with inverse map $x = x(u,v)$ and $y = y(u,v)$:

$$
f_{U,V}(u,v) = f_{X,Y}(x(u,v), y(u,v)) \left\vert\frac{\partial(x,y)}{\partial(u,v)}\right\vert
$$

*Note: Always use the Jacobian of the **inverse** transformation $(x,y) \mapsto (u,v)$.*

### 11.3 Worked Example: $U = X/2,\ V = Y/3$

Suppose $f_{X,Y}(x,y) = \frac{1}{6}$ on $0 \le x \le 2,\ 0 \le y \le 3$.

- Inverse: $x = 2u,\ y = 3v$.
- Inverse Jacobian:

  $$
  J = \begin{vmatrix} 2 & 0 \\ 0 & 3 \end{vmatrix} = 6
  $$

- New support: $0 \le u \le 1,\ 0 \le v \le 1$.
- New density: $f_{U,V}(u,v) = \frac{1}{6} \times 6 = 1$.
- Normalization:

  $$
  \int_0^1 \int_0^1 1\,dv\,du = \int_0^1 \Big[v\Big]_0^1 du = \int_0^1 1\,du = 1
  $$

### 11.4 Worked Example: $U = X+Y,\ V = X-Y$

- Solve for $x$ and $y$:

  $$
  x = \frac{u+v}{2}, \qquad y = \frac{u-v}{2}
  $$

- Inverse Jacobian:

  $$
  J = \begin{vmatrix} \frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & -\frac{1}{2} \end{vmatrix} = -\frac{1}{4} - \frac{1}{4} = -\frac{1}{2} \implies \vert J \vert = \frac{1}{2}
  $$

- New density: $f_{U,V}(u,v) = \frac{1}{2} f_{X,Y}\left(\frac{u+v}{2}, \frac{u-v}{2}\right)$ over the transformed support (note: a square in $(x,y)$ rotates into a diamond in $(u,v)$, so limits are no longer independent constants).

---

## 12. Lesson Exercise: $U = 2X,\ V = 4Y$

Given $f_{X,Y}(x,y) = 1$ on the unit square $0 \le x,y \le 1$:

- **Inverse:** $x = \frac{u}{2},\ y = \frac{v}{4}$.
- **Inverse Jacobian:**

  $$
  J = \begin{vmatrix} \frac{1}{2} & 0 \\ 0 & \frac{1}{4} \end{vmatrix} = \frac{1}{8}
  $$

- **New support:** $0 \le u \le 2,\ 0 \le v \le 4$.
- **New density:** $f_{U,V}(u,v) = 1 \cdot \frac{1}{8} = \frac{1}{8}$.
- **Normalization:**

  $$
  \int_0^2 \int_0^4 \frac{1}{8}\,dv\,du = \frac{1}{8}(4)(2) = 1
  $$

**Geometric Interpretation:** The unit square (area $1$) stretches into a rectangle of area $8$. To conserve total probability, the constant density drops from $1$ to $\frac{1}{8}$.

---

## 13. Quant Finance Applications (Core Industry Use Cases)

### 13.1 Combined and Relative Returns (Pairs & Factor Research)

For two asset returns $R_A$ and $R_B$, define:

$$
U = R_A + R_B \quad (\text{market/combined movement}), \qquad V = R_A - R_B \quad (\text{spread/relative movement})
$$

- Inverse: $R_A = \frac{U+V}{2},\ R_B = \frac{U-V}{2}$, with $\vert J \vert = \frac{1}{2}$.
- **Research uses:** Joint tail-event analysis, pairs trading spread modeling, and decomposing market vs. idiosyncratic factors.
- **Crucial Caveat:** Rotating coordinates does not automatically make $U$ and $V$ independent (unless $(R_A, R_B)$ are i.i.d. Normal), nor does a coordinate change create alpha on its own.

### 13.2 Normal Log-Returns to Lognormal Stock Prices (Black-Scholes)

In quantitative finance, log-returns $X = \ln(S_T / S_0)$ are modeled as Normal: $X \sim \mathcal{N}(\mu, \sigma^2)$. To find the PDF of the future stock price $S = S_0 e^X$:

- **Inverse:** $x(s) = \ln(s / S_0)$.
- **Inverse derivative (1D Jacobian):** $\left\vert\frac{dx}{ds}\right\vert = \frac{1}{s}$ (for $s > 0$).
- **Transformed PDF (Lognormal Distribution):**

  $$
  f_S(s) = f_X\left(\ln\frac{s}{S_0}\right) \cdot \frac{1}{s} = \frac{1}{s\sigma\sqrt{2\pi}} \exp\left(-\frac{(\ln(s/S_0) - \mu)^2}{2\sigma^2}\right), \qquad s > 0
  $$

### 13.3 The Box-Muller Transform (Monte Carlo Simulation)

Monte Carlo engines generate uniform random numbers $U_1, U_2 \sim \operatorname{Uniform}(0,1)$ and transform them into two independent Standard Normal variables $Z_1, Z_2 \sim \mathcal{N}(0,1)$ via:

$$
Z_1 = \sqrt{-2\ln U_1}\cos(2\pi U_2), \qquad Z_2 = \sqrt{-2\ln U_1}\sin(2\pi U_2)
$$

Using a 2D Jacobian transformation (polar to Cartesian), one proves that $f_{Z_1, Z_2}(z_1, z_2) = \frac{1}{2\pi} e^{-(z_1^2 + z_2^2)/2}$, confirming independence and normality.

### 13.4 Non-One-to-One Transformations (e.g., $Y = X^2$ for Volatility/Chi-Square)

When a transformation is not one-to-one (for example, squaring a standard normal return $Y = Z^2$, where both $z = +\sqrt{y}$ and $z = -\sqrt{y}$ map to the same $y > 0$), you must **sum over all inverse branches**:

$$
f_Y(y) = \sum_{i} f_X(x_i(y)) \left\vert\frac{dx_i}{dy}\right\vert
$$

For $Y = Z^2$:

$$
f_Y(y) = f_Z(\sqrt{y})\left\vert\frac{1}{2\sqrt{y}}\right\vert + f_Z(-\sqrt{y})\left\vert-\frac{1}{2\sqrt{y}}\right\vert = \frac{1}{\sqrt{y}} f_Z(\sqrt{y}) = \frac{1}{\sqrt{2\pi y}} e^{-y/2}, \quad y > 0
$$

This derives the **Chi-Square distribution ($\chi^2_1$)**, fundamental to variance and volatility modeling.

---

## 14. Python Implementation

### 14.1 Double Integration from Scratch: Midpoint Riemann Sum

```python
def double_integration_midpoint(f, a, b, c, d, nx, ny):
    dx = (b - a) / nx
    dy = (d - c) / ny
    total = 0.0

    for i in range(nx):
        x = a + (i + 0.5) * dx
        for j in range(ny):
            y = c + (j + 0.5) * dy
            total += f(x, y) * dx * dy

    return total

def f(x, y):
    return x + y

result = double_integration_midpoint(f, 0, 1, 0, 1, 100, 100)
print("Midpoint Double Integral:", result)  # Output: 1.0
```

- **Complexity:** $O(n_x n_y)$ function evaluations and $O(1)$ memory. Note that grid-based integration suffers from the **Curse of Dimensionality** in high dimensions ($O(N^d)$), which is why quants switch to Monte Carlo integration for $d > 3$.

### 14.2 Library Version Using SciPy (`dblquad`)

```python
from scipy.integrate import dblquad

# Note: SciPy's dblquad expects arguments in the order f(y, x)
def f(y, x):
    return x + y

result, estimated_error = dblquad(
    f,
    0,
    1,  # outer x limits
    lambda x: 0,  # lower y limit
    lambda x: 1,  # upper y limit
)

print("Integral:", result)
print("Estimated error:", estimated_error)
```

### 14.3 Jacobian Determinant Using NumPy

```python
import numpy as np

inverse_jacobian = np.array([[1 / 2, 0], [0, 1 / 4]])

J = np.linalg.det(inverse_jacobian)

print("Jacobian:", J)  # Output: 0.125
print("Absolute Jacobian:", abs(J))  # Output: 0.125
```

---

## 15. Numerical and Research Pitfalls

1. **Wrong Region:** Incorrect integration limits integrate over a completely different event space.
2. **Wrong Order Reversal:** For non-rectangular regions, always redraw the region before swapping $dx$ and $dy$.
3. **Density vs. Probability:** A PDF value can exceed $1$ (e.g., $\operatorname{Uniform}(0, 0.5)$ has density $2$); only the integral over a region is bounded between $0$ and $1$.
4. **Missing Jacobian:** Changing variables without multiplying by $\vert J \vert$ violates probability conservation.
5. **Missing Absolute Value:** Always use $\vert J \vert$, never raw $J$, when scaling densities or areas.
6. **Forward vs. Inverse Direction:** When expressing $f_{U,V}(u,v)$ in terms of $f_{X,Y}$, you must use the Jacobian of the **inverse** map $\frac{\partial(x,y)}{\partial(u,v)}$.
7. **Untransformed Support:** Transforming the formula without updating the domain boundaries leads to incorrect normalization.
8. **Non-One-to-One Maps:** Failing to sum across all inverse branches (e.g., $\pm\sqrt{y}$ in $Y=X^2$) loses half the probability mass.
9. **Singular Jacobian ($J = 0$):** Indicates dimensional collapse (e.g., mapping 2D onto a 1D line), where a standard 2D joint PDF does not exist.
10. **Curse of Dimensionality:** Grid quadrature fails in high-dimensional portfolios; use Quasi-Monte Carlo or Monte Carlo methods instead.

---

## 16. Practice Questions & Solutions

### Conceptual

1. **Why does a double integral accumulate over area rather than length?**  
   *Answer:* Because the domain is two-dimensional; each infinitesimal patch has width $dx$ and height $dy$, so its size is the area $dA = dx\,dy$.

2. **When reversing integration order over a triangle, why do the limits change?**  
   *Answer:* Because the upper or lower boundary of one variable depends on the value of the other variable; swapping the order changes which variable is integrated first along the slanted boundary.

3. **Why must a valid joint density integrate to one over its complete support?**  
   *Answer:* Because the total probability of all possible outcomes in the sample space must equal $100\%$ ($1$).

4. **What does the absolute Jacobian determinant represent geometrically?**  
   *Answer:* The local area (or volume) scaling factor by which an infinitesimal patch stretches or shrinks under a coordinate transformation.

5. **Why does a transformation not automatically make two dependent random variables independent?**  
   *Answer:* Independence requires the joint PDF to factorize into the product of marginal PDFs ($f_{U,V}(u,v) = f_U(u)f_V(v)$). A linear or non-linear coordinate rotation can still leave cross-terms in the joint density.

### Numerical

1. **Evaluate $\int_0^1 \int_0^2 (2x+y)\,dy\,dx$:**  
   - Inner: $\int_0^2 (2x+y)\,dy = \left[2xy + \frac{y^2}{2}\right]_0^2 = 4x + 2$.  
   - Outer: $\int_0^1 (4x + 2)\,dx = \left[2x^2 + 2x\right]_0^1 = 4$.

2. **Constant joint density over $0 \le x \le 2,\ 0 \le y \le 3$; find $c$ and $P(0 \le X \le 1,\ 0 \le Y \le 1)$:**  
   - Area $= 2 \times 3 = 6 \implies c = \frac{1}{6}$.  
   - $P(0 \le X \le 1,\ 0 \le Y \le 1) = \int_0^1 \int_0^1 \frac{1}{6}\,dy\,dx = \frac{1}{6}$.

3. **Given $f_{X,Y}(x,y)=1$ on $[0,1]^2$ and $U=3X,\ V=2Y$:**  
   - Inverse: $x = u/3,\ y = v/2$.  
   - Absolute inverse Jacobian: $\vert J \vert = \left\vert\frac{1}{3} \cdot \frac{1}{2}\right\vert = \frac{1}{6}$.  
   - Support: $0 \le u \le 3,\ 0 \le v \le 2$.  
   - Density: $f_{U,V}(u,v) = \frac{1}{6}$.  
   - Check: $\int_0^3 \int_0^2 \frac{1}{6}\,dv\,du = \frac{1}{6}(2)(3) = 1$.

---

## 17. Cheat Sheet

| Topic | Formula / Key Idea |
| :--- | :--- |
| **Double Integral** | $\iint_R f(x,y)\,dA$ |
| **Rectangular Area Element** | $dA = dx\,dy$ |
| **Triple Integral** | $\iiint_V f(x,y,z)\,dV$ |
| **Joint Probability** | $P((X,Y) \in R) = \iint_R f_{X,Y}(x,y)\,dA$ |
| **Density Normalization** | $\iint_{\text{support}} f_{X,Y}(x,y)\,dA = 1$ |
| **2D Inverse Jacobian** | $J = \det\left(\frac{\partial(x,y)}{\partial(u,v)}\right) = \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u}$ |
| **Area Scaling** | $dA_{xy} = \vert J \vert\,du\,dv$ |
| **Polar Coordinates** | $x = r\cos\theta,\ y = r\sin\theta \implies dA = r\,dr\,d\theta$ |
| **1D Density Transform** | $f_Y(y) = f_X(x(y))\left\vert\frac{dx}{dy}\right\vert$ |
| **2D Density Transform** | $f_{U,V}(u,v) = f_{X,Y}(x(u,v), y(u,v))\left\vert\frac{\partial(x,y)}{\partial(u,v)}\right\vert$ |

### Three-Line Hinglish Revision

- Double integral mein function value ko tiny area ($dx\,dy$) se multiply karke poore region par add karte hain; triple integral mein tiny volume ($dx\,dy\,dz$) use hota hai.
- Change of variables mein Jacobian local area scaling batata hai. Probability density nikalne ke liye **inverse transformation** ka **absolute Jacobian** $\vert J \vert$ lagta hai.
- Limits/support transform karna kabhi mat bhoolna, aur non-one-to-one maps (jaise $Y=X^2$) mein saari inverse branches ko add karna hota hai taaki total probability $1$ rahe.

---

## 18. Lesson Completion Record

- **Status:** Completed
- **Final Checkpoint Score:** 3/3
- **Jacobian Exercise Score:** 5/5
- **Key Demonstrated Strengths:** Inverse transformations, Jacobian determinant calculation, transformed support derivation, density normalization, and interpretation of combined vs. relative asset returns.
- **Next Milestone:** Calculus I–III Mastery Audit before starting Linear Algebra.
Calculus_III_Lesson_5_GitHub_Fixed.md
Displaying Calculus_III_Lesson_5_GitHub_Fixed.md.