# Linear Algebra — Lesson 2
## Row Echelon Form (REF), Reduced Row Echelon Form (RREF) & Pivot Variables

- **Course:** Quant Finance Full Syllabus
- **Priority:** CORE
- **Estimated Study Time:** 2–3 hours
- **Prerequisite:** Lesson 1 — Systems of Linear Equations & Gaussian Elimination

---

## 1. Why This Lesson Matters for a Quant Researcher

REF and RREF provide a systematic way to understand the structure of a linear system. They tell us:
- Which variables are determined by the equations (**basic variables**).
- Which variables can be chosen freely (**free variables**).
- Whether a system has **no solution**, **one unique solution**, or **infinitely many solutions**.
- Whether some equations or columns are **redundant** (linearly dependent).

These ideas appear directly in OLS regression, multi-factor models, portfolio constraints, covariance matrix analysis, and numerical linear algebra.

> **Hinglish Intuition:** Socho equations ek team hain. Kuch equations genuinely new information deti hain, aur kuch sirf pehle se available information ko repeat karti hain. REF/RREF humein batata hai ki kaun-si information independent hai aur kaun-si redundant.

---

## 2. Start with a System of Equations

Consider the system:

$$
\begin{aligned}
x_1 + 2x_2 + x_3 &= 4, \\
2x_1 + 5x_2 + 3x_3 &= 7, \\
3x_1 + 8x_2 + 5x_3 &= 11.
\end{aligned}
$$

Its **augmented matrix** $[A \mid \mathbf{b}]$ is:

$$
\left[\begin{array}{ccc|c}
1 & 2 & 1 & 4 \\
2 & 5 & 3 & 7 \\
3 & 8 & 5 & 11
\end{array}\right]
$$

The vertical bar separates the coefficient matrix $A$ from the right-hand-side (RHS) vector $\mathbf{b}$. The RHS is **not** a variable column; it contains the constants of the equations.

We use **elementary row operations** to simplify this augmented matrix without changing its solution set:
1. **Swap two rows:** $R_i \leftrightarrow R_j$
2. **Multiply a row by a non-zero constant:** $R_i \leftarrow c R_i$, where $c \neq 0$
3. **Add a multiple of one row to another:** $R_i \leftarrow R_i + c R_j$

> **Important:** When working with an augmented matrix, every row operation must be applied to the **entire row**, including the RHS.

---

## 3. Row Echelon Form (REF)

A matrix is in **Row Echelon Form (REF)** if it satisfies these four conditions:
1. All rows containing only zeros are at the bottom.
2. In each non-zero row, the first non-zero entry (the leading entry) is called the **pivot**.
3. As we move down the rows, each new pivot is **strictly to the right** of the pivot in the row above.
4. Every entry **below** a pivot is zero.

### Example of REF

$$
\begin{bmatrix}
1 & 2 & 3 \\
0 & 4 & 5 \\
0 & 0 & 7
\end{bmatrix}
$$

Why this is REF:
- The pivots ($1, 4, 7$) move strictly to the right as we move down.
- All entries below each pivot are zero.
- There are no zero rows above non-zero rows.

> **Important:** In REF, a pivot can be **any non-zero number**. It does not have to equal $1$.

> **Hinglish:** REF mein staircase pattern banta hai. Har neeche wali row ka pivot, upar wali row ke pivot se right side mein hota hai.

### A Matrix That Is NOT in REF

$$
\begin{bmatrix}
1 & 2 & 0 \\
0 & 0 & 3 \\
0 & 4 & 1
\end{bmatrix}
$$

This is **not** in REF because the third row's leading non-zero entry ($4$) is in column $2$, which is to the **left** of the second row's pivot ($3$) in column $3$.

---

## 4. Reduced Row Echelon Form (RREF)

A matrix is in **Reduced Row Echelon Form (RREF)** if:
1. It is already in **REF**.
2. Every pivot equals **$1$**.
3. **Each pivot is the only non-zero entry in its column.** Therefore, all entries both **above and below** a pivot are zero.
4. All zero rows are at the bottom.

### Example of RREF

$$
\begin{bmatrix}
1 & 0 & -1 \\
0 & 1 & 2 \\
0 & 0 & 0
\end{bmatrix}
$$

Here, columns $1$ and $2$ are pivot columns:
- Each pivot is $1$.
- All other entries in each pivot column (above and below) are zero.
- The zero row is at the bottom.

### REF vs. RREF Comparison

| Property | REF | RREF |
| :--- | :---: | :---: |
| **Zero rows at bottom** | Yes | Yes |
| **Pivots move right down the rows** | Yes | Yes |
| **Zeros below pivots** | Yes | Yes |
| **Every pivot equals $1$** | Not required | **Required** |
| **Zeros above pivots** | Not required | **Required** |
| **Pivot is the only non-zero entry in its column** | Not required | **Yes** |
| **Unique for a given matrix** | No | **Yes** |

> **Key Theorem:** Every matrix has a **unique RREF**. However, its REF is **not** necessarily unique—different valid sequences of row operations can produce different REF matrices, while the final RREF is always identical.

---

## 5. Pivot Positions, Pivot Columns, and Variables

- **Pivot Position:** The location $(i, j)$ of a leading $1$ in RREF (or leading non-zero entry in REF).
- **Pivot Column:** A column of the coefficient matrix containing a pivot.

For a coefficient matrix with variables $x_1, x_2, \ldots, x_n$:
- Variables corresponding to **pivot columns** are called **basic variables** (dependent variables).
- Variables corresponding to **non-pivot columns** are called **free variables** (independent parameters).

### Example

$$
\left[\begin{array}{cccc|c}
1 & 2 & 0 & 4 & 7 \\
0 & 0 & 1 & 3 & 5 \\
0 & 0 & 0 & 0 & 0
\end{array}\right]
$$

The coefficient columns are numbered $1$ to $4$:
- **Pivot positions:** $(1,1)$ and $(2,3)$
- **Pivot columns:** $1$ and $3$
- **Basic variables:** $x_1$ and $x_3$
- **Free variables:** $x_2$ and $x_4$

> **Warning:** Do not identify free variables by looking for individual zero entries. Variable status is determined strictly by whether its **entire coefficient column** is a pivot column. The RHS column is not counted as a variable column.

### Number of Free Variables Formula

For a coefficient matrix $A$ with $n$ variable columns:

$$
\boxed{\text{Number of free variables} = n - \operatorname{rank}(A)}
$$

Here, $\operatorname{rank}(A)$ equals the **number of pivot columns**.

**Example:** If there are $n = 5$ variables and $\operatorname{rank}(A) = 3$ pivots:

$$
\text{Free variables} = 5 - 3 = 2
$$

---

## 6. Solving a System Using RREF (Parametric Vector Form)

Consider the homogeneous system $A\mathbf{x} = \mathbf{0}$:

$$
\begin{aligned}
x_1 + 2x_2 + x_3 &= 0, \\
2x_1 + 5x_2 + 3x_3 &= 0, \\
3x_1 + 8x_2 + 5x_3 &= 0.
\end{aligned}
$$

Its coefficient matrix is:

$$
A = \begin{bmatrix}
1 & 2 & 1 \\
2 & 5 & 3 \\
3 & 8 & 5
\end{bmatrix}
$$

After row reduction to RREF:

$$
\operatorname{RREF}(A) = \begin{bmatrix}
1 & 0 & -1 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix}
$$

This corresponds to the simplified equations:

$$
x_1 - x_3 = 0, \qquad x_2 + x_3 = 0.
$$

There are pivots in columns $1$ and $2$, so $x_1, x_2$ are **basic variables** and $x_3$ is a **free variable**.

Let $x_3 = t$ (where $t \in \mathbb{R}$). Expressing the basic variables in terms of $t$:

$$
x_1 = t, \qquad x_2 = -t.
$$

Thus, the complete solution in **parametric vector form** is:

$$
\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = t \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}, \quad t \in \mathbb{R}.
$$

Because $t$ can take infinitely many real values, this system has **infinitely many solutions**.

> **Hinglish:** Free variable ko hum parameter ($t$) ki tarah choose karte hain. Uske baad basic variables ki values equations se automatically determine hoti hain.

### Bonus: Non-Homogeneous General Solution Structure (Added Concept)

For a consistent non-homogeneous system $A\mathbf{x} = \mathbf{b}$ with free variables, the general solution always splits into two parts:

$$
\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h
$$

- $\mathbf{x}_p$: A **particular solution** obtained by setting all free variables equal to $0$.
- $\mathbf{x}_h$: The **homogeneous solution** (Null Space of $A$, i.e., $A\mathbf{x}_h = \mathbf{0}$), written as a linear combination of free-variable direction vectors.

---

## 7. Consistency: No Solution, Unique Solution, or Infinitely Many Solutions

For a system $A\mathbf{x} = \mathbf{b}$, row-reduce the augmented matrix $[A \mid \mathbf{b}]$.

### Case 1: No Solution — Inconsistent System
If RREF contains a row of the form:

$$
\begin{bmatrix} 0 & 0 & \cdots & 0 & \mid & c \end{bmatrix}, \qquad c \neq 0,
$$

then the row represents $0 = c$, which is impossible. The system is **inconsistent** and has **no solution**.

**Example:**

$$
\left[\begin{array}{cc|c}
1 & 2 & 4 \\
0 & 0 & 3
\end{array}\right]
$$

The second row states $0 = 3$, so there is **no solution**.

### Case 2: Unique Solution
A consistent system has a **unique solution** when **every variable column is a pivot column** (i.e., there are **no free variables**, and $\operatorname{rank}(A) = n$).

For a square $n \times n$ coefficient matrix, this means there are $n$ pivots and $\det(A) \neq 0$.

### Case 3: Infinitely Many Solutions
A consistent system with **at least one free variable** ($\operatorname{rank}(A) < n$) has **infinitely many solutions**.

### Rouché–Capelli Rank Theorem (Added Formal Criterion)

Comparing the rank of the coefficient matrix $A$ with the rank of the augmented matrix $[A \mid \mathbf{b}]$ (where $n$ is the number of variables) gives an immediate test:

1. $\operatorname{rank}(A) < \operatorname{rank}([A \mid \mathbf{b}]) \implies$ **No solution** (Inconsistent)
2. $\operatorname{rank}(A) = \operatorname{rank}([A \mid \mathbf{b}]) = n \implies$ **Unique solution** (Consistent, $0$ free variables)
3. $\operatorname{rank}(A) = \operatorname{rank}([A \mid \mathbf{b}]) < n \implies$ **Infinitely many solutions** (Consistent, $n - \operatorname{rank}(A)$ free variables)

### Decision Summary Table

| Condition | Conclusion |
| :--- | :--- |
| A row $\begin{bmatrix} 0 & 0 & \cdots & 0 & \mid & c \end{bmatrix}$ with $c \neq 0$ (or $\operatorname{rank}(A) < \operatorname{rank}([A \mid \mathbf{b}])$) | **No solution (Inconsistent)** |
| Consistent and **no free variables** ($\operatorname{rank}(A) = n$) | **Unique solution** |
| Consistent and **at least one free variable** ($\operatorname{rank}(A) < n$) | **Infinitely many solutions** |

> **Note on Homogeneous Systems:** For $A\mathbf{x} = \mathbf{0}$, the system is **always consistent** because the trivial solution $\mathbf{x} = \mathbf{0}$ always works. If $\operatorname{rank}(A) < n$, it has infinitely many non-trivial solutions.

---

## 8. Worked Numerical Example

Solve the system:

$$
\begin{aligned}
x + 2y + z &= 9, \\
2x + 5y + 3z &= 21, \\
3x + 8y + 5z &= 32.
\end{aligned}
$$

**Step 1:** Write the augmented matrix:

$$
\left[\begin{array}{ccc|c}
1 & 2 & 1 & 9 \\
2 & 5 & 3 & 21 \\
3 & 8 & 5 & 32
\end{array}\right]
$$

**Step 2:** Eliminate below the first pivot using $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - 3R_1$:

$$
\left[\begin{array}{ccc|c}
1 & 2 & 1 & 9 \\
0 & 1 & 1 & 3 \\
0 & 2 & 2 & 5
\end{array}\right]
$$

**Step 3:** Eliminate below the second pivot using $R_3 \leftarrow R_3 - 2R_2$:

$$
\left[\begin{array}{ccc|c}
1 & 2 & 1 & 9 \\
0 & 1 & 1 & 3 \\
0 & 0 & 0 & -1
\end{array}\right]
$$

The last row represents $0x + 0y + 0z = -1 \implies 0 = -1$. Therefore, this system is **inconsistent** and has **no solution**.

> **Lesson:** Always include the RHS while row-reducing an augmented matrix. Ignoring it can lead to a wrong conclusion about consistency.

---

## 9. Python Implementation

### A. Exact RREF Using SymPy

SymPy provides an exact symbolic `.rref()` method. It avoids floating-point rounding errors and handles square, rectangular, singular, and symbolic matrices cleanly.

*(In Jupyter Notebook, install via `%pip install sympy` if not already installed).*

```python
import sympy as sp

A = sp.Matrix([
    [1, 2, 3],
    [2, 4, 6],
    [1, 1, 1]
])

rref_matrix, pivots = A.rref()

print("RREF Matrix:")
print(rref_matrix)
print("Pivot columns (zero-based):", pivots)

# Convert to one-based column numbering for mathematical notation
pivot_columns = [p + 1 for p in pivots]
print("Pivot columns (one-based):", pivot_columns)

# Identify free columns
n_columns = A.cols
free_columns = [j + 1 for j in range(n_columns) if j not in pivots]
print("Free columns (one-based):", free_columns)
```

**Expected Output:**
```text
RREF Matrix:
Matrix([[1, 0, -1], [0, 1, 2], [0, 0, 0]])
Pivot columns (zero-based): (0, 1)
Pivot columns (one-based): [1, 2]
Free columns (one-based): [3]
```

> **Indexing Warning:** SymPy reports pivot columns using **zero-based indexing**. Thus `(0, 1)` means the **first and second columns** in standard mathematical counting.

### B. Calculate Rank and Free-Variable Count Using SymPy

```python
import sympy as sp

A = sp.Matrix([
    [1, 2, 0, 4],
    [0, 0, 1, 3],
    [0, 0, 0, 0]
])

rank = A.rank()
n_columns = A.cols
free_variables = n_columns - rank

print("Rank:", rank)
print("Number of variables:", n_columns)
print("Free variables:", free_variables)
```

**Expected Output:**
```text
Rank: 2
Number of variables: 4
Free variables: 2
```

### C. From-Scratch Gauss–Jordan RREF in NumPy (With Partial Pivoting)

NumPy does not have a built-in RREF function. When implementing RREF from scratch in floating-point arithmetic, **partial pivoting** and a **numerical tolerance (`tol`)** are essential.

```python
import numpy as np

def calculate_rref(matrix, tol=1e-10):
    # Make a floating-point copy
    A = np.array(matrix, dtype=float).copy()
    rows, cols = A.shape
    pivot_row = 0
    pivot_columns = []

    for col in range(cols):
        # Stop if every row already has a pivot
        if pivot_row >= rows:
            break

        # Partial pivoting: find the largest absolute candidate pivot
        best_row = pivot_row + np.argmax(np.abs(A[pivot_row:, col]))

        # Skip the column if its candidates are numerically zero (free variable)
        if abs(A[best_row, col]) < tol:
            continue

        # Swap pivot row into position
        A[[pivot_row, best_row]] = A[[best_row, pivot_row]]

        # Normalize pivot row so pivot equals 1
        A[pivot_row] /= A[pivot_row, col]

        # Eliminate all other entries (both above and below) in this column
        for r in range(rows):
            if r != pivot_row:
                factor = A[r, col]
                A[r] -= factor * A[pivot_row]

        pivot_columns.append(col)
        pivot_row += 1

    # Clean tiny floating-point residuals
    A[np.abs(A) < tol] = 0.0
    return A, pivot_columns

M = [
    [1, 2, 1],
    [2, 5, 3],
    [3, 8, 5]
]

rref_matrix, pivots = calculate_rref(M)
print("RREF Matrix:\n", rref_matrix)
print("Pivot columns (zero-based):", pivots)
```

### D. Numerical Solvers in NumPy (`solve` vs. `lstsq` vs. `matrix_rank`)

- **`np.linalg.solve(A, b)`:** Use **only** when $A$ is **square ($n \times n$)** and **full rank / non-singular** ($\operatorname{rank}(A) = n$), guaranteeing a unique solution. Fails with `LinAlgError` on singular or rectangular matrices.
- **`np.linalg.lstsq(A, b, rcond=None)`:** Use for **rectangular** or **rank-deficient (singular)** systems to compute the minimum-norm least-squares solution without crashing.
- **`np.linalg.matrix_rank(A)`:** Uses SVD internally to compute numerical rank reliably.

### Which Approach Should You Use?

| Situation | Suitable Approach |
| :--- | :--- |
| Learning the mathematics | Hand row reduction |
| Understanding the algorithm / Quant interviews | From-scratch Python (Gauss–Jordan) |
| Exact symbolic calculations & RREF | **SymPy** (`Matrix.rref()`) |
| Numerical research & large-scale linear systems | **NumPy / SciPy** (`solve`, `lstsq`, `lu`, `svd`) |

---

## 10. Complexity and Numerical Considerations

For an $m \times n$ dense matrix, Gauss–Jordan elimination to RREF has time complexity:

$$
O\big(mn \min(m, n)\big)
$$

For a square $n \times n$ dense matrix, this simplifies to:

$$
O(n^3)
$$

The memory (storage) requirement is:

$$
O(mn)
$$

### Exact Arithmetic vs. Floating-Point Arithmetic
- **SymPy** preserves exact integer and rational arithmetic for suitable inputs.
- **NumPy** uses IEEE-754 floating-point numbers, where rounding errors can produce tiny residuals like $10^{-16}$ instead of exact $0$.
- A numerical tolerance (e.g., `tol = 1e-10`) is used to treat near-zero values as zero, though production quant workflows rely on **Singular Value Decomposition (SVD)** and **condition numbers** ($\kappa(A)$) to detect near-rank-deficiency safely.

---

## 11. Quantitative Finance Applications

### A. Regression and Redundant Features (Multicollinearity)
Suppose a regression design matrix $X$ in $\mathbf{y} = X\boldsymbol{\beta} + \boldsymbol{\epsilon}$ contains two identical or collinear columns (e.g., asset price in USD and asset price in cents):
- Those columns are **linearly dependent**, so $X$ loses full column rank ($\operatorname{rank}(X) < p$).
- The Gram matrix $X^T X$ becomes **singular** (non-invertible), causing the OLS normal equation $\hat{\boldsymbol{\beta}} = (X^T X)^{-1} X^T \mathbf{y}$ to fail.
- Individual regression coefficients $\hat{\boldsymbol{\beta}}$ are not uniquely identifiable (infinitely many combinations produce the same prediction $\hat{\mathbf{y}}$).
- **RREF** identifies pivot columns (independent features to keep) and non-pivot columns (redundant features to drop).

### B. Multi-Factor Risk & Return Models
Suppose you model $100$ stocks driven by $3$ independent explanatory factors (e.g., Market, Size, Value):
- If a $4\text{th}$ candidate factor is an exact linear combination of the first $3$, the factor matrix has a redundant column and its rank remains $3$.
- Pivot columns and matrix rank reveal how many **truly independent sources of variation** exist and whether parameters are identifiable.

### C. Linear Portfolio Constraints
Linear portfolio constraints are written as $A\mathbf{w} = \mathbf{b}$, such as the full-investment budget constraint:

$$
\mathbf{1}^T \mathbf{w} = \sum_{i=1}^n w_i = 1
$$

Row-reducing the augmented constraint system $[A \mid \mathbf{b}]$ diagnoses:
- **Redundant constraints** (zero rows $[0 \cdots 0 \mid 0]$ that can be removed without changing the feasible set).
- **Inconsistent constraints** (contradictory rows $[0 \cdots 0 \mid c]$ with $c \neq 0$, meaning no feasible portfolio exists).

### D. Singular Covariance Matrices
If two assets are perfectly correlated ($\rho = \pm 1$) or there are fewer historical return observations than assets ($T < N$), the sample covariance matrix $\Sigma$ is **singular** ($\det(\Sigma) = 0$, $\operatorname{rank}(\Sigma) < N$):
- Closed-form expressions requiring $\Sigma^{-1}$—such as the unconstrained Global Minimum Variance Portfolio (GMVP):

$$
\mathbf{w}_{\text{GMVP}} = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T \Sigma^{-1} \mathbf{1}}
$$

cannot be computed using standard matrix inversion.
- However, singularity does not mean no optimal portfolio exists: because $\Sigma$ is **positive semi-definite**, a quadratic optimizer can still find a minimum-variance portfolio, though the weights $\mathbf{w}$ will not be unique (infinitely many zero-variance or minimum-variance combinations exist).

---

## 12. Common Mistakes and Pitfalls

1. **Thinking every REF pivot must equal $1$:** No—a REF pivot only needs to be non-zero. Only **RREF** requires pivots to equal $1$.
2. **Checking variables by individual zero entries:** Basic vs. free status is determined by whether the **entire column** is a pivot column, not by individual zeros inside it.
3. **Counting the RHS as a variable:** The RHS vector $\mathbf{b}$ contains constants; it is never a basic or free variable.
4. **Forgetting to update the RHS:** Every row operation on an augmented matrix $[A \mid \mathbf{b}]$ must apply across the entire row, including $\mathbf{b}$.
5. **Continuing row operations after reaching RREF:** Stop once all RREF conditions hold; extra operations will destroy the reduced form.
6. **Assuming a consistent system always has a unique solution:** A consistent system with free variables has **infinitely many** solutions.
7. **Treating numerical near-zero as exact zero:** Floating-point tolerances (`tol`) and matrix conditioning matter in numerical code.

---

## 13. Cheat Sheet

| Concept | Key Rule / Formula |
| :--- | :--- |
| **REF** | Staircase pivots moving right; zeros below pivots; zero rows at bottom |
| **RREF** | REF + every pivot equals $1$ + zeros **both above and below** every pivot |
| **Pivot Column** | Column containing a pivot (leading entry) |
| **Basic Variable** | Variable corresponding to a pivot column |
| **Free Variable** | Variable corresponding to a non-pivot column |
| **Free-Variable Count** | $n - \operatorname{rank}(A)$ (where $n$ = number of variable columns) |
| **Inconsistent System** | Augmented row $\begin{bmatrix} 0 & 0 & \cdots & 0 & \mid & c \end{bmatrix}$ with $c \neq 0$ |
| **Unique Solution** | Consistent and **no** free variables ($\operatorname{rank}(A) = n$) |
| **Infinite Solutions** | Consistent and **at least one** free variable ($\operatorname{rank}(A) < n$) |
| **RREF Uniqueness** | Every matrix has one unique RREF (REF is not unique) |

### Three-Line Hinglish Revision
- **REF:** Staircase pattern; pivot ke neeche zero.
- **RREF:** Pivot $1$ hota hai aur uske column mein baaki sab (upar aur neeche) zero.
- **Free variables:** Total variable columns minus pivot columns; consistent system mein free variable ho toh infinitely many solutions.

---

## 14. Lesson 2 Checkpoint — Self-Test & Answer Key

### Questions
1. A matrix has $6$ variable columns and $4$ pivots. How many free variables does it have?
2. What two additional conditions turn REF into RREF?
3. A consistent system has $2$ free variables. Can it have a unique solution? Explain.
4. In a matrix with pivot columns $1$ and $3$, which variables are free if there are $4$ variables ($x_1, x_2, x_3, x_4$)?
5. What does the augmented row $\begin{bmatrix} 0 & 0 & 0 & \mid & 3 \end{bmatrix}$ tell you?

### Answer Key
1. **$2$ free variables** ($\text{Free variables} = n - \operatorname{rank}(A) = 6 - 4 = 2$).
2. **(a)** Every pivot must equal **$1$**, and **(b)** every pivot must be the **only non-zero entry in its column** (all entries above pivots must also be $0$).
3. **No.** Because the system is consistent and has free variables ($2 > 0$), each free variable can be assigned infinitely many real values, producing **infinitely many solutions**.
4. **$x_2$ and $x_4$** are free variables ($x_1$ and $x_3$ are basic variables).
5. It represents $0 = 3$, which is a contradiction—meaning the system is **inconsistent** and has **no solution**.

---

- **Lesson Status:** Completed — final checkpoint passed; SymPy RREF and free-variable coding exercises verified.
- **Next Lesson:** Linear Algebra — Lesson 3: Rank, Null Space & Consistency of Systems.
Linear_Algebra_Lesson_2_REF_RREF_and_Pivots.md
Displaying Linear_Algebra_Lesson_2_REF_RREF_and_Pivots.md.