# Vector Differential Operators: Gradient, Divergence and Curl

A field in a mathematical sense is some function which can be defined within some domain $D$, we will examine fields in two and three spatial dimensions, 
(but this can be extended to more later as required), therefore $D \subset \mathbb{R}^2$ or $D \subset \mathbb{R}^3$ respectively.  If $D$ is not specified, then 
we assume the whole of the space is being used as the domain.

In a physical sense, a field is some physical quantity which has a value at every point within a space, examples of which include temperature, distances, velocities, 
accelerations, forces, electric and magnetic fields.  

One important distinction to make between fields is whether they are <b>Scalar</b>, <b>Vector</b> or some other (e.g. <b>Tensor</b> although this is beyond 
the scope of this course).	

## Scalar and Vector Fields

### Scalar Fields
A scalar field is a physical quantity which has some value (or magnitude) but contains no information about direction, at every point ${\bf r} = (x, \,y, \,z)$ 
within a domain. Physical examples include *pressure*, *density* and *temperature*.  Mathematically we can write this as a function $\phi = \phi({\bf r})$.    We can 
picture scalar fields in {numref}`scalarfield`, where the value of the scalar could be plotted as a surface or contour plot.

```{figure} ../figures/scalarfieldexample.png
---
name: scalarfield
---
<b> Left Pane:</b> An example of a two-dimensional scalar field, $\phi(x,\, y) = \exp(-(x^2+y^2))$ (plotted in green on the $z$ axis) defined 
over the domain $D\,:\,x^2 + y^2 \leq 1$ (shown in red on the $(x,\,y)$ plane),
<b> Right Pane:</b> Contour lines of the scalar field, showing lines of constant $\phi$ in blue, within the domain $D$.
```

### Vector Fields
A vector field is a physical quantity which has both magnitude and direction, at every point ${\bf r} = (x, \,y, \,z)$ within a domain.  Physical 
examples include *velocity*, *force*, *electric field* and *magnetic field*.  Mathematically we can write this as a function $\bf A(r)$ such that:

```{math}
{\bf A(r)} = 
\begin{pmatrix}
 A_x \,({\bf r})\\
 A_y \,({\bf r})\\
 A_z \,({\bf r}) 
\end{pmatrix}
```

We can picture vector fields in {numref}`vectorfield`, outlining a vector field 

```{figure} ../figures/vectorfieldexample.png
---
name: vectorfield
---
The vector field $\displaystyle {\bf A(r)} = \frac{1}{10}\begin{pmatrix}
 x\\
 y^2
\end{pmatrix}$ over the domain $D\,:\,x^2 + y^2 \leq 1$ (shown in red on the $(x,\,y)$ plane)
```

## The Gradient

Now that we have defined fields, which can vary according to different parameters at every point within a domain, we can begin to apply 
our toolkit of mathematical tools, here calculus.  

We can find the partial derivatives of fields in a similar way to functions, 

````{admonition} Worked example 
:class: seealso 
Find the $x,\, y$ derivatives for the fields:
```{math}
\phi = \exp(-(x^2+y^2)), \qquad  {\bf A(r)} = \frac{1}{10}\begin{pmatrix}
 x\\
 y^2
\end{pmatrix}
```

```{math}
\partial_x \phi &=  -2x\,\exp(-(x^2+y^2)) \\
\partial_y \phi &=  -2y\,\exp(-(x^2+y^2)) \\
\partial_x {\bf A(r)} &=  \frac{1}{10}\begin{pmatrix}
 1\\
 0
\end{pmatrix} \\
\partial_y {\bf A(r)} &=  \frac{1}{10}\begin{pmatrix}
 0\\
 2y
\end{pmatrix} 
```
```` 

These partial derivatives measure the change of $\phi$ along the directions of $x$ or $y$, but can we calculate the derivative of $\phi$ along some 
general direction, characterised by a unit vector $\hat{\mathbf{u}}$:

```{math}
\hat{\mathbf{u}} = \begin{pmatrix}
 u_x\\
 u_y\\
 u_z
\end{pmatrix} 
```
We need a directional derivative, which can tell us about the changes in $\phi$ along each component of $\hat{\mathbf{u}}$.  This leads us to the gradient
operator:
```{math}
\nabla = \begin{pmatrix}
 \partial/\partial x \\
 \partial/\partial y \\
 \partial/\partial z 
\end{pmatrix} = \frac{\partial}{\partial x} \, \mathbf{e_x} + \frac{\partial }{\partial y} \, \mathbf{e_y}+ \frac{\partial}{\partial z} \, \mathbf{e_z}
```
which as an operator needs to act on a scalar field:
```{math}
\nabla \phi = \begin{pmatrix}
 \partial\phi/\partial x \\
 \partial\phi/\partial y \\
 \partial\phi/\partial z 
\end{pmatrix} = \frac{\partial \phi}{\partial x} \, \mathbf{e_x} + \frac{\partial \phi}{\partial y} \, \mathbf{e_y}+ \frac{\partial \phi}{\partial z} \, \mathbf{e_z}
```
We see that this is now a vector field, which we can resolve in the $\hat{\mathbf{u}}$ direction:

```{math}
\hat{\mathbf{u}} \cdot \nabla \phi
```

which is our <b>directional derivative</b> of $\phi$ in the $\hat{\mathbf{u}}$ direction, which we often write as $\nabla_{\hat{\mathbf{u}}} \phi$.  

Looking at this expression further:

```{math}
|\nabla_{\hat{\mathbf{u}}} \phi| = \hat{\mathbf{u}} \cdot \nabla \phi = |\hat{\mathbf{u}}||\nabla \phi|\cos (\theta) = |\nabla \phi|\cos (\theta)
```

-  $|\nabla_{\hat{\mathbf{u}}} \phi|$ is maximised when $\theta = 0$ - The gradient $\nabla \phi$ of a scalar field $\phi$ always points toward the 
direction of maximum increase of $\phi$ (i.e. a maxima).  

- $|\nabla_{\hat{\mathbf{u}}} \phi|$ is zero when $\theta = \pi/2$, i.e. tangential surfaces, which would be given by $\phi({\bf r}) = \text{constant}$ - this 
is always therefore one dimension lower than the dimension of the problem (therefore in 3D these would be surface areas and in 2D they would be contour lines).

We can always take some surface $z = z(x,\,y)$ and convert it into a scalar field $\phi$ with some surface normal ${\bf n} = \nabla \phi$.


````{admonition} Worked example
:class: seealso 
Consider $\phi = \exp(-(x^2+y^2))$ defined over the domain $x^2 + y^2 \leq 1$, find $\nabla \phi$.  
```{math}
\nabla \phi = \begin{pmatrix}
 -2x\,\exp(-(x^2+y^2)) \\
 -2y\,\exp(-(x^2+y^2))
\end{pmatrix} = -2\,\exp(-(x^2+y^2)) \begin{pmatrix}
 x \\
 y
\end{pmatrix}
```
We see that for all $x,\, y$ within the domain, the vector will be directed inwards, as we see in {numref}`scalarfieldgradient`.

```{figure} ../figures/scalarfieldgradient.png
---
name: scalarfieldgradient
---
Gradients $\nabla \phi$ for a scalar field $\phi({\bf r}) = \exp(-(x^2+y^2))$ at a few different points along the contour plot (denoted 
$\bf r=r_0$).  The gradients are perpendicular to the contour lines and point toward the direction of the largest increase of $\phi$, 
which from the surface plot in {numref}`scalarfield` we know is a maxima.
```

The gradient of $\phi(x,\,y,\,z)$ will therefore be perpendicular to the surface $\phi=c$, and we can use this to find the tangent plane 
to the surface at a given point. 
````

````{admonition} Further worked examples
:class: seealso, dropdown

1\. Find the gradient of the function $f(x,\,y,\,z) = xyz$ at the point $(−2,\,3,\,4)$ and find the directional 
derivative of this function in the direction ${\bf v} = (3, \,-4, \,12)$.   

We can find $\nabla f$:

```{math}
\nabla f = \begin{pmatrix}yz \\ xz \\ xy\end{pmatrix} \Rightarrow \nabla f\Bigg|_{(−2,\,3,\,4)} = \begin{pmatrix} 12 \\ -8 \\ -6\end{pmatrix}
```
and therefore the directional derivative is given by:
```{math}
\frac{1}{|{\bf v}|}{\bf v} \cdot \nabla f\Bigg|_{(−2,\,3,\,4)} \Rightarrow 
\frac{1}{\sqrt{3^2 + 4^2 + 12^2}} \begin{pmatrix} 3 \\ -4 \\ 12 \end{pmatrix}\cdot \begin{pmatrix} 12 \\ -8 \\ -6\end{pmatrix} = -\frac{4}{13}
```


2\. Find the tangent plane for the surface 
```{math}
z = x^3−y^3−2xy+2
```
at $x=y=1$.

This equation means we can write $\phi = x^3−y^3−2xy+2 - z = 0$ and therefore:
```{math}
{\bf n} = \nabla \phi = \begin{pmatrix} 3x^2 - 2y \\ -3y^2 - 2x \\ -1 \end{pmatrix}
```

The gradient of $z = z(x,\,y)$ will be perpendicular to the contours of $z$, projected in the $(x,\,y)$ plane, 
as illustrated in {numref}`quiver`.

```{figure} ../figures/quiver.png
---
name: quiver
---
A contour plot of the surface $z = x^3−y^3−2xy+2$, together with the gradient field given by $\nabla \phi = (3x^2−2y,\,−3y^2−2x,\,-1)$.
```

We can see that the gradient field vectors map out the stationary points on the function.

If we want to find the equation of the resulting tangent surface at a $x=y=1$ we find $z = 0$:
```{math}
A:(1,\,1,\,0)
```
then we know that the scalar form of the tangent plane, which must satisfy ${\bf n}\cdot ({\bf r}- {\bf r_0}) = 0$ means:
```{math}
{\bf n}|_A &=  \begin{pmatrix} 3-2\\-3-2\\-1 \end{pmatrix} = \begin{pmatrix} 1\\-5\\-1 \end{pmatrix} \\
{\bf n}\cdot ({\bf r}- {\bf r_0}) = 0 &\Rightarrow  \begin{pmatrix} 1\\-5\\-1 \end{pmatrix} \cdot\begin{pmatrix} x-1\\y-1\\z-0 \end{pmatrix} =  0 \\
&\Rightarrow x - 5y - z  =-4
```
````

## Total Differential

Recall from our discussions about partial derivatives, we can also define a <em>scalar total differential</em> for a scalar field $f(x,\,y,\,z)$:
```{math}
\mathrm{d}f(x,\,y,\,z) = \frac{\partial f}{\partial x} \mathrm{d} x + \frac{\partial f}{\partial y} \mathrm{d} y + \frac{\partial f}{\partial z} \mathrm{d} z
```
which measures the infinitesimal change of  $\phi$ as we change $x, \,y,\,z$ by infinitesimal amounts $\mathrm{d}x, \,\mathrm{d}y,\, \mathrm{d}z$.  
Likewise we can can the vectorial line element:
```{math}
\mathrm{d}{\bf r} = \begin{pmatrix} \mathrm{d}x \\\mathrm{d}y\\ \mathrm{d}z\end{pmatrix} = \mathbf{e_x}\, \mathrm{d}x  + \mathbf{e_y}\, \mathrm{d}y  + \mathbf{e_z} \, \mathrm{d}z 
```
to write the total differential in a slightly more compact notation:
```{math}
\mathrm{d}f = \nabla f \cdot \mathrm{d}{\bf r}
```
To find the <em>vector total differential</em>, we can just use the multi-variate chain rule expression for a vectorised variable $\mathbf{A} = \mathbf{A}(x,\,y,\,z)$:
```{math}
\mathrm{d}\mathbf{ A}(x,\,y,\,z) = \frac{\partial \mathbf{ A} }{\partial x} \mathrm{d} x + \frac{\partial \mathbf{ A} }{\partial y} \mathrm{d} y + \frac{\partial \mathbf{ A} }{\partial z} \mathrm{d} z
```

## The Gradient in Cylindrical and Spherical Coordinates

The gradient operator does not need to be specified in Cartesian coordinates, we can also look at it in other 
coordinate systems too.

Using the result $\mathrm{d}f = \nabla f \cdot \mathrm{d}{\bf r}$, we can examine the change in $\mathrm{d}{\bf r}$ over 
different systems of coordinates, which will tell us how $\nabla \phi$ will be different.

### Cylindrical Polar Coordinates

By taking $f = f(R,\,\phi,\,z)$, then here the vectorial line element has the form:
```{math}
\mathrm{d}{\bf r} = \mathbf{e_R}\, \mathrm{d}R + \mathbf{e_\phi}\,R\,\mathrm{d}\phi + \mathbf{e_z} \,\mathrm{d}z
```
and looking at what we expect to get $\mathrm{d}f$ from the multi-variate chain rule:
```{math}
\mathrm{d}f = \frac{\partial f}{\partial R} \mathrm{d}R + \frac{\partial f}{\partial \phi} \mathrm{d} \phi + \frac{\partial f}{\partial z} \mathrm{d} z
```
so for $\mathrm{d}f = \nabla f \cdot \mathrm{d}{\bf r}$ to match, we must have a gradient operator to be of the form:
```{math}
\nabla f = \mathbf{e_R}\, \frac{\partial f}{\partial R}  + \mathbf{e_\phi}\,\frac{1}{R}\,\frac{\partial f}{\partial \phi}  + \mathbf{e_z} \,\frac{\partial f}{\partial z} 
```

### Spherical Polar Coordinates

By taking $f = f(r,\,\theta,\,\phi)$, then here the vectorial line element has the form:
```{math}
\mathrm{d}{\bf r} = \mathbf{e_r} \,\mathrm{d}r + \mathbf{e_\theta}\,r\,\mathrm{d}\theta + \mathbf{e_\phi} \,r\,\sin(\theta)\,\mathrm{d}\phi
```
and looking at what we expect to get $\mathrm{d}f$ from the multi-variate chain rule:
```{math}
\mathrm{d}f = \frac{\partial f}{\partial r} \mathrm{d} r + \frac{\partial f}{\partial \theta} \mathrm{d} \theta + \frac{\partial f}{\partial \phi} \mathrm{d} \phi
```
so for $\mathrm{d}f = \nabla f \cdot \mathrm{d}{\bf r}$ to match, we must have a gradient operator to be of the form:
```{math}
\nabla f = \mathbf{e_r}\, \frac{\partial f}{\partial r}  + \mathbf{e_\theta}\,\frac{1}{r}\,\frac{\partial f}{\partial \theta}  + \mathbf{e_\phi} \,\frac{1}{r\sin(\theta)}\,\frac{\partial f}{\partial \phi} 
```


A very good resource for all these expressions can be found at 
<a href="https://en.wikipedia.org/wiki/Del_in_cylindrical_and_spherical_coordinates" target="_blank">Del in cylindrical and spherical coordinates</a>

## Divergence

If we start with a vector field ${\bf A(r)} = A_x({\bf r})\,\mathbf{e_x} + A_y({\bf r})\,\mathbf{e_y} + A_z({\bf r})\,\mathbf{e_z} $, then we can define the quantity 
$\nabla\cdot {\bf A(r)}$, i.e. taking the scalar product of the gradient operator with vector field ${\bf A(r)} $ which since the gradient vector is a differential 
operator, means the expression has the form:

```{math}
\nabla\cdot {\bf A(r)} = \partial_x\, A_x + \partial_y\, A_y + \partial_z\, A_z
```

This is often known as the <b>Divergence</b> of ${\bf A}$ or $\text{div}\,{\bf A}$.  Note that in the case of operators we need to be a little careful of the 
ordering of the terms, since ${\bf A(r)}\cdot \nabla$ would give:

```{math}
{\bf A(r)} \cdot \nabla= A_x\,\partial_x  + A_y\,\partial_y  + A_z\,\partial_z  
```

which is also a differential operator, waiting to act on another term, which we apply on the right. 

Lets see the effect of this on two vector fields ${\bf A_1(r)} = \begin{pmatrix} x \\ y \\ 0\end{pmatrix}, \,{\bf A_2(r)} = \begin{pmatrix} y \\ -x \\ 0\end{pmatrix}$:

```{math}
\nabla \cdot {\bf A_1} &=  \partial_x\, x + \partial_y\, y + \partial_z\, 0 = 2 \\
\nabla \cdot {\bf A_2} &=  \partial_x\, y - \partial_y\, x + \partial_z\, 0 = 0 
```
which we can visualise in {numref}`div`.

```{figure} ../figures/div.png
---
name: div
---
Plotting the vector field ${\bf A_1}$ which has non-zero divergence.
```

We can see that the origin here really plays the role of a centre of the divergence, the field lines all appear to flow outwards, because here $\nabla \cdot {\bf A} > 0$.  In the case of 
$\nabla \cdot {\bf A} < 0$, field lines would flow into a point and there would be a <em>convergence</em> of the field. 


### Divergence in Cylindrical Coordinates
In cylindrical polar coordinates, we have the additional complication that the unit vectors:
```{math}
 \mathbf{e_R}  = \begin{pmatrix} 
\cos(\phi) \\ 
\sin(\phi) \\ 
0
\end{pmatrix}, \qquad  \mathbf{e_\phi } = \begin{pmatrix} 
-\sin(\phi) \\ 
\cos(\phi)\\ 
0
\end{pmatrix},  \qquad \mathbf{e_z} = 
\begin{pmatrix} 
0 \\ 
0\\ 
1\end{pmatrix} \\
```
are now not all constant, so in fact when we apply the derivative operator, we need to do any derivatives *ahead* of the dot product:

```{math}
\nabla \cdot {\bf A} &= \left(\mathbf{e_R}\, \frac{\partial }{\partial R}  + \frac{\mathbf{e_\phi }}{R}\,\frac{\partial }{\partial \phi}  + \mathbf{e_z} \,\frac{\partial }{\partial z}  \right) \cdot \left( A_R\,\mathbf{e_R} + A_\phi\,\mathbf{e_\phi} + A_z\,\mathbf{e_z}\right) \\
&=\mathbf{e_R}\cdot \left(\frac{\partial (A_R\,\mathbf{e_R})}{\partial R} + \frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial R}  + \frac{\partial (A_z\,\mathbf{e_z})}{\partial R} \right) \\ 
&+ \frac{\mathbf{e_\phi}}{R}\cdot\left(\frac{\partial (A_R\,\mathbf{e_R})}{\partial \phi} + \frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial \phi} + \frac{\partial (A_z\,\mathbf{e_z})}{\partial \phi}  \right) \\ 
&+ \mathbf{e_z}\cdot \left(\frac{\partial (A_R\,\mathbf{e_R})}{\partial z}  + \frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial z} +\frac{\partial (A_z\,\mathbf{e_z})}{\partial z}  \right) 
```

So whereas the first and third sets of terms here will not have additional terms, the middle set of terms will be more complicated, because $\mathbf{e_R} = \mathbf{e_R} (\phi), \, \mathbf{e_\phi} = \mathbf{e_\phi} (\phi)$.

We find that:
```{math}
\frac{\partial \mathbf{e_R}}{\partial \phi} = \begin{pmatrix} -\sin(\phi) \\ \cos(\phi)\end{pmatrix} = \mathbf{e_\phi}, 
\qquad \frac{\partial \mathbf{e_\phi}}{\partial \phi} = \begin{pmatrix} -\cos(\phi) \\ -\sin(\phi)\end{pmatrix} = - \mathbf{e_R}
```
which means that:
```{math}
\nabla \cdot {\bf A} &= \mathbf{e_R}\cdot \left(\frac{\partial (A_R)}{\partial R}\,\mathbf{e_R} + \frac{\partial (A_\phi)}{\partial R} \,\mathbf{e_\phi} + \frac{\partial (A_z)}{\partial R} \,\mathbf{e_z}\right) 
\\ &+ \frac{\mathbf{e_\phi}}{R}\cdot\left(\frac{\partial (A_R)}{\partial \phi}\,\mathbf{e_R} + A_R \,\mathbf{e_\phi} + \frac{\partial (A_\phi)}{\partial \phi}\,\mathbf{e_\phi} - A_\phi\,\mathbf{e_R} + \frac{\partial (A_z)}{\partial \phi} \,\mathbf{e_z} \right) 
\\ &+ \mathbf{e_z}\cdot \left(\frac{\partial (A_R)}{\partial z}\,\mathbf{e_R} + \frac{\partial (A_\phi)}{\partial z}\,\mathbf{e_\phi} +\frac{\partial (A_z)}{\partial z} \,\mathbf{e_z} \right) \\
&= \frac{\partial (A_R)}{\partial R} + \frac{1}{R}\frac{\partial (A_\phi)}{\partial \phi} + \frac{A_R}{R} + \frac{\partial (A_z)}{\partial z} \\
\Rightarrow \nabla \cdot {\bf A}&= \frac{1}{R}\frac{\partial (R\,A_R)}{\partial R} + \frac{1}{R}\frac{\partial (A_\phi)}{\partial \phi}  + \frac{\partial (A_z)}{\partial z}
```

If we consider a vector in cylindrical coordinates, a vector with constant coefficients, e.g. $\displaystyle {\bf A} = \begin{pmatrix} a\\b\\c \end{pmatrix}$ will have non-zero divergence if 
and only if the $A_R \neq 0$, since:
```{math}
\nabla \cdot {\bf A} = \frac{1}{R}\frac{\partial (R\,a)}{\partial R} + \frac{1}{R}\frac{\partial b}{\partial \phi}  + \frac{\partial c}{\partial z} = \frac{a}{R}
```

### Divergence in Spherical Coordinates
In spherical polar coordinates, we also have the additional complication that the unit vectors:
```{math}
 \mathbf{e_r}  = \begin{pmatrix} 
\cos(\phi)\,\sin(\theta) \\ 
\sin(\phi)\,\sin(\theta) \\ 
\cos(\theta)
\end{pmatrix}, \qquad  \mathbf{e_\theta } = \begin{pmatrix} 
\cos(\phi)\,\cos(\theta) \\ 
\sin(\phi)\,\cos(\theta) \\ 
-\sin(\theta)
\end{pmatrix},  \qquad \mathbf{e_\phi} = 
\begin{pmatrix} 
-\sin(\phi) \\ 
\cos(\phi)\\ 
0
\end{pmatrix} \\
```
are now not all constant, so we need to do any derivatives *ahead* of the dot product:

```{math}
\nabla \cdot {\bf A} &= \left(\mathbf{e_r}\, \frac{\partial }{\partial r}  
+ \frac{\mathbf{e_\theta }}{r}\,\frac{\partial }{\partial \theta}  
+ \frac{\mathbf{e_\phi}}{r\sin(\theta)} \,\frac{\partial }{\partial \phi} 
 \right) \cdot \left( A_r\,\mathbf{e_r} + A_\theta\,\mathbf{e_\theta} + A_\phi\,\mathbf{e_\phi}\right) \\
 &=\mathbf{e_r}\cdot \left(\frac{\partial (A_r\,\mathbf{e_r})}{\partial r} + \frac{\partial (A_\theta\,\mathbf{e_\theta})}{\partial r}  + \frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial r} \right) 
\\ &+ \frac{\mathbf{e_\theta}}{r}\cdot\left(\frac{\partial (A_r\,\mathbf{e_r})}{\partial \theta} + \frac{\partial (A_\theta\,\mathbf{e_\theta})}{\partial \theta} + \frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial \theta}  \right) 
\\ &+ \frac{\mathbf{e_\phi}}{r\,\sin(\theta)}\cdot \left(\frac{\partial (A_r\,\mathbf{e_r})}{\partial \phi}  + \frac{\partial (A_\theta\,\mathbf{e_\theta})}{\partial \phi} +\frac{\partial (A_\phi\,\mathbf{e_\phi})}{\partial \phi}  \right) 
```
So whereas the first set of terms here will not have additional terms, the second and third set of terms will be more complicated, because $\mathbf{e_r} = \mathbf{e_r} (\theta,\, \phi), \, \mathbf{e_\theta} = \mathbf{e_\theta}(\theta,\,\phi),\, \mathbf{e_\phi} = \mathbf{e_\phi} (\theta,\,\phi)$.

We find that:
```{math}
\frac{\partial \mathbf{e_r}}{\partial \theta} &= \begin{pmatrix} 
\cos(\phi)\,\cos(\theta) \\ 
\sin(\phi)\,\cos(\theta) \\ 
-\sin(\theta)
\end{pmatrix} = \mathbf{e_\theta}, 
\qquad 
\frac{\partial \mathbf{e_\theta}}{\partial \theta} = \begin{pmatrix} 
-\cos(\phi)\,\sin(\theta) \\ 
-\sin(\phi)\,\sin(\theta) \\ 
-\cos(\theta)
\end{pmatrix} = - \mathbf{e_r},
\qquad
\frac{\partial \mathbf{e_\phi}}{\partial \theta} = \begin{pmatrix} 
0 \\ 
0 \\ 
0
\end{pmatrix} 
\\
\frac{\partial \mathbf{e_r}}{\partial \phi} &= \begin{pmatrix} 
-\sin(\phi)\,\sin(\theta) \\ 
\cos(\phi)\,\sin(\theta)\\ 
0
\end{pmatrix} = \sin(\theta)\,\mathbf{e_\phi}, 
\qquad 
\frac{\partial \mathbf{e_\theta}}{\partial \phi} = \begin{pmatrix} 
-\sin(\phi)\,\cos(\theta) \\ 
\cos(\phi)\,\cos(\theta)\\ 
0
\end{pmatrix} = \cos(\theta)\,\mathbf{e_\phi},\\
\frac{\partial \mathbf{e_\phi}}{\partial \phi} &= \begin{pmatrix} 
-\cos(\phi) \\ 
-\sin(\phi) \\ 
0
\end{pmatrix} = - (\sin(\theta)\,\mathbf{e_r} + \cos(\theta)\,\mathbf{e_\theta}),
```
which means that:
```{math}
\nabla \cdot {\bf A} &= \mathbf{e_r}\cdot \left(\frac{\partial (A_r)}{\partial r}\,\mathbf{e_r} + \frac{\partial (A_\theta)}{\partial r} \,\mathbf{e_\theta} + \frac{\partial (A_\phi)}{\partial r} \,\mathbf{e_\phi}\right) 
\\ &+ \frac{\mathbf{e_\theta}}{r}\cdot\left(\frac{\partial (A_r)}{\partial \theta}\,\mathbf{e_r} + A_r \,\mathbf{e_\theta} + \frac{\partial (A_\theta)}{\partial \theta}\,\mathbf{e_\theta} - A_\theta\,\mathbf{e_r} + \frac{\partial (A_\phi)}{\partial \theta} \,\mathbf{e_\phi} \right) 
\\ &+ \frac{\mathbf{e_\phi}}{r\,\sin(\theta)}\cdot \left(\frac{\partial (A_r)}{\partial \phi}\,\mathbf{e_r} + A_r\,\sin(\theta)\,\mathbf{e_\phi} + \frac{\partial (A_\theta)}{\partial \phi}\,\mathbf{e_\theta} \right.\\
&\left.\qquad \qquad + A_\theta\,\cos(\phi)\,\mathbf{e_\phi} +\frac{\partial (A_\phi)}{\partial \phi} \,\mathbf{e_\phi} - A_\phi(\mathbf{e_r}\,\sin(\theta) + \mathbf{e_\theta}\,\cos(\theta)) \right) \\
&= \frac{\partial (A_r)}{\partial r} + 2\frac{A_r}{r} + \frac{1}{r}\frac{\partial (A_\theta)}{\partial \theta} + \frac{A_\theta\,\cos(\theta)}{r\,\sin(\theta)} + \frac{1}{r\,\sin(\theta)}\frac{\partial (A_\phi)}{\partial \phi} \\
\Rightarrow \nabla \cdot {\bf A}&= \frac{1}{r^2}\frac{\partial (r^2\,A_r)}{\partial r} + \frac{1}{r\,\sin(\theta)}\,\frac{\partial (\sin(\theta)\,A_\theta)}{\partial \theta}  + \frac{1}{r\,\sin(\theta)}\,\frac{\partial (A_\phi)}{\partial \phi}
```

## Curl

We can likewise take a vector field ${\bf A(r)} $ and here take the vector product with the gradient operator $\nabla\times {\bf A(r)}$, which has components:

```{math}
\nabla\times {\bf A(r)} = 
\begin{vmatrix} \mathbf{e_x} & \mathbf{e_y} & \mathbf{e_z}\\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ A_x & A_y & A_z\end{vmatrix}
= \begin{pmatrix} \partial_y\, A_z - \partial_z\, A_y \\ \partial_z\, A_x - \partial_x\, A_z \\ \partial_x\, A_y - \partial_y\, A_x  \end{pmatrix}
```

which is know as the <b>Curl</b> or <b>Rotation</b> of the vector field $\bf A(r)$ or $\text{curl}\,{\bf A(r)}$.

To see the effects of these, lets consider again ${\bf A_1(r)} = \begin{pmatrix} x \\ y \\ 0\end{pmatrix}, \,{\bf A_2(r)} = \begin{pmatrix} y \\ -x \\ 0\end{pmatrix}$:

```{math}
\nabla \times {\bf A_1} &=  \begin{pmatrix} \partial_y\, 0 + \partial_z\, x \\ \partial_z\, y - \partial_x\, 0 \\ \partial_x\, y - \partial_y\, x  \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 0 \end{pmatrix} \\
\nabla \times {\bf A_2} &=  \begin{pmatrix} \partial_y\, 0 + \partial_z\, x \\ \partial_z\, y - \partial_x\, 0 \\ \partial_x\, x + \partial_y\, y  \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 2 \end{pmatrix}
```

which we can visualise in {numref}`curl`.  

```{figure} ../figures/curl.png
---
name: curl
---
Plotting the vector field ${\bf A_2}$ which has non-zero curl.
```

We note that "centre" of this rotation is at the origin and that $\nabla \times {\bf A_2}$ points in the $z$ direction.  We define this rotation as following the right 
hand rule, depicted in {numref}`righthandcurl`, curling the fingers on our right hand around and the thumb pointing in the direction of the vector.

```{figure} ../figures/Rhandrule.png
---
name: righthandcurl
---
The right hand rule for a curl field
```

We can see that a linear combination of vector fields $\bf A_1 + A_2$ would produce a vector field with <em>both</em> divergence and curl, which is shown in {numref}`divcurl`.

```{figure} ../figures/divcurl.png
---
name: divcurl
---
The effect of adding a divergence (curl free) field (left hand figure) to a curl (divergence free) field (middle figure) is shown in the right hand figure.
```

We can use the product rule as well as the rules following scalar and vector products to find a variety of vector calculus relations:
```{math}
\nabla(\phi\,\psi) &=  \psi(\nabla \phi) + \phi(\nabla \psi)\\
\nabla \cdot(\phi {\bf A}) &=  (\nabla \phi)\cdot {\bf A} + \phi(\nabla \cdot {\bf A})\\
\nabla \times(\phi {\bf A}) &=  (\nabla \phi)\times {\bf A} + \phi(\nabla \times {\bf A})\\
\nabla \cdot ({\bf A \times B}) &=  (\nabla \times {\bf A})\cdot {\bf B} - {\bf A}\cdot(\nabla \times {\bf B})\\
\nabla \times ({\bf A \times B}) &=  (\nabla \cdot {\bf B} + {\bf B}\cdot \nabla)\,{\bf A} - (\nabla \cdot {\bf A}+ {\bf A}\cdot \nabla)\,{\bf B}
```

### Curl in Cylindrical Coordinates

As with the divergence, the variation of the unit vectors causes additional complexity in calculating the curl:
```{math}
\nabla \times {\bf A} = \left(\mathbf{e_R}\, \frac{\partial }{\partial R} + \frac{\mathbf{e_\phi }}{R}\,\frac{\partial }{\partial \phi}  + \mathbf{e_z} \,\frac{\partial }{\partial z} 
 \right) \times \left( A_R\,\mathbf{e_R} + A_\phi\,\mathbf{e_\phi} + A_z\,\mathbf{e_z}\right)
```

which given our expressions for variation of unit vectors with coordinate variables means:

```{math}
\nabla \times {\bf A} &= \mathbf{e_R}\times \left(\frac{\partial (A_R)}{\partial R}\,\mathbf{e_R} + \frac{\partial (A_\phi)}{\partial R} \,\mathbf{e_\phi} + \frac{\partial (A_z)}{\partial R} \,\mathbf{e_z}\right) 
\\ &+ \frac{\mathbf{e_\phi}}{R}\times\left(\frac{\partial (A_R)}{\partial \phi}\,\mathbf{e_R} + A_R \,\mathbf{e_\phi} + \frac{\partial (A_\phi)}{\partial \phi}\,\mathbf{e_\phi} - A_\phi\,\mathbf{e_R} + \frac{\partial (A_z)}{\partial \phi} \,\mathbf{e_z} \right) 
\\ &+ \mathbf{e_z}\times \left(\frac{\partial (A_R)}{\partial z}\,\mathbf{e_R} + \frac{\partial (A_\phi)}{\partial z}\,\mathbf{e_\phi} +\frac{\partial (A_z)}{\partial z} \,\mathbf{e_z} \right) \\
```
Given the cylic nature of unit vectors and their orthogonality:
```{math}
\mathbf{e_R} \times \mathbf{e_\phi} &= \mathbf{e_z}\\
\mathbf{e_\phi} \times \mathbf{e_z} &= \mathbf{e_R}\\
\mathbf{e_z} \times \mathbf{e_R} &= \mathbf{e_\phi}\\
\mathbf{e_R} \times \mathbf{e_R} &= \mathbf{e_\phi} \times \mathbf{e_\phi} = \mathbf{e_z} \times \mathbf{e_z} = 0
```
means we find that:
```{math}
\nabla \times {\bf A} &= \left(\frac{\partial (A_\phi)}{\partial R} \,\mathbf{e_z} - \frac{\partial (A_z)}{\partial R} \,\mathbf{e_\phi}\right) 
+ \left(-\frac{1}{R}\frac{\partial (A_R)}{\partial \phi}\,\mathbf{e_z} + \frac{A_\phi}{R}\,\mathbf{e_z} + \frac{1}{R}\frac{\partial (A_z)}{\partial \phi} \,\mathbf{e_R} \right) \\
&+ \left(\frac{\partial (A_R)}{\partial z}\,\mathbf{e_\phi} - \frac{\partial (A_\phi)}{\partial z}\,\mathbf{e_R}\right)\\
\Rightarrow \nabla \times {\bf A}&= \left(\frac{1}{R}\,\frac{\partial A_z}{\partial \phi} - \frac{\partial A_\phi}{\partial z} \right)\,\mathbf{e_R} + \left(\frac{\partial A_R}{\partial z} - \frac{\partial A_z}{\partial R}\right)\,\mathbf{e_\phi} + \frac{1}{R}\left(\frac{\partial (R\,A_\phi)}{\partial R}-\frac{\partial A_R}{\partial \phi}\right)\,\mathbf{e_z}
```

### Curl in Spherical Coordinates

In a similar fashion to the cylindrical polar coordinates, we need to consider how the unit vectors change under differentiation first before 
applying the cross product, therefore:
```{math}
\nabla \times {\bf A} &= \left(\mathbf{e_r}\, \frac{\partial }{\partial r}  
+ \frac{\mathbf{e_\theta }}{r}\,\frac{\partial }{\partial \theta}  
+ \frac{\mathbf{e_\phi}}{r\sin(\theta)} \,\frac{\partial }{\partial \phi} 
 \right) \times \left( A_r\,\mathbf{e_r} + A_\theta\,\mathbf{e_\theta} + A_\phi\,\mathbf{e_\phi}\right) \\
 &=\mathbf{e_r}\times \left(\frac{\partial (A_r)}{\partial r}\,\mathbf{e_r} + \frac{\partial (A_\theta)}{\partial r} \,\mathbf{e_\theta} + \frac{\partial (A_\phi)}{\partial r} \,\mathbf{e_\phi}\right) 
\\ &+ \frac{\mathbf{e_\theta}}{r}\times\left(\frac{\partial (A_r)}{\partial \theta}\,\mathbf{e_r} + A_r \,\mathbf{e_\theta} + \frac{\partial (A_\theta)}{\partial \theta}\,\mathbf{e_\theta} - A_\theta\,\mathbf{e_r} + \frac{\partial (A_\phi)}{\partial \theta} \,\mathbf{e_\phi} \right) 
\\ &+ \frac{\mathbf{e_\phi}}{r\,\sin(\theta)}\times \left(\frac{\partial (A_r)}{\partial \phi}\,\mathbf{e_r} + A_r\,\sin(\theta)\,\mathbf{e_\phi} + \frac{\partial (A_\theta)}{\partial \phi}\,\mathbf{e_\theta} \right.\\
&\left.\qquad \qquad + A_\theta\,\cos(\phi)\,\mathbf{e_\phi} +\frac{\partial (A_\phi)}{\partial \phi} \,\mathbf{e_\phi} - A_\phi(\mathbf{e_r}\,\sin(\theta) + \mathbf{e_\theta}\,\cos(\theta)) \right) 
```
Given the cylic nature of unit vectors and their orthogonality:
```{math}
\mathbf{e_r} \times \mathbf{e_\theta} &= \mathbf{e_\phi}\\
\mathbf{e_\theta} \times \mathbf{e_\phi} &= \mathbf{e_r}\\
\mathbf{e_\phi} \times \mathbf{e_r} &= \mathbf{e_\theta}\\
\mathbf{e_r} \times \mathbf{e_r} &= \mathbf{e_\theta} \times \mathbf{e_\theta} = \mathbf{e_\phi} \times \mathbf{e_\phi} = 0
```
means we find that:
```{math}
\nabla \times {\bf A} &= \left(\frac{\partial (A_\theta)}{\partial r} \,\mathbf{e_\phi} - \frac{\partial (A_\phi)}{\partial r} \,\mathbf{e_\theta}\right) 
+ \left(-\frac{1}{r}\frac{\partial (A_r)}{\partial \theta}\,\mathbf{e_\phi} + \frac{A_\theta}{r}\,\mathbf{e_\phi} 
+ \frac{1}{r}\frac{\partial (A_\phi)}{\partial \theta} \,\mathbf{e_r} \right) \\
&+ \left(\frac{1}{r\,\sin(\theta)}\frac{\partial (A_r)}{\partial \phi}\,\mathbf{e_\theta} - \frac{1}{r\,\sin(\theta)}\frac{\partial (A_\theta)}{\partial \phi}\,\mathbf{e_r} - \frac{A_\phi}{r}\,\mathbf{e_\theta} 
+ \frac{A_\phi\,\cos(\theta)}{r\,\sin(\theta)}\,\mathbf{e_r}\right)\\
\Rightarrow \nabla \times {\bf A}&= \frac{1}{r\,\sin(\theta)}\left(\frac{\partial (A_\phi\,\sin(\theta))}{\partial \theta} - \frac{\partial A_\theta}{\partial \phi} \right)\,\mathbf{e_r} 
\\&+ \frac{1}{r}\left(\frac{1}{\sin(\theta)}\frac{\partial A_r}{\partial \phi} - \frac{\partial (r\,A_\phi)}{\partial r}\right)\,\mathbf{e_\theta} 
\\&+ \frac{1}{r}\left(\frac{\partial (r\,A_\theta)}{\partial r}-\frac{\partial A_r}{\partial \theta}\right)\,\mathbf{e_\phi}
```


## Second-Order Variations of Fields
We can combine two or more gradients in a vector expression, one of the most useful is to find the divergence of the gradient of a scalar field $\phi$, 
```{math}
\textrm{div grad} \,\phi = \nabla \cdot (\nabla \phi) = \nabla^2 \phi = \left(\frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}\right)\phi
```
This is sometimes also written as $\Delta\phi = \nabla^2 \phi $ and is known as the Laplacian of $\phi$.  

We can also find the divergence of the curl of a vector field:

```{math}
\text{div}\,\,\text{curl}\,{\bf A} = \nabla \cdot (\nabla \times {\bf A}) = 0
```

which holds for <em>all</em> vector fields.  Thinking again about the fields shown in {numref}`divcurl`, we can think of these two processes as complementary, 
rotation around a point compared with emergence from / convergence to a point.

Likewise if we look at the curl of a gradient field:
```{math}
\text{curl}\,\,\text{grad}\,\phi = \nabla \times \nabla \phi = 0
```
which is true for <em>all</em> scalar fields.

Also we sometimes find the curl of the curl a useful quantity:
```{math}
\nabla \times \left(\nabla \times {\bf A}\right) = \nabla \left(\nabla \cdot {\bf A} \right) - \nabla^2 {\bf A}
```

In general we can write a vector field as having two sets of components, one curl free and one divergence free, this is known as the <b>Helmholtz Decomposition</b> of a vector field:

```{math}
{\bf B} = \nabla \phi + \nabla \times {\bf A}
```
Sometimes this is written as ${\bf B} = -\nabla \phi + \nabla \times {\bf A}$ which is a convention from Physics.  $\phi$ is usually denoted the *Scalar* potential here and $A$ the *Vector* potential - again these names stem from Physics.


## Conservative and Solenoidal Vector Fields

### Conservative Vector Fields

Recall the concept of a perfect (or exact) differential where the following property holds:

```{math}
P(x,\,y)\,\mathrm{d}x + Q(x,\,y)\,\mathrm{d}y = 0 \Longleftrightarrow \frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x} 
```
where this holds because there is some function $f(x,\,y)$ which is constant such that $\mathrm{d}f = 0$ and so this expression 
is really just:
```{math}
\mathrm{d}f = \frac{\partial f}{\partial x}\,\mathrm{d}x + \frac{\partial f}{\partial y}\,\mathrm{d}y = 0
```
and the expression calculated is just:
```{math}
\frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}  = \frac{\partial^2 f}{\partial x\,\partial y}
```
There is a vector calculus generalisation of this sort of scalar function, known as the **conservative vector field**.

````{admonition} Definition
:class: notice
A conservative vector field ${\bf v}$ is one which is formed solely from the gradient of some function $f(x,\,y,\,z)$:
```{math}
{\bf v} = \nabla f
```

Such a vector field is therefore curl free:
```{math}
\nabla \times {\bf v} = \nabla \times \nabla f = 0
```

Such a vector field also has a path independent line integral (more on this property later).
````

Lets examine the case of a vector field $\bf v$ formed from the function $f(x,\,y,\,z) = xyz$, the gradient of this function is given by:
```{math}
{\bf v} = \nabla f = \begin{pmatrix} yz \\ xz \\ xy \end{pmatrix}
```

and if we take the curl of such a vector field:
```{math}
\nabla \times {\bf v} &= \begin{vmatrix} \mathbf{e_x} & \mathbf{e_y} & \mathbf{e_z} \\ \partial_x & \partial_y & \partial_z \\ yz & xz & xy\end{vmatrix} \\
&= (x - x)\,\mathbf{e_x} + (y - y)\,\mathbf{e_y} + (z - z)\,\mathbf{e_z} = 0
```
Likewise if we started with some vector field and wanted to work out if it is conservative (and if so which scalar field sourced it), we could examine 
each component and integrate, for instance if:
```{math}
{\bf v} = \begin{pmatrix} 2x\sin(y) \\ x^2\cos(y) \\ 2 \end{pmatrix}
```
then examining each component we find:
```{math}
v_x = 2x\sin(y) &\Rightarrow \phi = \int 2x\sin(y)\,\mathrm{d}x = x^2\sin(y) + a(y,\,z) \\
v_y = x^2\cos(y) &\Rightarrow \phi = \int x^2\cos(y)\,\mathrm{d}y = x^2\sin(y) + b(x,\,z) \\
v_z = 2 &\Rightarrow \phi = \int 2\,\mathrm{d}z = 2z + c(x,\,y) 
```
Comparing all three expressions we find that $f = x^2\sin(y) + 2z$ and hence ${\bf v} = \nabla f$.  

### Solenoidal Vector Fields
Just like we can have vector field that is only sourced by a gradient term (and hence only has divergence and no curl), we can have a vector field that is only sourced by a curl term (and hence only has curl and no divergence).

```{math}
\mathbf{v} = \nabla \times \mathbf{A}
```

Unless we have some additional information (or a symmetry present) it is not possible to uniquely constrain the vector field (unlike for the scalar field).  This flexibility is often called a **Gauge** freedom in Physics and is in part responsible for a large part of modern physical theories of nature.
