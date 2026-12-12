# Calculus II — Lesson 1: Advanced Integration Techniques

- **Course:** Calculus II
- **Lesson:** 1
- **Priority:** CORE
- **Status:** Completed
- **Purpose:** Build the integration skills needed for probability distributions, expected values, risk modelling, and quantitative finance.

---

## 1. Why Advanced Integration Matters in Quant Finance

Integration is used to calculate:

- Probability over a continuous range.
- Expected returns and expected losses.
- Variance and higher moments.
- Option prices under continuous probability distributions.
- Tail probabilities and risk measures.
- Areas and cumulative quantities.

For a Quant Researcher, integration is not just a mathematical operation. It helps answer questions such as:

- What is the probability of a market loss exceeding $5\%$?
- What is the expected payoff of an option?
- Does a probability distribution have a finite expected value?
- Can a risk model underestimate extreme losses?

> **Hinglish Intuition:** Integration ko continuous data ka total contribution samjho. Jaise har possible market outcome ka probability-weighted contribution add karke expected return ya expected loss calculate karna.

---

## 2. Integration by Parts

### 2.1 Intuition
Integration by Parts is useful when an integrand contains the product of two functions. It is derived from the Product Rule of differentiation.

Recall:

$$
\frac{d}{dx}(uv) = u\frac{dv}{dx} + v\frac{du}{dx}
$$

Rearranging:

$$
u\,dv = d(uv) - v\,du
$$

Integrating both sides gives the Integration by Parts formula:

$$
\boxed{\int u\,dv = uv - \int v\,du}
$$

### 2.2 Formula

$$
\boxed{\int u\,dv = uv - \int v\,du}
$$

Where:
- $u$: Function selected for differentiation.
- $dv$: Remaining function multiplied by $dx$.
- $du$: Derivative of $u$, multiplied by $dx$.
- $v$: Integral of $dv$.

### 2.3 Worked Example
Evaluate:

$$
\int x e^x \, dx
$$

**Step 1:** Choose:

$$
u = x, \qquad dv = e^x \, dx
$$

**Step 2:** Differentiate and integrate:

$$
du = dx, \qquad v = e^x
$$

**Step 3:** Apply the formula:

$$
\int x e^x \, dx = x e^x - \int e^x \, dx
$$

Therefore:

$$
\boxed{\int x e^x \, dx = e^x(x - 1) + C}
$$

### 2.4 Definite Integration by Parts

$$
\boxed{\int_a^b u\,dv = [uv]_a^b - \int_a^b v\,du}
$$

Remember to apply both limits to the boundary term.

### 2.5 When to Use It
Common combinations:
- Polynomial $\times$ Exponential
- Polynomial $\times$ Logarithmic
- Polynomial $\times$ Trigonometric
- Logarithmic $\times$ Exponential

> **Hinglish:** Jab do functions multiply ho rahe hon aur direct integration difficult ho, tab ek function ko differentiate aur doosre ko integrate karte hain.

---

## 3. Partial Fractions

### 3.1 Intuition
Sometimes a rational function is difficult to integrate:

$$
\frac{P(x)}{Q(x)}
$$

Partial Fractions breaks a complicated rational expression into simpler fractions. For example:

$$
\frac{1}{x(x+2)}
$$

Can be expressed as:

$$
\frac{A}{x} + \frac{B}{x+2}
$$

The simpler fractions are easier to integrate.

### 3.2 Basic Derivation
Suppose:

$$
\frac{1}{x(x+2)} = \frac{A}{x} + \frac{B}{x+2}
$$

Multiply both sides by $x(x+2)$:

$$
1 = A(x+2) + Bx
$$

Expand and group terms:

$$
1 = Ax + 2A + Bx
$$

$$
1 = (A + B)x + 2A
$$

Compare coefficients:

$$
A + B = 0
$$

$$
2A = 1
$$

Therefore:

$$
A = \frac{1}{2}, \qquad B = -\frac{1}{2}
$$

Hence:

$$
\boxed{\frac{1}{x(x+2)} = \frac{1}{2x} - \frac{1}{2(x+2)}}
$$

### 3.3 Integration

$$
\int \frac{1}{x(x+2)} \, dx
$$

Substitute the decomposition:

$$
= \frac{1}{2} \int \frac{1}{x} \, dx - \frac{1}{2} \int \frac{1}{x+2} \, dx
$$

Therefore:

$$
\boxed{\frac{1}{2}\ln|x| - \frac{1}{2}\ln|x+2| + C}
$$

### 3.4 Important Cases

| Denominator factor | Partial fraction form |
| :--- | :--- |
| Distinct linear factors | $\frac{A}{x - a}$ |
| Repeated linear factor | $\frac{A}{x - a} + \frac{B}{(x - a)^2}$ |
| Irreducible quadratic | $\frac{Ax + B}{x^2 + bx + c}$ |
| Repeated irreducible quadratic | Include each increasing power |

### 3.5 Important Rule
Before using Partial Fractions, check the polynomial degrees. If:

$$
\deg(P) \geq \deg(Q)
$$

Perform polynomial long division first.

> **Hinglish:** Agar numerator ki degree denominator ke equal ya usse badi hai, toh pehle long division. Uske baad Partial Fractions.

---

## 4. Improper Integrals

### 4.1 Definition
An integral is called improper when:
- One or both integration limits are infinite.
- The integrand becomes unbounded or undefined at an endpoint or inside the integration interval.

Two important categories:
- **Type 1: Infinite limits**

$$
\int_a^\infty f(x) \, dx
$$

- **Type 2: Unbounded integrand** (e.g., undefined at $x = 0$)

$$
\int_0^1 \frac{1}{\sqrt{x}} \, dx
$$

### 4.2 Infinite Limits
An infinite endpoint must be replaced with a limit.

**Example:**

$$
\int_1^\infty \frac{1}{x^2} \, dx
$$

**Step 1:**

$$
= \lim_{b \to \infty} \int_1^b x^{-2} \, dx
$$

**Step 2:**

$$
= \lim_{b \to \infty} \left[ -\frac{1}{x} \right]_1^b
$$

**Step 3:**

$$
= \lim_{b \to \infty} \left( -\frac{1}{b} + 1 \right)
$$

**Final answer:**

$$
\boxed{1}
$$

The integral converges.

### 4.3 Unbounded Integrand
**Example:**

$$
\int_0^1 \frac{1}{\sqrt{x}} \, dx
$$

Since the function is undefined at zero:

$$
= \lim_{a \to 0^+} \int_a^1 x^{-1/2} \, dx
$$

Integrate:

$$
= \lim_{a \to 0^+} \left[ 2\sqrt{x} \right]_a^1
$$

$$
= \lim_{a \to 0^+} \left( 2 - 2\sqrt{a} \right)
$$

Therefore:

$$
\boxed{2}
$$

The integral converges even though the function is unbounded at the endpoint.

---

## 5. Convergence and Divergence

An improper integral can have two outcomes:
- **Convergent:** The limit exists and is finite.
- **Divergent:** The limit does not exist as a finite number.

### 5.1 The $p$-Test
Consider:

$$
\boxed{\int_1^\infty \frac{1}{x^p} \, dx}
$$

- **Convergence condition:**

$$
\boxed{p > 1}
$$

- **Divergence condition:**

$$
\boxed{p \leq 1}
$$

#### Derivation for $p \neq 1$

$$
I = \lim_{b \to \infty} \int_1^b x^{-p} \, dx
$$

Integrate:

$$
I = \lim_{b \to \infty} \left[ \frac{x^{1-p}}{1-p} \right]_1^b
$$

$$
I = \lim_{b \to \infty} \frac{b^{1-p} - 1}{1-p}
$$

- **Case 1 ($p > 1$):** Then $1 - p < 0$, so $b^{1-p} \to 0$. Therefore:

$$
I = \frac{1}{p - 1}
$$

The integral **converges**.

- **Case 2 ($p < 1$):** Then $1 - p > 0$, so $b^{1-p} \to \infty$. The integral **diverges**.

- **Case 3 ($p = 1$):** The integral becomes:

$$
\int_1^\infty \frac{1}{x} \, dx = \lim_{b \to \infty} \ln(b) = \infty
$$

It **diverges**.

#### Summary

| Condition | Result |
| :--- | :--- |
| $p > 1$ | Converges |
| $p = 1$ | Diverges |
| $p < 1$ | Diverges |

> **Important Interview Trap:** The condition is strictly $p > 1$, not $p \geq 1$.

---

## 6. Numerical Integration

Sometimes an integral cannot be evaluated easily using elementary analytical methods. Numerical Integration approximates the area under a curve.

### 6.1 Midpoint Rule
Divide the interval $[a, b]$ into $n$ equal subintervals.

**Width:**

$$
\boxed{h = \frac{b - a}{n}}
$$

**Midpoint of the $i$-th interval:**

$$
x_i^* = a + \left(i + \frac{1}{2}\right)h
$$

**Midpoint Rule:**

$$
\boxed{\int_a^b f(x) \, dx \approx h \sum_{i=0}^{n-1} f(x_i^*)}
$$

### 6.2 Visual Intuition
Imagine dividing an area under a curve into narrow rectangles:
- More rectangles generally improve approximation.
- Each rectangle uses the function value at its midpoint.
- The sum of rectangle areas approximates the total area.

> **Hinglish:** Curve ke neeche ka area chhote rectangles mein tod do. Har rectangle ka area calculate karke add kar do.

### 6.3 Python — Midpoint Rule from Scratch

```python
def midpoint_rule(f, a, b, n):
    h = (b - a) / n
    total = 0.0

    for i in range(n):
        midpoint = a + (i + 0.5) * h
        total += f(midpoint)

    return h * total


def f(x):
    return x**2


result = midpoint_rule(f, 0, 2, 100)

print(result)
```

- **Expected output:** approximately `2.6666...`
- **Exact value:**

$$
\int_0^2 x^2 \, dx = \frac{8}{3}
$$

### 6.4 Complexity
For $n$ subintervals:
- **Time complexity:** $O(n)$
- **Extra space complexity:** $O(1)$

### 6.5 Pitfalls
- Increasing the upper limit without increasing $n$ can increase interval width.
- A fixed number of rectangles does not guarantee accuracy.
- Numerical approximation is not automatically equal to the analytical answer.
- Check convergence by increasing numerical resolution.

---

## 7. SciPy Numerical Integration

SciPy provides numerical integration through `scipy.integrate.quad`.

### Example: Infinite Endpoint
Evaluate:

$$
I = \int_1^\infty \frac{1}{x^2} \, dx
$$

```python
from scipy.integrate import quad

def f(x):
    return 1 / x**2

result, error = quad(f, 1, float("inf"))

print("Integral:", result)
print("Estimated error:", error)
```

- **Expected result:** `Integral: approximately 1.0`
- The second returned value is an estimate of numerical integration error.

> **Important:** Numerical error estimates are not guarantees that the model, input data, or mathematical assumptions are correct.

---

## 8. Quant Finance Application — Expected Value

Expected value is the probability-weighted average of possible outcomes.

For a continuous random variable:

$$
\boxed{E[X] = \int_{-\infty}^{\infty} x f(x) \, dx}
$$

Where:
- $X$: Random variable.
- $f(x)$: Probability density function.
- $x f(x)$: Probability-weighted contribution.

For a finite expected absolute value, we require:

$$
\boxed{\int_{-\infty}^{\infty} |x| f(x) \, dx < \infty}
$$

This condition ensures the expectation is well-defined and finite.

### 8.1 Valid Distribution Does Not Guarantee Finite Mean
A probability density must satisfy:

$$
\int_{-\infty}^{\infty} f(x) \, dx = 1
$$

But this does **not** guarantee:

$$
E[|X|] < \infty
$$

A valid probability distribution can have an infinite expected value.

---

## 9. Pareto Distribution and Heavy Tails

A Pareto distribution is a useful example of a heavy-tailed distribution. Its probability density function is:

$$
\boxed{f(x) = \frac{\alpha}{x^{\alpha+1}}, \quad x \geq 1, \ \alpha > 0}
$$

### 9.1 Expected Value

$$
E[X] = \int_1^\infty x f(x) \, dx
$$

Substitute $f(x)$:

$$
E[X] = \alpha \int_1^\infty x^{-\alpha} \, dx
$$

Using the $p$-test:

$$
\boxed{E[X] = \frac{\alpha}{\alpha - 1}, \quad \alpha > 1}
$$

For $0 < \alpha \leq 1$, the expected value diverges.

### 9.2 Variance
For this Pareto distribution:

$$
E[X^2] = \frac{\alpha}{\alpha - 2}, \quad \alpha > 2
$$

Consequently:

| Shape parameter | Mean | Variance |
| :--- | :--- | :--- |
| $0 < \alpha \leq 1$ | Infinite | Infinite |
| $1 < \alpha \leq 2$ | Finite | Infinite |
| $\alpha > 2$ | Finite | Finite |

### 9.3 Important Risk Interpretation
A distribution can have:
- A finite expected loss.
- An infinite variance.
- Extremely heavy tails.

A finite average does not imply that extreme losses are manageable.

> **Hinglish:** Average loss manageable dikh sakta hai, lekin extreme losses bahut bade ho sakte hain. Isliye Quant Risk Manager ko sirf mean nahi, tail behaviour aur variance bhi check karna chahiye.

---

## 10. Quant Research Applications

| Technique | Quant Finance Application |
| :--- | :--- |
| Integration by Parts | Expected payoff derivations and analytical probability calculations |
| Partial Fractions | Simplifying rational integrals |
| Improper Integrals | Infinite-tail probability and expectation calculations |
| $p$-Test | Checking convergence of heavy-tailed moments |
| Midpoint Rule | Numerical approximation of finite integrals |
| SciPy `quad` | Numerical integration over finite and infinite intervals |
| Expected Value | Average return, payoff, or loss |
| Pareto Distribution | Modelling heavy-tailed outcomes |

### Theory vs. Reality
Mathematical convergence does not automatically imply a reliable empirical risk estimate. Real financial data may have:
- Regime changes.
- Limited observations in the extreme tail.
- Dependence and volatility clustering.
- Transaction costs and liquidity constraints.
- Estimation uncertainty.

A mathematically finite expected loss is not a guarantee of low financial risk.

---

## 11. Common Mistakes and Interview Traps

1. **Using the wrong $p$-test condition**
   - Incorrect: $p \geq 1$
   - Correct: $p > 1$
2. **Treating infinity as an ordinary endpoint**
   - Always express improper integrals as limits.
3. **Ignoring an undefined endpoint**
   - Replace it with a one-sided limit.
4. **Forgetting the integration constant**
   - Indefinite integrals require $+ C$.
5. **Incorrect endpoint substitution**
   - For definite integrals, calculate upper endpoint minus lower endpoint.
6. **Confusing convergence of probability with convergence of expectation**
   - Total probability equal to $1$ does not guarantee a finite mean.
7. **Assuming finite mean means finite variance**
   - These are different mathematical conditions.
8. **Confusing numerical approximation with exact integration**
   - Always distinguish approximation error from the exact result.

---

## 12. Cheat Sheet — Formulas to Memorize

- **Integration by Parts**

$$
\boxed{\int u\,dv = uv - \int v\,du}
$$

- **Partial Fractions**

$$
\frac{1}{x(x+a)} = \frac{1}{a}\cdot\frac{1}{x} - \frac{1}{a}\cdot\frac{1}{x+a}
$$

- **Improper Integral**

$$
\boxed{\int_a^\infty f(x) \, dx = \lim_{b \to \infty} \int_a^b f(x) \, dx}
$$

- **$p$-Test**

$$
\boxed{\int_1^\infty \frac{1}{x^p} \, dx \quad \begin{cases} \text{Converges}, & p > 1 \\ \text{Diverges}, & p \leq 1 \end{cases}}
$$

- **Midpoint Rule**

$$
\boxed{I \approx h \sum_{i=0}^{n-1} f\left(a + \left(i + \frac{1}{2}\right)h\right)}
$$

- **Expected Value**

$$
\boxed{E[X] = \int_{-\infty}^{\infty} x f(x) \, dx}
$$

- **Pareto Mean**

$$
\boxed{E[X] = \frac{\alpha}{\alpha - 1}, \quad \alpha > 1}
$$

---

## 13. Three-Line Hinglish Revision

1. **Integration by Parts** aur **Partial Fractions** complicated integrals ko simpler banate hain.
2. **Improper Integral** mein infinity ya undefined endpoint ko limit se handle karte hain; **$p$-test** mein $p > 1$ par convergence hoti hai.
3. Valid probability distribution ka mean ya variance zaroori nahi finite ho — **heavy tails** ko risk modelling mein carefully examine karna padta hai.

> **Final Quant Researcher Takeaway:** Integration helps calculate expected outcomes, but convergence analysis tells us whether those expectations actually exist. In quantitative finance, knowing when a mathematical quantity is infinite can be just as important as knowing how to calculate it.
calculus_ii_lesson_1_advanced_integration-v2.md
Displaying calculus_ii_lesson_1_advanced_integration-v2.md.


# Calculus II — Lesson 2: Trigonometric Integrals

**Priority:** CORE  
**Status:** Completed  
**Estimated study time:** 60–90 minutes  
**Prerequisites:** Basic integration, Power Rule, trigonometric identities, U-substitution.

---

## 1. Why Trigonometric Integrals Matter

Trigonometric integrals involve functions such as:

$$
\int \sin^m x \cos^n x \, dx
$$

and

$$
\int \tan^m x \sec^n x \, dx
$$

They are useful for:

- Probability and distribution calculations.
- Mathematical modelling.
- Fourier analysis and signal processing.
- Analytical derivations in quantitative finance.
- Understanding transformations involving periodic functions.

**Hinglish intuition:** Trigonometric integrals mein main challenge integration karna nahi, balki correct identity aur substitution choose karna hai.

---

## 2. Fundamental Trigonometric Identities

### Pythagorean identities

$$
\boxed{\sin^2 x + \cos^2 x = 1}
$$

Rearranging:

$$
\sin^2 x = 1 - \cos^2 x
$$

$$
\cos^2 x = 1 - \sin^2 x
$$

For tangent and secant:

$$
\boxed{1 + \tan^2 x = \sec^2 x}
$$

$$
\boxed{\sec^2 x - \tan^2 x = 1}
$$

### Power-reduction identities

These are derived from double-angle identities.

$$
\boxed{\sin^2 x = \frac{1 - \cos 2x}{2}}
$$

$$
\boxed{\cos^2 x = \frac{1 + \cos 2x}{2}}
$$

These are especially useful when both sine and cosine have even powers.

### Derivative identities

$$
\frac{d}{dx}\sin x = \cos x
$$

$$
\frac{d}{dx}\cos x = -\sin x
$$

$$
\frac{d}{dx}\tan x = \sec^2 x
$$

$$
\frac{d}{dx}\sec x = \sec x \tan x
$$

**Important:** Integration strategies are derived from identities and derivative matching, not arbitrary memorization.

---

## 3. Strategy 1: Odd Power of Sine

Consider:

$$
I = \int \sin^m x \cos^n x \, dx
$$

When the sine power is odd:

1. Save one sine factor.
2. Convert remaining sine powers using $\sin^2 x = 1 - \cos^2 x$.
3. Substitute $u = \cos x$.

### Worked example

$$
I = \int \sin^3 x \cos^2 x \, dx
$$

Step 1: Save one sine.

$$
I = \int \sin^2 x \cos^2 x \sin x \, dx
$$

Step 2: Apply identity.

$$
I = \int (1 - \cos^2 x)\cos^2 x \sin x \, dx
$$

Step 3: Substitute.

$$
u = \cos x, \qquad du = -\sin x \, dx
$$

Therefore:

$$
I = -\int (1 - u^2)u^2 \, du
$$

$$
I = -\int (u^2 - u^4) \, du
$$

Integrating:

$$
I = -\frac{u^3}{3} + \frac{u^5}{5} + C
$$

Substitute back:

$$
\boxed{I = -\frac{\cos^3 x}{3} + \frac{\cos^5 x}{5} + C}
$$

---

## 4. Strategy 2: Odd Power of Cosine

When cosine has an odd power:

1. Save one cosine factor.
2. Convert remaining cosine powers using $\cos^2 x = 1 - \sin^2 x$.
3. Substitute $u = \sin x$.

### Worked example

$$
I = \int \sin^4 x \cos^3 x \, dx
$$

Save one cosine:

$$
I = \int \sin^4 x \cos^2 x \cos x \, dx
$$

Apply identity:

$$
I = \int \sin^4 x (1 - \sin^2 x) \cos x \, dx
$$

Substitute:

$$
u = \sin x, \qquad du = \cos x \, dx
$$

Therefore:

$$
I = \int u^4(1 - u^2) \, du
$$

$$
I = \int (u^4 - u^6) \, du
$$

$$
I = \frac{u^5}{5} - \frac{u^7}{7} + C
$$

Final answer:

$$
\boxed{I = \frac{\sin^5 x}{5} - \frac{\sin^7 x}{7} + C}
$$

---

## 5. Strategy 3: Both Powers Even

When both sine and cosine have even powers, use power-reduction identities.

### Worked example

$$
I = \int \sin^2 x \cos^2 x \, dx
$$

Apply identities:

$$
I = \int \left(\frac{1 - \cos 2x}{2}\right)\left(\frac{1 + \cos 2x}{2}\right) dx
$$

Multiply:

$$
I = \frac{1}{4} \int (1 - \cos^2 2x) \, dx
$$

Using:

$$
1 - \cos^2 2x = \sin^2 2x
$$

Therefore:

$$
I = \frac{1}{4} \int \sin^2 2x \, dx
$$

Apply power reduction:

$$
\sin^2 2x = \frac{1 - \cos 4x}{2}
$$

Thus:

$$
I = \frac{1}{8} \int (1 - \cos 4x) \, dx
$$

Integrate:

$$
I = \frac{x}{8} - \frac{\sin 4x}{32} + C
$$

Final answer:

$$
\boxed{I = \frac{x}{8} - \frac{\sin 4x}{32} + C}
$$

**Important:** When integrating $\cos 4x$, remember the chain-rule factor:

$$
\int \cos 4x \, dx = \frac{\sin 4x}{4} + C
$$

---

## 6. Strategy 4: Tangent and Secant Integrals

Consider:

$$
\int \tan^m x \sec^n x \, dx
$$

Two important derivative matches:

$$
\frac{d}{dx}\tan x = \sec^2 x
$$

$$
\frac{d}{dx}\sec x = \sec x \tan x
$$

### Case A: Even power of secant

Save $\sec^2 x$, substitute:

$$
u = \tan x
$$

Use:

$$
\sec^2 x = 1 + \tan^2 x
$$

Example:

$$
I = \int \tan^3 x \sec^2 x \, dx
$$

Let:

$$
u = \tan x, \qquad du = \sec^2 x \, dx
$$

Then:

$$
I = \int u^3 \, du
$$

$$
\boxed{I = \frac{\tan^4 x}{4} + C}
$$

### Case B: Odd power of tangent

Save $\sec x \tan x$, substitute:

$$
u = \sec x
$$

Use:

$$
\tan^2 x = \sec^2 x - 1
$$

Example:

$$
I = \int \tan^3 x \sec^3 x \, dx
$$

Rewrite:

$$
I = \int \tan^2 x \sec^2 x (\sec x \tan x) \, dx
$$

Substitute:

$$
u = \sec x, \qquad du = \sec x \tan x \, dx
$$

Then:

$$
I = \int (u^2 - 1)u^2 \, du
$$

$$
I = \int (u^4 - u^2) \, du
$$

Final answer:

$$
\boxed{I = \frac{\sec^5 x}{5} - \frac{\sec^3 x}{3} + C}
$$

---

## 7. Quick Strategy Selection Table

| Integrand pattern | Recommended strategy |
| :--- | :--- |
| Odd sine power | Save one sine; $u = \cos x$ |
| Odd cosine power | Save one cosine; $u = \sin x$ |
| Both powers even | Power reduction |
| Even secant power | Save $\sec^2 x$; $u = \tan x$ |
| Odd tangent power | Save $\sec x \tan x$; $u = \sec x$ |

**Remember:** These are useful strategies, not universal laws. Always check whether your substitution simplifies the integral.

---

## 8. Numerical Integration Using Python

Analytical integration is not always convenient or possible.

For numerical definite integration, SciPy provides:

```python
from scipy.integrate import quad

result, error = quad(function, lower_limit, upper_limit)
```

- `result`: Numerical integral estimate.
- `error`: Estimated absolute numerical integration error.

### Example 1: Integrate a trigonometric function

Calculate:

$$
I = \int_0^{\pi/2} \sin^3 x \cos^2 x \, dx
$$

Analytical answer:

$$
I = \frac{2}{15} \approx 0.1333333
$$

Python implementation:

```python
import numpy as np
from scipy.integrate import quad

# Define the integrand
def f(x):
    return np.sin(x)**3 * np.cos(x)**2

# Numerical integration
result, error = quad(f, 0, np.pi/2)

# Analytical result
analytical = 2/15

# Absolute difference
difference = abs(result - analytical)

print("Numerical result:", result)
print("Estimated error:", error)
print("Analytical result:", analytical)
print("Absolute difference:", difference)
```

### Example 2: Both powers even

Calculate:

$$
I = \int_0^{\pi/2} \sin^2 x \cos^2 x \, dx
$$

Analytical answer:

$$
I = \frac{\pi}{16}
$$

Python:

```python
import numpy as np
from scipy.integrate import quad

def g(x):
    return np.sin(x)**2 * np.cos(x)**2

result, error = quad(g, 0, np.pi/2)

analytical = np.pi / 16

difference = abs(result - analytical)

print("Numerical result:", result)
print("Estimated error:", error)
print("Analytical result:", analytical)
print("Absolute difference:", difference)
```

Observed output:

```text
Numerical result: 0.19634954084936207
Estimated error: 2.179917811255395e-15
Analytical result: 0.19634954084936207
Absolute difference: 0.0
```

The two computed floating-point results match. This does not mean mathematical error is necessarily zero.

---

## 9. Understanding Numerical Tolerances

SciPy's `quad()` accepts:

- `epsabs`: Requested absolute error tolerance.
- `epsrel`: Requested relative error tolerance.

Example:

```python
result, error = quad(
    f,
    0,
    np.pi/2,
    epsabs=1e-10,
    epsrel=1e-10
)
```

A simplified description of the error acceptance criterion is:

$$
\boxed{\text{Error estimate} \lesssim \max(\text{epsabs}, \text{epsrel}|I|)}
$$

These are requested tolerances, not guaranteed bounds on the true error.

### Numerical example

Suppose:

$$
I = 20
$$

$$
\text{epsabs} = 0.005
$$

$$
\text{epsrel} = 0.001
$$

Relative component:

$$
0.001 \times 20 = 0.02
$$

Simplified threshold:

$$
\max(0.005, 0.02) = 0.02
$$

---

## 10. Numerical Validation: Researcher's Mindset

A small error estimate does not guarantee that a calculation is correct.

When no analytical solution is available, confidence can be improved through:

- Independent numerical methods.
- Convergence testing with tighter tolerances.
- Splitting the integration interval and comparing results.
- Mathematical sanity checks.
- Sensitivity testing and inspection of tail contributions.

### Other important checks

- Verify the integrand and integration limits.
- Confirm radians versus degrees.
- Check probability bounds when integrating probability densities.
- Check dimensions and expected magnitudes.

### Research principle

$$
\boxed{\text{Numerical accuracy} \neq \text{Implementation correctness}}
$$

One successful test case does not establish universal correctness.

---

## 11. Quant Finance Applications

### A. Probability calculations

Probability densities often require integration:

$$
P(a < X < b) = \int_a^b f_X(x) \, dx
$$

### B. Option pricing

Risk-neutral pricing can involve expectations:

$$
V_0 = e^{-rT} \mathbb{E}^{\mathbb{Q}}[H(S_T)]
$$

For continuous distributions, expectations can become integrals.

### C. Risk measurement

Tail probabilities and expected shortfall calculations may require numerical integration, especially for complicated distributions.

### Theory vs Reality

Real financial models may contain:

- Heavy tails.
- Discontinuous payoffs.
- Singularities.
- Complicated distributions.
- Numerical instability.

A mathematically valid numerical answer still requires model validation and economic interpretation.

---

## 12. Common Mistakes

- Forgetting the chain-rule factor when integrating expressions such as $\cos 4x$.
- Choosing substitution without checking derivative matching.
- Using degrees instead of radians in NumPy.
- Assuming a small `quad()` error estimate proves correctness.
- Confusing estimated numerical error with standard deviation.
- Treating agreement on one test case as universal validation.
- Forgetting the constant of integration ($+C$) in indefinite integration.

---

## 13. Interview Takeaways

Be ready to explain:

- Why odd sine powers suggest $u = \cos x$.
- Why odd cosine powers suggest $u = \sin x$.
- Why power-reduction identities work for even powers.
- Why numerical and analytical solutions should be compared when possible.
- What SciPy's `quad()` error output represents.
- Why a small estimated error does not guarantee correctness.
- How to validate numerical integration without an analytical solution.

---

## 14. Cheat Sheet

### Formulas to memorize

$$
\sin^2 x + \cos^2 x = 1
$$

$$
\sin^2 x = \frac{1 - \cos 2x}{2}
$$

$$
\cos^2 x = \frac{1 + \cos 2x}{2}
$$

$$
1 + \tan^2 x = \sec^2 x
$$

$$
\frac{d}{dx}\tan x = \sec^2 x
$$

$$
\frac{d}{dx}\sec x = \sec x \tan x
$$

### Three-line Hinglish revision

1. Odd power ho toh ek factor save karke derivative matching substitution choose karo.
2. Dono powers even hon toh power-reduction identities lagao.
3. Numerical answer ko blindly trust mat karo; independent validation aur convergence checks karo.
calculus_ii_lesson_2_trigonometric_integrals.md
Displaying calculus_ii_lesson_2_trigonometric_integrals.md.


# Calculus II — Lesson 3: Sequences

**Priority:** CORE  
**Status:** Completed  
**Level:** Beginner → Quant Researcher foundation  
**Estimated revision time:** 45–60 minutes  
**Prerequisites:** Basic algebra, limits, functions

---

## 1. Why do we study sequences?

### English intuition

A sequence is an ordered collection of numbers generated according to a rule.

Sequences help us understand what happens when the number of iterations, observations, or calculation steps increases.

In quantitative finance, sequences appear in:

- Binomial option pricing as the number of time steps increases.
- Monte Carlo simulation as the number of simulations increases.
- Iterative optimization algorithms.
- Numerical approximations.
- Convergence of risk and statistical estimates.

### Hinglish intuition

Socho tum IPL mein kisi batsman ka average calculate kar rahe ho.

Pehle match ke baad average alag hoga, 10 matches ke baad alag, aur 100 matches ke baad alag.

Har additional match ke saath average update ho raha hai.

Isi tarah, jab hum kisi mathematical rule mein $n = 1, 2, 3, \ldots$ put karte hain, toh jo numbers milte hain, woh ek sequence banate hain.

---

## 2. What is a sequence?

### Definition

A sequence is an ordered list of numbers, usually represented as:

$$
a_1, a_2, a_3, \ldots, a_n, \ldots
$$

It can also be represented as:

$$
\{a_n\}_{n=1}^{\infty}
$$

Here:

- $a_n$: $n$th term of the sequence.
- $n$: natural number index.
- $a_1$: first term.
- $a_2$: second term.
- $a_n$: general term.

### Example

Consider:

$$
a_n = \frac{1}{n}
$$

Substitute different values of $n$:

| $n$ | $a_n = 1/n$ |
|---:|---:|
| 1 | 1 |
| 2 | 0.5 |
| 3 | 0.3333 |
| 4 | 0.25 |
| 5 | 0.20 |
| 10 | 0.10 |
| 100 | 0.01 |

The sequence is:

$$
1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \frac{1}{5}, \ldots
$$

**Important:** A sequence is ordered. Changing the order of terms changes the sequence.

---

## 3. What is convergence?

### Intuition

A sequence converges when its terms get arbitrarily close to one fixed number as $n$ becomes larger.

That fixed number is called the **limit**.

For example:

$$
a_n = \frac{1}{n}
$$

As $n$ increases:

$$
1,\ 0.5,\ 0.333,\ 0.25,\ 0.1,\ 0.01,\ \ldots
$$

The terms approach zero.

Therefore:

$$
\boxed{\lim_{n\to\infty}\frac{1}{n} = 0}
$$

### Hinglish explanation

Jab $n$ ki value badhti jaati hai, toh $1/n$ ki value zero ke paas jaati hai.

Lekin dhyan do: iska matlab ye nahi ki kisi finite $n$ par term exactly zero ho jaati hai.

Term zero ke arbitrarily close ho sakti hai, without actually becoming zero.

### Mathematical definition

A sequence $a_n$ converges to $L$ if:

$$
\boxed{\lim_{n\to\infty} a_n = L}
$$

Here $L$ is a finite real number.

---

## 4. Epsilon-N definition of convergence

This is the formal mathematical definition of sequence convergence.

$$
\boxed{
\forall \epsilon > 0,\ \exists N \in \mathbb{N} :
n \geq N \Rightarrow |a_n - L| < \epsilon
}
$$

### Meaning of every symbol

| Symbol | Meaning |
|---|---|
| $\epsilon$ | Positive tolerance or acceptable error |
| $N$ | A natural number threshold |
| $n$ | Any sequence index |
| $L$ | Proposed limit |
| $|a_n - L|$ | Distance between the term and the limit |

### Understand it step by step

1. Choose any positive tolerance $\epsilon$.
2. Find a suitable index $N$.
3. After that index, every term must remain within $\epsilon$ distance of $L$.
4. This must work for every positive $\epsilon$, however small.

### Hinglish analogy

Socho tumhara target hai ki Nifty ka estimated value kisi reference value ke $0.1$ points ke andar aa jaye.

Epsilon ($\epsilon$) tolerance hai: kitni error acceptable hai.

$N$ threshold hai: kis observation ke baad se har subsequent observation acceptable range mein rehni chahiye.

**Important:** Sirf ek term close hona enough nahi hai. Every subsequent term must satisfy the condition.

### Worked example: $a_n = 1/n$

Prove that:

$$
\lim_{n\to\infty}\frac{1}{n} = 0
$$

We need:

$$
\left|\frac{1}{n} - 0\right| < \epsilon
$$

Therefore:

$$
\frac{1}{n} < \epsilon
$$

Rearranging:

$$
n > \frac{1}{\epsilon}
$$

We can choose a natural number $N$ sufficiently large so that:

$$
N > \frac{1}{\epsilon}
$$

Then every $n \geq N$ satisfies the required inequality.

Hence:

$$
\boxed{\lim_{n\to\infty}\frac{1}{n} = 0}
$$

### Numerical example

Let:

$$
\epsilon = 0.1
$$

We need:

$$
\frac{1}{n} < 0.1
$$

Therefore:

$$
n > 10
$$

Choose $N = 11$.

For every $n \geq 11$:

$$
\left|\frac{1}{n} - 0\right| < 0.1
$$

This satisfies the definition.

---

## 5. Convergence does not mean reaching the limit

Consider:

$$
a_n = \frac{10}{n}
$$

The terms are:

$$
10,\ 5,\ 3.333,\ 2.5,\ 2,\ \ldots
$$

The limit is:

$$
\lim_{n\to\infty}\frac{10}{n} = 0
$$

But for every finite positive $n$:

$$
\frac{10}{n} > 0
$$

So the terms approach zero without becoming zero.

**Interview takeaway:** Convergence means getting arbitrarily close to the limit, not necessarily reaching it.

---

## 6. Limit laws for sequences

If:

$$
\lim_{n\to\infty} a_n = A
$$

and:

$$
\lim_{n\to\infty} b_n = B
$$

then the following laws apply.

### Sum rule

$$
\lim_{n\to\infty}(a_n + b_n) = A + B
$$

### Difference rule

$$
\lim_{n\to\infty}(a_n - b_n) = A - B
$$

### Product rule

$$
\lim_{n\to\infty}(a_n b_n) = AB
$$

### Constant multiple rule

$$
\lim_{n\to\infty}(c a_n) = cA
$$

### Quotient rule

If $B \neq 0$:

$$
\lim_{n\to\infty}\frac{a_n}{b_n} = \frac{A}{B}
$$

### Hinglish explanation

Agar do sequences separately converge kar rahi hain, toh unka sum, difference aur product bhi converge karega.

Quotient ke case mein denominator ka limit zero nahi hona chahiye.

---

## 7. Limits of rational sequences

Consider:

$$
a_n = \frac{5n + 3}{2n + 7}
$$

For rational expressions involving polynomials, divide numerator and denominator by the highest power of $n$.

$$
a_n = \frac{5 + \frac{3}{n}}{2 + \frac{7}{n}}
$$

As $n$ approaches infinity:

$$
\frac{3}{n} \to 0 \quad \text{and} \quad \frac{7}{n} \to 0
$$

Therefore:

$$
\lim_{n\to\infty} a_n = \frac{5 + 0}{2 + 0}
$$

$$
\boxed{L = \frac{5}{2}}
$$

### General rule

For:

$$
\frac{a_m n^m + \cdots}{b_k n^k + \cdots}
$$

- If $m = k$, the limit is the ratio of leading coefficients ($\frac{a_m}{b_k}$).
- If $m < k$, the limit is zero ($0$).
- If $m > k$, the expression generally becomes unbounded in magnitude.

These are useful shortcuts for polynomial ratios.

---

## 8. Bounded sequences

A sequence is bounded if all its terms lie between two finite numbers.

Mathematically:

$$
\boxed{m \leq a_n \leq M}
$$

for all $n$, where $m$ and $M$ are finite constants.

Here:

- $m$ = lower bound.
- $M$ = upper bound.

### Example 1

$$
a_n = \frac{1}{n}
$$

For $n \geq 1$:

$$
0 < \frac{1}{n} \leq 1
$$

So the sequence is bounded.

### Example 2

$$
a_n = (-1)^n
$$

The sequence is:

$$
-1, 1, -1, 1, -1, 1, \ldots
$$

It is bounded:

$$
-1 \leq a_n \leq 1
$$

But it does not converge.

### Critical distinction

$$
\boxed{\text{Boundedness alone does not guarantee convergence.}}
$$

A convergent sequence is always bounded, but a bounded sequence need not converge.

**Hinglish:** Bounded hone ka matlab bas itna hai ki sequence kisi fixed range se bahar nahi ja rahi. Iska matlab ye nahi ki woh ek single value ke paas settle ho rahi hai.

---

## 9. Monotonic sequences

A sequence is monotonic if it consistently moves in one direction.

### Monotonically increasing

$$
a_{n+1} \geq a_n
$$

Every next term is greater than or equal to the previous term.

Example:

$$
a_n = 1 - \frac{1}{n}
$$

Terms:

$$
0,\ 0.5,\ 0.667,\ 0.75,\ 0.8,\ \ldots
$$

### Monotonically decreasing

$$
a_{n+1} \leq a_n
$$

Every next term is smaller than or equal to the previous term.

Example:

$$
a_n = \frac{1}{n}
$$

Terms:

$$
1,\ 0.5,\ 0.333,\ 0.25,\ \ldots
$$

**Important:** Monotonic increasing does not mean all terms must be positive. It only describes the relationship between consecutive terms.

---

## 10. Monotone Convergence Theorem

### Theorem

Every monotonically increasing sequence that is bounded above converges.

Similarly, every monotonically decreasing sequence that is bounded below converges.

### Mathematical statement

For an increasing sequence:

$$
a_{n+1} \geq a_n
$$

and if:

$$
a_n \leq M
$$

for some finite upper bound $M$, then the sequence converges.

For a decreasing sequence:

$$
a_{n+1} \leq a_n
$$

and if:

$$
a_n \geq m
$$

for some finite lower bound $m$, then the sequence converges.

### Visual intuition

Increasing and bounded above:

```text
Upper bound M  -------------------------
                         . . . . .  → L
                    . . .
               . . .
          . . .
     . . .
```

The sequence keeps increasing but cannot cross its upper bound. It approaches a finite limit.

### Worked example

Consider:

$$
a_n = 2 - \frac{1}{n}
$$

First few terms:

$$
1,\ 1.5,\ 1.667,\ 1.75,\ 1.8,\ \ldots
$$

#### Step 1: Check monotonicity

$$
a_{n+1} - a_n = \left(2 - \frac{1}{n+1}\right) - \left(2 - \frac{1}{n}\right)
$$

$$
= \frac{1}{n} - \frac{1}{n+1}
$$

$$
= \frac{1}{n(n+1)} > 0
$$

Therefore, the sequence is increasing.

#### Step 2: Check boundedness

For $n \geq 1$:

$$
1 \leq 2 - \frac{1}{n} < 2
$$

It is bounded above by $2$.

#### Step 3: Apply the theorem

Increasing + bounded above = convergent.

#### Step 4: Find its limit

$$
\lim_{n\to\infty}\left(2 - \frac{1}{n}\right) = 2
$$

Therefore:

$$
\boxed{L = 2}
$$

### Counterexample

Consider:

$$
a_n = n
$$

It is monotonically increasing, but it is not bounded above.

It diverges to infinity.

Therefore, monotonicity alone is not sufficient.

---

## 11. Oscillating sequences

An oscillating sequence moves up and down rather than consistently moving in one direction.

But oscillation does not automatically mean divergence.

### Example A: Oscillation with divergence

$$
a_n = (-1)^n
$$

Terms:

$$
-1, 1, -1, 1, \ldots
$$

It keeps switching between $-1$ and $1$.

It does not converge.

### Example B: Oscillation with convergence

$$
a_n = 1 + \frac{(-1)^n}{n}
$$

Terms:

$$
0,\ 1.5,\ 0.667,\ 1.25,\ 0.8,\ \ldots
$$

The terms oscillate around $1$, but the size of oscillation becomes smaller.

Since:

$$
\left|\frac{(-1)^n}{n}\right| = \frac{1}{n} \to 0
$$

we get:

$$
\boxed{\lim_{n\to\infty}\left(1 + \frac{(-1)^n}{n}\right) = 1}
$$

### Key lesson

- Oscillation with fixed amplitude may diverge.
- Oscillation with shrinking amplitude may converge.

---

## 12. Squeeze Theorem

### Intuition

If a sequence is trapped between two other sequences, and both outer sequences approach the same limit, then the trapped sequence must approach that limit too.

### Mathematical statement

If:

$$
a_n \leq b_n \leq c_n
$$

and:

$$
\lim_{n\to\infty} a_n = \lim_{n\to\infty} c_n = L
$$

then:

$$
\boxed{\lim_{n\to\infty} b_n = L}
$$

### Worked example

Consider:

$$
b_n = \frac{\sin n}{n}
$$

We know:

$$
-1 \leq \sin n \leq 1
$$

For positive $n$:

$$
-\frac{1}{n} \leq \frac{\sin n}{n} \leq \frac{1}{n}
$$

Now:

$$
\lim_{n\to\infty} -\frac{1}{n} = 0
$$

and:

$$
\lim_{n\to\infty} \frac{1}{n} = 0
$$

By the Squeeze Theorem:

$$
\boxed{\lim_{n\to\infty}\frac{\sin n}{n} = 0}
$$

### Hinglish explanation

Beech wali sequence ko dono sides se squeeze kar diya. Agar left aur right dono zero par ja rahi hain, toh beech wali ko bhi zero par jaana padega.

---

## 13. Divergence

A sequence diverges when it does not converge to a finite limit.

### Common patterns

#### A. Diverges to positive infinity

$$
a_n = n \implies \lim_{n\to\infty} n = +\infty
$$

#### B. Diverges to negative infinity

$$
a_n = -n \implies \lim_{n\to\infty} (-n) = -\infty
$$

#### C. Oscillatory divergence

$$
a_n = (-1)^n
$$

It does not settle around a single value.

### Important distinction

A sequence that diverges to infinity is not convergent to a finite real number.

---

## 14. Mathematical convergence vs numerical stability

These two concepts are related but different.

### Mathematical convergence

A mathematical sequence converges if its terms approach a finite limit:

$$
a_n \to L
$$

### Numerical stability

A numerical method is stable when small errors, such as floating-point rounding errors or small input perturbations, do not get amplified uncontrollably.

### Example

Suppose a numerical algorithm produces:

$$
1.9,\ 1.99,\ 1.999,\ 1.9999,\ \ldots
$$

This sequence appears to converge to $2$.

But numerical stability asks a different question:

> Does the computational method control errors while producing these results?

An algorithm may be mathematically convergent under exact arithmetic but numerically unstable in floating-point arithmetic.

Conversely, an algorithm may produce stable numerical results that do not represent the correct mathematical solution.

### Hinglish distinction

- **Convergence:** Output kis value ke paas ja raha hai?
- **Numerical stability:** Calculation ke errors output ko kitna disturb kar rahe hain?

Dono ko mix mat karna.

---

## 15. Quant Finance Applications

### A. Binomial option pricing

In a binomial model, we divide the option's life into $n$ time steps.

As $n$ increases, the calculated option price may approach a limiting value under suitable model assumptions.

#### Example

| Steps ($n$) | Option price |
|---:|---:|
| 10 | 13.20 |
| 50 | 13.10 |
| 100 | 13.15 |
| 500 | 13.14 |
| 1,000 | 13.141 |

The prices are not monotonic, but they appear to stabilize near $13.14$.

A Quant Researcher should examine:

- Successive price differences.
- Whether differences shrink as $n$ increases.
- Whether oscillations shrink or persist.
- Whether the result is stable at higher precision.
- Whether it agrees with an appropriate benchmark, such as Black–Scholes under matching assumptions.

**Important:** A finite table cannot prove convergence. Also, convergence to a model limit does not establish that the model is correct or that its price matches the market.

### B. Monte Carlo simulation

Suppose we estimate an option price using $N$ simulated paths:

$$
\hat{V}_N = \frac{1}{N}\sum_{i=1}^{N} X_i
$$

As $N$ increases, the estimator may converge to its expected value under suitable assumptions.

For independent observations with finite variance, the Law of Large Numbers gives the basis for this convergence.

However:

- Convergence does not mean the estimate is exact at a finite $N$.
- Sampling error remains.
- A biased estimator can converge to the wrong value.
- More simulations do not fix a wrong model.
- Variance reduction can improve efficiency.

### C. Iterative optimization

Optimization algorithms generate a sequence of parameter estimates:

$$
\theta_1, \theta_2, \theta_3, \ldots
$$

We examine whether:

$$
\theta_n \to \theta^*
$$

But convergence of parameters alone may not guarantee a global optimum. It depends on the objective function, algorithm, and assumptions.

### D. Risk estimation

A simulation-based VaR estimate may change as the number of simulated scenarios increases.

A stable estimate is useful, but we must also examine:

- Tail sampling error.
- Model assumptions.
- Historical regime dependence.
- Backtesting performance.

**Theory vs reality:** Numerical convergence is not the same as economic accuracy, robustness, or tradability.

---

## 16. Python Implementation

### A. From scratch — generate a sequence

**Goal:** Generate the first 10 terms of:

$$
a_n = \frac{1}{n}
$$

```python
# Generate first 10 terms of a sequence
for n in range(1, 11):
    a_n = 1 / n
    print(n, a_n)
```

#### Explanation

- `range(1, 11)` generates integers from $1$ through $10$.
- `a_n = 1 / n` calculates the $n$th term.
- `print()` displays the index and term.

### B. From scratch — examine distance from the limit

Consider:

$$
a_n = 2 - \frac{1}{n}
$$

Its theoretical limit is $2$.

```python
for n in [1, 2, 5, 10, 50, 100]:
    a_n = 2 - (1 / n)
    distance = abs(2 - a_n)

    print("n:", n)
    print("Term:", a_n)
    print("Distance from limit:", distance)
    print()
```

The distance from the limit decreases as $n$ increases.

### C. NumPy implementation

```python
import numpy as np

n = np.arange(1, 101)
a_n = 2 - (1 / n)

limit = 2
distance = np.abs(limit - a_n)

print("First term:", a_n[0])
print("Last term:", a_n[-1])
print("Last distance:", distance[-1])
```

Expected output approximately:

```text
First term: 1.0
Last term: 1.99
Last distance: 0.01
```

### D. Check monotonicity and boundedness

```python
import numpy as np

n = np.arange(1, 101)
a_n = 2 - (1 / n)

is_increasing = np.all(np.diff(a_n) >= 0)
is_bounded_above_by_2 = np.all(a_n <= 2)

print("Increasing:", is_increasing)
print("Bounded above by 2:", is_bounded_above_by_2)
```

Expected output:

```text
Increasing: True
Bounded above by 2: True
```

This supports the Monotone Convergence Theorem.

### Complexity

- Generating $N$ terms: $O(N)$ time.
- Storing $N$ terms: $O(N)$ space.
- Checking monotonicity using `np.diff`: $O(N)$ time.
- Checking boundedness: $O(N)$ time.

### Hinglish explanation

`np.diff(a_n)` consecutive terms ka difference nikalta hai.

Agar saare differences non-negative hain, toh sequence monotonically increasing hai.

`np.all()` check karta hai ki saari conditions `True` hain ya nahi.

### Pitfalls

- **Floating-point precision:** Decimal values may not be represented exactly in binary.
- **Finite observations:** First 100 terms dekh kar mathematical convergence prove nahi hoti.
- **Numerical stability:** Convergence and error amplification are different.
- **Model risk:** A convergent model may still be misspecified.
- **Look-ahead bias:** Financial applications must use only information available at the relevant time.
- **Overfitting:** Do not choose model settings merely because they produce attractive convergence patterns.

---

## 17. Practice Questions

Do not look up solutions before attempting these. Use them for active recall.

### Conceptual questions

1. **[Easy]** What is a sequence? Explain the role of $n$.
2. **[Easy]** What does it mean for a sequence to converge?
3. **[Medium]** Does convergence require a sequence to reach its limit? Explain.
4. **[Medium]** Why does boundedness not guarantee convergence?
5. **[Hard]** Can an oscillating sequence converge? Give a mathematical example.

### Numerical questions

1. Evaluate:

$$
\lim_{n\to\infty}\frac{7n + 4}{3n + 8}
$$

2. Evaluate:

$$
\lim_{n\to\infty}\frac{n^2 + 5n}{4n^2 - 2}
$$

3. Determine whether this sequence converges:

$$
a_n = 3 + \frac{(-1)^n}{n}
$$

If it converges, find its limit.

### Coding questions

1. Generate the first 50 terms of:

$$
a_n = \frac{5}{n}
$$

Expected I/O: First term = `5`, last term = `0.1`.

2. Generate:

$$
a_n = 4 - \frac{2}{n}
$$

for $n = 1$ to $100$. Check whether the sequence is increasing and bounded above by $4$.

Expected I/O: Both checks should return `True`.

---

## 18. Quant Researcher Interview Questions

Try these one at a time. Model answers should be prepared only after your attempt.

1. **[Easy | Bank]** Explain sequence convergence using the epsilon-N definition.
2. **[Medium | Prop Trading]** Can a bounded sequence diverge? Construct an example.
3. **[Medium | Quant Research]** State and explain the Monotone Convergence Theorem.
4. **[Medium | Derivatives]** A binomial option price changes non-monotonically as the number of steps increases. Can it still converge? What would you investigate?
5. **[Hard | Quant Research]** Does increasing the number of Monte Carlo simulations guarantee an accurate option price? Explain the distinction between convergence, bias and variance.
6. **[Hard | Quant Developer]** Differentiate mathematical convergence from numerical stability.

---

## 19. Cheat Sheet

### Formulas to remember

- **Convergence:**

$$
\lim_{n\to\infty} a_n = L
$$

- **Epsilon-N definition:**

$$
\forall \epsilon > 0,\ \exists N : n \geq N \Rightarrow |a_n - L| < \epsilon
$$

- **Boundedness:**

$$
m \leq a_n \leq M
$$

- **Increasing sequence:**

$$
a_{n+1} \geq a_n
$$

- **Decreasing sequence:**

$$
a_{n+1} \leq a_n
$$

- **Monotone Convergence Theorem:**
  - Increasing + bounded above $\to$ convergent.
  - Decreasing + bounded below $\to$ convergent.

- **Squeeze Theorem:**

$$
a_n \leq b_n \leq c_n
$$

If both outer sequences approach $L$, the middle sequence also approaches $L$.

### Common mistakes

- Boundedness does not imply convergence.
- Monotonicity alone does not imply convergence.
- Convergence does not require reaching the limit.
- Oscillation does not automatically mean divergence.
- Numerical stability is not the same as mathematical convergence.
- Finite numerical observations cannot prove an infinite-limit statement.
- A convergent model output does not automatically mean an accurate or profitable financial model.

### Three-line Hinglish revision

- Sequence matlab ordered numbers ki list, aur convergence matlab terms ka ek fixed finite limit ke paas jaana.
- Boundedness alone enough nahi; monotonic + appropriate bound se Monotone Convergence Theorem apply hota hai.
- Quant finance mein convergence useful hai, lekin accuracy, numerical stability aur economic validity alag-alag check karni padti hain.

---

## 20. Final Feynman Check

Without looking at the notes, explain these three things in your own words:

1. Why does a bounded sequence not necessarily converge?
2. Why can an oscillating sequence still converge?
3. In binomial option pricing, why is convergence not proof that the model gives the correct market price?

---

*Lesson 3 is complete. Your next topic is Calculus II — Lesson 4: Series & Convergence.*
calculus-ii-lesson-3-sequences.md
Displaying calculus-ii-lesson-3-sequences.md.



# Calculus II — Lesson 4: Series & Convergence

**Course:** Quantitative Finance Mathematics  
**Lesson:** 4  
**Priority:** CORE  
**Mode:** Full Syllabus  
**Status:** Completed  
**Date:** 12 December 2026  
**Estimated revision time:** 90–120 minutes

---

# 1. Why This Lesson Matters for a Quant Researcher

Series and convergence are important in quantitative finance because many financial models use infinite sums, approximations, and numerical methods.

Applications include:

1. Taylor approximations for option pricing.
2. Numerical approximation of nonlinear functions.
3. Infinite sums in probability and expected value calculations.
4. Power series in mathematical modelling.
5. Convergence analysis in numerical algorithms.
6. Error estimation in pricing models.
7. Fourier methods and stochastic modelling.

**Theory vs Reality:** A mathematical series may converge theoretically, but a finite numerical implementation can still suffer from truncation error, floating-point error, or numerical instability.

---

# 2. Intuition: Sequence vs Series

Before learning convergence tests, understand the difference between a sequence and a series.

## 2.1 Sequence

A sequence is an ordered list of numbers.

Example:

$$
a_n=\frac{1}{n}
$$

Its terms are:

$$
1,\frac12,\frac13,\frac14,\frac15,\ldots
$$

As $n$ increases, the terms approach zero.

$$
\lim_{n\to\infty}\frac1n=0
$$

A sequence asks:

**Where do the individual terms go?**

## 2.2 Series

A series is the sum of the terms of a sequence.

$$
\sum_{n=1}^{\infty}\frac1n
$$

Expanding:

$$
1+\frac12+\frac13+\frac14+\cdots
$$

A series asks:

**What happens to the running total as we keep adding terms?**

### Important distinction

A sequence can approach zero while its corresponding series diverges.

For example:

$$
a_n=\frac1n\to0
$$

But:

$$
\sum_{n=1}^{\infty}\frac1n
$$

diverges.

**Hinglish:**  
Sequence mein individual player ka score dekhte hain. Series mein sab players ke scores add karte hain. Individual score chhota ho sakta hai, lekin total unlimited badh sakta hai.

---

# 3. Partial Sums and Series Convergence

For an infinite series:

$$
\sum_{n=1}^{\infty}a_n
$$

Define the partial sum:

$$
S_N=\sum_{n=1}^{N}a_n
$$

A series converges if:

$$
\lim_{N\to\infty}S_N=S
$$

where $S$ is a finite number.

Otherwise, it diverges.

## Example 1: Geometric series

$$
1+\frac12+\frac14+\frac18+\cdots
$$

Partial sums:

| N | Partial sum |
|---:|---:|
| 1 | 1 |
| 2 | 1.5 |
| 3 | 1.75 |
| 4 | 1.875 |
| 5 | 1.9375 |
| 10 | 1.998046875 |

The partial sums approach 2.

Therefore:

$$
\sum_{n=0}^{\infty}\left(\frac12\right)^n=2
$$

This series converges.

## 3.1 Necessary condition for convergence

If:

$$
\sum_{n=1}^{\infty}a_n
$$

converges, then necessarily:

$$
\boxed{\lim_{n\to\infty}a_n=0}
$$

But the reverse is not necessarily true.

Example:

$$
\sum_{n=1}^{\infty}\frac1n
$$

Its terms approach zero, but the series diverges.

**Interview takeaway:** The nth-term test can prove divergence when the terms do not approach zero. It cannot prove convergence when they do approach zero.

---

# 4. Geometric Series

General form:

$$
\sum_{n=0}^{\infty}ar^n
$$

Where:

- $a$: first term
- $r$: common ratio
- $n$: term index

The finite geometric sum is:

$$
S_N=a\frac{1-r^{N+1}}{1-r}
$$

For $|r|<1$:

$$
r^{N+1}\to0
$$

Therefore:

$$
\boxed{S=\frac{a}{1-r}}
$$

## Convergence condition

| Common ratio | Result |
|---|---|
| $|r|<1$ | Converges |
| $|r|\geq1$ | Diverges |

## Example 2

Evaluate:

$$
1+\frac13+\frac19+\frac1{27}+\cdots
$$

Here:

$$
a=1,\quad r=\frac13
$$

Since:

$$
|r|<1
$$

It converges.

$$
S=\frac{1}{1-\frac13}
=\frac32
$$

Answer:

$$
\boxed{1.5}
$$

## Quant finance connection

Geometric series can appear in repeated discounting and perpetuity calculations.

For example, a constant cash flow $C$, discounted at rate $r$:

$$
PV=\frac{C}{1+r}+\frac{C}{(1+r)^2}+\cdots
$$

For $r>0$:

$$
PV=\frac{C}{r}
$$

This is the mathematical foundation of a level perpetuity under the stated assumptions.

---

# 5. P-Series Test

General form:

$$
\sum_{n=1}^{\infty}\frac1{n^p}
$$

The p-series test:

$$
\boxed{
\begin{cases}
p>1 & \text{Converges}\\
p\leq1 & \text{Diverges}
\end{cases}
}
$$

## Examples

### Example A

$$
\sum_{n=1}^{\infty}\frac1{n^2}
$$

Here:

$$
p=2>1
$$

Therefore, it converges.

### Example B

$$
\sum_{n=1}^{\infty}\frac1{n^{0.5}}
$$

Here:

$$
p=0.5\leq1
$$

Therefore, it diverges.

### Example C

$$
\sum_{n=1}^{\infty}\frac1n
$$

Here:

$$
p=1
$$

Therefore, it diverges.

## Quick memory rule

- $p>1$: Converges.
- $p\leq1$: Diverges.

**Hinglish:**  
Power 1 se bada hai toh series converge karegi. Power 1 ya usse chhota hai toh diverge karegi.

---

# 6. Integral Test

The Integral Test connects an infinite series to an improper integral.

Suppose:

$$
\sum_{n=1}^{\infty}a_n
$$

and let:

$$
f(n)=a_n
$$

The test applies when $f(x)$ is:

1. Positive.
2. Continuous.
3. Decreasing (at least eventually).

Then:

$$
\sum_{n=1}^{\infty}a_n
$$

and:

$$
\int_1^\infty f(x)\,dx
$$

either both converge or both diverge.

**Important:** Their numerical values are not necessarily equal.

## Example 3: Harmonic series

$$
\sum_{n=1}^{\infty}\frac1n
$$

Corresponding integral:

$$
\int_1^\infty\frac1x\,dx
$$

Integrate:

$$
=\lim_{b\to\infty}[\ln x]_1^b
$$

$$
=\lim_{b\to\infty}\ln b
$$

$$
=\infty
$$

Therefore:

$$
\boxed{\sum_{n=1}^{\infty}\frac1n
\text{ diverges}}
$$

## Example 4: p-series with p = 2

$$
\sum_{n=1}^{\infty}\frac1{n^2}
$$

Integral:

$$
\int_1^\infty\frac1{x^2}\,dx
$$

Rewrite:

$$
=\int_1^\infty x^{-2}\,dx
$$

Integrate:

$$
=\lim_{b\to\infty}
\left[-\frac1x\right]_1^b
$$

$$
=\lim_{b\to\infty}
\left(1-\frac1b\right)
$$

$$
=1
$$

The integral is finite, so the series converges.

However:

$$
\sum_{n=1}^{\infty}\frac1{n^2}
=\frac{\pi^2}{6}
$$

The integral value is 1, whereas the series value is approximately 1.644934.

**Remember:** Integral Test establishes convergence or divergence, not equality of values.

---

# 7. Numerical Integration and Validation

In quantitative research, analytical integration is not always possible.

We often use numerical integration.

## 7.1 Midpoint Rule

Divide the integration interval into $N$ equal subintervals.

$$
\Delta x=\frac{b-a}{N}
$$

The midpoint of interval $i$:

$$
x_i^*=a+\left(i+\frac12\right)\Delta x
$$

Approximation:

$$
\boxed{
\int_a^b f(x)\,dx
\approx
\Delta x\sum_{i=0}^{N-1}f(x_i^*)
}
$$

## Python implementation from scratch

```python
a = 1
b = 100
N = 10000

dx = (b - a) / N

total_area = 0

for i in range(N):

    midpoint = a + (i + 0.5) * dx

    height = 1 / (midpoint ** 2)

    rectangle_area = height * dx

    total_area += rectangle_area

print(total_area)
```

Output approximately:

```text
0.9899918328
```

The exact integral over the finite interval is:

$$
\int_1^{100}\frac1{x^2}\,dx=0.99
$$

The difference is the numerical quadrature error.

But remember:

$$
\int_1^\infty\frac1{x^2}\,dx=1
$$

The difference between 0.99 and 1 is the omitted tail from 100 to infinity.

## 7.2 SciPy validation

```python
from scipy.integrate import quad

result, error = quad(
    lambda x: 1 / x**2,
    1,
    float("inf")
)

print("Result:", result)
print("Estimated numerical error:", error)
```

Expected output approximately:

```text
Result: 1.0
Estimated numerical error: 1.11e-14
```

The error returned by `quad` is an estimated numerical integration error, not a universal guarantee.

## Three different concepts

| Concept | Meaning |
|---|---|
| Mathematical convergence | Does the infinite integral or series have a finite value? |
| Numerical integration error | How far is the numerical quadrature from the finite integral? |
| Truncation error | What is lost by stopping an infinite range at a finite endpoint? |

These distinctions are important in financial modelling.

---

# 8. Absolute and Conditional Convergence

Consider:

$$
\sum_{n=1}^{\infty}a_n
$$

## 8.1 Absolute convergence

If:

$$
\sum_{n=1}^{\infty}|a_n|
$$

converges, then the original series converges absolutely.

## 8.2 Conditional convergence

If:

$$
\sum_{n=1}^{\infty}a_n
$$

converges, but:

$$
\sum_{n=1}^{\infty}|a_n|
$$

diverges, then it converges conditionally.

## Example 5: Alternating Harmonic Series

$$
1-\frac12+\frac13-\frac14+\cdots
$$

Mathematically:

$$
\sum_{n=1}^{\infty}\frac{(-1)^{n+1}}n
$$

This converges by the Alternating Series Test.

But taking absolute values:

$$
\sum_{n=1}^{\infty}\frac1n
$$

This is the harmonic series, which diverges.

Therefore:

$$
\boxed{\text{Conditionally convergent}}
$$

## Example 6: Alternating p-series

$$
\sum_{n=1}^{\infty}\frac{(-1)^{n+1}}{n^2}
$$

Absolute series:

$$
\sum_{n=1}^{\infty}\frac1{n^2}
$$

Since $p=2>1$, it converges.

Therefore, the original series is absolutely convergent.

## Comparison

| Type | Original series | Absolute series |
|---|---|---|
| Absolute convergence | Converges | Converges |
| Conditional convergence | Converges | Diverges |
| Divergence | Diverges | Not applicable as a classification rule |

Important theorem:

$$
\boxed{\text{Absolute convergence implies convergence}}
$$

But conditional convergence does not imply absolute convergence.

---

# 9. Alternating Series Test

An alternating series has signs that switch between positive and negative terms.

General form:

$$
\sum_{n=1}^{\infty}(-1)^{n+1}b_n
$$

It converges if:

1. $b_n\geq0$.
2. $b_n$ is eventually decreasing.
3. $\lim_{n\to\infty}b_n=0$.

## Example 7

$$
1-\frac12+\frac13-\frac14+\cdots
$$

Here:

$$
b_n=\frac1n
$$

Check:

- **Positive:** Yes.
- **Decreasing:** Yes.
- **Limit:** Zero.

Therefore, the series converges.

Its sum is:

$$
\ln 2
$$

approximately 0.693147.

## Error bound

For an alternating series satisfying the test conditions, the absolute error after $N$ terms is at most the magnitude of the next omitted term:

$$
|R_N|\leq b_{N+1}
$$

This gives a useful numerical error bound.

---

# 10. Comparison Tests

Comparison tests help determine convergence when a series resembles a known series.

## 10.1 Direct Comparison Test

For nonnegative terms:

If:

$$
0\leq a_n\leq b_n
$$

and:

$$
\sum b_n
$$

converges, then:

$$
\sum a_n
$$

also converges.

If:

$$
0\leq b_n\leq a_n
$$

and:

$$
\sum b_n
$$

diverges, then:

$$
\sum a_n
$$

also diverges.

## Example 8

$$
\sum_{n=1}^{\infty}\frac1{n^2+1}
$$

For positive $n$:

$$
n^2+1>n^2
$$

Therefore:

$$
\frac1{n^2+1}<\frac1{n^2}
$$

Since:

$$
\sum\frac1{n^2}
$$

converges, the original series also converges.

## 10.2 Limit Comparison Test

For positive terms $a_n,b_n$, calculate:

$$
L=\lim_{n\to\infty}\frac{a_n}{b_n}
$$

If:

$$
0<L<\infty
$$

then both series have the same convergence behaviour.

## Example 9

$$
\sum_{n=1}^{\infty}\frac{3n+2}{n^3+1}
$$

Compare with:

$$
b_n=\frac1{n^2}
$$

Calculate:

$$
L=\lim_{n\to\infty}
\frac{(3n+2)/(n^3+1)}{1/n^2}
$$

$$
=\lim_{n\to\infty}
\frac{3n^3+2n^2}{n^3+1}
$$

$$
=3
$$

Since:

$$
0<3<\infty
$$

Both series behave alike.

The comparison series converges because $p=2>1$.

Therefore, the original series converges.

---

# 11. Ratio Test

The Ratio Test is especially useful for factorials and exponential terms.

Given:

$$
\sum_{n=1}^{\infty}a_n
$$

Calculate:

$$
L=\lim_{n\to\infty}
\left|\frac{a_{n+1}}{a_n}\right|
$$

## Interpretation

| $L$ | Result |
|---|---|
| $L < 1$ | Absolutely convergent |
| $L > 1$ | Divergent |
| $L = 1$ | Inconclusive |

## Example 10

$$
\sum_{n=0}^{\infty}\frac{2^n}{n!}
$$

Here:

$$
a_n=\frac{2^n}{n!}
$$

Next term:

$$
a_{n+1}=\frac{2^{n+1}}{(n+1)!}
$$

Ratio:

$$
\frac{2^{n+1}}{(n+1)!}
\times
\frac{n!}{2^n}
$$

Simplify:

$$
=\frac2{n+1}
$$

Taking the limit:

$$
L=\lim_{n\to\infty}\frac2{n+1}=0
$$

Since:

$$
0<1
$$

The series converges absolutely.

In fact, its sum is $e^2$.

## Important warning

When $L=1$, do not conclude convergence or divergence.

For example:

- Harmonic series: divergent.
- p-series with $p=2$: convergent.

The Ratio Test cannot distinguish these cases.

---

# 12. Power Series

A power series is an infinite series involving powers of a variable.

General form:

$$
\boxed{
\sum_{n=0}^{\infty}a_n(x-c)^n
}
$$

Where:

- $a_n$: coefficient.
- $x$: variable.
- $c$: centre.
- $n$: index.

## 12.1 Radius of convergence

A power series converges inside a certain distance from its centre.

That distance is called the radius of convergence $R$.

Typically:

$$
|x-c|<R
$$

Inside this region, the power series converges absolutely.

Outside:

$$
|x-c|>R
$$

It diverges.

At the endpoints:

$$
|x-c|=R
$$

We must test each endpoint separately.

## 12.2 Finding radius using Ratio Test

Consider:

$$
\sum_{n=0}^{\infty}\frac{x^n}{n!}
$$

Let:

$$
a_n=\frac{x^n}{n!}
$$

Ratio:

$$
\left|\frac{x}{n+1}\right|
$$

Taking the limit:

$$
L=0
$$

For every finite $x$, $L<1$.

Therefore, the series converges for every real number.

$$
\boxed{R=\infty}
$$

## 12.3 Endpoint testing examples

| Power series | Radius | Interval of convergence |
|---|---|---|
| $\sum x^n$ | 1 | $(-1,1)$ |
| $\sum x^n/n$ | 1 | $[-1,1)$ |
| $\sum x^n/n^2$ | 1 | $[-1,1]$ |
| $\sum x^n/3^n$ | 3 | $(-3,3)$ |
| $\sum x^n/(2^n n)$ | 2 | $[-2,2)$ |

## Example: Why endpoints matter

Consider:

$$
\sum_{n=1}^{\infty}\frac{x^n}{n}
$$

The Ratio Test gives:

$$
R=1
$$

At $x=1$:

$$
\sum\frac1n
$$

Diverges.

At $x=-1$:

$$
\sum\frac{(-1)^n}{n}
$$

Converges conditionally.

Therefore:

$$
\boxed{[-1,1)}
$$

Never assume that both endpoints behave identically.

---

# 13. Taylor Series

Taylor Series represents a function using an infinite polynomial expansion around a chosen point.

General form:

$$
\boxed{
f(x)=
f(a)+f'(a)(x-a)
+\frac{f''(a)}{2!}(x-a)^2
+\cdots
}
$$

In summation notation:

$$
f(x)=
\sum_{n=0}^{\infty}
\frac{f^{(n)}(a)}{n!}(x-a)^n
$$

This equality is valid where the Taylor Series actually converges to the function.

## Meaning of each term

| Term | Meaning |
|---|---|
| $f(a)$ | Function value at centre |
| $f'(a)$ | Local slope |
| $f''(a)$ | Local curvature |
| $f'''(a)$ | Change in curvature |
| Higher derivatives | Higher-order local behaviour |

## Why higher-order derivatives?

The first derivative captures slope, but a linear approximation cannot fully represent curvature.

The second derivative captures how the slope changes.

Higher-order derivatives provide additional information about local behaviour and can improve approximation accuracy.

**Hinglish:**  
First derivative batata hai function kitni speed se change ho raha hai. Second derivative batata hai slope khud kitni speed se change ho raha hai.

## 13.1 Taylor polynomial vs Taylor series

Taylor polynomial is a finite approximation:

$$
T_n(x)=
\sum_{k=0}^{n}
\frac{f^{(k)}(a)}{k!}(x-a)^k
$$

Taylor series is the infinite expansion:

$$
\sum_{k=0}^{\infty}
\frac{f^{(k)}(a)}{k!}(x-a)^k
$$

Do not confuse them.

---

# 14. Maclaurin Series

Maclaurin Series is a special case of Taylor Series where:

$$
a=0
$$

Therefore:

$$
\boxed{
f(x)=
f(0)+f'(0)x+
\frac{f''(0)}{2!}x^2+\cdots
}
$$

## Example 11: Exponential function

For:

$$
f(x)=e^x
$$

Every derivative is:

$$
f^{(n)}(x)=e^x
$$

At zero:

$$
f^{(n)}(0)=1
$$

Therefore:

$$
\boxed{
e^x=1+x+\frac{x^2}{2!}
+\frac{x^3}{3!}+\cdots
}
$$

This converges for all finite real $x$.

## Example 12: Sine function

$$
f(x)=\sin x
$$

Derivatives:

$$
f'(x)=\cos x
$$

$$
f''(x)=-\sin x
$$

$$
f'''(x)=-\cos x
$$

At zero:

$$
f(0)=0,\quad f'(0)=1
$$

$$
f''(0)=0,\quad f'''(0)=-1
$$

Therefore:

$$
\sin x=x-\frac{x^3}{3!}
+\frac{x^5}{5!}-\cdots
$$

## Example 13: Cosine function

$$
\cos x=1-\frac{x^2}{2!}
+\frac{x^4}{4!}-\cdots
$$

## Example 14: Natural logarithm

For $a=1$:

$$
\boxed{
\ln x=(x-1)-\frac{(x-1)^2}{2}
+\frac{(x-1)^3}{3}-\cdots
}
$$

This series converges for:

$$
0<x\leq2
$$

The endpoint $x=2$ converges conditionally; $x=0$ diverges.

---

# 15. Taylor Approximation and Error

Taylor approximations use a finite number of terms.

The remainder is:

$$
\boxed{
R_n(x)=f(x)-T_n(x)
}
$$

Absolute error:

$$
\boxed{
|R_n(x)|=|f(x)-T_n(x)|
}
$$

The remainder measures the part of the function not captured by the finite polynomial.

## Lagrange remainder

Under suitable differentiability conditions:

$$
R_n(x)=
\frac{f^{(n+1)}(\xi)}{(n+1)!}
(x-a)^{n+1}
$$

where $\xi$ lies between $a$ and $x$.

This formula helps us establish an error bound.

## Example 15: Approximate $e^{0.1}$

Actual value:

$$
e^{0.1}=1.105170918
$$

Maclaurin expansion:

$$
e^x=1+x+\frac{x^2}{2!}
+\frac{x^3}{3!}+\cdots
$$

**First-degree approximation:**

$$
T_1=1+0.1=1.1
$$

**Second-degree approximation:**

$$
T_2=1+0.1+\frac{0.1^2}{2}=1.105
$$

**Third-degree approximation:**

$$
T_3=1.105+\frac{0.1^3}{6}=1.105166667
$$

**Fourth-degree approximation:**

$$
T_4=1.105166667+\frac{0.1^4}{24}=1.105170833
$$

| Approximation | Value | Absolute error |
|---|---|---|
| $T_1$ | 1.100000000 | 0.005170918 |
| $T_2$ | 1.105000000 | 0.000170918 |
| $T_3$ | 1.105166667 | 0.000004251 |
| $T_4$ | 1.105170833 | 0.000000085 |

In this example, adding terms improves accuracy.

**Important:** More terms do not guarantee lower error for every function and every input. Convergence must be checked.

---

# 16. Python Implementation of Taylor Series

## 16.1 From scratch

Approximate:

$$
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}
$$

using a finite number of terms.

```python
x = 0.1
N = 5

total = 0.0
factorial = 1

for n in range(N):

    if n > 0:
        factorial = factorial * n

    term = (x ** n) / factorial

    total = total + term

print("Taylor approximation:", total)
```

Output:

```text
Taylor approximation: 1.1051708333333332
```

### Understand the code

- `N = 5`: calculate five terms.
- `range(N)`: generates 0, 1, 2, 3, 4.
- `factorial`: maintains the factorial.
- `term`: calculates each Taylor term.
- `total`: accumulates the partial sum.

**Hinglish:**  
Har iteration mein ek naya term calculate hota hai aur total mein add hota hai. `range(5)` ka matlab 5 terms, zero se start karke.

## 16.2 Validate with Python's math library

```python
import math

x = 0.1

actual = math.exp(x)

print("Actual value:", actual)
print("Taylor approximation:", total)

absolute_error = abs(actual - total)

print("Absolute error:", absolute_error)
```

Expected output:

```text
Actual value: 1.1051709180756477
Taylor approximation: 1.1051708333333332
Absolute error: 8.474231e-08
```

## 16.3 Complexity

For $N$ terms:

- **Time complexity:** $O(N)$.
- **Additional space complexity:** $O(1)$.

The implementation stores only the current factorial, term, and total.

### Pitfalls

- Finite truncation error.
- Floating-point precision.
- Factorial overflow for sufficiently large inputs and term counts.
- Numerical instability in some alternative series formulations.
- Convergence may depend on the input value.
- Accuracy at one input does not guarantee accuracy across the full input range.

---

# 17. Quant Finance Application: Delta-Gamma Approximation

Taylor expansion is particularly useful in option pricing.

Let:

$$
V=V(S)
$$

where:

- $V$: option value.
- $S$: underlying asset price.

Expand around current underlying price $S$:

$$
V(S+\Delta S)
$$

Using a second-order Taylor approximation:

$$
V(S+\Delta S)\approx
V(S)+
\frac{\partial V}{\partial S}\Delta S+
\frac12\frac{\partial^2V}{\partial S^2}(\Delta S)^2
$$

Subtract the original option value:

$$
\boxed{
\Delta V\approx
\Delta\,\Delta S+
\frac12\Gamma(\Delta S)^2
}
$$

Where:

$$
\Delta=\frac{\partial V}{\partial S}
$$

$$
\Gamma=\frac{\partial^2V}{\partial S^2}
$$

## Interpretation

- **Delta:** First-order sensitivity of option price to underlying price.
- **Gamma:** Rate of change of Delta with respect to underlying price.

Gamma captures the curvature of the option price relationship.

## Example 16

Suppose:

- $\text{Delta} = 0.50$
- $\text{Gamma} = 0.02$
- $\text{Underlying price change} = +10$

Delta effect:

$$
0.50\times10=5
$$

Gamma effect:

$$
\frac12\times0.02\times10^2=1
$$

Total:

$$
\boxed{\Delta V\approx6}
$$

The estimated option price change is +6.

## Limitations

- This is a local approximation.
- It assumes other pricing inputs remain fixed, such as volatility and time to expiry.

For larger price movements:

- Higher-order terms may become material.
- Volatility may change.
- Time decay may matter.
- Actual option price movement may differ from the approximation.

---

# 18. Quant Finance Application: Logarithmic Approximation

Another useful Maclaurin expansion is:

$$
\ln(1+x)
=x-\frac{x^2}{2}
+\frac{x^3}{3}
-\frac{x^4}{4}+\cdots
$$

For small $x$:

$$
\ln(1+x)\approx x-\frac{x^2}{2}
$$

This is useful when studying simple returns and log returns.

If simple return is:

$$
R=\frac{P_t-P_{t-1}}{P_{t-1}}
$$

Then log return:

$$
r=\ln(1+R)
$$

For small returns:

$$
r\approx R-\frac{R^2}{2}
$$

This approximation helps connect simple and continuously compounded returns.

**Practical warning:** The approximation becomes less accurate for large absolute returns. Validate it over the return range relevant to your dataset.

---

# 19. Choosing the Correct Convergence Test

| Series structure | Useful test |
|---|---|
| $\frac1{n^p}$ | p-series |
| $ar^n$ | Geometric series |
| Factorials | Ratio Test |
| Exponential terms | Ratio Test |
| Positive decreasing function | Integral Test |
| Alternating signs | Alternating Series Test |
| Similar to known series | Comparison Test |
| Ratio limit exists | Ratio Test |
| Power series | Ratio Test + endpoint tests |

A good researcher does not blindly apply one test to every series.

First inspect the structure.

---

# 20. Common Mistakes

1. Assuming $a_n\to0$ guarantees series convergence.
2. Confusing a sequence with a series.
3. Forgetting that $p = 1$ diverges.
4. Treating conditional convergence as absolute convergence.
5. Forgetting to test power-series endpoints.
6. Assuming Ratio Test $L=1$ means convergence.
7. Assuming Integral Test gives the exact sum of a series.
8. Confusing numerical integration error with truncation error.
9. Assuming more Taylor terms always reduce error.
10. Assuming every infinitely differentiable function equals its Taylor Series.
11. Confusing Taylor polynomial with Taylor Series.
12. Confusing signed remainder with absolute error.
13. Using Delta-Gamma approximation without considering its local nature.

---

# 21. Interview Preparation — Key Questions

These are the questions covered in your interview practice.

**Q1. What is the difference between Taylor and Maclaurin Series?**  
**Key answer:** Maclaurin is a special case of Taylor Series with expansion centre $a=0$.

**Q2. Why do we use higher-order derivatives?**  
**Key answer:** Higher-order derivatives capture additional local behaviour. The second derivative describes curvature by measuring how the slope changes.

**Q3. What is Taylor remainder?**  
**Key answer:** The signed difference between the original function and its Taylor polynomial.

$$
R_n(x)=f(x)-T_n(x)
$$

**Q4. Does an infinite Taylor Series automatically converge to the original function?**  
**Key answer:** No. Convergence of the series and equality of its sum to the original function are separate requirements.

**Q5. How does Taylor Series connect to option pricing?**  
**Key answer:** Delta-Gamma approximation is a second-order Taylor approximation of option value with respect to the underlying asset price.

## Additional interview topics to revise

- Explain the p-series test.
- Why is the harmonic series divergent?
- Difference between absolute and conditional convergence.
- Explain the Ratio Test when $L=1$.
- Why are endpoints tested separately in power series?
- Difference between quadrature error and truncation error.
- How would you control Taylor approximation error in an option pricing model?

---

# 22. Cheat Sheet — Formulas to Memorize

### Series

$$
S_N=\sum_{n=1}^{N}a_n
$$

$$
\lim_{N\to\infty}S_N=S
$$

### Geometric series

$$
\sum_{n=0}^{\infty}ar^n=\frac{a}{1-r}
$$

Condition:

$$
|r|<1
$$

### p-series

$$
\sum_{n=1}^{\infty}\frac1{n^p}
$$

Converges if $p>1$.

### Ratio Test

$$
L=\lim_{n\to\infty}
\left|\frac{a_{n+1}}{a_n}\right|
$$

- $L<1$: Absolute convergence.
- $L>1$: Divergence.
- $L=1$: Inconclusive.

### Taylor Series

$$
f(x)=
\sum_{n=0}^{\infty}
\frac{f^{(n)}(a)}{n!}(x-a)^n
$$

### Maclaurin Series

$$
f(x)=
\sum_{n=0}^{\infty}
\frac{f^{(n)}(0)}{n!}x^n
$$

### Taylor remainder

$$
R_n(x)=f(x)-T_n(x)
$$

### Delta-Gamma approximation

$$
\Delta V\approx
\Delta\,\Delta S+
\frac12\Gamma(\Delta S)^2
$$

---

# 23. Three-Line Hinglish Revision

1. Series mein individual terms nahi, unka running total check karte hain; p-series mein $p > 1$ converge karta hai.
2. Taylor Series derivatives se function ko locally approximate karti hai; Maclaurin mein centre zero hota hai.
3. Quant finance mein Delta first-order effect, Gamma curvature effect aur Taylor remainder approximation error represent karta hai.
Calculus_II_Lesson_4_Series_and_Convergence.md
Displaying Calculus_II_Lesson_4_Series_and_Convergence.md.