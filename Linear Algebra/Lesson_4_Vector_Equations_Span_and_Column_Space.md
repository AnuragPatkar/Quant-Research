# Linear Algebra — Lesson 4: Vector Equations, Span & Column Space

**Status:** CORE — Completed | **Final Checkpoint:** 3/3  
**Course:** Quant Finance Mathematics  
**Lesson:** 04  
**Prerequisites:** Linear Algebra Lessons 1–3 (Systems of Linear Equations, REF/RREF, Rank, Null Space, Consistency)  
**Next Lesson:** Lesson 5 — Linear Independence, Basis & Dimension  
**Estimated Study Time:** Approximately 3–4 hours  

---

## 1. Why Does a Quant Researcher Need This Lesson?

In Quant Finance, many problems involve combining multiple vectors to create a target vector.

**Examples:**
- Combining portfolio assets to achieve target exposures.
- Combining financial factors to explain asset returns.
- Understanding whether regression features contain redundant information.
- Checking whether a system of linear equations has a solution.
- Understanding the mathematical foundation of regression and least squares.

The central question is:

> **Can we create a particular target vector using the columns of a given matrix?**

This question leads us to three important concepts:
1. **Linear combinations**
2. **Span**
3. **Column space**

---

## 2. Intuition: Understanding Vectors and Linear Combinations

### 2.1 What Is a Vector?

A vector is an ordered collection of numbers.

For example:

```math
\mathbf{v} = \begin{bmatrix} 2 \\ 5 \end{bmatrix}
```

This is a two-dimensional vector ($\mathbf{v} \in \mathbb{R}^2$) because it contains two components.

Similarly:

```math
\mathbf{u} = \begin{bmatrix} 1 \\ 4 \\ -2 \end{bmatrix}
```

This is a three-dimensional vector ($\mathbf{u} \in \mathbb{R}^3$).

In Quant Finance, a vector can represent:
- Asset returns.
- Portfolio weights.
- Factor exposures.
- Prices or changes in prices.
- Model parameters.

The meaning depends on the problem.

### 2.2 Scalar Multiplication

A scalar is an ordinary real number ($c \in \mathbb{R}$). When we multiply a vector by a scalar, every component gets multiplied by that number.

For example:

```math
3 \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 \\ 6 \end{bmatrix}
```

- The vector's direction remains the same, but its magnitude changes (for a positive scalar).
- If the scalar is negative, the direction reverses.

### 2.3 Vector Addition

Two vectors of the same dimension can be added component by component:

```math
\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 3 \\ 4 \end{bmatrix} = \begin{bmatrix} 4 \\ 6 \end{bmatrix}
```

### 2.4 Linear Combination

A **linear combination** means multiplying vectors by scalar coefficients and adding the results together.

For vectors $\mathbf{v}_1, \mathbf{v}_2, \ldots, \mathbf{v}_k$:

```math
\boxed{c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_k\mathbf{v}_k}
```

Where:
- $\mathbf{v}_i$ = vectors.
- $c_i$ = scalar coefficients.
- $k$ = number of vectors.

Unless additional restrictions are imposed, coefficients can be any real numbers.

#### Worked Example

Given:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \qquad \mathbf{v}_2 = \begin{bmatrix} 3 \\ 1 \end{bmatrix}
```

Find:

```math
2\mathbf{v}_1 + 3\mathbf{v}_2
```

**Step 1:** Multiply the first vector.

```math
2\mathbf{v}_1 = \begin{bmatrix} 2 \\ 4 \end{bmatrix}
```

**Step 2:** Multiply the second vector.

```math
3\mathbf{v}_2 = \begin{bmatrix} 9 \\ 3 \end{bmatrix}
```

**Step 3:** Add the vectors.

```math
\begin{bmatrix} 2 \\ 4 \end{bmatrix} + \begin{bmatrix} 9 \\ 3 \end{bmatrix} = \boxed{\begin{bmatrix} 11 \\ 7 \end{bmatrix}}
```

> **Hinglish Intuition:** Har vector ko uske coefficient se multiply karo, phir corresponding components add kar do. Coefficients batate hain ki har vector ka kitna contribution lena hai.

---

## 3. Vector Equations, Systems of Equations, and Matrix Equations

These are three equivalent ways to represent the exact same mathematical problem.

Consider:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \quad \mathbf{v}_2 = \begin{bmatrix} 3 \\ 1 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} 7 \\ 8 \end{bmatrix}
```

We want to find coefficients $x_1, x_2$ such that:

```math
x_1\mathbf{v}_1 + x_2\mathbf{v}_2 = \mathbf{b}
```

### 3.1 Vector Equation

Substituting the vectors:

```math
x_1 \begin{bmatrix} 1 \\ 2 \end{bmatrix} + x_2 \begin{bmatrix} 3 \\ 1 \end{bmatrix} = \begin{bmatrix} 7 \\ 8 \end{bmatrix}
```

### 3.2 Convert into Scalar Equations

Compare the first components:

```math
x_1 + 3x_2 = 7
```

Compare the second components:

```math
2x_1 + x_2 = 8
```

Therefore, we have the linear system:

```math
\begin{aligned}
x_1 + 3x_2 &= 7 \\
2x_1 + x_2 &= 8
\end{aligned}
```

**Solving:**

From the first equation:

```math
x_1 = 7 - 3x_2
```

Substitute into the second equation:

```math
2(7 - 3x_2) + x_2 = 8
```

```math
14 - 6x_2 + x_2 = 8
```

```math
-5x_2 = -6 \implies x_2 = 1.2
```

Therefore:

```math
x_1 = 7 - 3(1.2) = 3.4
```

**Final answer:**

```math
\boxed{x_1 = 3.4, \quad x_2 = 1.2}
```

### 3.3 Convert into a Matrix Equation

Place the vectors as columns of a matrix $A$:

```math
A = \begin{bmatrix} 1 & 3 \\ 2 & 1 \end{bmatrix}
```

Coefficient vector:

```math
\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}
```

Target vector:

```math
\mathbf{b} = \begin{bmatrix} 7 \\ 8 \end{bmatrix}
```

The equation becomes:

```math
\boxed{A\mathbf{x} = \mathbf{b}}
```

Or explicitly:

```math
\begin{bmatrix} 1 & 3 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 7 \\ 8 \end{bmatrix}
```

### 3.4 Most Important Interpretation of Matrix Multiplication

Suppose:

```math
A = \begin{bmatrix} \mid & \mid & & \mid \\ \mathbf{a}_1 & \mathbf{a}_2 & \cdots & \mathbf{a}_n \\ \mid & \mid & & \mid \end{bmatrix}
```

and:

```math
\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix}
```

Then:

```math
\boxed{A\mathbf{x} = x_1\mathbf{a}_1 + x_2\mathbf{a}_2 + \cdots + x_n\mathbf{a}_n}
```

This is one of the most important ideas in Linear Algebra: **Matrix multiplication is a linear combination of the columns of the matrix.**

> **Hinglish:** Matrix multiplication koi alag magic operation nahi hai. Har column ko uske corresponding coefficient se multiply karke add karna hai.

---

## 4. Span

### 4.1 Definition

The **span** of a collection of vectors is the set of all possible linear combinations of those vectors.

Mathematically:

```math
\boxed{\text{Span}(\mathbf{v}_1, \ldots, \mathbf{v}_k) = \left( c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k : c_i \in \mathbb{R} \right)}
```

**Remember:**
- A **vector** is one particular object.
- Its **span** is a set of all possible generated vectors.
- The **coefficients** determine which specific vector is generated.

### 4.2 Geometric Interpretation

#### Case 1: One Non-Zero Vector

Suppose:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}
```

Its scalar multiples are:

```math
c\mathbf{v}_1 = \begin{bmatrix} c \\ 2c \end{bmatrix}
```

For different values of $c$:

| $c$ | Result |
| :---: | :---: |
| $-2$ | $[-2, -4]^T$ |
| $-1$ | $[-1, -2]^T$ |
| $0$ | $[0, 0]^T$ |
| $1$ | $[1, 2]^T$ |
| $2$ | $[2, 4]^T$ |

All these points lie on one straight line ($y = 2x$) passing through the origin. Therefore, $\text{Span}(\mathbf{v}_1)$ is a **line through the origin**.

#### Case 2: Two Independent Vectors

Consider:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \qquad \mathbf{v}_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}
```

Any vector in $\mathbb{R}^2$ can be written as:

```math
\begin{bmatrix} a \\ b \end{bmatrix} = a\begin{bmatrix} 1 \\ 0 \end{bmatrix} + b\begin{bmatrix} 0 \\ 1 \end{bmatrix}
```

Therefore:

```math
\boxed{\text{Span}(\mathbf{v}_1, \mathbf{v}_2) = \mathbb{R}^2}
```

They span the **entire two-dimensional plane**.

#### Case 3: Two Dependent Non-Zero Vectors

Consider:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \qquad \mathbf{v}_2 = \begin{bmatrix} 3 \\ 6 \end{bmatrix}
```

Notice:

```math
\mathbf{v}_2 = 3\mathbf{v}_1
```

Both vectors point along the same line (for example, $\mathbf{v}_1 = [1, 1]^T$ and $\mathbf{v}_2 = [2, 2]^T$ both lie along $y = x$). Their combinations are:

```math
c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = c_1\mathbf{v}_1 + 3c_2\mathbf{v}_1 = (c_1 + 3c_2)\mathbf{v}_1
```

This creates only multiples of one vector. Therefore, the span is **a line**, not the entire plane.

#### Case 4: Only the Zero Vector

```math
\mathbf{0} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
```

Its scalar multiples are always zero ($c\mathbf{0} = \mathbf{0}$). Therefore:

```math
\text{Span}(\mathbf{0}) = (\mathbf{0})
```

Only the **origin** is generated.

### 4.3 Summary of Geometric Cases in $\mathbb{R}^2$

| Vectors in $\mathbb{R}^2$ | Span |
| :--- | :--- |
| One non-zero vector | A line through origin |
| Two independent vectors | Entire plane ($\mathbb{R}^2$) |
| Two dependent non-zero vectors | A line through origin |
| Only zero vector | Origin only |

> **Important:** These geometric descriptions apply to the two-dimensional setting ($\mathbb{R}^2$). The same idea extends naturally to higher dimensions ($\mathbb{R}^3, \mathbb{R}^m$).

---

## 5. Column Space

### 5.1 Definition

Suppose $A$ is an $m \times n$ matrix:

```math
A = \begin{bmatrix} \mid & \mid & & \mid \\ \mathbf{a}_1 & \mathbf{a}_2 & \cdots & \mathbf{a}_n \\ \mid & \mid & & \mid \end{bmatrix}
```

The **column space** of $A$, written as $\text{Col}(A)$, is the span of all its columns:

```math
\boxed{\text{Col}(A) = \text{Span}(\mathbf{a}_1, \mathbf{a}_2, \ldots, \mathbf{a}_n)}
```

Another equivalent definition:

```math
\boxed{\text{Col}(A) = (A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n)}
```

Since $A$ has $m$ rows, its column space is a subspace of $\mathbb{R}^m$.

### 5.2 Worked Example

Given:

```math
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}
```

The columns are:

```math
\mathbf{a}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \qquad \mathbf{a}_2 = \begin{bmatrix} 2 \\ 4 \end{bmatrix}
```

Notice that $\mathbf{a}_2 = 2\mathbf{a}_1$, so the columns are dependent. The column space is:

```math
\text{Col}(A) = \left( c \begin{bmatrix} 1 \\ 2 \end{bmatrix} : c \in \mathbb{R} \right)
```

Geometrically, it represents the line $y = 2x$ through the origin—not the entire $\mathbb{R}^2$ plane.

### 5.3 Column-Space Membership

**The most important question:** Can a target vector $\mathbf{b}$ be created using the columns of $A$?

This is equivalent to asking whether $A\mathbf{x} = \mathbf{b}$ has a solution:

```math
\boxed{A\mathbf{x} = \mathbf{b} \text{ has a solution} \iff \mathbf{b} \in \text{Col}(A)}
```

#### Example A: Target Vector Belongs to the Column Space

Given:

```math
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 3 \\ 6 \end{bmatrix}
```

Notice:

```math
\mathbf{b} = 3 \begin{bmatrix} 1 \\ 2 \end{bmatrix} \implies \mathbf{b} \in \text{Col}(A)
```

One solution is:

```math
\mathbf{x} = \begin{bmatrix} 3 \\ 0 \end{bmatrix}
```

Verification:

```math
A\mathbf{x} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} \begin{bmatrix} 3 \\ 0 \end{bmatrix} = \begin{bmatrix} 3 \\ 6 \end{bmatrix}
```

The system has a solution. Because the columns are dependent, this solution is **not unique** (e.g., $\mathbf{x} = [1, 1]^T$ or $\mathbf{x} = [0, 1.5]^T$ also work).

#### Example B: Target Vector Does Not Belong to the Column Space

Now consider:

```math
\mathbf{b} = \begin{bmatrix} 3 \\ 5 \end{bmatrix}
```

Every vector in $\text{Col}(A)$ must have the form $\begin{bmatrix} c \\ 2c \end{bmatrix}$, but $5 \neq 2(3)$. Therefore:

```math
\mathbf{b} \notin \text{Col}(A)
```

Hence:

```math
\boxed{A\mathbf{x} = \mathbf{b} \text{ has no solution}}
```

---

## 6. Connection with Rank and Consistency

This section connects Lesson 4 directly with Lesson 3.

### 6.1 Rank and Column-Space Dimension

A fundamental theorem:

```math
\boxed{\dim(\text{Col}(A)) = \text{rank}(A)}
```

Rank tells us how many independent directions the columns generate.

For a matrix with two rows ($m = 2$):

| Rank | Column-space dimension | Geometry |
| :---: | :---: | :--- |
| $0$ | $0$ | Only zero vector (origin) |
| $1$ | $1$ | A line through origin |
| $2$ | $2$ | Entire $\mathbb{R}^2$ plane |

For an $m \times n$ matrix:

```math
0 \leq \text{rank}(A) \leq \min(m, n)
```

> **Important Distinction:** Rank tells us the *dimension* of the column space, not its exact direction. To identify the actual column space, we also need its pivot columns (a basis).

### 6.2 Consistency Theorem

Recall from Lesson 3:

```math
\boxed{A\mathbf{x} = \mathbf{b} \text{ is consistent} \iff \text{rank}(A) = \text{rank}([A \mid \mathbf{b}])}
```

Where:
- $A$ = coefficient matrix.
- $[A \mid \mathbf{b}]$ = augmented matrix.

If ranks are equal, at least one solution exists. If ranks differ, no solution exists.

#### Worked Example

Given:

```math
A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 5 \\ 14 \end{bmatrix}
```

The augmented matrix is:

```math
[A \mid \mathbf{b}] = \left[\begin{array}{cc|c} 1 & 2 & 5 \\ 3 & 6 & 14 \end{array}\right]
```

Apply $R_2 \rightarrow R_2 - 3R_1$:

```math
\left[\begin{array}{cc|c} 1 & 2 & 5 \\ 0 & 0 & -1 \end{array}\right]
```

Therefore, $\text{rank}(A) = 1$ and $\text{rank}([A \mid \mathbf{b}]) = 2$. Since $1 \neq 2$, the system is **inconsistent** (no solution).

### 6.3 Rank–Nullity Connection

From Lesson 3:

```math
\boxed{\text{rank}(A) + \text{nullity}(A) = n}
```

Where $n$ is the number of columns, so $\text{nullity}(A) = n - \text{rank}(A)$.

If the system is consistent:
- **$\text{Nullity} = 0$:** Unique solution.
- **$\text{Nullity} > 0$:** Infinitely many solutions.

> **Remember:** Consistency and uniqueness are different questions.

---

## 7. Quant Finance Applications

### 7.1 Regression and Column Space

A linear regression model can be written as:

```math
\boxed{\mathbf{y} = X\boldsymbol{\beta} + \boldsymbol{\epsilon}}
```

Where:

| Symbol | Meaning |
| :---: | :--- |
| $\mathbf{y}$ | Observed response vector |
| $X$ | Design matrix |
| $\boldsymbol{\beta}$ | Regression coefficients |
| $\boldsymbol{\epsilon}$ | Residual vector |

The fitted vector is:

```math
\hat{\mathbf{y}} = X\hat{\boldsymbol{\beta}}
```

Since it is a linear combination of the columns of $X$:

```math
\boxed{\hat{\mathbf{y}} \in \text{Col}(X)}
```

The observed vector $\mathbf{y}$ usually does not lie exactly in $\text{Col}(X)$. Ordinary Least Squares (OLS) finds the fitted vector in the column space that minimizes squared residuals:

```math
\boxed{\min_{\boldsymbol{\beta}} \|\mathbf{y} - X\boldsymbol{\beta}\|_2^2}
```

This is the geometric foundation of orthogonal projections and least squares.

> **Hinglish Intuition:** Actual market returns ek target hain. Model ke factors milkar jo returns explain kar sakte hain, unki range column space hai. OLS us range mein actual returns ke sabse kareeb fitted vector find karta hai.

### 7.2 Duplicate Columns and Perfect Multicollinearity

Suppose a regression matrix has two identical columns:

```math
\mathbf{x}_1 = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}, \qquad \mathbf{x}_2 = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}
```

The regression model contains:

```math
\mathbf{y} = \beta_1\mathbf{x}_1 + \beta_2\mathbf{x}_2 + \boldsymbol{\epsilon}
```

Since $\mathbf{x}_1 = \mathbf{x}_2$, we get:

```math
\mathbf{y} = (\beta_1 + \beta_2)\mathbf{x}_1 + \boldsymbol{\epsilon}
```

The model can identify the combined coefficient $\beta_1 + \beta_2$, but it cannot uniquely identify each coefficient separately. For example:

| $\beta_1$ | $\beta_2$ | Sum ($\beta_1 + \beta_2$) |
| :---: | :---: | :---: |
| $2$ | $3$ | $5$ |
| $1$ | $4$ | $5$ |
| $0$ | $5$ | $5$ |

This is called **perfect multicollinearity**.

**Consequences:**
- Individual coefficients are not uniquely identifiable.
- The design matrix has dependent columns ($\text{rank}(X) < n$).
- $X^T X$ is singular and non-invertible.
- Predictions ($\hat{\mathbf{y}} = X\hat{\boldsymbol{\beta}}$) can still be well-defined.

### 7.3 Factor Models

Factor models explain asset returns using factor returns:

```math
R_i = \beta_{i,1}F_1 + \beta_{i,2}F_2 + \epsilon_i
```

Where:
- $R_i$ = return of asset $i$.
- $F_1, F_2$ = factor returns.
- $\beta_{i,1}, \beta_{i,2}$ = factor exposures.

If factor columns contain redundant information, the factor matrix has reduced rank, making individual factor contributions difficult to identify uniquely.

### 7.4 Portfolio Constraints

Portfolio constraints can be expressed as:

```math
A\mathbf{w} = \mathbf{b}
```

Where:
- $\mathbf{w}$ = portfolio weights.
- $A$ = constraint coefficient matrix.
- $\mathbf{b}$ = target values.

Column-space membership ($\mathbf{b} \in \text{Col}(A)$) determines whether an exact portfolio weight vector exists. However, real portfolio problems also impose non-negativity, upper/lower bounds, and transaction costs, which column-space membership alone does not enforce.

---

## 8. Python Implementation

### 8.1 Matrix-Vector Multiplication via Linear Combination of Columns (From Scratch)

**Goal:** Calculate $A\mathbf{x}$ using Python lists and nested loops.

```python
A = [
    [1, 3],
    [2, 1]
]

x = [2, 3]

# Create output vector
result = [0, 0]

# j selects column
# i selects row
for j in range(len(x)):
    for i in range(len(A)):
        result[i] += A[i][j] * x[j]

print(result)
```

**Expected output:**

```text
[11, 7]
```

**Understand the key line:** `result[i] += A[i][j] * x[j]`
- `A[i][j]`: element from row `i`, column `j`.
- `x[j]`: coefficient corresponding to column `j`.
- `result[i]`: accumulated contribution.

> **Hinglish:** `j` column select karta hai aur `i` us column ke andar row select karta hai.

**Complexity:** For an $m \times n$ matrix, this takes $O(mn)$ time because every matrix entry contributes to the result once.

### 8.2 NumPy Implementation

```python
import numpy as np

A = np.array([
    [1, 3],
    [2, 1]
], dtype=float)

x = np.array([2, 3], dtype=float)

result = A @ x
print(result)
```

**Expected output:**

```text
[11.  7.]
```

The `@` operator performs matrix multiplication (equivalent here to `np.dot(A, x)`).

### 8.3 Column-Space Membership Using Rank Comparison

**Goal:** Check whether $\mathbf{b}$ belongs to $\text{Col}(A)$.

```python
import numpy as np

A = np.array([
    [1, 2],
    [3, 6]
], dtype=float)

b = np.array([5, 14], dtype=float)

# Append b as a new column
Ab = np.column_stack((A, b))

# Calculate ranks
rank_A = np.linalg.matrix_rank(A)
rank_Ab = np.linalg.matrix_rank(Ab)

print("Shape of augmented matrix:", Ab.shape)
print("Rank of A:", rank_A)
print("Rank of augmented matrix:", rank_Ab)

if rank_A == rank_Ab:
    print("System is consistent")
else:
    print("System is inconsistent")
```

**Expected output:**

```text
Shape of augmented matrix: (2, 3)
Rank of A: 1
Rank of augmented matrix: 2
System is inconsistent
```

**Understand `np.column_stack()`:** `Ab = np.column_stack((A, b))` appends vector `b` as an additional column, turning a $2 \times 2$ matrix and length-$2$ vector into a $2 \times 3$ augmented matrix.

> **Important Numerical Limitation:** `np.linalg.matrix_rank()` uses singular values and a numerical tolerance. For matrices with nearly dependent columns, computed rank can depend on that threshold.

### 8.4 SymPy Exact Verification

For small examples involving integer or rational values, SymPy provides exact symbolic calculations:

```python
import sympy as sp

A = sp.Matrix([
    [1, 2],
    [3, 6]
])

b = sp.Matrix([5, 14])

Ab = A.row_join(b)

rank_A = A.rank()
rank_Ab = Ab.rank()

print("Rank of A:", rank_A)
print("Rank of augmented matrix:", rank_Ab)

if rank_A == rank_Ab:
    print("Consistent")
else:
    print("Inconsistent")
```

**Expected output:**

```text
Rank of A: 1
Rank of augmented matrix: 2
Inconsistent
```

---

## 9. Numerical and Research Pitfalls

### 9.1 Floating-Point Tolerance
A mathematically dependent matrix may appear to have a different numerical rank if singular values are close to the numerical threshold. Always understand the tolerance used by the numerical routine.

### 9.2 Mathematical Validity vs. Numerical Stability
A mathematical statement may be exact, but its numerical computation may be sensitive to rounding. Nearly dependent columns can be difficult to distinguish numerically in regression and factor models.

### 9.3 Rank Does Not Mean Economic Usefulness
A full-rank matrix does not prove that its variables are economically useful or predictive. Linear algebra describes mathematical structure; empirical research must separately evaluate:
- Statistical evidence.
- Out-of-sample performance.
- Transaction costs.
- Robustness.
- Data leakage, look-ahead bias, and survivorship bias.

### 9.4 A Fitted Model Does Not Prove Tradable Alpha
Observation is not proof, statistical significance is not economic significance, and backtest performance is not a guarantee of future performance.

---

## 10. Common Mistakes

1. **Confusing a vector with its span.** A vector is one object; its span is a set of vectors.
2. **Assuming two columns always span a plane.** They span the plane in $\mathbb{R}^2$ only when they are linearly independent.
3. **Thinking rank gives exact direction.** Rank gives dimension, not the exact orientation of the column space.
4. **Confusing consistency with uniqueness.** Equal ranks guarantee at least one solution, not necessarily a unique solution.
5. **Thinking no exact solution means no least-squares solution.** Least squares can still find the closest fitted vector in $\text{Col}(A)$.
6. **Assuming duplicate regression columns make predictions impossible.** They prevent unique identification of individual coefficients, but predictions ($\hat{\mathbf{y}}$) can still be well-defined.

---

## 11. Practice Questions

> *Attempt these questions before requesting model solutions.*

### A. Conceptual Questions
1. **Easy:** Define a linear combination. What is the role of its coefficients?
2. **Easy:** What is the difference between a vector and its span?
3. **Medium:** Two non-zero vectors in $\mathbb{R}^2$ are scalar multiples of each other. What is their span?
4. **Medium:** Explain why $A\mathbf{x} = \mathbf{b}$ is solvable exactly when $\mathbf{b}$ belongs to the column space of $A$.
5. **Hard:** A matrix has $3$ columns but rank $2$. Can its columns span $\mathbb{R}^3$? Explain.

### B. Numerical Questions

**Q1.** Given:

```math
\mathbf{v}_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \qquad \mathbf{v}_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}
```

Calculate $3\mathbf{v}_1 + 4\mathbf{v}_2$.

**Q2.** Given:

```math
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}, \qquad \mathbf{x} = \begin{bmatrix} 2 \\ 1 \end{bmatrix}
```

Calculate $A\mathbf{x}$ and state the dimension of $\text{Col}(A)$.

**Q3.** Given:

```math
A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 5 \\ 14 \end{bmatrix}
```

Determine whether $\mathbf{b} \in \text{Col}(A)$. Show the rank comparison.

### C. Coding Questions
- **Coding Q1:** Write a Python function that calculates $A\mathbf{x}$ using nested loops without NumPy (Input: rectangular matrix as list of lists and compatible vector; Output: product as a list).
- **Coding Q2:** Use NumPy to check whether a target vector belongs to the column space by comparing `np.linalg.matrix_rank(A)` with `np.linalg.matrix_rank(np.column_stack((A, b)))`.

---

## 12. Quant Researcher Interview Questions

| No. | Interview Question | Difficulty | Firm Type |
| :---: | :--- | :---: | :--- |
| 1 | Explain why $A\mathbf{x} = \mathbf{b}$ is solvable iff $\mathbf{b}$ belongs to the column space of $A$. | Medium | Bank |
| 2 | A matrix has $6$ columns and rank $4$. What is the dimension of its column space? What does this mean? | Easy | Prop firm |
| 3 | Can a matrix with $3$ columns span $\mathbb{R}^4$? Prove your answer. | Medium | Quant research |
| 4 | If two columns of a regression design matrix are identical, what happens to coefficient identifiability? Can predictions still be made? | Hard | Hedge fund |
| 5 | Why does least squares find a fitted vector in the column space even when the observed target is outside it? | Hard | Quant research |

---

## 13. Cheat Sheet

### Formulas to Memorize

1. **Linear combination:**

```math
c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k
```

2. **Vector equation and matrix equation:**

```math
x_1\mathbf{a}_1 + \cdots + x_n\mathbf{a}_n = \mathbf{b} \iff A\mathbf{x} = \mathbf{b}
```

3. **Column space:**

```math
\text{Col}(A) = \text{Span}(\mathbf{a}_1, \ldots, \mathbf{a}_n)
```

4. **Column-space membership:**

```math
A\mathbf{x} = \mathbf{b} \text{ is consistent} \iff \mathbf{b} \in \text{Col}(A)
```

5. **Consistency using rank:**

```math
\text{rank}(A) = \text{rank}([A \mid \mathbf{b}])
```

6. **Column-space dimension:**

```math
\dim(\text{Col}(A)) = \text{rank}(A)
```

7. **Rank–nullity theorem:**

```math
\text{rank}(A) + \text{nullity}(A) = n
```

### Three-Line Hinglish Revision

1. Matrix multiplication $A\mathbf{x}$ ka matlab columns ka linear combination hai.
2. Column space batata hai ki matrix ke columns se kaun-kaun se vectors create ho sakte hain.
3. Agar $\mathbf{b}$, column space mein nahi hai, toh $A\mathbf{x} = \mathbf{b}$ ka exact solution nahi hoga.

---

## 14. Essential Extensions & Bridges to Lesson 5

### 14.1 Geometric Meaning of $\text{Col}(A)$ in 3D ($\mathbb{R}^3$)

When a matrix $A$ has $3$ rows ($A \in \mathbb{R}^{3 \times n}$), its column space lives inside 3D space ($\mathbb{R}^3$) and depends on $\text{rank}(A)$:

| $\text{rank}(A)$ | $\dim(\text{Col}(A))$ | Geometric Shape in $\mathbb{R}^3$ |
| :---: | :---: | :--- |
| $0$ | $0$ | Origin point $(0, 0, 0)$ only |
| $1$ | $1$ | A straight line passing through $(0, 0, 0)$ |
| $2$ | $2$ | A flat 2D plane passing through $(0, 0, 0)$ |
| $3$ | $3$ | The entire 3D space $\mathbb{R}^3$ |

### 14.2 How to Find a Basis for $\text{Col}(A)$ Using RREF

A classic trap is taking the pivot columns from the *reduced* matrix $\text{RREF}(A)$ instead of the *original* matrix $A$.
- **Rule:** Row operations change the column space of a matrix!
- **Correct Procedure:**
  1. Reduce $A$ to $\text{RREF}(A)$ and note which column indices contain pivots (e.g., Column 1 and Column 3).
  2. Go back to the **original matrix $A$** and extract those exact columns ($\mathbf{a}_1$ and $\mathbf{a}_3$). Those original columns form a valid basis for $\text{Col}(A)$.

### 14.3 Preview of the Four Fundamental Subspaces

Every $m \times n$ matrix $A$ defines four core subspaces that govern linear systems and optimization:
1. **Column Space $\text{Col}(A) \subseteq \mathbb{R}^m$:** Dimension $= r$ ($\text{rank}$). All reachable outputs $A\mathbf{x}$.
2. **Null Space $N(A) \subseteq \mathbb{R}^n$:** Dimension $= n - r$ ($\text{nullity}$). All inputs mapped to $\mathbf{0}$ ($A\mathbf{x} = \mathbf{0}$).
3. **Row Space $\text{Row}(A) = \text{Col}(A^T) \subseteq \mathbb{R}^n$:** Dimension $= r$. Span of the rows of $A$.
4. **Left Null Space $N(A^T) \subseteq \mathbb{R}^m$:** Dimension $= m - r$. Solutions to $A^T\mathbf{y} = \mathbf{0}$.
