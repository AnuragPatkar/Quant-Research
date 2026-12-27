# Linear Algebra — Lesson 5: Linear Independence, Basis & Dimension

**Priority:** CORE  
**Course:** Quant Finance Full Syllabus  
**Status:** Completed  
**Date:** 27 December 2026

---

## 1. Why This Topic Matters

In Quant Research, we frequently work with:

- Multiple correlated features in regression.
- Financial assets and their return vectors.
- Covariance and correlation matrices.
- Factor models.
- Portfolio optimization.
- Dimensionality reduction.

A central question is:

**Are all our variables providing genuinely independent information, or are some of them redundant?**

Linear independence, basis, and dimension help us answer this question mathematically.

### Hinglish Intuition

Maan lo tumhare paas 5 cricket players hain, lekin unmein se 2 players exactly same role aur contribution pattern repeat kar rahe hain.

Tumhare paas 5 players hain, lekin genuinely independent roles sirf 3 ho sakte hain.

Linear Algebra mein bhi columns ki total count aur independent information ki count alag ho sakti hai.

---

## 2. Linear Independence

### 2.1 Linear Combination

Suppose we have vectors:

$$
v_1, v_2, \ldots, v_k
$$

A linear combination is:

$$
c_1v_1 + c_2v_2 + \cdots + c_kv_k
$$

Here:

- $v_i$: vectors.
- $c_i$: scalar coefficients.
- $k$: number of vectors.

The coefficients can be any real numbers unless specified otherwise.

#### Example

Let:

$$
v_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad v_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}
$$

Then:

$$
3v_1 + 5v_2 = 3\begin{bmatrix} 1 \\ 0 \end{bmatrix} + 5\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 3 \\ 5 \end{bmatrix}
$$

We created a new vector using a linear combination.

### 2.2 Definition of Linear Independence

A set of vectors is linearly independent if:

$$
c_1v_1 + c_2v_2 + \cdots + c_kv_k = 0
$$

has only the trivial solution:

$$
c_1 = c_2 = \cdots = c_k = 0
$$

If there is any non-zero coefficient solution, the vectors are linearly dependent.

#### Example: Independent Vectors

$$
v_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad v_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}
$$

Set:

$$
c_1v_1 + c_2v_2 = 0
$$

This gives:

$$
\begin{bmatrix} c_1 \\ c_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
$$

Therefore:

$$
c_1 = 0, \quad c_2 = 0
$$

Only the trivial solution exists.

**Conclusion:** The vectors are linearly independent.

#### Example: Dependent Vectors

$$
v_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}, \quad v_2 = \begin{bmatrix} 2 \\ 4 \end{bmatrix}
$$

Notice:

$$
v_2 = 2v_1
$$

Therefore:

$$
2v_1 - v_2 = 0
$$

Here, coefficients $c_1 = 2$ and $c_2 = -1$ are not both zero.

**Conclusion:** The vectors are linearly dependent. One vector can be generated from the other.

### 2.3 Visual Intuition

Independent vectors:

```text
       y
       |
       |    /
       |   /
       |  /
       | /
-------+---------- x
       |
```

Two non-zero vectors pointing in different directions in 2D are independent.

Dependent vectors:

```text
       y
       |
       |     /
       |    /
       |   /
       |  /
-------+---------- x
       |
```

Two non-zero vectors on the same line are dependent.

#### Important Facts

1. A set containing the zero vector is always dependent.
2. Any set containing more vectors than the dimension of its vector space must be dependent.
3. A subset of a linearly independent set is also independent.
4. A superset of a dependent set remains dependent.
5. Two vectors are dependent if one is a scalar multiple of the other.

---

## 3. Matrix Test for Linear Independence

Suppose vectors are columns of a matrix:

$$
A = \begin{bmatrix}
\vert & \vert & & \vert \\
v_1 & v_2 & \cdots & v_n \\
\vert & \vert & & \vert
\end{bmatrix}
$$

The linear combination equation becomes:

$$
c_1v_1 + c_2v_2 + \cdots + c_nv_n = 0
$$

In matrix notation:

$$
Ac = 0
$$

where:

$$
c = \begin{bmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{bmatrix}
$$

The columns are linearly independent if and only if:

$$
Ac = 0 \implies c = 0
$$

Equivalently:

$$
\boxed{\text{rank}(A) = n}
$$

Here $n$ is the number of columns.

If:

$$
\text{rank}(A) < n
$$

then the columns are linearly dependent.

### Example

$$
A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}
$$

Second column is twice the first column.

$$
\text{rank}(A) = 1
$$

Number of columns $= 2$. Since $1 < 2$, the columns are dependent.

### Hinglish

Rank batata hai ki matrix mein kitne independent columns hain.

Agar 4 columns hain aur rank 3 hai, toh 3 independent directions hain aur 1 column redundant hai.

---

## 4. Basis

A basis is a set of vectors satisfying two conditions:

1. The vectors must be linearly independent.
2. The vectors must span the entire vector space.

Both conditions are necessary.

$$
\boxed{\text{Basis} = \text{Linear Independence} + \text{Spanning}}
$$

### 4.1 Standard Basis of $\mathbb{R}^2$

$$
e_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad e_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}
$$

These vectors are independent. They can also generate every vector in $\mathbb{R}^2$:

$$
\begin{bmatrix} x \\ y \end{bmatrix} = x\begin{bmatrix} 1 \\ 0 \end{bmatrix} + y\begin{bmatrix} 0 \\ 1 \end{bmatrix}
$$

Therefore:

$$
\boxed{\lbrace e_1, e_2 \rbrace \text{ is a basis of } \mathbb{R}^2}
$$

### 4.2 Why Spanning Alone Is Insufficient

Consider:

$$
v_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \quad v_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \quad v_3 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}
$$

These vectors span $\mathbb{R}^2$. But:

$$
v_3 = v_1 + v_2
$$

So they are dependent. They are not a basis.

### 4.3 Why Independence Alone Is Insufficient

Consider only:

$$
v_1 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}
$$

This single vector is independent.

But it cannot generate every vector in $\mathbb{R}^2$. It only generates vectors on the $x$-axis. Therefore, it is not a basis of $\mathbb{R}^2$.

### 4.4 Can Two Bases Contain Different Vectors?

Yes. For $\mathbb{R}^2$, consider:

$$
B_1 = \Bigl\lbrace \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \begin{bmatrix} 0 \\ 1 \end{bmatrix} \Bigr\rbrace
$$

And:

$$
B_2 = \Bigl\lbrace \begin{bmatrix} 1 \\ 1 \end{bmatrix}, \begin{bmatrix} 1 \\ -1 \end{bmatrix} \Bigr\rbrace
$$

Both sets are independent and span $\mathbb{R}^2$. They contain different vectors, but each contains two vectors.

**Important theorem:** Every basis of a finite-dimensional vector space has the same number of vectors.

---

## 5. Dimension

The dimension of a vector space is the number of vectors in any basis of that space.

$$
\boxed{\dim(V) = \text{number of vectors in a basis of } V}
$$

Examples:

| Vector Space | Dimension |
| :--- | :---: |
| $\mathbb{R}^1$ | 1 |
| $\mathbb{R}^2$ | 2 |
| $\mathbb{R}^3$ | 3 |
| $\mathbb{R}^5$ | 5 |

$\mathbb{R}^2$ has dimension 2 because two independent vectors are sufficient to generate the entire space.

$\mathbb{R}^3$ has dimension 3 because three independent directions are required.

### Important Distinction

- **Number of columns:** Total vectors supplied.
- **Rank:** Number of independent columns.
- **Dimension of column space:** $\text{rank}(A)$.
- **Dimension of null space:** $\text{nullity}(A)$.

---

## 6. Rank and Nullity Connection

Consider a matrix:

$$
A \in \mathbb{R}^{m \times n}
$$

Here:

- $m$: number of rows.
- $n$: number of columns.
- $\text{rank}(A)$: number of independent columns.
- $\text{nullity}(A)$: dimension of the null space.

The Rank-Nullity Theorem states:

$$
\boxed{\text{rank}(A) + \text{nullity}(A) = n}
$$

Or:

$$
\boxed{\text{nullity}(A) = n - \text{rank}(A)}
$$

Remember: $n$ means the number of columns.

### Example

Suppose:

- Number of columns $= 5$.
- Rank $= 3$.

Then:

$$
\text{Nullity} = 5 - 3 = 2
$$

Interpretation:

- Three independent column directions.
- Two free-variable directions in the null space.

### Special Cases

**Full column rank:**

$$
\text{rank}(A) = n
$$

Then:

$$
\text{nullity}(A) = 0
$$

Only the zero vector solves $Ax = 0$.

**Rank deficient:**

$$
\text{rank}(A) < n
$$

Then:

$$
\text{nullity}(A) > 0
$$

There are non-zero solutions to $Ax = 0$.

---

## 7. Column-Space Basis Using Pivot Columns

This is one of the most important practical procedures from this lesson.

Suppose:

$$
A = \begin{bmatrix}
1 & 2 & 3 \\
2 & 4 & 6 \\
1 & 1 & 2
\end{bmatrix}
$$

After row reduction, suppose we obtain:

$$
R = \begin{bmatrix}
1 & 0 & 1 \\
0 & 1 & 1 \\
0 & 0 & 0
\end{bmatrix}
$$

The pivot-column indices are $(1, 2)$ using 1-based indexing. These indices tell us that the first and second columns of the original matrix are independent.

Therefore, a basis for the original column space is:

$$
\boxed{
\Biggl\lbrace
\begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix},
\begin{bmatrix} 2 \\ 4 \\ 1 \end{bmatrix}
\Biggr\rbrace
}
$$

### Why Use Original Columns Rather Than RREF Columns?

Row operations preserve rank and linear dependence relationships between columns. However, row operations generally change the actual column vectors and the column space.

Therefore:

- Use REF/RREF to identify pivot positions.
- Use the corresponding original columns to construct a basis for the original column space.

**Interview-ready explanation:**

> "We use RREF to identify pivot column indices, but select the corresponding columns from the original matrix because row operations preserve linear dependence relationships and rank, but generally change the actual column space. Therefore, the original pivot columns form a basis for the original column space."

---

## 8. Finding a Basis for the Null Space

The null space is:

$$
N(A) = \lbrace x : Ax = 0 \rbrace
$$

To find its basis:

1. Solve $Ax = 0$.
2. Convert the system to RREF.
3. Identify pivot and free variables.
4. Express pivot variables in terms of free variables.
5. Write the solution as a linear combination.
6. The vectors multiplying the free parameters form a null-space basis.

### Worked Example

Let:

$$
A = \begin{bmatrix}
1 & 2 & 3 \\
0 & 1 & 1
\end{bmatrix}
$$

Solve $Ax = 0$. This gives:

$$
x_1 + 2x_2 + 3x_3 = 0
$$

$$
x_2 + x_3 = 0
$$

From the second equation:

$$
x_2 = -x_3
$$

Substitute into the first:

$$
x_1 + 2(-x_3) + 3x_3 = 0 \implies x_1 = -x_3
$$

Let $x_3 = t$. Then:

$$
x = \begin{bmatrix} -t \\ -t \\ t \end{bmatrix} = t \begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix}
$$

Therefore:

$$
\boxed{
\text{Basis of } N(A) = \Biggl\lbrace \begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix} \Biggr\rbrace
}
$$

The rank is 2, the number of columns is 3, and nullity is 1.

Check:

$$
A \begin{bmatrix} -1 \\ -1 \\ 1 \end{bmatrix} = \begin{bmatrix} -1 - 2 + 3 \\ -1 + 1 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
$$

---

## 9. Quant Finance Applications

### 9.1 Multicollinearity in Regression

Consider the linear regression model:

$$
y = X\beta + \epsilon
$$

Where:

- $y$: dependent variable.
- $X$: feature/design matrix.
- $\beta$: regression coefficients.
- $\epsilon$: error term.

Suppose $X$ has five feature columns, but:

$$
\text{rank}(X) = 3
$$

Then:

- There are five supplied features.
- Only three independent feature directions exist.
- Two feature directions are redundant.

If $X$ is rank deficient, the regression coefficients are not uniquely identifiable from the ordinary least-squares problem without additional restrictions or assumptions. The fitted values may still be uniquely determined.

#### Example

Suppose features are:

- Nifty return.
- Bank Nifty return.
- A third feature equal to twice the Nifty return.
- Two other independent factors.

The third feature adds no new independent direction because it is exactly twice the first feature. This is **perfect multicollinearity**.

**Important:** High correlation does not automatically mean exact linear dependence. Near multicollinearity and perfect multicollinearity are different.

### 9.2 Factor Models

Suppose we have 100 candidate features but only 20 independent directions. The effective dimension of the feature space may be much smaller than the raw feature count.

This matters when:

- Building factor models.
- Selecting features.
- Estimating regression coefficients.
- Diagnosing redundant signals.

### 9.3 Covariance Matrices and Portfolio Optimization

Suppose a covariance matrix is singular:

$$
\det(\Sigma) = 0
$$

This indicates rank deficiency. For a covariance matrix, it means there are exact linear dependencies among the represented return variables.

The familiar inverse-based GMVP formula:

$$
w^* = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T\Sigma^{-1}\mathbf{1}}
$$

cannot be applied directly when $\Sigma^{-1}$ does not exist.

Possible approaches include:

- Removing redundant assets or variables.
- Using a pseudoinverse with care.
- Covariance shrinkage or regularization.
- Solving the constrained optimization problem directly.

A nearly singular covariance matrix can also cause numerical instability, even if it is technically invertible.

---

## 10. Python Implementation

### 10.1 From Scratch: Find Pivot Columns

We use Gauss-Jordan elimination with partial pivoting.

```python
import numpy as np


def find_pivot_columns(A, tol=1e-12):
    A = np.array(A, dtype=float).copy()
    rows, cols = A.shape

    pivot_row = 0
    pivot_columns = []

    for col in range(cols):
        # Stop if every row already has a pivot
        if pivot_row == rows:
            break

        # Find the row with the largest absolute candidate pivot
        best_row = pivot_row + np.argmax(np.abs(A[pivot_row:, col]))

        # Skip a numerically negligible pivot
        if abs(A[best_row, col]) < tol:
            continue

        # Swap rows
        A[[best_row, pivot_row]] = A[[pivot_row, best_row]]

        # Normalize pivot row
        A[pivot_row] /= A[pivot_row, col]

        # Eliminate the pivot column in all other rows
        for r in range(rows):
            if r != pivot_row:
                factor = A[r, col]
                A[r] -= factor * A[pivot_row]

        pivot_columns.append(col)
        pivot_row += 1

    return pivot_columns


A = [
    [1, 2, 3],
    [2, 4, 6],
    [1, 1, 2]
]

print(find_pivot_columns(A))
```

Expected output:

```text
[0, 1]
```

Python uses zero-based indexing, so indices `0` and `1` correspond to the first and second columns.

#### Complexity

For an $m \times n$ matrix, this elimination procedure has approximate dense-operation complexity:

$$
O(m^2n)
$$

The exact cost depends on matrix dimensions and pivot structure.

### 10.2 NumPy Version

```python
import numpy as np

A = np.array([
    [1, 2, 3],
    [2, 4, 6],
    [1, 1, 2]
], dtype=float)

rank = np.linalg.matrix_rank(A)

print("Rank:", rank)
print("Number of columns:", A.shape[1])
print("Nullity:", A.shape[1] - rank)
```

Expected output:

```text
Rank: 2
Number of columns: 3
Nullity: 1
```

NumPy uses a numerical tolerance to determine effective rank. Consequently, numerical rank can depend on scaling and tolerance.

### 10.3 SymPy Version

SymPy is useful for exact symbolic calculations.

```python
import sympy as sp

A = sp.Matrix([
    [1, 2, 3],
    [2, 4, 6],
    [1, 1, 2]
])

rref_matrix, pivots = A.rref()

print("RREF:")
print(rref_matrix)

print("Pivot columns:")
print(pivots)

print("Rank:")
print(A.rank())

print("Null space:")
print(A.nullspace())

print("Column space basis:")
print(A.columnspace())
```

Important:

- `rref()` returns the RREF and pivot-column indices.
- `nullspace()` returns a basis for the null space.
- `columnspace()` returns a basis made from original matrix columns.
- SymPy pivot indices are zero-based.

---

## 11. Numerical and Research Pitfalls

### 1. Exact Dependence vs. Near Dependence

A column may be an exact linear combination of other columns, or it may be only approximately dependent. These are not the same.

### 2. Numerical Tolerance

Computers use floating-point arithmetic. A value close to zero may be treated as zero depending on tolerance. A fixed absolute tolerance can be inappropriate for matrices with very different scales.

### 3. Correlation Is Not the Same as Dependence

Two variables can be highly correlated without being exact linear combinations of each other.

### 4. Rank Does Not Measure Economic Usefulness

A mathematically independent factor is not automatically a profitable or useful alpha signal. We still need out-of-sample validation, transaction costs, robustness tests, and economic reasoning.

### 5. Don't Confuse Rank with Nullity

Always remember:

$$
\text{rank}(A) + \text{nullity}(A) = \text{number of columns}
$$

---

## 12. Interview Revision

### Q1. Why does full column rank matter in regression?

For $X \in \mathbb{R}^{n \times p}$, full column rank means:

$$
\text{rank}(X) = p
$$

This guarantees that $X^TX$ is invertible and the ordinary least-squares coefficient vector is unique:

$$
\hat{\beta} = (X^TX)^{-1}X^Ty
$$

It does not guarantee low estimation variance or economic significance.

### Q2. Can a matrix have both a non-zero null space and a non-zero column space?

Yes. For example:

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}
$$

Its rank is 1 and nullity is 2. Both spaces contain non-zero vectors.

### Q3. What happens when regression features are redundant?

The design matrix becomes rank deficient if one feature is an exact linear combination of others. The coefficients are not uniquely identifiable without additional restrictions or assumptions.

### Q4. Can two bases of the same vector space contain different vectors?

Yes. They can contain different vectors, but every basis of the same finite-dimensional vector space has the same number of vectors.

### Q5. What does a singular covariance matrix indicate?

It indicates rank deficiency and exact linear dependence among the represented variables. The inverse-based portfolio formula cannot be directly applied.

### Q6. Explain basis and dimension to a portfolio manager.

A basis is a minimal set of independent building blocks that can represent every vector in a space. Dimension is the number of building blocks required. For example, a two-dimensional plane needs two independent directions.

---

## 13. Cheat Sheet

| Concept | Key Idea / Formula |
| :--- | :--- |
| Linear combination | $c_1v_1 + \cdots + c_kv_k$ |
| Independence | Only trivial solution to $Ac = 0$ |
| Dependence | Non-trivial solution to $Ac = 0$ |
| Independent columns | $\text{rank}(A) = n$ |
| Basis | Independent + spanning |
| Dimension | Number of vectors in a basis |
| Column space | $\text{Col}(A) = \lbrace Ax : x \in \mathbb{R}^n \rbrace$ |
| Null space | $N(A) = \lbrace x : Ax = 0 \rbrace$ |
| Rank-nullity | $\text{rank}(A) + \text{nullity}(A) = n$ |
| Nullity | $n - \text{rank}(A)$ |

### Three-Line Hinglish Revision

1. **Independence:** Koi vector baaki vectors se generate nahi ho sakta; sirf zero coefficients se zero vector milega.
2. **Basis:** Independent bhi hona chahiye aur poori space ko span bhi karna chahiye.
3. **Dimension:** Basis mein jitne vectors hain wahi dimension hai; rank + nullity = total columns.

---

## 14. Lesson 5 Learning Outcome

By completing this lesson, you should be able to:

- Test whether vectors are linearly independent.
- Explain dependence using non-trivial solutions.
- Identify a basis and calculate dimension.
- Apply the rank-nullity theorem.
- Find a column-space basis using original pivot columns.
- Find a null-space basis using free variables.
- Explain perfect multicollinearity and singular covariance matrices.
- Implement pivot-column detection using Python.
- Distinguish exact dependence from numerical near-dependence.

**Next lesson:** Linear Algebra — Lesson 6: Matrix Algebra & Matrix Multiplication (CORE).
