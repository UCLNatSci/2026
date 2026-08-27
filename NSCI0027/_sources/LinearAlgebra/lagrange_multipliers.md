# Lagrange Multipliers

## Motivation

Recall that for an unconstrained scalar field $f({\bf r})$, stationary points (candidates for maxima and minima) occur where the gradient vanishes:

$$\nabla f = {\bf 0}.$$

But in many problems we do not want the extrema of $f$ over *all* of space - we want the extrema of $f$ *subject to* some constraint. For example, we might want to know the maximum value of $f(x,y)=xy$ not everywhere, but only for points $(x,y)$ lying on the circle $x^2+y^2=8$.

At such a constrained extremum, $\nabla f$ need not vanish at all. Instead, we need a new condition - and it turns out that the gradient operator, already familiar from vector calculus, gives us exactly the tool we need.

## The Method of Lagrange Multipliers

Suppose we want to extremise $f({\bf r})$ subject to the constraint $g({\bf r})=c$ for some constant $c$. The constraint $g({\bf r})=c$ defines a curve (in 2D) or surface (in 3D) - geometrically, we are only allowed to move *along* this curve or surface, not in any direction we like.

```{admonition} Definition

Recall that $\nabla g$ is always perpendicular to the level surface $g({\bf r})=c$ (this is exactly the property used in the Vector Calculus section on the gradient, where we used $\nabla \phi$ as a surface normal). At a point on the constraint surface where $f$ is extremised *relative to the surface*, the surface of constant $f$ passing through that point must be tangent to the constraint surface - otherwise we could move along the constraint surface to increase or decrease $f$ further. This means $\nabla f$ and $\nabla g$ must be parallel at such a point:

$$\nabla f = \lambda \nabla g$$

for some scalar $\lambda$, called the **Lagrange multiplier**. Together with the constraint $g({\bf r})=c$ itself, this gives enough equations to solve for the location of the constrained extrema (and the value of $\lambda$, which we usually discard once we have found the extrema).
```

{numref}`lagrange_schematic` illustrates why this tangency condition picks out the extremum: shrinking a level curve of $f$ down towards the extreme value, the last one still touching the constraint does so at a single point of tangency, rather than crossing it.

```{figure} ../Figures/lagrange_schematic.png
---
name: lagrange_schematic
width: 500px
---
The constraint curve $g(x,y)=c$ (blue) together with several level curves of $f$ (red, dashed), here chosen to be circles centred on some point $P$. Any level curve smaller than $f_{\min}$ misses the constraint entirely, so $T$ - the point of tangency - is where $f$ is smallest on the constraint. At $T$, the gradients $\nabla f$ and $\nabla g$ lie along the same line (here pointing in opposite directions, since $\lambda<0$ at this particular point - Lagrange's condition only requires $\nabla f$ and $\nabla g$ to be proportional, not to point the same way).
```

It is often convenient to package this up into a single function, the **Lagrangian**:

$$\mathcal{L}({\bf r},\lambda) = f({\bf r}) - \lambda\left(g({\bf r})-c\right).$$

```{admonition} Note

Treating $\mathcal{L}$ as an ordinary (unconstrained) function of the variables ${\bf r}$ *and* $\lambda$, and setting $\nabla\mathcal{L}={\bf 0}$ (where now the gradient includes a partial derivative with respect to $\lambda$ too) exactly reproduces the Lagrange conditions:

$$\frac{\partial \mathcal{L}}{\partial x_i} = \frac{\partial f}{\partial x_i} - \lambda\frac{\partial g}{\partial x_i} = 0 \;\;\Longrightarrow\;\; \nabla f = \lambda \nabla g, \qquad \frac{\partial \mathcal{L}}{\partial \lambda} = -(g({\bf r})-c) = 0 \;\;\Longrightarrow\;\; g({\bf r})=c.$$

This is a useful way to remember the method: constrained optimisation of $f$ subject to $g=c$ becomes *unconstrained* optimisation of $\mathcal{L}$.
```

```{admonition} How to solve a Lagrange multiplier problem

1. Write down $\nabla f = \lambda \nabla g$ as a set of scalar equations (one per coordinate).
2. Add the constraint equation $g({\bf r}) = c$.
3. Solve the resulting system of equations for the coordinates (typically eliminating $\lambda$ first).
4. Evaluate $f$ at each solution point found, and compare the values to identify the maximum and minimum.

```

## Worked Example: One Constraint in Two Dimensions

```{admonition} Example
:class: tip

Find the extrema of $f(x,y)=xy$ subject to the constraint $x^2+y^2=8$.

**Solution**

Here $g(x,y)=x^2+y^2$ and $c=8$. We have

$$\nabla f = \begin{pmatrix}y\\x\end{pmatrix}, \qquad \nabla g = \begin{pmatrix}2x\\2y\end{pmatrix},$$

so the Lagrange condition $\nabla f = \lambda \nabla g$ gives two scalar equations:

$$y = 2\lambda x, \qquad x = 2\lambda y.$$

Dividing these two equations (assuming $x,y\neq0$):

$$\frac{y}{x} = \frac{x}{y} \quad\Longrightarrow\quad y^2=x^2 \quad\Longrightarrow\quad y=\pm x.$$

**Case $y=x$:** the constraint becomes $2x^2=8$, so $x=\pm2$, giving the points $(2,2)$ and $(-2,-2)$, at which $f=xy=4$.

**Case $y=-x$:** the constraint becomes $2x^2=8$ again, so $x=\pm2$, giving the points $(2,-2)$ and $(-2,2)$, at which $f=xy=-4$.

Comparing values, the constrained **maximum** is $f=4$ (attained at $(2,2)$ and $(-2,-2)$) and the constrained **minimum** is $f=-4$ (attained at $(2,-2)$ and $(-2,2)$).

```

{numref}`lagrange_example1` shows all four points at once: the level curves $xy=4$ and $xy=-4$ are exactly the hyperbolas tangent to the circle, and no other level curve of $f=xy$ touches the circle at all.

```{figure} ../Figures/lagrange_example1.png
---
name: lagrange_example1
width: 480px
---
The constraint circle $x^2+y^2=8$ together with the two critical level curves of $f=xy$: the hyperbola $xy=4$ (green), tangent to the circle at the two maximum points, and $xy=-4$ (orange), tangent at the two minimum points. At each tangency, $\nabla f$ and $\nabla g$ point in the same direction (here $\lambda=\tfrac12>0$ at $(2,2)$), consistent with the level curve just touching the constraint rather than crossing it.
```

## Worked Example: One Constraint in Three Dimensions

```{admonition} Example
:class: tip

Find the extrema of $f(x,y,z)=x+y+z$ subject to the constraint $x^2+y^2+z^2=1$ (i.e. on the unit sphere).

**Solution**

Here $\nabla f = \begin{pmatrix}1\\1\\1\end{pmatrix}$ and $\nabla g = \begin{pmatrix}2x\\2y\\2z\end{pmatrix}$, so $\nabla f=\lambda\nabla g$ gives

$$1=2\lambda x, \qquad 1 = 2\lambda y, \qquad 1=2\lambda z \quad\Longrightarrow\quad x=y=z=\frac{1}{2\lambda}.$$

Substituting into the constraint $x^2+y^2+z^2=1$:

$$3\left(\frac{1}{2\lambda}\right)^2=1 \quad\Longrightarrow\quad \lambda = \pm\frac{\sqrt3}{2}.$$

This gives two points, $x=y=z=\dfrac{1}{\sqrt3}$ and $x=y=z=-\dfrac{1}{\sqrt3}$, with corresponding values

$$f = \frac{3}{\sqrt3} = \sqrt3 \qquad\text{and}\qquad f = -\sqrt3$$

respectively. So the maximum value of $x+y+z$ on the unit sphere is $\sqrt3$, and the minimum is $-\sqrt3$. Geometrically, these two points are exactly where the sphere touches the planes $x+y+z=\pm\sqrt3$, which are the level surfaces of $f$ tangent to the sphere.

```

## Multiple Constraints

If we have more than one constraint, say $g_1({\bf r})=c_1$ and $g_2({\bf r})=c_2$ simultaneously, we introduce one Lagrange multiplier *per constraint*:

```{admonition} Definition

At a point extremising $f$ subject to $g_1({\bf r})=c_1$ and $g_2({\bf r})=c_2$ together,

$$\nabla f = \lambda_1 \nabla g_1 + \lambda_2 \nabla g_2$$

for some scalars $\lambda_1,\lambda_2$. Together with the two constraint equations, this gives enough equations to solve for the extrema.
```

The geometric idea is the same as before: with two constraints active simultaneously, we are restricted to moving along the *intersection* of the two constraint surfaces (typically a curve, even in 3D), and $\nabla f$ must have no component along this allowed direction of motion - which is guaranteed precisely when $\nabla f$ lies in the plane spanned by $\nabla g_1$ and $\nabla g_2$.

```{exercise}
:label: q_lagrange_cylinder

Find the extrema of $f(x,y,z) = xyz$ subject to the constraint $x+y+z=12$, with $x,y,z>0$. (*This is a classic problem: among all boxes with a fixed sum of edge lengths, which has the largest volume?*)
```

```{exercise}
:label: q_lagrange_two_constraints

Find the extrema of $f(x,y,z)=x+y+z$ subject to *both* $x^2+y^2+z^2=1$ and $x+y-z=0$ simultaneously (i.e. on the circle where the unit sphere meets this plane).
```

## Solutions

```{solution} q_lagrange_cylinder

Here $g(x,y,z)=x+y+z$ and $c=12$, so $\nabla g = \begin{pmatrix}1\\1\\1\end{pmatrix}$, while $\nabla f = \begin{pmatrix}yz\\xz\\xy\end{pmatrix}$. The condition $\nabla f=\lambda\nabla g$ gives

$$yz=\lambda, \qquad xz=\lambda, \qquad xy=\lambda.$$

From the first two, $yz=xz \Rightarrow z(y-x)=0$. Since $z\neq0$ (as $z>0$), we need $x=y$. By the same argument using the second and third equations, $y=z$. So $x=y=z$, and the constraint gives $3x=12 \Rightarrow x=4$.

The single critical point is therefore $(4,4,4)$, at which $f=4\times4\times4=64$. Since $f\to0$ as any variable approaches the boundary of the constraint region (i.e. as any of $x,y,z\to0$) while $f>0$ throughout the interior, this critical point must be the **maximum**: the box with the largest volume, given a fixed sum of edge lengths, is the cube.
```

```{solution} q_lagrange_two_constraints

Here $\nabla f = \begin{pmatrix}1\\1\\1\end{pmatrix}$, $\nabla g_1 = \begin{pmatrix}2x\\2y\\2z\end{pmatrix}$ and $\nabla g_2=\begin{pmatrix}1\\1\\-1\end{pmatrix}$. The condition $\nabla f = \lambda_1\nabla g_1 + \lambda_2\nabla g_2$ gives

$$1 = 2\lambda_1x+\lambda_2, \qquad 1=2\lambda_1y+\lambda_2, \qquad 1=2\lambda_1z-\lambda_2.$$

Subtracting the first two equations gives $2\lambda_1(x-y)=0$, so (assuming $\lambda_1\neq0$) $x=y$. Using the second constraint $x+y-z=0$ then gives $z=2x$.

Substituting $x=y,\, z=2x$ into the first constraint $x^2+y^2+z^2=1$:

$$x^2+x^2+4x^2=1 \quad\Longrightarrow\quad x^2=\frac16 \quad\Longrightarrow\quad x=\pm\frac{1}{\sqrt6}.$$

This gives two points, $(x,y,z)=\left(\frac{1}{\sqrt6},\frac{1}{\sqrt6},\frac{2}{\sqrt6}\right)$ and its negative, with

$$f = x+y+z = \frac{4}{\sqrt6} = \frac{2\sqrt6}{3}$$

at the first point, and $f=-\dfrac{2\sqrt6}{3}$ at the second. These are the maximum and minimum of $f$ on the circle where the sphere and plane intersect.
```
