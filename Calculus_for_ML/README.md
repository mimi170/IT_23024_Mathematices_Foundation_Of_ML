# Lecture 17: Calculus

## Topics Covered
1. Calculus Definition
2. Limit
3. Continuity
4. Derivatives
5. Left-Hand Limit (LHL)
6. Right-Hand Limit (RHL)
7. Key Differentiation Rules
8. Sum Rule
9. Constant Multiplication Rule
10. Product Rule
11. Quotient Rule
12. Applications of Derivatives
13. Finding Slope and Tangent
14. Optimization

---

## 1. Calculus Definition

Calculus is a branch of mathematics that deals with continuous change and accumulation.

It has two main branches:
- Differential Calculus
- Integral Calculus

## 2. Limit

A limit describes the value that a function approaches as the input approaches a particular value.

**Formula:**

$$\lim_{x\to a}f(x)=L$$

**Example:**

$$\lim_{x\to 2}(x+3)=5$$

## 3. Left-Hand Limit (LHL)

The Left-Hand Limit is the value a function approaches when x approaches a point from the left side.

$$\lim_{x\to a^-}f(x)$$

Example:

$$\lim_{x\to 2^-}(x+1)=3$$

## 4. Right-Hand Limit (RHL)

The Right-Hand Limit is the value a function approaches when x approaches a point from the right side.

$$\lim_{x\to a^+}f(x)$$

Example:

$$\lim_{x\to 2^+}(x+1)=3$$

**Condition for Limit Existence:**

$$LHL=RHL$$

If LHL and RHL are not equal, the two-sided limit does not exist.

## 5. Continuity

A function is continuous at x = a if:

1. f(a) is defined.
2. The limit exists.
3. The limit equals the function value.

$$\lim_{x\to a}f(x)=f(a)$$

Example:

$$f(x)=x^2$$

At x = 2:

$$\lim_{x\to 2}x^2=4=f(2)$$

Therefore, the function is continuous at x = 2.

## 6. Derivative

A derivative measures the instantaneous rate of change of a function. It also represents the slope of the tangent line.

**Definition:**

$$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$$

Example:

$$f(x)=x^2$$

$$f'(x)=2x$$

## 7. Key Differentiation Rules

### Power Rule

$$\frac{d}{dx}(x^n)=nx^{n-1}$$

Example:

$$\frac{d}{dx}(x^4)=4x^3$$

### Constant Rule

$$\frac{d}{dx}(c)=0$$

Example:

$$\frac{d}{dx}(7)=0$$

### Sum Rule

$$\frac{d}{dx}[f(x)+g(x)]=f'(x)+g'(x)$$

Example:

$$\frac{d}{dx}(x^3+x^2)=3x^2+2x$$

### Difference Rule

$$\frac{d}{dx}[f(x)-g(x)]=f'(x)-g'(x)$$

### Constant Multiplication Rule

$$\frac{d}{dx}[cf(x)]=cf'(x)$$

Example:

$$\frac{d}{dx}(5x^3)=15x^2$$

### Product Rule

$$\frac{d}{dx}(uv)=u'v+uv'$$

Example:

$$y=x^2(x+1)$$

$$y'=2x(x+1)+x^2$$

$$y'=3x^2+2x$$

### Quotient Rule

$$\frac{d}{dx}\left(\frac{u}{v}\right)=\frac{vu'-uv'}{v^2}$$

Where v ≠ 0.

## 8. Applications of Derivatives

Derivatives are used in:
- Finding velocity and acceleration.
- Finding slopes of curves.
- Finding tangent and normal lines.
- Finding maximum and minimum values.
- Solving optimization problems.

## 9. Finding Slope and Tangent

The slope of the tangent line at x = a is:

$$m=f'(a)$$

The tangent line equation is:

$$y-f(a)=f'(a)(x-a)$$

**Example:**

Find the slope and tangent line of:

$$f(x)=x^2+1$$

At x = 2:

$$f'(x)=2x$$

$$m=f'(2)=4$$

$$f(2)=5$$

Tangent equation:

$$y-5=4(x-2)$$

Final Answer:

$$\boxed{y=4x-3}$$

## 10. Optimization

Optimization means finding the maximum or minimum value of a function.

**Steps:**
1. Identify the objective function.
2. Differentiate the function.
3. Set the derivative equal to zero.
4. Find the critical points.
5. Apply the second derivative test.
6. Determine maximum or minimum values.

**Second Derivative Test:**

- If f''(x) > 0, the point is a local minimum.
- If f''(x) < 0, the point is a local maximum.

**Example:**

Find the minimum value of:

$$f(x)=x^2-6x+11$$

First derivative:

$$f'(x)=2x-6$$

Set equal to zero:

$$2x-6=0$$

$$x=3$$

Second derivative:

$$f''(x)=2$$

Since 2 > 0, it is a minimum point.

Minimum value:

$$f(3)=9-18+11=2$$

**Final Answer:** Minimum value = 2 at x = 3.

---

## 11. Practice Questions

1. Evaluate: $$\lim_{x\to 3}(2x+1)$$
2. Explain Left-Hand Limit and Right-Hand Limit.
3. Define continuity.
4. Differentiate: $$y=5x^4-3x^2+7$$
5. Apply the Product Rule: $$y=(x^2+1)(x^3-2)$$
6. Apply the Quotient Rule: $$y=\frac{x+1}{x^2+1}$$
7. Find the slope of: $$y=x^3-2x$$ at x = 2.
8. Find the tangent line of: $$y=x^2$$ at x = 1.
9. Find the minimum value of: $$f(x)=x^2-8x+20$$

---

## Learning Outcomes

After completing this lecture, I learned:

- The basic concepts of Calculus.
- How to calculate limits and understand continuity.
- The concept of derivatives and their applications.
- Different differentiation rules.
- How to find the slope and tangent equation.
- How to solve basic optimization problems.

# Lecture 18: Chain Rule and Its Applications

## 1. Introduction to Chain Rule

The Chain Rule is a differentiation technique used to find the derivative of a composite function (a function inside another function).

When one function is inside another function, we use the Chain Rule to differentiate it.

### General Formula

If,

$$
y=f(g(x))
$$

Then,

$$
\boxed{\frac{dy}{dx}=f'(g(x))\times g'(x)}
$$

Another way to express the Chain Rule is:

$$
\boxed{\frac{dy}{dx}=\frac{dy}{du}\times\frac{du}{dx}}
$$

**Concept:** Differentiate the outer function first, keeping the inner function unchanged. Then multiply by the derivative of the inner function.

---

## 2. Basic Concept of Chain Rule

Example:

$$
y=(3x+2)^4
$$

Step 1: Identify the inner function.

$$
u=3x+2
$$

Step 2: Differentiate the outer function.

$$
\frac{dy}{du}=4u^3
$$

Step 3: Differentiate the inner function.

$$
\frac{du}{dx}=3
$$

Step 4: Apply Chain Rule.

$$
\frac{dy}{dx}=\frac{dy}{du}\times\frac{du}{dx}
$$

$$
=4u^3\times3
$$

$$
=12u^3
$$

Substituting $u=3x+2$:

$$
\boxed{\frac{dy}{dx}=12(3x+2)^3}
$$

---

## 3. Important Chain Rule Formula

If,

$$
y=[f(x)]^n
$$

Then,

$$
\boxed{\frac{dy}{dx}=n[f(x)]^{n-1}\times f'(x)}
$$

The Chain Rule combines the Power Rule with the derivative of the inner function.

---

## 4. Solved Examples

### Example 1: Power Function

Find the derivative:

$$
y=(x^2+3)^5
$$

Solution:

Let,

$$
u=x^2+3
$$

Then,

$$
y=u^5
$$

Differentiating,

$$
\frac{dy}{du}=5u^4
$$

And,

$$
\frac{du}{dx}=2x
$$

Using Chain Rule,

$$
\frac{dy}{dx}=5u^4\times2x
$$

Therefore,

$$
\boxed{\frac{dy}{dx}=10x(x^2+3)^4}
$$

### Example 2: Trigonometric Function

Find the derivative:

$$
y=\sin(3x)
$$

Solution:

Let,

$$
u=3x
$$

We know,

$$
\frac{d}{du}(\sin u)=\cos u
$$

And,

$$
\frac{du}{dx}=3
$$

Therefore,

$$
\frac{dy}{dx}=\cos(3x)\times3
$$

$$
\boxed{\frac{dy}{dx}=3\cos(3x)}
$$

### Example 3: Exponential Function

Find the derivative:

$$
y=e^{x^2}
$$

Solution:

Let,

$$
u=x^2
$$

We know,

$$
\frac{d}{du}(e^u)=e^u
$$

And,

$$
\frac{du}{dx}=2x
$$

Using Chain Rule,

$$
\frac{dy}{dx}=e^{x^2}\times2x
$$

$$
\boxed{\frac{dy}{dx}=2xe^{x^2}}
$$

### Example 4: Logarithmic Function

Find the derivative:

$$
y=\ln(2x+5)
$$

Solution:

Let,

$$
u=2x+5
$$

We know,

$$
\frac{d}{du}(\ln u)=\frac{1}{u}
$$

And,

$$
\frac{du}{dx}=2
$$

Therefore,

$$
\frac{dy}{dx}=\frac{1}{2x+5}\times2
$$

$$
\boxed{\frac{dy}{dx}=\frac{2}{2x+5}}
$$

### Example 5: Square Root Function

Find the derivative:

$$
y=\sqrt{5x+1}
$$

First, convert the square root into power form:

$$
y=(5x+1)^{1/2}
$$

Using Chain Rule,

$$
\frac{dy}{dx}=\frac{1}{2}(5x+1)^{-1/2}\times5
$$

Therefore,

$$
\boxed{\frac{dy}{dx}=\frac{5}{2\sqrt{5x+1}}}
$$

---

## 5. Chain Rule with Product Rule

Sometimes we need both Product Rule and Chain Rule to differentiate a function.

Product Rule Formula:

$$
(uv)'=u'v+uv'
$$

Example:

$$
y=x^2(3x+1)^4
$$

Let,

$$
u=x^2,\quad v=(3x+1)^4
$$

Then,

$$
u'=2x
$$

Using Chain Rule,

$$
v'=4(3x+1)^3\times3
$$

$$
v'=12(3x+1)^3
$$

Applying Product Rule,

$$
\frac{dy}{dx}=2x(3x+1)^4+12x^2(3x+1)^3
$$

Taking common terms,

$$
\boxed{\frac{dy}{dx}=2x(3x+1)^3(9x+1)}
$$

---

## 6. Important Chain Rule Formulas

| Function | Derivative |
|---|---|
| $[f(x)]^n$ | $nf(x)^{n-1}f'(x)$ |
| $\sin(f(x))$ | $\cos(f(x))f'(x)$ |
| $\cos(f(x))$ | $-\sin(f(x))f'(x)$ |
| $\tan(f(x))$ | $\sec^2(f(x))f'(x)$ |
| $e^{f(x)}$ | $e^{f(x)}f'(x)$ |
| $\ln(f(x))$ | $\frac{f'(x)}{f(x)}$ |
| $\sqrt{f(x)}$ | $\frac{f'(x)}{2\sqrt{f(x)}}$ |

---

# 7. Applications of Chain Rule

Chain Rule is widely used in Mathematics, Physics, Economics, Machine Learning and Artificial Intelligence.

## Application 1: Physics – Velocity and Acceleration

In Physics, Chain Rule helps calculate the rate of change of position, velocity and acceleration.

Suppose the position of an object is:

$$
s(t)=(2t+1)^3
$$

Where:
- $s$ = Position
- $t$ = Time

### Step 1: Find Velocity

Velocity is the derivative of position with respect to time.

$$
v(t)=\frac{ds}{dt}
$$

Using Chain Rule,

$$
v(t)=3(2t+1)^2\times2
$$

$$
\boxed{v(t)=6(2t+1)^2}
$$

### Step 2: Find Acceleration

Acceleration is the derivative of velocity with respect to time.

$$
a(t)=\frac{dv}{dt}
$$

$$
a(t)=6\times2(2t+1)\times2
$$

$$
\boxed{a(t)=24(2t+1)}
$$

**Conclusion:** Chain Rule helps calculate velocity and acceleration when position is expressed as a composite function.

## Application 2: Machine Learning – Backpropagation

Chain Rule is one of the most important mathematical concepts in Machine Learning and Neural Networks.

It is used in Backpropagation to calculate gradients and update model parameters.

Suppose,

$$
\hat{y}=wx+b
$$

Where:
- $x$ = Input
- $w$ = Weight
- $b$ = Bias
- $\hat{y}$ = Predicted Output

For a single data point, the squared error loss is:

$$
L=(\hat{y}-y)^2
$$

Where $y$ is the actual output.

### Step 1: Differentiate Loss with Respect to Prediction

$$
\frac{dL}{d\hat{y}}=2(\hat{y}-y)
$$

### Step 2: Differentiate Prediction with Respect to Weight

$$
\frac{d\hat{y}}{dw}=x
$$

### Step 3: Apply Chain Rule

$$
\frac{dL}{dw}=
\frac{dL}{d\hat{y}}\times
\frac{d\hat{y}}{dw}
$$

Therefore,

$$
\boxed{\frac{dL}{dw}=2(\hat{y}-y)x}
$$

Similarly, for bias:

$$
\frac{d\hat{y}}{db}=1
$$

So,

$$
\boxed{\frac{dL}{db}=2(\hat{y}-y)}
$$

**Importance in Machine Learning:**

- Calculates gradients of weights and biases.
- Helps minimize prediction errors.
- Updates model parameters during training.
- Makes neural network learning possible.

Note: This example uses one training data point and squared error without the averaging factor.

## Application 3: Economics – Rate of Change

Suppose profit $P$ depends on production quantity $Q$, and production quantity changes with time $t$.

Then,

$$
P=f(Q),\quad Q=g(t)
$$

Using Chain Rule,

$$
\boxed{\frac{dP}{dt}=
\frac{dP}{dQ}\times\frac{dQ}{dt}}
$$

This formula helps calculate how quickly profit changes over time when production quantity changes.

## Application 4: Neural Networks

In a Neural Network, the output of one layer becomes the input of the next layer.

For example,

$$
z_1=w_1x+b_1
$$

$$
a_1=f(z_1)
$$

$$
z_2=w_2a_1+b_2
$$

$$
a_2=f(z_2)
$$

The final loss depends on the output $a_2$.

To calculate the gradient of loss with respect to an earlier weight, we multiply the derivatives along the dependency path:

$$
\frac{dL}{dw_1}=
\frac{dL}{da_2}
\times
\frac{da_2}{dz_2}
\times
\frac{dz_2}{da_1}
\times
\frac{da_1}{dz_1}
\times
\frac{dz_1}{dw_1}
$$

This is the mathematical foundation of Backpropagation in Deep Learning.

---

## 8. Difference Between Power Rule and Chain Rule

| Power Rule | Chain Rule |
|---|---|
| Used for simple powers of $x$. | Used for composite functions. |
| No inner function is required. | An inner function is present. |
| Example: $y=x^5$ | Example: $y=(2x+1)^5$ |
| Derivative: $5x^4$ | Derivative: $10(2x+1)^4$ |

---

## 9. Common Mistakes

1. Differentiating only the outer function and forgetting the inner derivative.
2. Making mistakes while applying the Power Rule.
3. Forgetting the negative sign in the derivative of cosine.
4. Not substituting the inner function back into the final answer.
5. Confusing Product Rule with Chain Rule.

---

## 10. Practice Questions

Try to solve the following questions using Chain Rule.

**Question 1:**

$$
y=(2x+3)^4
$$

**Answer:**

$$
\boxed{\frac{dy}{dx}=8(2x+3)^3}
$$

**Question 2:**

$$
y=(x^2+1)^3
$$

**Answer:**

$$
\boxed{\frac{dy}{dx}=6x(x^2+1)^2}
$$

**Question 3:**

$$
y=\cos(5x)
$$

**Answer:**

$$
\boxed{\frac{dy}{dx}=-5\sin(5x)}
$$

**Question 4:**

$$
y=e^{4x}
$$

**Answer:**

$$
\boxed{\frac{dy}{dx}=4e^{4x}}
$$

**Question 5:**

$$
y=\ln(x^2+4)
$$

**Answer:**

$$
\boxed{\frac{dy}{dx}=\frac{2x}{x^2+4}}
$$

---

## 11. Summary

- Chain Rule is used to differentiate composite functions.
- It involves an outer function and an inner function.
- First, differentiate the outer function.
- Then multiply by the derivative of the inner function.
- It is widely used in Physics, Economics, Machine Learning and Neural Networks.
- Backpropagation in Deep Learning depends heavily on Chain Rule.

### Most Important Formula

$$
\boxed{\frac{dy}{dx}=
\frac{dy}{du}\times\frac{du}{dx}}
$$

**Remember:** Outer Derivative × Inner Derivative = Chain Rule.

---
# Lecture 19: Integration for Machine Learning

## 1. Introduction to Integration

Integration is one of the fundamental concepts of Calculus. It is the reverse process of differentiation.

Differentiation measures the rate of change of a function, whereas Integration measures the accumulation of quantities over an interval.

### Definition

Integration is a mathematical process used to calculate the area under a curve, accumulated quantities, and the total value of a continuously changing function.

**Example:**

If,

$$
\frac{d}{dx}(x^2)=2x
$$

Then,

$$
\int 2x\,dx=x^2+C
$$

Here, $C$ is the constant of integration.

### Importance of Integration in Machine Learning

Integration is useful in Machine Learning for:

1. Calculating probability distributions.
2. Finding expected values.
3. Understanding continuous probability.
4. Calculating areas under curves.
5. Working with loss functions and mathematical models.
6. Understanding continuous data distributions.

---

## 2. Relationship Between Differentiation and Integration

Differentiation and Integration are inverse mathematical operations.

- Differentiation finds the rate of change.
- Integration finds the accumulated quantity.

**Example:**

Given,

$$
f(x)=x^3
$$

Differentiation:

$$
f'(x)=3x^2
$$

Integration:

$$
\int 3x^2\,dx=x^3+C
$$

Therefore, integration reverses differentiation, up to a constant.

---

## 3. Indefinite Integral

### Definition

An indefinite integral is an integral without upper and lower limits. It represents a family of antiderivatives of a function.

It always includes a constant of integration, $C$.

### General Formula

$$
\boxed{\int f(x)\,dx=F(x)+C}
$$

Where,

$$
F'(x)=f(x)
$$

Here:
- $f(x)$ = Integrand
- $dx$ = Variable of integration
- $F(x)$ = Antiderivative
- $C$ = Constant of integration

### Example 1

Find:

$$
\int 3x^2\,dx
$$

Solution:

Using the Power Rule of Integration,

$$
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C
$$

Therefore,

$$
\int 3x^2\,dx
=3\left(\frac{x^3}{3}\right)+C
$$

$$
\boxed{\int 3x^2\,dx=x^3+C}
$$

### Example 2

Find:

$$
\int 5x^4\,dx
$$

Solution:

$$
=5\left(\frac{x^5}{5}\right)+C
$$

$$
\boxed{=x^5+C}
$$

---

## 4. Definite Integral

### Definition

A definite integral is an integral with a lower limit and an upper limit. It calculates the accumulated value of a function over a specific interval.

### General Formula

$$
\boxed{\int_a^b f(x)\,dx=F(b)-F(a)}
$$

Where:
- $a$ = Lower limit
- $b$ = Upper limit
- $f(x)$ = Integrand
- $F(x)$ = Antiderivative

### Example

Evaluate:

$$
\int_0^2 2x\,dx
$$

Solution:

First, integrate:

$$
\int 2x\,dx=x^2
$$

Now apply the upper and lower limits:

$$
=[x^2]_0^2
$$

$$
=2^2-0^2
$$

$$
=4-0
$$

$$
\boxed{=4}
$$

**Note:** A definite integral gives a numerical value, while an indefinite integral gives a function with a constant of integration.

---

## 5. Riemann Sum

### Definition

A Riemann Sum is a method of approximating the definite integral of a function by dividing the area under a curve into several small rectangles and adding their areas.

As the number of rectangles increases and their widths approach zero, the approximation approaches the exact definite integral, provided the function is integrable.

### General Formula

$$
\boxed{
\sum_{i=1}^{n}f(x_i^*)\Delta x
}
$$

Where:

- $n$ = Number of rectangles
- $f(x_i^*)$ = Function value at a selected point in the interval
- $\Delta x$ = Width of each rectangle
- $x_i^*$ = Sample point in the $i$-th interval

For equal-width rectangles,

$$
\Delta x=\frac{b-a}{n}
$$

### Riemann Sum and Definite Integral

The definite integral can be expressed as the limit of a Riemann Sum:

$$
\boxed{
\int_a^b f(x)\,dx
=
\lim_{n\to\infty}
\sum_{i=1}^{n}f(x_i^*)\Delta x
}
$$

### Example

Approximate the area under the curve:

$$
f(x)=x
$$

Over the interval $[0,2]$, using 2 right-endpoint rectangles.

Step 1: Calculate rectangle width.

$$
\Delta x=\frac{2-0}{2}=1
$$

Step 2: Select right endpoints.

$$
x_1=1,\quad x_2=2
$$

Step 3: Calculate function values.

$$
f(1)=1,\quad f(2)=2
$$

Step 4: Calculate the Riemann Sum.

$$
A\approx f(1)(1)+f(2)(1)
$$

$$
=1+2
$$

$$
\boxed{A\approx3}
$$

The exact area is:

$$
\int_0^2 x\,dx
=
\left[\frac{x^2}{2}\right]_0^2
$$

$$
=\frac{4}{2}-0
$$

$$
\boxed{A=2}
$$

The Riemann Sum gives an approximation. Increasing the number of rectangles makes the approximation more accurate.

---

## 6. Basic Rules of Integration

### Rule 1: Power Rule

If,

$$
n\neq -1
$$

Then,

$$
\boxed{
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C
}
$$

Example:

$$
\int x^3\,dx
$$

$$
\boxed{=\frac{x^4}{4}+C}
$$

### Rule 2: Constant Rule

The integral of a constant is the constant multiplied by the variable.

$$
\boxed{\int k\,dx=kx+C}
$$

Example:

$$
\int 7\,dx
$$

$$
\boxed{=7x+C}
$$

### Rule 3: Constant Multiple Rule

A constant can be taken outside the integral.

$$
\boxed{
\int kf(x)\,dx=k\int f(x)\,dx
}
$$

Example:

$$
\int 4x^2\,dx
$$

$$
=4\int x^2\,dx
$$

$$
\boxed{=\frac{4x^3}{3}+C}
$$

### Rule 4: Sum Rule

The integral of a sum is equal to the sum of the individual integrals.

$$
\boxed{
\int[f(x)+g(x)]\,dx
=
\int f(x)\,dx+\int g(x)\,dx
}
$$

Example:

$$
\int(x^2+3x)\,dx
$$

$$
=\int x^2\,dx+\int 3x\,dx
$$

$$
=\frac{x^3}{3}+\frac{3x^2}{2}+C
$$

### Rule 5: Difference Rule

The integral of a difference is equal to the difference of the individual integrals.

$$
\boxed{
\int[f(x)-g(x)]\,dx
=
\int f(x)\,dx-\int g(x)\,dx
}
$$

Example:

$$
\int(x^3-2x)\,dx
$$

$$
=\frac{x^4}{4}-x^2+C
$$

---

## 7. Properties of Definite Integrals

Definite integrals have several important properties.

### Property 1: Additivity Property

**Definition:** The integral over an interval can be divided into two or more smaller intervals, and the total integral is the sum of the integrals over those intervals.

### Formula

$$
\boxed{
\int_a^b f(x)\,dx
=
\int_a^c f(x)\,dx+
\int_c^b f(x)\,dx
}
$$

Where $a\leq c\leq b$.

### Example

Evaluate:

$$
\int_0^2 x\,dx
$$

Using $c=1$:

$$
=\int_0^1 x\,dx+\int_1^2 x\,dx
$$

First integral:

$$
\int_0^1 x\,dx
=
\left[\frac{x^2}{2}\right]_0^1
=\frac12
$$

Second integral:

$$
\int_1^2 x\,dx
=
\left[\frac{x^2}{2}\right]_1^2
$$

$$
=2-\frac12=\frac32
$$

Therefore,

$$
=\frac12+\frac32
$$

$$
\boxed{=2}
$$

### Property 2: Reversal of Limits

**Definition:** If the upper and lower limits of a definite integral are reversed, the sign of the integral changes.

### Formula

$$
\boxed{
\int_a^b f(x)\,dx
=
-\int_b^a f(x)\,dx
}
$$

### Example

Evaluate:

$$
\int_0^2 x\,dx=2
$$

If we reverse the limits:

$$
\int_2^0 x\,dx
$$

$$
=-\int_0^2 x\,dx
$$

$$
\boxed{=-2}
$$

### Property 3: Zero Width Integral

**Definition:** If the upper and lower limits of a definite integral are equal, the value of the integral is always zero.

### Formula

$$
\boxed{
\int_a^a f(x)\,dx=0
}
$$

### Example

Evaluate:

$$
\int_3^3 x^2\,dx
$$

Since both limits are equal,

$$
\boxed{=0}
$$

---

## 8. Other Important Properties of Definite Integrals

### Property 4: Constant Function

$$
\boxed{
\int_a^b k\,dx=k(b-a)
}
$$

Example:

$$
\int_1^4 3\,dx
=3(4-1)
$$

$$
\boxed{=9}
$$

### Property 5: Integral of a Sum

$$
\boxed{
\int_a^b[f(x)+g(x)]\,dx
=
\int_a^b f(x)\,dx+
\int_a^b g(x)\,dx
}
$$

### Property 6: Constant Multiple

$$
\boxed{
\int_a^b kf(x)\,dx
=
k\int_a^b f(x)\,dx
}
$$

---

## 9. Applications of Integration in Machine Learning

Integration is important in Machine Learning, especially in probability, statistics and continuous mathematical models.

### Application 1: Probability Distribution

For a continuous random variable $X$, the probability density function (PDF) describes the distribution of possible values.

The probability that $X$ lies between $a$ and $b$ is:

$$
\boxed{
P(a\leq X\leq b)=\int_a^b f(x)\,dx
}
$$

Where $f(x)$ is the probability density function.

### Application 2: Expected Value

Integration is used to calculate the expected value (mean) of a continuous random variable.

$$
\boxed{
E[X]=\int_{-\infty}^{\infty}xf(x)\,dx
}
$$

This gives the theoretical average value of a continuous random variable.

### Application 3: Area Under a Curve

Integration calculates the area under a function over a specified interval.

In Machine Learning, the area under a probability density curve represents probability over an interval.

### Application 4: Continuous Probability Models

Many Machine Learning models use continuous probability distributions, such as:

- Normal Distribution
- Exponential Distribution
- Uniform Distribution

Integration helps calculate probabilities and statistical quantities from these distributions.

---

## 10. Difference Between Definite and Indefinite Integral

| Definite Integral | Indefinite Integral |
|---|---|
| Has upper and lower limits. | Has no limits. |
| Produces a numerical value. | Produces a family of functions. |
| Does not require a constant $C$ in the final evaluation. | Includes a constant of integration $C$. |
| Used to calculate accumulated values over an interval. | Used to find antiderivatives. |
| Example: $\int_0^2 2x\,dx=4$ | Example: $\int 2x\,dx=x^2+C$ |

---

## 11. Practice Questions

### Question 1

Evaluate:

$$
\int x^4\,dx
$$

**Answer:**

$$
\boxed{\frac{x^5}{5}+C}
$$

### Question 2

Evaluate:

$$
\int 6x^2\,dx
$$

**Answer:**

$$
\boxed{2x^3+C}
$$

### Question 3

Evaluate:

$$
\int_0^3 2x\,dx
$$

**Answer:**

$$
=[x^2]_0^3
$$

$$
\boxed{=9}
$$

### Question 4

Evaluate:

$$
\int_1^2 4x\,dx
$$

**Answer:**

$$
=[2x^2]_1^2
$$

$$
=8-2
$$

$$
\boxed{=6}
$$

### Question 5

Evaluate:

$$
\int_2^2 (x^2+3)\,dx
$$

**Answer:**

$$
\boxed{=0}
$$

### Question 6

Evaluate using reversal of limits:

$$
\int_3^1 2x\,dx
$$

**Answer:**

$$
=-\int_1^3 2x\,dx
$$

$$
=-[x^2]_1^3
$$

$$
\boxed{=-8}
$$

---

## 12. Summary

- Integration is the reverse process of differentiation.
- Indefinite Integral has no upper or lower limits and includes a constant of integration.
- Definite Integral has upper and lower limits and gives a numerical value.
- Riemann Sum approximates the area under a curve using rectangles.
- The Power Rule is one of the basic rules of integration.
- Additivity Property divides an integral into smaller intervals.
- Reversal of Limits changes the sign of the integral.
- Zero Width Integral always equals zero.
- Integration is used in Machine Learning for probability distributions and expected values.

### Most Important Formulas

**Indefinite Integral:**

$$
\boxed{
\int f(x)\,dx=F(x)+C
}
$$

**Definite Integral:**

$$
\boxed{
\int_a^b f(x)\,dx=F(b)-F(a)
}
$$

**Riemann Sum:**

$$
\boxed{
\int_a^b f(x)\,dx=
\lim_{n\to\infty}
\sum_{i=1}^{n}f(x_i^*)\Delta x
}
$$

**Power Rule:**

$$
\boxed{
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C
}
$$

**Additivity:**

$$
\boxed{
\int_a^b f(x)\,dx=
\int_a^c f(x)\,dx+
\int_c^b f(x)\,dx
}
$$

**Reversal of Limits:**

$$
\boxed{
\int_a^b f(x)\,dx=
-\int_b^a f(x)\,dx
}
$$

**Zero Width Integral:**

$$
\boxed{
\int_a^a f(x)\,dx=0
}
$$

---
# Lecture 20: Partial Derivatives and Gradient

## 1. Introduction

In ordinary calculus, we usually study functions with one independent variable.

However, in Machine Learning, many functions depend on multiple variables, such as weights, biases and input features.

To understand how a function changes with respect to each variable, we use Partial Derivatives.

The Gradient combines all partial derivatives into a single vector.

**Main Topics:**
- Multivariable Functions
- Partial Derivatives
- The Gradient
- Applications in Machine Learning

---

## 2. Multivariable Functions

### Definition

A multivariable function is a function that depends on two or more independent variables.

In ordinary calculus, a function may be written as:

$$
y=f(x)
$$

In multivariable calculus, a function can be written as:

$$
z=f(x,y)
$$

Or,

$$
f(x_1,x_2,x_3,\ldots,x_n)
$$

Where:
- $x,y,z$ = Variables
- $f$ = Function
- $n$ = Number of independent variables

### Example 1

Consider the function:

$$
f(x,y)=x^2+y^2
$$

Here, the function depends on two variables: $x$ and $y$.

If $x=2$ and $y=3$:

$$
f(2,3)=2^2+3^2
$$

$$
=4+9
$$

$$
\boxed{f(2,3)=13}
$$

### Example 2

Consider:

$$
f(x,y,z)=x^2+y^2+z^2
$$

If $x=1$, $y=2$ and $z=3$:

$$
f(1,2,3)=1^2+2^2+3^2
$$

$$
=1+4+9
$$

$$
\boxed{f(1,2,3)=14}
$$

### Importance of Multivariable Functions in Machine Learning

Machine Learning models often depend on multiple parameters and input features.

For example, a linear regression model can be written as:

$$
\hat{y}=w_1x_1+w_2x_2+b
$$

Where:
- $x_1,x_2$ = Input features
- $w_1,w_2$ = Weights
- $b$ = Bias
- $\hat y$ = Predicted output

The model depends on multiple variables. Therefore, multivariable calculus is important in Machine Learning.

---

## 3. Partial Derivatives

### Definition

A Partial Derivative measures how a multivariable function changes with respect to one variable while keeping all other variables constant.

It is represented by the symbol:

$$
\boxed{\frac{\partial f}{\partial x}}
$$

The symbol $\partial$ is called the partial derivative symbol.

### General Formula

For a function:

$$
z=f(x,y)
$$

The partial derivative with respect to $x$ is:

$$
\boxed{\frac{\partial f}{\partial x}}
$$

The partial derivative with respect to $y$ is:

$$
\boxed{\frac{\partial f}{\partial y}}
$$

**Important Rule:**

- When differentiating with respect to $x$, treat $y$ as a constant.
- When differentiating with respect to $y$, treat $x$ as a constant.

### Example 1: Partial Derivative with Respect to x

Given:

$$
f(x,y)=x^2+3xy+y^2
$$

Find:

$$
\frac{\partial f}{\partial x}
$$

Solution:

Treat $y$ as a constant.

$$
\frac{\partial f}{\partial x}
=
\frac{\partial}{\partial x}(x^2+3xy+y^2)
$$

Differentiating each term:

$$
=2x+3y+0
$$

Therefore,

$$
\boxed{\frac{\partial f}{\partial x}=2x+3y}
$$

### Example 2: Partial Derivative with Respect to y

Given:

$$
f(x,y)=x^2+3xy+y^2
$$

Find:

$$
\frac{\partial f}{\partial y}
$$

Solution:

Treat $x$ as a constant.

$$
\frac{\partial f}{\partial y}
=
\frac{\partial}{\partial y}(x^2+3xy+y^2)
$$

Differentiating each term:

$$
=0+3x+2y
$$

Therefore,

$$
\boxed{\frac{\partial f}{\partial y}=3x+2y}
$$

### Example 3: Partial Derivatives of a Three-Variable Function

Given:

$$
f(x,y,z)=x^2+y^2+z^2+xy
$$

Find all partial derivatives.

With respect to $x$:

$$
\boxed{\frac{\partial f}{\partial x}=2x+y}
$$

With respect to $y$:

$$
\boxed{\frac{\partial f}{\partial y}=2y+x}
$$

With respect to $z$:

$$
\boxed{\frac{\partial f}{\partial z}=2z}
$$

---

## 4. Partial Derivatives Using the Limit Definition

The formal definition of a partial derivative with respect to $x$ is:

$$
\boxed{
\frac{\partial f}{\partial x}
=
\lim_{h\to0}
\frac{f(x+h,y)-f(x,y)}{h}
}
$$

Similarly, with respect to $y$:

$$
\boxed{
\frac{\partial f}{\partial y}
=
\lim_{h\to0}
\frac{f(x,y+h)-f(x,y)}{h}
}
$$

These formulas measure the instantaneous rate of change of a function with respect to one variable while the other variable remains fixed.

---

## 5. The Gradient

### Definition

The Gradient is a vector containing all the first-order partial derivatives of a multivariable function.

It shows the direction and rate of the steepest increase of a function.

The Gradient is represented by:

$$
\boxed{\nabla f}
$$

The symbol $\nabla$ is called Nabla or Del.

### General Formula for Two Variables

If,

$$
f(x,y)
$$

Then,

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}
\end{bmatrix}
}
$$

### General Formula for Three Variables

If,

$$
f(x,y,z)
$$

Then,

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}\\
\frac{\partial f}{\partial z}
\end{bmatrix}
}
$$

For $n$ variables:

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x_1}\\
\frac{\partial f}{\partial x_2}\\
\vdots\\
\frac{\partial f}{\partial x_n}
\end{bmatrix}
}
$$

### Example 1: Find the Gradient

Given:

$$
f(x,y)=x^2+y^2
$$

Step 1: Find the partial derivative with respect to $x$.

$$
\frac{\partial f}{\partial x}=2x
$$

Step 2: Find the partial derivative with respect to $y$.

$$
\frac{\partial f}{\partial y}=2y
$$

Step 3: Construct the Gradient.

$$
\nabla f=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
$$

Therefore,

$$
\boxed{
\nabla f=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
}
$$

### Example 2: Gradient at a Specific Point

Given:

$$
f(x,y)=x^2+3xy+y^2
$$

Find the gradient at $(2,1)$.

Step 1: Calculate partial derivatives.

$$
\frac{\partial f}{\partial x}=2x+3y
$$

$$
\frac{\partial f}{\partial y}=3x+2y
$$

Step 2: Substitute $x=2$ and $y=1$.

$$
\frac{\partial f}{\partial x}=2(2)+3(1)=7
$$

$$
\frac{\partial f}{\partial y}=3(2)+2(1)=8
$$

Step 3: Write the gradient vector.

$$
\boxed{
\nabla f(2,1)=
\begin{bmatrix}
7\\
8
\end{bmatrix}
}
$$

This means that at the point $(2,1)$, the direction of the steepest increase is given by the vector $(7,8)$.

---

## 6. Properties and Meaning of the Gradient

The Gradient has some important properties:

1. It is a vector containing partial derivatives.
2. It points in the direction of the steepest increase of a function.
3. Its magnitude represents the maximum rate of increase at a point.
4. The negative gradient points in the direction of the steepest decrease.
5. It is widely used in optimization algorithms.

### Gradient Magnitude

For a function of two variables:

$$
\nabla f=
\begin{bmatrix}
f_x\\
f_y
\end{bmatrix}
$$

Its magnitude is:

$$
\boxed{
|\nabla f|=\sqrt{f_x^2+f_y^2}
}
$$

Example:

If,

$$
\nabla f=
\begin{bmatrix}
3\\
4
\end{bmatrix}
$$

Then,

$$
|\nabla f|=\sqrt{3^2+4^2}
$$

$$
=\sqrt{9+16}
$$

$$
\boxed{|\nabla f|=5}
$$

---

## 7. Applications of Partial Derivatives and Gradient in Machine Learning

### Application 1: Gradient Descent

Gradient Descent is an optimization algorithm used to minimize the loss function of a Machine Learning model.

The algorithm updates model parameters in the opposite direction of the gradient.

### Gradient Descent Formula

$$
\boxed{
\theta_{\text{new}}=
\theta_{\text{old}}-\alpha\nabla J(\theta)
}
$$

Where:

- $\theta$ = Model parameters
- $\alpha$ = Learning rate
- $J(\theta)$ = Loss function
- $\nabla J(\theta)$ = Gradient of the loss function

**Explanation:**

- Calculate the gradient of the loss function.
- Multiply the gradient by the learning rate.
- Subtract the result from the current parameters.
- Repeat the process to minimize the loss.

### Application 2: Linear Regression

A Linear Regression model with two input features is:

$$
\hat y=w_1x_1+w_2x_2+b
$$

The Mean Squared Error for one data point is:

$$
L=(\hat y-y)^2
$$

The loss depends on the weights and bias.

Therefore, we calculate partial derivatives:

$$
\frac{\partial L}{\partial w_1}
=
2(\hat y-y)x_1
$$

$$
\frac{\partial L}{\partial w_2}
=
2(\hat y-y)x_2
$$

$$
\frac{\partial L}{\partial b}
=
2(\hat y-y)
$$

These derivatives help update the weights and bias during training.

### Application 3: Neural Networks

Neural Networks contain multiple weights and biases.

The Gradient calculates how the loss changes when each parameter changes.

Partial derivatives are used in Backpropagation to calculate gradients for different parameters.

This helps neural networks learn by reducing prediction errors.

### Application 4: Optimization

Gradient-based optimization is used to find the minimum or maximum value of a function.

For a differentiable function, a stationary point may satisfy:

$$
\boxed{\nabla f=0}
$$

However, a stationary point can be a local minimum, local maximum or saddle point. Additional analysis is needed to classify it.

---

## 8. Difference Between Ordinary Derivative and Partial Derivative

| Ordinary Derivative | Partial Derivative |
|---|---|
| Used for single-variable functions. | Used for multivariable functions. |
| Uses the symbol $d$. | Uses the symbol $\partial$. |
| Measures change with respect to one variable. | Measures change with respect to one variable while others are fixed. |
| Example: $\frac{dy}{dx}$ | Example: $\frac{\partial f}{\partial x}$ |

---

## 9. Difference Between Partial Derivative and Gradient

| Partial Derivative | Gradient |
|---|---|
| Measures change with respect to one variable. | Combines all first-order partial derivatives. |
| Produces a scalar value. | Produces a vector. |
| Example: $\frac{\partial f}{\partial x}$ | Example: $\nabla f$ |
| Represents a rate of change. | Represents direction and magnitude of steepest increase. |

---

## 10. Practice Questions

### Question 1

Given:

$$
f(x,y)=x^2+y^2
$$

Find:

$$
\frac{\partial f}{\partial x}
$$

**Answer:**

$$
\boxed{2x}
$$

### Question 2

Given:

$$
f(x,y)=3x^2+2xy+y^2
$$

Find:

$$
\frac{\partial f}{\partial y}
$$

**Answer:**

$$
\boxed{2x+2y}
$$

### Question 3

Given:

$$
f(x,y)=x^2+4y^2
$$

Find the Gradient.

**Answer:**

$$
\boxed{
\nabla f=
\begin{bmatrix}
2x\\
8y
\end{bmatrix}
}
$$

### Question 4

Given:

$$
f(x,y)=x^2+y^2
$$

Find the Gradient at $(3,4)$.

**Answer:**

$$
\nabla f=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
$$

$$
\boxed{
\nabla f(3,4)=
\begin{bmatrix}
6\\
8
\end{bmatrix}
}
$$

### Question 5

If,

$$
\nabla f=
\begin{bmatrix}
6\\
8
\end{bmatrix}
$$

Find its magnitude.

**Answer:**

$$
|\nabla f|=\sqrt{6^2+8^2}
$$

$$
=\sqrt{36+64}
$$

$$
\boxed{=10}
$$

---

## 11. Summary

- A Multivariable Function depends on two or more independent variables.
- Partial Derivative measures the rate of change with respect to one variable while keeping other variables constant.
- The Gradient is a vector containing all first-order partial derivatives.
- The Gradient points in the direction of steepest increase.
- The Negative Gradient points in the direction of steepest decrease.
- Gradient Descent uses the gradient to minimize a loss function.
- Partial Derivatives and Gradients are essential in Machine Learning, Deep Learning and Neural Networks.

### Most Important Formulas

**Partial Derivative:**

$$
\boxed{
\frac{\partial f}{\partial x}
}
$$

**Gradient for Two Variables:**

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}
\end{bmatrix}
}
$$

**Gradient Magnitude:**

$$
\boxed{
|\nabla f|=\sqrt{f_x^2+f_y^2}
}
$$

**Gradient Descent:**

$$
\boxed{
\theta_{\text{new}}=
\theta_{\text{old}}-\alpha\nabla J(\theta)
}
$$

---
# Lecture 21: Gradient and Backpropagation Intuition

## 1. Introduction

Gradient and Backpropagation are two fundamental concepts in Machine Learning and Deep Learning.

- Gradient tells us how a function changes when its parameters change.
- Backpropagation calculates gradients of the loss function with respect to neural network parameters.
- These gradients are used by optimization algorithms such as Gradient Descent to update model parameters and reduce errors.

**Main Topics:**
- Gradient Intuition
- Gradient Direction
- Gradient Descent
- Backpropagation Intuition
- Forward Pass and Backward Pass
- Chain Rule in Backpropagation
- Applications in Neural Networks

---

## 2. What is Gradient?

### Definition

A Gradient is a vector containing all first-order partial derivatives of a multivariable function.

It tells us the direction and rate of the steepest increase of a function.

The Gradient is represented by:

$$
\boxed{\nabla f}
$$

For a function of two variables:

$$
f(x,y)
$$

The Gradient is:

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}
\end{bmatrix}
}
$$

### Intuition of Gradient

Imagine standing on a hill.

- The hill represents a mathematical function.
- Your position represents the current values of the variables.
- The Gradient tells you the direction of the steepest uphill movement.
- The magnitude of the Gradient tells you how steep the hill is.

In Machine Learning, the loss function can be imagined as a surface or landscape.

The Gradient tells us how the loss changes when model parameters change.

### Example

Given:

$$
f(x,y)=x^2+y^2
$$

Find the Gradient.

Step 1: Partial derivative with respect to $x$.

$$
\frac{\partial f}{\partial x}=2x
$$

Step 2: Partial derivative with respect to $y$.

$$
\frac{\partial f}{\partial y}=2y
$$

Step 3: Construct the Gradient.

$$
\boxed{
\nabla f=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
}
$$

At the point $(2,3)$:

$$
\nabla f(2,3)=
\begin{bmatrix}
4\\
6
\end{bmatrix}
$$

Therefore,

$$
\boxed{
\nabla f(2,3)=
\begin{bmatrix}
4\\
6
\end{bmatrix}
}
$$

This vector indicates the direction of the steepest increase at that point.

---

## 3. Gradient Direction

The Gradient points toward the steepest increase of a function.

The Negative Gradient points toward the steepest decrease.

$$
\boxed{-\nabla f}
$$

### Why Do We Use Negative Gradient?

In Machine Learning, our goal is usually to minimize the loss function.

Therefore, we move in the opposite direction of the Gradient.

For example:

$$
f(x)=x^2
$$

Its derivative is:

$$
f'(x)=2x
$$

If $x=4$:

$$
f'(4)=8
$$

The negative gradient is:

$$
-8
$$

This indicates that moving toward a smaller value of $x$ will decrease the function locally.

---

## 4. What is Gradient Descent?

### Definition

Gradient Descent is an optimization algorithm used to minimize a function by repeatedly updating its parameters in the opposite direction of the Gradient.

It is widely used to minimize loss functions in Machine Learning.

### Gradient Descent Formula

$$
\boxed{
\theta_{\text{new}}=
\theta_{\text{old}}-\alpha\nabla J(\theta)
}
$$

Where:

- $\theta$ = Model parameter
- $\alpha$ = Learning rate
- $J(\theta)$ = Loss function
- $\nabla J(\theta)$ = Gradient of the loss function

### Intuition

Imagine a person standing on top of a hill and trying to reach the lowest point.

The person takes small steps downhill.

Similarly, Gradient Descent updates model parameters step by step to reduce the loss.

### Example

Suppose the loss function is:

$$
J(w)=w^2
$$

The derivative is:

$$
\frac{dJ}{dw}=2w
$$

Let:

$$
w=4,\quad \alpha=0.1
$$

Using Gradient Descent:

$$
w_{\text{new}}=w_{\text{old}}-\alpha\frac{dJ}{dw}
$$

$$
=4-0.1(8)
$$

$$
\boxed{w_{\text{new}}=3.2}
$$

The parameter changes from $4$ to $3.2$, reducing the loss.

---

## 5. What is Backpropagation?

### Definition

Backpropagation is an algorithm used in Neural Networks to calculate the gradients of the loss function with respect to the network's weights and biases.

It works by sending error information backward from the output layer toward the input layer.

These gradients help update the network parameters using an optimization algorithm such as Gradient Descent.

### Main Idea

A Neural Network makes a prediction, compares it with the actual output, calculates the loss, and then determines how each weight contributed to the error.

Backpropagation calculates these gradients using the Chain Rule.

### Why is Backpropagation Needed?

A Neural Network may contain thousands or millions of weights and biases.

We need to know:

- Which parameters contributed to the prediction error?
- How much did each parameter affect the loss?
- In which direction should each parameter change?

Backpropagation calculates the required gradients efficiently.

---

## 6. Forward Pass and Backward Pass

Backpropagation is generally explained through two main processes.

### A. Forward Pass

**Definition:** The Forward Pass is the process of passing input data through a Neural Network to calculate its predicted output.

Steps:

1. Input data enters the network.
2. Each layer performs mathematical operations.
3. Weights and biases are applied.
4. Activation functions produce outputs.
5. The final layer generates a prediction.
6. The loss function measures prediction error.

Example:

$$
z=wx+b
$$

$$
\hat y=z
$$

For a simple linear model, the predicted output is:

$$
\hat y=wx+b
$$

The loss is:

$$
L=(\hat y-y)^2
$$

### B. Backward Pass

**Definition:** The Backward Pass is the process of calculating gradients by moving backward through the network from the loss function toward earlier layers.

Steps:

1. Start from the loss function.
2. Calculate the derivative of loss with respect to the output.
3. Apply the Chain Rule.
4. Calculate gradients for weights and biases.
5. Pass gradient information backward through the network.
6. Use an optimizer to update parameters.

**Important:** Backpropagation calculates gradients. Gradient Descent or another optimizer uses those gradients to update the parameters.

---

## 7. Chain Rule in Backpropagation

The Chain Rule is the mathematical foundation of Backpropagation.

Suppose:

$$
y=f(u)
$$

And,

$$
u=g(x)
$$

Then,

$$
\boxed{
\frac{dy}{dx}=
\frac{dy}{du}\times\frac{du}{dx}
}
$$

In a Neural Network, the loss depends on the output, and the output depends on the weights.

Therefore, we use the Chain Rule to calculate how the loss changes with respect to each weight.

### Example

Suppose:

$$
\hat y=wx+b
$$

And,

$$
L=(\hat y-y)^2
$$

Find the gradient with respect to weight $w$.

Step 1: Differentiate loss with respect to prediction.

$$
\frac{dL}{d\hat y}=2(\hat y-y)
$$

Step 2: Differentiate prediction with respect to weight.

$$
\frac{d\hat y}{dw}=x
$$

Step 3: Apply Chain Rule.

$$
\frac{dL}{dw}
=
\frac{dL}{d\hat y}
\times
\frac{d\hat y}{dw}
$$

Therefore,

$$
\boxed{
\frac{dL}{dw}=2(\hat y-y)x
}
$$

Similarly, for bias:

$$
\frac{d\hat y}{db}=1
$$

So,

$$
\boxed{
\frac{dL}{db}=2(\hat y-y)
}
$$

---

## 8. Complete Numerical Example of Backpropagation

Consider a simple linear model:

$$
\hat y=wx+b
$$

Given:

$$
x=2,\quad y=5,\quad w=1,\quad b=0
$$

Learning rate:

$$
\alpha=0.1
$$

Loss function:

$$
L=(\hat y-y)^2
$$

### Step 1: Forward Pass

Calculate predicted output:

$$
\hat y=wx+b
$$

$$
=1(2)+0
$$

$$
\boxed{\hat y=2}
$$

### Step 2: Calculate Loss

$$
L=(\hat y-y)^2
$$

$$
=(2-5)^2
$$

$$
\boxed{L=9}
$$

### Step 3: Backward Pass – Calculate Gradient of Weight

Using Chain Rule:

$$
\frac{dL}{dw}=2(\hat y-y)x
$$

Substitute the values:

$$
=2(2-5)(2)
$$

$$
=2(-3)(2)
$$

$$
\boxed{\frac{dL}{dw}=-12}
$$

### Step 4: Calculate Gradient of Bias

$$
\frac{dL}{db}=2(\hat y-y)
$$

$$
=2(2-5)
$$

$$
\boxed{\frac{dL}{db}=-6}
$$

### Step 5: Update Weight

Using Gradient Descent:

$$
w_{\text{new}}=w-\alpha\frac{dL}{dw}
$$

$$
=1-0.1(-12)
$$

$$
\boxed{w_{\text{new}}=2.2}
$$

### Step 6: Update Bias

$$
b_{\text{new}}=b-\alpha\frac{dL}{db}
$$

$$
=0-0.1(-6)
$$

$$
\boxed{b_{\text{new}}=0.6}
$$

### Step 7: Check New Prediction

$$
\hat y_{\text{new}}=2.2(2)+0.6
$$

$$
=4.4+0.6
$$

$$
\boxed{\hat y_{\text{new}}=5}
$$

New loss:

$$
L_{\text{new}}=(5-5)^2
$$

$$
\boxed{L_{\text{new}}=0}
$$

**Conclusion:** The loss decreased from $9$ to $0$ after one update in this example.

This demonstrates how Backpropagation calculates gradients and Gradient Descent updates parameters to reduce prediction error.

---

## 9. Backpropagation in a Neural Network

A simple Neural Network can be represented as:

$$
\text{Input}\rightarrow\text{Hidden Layer}\rightarrow\text{Output}
$$

The Forward Pass:

$$
x\rightarrow z_1\rightarrow a_1\rightarrow z_2\rightarrow\hat y
$$

The Backward Pass:

$$
L\rightarrow\frac{\partial L}{\partial z_2}
\rightarrow\frac{\partial L}{\partial a_1}
\rightarrow\frac{\partial L}{\partial z_1}
$$

The network uses the calculated gradients to update its weights and biases.

### Mathematical Representation

Suppose:

$$
z_1=w_1x+b_1
$$

$$
a_1=f(z_1)
$$

$$
z_2=w_2a_1+b_2
$$

$$
\hat y=g(z_2)
$$

The loss is:

$$
L=(\hat y-y)^2
$$

To calculate the gradient with respect to $w_1$, we apply the Chain Rule:

$$
\frac{\partial L}{\partial w_1}
=
\frac{\partial L}{\partial\hat y}
\times
\frac{\partial\hat y}{\partial z_2}
\times
\frac{\partial z_2}{\partial a_1}
\times
\frac{\partial a_1}{\partial z_1}
\times
\frac{\partial z_1}{\partial w_1}
$$

This process allows the network to calculate how an earlier weight affects the final loss.

---

## 10. Difference Between Gradient Descent and Backpropagation

| Gradient Descent | Backpropagation |
|---|---|
| Optimization algorithm. | Gradient calculation algorithm. |
| Updates model parameters. | Calculates gradients of parameters. |
| Uses gradients to reduce loss. | Uses the Chain Rule to calculate gradients. |
| Moves parameters toward lower loss. | Sends error information backward through the network. |
| Can be used in different optimization problems. | Mainly used to train Neural Networks. |

---

## 11. Applications of Gradient and Backpropagation

### 1. Image Recognition

Neural Networks use Backpropagation to learn patterns from images and improve classification accuracy.

### 2. Natural Language Processing

Gradient-based learning helps language models learn patterns from text data.

### 3. Deep Learning

Backpropagation trains deep neural networks by calculating gradients across multiple layers.

### 4. Speech Recognition

Neural Networks use gradient-based optimization to learn patterns from audio signals.

### 5. Prediction Models

Gradient Descent helps minimize errors in regression and classification models.

---

## 12. Important Terms

| Term | Meaning |
|---|---|
| Gradient | Vector of partial derivatives. |
| Loss Function | Measures prediction error. |
| Learning Rate | Controls the size of parameter updates. |
| Forward Pass | Calculates the predicted output. |
| Backward Pass | Calculates gradients backward through the network. |
| Backpropagation | Algorithm for calculating neural network gradients. |
| Gradient Descent | Algorithm for updating parameters to reduce loss. |
| Weight | A trainable parameter of a model. |
| Bias | An additional trainable parameter. |
| Chain Rule | Calculates derivatives of composite functions. |

---

## 13. Practice Questions

### Question 1

Find the Gradient of:

$$
f(x,y)=x^2+y^2
$$

**Answer:**

$$
\boxed{
\nabla f=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
}
$$

### Question 2

What is the main purpose of Backpropagation?

**Answer:**

To calculate gradients of the loss function with respect to neural network weights and biases.

### Question 3

What is the difference between Forward Pass and Backward Pass?

**Answer:**

- Forward Pass calculates the predicted output.
- Backward Pass calculates gradients of the loss with respect to the model parameters.

### Question 4

Given:

$$
J(w)=w^2
$$

If $w=3$ and learning rate $\alpha=0.1$, find the new weight using Gradient Descent.

**Answer:**

$$
\frac{dJ}{dw}=2w=6
$$

$$
w_{\text{new}}=3-0.1(6)
$$

$$
\boxed{w_{\text{new}}=2.4}
$$

### Question 5

Which mathematical rule is the foundation of Backpropagation?

**Answer:**

The Chain Rule.

---

## 14. Summary

- Gradient is a vector of partial derivatives.
- Gradient points toward the steepest increase of a function.
- Negative Gradient points toward the steepest decrease.
- Gradient Descent minimizes the loss function by updating model parameters.
- Backpropagation calculates gradients of the loss with respect to weights and biases.
- Forward Pass calculates predictions.
- Backward Pass calculates gradients.
- Chain Rule is the mathematical foundation of Backpropagation.
- Gradient Descent uses the calculated gradients to update parameters.

### Most Important Formulas

**Gradient:**

$$
\boxed{
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}
\end{bmatrix}
}
$$

**Gradient Descent:**

$$
\boxed{
\theta_{\text{new}}=
\theta_{\text{old}}-\alpha\nabla J(\theta)
}
$$

**Chain Rule:**

$$
\boxed{
\frac{dy}{dx}=
\frac{dy}{du}\times\frac{du}{dx}
}
$$

**Backpropagation – Weight Gradient:**

$$
\boxed{
\frac{dL}{dw}=2(\hat y-y)x
}
$$

**Backpropagation – Bias Gradient:**

$$
\boxed{
\frac{dL}{db}=2(\hat y-y)
}
$$

---
# Lecture 22: Optimization and Mean Squared Error (MSE)

## 1. Introduction

Optimization and Mean Squared Error (MSE) are important concepts in Machine Learning.

- **Optimization:** Finding the best model parameters to minimize prediction errors.
- **Mean Squared Error (MSE):** A loss function that measures the average squared difference between actual and predicted values.

In Machine Learning, optimization algorithms use loss functions such as MSE to improve model performance.

---

## 2. What is Optimization?

Optimization is the process of finding the best possible solution by minimizing or maximizing an objective function.

In Machine Learning, optimization usually means finding the best values of model parameters (weights and biases) so that the prediction error becomes as small as possible.

### Mathematical Definition

Suppose we have a function:

$$
J(w)
$$

Our goal is to find the value of \(w\) that minimizes the function.

$$
w^* = \arg\min_w J(w)
$$

Where:

- \(J(w)\) = Objective or loss function
- \(w\) = Model parameter
- \(w^*\) = Optimal parameter value
- \(\arg\min\) = The value that produces the minimum function output

### Example

Consider:

$$
J(w) = (w-3)^2
$$

We want to find the value of \(w\) that minimizes this function.

When:

$$
w=3
$$

Then:

$$
J(3)=(3-3)^2=0
$$

Therefore, the minimum value occurs at:

$$
\boxed{w=3}
$$

---

## 3. Types of Optimization

### A. Minimization

Finding the smallest possible value of a function.

Example:

$$
f(x)=x^2
$$

The minimum value is 0 at \(x=0\).

### B. Maximization

Finding the largest possible value of a function.

Example:

$$
f(x)=-(x-2)^2+5
$$

The maximum value is 5 at \(x=2\).

### C. Convex Optimization

A convex function has a bowl-shaped curve. For a convex function, every local minimum is also a global minimum.

Example:

$$
f(x)=x^2
$$

### D. Non-Convex Optimization

A non-convex function may contain multiple local minima and maxima.

Deep neural networks often involve non-convex optimization problems.

---

## 4. What is a Loss Function?

A loss function measures how far a model's prediction is from the actual target value.

It tells us how much error the model makes.

Let:

- \(y\) = Actual value
- \(\hat y\) = Predicted value

The prediction error is:

$$
Error = y-\hat y
$$

A loss function converts this error into a numerical value.

### Why Do We Need a Loss Function?

1. To measure prediction errors.
2. To evaluate model performance during training.
3. To guide optimization algorithms.
4. To help the model learn better parameters.

---

## 5. Mean Squared Error (MSE)

Mean Squared Error is a commonly used loss function for regression problems.

It calculates the average of the squared differences between actual and predicted values.

### Mathematical Formula

$$
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

Where:

- \(n\) = Total number of data points
- \(y_i\) = Actual value of the \(i\)-th data point
- \(\hat y_i\) = Predicted value of the \(i\)-th data point
- \(\sum\) = Summation of all squared errors

### Why Do We Square the Errors?

We square the errors for three main reasons:

1. Negative and positive errors do not cancel each other.
2. Large errors receive greater penalties.
3. The squared-error function is mathematically convenient for optimization.

---

## 6. Step-by-Step MSE Calculation

Suppose we have the following actual and predicted values:

| Data Point | Actual Value (y) | Predicted Value (ŷ) |
|---|---:|---:|
| 1 | 3 | 2 |
| 2 | 5 | 4 |
| 3 | 7 | 6 |

### Step 1: Calculate Errors

$$
Error = y-\hat y
$$

| Actual | Predicted | Error |
|---:|---:|---:|
| 3 | 2 | 1 |
| 5 | 4 | 1 |
| 7 | 6 | 1 |

### Step 2: Square the Errors

$$
Error^2=(y-\hat y)^2
$$

| Error | Squared Error |
|---:|---:|
| 1 | 1 |
| 1 | 1 |
| 1 | 1 |

### Step 3: Calculate the Average

$$
MSE=\frac{1+1+1}{3}
$$

$$
\boxed{MSE=1}
$$

Therefore, the Mean Squared Error is 1.

---

## 7. Another MSE Example

Suppose:

Actual values:

$$
y=[2,4,6]
$$

Predicted values:

$$
\hat y=[1,5,4]
$$

Using the MSE formula:

$$
MSE=\frac{1}{3}[(2-1)^2+(4-5)^2+(6-4)^2]
$$

$$
=\frac{1}{3}[1+1+4]
$$

$$
=\frac{6}{3}
$$

$$
\boxed{MSE=2}
$$

---

## 8. Characteristics of MSE

1. MSE is always non-negative.
2. MSE becomes zero when all predictions are correct.
3. Large errors receive larger penalties because errors are squared.
4. MSE is sensitive to outliers.
5. MSE is commonly used in regression problems.
6. Its unit is the square of the target variable's unit.

### Important

A lower MSE generally indicates better prediction accuracy when comparing models on the same dataset and target scale.

---

## 9. Optimization Using MSE

In Machine Learning, we want to find model parameters that minimize MSE.

Consider a simple Linear Regression model:

$$
\hat y=wx+b
$$

Where:

- \(w\) = Weight or slope
- \(b\) = Bias or intercept
- \(x\) = Input feature
- \(\hat y\) = Predicted value

The MSE loss function is:

$$
MSE(w,b)=\frac{1}{n}\sum_{i=1}^{n}(y_i-(wx_i+b))^2
$$

Our goal is:

$$
(w^*,b^*)=\arg\min_{w,b}MSE(w,b)
$$

This means finding the best weight and bias that minimize prediction errors.

---

## 10. Gradient Descent for MSE Optimization

Gradient Descent is an optimization algorithm used to minimize a loss function.

It updates model parameters in the direction opposite to the gradient.

### Update Formula

For weight:

$$
w_{new}=w_{old}-\alpha\frac{\partial MSE}{\partial w}
$$

For bias:

$$
b_{new}=b_{old}-\alpha\frac{\partial MSE}{\partial b}
$$

Where:

- \(\alpha\) = Learning rate
- \(\frac{\partial MSE}{\partial w}\) = Gradient with respect to weight
- \(\frac{\partial MSE}{\partial b}\) = Gradient with respect to bias

### Gradient of MSE

For the linear regression model:

$$
\hat y_i=wx_i+b
$$

The derivative with respect to weight is:

$$
\frac{\partial MSE}{\partial w}
=
-\frac{2}{n}\sum_{i=1}^{n}x_i(y_i-\hat y_i)
$$

The derivative with respect to bias is:

$$
\frac{\partial MSE}{\partial b}
=
-\frac{2}{n}\sum_{i=1}^{n}(y_i-\hat y_i)
$$

These gradients tell us how the MSE changes when the weight or bias changes.

---

## 11. Numerical Example: Gradient Descent

Suppose:

- Actual value: \(y=5\)
- Input: \(x=2\)
- Initial weight: \(w=1\)
- Initial bias: \(b=0\)
- Learning rate: \(\alpha=0.1\)

### Step 1: Calculate Prediction

$$
\hat y=wx+b
$$

$$
=1(2)+0=2
$$

### Step 2: Calculate MSE

For one data point:

$$
MSE=(y-\hat y)^2
$$

$$
=(5-2)^2=9
$$

### Step 3: Calculate Gradients

For one data point:

$$
\frac{\partial MSE}{\partial w}=-2x(y-\hat y)
$$

$$
=-2(2)(5-2)=-12
$$

Similarly:

$$
\frac{\partial MSE}{\partial b}=-2(y-\hat y)
$$

$$
=-2(5-2)=-6
$$

### Step 4: Update Weight

$$
w_{new}=w_{old}-\alpha\frac{\partial MSE}{\partial w}
$$

$$
=1-0.1(-12)
$$

$$
\boxed{w_{new}=2.2}
$$

### Step 5: Update Bias

$$
b_{new}=b_{old}-\alpha\frac{\partial MSE}{\partial b}
$$

$$
=0-0.1(-6)
$$

$$
\boxed{b_{new}=0.6}
$$

### Step 6: Calculate New Prediction

$$
\hat y=2.2(2)+0.6
$$

$$
\boxed{\hat y=5}
$$

### Step 7: Calculate New MSE

$$
MSE=(5-5)^2
$$

$$
\boxed{MSE=0}
$$

The prediction error has become zero for this example after one update.

---

## 12. Learning Rate in Optimization

Learning rate controls how much the model parameters change during each optimization step.

It is represented by:

$$
\alpha
$$

### Three Possible Situations

**A. Very Small Learning Rate**

- Parameters change slowly.
- Training may take a long time.
- Convergence can be slow.

**B. Very Large Learning Rate**

- Parameters may change too much.
- The loss may increase or oscillate.
- The algorithm may fail to converge.

**C. Appropriate Learning Rate**

- Parameters move toward a minimum.
- Training can become more stable.
- The loss generally decreases.

---

## 13. MSE vs MAE

MSE and Mean Absolute Error (MAE) are both regression loss functions.

| Feature | MSE | MAE |
|---|---|---|
| Full Form | Mean Squared Error | Mean Absolute Error |
| Formula | Average squared error | Average absolute error |
| Error treatment | Squares errors | Takes absolute errors |
| Outlier sensitivity | More sensitive | Less sensitive |
| Differentiability | Smooth and differentiable | Not differentiable at zero |
| Common use | Regression | Regression |

### MSE Formula

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

### MAE Formula

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
$$

---

## 14. Applications of Optimization and MSE in Machine Learning

### 1. Linear Regression

MSE measures prediction errors, and optimization finds the best-fitting line.

### 2. Neural Networks

Optimization algorithms update weights and biases to reduce training loss.

### 3. Deep Learning

Gradient-based optimization helps deep learning models learn complex patterns.

### 4. House Price Prediction

MSE can measure the difference between actual and predicted house prices.

### 5. Sales Prediction

MSE can evaluate how accurately a model predicts future sales.

### 6. Temperature Prediction

MSE can measure the difference between actual and predicted temperatures.

---

## 15. Important Differences

### Optimization vs Loss Function

| Optimization | Loss Function |
|---|---|
| Finds the best model parameters | Measures prediction error |
| Uses an optimization algorithm | Defines the error mathematically |
| Example: Gradient Descent | Example: MSE, MAE |

### Gradient Descent vs MSE

| Gradient Descent | MSE |
|---|---|
| Optimization algorithm | Loss function |
| Updates model parameters | Measures model error |
| Uses gradients | Can be differentiated to calculate gradients |

---

## 16. Important Terms

- **Optimization:** Finding the best solution by minimizing or maximizing an objective function.
- **Loss Function:** Measures prediction error.
- **MSE:** Average of squared prediction errors.
- **Gradient:** Direction and rate of change of a function.
- **Gradient Descent:** An algorithm that minimizes a loss function.
- **Learning Rate:** Controls the size of each parameter update.
- **Weight:** A trainable model parameter.
- **Bias:** An additional trainable parameter.
- **Convergence:** Reaching or approaching a stable minimum.
- **Outlier:** A data point that differs significantly from other observations.

---

## 17. Practice Questions

### Theory Questions

1. What is optimization in Machine Learning?
2. What is a loss function?
3. Define Mean Squared Error (MSE).
4. Why do we square prediction errors in MSE?
5. What is Gradient Descent?
6. What is the role of the learning rate?
7. What is the difference between MSE and MAE?
8. Why is MSE sensitive to outliers?
9. How does optimization improve a Machine Learning model?
10. What is the relationship between MSE and Gradient Descent?

### Mathematical Questions

**Question 1:**

Actual values:

$$
y=[4,6,8]
$$

Predicted values:

$$
\hat y=[3,5,7]
$$

Calculate MSE.

**Question 2:**

$$
f(w)=(w-4)^2
$$

Find the value of \(w\) that minimizes the function.

**Question 3:**

Given:

- \(y=10\)
- \(\hat y=7\)

Calculate the squared error.

**Question 4:**

Given:

- \(w=2\)
- \(x=3\)
- \(b=1\)

Calculate the prediction using:

$$
\hat y=wx+b
$$

**Question 5:**

If the learning rate is 0.1, the current weight is 2, and the gradient is 5, calculate the updated weight.

Use:

$$
w_{new}=w_{old}-\alpha \times gradient
$$

---

## 18. Summary

- Optimization finds the best model parameters.
- A loss function measures prediction errors.
- MSE calculates the average squared difference between actual and predicted values.
- MSE is commonly used for regression problems.
- Gradient Descent minimizes MSE by updating weights and biases.
- The learning rate controls the size of parameter updates.
- A lower MSE generally indicates better predictions on the same target scale.

**Most Important Formulas:**

MSE:

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

Linear Regression:

$$
\hat y=wx+b
$$

Gradient Descent:

$$
w_{new}=w_{old}-\alpha\frac{\partial MSE}{\partial w}
$$

$$
b_{new}=b_{old}-\alpha\frac{\partial MSE}{\partial b}
$$

# Lecture 23: Optimization Algorithms

## 1. Stochastic Gradient Descent (SGD)

**Theory:** Stochastic Gradient Descent is an optimization algorithm that updates model parameters using one randomly selected training example at a time. It helps minimize the loss function.

**Equation:**

$$
\theta_{new}=\theta_{old}-\alpha\nabla L(\theta)
$$

Where:
- \(\theta\) = Model parameters
- \(\alpha\) = Learning rate
- \(\nabla L(\theta)\) = Gradient of loss

## 2. Momentum Optimizer

**Theory:** Momentum improves Gradient Descent by considering previous gradients along with the current gradient. It reduces oscillations and helps the model move faster toward the minimum.

**Equations:**

$$
v_t=\beta v_{t-1}+\nabla L(\theta_t)
$$

$$
\theta_{t+1}=\theta_t-\alpha v_t
$$

Where:
- \(v_t\) = Momentum
- \(\beta\) = Momentum coefficient
- \(\alpha\) = Learning rate

## 3. RMSProp Optimizer

**Theory:** RMSProp (Root Mean Square Propagation) is an adaptive learning rate optimization algorithm. It adjusts the learning rate for each parameter using a moving average of squared gradients.

**Equations:**

$$
s_t=\beta s_{t-1}+(1-\beta)(\nabla L(\theta_t))^2
$$

$$
\theta_{t+1}=\theta_t-\frac{\alpha}{\sqrt{s_t}+\epsilon}\nabla L(\theta_t)
$$

Where:
- \(s_t\) = Moving average of squared gradients
- \(\beta\) = Decay rate
- \(\epsilon\) = Small constant to avoid division by zero
- \(\alpha\) = Learning rate

## 4. Adam Optimizer

**Theory:** Adam stands for Adaptive Moment Estimation. It combines the advantages of Momentum and RMSProp. It uses the moving average of gradients and squared gradients to update model parameters efficiently.

**Equations:**

First Moment:

$$
m_t=\beta_1m_{t-1}+(1-\beta_1)g_t
$$

Second Moment:

$$
v_t=\beta_2v_{t-1}+(1-\beta_2)g_t^2
$$

Bias Correction:

$$
\hat m_t=\frac{m_t}{1-\beta_1^t}
$$

$$
\hat v_t=\frac{v_t}{1-\beta_2^t}
$$

Parameter Update:

$$
\theta_{t+1}=\theta_t-\frac{\alpha\hat m_t}{\sqrt{\hat v_t}+\epsilon}
$$

Where:
- \(m_t\) = First moment (average of gradients)
- \(v_t\) = Second moment (average of squared gradients)
- \(\beta_1,\beta_2\) = Decay parameters
- \(\epsilon\) = Small constant
- \(\alpha\) = Learning rate

## 5. Short Comparison

| Optimizer | Main Concept |
|---|---|
| SGD | Updates using individual training examples |
| Momentum | Uses previous gradients |
| RMSProp | Adapts learning rates using squared gradients |
| Adam | Combines Momentum and RMSProp concepts |

**Remember:**
- SGD → Individual sample updates
- Momentum → Previous gradient direction
- RMSProp → Adaptive learning rate
- Adam → First moment + Second moment

