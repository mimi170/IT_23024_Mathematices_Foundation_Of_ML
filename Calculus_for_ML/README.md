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
