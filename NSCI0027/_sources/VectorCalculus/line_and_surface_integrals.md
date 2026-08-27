# Line and Surface Integrals

## Line Integrals

If we apply the total differential expression:
```{math}
:class:  notice
\nabla f \cdot \mathrm{d}\mathbf{r}= \mathrm{d}f
```
and now try to integrate this:
```{math}
\int \,\mathrm{d}f = \int\,\nabla f \cdot \mathrm{d}{\bf r}
```
we see that this can be thought of doing the scalar product between two vectors ${\bf F}$ and $\mathrm{d}{\bf r}$ 
before finally integrating:

```{math}
\int {\bf F}\cdot \mathrm{d}{\bf r}
```

We call integrals of this kind **line integrals** or otherwise called **contour integrals**.  


````{admonition} Definition
We can define:

```{math}
\int_{\mathcal{C}} {\bf F(r)} \cdot \mathrm{d}{\bf r}
```

which we call a *vector line integral*.  This is an integral through coordinate space along a contour, here denoted $\mathcal{C}$.

For some vector field:
```{math}
{\bf F(r)} = \mathrm{e_x}\,P({\bf r}) +\mathrm{e_y}\,Q({\bf r}) +\mathrm{e_z}\,R({\bf r})
```
this simplifies to:
```{math}
\int_{\mathcal{C}} {\bf F(r)} \cdot \mathrm{d}\mathbf{r}= \int_{\,\mathcal{C}} \left(P\,\mathrm{d}x + Q\,\mathrm{d}y + R\,\mathrm{d}z \right)
```
We notice that this is a scalar, found from scalar product of $\bf F$ with the differential line element $\mathrm{d}{\bf r}$ along the path $\mathcal{C}$.

We can also think about a *scalar line integral*:

```{math}
\int_{\mathcal{C}} f(r)\, \mathrm{d}r
```

where $\mathrm{d}r$ is the infinitesimal arc length element, which is given by:
```{math}
\mathrm{d} \mathbf{r}&= \mathrm{e_x}\,\mathrm{d}x +\mathrm{e_y}\,\mathrm{d}y +\mathrm{e_z}\,\mathrm{d}z\\
\mathrm{d} r &= |\mathrm{d} {\bf r}|= \sqrt{\mathrm{d}x^2 + \mathrm{d}y^2 + \mathrm{d}z^2}
``` 

If we pick a closed path through the vector field, we call this a **loop integral**:

```{math}
\oint_{\mathcal{C}} {\bf F(r)} \cdot \mathrm{d}{\bf r}
```
````

What does a line integral actually do? We can think about moving along some line which we denoted $\mathcal{C}$, broken up
into infintesimal sections $\mathrm{d} r$, as depicted in {numref}`lineintegral`.  

```{figure} ../figures/lineintegral.png
---
name: lineintegral
---
Ilustration of a line integral, with $\int_{\mathcal{C}} {\bf F}({\bf r})\cdot \mathrm{d}{\bf r}$
```




### Parameterising and Evaluating Line Integrals

Whilst our expressions for line integrals are powerful, they also do not really explain how we can go about *calculating* integrals.  
To see how we can go about this, we need to think about how to parameterise our paths (contours) through coordinate space.  Once 
we have a good way to think about parameterising our contours, we will aim to use a change of variable to evaluate the integrals.


#### Parameterising Contours

Lets think about different contours between the points $A(-1,\,1)$ and $B(1,\,1)$, as depicted in {numref}`linecontours`.


```{figure} ../figures/linecontours.png
---
name: linecontours
---
Ilustration of a three contours $C_1,\, C_2,\, C_3$ between the points $A(-1,\,1)$ and $B(1,\,1)$.
```

If we travel along contour $C_1$ which follows $y = x^2$ for $-1\leq x \leq 1$, whilst we can also travel along contour $C_2$ which takes 
$y = 1$ for $-1 \leq x \leq 1$ and $C_3$ which is a contour with the opposite direction.  These sorts of contours are problematic 
to describe using just $x,\,y$ variables and the orientation of the contours is also not well captured.  

We can use some *standard* parameterisation schemes to capture all the relevant details here:

- For straight lines over points $(x_0,\, y_0,\, z_0)$ to $(x_1,\, y_1,\, z_1)$, we can parameterise this contour using:
```{math}
x &= x_0 (1-t) + x_1 t\\
y &= y_0 (1-t) + y_1 t\\
z &= z_0 (1-t) + z_1 t
```
where $0 \leq t \leq 1$.  

````{admonition} Worked example
:class: seealso
For the contour $C_2$ between $A(-1,\,1)$ and $B(1,\,1)$, we can see that with $0 \leq t \leq 1$:
```{math}
x &= 2t-1 \\
y &= 1
```

and for the contour $C_3$ between $B(1,\,1)$ and $A(-1,\,1)$, we can see that with $0 \leq t \leq 1$:
```{math}
x &= 1-2t \\
y &= 1
```

````

- For functions $y = f(x)$ over range $a \leq x \leq b$, i.e. over $(a,\, f(a)) \rightarrow b,\, f(b)$, we can parameterise 
using $a \leq t \leq b$:
```{math}
y &= f(t) \\
x &= t
```
We note that here we can also go in the opposite orientation $(b,\, f(b)) \rightarrow (a,\, f(a))$ over the same range $a \leq t \leq b$ by substituting $t \to a+b-t$ (when the range is symmetric about $t=0$, i.e. $b=-a$, this simplifies to the substitution $t \to -t$).
````{admonition} Worked example
:class: seealso
For the contour $C_1$ between $A(-1,\,1)$ and $B(1,\,1)$, we can see that with $-1 \leq t \leq 1$:
```{math}
y &= t^2 \\
x &=t
```
and in order to reverse the contour direction we can just switch $x = t \rightarrow x = -t$.  
````

- For a circular path (or circular arc) between points $(a,\, b)$ and $(c,\, d)$ such that $a^2 + b^2 = c^2 + d^2 = r^2$, 
we can parameterise using $ t_i \leq t \leq t_f$:
```{math}
x &= r\,\cos(t) \\
y &= r\,\sin(t)
``` 


For scalar line integrals, the direction we travel along the contour does not change the result:
```{math}
\int_{-\mathcal{C}}f\,\mathrm{d}r = \int_{\mathcal{C}} f\,\mathrm{d}r
```
this is because the length element $\mathrm{d}r = |\mathrm{d}{\bf r}|$ is taken from the magnitude of a vector, so any 
changes in the orientation are washed out in this.

For vector line integrals, the direction we travel along the contour **does** change the result:
```{math}
\int_{-\mathcal{C}} {\bf F}\cdot \,\mathrm{d}\mathbf{r}= -\int_{\mathcal{C}} {\bf F}\cdot \,\mathrm{d}\mathbf{r}
```
and given that for $Q = R = 0$, we can do a line integral in $x$, or similarly for $y$ or $z$:
```{math}
\int_{-\mathcal{C}} P({\bf r})\,\mathrm{d}x &= -\int_{\mathcal{C}} P({\bf r})\,\mathrm{d}x\\
\int_{-\mathcal{C}} Q({\bf r})\,\mathrm{d}y &= -\int_{\mathcal{C}} Q({\bf r})\,\mathrm{d}y\\
\int_{-\mathcal{C}} R({\bf r})\,\mathrm{d}z &= -\int_{\mathcal{C}} R({\bf r})\,\mathrm{d}z
```


#### Evaluating Line Integrals
If we can find one variable $t$ which will effectively parameterise the path through the (scalar or vector) field, then our 
expression simplify:
```{math}
\int_{\mathcal{C}} f({\bf r})\,\mathrm{d}r = \int_{t=a}^{t=b} \left(f({\bf r}(t))\,\frac{\mathrm{d}r}{\mathrm{d}t}\right)\,\mathrm{d}t \\
\int_{\mathcal{C}} {\bf F}({\bf r})\cdot \mathrm{d}\mathbf{r}= \int_{t=a}^{t=b} \left({\bf F}({\bf r}(t))\cdot\frac{\mathrm{d}{\bf r}}{\mathrm{d}t} \right)\,\mathrm{d}t
```
where the infinitesimal coordinate vector derivatives are given by:
```{math}
\frac{\mathrm{d}{\bf r}}{\mathrm{d}t} &= \mathrm{e_x}\,\frac{\mathrm{d}x}{\mathrm{d}t} + \mathrm{e_y}\,\frac{\mathrm{d}y}{\mathrm{d}t} + \mathrm{e_z}\,\frac{\mathrm{d}z}{\mathrm{d}t}\\
\frac{\mathrm{d}r}{\mathrm{d}t} &= \left|\frac{\mathrm{d}{\bf r}}{\mathrm{d}t}  \right| = \sqrt{\left(\frac{\mathrm{d}x}{\mathrm{d}t}\right)^2 + \left(\frac{\mathrm{d}y}{\mathrm{d}t}\right)^2 + \left(\frac{\mathrm{d}z}{\mathrm{d}t}\right)^2}
```

````{admonition} Worked examples
:class: seealso
1\. Evaluate the scalar line integral $\int_{\mathcal{C}} (x^2 + y^2)\,\mathrm{d}r$ over the contours:

a\. A straight line linking $(1,\,0) \rightarrow (-1,\,0)$.

Here we can use the straight line parametrisation for $0 \leq t \leq 1$:
```{math}
x &= x_0(1-t) + x_1 t = 1-t - t = 1-2t \\
y &= y_0(1-t) + y_1 t = 0
```

Then we can rewrite the integrand in this parameterisation:
```{math}
x^2 + y^2 &= (1-2t)^2 + 0^2 = 1 - 4t + 4t^2 \\
\frac{\mathrm{d}x}{\mathrm{d}t} &= -2\\
\frac{\mathrm{d}y}{\mathrm{d}t} &= 0\\
\frac{\mathrm{d}r}{\mathrm{d}t} = \sqrt{(-2)^2 + 0^2} = 2
```
Finally lets evaluate the integral:
```{math}
\int_0^1 2(1 - 4t + 4t^2)\,\mathrm{d}t = \left[2t - 4t^2 + \frac{8}{3}t^3\right]_0^1 = \frac{2}{3}
```

b\. A semi-circular arc linking $(1,\,0) \rightarrow (-1,\,0)$ in the top half of the plane.

Here we can use polar coordinates, with $r=1$
```{math}
x &= \cos(\theta) \\
y &= \sin(\theta)
```
with $0 \leq \theta \leq \pi$.  

Rewriting the integrand in this parameterisation:
```{math}
x^2 + y^2 &= (\cos(\theta))^2 + (\sin(\theta))^2 = 1 \\
\frac{\mathrm{d}x}{\mathrm{d}t} &= -\sin(\theta)\\
\frac{\mathrm{d}y}{\mathrm{d}t} &= \cos(\theta)\\
\frac{\mathrm{d}r}{\mathrm{d}t} &= \sqrt{(-\sin(\theta))^2 + (\cos(\theta))^2} = 1
```

Finally lets evaluate the integral:
```{math}
\int_0^\pi (1)\,(1)\mathrm{d}\theta = \Big[\theta\Big]_0^\pi = \pi
```

We can picture this system by plotting the surface $z = x^2 + y^2$:

```{figure} ../figures/parabola.png
---
name: parabolasurface
---
Ilustration of a parabolic surface $z = x^2 + y^2$ with the contours in (a) and (b) shown.
```
We can see that the distance for contour (a) is shorter than for contour (b) and since the scalar function is $x^2$ along 
both contours, the integral is the weighted sum of $x^2$ along each of these lengths, hence it makes sense that $I_a < I_b$.



2\. Evaluate the vector line integral $\int_{\mathcal{C}} {\bf F}\cdot \mathrm{d}{\bf r}$ for ${\bf F} = xz\,\mathrm{e_x} - yz\,\mathrm{e_z}$ 
along the line linking $(-1,\,2,\,0) \rightarrow (3,\,0,\,1)$.

Here we need a parameterise the line over $0 \leq t \leq 1$:
```{math}
x &= x_0(1-t) + x_1 t = -1(1-t) + 3(t) = 4t - 1\\
y &= y_0(1-t) + y_1 t = 2(1-t) + 0(t) = 2-2t\\
z &= z_0(1-t) + z_1 t = 0(1-t) + 1(t) = t
```

Using this we can rewrite the variables in terms of $t$:
```{math}
{\bf F} &= t(4t-1)\,\mathrm{e_x} - t(2-2t)\,\mathrm{e_z}\\
\frac{\mathrm{d}{\bf r}}{\mathrm{d}t} &= 4\,\mathrm{e_x} -2\,\mathrm{e_y} + \mathrm{e_z}
```

and so we can find the dot product:
```{math}
{\bf F}\cdot \frac{\mathrm{d}{\bf r}}{\mathrm{d}t} = 4(4t^2-t) - 2t(1-t) = 18t^2 - 6t
```
which we can then just integrate:
```{math}
\int_0^1 (18t^2 - 6t)\,\mathrm{d}t = \Big[6t^3 - 3t^2\Big]_0^1 = 3
```

````


````{admonition} Further worked examples
:class: seealso, dropdown
1\. Find the line integral of the vector field:
```{math}
{\bf G(r)} = \begin{pmatrix} xy\\ -y^2 \end{pmatrix}
```
over the following contours:

a\. Straight line path $(0,\,0) \rightarrow (1,\, 2)$

The path followed can be parameterised over $0 \leq t \leq 1$ by:

```{math}
x &= x_0(1-t) + x_1t = 0(1-t) + 1t = t\\
y &= y_0(1-t) + y_1t = 0(1-t) + 2t = 2t
```

Thus ${\bf G}({\bf r}(t))$ will be:

```{math}
{\bf G}({\bf r}(t)) = \begin{pmatrix} 2t^2 \\ -4t^2 \end{pmatrix}
```

and ${\bf r'}(t)$ is given by:

```{math}
{\bf r}'(t) = \begin{pmatrix} 1 \\ 2 \end{pmatrix}
```

so the line integral is found by:

```{math}
I &=  \int_{\mathcal{C}} {\bf G}(r) \cdot \mathrm{d}\mathbf{r}= \int_0^1 {\bf G}({\bf r}(t)) \cdot {\bf r}'(t)\,\mathrm{d}t = 
\int_0^1 \begin{pmatrix} 2t^2 \\ -4t^2 \end{pmatrix} \cdot \begin{pmatrix} 1 \\ 2 \end{pmatrix} \mathrm{d}t \\
&=  \int_0^1 \left( 2t^2 - 8t^2 \right)\,\textrm{d}t = -\int_0^1 6t^2 \,\textrm{d}t = \Big[ -\frac{6}{3}t^3\Big ]_0^1 = -2
```
b\.  Curved path following $y = x^2$ for $0 \leq x \leq 1$

So the parameterisation for $0 \leq t \leq 1$ is:
```{math}
{\bf r}(t) = \begin{pmatrix} t \\ t^2 \end{pmatrix}
```

Thus ${\bf G}({\bf r}(t))$ will be:

```{math}
{\bf G}({\bf r}(t)) = \begin{pmatrix} t^3 \\ -t^4 \end{pmatrix}
```

and ${\bf r'}(t)$ is given by:

```{math}
{\bf r}'(x) = \begin{pmatrix} 1 \\ 2t \end{pmatrix}
```

so the line integral is found by:

```{math}
I &=  \int_{\mathcal{C}} {\bf G}(r) \cdot \mathrm{d}\mathbf{r}= \int_0^1 {\bf G}({\bf r}(t)) \cdot {\bf r}'(t)\,\mathrm{d}t = 
\int_0^1 \begin{pmatrix} t^3 \\ -t^4 \end{pmatrix} \cdot \begin{pmatrix} 1 \\ 2t \end{pmatrix} \mathrm{d}t \\
&=  \int_0^1 \left( t^3 - 2t^5 \right)\,\textrm{d}t = \Big[\frac{1}{4}t^4 - \frac{1}{3}t^6 \Big ]_0^1 = -\frac{1}{12}
```

c\. Curved path following $y = x^{1/2}$ over $0 \leq x \leq 1$

So the parameterisation for $0 \leq t \leq 1$ is:

```{math}
{\bf r}(t) = \begin{pmatrix} t \\ t^{1/2} \end{pmatrix}
```

Thus ${\bf G}({\bf r}(t))$ will be:

```{math}
{\bf G}({\bf r}(t)) = \begin{pmatrix} t^{3/2} \\ -t \end{pmatrix}
```

and ${\bf r'}(t)$ is given by:

```{math}
{\bf r}'(t) = \begin{pmatrix} 1 \\ \frac{1}{2} t^{-1/2} \end{pmatrix}
```

so the line integral is found by:

```{math}
I &=  \int_{\mathcal{C}} {\bf G}(r) \cdot \mathrm{d}\mathbf{r}= \int_0^1 {\bf G}({\bf r}(t)) \cdot {\bf r}'(t)\,\mathrm{d}t = 
\int_0^1 \begin{pmatrix} t^{3/2} \\ -t \end{pmatrix} \cdot \begin{pmatrix} 1 \\ \frac{1}{2} t^{-1/2} \end{pmatrix} \mathrm{d}t \\
&=  \int_0^1 \left( t^{3/2} - \frac{1}{2}t^{1/2} \right)\,\textrm{d}t = \Big[\frac{2}{5}t^{5/2} - \frac{1}{3}t^{3/2} \Big ]_0^1 = \frac{1}{15}
```
````


### Conservative Vector Fields and Path Independence

In the case of a conservative vector field ${\bf F} = \nabla f$, then we find that the line integral is actually **path independent**, something which 
allows us to dramatically simplify calculating it in some cases.  To see this fact, go back to the total derivative:

```{math}
\nabla f \cdot \mathrm{d}\mathbf{r}= \mathrm{d}f
```

If this is true, then when we calculate the line integral of a conservative vector field:
```{math}
\int_{\mathcal{C}} \nabla f \cdot \mathrm{d}\mathbf{r}= \int_{f_{initial}}^{f_{final}} \mathrm{d}f = \Big[ f\Big]_{f_{initial}}^{f_{final}} = f_{final} - f_{initial}
```
over some points $f_{initial} \rightarrow f_{final}$ which correspond to the points $a \leq t \leq b$ in the parameterised version of the line integral.

Hence this answer **only** depends on the starting/ending values of the path integral, not the path taken.
## Surface Integrals

### Vector Flux 

We can look at surface integrals next, these are the natural extension to line integrals, now we require a two variable parameterisation, here we
will use $(u,\, v)$ as variables which can parameterise the surface $S$ we are interested in.  

Lets start by thinking about some surface, as depicted in {numref}`parametrized_surface`, which we will break up 
into infinitesimal area elements $\mathrm{d}S$.  Just like we can write infinitesimal area elements $\mathrm{d}A = \mathrm{d}x\,\mathrm{d}y$ in 
Cartesian coordinates (and in polar coordinates $\mathrm{d}A = r\,\mathrm{d}r\,\mathrm{d}\theta$), we can 
break up this surface using the parameterisation $(u,\,v)$.  

```{figure} ../figures/parametrized_surface.png
---
name: parametrized_surface
---
Some general surface $S$ broken up into infinitesimal area elements $\mathrm{d}S$.  
```

We can think about the effect of some vector field crossing this surface, as depicted in {numref}`vector_field_thru_a_surface`.  


```{figure} ../figures/vector_field_thru_a_surface.png
---
name: vector_field_thru_a_surface
---
A vector field ${\bf F}$ crossing a surface $S$.  
```
To find the total contribution of the vector field actually going through a surface area element, we need to think about the 
components of the vector field. 


We can decompose ${\bf F} = {\bf F}_\bot + {\bf F}_{\parallel}$ components, as depicted in {numref}`normal_component_of_field`

```{figure} ../figures/normal_component_of_field.png
---
name: normal_component_of_field
---
Decomposition of vector field ${\bf F}$ into perpendicular components with respect to a surface area element $\mathrm{d}S$.
```

In order to find the components that cross through the surface, ${\bf F}_{\bot}$, we need a surface normal vector.  We know 
that in order to find a surface normal, we can do the cross product of two vectors that live on the surface.  

We also that the effect of differentiating vector ${\bf r}$ with respect to some parameter produces a vector which points in
the direction where ${\bf r}$ is maximised with respect to that parameter *and* crucially lives on the surface $S({\bf r})$, so
we use the derivatives with respect to the two parameters $(u,\,v)$:
```{math}
{\bf n} = \left( \frac{\partial {\bf r}}{\partial u}\right)\times \left(\frac{\partial {\bf r}}{\partial v} \right)
```

This means that combination of the vector field with the area element $|\mathrm{d}{\bf S}| = \mathrm{d}u\,\mathrm{d}v$ will be:
```{math}
\iint_S {\bf F} \cdot \mathrm{d}{\bf S} = \iint_S {\bf F}\cdot \left( \frac{\partial {\bf r}}{\partial u}\times \frac{\partial {\bf r}}{\partial v} \right)\,\mathrm{d}u\,\mathrm{d}v
```

We call this the **flux** of the vector field ${\bf F}$ crossing the surface $S$.

````{admonition} Definition

We can define:
```{math}
\iint_S {\bf F} \cdot \mathrm{d}{\bf S} = \iint_S {\bf F} \cdot \left( \frac{\partial {\bf r}}{\partial u}\times \frac{\partial {\bf r}}{\partial v} \right)\,\mathrm{d}u\,\mathrm{d}v
```
as a *vector surface integral* along some surface $S$, which is parameterised by variables $(u,\, v)$.

We can also define a *scalar surface integral*:
```{math}
\iint_S f\left|\frac{\partial {\bf r}}{\partial u}\times \frac{\partial {\bf r}}{\partial v} \right|\,\mathrm{d}u\,\mathrm{d}v
```
along some surface $S$, which is parameterised by variables $(u,\, v)$.
````

#### Calculating Surface Integrals

Similar to line integrals, we must parameterise the surface $S$ in order for this integral to be possible, so 
we will pick $S = S({\bf r})$ such that ${\bf r} = {\bf r}(u,\, v)$ with $a \leq u \leq b,\, c \leq v \leq d$. Hence 
to actually calculate these we will have:
```{math}
I_f &=  \int_{a}^{b} \,\mathrm{d}u\,\int_{c}^{d} \, \mathrm{d}v\,f({\bf r}(u,\,v)\,\left| \frac{\partial {\bf r}}{\partial u} \times \frac{\partial {\bf r}}{\partial v} \right|\\
I_{\bf G} &=  \int_{a}^{b} \,\mathrm{d}u\,\int_{c}^{d} \, \mathrm{d}v\,{\bf F}({\bf r}(u,\,v))\cdot\left(\frac{\partial {\bf r}}{\partial u} \times \frac{\partial {\bf r}}{\partial v} \right)
```

### Surfaces of the Form $z = f(x,\, y)$

A different sort of example is where we have a 2D scalar field $f(x,\,y)$ and we plot this as a surface $z = f(x,\,y)$.  
Here the parameterisation of the surface is given for free in terms of $x,\,y$.

The surface has a coordinate vector of the form:
```{math}
{\bf r}(x,\,y) = \begin{pmatrix} x \\ y \\ f(x,\, y) \end{pmatrix}
```
and the infinitesimal area element is given by:
```{math}
\mathrm{d}{\bf S} &=  \left(\frac{\partial {\bf r}}{\partial x} \times \frac{\partial {\bf r}}{\partial y}\right)\,\mathrm{d}x\,\mathrm{d}y =  \begin{pmatrix} 1 \\ 0 \\ \partial z/\partial x \end{pmatrix} \times \begin{pmatrix} 0 \\ 1 \\ \partial z/\partial y  \end{pmatrix}\,\mathrm{d}x\,\mathrm{d}y \\
&= \begin{vmatrix} \hat{\bf x} & \hat{\bf y} & \hat{\bf z} \\ 1 & 0 & f_x \\ 0& 1& f_y\end{vmatrix}\,\mathrm{d}x\,\mathrm{d}y =  \begin{pmatrix} -f_x \\ -f_y \\ 1  \end{pmatrix}\,\mathrm{d}x\,\mathrm{d}y
```
If we have a scalar surface integral, then area element will involve the magnitude of this vector:
```{math}
\mathrm{d}{S} = \left(\sqrt{{f_x}^2 + {f_y}^2 + 1}\right)\,\mathrm{d}x\,\mathrm{d}y
```

````{admonition} Worked example
:class: seealso
1\.
Lets find the surface area of a sphere with radius $R$.  The most natural choice of parameters here would be the angles $(\theta,\, \phi)$:


```{math}
{\bf r}(\theta,\,\phi) = \begin{pmatrix} R\sin(\theta)\cos(\phi) \\ R \sin(\theta)\sin(\phi)\\ R \cos(\theta)\end{pmatrix}
```

hence we can calculate $\mathrm{d}{\bf S}$ here:

```{math}
\mathrm{d}{\bf S} &=  \left(\frac{\partial {\bf r}}{\partial \theta} \times \frac{\partial {\bf r}}{\partial \phi}\right)\,\mathrm{d}\theta\,\mathrm{d}\phi\\
&=  R^2\begin{pmatrix} \cos(\theta)\cos(\phi) \\ \cos(\theta)\sin(\phi)\\ -\sin(\theta)\end{pmatrix} \times \begin{pmatrix} -\sin(\theta)\sin(\phi) \\ \sin(\theta)\cos(\phi)\\ 0 \end{pmatrix} \,\mathrm{d}\theta\,\mathrm{d}\phi\\
&=  R^2 \begin{pmatrix} \sin^2(\theta) \cos(\phi) \\ \sin^2(\theta)\sin(\phi)\\ \sin(\theta) \cos(\theta)\end{pmatrix} \,\mathrm{d}\theta\,\mathrm{d}\phi \\
&=  R^2 \begin{pmatrix} \sin(\theta) \cos(\phi) \\ \sin(\theta)\sin(\phi)\\ \cos(\theta)\end{pmatrix} \,\sin(\theta)\mathrm{d}\theta\,\mathrm{d}\phi \\
```
We can then recall that the radial vector for spherical polar coordinates has the form:
```{math}
\hat{\bf r} = \begin{pmatrix} \sin(\theta) \cos(\phi) \\ \sin(\theta)\sin(\phi)\\ \cos(\theta)\end{pmatrix}
```
and therefore :
```{math}
\mathrm{d}{\bf S} =  R^2\,\sin(\theta)\,\mathrm{d}\theta\,\mathrm{d}\phi\,\hat{\bf r} 
```


Thus the surface area integral takes the form:

```{math}
A = \iint_A \mathrm{d}S = R^2 \int_0^{2\pi}\,\mathrm{d}\phi\,\int_0^\pi\,\sin(\theta)\,\mathrm{d}\theta = 2\pi R^2\Big[-\cos(\theta)\Big]_0^{\pi} = 4\pi R^2
``` 
````

````{admonition} Further worked examples:
:class: seealso, dropdown
1\. 
Find the surface area of the part of the sphere lying in the first octant ($x,\,y,\,z \geq 0$, so $x^2+y^2 \leq 9$) for the sphere:
```{math}
x^2 + y^2 + z^2 = 9
```

We can try to solve this using Cartesian coordinates instead of polar here (spherical polar will also work though!)  Lets try to 
apply $z = f(x,\,y) = \sqrt{9 - x^2 - y^2}$, 
```{math}
\iint_A \mathrm{d}S &=  \int\int\,\mathrm{d}x\,\mathrm{d}y\,\sqrt{\left(\frac{\partial z}{\partial x}\right)^2 + \left(\frac{\partial z}{\partial y}\right)^2 + 1} \\
&=  \int_0^3\,\mathrm{d}y\,\int_0^{\sqrt{9-y^2}}\,\mathrm{d}x\,\sqrt{ \frac{x^2}{9 - x^2 - y^2} + \frac{y^2}{9 - x^2 - y^2}  + 1} \\
&=  \int_0^3\,\mathrm{d}y\,\int_0^{\sqrt{9-y^2}}\,\mathrm{d}x\,\frac{3}{\sqrt{9 - x^2 - y^2}}
```
If we use a change of variable, $x = \sqrt{9-y^2}\sin(\varphi) \Rightarrow \mathrm{d}x = \sqrt{9-y^2}\cos(\varphi)\,\mathrm{d}\varphi$ and therefore we have:
```{math}
\iint_A \mathrm{d}S =  3\int_0^{\pi/2}\,\mathrm{d}\varphi \int_0^3 \,\mathrm{d}y =  \frac{9\pi}{2}
```
which corresponds to $\frac{1}{8}$ of the full sphere's surface area $36\pi$, as expected.


2\. Find the surface area of a cone with height $h$ and base radius $R$.

Here we can use the parameterisation $z,\, \phi$ to describe any point on this surface.  This means we 
describe any point in cylindrical polar coordinates:
```{math}
{\bf r} = \begin{pmatrix} \frac{R}{h}z\,\cos(\phi) \\ \frac{R}{h}z\,\sin(\phi) \\ z \end{pmatrix}
```
with ranges $0 \leq z \leq h$ and $0 \leq \phi \leq 2\pi$.  Then to find the vectors in terms of this parameterisation:
```{math}
\frac{\partial {\bf r}}{\partial z} = \begin{pmatrix} \frac{R}{h}\,\cos(\phi) \\ \frac{R}{h}\,\sin(\phi) \\ 1 \end{pmatrix}\\
\frac{\partial {\bf r}}{\partial \phi} = \begin{pmatrix} -\frac{R}{h}z\,\sin(\phi) \\ \frac{R}{h}z\,\cos(\phi) \\ 0 \end{pmatrix}
```
which means the integrand takes the form:
```{math}
\frac{\partial {\bf r}}{\partial z} \times \frac{\partial {\bf r}}{\partial \phi} &= 
\begin{vmatrix} \hat{\bf x} & \hat{\bf y} & \hat{\bf z} \\ \frac{R}{h}\,\cos(\phi) & \frac{R}{h}\,\sin(\phi) & 1  \\ -\frac{R}{h}z\,\sin(\phi) & \frac{R}{h}z\,\cos(\phi) & 0  \end{vmatrix}\\
&= \begin{pmatrix} -\frac{R}{h}z\,\cos(\phi) \\ -\frac{R}{h}z\,\sin(\phi)\\ \frac{R^2}{h^2}z\end{pmatrix}\\
\Rightarrow \left|\frac{\partial {\bf r}}{\partial z} \times \frac{\partial {\bf r}}{\partial \phi}\right| &= \sqrt{\frac{R
^2}{h^2}z^2 + \frac{R^4}{h^4}z^2} = \frac{R}{h}z\sqrt{1 + \frac{R^2}{h^2}}
```
and so integrating we find:
```{math}
\iint_S\,\mathrm{d}S &= \int_0^{2\pi}\mathrm{d}\phi\,\int_0^h \frac{R}{h}z\sqrt{1 + \frac{R^2}{h^2}} \,\mathrm{d}z\\
&= 2\pi\frac{R}{h}\sqrt{1 + \frac{R^2}{h^2}}\Big[\frac{1}{2}z^2 \Big]_0^h = 2\pi\frac{R}{h}\frac{h^2}{2}\sqrt{1 + \frac{R^2}{h^2}} 
= \pi R\sqrt{h^2 + R^2}
```


````