# Getting started with multivariable calculus

## Resources

[MIT OpenCourseWare (Partial derivatives and tangent approximation)](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-a-functions-of-two-variables-tangent-approximation-and-optimization/)

[MIT OpenCourseWare (Chain rule, gradient, and directional derivatives)](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-b-chain-rule-gradient-and-directional-derivatives/)

## Introduction

In the [linear algebra section](../1-linear-algebra/README.md), we used vectors to collect numbers and matrices to transform them. Multivariable calculus helps us answer the next question: **how does an output change when we change its inputs?**

Imagine standing on a hill. Your height depends on both your east–west position and your north–south position. Partial derivatives describe the slope in each of these directions. Combining them tells us which way is downhill, and gradient descent uses this information to take repeated downhill steps.

We will focus on two topics:

1. [Partial derivatives](#1-partial-derivatives): measure change one variable at a time and combine those measurements into a gradient.
2. [Gradient descent](#2-gradient-descent): use the gradient to search for inputs that make a function smaller.

You should be comfortable with vectors, dot products, and basic single-variable derivatives. We will briefly review the derivative rules as we use them. Throughout this section, vectors are column vectors, and $`\|\mathbf{x}\|`$ means the usual Euclidean length.

## 1. Partial derivatives

### Functions of Several Variables

A single-variable function, such as $`f(x)=x^2`$, takes one number as input. A multivariable function takes several. For example,

```math
f(x,y)=x^2+3xy+y^2.
```

At $`(x,y)=(1,2)`$, the output is

```math
f(1,2)=1^2+3(1)(2)+2^2=11.
```

We can picture $`z=f(x,y)`$ as a surface above the $`xy`$-plane. Each input pair gives a location in the plane, and the output gives its height. More generally, $`f:\mathbb{R}^n\to\mathbb{R}`$ takes a vector of $`n`$ real numbers and returns one real number.

### Holding Other Variables Constant

An ordinary derivative measures the slope of a curve. A **partial derivative** measures the slope when we change one input while keeping the others fixed. The symbol $`\partial`$ distinguishes this from a derivative with respect to a single independent variable.

To find $`\frac{\partial f}{\partial x}`$, treat $`y`$ as a constant. The familiar rules still apply: $`\frac{d}{dx}x^k=kx^{k-1}`$, constants have derivative zero, and we differentiate sums term by term.

```math
\begin{aligned}
\frac{\partial f}{\partial x}
&=\frac{\partial}{\partial x}(x^2+3xy+y^2)
=2x+3y,\\
\frac{\partial f}{\partial y}
&=\frac{\partial}{\partial y}(x^2+3xy+y^2)
=3x+2y.
\end{aligned}
```

When differentiating with respect to $`x`$, the term $`3xy`$ behaves like a constant times $`x`$, and $`y^2`$ is a constant. When differentiating with respect to $`y`$, their roles change.

At $`(1,2)`$, these derivatives are

```math
\frac{\partial f}{\partial x}(1,2)=8,
\qquad
\frac{\partial f}{\partial y}(1,2)=7.
```

So increasing $`x`$ by a small amount $`h`$, with $`y=2`$ fixed, changes the output by approximately $`8h`$. This is a local approximation: the slope itself can change as we move.

Formally, the partial derivative is a limit:

```math
\boxed{\frac{\partial f}{\partial x}(x,y)
=\lim_{h\to0}\frac{f(x+h,y)-f(x,y)}{h}}.
```

![Two slices of f(x,y) = x squared + 3xy + y squared through (1,2): fixing y gives slope 8, and fixing x gives slope 7.](assets/partial-derivatives.svg)

*Figure 1. Each panel holds one variable fixed. The dashed line is tangent to the resulting curve at the marked point; its slope is the corresponding partial derivative.*

> **Try it:** For $`g(x,y)=x^2y+3y^2`$, find both partial derivatives and evaluate them at $`(2,1)`$.

<details>
<summary>Check your answer</summary>

Hold the other variable constant each time:

$`\displaystyle \frac{\partial g}{\partial x}=2xy,\qquad \frac{\partial g}{\partial y}=x^2+6y.`$

At $`(2,1)`$, the values are $`2(2)(1)=4`$ and $`2^2+6(1)=10`$.

</details>

### The Gradient and Local Approximation

The **gradient** collects all first partial derivatives into a vector. We write it using $`\nabla`$ (pronounced “nabla”):

```math
\boxed{\nabla f(\mathbf{x})=
\begin{bmatrix}
\partial f/\partial x_1\\
\vdots\\
\partial f/\partial x_n
\end{bmatrix}}.
```

For our example,

```math
\nabla f(x,y)=\begin{bmatrix}2x+3y\\3x+2y\end{bmatrix},
\qquad
\nabla f(1,2)=\begin{bmatrix}8\\7\end{bmatrix}.
```

If $`f`$ is **differentiable**, its behavior near a point is well approximated by a linear expression:

```math
\boxed{f(\mathbf{x}+\Delta\mathbf{x})
\approx f(\mathbf{x})+\nabla f(\mathbf{x})^T\Delta\mathbf{x}}.
```

Here $`\Delta\mathbf{x}`$ is a small change in the input. The dot product adds the estimated contributions from all coordinates. For example, changing $`(1,2)`$ to $`(1.01,1.98)`$ gives

```math
f(1.01,1.98)\approx11+8(0.01)+7(-0.02)=10.94.
```

The exact value is $`10.9399`$. The approximation is close because the input changes are small.

Having partial derivatives at a point alone does not guarantee differentiability. A useful sufficient condition is that the partial derivatives exist and are continuous in a neighborhood of the point. The polynomial examples here satisfy that condition.

### Directional Derivatives

Partial derivatives only describe motion along coordinate axes. A **directional derivative** describes motion in any unit direction $`\mathbf{u}`$. For a differentiable function,

```math
\boxed{D_{\mathbf{u}}f(\mathbf{x})=\nabla f(\mathbf{x})^T\mathbf{u},
\qquad \|\mathbf{u}\|=1}.
```

At $`(1,2)`$, moving in the direction $`\mathbf{u}=\frac{1}{\sqrt{2}}[1,1]^T`$ gives a rate of change of $`15/\sqrt{2}`$ per unit distance.

The dot product is largest when the unit direction aligns with the gradient. Therefore, when the gradient is nonzero:

- $`\nabla f`$ points in the direction of **steepest local increase**.
- $`-\nabla f`$ points in the direction of **steepest local decrease**.
- A direction perpendicular to the gradient has zero first-order change.

The unit direction of steepest decrease is $`-\nabla f/\|\nabla f\|`$. If the gradient is zero, every directional derivative is zero, but the point need not be a minimum. MIT's [gradient and directional derivative lessons](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-b-chain-rule-gradient-and-directional-derivatives/) develop this geometric interpretation.

> **Try it:** Let $`q(x,y)=x^2+2y^2`$. At $`(1,-1)`$, find the gradient and the directional derivative along $`\mathbf{u}=[0,1]^T`$. Does moving upward initially increase or decrease $`q`$?

<details>
<summary>Check your answer</summary>

$`\displaystyle \nabla q(x,y)=\begin{bmatrix}2x\\4y\end{bmatrix},\qquad \nabla q(1,-1)=\begin{bmatrix}2\\-4\end{bmatrix}.`$

The directional derivative is $`[2,-4]\cdot[0,1]=-4`$, so moving upward initially **decreases** the function. The direction of steepest decrease is proportional to $`[-2,4]^T`$.

</details>

### The Chain Rule

Sometimes an input to one function is itself the output of another function. For example, your height on a hill depends on your position, and your position changes with time as you walk. The **chain rule** lets us account for these intermediate steps.

If $`z=f(x,y)`$, where both $`x`$ and $`y`$ depend on $`t`$, then

```math
\boxed{\frac{dz}{dt}
=\frac{\partial f}{\partial x}\frac{dx}{dt}
+\frac{\partial f}{\partial y}\frac{dy}{dt}}.
```

Each term follows one path from $`t`$ to the output. We add the contributions because changing $`t`$ can change both inputs.

For example, if $`z=x^2+y^2`$, $`x=t`$, and $`y=2t`$, then

```math
\frac{dz}{dt}=2x(1)+2y(2)=2t+8t=10t.
```

Substituting first gives $`z=t^2+(2t)^2=5t^2`$, whose derivative is also $`10t`$.

We can also use the chain rule when computing partial derivatives. Consider

```math
E(x,y)=\frac12(2x+y-7)^2.
```

Think of this calculation in two steps: first compute $`u=2x+y-7`$, then compute $`E=\frac12u^2`$. To differentiate with respect to $`x`$, multiply the derivative of the outer function by the partial derivative of the inner function:

```math
\frac{\partial E}{\partial x}
=\frac{dE}{du}\frac{\partial u}{\partial x}
=u\cdot2=2(2x+y-7).
```

Similarly,

```math
\frac{\partial E}{\partial y}
=\frac{dE}{du}\frac{\partial u}{\partial y}
=u\cdot1=2x+y-7.
```

The factor $`1/2`$ cancels the 2 from differentiating the square. Collecting the results gives

```math
\nabla E(x,y)=(2x+y-7)\begin{bmatrix}2\\1\end{bmatrix}.
```

At $`(1,1)`$, the inner expression is $`-4`$, so the gradient is $`[-8,-4]^T`$. Increasing either input a little would decrease $`E`$ at this point.

> **Try it:** Find $`E(2,1)`$ and $`\nabla E(2,1)`$ for the same function.

<details>
<summary>Check your answer</summary>

The inner expression is $`2(2)+1-7=-2`$. Therefore,

$`\displaystyle E(2,1)=\frac12(-2)^2=2,\qquad \nabla E(2,1)=(-2)\begin{bmatrix}2\\1\end{bmatrix}=\begin{bmatrix}-4\\-2\end{bmatrix}.`$

</details>

## 2. Gradient descent

### Finding a Minimum

Suppose we want to find inputs that make a function as small as possible. We call the function we are trying to minimize the **objective function**. For example, consider

```math
F(w_1,w_2)=(w_1-3)^2+2(w_2-1)^2.
```

Here $`w_1`$ and $`w_2`$ are simply two input variables, just like $`x`$ and $`y`$. We collect them into a vector $`\mathbf{w}=[w_1,w_2]^T`$.

Both squared terms are nonnegative. They are both zero exactly when $`w_1=3`$ and $`w_2=1`$, so the smallest possible value is $`F(3,1)=0`$. The graph is a bowl with its bottom at $`(3,1)`$.

For this example, we can see the answer directly. For more complicated functions, finding the minimum by inspection or solving equations may be difficult. **Gradient descent** gives us a way to search: start at a point, use the gradient to choose a downhill step, and repeat.

### The Update Rule

Recall that $`\nabla F`$ points in the direction of steepest local increase. To decrease $`F`$, we move in the opposite direction:

```math
\boxed{\mathbf{w}_{k+1}=\mathbf{w}_k-\eta\nabla F(\mathbf{w}_k)}.
```

The symbols describe one step of the algorithm:

| Symbol | Meaning |
| --- | --- |
| $`\mathbf{w}_k`$ | The current input vector after $`k`$ updates |
| $`\nabla F(\mathbf{w}_k)`$ | The gradient evaluated at the current point |
| $`\eta>0`$ | The **step size**, also commonly called the **learning rate** |
| $`\mathbf{w}_{k+1}`$ | The new input vector |

The name “learning rate” is common, but here it just means a number controlling how much of the gradient we subtract. The actual distance moved is $`\eta\|\nabla F(\mathbf{w}_k)\|`$, so even a fixed learning rate can produce steps of different lengths.

Each iteration follows three steps:

1. Evaluate every partial derivative at the current point.
2. Multiply the resulting gradient vector by the learning rate.
3. Subtract it from the current point, updating all coordinates together.

**Use the same current point for every component of the gradient.** Do not update one coordinate and then use that changed value to compute another component in the same step.

Why does this help? Substitute $`\Delta\mathbf{w}=-\eta\nabla F(\mathbf{w})`$ into the local approximation from Section 1:

```math
\begin{aligned}
F(\mathbf{w}-\eta\nabla F(\mathbf{w}))
&\approx F(\mathbf{w})-\eta\nabla F(\mathbf{w})^T\nabla F(\mathbf{w})\\
&=F(\mathbf{w})-\eta\|\nabla F(\mathbf{w})\|^2.
\end{aligned}
```

When the gradient is nonzero, the estimated change is negative. For a differentiable function, a sufficiently small positive step in this direction decreases the function. The approximation is local, so it does not justify taking an arbitrarily large step.

### A Worked Example

For our bowl-shaped function,

```math
\nabla F(\mathbf{w})=\begin{bmatrix}2(w_1-3)\\4(w_2-1)\end{bmatrix}.
```

Start from $`\mathbf{w}_0=[0,0]^T`$ and choose $`\eta=0.2`$. The first gradient is $`[-6,-4]^T`$, giving

```math
\mathbf{w}_1=\begin{bmatrix}0\\0\end{bmatrix}
-0.2\begin{bmatrix}-6\\-4\end{bmatrix}
=\begin{bmatrix}1.2\\0.8\end{bmatrix}.
```

We now recompute the gradient at the new point:

```math
\nabla F(1.2,0.8)=\begin{bmatrix}2(1.2-3)\\4(0.8-1)\end{bmatrix}
=\begin{bmatrix}-3.6\\-0.8\end{bmatrix}.
```

The next update is

```math
\mathbf{w}_2=\begin{bmatrix}1.2\\0.8\end{bmatrix}
-0.2\begin{bmatrix}-3.6\\-0.8\end{bmatrix}
=\begin{bmatrix}1.92\\0.96\end{bmatrix}.
```

The points approach $`(3,1)`$, and the function values decrease:

| Iteration | Input vector | Function value |
| --- | --- | ---: |
| 0 | $`[0,0]^T`$ | 11 |
| 1 | $`[1.2,0.8]^T`$ | 3.32 |
| 2 | $`[1.92,0.96]^T`$ | 1.1696 |

![Contour plot of the objective function showing gradient descent moving from (0,0) toward (3,1), alongside function values for learning rates 0.05, 0.2, and 0.6.](assets/gradient-descent.svg)

*Figure 2. Left: each ellipse is a contour, joining points with the same function value. The arrows show updates with $`\eta=0.2`$. Right: a small learning rate progresses slowly, while a rate of 0.6 eventually makes the values grow. The vertical axis uses a logarithmic scale: equal vertical distances represent equal ratios rather than equal differences.*

> **Try it:** Starting at $`[0,0]^T`$, take one gradient descent step on the same function with $`\eta=0.1`$. What is the new function value?

<details>
<summary>Check your answer</summary>

The initial gradient is still $`[-6,-4]^T`$, so the new point is $`[0.6,0.4]^T`$.

$`\displaystyle F(0.6,0.4)=(-2.4)^2+2(-0.6)^2=5.76+0.72=6.48.`$

This is smaller than the starting value of 11.

</details>

### Choosing a Learning Rate

The learning rate affects how the search behaves:

- A very small rate can make progress slow.
- A suitable rate can move us toward a minimum efficiently.
- A rate that is too large can overshoot, making the points bounce back and forth or move farther from a minimum.

We can see this exactly in our example. Write $`w_{1,k}`$ for the first coordinate at iteration $`k`$, and similarly for the second coordinate. Rearranging the update rule gives

```math
\begin{aligned}
w_{1,k+1}-3&=(1-2\eta)(w_{1,k}-3),\\
w_{2,k+1}-1&=(1-4\eta)(w_{2,k}-1).
\end{aligned}
```

These equations describe the errors relative to the minimum. Each step multiplies the first error by $`1-2\eta`$ and the second by $`1-4\eta`$. For $`\eta=0.2`$, those factors are 0.6 and 0.2, so both errors shrink toward zero.

To shrink both errors from any starting point, both multipliers must have absolute value less than 1:

```math
|1-2\eta|<1,\qquad |1-4\eta|<1
\quad\Longrightarrow\quad 0<\eta<0.5.
```

At $`\eta=0.6`$, the second multiplier is $`-1.4`$. Unless the second coordinate starts at its optimal value, its error switches sign and grows in magnitude at each step. This explains the growing function values in Figure 2.

The range $`0<\eta<0.5`$ is specific to this function. For other functions, the appropriate rate may differ. One practical approach is to try a step, check the resulting function value, and reduce the rate if it does not give a decrease. Always evaluate a revised trial step from the same current point.

> **Try it:** For our function, use $`\eta=0.5`$ and start at $`[0,0]^T`$. Find the first two updated points. Does this choice approach the minimum?

<details>
<summary>Check your answer</summary>

The first update gives $`[3,2]^T`$. At that point the gradient is $`[0,4]^T`$, so the second update gives $`[3,0]^T`$.

The first coordinate has reached 3, but the second alternates between 2 and 0. Its error is multiplied by $`1-4(0.5)=-1`$, so its magnitude never shrinks. The function value stays at 2 after the first update, rather than approaching the minimum value of 0.

</details>

### When to Stop and What Can Go Wrong

In practice, we usually stop when the gradient's length is below a small tolerance:

```math
\|\nabla F(\mathbf{w}_k)\|<\varepsilon.
```

The positive number $`\varepsilon`$ specifies how close to zero is close enough; for example, $`10^{-8}`$. We also set a maximum number of iterations so the algorithm cannot run forever. A small change in function value can be another useful signal, but it may simply mean the learning rate is too small.

A point where the gradient is zero is called a **stationary point**. At such a point, the gradient descent update produces no movement. Our example has just one stationary point, $`(3,1)`$, and we already know it is the minimum because both squared terms vanish there.

For other functions, a zero gradient does not necessarily mean we have found a minimum. For example,

```math
G(x,y)=x^2-y^2,
\qquad
\nabla G(0,0)=\begin{bmatrix}0\\0\end{bmatrix}.
```

Moving away from the origin along the $`x`$-axis increases $`G`$, while moving along the $`y`$-axis decreases it. This makes the origin a **saddle point**. Gradient descent started exactly there would stay there.

A function may also have several valleys. A **local minimum** is at least as low as nearby points, while a **global minimum** is at least as low as every point in the domain. Gradient descent does not generally guarantee a global minimum: the result can depend on the function, starting point, and learning rate.

## Try the ideas in Python

This optional example requires Python and NumPy (`python -m pip install numpy`). It checks the analytical gradient against a numerical approximation, then runs gradient descent on our bowl-shaped function.

```python
import numpy as np


def objective(w):
    return (w[0] - 3.0) ** 2 + 2.0 * (w[1] - 1.0) ** 2


def gradient(w):
    return np.array([2.0 * (w[0] - 3.0), 4.0 * (w[1] - 1.0)])


def numerical_gradient(f, w, h=1e-5):
    result = np.zeros_like(w, dtype=float)
    for j in range(len(w)):
        step = np.zeros_like(w, dtype=float)
        step[j] = h
        result[j] = (f(w + step) - f(w - step)) / (2.0 * h)
    return result


w = np.array([0.0, 0.0])
print("Initial gradient:", gradient(w))       # [-6. -4.]
print("Gradient check:", np.allclose(
    gradient(w), numerical_gradient(objective, w)
))                                           # True

learning_rate = 0.2
for _ in range(1000):
    grad = gradient(w)
    if np.linalg.norm(grad) < 1e-8:
        break
    w = w - learning_rate * grad

print("Point:", np.round(w, 6))               # [3. 1.]
print("Function value:", objective(w))        # Close to zero
print("Minimum check:", np.allclose(w, [3.0, 1.0]))  # True
```

Both checks should print `True`. The numerical gradient changes one coordinate at a time and uses a centered difference to estimate its partial derivative. It is useful for checking a formula, but very small differences can suffer from floating-point rounding.

Try changing `learning_rate` to `0.05` and comparing how many updates are needed. You can add a counter inside the loop to count the updates. The plotted rate `0.6` illustrates why a larger step is not always faster: its errors grow instead of shrinking.

## Summary

| Topic | Question it answers |
| --- | --- |
| Partial derivatives | How does an output respond to changes in its inputs? |
| Gradient descent | How can we repeatedly move toward smaller function values? |

## Sources and illustration credits

Both figures are original plots of the functions and iterations worked out in this section.

- MIT OpenCourseWare, Denis Auroux: [Functions of two variables and tangent approximation](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-a-functions-of-two-variables-tangent-approximation-and-optimization/) and [chain rule, gradient, and directional derivatives](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-b-chain-rule-gradient-and-directional-derivatives/).
