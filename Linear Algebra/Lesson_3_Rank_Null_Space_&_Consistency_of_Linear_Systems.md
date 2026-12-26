# Linear Algebra — Lesson 3
## Rank, Null Space & Consistency of Linear Systems

- **Course:** Linear Algebra  
- **Lesson:** 03  
- **Priority:** CORE  
- **Level:** Beginner $\rightarrow$ Quant Researcher  
- **Estimated study time:** 3–4 hours  
- **Prerequisites:** Systems of Linear Equations, Gaussian Elimination, REF, RREF, Pivot Variables  

---

## 1. Why Does This Topic Matter?

In Quantitative Research, we frequently work with matrices containing financial or statistical information.

**Examples:**
- Regression design matrices
- Covariance matrices
- Factor models
- Portfolio constraints
- Risk models
- Optimization problems
- Machine learning feature matrices

We need to answer several important questions:
- Does a matrix contain independent information?
- Are some columns redundant?
- Can a system of equations be solved?
- Does a system have one solution or infinitely many?
- Can regression coefficients be uniquely identified?
- Why can a covariance matrix be singular?

Three mathematical concepts help us answer these questions:
1. **Rank**
2. **Null Space**
3. **Consistency**

---

# PART 1 — RANK OF A MATRIX

## 2. Intuition: What Is Rank?

Imagine a cricket team tracking three statistics:
- Runs scored
- Balls faced
- Strike rate

Suppose the third column is calculated entirely from the first two:

$$
\text{StrikeRate} = \frac{\text{Runs}}{\text{Balls}} \times 100
$$

The third column may contain useful information for presentation, but it does not add an independent dimension of information if it is an exact deterministic function of the other columns.

This is the intuition behind **rank**.

- **English:** Rank measures the number of linearly independent rows or columns in a matrix.
- **Hinglish:** Matrix mein kitni independent information hai, rank uska measure hai. Jo column already doosre columns se ban sakta hai, woh new independent information add nahi karta.

---

## 3. Formal Definition of Rank

For a matrix $A$:

$$
\boxed{\text{rank}(A) = \text{Maximum number of linearly independent columns}}
$$

Equivalently:

$$
\boxed{\text{rank}(A) = \text{Maximum number of linearly independent rows}}
$$

An important property is:

$$
\text{rank}(A) = \text{rank}(A^T)
$$

Rank is also equal to the **number of pivots** in REF or RREF.

### Example 1: Calculate Rank

Consider:

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{bmatrix}
$$

Notice:

$$
R_2 = 2R_1
$$

$$
R_3 = 3R_1
$$

All three rows are multiples of the first row. Therefore, only one row is linearly independent.

Using Gaussian elimination on:

$$
\begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{bmatrix}
$$

Apply row operations:

$$
R_2 \rightarrow R_2 - 2R_1
$$

$$
R_3 \rightarrow R_3 - 3R_1
$$

We obtain:

$$
\begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}
$$

There is one pivot. Therefore:

$$
\boxed{\text{rank}(A) = 1}
$$

### Important Properties of Rank

For an $m \times n$ matrix:

$$
\boxed{0 \leq \text{rank}(A) \leq \min(m, n)}
$$

Other important properties:
- Rank of a zero matrix is zero.
- Rank of an identity matrix $I_n$ is $n$.
- Rank of a full-rank square matrix is $n$.
- Elementary row operations do not change rank.
- Row rank equals column rank.
- A square matrix is invertible if and only if its rank equals its dimension.

### Full Rank

For an $m \times n$ matrix:
- **Full column rank:**

$$
\text{rank}(A) = n
$$

  All columns are linearly independent.

- **Full row rank:**

$$
\text{rank}(A) = m
$$

  All rows are linearly independent.

- **Full rank for a square matrix:**

$$
\text{rank}(A) = n = m
$$

  The matrix is invertible.

---

# PART 2 — NULL SPACE

## 4. Intuition: What Is Null Space?

Consider the homogeneous equation:

$$
Ax = \mathbf{0}
$$

We want to find every possible vector $x$ that produces the zero vector after multiplication by $A$.
- Some matrices allow only $x = \mathbf{0}$.
- Other matrices allow infinitely many non-zero vectors as well.

The collection of all vectors satisfying $Ax = \mathbf{0}$ is called the **Null Space**.

---

## 5. Formal Definition

For a matrix $A$:

$$
\boxed{N(A) = \{ x : Ax = \mathbf{0} \}}
$$

The null space is also called the **kernel** of the matrix. It is a vector subspace, which means:
- The zero vector belongs to the null space.
- The sum of two null-space vectors is also in the null space.
- Any scalar multiple of a null-space vector is also in the null space.

---

## 6. Worked Example: Find Null Space

Consider:

$$
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}
$$

We need to solve:

$$
Ax = \mathbf{0}
$$

Let:

$$
x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}
$$

Then:

$$
\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
$$

This gives:

$$
x_1 + 2x_2 = 0
$$

$$
2x_1 + 4x_2 = 0
$$

The second equation is twice the first. Therefore, only one independent equation exists.

Let the free variable be:

$$
x_2 = t
$$

Then:

$$
x_1 = -2t
$$

Thus:

$$
x = \begin{bmatrix} -2t \\ t \end{bmatrix}
$$

Taking $t$ common:

$$
x = t \begin{bmatrix} -2 \\ 1 \end{bmatrix}
$$

Therefore:

$$
\boxed{N(A) = \text{span}\left( \begin{bmatrix} -2 \\ 1 \end{bmatrix} \right)}
$$

The vector $\begin{bmatrix} -2 \\ 1 \end{bmatrix}$ is a basis vector for the null space.

### Interpretation

Every scalar multiple of this vector belongs to the null space. For example:
- $t = 1 \Rightarrow (-2, 1)$
- $t = 2 \Rightarrow (-4, 2)$
- $t = -1 \Rightarrow (2, -1)$

All satisfy $Ax = \mathbf{0}$.

---

# PART 3 — RANK-NULLITY THEOREM

## 7. The Most Important Formula

The **Rank–Nullity Theorem** connects the rank and nullity of a matrix.

For any matrix $A$ with $n$ columns:

$$
\boxed{\text{rank}(A) + \text{nullity}(A) = n}
$$

Where:
- **Rank** = number of pivot columns.
- **Nullity** = dimension of null space.
- **$n$** = total number of columns.

Therefore:

$$
\boxed{\text{nullity}(A) = n - \text{rank}(A)}
$$

Also:

$$
\boxed{\text{Number of free variables} = \text{Nullity}}
$$

### Visual Example

Suppose a matrix has five columns and rank three:

$$
n = 5, \qquad \text{rank} = 3
$$

Therefore:

$$
\text{nullity} = 5 - 3 = 2
$$

| Column | Status |
| :--- | :--- |
| Column 1 | Pivot |
| Column 2 | Pivot |
| Column 3 | Free |
| Column 4 | Pivot |
| Column 5 | Free |

- 3 pivot columns
- 2 free columns
- 2 free variables
- $\text{Nullity} = 2$

$$
3 + 2 = 5
$$

### Example 2: Calculate Rank and Nullity

Consider:

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \end{bmatrix}
$$

This matrix has:

$$
m = 2, \qquad n = 3
$$

The two rows are independent, so:

$$
\text{rank}(A) = 2
$$

Using Rank–Nullity:

$$
2 + \text{nullity} = 3
$$

$$
\boxed{\text{nullity} = 1}
$$

Find the null space ($Ax = \mathbf{0}$):

$$
x_1 + 2x_2 + 3x_3 = 0
$$

$$
x_2 + 4x_3 = 0
$$

Let:

$$
x_3 = t
$$

Then:

$$
x_2 = -4t
$$

Substitute into the first equation:

$$
x_1 + 2(-4t) + 3t = 0
$$

$$
x_1 = 5t
$$

Therefore:

$$
x = t \begin{bmatrix} 5 \\ -4 \\ 1 \end{bmatrix}
$$

Hence:

$$
\boxed{N(A) = \text{span}\left( \begin{bmatrix} 5 \\ -4 \\ 1 \end{bmatrix} \right)}
$$

---

# PART 4 — CONSISTENCY OF LINEAR SYSTEMS

## 8. What Does Consistency Mean?

Consider:

$$
Ax = b
$$

- A system is called **consistent** if at least one solution exists.
- It is **inconsistent** if no solution exists.

There are three possibilities:
1. Exactly one solution.
2. Infinitely many solutions.
3. No solution.

---

## 9. Rank Condition for Consistency

The most important consistency theorem is:

$$
\boxed{Ax = b \text{ is consistent} \iff \text{rank}(A) = \text{rank}([A \mid b])}
$$

Where:
- $A$ is the coefficient matrix.
- $[A \mid b]$ is the augmented matrix.

### Case 1: Consistent System

Consider:

$$
x + 2y = 3
$$

$$
2x + 4y = 6
$$

Augmented matrix:

$$
\left[\begin{array}{cc|c} 1 & 2 & 3 \\ 2 & 4 & 6 \end{array}\right]
$$

Perform $R_2 \rightarrow R_2 - 2R_1$:

$$
\left[\begin{array}{cc|c} 1 & 2 & 3 \\ 0 & 0 & 0 \end{array}\right]
$$

Therefore:

$$
\text{rank}(A) = 1
$$

$$
\text{rank}([A \mid b]) = 1
$$

Both ranks are equal, so the system is consistent. There are two variables and one pivot:

$$
\text{nullity} = 2 - 1 = 1
$$

Let $y = t$, then $x = 3 - 2t$. Therefore, **infinitely many solutions** exist.

### Case 2: Inconsistent System

Consider:

$$
x + 2y = 4
$$

$$
2x + 4y = 9
$$

Augmented matrix:

$$
\left[\begin{array}{cc|c} 1 & 2 & 4 \\ 2 & 4 & 9 \end{array}\right]
$$

Perform $R_2 \rightarrow R_2 - 2R_1$:

$$
\left[\begin{array}{cc|c} 1 & 2 & 4 \\ 0 & 0 & 1 \end{array}\right]
$$

The second row implies:

$$
0x + 0y = 1
$$

This is impossible. Therefore:

$$
\text{rank}(A) = 1
$$

$$
\text{rank}([A \mid b]) = 2
$$

Since the ranks differ:

$$
\boxed{\text{System is inconsistent}}
$$

There is **no solution**.

---

## 10. Complete Decision Framework

For a system with $n$ variables:

| Condition | Result |
| :--- | :--- |
| $\text{rank}(A) \neq \text{rank}([A \mid b])$ | No solution |
| Equal ranks and $\text{rank} = n$ | Unique solution |
| Equal ranks and $\text{rank} < n$ | Infinitely many solutions |

This is one of the most useful frameworks in Linear Algebra.

---

# PART 5 — HOMOGENEOUS SYSTEMS

## 11. What Is a Homogeneous System?

A homogeneous system has the form:

$$
\boxed{Ax = \mathbf{0}}
$$

It always has at least one solution:

$$
x = \mathbf{0}
$$

This is called the **trivial solution**. There are two possibilities:

### Case 1: Only the Trivial Solution

If:

$$
\text{rank}(A) = n
$$

Then:

$$
\text{nullity} = 0
$$

There are no free variables. The only solution is:

$$
x = \mathbf{0}
$$

### Case 2: Infinitely Many Solutions

If:

$$
\text{rank}(A) < n
$$

Then:

$$
\text{nullity} > 0
$$

There is at least one free variable, so infinitely many solutions exist.

> **Important distinction:** The null space is never empty because it always contains the zero vector. When we say a homogeneous system has only the zero solution, we mean that the zero vector is its *only* solution.

---

# PART 6 — FULL COLUMN RANK VS FULL ROW RANK

## 12. Why Matrix Dimensions Matter

Consider:

$$
A \in \mathbb{R}^{100 \times 5}
$$

Suppose:

$$
\text{rank}(A) = 5
$$

Then:

$$
\text{nullity} = 5 - 5 = 0
$$

Therefore:
- All five columns are independent.
- A homogeneous system $Ax = \mathbf{0}$ has only the zero solution.
- The matrix has **full column rank**.

**Can $Ax = b$ have a solution for every possible $b \in \mathbb{R}^{100}$?**

No. Why? The column space of $A$ has dimension $5$, whereas the output space has dimension $100$. Only those $b$ vectors lying in the column space are reachable. However, because the columns are independent, **whenever a solution exists, it is unique**.

### Three Important Examples

| Matrix | Rank | Full column rank? | Full row rank? |
| :--- | :--- | :--- | :--- |
| $100 \times 5$ | $5$ | Yes | No |
| $5 \times 100$ | $5$ | No | Yes |
| $5 \times 5$ | $5$ | Yes | Yes |

**Remember:**
- **Full column rank** guarantees uniqueness whenever a solution exists.
- **Full row rank** guarantees every possible right-hand side is reachable.
- A **square full-rank matrix** has both properties and is invertible.

---

# PART 7 — QUANT FINANCE APPLICATIONS

## 13. Application 1: Regression and Perfect Multicollinearity

Suppose a regression model has:

$$
y = X\beta + \epsilon
$$

Where:
- $y$ = target variable
- $X$ = feature/design matrix
- $\beta$ = regression coefficients
- $\epsilon$ = error term

Suppose:

$$
X_2 = X_1
$$

Two columns are exact duplicates. Then:

$$
y = \beta_1 X_1 + \beta_2 X_2 + \cdots + \epsilon
$$

Since $X_2 = X_1$:

$$
y = (\beta_1 + \beta_2)X_1 + \cdots + \epsilon
$$

The model can identify the combined contribution, but cannot uniquely identify both coefficients separately. This is called **perfect multicollinearity**.

**Consequences:**
- The design matrix is rank deficient.
- The nullity is positive.
- Individual coefficients are not uniquely identifiable.
- The matrix $X^T X$ is singular.
- The standard inverse-based OLS formula cannot be directly used.

> **Important distinction:** The model may still generate predictions even when the individual coefficients are not uniquely identified. Predictions and coefficient identification are different questions.

---

## 14. Application 2: Covariance Matrix and Portfolio Optimization

In portfolio theory, the covariance matrix is:

$$
\Sigma = \begin{bmatrix} \sigma_1^2 & \sigma_{12} \\ \sigma_{21} & \sigma_2^2 \end{bmatrix}
$$

For $n$ assets:

$$
\Sigma \in \mathbb{R}^{n \times n}
$$

The global minimum variance portfolio (GMVP) is:

$$
\min_w w^T \Sigma w
$$

subject to:

$$
\mathbf{1}^T w = 1
$$

The closed-form solution commonly uses:

$$
w^* = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T \Sigma^{-1}\mathbf{1}}
$$

But this formula requires an invertible covariance matrix. If:

$$
\text{rank}(\Sigma) < n
$$

then the covariance matrix is singular, and the inverse does not exist.

**Does this mean portfolio optimization is impossible?**

No. The optimization problem can still have a solution because a covariance matrix is positive semidefinite and the quadratic objective remains convex.

**Possible approaches include:**
- Direct constrained optimization.
- Quadratic programming.
- Appropriate covariance regularization (e.g., shrinkage).
- Factor-model representations.

However, a singular covariance matrix does not automatically guarantee a unique optimum.

---

## 15. Application 3: Portfolio Constraints and Feasible Directions

Suppose portfolio weights must satisfy:

$$
w_1 + w_2 + w_3 = 1
$$

A change in weights must preserve the budget constraint:

$$
\Delta w_1 + \Delta w_2 + \Delta w_3 = 0
$$

This can be represented as:

$$
\begin{bmatrix} 1 & 1 & 1 \end{bmatrix} \Delta w = 0
$$

This is a **null-space problem**. For example:

$$
\Delta w = \begin{bmatrix} 1 \\ -1 \\ 0 \end{bmatrix}
$$

satisfies the constraint. It means we can increase the first asset's weight and decrease the second asset's weight by the same amount.

The null space describes **feasible directions** that preserve the equality constraint. This connection becomes useful in constrained portfolio optimization and KKT theory.

---

# PART 8 — PYTHON IMPLEMENTATION

## 16. Implementation 1: Calculate Rank From Scratch

We can calculate rank by counting pivots after Gaussian elimination.

```python
import numpy as np

def calculate_rank(A, tol=1e-10):
    A = np.array(A, dtype=float)
    rows, cols = A.shape

    rank = 0
    pivot_row = 0

    for col in range(cols):
        if pivot_row >= rows:
            break

        # Find the row with the largest absolute pivot
        max_row = pivot_row + np.argmax(
            np.abs(A[pivot_row:, col])
        )

        # Skip the column if the pivot is numerically zero
        if abs(A[max_row, col]) < tol:
            continue

        # Swap rows
        A[[pivot_row, max_row]] = A[[max_row, pivot_row]]

        # Eliminate entries below pivot
        for r in range(pivot_row + 1, rows):
            factor = A[r, col] / A[pivot_row, col]
            A[r] = A[r] - factor * A[pivot_row]

        rank += 1
        pivot_row += 1

    return rank


A = [
    [1, 2, 3],
    [2, 4, 6],
    [0, 1, 1]
]

rank = calculate_rank(A)
print("Rank:", rank)

n = len(A[0])
nullity = n - rank
print("Nullity:", nullity)
```

**Expected output:**

```text
Rank: 2
Nullity: 1
```

### Explanation
- `pivot_row` tracks the current pivot position.
- `col` scans through the columns.
- `np.argmax()` selects the row with the largest absolute candidate pivot.
- Row swapping implements partial pivoting.
- Elimination creates zeros below each pivot.
- Every successful pivot increases `rank` by one.

**Complexity:** For a dense $m \times n$ matrix, this implementation has approximately $O(mn\min(m,n))$ computational complexity.

> **Note:** This is an educational implementation, not a production-grade numerical linear algebra library. Limitations include fixed tolerance, no complete consistency classification, floating-point round-off effects, and no advanced rank-revealing factorization.

---

## 17. Implementation 2: NumPy Rank and Nullity

```python
import numpy as np

A = np.array([
    [1, 2, 3],
    [2, 4, 6],
    [0, 1, 1]
])

rank = np.linalg.matrix_rank(A)
n = A.shape[1]
nullity = n - rank

print("Rank:", rank)
print("Number of columns:", n)
print("Nullity:", nullity)
print("Rank-Nullity verified:", rank + nullity == n)
```

**Expected output:**

```text
Rank: 2
Number of columns: 3
Nullity: 1
Rank-Nullity verified: True
```

### Important: Numerical Rank
NumPy uses singular values (SVD) and a tolerance to estimate numerical rank. A matrix can be mathematically full rank but numerically close to rank deficient. Therefore, rank estimation can depend on tolerance—which is critical when working with highly correlated financial features and covariance matrices.

---

## 18. Implementation 3: SymPy RREF and Null Space

SymPy provides exact symbolic matrix operations.

```python
import sympy as sp

A = sp.Matrix([
    [1, 1, 1],
    [0, 1, 2]
])

# Calculate RREF and pivot columns
rref_matrix, pivots = A.rref()

print("RREF:")
sp.pprint(rref_matrix)

print("Pivot columns:", pivots)

# Calculate rank
rank = len(pivots)
print("Rank:", rank)

# Calculate nullity
n = A.shape[1]
nullity = n - rank
print("Nullity:", nullity)

# Calculate null space
print("Null Space:")
sp.pprint(A.nullspace())
```

**Expected results:**

```text
RREF:
⎡1  0  -1⎤
⎢        ⎥
⎣0  1   2⎦
Pivot columns: (0, 1)
Rank: 2
Nullity: 1
Null Space:
⎡⎡ 1⎤⎤
⎢⎢  ⎥⎥
⎢⎢-2⎥⎥
⎢⎢  ⎥⎥
⎣⎣ 1⎦⎦
```

SymPy uses **zero-based indexing** for pivot columns. Therefore:
- Pivot `(0, 1)` means columns 1 and 2 in ordinary human counting.
- Column 3 is the free column.

### When to Use Which Library?

| Tool | Best Use |
| :--- | :--- |
| **From scratch** | Understand algorithms |
| **NumPy** | Numerical linear algebra |
| **SymPy** | Exact symbolic calculations |
| **SciPy** | Numerical optimization and scientific computing |

---

# PART 9 — NUMERICAL STABILITY AND RESEARCH PITFALLS

## 19. Important Pitfalls

1. **Mathematical Rank vs Numerical Rank**
   - Mathematical rank is exact.
   - Numerical rank is estimated using floating-point calculations and a tolerance.
   - A very small singular value can be classified as zero depending on the tolerance.

2. **Multicollinearity**
   - Highly correlated financial predictors can make a design matrix nearly rank deficient.
   - Examples: duplicate technical indicators, highly correlated volatility features, overlapping moving averages, redundant factor exposures.
   - Near multicollinearity is not the same as perfect multicollinearity.

3. **Look-Ahead Bias**
   - When constructing feature matrices for financial research, ensure that each feature uses only information available at the prediction timestamp.
   - A full-rank matrix does not imply that the research design is free of leakage.

4. **Survivorship Bias**
   - If a dataset contains only surviving stocks, the estimated relationships may be distorted.
   - Rank and nullity cannot detect survivorship bias.

5. **Overfitting**
   - A high-rank design matrix does not guarantee predictive power.
   - More independent features do not necessarily mean better out-of-sample performance.

6. **Correlation Is Not Causation**
   - Rank tells us about linear independence, not causality.
   - A full-rank feature matrix does not prove that the features cause changes in returns.

---

# PART 10 — PRACTICE QUESTIONS

> *Do not reveal the solutions until you attempt them.*

### A. Conceptual Questions

**Easy**
1. A matrix has $5$ columns and rank $3$. What is its nullity?
2. What does rank zero tell us about a matrix?
3. If $Ax = \mathbf{0}$ has only the zero solution, what is its nullity?

**Medium**
4. If $\text{rank}(A)$ equals $\text{rank}([A \mid b])$, what does that tell us?
5. Why does full column rank matter for unique OLS coefficient identification?

---

### B. Numerical Questions

1. Find the RREF, rank, and nullity:

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 0 & 1 & 1 \end{bmatrix}
$$

2. Find a basis for the null space:

$$
A = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \end{bmatrix}
$$

3. Determine whether this system is consistent:

$$
x + 2y = 4
$$

$$
2x + 4y = 9
$$

---

### C. Coding Questions

**Coding 1 — SymPy**  
Write code to calculate RREF, pivot columns, rank, null space, and nullity for:

$$
A = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \end{bmatrix}
$$

**Coding 2 — NumPy**  
Write a program that calculates numerical rank and nullity and verifies:

$$
\text{rank} + \text{nullity} = n
$$

---

### D. Interview Questions

1. **Easy — Quant Research:** Explain rank and nullity.
2. **Medium — Quant Research:** Why does perfect multicollinearity cause coefficient identification problems?
3. **Medium — Portfolio Research:** Does a singular covariance matrix mean portfolio optimization has no solution?
4. **Hard — Quant Research:** Explain the difference between full column rank and full row rank.
5. **Hard — Econometrics:** Can a regression model generate predictions when its coefficients are not uniquely identifiable?
6. **Hard — Risk Modelling:** How can numerical tolerance affect covariance matrix rank?
7. **Hard — Quant Developer:** Why might you use QR or SVD instead of explicitly calculating a matrix inverse?

---

# PART 11 — CHEAT SHEET

## 20. Formulas to Memorize

- **Rank:**

$$
\text{rank}(A) = \text{Number of pivots}
$$

- **Rank–Nullity Theorem:**

$$
\boxed{\text{rank}(A) + \text{nullity}(A) = n}
$$

- **Nullity:**

$$
\boxed{\text{nullity}(A) = n - \text{rank}(A)}
$$

- **Consistency:**

$$
\boxed{\text{rank}(A) = \text{rank}([A \mid b])}
$$

- **Unique solution:**

$$
\text{rank}(A) = \text{rank}([A \mid b]) = n
$$

- **Infinitely many solutions:**

$$
\text{rank}(A) = \text{rank}([A \mid b]) < n
$$

- **No solution:**

$$
\text{rank}(A) \neq \text{rank}([A \mid b])
$$

---

## 21. Common Mistakes

| Mistake | Correct understanding |
| :--- | :--- |
| $\text{Nullity} = \text{rank}$ | $\text{Nullity} = \text{columns} - \text{rank}$ |
| Only zero solution means $\text{nullity} = n$ | It means $\text{nullity} = 0$ |
| Equal ranks mean unique solution | Equal ranks mean consistency |
| Full column rank means every $b$ is reachable | It guarantees uniqueness when a solution exists |
| Singular covariance means no portfolio solution | Optimization can still have a solution |
| Full rank means good predictive model | Rank only measures linear independence |

---

## 22. Three-Line Hinglish Revision

1. **Rank:** Matrix mein kitne independent columns/pivots hain.
2. **Nullity:** Kitni independent free-variable directions hain; $\text{nullity} = \text{columns} - \text{rank}$.
3. **Consistency:** Coefficient aur augmented matrix ke ranks equal hain toh solution exist karta hai.

---

# PART 12 — LESSON CHECKPOINT

Before moving to Lesson 4, make sure you can answer these independently:
1. A matrix has $10$ columns and rank $7$. What is its nullity?
2. If $Ax = \mathbf{0}$ has only the zero solution, what is the relationship between rank and number of columns?
3. If $\text{rank}(A) = \text{rank}([A \mid b])$, what does this tell us about the system?

> **Mastery standard:** You should be able to explain rank, nullity, consistency, and their quant finance applications without relying on memorized answers.

### Connection to the Next Lesson

In **Lesson 3**, we learned:
- Rank measures independent dimensions.
- Null space describes vectors mapped to zero.
- Consistency determines whether a system has solutions.

In **Lesson 4**, we will explore:
- Vector equations
- Linear combinations
- Span
- Column space

**The key connection:**

$$
\text{Column Space}(A) = \text{Span of the columns of } A
$$

This will help us understand which vectors can be generated by a matrix and why some systems $Ax = b$ have no solution.

**Quant Research connection:** These ideas are foundational for regression, factor models, portfolio constraints, dimensionality reduction, and PCA.
Linear_Algebra_Lesson_3_Ran ... ull_Space_Consistency-v3.md
Displaying Linear_Algebra_Lesson_3_Rank_Null_Space_Consistency-v3.md.