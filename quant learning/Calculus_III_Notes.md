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


# Quant Finance Mathematics — Calculus III
## Lesson 3: Functions of Several Variables (`CORE` | `Completed`)

---

## Full Syllabus

| Detail | Description |
| :--- | :--- |
| **Estimated study time** | 3–4 hours |
| **Prerequisites** | Calculus I, basic differentiation, vectors and dot product |
| **Main topics** | Multivariable functions, domain/range, surfaces, level curves, partial derivatives, gradients, gradient descent |
| **Quant relevance** | Portfolio optimization, risk modeling, parameter calibration, machine learning and alpha research |

---

## 1. Why do we need functions of several variables?

### English intuition
In basic calculus, we usually study a function with one independent variable:

$$
y = f(x)
$$

For example:

$$
y = x^2
$$

But real-world financial problems rarely depend on just one variable.

A portfolio's risk may depend on multiple asset weights. An option's price may depend on spot price, volatility, interest rate and time to expiry. A machine-learning model may depend on hundreds of parameters.

Therefore, we need functions of several variables.

### Hinglish intuition
Dost, imagine tum ek portfolio bana rahe ho jisme Nifty aur Bank Nifty ke instruments hain.

Portfolio ka risk sirf ek variable par depend nahi karega. Dono instruments ke weights change honge, toh risk bhi change hoga.

Isliye humein aise functions chahiye:

$$
z = f(x, y)
$$

Yahan:
- $x$ = first independent variable
- $y$ = second independent variable
- $z$ = dependent variable or output

> **Quant takeaway:** A Quant Researcher must understand how multiple inputs jointly affect an output.

---

## 2. Functions of two variables

A function of two variables is a mathematical rule that takes two inputs and produces one output.

General representation:

$$
z = f(x, y)
$$

Consider:

$$
f(x, y) = x^2 + y^2
$$

Here:
- $x, y$: independent variables
- $f(x, y)$: dependent output

### Worked example
Suppose:

$$
f(x, y) = x^2 + y^2
$$

Calculate the output at $x = 2,\ y = 3$.

Substitute:

$$
f(2, 3) = 2^2 + 3^2
$$

$$
= 4 + 9 = \boxed{13}
$$

The output is **13**.

### Important distinction

| Function | Inputs | Geometric representation |
| :--- | :--- | :--- |
| $y = f(x)$ | One | 2D curve |
| $z = f(x, y)$ | Two | 3D surface |
| $w = f(x, y, z)$ | Three | 4D mathematical relationship |

A function with three independent variables cannot be directly visualized as an ordinary 3D surface because its output adds another dimension.

---

## 3. Domain and Range

These two concepts are fundamental to understanding any mathematical function.

### 3.1 Domain
**Definition:** Domain is the set of all valid input values for which a function is mathematically defined.

Example:

$$
f(x, y) = x^2 + y^2
$$

Both $x$ and $y$ can take any real value.

Therefore:

$$
\boxed{D = \mathbb{R}^2}
$$

Another example:

$$
f(x, y) = \sqrt{x - y}
$$

For real-valued outputs, the expression inside the square root must be non-negative:

$$
x - y \geq 0
$$

Therefore:

$$
\boxed{x \geq y}
$$

This is the domain restriction.

### 3.2 Range
**Definition:** Range is the set of all possible output values produced by the function over its domain.

Consider:

$$
f(x, y) = x^2 + y^2
$$

Since squares cannot be negative:

$$
x^2 + y^2 \geq 0
$$

The minimum output is zero, achieved at $(0, 0)$. There is no upper limit.

Therefore:

$$
\boxed{R = [0, \infty)}
$$

### Domain vs Range

| Domain | Range |
| :--- | :--- |
| Valid inputs | Possible outputs |
| What can we put into the function? | What can the function produce? |
| Input space | Output space |

> **Hinglish:** Domain matlab function mein kaunse inputs allowed hain. Range matlab un inputs se kaunse outputs mil sakte hain.

### Quant finance application
Suppose an option-pricing model accepts:
- Spot price $S > 0$
- Volatility $\sigma \geq 0$
- Time to expiry $T \geq 0$

These restrictions are part of the model's valid input domain. Feeding invalid inputs can lead to meaningless outputs or numerical errors.

---

## 4. 3D surfaces

A function of two variables can be represented geometrically as a surface in three-dimensional space.

Consider:

$$
z = x^2 + y^2
$$

The three axes are:
- **X-axis:** $x$
- **Y-axis:** $y$
- **Z-axis:** $z$

This surface is called an **elliptic paraboloid** (a 3D bowl opening upward from the origin).

```
        z (Height)
        |      \         /
        |       \       /
        |        \     /    <-- Elliptic Paraboloid: z = x^2 + y^2
        |         \___/
        +-------------(0,0,0)-----> y
       /
      /
     x
```

### How to understand it
Calculate some values:

| $x$ | $y$ | $z = x^2 + y^2$ |
| :---: | :---: | :---: |
| $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ |
| $0$ | $1$ | $1$ |
| $2$ | $0$ | $4$ |
| $0$ | $2$ | $4$ |
| $2$ | $2$ | $8$ |

**Observations:**
1. The minimum value is at $(0, 0, 0)$.
2. Moving away from the origin increases the output.
3. The surface rises in every direction away from the origin.

### Python: 3D surface plot
**Goal:** Generate a visual representation of the function.

```python
import numpy as np
import matplotlib.pyplot as plt

# Generate x and y coordinates
x = np.linspace(-5, 5, 100)
y = np.linspace(-5, 5, 100)

# Create a coordinate grid
X, Y = np.meshgrid(x, y)

# Calculate function output
Z = X**2 + Y**2

# Create 3D plot
fig = plt.figure()
ax = fig.add_subplot(111, projection="3d")
ax.plot_surface(X, Y, Z)
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_zlabel("Z")
plt.show()
```

### Understanding `np.meshgrid()`
This is an important NumPy operation:

```python
X, Y = np.meshgrid(x, y)
```

It creates coordinate combinations from the `x` and `y` arrays.

For example:

```python
x = [1, 2, 3]
y = [4, 5]
```

The resulting grids are:

```text
X = [[1, 2, 3],
     [1, 2, 3]]

Y = [[4, 4, 4],
     [5, 5, 5]]
```

Now each matching pair represents a point:

```text
(1,4), (2,4), (3,4)
(1,5), (2,5), (3,5)
```

We calculate the function output for every pair.

> **Hinglish:** `meshgrid()` $x$ aur $y$ ke combinations banata hai. Phir hum har combination ke liye $z$ calculate karte hain.

---

## 5. Level curves and contour plots

This is one of the most important topics in multivariable calculus.

### 5.1 What is a level curve?
A level curve represents all input combinations that produce the same function output.

Mathematically:

$$
\boxed{f(x, y) = c}
$$

Here, $c$ is a constant.

Consider:

$$
f(x, y) = x^2 + y^2
$$

Set the output equal to $4$:

$$
x^2 + y^2 = 4
$$

This is a **circle with radius $2$**.

#### Important: A level curve is not just one point
For example:

$$
x^2 + y^2 = 25
$$

The point $(3, 4)$ satisfies this equation:

$$
3^2 + 4^2 = 9 + 16 = 25
$$

But the level curve contains **infinitely many points**, not just $(3, 4)$. Every point satisfying the equation belongs to that same level curve.

### 5.2 Circle example
Given:

$$
f(x, y) = x^2 + y^2
$$

Find the level curve when $c = 36$.

Set:

$$
x^2 + y^2 = 36
$$

Standard circle equation:

$$
(x - h)^2 + (y - k)^2 = r^2
$$

Therefore:
- **Centre:** $(0, 0)$
- **Radius:** $6$

### 5.3 Ellipse example
Consider:

$$
f(x, y) = x^2 + 4y^2
$$

Find the level curve for $c = 16$.

Set:

$$
x^2 + 4y^2 = 16
$$

Divide by $16$:

$$
\frac{x^2}{16} + \frac{y^2}{4} = 1
$$

Standard ellipse equation:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1
$$

This is an **ellipse**:
- **Horizontal semi-axis ($a$):** $4$
- **Vertical semi-axis ($b$):** $2$

```
           y
           |   _.-""""-._  (0, 2)
           | .'          '.
  (-4, 0)  |/              \|  (4, 0)
 ----------+----------------+---------- x
           |\              /|
           | '._        _.'
           |    '-....-'   (0, -2)
```

### 5.4 What is a contour plot?
A contour plot displays multiple level curves on a 2D plane.

```
         y
         |     . - ~ ~ ~ - .
         |   /   . - ~ - .   \
         |  |   /  (0,0)  \   |   <-- Concentric Contours:
         |   \   ' - _ - '   /        c = 1, 4, 9, 16
         |     ' - _ _ _ - '
         +----------------------- x
```

Imagine a mountain:
- Different heights represent different function outputs.
- Each contour line connects locations at the same height.
- **Closely spaced contours** indicate a steep change in height.
- **Widely spaced contours** indicate a gradual change.

### Python: Contour plot

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-5, 5, 100)
y = np.linspace(-5, 5, 100)
X, Y = np.meshgrid(x, y)
Z = X**2 + Y**2

plt.contour(X, Y, Z, levels=[1, 4, 9, 16])
plt.xlabel("X")
plt.ylabel("Y")
plt.title("Contour Plot")
plt.grid()
plt.show()
```

### Surface vs contour plot

| 3D Surface | 2D Contour |
| :--- | :--- |
| Displays the full surface | Displays constant-output curves |
| Has $x$, $y$ and $z$ axes | Has $x$ and $y$ axes |
| Shows height visually | Shows equal-value regions |
| Useful for understanding shape | Useful for understanding geometry and optimization |

### Quant finance application
Suppose we define a simplified portfolio objective:

$$
J(w_1, w_2) = (w_1 - 0.6)^2 + (w_2 - 0.4)^2
$$

Here:
- $w_1$: weight of asset 1
- $w_2$: weight of asset 2
- $J$: distance-based objective

The minimum occurs at:

$$
(w_1, w_2) = (0.6, 0.4)
$$

A contour plot would show concentric level curves around this minimum.

> **Important limitation:** This is a simplified mathematical objective, not a complete portfolio-risk model. A more realistic portfolio variance model is:
> $$\boxed{\sigma_p^2 = \mathbf{w}^\top \Sigma \mathbf{w}}$$
> where $\mathbf{w}$ is the portfolio weight vector and $\Sigma$ is the covariance matrix.

---

## 6. Partial derivatives

Now we move from understanding the function's shape to understanding how the function changes.

### 6.1 Why do we need partial derivatives?
Suppose:

$$
z = f(x, y) = x^2 + 3y
$$

The output depends on two inputs. What happens to the output if:
- Only $x$ changes?
- Only $y$ changes?

Partial derivatives answer these questions.

### Definition
A **partial derivative** measures the instantaneous rate of change of a multivariable function with respect to one variable, while holding the other variables constant.

Partial derivative with respect to $x$:

$$
\boxed{
\frac{\partial f}{\partial x}
=
\lim_{h \to 0}
\frac{f(x + h, y) - f(x, y)}{h}
}
$$

Partial derivative with respect to $y$:

$$
\boxed{
\frac{\partial f}{\partial y}
=
\lim_{h \to 0}
\frac{f(x, y + h) - f(x, y)}{h}
}
$$

The symbol $\partial$ represents a partial derivative.

### 6.2 Partial differentiation rules
**The main rule is simple:** When differentiating with respect to one variable, treat the other independent variables as constants.

| Expression | Differentiate w.r.t. $x$ ($\frac{\partial}{\partial x}$) | Differentiate w.r.t. $y$ ($\frac{\partial}{\partial y}$) |
| :---: | :---: | :---: |
| $x^2$ | $2x$ | $0$ |
| $y^2$ | $0$ | $2y$ |
| $3x$ | $3$ | $0$ |
| $5y$ | $0$ | $5$ |
| $4xy$ | $4y$ | $4x$ |
| $7$ | $0$ | $0$ |

#### Worked example 1
Given:

$$
f(x, y) = x^2 + 3y
$$

Differentiate with respect to $x$ (treat $y$ as a constant):

$$
\frac{\partial f}{\partial x} = 2x
$$

Differentiate with respect to $y$ (treat $x$ as a constant):

$$
\frac{\partial f}{\partial y} = 3
$$

Therefore:

$$
\boxed{f_x = 2x, \quad f_y = 3}
$$

#### Worked example 2
Given:

$$
f(x, y) = 3x^2 + 5y^2 + 7
$$

With respect to $x$ and $y$:

$$
f_x = 6x, \qquad f_y = 10y
$$

At $(2, 1)$:

$$
f_x(2, 1) = 12, \qquad f_y(2, 1) = 10
$$

Therefore:

$$
\boxed{\nabla f(2, 1) = [12, 10]}
$$

#### Worked example 3: Cross terms
Given:

$$
f(x, y) = x^2 + 4xy + 2y^2
$$

With respect to $x$:

$$
f_x = 2x + 4y
$$

*(Why is $4xy$ differentiated as $4y$? Because $y$ is treated as a constant: $\frac{\partial}{\partial x}(4xy) = 4y$.)*

With respect to $y$:

$$
f_y = 4x + 4y
$$

At point $(1, 2)$:

$$
f_x(1, 2) = 2(1) + 4(2) = 10
$$

$$
f_y(1, 2) = 4(1) + 4(2) = 12
$$

Therefore:

$$
\boxed{\nabla f(1, 2) = [10, 12]}
$$

### 6.3 Partial derivative vs finite change
This distinction is very important.

Consider:

$$
f(x, y) = x^2 + 3y
$$

At $(2, 4)$:

$$
f(2, 4) = 4 + 12 = 16
$$

Partial derivative with respect to $x$:

$$
f_x = 2x \implies f_x(2, 4) = 4
$$

This means the **local instantaneous rate of change** in the $x$-direction is $4$.

But if $x$ changes from $2$ to $3$, keeping $y$ fixed at $4$:

$$
f(3, 4) = 9 + 12 = 21
$$

Actual finite change:

$$
\Delta f = 21 - 16 = 5
$$

Notice:
- **Partial derivative** = $4$ (tangent slope at $x = 2$)
- **Actual finite change** = $5$ (secant jump from $x = 2$ to $x = 3$)

They are not the same thing. For a small change, the derivative gives a local approximation:

$$
\Delta f \approx f_x \Delta x
$$

When both variables change:

$$
\Delta f \approx f_x \Delta x + f_y \Delta y
$$

This is the first-order approximation and connects to the total differential.

> **Hinglish:** Partial derivative local speed batata hai. Actual finite change batata hai ki input badalne ke baad output kitna change hua. Dono ko confuse nahi karna.

---

## 7. Gradient

The gradient combines all first-order partial derivatives into one vector.

For a function $f(x, y)$, the gradient is:

$$
\boxed{
\nabla f =
\begin{bmatrix}
\frac{\partial f}{\partial x} \\
\frac{\partial f}{\partial y}
\end{bmatrix}
}
$$

The symbol $\nabla$ is called **nabla** or **del**.

For three variables $f(x, y, z)$:

$$
\nabla f =
\begin{bmatrix}
f_x \\
f_y \\
f_z
\end{bmatrix}
$$

### 7.1 Worked example
Given:

$$
f(x, y) = x^2 + 4xy + 2y^2
$$

We calculated $f_x = 2x + 4y$ and $f_y = 4x + 4y$. Therefore:

$$
\nabla f =
\begin{bmatrix}
2x + 4y \\
4x + 4y
\end{bmatrix}
$$

At $(1, 2)$:

$$
\nabla f(1, 2) =
\begin{bmatrix}
10 \\
12
\end{bmatrix}
$$

### 7.2 What does the gradient tell us?
There are three essential properties:

1. **Property 1: Direction of steepest increase**
   The gradient points in the direction where the function increases most rapidly.

2. **Property 2: Magnitude of steepest increase**
   The gradient's magnitude gives the maximum directional derivative when direction is measured using unit Euclidean vectors:

   $$
   \|\nabla f\| = \sqrt{f_x^2 + f_y^2}
   $$

   For our example $\nabla f = [10, 12]$:

   $$
   \|\nabla f\| = \sqrt{10^2 + 12^2} = \sqrt{244} \approx 15.62
   $$

3. **Property 3: Perpendicular to the level curve**
   At a regular point where the gradient is nonzero, the gradient is perpendicular ($90^\circ$) to the tangent of the level curve.

   ```
          y
          |      .-"""-.
          |    .'       '.
          |   |    (0,0)  |------->  ∇f (Gradient points 90° outward)
          |    '.       .'
          |      '-...-'  <-- Level Curve: f(x, y) = c
          +------------------- x
   ```

   **Why?** Along a level curve, the function output remains constant ($df = 0$). Therefore:

   $$
   df = \nabla f \cdot d\mathbf{r} = 0
   $$

   A zero dot product means the two vectors are perpendicular.

### Gradient and negative gradient

| Vector | Meaning |
| :---: | :--- |
| $\nabla f$ | Steepest increase (Steepest Ascent) |
| $-\nabla f$ | Steepest decrease (Steepest Descent) |

> **Hinglish:** Gradient maximum upar jaane ki direction batata hai. Agar minimum chahiye, toh uska opposite direction ($-\nabla f$) use karenge.

---

## 8. Directional derivative — connecting gradient to movement

A directional derivative measures the rate of change of a function in a specified direction.

Suppose we have a unit direction vector:

$$
\mathbf{u} =
\begin{bmatrix}
u_1 \\
u_2
\end{bmatrix}
$$

Then:

$$
\boxed{D_{\mathbf{u}} f = \nabla f \cdot \mathbf{u}}
$$

Using the dot product:

$$
D_{\mathbf{u}} f = f_x u_1 + f_y u_2
$$

### Worked example
Suppose:

$$
\nabla f = [3, 4]
$$

And the direction vector is $\mathbf{u} = [1, 0]$ (already a unit vector). Then:

$$
D_{\mathbf{u}} f = [3, 4] \cdot [1, 0] = 3(1) + 4(0) = \boxed{3}
$$

If we move in the $x$-direction, the function increases at a rate of $3$ per unit distance.

Now consider the unit direction $\mathbf{u} = [0, 1]$:

$$
D_{\mathbf{u}} f = 3(0) + 4(1) = \boxed{4}
$$

The rate of increase in the $y$-direction is $4$.

> **Important:** The direction vector must have unit magnitude ($\|\mathbf{u}\| = 1$) for this formula to represent the derivative per unit distance. If the supplied direction $\mathbf{v}$ is not a unit vector, normalize it first:
> $$\mathbf{u} = \frac{\mathbf{v}}{\|\mathbf{v}\|}$$

---

## 9. Gradient Descent

Gradient Descent is an iterative optimization algorithm used to minimize an objective function.

It is widely used in:
- Machine learning
- Statistical estimation
- Portfolio optimization
- Parameter calibration
- Numerical optimization

### 9.1 Intuition
Imagine standing on a mountain and wanting to reach the lowest point. You don't know the entire mountain shape, but you can measure the local slope at your current location. You repeatedly move in the direction of steepest decrease ($-\nabla J$).

```
    Loss J(w)
       |  \                     /
       |   \ w_0               /
       |    * -> step         /
       |       \ w_1         /
       |        * -> step   /
       |           \       /
       |            '-._.-'  <-- Global Minimum (∇J = 0)
       +--------------------------> Parameter w
```

### 9.2 Mathematical formula
For a single parameter:

$$
\boxed{
w_{\text{new}} = w_{\text{old}} - \eta J'(w)
}
$$

For multiple parameters:

$$
\boxed{
\boldsymbol{\theta}_{\text{new}} = \boldsymbol{\theta}_{\text{old}} - \eta \nabla J(\boldsymbol{\theta})
}
$$

| Symbol | Meaning |
| :---: | :--- |
| $w$ | Model parameter |
| $\boldsymbol{\theta}$ | Parameter vector |
| $J$ | Objective or loss function |
| $\nabla J$ | Gradient of objective |
| $\eta$ | Learning rate |

### 9.3 Worked numerical example
Minimize:

$$
J(w) = w^2
$$

- **Starting point:** $w = 3$
- **Learning rate:** $\eta = 0.1$

**Step 1: Differentiate**

$$
J'(w) = 2w
$$

**Step 2: Calculate gradient at $w = 3$**

$$
J'(3) = 2(3) = 6
$$

**Step 3: Apply update**

$$
w_{\text{new}} = 3 - (0.1 \times 6) = \boxed{2.4}
$$

**Step 4: Compare objective**
- Before: $J(3) = 3^2 = 9$
- After: $J(2.4) = (2.4)^2 = 5.76$

The objective decreased from $9$ to $5.76$, moving towards the minimum at $w = 0$.

### 9.4 Learning rate ($\eta$)
The learning rate controls the size of each update and is one of the most important parameters in Gradient Descent.

- **Case 1: Very small learning rate ($\eta = 0.00001$)**
  $$w_{\text{new}} = 3 - (0.00001 \times 6) = 2.99994$$
  *Observation:* **Slow convergence** — the update is extremely small and takes many iterations.

- **Case 2: Moderate learning rate ($\eta = 0.1$)**
  $$w_{\text{new}} = 2.4$$
  *Observation:* Steady, smooth progress toward the minimum.

- **Case 3: Larger learning rate ($\eta = 0.6$)**
  $$w_{\text{new}} = 3 - (0.6 \times 6) = -0.6$$
  The update crosses the minimum at zero (**overshooting**). However, $J(-0.6) = 0.36 < 9$, so overshooting does not automatically mean divergence.

- **Case 4: Excessively large learning rate ($\eta = 1.1$)**
  $$w_{\text{new}} = 3 - (1.1 \times 6) = -3.6 \implies J(-3.6) = 12.96 > 9$$
  *Observation:* **Divergence** — the objective worsens and moves away from the minimum.

#### Comparison table

| Learning rate ($\eta$) | New $w$ | New objective $J(w)$ | Observation |
| :---: | :---: | :---: | :--- |
| $0.00001$ | $2.99994$ | $8.9996400036$ | Very slow |
| $0.1$ | $2.4$ | $5.76$ | Good progress |
| $0.6$ | $-0.6$ | $0.36$ | Overshoot, but improvement |
| $1.1$ | $-3.6$ | $12.96$ | Objective worsens (diverges) |

#### A useful mathematical result
For the particular objective $J(w) = w^2$:

$$
w_{\text{new}} = w - \eta(2w) = w(1 - 2\eta)
$$

For convergence from a nonzero starting point, we require:

$$
|1 - 2\eta| < 1 \implies \boxed{0 < \eta < 1}
$$

*(Note: This convergence range applies to this specific 1D quadratic with this update rule; it is not a universal learning-rate rule for every optimization problem.)*

---

## 10. Gradient Descent vs Gradient Ascent

These two methods use opposite update directions.

| Gradient Descent | Gradient Ascent |
| :--- | :--- |
| Minimizes objective | Maximizes objective |
| Moves opposite to gradient ($-\nabla J$) | Moves along gradient ($+\nabla J$) |
| Subtracts gradient | Adds gradient |
| Used for minimizing loss / risk | Used for maximizing likelihood / reward |

**Formulas:**

- **Gradient Descent:**
  $$\boldsymbol{\theta}_{\text{new}} = \boldsymbol{\theta}_{\text{old}} - \eta \nabla J$$
- **Gradient Ascent:**
  $$\boldsymbol{\theta}_{\text{new}} = \boldsymbol{\theta}_{\text{old}} + \eta \nabla J$$

### Numerical comparison
Suppose $J(w) = w^2$, $w = 3$, and $\eta = 0.1$, so $J'(3) = 6$:
- **Gradient Descent:** $w_{\text{new}} = 3 - 0.6 = 2.4$ (moves toward minimum at $0$)
- **Gradient Ascent:** $w_{\text{new}} = 3 + 0.6 = 3.6$ (increases the objective)

---

## 11. Quant Finance applications

### 11.1 Portfolio optimization
Suppose we have a portfolio with $n$ assets. Let:

$$
\mathbf{w} =
\begin{bmatrix}
w_1 \\
w_2 \\
\vdots \\
w_n
\end{bmatrix}
$$

The portfolio variance is:

$$
\boxed{\sigma_p^2 = \mathbf{w}^\top \Sigma \mathbf{w}}
$$

Where:
- $\mathbf{w}$: portfolio weights
- $\Sigma$: covariance matrix
- $\sigma_p^2$: portfolio variance

A Quant Researcher may want to minimize portfolio variance subject to constraints, such as:

$$
\sum_{i=1}^{n} w_i = 1
$$

This is a **constrained optimization problem** (we will study Lagrange multipliers in Lesson 4).

### 11.2 Option pricing
An option price can be represented as a function of several variables:

$$
C = f(S, K, T, r, \sigma)
$$

Where:
- $S$: underlying spot price
- $K$: strike price
- $T$: time to expiry
- $r$: risk-free interest rate
- $\sigma$: volatility

Partial derivatives measure sensitivity ("the Greeks") to individual inputs:
- **Delta ($\Delta$):** $\frac{\partial C}{\partial S}$ (sensitivity to spot price)
- **Vega ($\mathcal{V}$):** $\frac{\partial C}{\partial \sigma}$ (sensitivity to volatility)

### 11.3 Machine learning and alpha research
Suppose a model predicts returns using parameters:

$$
\hat{y} = f(x_1, x_2, \ldots, x_n; \boldsymbol{\theta})
$$

We define a loss function $J(\boldsymbol{\theta})$ and use Gradient Descent to update parameters. However, a lower training loss does not guarantee better out-of-sample trading performance. A research-quality workflow must also consider:
- Look-ahead bias
- Data leakage
- Overfitting
- Transaction costs & slippage
- Out-of-sample performance
- Robustness across market regimes

> **Theory vs reality:** Optimization finds a solution to the objective you provide. It does not guarantee that the objective represents a genuine, tradable market opportunity.

---

## 12. Python implementation of Gradient Descent

### 12.1 From scratch — no optimization library
We minimize $J(x, y) = x^2 + 4y^2$, where $J_x = 2x$ and $J_y = 8y$, starting at $(x, y) = (3, 2)$ with $\eta = 0.1$:

```python
# Objective function
def objective(x, y):
    return x**2 + 4 * y**2

# Gradient function
def gradient(x, y):
    dx = 2 * x
    dy = 8 * y
    return dx, dy

# Starting parameters
x = 3.0
y = 2.0

# Learning rate
eta = 0.1

# Gradient descent iterations
for step in range(10):
    # Calculate gradient
    dx, dy = gradient(x, y)
    # Update parameters
    x = x - eta * dx
    y = y - eta * dy
    # Calculate updated objective
    loss = objective(x, y)
    print(f"Step {step + 1}: x={x:.4f}, y={y:.4f}, loss={loss:.6f}")
```

**Workflow summary:**
1. Define the objective.
2. Calculate partial derivatives.
3. Choose starting parameters.
4. Calculate the gradient.
5. Update parameters in the opposite direction.
6. Recalculate the objective and repeat.

### 12.2 NumPy implementation

```python
import numpy as np

# Starting parameter vector
theta = np.array([3.0, 2.0])

# Learning rate
eta = 0.1

# Objective function
def objective(theta):
    x, y = theta
    return x**2 + 4 * y**2

# Gradient function
def gradient(theta):
    x, y = theta
    return np.array([
        2 * x,
        8 * y
    ])

# Gradient descent
for step in range(10):
    grad = gradient(theta)
    theta = theta - eta * grad
    loss = objective(theta)
    print(f"Step {step + 1}: theta={theta}, loss={loss:.6f}")
```

#### Why use NumPy?
Instead of separately updating $x$ and $y$, NumPy allows us to update the entire parameter vector as a single vectorized operation:

$$
\boldsymbol{\theta} = \begin{bmatrix} x \\ y \end{bmatrix}, \qquad \nabla J = \begin{bmatrix} 2x \\ 8y \end{bmatrix}
$$

#### Complexity
For this two-variable objective:
- Gradient calculation: $\mathcal{O}(1)$
- Parameter update: $\mathcal{O}(1)$
- Total for $k$ iterations: $\mathcal{O}(k)$

For an objective with $n$ parameters where each gradient component takes $\mathcal{O}(1)$ time, the total cost is typically $\mathcal{O}(kn)$.

#### Common Python pitfalls
1. Incorrect gradient formula.
2. Updating one variable but forgetting another.
3. Using an inappropriate learning rate.
4. Confusing array shapes and broadcasting.
5. Stopping without checking convergence.
6. Failing to check whether the objective actually decreases.

---

## 13. Theory vs reality — important research limitations

| Mathematical idea | Practical limitation |
| :--- | :--- |
| Gradient points towards steepest increase | Only a local direction |
| Negative gradient points towards steepest decrease | May lead to a local rather than global minimum |
| Gradient Descent minimizes an objective | The chosen objective may not represent economic value |
| Lower training loss | Does not guarantee out-of-sample success |
| Small gradient ($\nabla J \approx \mathbf{0}$) | Does not always mean a global optimum (could be a saddle point) |
| Large learning rate | May cause overshooting or divergence |
| Contour plot | Only visualizes selected level values |

> **Key rule:** For quantitative research, never conclude that a model is profitable just because an optimizer found a low loss. Always test economic significance, transaction costs, robustness, and out-of-sample performance.

---

## 14. Practice questions

> *Do not look up the answers. Attempt them independently.*

### A. Conceptual questions
1. **Easy:** What is the difference between a function of one variable and a function of two variables?
2. **Easy:** Explain domain and range with an example.
3. **Medium:** Why is $f(x, y) = x^2 + y^2$ represented by a 3D surface?
4. **Medium:** What does a level curve represent?
5. **Hard:** Why does the gradient point in the direction of maximum directional increase?

### B. Numerical questions
1. Given $f(x, y) = 3x^2 + 2y^2$, calculate the gradient $\nabla f$ at $(2, 3)$.
2. Given $f(x, y) = x^2 + 4y^2$, find the level curve for $c = 16$ and identify its semi-axes.
3. Given $J(w) = w^2$, starting at $w = 5$, perform one Gradient Descent update using $\eta = 0.1$.

### C. Coding questions

#### Coding 1 — Easy
Write a Python function that:
- Accepts `x` and `y`.
- Calculates $f(x, y) = x^2 + 3y^2$.
- Returns the result.

**Expected I/O:**
- Input: `x = 2, y = 3`
- Output: `31`

#### Coding 2 — Medium
Implement Gradient Descent from scratch for $J(w) = w^2$.

**Requirements:**
- Starting point: $w = 5$
- Learning rate: $\eta = 0.1$
- Iterations: `10`
- Print $w$ and objective after each iteration.

**Expected behavior:** The absolute value of $w$ should approach zero.

---

## 15. Quant Researcher interview questions

> *Attempt these when ready. Model answers will be provided only after you attempt them.*

| No. | Question | Difficulty | Firm type |
| :---: | :--- | :---: | :--- |
| 1 | What is the geometric interpretation of a gradient? | Easy | Bank |
| 2 | Why is the gradient perpendicular to a level curve? | Medium | Bank |
| 3 | What happens if the learning rate is excessively large? | Medium | Prop Trading |
| 4 | Explain the difference between local and global minima. | Medium | Hedge Fund |
| 5 | How would you optimize portfolio weights subject to a sum-to-one constraint? | Hard | Hedge Fund |
| 6 | How can poor numerical conditioning affect Gradient Descent? | Hard | Quant Research |
| 7 | Why does minimizing training loss not guarantee trading profitability? | Hard | Quant Research |

---

## 16. Cheat sheet — formulas to remember

| Concept | Formula |
| :--- | :--- |
| **Two-variable function** | $z = f(x, y)$ |
| **Level curve** | $f(x, y) = c$ |
| **Partial derivative w.r.t. $x$** | $\frac{\partial f}{\partial x}$ |
| **Partial derivative w.r.t. $y$** | $\frac{\partial f}{\partial y}$ |
| **Gradient** | $\nabla f = \begin{bmatrix} f_x \\ f_y \end{bmatrix} = [f_x, f_y]^\top$ |
| **Gradient magnitude** | $\|\nabla f\| = \sqrt{f_x^2 + f_y^2}$ |
| **Directional derivative** | $D_{\mathbf{u}} f = \nabla f \cdot \mathbf{u}$ |
| **Gradient Descent** | $\boldsymbol{\theta}_{\text{new}} = \boldsymbol{\theta}_{\text{old}} - \eta \nabla J$ |
| **Gradient Ascent** | $\boldsymbol{\theta}_{\text{new}} = \boldsymbol{\theta}_{\text{old}} + \eta \nabla J$ |
| **Portfolio variance** | $\sigma_p^2 = \mathbf{w}^\top \Sigma \mathbf{w}$ |

### Five common mistakes
1. Confusing a level-curve equation ($f(x, y) = c$) with a single point on the curve.
2. Confusing a partial derivative (instantaneous rate) with a finite change ($\Delta f$).
3. Forgetting to hold other variables constant during partial differentiation.
4. Confusing gradient direction ($+\nabla J$) with negative-gradient direction ($-\nabla J$).
5. Assuming every Gradient Descent problem converges to the global optimum just because the learning rate is small.

### Three-line Hinglish revision
- Multivariable function mein multiple inputs hote hain aur ek output hota hai.
- Partial derivative ek input ka local effect batata hai; gradient saare partial derivatives ko combine karta hai.
- Minimum ke liye negative gradient ($-\nabla J$) use karte hain, aur learning rate ($\eta$) step size control karta hai.
Calculus_III_Lesson_3_Functions_of_Several_Variables.md
Displaying Calculus_III_Lesson_3_Functions_of_Several_Variables.md.


# Calculus III — Lesson 4: Partial Derivatives & Optimization
**Expanded Full-Detail Notes for Quant Research**

* **Course:** Calculus III
* **Lesson:** 4 — Partial Derivatives & Optimization
* **Priority:** CORE
* **Estimated study/revision time:** 3–4 hours
* **Prerequisites:** Functions of several variables, vectors and dot product, basic differentiation, matrix algebra basics
* **Why this matters:** Quant research routinely studies functions with many inputs: portfolio risk as a function of weights, option value as a function of market variables, execution cost as a function of order size and urgency, and model loss as a function of parameters. Partial derivatives measure local sensitivity; gradients identify directions of change; Hessians describe local curvature; constrained optimization formalizes decisions under budgets, exposure limits and risk constraints.

---

## 1. Learning objectives

By the end of this lesson, you should be able to:

1. Explain the difference between an ordinary derivative and a partial derivative.
2. Calculate first- and second-order partial derivatives.
3. Apply the multivariable chain rule.
4. Interpret a gradient as a vector of sensitivities and as the direction of steepest local increase.
5. Find stationary points and distinguish them from general critical points.
6. Build and interpret a Hessian matrix.
7. Classify a two-variable stationary point using the second-derivative test.
8. Explain why a zero Hessian determinant makes the standard test inconclusive.
9. Formulate constrained optimization with Lagrange multipliers.
10. Interpret a Lagrange multiplier as a shadow price under suitable regularity conditions.
11. Derive the two-asset minimum-variance portfolio weights.
12. Express the $N$-asset portfolio variance as $w^T\Sigma w$.
13. Explain singular and ill-conditioned covariance matrices and their effect on optimization.
14. Implement calculations from scratch and with NumPy/SciPy.
15. Identify estimation error, overfitting, look-ahead bias and implementation costs in portfolio optimization.

---

## 2. Intuition first: why partial derivatives?

### 2.1 One input versus many inputs

For a single-input function,

$$
y = f(x),
$$

the derivative $dy/dx$ measures how the output changes when the input $x$ changes locally.

But a quant model often has several inputs:

$$
z = f(x, y).
$$

For example, a portfolio's risk may depend on two asset weights:

$$
\sigma_p^2 = f(w_A, w_B).
$$

If we change $w_A$, what happens to risk while temporarily holding $w_B$ fixed? That is a partial derivative:

$$
\frac{\partial f}{\partial w_A}
$$

If we change $w_B$, holding $w_A$ fixed:

$$
\frac{\partial f}{\partial w_B}
$$

* **English:** A partial derivative measures the local sensitivity of a multivariable function to one input, with the other inputs held fixed.
* **Hinglish:** Socho portfolio mein Asset A aur Asset B ke weights hain. Agar hum sirf A ka weight thoda badhate hain aur B ko temporarily constant rakhte hain, portfolio risk kitna change hota hai? Ye partial derivative batata hai.

The phrase *"holding the other variables fixed"* is essential. It defines the particular sensitivity being measured.

### 2.2 A simple business analogy

Suppose a shop's daily profit is

$$
P(q, p) = pq - C(q),
$$

where:
* $q$ = quantity sold,
* $p$ = selling price per unit,
* $C(q)$ = total cost.

Then:
* $\partial P/\partial q$: local profit sensitivity to quantity, holding price fixed.
* $\partial P/\partial p$: local profit sensitivity to price, holding quantity fixed.

In a real business, changing price may also change quantity demanded. The partial derivative is a controlled local sensitivity, not automatically the full real-world effect. The chain rule handles linked inputs.

---

## 3. Formal definition of a partial derivative

For a function $f(x, y)$, the partial derivative with respect to $x$ at $(a, b)$ is

$$
f_x(a, b) = \frac{\partial f}{\partial x}(a, b) = \lim_{h \to 0} \frac{f(a + h, b) - f(a, b)}{h},
$$

provided the limit exists.

Similarly,

$$
f_y(a, b) = \frac{\partial f}{\partial y}(a, b) = \lim_{h \to 0} \frac{f(a, b + h) - f(a, b)}{h}.
$$

Notice:
* In $f_x$, $y = b$ remains fixed.
* In $f_y$, $x = a$ remains fixed.

### 3.1 Calculation rules

When differentiating with respect to $x$:
* Treat $y$ as a constant.
* Differentiate powers of $x$ normally.
* Terms containing no $x$ have derivative zero.

**Example:**

$$
f(x, y) = 3x^2y + 5xy^2 + 7y^3.
$$

With respect to $x$, treat $y$ as a constant:

$$
f_x = 6xy + 5y^2.
$$

With respect to $y$, treat $x$ as a constant:

$$
f_y = 3x^2 + 10xy + 21y^2.
$$

**Worked numeric evaluation:**

At $(x, y) = (2, 1)$:

$$
f_x(2, 1) = 6(2)(1) + 5(1)^2 = 17,
$$

$$
f_y(2, 1) = 3(2)^2 + 10(2)(1) + 21(1)^2 = 53.
$$

**Interpretation:** Near this point, holding $y$ fixed, a small increase in $x$ changes $f$ at approximately $17$ output-units per $x$-unit. Holding $x$ fixed, a small increase in $y$ changes $f$ at approximately $53$ output-units per $y$-unit.

These are local approximations, not necessarily exact changes for large moves.

---

## 4. Second-order and mixed partial derivatives

First derivatives measure local sensitivity. Second derivatives measure how that sensitivity itself changes.

For $f(x, y)$:

$$
f_{xx} = \frac{\partial}{\partial x}(f_x), \qquad f_{yy} = \frac{\partial}{\partial y}(f_y).
$$

Mixed partial derivatives are:

$$
f_{xy} = \frac{\partial}{\partial y}(f_x), \qquad f_{yx} = \frac{\partial}{\partial x}(f_y).
$$

### 4.1 Full worked example

Let

$$
f(x, y) = x^2y + 3xy^2.
$$

First-order partial derivatives:

$$
f_x = 2xy + 3y^2,
$$

$$
f_y = x^2 + 6xy.
$$

Second-order derivatives:

$$
f_{xx} = 2y,
$$

$$
f_{yy} = 6x,
$$

$$
f_{xy} = 2x + 6y,
$$

$$
f_{yx} = 2x + 6y.
$$

Thus,

$$
f_{xy} = f_{yx}.
$$

### 4.2 Clairaut's theorem

If the relevant second partial derivatives are continuous in a neighbourhood of a point, then

$$
f_{xy} = f_{yx}
$$

at that point.

This is a sufficient condition, not a statement that mixed partials must always be equal for every pathological function.

* **Hinglish:** Pehle $x$ ke respect mein derivative lo, phir $y$; ya pehle $y$, phir $x$. Agar required continuity conditions satisfy hoti hain, dono routes same result denge.

### 4.3 Why mixed derivatives matter in finance

A mixed derivative measures interaction between two inputs.

**Examples:**
* How does option delta change as volatility changes? A mixed sensitivity related to **vanna**.
* How does portfolio risk sensitivity to Asset A's weight change when Asset B's weight changes?
* How does a model's sensitivity to one parameter depend on another parameter?

For a smooth option-value function $V(S, \sigma, t, \ldots)$, cross-partials can describe interactions between market inputs. In practice, Greeks have precise conventions and units; do not identify every mixed partial with a named Greek without checking the definition.

---

## 5. The multivariable chain rule

### 5.1 Why do we need it?

Suppose

$$
z = f(x, y),
$$

but both $x$ and $y$ depend on time $t$:

$$
x = x(t), \qquad y = y(t).
$$

Then changing time changes $z$ through both paths.

The chain rule is

$$
\boxed{\frac{dz}{dt} = \frac{\partial f}{\partial x}\frac{dx}{dt} + \frac{\partial f}{\partial y}\frac{dy}{dt}}
$$

Each term is one route through which time affects the output.

### 5.2 Dependency diagram

```text
          t
         / \
        /   \
       x     y
        \   /
         \ /
          z = f(x,y)
```

The total rate of change adds the contributions through both paths.

### 5.3 Worked example — verify two ways

Let

$$
z = x^2 + y^2, \qquad x = 2t, \qquad y = 3t.
$$

**Method 1: substitute first**

$$
z(t) = (2t)^2 + (3t)^2 = 4t^2 + 9t^2 = 13t^2.
$$

Therefore,

$$
\frac{dz}{dt} = 26t.
$$

At $t = 1$, the derivative is $26$.

**Method 2: chain rule**

$$
f_x = 2x, \qquad f_y = 2y,
$$

$$
\frac{dx}{dt} = 2, \qquad \frac{dy}{dt} = 3.
$$

Therefore,

$$
\frac{dz}{dt} = (2x)(2) + (2y)(3) = 4x + 6y.
$$

Substitute $x = 2t$, $y = 3t$:

$$
\frac{dz}{dt} = 8t + 18t = 26t.
$$

Both methods agree.

### 5.4 Quant interpretation

Suppose portfolio risk $R$ depends on weights $w_A, w_B$, and the weights change through time. Then

$$
\frac{dR}{dt} = \frac{\partial R}{\partial w_A}\frac{dw_A}{dt} + \frac{\partial R}{\partial w_B}\frac{dw_B}{dt}.
$$

The partial derivatives describe sensitivity to each weight; the weight derivatives describe how quickly the portfolio is being rebalanced.

> **Important:** If the covariance matrix also changes with time, then it is another input path. The total derivative must include that path too.

---

## 6. Gradient: all first-order sensitivities together

For $f(x, y)$, define the gradient:

$$
\boxed{\nabla f(x, y) = \begin{bmatrix} f_x \\ f_y \end{bmatrix}}
$$

For $f(x_1, \ldots, x_n)$:

$$
\nabla f = \begin{bmatrix} \partial f/\partial x_1 \\ \vdots \\ \partial f/\partial x_n \end{bmatrix}.
$$

The gradient is a **vector**, not a scalar.

### 6.1 Direction of steepest increase

At a point where the function is differentiable:
* The gradient points in the direction of **steepest local increase**.
* The negative gradient points in the direction of **steepest local decrease**.
* The gradient magnitude measures the maximum first-order rate of increase per unit distance under the usual Euclidean norm.

For a small displacement $\Delta x$, the first-order approximation is

$$
f(x + \Delta x) \approx f(x) + \nabla f(x)^T \Delta x.
$$

The term $\nabla f(x)^T \Delta x$ is the local linear prediction of the output change.

### 6.2 Level curves and perpendicularity

A level curve is the set of points where

$$
f(x, y) = c
$$

for a constant $c$.

Moving along a smooth level curve does not change the function value. If $v$ is a tangent direction to the level curve, then locally

$$
\nabla f \cdot v = 0.
$$

Therefore, the gradient is **perpendicular** to the level curve when the gradient is nonzero.

```text
             gradient
                ↑
                |
       level curve: f(x,y)=c
          ------•------
                |
```

* **Hinglish:** Level curve par move karoge to function ki value same rahegi. Gradient us direction mein hota hai jahan value sabse tez badhti hai. Isliye gradient level curve ke perpendicular hota hai.

### 6.3 Worked example

Let

$$
f(x, y) = x^2 + 3y^2.
$$

Then

$$
\nabla f = \begin{bmatrix} 2x \\ 6y \end{bmatrix}.
$$

At $(1, 2)$:

$$
\nabla f(1, 2) = \begin{bmatrix} 2 \\ 12 \end{bmatrix}.
$$

This says the function is locally much more sensitive to $y$ than to $x$ at this point, per one unit of each coordinate. The units and scaling of the inputs matter when comparing sensitivities.

### 6.4 Gradient descent connection

To minimize a differentiable objective $J(\theta)$, a basic gradient-descent update is

$$
\boxed{\theta_{k+1} = \theta_k - \eta \nabla J(\theta_k)}
$$

where:
* $\theta_k$ = current parameter vector,
* $\eta > 0$ = learning rate / step size,
* $\nabla J$ = gradient.

The minus sign moves against the local increase direction.

If $\eta$ is:
* **Too small:** progress may be very slow.
* **Too large:** updates may overshoot or diverge.
* **Sensibly chosen:** the objective may decrease, subject to assumptions and algorithm details.

Gradient descent is not guaranteed to find a global minimum for every non-convex objective.

**Quant/ML application:**
For a model with parameters $\theta$, the loss $J(\theta)$ measures mismatch between predictions and targets. The gradient tells us how to adjust parameters locally to reduce loss. In trading research, a low training loss does not establish a profitable strategy: out-of-sample validation, realistic costs and leakage controls remain essential.

---

## 7. Stationary points and critical points

### 7.1 Stationary point

For a differentiable function of two variables, a stationary point satisfies

$$
\boxed{f_x(x^*, y^*) = 0, \qquad f_y(x^*, y^*) = 0}
$$

or equivalently,

$$
\nabla f(x^*, y^*) = 0.
$$

At such a point, there is no first-order change in any direction.

### 7.2 Critical point

A critical point is generally a point in the domain where:
* the gradient is zero, or
* one or more required first derivatives do not exist.

Every stationary point is a critical point, but not every critical point is stationary.

### 7.3 Example: find a stationary point

Let

$$
J(x, y) = (x - 4)^2 + 2(y - 3)^2.
$$

First derivatives:

$$
J_x = 2(x - 4), \qquad J_y = 4(y - 3).
$$

Set them equal to zero:

$$
2(x - 4) = 0 \Rightarrow x = 4,
$$

$$
4(y - 3) = 0 \Rightarrow y = 3.
$$

The stationary point is $(4, 3)$.

The function is a sum of nonnegative squared terms, so its global minimum is $J(4, 3) = 0$. The Hessian test below also confirms a strict local minimum.

---

## 8. The Hessian matrix: local curvature

### 8.1 Definition

The Hessian collects all second-order partial derivatives:

$$
\boxed{
H_f(x, y) = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}
}
$$

For a sufficiently smooth scalar function of $n$ variables, the Hessian is an $n \times n$ matrix.

If the second partial derivatives are continuous, the Hessian is symmetric:

$$
H = H^T.
$$

### 8.2 Why curvature matters

The gradient describes the local slope. The Hessian describes how that slope changes.

A second-order Taylor approximation around a point $x$ is

$$
f(x + \Delta x) \approx f(x) + \nabla f(x)^T \Delta x + \frac{1}{2} \Delta x^T H(x) \Delta x.
$$

At a stationary point, the gradient term is zero, so local behaviour is governed to second order by

$$
\frac{1}{2} \Delta x^T H(x) \Delta x.
$$

This is why the Hessian helps classify a stationary point.

### 8.3 Two-variable second-derivative test

At a stationary point, define

$$
D = f_{xx}f_{yy} - (f_{xy})^2 = \det(H).
$$

Then, under the standard smoothness conditions:

| Condition | Classification |
| :--- | :--- |
| $D > 0$ and $f_{xx} > 0$ | Strict local minimum |
| $D > 0$ and $f_{xx} < 0$ | Strict local maximum |
| $D < 0$ | Saddle point |
| $D = 0$ | Test is inconclusive |

> **Critical correction:** When $D > 0$, use the sign of $f_{xx}$, **not** $f_{xy}$, to distinguish a minimum from a maximum.

### 8.4 Why does the test work? Geometric intuition

For a symmetric $2 \times 2$ Hessian:
* **Positive definite** curvature means the surface bends upward in every nonzero direction: local minimum.
* **Negative definite** curvature means it bends downward in every nonzero direction: local maximum.
* **Indefinite** curvature means some directions bend upward and others downward: saddle.

The determinant sign helps distinguish these curvature patterns when the Hessian is non-degenerate.

### 8.5 Four worked classifications

#### Example A — local minimum

$$
f(x, y) = x^2 + 4y^2.
$$

Gradient:

$$
f_x = 2x, \qquad f_y = 8y.
$$

Stationary point: $(0, 0)$.

Hessian:

$$
H = \begin{bmatrix} 2 & 0 \\ 0 & 8 \end{bmatrix}.
$$

$$
D = (2)(8) - 0 = 16 > 0, \qquad f_{xx} = 2 > 0.
$$

Therefore, $(0, 0)$ is a strict local minimum. In fact, it is also the global minimum.

#### Example B — local maximum

$$
f(x, y) = -x^2 - 3y^2.
$$

Stationary point: $(0, 0)$.

$$
H = \begin{bmatrix} -2 & 0 \\ 0 & -6 \end{bmatrix}, \qquad D = (-2)(-6) = 12 > 0.
$$

Since $f_{xx} = -2 < 0$, the origin is a strict local maximum.

#### Example C — saddle point

$$
f(x, y) = x^2 - y^2.
$$

Stationary point: $(0, 0)$.

$$
H = \begin{bmatrix} 2 & 0 \\ 0 & -2 \end{bmatrix}, \qquad D = (2)(-2) - 0 = -4 < 0.
$$

Therefore, the origin is a saddle point.

Check by paths:
* Along $y = 0$, $f = x^2 \ge 0$.
* Along $x = 0$, $f = -y^2 \le 0$.

Arbitrarily close to the origin, the function takes values above and below $f(0, 0) = 0$.

#### Example D — inconclusive test

$$
f(x, y) = x^4 + y^4.
$$

At $(0, 0)$, the gradient is zero and all second partial derivatives are zero. Thus $D = 0$.

The second-derivative test is inconclusive. But the function is nonnegative everywhere and equals zero only at the origin, so the origin is a strict global minimum.

This example demonstrates that *"inconclusive"* does not mean *"no minimum"*; it means this particular test cannot decide.

### 8.6 A common error: mixing up the determinant

For

$$
H = \begin{bmatrix} 2 & 4 \\ 4 & 10 \end{bmatrix},
$$

$$
D = (2)(10) - (4)(4) = 20 - 16 = 4.
$$

Since $D > 0$ and $f_{xx} = 2 > 0$, it is a local minimum at a stationary point.

Do not use $f_{xy} = 4$ to decide min versus max.

---

## 9. Positive definiteness and the link to portfolio covariance

A symmetric matrix $A$ is:
* **Positive definite** if $x^T A x > 0$ for every nonzero vector $x$.
* **Positive semidefinite** if $x^T A x \ge 0$ for every vector $x$.
* **Negative definite** if $x^T A x < 0$ for every nonzero vector $x$.
* **Indefinite** if the quadratic form can be positive for some directions and negative for others.

For a $2 \times 2$ symmetric matrix, positive definiteness is equivalent to

$$
a_{11} > 0, \qquad \det(A) > 0.
$$

A covariance matrix $\Sigma$ is **positive semidefinite** in exact arithmetic because

$$
w^T \Sigma w = \operatorname{Var}(w^T R) \ge 0.
$$

It may be **positive definite** if there is no exact linear dependence among the return series and the covariance estimate has full rank.

**Connection:** Portfolio variance is a quadratic form. The same matrix curvature ideas used in the Hessian test appear in portfolio optimization.

---

## 10. Unconstrained optimization

An unconstrained optimization problem has no explicit equality or inequality restrictions on the decision variables.

For a differentiable objective $f(x, y)$, candidate interior optima are often found by solving

$$
\nabla f(x, y) = 0.
$$

Then classify the candidates using the Hessian or another suitable argument.

### 10.1 Worked example

Minimize

$$
J(x, y) = (x - 4)^2 + 2(y - 3)^2.
$$

We found the stationary point $(4, 3)$.

The Hessian is

$$
H = \begin{bmatrix} 2 & 0 \\ 0 & 4 \end{bmatrix}.
$$

It is positive definite, so the point is a strict local minimum. Since the objective is a sum of nonnegative squares and grows as either coordinate moves far away, this is also the global minimum.

### 10.2 Local versus global optimum

* A **local minimum** is no greater than nearby function values.
* A **global minimum** is no greater than every feasible function value in the entire domain.
* A **local maximum** is no smaller than nearby values.
* A **global maximum** is no smaller than every feasible value.

A Hessian test at one point is generally a local test. It does not automatically prove global optimality.

Convexity can help: for a convex objective over a convex feasible set, any local minimum is global. Strict convexity typically gives uniqueness.

---

## 11. Constrained optimization and Lagrange multipliers

### 11.1 Why constraints appear in finance

A portfolio manager cannot choose arbitrary weights if the mandate imposes restrictions.

**Examples:**
* Fully invested: weights sum to $1$.
* Long-only: every weight is nonnegative.
* Sector exposure capped.
* Leverage limited.
* Tracking error below a threshold.
* Portfolio beta or duration constrained.

An optimization problem with an equality constraint may be written as

$$
\max_{x, y} f(x, y) \quad \text{subject to} \quad g(x, y) = c.
$$

At a regular constrained optimum, the objective gradient is parallel to the constraint gradient:

$$
\nabla f = \lambda \nabla g.
$$

This is the geometric idea behind the Lagrange multiplier.

### 11.2 Lagrangian construction

For a maximization problem with equality constraint $g(x, y) = c$, one common convention is

$$
\boxed{L(x, y, \lambda) = f(x, y) - \lambda(g(x, y) - c)}
$$

The first-order conditions are

$$
\frac{\partial L}{\partial x} = 0, \qquad \frac{\partial L}{\partial y} = 0, \qquad \frac{\partial L}{\partial \lambda} = 0.
$$

The last equation restores the original constraint.

Some textbooks use a plus sign instead of a minus sign. Either convention is valid if used consistently; the numerical sign of $\lambda$ changes accordingly.

### 11.3 Worked example: maximize $xy$ subject to $x + y = 12$

Assume $x, y \ge 0$.

* **Objective:** $\max xy$
* **Constraint:** $x + y = 12$

**Lagrangian:**

$$
L = xy - \lambda(x + y - 12).
$$

**FOCs:**

$$
L_x = y - \lambda = 0,
$$

$$
L_y = x - \lambda = 0,
$$

$$
L_\lambda = -(x + y - 12) = 0.
$$

From the first two equations:

$$
x = \lambda, \qquad y = \lambda \Rightarrow x = y.
$$

Using $x + y = 12$:

$$
2x = 12 \Rightarrow x = 6, \quad y = 6.
$$

**Objective value:**

$$
xy = 6 \times 6 = 36.
$$

To verify it is the maximum, substitute $y = 12 - x$:

$$
f(x) = x(12 - x) = 12x - x^2.
$$

$$
f'(x) = 12 - 2x = 0 \Rightarrow x = 6, \qquad f''(x) = -2 < 0.
$$

Thus the maximum is $36$ at $(6, 6)$.

### 11.4 Shadow-price interpretation of lambda

Let the right-hand side of the constraint be $b$:

$$
\max xy \quad \text{subject to } x + y = b.
$$

The optimal value is

$$
V(b) = \frac{b^2}{4}.
$$

Therefore,

$$
\frac{dV}{db} = \frac{b}{2}.
$$

At $b = 12$, this derivative is $6$. Under the Lagrangian convention above, the optimal multiplier is $\lambda = 6$.

**Interpretation:** Near $b = 12$, increasing the resource limit by one unit increases the optimal objective value by approximately $6$ units.

This is the **shadow price**: the marginal value of relaxing the constraint's right-hand side.

> **Important qualifications:** The shadow-price interpretation relies on appropriate regularity and differentiability conditions and on the chosen Lagrangian sign convention. It is a local marginal value, not necessarily the exact value of a large constraint change.
>
> **Hinglish:** Lambda batata hai ki constraint ko thoda relax karne se best possible objective kitna improve ho sakta hai — locally. Ye "har situation mein exact extra profit" nahi hota.

---

## 12. Two-asset minimum-variance portfolio: full derivation

This is a central application of multivariable optimization.

### 12.1 Setup

Two risky assets A and B have:
* weights $w_A, w_B$,
* variances $\sigma_A^2, \sigma_B^2$,
* covariance $\sigma_{AB}$.

Portfolio return:

$$
R_p = w_A R_A + w_B R_B.
$$

Portfolio variance:

$$
\boxed{
\sigma_p^2 = w_A^2 \sigma_A^2 + w_B^2 \sigma_B^2 + 2 w_A w_B \sigma_{AB}
}
$$

For a fully invested portfolio:

$$
w_A + w_B = 1.
$$

We want to minimize portfolio variance subject to this budget constraint.

### 12.2 Lagrangian method

$$
L = w_A^2 \sigma_A^2 + w_B^2 \sigma_B^2 + 2 w_A w_B \sigma_{AB} - \lambda(w_A + w_B - 1).
$$

**FOCs:**

$$
\frac{\partial L}{\partial w_A} = 2w_A\sigma_A^2 + 2w_B\sigma_{AB} - \lambda = 0,
$$

$$
\frac{\partial L}{\partial w_B} = 2w_B\sigma_B^2 + 2w_A\sigma_{AB} - \lambda = 0,
$$

$$
w_A + w_B = 1.
$$

Equating the first two expressions for $\lambda$:

$$
2w_A\sigma_A^2 + 2w_B\sigma_{AB} = 2w_B\sigma_B^2 + 2w_A\sigma_{AB}.
$$

Rearrange:

$$
w_A(\sigma_A^2 - \sigma_{AB}) = w_B(\sigma_B^2 - \sigma_{AB}).
$$

Using $w_B = 1 - w_A$, solve:

$$
\boxed{
w_A^* = \frac{\sigma_B^2 - \sigma_{AB}}{\sigma_A^2 + \sigma_B^2 - 2\sigma_{AB}}
}
$$

and

$$
\boxed{
w_B^* = 1 - w_A^* = \frac{\sigma_A^2 - \sigma_{AB}}{\sigma_A^2 + \sigma_B^2 - 2\sigma_{AB}}
}.
$$

These are the unconstrained full-investment minimum-variance weights, assuming the denominator is nonzero and the problem is well-defined.

### 12.3 Alternative derivation by substitution

Since $w_B = 1 - w_A$, write

$$
\sigma_p^2(w_A) = w_A^2 \sigma_A^2 + (1 - w_A)^2 \sigma_B^2 + 2w_A(1 - w_A)\sigma_{AB}.
$$

Differentiate with respect to $w_A$:

$$
\frac{d\sigma_p^2}{dw_A} = 2w_A\sigma_A^2 - 2(1 - w_A)\sigma_B^2 + 2(1 - 2w_A)\sigma_{AB}.
$$

Set equal to zero and solve to obtain the same formula.

The second derivative is

$$
\frac{d^2\sigma_p^2}{dw_A^2} = 2(\sigma_A^2 + \sigma_B^2 - 2\sigma_{AB}).
$$

For a non-degenerate variance of the return spread $R_A - R_B$, this is positive, confirming a strict minimum along the fully invested line.

### 12.4 Numeric example

Suppose:

$$
\sigma_A^2 = 0.04, \qquad \sigma_B^2 = 0.01, \qquad \sigma_{AB} = 0.005.
$$

**Denominator:**

$$
0.04 + 0.01 - 2(0.005) = 0.04.
$$

**Weights:**

$$
w_A = \frac{0.01 - 0.005}{0.04} = 0.125,
$$

$$
w_B = 1 - 0.125 = 0.875.
$$

**Portfolio variance:**

$$
\sigma_p^2 = (0.125)^2(0.04) + (0.875)^2(0.01) + 2(0.125)(0.875)(0.005)
$$

$$
\sigma_p^2 = 0.000625 + 0.00765625 + 0.00109375 = 0.009375.
$$

**Portfolio volatility:**

$$
\sigma_p = \sqrt{0.009375} \approx 0.09682 = 9.682\%.
$$

> **Note:** Do not confuse variance with volatility: volatility is the square root of variance.

### 12.5 Covariance versus correlation

$$
\sigma_{AB} = \operatorname{Cov}(R_A, R_B) = \rho_{AB}\sigma_A\sigma_B.
$$

Correlation is standardized and lies between $-1$ and $+1$. Covariance retains the units implied by the return scale.
* **Positive covariance:** returns tend to move together.
* **Negative covariance:** returns tend to move in opposite directions.
* **Zero covariance:** no linear co-movement as measured by covariance.

Zero covariance does not generally imply independence. Independence (with finite second moments) does imply zero covariance.

---

## 13. $N$-asset portfolio optimization

### 13.1 Matrix representation

For $n$ assets, define:

$$
w = \begin{bmatrix} w_1 \\ w_2 \\ \vdots \\ w_n \end{bmatrix}, \qquad \Sigma = \begin{bmatrix} \sigma_{11} & \cdots & \sigma_{1n} \\ \vdots & \ddots & \vdots \\ \sigma_{n1} & \cdots & \sigma_{nn} \end{bmatrix}.
$$

Here:
* $w$ is the $n \times 1$ weight vector.
* $\Sigma$ is the $n \times n$ covariance matrix.
* Diagonal entries are asset variances.
* Off-diagonal entries are pairwise covariances.

Portfolio variance is

$$
\boxed{\sigma_p^2 = w^T \Sigma w}.
$$

The full-investment constraint is

$$
\mathbf{1}^T w = 1,
$$

where $\mathbf{1}$ is a vector of ones.

### 13.2 Derive the closed-form global minimum-variance weights

**Problem:**

$$
\min_w w^T \Sigma w \quad \text{subject to} \quad \mathbf{1}^T w = 1.
$$

**Lagrangian:**

$$
L(w, \lambda) = w^T \Sigma w - \lambda(\mathbf{1}^T w - 1).
$$

For symmetric $\Sigma$:

$$
\nabla_w L = 2\Sigma w - \lambda\mathbf{1} = 0.
$$

Thus,

$$
2\Sigma w = \lambda\mathbf{1}.
$$

If $\Sigma$ is invertible:

$$
w = \frac{\lambda}{2}\Sigma^{-1}\mathbf{1}.
$$

Apply the constraint:

$$
\mathbf{1}^T w = \frac{\lambda}{2}\mathbf{1}^T \Sigma^{-1}\mathbf{1} = 1.
$$

Therefore,

$$
\frac{\lambda}{2} = \frac{1}{\mathbf{1}^T \Sigma^{-1}\mathbf{1}}.
$$

So,

$$
\boxed{
w^* = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T \Sigma^{-1}\mathbf{1}}
}.
$$

### 13.3 Assumptions and limitations

This closed form assumes:
1. The covariance matrix is appropriately estimated and invertible.
2. The only constraint is full investment.
3. Short selling is allowed unless the resulting weights happen to be nonnegative.
4. There are no transaction costs, taxes, liquidity limits or turnover constraints in the objective.
5. The estimated covariance matrix is treated as known, even though in practice it is estimated with error.

If no-short constraints $w_i \ge 0$, box constraints or sector limits are added, the simple inverse formula generally no longer solves the constrained problem. Use a constrained optimizer such as a quadratic-programming solver or SciPy's optimization routines, with careful validation.

---

## 14. Singular and ill-conditioned covariance matrices

### 14.1 What does singular mean?

A square matrix is singular if it has no inverse. For a square matrix:

$$
\det(\Sigma) = 0
$$

implies it is singular.

**Example:**

$$
\Sigma = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}.
$$

Its determinant is

$$
(1)(1) - (1)(1) = 0.
$$

The two columns are linearly dependent. The inverse does not exist.

In portfolio data, exact singularity can arise when one return series is an exact linear combination of others, or when there are more assets than independent observations in the sample covariance estimate.

### 14.2 What fails and what does not?

If $\Sigma$ is singular:
* The inverse-based closed-form formula **cannot** be used directly.
* Portfolio variance $w^T \Sigma w$ **can still be calculated** for any supplied weight vector.
* Other optimization methods or reduced-rank approaches may still be possible.

This distinction is important: singular covariance does not mean portfolio risk is impossible to calculate.

### 14.3 Near-singular / ill-conditioned matrices

A matrix can be invertible but numerically close to singular. Its condition number is large, and small estimation or rounding errors can produce large changes in the inverse and hence in the optimized weights.

This can create:
* extreme long/short positions,
* unstable weights across nearby samples,
* large turnover,
* poor out-of-sample behaviour.

### 14.4 Practical remedies

1. **Covariance shrinkage:** combine the sample covariance estimate with a structured target:
   $$
   \Sigma_{\text{shrink}} = (1 - \alpha)\hat{\Sigma} + \alpha T,
   $$
   where $T$ is a target matrix and $0 \le \alpha \le 1$.
2. **Regularization:** penalize extreme weights or concentration, e.g.,
   $$
   \min_w \; w^T \Sigma w + \lambda \|w\|_2^2.
   $$
3. **Constraints:** long-only, maximum position size, sector and liquidity limits.
4. **Turnover penalty:** discourage unnecessary trading:
   $$
   \min_w \; w^T \Sigma w + \gamma \|w - w_{\text{old}}\|_1.
   $$
5. **Robust optimization:** account for uncertainty in covariance estimates rather than pretending the estimate is exact.
6. **Dimensionality reduction:** use economically justified factors or PCA carefully; PCA itself must be estimated without leaking future information.
7. **Walk-forward validation:** estimate using past data, optimize, then evaluate on subsequent unseen periods.

No remedy guarantees superior performance. Compare methods on identical data windows, realistic costs and out-of-sample protocols.

---

## 15. KKT conditions: when constraints are inequalities

Lagrange multipliers handle equality constraints. Inequality constraints require the broader **Karush–Kuhn–Tucker (KKT)** framework.

For example:

$$
\min_w f(w)
$$

subject to

$$
g_i(w) \le 0, \qquad h_j(w) = 0.
$$

KKT conditions include:
1. **Stationarity:** the gradient of the Lagrangian is zero.
2. **Primal feasibility:** the original constraints are satisfied.
3. **Dual feasibility:** inequality multipliers have the required nonnegative sign under the chosen convention.
4. **Complementary slackness:** each inequality multiplier times its constraint slack is zero.

For a long-only portfolio, $w_i \ge 0$ can be written as $-w_i \le 0$. The corresponding KKT multiplier is nonnegative under the usual minimization convention.

Complementary slackness says:
* If a constraint is not binding, its multiplier is zero.
* If its multiplier is positive, the constraint is binding (under the standard KKT conditions).

KKT conditions are necessary under suitable constraint qualifications. For convex problems, they can also establish global optimality when the relevant assumptions hold.

---

## 16. Python implementation

### 16.1 From scratch: partial derivatives analytically

For symbolic formulas, derive the derivatives by hand first. A small helper can evaluate a known derivative expression.

```python
def f(x, y):
    return x**2 * y + 3 * x * y**2

def fx(x, y):
    # df/dx = 2*x*y + 3*y**2
    return 2 * x * y + 3 * y**2

def fy(x, y):
    # df/dy = x**2 + 6*x*y
    return x**2 + 6 * x * y

x, y = 2, 1

print("f =", f(x, y))
print("fx =", fx(x, y))
print("fy =", fy(x, y))
```

**Expected output:**
```text
f = 10
fx = 17
fy = 16
```

Check the function value:

$$
f(2, 1) = 2^2(1) + 3(2)(1)^2 = 4 + 6 = 10.
$$

And:

$$
f_y(2, 1) = 2^2 + 6(2)(1) = 4 + 12 = 16.
$$

### 16.2 Numerical finite-difference approximation

When an analytic derivative is unavailable, a central finite difference can approximate a partial derivative:

$$
f_x(x, y) \approx \frac{f(x + h, y) - f(x - h, y)}{2h}.
$$

```python
def finite_difference_fx(func, x, y, h=1e-5):
    return (func(x + h, y) - func(x - h, y)) / (2 * h)

def finite_difference_fy(func, x, y, h=1e-5):
    return (func(x, y + h) - func(x, y - h)) / (2 * h)

print(finite_difference_fx(f, 2, 1))
print(finite_difference_fy(f, 2, 1))
```

Expected values should be close to `17` and `16`.

> **Pitfall:** A very large $h$ creates truncation error; a very small $h$ can amplify floating-point cancellation. Finite differences are approximations, not exact symbolic derivatives.

### 16.3 Hessian calculation with NumPy

```python
import numpy as np

# Hessian for f(x, y) = x^2 + 4*x*y + 5*y^2
H = np.array([
    [2.0, 4.0],
    [4.0, 10.0]
])

det_H = np.linalg.det(H)
f_xx = H[0, 0]

print("Hessian:\n", H)
print("Determinant:", det_H)

if det_H > 0 and f_xx > 0:
    print("Strict local minimum (at a stationary point)")
elif det_H > 0 and f_xx < 0:
    print("Strict local maximum (at a stationary point)")
elif det_H < 0:
    print("Saddle point")
else:
    print("Second-derivative test is inconclusive")
```

Expected determinant: `4`. This classifies the stationary point as a strict local minimum, assuming the point being tested is stationary and the function is sufficiently smooth.

### 16.4 Portfolio variance with NumPy

```python
import numpy as np

cov_matrix = np.array([
    [0.09,  0.02,  0.01],
    [0.02,  0.04,  0.015],
    [0.01,  0.015, 0.0225]
])

weights = np.array([0.2, 0.3, 0.5])

# Portfolio variance: w.T @ Sigma @ w
portfolio_variance = weights.T @ cov_matrix @ weights

# Volatility is the square root of variance
portfolio_volatility = np.sqrt(portfolio_variance)

print("Weight sum:", weights.sum())
print("Portfolio variance:", portfolio_variance)
print("Portfolio volatility:", portfolio_volatility)
```

**Expected output approximately:**
```text
Weight sum: 1.0
Portfolio variance: 0.021725
Portfolio volatility: 0.147394
```

The line `weights.T @ cov_matrix @ weights` implements the quadratic form $w^T \Sigma w$. The `@` operator performs matrix multiplication.

### 16.5 Closed-form global minimum-variance weights

```python
import numpy as np

cov_matrix = np.array([
    [0.09,  0.02,  0.01],
    [0.02,  0.04,  0.015],
    [0.01,  0.015, 0.0225]
])

n_assets = cov_matrix.shape[0]
ones = np.ones(n_assets)

# Solve Sigma x = 1 rather than explicitly computing inv(Sigma)
x = np.linalg.solve(cov_matrix, ones)

# Normalize so that weights sum to one
weights_gmv = x / (ones @ x)

print("GMV weights:", weights_gmv)
print("Weight sum:", weights_gmv.sum())
print("GMV variance:", weights_gmv @ cov_matrix @ weights_gmv)
```

Why use `np.linalg.solve` rather than explicitly computing `np.linalg.inv`? Numerical linear algebra generally favours solving a linear system directly; it is usually more stable and efficient than forming the inverse explicitly.

This code implements the unconstrained full-investment formula. It does not enforce long-only weights or realistic trading constraints.

### 16.6 Constrained optimization with SciPy

Example: long-only weights with each asset capped at $60\%$.

```python
import numpy as np
from scipy.optimize import minimize

cov_matrix = np.array([
    [0.09,  0.02,  0.01],
    [0.02,  0.04,  0.015],
    [0.01,  0.015, 0.0225]
])

n_assets = cov_matrix.shape[0]

def portfolio_variance(weights, covariance):
    return weights @ covariance @ weights

# Fully invested: weights sum to 1
constraints = [
    {"type": "eq", "fun": lambda w: np.sum(w) - 1.0}
]

# Long-only and maximum 60% per asset
bounds = [(0.0, 0.60)] * n_assets

initial_weights = np.ones(n_assets) / n_assets

result = minimize(
    portfolio_variance,
    initial_weights,
    args=(cov_matrix,),
    method="SLSQP",
    bounds=bounds,
    constraints=constraints
)

if result.success:
    optimal_weights = result.x
    print("Optimal weights:", optimal_weights)
    print("Weight sum:", optimal_weights.sum())
    print("Portfolio variance:",
          portfolio_variance(optimal_weights, cov_matrix))
else:
    print("Optimization failed:", result.message)
```

A successful solver result is not proof that the model is economically sound. Inspect:
* constraint satisfaction,
* convergence status,
* sensitivity to initial conditions and tolerances,
* stability across estimation windows,
* out-of-sample performance,
* turnover and implementation costs.

### 16.7 Complexity notes

For an $n \times n$ dense covariance matrix:
* Storing the matrix requires $O(n^2)$ memory.
* Dense matrix-vector operations are typically $O(n^2)$.
* A dense linear solve is typically $O(n^3)$.
* Optimization cost depends on the solver, constraints, conditioning and problem structure.

For large universes, factor models, sparse methods and structured covariance estimators may be more practical than treating every covariance entry as independently estimated.

---

## 17. Quant finance applications

### 17.1 Portfolio construction
* **Gradient:** sensitivity of portfolio risk or utility to weights.
* **Hessian:** curvature of the objective and local optimization geometry.
* **Lagrange multipliers:** budget or exposure constraint shadow prices.
* **Covariance matrix:** captures co-movement among assets.
* **KKT:** handles long-only and other inequality constraints.

### 17.2 Option pricing and hedging
For an option value $V(S, \sigma, t, \ldots)$:
* $\partial V / \partial S$ is **delta** under the standard convention.
* $\partial^2 V / \partial S^2$ is **gamma**.
* $\partial V / \partial \sigma$ is **vega** under the standard convention.

The precise units depend on whether volatility is represented as a decimal or percentage and on the time convention. Higher and mixed derivatives measure nonlinear and interaction sensitivities.

### 17.3 Execution and transaction costs
An execution objective may depend on:
* order size,
* execution horizon,
* participation rate,
* urgency,
* expected market impact,
* volatility and liquidity conditions.

Partial derivatives describe local sensitivities; constrained optimization helps trade off execution cost, risk and completion requirements.

### 17.4 Model calibration and machine learning
A calibration objective may be

$$
J(\theta) = \sum_i \left(P_i^{\text{model}}(\theta) - P_i^{\text{market}}\right)^2.
$$

The gradient and Hessian describe how calibration error changes with model parameters. A low calibration error does not ensure stable parameters or good predictive performance.

### 17.5 Theory versus market reality

| Mathematical Optimization Assumptions | Real Market Conditions |
| :--- | :--- |
| Known inputs | Estimation error |
| Stable distributions | Regime changes |
| Continuous weights | Discrete lots and contract sizes |
| Frictionless trading | Bid-ask spreads, brokerage, taxes, slippage |
| Exact constraints | Market impact and liquidity limits |
| Correctly specified objective | Operational and model risk |

Therefore, optimization output is a candidate allocation, not an automatic trading instruction.

---

## 18. Research pitfalls checklist

Before trusting an optimized result, check:

1. **Look-ahead bias:** Were any future prices, revised data or future estimates used?
2. **Survivorship bias:** Does the universe include delisted or failed assets where relevant?
3. **Data leakage:** Did information from the validation/test period influence preprocessing or model selection?
4. **Overfitting:** Were many covariance windows, constraints or hyperparameters tried and only the best reported?
5. **Multiple testing:** Were the number of experiments and selection process documented?
6. **Transaction costs:** Are brokerage, spread, taxes, slippage and market impact included realistically?
7. **Turnover:** Does the strategy rebalance too frequently?
8. **Parameter stability:** Do weights change dramatically across nearby samples?
9. **Regime robustness:** Does the method behave sensibly in different volatility/correlation regimes?
10. **Out-of-sample testing:** Were decisions frozen before evaluating unseen data?
11. **Numerical stability:** Is the covariance matrix ill-conditioned?
12. **Constraint verification:** Do weights actually satisfy every mandate constraint?
13. **Units and annualization:** Are return, variance, volatility and costs expressed on consistent horizons?
14. **Economic significance:** Is the improvement large enough to matter after costs, not merely statistically visible?

> A failed or unstable optimization is a research result. Do not keep changing assumptions until the backtest looks attractive.

---

## 19. Practice questions — attempt before asking for solutions

### A. Conceptual questions

**Easy**
1. What does $\partial f / \partial x$ measure, and which variable is held fixed?
2. What is the difference between a gradient and a Hessian?

**Medium**
3. Why is the gradient perpendicular to a smooth level curve when it is nonzero?
4. Why does $D = 0$ make the two-variable second-derivative test inconclusive?
5. Does zero covariance imply independence? Explain.

**Hard**
6. Why can a covariance matrix be positive semidefinite but not invertible?
7. Why can a mathematically valid minimum-variance portfolio perform poorly out of sample?
8. Explain why a small change in covariance estimates can cause large changes in optimized weights.

### B. Numerical questions
1. For $f(x, y) = 4x^2y + 2xy^2$, calculate $f_x, f_y, f_{xx}, f_{xy}$.
2. For $f(x, y) = 3x^2 + 2y^2$, find the stationary point and classify it.
3. Classify the stationary point at the origin for $f(x, y) = x^2 - 5y^2$.
4. Maximize $xy$ subject to $x + y = 20$, with $x, y \ge 0$. Find the optimal values and objective.
5. Two assets have $\sigma_A^2 = 0.09$, $\sigma_B^2 = 0.04$, and $\sigma_{AB} = 0.02$. Calculate the full-investment unconstrained minimum-variance weights and portfolio volatility.

### C. Coding questions
1. Write a function that calculates central finite-difference approximations for $f_x$ and $f_y$. Test it on $f(x, y) = x^2 + 3y^2$ at $(2, 1)$. Expected output should be close to $f_x = 4$, $f_y = 6$.
2. Given a covariance matrix and a weight vector, write a function returning portfolio variance and volatility. Test that the weights sum to one. Expected output: a nonnegative variance (up to numerical tolerance) and its square root.

---

## 20. Quant Researcher interview questions

> Do not read model answers until you have attempted each question.

1. **[Medium | Quant Research / Prop Trading]** Explain the economic meaning of a gradient in a portfolio-risk objective.
2. **[Medium | Bank / Derivatives Quant]** Derive the two-variable second-derivative test. What does the sign of the Hessian determinant tell you?
3. **[Hard | Quant Research]** Derive the global minimum-variance portfolio weights for $n$ assets using a Lagrangian.
4. **[Hard | Portfolio Quant]** What does a singular covariance matrix mean? Can you still calculate portfolio variance?
5. **[Hard | Quant Research / Hedge Fund]** Your unconstrained optimizer produces large long and short positions. Explain the mathematical and statistical reasons this can happen.
6. **[Hard | Portfolio Manager discussion]** A second model has slightly higher estimated volatility but lower turnover and lower annual implementation costs. How would you decide whether it is preferable?
7. **[Medium | Derivatives Quant]** Explain the difference between delta, gamma and vega as partial derivatives.
8. **[Hard | Quant Research]** Why is a positive-definite covariance estimate useful for optimization, and why does it not guarantee good out-of-sample results?

For each answer, aim for:
* correct mathematical definition,
* assumptions,
* economic interpretation,
* one limitation,
* one practical validation step.

---

## 21. Cheat sheet

### Core formulas

* **Partial derivatives:**
  $$
  f_x = \frac{\partial f}{\partial x}, \qquad f_y = \frac{\partial f}{\partial y}
  $$
* **Chain rule:**
  $$
  \frac{dz}{dt} = f_x\frac{dx}{dt} + f_y\frac{dy}{dt}
  $$
* **Gradient:**
  $$
  \nabla f = \begin{bmatrix} f_x \\ f_y \end{bmatrix}
  $$
* **Stationary point:**
  $$
  \nabla f = 0
  $$
* **Hessian:**
  $$
  H = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}
  $$
* **Second-derivative test:**
  $$
  D = f_{xx}f_{yy} - (f_{xy})^2
  $$
  * $D > 0, f_{xx} > 0$: local min.
  * $D > 0, f_{xx} < 0$: local max.
  * $D < 0$: saddle.
  * $D = 0$: inconclusive.
* **Lagrangian for one equality constraint:**
  $$
  L = f(x, y) - \lambda(g(x, y) - c)
  $$
* **Two-asset portfolio variance:**
  $$
  \sigma_p^2 = w_A^2\sigma_A^2 + w_B^2\sigma_B^2 + 2w_Aw_B\sigma_{AB}
  $$
* **$N$-asset portfolio variance:**
  $$
  \sigma_p^2 = w^T\Sigma w
  $$
* **$N$-asset unconstrained global minimum-variance weights:**
  $$
  w^* = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}^T\Sigma^{-1}\mathbf{1}}
  $$

### Common mistakes to avoid
* Forgetting to hold the other variables constant in a partial derivative.
* Confusing a partial derivative with a total derivative.
* Calling the gradient a scalar.
* Assuming every critical point is stationary.
* Using $f_{xy}$ rather than $f_{xx}$ in the min/max part of the Hessian test.
* Calling $D = 0$ a saddle point; it is inconclusive.
* Treating a local optimum as automatically global.
* Treating zero covariance as proof of independence.
* Confusing variance with volatility.
* Assuming $\det(\Sigma) = 0$ prevents calculation of $w^T\Sigma w$; it prevents direct inversion.
* Assuming the closed-form GMV formula enforces long-only weights.
* Treating an in-sample optimizer output as a proven tradable strategy.

### Three-line Hinglish revision
1. Partial derivative batata hai ek input ko change karne par output kitna locally change hota hai, baaki inputs fixed rakhkar.
2. Gradient slope/direction batata hai; Hessian curvature batata hai. Hessian determinant se min, max, saddle classify karte hain — lekin $D = 0$ ho to test inconclusive.
3. Lagrange/KKT constraints ke saath optimization karte hain. Portfolio risk $w^T\Sigma w$ hai; covariance estimate ki stability, transaction costs aur OOS validation ke bina optimizer par blindly trust nahi karna.

---

## 22. Lesson checkpoint

Answer these without looking at the notes:

1. For a stationary point with $D < 0$, what is the classification, and why?
2. If two assets have zero covariance, can we conclude they are independent? Explain the distinction.
3. In a constrained optimization problem, what does the Lagrange multiplier tell us about a small relaxation of the constraint?
4. Why does a singular covariance matrix prevent the direct inverse-based GMV formula but not the calculation of portfolio variance for given weights?
5. What is one reason a minimum-variance portfolio can be unstable out of sample, and one practical mitigation?

> **Learning rule:** Do not move to the next lesson merely because the formulas look familiar. Explain the ideas in your own words, solve the numerical questions, and implement the coding tasks. The aim is independent reasoning, not memorizing an optimizer formula.

---

## 23. Completion record

* **Lesson status:** Completed in the learning conversation on 2026-12-16.
* **Next CORE lesson:** Calculus III — Lesson 5: Multiple Integrals and Jacobians.
* **After Lesson 5:** Complete the planned Calculus I–III Mastery Audit before beginning Linear Algebra.

**Revision schedule from the lesson date:** `+1 day`, `+3 days`, `+7 days`, `+21 days` and `+60 days`. Track actual completion and update the Quant Save Point.

**Known revision targets from this lesson:**
* Hessian classification, especially $D = 0$ and the role of $f_{xx}$.
* Covariance versus independence.
* Lagrange multiplier / shadow-price interpretation.
* Singular versus ill-conditioned covariance matrices.
* Why the inverse-based optimizer is not the same as constrained long-only optimization.
* Portfolio stability, turnover and out-of-sample validation.
Calculus_III_Lesson_4_Partial ... rivatives_and_Optimization.md
Displaying Calculus_III_Lesson_4_Partial_Derivatives_and_Optimization.md.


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
- Transformations such as total return ($`R_A + R_B`$), spread/relative return ($`R_A - R_B`$), and log-returns to prices ($`S_T = S_0 e^X`$).
- Multidimensional integration for probabilities, expectations, and option pricing.

A single integral accumulates over a one-dimensional domain (length). A double integral accumulates over a two-dimensional domain (area). A triple integral accumulates over a three-dimensional domain (volume).

The physical or financial meaning of the result depends on the integrand:

- Integrating a height function over a 2D region gives **volume**.
- Integrating a joint probability density over a region gives **probability**.

> **Hinglish Intuition:** Ek dimension mein line ke along values add karte hain. Do dimensions mein tiny area elements ($`dA`$) par values add karte hain. Teen dimensions mein tiny volume elements ($`dV`$) par values add karte hain.

---

## 2. Foundation Recap: PDF vs. CDF (Essential Before Jacobians)

Before transforming probability distributions, it is essential to distinguish between a **PDF** and a **CDF**:

1. **Probability Density Function (PDF) — $`f_X(x)`$:**
   - For a continuous random variable, the probability of hitting an exact single point is $`0`$. Instead, $`f_X(x)`$ measures **probability density** (concentration/height).
   - **Area = Probability:** $`P(a \le X \le b) = \int_a^b f_X(x)\,dx`$.
   - **Normalization:** Total area under the PDF curve must equal $`1`$.

2. **Cumulative Distribution Function (CDF) — $`F_X(x)`$:**
   - Measures the accumulated probability up to $`x`$:

```math
F_X(x) = P(X \le x) = \int_{-\infty}^x f_X(t)\,dt
```

3. **The Calculus Link:**
   - Differentiating the CDF gives the PDF:

```math
\frac{d}{dx} F_X(x) = f_X(x)
```

---

## 3. Double Integrals: The Core Idea

For a function of two variables, the double integral over a region $`R`$ is:

```math
\iint_R f(x,y)\,dA
```

Here:

- $`f(x,y)`$ is the function value (height/density) at location $`(x,y)`$.
- $`dA`$ is a tiny area element.
- $`R`$ is the two-dimensional integration region.

For a rectangular region $`a \le x \le b`$ and $`c \le y \le d`$, the area element is $`dA = dx\,dy`$, and the iterated integral is written:

```math
\int_a^b \int_c^d f(x,y)\,dy\,dx
```

The **inner integral** is evaluated first: integrate with respect to $`y`$ while treating $`x`$ as a constant, then integrate the result with respect to $`x`$.

### 3.1 Worked Example

Evaluate:

```math
\int_0^2 \int_0^1 (x+y)\,dy\,dx
```

1. **Inner integral (with respect to $`y`$, holding $`x`$ constant):**

```math
\int_0^1 (x+y)\,dy = \left[xy + \frac{y^2}{2}\right]_0^1 = x + \frac{1}{2}
```

2. **Outer integral (with respect to $`x`$):**

```math
\int_0^2 \left(x + \frac{1}{2}\right)dx = \left[\frac{x^2}{2} + \frac{x}{2}\right]_0^2 = (2 + 1) - 0 = 3
```

**Important Distinction:** $`f(x,y)`$ is the function value (height), while $`dx\,dy`$ is the tiny area. The product $`f(x,y)\,dx\,dy`$ is the small contribution being accumulated.

### 3.2 Hinglish Intuition

Socho ek rectangular plot ko bahut chhote tiles mein divide kiya gaya hai. Har tile ka area $`dx\,dy`$ hai aur us par height $`f(x,y)`$ hai. Har tile ka contribution $`f(x,y)\,dx\,dy`$ hai. Double integral sab tiles ke contributions ko add karta hai.

---

## 4. Integration Order and Fubini's Theorem

For continuous functions over suitable regions, the order of integration can be reversed (**Fubini's Theorem**):

```math
\int_a^b \int_c^d f(x,y)\,dy\,dx = \int_c^d \int_a^b f(x,y)\,dx\,dy
```

- **Rectangular region:** Reversing the order does not change the limits.
- **Non-rectangular region:** Reversing the order requires rewriting the limits to describe the exact same geometric region.

### Example: Triangular Region

Suppose $`R = \lbrace (x,y) : 0 \le x \le 1,\ 0 \le y \le x \rbrace`$.

- Integrating in order $`dy\,dx`$:

```math
\int_0^1 \int_0^x f(x,y)\,dy\,dx
```

- Describing the same triangle in order $`dx\,dy`$ ($`0 \le y \le 1`$ and $`y \le x \le 1`$):

```math
\int_0^1 \int_y^1 f(x,y)\,dx\,dy
```

> **Hinglish Note:** Order reverse karte waqt sirf $`dx`$ aur $`dy`$ swap nahi karne hote—region ko dobara sketch karke limits rewrite karni padti hain. Galat limits ka matlab galat area integrate karna.

---

## 5. Double Integrals in Probability

If $`X`$ and $`Y`$ have a joint probability density function $`f_{X,Y}(x,y)`$, then:

```math
P((X,Y) \in R) = \iint_R f_{X,Y}(x,y)\,dA
```

A valid joint density must satisfy two axioms:

1. **Non-negativity:** $`f_{X,Y}(x,y) \ge 0`$ on its support.
2. **Normalization (Total probability = 1):**

```math
\iint_{\text{support}} f_{X,Y}(x,y)\,dA = 1
```

### Worked Example: Uniform Joint Density

Suppose the joint density is constant ($`c`$) on the square $`0 \le x \le 2,\ 0 \le y \le 2`$ (area $`= 4`$).

1. **Find $`c`$ using normalization:**

```math
\int_0^2 \int_0^2 c\,dy\,dx = 4c = 1 \implies c = \frac{1}{4}
```

2. **Find $`P(0 \le X \le 1,\ 0 \le Y \le 1)`$:**

```math
P(0 \le X \le 1,\ 0 \le Y \le 1) = \int_0^1 \int_0^1 \frac{1}{4}\,dy\,dx = \frac{1}{4}
```

*Key Rule: The density value $`f_{X,Y}(x,y)`$ is not itself a probability; probability is density integrated over a region.*

---

## 6. Non-Rectangular Regions

A non-rectangular region requires variable integration limits. For the triangular region $`0 \le x \le 1,\ 0 \le y \le x`$ with $`f(x,y) = 2x`$:

```math
\int_0^1 \int_0^x 2x\,dy\,dx = \int_0^1 \Big[2xy\Big]_{y=0}^{y=x}\,dx = \int_0^1 2x^2\,dx = \left[\frac{2x^3}{3}\right]_0^1 = \frac{2}{3}
```

Always sketch or reason through the boundary inequalities before setting limits.

---

## 7. Triple Integrals

A triple integral accumulates a function over a three-dimensional region $`V`$:

```math
\iiint_V f(x,y,z)\,dV
```

In Cartesian coordinates, $`dV = dx\,dy\,dz`$. When $`f(x,y,z) = 1`$, the triple integral gives the volume of $`V`$.

### Worked Example: Rectangular Box

For a box with dimensions $`2 \times 3 \times 4`$:

```math
\int_0^2 \int_0^3 \int_0^4 1\,dz\,dy\,dx = \int_0^2 \int_0^3 4\,dy\,dx = \int_0^2 12\,dx = 24
```

For a three-dimensional joint density $`f_{X,Y,Z}(x,y,z)`$:

```math
P((X,Y,Z) \in A) = \iiint_A f_{X,Y,Z}(x,y,z)\,dV
```

---

## 8. Change of Variables: Why We Need It

Sometimes a region or joint distribution is awkward in Cartesian coordinates $`(x,y)`$ but simple in another coordinate system $`(u,v)`$:

- Circular regions simplify in polar coordinates.
- Correlated asset returns simplify under sum-and-difference transformations.
- Generating Normal random variables from Uniform random variables requires a 2D coordinate transformation (Box-Muller).

When coordinates change, the area element $`dA`$ must also change because the transformation can stretch, shrink, or rotate local space.

> **Hinglish Analogy:** Map par ek chhota square lo. Agar coordinate transformation us square ko stretch karke bada rectangle bana de, toh area bhi badhega. **Jacobian** batata hai ki local area kitne factor se multiply hua.

---

## 9. The Jacobian Determinant in Two Dimensions

Suppose $`x = x(u,v)`$ and $`y = y(u,v)`$. The **Jacobian matrix** is:

```math
\frac{\partial(x,y)}{\partial(u,v)} = \begin{bmatrix} \frac{\partial x}{\partial u} & \frac{\partial x}{\partial v} \\ \frac{\partial y}{\partial u} & \frac{\partial y}{\partial v} \end{bmatrix}
```

The **Jacobian determinant** is:

```math
J = \det\left(\frac{\partial(x,y)}{\partial(u,v)}\right) = \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u}
```

For a locally invertible transformation, the absolute determinant gives the local area-scaling factor:

```math
dA_{xy} = \vert J \vert\,du\,dv
```

The absolute value $`\vert J \vert`$ is mandatory because area (and probability density) cannot be negative, even if the transformation flips orientation (yielding a negative determinant).

### 9.1 Worked Example: Simple Scaling

Let $`x = 2u`$ and $`y = 3v`$:

```math
J = \begin{vmatrix} 2 & 0 \\ 0 & 3 \end{vmatrix} = 6
```

A small area in $`(u,v)`$ coordinates becomes $`6`$ times larger in $`(x,y)`$ coordinates.

---

## 10. Polar Coordinates and the Polar Jacobian

For circular regions, we substitute:

```math
x = r\cos\theta, \qquad y = r\sin\theta
```

The Jacobian matrix and determinant are:

```math
J = \begin{vmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{vmatrix} = r\cos^2\theta + r\sin^2\theta = r(\cos^2\theta + \sin^2\theta) = r
```

Therefore:

```math
dA = r\,dr\,d\theta
```

The factor $`r`$ accounts for the fact that a polar patch has radial thickness $`dr`$ and arc length $`r\,d\theta`$.

### 10.1 Unit-Circle Area

For a unit circle ($`0 \le r \le 1`$, $`0 \le \theta \le 2\pi`$):

```math
A = \int_0^{2\pi} \int_0^1 r\,dr\,d\theta = \int_0^{2\pi} \left[\frac{r^2}{2}\right]_0^1 d\theta = \int_0^{2\pi} \frac{1}{2}\,d\theta = \pi
```

---

## 11. Transforming Probability Densities

### 11.1 One-Dimensional Transformation & Derivation

Suppose $`Y = g(X)`$ is differentiable and strictly monotonic (one-to-one) with inverse $`X = x(Y) = g^{-1}(Y)`$.

**Derivation via CDF and Chain Rule:**

1. Start with the CDF of $`Y`$ (assuming $`g`$ is increasing):

```math
F_Y(y) = P(Y \le y) = P(g(X) \le y) = P(X \le x(y)) = F_X(x(y))
```

2. Differentiate both sides with respect to $`y`$ using the Chain Rule:

```math
f_Y(y) = \frac{d}{dy} F_Y(y) = \frac{d}{dy}\big[F_X(x(y))\big] = f_X(x(y)) \cdot \frac{dx}{dy}
```

3. Including decreasing functions (which introduce a minus sign when reversing the inequality) gives the general 1D transformation formula:

```math
f_Y(y) = f_X(x(y))\left\vert\frac{dx}{dy}\right\vert
```

> **Hinglish Intuition:** Agar same probability mass double width mein spread hota hai, toh density half ho jayegi taaki total probability $`1`$ conserve rahe.

#### Example 1: $`X \sim \operatorname{Uniform}(0,1)`$, $`Y = 2X`$

- Original density: $`f_X(x) = 1`$ for $`0 \le x \le 1`$.
- Inverse & derivative: $`x = \frac{y}{2} \implies \frac{dx}{dy} = \frac{1}{2}`$.
- New support: $`0 \le y \le 2`$.
- Transformed density:

```math
f_Y(y) = 1 \cdot \left\vert\frac{1}{2}\right\vert = \frac{1}{2}, \qquad 0 \le y \le 2
```

- Normalization check: $`\int_0^2 \frac{1}{2}\,dy = 1`$.

#### Example 2: $`X \sim \operatorname{Uniform}(2,6)`$, $`Y = 2X`$

- Original density: $`f_X(x) = \frac{1}{6-2} = \frac{1}{4}`$ for $`2 \le x \le 6`$.
- Inverse & derivative: $`x = \frac{y}{2} \implies \left\vert\frac{dx}{dy}\right\vert = \frac{1}{2}`$.
- New support: $`4 \le y \le 12`$.
- Transformed density: $`f_Y(y) = \frac{1}{4} \times \frac{1}{2} = \frac{1}{8}`$ on $`(4,12)`$.

### 11.2 Two-Dimensional Transformation

If $`(U,V)`$ is a one-to-one differentiable transformation of $`(X,Y)`$ with inverse map $`x = x(u,v)`$ and $`y = y(u,v)`$:

```math
f_{U,V}(u,v) = f_{X,Y}(x(u,v), y(u,v)) \left\vert\frac{\partial(x,y)}{\partial(u,v)}\right\vert
```

*Note: Always use the Jacobian of the **inverse** transformation $`(x,y) \mapsto (u,v)`$.*

### 11.3 Worked Example: $`U = X/2,\ V = Y/3`$

Suppose $`f_{X,Y}(x,y) = \frac{1}{6}`$ on $`0 \le x \le 2,\ 0 \le y \le 3`$.

- Inverse: $`x = 2u,\ y = 3v`$.
- Inverse Jacobian:

```math
J = \begin{vmatrix} 2 & 0 \\ 0 & 3 \end{vmatrix} = 6
```

- New support: $`0 \le u \le 1,\ 0 \le v \le 1`$.
- New density: $`f_{U,V}(u,v) = \frac{1}{6} \times 6 = 1`$.
- Normalization:

```math
\int_0^1 \int_0^1 1\,dv\,du = \int_0^1 \Big[v\Big]_0^1 du = \int_0^1 1\,du = 1
```

### 11.4 Worked Example: $`U = X+Y,\ V = X-Y`$

- Solve for $`x`$ and $`y`$:

```math
x = \frac{u+v}{2}, \qquad y = \frac{u-v}{2}
```

- Inverse Jacobian:

```math
J = \begin{vmatrix} \frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & -\frac{1}{2} \end{vmatrix} = -\frac{1}{4} - \frac{1}{4} = -\frac{1}{2} \implies \vert J \vert = \frac{1}{2}
```

- New density: $`f_{U,V}(u,v) = \frac{1}{2} f_{X,Y}\left(\frac{u+v}{2}, \frac{u-v}{2}\right)`$ over the transformed support (note: a square in $`(x,y)`$ rotates into a diamond in $`(u,v)`$, so limits are no longer independent constants).

---

## 12. Lesson Exercise: $`U = 2X,\ V = 4Y`$

Given $`f_{X,Y}(x,y) = 1`$ on the unit square $`0 \le x,y \le 1`$:

- **Inverse:** $`x = \frac{u}{2},\ y = \frac{v}{4}`$.
- **Inverse Jacobian:**

```math
J = \begin{vmatrix} \frac{1}{2} & 0 \\ 0 & \frac{1}{4} \end{vmatrix} = \frac{1}{8}
```

- **New support:** $`0 \le u \le 2,\ 0 \le v \le 4`$.
- **New density:** $`f_{U,V}(u,v) = 1 \cdot \frac{1}{8} = \frac{1}{8}`$.
- **Normalization:**

```math
\int_0^2 \int_0^4 \frac{1}{8}\,dv\,du = \frac{1}{8}(4)(2) = 1
```

**Geometric Interpretation:** The unit square (area $`1`$) stretches into a rectangle of area $`8`$. To conserve total probability, the constant density drops from $`1`$ to $`\frac{1}{8}`$.

---

## 13. Quant Finance Applications (Core Industry Use Cases)

### 13.1 Combined and Relative Returns (Pairs & Factor Research)

For two asset returns $`R_A`$ and $`R_B`$, define:

```math
U = R_A + R_B \quad (\text{market/combined movement}), \qquad V = R_A - R_B \quad (\text{spread/relative movement})
```

- Inverse: $`R_A = \frac{U+V}{2},\ R_B = \frac{U-V}{2}`$, with $`\vert J \vert = \frac{1}{2}`$.
- **Research uses:** Joint tail-event analysis, pairs trading spread modeling, and decomposing market vs. idiosyncratic factors.
- **Crucial Caveat:** Rotating coordinates does not automatically make $`U`$ and $`V`$ independent (unless $`(R_A, R_B)`$ are i.i.d. Normal), nor does a coordinate change create alpha on its own.

### 13.2 Normal Log-Returns to Lognormal Stock Prices (Black-Scholes)

In quantitative finance, log-returns $`X = \ln(S_T / S_0)`$ are modeled as Normal: $`X \sim \mathcal{N}(\mu, \sigma^2)`$. To find the PDF of the future stock price $`S = S_0 e^X`$:

- **Inverse:** $`x(s) = \ln(s / S_0)`$.
- **Inverse derivative (1D Jacobian):** $`\left\vert\frac{dx}{ds}\right\vert = \frac{1}{s}`$ (for $`s > 0`$).
- **Transformed PDF (Lognormal Distribution):**

```math
f_S(s) = f_X\left(\ln\frac{s}{S_0}\right) \cdot \frac{1}{s} = \frac{1}{s\sigma\sqrt{2\pi}} \exp\left(-\frac{(\ln(s/S_0) - \mu)^2}{2\sigma^2}\right), \qquad s > 0
```

### 13.3 The Box-Muller Transform (Monte Carlo Simulation)

Monte Carlo engines generate uniform random numbers $`U_1, U_2 \sim \operatorname{Uniform}(0,1)`$ and transform them into two independent Standard Normal variables $`Z_1, Z_2 \sim \mathcal{N}(0,1)`$ via:

```math
Z_1 = \sqrt{-2\ln U_1}\cos(2\pi U_2), \qquad Z_2 = \sqrt{-2\ln U_1}\sin(2\pi U_2)
```

Using a 2D Jacobian transformation (polar to Cartesian), one proves that $`f_{Z_1, Z_2}(z_1, z_2) = \frac{1}{2\pi} e^{-(z_1^2 + z_2^2)/2}`$, confirming independence and normality.

### 13.4 Non-One-to-One Transformations (e.g., $`Y = X^2`$ for Volatility/Chi-Square)

When a transformation is not one-to-one (for example, squaring a standard normal return $`Y = Z^2`$, where both $`z = +\sqrt{y}`$ and $`z = -\sqrt{y}`$ map to the same $`y > 0`$), you must **sum over all inverse branches**:

```math
f_Y(y) = \sum_{i} f_X(x_i(y)) \left\vert\frac{dx_i}{dy}\right\vert
```

For $`Y = Z^2`$:

```math
f_Y(y) = f_Z(\sqrt{y})\left\vert\frac{1}{2\sqrt{y}}\right\vert + f_Z(-\sqrt{y})\left\vert-\frac{1}{2\sqrt{y}}\right\vert = \frac{1}{\sqrt{y}} f_Z(\sqrt{y}) = \frac{1}{\sqrt{2\pi y}} e^{-y/2}, \quad y > 0
```

This derives the **Chi-Square distribution ($`\chi^2_1`$)**, fundamental to variance and volatility modeling.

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

- **Complexity:** $`O(n_x n_y)`$ function evaluations and $`O(1)`$ memory. Note that grid-based integration suffers from the **Curse of Dimensionality** in high dimensions ($`O(N^d)`$), which is why quants switch to Monte Carlo integration for $`d > 3`$.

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
2. **Wrong Order Reversal:** For non-rectangular regions, always redraw the region before swapping $`dx`$ and $`dy`$.
3. **Density vs. Probability:** A PDF value can exceed $`1`$ (e.g., $`\operatorname{Uniform}(0, 0.5)`$ has density $`2`$)—only the integral over a region is bounded between $`0`$ and $`1`$.
4. **Missing Jacobian:** Changing variables without multiplying by $`\vert J \vert`$ violates probability conservation.
5. **Missing Absolute Value:** Always use $`\vert J \vert`$, never raw $`J`$, when scaling densities or areas.
6. **Forward vs. Inverse Direction:** When expressing $`f_{U,V}(u,v)`$ in terms of $`f_{X,Y}`$, you must use the Jacobian of the **inverse** map $`\frac{\partial(x,y)}{\partial(u,v)}`$.
7. **Untransformed Support:** Transforming the formula without updating the domain boundaries leads to incorrect normalization.
8. **Non-One-to-One Maps:** Failing to sum across all inverse branches (e.g., $`\pm\sqrt{y}`$ in $`Y=X^2`$) loses half the probability mass.
9. **Singular Jacobian ($`J = 0`$):** Indicates dimensional collapse (e.g., mapping 2D onto a 1D line), where a standard 2D joint PDF does not exist.
10. **Curse of Dimensionality:** Grid quadrature fails in high-dimensional portfolios; use Quasi-Monte Carlo or Monte Carlo methods instead.

---

## 16. Practice Questions & Solutions

### Conceptual

1. **Why does a double integral accumulate over area rather than length?**  
   *Answer:* Because the domain is two-dimensional; each infinitesimal patch has width $`dx`$ and height $`dy`$, so its size is the area $`dA = dx\,dy`$.

2. **When reversing integration order over a triangle, why do the limits change?**  
   *Answer:* Because the upper or lower boundary of one variable depends on the value of the other variable; swapping the order changes which variable is integrated first along the slanted boundary.

3. **Why must a valid joint density integrate to one over its complete support?**  
   *Answer:* Because the total probability of all possible outcomes in the sample space must equal $`100\%`$ ($`1`$).

4. **What does the absolute Jacobian determinant represent geometrically?**  
   *Answer:* The local area (or volume) scaling factor by which an infinitesimal patch stretches or shrinks under a coordinate transformation.

5. **Why does a transformation not automatically make two dependent random variables independent?**  
   *Answer:* Independence requires the joint PDF to factorize into the product of marginal PDFs ($`f_{U,V}(u,v) = f_U(u)f_V(v)`$). A linear or non-linear coordinate rotation can still leave cross-terms in the joint density.

### Numerical

1. **Evaluate $`\int_0^1 \int_0^2 (2x+y)\,dy\,dx`$:**  
   - Inner: $`\int_0^2 (2x+y)\,dy = \left[2xy + \frac{y^2}{2}\right]_0^2 = 4x + 2`$.  
   - Outer: $`\int_0^1 (4x + 2)\,dx = \left[2x^2 + 2x\right]_0^1 = 4`$.

2. **Constant joint density over $`0 \le x \le 2,\ 0 \le y \le 3`$; find $`c`$ and $`P(0 \le X \le 1,\ 0 \le Y \le 1)`$:**  
   - Area $`= 2 \times 3 = 6 \implies c = \frac{1}{6}`$.  
   - $`P(0 \le X \le 1,\ 0 \le Y \le 1) = \int_0^1 \int_0^1 \frac{1}{6}\,dy\,dx = \frac{1}{6}`$.

3. **Given $`f_{X,Y}(x,y)=1`$ on $`[0,1]^2`$ and $`U=3X,\ V=2Y`$:**  
   - Inverse: $`x = u/3,\ y = v/2`$.  
   - Absolute inverse Jacobian: $`\vert J \vert = \left\vert\frac{1}{3} \cdot \frac{1}{2}\right\vert = \frac{1}{6}`$.  
   - Support: $`0 \le u \le 3,\ 0 \le v \le 2`$.  
   - Density: $`f_{U,V}(u,v) = \frac{1}{6}`$.  
   - Check: $`\int_0^3 \int_0^2 \frac{1}{6}\,dv\,du = \frac{1}{6}(2)(3) = 1`$.

---

## 17. Cheat Sheet

| Topic | Formula / Key Idea |
| :--- | :--- |
| **Double Integral** | $`\iint_R f(x,y)\,dA`$ |
| **Rectangular Area Element** | $`dA = dx\,dy`$ |
| **Triple Integral** | $`\iiint_V f(x,y,z)\,dV`$ |
| **Joint Probability** | $`P((X,Y) \in R) = \iint_R f_{X,Y}(x,y)\,dA`$ |
| **Density Normalization** | $`\iint_{\text{support}} f_{X,Y}(x,y)\,dA = 1`$ |
| **2D Inverse Jacobian** | $`J = \det\left(\frac{\partial(x,y)}{\partial(u,v)}\right) = \frac{\partial x}{\partial u}\frac{\partial y}{\partial v} - \frac{\partial x}{\partial v}\frac{\partial y}{\partial u}`$ |
| **Area Scaling** | $`dA_{xy} = \vert J \vert\,du\,dv`$ |
| **Polar Coordinates** | $`x = r\cos\theta,\ y = r\sin\theta \implies dA = r\,dr\,d\theta`$ |
| **1D Density Transform** | $`f_Y(y) = f_X(x(y))\left\vert\frac{dx}{dy}\right\vert`$ |
| **2D Density Transform** | $`f_{U,V}(u,v) = f_{X,Y}(x(u,v), y(u,v))\left\vert\frac{\partial(x,y)}{\partial(u,v)}\right\vert`$ |

### Three-Line Hinglish Revision

- Double integral mein function value ko tiny area ($`dx\,dy`$) se multiply karke poore region par add karte hain; triple integral mein tiny volume ($`dx\,dy\,dz`$) use hota hai.
- Change of variables mein Jacobian local area scaling batata hai. Probability density nikalne ke liye **inverse transformation** ka **absolute Jacobian** $`\vert J \vert`$ lagta hai.
- Limits/support transform karna kabhi mat bhoolna, aur non-one-to-one maps (jaise $`Y=X^2`$) mein saari inverse branches ko add karna hota hai taaki total probability $`1`$ rahe.

---

## 18. Lesson Completion Record

- **Status:** Completed
- **Final Checkpoint Score:** 3/3
- **Jacobian Exercise Score:** 5/5
- **Key Demonstrated Strengths:** Inverse transformations, Jacobian determinant calculation, transformed support derivation, density normalization, and interpretation of combined vs. relative asset returns.
- **Next Milestone:** Calculus I–III Mastery Audit before starting Linear Algebra.
Calculus_III_Lesson_5_GitHub_Native.md
Displaying Calculus_III_Lesson_5_GitHub_Native.md.