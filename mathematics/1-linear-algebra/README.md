# Getting started with linear algebra

## Resources

[3Blue1Brown (Essence of linear algebra)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

[Gilbert Strang (MIT)](https://www.youtube.com/playlist?list=PL49CF3715CB9EF31D)

[Khan Academy (Linear algebra)](https://www.khanacademy.org/math/linear-algebra)
## Introduction

Linear algebra is the study of vectors and the transformations that act on them. This is arguably one of the most important area of math that is used in a variety of fields from machine learning to economics.

We will establish a basic understanding of linear algebra and briefly go over a few linear algebra concepts that are mentioned in the [USAAIO Syllabus](https://www.usaaio.org/usa-na-aio/syllabus). For a more in depth understanding, you can find many free online resources online, such as the 3Blue1Brown video series linked in the resources above.

1. [Vectors and matrices](#1-vectors-and-matrices): represent and combine data.
2. [Linear transformations](#2-linear-transformations): understand what a matrix does.
3. [Eigenvalues and eigenvectors](#3-eigenvalues-and-eigenvectors): find directions a transformation preserves.
4. [Matrix decomposition](#4-matrix-decomposition): break a matrix into useful pieces.

## 1. Vectors and matrices

### Vectors

Suppose we want to describe a movie based on how much action and comedy it contains. We give it an action score of 2 and a comedy score of 1. These are **features**, which are numerical properties used to describe an example. A vector allows us to collect these features into a single object. For example, let $`\mathbf{x}`$ be the vector for our movie, then we can represent it as

```math
\mathbf{x}=\begin{bmatrix}2\\1\end{bmatrix}.
```

The first entry represents action, and the second represents comedy. 

There are two useful ways to picture this vector:

- **As data:** an ordered list of two feature values.
- **As geometry:** an arrow from the origin $`(0,0)`$ to $`(2,1)`$ — two steps right and one step up.

A vector with 100 features works the same way, even though we cannot draw its 100-dimensional space. We write $`\mathbf{x}\in\mathbb{R}^n`$ to mean “$`\mathbf{x}`$ has $`n`$ real-number entries.” A single number, such as 2 or −0.5, is also called a **scalar**.

### Vector Arithmetic 

**Addition** combines matching entries. Geometrically, place the second arrow at the tip of the first:

```math
\begin{bmatrix}2\\1\end{bmatrix}
+\begin{bmatrix}1\\2\end{bmatrix}
=\begin{bmatrix}3\\3\end{bmatrix}.
```

![Vector addition shown as a parallelogram on the left and a tip-to-tail path on the right, with a purple arrow representing the sum a + b.](assets/vector-addition.svg)

*Figure 1. Two ways to draw the same sum: complete a parallelogram (left), or place the arrows tip to tail (right). The letters $`\mathbf{a}`$ and $`\mathbf{b}`$ stand for any two vectors. Source: [Vector addition](https://commons.wikimedia.org/wiki/File:Vector_addition.svg) by Benjamin D. Esham, public domain.*

**Scalar multiplication** multiplies every entry by the same number:

```math
2\mathbf{x}=\begin{bmatrix}4\\2\end{bmatrix},
\qquad
-\mathbf{x}=\begin{bmatrix}-2\\-1\end{bmatrix}.
```

Multiplying by 2 doubles the arrow's length. Multiplying by −1 reverses it. Multiplying by -2 would double the length and reverse it.

The length of the vector, or **magnitude**, can be derived from the Pythagorean theorem:

```math
\|\mathbf{x}\|=\sqrt{2^2+1^2}=\sqrt{5}.
```

> **Try it:** For the vectors below, find $`\mathbf{a}+2\mathbf{b}`$.

```math
\mathbf{a}=\begin{bmatrix}1\\-2\end{bmatrix},
\qquad
\mathbf{b}=\begin{bmatrix}3\\1\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

First multiply each entry of $`\mathbf{b}`$ by 2, then add matching entries:

$`\displaystyle \mathbf{a}+2\mathbf{b} =\begin{bmatrix}1\\-2\end{bmatrix} +\begin{bmatrix}6\\2\end{bmatrix} =\begin{bmatrix}7\\0\end{bmatrix}.`$

</details>

### Unit Vectors

A **unit vector** is a vector with a magnitude (length) of exactly 1. Unit vectors are useful because they represent direction without carrying any additional magnitude.

We can turn any nonzero vector $`\mathbf{v}`$ into a unit vector by dividing it by its magnitude:

```math
\boxed{\hat{\mathbf{v}}=\frac{\mathbf{v}}{\|\mathbf{v}\|}}.
```

This process is called **normalization**, and the hat notation $`\hat{\mathbf{v}}`$ indicates a unit vector.

For example, consider the vector

```math
\mathbf{v}=\begin{bmatrix}3\\4\end{bmatrix}.
```

Its magnitude is

```math
\|\mathbf{v}\|=\sqrt{3^2+4^2}=5.
```

Dividing by its magnitude gives us

```math
\hat{\mathbf{v}}=
\begin{bmatrix}3/5\\4/5\end{bmatrix}.
```

This new vector points in exactly the same direction as the original vector but has a magnitude of 1.

> **Try it:** Find the unit vector pointing in the same direction as $`\mathbf{v}`$ below.

```math
\mathbf{v}=\begin{bmatrix}5\\12\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Find the length, then divide every entry by it:

$`\displaystyle \|\mathbf{v}\|=\sqrt{5^2+12^2}=\sqrt{169}=13, \qquad \hat{\mathbf{v}}=\frac{\mathbf{v}}{13} =\begin{bmatrix}5/13\\12/13\end{bmatrix}.`$

</details>

### Dot Product

Suppose a viewer likes action with weight 3 and comedy with weight 2. Let's represent this as $`\mathbf{w}=\begin{bmatrix}3\\2\end{bmatrix}`$.

The **dot product** multiplies matching entries, then adds the results:

```math
\mathbf{w} \cdot \mathbf{x}
=\begin{bmatrix}3\\2\end{bmatrix} \cdot \begin{bmatrix}2\\1\end{bmatrix}
=(3)(2) + (2)(1)=8.
```

This is a weighted score where each feature contributes according to its weight. 

Geometrically, the dot product also measures alignment. For two nonzero vectors, it is positive when the angle between them is less than 90°, zero when they are perpendicular, and negative when the angle is greater than 90°. 

> **Try it:** Find the dot product $`\mathbf{a}\cdot\mathbf{b}`$ for these vectors.

```math
\mathbf{a}=\begin{bmatrix}2\\-1\end{bmatrix},
\qquad
\mathbf{b}=\begin{bmatrix}3\\4\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Multiply matching entries, then add:

$`\displaystyle \mathbf{a}\cdot\mathbf{b}=(2)(3)+(-1)(4)=6-4=2.`$

</details>

## Matrices

A **matrix** is a rectangular array of numbers. Suppose we have multiple movies we want to describe, each with an action and comedy value. We can put one movie in each row and one feature in each column:

| Movie | Action | Comedy |
| --- | ---: | ---: |
| A | 2 | 1 |
| B | 1 | 3 |
| C | 3 | 2 |

This forms a matrix 

```math
X=\begin{bmatrix}2&1\\1&3\\3&2\end{bmatrix}.
```

### Shape

The **shape** of $`X`$ is $`3\times2`$: three rows, two columns. In machine learning, rows often represent examples and columns represent features.

Taking the **transpose** of $`X`$ would turn each row into a column (or each column into a row), which we represent as $`X^{\top}`$. Here,

```math
X^{\top} = \begin{bmatrix}2&1&3\\1&3&2\end{bmatrix}.
```

Notice that the shape of $`X^{\top}`$ is now $`2\times3.`$

A **square matrix** is a matrix with the same number of rows and columns, written as an $`n \times n`$ matrix.

### Matrix Arithmetic

Like vectors, matrices can be added or subtracted entry by entry if they have the same shape. Multiplying a matrix by a scalar multiplies every entry by that scalar.

> **Try it:** For this exercise, let $`A`$ and $`B`$ be the matrices below. Find $`3A-2B`$.

```math
A=\begin{bmatrix}1&2\\0&-1\end{bmatrix},
\qquad
B=\begin{bmatrix}2&0\\-1&3\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Scale each matrix, then subtract matching entries:

$`\displaystyle 3A-2B =\begin{bmatrix}3&6\\0&-3\end{bmatrix} -\begin{bmatrix}4&0\\-2&6\end{bmatrix} =\begin{bmatrix}-1&6\\2&-9\end{bmatrix}.`$

</details>

### Matrix Multiplication

Matrix–vector multiplication allows us to score all three movies at once by taking the dot product of each row of $`\mathbf{X}`$ with our weights $`\mathbf{w}`$.

```math
X\mathbf{w}
=\begin{bmatrix}2&1\\1&3\\3&2\end{bmatrix}
\begin{bmatrix}3\\2\end{bmatrix}
=\begin{bmatrix}(2)(3)+(1)(2)\\(1)(3)+(3)(2)\\(3)(3)+(2)(2)\end{bmatrix}
=\begin{bmatrix}8\\9\\13\end{bmatrix}.
```

For this viewer, movie C gets the highest score.

Now suppose a second viewer has weights $`\begin{bmatrix}1\\4\end{bmatrix}`$. We could compute $`X\mathbf{w}_2`$ separately, or we could place both viewers' weights side by side as the columns of a matrix $`W`$ and score every movie for every viewer in one step:

```math
XW
=\begin{bmatrix}2&1\\1&3\\3&2\end{bmatrix}
\begin{bmatrix}3&1\\2&4\end{bmatrix}
=\begin{bmatrix}
(2)(3)+(1)(2) & (2)(1)+(1)(4)\\
(1)(3)+(3)(2) & (1)(1)+(3)(4)\\
(3)(3)+(2)(2) & (3)(1)+(2)(4)
\end{bmatrix}
=\begin{bmatrix}8&6\\9&13\\13&11\end{bmatrix}.
```

The first column is exactly $`X\mathbf{w}`$ from before. The second column holds the second viewer's scores, and they prefer movie B. **Matrix–matrix multiplication is matrix–vector multiplication repeated for each column.**

In general, the entry in row $`i`$, column $`j`$ of $`AB`$ is the dot product of **row $`i`$ of $`A`$** with **column $`j`$ of $`B`$**. Above, row 2 (movie B) dotted with column 2 (viewer 2) gives $`(1)(1)+(3)(4)=13`$.

This is where the shape rule comes from. A dot product needs two vectors of the same length, so each row of $`A`$ must be as long as each column of $`B`$:

```math
\underbrace{A}_{m\times n}\underbrace{B}_{n\times p}
=\underbrace{AB}_{m\times p}.
```

The inner dimensions ($`n`$) must match, and the outer dimensions give the shape of the result. Here, $`X`$ is $`3\times 2`$ (3 movies, 2 features) and $`W`$ is $`2\times 2`$ (2 features, 2 viewers), so $`XW`$ is $`3\times 2`$: one score per movie per viewer.

> **Try it:** Use these new matrices $`A`$ and $`B`$ to find $`AB`$.

```math
A=\begin{bmatrix}1&2\\3&1\end{bmatrix},
\qquad
B=\begin{bmatrix}2&0\\1&4\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Each output entry is the dot product of a row of $`A`$ with a column of $`B`$:

$`\displaystyle AB =\begin{bmatrix}(1)(2)+(2)(1)&(1)(0)+(2)(4)\\(3)(2)+(1)(1)&(3)(0)+(1)(4)\end{bmatrix} =\begin{bmatrix}4&8\\7&4\end{bmatrix}.`$

</details>

### Identity Matrix

The **identity matrix** $`I`$ is the matrix equivalent of the number 1. It has ones on its main diagonal and zeros everywhere else. For example,

```math
I=\begin{bmatrix}1&0\\0&1\end{bmatrix}.
```

Multiplying by an identity matrix of the appropriate shape leaves a matrix or vector unchanged: $`AI=IA=A`$ for a square matrix $`A`$, and $`I\mathbf{x}=\mathbf{x}`$.

## 2. Linear transformations

We can also think of a matrix as a function that takes a vector as input and produces another vector. For an $`m\times n`$ matrix $`A`$, multiplying by $`A`$ maps a vector from $`\mathbb{R}^n`$ to $`\mathbb{R}^m`$.

For example, consider the matrix

```math
A=\begin{bmatrix}2&1\\1&2\end{bmatrix}.
```

Applying $`A`$ to our movie vector gives us

```math
A\mathbf{x}=\begin{bmatrix}2&1\\1&2\end{bmatrix}
\begin{bmatrix}2\\1\end{bmatrix}
=\begin{bmatrix}5\\4\end{bmatrix}.
```

Notice that this is also a weighted sum of the columns of $`A`$:

```math
2\begin{bmatrix}2\\1\end{bmatrix}
+1\begin{bmatrix}1\\2\end{bmatrix}
=\begin{bmatrix}5\\4\end{bmatrix}.
```

The columns of $`A`$ tell us where the standard basis vectors $`\begin{bmatrix}1\\0\end{bmatrix}`$ and $`\begin{bmatrix}0\\1\end{bmatrix}`$ land. A matrix can stretch, rotate, reflect, or even collapse space.

A transformation is **linear** if it preserves addition and scalar multiplication. Matrix multiplication satisfies both: $`A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}`$ and $`A(c\mathbf{v})=cA\mathbf{v}`$.

![Animation of two vectors and their sum being stretched horizontally, showing that transforming their sum gives the same result as adding the transformed vectors.](assets/linearity.gif)

*Figure 2. Watch the red sum arrow: stretching the sum gives the same result as adding the stretched green and blue arrows. The animation calls its transformation $`f`$, so it shows $`f(\mathbf{a}+\mathbf{b})=f(\mathbf{a})+f(\mathbf{b})`$. This example is a horizontal stretch. Source: [Streckung der Summe zweier Vektoren](https://commons.wikimedia.org/wiki/File:Streckung_der_Summe_zweier_Vektoren.gif) by Stefanhuber1993, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

Multiplying two transformation matrices combines their transformations. In $`AB\mathbf{x}`$, we apply $`B`$ first, then $`A`$.

### Span, Linear Independence, and Rank

A weighted sum of vectors is called a **linear combination**. The **span** of a set of vectors is the set of all possible linear combinations of those vectors.

Vectors are **linearly independent** if none of them can be written as a linear combination of the others. A **basis** is a set of linearly independent vectors that spans a space. The number of vectors in a basis is the **dimension** of that space.

The **rank** of a matrix is the dimension of the space spanned by its columns (its **column space**). For example, the two columns of $`A`$ are independent and span the entire plane, so $`A`$ has rank 2.

In contrast, the columns of

```math
B=\begin{bmatrix}1&2\\1&2\end{bmatrix}
```

point in the same direction. They span only a line, so $`B`$ has rank 1. Applying $`B`$ collapses two-dimensional space into one dimension.

> **Try it:** Do the vectors below span a line or the whole plane? Are they linearly independent? What is the rank of the matrix $`C`$ whose columns are these vectors?

```math
\mathbf{u}=\begin{bmatrix}1\\2\end{bmatrix},
\qquad
\mathbf{v}=\begin{bmatrix}2\\4\end{bmatrix},
\qquad
C=\begin{bmatrix}1&2\\2&4\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Since $`\mathbf{v}=2\mathbf{u}`$, the vectors are **linearly dependent**. Every linear combination is a multiple of $`\mathbf{u}`$, so they span the line $`y=2x`$. There is only one independent column direction, so $`C`$ has **rank 1**.

</details>

### The Determinant

The **determinant** is a scalar associated with a square matrix that describes how the matrix scales space under a linear transformation. We write the determinant of a matrix $`A`$ as $`\det(A)`$.

For a $`2\times2`$ matrix, the determinant is calculated as

```math
\boxed{\det\left(\begin{bmatrix}a&b\\c&d\end{bmatrix}\right)=ad-bc}.
```

For example, consider our matrix $`A`$:

```math
A=\begin{bmatrix}2&1\\1&2\end{bmatrix}.
```

Its determinant is

```math
\det(A)=(2)(2)-(1)(1)=3.
```

Geometrically, this means that applying $`A`$ to any region of two-dimensional space multiplies its area by a factor of 3.

The determinant tells us several important things about a transformation:

- $`\det(A)>0`$: the original orientation of space is preserved.
- $`\det(A)<0`$: the orientation of space is reversed.
- $`\det(A)=0`$: space collapses into a lower dimension.
- $`|\det(A)|`$: the factor by which area (in 2D) or volume (in 3D) is scaled.

If the determinant is zero, the transformation loses information and cannot be reversed. Such a matrix is called **singular**.

Therefore, a square matrix is invertible if and only if

```math
\boxed{\det(A)\neq0}.
```

> **Try it:** Find the determinant of the matrix below.

```math
M=\begin{bmatrix}3&1\\2&4\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Use $`ad-bc`$:

$`\displaystyle \det(M)=(3)(4)-(1)(2)=12-2=10.`$

</details>

### Inverse Matrices

An **inverse matrix** reverses a transformation. If a square matrix $`A`$ has an inverse, written as $`A^{-1}`$, then

```math
\boxed{A^{-1}A=AA^{-1}=I}.
```

For a $`2\times2`$ matrix, the inverse is given by

```math
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}
=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix},
```

provided that the determinant $`ad-bc`$ is nonzero. For our matrix $`A`$,

```math
A^{-1}=\frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}.
```

Applying $`A^{-1}`$ to our transformed vector recovers the original vector:

```math
A^{-1}\begin{bmatrix}5\\4\end{bmatrix}
=\frac13\begin{bmatrix}6\\3\end{bmatrix}
=\begin{bmatrix}2\\1\end{bmatrix}.
```

A matrix is **invertible** if it has an inverse. For an $`n\times n`$ matrix, this means its determinant is nonzero, its rank is $`n`$, and its columns are linearly independent. Our matrix $`B`$ is not invertible because its transformation collapses space. Different inputs can produce the same output, so there is no way to uniquely recover the original input.

A square matrix $`Q`$ whose columns are orthonormal is called an **orthogonal matrix**. It satisfies $`Q^TQ=I`$, so its inverse is simply its transpose: $`Q^{-1}=Q^T`$.

> **Try it:** Find $`M^{-1}`$ for the matrix below.

```math
M=\begin{bmatrix}2&1\\1&1\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

The determinant is $`(2)(1)-(1)(1)=1`$, so the inverse exists. Swap the diagonal entries, negate the other two entries, and divide by the determinant:

$`\displaystyle M^{-1}=\frac11\begin{bmatrix}1&-1\\-1&2\end{bmatrix} =\begin{bmatrix}1&-1\\-1&2\end{bmatrix}.`$

You can check your result by multiplying $`MM^{-1}`$; it gives the identity matrix.

</details>

### Systems of Linear Equations

Matrices also allow us to write systems of linear equations in a compact form. For example,

```math
\begin{aligned}
2x+y&=5\\
x+2y&=4
\end{aligned}
\qquad\Longleftrightarrow\qquad
\begin{bmatrix}2&1\\1&2\end{bmatrix}
\begin{bmatrix}x\\y\end{bmatrix}
=\begin{bmatrix}5\\4\end{bmatrix}.
```

In general, we write a system as $`A\mathbf{x}=\mathbf{b}`$. If $`A`$ is invertible, we can solve for $`\mathbf{x}`$ by multiplying both sides by $`A^{-1}`$:

```math
\boxed{\mathbf{x}=A^{-1}\mathbf{b}}.
```

In our example, the unique solution is $`x=2`$ and $`y=1`$. If a square matrix is singular, a system can have no solutions or infinitely many solutions. In particular, $`A\mathbf{x}=\mathbf{0}`$ has a nonzero solution exactly when the square matrix $`A`$ is singular.

> **Try it:** Solve this system for $`x`$ and $`y`$.

```math
\begin{aligned}
x+y&=5\\
2x-y&=1
\end{aligned}
```

<details>
<summary>Check your answer</summary>

Add the equations to eliminate $`y`$: $`3x=6`$, so $`x=2`$. Substitute into $`x+y=5`$ to get $`y=3`$.

In matrix form, the solution checks out:

$`\displaystyle \begin{bmatrix}1&1\\2&-1\end{bmatrix} \begin{bmatrix}2\\3\end{bmatrix} =\begin{bmatrix}5\\1\end{bmatrix}.`$

</details>

## 3. Eigenvalues and eigenvectors

Most vectors change direction (rotate) under a matrix. But some special vectors stay on the line they started on. They may stretch, shrink, reverse, or collapse to zero.

For a square matrix $`A`$, a **nonzero** vector $`\mathbf{v}`$ is an **eigenvector** if

```math
\boxed{A\mathbf{v}=\lambda\mathbf{v}}.
```

The scalar $`\lambda`$ (the Greek letter “lambda”) is its **eigenvalue**. The equation says that, for this particular vector, applying the matrix does the same thing as scaling it by $`\lambda`$.

Use our matrix $`A`$ again:

```math
\begin{bmatrix}2&1\\1&2\end{bmatrix}\begin{bmatrix}1\\1\end{bmatrix}
=\begin{bmatrix}3\\3\end{bmatrix}
=3\begin{bmatrix}1\\1\end{bmatrix}.
```

So $`\begin{bmatrix}1\\1\end{bmatrix}`$ is an eigenvector with eigenvalue 3. Along this diagonal, everything stretches by a factor of 3.

![Animation of A = [[2, 1], [1, 2]]: blue vectors parallel to (1, 1) stretch by 3, violet vectors parallel to (1, -1) stay unchanged, and red vectors change direction.](assets/eigenvectors-extended.gif)

*Figure 3. This animation uses exactly our matrix $`A`$. Blue arrows lie along an eigenvector direction and stretch by 3; violet arrows lie along the other eigenvector direction and keep their length. Red arrows change direction. The animation then reverses to replay the transformation. Source: [Eigenvectors-extended](https://commons.wikimedia.org/wiki/File:Eigenvectors-extended.gif) by Lucas Vieira (LucasVB), public domain.*

### Finding eigenvalues and eigenvectors

So far, we found an eigenvector by choosing a vector and seeing what happened to it. But how can we find eigenvalues and eigenvectors systematically?

Start with the defining equation:

```math
A\mathbf{v}=\lambda\mathbf{v}.
```

Since the identity matrix $`I`$ leaves any vector unchanged ($`I\mathbf{v}=\mathbf{v}`$), we can rewrite the equation as

```math
A\mathbf{v}=\lambda I\mathbf{v}.
```

We introduce the identity matrix because $`A`$ is a matrix, while $`\lambda`$ is a scalar. Multiplying $`\lambda`$ by $`I`$ turns it into a matrix of the same dimensions as $`A`$, allowing us to subtract them. Moving everything to the left and factoring out $`\mathbf{v}`$ gives us

```math
\boxed{(A-\lambda I)\mathbf{v}=\mathbf{0}}.
```

Remember that an eigenvector must be nonzero. If $`A-\lambda I`$ were invertible, the only solution would be $`\mathbf{v}=\mathbf{0}`$.

Therefore, $`A-\lambda I`$ must be singular. Since a square matrix is singular exactly when its determinant is zero,

```math
\boxed{\det(A-\lambda I)=0}.
```

This is called the **characteristic equation**, and its solutions are the eigenvalues of $`A`$.

#### Step 1: Find the eigenvalues

Using our matrix $`A`$ again:

```math
A=\begin{bmatrix}2&1\\1&2\end{bmatrix}.
```

Subtract $`\lambda I`$:

```math
\begin{aligned}
A-\lambda I
&=\begin{bmatrix}2&1\\1&2\end{bmatrix}
-\begin{bmatrix}\lambda&0\\0&\lambda\end{bmatrix}\\
&=\begin{bmatrix}2-\lambda&1\\1&2-\lambda\end{bmatrix}.
\end{aligned}
```

Notice that subtracting $`\lambda I`$ only changes the diagonal entries.

Now take the determinant and set it equal to zero:

```math
\begin{aligned}
(2-\lambda)(2-\lambda)-1&=0\\
(2-\lambda)^2-1&=0\\
\lambda^2-4\lambda+3&=0\\
(\lambda-3)(\lambda-1)&=0.
\end{aligned}
```

Therefore, our two eigenvalues are

```math
\boxed{\lambda_1=3,\qquad\lambda_2=1}.
```

The polynomial $`\lambda^2-4\lambda+3`$ is called the **characteristic polynomial**.

> **Try it:** Find the eigenvalues of this new practice matrix $`C`$. You will use the same matrix in the next exercise.

```math
C=\begin{bmatrix}4&1\\2&3\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

Set the characteristic polynomial equal to zero:

$`\displaystyle \begin{aligned} \det(C-\lambda I)&=(4-\lambda)(3-\lambda)-2\\ &=\lambda^2-7\lambda+10\\ &=(\lambda-5)(\lambda-2)=0. \end{aligned}`$

The eigenvalues are $`\lambda=5`$ and $`\lambda=2`$.

</details>

#### Step 2: Find the eigenvectors

Now that we know the eigenvalues, we can substitute each one into

```math
(A-\lambda I)\mathbf{v}=\mathbf{0}
```

and solve for the corresponding eigenvectors.

**For $`\lambda=3`$:**

```math
\begin{bmatrix}-1&1\\1&-1\end{bmatrix}
\begin{bmatrix}x\\y\end{bmatrix}
=\begin{bmatrix}0\\0\end{bmatrix}.
```

This gives us the system

```math
\begin{aligned}
-x+y&=0\\
x-y&=0.
\end{aligned}
```

Both equations tell us that $`y=x`$. Therefore, any nonzero vector of the form

```math
\boxed{\mathbf{v}=t\begin{bmatrix}1\\1\end{bmatrix},
\qquad t\neq0}
```

is an eigenvector with eigenvalue 3.

**For $`\lambda=1`$:**

```math
\begin{bmatrix}1&1\\1&1\end{bmatrix}
\begin{bmatrix}x\\y\end{bmatrix}
=\begin{bmatrix}0\\0\end{bmatrix}.
```

Both equations give us

```math
x+y=0,
```

so $`y=-x`$. Therefore, any nonzero vector of the form

```math
\boxed{\mathbf{v}=t\begin{bmatrix}-1\\1\end{bmatrix},
\qquad t\neq0}
```

is an eigenvector with eigenvalue 1.

We have now found both of our eigenvalues and their corresponding eigenvectors. Along the line $`y=x`$, vectors stretch by a factor of 3. Along the line $`y=-x`$, vectors remain unchanged.

> **Try it:** Using the same practice matrix $`C`$ from the previous exercise, find an eigenvector for each eigenvalue. Remember that an eigenvector must be nonzero.

```math
C=\begin{bmatrix}4&1\\2&3\end{bmatrix}.
```

<details>
<summary>Check your answer</summary>

For $`\lambda=5`$, solve

$`\displaystyle (C-5I)\begin{bmatrix}x\\y\end{bmatrix} =\begin{bmatrix}-1&1\\2&-2\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix} =\begin{bmatrix}0\\0\end{bmatrix}.`$

Both rows give $`y=x`$, so one eigenvector is $`\begin{bmatrix}1\\1\end{bmatrix}`$.

For $`\lambda=2`$, solve

$`\displaystyle (C-2I)\begin{bmatrix}x\\y\end{bmatrix} =\begin{bmatrix}2&1\\2&1\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix} =\begin{bmatrix}0\\0\end{bmatrix}.`$

Both rows give $`y=-2x`$, so one eigenvector is $`\begin{bmatrix}1\\-2\end{bmatrix}`$. Any nonzero multiple of either answer is also a valid eigenvector for its corresponding eigenvalue.

</details>

## 4. Matrix decomposition

Factoring $`12=3\cdot4`$ expresses one number as a product. A **matrix decomposition**, or factorization, expresses one matrix as a product of matrices with useful structure.

There are several decompositions for different jobs. We will focus on **eigendecomposition**, which uses the special directions above, and **singular value decomposition**, which also works for rectangular data matrices.

### Eigendecomposition

If an $`n\times n`$ matrix has $`n`$ linearly independent eigenvectors — none can be made by combining the others — they form a basis. Put them in the columns of $`P`$, and put the matching eigenvalues on the diagonal of $`D`$:

```math
A=PDP^{-1}.
```

A **diagonal matrix** has zeros away from its main diagonal, so it scales coordinates separately. The **inverse** $`P^{-1}`$ undoes $`P`$. Read this decomposition from right to left:

1. $`P^{-1}`$ expresses the input using the eigenvector directions.
2. $`D`$ scales each of those coordinates by its eigenvalue.
3. $`P`$ converts back to the original coordinates.

For our running example, one choice is

```math
P=\begin{bmatrix}1&-1\\1&1\end{bmatrix},
\qquad
D=\begin{bmatrix}3&0\\0&1\end{bmatrix},
\qquad
P^{-1}=\frac12\begin{bmatrix}1&1\\-1&1\end{bmatrix}.
```

You can follow $`\mathbf{x}=[2,1]^T`$ through the three steps:

```math
\begin{bmatrix}2\\1\end{bmatrix}
\xrightarrow{P^{-1}}\begin{bmatrix}1.5\\-0.5\end{bmatrix}
\xrightarrow{D}\begin{bmatrix}4.5\\-0.5\end{bmatrix}
\xrightarrow{P}\begin{bmatrix}5\\4\end{bmatrix}.
```

That is exactly the result of $`A\mathbf{x}`$ from Section 2. The decomposition reveals that the apparent mixing is just independent scaling when viewed in the right coordinates.

This form requires enough independent eigenvectors; some square matrices do not have them. Real **symmetric** matrices, meaning $`A=A^T`$, always have a full set of real, mutually perpendicular eigenvectors. Our example is symmetric.

### Singular value decomposition (SVD)

Every real $`m\times n`$ matrix has a **singular value decomposition (SVD)**:

```math
\boxed{A=U\Sigma V^T}.
```

The symbol $`\Sigma`$ is the Greek capital letter “sigma.” In the full SVD, the shapes are

```math
\underbrace{A}_{m\times n}
=\underbrace{U}_{m\times m}
\underbrace{\Sigma}_{m\times n}
\underbrace{V^T}_{n\times n}.
```

For a square 2D example, think of three geometric steps:

| Factor, applied right to left | What it does |
| --- | --- |
| $`V^T`$ | Rotates or reflects the input to align useful directions with the axes |
| $`\Sigma`$ | Stretches or shrinks along those axes |
| $`U`$ | Rotates or reflects into the output orientation |

The columns of $`U`$ and $`V`$ are perpendicular unit-length vectors, called **singular vectors**. These matrices preserve lengths and angles. The diagonal entries of $`\Sigma`$ are nonnegative **singular values**, conventionally listed from largest to smallest. For rectangular matrices, $`\Sigma`$ also handles the change in dimension by dropping or adding coordinates. Zero singular values collapse directions. MIT's [SVD lecture](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/index.html) develops this factorization.

![An SVD diagram shows a circle becoming an ellipse either directly under M or through three steps: rotation V*, scaling Sigma, and rotation U.](assets/singular-value-decomposition.svg)

*Figure 4. Follow the arrows down, right, then up: rotate, scale, and rotate again. The graphic illustrates the shear $`M=\begin{bmatrix}1&1\\0&1\end{bmatrix}`$. Its $`V^{\ast}`$ means $`V^T`$ for real matrices, and $`\sigma_1,\sigma_2`$ are the singular values. Source: [Singular-Value-Decomposition](https://commons.wikimedia.org/wiki/File:Singular-Value-Decomposition.svg) by Georg-Johann, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

Returning to our running matrix $`A=\begin{bmatrix}2&1\\1&2\end{bmatrix}`$, the factors are especially friendly:

```math
U=V=\frac{1}{\sqrt{2}}\begin{bmatrix}1&-1\\1&1\end{bmatrix},
\qquad
\Sigma=\begin{bmatrix}3&0\\0&1\end{bmatrix}.
```

The singular values happen to equal the eigenvalues here. **That is not true in general:** eigenvalues can be negative or even non-real; singular values are always real and nonnegative. SVD also works when $`A`$ is rectangular and has no eigendecomposition of the form above.

### Low-rank approximation

The **rank** of a matrix is the number of independent directions in its output. It also equals the number of nonzero singular values.

SVD lets us approximate a matrix by keeping only its largest $`k`$ singular values and the matching singular vectors:

```math
A\approx A_k=U_k\Sigma_k V_k^T.
```

Here $`U_k`$ and $`V_k`$ contain the first $`k`$ columns, and $`\Sigma_k`$ contains the retained singular values. This gives a matrix of rank at most $`k`$. Truncated SVD gives the smallest sum of squared entry-by-entry errors among all matrices of rank at most $`k`$. See Gilbert Strang's [lecture on SVD and its ordered pieces](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-6-singular-value-decomposition-svd/).

For our matrix, keeping only the singular value 3 gives

```math
A_1
=3\begin{bmatrix}1/\sqrt{2}\\1/\sqrt{2}\end{bmatrix}
\begin{bmatrix}1/\sqrt{2}&1/\sqrt{2}\end{bmatrix}
=\begin{bmatrix}1.5&1.5\\1.5&1.5\end{bmatrix}.
```

This keeps the stretch along $`[1,1]^T`$ and discards the other direction. It loses some information: each entry differs from the original by 0.5. Keeping both singular values reconstructs $`A`$ exactly.

For a large matrix, storing the three small factors can save space. A $`1000\times800`$ matrix contains 800,000 numbers. With $`k=20`$, the factors need $`1000\cdot20+20+800\cdot20=36{,}020`$ numbers, storing just the diagonal of $`\Sigma_k`$. The saving comes from storing the factors instead of the full reconstructed matrix.

This is useful for compressing images represented as pixel matrices and reducing the number of features in ML. PCA can be computed directly from the SVD of a **centered data matrix**, with the right singular vectors supplying its feature directions. See the [scikit-learn decomposition guide](https://scikit-learn.org/stable/modules/decomposition.html). Smaller singular values contribute less to reconstruction, but they are not automatically noise; choosing what to discard depends on the task.

## Try the ideas in Python

This optional example requires Python and NumPy (`python -m pip install numpy`). In NumPy, `@` performs matrix multiplication, `*` multiplies corresponding entries, and `.T` transposes a matrix. We use one-dimensional arrays for vectors here; NumPy handles them directly in these products.

```python
import numpy as np

X = np.array([[2, 1], [1, 3], [3, 2]])
w = np.array([3, 2])
print("Movie scores:", X @ w)                 # [8 9 13]

A = np.array([[2.0, 1.0], [1.0, 2.0]])
x = np.array([2.0, 1.0])
print("Transformed x:", A @ x)                # [5. 4.]

# eigh is designed for real symmetric matrices such as A.
eigenvalues, eigenvectors = np.linalg.eigh(A)
print("Eigenvalues:", eigenvalues)           # [1. 3.]
# Column i of eigenvectors matches eigenvalues[i].
v = eigenvectors[:, -1]
print("Eigenvector check:", np.allclose(A @ v, eigenvalues[-1] * v))

U, s, Vt = np.linalg.svd(A, full_matrices=False)
print("Singular values:", s)                 # [3. 1.]
print("Reconstruction check:", np.allclose(A, U @ np.diag(s) @ Vt))

A1 = U[:, :1] @ np.diag(s[:1]) @ Vt[:1, :]
print("Rank-1 approximation:\n", A1)         # [[1.5 1.5]
                                             #  [1.5 1.5]]
```

Both checks should print `True`. NumPy returns singular values as a vector `s`; `np.diag(s)` builds the diagonal matrix. It returns $`V^T`$ directly as `Vt`. The reduced SVD requested here omits extra rows or columns needed only in the full rectangular form. You may see an eigenvector with the opposite sign from the one in the lesson; it represents the same direction and is equally valid.

## Connect the four ideas

| Idea | Question it answers | ML connection |
| --- | --- | --- |
| Vectors and matrices | How do we organize and combine numbers? | Features, datasets, weighted scores |
| Linear transformations | What does multiplying by a matrix do? | Mix input features into new coordinates |
| Eigenvalues and eigenvectors | Which directions does a square matrix preserve? | Understand variation through covariance matrices |
| Matrix decomposition | Can we express a matrix using simpler operations? | PCA, compression, low-rank approximation |

When you meet a matrix in an ML model, ask: **What are its shape, inputs, and outputs? What happens to a simple vector when I multiply by it?** Those questions turn a grid of numbers into something you can reason about.

## Sources and illustration credits

All four graphics were created by the authors credited below and obtained from Wikimedia Commons. They are reproduced unchanged, with descriptive local filenames. Local copies keep the lesson's images available without an external image host; each image retains its listed license or public-domain status.

| Graphic | Creator and original source | License / status |
| --- | --- | --- |
| [Vector addition](assets/vector-addition.svg) | Benjamin D. Esham — [Vector addition.svg](https://commons.wikimedia.org/wiki/File:Vector_addition.svg) | Public domain |
| [Linearity animation](assets/linearity.gif) | Stefanhuber1993 — [Streckung der Summe zweier Vektoren.gif](https://commons.wikimedia.org/wiki/File:Streckung_der_Summe_zweier_Vektoren.gif) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Eigenvector animation](assets/eigenvectors-extended.gif) | Lucas Vieira (LucasVB) — [Eigenvectors-extended.gif](https://commons.wikimedia.org/wiki/File:Eigenvectors-extended.gif) | Public domain |
| [SVD diagram](assets/singular-value-decomposition.svg) | Georg-Johann — [Singular-Value-Decomposition.svg](https://commons.wikimedia.org/wiki/File:Singular-Value-Decomposition.svg) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |

The linked references offer additional explanations and animations:

- Grant Sanderson, 3Blue1Brown: [Vectors, what even are they?](https://www.3blue1brown.com/lessons/vectors/), [Linear transformations and matrices](https://www.3blue1brown.com/lessons/linear-transformations/), and [Eigenvectors and eigenvalues](https://www.3blue1brown.com/lessons/eigenvalues/).
- Gilbert Strang, MIT OpenCourseWare: [Lecture 29: Singular value decomposition](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/index.html) and [Lecture 6: Singular Value Decomposition (SVD)](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-6-singular-value-decomposition-svd/).
- scikit-learn documentation: [PCA reference](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html) and [decomposition guide](https://scikit-learn.org/stable/modules/decomposition.html).
