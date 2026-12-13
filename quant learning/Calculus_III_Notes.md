# Calculus III — Lesson 1: Vectors & the Dot Product

**Priority:** CORE  
**Status:** Completed  
**Level:** Beginner $\rightarrow$ Quant Researcher  
**Estimated study time:** 3–4 hours  
**Prerequisites:** Basic algebra, Pythagorean theorem, trigonometry

---

# 1. Why Do Vectors Matter in Quantitative Finance?

Vectors are mathematical objects used to represent multiple numerical quantities together.

In quantitative finance, vectors are useful for:

- Portfolio weights
- Asset returns
- Risk exposures
- Factor exposures
- Optimization
- Machine learning features
- Covariance and correlation analysis

For example, suppose a portfolio contains three assets:

$$
\mathbf{w} = [0.5, 0.3, 0.2]
$$

These numbers represent the allocation of capital across three assets.

Their returns are:

$$
\mathbf{r} = [0.02, -0.01, 0.03]
$$

We can calculate portfolio return using the dot product.

This is one of the most important practical applications of vectors.

---

# 2. Intuition: What Is a Vector?

A vector is an ordered collection of numerical components.

For example:

$$
\mathbf{a} =
\begin{bmatrix}
3 \\
4
\end{bmatrix}
$$

This vector has two components:

- First component = $3$
- Second component = $4$

Geometrically, we can interpret it as an arrow starting from the origin and ending at the point $(3, 4)$.

## Hinglish Intuition

Vector ko ek arrow ki tarah samjho.

- Direction batata hai arrow kis taraf point kar raha hai.
- Magnitude batata hai arrow kitna lamba hai.

Cricket example: Agar batsman $3\text{ metres}$ forward aur $4\text{ metres}$ right move karta hai, toh uska displacement ek vector se represent kar sakte hain.

## Mathematical Definition

An $n$-dimensional vector is represented as:

$$
\mathbf{a} =
\begin{bmatrix}
a_1 \\
a_2 \\
\vdots \\
a_n
\end{bmatrix}
\in \mathbb{R}^n
$$

Where:

- $n$ = number of dimensions
- $a_i$ = $i$-th component
- $\mathbb{R}^n$ = $n$-dimensional real vector space

Examples:

$$
[2, 3] \in \mathbb{R}^2
$$

$$
[1, 2, 3] \in \mathbb{R}^3
$$

---

# 3. Magnitude of a Vector ($L_2$ Norm)

Magnitude measures the length of a vector.

For a 2D vector:

$$
\mathbf{a} = [a_1, a_2]
$$

Its magnitude is:

$$
\boxed{
\|\mathbf{a}\| = \sqrt{a_1^2 + a_2^2}
}
$$

For an $n$-dimensional vector:

$$
\boxed{
\|\mathbf{a}\| = \sqrt{\sum_{i=1}^{n} a_i^2}
}
$$

This is also called the Euclidean norm or $L_2$ norm.

## Derivation Using Pythagorean Theorem

Consider:

$$
\mathbf{a} = [3, 4]
$$

The horizontal distance is $3$ and the vertical distance is $4$.

Using Pythagoras:

$$
h^2 = 3^2 + 4^2
$$

$$
h^2 = 9 + 16 = 25
$$

$$
\boxed{h = 5}
$$

Therefore:

$$
\|[3, 4]\| = 5
$$

## Hinglish Intuition

Jaise right-angle triangle mein hypotenuse calculate karte hain, waise hi vector ki magnitude calculate karte hain.

## Important Properties

1. Magnitude is always non-negative:

$$
\|\mathbf{a}\| \geq 0
$$

2. Zero magnitude occurs only for the zero vector:

$$
\|\mathbf{a}\| = 0 \iff \mathbf{a} = \mathbf{0}
$$

3. Scaling a vector:

$$
\|c\mathbf{a}\| = |c|\|\mathbf{a}\|
$$

---

# 4. Basic Vector Operations

## 4.1 Vector Addition

Given:

$$
\mathbf{a} = [2, 3]
$$

$$
\mathbf{b} = [4, 1]
$$

Then:

$$
\mathbf{a} + \mathbf{b} = [2 + 4, 3 + 1]
$$

$$
\boxed{[6, 4]}
$$

Addition is component-wise.

## 4.2 Vector Subtraction

$$
\mathbf{a} - \mathbf{b} = [2 - 4, 3 - 1]
$$

$$
\boxed{[-2, 2]}
$$

## 4.3 Scalar Multiplication

Suppose:

$$
\mathbf{a} = [2, 3]
$$

Multiply by scalar $2$:

$$
2\mathbf{a} = [4, 6]
$$

The magnitude doubles, while the direction remains the same for a positive scalar.

For a negative scalar, the direction reverses.

---

# 5. Dot Product

The dot product is an operation between two vectors that produces a scalar.

Given:

$$
\mathbf{a} = [a_1, a_2, \ldots, a_n]
$$

$$
\mathbf{b} = [b_1, b_2, \ldots, b_n]
$$

The algebraic definition is:

$$
\boxed{
\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i
}
$$

In expanded form:

$$
a_1 b_1 + a_2 b_2 + \cdots + a_n b_n
$$

## Worked Example

Given:

$$
\mathbf{a} = [2, 3]
$$

$$
\mathbf{b} = [4, 1]
$$

Calculate:

$$
\mathbf{a} \cdot \mathbf{b} = (2)(4) + (3)(1)
$$

$$
= 8 + 3
$$

$$
\boxed{11}
$$

Important: The dot product returns a scalar, not a vector.

---

# 6. Geometric Interpretation of Dot Product

The geometric formula is:

$$
\boxed{
\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
}
$$

Where:

- $\|\mathbf{a}\|$ = magnitude of first vector
- $\|\mathbf{b}\|$ = magnitude of second vector
- $\theta$ = angle between the vectors

This formula connects algebra and geometry.

## Derivation Using the Law of Cosines

Consider two vectors and the difference vector:

$$
\|\mathbf{a} - \mathbf{b}\|^2 = \|\mathbf{a}\|^2 + \|\mathbf{b}\|^2 - 2\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
$$

From the algebraic expansion:

$$
(\mathbf{a} - \mathbf{b}) \cdot (\mathbf{a} - \mathbf{b}) = \mathbf{a} \cdot \mathbf{a} - 2\mathbf{a} \cdot \mathbf{b} + \mathbf{b} \cdot \mathbf{b}
$$

Since:

$$
\mathbf{a} \cdot \mathbf{a} = \|\mathbf{a}\|^2
$$

$$
\mathbf{b} \cdot \mathbf{b} = \|\mathbf{b}\|^2
$$

Comparing both expressions:

$$
-2\mathbf{a} \cdot \mathbf{b} = -2\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
$$

Therefore:

$$
\boxed{
\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
}
$$

---

# 7. Understanding the Sign of Dot Product

The sign tells us about the angle between two non-zero vectors.

| Dot product | Angle | Interpretation |
| :--- | :--- | :--- |
| Positive | $0^\circ$ to $90^\circ$ | Acute angle |
| Zero | Exactly $90^\circ$ | Orthogonal |
| Negative | $90^\circ$ to $180^\circ$ | Obtuse angle |

Special cases:

### Same Direction

$$
\theta = 0^\circ
$$

$$
\cos 0^\circ = 1
$$

Dot product is positive and maximum for fixed magnitudes.

### Perpendicular Vectors

$$
\theta = 90^\circ
$$

$$
\cos 90^\circ = 0
$$

$$
\boxed{\mathbf{a} \cdot \mathbf{b} = 0}
$$

### Opposite Directions

$$
\theta = 180^\circ
$$

$$
\cos 180^\circ = -1
$$

Dot product is negative.

---

# 8. Angle Between Two Vectors

Starting from:

$$
\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
$$

Rearranging:

$$
\boxed{
\cos\theta = \frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|}
}
$$

Taking inverse cosine:

$$
\boxed{
\theta = \cos^{-1}\left(\frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|}\right)
}
$$

## Worked Example

Given:

$$
\mathbf{a} = [3, 4]
$$

$$
\mathbf{b} = [4, 3]
$$

Step 1: Dot product.

$$
\mathbf{a} \cdot \mathbf{b} = 3(4) + 4(3) = 24
$$

Step 2: Magnitudes.

$$
\|\mathbf{a}\| = 5
$$

$$
\|\mathbf{b}\| = 5
$$

Step 3: Cosine.

$$
\cos\theta = \frac{24}{25} = 0.96
$$

Step 4: Inverse cosine.

$$
\boxed{\theta = \cos^{-1}(0.96) \approx 16.26^\circ}
$$

Important distinction:

- $0.96$ is the cosine value.
- $16.26^\circ$ is the angle.

Do not confuse the two.

## Zero Vector Exception

If either vector is zero, the angle is undefined.

For example:

$$
\mathbf{a} = [0, 0]
$$

$$
\mathbf{b} = [2, 3]
$$

Then:

$$
\cos\theta = \frac{0}{0 \times \sqrt{13}}
$$

This is undefined because the denominator is zero.

The zero vector has no defined direction.

Therefore, zero dot product does not automatically imply a $90^\circ$ angle. Both vectors must be non-zero.

---

# 9. Orthogonal Vectors

Two non-zero vectors are orthogonal if they are perpendicular.

Mathematical condition:

$$
\boxed{
\mathbf{a} \cdot \mathbf{b} = 0
}
$$

## Example

Given:

$$
\mathbf{a} = [2, 1]
$$

$$
\mathbf{b} = [-1, 2]
$$

Calculate:

$$
\mathbf{a} \cdot \mathbf{b} = 2(-1) + 1(2)
$$

$$
= -2 + 2 = 0
$$

Therefore:

$$
\boxed{\mathbf{a} \perp \mathbf{b}}
$$

Their angle is $90^\circ$.

## Quant Finance Connection

Orthogonality is useful in understanding:

- Orthogonal factor exposures
- Linear algebra
- Regression residuals
- Principal Component Analysis (PCA)
- Covariance matrices

Important distinction: Orthogonal vectors are not automatically statistically independent random variables. These are different mathematical concepts.

---

# 10. Quant Finance Application: Portfolio Return

Portfolio return is a direct application of the dot product.

Suppose:

$$
\mathbf{w} = [0.5, 0.3, 0.2]
$$

$$
\mathbf{r} = [0.01, -0.02, 0.015]
$$

Where:

- $w_i$ = beginning-of-period portfolio weight
- $r_i$ = return of asset $i$

Portfolio return:

$$
\boxed{
R_p = \mathbf{w} \cdot \mathbf{r}
}
$$

Substituting:

$$
R_p = (0.5)(0.01) + (0.3)(-0.02) + (0.2)(0.015)
$$

$$
= 0.005 - 0.006 + 0.003
$$

$$
\boxed{R_p = 0.002 = 0.20\%}
$$

## Asset-Wise Contribution

| Asset | Weight | Return | Contribution |
| :--- | :--- | :--- | :--- |
| A | $50\%$ | $1\%$ | $+0.50\%$ |
| B | $30\%$ | $-2\%$ | $-0.60\%$ |
| C | $20\%$ | $1.5\%$ | $+0.30\%$ |
| **Total** | **$100\%$** | — | **$0.20\%$** |

This decomposition helps identify which assets contributed positively or negatively.

## Assumptions and Limitations

- Weights are measured at the beginning of the return period.
- Asset returns cover the same period.
- The calculation assumes no intraperiod rebalancing.
- Transaction costs, slippage, financing, and taxes are excluded unless explicitly incorporated.
- Portfolio weights should be handled carefully when leverage or short positions cause them not to sum to one.

**Theory vs reality:** A mathematically correct portfolio return calculation does not automatically represent the return an investor would realize after costs.

---

# 11. Python Implementation

## 11.1 From Scratch — Pure Python

```python
a = [2, 3, 4]
b = [1, 2, 3]

dot_product = 0.0

for i in range(len(a)):
    dot_product += a[i] * b[i]

print("Dot Product:", dot_product)
```

**Output:**

```text
Dot Product: 20.0
```

**How it works:**

- Initialize the accumulator to zero.
- Loop through corresponding positions.
- Multiply corresponding elements.
- Add each product to the accumulator.
- Return or print the final scalar.

**Complexity:**

- Time: $\mathcal{O}(n)$
- Extra space: $\mathcal{O}(1)$

## 11.2 Reusable Function with Validation

```python
def dot_product(a, b):
    if len(a) != len(b):
        raise ValueError("Vectors must have equal length")

    result = 0.0

    for i in range(len(a)):
        result += a[i] * b[i]

    return result


a = [2, 3, 4]
b = [1, 2, 3]

print(dot_product(a, b))
```

**Expected output:**

```text
20.0
```

## 11.3 NumPy Implementation

```python
import numpy as np

a = np.array([2, 3, 4])
b = np.array([1, 2, 3])

result = np.dot(a, b)

print("Dot Product:", result)
```

**Output:**

```text
Dot Product: 20
```

**Alternative:**

```python
result = a @ b
```

For 1D arrays, `np.dot(a, b)` and `a @ b` both calculate the dot product.

## 11.4 Calculate Magnitude

```python
import numpy as np

a = np.array([3, 4])

magnitude = np.linalg.norm(a)

print(magnitude)
```

**Output:**

```text
5.0
```

## 11.5 Calculate Angle

```python
import numpy as np

a = np.array([3, 4])
b = np.array([4, 3])

magnitude_a = np.linalg.norm(a)
magnitude_b = np.linalg.norm(b)

cos_theta = np.dot(a, b) / (magnitude_a * magnitude_b)

cos_theta = np.clip(cos_theta, -1.0, 1.0)

angle = np.degrees(np.arccos(cos_theta))

print("Angle:", angle)
```

**Expected output:**

```text
Angle: 16.26020470831196
```

**Why use `np.clip()`?**

Floating-point arithmetic can produce a value slightly outside the valid cosine range $[-1, 1]$. Clipping prevents invalid input to `arccos()`.

---

# 12. Important NumPy Distinction

Consider:

```python
import numpy as np

w = np.array([0.4, 0.3, 0.3])
r = np.array([0.02, -0.01, 0.03])
```

**Method 1:**

```python
np.sum(w * r)
```

**Method 2:**

```python
np.dot(w, r)
```

Both produce:

```text
0.014
```

But the operations are different.

| Expression | Output | Meaning |
| :--- | :--- | :--- |
| `w * r` | Array | Element-wise multiplication |
| `np.sum(w * r)` | Scalar | Sum of element-wise products |
| `np.dot(w, r)` | Scalar | Direct dot product |

For 1D arrays, the mathematical equivalence is:

$$
\boxed{
\sum_{i} w_i r_i = \mathbf{w} \cdot \mathbf{r}
}
$$

This equivalence should not be generalized blindly to multidimensional arrays.

---

# 13. Common Mistakes and Pitfalls

- **Confusing cosine with angle:**
  - *Wrong:* $\cos(\theta) = 0.96$, therefore $\theta = 0.96^\circ$.
  - *Correct:* $\theta = \arccos(0.96) \approx 16.26^\circ$.
- **Assuming zero dot product always means perpendicular:**
  - Correct only when both vectors are non-zero.
- **Confusing dot product with element-wise multiplication:**
  - `a * b` returns element-wise products for NumPy arrays.
  - `np.dot(a, b)` returns the scalar dot product for 1D arrays.
- **Ignoring array dimensions:**
  - Dot product requires compatible dimensions.
- **Ignoring floating-point precision:**
  - Python may display `0.013999999999999999` instead of `0.014`.
- **Ignoring financial assumptions:**
  - Portfolio weights and returns must be aligned correctly.
- **Confusing orthogonality with statistical independence:**
  - They are not equivalent concepts.

---

# 14. Interview Questions — Key Concepts

**Q1. Why does portfolio return equal the dot product of weights and returns?**  
Because each asset contributes its weight multiplied by its return. Summing these contributions gives the portfolio return.

**Q2. Why does zero dot product imply orthogonality?**  
For two non-zero vectors:

$$
\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
$$

If the dot product is zero, cosine is zero and the angle is $90^\circ$.

**Q3. Can a zero vector be orthogonal to another vector?**  
Under the algebraic definition, its dot product with every vector is zero. However, its angle with another vector is undefined because it has no direction.

**Q4. Why can `np.sum(a * b)` equal `np.dot(a, b)`?**  
For 1D arrays, both calculate the sum of corresponding element-wise products.

**Q5. What does a negative dot product tell us?**  
For non-zero vectors, their angle is obtuse, between $90^\circ$ and $180^\circ$.

---

# 15. Cheat Sheet — Formulas to Memorize

| Concept | Formula |
| :--- | :--- |
| Vector magnitude | $\|\mathbf{a}\| = \sqrt{\sum_{i} a_i^2}$ |
| Dot product | $\mathbf{a} \cdot \mathbf{b} = \sum_{i} a_i b_i$ |
| Geometric dot product | $\mathbf{a} \cdot \mathbf{b} = \|\mathbf{a}\|\|\mathbf{b}\|\cos\theta$ |
| Angle | $\theta = \cos^{-1}\left(\frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|}\right)$ |
| Orthogonality | $\mathbf{a} \cdot \mathbf{b} = 0$, for non-zero vectors |
| Portfolio return | $R_p = \mathbf{w} \cdot \mathbf{r}$ |
| Scalar multiplication | $\|c\mathbf{a}\| = |c|\|\mathbf{a}\|$ |

---

## Three-Line Hinglish Revision

1. Vector ek numerical arrow hai jisme magnitude aur direction hoti hai.
2. Dot product corresponding elements ko multiply karke add karta hai; positive means acute, zero means perpendicular (if both non-zero), negative means obtuse.
3. Quant finance mein portfolio return = weights dot asset returns.
Calculus_III_Lesson_1_Vectors_Dot_Product.md
Displaying Calculus_III_Lesson_1_Vectors_Dot_Product.md.




# Calculus III — Lesson 2: The Cross Product & Lines in Space

**Course:** Quantitative Finance Mathematics  
**Priority:** CORE  
**Estimated study time:** 90–120 minutes  
**Prerequisites:** Vectors, vector magnitude, dot product, basic trigonometry, Python lists and NumPy arrays  
**Next lesson:** Calculus III — Lesson 3: Functions of Several Variables  

---

## 1. Why This Lesson Matters for a Quant Researcher

Three-dimensional vectors let us represent quantities with multiple components. The **cross product** provides a vector perpendicular to two input vectors, while **parametric line equations** describe straight-line movement through space.

These ideas support later work in:

- Linear algebra and geometric interpretations of vector spaces.
- Optimization, gradients and constrained geometry.
- Numerical methods and simulation.
- Understanding vector-valued quantities and coordinate representations.

The cross product itself is not a routine alpha-generation tool. Its value here is mathematical fluency: learning how vector operations encode geometry, direction and area.

---

## 2. Intuition First

### 2.1 The cross product: a perpendicular vector

Imagine two arrows lying on a table. The cross product creates a third arrow perpendicular to the plane containing the first two arrows.

In right-handed 3D coordinates:

- $\mathbf{i}$ points along the positive $x$-axis.
- $\mathbf{j}$ points along the positive $y$-axis.
- $\mathbf{k}$ points along the positive $z$-axis.

The standard orientation is:

$$
\mathbf{i} \times \mathbf{j} = \mathbf{k}
$$

**Hinglish:** Socho do vectors table ke plane mein hain. Unka cross product table ke perpendicular direction mein aata hai. Direction right-hand rule se decide hoti hai.

### 2.2 Cross-product magnitude: area

The magnitude of the cross product equals the area of the parallelogram formed by the two vectors.

$$
\|\mathbf{a} \times \mathbf{b}\| = \|\mathbf{a}\|\,\|\mathbf{b}\|\sin\theta
$$

Here, $\theta$ is the angle between the vectors, with $0 \leq \theta \leq \pi$.

- Perpendicular vectors: $\theta = 90^\circ$, so the area is largest for fixed vector lengths.
- Parallel or anti-parallel vectors: $\theta = 0^\circ$ or $180^\circ$, so the area is zero.

**Hinglish:** Parallelogram ka base ek vector ki length hai, aur perpendicular height doosre vector ka perpendicular component. Isliye area $ab\sin\theta$ hota hai.

### 2.3 A line in 3D: a starting point plus a direction

A straight line can be described by:

1. A known point on the line.
2. A direction vector.
3. A scalar parameter that tells us how far to move along that direction.

$$
\boxed{\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{d}, \quad t \in \mathbb{R}}
$$

**Hinglish:** $\mathbf{r}_0$ starting point hai, $\mathbf{d}$ direction batata hai, aur $t$ movement control karta hai. Positive $t$ aage, negative $t$ opposite direction, aur zero par starting point.

---

## 3. Formal Theory: The Cross Product

### 3.1 Definition in components

Let

$$
\mathbf{a} = (a_1, a_2, a_3), \qquad \mathbf{b} = (b_1, b_2, b_3).
$$

Their cross product is

$$
\boxed{
\mathbf{a} \times \mathbf{b}
=
\left(
a_2b_3 - a_3b_2,\;
a_3b_1 - a_1b_3,\;
a_1b_2 - a_2b_1
\right)
}
$$

The result is a **vector**, not a scalar.

### 3.2 Determinant mnemonic

The same operation is often written as a determinant mnemonic:

$$
\mathbf{a} \times \mathbf{b} =
\begin{vmatrix}
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
a_1 & a_2 & a_3 \\
b_1 & b_2 & b_3
\end{vmatrix}
$$

Expanding along the first row gives

$$
\mathbf{a} \times \mathbf{b} =
(a_2b_3 - a_3b_2)\mathbf{i} - (a_1b_3 - a_3b_1)\mathbf{j} + (a_1b_2 - a_2b_1)\mathbf{k}.
$$

The minus sign on the middle component is important. This determinant notation is a convenient mnemonic; the component formula is the direct definition.

### 3.3 Direction: the right-hand rule

Point the fingers of your right hand in the direction of $\mathbf{a}$, then curl them toward $\mathbf{b}$ through the smaller angle. Your thumb indicates the direction of $\mathbf{a} \times \mathbf{b}$.

Reversing the order reverses the direction.

### 3.4 Important properties

**Anti-commutativity**

$$
\boxed{\mathbf{a} \times \mathbf{b} = -(\mathbf{b} \times \mathbf{a})}
$$

The magnitude is unchanged, but the direction is reversed.

**Self-cross product**

$$
\mathbf{a} \times \mathbf{a} = \mathbf{0}
$$

**Parallel vectors**

If $\mathbf{a}$ and $\mathbf{b}$ are parallel or anti-parallel, then

$$
\mathbf{a} \times \mathbf{b} = \mathbf{0}.
$$

**Perpendicularity**

$$
(\mathbf{a} \times \mathbf{b}) \cdot \mathbf{a} = 0, \qquad (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{b} = 0.
$$

So the cross product is perpendicular to both input vectors, provided the result is nonzero. If the inputs are parallel, the result is the zero vector and has no defined direction.

**Distributivity**

$$
\mathbf{a} \times (\mathbf{b} + \mathbf{c}) = \mathbf{a} \times \mathbf{b} + \mathbf{a} \times \mathbf{c}.
$$

Scalar multiplication:

$$
(\lambda\mathbf{a}) \times \mathbf{b} = \lambda(\mathbf{a} \times \mathbf{b}) = \mathbf{a} \times (\lambda\mathbf{b}).
$$

The cross product is not commutative and is not associative in general.

### 3.5 Dot product versus cross product

| Feature | Dot product | Cross product |
| :--- | :--- | :--- |
| **Notation** | $\mathbf{a} \cdot \mathbf{b}$ | $\mathbf{a} \times \mathbf{b}$ |
| **Output** | Scalar | Vector |
| **Main geometric meaning** | Alignment / projection | Perpendicular direction / area |
| **Formula** | $\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta$ | Magnitude $\|\mathbf{a}\|\|\mathbf{b}\|\sin\theta$ |
| **Zero when** | Vectors are perpendicular (or one is zero) | Vectors are parallel/anti-parallel (or one is zero) |

---

## 4. Worked Examples: Cross Product

### Example 1: Standard basis vectors

Let

$$
\mathbf{a} = (1, 0, 0), \qquad \mathbf{b} = (0, 1, 0).
$$

Using the component formula:

$$
\begin{aligned}
\mathbf{a} \times \mathbf{b}
&= (0 \cdot 0 - 0 \cdot 1,\; 0 \cdot 0 - 1 \cdot 0,\; 1 \cdot 1 - 0 \cdot 0) \\
&= (0, 0, 1).
\end{aligned}
$$

Therefore,

$$
\mathbf{i} \times \mathbf{j} = \mathbf{k}.
$$

The result points along the positive $z$-axis.

### Example 2: Magnitude and parallelogram area

Let

$$
\mathbf{a} = (2, 0, 0), \qquad \mathbf{b} = (0, 3, 0).
$$

Then

$$
\mathbf{a} \times \mathbf{b} = (0, 0, 6).
$$

Its magnitude is

$$
\|\mathbf{a} \times \mathbf{b}\| = \sqrt{0^2 + 0^2 + 6^2} = 6.
$$

The parallelogram area is therefore $6$ square units. Since the vectors are perpendicular, this is also $2 \times 3$.

### Example 3: Reversing the order

For the same vectors,

$$
\mathbf{b} \times \mathbf{a} = (0, 0, -6) = -(\mathbf{a} \times \mathbf{b}).
$$

Magnitude remains $6$, but direction reverses.

### Example 4: Parallel vectors

Let

$$
\mathbf{a} = (1, 2, 3), \qquad \mathbf{b} = (2, 4, 6) = 2\mathbf{a}.
$$

Then

$$
\mathbf{a} \times \mathbf{b} = (0, 0, 0).
$$

The vectors are parallel, so the parallelogram has zero area.

### Example 5: A negative component

Let

$$
\mathbf{a} = (1, 2, 0), \qquad \mathbf{b} = (3, 0, 0).
$$

Then

$$
\begin{aligned}
\mathbf{a} \times \mathbf{b}
&= (2 \cdot 0 - 0 \cdot 0,\; 0 \cdot 3 - 1 \cdot 0,\; 1 \cdot 0 - 2 \cdot 3) \\
&= (0, 0, -6).
\end{aligned}
$$

The negative $z$-component is a direction result, not a negative area. The magnitude is $6$.

---

## 5. Lines in Three-Dimensional Space

### 5.1 Vector equation

A line through a point $\mathbf{r}_0 = (x_0, y_0, z_0)$ with nonzero direction vector $\mathbf{d} = (a, b, c)$ is

$$
\boxed{\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{d}, \quad t \in \mathbb{R}}
$$

In components:

$$
\begin{cases}
x = x_0 + at, \\
y = y_0 + bt, \\
z = z_0 + ct.
\end{cases}
$$

Here:

- $\mathbf{r}_0$: a fixed point on the line.
- $\mathbf{d}$: direction vector; it must not be the zero vector.
- $t$: real-valued parameter.
- $\mathbf{r}(t)$: the point reached for a chosen $t$.

### 5.2 Worked line example

Consider

$$
\mathbf{r}(t) = (1, 2, 3) + t(2, 1, 4).
$$

The direction vector is $(2, 1, 4)$.

At $t = 0$:

$$
\mathbf{r}(0) = (1, 2, 3).
$$

At $t = 2$:

$$
\mathbf{r}(2) = (1, 2, 3) + 2(2, 1, 4) = (5, 4, 11).
$$

At $t = -1$:

$$
\mathbf{r}(-1) = (1, 2, 3) - (2, 1, 4) = (-1, 1, -1).
$$

A negative parameter moves in the opposite direction along the same line; it does not create a different line.

### 5.3 Symmetric form

If $a, b, c$ are all nonzero, the parametric equations can be rearranged as

$$
\boxed{
\frac{x - x_0}{a}
=
\frac{y - y_0}{b}
=
\frac{z - z_0}{c}
}
$$

If any direction component is zero, do not divide by it. Keep the corresponding coordinate equation, such as $x = x_0$, and write ratios only for nonzero components.

---

## 6. Classifying Two Lines in 3D

Two lines in 3D can be:

1. **Coincident:** They are exactly the same geometric line.
2. **Parallel distinct:** Same direction (or opposite direction), but different lines.
3. **Intersecting:** They share exactly one point and are not parallel.
4. **Skew:** They do not intersect, are not parallel, and are not in the same plane.

### 6.1 The two-line setup

Let

$$
L_1: \mathbf{r} = \mathbf{r}_1 + t\mathbf{d}_1
$$

and

$$
L_2: \mathbf{r} = \mathbf{r}_2 + s\mathbf{d}_2.
$$

Define the displacement between the chosen base points:

$$
\mathbf{v} = \mathbf{r}_2 - \mathbf{r}_1.
$$

### 6.2 Step 1: Check whether the directions are parallel

Calculate

$$
\mathbf{d}_1 \times \mathbf{d}_2.
$$

- If $\mathbf{d}_1 \times \mathbf{d}_2 = \mathbf{0}$, the directions are parallel or anti-parallel.
- If $\mathbf{d}_1 \times \mathbf{d}_2 \neq \mathbf{0}$, the directions are not parallel.

### 6.3 Step 2A: If the directions are parallel

Check whether the displacement between base points is also parallel to the direction:

$$
\mathbf{v} \times \mathbf{d}_1.
$$

- If $\mathbf{v} \times \mathbf{d}_1 = \mathbf{0}$, the lines are coincident.
- If $\mathbf{v} \times \mathbf{d}_1 \neq \mathbf{0}$, the lines are parallel and distinct.

This test works because the base-point displacement lies along the line direction exactly when both base points lie on the same geometric line.

### 6.4 Step 2B: If the directions are not parallel

Use the scalar triple product:

$$
\boxed{
\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2)
}
$$

- If it equals zero, the three vectors are coplanar. Since the directions are not parallel, the lines intersect.
- If it is nonzero, the lines are not coplanar and cannot intersect. They are skew.

**Important:** A zero dot product between direction vectors means the directions are perpendicular. It does **not** by itself prove that the two lines intersect.

### 6.5 Classification decision table

| Direction test | Additional test | Classification |
| :--- | :--- | :--- |
| $\mathbf{d}_1 \times \mathbf{d}_2 = \mathbf{0}$ | $\mathbf{v} \times \mathbf{d}_1 = \mathbf{0}$ | Coincident |
| $\mathbf{d}_1 \times \mathbf{d}_2 = \mathbf{0}$ | $\mathbf{v} \times \mathbf{d}_1 \neq \mathbf{0}$ | Parallel distinct |
| $\mathbf{d}_1 \times \mathbf{d}_2 \neq \mathbf{0}$ | $\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2) = 0$ | Intersecting |
| $\mathbf{d}_1 \times \mathbf{d}_2 \neq \mathbf{0}$ | $\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2) \neq 0$ | Skew |

In exact mathematics, "equals zero" is literal. In floating-point computation, use a scale-aware tolerance rather than exact equality.

### 6.6 Worked classification examples

**Example A: Intersecting lines**

$$
L_1 = (1, 0, 0) + t(1, 0, 0)
$$

$$
L_2 = (0, 1, 0) + s(0, 1, 0)
$$

Set the coordinates equal:

$$
(1 + t, 0, 0) = (0, 1 + s, 0).
$$

This gives

$$
1 + t = 0, \qquad 1 + s = 0.
$$

Thus $t = -1$, $s = -1$, and both lines pass through

$$
(0, 0, 0).
$$

The lines intersect at the origin. Their direction vectors are perpendicular, but the intersection is established by solving the line equations.

**Example B: Parallel distinct lines**

$$
L_1 = (0, 0, 0) + t(1, 0, 0)
$$

$$
L_2 = (0, 1, 0) + s(1, 0, 0).
$$

Both have direction vector $(1, 0, 0)$, so they are parallel. Their $y$-coordinates differ, so they never meet. They are parallel distinct.

**Example C: Coincident lines**

$$
L_1 = (0, 0, 0) + t(1, 2, 3)
$$

$$
L_2 = (1, 2, 3) + s(1, 2, 3).
$$

The second line's base point is already on the first line (take $t = 1$). The direction vectors are the same, so both equations describe the same line.

**Example D: Skew lines**

$$
L_1 = (0, 0, 0) + t(1, 0, 0)
$$

$$
L_2 = (0, 1, 1) + s(0, 1, 0).
$$

The direction vectors are not parallel. The first line has $y = 0, z = 0$, while the second has $x = 0, z = 1$. They cannot intersect because their $z$-coordinates cannot agree. They are non-coplanar and therefore skew.

---

## 7. Visual Summary

### 7.1 Cross product geometry

```text
             a × b
               ↑
               |
               |       b
               |      /
               |     /
               |    /
               O----------→ a

     a and b span a plane.
     a × b is perpendicular to that plane.
```

The sketch illustrates the direction concept. The exact orientation is determined by the right-hand rule.

### 7.2 Line parameter

```text
      t < 0             t = 0              t > 0
        ←----------------●-------------------→
                         r₀
                   direction d →
```

A line extends infinitely in both directions. The parameter $t$ selects a point on it.

### 7.3 Four possible relationships between two lines

```text
Coincident:          Parallel distinct:

      ─────────             ─────────
      ─────────             ─────────


Intersecting:        Skew (3D):

         \                 ─────────
          \                    |
      -----X-----              |
                                \______
```

The skew sketch is only a 2D projection of a genuinely three-dimensional arrangement; in 3D, the lines do not meet and are not coplanar.

---

## 8. Python Implementation

### 8.1 Cross product from scratch (pure Python)

```python
def cross_product(a, b):
    if len(a) != 3 or len(b) != 3:
        raise ValueError("Both vectors must have exactly 3 components.")

    return [
        a[1] * b[2] - a[2] * b[1],
        a[2] * b[0] - a[0] * b[2],
        a[0] * b[1] - a[1] * b[0]
    ]


a = [1, 2, 3]
b = [4, 5, 6]

result = cross_product(a, b)
print(result)  # [-3, 6, -3]
```

**How it works:** Each output component is formed from two products and a subtraction. The function validates that both inputs have three components.

For fixed 3D vectors, the runtime is $O(1)$ and the output space is $O(1)$.

### 8.2 Cross product with NumPy

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

numpy_result = np.cross(a, b)
print(numpy_result)  # [-3  6 -3]
```

Use a separate variable such as `numpy_result`. Do not overwrite the function name `cross_product` with an array:

```python
# Avoid this if you still need to call your function:
cross_product = np.cross(a, b)
```

That assignment rebinds the name `cross_product` to an array, so it is no longer the function.

### 8.3 Generate a point on a line (pure Python)

```python
def point_on_line(r0, d, t):
    if len(r0) != 3 or len(d) != 3:
        raise ValueError("r0 and d must each have 3 components.")

    return [
        r0[i] + t * d[i]
        for i in range(3)
    ]


r0 = [2, 3, 1]
d = [1, 2, 3]

print(point_on_line(r0, d, 3))   # [5, 9, 10]
print(point_on_line(r0, d, 0))   # [2, 3, 1]
print(point_on_line(r0, d, -1))  # [1, 1, -2]
```

For one 3D point, time and output space are $O(1)$.

### 8.4 Generate many points using NumPy

```python
import numpy as np

r0 = np.array([1, 2, 3])
d = np.array([2, 1, 4])
t_values = np.array([0, 1, 2, 3])

points = r0 + t_values[:, np.newaxis] * d

print(points)
```

Output:

```text
[[ 1  2  3]
 [ 3  3  7]
 [ 5  4 11]
 [ 7  5 15]]
```

**Understand the shapes:**

```python
t_values.shape
# (4,)

t_values[:, np.newaxis].shape
# (4, 1)

d.shape
# (3,)

(t_values[:, np.newaxis] * d).shape
# (4, 3)
```

- `t_values` contains four parameter values.
- `[:, np.newaxis]` changes its shape from `(4,)` to `(4, 1)`.
- `d` has shape `(3,)`.
- Broadcasting multiplies each parameter by all three direction components, producing four rows and three columns.
- Adding `r0` (shape `(3,)`) broadcasts the starting point across all rows.

**Hinglish:** `np.newaxis` yahan 4 parameter values ko column shape deta hai. Broadcasting har $t$ ko direction vector ke teen components se multiply karta hai. Phir `r0` har row mein add hota hai, isliye har row ek 3D point hai.

For $n$ parameter values in fixed 3D, runtime and output storage are $O(n)$.

---

## 9. Numerical and Coding Pitfalls

1. **Order matters:** $\mathbf{a} \times \mathbf{b}$ and $\mathbf{b} \times \mathbf{a}$ have opposite directions.
2. **Magnitude is not signed area:** A negative component indicates direction; area is the nonnegative magnitude.
3. **Zero cross product:** It means the vectors are parallel/anti-parallel or one input is zero. The zero vector has no direction.
4. **Dot product is not an intersection test:** Perpendicular directions do not guarantee that two lines meet.
5. **Skew lines exist only in 3D or higher:** In a plane, two non-parallel lines intersect.
6. **NumPy broadcasting:** Check shapes before interpreting output. Four parameter values and a 3-component direction vector produce a `(4, 3)` array.
7. **Floating-point comparisons:** Computed values close to zero may not be exactly zero due to rounding. Use a justified tolerance, scaled to the magnitudes involved.
8. **Input validation:** A 3D vector must have three components; a line's direction vector must be nonzero.
9. **Naming:** Avoid overwriting a function name with a variable holding its result.

For line classification in numerical code, a fixed arbitrary tolerance can be misleading when vector scales vary. A robust implementation should normalize or scale its tests and choose tolerances based on numerical precision and the problem's scale.

---

## 10. Quant Finance Connections

### 10.1 Vector representation

A vector can store multiple quantities in a fixed coordinate system. For example, a portfolio of $n$ assets is often represented by a weight vector:

$$
\mathbf{w} = (w_1, w_2, \ldots, w_n).
$$

A return vector is

$$
\mathbf{R} = (R_1, R_2, \ldots, R_n).
$$

Portfolio return is the dot product:

$$
R_p = \mathbf{w} \cdot \mathbf{R} = \sum_{i=1}^{n} w_i R_i.
$$

This is a dot-product application, revisited from Lesson 1. The cross product is a separate 3D geometric operation and should not be substituted for portfolio aggregation.

### 10.2 Optimization and geometry

Later, gradients will describe the direction of steepest local increase of a multivariable function. Constraints define geometric sets such as lines, planes and surfaces. The vector and line concepts in this lesson prepare us to reason about these objects.

### 10.3 Theory versus practice

In quantitative research, mathematical representations are only as useful as their assumptions and data definitions. Numerical calculations require attention to scale, floating-point error, data quality and model interpretation. A correct geometric calculation is not, by itself, evidence of a profitable trading signal.

---

## 11. Practice Questions — Attempt Before Looking for Solutions

### A. Conceptual

1. **Easy:** Why is the cross product of two parallel vectors the zero vector?
2. **Easy:** What changes and what stays the same when the order of a cross product is reversed?
3. **Medium:** Why does $\mathbf{d}_1 \cdot \mathbf{d}_2 = 0$ not prove that two 3D lines intersect?
4. **Medium:** Explain the difference between parallel distinct and coincident lines.
5. **Hard:** Why does a nonzero scalar triple product $\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2)$, together with non-parallel directions, establish that two lines are skew?

### B. Numerical

1. Calculate $(1, 2, 3) \times (4, 5, 6)$.
2. Find the point on $\mathbf{r}(t) = (2, 3, 1) + t(1, 2, 3)$ when $t = -2$.
3. Find the area of the parallelogram formed by $\mathbf{a} = (3, 0, 0)$ and $\mathbf{b} = (0, 4, 0)$.

### C. Coding

1. Write a pure-Python function `cross_product(a, b)` that validates 3D inputs and returns the cross product. Test it on `(1, 2, 3)` and `(4, 5, 6)`.
2. Use NumPy to generate points on $\mathbf{r}(t) = (1, 2, 3) + t(2, 1, 4)$ for `t_values = [0, 1, 2, 3, 4]`. Expected output shape: `(5, 3)`.

Do not reveal solutions until the learner attempts the questions or explicitly asks for solutions.

---

## 12. Quant Researcher Interview Questions

Try answering aloud, clearly and without relying on memorized wording.

1. **Easy — Quant Developer / Prop Trading:** Explain the geometric meaning of the cross product.
2. **Medium — Quant Research / Bank:** Derive the component formula for $\mathbf{a} \times \mathbf{b}$.
3. **Medium — Quant Developer / HFT:** Explain why the cross product is anti-commutative.
4. **Medium — Quant Research:** How can you classify two lines in 3D as coincident, parallel distinct, intersecting or skew?
5. **Hard — Quant Research / Mathematical Finance:** Derive why the scalar triple product tests coplanarity.
6. **Medium — Quant Developer:** Explain the shapes and broadcasting in `t_values[:, np.newaxis] * d`.
7. **Hard — Explain to a PM:** Explain the difference between a mathematical result being correct and that result being economically useful in a trading model.

Model answers should be attempted first; then review the reasoning, likely follow-ups and what the interviewer is testing.

---

## 13. Cheat Sheet

### Formulas to remember

**Cross product**

$$\boxed{\mathbf{a} \times \mathbf{b} = (a_2b_3 - a_3b_2,\; a_3b_1 - a_1b_3,\; a_1b_2 - a_2b_1)}$$

**Magnitude / parallelogram area**

$$\boxed{\lVert \mathbf{a} \times \mathbf{b} \rVert = \lVert \mathbf{a} \rVert \, \lVert \mathbf{b} \rVert \sin\theta}$$

**Anti-commutativity**

$$\boxed{\mathbf{a} \times \mathbf{b} = -(\mathbf{b} \times \mathbf{a})}$$

**Line equation**

$$\boxed{\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{d}}$$

**Scalar triple product**

$$\boxed{\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2)}$$

**Anti-commutativity**

$$
\boxed{\mathbf{a} \times \mathbf{b} = -(\mathbf{b} \times \mathbf{a})}
$$

**Line equation**

$$
\boxed{\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{d}}
$$

**Scalar triple product**

$$
\boxed{\mathbf{v} \cdot (\mathbf{d}_1 \times \mathbf{d}_2)}
$$

### Common mistakes

- Reversing the cross-product order without reversing the sign.
- Treating a negative component as negative area.
- Confusing a zero cross product with perpendicular vectors.
- Assuming perpendicular line directions mean the lines intersect.
- Forgetting that skew lines are non-coplanar.
- Misreading NumPy output dimensions.
- Overwriting a function name with an array.

### Three-line Hinglish revision

1. Cross product do vectors se ek perpendicular vector deta hai; magnitude parallelogram ka area hota hai.
2. 3D line = starting point + parameter × direction vector; negative parameter opposite direction mein move karta hai.
3. Lines classify karne ke liye pehle direction cross product, phir zarurat ke hisaab se base-point cross product ya scalar triple product check karo.

---

## 14. Lesson Checkpoint

Answer these three questions without looking at the notes:

1. If $\mathbf{a} \times \mathbf{b} = (0, 0, 5)$, what is $\mathbf{b} \times \mathbf{a}$?
2. Two non-parallel 3D lines have a nonzero scalar triple product. What is their relationship?
3. What does the magnitude $\|\mathbf{a} \times \mathbf{b}\|$ represent geometrically?

**Mastery rule:** We move to Lesson 3 after the learner can explain the core geometry, classify line relationships, and implement the basic operations without relying on copied code.
Calculus_III_Lesson_2_Cross_Product_Lines_in_Space.md
Displaying Calculus_III_Lesson_2_Cross_Product_Lines_in_Space.md.