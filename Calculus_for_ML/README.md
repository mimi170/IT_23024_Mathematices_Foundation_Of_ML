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

