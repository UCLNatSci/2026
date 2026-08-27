# Coordinate Systems


## Cartesian Coordinates (2D)
We can being by thinking about a 2D system of Cartesian coordinates, as illustrated in {numref}`cartesian2D`.  
```{figure} ../figures/cartesiancoords2D.png
---
name: cartesian2D
---
A set of 2D Cartesian coordinate axes.
```
The standard ideas of presenting Cartesian coodinates as <em>along the corridor and up the stairs</em> apply, with $(x,\, y)$ or in terms of a position vector $\mathbf{r}$:
```{math}
\mathbf{r} = \begin{pmatrix} x\\ y\end{pmatrix} = x \begin{pmatrix} 1\\ 0\end{pmatrix} + y \begin{pmatrix} 0\\ 1\end{pmatrix} = x\,\mathbf{e_x} + y\,\mathbf{e_y}
```
These coordinates can take any real value within $x \in \mathbb{R}, \, y \in \mathbb{R}$

We can also find the infinitesimal changes in a Cartesian vector:
```{math}
\mathrm{d}\mathbf{r} = \begin{pmatrix} \mathrm{d}x \\ \mathrm{d}y \end{pmatrix} = \mathrm{d}x\, \begin{pmatrix} 1\\ 0\end{pmatrix} + \mathrm{d}y\, \begin{pmatrix} 0\\ 1\end{pmatrix} = \mathrm{d}x\,\mathbf{e_x} + \mathrm{d}y\,\mathbf{e_y}
```
and therefore the area element $\mathrm{d}A$ is given by:
```{math}
\mathrm{d}A = \mathrm{d}x\,\mathrm{d}y
```



## Polar Coordinates (2D)
We can switch over from 2D Cartesian coordinates to a system of polar coordinates, as shown in {numref}`polar`

```{figure} ../figures/polarcoords.png
---
name: polar
---
A mapping between 2D Cartesian coordinates and 2D polar coordinates.  Notice we switch from 
$(x,\,y) \rightarrow (r,\, \theta)$ coordinates, but always preserve having two pieces of information.
```

With coordinate transforms given by:
```{math}
x &= r \cos(\theta) &\quad& r^2 = x^2 + y^2 \\
y &= r \sin(\theta) &\quad& \tan(\theta) = \frac{y}{x}
```
We can see that the coordinates ranges here are $r \in [0,\, \infty)$ and $\theta \in [0,\,2\pi)$, although sometimes the range 
$\theta \in (-\pi,\,\pi]$ is used instead.


In doing so we can rewrite the coordinate vector and find the infinitesimal changes:
```{math}
\mathbf{r} &= \begin{pmatrix} r \cos(\theta) \\ r \sin(\theta)  \end{pmatrix} = r\begin{pmatrix} \cos(\theta) \\ \sin(\theta)  \end{pmatrix} = r\,\mathbf{e_r}  \\ 
\mathrm{d}\mathbf{r} &=  \begin{pmatrix} \mathrm{d}r \cos(\theta) - r \sin(\theta)\mathrm{d}\theta \\ 
\mathrm{d}r \sin(\theta) + r \cos(\theta) \mathrm{d}\theta \end{pmatrix}\\
 &=  \begin{pmatrix} \cos(\theta) \\ 
\sin(\theta)\end{pmatrix}\,\mathrm{d}r + \begin{pmatrix} -\sin(\theta) \\ \cos(\theta) \end{pmatrix}r\,\mathrm{d}\theta\\
 &=  \mathbf{e_r}\, \mathrm{d}r + \mathbf{e_\theta}\, \mathrm{d}\theta
```
where we have defined vectors for the $r,\,\theta$ directions.  

We notice here that these are actually unit vectors:
```{math}
|\mathbf{e_r}|^2 &= \cos^2(\theta) + \sin^2(\theta) = 1 \\
|\mathbf{e_\theta}|^2 &= (-\sin(\theta))^2 + \cos^2(\theta) = 1
```
and they are also orthogonal (perpendicular):
```{math}
\mathbf{e_r} \cdot \mathbf{e_\theta} = -\cos(\theta)\,\sin(\theta) + \sin(\theta)\,\cos(\theta) = 0
```

So 2D polar coordinates actually make up an *orthonormal* coordinate basis (orthongoal and normalised)

We can see these illustrated in 
{numref}`polaraxes`, where the $\mathbf{e_r},\, \mathbf{e_\theta}$ coordinates can we see to be perpendicular 
and from the definition we see that that they staisfy all the properties of Equation {eq}`vectorproperties`.

```{figure} ../figures/polaraxes.png
---
name: polaraxes
---
Switching from Cartesian coordinate vectors to polar coordinate vectors.
```

and therefore the area element $\mathrm{d}A$ is given by:
```{math}
\mathrm{d}A = \left(\mathrm{d}r\right)\,\left(r\,\mathrm{d}\theta \right) = r\,\mathrm{d}r\,\mathrm{d}\theta
```


## Cartesian Coordinates (3D)
In our discussion of vectors, we looked at the Cartesian coordinate system, which we can define in 3D using a system of basis vectors and the 
diagram in {numref}`cartesian` to indicate the right handed axis convention.

```{figure} ../figures/cartesiancoords.png
---
name: cartesian
---
**Left:** A set of 3D right handed Cartesian coordinate axes.  **Right:** *Upper figure* left handed coordainte axes, *Lower figure* right handed coordinate axes.
```

Here we see that the coordindates can take any value in $x \in (\infty,\, \infty), \,y \in (\infty,\, \infty),\, z \in (\infty,\, \infty)$

We can write any vector $\mathbf{A}$ in 3D as:
```{math}
\mathbf{A} &=   A_x\begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} + A_y\begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} + A_z\begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}\\
&=  A_x\mathbf{e_x} + A_y\mathbf{e_y} + A_z\mathbf{e_z}
```
where we have clarified the basis vectors.  Note that these satisfy the following properties;:
```{math}
:label: vectorproperties
|\mathbf{e_x}| &=  |\mathbf{e_y}| = |\mathbf{e_z}| = 1\\
\mathbf{e_x} \cdot \mathbf{e_y} &=  \mathbf{e_x} \cdot \mathbf{e_y} = \mathbf{e_x} \cdot \mathbf{e_y} = 0 \\
\mathbf{e_x} \times \mathbf{e_y} &=  \mathbf{e_z} \\
\mathbf{e_y} \times \mathbf{e_z} &=  \mathbf{e_x} \\
\mathbf{e_z} \times \mathbf{e_x} &=  \mathbf{e_y} 
```

Another way to represent this is using a coordinate vector $\mathbf{r}$:
```{math}
\mathbf{r} = \begin{pmatrix} x \\ y \\ z \end{pmatrix} = x\,\mathbf{e_x} + y\,\mathbf{e_y} + z\,\mathbf{e_z}
```
which means we can look at the infinitesimal changes $\mathrm{d}\mathbf{r}$:
```{math}
\mathbf{r} = \begin{pmatrix} \mathrm{d}x \\  \mathrm{d}y \\ \mathrm{d} z \end{pmatrix} = \mathrm{d}x\,\mathbf{e_x} + \mathrm{d}y\,\mathbf{e_y} + \mathrm{d}z\,\mathbf{e_z}
```
and therefore the volume element $\mathrm{d}V$ is given by:
```{math}
\mathrm{d}V = \mathrm{d}x\,\mathrm{d}y\,\mathrm{d}z 
```



## Spherical Polar Coordinates (3D)
In three dimensions, we can continue a switch to polar coordinates, with one length $r$ and two angles $\theta,\, \phi$ 
describing the three spatial dimensions $x,\,y,\,z$.  Throughout this module we adopt the convention used in physics, where 
$\theta$ is the **polar** angle (declination from the $z$ axis) and $\phi$ is the **azimuthal** angle (rotation in the $x$-$y$ plane):

```{math}
x &=  r \cos(\phi)\sin(\theta) \\
y &=  r \sin(\phi)\sin(\theta) \\
z &=  r \cos(\theta)
```

which we see illustrated in {numref}`sphericalpolarphysics`.  

```{figure} ../figures/sphericalpolarphysics.png
---
name: sphericalpolarphysics
---
One set of spherical polar axes, where the angle $\theta$ denotes the declination from the $z$ axis, this is called the <b> Polar </b> angle, 
this then leads to a projection on to the $x-y$ plane $r\sin(\theta)$.  Then with the polar coordinates $r,\, \phi$, known as the <b> Radial</b> 
and <b>Azimuthal</b> components (respectively), we further project on to the $x,\,y$ axes.
```

We can then write the infinitesimal changes in the coordinate vector $\bf r$ as:

```{math}
\mathbf{r} &=  \begin{pmatrix} r \cos(\phi)\sin(\theta) \\r \sin(\phi)\sin(\theta) \\ r \cos(\theta)  \end{pmatrix}  \\ 
\mathrm{d}\mathbf{r} &=  \begin{pmatrix} 
\mathrm{d}r \cos(\phi)\sin(\theta) - r \sin(\phi)\sin(\theta) \mathrm{d}\phi + r \cos(\phi)\cos(\theta) \mathrm{d}\theta\\ 
\mathrm{d}r \sin(\phi)\sin(\theta) + r \cos(\phi)\sin(\theta) \mathrm{d}\phi + r \sin(\phi) \cos(\theta)\mathrm{d}\theta \\ 
\mathrm{d}r \cos(\theta) - r \sin(\theta)\mathrm{d}\theta 
\end{pmatrix} \\ &=   \begin{pmatrix} 
\cos(\phi)\sin(\theta) \\ 
\sin(\phi)\sin(\theta) \\ 
\cos(\theta) 
\end{pmatrix} \mathrm{d}r 
+ \begin{pmatrix} 
\cos(\phi)\cos(\theta) \\ 
\sin(\phi) \cos(\theta)\\ 
- \sin(\theta)
\end{pmatrix}r\,\mathrm{d}\theta + 
\begin{pmatrix} 
-\sin(\phi) \\ 
 \cos(\phi)\\ 
0\end{pmatrix} r\sin(\theta)\mathrm{d}\phi \\
 &=  \mathbf{e_r} \,\mathrm{d}r + \mathbf{e_\theta}\,r\,\mathrm{d}\theta + \mathbf{e_\phi} \,r\,\sin(\theta)\,\mathrm{d}\phi
```

and once again notice these are unit vectors:
```{math}
|\mathbf{e_r}|^2 &= \sin^2(\theta)\left(\cos^2(\phi) + \sin^2(\phi)\right) + \cos^2(\theta) = \sin^2(\theta) + \cos^2(\theta)= 1 \\
|\mathbf{e_\theta}|^2 &= \cos^2(\theta)\left(\cos^2(\phi) + \sin^2(\phi)\right) + \sin^2(\theta) = \cos^2(\theta) + \sin^2(\theta)= 1 \\
|\mathbf{e_\phi}|^2 &= (-\sin(\phi))^2 + \cos^2(\phi) = 1 
```
and they are also orthogonal (perpendicular):
```{math}
\mathbf{e_r} \cdot \mathbf{e_\theta} = \mathbf{e_r} \cdot \mathbf{e_\phi} = \mathbf{e_\theta} \cdot \mathbf{e_\phi} = 0
```
so spherical polar coordinates also form an *orthonormal* coordinate basis.

Each coordinate here has a range, $r \in [0,\, \infty)$, whereas the two angles here have $\phi \in [0,\, 2\pi),\, \theta \in [0,\, \pi]$.  It might be a little confusing why 
the angles do not both go to $2\pi$, however if we think about going from $\theta = 0 \rightarrow \theta = \pi$ this will form a semicircle.  Rotating this around 
$\phi = 0\rightarrow \phi = 2\pi$ does give a full sphere - so only *one* of the two spherical angles should be up to $\pi$ and the other up to $2\pi$.

In this convention, the volume element $\mathrm{d}V$ is given by:
```{math}
\mathrm{d}V = r^2\,\mathrm{d}r\,\sin(\theta)\,\mathrm{d}\theta\,\mathrm{d}\phi
```

```{figure} ../figures/sphericalisobars.png
---
name: sphericalisobars
---
A set of isobars for a spherical polar coordinate system, 
```
We can see in {numref}`sphericalisobars` lines of constant $r,\, \theta$ traced out along contour <b>I</b>, lines of constant $\theta,\,\phi$ along contour <b>II</b> and 
lines of constant $r,\, \phi$ along contour <b>III</b>.  These are usually called isobars in some contexts and level surfaces or level curves in other contexts.  

This convention — with $\theta$ as the polar angle and $\phi$ as the azimuthal angle — is the one used most often in physics, and is the convention adopted 
throughout the remainder of this module.  In mathematics, a slightly different convention is often employed instead, where the polar and azimuthal angles 
are swapped, as illustrated in {numref}`sphericalpolarmaths`.  The physical intuition remains the same, but it is worth being aware of this difference when 
consulting other textbooks or resources.

```{math}
\mathbf{r} &=  \begin{pmatrix} r \cos(\theta)\sin(\phi) \\r \sin(\theta)\sin(\phi) \\ r \cos(\phi)  \end{pmatrix}  \\ 
\Rightarrow \mathrm{d}\mathbf{r} &=  \begin{pmatrix} 
\mathrm{d}r \cos(\theta)\sin(\phi) - r \sin(\theta)\sin(\phi) \mathrm{d}\theta + r \cos(\theta)\cos(\phi) \mathrm{d}\phi\\ 
\mathrm{d}r \sin(\theta)\sin(\phi) + r \cos(\theta)\sin(\phi) \mathrm{d}\theta + r \sin(\theta) \cos(\phi)\mathrm{d}\phi \\ 
\mathrm{d}r \cos(\phi) - r \sin(\phi)\mathrm{d}\phi 
\end{pmatrix} \\ &=   \begin{pmatrix} 
\cos(\theta)\sin(\phi) \\ 
\sin(\theta)\sin(\phi) \\ 
\cos(\phi) 
\end{pmatrix} \mathrm{d}r 
+ \begin{pmatrix} 
\cos(\theta)\cos(\phi) \\ 
\sin(\theta) \cos(\phi)\\ 
- \sin(\phi)
\end{pmatrix}r\,\mathrm{d}\phi + 
\begin{pmatrix} 
-\sin(\theta) \\ 
 \cos(\theta)\\ 
0\end{pmatrix} r\sin(\phi)\mathrm{d}\theta \\
 &=  \mathbf{e_r} \,\mathrm{d}r + \mathbf{e_\phi}\,r\,\mathrm{d}\phi + \mathbf{e_\theta} \,r\,\sin(\phi)\,\mathrm{d}\theta
```

```{figure} ../figures/sphericalpolarmaths.png
---
name: sphericalpolarmaths
---
Another set of spherical polar axes (the mathematics convention), where the angle $\phi$ denotes the declination from the $z$ axis, this is called the 
<b> Polar </b> angle, this then leads to a projection on to the $x-y$ plane $r\sin(\phi)$.  Then with the polar coordinates $r,\, \theta$, known as the 
<b> Radial</b> and <b>Azimuthal</b> components (respectively), we further project on to the $x,\,y$ axes.
```

Therefore here we see that in this convention $r \in [0,\, \infty),\, \theta \in [0,\, 2\pi),\, \phi \in [0,\, \pi]$.  

In this convention the volume element $\mathrm{d}V$ is given by:
```{math}
\mathrm{d}V = r^2\,\mathrm{d}r\,\sin(\phi)\,\mathrm{d}\phi\,\mathrm{d}\theta
```

Notice that either form here has the polar angle appearing in the $\sin$ term.

## Cylindrical Polar Coordinates (3D)

Sometimes it makes more sense to combine the rotation symmetry of polar coordinates with the rectilinear nature of 3D Cartesian coordinates, 
which results in a cylindrical coordinate system.  Thus we have coordinate transforms of the form:
```{math}
x &=  R \cos(\phi)\\
y &=  R \sin(\phi)\\
z &=  z
```

or in terms of position vector $r$:
```{math}
\mathbf{r} = \begin{pmatrix}R \cos(\phi) \\ R \sin(\phi) \\ z \end{pmatrix} = R \begin{pmatrix}\cos(\phi) \\ \sin(\phi) \\ 0\end{pmatrix}  + z \begin{pmatrix}0  \\ 0 \\ 1 \end{pmatrix} = R\,\mathbf{e_R} + z\,\mathbf{e_z}
```

```{figure} ../figures/cylindricalaxes.png
---
name: cylindricalaxes
---
One set of cylindrical polar axes, where the angle $\phi$ is the azimuthal angle around the $z$ axis and distance $R$ is in the $x-y$ plane, with the elevation from the plane determined by $z$. 
```

Here $R \in [0,\, \infty),\, \phi \in [0,\, 2\pi),\, z \in \mathbb{R}$. Notice that in contrast to the spherical polar coordinate system, 
the radial vector $R$ is only the distance in the $x-y$ plane.  Sometimes this system is written in terms of $(\rho, \,\theta,\, z)$ instead, but this is just a 
variable relabelling; we use $\phi$ here to match the azimuthal angle of spherical polar coordinates.

To find the infinitesimal changes in the coordinates here we find:

```{math}
\mathbf{r} &=  \begin{pmatrix} R \cos(\phi) \\R \sin(\phi) \\ z \end{pmatrix}  \\ 
\Rightarrow \mathrm{d}\mathbf{r} &=  \begin{pmatrix} 
\mathrm{d}R \cos(\phi) - R \sin(\phi) \mathrm{d}\phi \\ 
\mathrm{d}R \sin(\phi) + R \cos(\phi) \mathrm{d}\phi  \\ 
\mathrm{d}z
\end{pmatrix} \\ &=   \begin{pmatrix} 
\cos(\phi) \\ 
\sin(\phi) \\ 
0
\end{pmatrix} \mathrm{d}R 
+ \begin{pmatrix} 
-\sin(\phi) \\ 
\cos(\phi)\\ 
0
\end{pmatrix}R\,\mathrm{d}\phi  + 
\begin{pmatrix} 
0 \\ 
0\\ 
1\end{pmatrix}\,\mathrm{d}z \\
 &=  \mathbf{e_R}\, \mathrm{d}R + \mathbf{e_\phi }\,R\,\mathrm{d}\phi  + \mathbf{e_z} \,\mathrm{d}z
```

and therefore the volume element $\mathrm{d}V$ is given by:
```{math}
\mathrm{d}V = R\,\mathrm{d}R\,\mathrm{d}\phi\,\mathrm{d}z
```
