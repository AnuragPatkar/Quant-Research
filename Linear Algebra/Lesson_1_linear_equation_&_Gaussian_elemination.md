# Linear Algebra — Lesson 1
## Systems of Linear Equations & Gaussian Elimination

**Course:** Linear Algebra — CORE  
**Lesson:** 01  
**Priority:** CORE  
**Estimated study time:** 2–3 hours  
**Prerequisites:** Basic algebra, equations, variables, Python lists and loops  
**Application areas:** Quantitative Research, Portfolio Optimization, Statistical Modelling, Risk Management, Numerical Computing

---

# 1. Why Does a Quant Researcher Need Linear Algebra?

Linear Algebra is one of the mathematical foundations of quantitative finance.

Many quantitative finance problems can be expressed as systems of linear equations:

$$
Ax = b
$$

Here:

- $A$: Matrix of known coefficients.
- $x$: Vector of unknown variables.
- $b$: Vector of known outputs.

A Quant Researcher frequently needs to solve such systems.

### Practical applications

| Quant Finance Area | Application of Linear Algebra |
|---|---|
| Portfolio Optimization | Calculate optimal portfolio weights |
| Quantitative Regression | Estimate regression coefficients |
| Risk Management | Model relationships between asset returns |
| Factor Models | Estimate factor exposures |
| Statistical Arbitrage | Solve model parameter systems |
| Numerical Finance | Solve equations arising in pricing models |
| Machine Learning | Solve optimization and least-squares problems |

For example, the unconstrained Global Minimum Variance Portfolio (GMVP) involves:

$$
\Sigma w = \lambda \mathbf{1}
$$

where:

- $\Sigma$: Covariance matrix of asset returns.
- $w$: Portfolio weight vector.
- $\lambda$: Lagrange multiplier.
- $\mathbf{1}$: Vector of ones.

Solving linear systems is therefore directly relevant to portfolio construction.

---

# 2. Intuition: What Is a System of Linear Equations?

Suppose you visit a shop.

- 2 cups of chai and 1 samosa cost ₹80.
- 1 cup of chai and 1 samosa cost ₹50.

Let:

- $x$ = price of one cup of chai.
- $y$ = price of one samosa.

The equations are:

$$
2x + y = 80
$$

$$
x + y = 50
$$

We have two unknowns and two equations.

Subtract the second equation from the first:

$$
(2x + y) - (x + y) = 80 - 50
$$

$$
x = 30
$$

Substitute into the second equation:

$$
30 + y = 50
$$

$$
y = 20
$$

Therefore:

$$
\boxed{x = 30,\quad y = 20}
$$

This is a system of linear equations.

**Hinglish intuition:** Do unknown prices hain aur do independent equations. Dono equations ko combine karke hum unknown prices find kar sakte hain.

---

# 3. What Makes an Equation Linear?

A linear equation has variables only to the first power, with no products between unknown variables.

General form:

$$
a_1 x_1 + a_2 x_2 + \cdots + a_n x_n = b
$$

Examples of linear equations:

$$
2x + 3y = 10
$$

$$
x - 4y + 2z = 15
$$

Nonlinear examples:

$$
x^2 + y = 10
$$

$$
xy + z = 5
$$

$$
\sin(x) + y = 3
$$

### Important distinction

The coefficients can be constants, but the unknown variables must appear linearly.

---

# 4. Matrix Representation of a Linear System

Consider:

$$
2x + y = 500
$$

$$
x + y = 300
$$

We can represent this system using matrices.

## 4.1 Coefficient matrix

The coefficient matrix contains the coefficients of unknown variables:

$$
A =
\begin{bmatrix}
2 & 1 \\
1 & 1
\end{bmatrix}
$$

## 4.2 Unknown vector

$$
x =
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

## 4.3 Right-hand-side vector

$$
b =
\begin{bmatrix}
500 \\
300
\end{bmatrix}
$$

The complete matrix equation is:

$$
\boxed{Ax = b}
$$

Expanded:

$$
\begin{bmatrix}
2 & 1 \\
1 & 1
\end{bmatrix}
\begin{bmatrix}
x \\
y
\end{bmatrix}
=
\begin{bmatrix}
500 \\
300
\end{bmatrix}
$$

Matrix multiplication gives:

$$
2x + y = 500
$$

$$
x + y = 300
$$

## 4.4 Augmented matrix

We combine the coefficient matrix and RHS vector:

$$
[A \mid b] =
\left[
\begin{array}{cc|c}
2 & 1 & 500 \\
1 & 1 & 300
\end{array}
\right]
$$

The vertical line separates coefficients from the RHS.

**Important:** Every row operation must be applied to the entire augmented row, including its RHS entry.

---

# 5. Three Possible Solution Cases

A system of linear equations can have three possible outcomes.

## Case 1: Unique Solution

$$
x + y = 5
$$

$$
x - y = 1
$$

There is exactly one solution:

$$
x = 3,\qquad y = 2
$$

## Case 2: No Solution

$$
x + y = 5
$$

$$
2x + 2y = 12
$$

Multiply the first equation by 2:

$$
2x + 2y = 10
$$

But the second equation says:

$$
2x + 2y = 12
$$

Contradiction.

The corresponding row reduction produces:

$$
\left[
\begin{array}{cc|c}
1 & 1 & 5 \\
0 & 0 & 2
\end{array}
\right]
$$

The second row represents:

$$
0 = 2
$$

Therefore, no solution exists.

## Case 3: Infinitely Many Solutions

$$
x + y = 5
$$

$$
2x + 2y = 10
$$

The second equation is twice the first equation.

After elimination:

$$
\left[
\begin{array}{cc|c}
1 & 1 & 5 \\
0 & 0 & 0
\end{array}
\right]
$$

The second row represents:

$$
0 = 0
$$

It provides no additional restriction.

Let:

$$
y = t
$$

Then:

$$
x = 5 - t
$$

Therefore:

$$
\boxed{(x, y) = (5 - t, t)}
$$

where $t \in \mathbb{R}$.

There are infinitely many solutions.

### Important classification

| Row after elimination | Meaning |
|---|---|
| $[0 \quad 0 \mid 0]$ | Redundant equation |
| $[0 \quad 0 \mid c]$, $c \neq 0$ | Contradiction |
| Consistent system with a free variable | Infinitely many solutions |
| Consistent system with no free variables | Unique solution |

A zero row alone does not prove infinitely many solutions. The system must also be consistent and have at least one free variable.

---

# 6. Elementary Row Operations

Gaussian Elimination uses three elementary row operations.

These operations preserve the solution set of the original system.

## Operation 1: Swap Two Rows

Notation:

$$
R_1 \leftrightarrow R_2
$$

Example:

$$
\begin{bmatrix}
0 & 2 \\
1 & 3
\end{bmatrix}
\rightarrow
\begin{bmatrix}
1 & 3 \\
0 & 2
\end{bmatrix}
$$

We swap rows when a pivot is zero or when partial pivoting selects another row.

## Operation 2: Multiply a Row by a Non-zero Constant

Notation:

$$
R_1 \rightarrow k R_1,\qquad k \neq 0
$$

Example:

$$
\begin{bmatrix}
2 & 4 \\
1 & 3
\end{bmatrix}
$$

Multiply the first row by $1/2$:

$$
R_1 \rightarrow \frac{1}{2} R_1
$$

Result:

$$
\begin{bmatrix}
1 & 2 \\
1 & 3
\end{bmatrix}
$$

We cannot multiply a row by zero because that operation would destroy information.

## Operation 3: Add a Multiple of One Row to Another

Notation:

$$
R_2 \rightarrow R_2 - k R_1
$$

Example:

$$
\begin{bmatrix}
2 & 1 \\
1 & 1
\end{bmatrix}
$$

Choose:

$$
k = \frac{1}{2}
$$

Then:

$$
R_2 \rightarrow R_2 - \frac{1}{2} R_1
$$

Result:

$$
\begin{bmatrix}
2 & 1 \\
0 & 0.5
\end{bmatrix}
$$

The same operation must be applied to the RHS of the augmented matrix.

---

# 7. What Is a Pivot?

A pivot is the leading non-zero entry in a row of an echelon-form matrix.

Example:

$$
\begin{bmatrix}
2 & 1 & 3 \\
0 & 4 & 5 \\
0 & 0 & 6
\end{bmatrix}
$$

The pivots are:

$$
2,\quad 4,\quad 6
$$

Their positions are:

$$
(1,1),\quad (2,2),\quad (3,3)
$$

using mathematical one-based indexing.

In Python, indexing starts at zero.

**Why are pivots important?**

Pivots help us identify:

- Basic variables.
- Free variables.
- Matrix rank.
- Whether a system has a unique solution.
- Whether a system is consistent.

These ideas will be developed further in Lessons 2 and 3.

---

# 8. Gaussian Elimination

Gaussian Elimination is a systematic method for solving linear systems.

It has two major stages:

1. Forward Elimination.
2. Back Substitution.

The goal of forward elimination is to convert the coefficient matrix into an upper triangular form.

## 8.1 Upper Triangular Matrix

A square matrix is upper triangular when all entries below the main diagonal are zero.

Example:

$$
U =
\begin{bmatrix}
2 & 1 & -1 \\
0 & 3 & 2 \\
0 & 0 & 4
\end{bmatrix}
$$

The entries below the main diagonal are all zero.

---

# 9. Worked Example: Gaussian Elimination

Solve:

$$
2x + y = 500
$$

$$
x + y = 300
$$

### Step 1: Construct the augmented matrix

$$
\left[
\begin{array}{cc|c}
2 & 1 & 500 \\
1 & 1 & 300
\end{array}
\right]
$$

### Step 2: Choose the first pivot

The first pivot is:

$$
a_{11} = 2
$$

The element below it is:

$$
a_{21} = 1
$$

### Step 3: Calculate the elimination multiplier

General formula:

$$
m = \frac{\text{Element below pivot}}{\text{Pivot}}
$$

Therefore:

$$
m = \frac{1}{2} = 0.5
$$

### Step 4: Eliminate the entry below the pivot

Apply:

$$
R_2 \rightarrow R_2 - 0.5 R_1
$$

For the first coefficient:

$$
1 - 0.5(2) = 0
$$

For the second coefficient:

$$
1 - 0.5(1) = 0.5
$$

For the RHS:

$$
300 - 0.5(500) = 50
$$

The new augmented matrix is:

$$
\left[
\begin{array}{cc|c}
2 & 1 & 500 \\
0 & 0.5 & 50
\end{array}
\right]
$$

We have reached upper triangular form.

### Step 5: Back Substitution

The second equation is:

$$
0.5y = 50
$$

Therefore:

$$
y = 100
$$

Now substitute into the first equation:

$$
2x + y = 500
$$

$$
2x + 100 = 500
$$

$$
2x = 400
$$

$$
x = 200
$$

Final answer:

$$
\boxed{x = 200,\quad y = 100}
$$

### Verification

First equation:

$$
2(200) + 100 = 500
$$

Second equation:

$$
200 + 100 = 300
$$

Both equations are satisfied.

---

# 10. Back Substitution: General Formula

Suppose the upper triangular system is:

$$
Ux = b
$$

For a three-variable system:

$$
\begin{aligned}
u_{11}x_1 + u_{12}x_2 + u_{13}x_3 &= b_1 \\
u_{22}x_2 + u_{23}x_3 &= b_2 \\
u_{33}x_3 &= b_3
\end{aligned}
$$

Start with the last equation:

$$
x_3 = \frac{b_3}{u_{33}}
$$

Then:

$$
x_2 = \frac{b_2 - u_{23}x_3}{u_{22}}
$$

Finally:

$$
x_1 = \frac{b_1 - u_{12}x_2 - u_{13}x_3}{u_{11}}
$$

### General formula

For row $i$:

$$
\boxed{
x_i =
\frac{
b_i - \displaystyle\sum_{j=i+1}^{n} u_{ij}x_j
}{
u_{ii}
}
}
$$

The formula assumes non-zero diagonal pivots.

**Hinglish:** Bottom row se start karte hain, kyunki last equation mein usually sirf ek unknown hota hai. Phir us answer ko upar wali equations mein substitute karte jaate hain.

---

# 11. Basic Variables and Free Variables

Consider:

$$
\left[
\begin{array}{ccc|c}
1 & 2 & 3 & 10 \\
0 & 1 & 4 & 6 \\
0 & 0 & 0 & 0
\end{array}
\right]
$$

There are three variables:

$$
x,\ y,\ z
$$

Pivot columns are columns 1 and 2.

Therefore:

- $x$: Basic variable.
- $y$: Basic variable.
- $z$: Free variable.

Let:

$$
z = t
$$

Second row:

$$
y + 4z = 6
$$

$$
y = 6 - 4t
$$

First row:

$$
x + 2y + 3z = 10
$$

Substitute $y = 6 - 4t$ and $z = t$:

$$
x + 2(6 - 4t) + 3t = 10
$$

$$
x + 12 - 8t + 3t = 10
$$

$$
x = -2 + 5t
$$

Complete solution:

$$
\boxed{
(x, y, z) = (-2 + 5t,\ 6 - 4t,\ t)
}
$$

where $t \in \mathbb{R}$.

### Important principle

The pivot structure in echelon form determines the basic and free variables.

A free variable is not necessarily a variable that can never be solved for. Its designation depends on the chosen pivot columns and variable ordering.

---

# 12. Partial Pivoting

Partial pivoting is a numerical technique used during Gaussian Elimination.

Instead of automatically using the current diagonal entry as the pivot, we select the largest absolute entry in the current pivot column from the current row downward.

### Why?

A very small pivot can produce a very large elimination multiplier.

Consider:

$$
A =
\begin{bmatrix}
0.001 & 2 \\
5 & 3
\end{bmatrix}
$$

Without pivoting:

$$
m = \frac{5}{0.001} = 5000
$$

This large multiplier can amplify floating-point rounding errors.

With partial pivoting, swap the rows:

$$
A =
\begin{bmatrix}
5 & 3 \\
0.001 & 2
\end{bmatrix}
$$

Now:

$$
m = \frac{0.001}{5} = 0.0002
$$

The elimination multiplier is much smaller.

### Partial pivoting algorithm

For column $k$:

$$
\boxed{
p = \arg\max_{i=k,\ldots,n-1} |a_{ik}|
}
$$

Then swap:

$$
R_k \leftrightarrow R_p
$$

### Important distinction

| Situation | Meaning |
|---|---|
| Pivot = 0 | Division by zero |
| Pivot very small | Potential numerical instability |
| Larger absolute pivot | Often safer for elimination |

Partial pivoting improves numerical stability, but it does not guarantee perfect numerical accuracy.

---

# 13. Python Implementation — From Scratch

We first implement back substitution independently.

## 13.1 Back Substitution Function

```python
def back_substitution(U, b):

    # Number of unknown variables
    n = len(b)

    # Initialize solution vector
    x = [0.0] * n

    # Iterate from bottom row to top row
    for i in range(n - 1, -1, -1):

        total = 0.0

        # Calculate contribution of already-known variables
        for j in range(i + 1, n):
            total += U[i][j] * x[j]

        # Calculate current unknown
        x[i] = (b[i] - total) / U[i][i]

    return x
```

### Test example

```python
U = [
    [2.0, 1.0, -1.0],
    [0.0, 3.0,  2.0],
    [0.0, 0.0,  4.0]
]

b = [5.0, 13.0, 8.0]

solution = back_substitution(U, b)

print(solution)
```

Output:

```text
[2.0, 3.0, 2.0]
```

### Explanation of important lines

`n = len(b)`

Calculates the number of unknown variables.

`x = [0.0] * n`

Creates an initially empty solution vector.

`range(n - 1, -1, -1)`

For $n = 3$, generates:

$$
2,\ 1,\ 0
$$

This ensures that we calculate the last variable first.

`total += U[i][j] * x[j]`

Calculates the contribution of variables already solved.

`x[i] = (b[i] - total) / U[i][i]`

Calculates the current unknown.

### Complexity

Back substitution requires:

$$
O(n^2)
$$

time for a dense upper triangular system and:

$$
O(n)
$$

additional space for the solution vector.

---

# 14. Complete Gaussian Elimination with Partial Pivoting

Now combine:

1. Partial Pivoting.
2. Forward Elimination.
3. Back Substitution.

```python
def gaussian_elimination(A, b):

    # Make copies so original inputs remain unchanged
    A = [row.copy() for row in A]
    b = b.copy()

    n = len(b)
    tol = 1e-12

    # ---------- FORWARD ELIMINATION ----------

    for k in range(n - 1):

        # Step 1: Find the largest absolute pivot candidate
        pivot_row = max(
            range(k, n),
            key=lambda r: abs(A[r][k])
        )

        # Step 2: Swap rows
        A[k], A[pivot_row] = A[pivot_row], A[k]
        b[k], b[pivot_row] = b[pivot_row], b[k]

        # Step 3: Check pivot
        if abs(A[k][k]) < tol:
            raise ValueError(
                "Singular or nearly singular matrix"
            )

        # Step 4: Eliminate entries below pivot
        for i in range(k + 1, n):

            factor = A[i][k] / A[k][k]

            for j in range(k, n):
                A[i][j] -= factor * A[k][j]

            b[i] -= factor * b[k]

    # Check final pivot
    if abs(A[n - 1][n - 1]) < tol:
        raise ValueError(
            "Singular or nearly singular matrix"
        )

    # ---------- BACK SUBSTITUTION ----------

    x = [0.0] * n

    for i in range(n - 1, -1, -1):

        total = 0.0

        for j in range(i + 1, n):
            total += A[i][j] * x[j]

        x[i] = (b[i] - total) / A[i][i]

    return x
```

### Test the complete solver

```python
A = [
    [0.0,  2.0,  1.0],
    [1.0, -2.0, -3.0],
    [2.0,  3.0,  1.0]
]

b = [7.0, -12.0, 11.0]

solution = gaussian_elimination(A, b)

print(solution)
```

Expected output:

```text
[1.0, 2.0, 3.0]
```

### Important implementation details

**Partial pivoting:**

```python
pivot_row = max(
    range(k, n),
    key=lambda r: abs(A[r][k])
)
```

Selects the row with the largest absolute entry in the current pivot column.

**Row swapping:**

```python
A[k], A[pivot_row] = A[pivot_row], A[k]
b[k], b[pivot_row] = b[pivot_row], b[k]
```

Both the coefficient rows and RHS entries must be swapped.

**Elimination multiplier:**

$$
m = \frac{a_{ik}}{a_{kk}}
$$

**Row update:**

$$
R_i \rightarrow R_i - m R_k
$$

The operation must also update the RHS:

$$
b_i \rightarrow b_i - m b_k
$$

### Limitations of this educational implementation

This code:

- Assumes a square, dense matrix.
- Assumes the system has a unique solution.
- Does not distinguish inconsistent and underdetermined systems.
- Uses a fixed absolute tolerance, which may be inappropriate for matrices of different scales.
- Does not provide a full numerical condition estimate.
- Does not implement iterative refinement.

It is useful for learning, but should not replace tested numerical libraries in production research.

---

# 15. NumPy Implementation

In practical quantitative research, use established numerical libraries.

```python
import numpy as np

A = np.array([
    [0.0,  2.0,  1.0],
    [1.0, -2.0, -3.0],
    [2.0,  3.0,  1.0]
])

b = np.array([7.0, -12.0, 11.0])

solution = np.linalg.solve(A, b)

print(solution)
```

Expected output:

```text
[1. 2. 3.]
```

### Why use `np.linalg.solve()`?

It directly solves:

$$
Ax = b
$$

It does not explicitly calculate:

$$
A^{-1}
$$

This is generally preferable to:

```python
solution = np.linalg.inv(A) @ b
```

because explicitly forming the inverse adds unnecessary computational work and can worsen numerical error.

For dense square systems, direct solving typically has:

$$
O(n^3)
$$

time complexity.

---

# 16. Numerical Stability vs Conditioning

These concepts are extremely important in quantitative research.

## 16.1 Numerical Stability

Numerical stability concerns how accurately an algorithm computes the solution in finite-precision arithmetic.

Floating-point calculations introduce rounding errors.

Partial pivoting reduces the risk of numerical problems during Gaussian Elimination.

## 16.2 Conditioning

Conditioning describes the sensitivity of a mathematical problem to small changes in its input.

The condition number of a nonsingular matrix is:

$$
\boxed{
\kappa(A) = \|A\| \|A^{-1}\|
}
$$

For the 2-norm:

$$
\kappa_2(A) =
\frac{\sigma_{\max}(A)}
{\sigma_{\min}(A)}
$$

where:

- $\sigma_{\max}$: Largest singular value.
- $\sigma_{\min}$: Smallest singular value.

A large condition number indicates that small input perturbations may produce large changes in the solution.

### Python

```python
import numpy as np

A = np.array([
    [1.0, 1.0],
    [1.0, 1.0001]
])

condition_number = np.linalg.cond(A)

print(condition_number)
```

A large result indicates poor conditioning.

### Crucial distinction

| Numerical Stability | Conditioning |
|---|---|
| Property of the algorithm | Property of the problem |
| Concerns computational accuracy | Concerns input sensitivity |
| Partial pivoting can improve it | Pivoting cannot change the underlying condition number |

A stable algorithm cannot make an inherently ill-conditioned problem well-conditioned.

---

# 17. Quant Finance Applications in Detail

## Application 1: Portfolio Optimization — GMVP

The Global Minimum Variance Portfolio solves:

$$
\min_w w^T \Sigma w
$$

subject to:

$$
\mathbf{1}^T w = 1
$$

where:

- $w$: Portfolio weights.
- $\Sigma$: Covariance matrix.
- $w^T \Sigma w$: Portfolio variance.

Using a Lagrange multiplier:

$$
L(w, \lambda) = w^T \Sigma w - \lambda(\mathbf{1}^T w - 1)
$$

Taking the gradient:

$$
\nabla_w L = 2\Sigma w - \lambda \mathbf{1} = 0
$$

Therefore:

$$
\Sigma w = \frac{\lambda}{2} \mathbf{1}
$$

This is a linear system.

Solve:

$$
\Sigma z = \mathbf{1}
$$

Then normalize:

$$
\boxed{
w^* = \frac{z}{\mathbf{1}^T z}
}
$$

This gives the unconstrained GMVP when the covariance matrix is invertible and the denominator is non-zero.

### Python implementation

```python
import numpy as np

Sigma = np.array([
    [0.09, 0.02, 0.01],
    [0.02, 0.04, 0.015],
    [0.01, 0.015, 0.0225]
])

ones = np.ones(3)

# Solve Sigma @ z = ones
z = np.linalg.solve(Sigma, ones)

# Normalize weights
weights = z / np.sum(z)

print("Portfolio weights:", weights)
print("Weight sum:", np.sum(weights))
```

The weights should sum to approximately 1.

### Theory vs Reality

The mathematical GMVP does not automatically produce a robust real-world portfolio.

Practical problems include:

- Estimation error in covariance matrices.
- Singular or nearly singular covariance matrices.
- Unstable weights.
- Short-selling restrictions.
- Transaction costs.
- Slippage.
- Brokerage and taxes.
- Changing market correlations.

A minimum-variance portfolio estimated from historical data must be evaluated out-of-sample.

---

## Application 2: Linear Regression — OLS

In linear regression:

$$
y = X\beta + \epsilon
$$

where:

- $y$: Dependent variable vector.
- $X$: Design matrix.
- $\beta$: Regression coefficients.
- $\epsilon$: Error vector.

The ordinary least squares objective is:

$$
\min_\beta (y - X\beta)^T(y - X\beta)
$$

Differentiating and setting the gradient to zero:

$$
X^T X \beta = X^T y
$$

These are the normal equations.

If $X^T X$ is invertible:

$$
\hat{\beta} = (X^T X)^{-1} X^T y
$$

However, explicitly computing the inverse is usually not the preferred numerical implementation.

### Python

```python
import numpy as np

X = np.array([
    [1.0, 1.0],
    [1.0, 2.0],
    [1.0, 3.0],
    [1.0, 4.0]
])

y = np.array([2.1, 4.0, 5.9, 8.2])

beta, residuals, rank, singular_values = np.linalg.lstsq(
    X,
    y,
    rcond=None
)

print("Coefficients:", beta)
print("Rank:", rank)
```

`np.linalg.lstsq()` solves the least-squares problem without requiring you to explicitly construct $(X^T X)^{-1}$.

### Quant Research connection

Suppose you are researching whether market returns are related to volatility, volume and momentum.

You can model:

$$
r_t =
\beta_0 +
\beta_1 \text{Momentum}_t +
\beta_2 \text{Volatility}_t +
\beta_3 \text{Volume}_t +
\epsilon_t
$$

Estimating $\beta$ is a linear algebra problem.

But a statistically estimated relationship is not automatically a tradable alpha.

You must additionally test:

- Statistical significance.
- Economic significance.
- Out-of-sample performance.
- Transaction costs.
- Look-ahead bias.
- Data leakage.
- Stability across market regimes.

---

## Application 3: Factor Models

A basic linear factor model is:

$$
R = B f + \epsilon
$$

where:

- $R$: Asset return vector.
- $B$: Factor loading matrix.
- $f$: Factor return vector.
- $\epsilon$: Residual return vector.

For a single asset:

$$
R_i = \beta_{i1} f_1 + \beta_{i2} f_2 + \cdots + \epsilon_i
$$

Linear algebra helps estimate factor exposures and analyse relationships between assets and systematic risk factors.

---

## Application 4: Covariance Matrix and Risk

Portfolio variance is:

$$
\boxed{
\sigma_p^2 = w^T \Sigma w
}
$$

This requires matrix multiplication.

For $n$ assets, the covariance matrix has dimensions:

$$
\Sigma \in \mathbb{R}^{n \times n}
$$

The weight vector has dimensions:

$$
w \in \mathbb{R}^{n \times 1}
$$

Therefore:

$$
w^T \Sigma w
$$

has dimensions:

$$
(1 \times n)(n \times n)(n \times 1) = (1 \times 1)
$$

The result is a scalar: portfolio variance.

This matrix structure will become especially important in later lessons on covariance matrices, eigenvalues, positive semidefinite matrices and PCA.

---

# 18. Singular Covariance Matrix: Important Quant Connection

A covariance matrix can be singular when its columns or rows are linearly dependent.

For example:

$$
\Sigma =
\begin{bmatrix}
1 & 1 \\
1 & 1
\end{bmatrix}
$$

Its determinant is:

$$
\det(\Sigma) = 1(1) - 1(1) = 0
$$

Therefore:

$$
\Sigma^{-1}
$$

does not exist.

However, the matrix is positive semidefinite.

The variance minimization problem can still have a solution even though the inverse-based GMVP formula is unavailable.

Possible approaches include:

- SVD-based analysis.
- Moore–Penrose pseudoinverse, when appropriate.
- Covariance shrinkage.
- Removing redundant assets.
- Constrained optimization.
- Regularization.

**Important:** Singular covariance does not automatically imply that infinitely many optimal portfolios exist. Uniqueness depends on the objective and constraints.

---

# 19. Computational Complexity

For a dense $n \times n$ system:

| Operation | Complexity |
|---|---|
| Partial pivoting and forward elimination | $O(n^3)$ |
| Back substitution | $O(n^2)$ |
| Complete Gaussian Elimination | $O(n^3)$ |
| Matrix storage | $O(n^2)$ |

For large systems, computational efficiency matters.

Quant researchers often use optimized numerical libraries instead of pure Python loops.

For repeated systems with the same coefficient matrix $A$ but different RHS vectors, an LU factorization can be especially useful.

We will study LU decomposition in the Matrix Decompositions lesson.

---

# 20. Common Mistakes and Pitfalls

| Mistake | Correct understanding |
|---|---|
| Forgetting to update RHS | Row operations must apply to the entire augmented row |
| Confusing forward elimination with back substitution | Forward elimination triangularizes; back substitution solves |
| Dividing by a zero pivot | Use row swapping or pivoting |
| Assuming a small pivot equals zero | Small non-zero pivots can cause instability |
| Confusing REF with RREF | RREF additionally has leading ones and zeros above pivots |
| Assuming every zero row means infinitely many solutions | Check consistency and free variables |
| Assuming singular matrix means no optimization solution | Singular convex problems can still have solutions |
| Explicitly computing an inverse unnecessarily | Prefer direct solvers |
| Ignoring floating-point precision | Use numerical diagnostics and appropriate tolerances |
| Treating in-sample fit as proof of alpha | Validate out-of-sample with realistic costs |

---

# 21. Practice Questions

Do not use the solutions until you have attempted these questions.

## A. Conceptual Questions

### Easy

1. What is the difference between a coefficient matrix and an augmented matrix?
2. Why are elementary row operations used in Gaussian Elimination?

### Medium

3. What is the difference between REF and RREF?
4. How do pivot columns help identify free variables?

### Hard

5. Can a consistent system have a zero row and still have a unique solution? Explain.
6. Why does partial pivoting not guarantee accurate results for an ill-conditioned matrix?

## B. Numerical Questions

1. Solve using Gaussian Elimination:

$$
\begin{aligned}
3x + y &= 11 \\
x + y &= 5
\end{aligned}
$$

2. Classify the following system:

$$
\left[
\begin{array}{cc|c}
1 & 2 & 4 \\
2 & 4 & 8
\end{array}
\right]
$$

3. Perform the first partial-pivoting operation:

$$
A =
\begin{bmatrix}
0 & 4 & 1 \\
3 & 2 & 5 \\
6 & 1 & 2
\end{bmatrix}
$$

Identify the pivot row and show the matrix after swapping.

## C. Coding Questions

### Coding 1
Implement a back-substitution function from scratch for an arbitrary upper triangular matrix with non-zero diagonal entries.

Expected input:

```python
U = [
    [2.0, 1.0, -1.0],
    [0.0, 3.0,  2.0],
    [0.0, 0.0,  4.0]
]

b = [5.0, 13.0, 8.0]
```

Expected output:

```text
[2.0, 3.0, 2.0]
```

### Coding 2
Implement partial pivoting for an arbitrary square matrix. Identify the largest absolute value in the first column and swap its row with the first row.

Expected input:

```python
A = [
    [0.0, 2.0],
    [5.0, 3.0]
]
```

Expected output:

```text
[[5.0, 3.0],
 [0.0, 2.0]]
```

---

# 22. Quant Researcher Interview Questions

Try answering these independently.

1. **[Medium — Bank QR]** Why is Gaussian Elimination generally preferred over explicitly computing the inverse of a matrix to solve $Ax = b$?
2. **[Medium — Quant Research]** What is the difference between REF and RREF?
3. **[Medium — QR / Research]** Under what conditions does a linear system have infinitely many solutions?
4. **[Hard — HFT / Numerical Research]** Why does partial pivoting improve numerical stability? Does it guarantee perfect numerical accuracy?
5. **[Hard — Hedge Fund QR]** What difficulties arise when a covariance matrix is singular in the Global Minimum Variance Portfolio problem?
6. **[Hard — Numerical Research]** Explain the difference between numerical stability and matrix conditioning.
7. **[Hard — Quant Developer]** Why might LU decomposition be more efficient than repeatedly performing Gaussian Elimination when solving systems with the same matrix and different RHS vectors?

---

# 23. Cheat Sheet — Formulas to Memorize

### Linear System

$$
\boxed{Ax = b}
$$

### Augmented Matrix

$$
[A \mid b]
$$

### Elimination Multiplier

$$
\boxed{
m = \frac{a_{ik}}{a_{kk}}
}
$$

### Elementary Row Operation

$$
\boxed{
R_i \rightarrow R_i - m R_k
}
$$

### Partial Pivoting

$$
\boxed{
p = \arg\max_{i=k,\ldots,n-1} |a_{ik}|
}
$$

### Back Substitution

$$
\boxed{
x_i =
\frac{
b_i - \displaystyle\sum_{j=i+1}^{n} u_{ij}x_j
}{
u_{ii}
}
}
$$

### Condition Number

$$
\boxed{
\kappa(A) = \|A\| \|A^{-1}\|
}
$$

for a nonsingular matrix.

### Portfolio Variance

$$
\boxed{
\sigma_p^2 = w^T \Sigma w
}
$$

### Unconstrained GMVP

$$
\boxed{
w^* =
\frac{\Sigma^{-1} \mathbf{1}}
{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
}
$$

when the inverse exists and the denominator is non-zero.

---

# 24. Three-Line Hinglish Revision

1. Linear system ko $Ax = b$ ke form mein likhte hain. Gaussian Elimination mein row operations se upper triangular matrix banate hain.
2. Partial pivoting mein current column ka largest absolute pivot select karte hain. Back substitution mein bottom row se unknowns calculate karte hain.
3. Quant Finance mein ye methods portfolio optimization, OLS regression, covariance analysis aur risk modelling mein use hote hain.

---

# 25. Lesson Completion Record

- **Lesson:** Linear Algebra CORE — Lesson 1
- **Status:** Completed
- **Final checkpoint:** 3/3

### Python practice completed
- Back substitution from scratch.
- Partial pivoting.
- Gaussian Elimination with partial pivoting.
- NumPy `np.linalg.solve()` verification.

### Important concepts to retain
- RHS must be updated during row operations.
- Small pivot does not mean zero pivot.
- Mathematical validity and numerical stability are different.
- Singular covariance matrices do not automatically make optimization impossible.
- Prefer direct numerical solvers over unnecessary explicit matrix inversion.

### Next lesson
**Linear Algebra — CORE Lesson 2: Row Echelon Form, RREF & Pivot Variables.**

We will build on these foundations rather than repeat the entire lesson.
Linear_Algebra_Lesson_1_Sys ... and_Gaussian_Elimination.md
Displaying Linear_Algebra_Lesson_1_Systems_and_Gaussian_Elimination.md.