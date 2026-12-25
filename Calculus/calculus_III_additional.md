# Quant Finance — Additional Mathematics & Optimization Notes

**Course:** Quant Finance Full Syllabus  
**Module:** Calculus Bridge and Portfolio Optimization  
**Level:** Quant Researcher — Foundation to Interview Level  
**Language:** English + Roman Hinglish  
**Topics:** Directional Derivatives, Lagrange Multipliers, Markowitz GMVP, KKT Conditions

---

# Contents

1. Directional Derivatives
2. Gradients and Portfolio Sensitivity
3. Lagrange Multipliers — Equality Constraints
4. Markowitz Global Minimum Variance Portfolio (GMVP)
5. Portfolio Variance and Covariance
6. No-Short-Selling Optimization
7. KKT Conditions — Complete Theory
8. Numerical GMVP Example Using KKT
9. Convexity and Global Optimality
10. Python Implementations
11. Quant Research Applications
12. Assumptions and Limitations
13. Common Mistakes and Interview Notes
14. Formula Cheat Sheet

---

# 1. Directional Derivatives

## 1.1 Intuition

A partial derivative tells us how a function changes when one variable changes while the other variables remain fixed.

A directional derivative tells us how a function changes when we move in a particular direction.

**Hinglish analogy:**

Imagine you're standing on a hill.

- Gradient tells you the steepest uphill direction.
- Directional derivative tells you how steep the hill is in the direction you choose.
- If you walk uphill, the function increases.
- If you walk downhill, the function decreases.

In quantitative finance, this helps us understand how portfolio risk changes when portfolio weights are adjusted.

## 1.2 Definition

For a differentiable function:

$$
f(x_1, x_2, \ldots, x_n)
$$

Its gradient is:

$$
\nabla f =
\begin{bmatrix}
\frac{\partial f}{\partial x_1} \\
\frac{\partial f}{\partial x_2} \\
\vdots \\
\frac{\partial f}{\partial x_n}
\end{bmatrix}
$$

Suppose we want to move in direction $v$.

First normalize the direction:

$$
u = \frac{v}{\|v\|}
$$

where:

$$
\|v\| = \sqrt{v_1^2 + v_2^2 + \cdots + v_n^2}
$$

The directional derivative is:

$$
\boxed{D_u f = \nabla f \cdot u}
$$

This measures the instantaneous rate of change per unit distance in direction $u$.

## 1.3 Derivation using the Chain Rule

Define a path:

$$
r(t) = x + tu
$$

Here:

- $x$ is the starting point.
- $u$ is the unit direction.
- $t$ is the distance parameter.

Now define:

$$
g(t) = f(x + tu)
$$

Using the chain rule:

$$
g'(t) =
\frac{\partial f}{\partial x_1}\frac{dx_1}{dt}
+ \cdots +
\frac{\partial f}{\partial x_n}\frac{dx_n}{dt}
$$

Since:

$$
\frac{dx_i}{dt} = u_i
$$

At $t = 0$:

$$
D_u f =
\sum_{i=1}^{n} \frac{\partial f}{\partial x_i} u_i
$$

Therefore:

$$
\boxed{D_u f = \nabla f \cdot u}
$$

## 1.4 Worked Example

Consider:

$$
f(x, y) = x^2 + 4y^2
$$

Find the directional derivative at:

$$
(x, y) = (1, 2)
$$

in the direction:

$$
v = (3, 4)
$$

**Step 1: Calculate gradient**

$$
\nabla f =
\begin{bmatrix}
2x \\
8y
\end{bmatrix}
$$

At $(1, 2)$:

$$
\nabla f = (2, 16)
$$

**Step 2: Normalize direction**

$$
\|v\| = \sqrt{3^2 + 4^2} = 5
$$

$$
u = \left(\frac{3}{5}, \frac{4}{5}\right)
$$

**Step 3: Calculate directional derivative**

$$
D_u f = (2, 16) \cdot \left(\frac{3}{5}, \frac{4}{5}\right)
$$

$$
= \frac{6}{5} + \frac{64}{5}
$$

$$
\boxed{D_u f = 14}
$$

Interpretation: At the specified point, moving in the specified direction increases the function at an instantaneous rate of $14$ units per unit distance.

## 1.5 Maximum and Minimum Directional Derivatives

By the Cauchy–Schwarz inequality:

$$
\nabla f \cdot u \leq \|\nabla f\| \|u\|
$$

Since $\|u\| = 1$:

$$
D_u f \leq \|\nabla f\|
$$

The maximum occurs when:

$$
u = \frac{\nabla f}{\|\nabla f\|}
$$

Thus:

$$
\boxed{D_{\max} = \|\nabla f\|}
$$

The minimum occurs in the opposite direction:

$$
\boxed{D_{\min} = -\|\nabla f\|}
$$

Important distinction:

- Gradient direction = maximum increase.
- Negative gradient direction = maximum decrease.
- Gradient magnitude = maximum rate of increase.

If the gradient is zero, all first-order directional derivatives are zero.

## 1.6 Python Implementation

```python
import numpy as np

def f_gradient(x, y):
    return np.array([2*x, 8*y])

# Point
point = np.array([1, 2])

# Chosen direction
v = np.array([3, 4])

# Unit direction
u = v / np.linalg.norm(v)

# Gradient at the point
gradient = f_gradient(*point)

# Directional derivative
directional_derivative = np.dot(gradient, u)

print("Gradient:", gradient)
print("Unit direction:", u)
print("Directional derivative:", directional_derivative)
```

Expected output:

```text
Gradient: [ 2 16]
Unit direction: [0.6 0.8]
Directional derivative: 14.0
```

## 1.7 Quant Finance Application

Suppose portfolio variance is:

$$
f(w) = w^T \Sigma w
$$

The gradient is:

$$
\boxed{\nabla f(w) = 2\Sigma w}
$$

For a small portfolio change $\Delta w$:

$$
\Delta f \approx \nabla f(w)^T \Delta w
$$

This is a first-order approximation.

If the directional derivative is negative, the proposed small weight change locally reduces portfolio variance.

**Research caution:** A local decrease does not automatically mean the new portfolio is globally optimal or economically preferable.

## 1.8 Pitfalls

1. Do not forget to normalize the direction vector.
2. Do not confuse the chosen direction with the gradient.
3. The gradient is evaluated at a specific point.
4. A directional derivative is a local approximation.
5. A large step can make the first-order approximation inaccurate.

---

# 2. Gradients and Portfolio Sensitivity

## 2.1 Portfolio Variance

For $n$ assets:

$$
\boxed{\sigma_p^2 = w^T \Sigma w}
$$

where:

- $w$ = portfolio weight vector.
- $\Sigma$ = covariance matrix.
- $\sigma_p^2$ = portfolio variance.

The gradient is:

$$
\boxed{\nabla_w \sigma_p^2 = 2\Sigma w}
$$

This follows from differentiating a quadratic form, assuming $\Sigma$ is symmetric.

The Hessian is:

$$
\boxed{H = 2\Sigma}
$$

The Hessian measures the curvature of portfolio variance with respect to weights.

## 2.2 Why the Hessian Matters

If:

$$
\Sigma \succ 0
$$

then:

$$
H = 2\Sigma \succ 0
$$

The variance objective is strictly convex.

If:

$$
\Sigma \succeq 0
$$

then the objective is convex, but not necessarily strictly convex.

This distinction becomes important when proving the global optimality and uniqueness of a portfolio.

## 2.3 Python

```python
import numpy as np

Sigma = np.array([
    [0.09, 0.02],
    [0.02, 0.04]
])

w = np.array([0.4, 0.6])

variance = w @ Sigma @ w
gradient = 2 * Sigma @ w
hessian = 2 * Sigma

print("Variance:", variance)
print("Gradient:", gradient)
print("Hessian:\n", hessian)
```

Expected variance:

$$
\boxed{0.0384}
$$

Volatility:

$$
\sqrt{0.0384} \approx 19.60\%
$$

---

# 3. Lagrange Multipliers — Equality Constraints

## 3.1 Intuition

Ordinary optimization asks:

Find the minimum or maximum of a function.

Constrained optimization asks:

Find the minimum or maximum while following a restriction.

Example:

Minimize:

$$
f(x, y) = x^2 + y^2
$$

subject to:

$$
x + y = 10
$$

We cannot choose any arbitrary point. We must remain on the line $x + y = 10$.

**Hinglish:**

Maan lo tumhare paas ₹10 lakh ka budget hai. Do assets mein allocation karna hai. Total investment ₹10 lakh hi rehna chahiye. Ye budget restriction equality constraint hai.

## 3.2 General Problem

Minimize:

$$
f(x, y)
$$

subject to:

$$
g(x, y) = 0
$$

Construct the Lagrangian:

$$
\boxed{L(x, y, \lambda) = f(x, y) - \lambda g(x, y)}
$$

Here:

- $f$ = objective.
- $g = 0$ = equality constraint.
- $\lambda$ = Lagrange multiplier.

## 3.3 First-Order Conditions

At a regular constrained optimum:

$$
\frac{\partial L}{\partial x} = 0
$$

$$
\frac{\partial L}{\partial y} = 0
$$

$$
\frac{\partial L}{\partial \lambda} = 0
$$

The last condition restores the original constraint.

Geometrically:

$$
\nabla f = \lambda \nabla g
$$

The objective gradient and constraint gradient are parallel at a regular constrained optimum.

## 3.4 Complete Worked Example

Minimize:

$$
f(x, y) = x^2 + y^2
$$

subject to:

$$
x + y = 10
$$

**Step 1: Write Lagrangian**

$$
L = x^2 + y^2 - \lambda(x + y - 10)
$$

**Step 2: Partial derivatives**

$$
\frac{\partial L}{\partial x} = 2x - \lambda = 0
$$

$$
\frac{\partial L}{\partial y} = 2y - \lambda = 0
$$

$$
\frac{\partial L}{\partial \lambda} = -(x + y - 10) = 0
$$

**Step 3: Solve**

From the first two equations:

$$
2x = \lambda, \quad 2y = \lambda
$$

Therefore:

$$
x = y
$$

Using the constraint:

$$
x + y = 10
$$

$$
2x = 10
$$

$$
\boxed{x = 5, \quad y = 5}
$$

**Step 4: Objective value**

$$
f(5, 5) = 25 + 25
$$

$$
\boxed{f_{\min} = 50}
$$

**Step 5: Multiplier**

$$
\lambda = 2x = 10
$$

Thus:

$$
\boxed{\lambda = 10}
$$

## 3.5 Interpretation of Lambda

The multiplier often measures the marginal value of relaxing the constraint, with the exact sign depending on how the constraint and Lagrangian are written.

For a value function:

$$
V(b) = \min_{x, y} f(x, y)
$$

subject to:

$$
x + y = b
$$

Under suitable regularity conditions and our Lagrangian sign convention:

$$
\frac{dV}{db} = \lambda
$$

Here, relaxing the total requirement from $10$ to $11$ increases the minimum objective from $50$ to $60$, so the marginal change is $10$.

## 3.6 Python

```python
import sympy as sp

x, y, lam = sp.symbols("x y lam")

L = x**2 + y**2 - lam*(x + y - 10)

eq1 = sp.diff(L, x)
eq2 = sp.diff(L, y)
eq3 = sp.diff(L, lam)

solution = sp.solve(
    [eq1, eq2, eq3],
    [x, y, lam]
)

print(solution)
```

Expected result:

```text
{x: 5, y: 5, lam: 10}
```

## 3.7 Assumptions and Limitations

- The solution should satisfy the equality constraint.
- Constraint gradients should satisfy an appropriate regularity condition.
- First-order conditions identify stationary constrained candidates.
- Second-order or convexity arguments are needed to classify the solution.
- Multiple local optima can exist in non-convex problems.

---

# 4. Markowitz Global Minimum Variance Portfolio (GMVP)

## 4.1 Intuition

Harry Markowitz's portfolio framework studies how assets can be combined to control portfolio risk.

The GMVP asks:

**What portfolio weights minimize portfolio variance while the weights sum to one?**

It does not require a target return.

**Hinglish:**

Maan lo tumhare paas multiple stocks hain. Har stock ka apna risk aur doosre stocks ke saath covariance hai. GMVP unka aisa combination dhoondhta hai jiska total portfolio variance minimum ho, while total investment remains 100%.

## 4.2 Mathematical Formulation

Minimize:

$$
\boxed{\min_w w^T \Sigma w}
$$

subject to:

$$
\boxed{\mathbf{1}^T w = 1}
$$

Where:

$$
w =
\begin{bmatrix}
w_1 \\ w_2 \\ \vdots \\ w_n
\end{bmatrix}
$$

and:

$$
\mathbf{1} =
\begin{bmatrix}
1 \\ 1 \\ \vdots \\ 1
\end{bmatrix}
$$

The covariance matrix is:

$$
\Sigma =
\begin{bmatrix}
\sigma_1^2 & \sigma_{12} & \cdots \\
\sigma_{21} & \sigma_2^2 & \cdots \\
\vdots & \vdots & \ddots
\end{bmatrix}
$$

## 4.3 Derivation of the Closed-Form GMVP

**Step 1: Lagrangian**

$$
L(w, \lambda) = w^T \Sigma w - \lambda(\mathbf{1}^T w - 1)
$$

**Step 2: Differentiate with respect to weights**

Since $\Sigma$ is symmetric:

$$
\nabla_w (w^T \Sigma w) = 2\Sigma w
$$

Therefore:

$$
2\Sigma w - \lambda \mathbf{1} = 0
$$

**Step 3: Rearrange**

$$
2\Sigma w = \lambda \mathbf{1}
$$

If $\Sigma$ is invertible:

$$
w = \frac{\lambda}{2} \Sigma^{-1} \mathbf{1}
$$

**Step 4: Apply budget constraint**

$$
\mathbf{1}^T w = 1
$$

Substitute:

$$
\mathbf{1}^T \left(\frac{\lambda}{2} \Sigma^{-1} \mathbf{1}\right) = 1
$$

$$
\frac{\lambda}{2} \mathbf{1}^T \Sigma^{-1} \mathbf{1} = 1
$$

Therefore:

$$
\lambda = \frac{2}{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
$$

**Step 5: Final GMVP formula**

Substitute $\lambda$ back:

$$
\boxed{
w^* =
\frac{\Sigma^{-1} \mathbf{1}}
{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
}
$$

This is the unconstrained GMVP solution with short-selling permitted.

## 4.4 Two-Asset Worked Example

Consider:

$$
\Sigma =
\begin{bmatrix}
0.09 & 0.02 \\
0.02 & 0.04
\end{bmatrix}
$$

For two assets, the minimum-variance weight of Asset A is:

$$
w_A =
\frac{\sigma_B^2 - \sigma_{AB}}
{\sigma_A^2 + \sigma_B^2 - 2\sigma_{AB}}
$$

Substitute:

$$
w_A =
\frac{0.04 - 0.02}
{0.09 + 0.04 - 2(0.02)}
$$

$$
= \frac{0.02}{0.09}
$$

$$
\boxed{w_A = 0.2222}
$$

And:

$$
w_B = 1 - w_A
$$

$$
\boxed{w_B = 0.7778}
$$

Portfolio variance:

$$
\sigma_p^2 =
w_A^2 \sigma_A^2 +
w_B^2 \sigma_B^2 +
2 w_A w_B \sigma_{AB}
$$

$$
\boxed{\sigma_p^2 \approx 0.03556}
$$

Portfolio volatility:

$$
\boxed{\sigma_p \approx 18.86\%}
$$

## 4.5 NumPy Implementation

Preferred approach: solve the linear system rather than explicitly forming the matrix inverse.

```python
import numpy as np

Sigma = np.array([
    [0.09, 0.02],
    [0.02, 0.04]
])

ones = np.ones(2)

# Solve Sigma * x = ones
x = np.linalg.solve(Sigma, ones)

# Normalize weights to sum to one
w = x / np.sum(x)

# Portfolio variance and volatility
variance = w @ Sigma @ w
volatility = np.sqrt(variance)

print("Weights:", w)
print("Variance:", variance)
print("Volatility:", volatility)
```

Expected weights:

```text
[0.22222222 0.77777778]
```

## 4.6 Important Assumptions

1. Covariance matrix is symmetric.
2. Covariance matrix is invertible for this formula.
3. For a unique global minimum, positive definiteness is sufficient.
4. Short-selling is permitted in the unconstrained formula.
5. Budget weights sum to one.
6. No transaction costs, taxes or market impact are included.
7. Covariance estimates are treated as known inputs.

---

# 5. Portfolio Variance and Covariance

## 5.1 Two-Asset Variance Formula

For two assets:

$$
\boxed{
\sigma_p^2 =
w_A^2 \sigma_A^2 +
w_B^2 \sigma_B^2 +
2 w_A w_B \operatorname{Cov}(A, B)
}
$$

The covariance term is important because assets do not necessarily move independently.

## 5.2 Numerical Example

Suppose:

$$
w_A = 0.4, \quad w_B = 0.6
$$

$$
\operatorname{Var}(A) = 0.09, \quad \operatorname{Var}(B) = 0.04
$$

$$
\operatorname{Cov}(A, B) = 0.02
$$

Then:

$$
\sigma_p^2 =
0.4^2(0.09) +
0.6^2(0.04) +
2(0.4)(0.6)(0.02)
$$

First term:

$$
0.16(0.09) = 0.0144
$$

Second term:

$$
0.36(0.04) = 0.0144
$$

Covariance term:

$$
0.48(0.02) = 0.0096
$$

Total:

$$
\boxed{\sigma_p^2 = 0.0384}
$$

Volatility:

$$
\boxed{\sigma_p = \sqrt{0.0384} \approx 19.60\%}
$$

## 5.3 Covariance Interpretation

- **Positive covariance:** assets tend to move together.
- **Negative covariance:** assets tend to move in opposite directions.
- **Zero covariance:** no linear covariance relationship.

Diversification depends on covariance, not just individual asset volatility.

---

# 6. No-Short-Selling Optimization

## 6.1 Why the Closed-Form GMVP May Fail

The unconstrained GMVP allows negative weights.

A negative weight represents a short position.

But some portfolios require:

$$
w_i \geq 0
$$

The problem becomes:

$$
\boxed{
\min_w w^T \Sigma w
}
$$

subject to:

$$
\mathbf{1}^T w = 1
$$

$$
w_i \geq 0
$$

The unconstrained formula is not guaranteed to satisfy these inequalities.

If its weights are all non-negative, it is also feasible for the long-only problem and remains the optimizer. If some weights are negative, we must solve the constrained problem separately.

## 6.2 Geometry

The budget constraint defines a hyperplane.

The non-negativity restrictions define a feasible simplex within that hyperplane.

The optimizer may lie:

- Inside the feasible region, with all weights positive.
- On a boundary, with one or more weights equal to zero.

KKT conditions handle both possibilities.

## 6.3 Two-Asset Boundary Example

Consider:

$$
\Sigma =
\begin{bmatrix}
0.25 & 0.08 \\
0.08 & 0.04
\end{bmatrix}
$$

Unconstrained two-asset GMVP:

$$
w_1 =
\frac{0.04 - 0.08}
{0.25 + 0.04 - 2(0.08)}
$$

$$
w_1 = \frac{-0.04}{0.13} = -0.3077
$$

Therefore:

$$
w_2 = 1.3077
$$

This portfolio violates:

$$
w_1 \geq 0
$$

So it is infeasible for the long-only problem.

The constrained solution is:

$$
\boxed{w^* = (0, 1)}
$$

Its variance is:

$$
\boxed{\sigma_p^2 = 0.04}
$$

Its volatility is:

$$
\boxed{\sigma_p = 20\%}
$$

We will prove this solution using KKT.

---

# 7. KKT Conditions — Complete Theory

## 7.1 Why KKT?

Lagrange multipliers handle equality constraints.

KKT extends constrained optimization to include inequality constraints.

General problem:

$$
\min_x f(x)
$$

subject to:

$$
g_i(x) \leq 0
$$

$$
h_j(x) = 0
$$

There are two multiplier types:

- $\mu_i$: inequality multipliers.
- $\lambda_j$: equality multipliers.

For a differentiable problem, a standard Lagrangian is:

$$
L(x, \lambda, \mu) =
f(x) + \sum_i \mu_i g_i(x) + \sum_j \lambda_j h_j(x)
$$

with:

$$
\mu_i \geq 0
$$

Our portfolio derivation uses the equivalent sign convention obtained by writing the no-short constraints as $-w_i \leq 0$.

## 7.2 Four KKT Conditions

### Condition 1: Stationarity

The gradient of the Lagrangian with respect to decision variables must be zero:

$$
\boxed{\nabla_x L = 0}
$$

### Condition 2: Primal Feasibility

Original constraints must be satisfied:

$$
g_i(x) \leq 0
$$

$$
h_j(x) = 0
$$

### Condition 3: Dual Feasibility

Inequality multipliers must be non-negative:

$$
\boxed{\mu_i \geq 0}
$$

Equality multipliers are unrestricted in sign.

### Condition 4: Complementary Slackness

$$
\boxed{\mu_i g_i(x) = 0}
$$

This is the key condition connecting inequality constraints with their multipliers.

## 7.3 Complementary Slackness Intuition

For a no-short-selling constraint:

$$
w_i \geq 0
$$

Write it as:

$$
-w_i \leq 0
$$

Complementary slackness becomes:

$$
\mu_i (-w_i) = 0
$$

or:

$$
\boxed{\mu_i w_i = 0}
$$

Two possibilities:

**Case A: Positive weight**

If:

$$
w_i > 0
$$

then:

$$
\boxed{\mu_i = 0}
$$

The inequality constraint is not binding.

**Case B: Zero weight**

If:

$$
w_i = 0
$$

then $\mu_i$ may be zero or positive.

The constraint is binding, but its multiplier need not be positive.

**Hinglish:**

Agar kisi asset mein positive allocation hai, no-short restriction us asset ko rok nahi rahi. Isliye multiplier zero.

Agar allocation zero hai, constraint boundary par hai. Multiplier zero bhi ho sakta hai, positive bhi.

## 7.4 KKT for Long-Only GMVP

Problem:

$$
\min_w w^T \Sigma w
$$

subject to:

$$
\mathbf{1}^T w = 1
$$

$$
w_i \geq 0
$$

Write inequalities:

$$
-w_i \leq 0
$$

Lagrangian:

$$
\boxed{
L = w^T \Sigma w
- \lambda(\mathbf{1}^T w - 1)
- \mu^T w
}
$$

where:

$$
\mu_i \geq 0
$$

Stationarity:

$$
\boxed{
2\Sigma w - \lambda \mathbf{1} - \mu = 0
}
$$

Primal feasibility:

$$
\boxed{
\mathbf{1}^T w = 1, \quad w \geq 0
}
$$

Dual feasibility:

$$
\boxed{\mu \geq 0}
$$

Complementary slackness:

$$
\boxed{\mu_i w_i = 0 \quad \forall i}
$$

These are the four KKT conditions for our long-only GMVP.

---

# 8. Numerical GMVP Example Using KKT

Use:

$$
\Sigma =
\begin{bmatrix}
0.25 & 0.08 \\
0.08 & 0.04
\end{bmatrix}
$$

The objective:

$$
f(w) = 0.25 w_1^2 + 0.16 w_1 w_2 + 0.04 w_2^2
$$

Constraints:

$$
w_1 + w_2 = 1
$$

$$
w_1, w_2 \geq 0
$$

The candidate boundary solution is:

$$
w_1 = 0, \quad w_2 = 1
$$

Lagrangian:

$$
L =
0.25 w_1^2 + 0.16 w_1 w_2 + 0.04 w_2^2
- \lambda(w_1 + w_2 - 1)
- \mu_1 w_1 - \mu_2 w_2
$$

## 8.1 Stationarity Derivatives

With respect to $w_1$:

$$
\frac{\partial L}{\partial w_1} =
0.5 w_1 + 0.16 w_2 - \lambda - \mu_1 = 0
$$

With respect to $w_2$:

$$
\frac{\partial L}{\partial w_2} =
0.16 w_1 + 0.08 w_2 - \lambda - \mu_2 = 0
$$

## 8.2 Apply Complementary Slackness

Since:

$$
w_1 = 0, \quad w_2 = 1
$$

For Asset A:

$$
\mu_1 (0) = 0
$$

So $\mu_1$ can be non-negative.

For Asset B:

$$
\mu_2 (1) = 0
$$

Therefore:

$$
\boxed{\mu_2 = 0}
$$

## 8.3 Solve Lambda

Second stationarity equation:

$$
0.16(0) + 0.08(1) - \lambda - 0 = 0
$$

Therefore:

$$
\boxed{\lambda = 0.08}
$$

## 8.4 Solve $\mu_1$

First stationarity equation:

$$
0.5(0) + 0.16(1) - 0.08 - \mu_1 = 0
$$

$$
0.08 - \mu_1 = 0
$$

Therefore:

$$
\boxed{\mu_1 = 0.08}
$$

Final solution:

$$
\boxed{
w = (0, 1), \quad
\lambda = 0.08, \quad
\mu = (0.08, 0)
}
$$

## 8.5 Verify All Four KKT Conditions

**1. Stationarity**

First equation:

$$
0 + 0.16 - 0.08 - 0.08 = 0
$$

Second equation:

$$
0 + 0.08 - 0.08 - 0 = 0
$$

Satisfied.

**2. Primal feasibility**

$$
0 + 1 = 1
$$

Both weights are non-negative.

Satisfied.

**3. Dual feasibility**

$$
\mu_1 = 0.08 \geq 0
$$

$$
\mu_2 = 0 \geq 0
$$

Satisfied.

**4. Complementary slackness**

$$
\mu_1 w_1 = 0.08(0) = 0
$$

$$
\mu_2 w_2 = 0(1) = 0
$$

Satisfied.

All four conditions hold.

---

# 9. Convexity and Global Optimality

## 9.1 Positive Definite Covariance Matrix

For the covariance matrix:

$$
\Sigma =
\begin{bmatrix}
0.25 & 0.08 \\
0.08 & 0.04
\end{bmatrix}
$$

Positive definiteness for this $2 \times 2$ symmetric matrix requires:

$$
\Sigma_{11} > 0
$$

and:

$$
\det(\Sigma) > 0
$$

Here:

$$
0.25 > 0
$$

$$
\det(\Sigma) = 0.25(0.04) - (0.08)^2
$$

$$
= 0.01 - 0.0064
$$

$$
\boxed{0.0036 > 0}
$$

Therefore, the covariance matrix is positive definite.

## 9.2 Why This Matters

The Hessian is:

$$
H = 2\Sigma
$$

Since $\Sigma$ is positive definite, the objective is strictly convex.

The constraints are linear and define a convex feasible region.

Therefore:

- The optimization problem is convex.
- KKT conditions are sufficient for global optimality under the applicable regularity conditions.
- Strict convexity ensures a unique global minimizer.

## 9.3 PSD Versus PD

| Property | Positive Definite (PD) | Positive Semidefinite (PSD) |
| :--- | :--- | :--- |
| **Convex objective** | Yes | Yes |
| **Strictly convex** | Yes | Not necessarily |
| **Unique optimizer** | Yes, with convex feasible set | Not guaranteed |
| **Inverse exists** | Yes | Not necessarily |

Important:

If $\Sigma$ is PSD but singular, the objective remains convex. However, the ordinary inverse-based GMVP formula may fail.

A constrained optimizer may still exist even when the inverse formula cannot be used.

---

# 10. Python Implementations

## 10.1 NumPy: Verify KKT Conditions

```python
import numpy as np

Sigma = np.array([
    [0.25, 0.08],
    [0.08, 0.04]
])

# Candidate weights
w = np.array([0.0, 1.0])

# Multipliers
lam = 0.08
mu = np.array([0.08, 0.0])

# Objective
variance = w @ Sigma @ w

# Gradient
gradient = 2 * Sigma @ w

# Stationarity
stationarity = gradient - lam * np.ones(2) - mu

# Primal feasibility
budget = np.sum(w)
weights_nonnegative = np.all(w >= 0)

# Dual feasibility
multipliers_nonnegative = np.all(mu >= 0)

# Complementary slackness
complementary_slackness = mu * w

print("Variance:", variance)
print("Volatility:", np.sqrt(variance))
print("Stationarity:", stationarity)
print("Budget:", budget)
print("Weights nonnegative:", weights_nonnegative)
print("Multipliers nonnegative:", multipliers_nonnegative)
print("Complementary slackness:", complementary_slackness)

# Automated checks
assert np.allclose(stationarity, 0)
assert np.isclose(budget, 1)
assert weights_nonnegative
assert multipliers_nonnegative
assert np.allclose(complementary_slackness, 0)

print("All KKT checks passed!")
```

## 10.2 SciPy: Solve the Constrained Optimization

```python
import numpy as np
from scipy.optimize import minimize

Sigma = np.array([
    [0.25, 0.08],
    [0.08, 0.04]
])

def portfolio_variance(w):
    return w @ Sigma @ w

constraints = [
    {"type": "eq", "fun": lambda w: np.sum(w) - 1}
]

bounds = [(0, 1), (0, 1)]

initial_weights = np.array([0.5, 0.5])

result = minimize(
    portfolio_variance,
    initial_weights,
    method="SLSQP",
    bounds=bounds,
    constraints=constraints
)

print("Success:", result.success)
print("Optimal weights:", result.x)
print("Minimum variance:", result.fun)
print("Message:", result.message)
```

Expected result:

```text
Success: True
Optimal weights: [approximately 0, approximately 1]
Minimum variance: approximately 0.04
Message: Optimization terminated successfully
```

The actual numerical result obtained in our study was:

```text
Success: True
Optimal weights: [5.55111512e-17 1.00000000e+00]
Minimum Variance: 0.040000000000000015
Message: Optimization terminated successfully
```

The tiny first weight ($5.55 \times 10^{-17}$) is numerical floating-point noise. Mathematically, it is zero.

## 10.3 Complexity Notes

For dense matrices:

- **Matrix-vector multiplication:** $\mathcal{O}(n^2)$
- **Portfolio variance:** $\mathcal{O}(n^2)$
- **Dense linear solve:** approximately $\mathcal{O}(n^3)$
- **Storage for covariance matrix:** $\mathcal{O}(n^2)$

For large portfolios, matrix structure and numerical conditioning matter.

---

# 11. Quant Research Applications

These mathematical tools are useful in:

## A. Portfolio Construction

- Minimum variance portfolios.
- Long-only portfolios.
- Sector and concentration restrictions.
- Factor exposure constraints.
- Risk-budget constraints.

## B. Risk Management

- Portfolio variance sensitivity.
- Covariance contribution.
- Risk allocation.
- Local portfolio weight adjustments.

## C. Alpha Research

An alpha model may generate expected returns:

$$
\mu =
\begin{bmatrix}
\mu_1 \\
\vdots \\
\mu_n
\end{bmatrix}
$$

A mean-variance optimizer can solve:

$$
\max_w \left( \mu^T w - \frac{\gamma}{2} w^T \Sigma w \right)
$$

subject to portfolio restrictions.

Here $\gamma$ represents risk aversion.

## D. Real-World Portfolio Optimization

The simple GMVP model omits many important market effects:

- Transaction costs.
- Brokerage.
- STT and other applicable taxes.
- Bid-ask spread.
- Market impact.
- Liquidity constraints.
- Turnover limits.
- Estimation error.
- Rebalancing frequency.

A mathematically optimal portfolio under an estimated covariance matrix is not necessarily a robust live portfolio.

---

# 12. Assumptions and Limitations

- Covariance estimates are noisy.
- Historical covariance may not represent future covariance.
- Sample covariance can be ill-conditioned.
- Small changes in estimates may produce large changes in weights.
- No-short constraints do not eliminate estimation risk.
- Transaction costs can change optimal weights.
- KKT validity does not prove live profitability.
- Numerical optimizer success does not replace mathematical verification.
- Strict convexity guarantees uniqueness, not economic robustness.
- Out-of-sample and walk-forward validation remain necessary.

**Research principle:** A correct optimizer is only as reliable as its inputs, assumptions and implementation.

---

# 13. Common Mistakes and Interview Notes

## Common Mistakes

| Mistake | Correct Understanding |
| :--- | :--- |
| Using arbitrary direction in directional derivative | Normalize direction first ($u = \frac{v}{\|v\|}$) |
| Treating gradient as a point | Gradient is a vector evaluated at a point |
| Forgetting covariance cross term | Include $2 w_A w_B \operatorname{Cov}(A, B)$ |
| Assuming GMVP is always long-only | Unconstrained GMVP permits short positions |
| Assuming $\mu_i = 0$ whenever $w_i = 0$ | At zero weight, multiplier can be zero or positive ($\mu_i \geq 0$) |
| Assuming KKT always means global minimum | Convexity and regularity conditions matter |
| Assuming PSD implies inverse exists | PSD matrices may be singular ($\det(\Sigma) = 0$) |
| Using explicit matrix inverse unnecessarily | Prefer `np.linalg.solve` |
| Treating optimizer success as proof | Check constraints, stationarity and optimality assumptions |
| Assuming minimum variance means best investment | It ignores return objectives and real-world implementation costs |

## Interview Questions

1. What is the difference between a gradient and a directional derivative?
2. Why is the gradient direction the direction of steepest ascent?
3. Derive the two-asset GMVP formula.
4. Why does the inverse-based GMVP formula fail for singular covariance matrices?
5. What is the economic interpretation of a Lagrange multiplier?
6. Explain all four KKT conditions.
7. Why can an inequality multiplier be positive when its associated portfolio weight is zero?
8. Why does convexity make KKT sufficient for global optimality?
9. What is the difference between PSD and PD covariance matrices?
10. Why can a theoretically optimal portfolio be unstable in live trading?

---

# 14. Formula Cheat Sheet

## Directional Derivative

$$
D_u f = \nabla f \cdot u
$$

$$
u = \frac{v}{\|v\|}
$$

$$
D_{\max} = \|\nabla f\|, \qquad D_{\min} = -\|\nabla f\|
$$

## Portfolio Variance

$$
\sigma_p^2 = w^T \Sigma w
$$

## Portfolio Gradient and Hessian

$$
\nabla f = 2\Sigma w
$$

$$
H = 2\Sigma
$$

## Lagrange Multipliers

$$
L = f(x) - \lambda g(x)
$$

## GMVP (Unconstrained)

$$
\boxed{
w^* =
\frac{\Sigma^{-1} \mathbf{1}}
{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
}
$$

## Two-Asset GMVP

$$
w_A =
\frac{\sigma_B^2 - \sigma_{AB}}
{\sigma_A^2 + \sigma_B^2 - 2\sigma_{AB}}
$$

$$
w_B = 1 - w_A
$$

## KKT Conditions

- **Stationarity:**

$$
\nabla_x L = 0
$$

- **Primal feasibility:**

$$
g_i(x) \leq 0, \quad h_j(x) = 0
$$

- **Dual feasibility:**

$$
\mu_i \geq 0
$$

- **Complementary slackness:**

$$
\mu_i g_i(x) = 0
$$

## Long-Only GMVP KKT

$$
2\Sigma w - \lambda \mathbf{1} - \mu = 0
$$

$$
\mathbf{1}^T w = 1, \quad w \geq 0
$$

$$
\mu \geq 0
$$

$$
\mu_i w_i = 0
$$

---

## Final Three-Line Hinglish Revision

1. **Directional Derivative:** Gradient batata hai steepest increase ki direction; directional derivative batata hai chosen direction mein kitna change hoga.
2. **GMVP:** Covariance matrix aur budget constraint ka use karke minimum variance weights nikalte hain.
3. **KKT:** Stationarity, primal feasibility, dual feasibility aur complementary slackness milkar constrained optimum identify karte hain; convexity global optimality establish karne mein help karti hai.

---

*End of Additional Mathematics & Optimization Notes.*
Quant_Finance_Calculus_Bridg ... nd_Portfolio_Optimization.md
Displaying Quant_Finance_Calculus_Bridge_and_Portfolio_Optimization.md.