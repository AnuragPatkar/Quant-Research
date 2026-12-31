# Linear Algebra — Lesson 6: Matrix Algebra & Matrix Multiplication

**Track:** CORE | **Status:** Completed | **Module:** Quant Research Foundation

* **Time needed:** 2–3 hours for learning and revision.
* **Prerequisites:** Systems of equations, vectors, dot product, span, linear independence, and matrix dimensions.
* **Why it matters for Quant Research:** Matrices are used to represent asset returns, covariance, factor exposures, portfolio risk, regression, and optimization. Matrix multiplication is one of the core operations behind these models.

---

## Table of Contents
1. [Intuition: What is Matrix Algebra?](#1-intuition-what-is-matrix-algebra)
2. [Matrix Dimensions](#2-matrix-dimensions)
3. [Matrix Addition and Scalar Multiplication](#3-matrix-addition-and-scalar-multiplication)
4. [Matrix Multiplication](#4-matrix-multiplication)
5. [Important Properties of Matrix Multiplication](#5-important-properties-of-matrix-multiplication)
6. [Transpose of a Matrix](#6-transpose-of-a-matrix)
7. [Gram Matrix: Why $AA^T$ Is Not Necessarily Identity](#7-gram-matrix-why-aat-is-not-necessarily-identity)
8. [Symmetric Matrices and Covariance Matrices](#8-symmetric-matrices-and-covariance-matrices)
9. [Quant Finance Application 1: Portfolio Returns](#9-quant-finance-application-1-portfolio-returns)
10. [Quant Finance Application 2: Portfolio Variance](#10-quant-finance-application-2-portfolio-variance)
11. [Quant Finance Application 3: Factor Covariance Model](#11-quant-finance-application-3-factor-covariance-model)
12. [Python Implementation from Scratch](#12-python-implementation-from-scratch)
13. [NumPy Implementation](#13-numpy-implementation)
14. [Common Pitfalls](#14-common-pitfalls)
15. [Practice Questions](#15-practice-questions)
16. [Quant Researcher Interview Questions](#16-quant-researcher-interview-questions)
17. [Lesson 6 Cheat Sheet](#17-lesson-6-cheat-sheet)

---

## 1. Intuition: What is Matrix Algebra?

### English
A **matrix** is a rectangular arrangement of numbers. Matrix algebra gives us rules to combine, transform, and calculate with these arrangements.

Think of a matrix as a structured data container. For example, suppose we have daily returns of three assets over four days:

$$
R = \begin{bmatrix} 0.01 & 0.02 & -0.01 \\\\ 0.02 & -0.01 & 0.03 \\\\ -0.01 & 0.01 & 0.02 \\\\ 0.03 & 0.02 & 0.01 \end{bmatrix}
$$

Here:
* **Rows** represent dates.
* **Columns** represent assets.
* **Each entry** represents an asset's return on a particular date.

### Hinglish
Dost, imagine tumhare paas 3 stocks hain aur unke 4 days ke returns hain.

Matrix ek organized register ki tarah hai:
* Har **row** ek trading day.
* Har **column** ek asset.
* Har **cell** us asset ka us din ka return.

Matrix algebra humein is data par systematic calculations karne deta hai.

---

## 2. Matrix Dimensions

A matrix's dimension is written as:

$$
m \times n
$$

where:
* $m$ = number of rows.
* $n$ = number of columns.

**Example:**

$$
A = \begin{bmatrix} 1 & 2 & 3 \\\\ 4 & 5 & 6 \end{bmatrix}
$$

This is a $2 \times 3$ matrix (two rows and three columns).

### Important Matrix Types

| Type | Meaning |
| :--- | :--- |
| **Row matrix** | One row ($1 \times n$) |
| **Column matrix** | One column ($m \times 1$) |
| **Square matrix** | Same number of rows and columns ($n \times n$) |
| **Zero matrix** | Every entry is zero |
| **Identity matrix** | Ones on the main diagonal, zeros elsewhere |
| **Diagonal matrix** | All off-diagonal entries are zero |
| **Symmetric matrix** | $A^T = A$ |

**Identity matrix example:**

$$
I_2 = \begin{bmatrix} 1 & 0 \\\\ 0 & 1 \end{bmatrix}
$$

It acts like the number $1$ in ordinary multiplication:

$$
AI = IA = A
$$

---

## 3. Matrix Addition and Scalar Multiplication

### A. Matrix Addition
Two matrices can be added **only if they have the same dimensions**.

$$
A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix}, \quad B = \begin{bmatrix} 5 & 6 \\\\ 7 & 8 \end{bmatrix}
$$

Then:

$$
A + B = \begin{bmatrix} 1+5 & 2+6 \\\\ 3+7 & 4+8 \end{bmatrix} = \begin{bmatrix} 6 & 8 \\\\ 10 & 12 \end{bmatrix}
$$

* **Why same dimensions?** Every entry in $A$ needs a corresponding entry in $B$.
* **Hinglish:** Dono matrices ke corresponding positions match hone chahiye. Ek $2 \times 2$ aur ek $3 \times 2$ matrix ko directly add nahi kar sakte.

### B. Scalar Multiplication
A scalar is an ordinary number:

$$
3A = 3 \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 3 & 6 \\\\ 9 & 12 \end{bmatrix}
$$

Every element is multiplied by $3$.

---

## 4. Matrix Multiplication

This is the most important operation in this lesson.

### Rule: Inner Dimensions Must Match
Suppose:

$$
A_{m \times n}, \quad B_{p \times q}
$$

Then $AB$ is possible only if:

$$
\boxed{n = p}
$$

The resulting matrix has dimensions:

$$
\boxed{m \times q}
$$

**Example:**

$$
A_{2 \times 3} \times B_{3 \times 4} = C_{2 \times 4}
$$

* **Inner dimensions:** $3$ and $3$ match.
* **Outer dimensions:** $2$ and $4$ determine the result's shape ($2 \times 4$).

### How Do We Calculate Each Element?
Each output element comes from the dot product of **Row of $A$ $\times$ Column of $B$**:

$$
C_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj}
$$

Where:
* $i$ identifies the row of $A$.
* $j$ identifies the column of $B$.
* $k$ runs through the matching elements for the dot product.

### Worked Numerical Example

$$
A = \begin{bmatrix} 2 & 3 \\\\ 1 & 4 \end{bmatrix}, \quad B = \begin{bmatrix} 5 & 1 \\\\ 2 & 3 \end{bmatrix}
$$

Calculate $C = AB$:

* **First element ($C_{11}$):** $2(5) + 3(2) = 16$
* **Second element ($C_{12}$):** $2(1) + 3(3) = 11$
* **Third element ($C_{21}$):** $1(5) + 4(2) = 13$
* **Fourth element ($C_{22}$):** $1(1) + 4(3) = 13$

Therefore:

$$
\boxed{ AB = \begin{bmatrix} 16 & 11 \\\\ 13 & 13 \end{bmatrix} }
$$

### Why Is Matrix Multiplication Not Element-Wise Multiplication?
Matrix multiplication uses row-column dot products, whereas **element-wise (Hadamard) multiplication** multiplies entries at matching positions:

$$
A \odot B = \begin{bmatrix} 2(5) & 3(1) \\\\ 1(2) & 4(3) \end{bmatrix} = \begin{bmatrix} 10 & 3 \\\\ 2 & 12 \end{bmatrix}
$$

In NumPy:
* `A @ B` = matrix multiplication.
* `A * B` = element-wise multiplication.

---

## 5. Important Properties of Matrix Multiplication

### A. Associativity

$$
\boxed{(AB)C = A(BC)}
$$

If the dimensions are compatible, grouping can change without changing the answer.

### B. Distributivity

$$
A(B + C) = AB + AC
$$

### C. Identity

$$
AI = IA = A
$$

### D. Non-Commutativity
This is particularly important:

$$
\boxed{AB \neq BA \quad \text{in general}}
$$

Consider:

$$
A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix}, \quad B = \begin{bmatrix} 5 & 6 \\\\ 7 & 8 \end{bmatrix}
$$

Then:

$$
AB = \begin{bmatrix} 19 & 22 \\\\ 43 & 50 \end{bmatrix} \quad \text{but} \quad BA = \begin{bmatrix} 23 & 34 \\\\ 31 & 46 \end{bmatrix}
$$

They are different.

> **Hinglish:** Matrix multiplication mein order important hai. Jaise cricket mein bowler aur batsman ke roles swap karne se same outcome guaranteed nahi hota.

---

## 6. Transpose of a Matrix

**Transpose** means converting rows into columns and columns into rows.

**Notation:** $A^T$

**Example:**

$$
A = \begin{bmatrix} 1 & 2 & 3 \\\\ 4 & 5 & 6 \end{bmatrix} \implies A^T = \begin{bmatrix} 1 & 4 \\\\ 2 & 5 \\\\ 3 & 6 \end{bmatrix}
$$

A $2 \times 3$ matrix becomes a $3 \times 2$ matrix.

### Important Transpose Properties

$$
(A^T)^T = A
$$

$$
(A + B)^T = A^T + B^T
$$

$$
(cA)^T = cA^T
$$

**Most important:**

$$
\boxed{(AB)^T = B^T A^T}
$$

Notice that the **order reverses**.

### Why Does the Order Reverse?
Matrix multiplication combines rows of the first matrix with columns of the second. After transposition, rows and columns exchange roles, so the second matrix's transpose must come first.

This property is essential in covariance calculations and portfolio variance.

---

## 7. Gram Matrix: Why $AA^T$ Is Not Necessarily Identity

Suppose:

$$
A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix} \implies A^T = \begin{bmatrix} 1 & 3 \\\\ 2 & 4 \end{bmatrix}
$$

Therefore:

$$
AA^T = \begin{bmatrix} 1(1) + 2(2) & 1(3) + 2(4) \\\\ 3(1) + 4(2) & 3(3) + 4(4) \end{bmatrix} = \begin{bmatrix} 5 & 11 \\\\ 11 & 25 \end{bmatrix}
$$

This is a **Gram matrix**. It records dot products between the rows of $A$. For rows $r_1, r_2$:

$$
G = \begin{bmatrix} r_1 \cdot r_1 & r_1 \cdot r_2 \\\\ r_2 \cdot r_1 & r_2 \cdot r_2 \end{bmatrix}
$$

### Properties of a Gram Matrix
1. **Symmetric:** $G^T = G$
2. **Positive semidefinite:** $x^T G x \geq 0$
3. **Not necessarily identity:** For $AA^T = I$, the rows of $A$ must be **orthonormal**:
   * Each row must have unit length ($\|r_i\| = 1$).
   * Different rows must be perpendicular ($r_i \cdot r_j = 0$ for $i \neq j$).

> **Quant connection:** Gram matrices appear in linear regression, feature relationships, kernel methods, and covariance-related calculations.

---

## 8. Symmetric Matrices and Covariance Matrices

A square matrix $A$ is **symmetric** if:

$$
\boxed{A^T = A}
$$

**Example:**

$$
\Sigma = \begin{bmatrix} 0.09 & 0.02 \\\\ 0.02 & 0.04 \end{bmatrix}
$$

Its transpose is identical, so it is symmetric.

### Why Is a Covariance Matrix Symmetric?
Recall:

$$
\text{Cov}(X, Y) = E[(X - E[X])(Y - E[Y])]
$$

Since multiplication of ordinary numbers is commutative:

$$
\text{Cov}(X, Y) = \text{Cov}(Y, X)
$$

Therefore, a covariance matrix is symmetric. For two assets:

$$
\Sigma = \begin{bmatrix} \text{Var}(R_1) & \text{Cov}(R_1, R_2) \\\\ \text{Cov}(R_2, R_1) & \text{Var}(R_2) \end{bmatrix}
$$

The two off-diagonal elements are equal.

> **Hinglish:** Asset 1 aur Asset 2 ka covariance same hota hai, chahe tum $\text{Cov}(1,2)$ likho ya $\text{Cov}(2,1)$. Isliye covariance matrix symmetric hoti hai.

---

## 9. Quant Finance Application 1: Portfolio Returns

Suppose we have $T$ trading days and $N$ assets. Define:
* $R_{T \times N}$ = matrix of asset returns.
* $w_{N \times 1}$ = portfolio weights vector.

Portfolio return for every day is:

$$
\boxed{r_p = Rw}
$$

**Dimensions:**

$$
(T \times N)(N \times 1) = T \times 1
$$

The output is a column vector containing portfolio returns for all $T$ days.

### Numerical Example
Suppose:

$$
R = \begin{bmatrix} 0.02 & 0.01 \\\\ -0.01 & 0.03 \\\\ 0.01 & 0.02 \end{bmatrix}, \quad w = \begin{bmatrix} 0.4 \\\\ 0.6 \end{bmatrix}
$$

Then:

$$
Rw = \begin{bmatrix} 0.02(0.4) + 0.01(0.6) \\\\ -0.01(0.4) + 0.03(0.6) \\\\ 0.01(0.4) + 0.02(0.6) \end{bmatrix} \implies \boxed{ r_p = \begin{bmatrix} 0.014 \\\\ 0.014 \\\\ 0.016 \end{bmatrix} }
$$

So the portfolio daily returns are **1.4%**, **1.4%**, and **1.6%**.

---

## 10. Quant Finance Application 2: Portfolio Variance

This is one of the most important formulas in portfolio mathematics:

$$
\boxed{\sigma_p^2 = w^T \Sigma w}
$$

Where:
* $w$ = portfolio weight vector.
* $\Sigma$ = covariance matrix of asset returns.
* $\sigma_p^2$ = portfolio variance.

### Worked Numerical Example
Given:

$$
w = \begin{bmatrix} 0.4 \\\\ 0.6 \end{bmatrix}, \quad \Sigma = \begin{bmatrix} 0.09 & 0.02 \\\\ 0.02 & 0.04 \end{bmatrix}
$$

**Step 1:** Calculate $\Sigma w$:

$$
\Sigma w = \begin{bmatrix} 0.09(0.4) + 0.02(0.6) \\\\ 0.02(0.4) + 0.04(0.6) \end{bmatrix} = \begin{bmatrix} 0.048 \\\\ 0.032 \end{bmatrix}
$$

**Step 2:** Calculate $w^T (\Sigma w)$:

$$
w^T \Sigma w = \begin{bmatrix} 0.4 & 0.6 \end{bmatrix} \begin{bmatrix} 0.048 \\\\ 0.032 \end{bmatrix} = 0.4(0.048) + 0.6(0.032)
$$

$$
\boxed{\sigma_p^2 = 0.0384}
$$

**Portfolio volatility:**

$$
\sigma_p = \sqrt{0.0384} \approx 0.196
$$

That is approximately **19.6%**, assuming the input covariance values are in return-squared units and use the same time frequency.

> **Important:** Variance and volatility are different. Variance is measured in squared return units; volatility is its square root.

---

## 11. Quant Finance Application 3: Factor Covariance Model

In quantitative research, asset returns are often represented through factors. A common covariance model is:

$$
\boxed{\Sigma = B \Sigma_f B^T + D}
$$

Where:
* $B$ = asset factor exposure matrix.
* $\Sigma_f$ = factor covariance matrix.
* $B^T$ = transpose of factor exposure matrix.
* $D$ = specific/idiosyncratic risk covariance matrix.

### Dimensions Check ($N$ Assets, $K$ Factors)

| Matrix | Dimensions |
| :--- | :--- |
| $B$ | $N \times K$ |
| $\Sigma_f$ | $K \times K$ |
| $B^T$ | $K \times N$ |
| $D$ | $N \times N$ |

Check multiplication:

$$
(N \times K)(K \times K)(K \times N) = N \times N
$$

So the final covariance matrix has the required $N \times N$ dimensions.

* **Why useful?** For a large universe of assets, estimating every pairwise covariance directly can be noisy. A factor model provides a structured way to estimate covariance through a smaller number of common factors plus specific risk.
* **Theory versus reality:** Factor models depend on the choice of factors, estimation window, and assumptions about residual risk. They do not automatically eliminate estimation error.

---

## 12. Python Implementation from Scratch

Let's implement matrix multiplication ($AB$) without NumPy using nested loops.

```python
def matrix_multiplication(A, B):
    A_row = len(A)
    A_col = len(A[0])

    B_row = len(B)
    B_col = len(B[0])

    # Check dimension compatibility
    if A_col != B_row:
        raise ValueError("Incompatible dimensions")

    # Create output matrix
    result = [
        [0 for _ in range(B_col)]
        for _ in range(A_row)
    ]

    # Matrix multiplication
    for i in range(A_row):
        for j in range(B_col):
            for k in range(A_col):
                result[i][j] += A[i][k] * B[k][j]

    return result


A = [
    [2, 3],
    [1, 4]
]

B = [
    [5, 1],
    [2, 3]
]

print(matrix_multiplication(A, B))
```

**Expected output:**
```text
[[16, 11], [13, 13]]
```

### Understand the Three Loops

| Loop | Purpose |
| :--- | :--- |
| `i` | Selects a row of $A$ |
| `j` | Selects a column of $B$ |
| `k` | Performs the dot product |

The most important line:
```python
result[i][j] += A[i][k] * B[k][j]
```

> **Hinglish:** $A$ ki selected row aur $B$ ke selected column ke corresponding elements multiply karke add karte hain. Isi se ek output cell calculate hota hai.

### Complexity
For an $m \times n$ matrix multiplied by an $n \times p$ matrix:
* **Time complexity:** $O(mnp)$
* **Output space:** $O(mp)$

The basic implementation uses three nested loops. NumPy uses optimized lower-level implementations (BLAS/LAPACK) and is much faster for large matrices.

---

## 13. NumPy Implementation

In practical quant research, we generally use NumPy.

```python
import numpy as np

A = np.array([
    [2, 3],
    [1, 4]
])

B = np.array([
    [5, 1],
    [2, 3]
])

# Matrix multiplication
C = A @ B

print("A shape:", A.shape)
print("B shape:", B.shape)
print("C shape:", C.shape)

print("Result:")
print(C)
```

**Expected output:**
```text
A shape: (2, 2)
B shape: (2, 2)
C shape: (2, 2)
Result:
[[16 11]
 [13 13]]
```

### Important NumPy Operations

| Operation | NumPy Syntax |
| :--- | :--- |
| Matrix multiplication | `A @ B` |
| Element-wise multiplication | `A * B` |
| Transpose | `A.T` |
| Matrix addition | `A + B` |
| Scalar multiplication | `3 * A` |
| Identity matrix | `np.eye(3)` |
| Matrix dimensions | `A.shape` |
| Dot product | `np.dot(A, B)` |

### Verify Portfolio Variance Using NumPy

```python
import numpy as np

weights = np.array([0.4, 0.6])

covariance = np.array([
    [0.09, 0.02],
    [0.02, 0.04]
])

portfolio_variance = weights.T @ covariance @ weights
portfolio_volatility = np.sqrt(portfolio_variance)

print("Variance:", portfolio_variance)
print("Volatility:", portfolio_volatility)
```

**Expected output:**
```text
Variance: 0.0384
Volatility: 0.19595917942265423
```

**How `weights.T @ covariance @ weights` evaluates:**
1. `weights.T @ covariance` produces a 1D row-like vector.
2. Multiplying that vector by `weights` computes the final dot product.
3. The result is a single scalar: **portfolio variance**.

---

## 14. Common Pitfalls

| Mistake | Correct Understanding |
| :--- | :--- |
| Adding matrices with different dimensions | Addition requires identical dimensions |
| Multiplying matrices without checking dimensions | Inner dimensions must match ($n = p$) |
| Assuming $AB = BA$ | Matrix multiplication is generally non-commutative |
| Confusing `A * B` and `A @ B` | Element-wise multiplication vs. matrix multiplication |
| Calling $AA^T$ identity | It is a Gram matrix; identity requires orthonormal rows |
| Confusing variance with volatility | Volatility is the square root of variance ($\sigma = \sqrt{\sigma^2}$) |
| Using `B_row` for the output-column loop | Use `B_col` |
| Forgetting transpose reverses product order | $(AB)^T = B^T A^T$ |

### Research Pitfalls
* Covariance estimates depend heavily on the data window and return frequency.
* Incorrect asset alignment can produce misleading covariance calculations.
* Missing data and inconsistent return observations can distort estimates.
* A mathematically valid matrix calculation does not guarantee an economically meaningful model.
* Backtest results must still account for transaction costs, slippage, market impact, and out-of-sample performance.

---

## 15. Practice Questions

*These are for independent recall. Answers are deliberately not included.*

### A. Conceptual Questions
1. **Easy:** What is the difference between a $3 \times 2$ matrix and a $2 \times 3$ matrix?
2. **Easy:** Why must the number of columns of $A$ equal the number of rows of $B$ for $AB$?
3. **Medium:** Why is matrix multiplication generally non-commutative?
4. **Medium:** Why does $(AB)^T = B^T A^T$ reverse the order?
5. **Hard:** Explain why covariance matrices are symmetric and positive semidefinite.

### B. Numerical Questions
6. Calculate $AB$ and $BA$ for:

$$
A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix}, \quad B = \begin{bmatrix} 2 & 0 \\\\ 1 & 3 \end{bmatrix}
$$

7. Given $A$ of dimension $4 \times 3$ and $B$ of dimension $3 \times 5$, find the dimension of $AB$. Is $BA$ possible?
8. Given:

$$
w = \begin{bmatrix} 0.3 \\\\ 0.7 \end{bmatrix}, \quad \Sigma = \begin{bmatrix} 0.16 & 0.04 \\\\ 0.04 & 0.09 \end{bmatrix}
$$

Calculate portfolio variance and volatility.

### C. Coding Questions
9. Write a matrix multiplication function from scratch that:
   * Supports rectangular matrices.
   * Checks dimension compatibility.
   * Returns the correct result.
10. Create a $3 \times 2$ matrix in NumPy, calculate $AA^T$, and print:
    * `A`
    * `A.T`
    * `A @ A.T`
    * The shape of each matrix.

---

## 16. Quant Researcher Interview Questions

*Try answering these verbally or in writing. No model answers until you attempt them.*

| Question | Difficulty | Interview Context |
| :--- | :--- | :--- |
| 1. Explain matrix multiplication using portfolio returns. | Easy | Quant Research |
| 2. Why is a covariance matrix symmetric? | Easy | Quant Research |
| 3. Prove that $(AB)^T = B^T A^T$. | Medium | Quant Research |
| 4. What does positive semidefinite mean for a covariance matrix? | Medium | Risk / Portfolio |
| 5. Why can covariance matrix estimation become unstable with many assets? | Hard | Quant Research |
| 6. Explain the factor covariance model $\Sigma = B \Sigma_f B^T + D$. | Hard | Hedge Fund |
| 7. How would you calculate portfolio variance efficiently for 1,000 assets? | Hard | Quant Developer |

---

## 17. Lesson 6 Cheat Sheet

### Formulas to Memorize

| Concept | Formula |
| :--- | :--- |
| **Matrix multiplication** | $C_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj}$ |
| **Dimensions** | $(m \times n)(n \times p) = m \times p$ |
| **Identity** | $AI = IA = A$ |
| **Transpose of product** | $(AB)^T = B^T A^T$ |
| **Symmetric matrix** | $A^T = A$ |
| **Gram matrix** | $G = AA^T$ |
| **Portfolio return** | $r_p = Rw$ |
| **Portfolio variance** | $\sigma_p^2 = w^T \Sigma w$ |
| **Factor covariance** | $\Sigma = B \Sigma_f B^T + D$ |

### Three-Line Hinglish Revision
1. Matrix multiplication mein $A$ ki row aur $B$ ke column ka dot product hota hai; inner dimensions match hone chahiye.
2. Matrix multiplication ka order generally change nahi kar sakte, aur transpose of product mein order reverse hota hai.
3. Quant finance mein matrix multiplication portfolio returns, covariance, risk, aur factor models ka foundation hai.
