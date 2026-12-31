# Linear Algebra — Lesson 7: Matrix Inverse

**Track:** CORE • Quantitative Finance Mathematics • Full-Detail Revision Notes

---

## 1. Why Does a Quant Researcher Need Matrix Inverses?

Matrix inverse is important because many quantitative finance problems involve solving systems of equations.

**Examples:**
* Linear regression and parameter estimation
* Portfolio optimization
* Covariance matrix calculations
* Risk models and factor models
* Numerical optimization
* Multivariate statistical models

Consider a portfolio with several assets. You may have a covariance matrix $\Sigma$, and you want to calculate portfolio weights that minimize variance.

The inverse of a covariance matrix appears in the theoretical solution. However, in actual numerical research, we often solve a linear system instead of explicitly calculating the inverse.

> **Central Idea:** Understand the inverse mathematically, but use numerical methods intelligently.

---

## 2. Intuition: What Is a Matrix Inverse?

### English Intuition
Suppose:

$$
5 \times 3 = 15
$$

To reverse the multiplication, divide by $5$:

$$
15 \times \frac{1}{5} = 3
$$

Here, $\frac{1}{5}$ is the multiplicative inverse of $5$. A matrix inverse performs a similar reversal, but for a matrix transformation.

### Hinglish Intuition
Maan lo tumhare paas ₹100 hain aur kisi ne amount ko $2$ se multiply kar diya. Ab original amount recover karne ke liye $2$ se divide karoge.

Matrix bhi vectors ko transform karti hai. Inverse matrix us transformation ko reverse karti hai.

> **Important:** Har matrix ka inverse exist nahi karta. Jaise zero ka reciprocal exist nahi karta, waise hi **singular matrix** ka inverse exist nahi karta.

---

## 3. Identity Matrix: The Matrix Equivalent of 1

For a $2 \times 2$ matrix:

$$
I = \begin{bmatrix} 1 & 0 \\\\ 0 & 1 \end{bmatrix}
$$

For a $3 \times 3$ matrix:

$$
I = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 1 & 0 \\\\ 0 & 0 & 1 \end{bmatrix}
$$

The identity matrix does not change a vector:

$$
Ix = x
$$

It behaves like the number $1$ in ordinary multiplication.

> **Do not confuse these two expressions:**
> * $AA^{-1} = I$ (always true for an invertible square matrix $A$)
> * $AA^T$ is a **Gram matrix**, not generally the identity matrix. $AA^T$ becomes the identity matrix only under appropriate orthonormality conditions.

---

## 4. Formal Definition of Matrix Inverse

For a square matrix $A$, its inverse is denoted by $A^{-1}$. It must satisfy:

$$
\boxed{AA^{-1} = A^{-1}A = I_n}
$$

Where:
* $A$: Original matrix
* $A^{-1}$: Inverse matrix
* $I_n$: Identity matrix of order $n$

If $A$ has an inverse, it is called **invertible** or **non-singular**. If it has no inverse, it is called **singular**.

### Visual: Forward and Reverse Transformation

$$
\text{Original vector } x \xrightarrow{\text{Apply } A} b = Ax \xrightarrow{\text{Apply } A^{-1}} A^{-1}b = x \text{ (Recovered vector)}
$$

The inverse reverses the original transformation when the matrix is invertible.

---

## 5. When Does an Inverse Exist?

For an $n \times n$ square matrix, these conditions are equivalent:

$$
\boxed{
\begin{aligned}
A^{-1}\text{ exists} &\iff \det(A) \neq 0 \\\\
&\iff \text{rank}(A) = n \\\\
&\iff \text{columns are linearly independent} \\\\
&\iff \text{rows are linearly independent}
\end{aligned}
}
$$

### Condition Breakdown

1. **Condition 1 — Square Matrix:** A conventional two-sided inverse requires a square matrix. A rectangular matrix may have a left or right inverse under special conditions, but not an ordinary two-sided inverse.
2. **Condition 2 — Nonzero Determinant:** If $\det(A) = 0$, the matrix is singular.
3. **Condition 3 — Full Rank:** For an $n \times n$ matrix, full rank means $\text{rank}(A) = n$.
4. **Condition 4 — Linear Independence:** No row or column can be expressed as a linear combination of the others.

### Worked Example: Singular Matrix

$$
B = \begin{bmatrix} 2 & 4 \\\\ 3 & 6 \end{bmatrix}
$$

Its second column is double the first ($C_2 = 2C_1$), so the columns are linearly dependent:
* **Determinant:** $\det(B) = 2(6) - 4(3) = 0$
* **Rank:** $\text{rank}(B) = 1 < 2$
* **Nullity:** $\text{nullity}(B) = 2 - 1 = 1$

**Conclusion:**

$$
\boxed{B^{-1}\text{ does not exist}}
$$

**Hinglish:** Dono columns same direction mein hain. Matrix ek independent direction ki information hi carry kar rahi hai. Transformation information collapse kar deta hai; usse uniquely reverse nahi kar sakte.

---

## 6. Deriving the $2 \times 2$ Inverse Formula

Let:

$$
A = \begin{bmatrix} a & b \\\\ c & d \end{bmatrix}, \quad A^{-1} = \begin{bmatrix} p & q \\\\ r & s \end{bmatrix}
$$

By definition, $AA^{-1} = I$:

$$
\begin{bmatrix} a & b \\\\ c & d \end{bmatrix} \begin{bmatrix} p & q \\\\ r & s \end{bmatrix} = \begin{bmatrix} 1 & 0 \\\\ 0 & 1 \end{bmatrix}
$$

This gives four linear equations:

$$
ap + br = 1, \quad aq + bs = 0, \quad cp + dr = 0, \quad cq + ds = 1
$$

Solving these equations yields:

$$
p = \frac{d}{ad - bc}, \quad q = \frac{-b}{ad - bc}, \quad r = \frac{-c}{ad - bc}, \quad s = \frac{a}{ad - bc}
$$

### Important Formula

$$
\boxed{
A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\\\ -c & a \end{bmatrix}
}
$$

Where $\det(A) = ad - bc$. This formula is valid only when $ad - bc \neq 0$.

### Worked Numerical Example

Given:

$$
A = \begin{bmatrix} 4 & 2 \\\\ 1 & 2 \end{bmatrix}
$$

1. **Calculate determinant:**

$$
\det(A) = 4(2) - 2(1) = 6
$$

2. **Apply formula:**

$$
A^{-1} = \frac{1}{6} \begin{bmatrix} 2 & -2 \\\\ -1 & 4 \end{bmatrix}
$$

3. **Final answer:**

$$
\boxed{
A^{-1} = \begin{bmatrix} 0.3333 & -0.3333 \\\\ -0.1667 & 0.6667 \end{bmatrix}
}
$$

4. **Verify:**

$$
AA^{-1} = \begin{bmatrix} 1 & 0 \\\\ 0 & 1 \end{bmatrix} = I
$$

---

## 7. Gauss–Jordan Method for Finding an Inverse

The $2 \times 2$ formula is not a general method for larger matrices. **Gauss–Jordan elimination** works for any invertible square matrix.

### Core Idea
Create an augmented matrix $[A \mid I]$ and use elementary row operations to convert the left side into the identity matrix:

$$
\boxed{[A \mid I] \longrightarrow [I \mid A^{-1}]}
$$

The right side becomes the inverse $A^{-1}$.

### Worked Example

Given:

$$
A = \begin{bmatrix} 2 & 1 \\\\ 1 & 3 \end{bmatrix}
$$

1. **Form augmented matrix:**

$$
\left[\begin{array}{cc|cc} 2 & 1 & 1 & 0 \\\\ 1 & 3 & 0 & 1 \end{array}\right]
$$

2. **Swap rows ($R_1 \leftrightarrow R_2$):**

$$
\left[\begin{array}{cc|cc} 1 & 3 & 0 & 1 \\\\ 2 & 1 & 1 & 0 \end{array}\right]
$$

3. **Eliminate first entry in row 2 ($R_2 \rightarrow R_2 - 2R_1$):**

$$
\left[\begin{array}{cc|cc} 1 & 3 & 0 & 1 \\\\ 0 & -5 & 1 & -2 \end{array}\right]
$$

4. **Normalize second pivot ($R_2 \rightarrow -\frac{1}{5}R_2$):**

$$
\left[\begin{array}{cc|cc} 1 & 3 & 0 & 1 \\\\ 0 & 1 & -\frac{1}{5} & \frac{2}{5} \end{array}\right]
$$

5. **Eliminate $3$ above second pivot ($R_1 \rightarrow R_1 - 3R_2$):**

$$
\left[\begin{array}{cc|cc} 1 & 0 & \frac{3}{5} & -\frac{1}{5} \\\\ 0 & 1 & -\frac{1}{5} & \frac{2}{5} \end{array}\right]
$$

Therefore:

$$
\boxed{
A^{-1} = \begin{bmatrix} 0.6 & -0.2 \\\\ -0.2 & 0.4 \end{bmatrix}
}
$$

> If the left side cannot be reduced to the identity because there is no pivot in a required column, the matrix is **singular**.

---

## 8. Python Implementation from Scratch

### A. Implement the $2 \times 2$ Inverse

```python
def inverse_2x2(A):
    # Calculate determinant
    det = (A[0][0] * A[1][1]) - (A[0][1] * A[1][0])

    # Check singularity
    if det == 0:
        raise ValueError("Determinant is zero")

    # Apply inverse formula
    result = [
        [A[1][1] / det, -A[0][1] / det],
        [-A[1][0] / det, A[0][0] / det]
    ]

    return result


A = [
    [4, 2],
    [1, 2]
]

print(inverse_2x2(A))
```

**Expected Output:**
```text
[[0.3333333333333333, -0.3333333333333333],
 [-0.16666666666666666, 0.6666666666666666]]
```

* **Complexity:** $O(1)$ time and $O(1)$ additional space for a fixed $2 \times 2$ matrix.

---

### B. General Inverse Using Gauss–Jordan Elimination

```python
def matrix_inverse(A, tol=1e-12):
    n = len(A)

    # Check square matrix
    if any(len(row) != n for row in A):
        raise ValueError("Matrix must be square")

    # Build augmented matrix [A | I]
    aug = []
    for i in range(n):
        identity_row = [1.0 if i == j else 0.0 for j in range(n)]
        aug.append([float(x) for x in A[i]] + identity_row)

    # Gauss-Jordan elimination
    for col in range(n):
        # Partial pivoting
        pivot_row = max(range(col, n), key=lambda r: abs(aug[r][col]))

        if abs(aug[pivot_row][col]) < tol:
            raise ValueError("Matrix is singular or nearly singular")

        # Swap rows
        aug[col], aug[pivot_row] = aug[pivot_row], aug[col]

        # Normalize pivot row
        pivot = aug[col][col]
        for j in range(2 * n):
            aug[col][j] /= pivot

        # Eliminate other rows
        for r in range(n):
            if r != col:
                factor = aug[r][col]
                for j in range(2 * n):
                    aug[r][j] -= factor * aug[col][j]

    # Extract inverse
    return [row[n:] for row in aug]
```

* **Complexity:** $O(n^3)$ time and $O(n^2)$ additional space.
* **Why partial pivoting?** We choose the largest absolute available pivot in the current column.
  * **Hinglish:** Agar possible pivots mein se largest magnitude choose karenge, toh unnecessarily tiny pivot se divide karne ka risk kam hoga. This generally improves numerical stability.
* **Limitation:** The fixed absolute tolerance $10^{-12}$ is not scale-invariant. Production code should consider matrix scale, conditioning, and numerical diagnostics.

---

## 9. NumPy Implementation

For practical quantitative research, NumPy provides optimized numerical linear algebra routines.

```python
import numpy as np

A = np.array([
    [4, 2, 1],
    [1, 3, 2],
    [2, 1, 5]
])

# Calculate inverse
A_inv = np.linalg.inv(A)

# Verify inverse
I = A @ A_inv

# Check numerical equality
verification = np.allclose(I, np.eye(3))

# Calculate condition number
cond = np.linalg.cond(A)

print("Inverse:\n", A_inv)
print("Identity verification:", verification)
print("Condition number:", cond)
```

**Actual Output Notes:**
* Condition number: $\kappa(A) = 3.572530749445932$
* Identity verification returns `True` (numerically equal to $I_3$, up to floating-point precision).

### Important NumPy Functions

| Function | Purpose |
| :--- | :--- |
| `np.linalg.inv(A)` | Calculate inverse |
| `np.linalg.det(A)` | Calculate determinant |
| `np.linalg.matrix_rank(A)` | Calculate numerical rank |
| `np.linalg.solve(A, b)` | Solve linear system $Ax = b$ |
| `np.linalg.cond(A)` | Calculate condition number |
| `np.allclose(A, B)` | Compare arrays approximately |

---

## 10. Why `np.linalg.solve()` Is Usually Preferred

Suppose we want to solve:

$$
Ax = b
$$

Mathematically, $x = A^{-1}b$. You might write:

```python
x = np.linalg.inv(A) @ b
```

However, numerical research generally prefers:

```python
x = np.linalg.solve(A, b)
```

### Why?
`np.linalg.solve()` directly solves the system using numerical factorization methods (typically **LU factorization** for a general dense square system), avoiding the computation of the entire inverse matrix when you only need the solution vector $x$.

| Method | What It Does |
| :--- | :--- |
| `inv(A) @ b` | Calculates full inverse, then multiplies |
| `solve(A, b)` | Solves the linear system directly via factorization |

> **Interview Answer:** For solving $Ax = b$, prefer `np.linalg.solve()` because it avoids explicitly forming the inverse and is generally more efficient and numerically reliable. *(Note: `solve()` does not eliminate the inherent sensitivity of an ill-conditioned system).*

---

## 11. Numerical Stability and Condition Number

A matrix can be mathematically invertible ($\det(A) \neq 0$) yet numerically dangerous.

### Condition Number Definition

$$
\boxed{\kappa(A) = \|A\| \|A^{-1}\|}
$$

For the default $2$-norm, it is the ratio of the largest to smallest singular value for a nonsingular matrix:

$$
\kappa_2(A) = \frac{\sigma_{\max}}{\sigma_{\min}}
$$

| Condition Number $\kappa(A)$ | Interpretation |
| :--- | :--- |
| Close to $1$ | **Well-conditioned** (stable) |
| Large | **Ill-conditioned** (sensitive to noise) |
| $\infty$ | **Singular** (non-invertible) |

### Important Distinction: Determinant vs. Condition Number
A small determinant alone does **not** prove ill-conditioning. For example:

$$
A = \begin{bmatrix} 10^{-6} & 0 \\\\ 0 & 10^{-6} \end{bmatrix}
$$

* **Determinant:** $\det(A) = 10^{-12}$ (very small)
* **Condition Number:** $\kappa_2(A) = 1$ (perfectly conditioned in the relative-sensitivity sense)

**Hinglish:** Determinant matrix ke overall volume scaling se bhi affected hota hai. Condition number batata hai ki different directions mein stretching kitni unequal hai. Numerical stability samajhne ke liye condition number zyada useful hai.

### Quant Finance Example
Suppose you estimate a covariance matrix:

$$
\Sigma = \begin{bmatrix} \sigma_1^2 & \text{Cov}(1, 2) \\\\ \text{Cov}(1, 2) & \sigma_2^2 \end{bmatrix}
$$

If the assets are highly correlated, $\Sigma$ can become nearly singular. A small change in estimated covariance can produce a massive swing in $\Sigma^{-1}$ and portfolio weights. That is why covariance estimation, shrinkage, regularization, and stability checks matter.

---

## 12. Quant Finance Applications

### A. Linear Regression (OLS)
The Ordinary Least Squares (OLS) estimator is theoretically written as:

$$
\boxed{\hat{\beta} = (X^T X)^{-1} X^T y}
$$

Where:
* $X$: Feature/design matrix
* $y$: Target variable
* $\hat{\beta}$: Estimated regression coefficients

The inverse exists when $X$ has **full column rank**. In practice, use QR/SVD-based least squares:

```python
beta = np.linalg.lstsq(X, y, rcond=None)[0]
```

> **Numerical Warning:** Forming the normal equations squares the $2$-norm condition number:
>
> $$
> \kappa_2(X^T X) = \kappa_2(X)^2
> $$
>
> A manageable conditioning problem in $X$ can become severely ill-conditioned in $X^T X$.

---

### B. Global Minimum Variance Portfolio (GMVP)
The unconstrained, fully invested GMVP solution is:

$$
\boxed{
w^* = \frac{\Sigma^{-1} \mathbf{1}}{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
}
$$

Where:
* $\Sigma$: Covariance matrix
* $\mathbf{1}$: Vector of ones
* $w^*$: Optimal portfolio weights

Instead of explicitly calculating $\Sigma^{-1}$, solve $\Sigma z = \mathbf{1}$ and normalize $w = \frac{z}{\mathbf{1}^T z}$:

```python
import numpy as np

Sigma = np.array([
    [0.09, 0.02],
    [0.02, 0.04]
])

ones = np.ones(2)

z = np.linalg.solve(Sigma, ones)
weights = z / np.sum(z)

print(weights)
```

**Expected Output:**
```text
[0.22222222 0.77777778]
```

*(Note: Real portfolio construction must additionally consider estimation error, short-sale constraints, transaction costs, turnover, and liquidity).*

---

### C. Factor Models
A factor covariance model can be written as:

$$
\Sigma = B F B^T + D
$$

Where:
* $B$: Asset factor exposures
* $F$: Factor covariance matrix
* $D$: Idiosyncratic covariance matrix

Linear algebra tools, including inverses (such as the Woodbury matrix identity) and decompositions, help calculate risk and solve large-scale portfolio problems efficiently.

---

## 13. Common Mistakes and Research Pitfalls

1. Assuming every square matrix has an inverse.
2. Confusing $AA^{-1} = I$ with $AA^T = I$.
3. Treating determinant zero as a very large inverse instead of no inverse.
4. Assuming a nonzero determinant guarantees numerical stability.
5. Using explicit inverse multiplication (`inv(A) @ b`) when `solve(A, b)` is appropriate.
6. Ignoring floating-point rounding errors.
7. Using an arbitrary absolute tolerance without considering matrix scale.
8. Ignoring covariance estimation error.
9. Assuming a mathematically optimal portfolio is automatically tradable.
10. Ignoring constraints and transaction costs.

---

## 14. Practice and Interview Revision

### Conceptual Interview Questions

| # | Question | Difficulty |
| :- | :--- | :--- |
| 1 | Explain why a square matrix with linearly dependent columns cannot have an inverse. | Medium |
| 2 | Prove that a matrix is invertible if and only if its determinant is nonzero. | Hard |
| 3 | Why is `np.linalg.solve()` preferred over explicit inverse multiplication? | Medium |
| 4 | Can a matrix be invertible but ill-conditioned? Explain. | Hard |
| 5 | Why can multicollinearity make OLS estimation unstable? | Hard |
| 6 | Explain the role of the inverse covariance matrix in GMVP. | Hard |
| 7 | Explain to a Portfolio Manager why unstable covariance estimates can produce unstable weights. | Hard |

### Additional Numerical Revision

1. Calculate the inverse of:

$$
\begin{bmatrix} 3 & 1 \\\\ 2 & 1 \end{bmatrix}
$$

2. Determine whether this matrix is invertible:

$$
\begin{bmatrix} 1 & 2 \\\\ 2 & 4 \end{bmatrix}
$$

3. Solve using `np.linalg.solve()`:

$$
\begin{aligned}
3x + y &= 10 \\\\
x + 2y &= 8
\end{aligned}
$$

### Coding Revision

1. Implement a general matrix inverse using Gauss–Jordan elimination and partial pivoting.
2. Compare `np.linalg.solve(A, b)` against `np.linalg.inv(A) @ b` for a well-conditioned and an ill-conditioned matrix. Compare the residuals and discuss numerical sensitivity. *(Do not treat a small residual alone as proof that the problem is well-conditioned).*

---

## 15. Lesson 7 Cheat Sheet

| Concept | Formula / Takeaway |
| :--- | :--- |
| **Inverse Definition** | $AA^{-1} = A^{-1}A = I$ |
| **Determinant ($2 \times 2$)** | $\det(A) = ad - bc$ |
| **Inverse Exists** | Square + full rank ($\text{rank}(A) = n$) |
| **Singular Matrix** | $\det(A) = 0$ (no inverse) |
| **$2 \times 2$ Inverse** | $\frac{1}{ad - bc} \begin{bmatrix} d & -b \\\\ -c & a \end{bmatrix}$ |
| **Gauss–Jordan Method** | $[A \mid I] \longrightarrow [I \mid A^{-1}]$ |
| **Condition Number** | $\kappa(A) = \|A\| \|A^{-1}\|$ |
| **Solve Linear System** | `np.linalg.solve(A, b)` |
| **Numerical Verification** | `np.allclose(A @ A_inv, I)` |
| **Numerical Rank** | `np.linalg.matrix_rank(A)` |

### Three-Line Hinglish Revision
1. Matrix inverse transformation ko reverse karta hai; $AA^{-1} = I$ hona chahiye.
2. Square matrix ka inverse tabhi exist karta hai jab determinant nonzero aur rank full ho.
3. Quant research mein inverse samajhna zaroori hai, lekin systems solve karne ke liye generally `np.linalg.solve()` prefer karo; numerical stability ke liye condition number check karo.
