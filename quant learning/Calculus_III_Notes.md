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