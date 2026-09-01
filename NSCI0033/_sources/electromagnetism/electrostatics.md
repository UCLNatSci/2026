# Electrostatics

## Coulomb's Law

Lets start with the basics, Coulomb's law in Equation {eq}`CoulombsLaw`, tells us that a repulsive force between two 
charges $Q_i$, $Q_1$ at the origin and $Q_2$ at distance $r$:
```{math}
:label: CoulombsLaw
F_c = \frac{Q_1\,Q_2}{4\,\pi\,\epsilon_0}\frac{1}{r^2}
```
Obviously we can shift the charges, so that in general  $(Q_1(\mathbf{r}_1), \, Q_2(\mathbf{r}_2))$.  Also $\mathbf{F}_c$ is a vector quantity, 

so we can write the force acting on $Q_2(\mathbf{r}_2)$ due to $Q_1(\mathbf{r}_1)$ as:
```{math}
\mathbf{F}_{12} = \frac{Q_1\,Q_2}{4\,\pi\,\epsilon_0}\frac{1}{|\mathbf{r}_2 - \mathbf{r}_1|^2}\,{\mathbf{e_r}}_{12}
``` 
where ${\mathbf{e_r}}_{12}$ is a normalised vector that points from $Q_1(\mathbf{r}_1) \rightarrow Q_2(\mathbf{r}_2)$:

```{math}
{\mathbf{e_r}}_{12} = \frac{\mathbf{r}_2 - \mathbf{r}_1}{|\mathbf{r}_2 - \mathbf{r}_1|}
```

This force $\mathbf{F}_{12}$ is related directly to the size of the charges and to the inverse square of the distance between them.  We can define the <mark>Electric Field</mark> $\mathbf{E}$ as the <mark>force per unit charge</mark>, in this case we can find the electric field due to the charge $Q_1$ measured at $\mathbf{r}_2$ as:
```{math}
:label: EFieldCharge
\mathbf{E} = \frac{\mathbf{F}_c}{Q_2} = \frac{Q_1}{4\,\pi\,\epsilon_0}\frac{1}{|\mathbf{r}_2-\mathbf{r}_1|^2}\,{\mathbf{e_r}}_{12}
```

This expression has $Q_1$ taking the role of a <mark>source charge</mark>.

The direction of $ \mathbf{E} $ depends on the sign of the charges, positive sources have $ \mathbf{E} $ pointing <mark>away</mark> from the charge, negative sources have $ \mathbf{E} $ pointing <mark>towards</mark> the charge.  We can see this from an electric field diagram, such
as shown in {numref}`PositiveChargeEField`.
```{figure} ../figures/PositiveChargeEField_tikz.png
---
name: PositiveChargeEField
---
Electric fields lines from a positive charge
```

Our field lines radiate outwards radially, depending only on the distance from a point to the charge (here we are just assuming a point charge) and in the direction a positive charge would follow (here outwards as like charges repel).  

These are all very sound ideas that we have no doubt learnt before, the question is whilst Coulomb's law is a very effective tool to empirically describe electric fields from point charges, where does it come from? Will it work in more complicated situations?  


## Superposition of Charges

The net electric field at a point due to multiple charges is the <mark>vector sum</mark> of the electric fields produced by each charge individually.  This principle applies because electric fields obey the laws of vector addition.  This means we can break down (in principle) a complicated system (or distribution of charges) into its component charge parts.

In a given electrostatic system, we can aim to identify all charges and their positions, calculate the electric field vector $ \mathbf{E}_i $ at the point of interest due to each charge $ q_i $ and then add the vectors:

```{math}
\mathbf{E}_{\text{net}} = \sum_i \mathbf{E}_i
```

For charges distributed in 2D or 3D, we can break each electric field into components:

```{math}
\mathbf{E}_i = E_{i,x} \mathbf{e_x} + E_{i,y} \mathbf{e_y} + E_{i,z} \mathbf{e_z}
```

And then sum the components along each axis:

```{math}
\mathbf{E}_{\text{net},x} = \sum_i E_{i,x}, \quad \mathbf{E}_{\text{net},y} = \sum_i E_{i,y}, \quad \mathbf{E}_{\text{net},z} = \sum_i E_{i,z}
```

We can use this method to calculate fields in systems with multiple discrete charges (or in the case of *continuous* charge distributions with integration to find the total charge).

Symmetry can often be exploited to simplify calculations (e.g., fields cancel out along certain axes). More generally, at a point $\bf r$ in space, the electric field from $N$ point charges $Q_i$ at positions ${\bf r}_i$ is given by:
```{math}
:label: SuperpositionN
{\bf E}_{total} = \frac{1}{4 \pi \epsilon_0}\sum_{i=1}^N \frac{Q_i}{|{\bf r-r_i}|^2}\frac{\bf r-r_i}{|\bf r-r_i|}
```
where the final term gives us the unit vector in the relevant direction.  If we centre ourselves on the origin, this simplifies to:
```{math}
{\bf E}_{total} = \frac{1}{4 \pi \,\epsilon_0}\sum_{i=1}^N \frac{Q_i}{|{\bf r_i}|^2}\,\hat{\bf r_i}
```
We can also extend this to a continuous distribution of charge:
```{math}
:label: SuperpositionContinuous
{\bf E}_{total} = \frac{1}{4 \pi \,\epsilon_0}\int \frac{\mathrm{d} Q'}{|{\bf r_i}|^2}\,\hat{\bf r_i}
```
and understanding the spatial distribution of $Q$ can help us to calculate this integral — as we will see when we work through specific systems later in this chapter.


Example Problem: Superposition of Electric Fields


Two point charges, $ q_1 $ and $ q_2 $, are placed in a 2D coordinate plane:
- $ q_1 = +2 \, \mu\mathrm{C} $ is located at $ \mathbf{r}_1 = (0, 0) \, \mathrm{m} $ (origin).
- $ q_2 = -3 \, \mu\mathrm{C} $ is located at $ \mathbf{r}_2 = (4, 0) \, \mathrm{m} $ (along the x-axis).
- Find the net electric field $ \mathbf{E}_{\text{net}} $ at point $ P $ located at $ (2, 3) \, \mathrm{m} $.
```{figure} ../figures/SuperpositionExample.png
---
name: SuperpositionExample
---
Geometry of the worked example: charges $q_1,\,q_2$ and field point $P$, with the individual field contributions $\mathbf{E}_1,\,\mathbf{E}_2$
drawn at $P$ before they are added by superposition.
```

*Electric Field Contributions*
The electric field $ \mathbf{E}_i $ due to a point charge $ q_i $ is:

```{math}
\mathbf{E}_i = \frac{1}{4\pi\epsilon_0} \frac{|q_i|}{r_i^2} \hat{\mathbf{r}}_i
```

where $ r_i $ is the distance between the charge $ q_i $ and point $ P $, and $ \hat{\mathbf{r}}_i $ is the unit vector from $ q_i $ to $ P $.

**Distance from $ q_1 $ to $ P $:**

```{math}
r_1 = \sqrt{(2 - 0)^2 + (3 - 0)^2} = \sqrt{4 + 9} = 3 \, \mathrm{m}
```

**Distance from $ q_2 $ to $ P $:**

```{math}
r_2 = \sqrt{(2 - 4)^2 + (3 - 0)^2} = \sqrt{(-2)^2 + 3^2} = \sqrt{4 + 9} = 3 \, \mathrm{m}
```

*Electric Field Magnitudes*
Using $ \frac{1}{4\pi\epsilon_0} \approx 9 \times 10^9 \, \mathrm{N \cdot m^2 / C^2} $:

**Electric field from $ q_1 $:**

```{math}
E_1 = \frac{9 \times 10^9 \cdot 2 \times 10^{-6}}{3^2} = \frac{18 \times 10^3}{9} = 2 \times 10^3 \, \mathrm{N/C}
```

**Electric field from $ q_2 $:**

```{math}
E_2 = \frac{9 \times 10^9 \cdot 3 \times 10^{-6}}{3^2} = \frac{27 \times 10^3}{9} = 3 \times 10^3 \, \mathrm{N/C}
```

*Direction of Electric Fields*
**Direction of $ \mathbf{E}_1 $:**
   - $ q_1 > 0 $, so $ \mathbf{E}_1 $ points away from $ q_1 $:
   ```{math}
   \hat{\mathbf{r}}_1 = \frac{\mathbf{r}_P - \mathbf{r}_1}{r_1} = \frac{(2, 3) - (0, 0)}{3} = \left(\frac{2}{3}, 1\right)
   ```
   ```{math}
   \mathbf{E}_1 = E_1 \hat{\mathbf{r}}_1 = 2 \times 10^3 \left(\frac{2}{3} \mathbf{e_x} + \mathbf{e_y}\right) = \left(1333 \mathbf{e_x} + 2000 \mathbf{e_y}\right) \, \mathrm{N/C}
   ```

**Direction of $ \mathbf{E}_2 $:**
   - $ q_2 < 0 $, so $ \mathbf{E}_2 $ points toward $ q_2 $:
   ```{math}
   \hat{\mathbf{r}}_2 = \frac{\mathbf{r}_P - \mathbf{r}_2}{r_2} = \frac{(2, 3) - (4, 0)}{3} = \left(\frac{-2}{3}, 1\right)
   ```
   ```{math}
   \mathbf{E}_2 = E_2 \hat{\mathbf{r}}_2 = 3 \times 10^3 \left(\frac{-2}{3} \mathbf{e_x} + \mathbf{e_y}\right) = \left(-2000 \mathbf{e_x} + 3000 \mathbf{e_y}\right) \, \mathrm{N/C}
   ```

*Net Electric Field*
Add $ \mathbf{E}_1 $ and $ \mathbf{E}_2 $ component-wise:

1. $ x $-component:
   ```{math}
   E_{\text{net},x} = 1333 - 2000 = -667 \, \mathrm{N/C}
   ```

2. $ y $-component:
   ```{math}
   E_{\text{net},y} = 2000 + 3000 = 5000 \, \mathrm{N/C}
   ```

Thus:

```{math}
\mathbf{E}_{\text{net}} = -667 \mathbf{e_x} + 5000 \mathbf{e_y} \, \mathrm{N/C}
```

*Magnitude and Direction*
**Magnitude**:
   ```{math}
   |\mathbf{E}_{\text{net}}| = \sqrt{(-667)^2 + 5000^2} = \sqrt{445889 + 25000000} \approx 5022 \, \mathrm{N/C}
   ```

*Angle (relative to $ x $-axis)**:
   ```{math}
   \theta = \tan^{-1}\left(\frac{E_{\text{net},y}}{E_{\text{net},x}}\right) = \tan^{-1}\left(\frac{5000}{-667}\right) \approx -83.4^\circ
   ```

   (or $ 96.6^\circ $ counterclockwise from the positive $ x $-axis).


```{math}
\mathbf{E}_{\text{net}} = 5022 \, \mathrm{N/C} \, \text{at an angle of } 96.6^\circ \, \text{counterclockwise from the } x\text{-axis.}
```

## Electric Dipole
One of the most important charge configurations in nature is the <mark>electric dipole</mark>: two equal and opposite charges $+q$ and $-q$, 
separated by a small displacement $\mathbf{d}$ (pointing from the negative to the positive charge). Neutral atoms and molecules very often have 
zero net charge but a non-zero separation of their positive and negative charge — this is exactly a dipole, and it is the reason polar molecules 
(like water) interact so strongly with electric fields. We define the <mark>electric dipole moment</mark>:
```{math}
:label: DipoleMoment
{\bf p} = q\,{\bf d}
```
```{figure} ../figures/ElectricDipoleField.png
---
name: ElectricDipoleField
---
An electric dipole: charges $+q,\,-q$ separated by $\bf d$, with dipole moment $\bf p=q\bf d$. The field at a far-away point on the axis is
twice the magnitude of, and points opposite to, the field at the corresponding point on the equatorial plane.
```

By superposition, we could in principle add the two point-charge fields exactly using Equation {eq}`SuperpositionN` with $N=2$. What makes the 
dipole useful, however, is the <em>far field</em> limit $r \gg d$, where the two nearly-cancelling contributions simplify enormously.

**On the dipole axis.** Place $+q$ at $z = d/2$ and $-q$ at $z=-d/2$, and consider a point a distance $r$ away on the $z$ axis, with $r \gg d$:
```{math}
E_{axis} = \frac{q}{4\pi\,\epsilon_0}\left[\frac{1}{(r-d/2)^2} - \frac{1}{(r+d/2)^2}\right]
```
Expanding each term to first order in $d/r$ using $(1\mp d/2r)^{-2} \approx 1 \pm d/r$:
```{math}
E_{axis} \approx \frac{q}{4\pi\,\epsilon_0\,r^2}\left[\left(1+\frac{d}{r}\right) - \left(1-\frac{d}{r}\right)\right] = \frac{2\,q\,d}{4\pi\,\epsilon_0\,r^3} 
= \frac{2\,p}{4\pi\,\epsilon_0\,r^3}
```

**On the equatorial plane** (the perpendicular bisector of $\bf d$), a short calculation along the same lines (the components of each field 
perpendicular to the axis cancel, exactly as in the semicircular arc example later in this chapter) gives a field of the same magnitude but 
<em>half</em> the size, and pointing in the <em>opposite</em> direction to $\bf p$:
```{math}
E_{eq} = -\frac{p}{4\pi\,\epsilon_0\,r^3}
```

These two special cases are limits of the general far-field expression for a dipole aligned along $\hat{\bf z}$, written in spherical polar 
coordinates ($\theta$ measured from the dipole axis):
```{math}
:label: DipoleField
{\bf E}({\bf r}) = \frac{p}{4\pi\,\epsilon_0\,r^3}\Big(2\cos\theta\,\hat{{\bf r}} + \sin\theta\,\hat{\boldsymbol\theta}\Big)
```
which reduces to $E_{axis}$ at $\theta=0$ and to $E_{eq}$ at $\theta = \pi/2$, as above. Notice the field falls off as $1/r^3$ rather than $1/r^2$ 
— physically, this is because at large distance the $+q$ and $-q$ fields almost completely cancel, and only the leading correction from their 
finite separation $d$ survives.

**Dipole in an external field.** If a dipole is instead placed in a uniform external field ${\bf E}$ (rather than being the source of a field 
itself), each charge feels a force $\pm q{\bf E}$; these are equal and opposite, so there is no net force, but since they act at different points 
there is a net torque tending to align $\bf p$ with $\bf E$:
```{math}
:label: DipoleTorque
{\boldsymbol \tau} = {\bf p} \times {\bf E}
```
and an associated potential energy, minimised when $\bf p$ is parallel to $\bf E$:
```{math}
U = -{\bf p}\cdot{\bf E}
```
We will meet an exact magnetic analogue of both of these results — a magnetic dipole moment, and its torque and energy in an external field — 
in the next chapter.

## Gauss's Law
Lets now look at electric fields from the point of view of a containing surface and flux crossing the surface boundary.  Starting with a charge 
$Q$, we can surround this in three dimensions by a sphere, as seen in Figure {numref}`EFieldFlux`.
```{figure} ../figures/EFieldFlux2.png
---
name: EFieldFlux
---
Flux of the electric field from a point charge $+q$ passing through a spherical surface.
```

Now we have field lines perpendicular to the surface, here a sphere, so a similar situation to hose pipe and the water.  But now we have 
to think about <em>how close</em> the field lines get over the sphere's surface - they should really be thought of as infinitesimally small, so we use 
an area integral summing up the flux crossing the bounding surface area $A$:  
```{math}
\Phi_E = \iint_A \mathbf{E}\cdot \mathrm{d}\mathbf{A}
```
What will this flux be related to? Well imagine us increasing the size of the charge at the centre of the sphere, clearly the size of the Coulombic 
force between this and another charge will increase and so the magnitude of the electric field will increase.  As the flux is counting however much 
of the electric field is crossing the spherical boundary here, clearly the flux will increase, so we can make the statement:
```{math}
\iint \mathbf{E}\cdot \mathrm{d} \mathbf{A} \propto Q
```
This makes sense because both flux and charge are scalar quantities and because the flux only seems to change with the charge linearly 
(we saw this in Equation {eq}`EFieldCharge`).  Lets just assign a constant $k$ to make this an equation
```{math}
\iint \mathbf{E}\cdot \mathrm{d} \mathbf{A} = k\,Q
```
and we will aim to find the value of $k$ later.  One thing we can find straightforwardly is what units $k$ should have
```{math}
[\textrm{k}] = [\rho][\mathbf{v}][\textrm{Q}]^{-2} = \textrm{kg}\,\textrm{m}^{-3}\,\textrm{m}\,\textrm{s}^{-1}\,\textrm{C}^{-2} 
= \textrm{kg}\,\textrm{m}^{-2}\,\textrm{s}^{-1}\,\textrm{C}^{-2}
```
We can aim to use this flux law to get to Coulomb's law, as the two results must agree, so starting with the spherical surface area $A$ 
around the charge $Q$ we find that the area normal vector is $\mathbf{A} = A_r\,{\mathbf{e_r}}$.  The surface integral term therefore reduces to:
```{math}
\iint \mathbf{E}\cdot \mathrm{d} \mathbf{A} = \iint E_r \,\mathrm{d} A_r
``` 
where we decomposed the electric field $\bf E$ into components:
```{math}
\mathbf{E} = E_r {\mathbf{e_r}} + E_\theta {\mathbf{e_\theta}} + E_\phi {\mathbf{e_\phi}}
```
By symmetry therefore the electric field does not have an angular $(\theta,\, \phi)$ dependence - this makes sense physically because 
whether a charge is on our left or right hand side does not change the force felt if it is at the same fixed distance.  

Calculating $\iint \mathbf{E}\cdot \mathrm{d} \mathbf{A}$ is straightforward on a sphere:
```{math}
\iint E_r\, \mathrm{d} A_r = \iint E_r \,r^2 \,\sin \theta\, \mathrm{d} \theta \,\mathrm{d} \phi
```
Since $E_r$ only has $r$ dependence, we can factorise this out of the integral:
```{math}
E_r \iint  \,r^2 \,\sin \theta\, \mathrm{d} \theta \,\mathrm{d} \phi = E_r(4 \pi\,r^2) &=\, kQ \\
\Rightarrow E_r &=\, \frac{kQ}{4\pi\,r^2}
```
Finally we can write this in vector form:
```{math}
\mathbf{E} = \,E_r \,{\mathbf{e_r}} = \frac{k Q}{4\pi\,r^2} \,{\mathbf{e_r}}
```
Comparing this result with Coulomb's law in Equation {eq}`CoulombsLaw`, we find we can fix $k = 1/\epsilon_0$ (which also has the required units, check 
this for yourself!).  So our final expression, which is known as <mark>Gauss's Law</mark>, can be written as:
```{math}
:label: GaussLaw
\iint_A \mathbf{E} \cdot \mathrm{d} \mathbf{A} = \frac{Q}{\epsilon_0} 
```
The charge $Q$ here should be carefully explained, central to the discussion of the flux were the field lines from the 
charge cutting the bounding surface area $A$, so we really mean to write the $Q$ as one enclosed by the area $A$ and so 
we should really write Gauss's law as:
```{math}
\iint_A \mathbf{E} \cdot \mathrm{d} \mathbf{A} = \frac{Q_{enclosed}}{\epsilon_0}
```

(solid-angle-perspective)=
## Solid Angle Perspective

*(This section re-derives Gauss's law from a solid-angle viewpoint, and along the way proves the shell theorem — that a uniform spherical shell of charge produces zero field inside it — that we rely on later in* Spheres of Charge*. It's a useful deeper look, but can be skipped on a first read if you're keen to get to worked examples.)*

Let's start with a **radian**, which is defined geometrically. Take a circle of radius $ r $. An angle $ \theta $ (in radians) is defined by
```{math}
\theta = \frac{\text{arc length } s}{r}.
```

So:
- If $ s = r $, then $ \theta = 1 $ rad,
- For a full circle, $ s = 2\pi r \Rightarrow \theta = 2\pi $.

A radian therefore measures *how much of the circle* is subtended, independent of the circle's size. This size-independence is why radians are natural in physics.

---

Now let's repeat the same construction one dimension higher. Instead of arc length on a circle, we use surface area on a sphere. Place a point $ P $ at the centre of a sphere of radius $ r $.

A **solid angle** $ \Omega $, measured in **steradians**, is defined by
```{math}
\Omega = \frac{\text{surface area } A}{r^2}.
```

```{figure} ../figures/solid_angle.png
---
name: SolidAngle
---
Solid angle $\Omega$ defined from a point $P$ at the centre of a circle over a radius $r$ producing an area $A$ at the surface.
```

The solid angle tells us how large an area $ A $ at distance $ r $ appears when viewed from the origin. For a small surface element $ \mathrm{d}A $,
```{math}
\mathrm{d}\Omega = \frac{\mathrm{d}A}{r^2}.
```

For a full circle, the total number of radians is
```{math}
\theta_{\text{max}} = \frac{2\pi r}{r} = 2\pi.
```

For a full sphere, the total number of steradians is
```{math}
\Omega_{\text{max}} = \frac{4\pi r^2}{r^2} = 4\pi.
```


More generally, the **differential solid angle** is defined as
```{math}
\mathrm{d}\Omega
= \frac{\mathrm{d}A_\perp}{r^2}
= \frac{\mathrm{d}A \cos\alpha}{r^2},
```
where
- $ \mathrm{d}A_\perp $ is the area element perpendicular to the line of sight,
- $ r $ is the distance to the area element,
- $ \alpha $ is the angle between the surface normal and the line of sight.

In spherical polar coordinates,
```{math}
\mathrm{d}\Omega = \sin\theta\,\mathrm{d}\theta\,\mathrm{d}\phi,
\qquad
\iint \mathrm{d}\Omega = 4\pi.
```

For a point charge $ q $, the electric flux through a small surface element is proportional to the solid angle it subtends:
```{math}
\mathrm{d}\Phi
= \frac{q}{4\pi\varepsilon_0}\,\mathrm{d}\Omega.
```

Integrating over a closed surface,
```{math}
\Phi
= \frac{q}{4\pi\varepsilon_0} \iint \mathrm{d}\Omega.
```

Since Gauss's law states
```{math}
\oint \mathbf{E}\cdot \mathrm{d}\mathbf{A}
= \frac{Q_{\text{enc}}}{\varepsilon_0},
```
this can be interpreted as saying that the total electric flux depends on the **total solid angle** subtended by the surface at the charge, which is $ 4\pi $ for any closed surface enclosing the charge.

Consider a thin spherical shell of uniform surface charge density $ \sigma $, and a point $ P $ located inside the shell (not at the centre). Take a small surface element $ \mathrm{d}A $ on the shell. The electric field contribution at $ P $ from this element is
```{math}
\mathrm{d}\mathbf{E}
= \frac{1}{4\pi\varepsilon_0}
\frac{\sigma\,\mathrm{d}A}{s^2}\,\hat{\mathbf{s}},
```
where
- $ s $ is the distance from $ \mathrm{d}A $ to $ P $,
- $ \hat{\mathbf{s}} $ points from the charge element towards $ P $.

By symmetry, only the radial component (along the line from the centre of the shell to $ P $) can survive. Projecting onto this direction gives
```{math}
\mathrm{d}E_r
= \mathrm{d}E \cos\alpha
= \frac{1}{4\pi\varepsilon_0}
\frac{\sigma\,\mathrm{d}A \cos\alpha}{s^2},
```
where $ \alpha $ is the angle between $ \hat{\mathbf{s}} $ and the radial direction.

Recalling that the differential solid angle subtended by $ \mathrm{d}A $ at point $ P $ is
```{math}
\mathrm{d}\Omega
= \frac{\mathrm{d}A \cos\alpha}{s^2},
```

If we divide the spherical shell into surface elements lying **above** point $ P $, and **below** point $ P $, relative to the radial direction through the centre:

- For elements below $ P $, the distance $ s $ is smaller, so the field magnitude from each element is larger, however, these elements subtend a **smaller solid angle** at $ P $.

- For elements above $ P $, the distance $ s $ is larger, so the field magnitude from each element is weaker, however, these elements subtend a **larger solid angle** at $ P $.

Because the radial field contribution is proportional to $ \mathrm{d}\Omega $, these two effects exactly compensate.

When integrating over the entire shell, solid angles above and below $ P $ enter with **opposite orientation**.  Surface elements whose outward normal points roughly towards $ P $ contribute positive $ \mathrm{d}\Omega $ and surface elements whose outward normal points away from $ P $ contribute negative $ \mathrm{d}\Omega $.

Thus,
```{math}
\int_{\text{above}} \mathrm{d}\Omega
+
\int_{\text{below}} \mathrm{d}\Omega
= 0.
```

Equivalently, for a point located inside a closed surface, the total **oriented solid angle** subtended by the surface is zero:
```{math}
\oint_{\text{shell}} \mathrm{d}\Omega = 0.
```

we obtain:

```{math}
\mathrm{d}E_r
= \frac{\sigma}{4\pi\varepsilon_0}\,\mathrm{d}\Omega.
```

and we notice that the dependence on the distance $ s $ has cancelled completely.

Integrating over the entire spherical shell,
```{math}
E_r
= \frac{\sigma}{4\pi\varepsilon_0}
\oint_{\text{shell}} \mathrm{d}\Omega.
```

and using the results from above:
```{math}
E_r = 0.
```

This shows that a complete spherical shell of charge produces zero electric field everywhere inside it.

Since every spherical shell with radius greater than $ r $ contributes zero electric field at radius $ r $, only the charge enclosed within $ r $ affects the field.

This is why, for a spherically symmetric charge distribution,
```{math}
E(r)\,4\pi r^2 = \frac{Q_{\text{enc}}(r)}{\varepsilon_0},
```
and charges outside the Gaussian surface do not contribute — the shell theorem we rely on directly in the next section.


## Solving Electrostatic Systems

We now have two general-purpose tools for finding the electric field of a charge distribution — Gauss's law, and superposition. The trick is recognising which symmetry (if any) a system has, since that dictates which tool will actually be tractable. We'll work through spherical symmetry (Spheres of Charge), cylindrical symmetry (Infinite Lines of Charge) and planar symmetry (Sheets of Charge) using Gauss's law; Conductors and Capacitors then combine these ideas; and we finish with a case that has no useful symmetry at all (Finite Lines of Charge), where superposition is the only way through.

### The Tools

Our first tool is **Gauss's law**, Equation {eq}`GaussLaw`. In these systems we have to identify the symmetries present in order to use the right co-ordinate system for the bounding surface area $\bf A$, as well as understand the charge distribution enclosed by this area, $Q_{enclosed}$.

Our second tool is **superposition of charge**, Equations {eq}`SuperpositionN` and {eq}`SuperpositionContinuous`, making use of the linearity property of electric fields. This is usually a good fallback if the system does not have the higher degree of symmetry that makes using Gauss's law straightforward.

### Spheres of Charge (Spherical Symmetry)

Lets consider the case of a spherical insulator (the key idea here being the charges are fixed), which carries a net charge of $+Q$.  In the first 
instance we consider that the charge is uniformly distributed throughout the sphere, which has some radius $a$, as can be seen in {numref}`sphericalinsulator` 
```{figure} ../figures/sphericalinsulator.png
---
name: sphericalinsulator
---
<b> Left:</b> Charged spherical insulator of radius $a$,
<b> Middle:</b> Cross section considering spheres $r \leq a$,  
<b> Right:</b> Cross section considering spheres size $r \geq a$
```
Recall from our discussion of spherical geometries $(r,\,\theta,\, \phi)$, the area normal $\hat{{\bf n}}$ vector for this <b>Gaussian Sphere</b> 
will point in the $\hat{{\bf r}}$ direction, radially outwards, as shown in {numref}`sphereareanormal`.
```{figure} ../figures/sphereareanormal.png
---
name: sphereareanormal
---
Area normal vector $\hat{{\bf n}} = \hat{{\bf r}}$ for a sphere.
```

To find the electric field distribution using Gauss's law, lets break up the space into three different regimes of interest:
 
- <b> REGION I: $r > a$ </b>

Gauss's law tells us that:
```{math}
\iint {\bf E} \cdot \mathrm{d} {\bf A} = \frac{Q_{enclosed}}{\epsilon_0}
```
Firstly here the charge enclosed by the radius $r > a$ is the entire charge $+Q$ carried by the sphere, thus $Q_{enclosed} = Q$:
```{math}
\iint {\bf E} \cdot \mathrm{d} {\bf A} = \frac{Q}{\epsilon_0}
```
secondly the electric field ${\bf E}$ only has a radial term and no angular dependence:
```{math}
\iint {\bf E} \cdot \mathrm{d} {\bf A} = \iint E_r\mathrm{d} A_r =  E_r\iint\mathrm{d} A_r = E_r\,(4 \pi r^2)
```
putting these two facts together we find:
```{math}
E_r\,(4 \pi r^2) = \frac{Q}{\epsilon_0} \Rightarrow E_r = \frac{Q}{4 \pi \epsilon_0 r^2} 
``` 
therefore the full vector expression is:
```{math}
{\bf E} = \frac{Q}{4 \pi \epsilon_0 r^2}\hat{{\bf r} }
```
We notice that this result looks like that of a point charge $Q$, which for $r > a$ means we could consider the 
<em> centre of charge </em> as a point at the centre of the sphere, akin to <em> centre of mass </em> for a large rigid object — this is exactly the shell theorem proved in {ref}`Solid Angle Perspective <solid-angle-perspective>` above.

- <b> REGION II: $r = a$ </b>

Since at $r=a$ the whole charge is (just) entirely contained, this result matches the condition at $r > a$, but evaluated at $r = a$
```{math}
{\bf E} = \frac{Q}{4 \pi \epsilon_0 a^2}\hat{{\bf r}}
```
This result should match that of the inner and outer electric field - continuity of the field is important so 
that we are not creating or destroying potential energy.
    
-  <b> REGION III: $r < a$ </b>

Here we need to find the $Q_{enclosed}$ at the radius $r$, this can be found by first finding the uniform charge density within the sphere:
```{math}
\rho = \frac{Q}{\frac{4}{3}\,\pi\, a^3} = \frac{3 Q}{4\,\pi\, a^3} 
```
and then multiplying this by the smaller volume of sphere up to radius $r$:
```{math}
Q_{enclosed} = \frac{3Q}{4\,\pi\, a^3}\left(\frac{4}{3}\,\pi \,r^3\right) = Q \,\left(\frac{r}{a}\right)^3 
```
Putting this into Gauss's law:
```{math}
\iint {\bf E} \cdot \mathrm{d} {\bf A}  &=\, E_r\,(4 \pi r^2) = \frac{Q}{\epsilon_0} \,\left(\frac{r}{a}\right)^3  \\ 
\Rightarrow {\bf E} &=\, \frac{Q}{4 \pi \epsilon_0}\frac{r}{a^3}\hat{{\bf r}}
```
Therefore the electric field is given by the piecewise function:
```{math}
{\bf E} = \begin{cases} 
      Q r \,/ \,4 \pi \,\epsilon_0 \,a^3 \,\hat{\bf r} & r < a \\
      Q \,/ \,4 \pi \,\epsilon_0\, r^2\, \hat{\bf r} & r \geq a 
   \end{cases}
```
and we plot the interior and exterior electric fields in {numref}`electricfieldsphere`.  We see that continuity of field is 
present at the boundary, although very different radial dependencies $E(r)$ are present inside and outside of the sphere.
```{figure} ../figures/electricfieldsphere1.png
---
name: electricfieldsphere
---
Graph of electric field for uniform insulating sphere interior and exterior.
```

### Infinite Lines of Charge (Cylindrical Symmetry)
We can consider a uniform infinite line of charges, with charge per unit length $\lambda$.  Again consider a cylinder as our Gauss's law surface area for 
flux to cross, but the normal vector now is directed in the radial direction away from the charges and its the long side area that we are concerned with, 
as depicted in {numref}`lineofcharge`.   
```{figure} ../figures/InfiniteLineOfCharges.png
---
name: lineofcharge
---
An infinite line of charges, which goes through the origin, with a cylindrical Gaussian surface.
```
   
For a cylinder of length $L$, the area of the long side of the cylinder is $2 \pi r L$ and the charge enclosed in this 
area is given by $\lambda L$, so putting these facts together: 
```{math}
\iint {\bf E} \cdot \mathrm{d} {\bf A} &=\, \iint E_r \,\mathrm{d} A_r = E_r \,(2\pi\, r\, L) = \frac{\lambda L}{\epsilon_0} \\
\Rightarrow E_r &=\, \frac{\lambda}{2\pi\, \epsilon_0 \,r} 
```
This gives us an expression for the electric field around an infinite line of charge:
```{math}
:label: InfiniteChargeLineEField
{\bf E} = \frac{\lambda}{2\pi\, \epsilon_0 \,r} \hat{{\bf r}}
```
Clearly such an object is theoretical, although for very long and thin wires we can approximate the electric field for most of the space using 
this expression.

### Sheets of Charge (Planar Symmetry)
We can consider a uniform infinite sheet of charge, carrying a total charge $Q$ over an area $A_{tot}$, with a uniform 
charge for unit area $\sigma = Q/A_{tot}$.  Here we want to find a Gauss's law surface to find the flux crossing, 
for a sheet like this we can pick a cylinder, as we see in {numref}`sheetofcharge`.  
```{figure} ../figures/sheetofcharge.png
---
name: sheetofcharge
---
Sheet of charge using a cylinder as our Gaussian surface.
```

The cylinder has three areas here, two cross sectional area $A_{r} = \pi\,r^2$ - one for each face and one surface area along the length 
$L$ of the cylinder, $A_{z} = 2 \pi r L$.  For the normal to the surface pointing upwards on the top of the sheet (and downwards below the sheet), 
these point in the $\text{sign}(z)\hat{{\bf z}}$ direction, depending on which side we are on, so here our Gauss's law dot 
product looks like
```{math}
\iint{\bf E} \cdot \mathrm{d} {\bf A} = \iint E_z \,\mathrm{d} A_z = E_z \,A + (-E_z)(-A) = 2 E_z \,A
```
The $Q_{enclosed}$ here would just be the charge density times the cross section area of the Gaussian cylinder, 
$Q_{enclosed} = \sigma \,A$ and therefore:
```{math}
2 E_z \,A = \frac{\sigma\, A}{\epsilon_0} 
```
which means we can write a simplified expression here, for $z > 0 $
```{math}
 E_z = \frac{\sigma}{2 \epsilon_0} \longrightarrow {\bf E}= \frac{\sigma}{2 \epsilon_0} \hat{\bf z}
```
and equally for $z < 0$
```{math}
E_z = \frac{\sigma}{2 \epsilon_0} \longrightarrow {\bf E}= -\frac{\sigma}{2 \epsilon_0} \hat{\bf z}
```
Therefore the electric field is given by the piecewise function:
```{math}
{\bf E} = \begin{cases} 
      -\sigma / 2 \epsilon_0\, \hat{\bf z} & z < 0 \\
       \sigma / 2 \epsilon_0 \,\hat{\bf z} & z > 0 
   \end{cases}
```

### Conductors

If we place a conductor in an exterior electric field, the mobile charge carriers now have the possibility to move.  This system seeks 
to reach an equilibrium to minimise their energy configuration.  The total electric field inside the conductor is made up of:
```{math} 
{\bf E}_{tot} = {\bf E}_{charges} + {\bf E}_{field}
``` 
and since the charges move until the system reaches a stable equilibrium, the result is 
```{math} 
{\bf E}_{interior} = - {\bf E}_{field} \quad \Rightarrow \quad {\bf E}_{tot} = (0,\,0,\,0)
``` 
meaning no more charges will move, which is a stable equilibrium. This is depicted in {numref}`conductorelectricfield`.  

```{figure} ../figures/conductorelectricfield.png
---
name: conductorelectricfield
---
The internal electric field of a conductor that has reached equilibrium after being placed in an exterior electric field.
```

### Capacitors 
A good example for a system where sheets of charge play a role is a capacitor, which we can think of as two sheets of charge, each one carrying an 
equal and opposite sets of charges $\pm Q$ as depicted in {numref}`capacitorelectricfield`.  Obviously this system is idealised, because these sheets of 
charge are <em>finite</em> - however here we will ignore edge effects.

```{figure} ../figures/capacitorelectricfield_tikz.png
---
name: capacitorelectricfield
---
Electric field $E$ within a capacitor, two plates of area $A$, top plate at $z = d$, bottom plate at $z = 0$, carrying a charge $\pm Q$.
```
For two identical plates, each carrying an equal but opposite amount of charge:
```{math}
{\bf E} = {\bf E}_{Q+} + {\bf E}_{Q-}
```
and so there will be a uniform electric field between the plates, in this case in the negative $z$ direction:
```{math}
{\bf E} = -\frac{\sigma}{2\epsilon_0}\hat{{\bf z}}  + \frac{(-\sigma)}{2\epsilon_0}\hat{{\bf z}} = -\frac{\sigma}{\epsilon_0}\hat{\bf z}
```
The electric field outside of the plates is zero, since net charge enclosed will be $- Q + Q = 0$.  

Therefore the electric field is given by the piecewise function:
```{math}
{\bf E} = \begin{cases} 
      0 & z < 0 \\
      -\sigma / \epsilon_0\,\hat{\bf z} & 0 \leq z \leq d \\
      0 & z > d 
   \end{cases}
```

To turn this field into a voltage, we need one fact about electric potential, which we'll derive properly in the next chapter: moving a test charge through a field $\bf E$ along a path $C$ changes its potential $\phi$ by
```{math}
:label: EFieldpotentialRecap
\phi(\mathbf{r}) = -\int_C \mathbf{E}\cdot \mathrm{d}\mathbf{r},
```
i.e. $\phi$ is (minus) the work done per unit charge in moving in from a reference point to $\mathbf{r}$. The potential *difference* between the plates, $V_E$, is just $\phi$ evaluated between $z=0$ and $z=d$. Using this, we can calculate $V_E$ between the plates:
```{math}
V_E = -\left(\int_{r_0}^{d}{\bf E} \cdot \mathrm{d} {\bf \ell} -\int_{r_0}^{0}{\bf E} \cdot \mathrm{d} {\bf \ell} \right) = 
\frac{\sigma\,d}{\epsilon_0} 
```
which can be used to find an expression for the capacitance:
```{math}
C = \frac{Q}{V_E} = \frac{\sigma \,A\,\epsilon_0}{\sigma\,d} = \frac{A}{d}\,\epsilon_0
```
Clearly therefore the capacitance can be increased with a larger plates area $A$ and/or smaller plate separation $d$.  In each case the plates can 
therefore carry a bigger charge and therefore will result in a larger capacitance $C$.  Likewise if we can increase the size of the permittivity 
$\epsilon_0 \rightarrow \epsilon = \epsilon_0(1+\chi_E)$ within a medium, we can increase the capacitance.

### Finite Lines of Charge (No Symmetry — Superposition Required)
Equation {eq}`InfiniteChargeLineEField` is only true for an infinite line of charge, if we have a finite collection of charges, as depicted in 
{numref}`Finitelineofcharge`, then we lose some of the symmetries of the system — there's no Gaussian surface that makes the flux integral trivial here, so the superposition method from Equations {eq}`SuperpositionN`–{eq}`SuperpositionContinuous` is the way to proceed.

```{figure} ../figures/FiniteLineOfCharges2.png
---
name: Finitelineofcharge
---
An finite line of charges, with charge density $\lambda$, with length $L$, aligned over the $x$ axis.
```

#### Semicircular Arc
Lets start with a simpler problem first though, a semicircular arc of charge, as depicted in {numref}`SemiCircularArcofCharge`
```{figure} ../figures/SemiCircularArcofCharge.png
---
name: SemiCircularArcofCharge
---
An finite line of charges, with charge density $\lambda$, arranged in a semicircular arc of length $L$ and centered on the origin.
```
What are the symmetries of this semicircular system? Well if we consider a section of the arc, it will carry a charge $\mathrm{d} Q$ which we can rewrite as 
$\mathrm{d} Q = \lambda \mathrm{d} \ell$.  Given that for a circular arc $\ell = r \theta$ and since $L = \pi r$, therefore 
```{math}
\mathrm{d} Q = \frac{\lambda\,L}{\pi} \mathrm{d} \theta
```
where $\theta$ is an angle that moves round the arc, as we define in {numref}`AngularArcofCharge`.
```{figure} ../figures/SemiCircularArcofCharge2.png
---
name: AngularArcofCharge
---
Semicircular arc of charges, centered on the origin, with charge element $\mathrm{d} Q$, length $L$, radius $r$ and angle $\theta$.
```
Clearly now we want to integrate over all the charges $\mathrm{d}Q$ which will involve integrating over all angles $\mathrm{d} \theta$.  Since we are treating 
these infinitesimal charge elements as point charges, the magnitude of the electric field has the form:
```{math}
\mathrm{d} E = \frac{\mathrm{d}Q}{4 \pi\,\epsilon_0\,r^2} = \frac{\pi \,\mathrm{d}Q}{4\,\epsilon_0\,L^2}
```
The direction of the field components however will change depending on whereabouts along the ring we are, clearly are $\theta = 0$, the field is directed along the $x$-axis only:
```{math}
\mathrm{d}{\bf E}_{\theta = 0} = \frac{\pi \,\mathrm{d}Q}{4\,\epsilon_0\,L^2} \,\hat{\bf i} + 0 \,\hat{\bf j}
```
Whilst if we examine the field at $\theta = -\pi/2$ and $\theta = \pi/2$, we notice that the electric field will be aligned in the positive and negative $y$-axis directions (respectively):
```{math}
\mathrm{d}{\bf E}_{\theta = -\pi/2} &=\, 0 \,\hat{\bf i} + \frac{\pi \,\mathrm{d}Q}{4\,\epsilon_0\,L^2} \,\hat{\bf j} \\
\mathrm{d}{\bf E}_{\theta =\pi/2} &=\, 0 \,\hat{\bf i} - \frac{\pi \,\mathrm{d}Q}{4\,\epsilon_0\,L^2} \,\hat{\bf j} 
```
In fact we see that there will always be a cancellation of the $y$ components of the electric field from the arc, we can always pair up the components over 
$-\pi/2 \leq \theta \leq \pi/2$, this leaves just the $x$ components:
```{math}
\mathrm{d}{\bf E}_{\theta} &=\, \frac{\pi \,\mathrm{d}Q}{4\,\epsilon_0\,L^2} \Big[ \cos(\theta) \,\hat{\bf i} + \sin(\theta) \,\hat{\bf j} \Big] \\
\int_0^{\bf E} \mathrm{d}{\bf E}_{\theta} &=\,  \frac{\pi}{4\,\epsilon_0\,L^2} \frac{\lambda\,L}{\pi} \int_{-\pi/2}^{\pi/2} \Big(\cos(\theta)\,\hat{\bf i} + 
\sin(\theta)\,\hat{\bf j} \Big)\,\mathrm{d} \theta\\
{\bf E} &=\,  \frac{\lambda}{4\,\epsilon_0\,L}  \Big[\sin(\theta)\,\hat{\bf i} - \cos(\theta)\,\hat{\bf j}\Big]_{-\pi/2}^{\pi/2} = \frac{\lambda}{2\,\epsilon_0\,L} \,\hat{\bf i} + 0\,\hat{\bf j}
```
#### Rectilinear Rod
Lets return to the rod in {numref}`Finitelineofcharge`, we can set this system up in {numref}`Finitelineofcharge2`, trying to make the rod as symmetric as possible:

```{figure} ../figures/FiniteLineOfCharges3.png
---
name: Finitelineofcharge2
---
An finite line of charges, with charge density $\lambda$, with length $L$, symmetrically aligned over the $x$ axis. We pick out an element of charge indicated 
in red, so here $\mathrm{d} Q = \lambda \,\mathrm{d} x$.
```
With a line of charge, of length $L$, aligned along the $x$ axis, we can look at a point at a distance $R$ away, aligned halfway along the rod.  Once again we can break up this 
line of charge into infinitesimal chunks, each contributing $\mathrm{d} Q$ charge and then the overall electric field will be found by superposition.  The magnitude of the electric 
field at a distance $R$ from the rod appears to be given by:
```{math}
\mathrm{d} E = \frac{\mathrm{d}Q}{4\pi \,\epsilon_0\,r^2}
```
where the length $r$ can take values between $R \leq r \leq \sqrt{R^2 + L^2 / 4}$. 

In this system, we find that at $x = 0$, the electric field is only aligned in the $y$ direction:
```{math}
\mathrm{d} {\bf E}_{x = L/2} = 0\,\hat{\bf i} + \frac{\mathrm{d}Q}{4\pi \,\epsilon_0\,R^2}\,\hat{\bf j}
```
whereas the $x$ components of the electric field for all the lengths at $-L/2 \leq x < 0$ and $0 > x \leq L/2$ will pair up, to cancel out, leaving only the $y$ components:
```{math}
\mathrm{d} {\bf E} &=\, \frac{\mathrm{d}Q}{4\pi \,\epsilon_0\,r^2} \Big (\sin(\theta)\,\hat{\bf i} + \cos(\theta)\,\hat{\bf j}\Big)\\
\int_0^{\bf E} \mathrm{d} {\bf E}' &=\, \frac{\lambda }{4\pi \,\epsilon_0} \int_{-L/2}^{L/2}\Big (\frac{x}{r^3}\,\hat{\bf i} + \frac{R}{r^3}\,\hat{\bf j}\Big)\,\mathrm{d} x\\
{\bf E} &=\, \frac{\lambda}{4\pi \,\epsilon_0} \int_{-L/2}^{L/2}\Bigg(\frac{x}{(x^2 + R^2)^{3/2}}\,\hat{\bf i} + \frac{R}{(x^2 + R^2)^{3/2}}\,\hat{\bf j}\Bigg)\,\mathrm{d} x 
```
Where we have used the substitutions $\sin(\theta) = x/r = x / \sqrt{x^2 + R^2},\, \cos(\theta) = R / r = R / \sqrt{x^2 + R^2}$.  We can also use the substitution 
$x = R\,\tan(\theta) \Rightarrow \mathrm{d}x = R\,\sec^2(\theta)$ to find:
```{math}
{\bf E} &=\, \frac{\lambda}{4\pi \,\epsilon_0} \int_{x = -L/2}^{x = L/2}\Big (\frac{R \,\tan(\theta)}{R^3\,\sec^3(\theta)}\,\hat{\bf i} + 
\frac{R}{R^3\,\sec^3(\theta)}\,\hat{\bf j}\Big) R\,\sec^2(\theta)\,\mathrm{d} \theta \\
 &=\,\frac{\lambda}{4\pi \,\epsilon_0\,R} \int_{x = -L/2}^{x = L/2}\Bigg(\sin(\theta)\,\hat{\bf i} + \cos(\theta)\,\hat{\bf j}\Bigg)\,\mathrm{d} \theta \\
 &=\,\frac{\lambda}{4\pi \,\epsilon_0\,R} \Big[ -\cos(\theta)\,\hat{\bf i} + \sin(\theta)\,\hat{\bf j}\Big]_{x = -L/2}^{x = L/2} \\
 &=\,\frac{\lambda}{4\pi \,\epsilon_0\,R} \Big[ -\frac{R}{(x^2 + R^2)^{1/2}}\,\hat{\bf i} + \frac{x}{(x^2 + R^2)^{1/2}}\,\hat{\bf j}\Big]_{-L/2}^{L/2} \\
 &=\,\frac{\lambda}{4\pi \,\epsilon_0\,R} \Big( 0 \,\hat{\bf i} + \frac{L}{(L^2/4 + R^2)^{1/2}}\,\hat{\bf j}\Big) 
```
Which results in:
```{math}
{\bf E} = \frac{\lambda\,L }{4\pi \,\epsilon_0\,R\,\sqrt{L^2/4 + R^2}}\,\hat{\bf j}
```
Notice that in the limit of $L \gg 1$, this would look like:
```{math}
{\bf E} \rightarrow \frac{\lambda}{2\pi \,\epsilon_0\,R}\,\hat{\bf j}
```
which is essentially the result for the infinite line of charge in Equation {eq}`InfiniteChargeLineEField`.

We note therefore that the relevant expression for the magnitude of the electric field at a distance $R$ from the rod is found from just the $y$ component:
```{math}
:label: EFieldWire
\mathrm{d} E &=\, \frac{\mathrm{d}Q}{4\pi \,\epsilon_0\,r^2}\,\cos(\theta) = \frac{\mathrm{d}Q\,R}{4\pi \,\epsilon_0\,r^3}\\
\Rightarrow E &=\,  \frac{\lambda}{4\pi \,\epsilon_0}\int_{rod} \frac{R}{r^3}\,\mathrm{d}x = \frac{\lambda}{4\pi \,\epsilon_0\,R} \Bigg[\frac{x}{\sqrt{x^2+R^2}}\Bigg]_{rod}
```


### ${\bf D}$ Field*
We find it is possible to have conductors carry a net charge, say $+Q$, however electrostatic fields do not permeate far through a conductor, the charge is 
essentially carried at the surface.  If we have an oscillating electric field ${\bf E}(\omega)$, then the <b>Skin Effect</b> is observed in a conductor and 
there is a measurable <b>Skin Depth</b>, $\delta(\omega)$ of the field in the conductor.  

We won't spend a lot of time discussing electromagnetic fields within transmission media, however one way to investigate how electric fields 
propagate within a material that isn't an insulator (or vacuum), say a conductor (or semi-conductor), is to investigate the electric 
<b>Displacement Field</b> ${\bf D}$.   In doing so we must include the effects of frequency dependent permittivity $\epsilon(\omega)$ in our equations, 
it is usually more useful to consider the so-called Displacement field ${\bf D}$:
```{math} 
{\bf D} = \epsilon(\omega)\,{\bf E} = \epsilon_0\, {\bf E} + {\bf P} = \epsilon_0\,\left(1 + \chi_E \right)\,{\bf E}
``` 
where ${\bf P}$ is the polarization density and $\chi_E$ is the electric susceptibility.  These expressions let us write Gauss's law as:
```{math}
\iint {\bf D}\cdot \mathrm{d} {\bf A} = Q_{free}
``` 
and also mean that the depending the nature of the material and fields in question, the relative permittivity $\epsilon_r (\omega)$ is related through: 
```{math} 
\epsilon(\omega) = \epsilon_0\,\epsilon_r(\omega)
``` 
$\epsilon(\omega)$ is responsible for effects such as reflection and rainbows, producing energy dissipation effects, which we would see in the wave dispersion relation.

## Gravitational Analogue
One of the grand goals of physics is to understand nature through the same equations but on different scales - so called <mark>universality</mark>.  We
find that the equations in electrostatics can be used to discuss Newton's law of gravitation.  We notice that the equations are essentially just a 
redefinition of fields and constants:
```{math}
F_C = \frac{1}{4\pi \epsilon_0}\frac{Q_1\,Q_2}{r^2} \Longleftrightarrow F_G = -G\frac{\,M_1\,M_2}{r^2}
```
where $F_G$ is negative as it is only an attractive force, these suggest that by analogy:  
```{math}
\frac{1}{\epsilon_0} \Longleftrightarrow -4\pi\, G, \quad \quad Q_i \Longleftrightarrow M_i
```
Our electric field here $\mathbf{E}$ has a direct analogue in the gravitational field $\mathbf{g}$:
```{math}
\mathbf{E} = \frac{\mathbf{F}_E}{Q} \Longleftrightarrow \mathbf{g} = \frac{\mathbf{F}_N}{M}
```
and therefore we could examine Gauss's law for gravitational fields:
```{math}
:label: gravfieldGauss
\iint \mathbf{g} \cdot \mathrm{d} \mathbf{A} = -4\pi\,G\,M_{enclosed}
```
An application of this is understanding the interior gravitational field of a large uniform astrophysical body (e.g. the Earth), 
which we find results in the analogue of {numref}`electricfieldsphere` — the same shell theorem, this time for gravity. It's a fitting close to the chapter: everything we've built for electric charges — Coulomb's law, superposition, Gauss's law, the shell theorem — carries over term-for-term to gravitating masses.
