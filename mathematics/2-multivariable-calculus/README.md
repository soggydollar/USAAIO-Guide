# Getting started with multivariable calculus

## Resources

[MIT OpenCourseWare (Partial derivatives and tangent approximation)](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-a-functions-of-two-variables-tangent-approximation-and-optimization/)

[MIT OpenCourseWare (Chain rule, gradient, and directional derivatives)](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-b-chain-rule-gradient-and-directional-derivatives/)

## Introduction

In the [linear algebra section](../1-linear-algebra/README.md), we used vectors to collect numbers and matrices to transform them. Multivariable calculus helps us determine how an output changes with respect to its inputs.

We will focus on two topics:

1. [Partial derivatives](#1-partial-derivatives): measure change one variable at a time and combine those measurements into a gradient.
2. [Gradient descent](#2-gradient-descent): use the gradient to search for inputs that minimize a function.

You should be comfortable with basic linear algebra and single-variable calculus. We will briefly review the derivative rules as we use them.

## 1. Partial derivatives

### Multivariable Functions

A single-variable function, such as $`f(x)=x^2`$, takes one number as input. A multivariable function takes several. For example,

```math
f(x,y)=x^2+3xy+y^2.
```

At $`(x,y)=(1,2)`$, the output is

```math
f(1,2)=1^2+3(1)(2)+2^2=11.
```

We can picture $`z=f(x,y)`$ as a surface above the $`xy`$-plane. Each input pair gives a location in the plane, and the output gives its height. More generally, $`f:\mathbb{R}^n\to\mathbb{R}`$ takes a vector of $`n`$ real numbers and returns one real number.

![3D plot of the surface z = x squared + 3xy + y squared over the xy-plane.](assets/function-surface.svg)

*Figure 1. A portion of the surface $`z=x^2+3xy+y^2`$ for nonnegative $`x`$ and $`y`$. Each input pair in the $`xy`$-plane determines a height on the surface.*

### Partial Derivative

An ordinary derivative measures the slope of a curve. A **partial derivative** measures the slope when we change one input while keeping the others fixed. The symbol $`\partial`$ distinguishes this from a derivative with respect to a single independent variable.

To find $`\frac{\partial f}{\partial x}`$, treat $`y`$ as a constant and differentiate.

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

When differentiating with respect to $`x`$, the term $`3xy`$ behaves like a constant times $`x`$, and $`y^2`$ is a constant. Likewise, when differentiating with respect to $`y`$, we would treat $`x`$ as a constant.

At $`(1,2)`$, these derivatives are

```math
\frac{\partial f}{\partial x}(1,2)=8,
\qquad
\frac{\partial f}{\partial y}(1,2)=7.
```

These are local rates of change. Near $`(1,2)`$, increasing $`x`$ by a small amount changes the output by approximately 8 times that amount, with $`y`$ fixed. Increasing $`y`$ by a small amount changes the output by approximately 7 times that amount, with $`x`$ fixed. For example, increasing only $`x`$ by 0.01 increases the output by approximately 0.08.

Formally, the partial derivative is a limit:

```math
\boxed{\frac{\partial f}{\partial x}(x,y)
=\lim_{h\to0}\frac{f(x+h,y)-f(x,y)}{h}}.
```

> **Try it:** For $`g(x,y)=x^2y+3y^2`$, find both partial derivatives and evaluate them at $`(2,1)`$.

<details>
<summary>Check your answer</summary>

Hold the other variable constant each time:

$`\displaystyle \frac{\partial g}{\partial x}=2xy,\qquad \frac{\partial g}{\partial y}=x^2+6y.`$

At $`(2,1)`$, the values are $`2(2)(1)=4`$ and $`2^2+6(1)=10`$.

</details>

### Gradient

The **gradient** is the vector of partial derivatives. We write it using $`\nabla`$ (pronounced “nabla”). For a function of two variables,

```math
\boxed{\nabla f(x,y)=
\begin{bmatrix}
\dfrac{\partial f}{\partial x}\\[6pt]
\dfrac{\partial f}{\partial y}
\end{bmatrix}}.
```

For our example,

```math
\nabla f(x,y)=\begin{bmatrix}2x+3y\\3x+2y\end{bmatrix},
\qquad
\nabla f(1,2)=\begin{bmatrix}8\\7\end{bmatrix}.
```

For a differentiable function, a nonzero gradient points in the direction of **steepest increase** at the current point. Think of the function value as your height on a hill: the gradient tells you which way is most steeply uphill. Its negative, $`-\nabla f`$, points in the direction of **steepest decrease**, or downhill. These directions describe changes close to the current point.

At $`(1,2)`$, the downhill direction is therefore

```math
-\nabla f(1,2)=\begin{bmatrix}-8\\-7\end{bmatrix}.
```

To make the function smaller, we can take a small step in that direction. This is the idea behind gradient descent, which we will use in Section 2. For a function with more inputs, the gradient works the same way: include one partial derivative for each input.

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

At $`(1,1)`$, the inner expression is $`-4`$, so the gradient is $`\begin{bmatrix}-8\\-4\end{bmatrix}`$. Increasing either input a little would decrease $`E`$ at this point.

> **Try it:** Find $`E(2,1)`$ and $`\nabla E(2,1)`$ for the same function.

<details>
<summary>Check your answer</summary>

The inner expression is $`2(2)+1-7=-2`$. Therefore,

$`\displaystyle E(2,1)=\frac12(-2)^2=2,\qquad \nabla E(2,1)=(-2)\begin{bmatrix}2\\1\end{bmatrix}=\begin{bmatrix}-4\\-2\end{bmatrix}.`$

</details>

## 2. Gradient descent

**Gradient descent** is used to minimize a function. Suppose we want to minimize

```math
F(w_1,w_2)=(w_1-3)^2+2(w_2-1)^2.
```

The inputs $`w_1`$ and $`w_2`$ are just two numbers we can change. We write our current position as the vector

```math
\mathbf{w}=\begin{bmatrix}w_1\\w_2\end{bmatrix}.
```

### Step 1: Find the Gradient

Find the partial derivative with respect to each input, then put them into a vector:

```math
\frac{\partial F}{\partial w_1}=2(w_1-3),
\qquad
\frac{\partial F}{\partial w_2}=4(w_2-1),
```

```math
\nabla F(w_1,w_2)=\begin{bmatrix}2(w_1-3)\\4(w_2-1)\end{bmatrix}.
```

Choose a starting point, such as $`(0,0)`$. The gradient there is

```math
\nabla F(0,0)=\begin{bmatrix}-6\\-4\end{bmatrix}.
```

This vector points toward the steepest **increase**. We want to minimize the function, so we need the opposite direction:

```math
-\nabla F(0,0)=\begin{bmatrix}6\\4\end{bmatrix}.
```

### Step 2: Step in the Opposite Direction

We subtract a small multiple of the gradient from our current position:

```math
\boxed{\mathbf{w}_{n+1}=\mathbf{w}_n-\alpha\nabla F(\mathbf{w}_n)}.
```

Here $`\mathbf{w}_n`$ is the current position, $`\mathbf{w}_{n+1}`$ is the next position, and $`n`$ counts the steps. The positive number $`\alpha`$ (alpha) is the **learning rate**, which controls the step size.

Let $`\alpha=0.2`$. Starting at $`(0,0)`$, our first update is

```math
\mathbf{w}_1=
\begin{bmatrix}0\\0\end{bmatrix}
-0.2\begin{bmatrix}-6\\-4\end{bmatrix}
=\begin{bmatrix}1.2\\0.8\end{bmatrix}.
```

The function value decreases from $`F(0,0)=11`$ to $`F(1.2,0.8)=3.32`$. This is our first "downhill" step.

The learning rate is a hyperparameter that is usually tuned depending on the function you are trying to minimize. A small learning rate produces shorter steps and makes slower progress. A rate that is too large can jump past the minimum and make the function value increase.

### Step 3: Repeat

Repeat this process: **find the gradient, take a step opposite it, and evaluate the function at the new position**. When the positions and function values settle toward a limit, we say the process **converges**. In practice, we stop when the function value no longer decreases meaningfully, or when we reach a set number of iterations. For example, we might stop after 1,000 steps.

If the function value increases, the step may be too large; reduce the learning rate and try again from the previous position. Very small improvements can also result from a learning rate that is too small, so stopping is not by itself proof that we have found the best possible answer.

For this example, the points approach $`(3,1)`$, where $`F(3,1)=0`$. We can verify that this is the minimum: both squared terms in $`F`$ are nonnegative, and both become zero there.

![A three-dimensional bowl-shaped surface with a blue path showing successive gradient descent steps toward its bottom.](assets/gradient-descent-bowl.png)

*Figure 2. The blue path shows successive downhill steps on a bowl-shaped surface. This illustration uses a different function from our worked example, but shows the same process. Source: Роман Сузи, [Gradient descent method](https://commons.wikimedia.org/wiki/File:Gradient_descent_method.png), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)*

> **Try it:** Starting at $`(0,0)`$, take one gradient descent step on $`F`$ with learning rate $`\alpha=0.1`$. Find the new position and function value.

<details>
<summary>Check your answer</summary>

The gradient at the starting point is

$`\displaystyle \nabla F(0,0)=\begin{bmatrix}-6\\-4\end{bmatrix}.`$

Subtract 0.1 times this gradient:

$`\displaystyle \begin{bmatrix}0\\0\end{bmatrix}-0.1\begin{bmatrix}-6\\-4\end{bmatrix}=\begin{bmatrix}0.6\\0.4\end{bmatrix}.`$

The new function value is

$`\displaystyle F(0.6,0.4)=(-2.4)^2+2(-0.6)^2=6.48,`$

which is smaller than the starting value of 11.

</details>

### Does Gradient Descent Always Find the Minimum?

Our example is a bowl with one bottom. Other functions may have several valleys, so different starting points can lead to different answers. A **local minimum** is the lowest point in its neighborhood; a **global minimum** is the lowest point over the entire domain. Gradient descent does not always find the global minimum.

Also, if the gradient is zero, the update takes no step. This can happen at a minimum, but also at a maximum or a **saddle point**, where the function increases in some directions and decreases in others. The shape of the function, starting position, and learning rate all matter.

## Try the ideas in Python

This optional example requires Python and NumPy (`python -m pip install numpy`). It follows the same three steps: calculate the gradient, subtract a small multiple of it, and repeat. NumPy arrays store our two coordinates.

```python
import numpy as np


def objective(w):
    return (w[0] - 3.0) ** 2 + 2.0 * (w[1] - 1.0) ** 2


def gradient(w):
    return np.array([2.0 * (w[0] - 3.0), 4.0 * (w[1] - 1.0)])


w = np.array([0.0, 0.0])
learning_rate = 0.2

for _ in range(1000):
    # Re-evaluate the gradient at the current position.
    grad = gradient(w)
    new_w = w - learning_rate * grad

    old_value = objective(w)
    new_value = objective(new_w)
    if new_value > old_value:
        print("The function increased. Try a smaller learning rate.")
        break

    w = new_w
    if old_value - new_value < 1e-12:
        break  # The decrease is now very small.

print("Position:", np.round(w, 4))           # [3. 1.]
print("Function value:", objective(w))       # Close to zero
```

The code uses `1e-12`, meaning $`10^{-12}`$, as its threshold for a very small decrease. The loop performs at most 1,000 updates. Try changing `learning_rate` to `0.05`: each step is shorter, so reaching the same accuracy takes more updates.

## Summary

| Topic | Question it answers |
| --- | --- |
| Partial derivatives | How does an output respond to changes in its inputs? |
| Gradient descent | How can we repeatedly move toward smaller function values? |

## Sources and illustration credits

Figure 1 is an original plot of the function in this section. Figure 2 is reproduced without changes from an external source:

- Роман Сузи: [Gradient descent method](https://commons.wikimedia.org/wiki/File:Gradient_descent_method.png), Wikimedia Commons, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

- MIT OpenCourseWare, Denis Auroux: [Functions of two variables and tangent approximation](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-a-functions-of-two-variables-tangent-approximation-and-optimization/) and [chain rule, gradient, and directional derivatives](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/pages/2.-partial-derivatives/part-b-chain-rule-gradient-and-directional-derivatives/).
