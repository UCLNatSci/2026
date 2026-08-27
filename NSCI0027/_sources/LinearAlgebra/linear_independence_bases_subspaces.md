# Linear Independence, Bases and Subspaces

## Linear Dependence

Sometimes the span of a set of vectors is 'smaller' than you expect from the number of vectors, as in the picture below. This means that (at least) one of the vectors is redundant: it can be removed without affecting the span.

In each case, one vector is in the span of the others --- so it doesn’t make the span bigger.

![](dependence_vectors.png)

A set of $k$ vectors $\{v_1, \ldots, v_k\}$ is **linearly dependent** if one of the vectors can be written as a linear combination of the others.

```{admonition} Example

**Linearly dependent set of vectors**

$$\left\{\begin{pmatrix}1\\0\\0\end{pmatrix},\begin{pmatrix}0\\2\\0\end{pmatrix},\begin{pmatrix}3\\2\\0\end{pmatrix}\right\}$$

This set of three vectors are **linearly dependent** since the third vector can be written as a linear combination of the first two.

$$\begin{pmatrix}3\\2\\0\end{pmatrix} = 3\begin{pmatrix}1\\0\\0\end{pmatrix}+\begin{pmatrix}0\\2\\0\end{pmatrix}$$

**Linearly independent set of vectors**

$$\left\{\begin{pmatrix}1\\0\\0\end{pmatrix},\begin{pmatrix}1\\2\\0\end{pmatrix},\begin{pmatrix}1\\2\\3\end{pmatrix}\right\}$$

This set of three vectors are **linearly independent** since none of the vectors is a linear combination of the other two.

```
## Linear Independence 

The above formulation of linear dependence is not very easy to check. Fortunately, there is a definition of the opposite --- linear independence --- which is usually taken as the standard definition.

```{card} Definition

A set of vectors $\{v_1,\ldots,v_n\}$ is **linearly independent** if and only if the equation

$$Ax = 0$$

has only the trivial solution, where

$$A = \begin{pmatrix}|&|&&|\\v_1&v_2&\cdots&v_n\\|&|&&|\end{pmatrix}.$$

Otherwise, the set $\{v_1,\ldots,v_n\}$ is **linearly dependent**.
```

To check whether a set of vectors is linearly independent we simply form the matrix $A$ whose columns are the vectors $v_1, \ldots, v_n$ then solve $Ax = 0$. If there are any solutions *except* for $Ax = 0$ then the vectors are linearly dependent. The vector $x = 0$ is always a solution of $Ax = 0$ which is why we exclude the 'trivial solution' $x = 0$.

```{admonition} Example
:class: tip

Is the following set of vectors linearly independent?

$$\left\{\begin{pmatrix}1\\1\\1\end{pmatrix},\begin{pmatrix}1\\-1\\2\end{pmatrix},\begin{pmatrix}3\\1\\4\end{pmatrix}\right\}$$

**Solution**

This is equivalent to the homogeneous vector equation

$$x_1\begin{pmatrix}1\\1\\1\end{pmatrix} + x_2\begin{pmatrix}1\\-1\\2\end{pmatrix} + x_3\begin{pmatrix}3\\1\\4\end{pmatrix} =\begin{pmatrix}0\\0\\0\end{pmatrix}.$$

Solve this by row reducing the matrix formed from the column vectors:

$$\begin{pmatrix}1&1&3\\1&-1&1\\1&2&4\end{pmatrix} \xrightarrow{\mathrm{RREF}} \begin{pmatrix}1&0&2\\0&1&1\\0&0&0\end{pmatrix}.$$

We have one free variable $x_3$ and the solution is:

$$\begin{align*}
x_1 + 2x_3 &= 0\\
x_2 + x_3 & = 0\\
x_3 &= x_3
\end{align*}$$

Which is equivalent to 

$$\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix} = t\begin{pmatrix}-2\\-1\\1\end{pmatrix}$$

for any $t\in\mathbb{R}$.

We conclude that there are non-trivial solutions to $Ax = 0$. The three vectors are linearly dependent and equation of linear dependence is

$$-2\begin{pmatrix}1\\1\\1\end{pmatrix} - \begin{pmatrix}1\\-1\\2\end{pmatrix} + \begin{pmatrix}3\\1\\4\end{pmatrix} =\begin{pmatrix}0\\0\\0\end{pmatrix}.$$

```

## Bases

Recall that the **span** of a set of vectors is all linear combination of the vectors. If a set of vectors is linearly dependent, then we can remove one or more vectors from it without changing the span. By removing these vectors until the remaining vectors are linearly independent, we arrive at a **basis**.

```{card} Definition

Given a set of vectors $\{v_1,\ldots,v_n\}$, a **basis** for $\mathrm{Span}\{v_1,\ldots,v_n\}$ is a linearly independent set of vectors $\{w_1,\ldots,w_k\}$ such that $\mathrm{Span}\{w_1,\ldots,w_k\}=\mathrm{Span}\{v_1,\ldots,v_n\}$. 
```

It's easiest to understand this definition by following a recipe for calculating a basis.

```{admonition} How to calculate a basis

Let $\left\{v_1,\ldots,v_n\right\}$ be a set of vectors.

Then the pivot columns in the matrix

$$A = \begin{pmatrix}|&|&&|\\v_1&v_2&\cdots&v_n\\|&|&&|\end{pmatrix}.$$

form a basis for $\left\{v_1,\ldots,v_n\right\}$.

```

```{admonition} Example
:class: tip
Find a basis for

$$\left\{\begin{pmatrix}1\\1\\1\end{pmatrix},\begin{pmatrix}1\\-1\\2\end{pmatrix},\begin{pmatrix}3\\1\\4\end{pmatrix}\right\}.$$

**Solution**

Form a matrix from the vectors and reduce to echelon form. The vectors are the same as the ones in the previous example, so we already know its RREF:

$$\begin{pmatrix}\boxed{1}&0&2\\0&\boxed{1}&1\\0&0&0\end{pmatrix}.$$

This tells us that the third vector (corresponding to a free variable in the matrix $A$) can be written as a linear combination of the other two (corresponding to pivots). So we discard the third column; the remaining columns form a basis:

$\left\{\begin{pmatrix}1\\1\\1\end{pmatrix},\begin{pmatrix}1\\-1\\2\end{pmatrix}\right\}$ is a basis.

```



Having established what it means for a set of vectors to be independent and to form a basis, we can now use these ideas to describe the subspaces naturally associated with a matrix.

## Column Space

```{card} Definition

The **column space** of a matrix $A$ is the span (all linear combinations) of the columns of $A$.

$$\mathrm{Col}(A) = \mathrm{Span}\left(\left\{v_1, \ldots, v_n\right\}\right)$$

where

$$A = \begin{pmatrix}|&|&&|\\v_1&v_2&\cdots&v_n\\|&|&&|\end{pmatrix}.$$

```

```{admonition} Example
:class: tip

Calculate the column space of 
$A = \begin{pmatrix}1&1\\1&1\\1&1\end{pmatrix}$.

**Solution**

$$\mathrm{Col}(A) = \mathrm{Span}\left\{\begin{pmatrix}1\\1\\1\end{pmatrix},\begin{pmatrix}1\\1\\1\end{pmatrix}\right\} = \mathrm{Span}\left\{\begin{pmatrix}1\\1\\1\end{pmatrix}\right\}.$$

The column space of $A$ is a straight line through the origin in the direction $\begin{pmatrix}1\\1\\1\end{pmatrix}$.

```

The column space of an $m \times n$ matrix $A$ is the set of all possible values of $Ax$ for any $x$ in $\mathbb{R}^n$.

## Null Space

```{card} Definition

The **null space** of a matrix $A$ is the set of all solutions to the equation

$$Ax=0.$$

The null space of $A$ is also written $\mathrm{Null}(A)$.
```

```{admonition} Example
:class: tip

Calculate the null space of 
$A = \begin{pmatrix}1&1\\1&1\\1&1\end{pmatrix}$.

**Solution**

The reduced row echelon form of $A$ is $\begin{pmatrix}1&1\\0&0\\0&0\end{pmatrix}$.

This gives the equation $x_1 + x_2 = 0$, or $x_1 = -x_2$. Setting the free variable $x_2 = t$, this results in parametric vector form:

$$\begin{pmatrix}x_1\\x_2\end{pmatrix} = t\begin{pmatrix}-1\\1\end{pmatrix}.$$

$$\mathrm{Null}(A) = \mathrm{Span}\left\{\begin{pmatrix}-1\\1\end{pmatrix}\right\}.$$

The null space of $A$ is a straight line through the origin in the direction $\begin{pmatrix}-1\\1\end{pmatrix}$.
```

## Calculating Bases for the Null Space and Column Space

In the example above, we noticed that the column space of $A$ was the span of two vectors, but that because the two vectors were linearly dependent we could more compactly write the column space as the span of a single vector:

$$\mathrm{Col}(A) = \mathrm{Span}\left\{\begin{pmatrix}1\\1\\1\end{pmatrix},\begin{pmatrix}1\\1\\1\end{pmatrix}\right\} = \mathrm{Span}\left\{\begin{pmatrix}1\\1\\1\end{pmatrix}\right\}.$$

In fact, $\left\{\begin{pmatrix}1\\1\\1\end{pmatrix}\right\}$is a basis for the column space of $A$. It turns out that we can write a basis for the column space and null space of a matrix using its reduced row echelon form. 

```{admonition} Basis for the Column Space and Null Space

**The pivot columns of $A$ form a basis for $\mathrm{Col}(A)$.**


**The vectors in the parametric vector form of the general solution to $Ax = 0$ form a basis for $\mathrm{Null}(A)$.**
```

```{admonition} Example
:class: tip

Calculate bases for the column space and null space of

$$A = \begin{pmatrix}1&2&0&-1\\-2&-3&4&5\\2&4&0&-2\end{pmatrix}.$$

**Solution**

$$\begin{pmatrix}1&2&0&-1\\-2&-3&4&5\\2&4&0&-2\end{pmatrix} \xrightarrow{\mathrm{RREF}} \begin{pmatrix}1&0&-8&-7\\0&1&4&3\\0&0&0&0\end{pmatrix}.$$ 

The first two columns are the pivot columns, therefore the first two columns of $A$ form a basis for $\mathrm{Col}(A)$:

$$\left\{\begin{pmatrix}1\\-2\\2\end{pmatrix}, \begin{pmatrix}2\\-3\\4\end{pmatrix}\right\}.$$

To find a basis for the null space, use the RREF to write the solution to $Ax = 0$ in parametric form:

$$x = x_3\begin{pmatrix}8\\-4\\1\\0\end{pmatrix} + x_4\begin{pmatrix}7\\-3\\0\\1\end{pmatrix}$$

which gives the following basis for $\mathrm{Null}(A)$:

$$\left\{\begin{pmatrix}8\\-4\\1\\0\end{pmatrix}, \begin{pmatrix}7\\-3\\0\\1\end{pmatrix}\right\}.$$

```

```{card} Definition

The vectors in the basis of $\mathrm{Null}(A)$ found from the reduced row echelon form of $A$ are called the **special solutions** to $Ax=0$.

```

## Rank-Nullity Theorem

```{card} Definition

The number of vectors in a basis for the column space of $A$ is called the **rank** of $A$.

The number of vectors in a basis for the null space of $A$ is called the **nullity** of $A$.

```

In the previous example we saw that the rank of $A$ is the same as the number of pivots in the RREF of $A$, and the nullity of $A$ is the same as the number of free variables. The sum of these must be the number of columns in $A$, which gives us a very important result called the **rank-nullity theorem**.

```{card} The Rank-Nullity Theorem

Let $A$ be an $m \times n$ matrix. Then

$$\mathrm{Rank}(A) + \mathrm{Nullity}(A) = n.$$

```

