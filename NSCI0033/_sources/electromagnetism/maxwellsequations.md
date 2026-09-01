# Maxwell's Equations

## Gauss's Law in Differential Form
Lets revisit what we have learnt about Gauss's law for electric charges
```{math}
\iint_A  {\bf E} \cdot\,\mathrm{d} {\bf A} = \frac{Q_{encl}}{\epsilon_0}
```
since the charge $Q_{encl}$ is enclosed within some closed surface area, that is the boundary to a volume, we can equally think about a charge density inside that 
volume:
```{math}
\iint_A  {\bf E} \cdot\,\mathrm{d} {\bf A} = \iiint_V \frac{\rho}{\epsilon_0}\,\mathrm{d} V
```
If we recall the divergence theorem, it states that the flux of a vector field passing a closed surface area is related to the divergence of the vector field 
within the volume, so for an electric field
```{math}
\iint_A  {\bf E} \cdot\,\mathrm{d} {\bf A} = \iiint_V \nabla \cdot {\bf E}\,\mathrm{d} V
```
so we can write that, up to a boundary term
```{math}
\iiint_V \left(\nabla \cdot {\bf E} - \frac{\rho}{\epsilon_0}\right)\,\mathrm{d} V = 0
```
in order for this expression to be true for <em> any </em>  volume $V$ considered, the expression within the integrand must equal zero, meaning that:
```{math}
:label: divE
\nabla \cdot {\bf E} = \frac{\rho}{\epsilon_0} 
```
Likewise we can do the same for magnetic fields, which in the absence of magnetic monopoles will look like:
```{math}
:label: divB
\nabla \cdot {\bf B} = 0 
```


## Ampère's Law in Differential Form
We can revisit Ampère's law, with the displacement current:
```{math}
\oint_{\ell}  {\bf B} \cdot\,\mathrm{d} {\bf \ell} = \mu_0 I + \mu_0\epsilon_0\iint_A \frac{\partial {\bf E}}{\partial t}\cdot\mathrm{d}{\bf A}
```
Given we know the Stoke's theorem tells us that the summing of a vector field around a closed loop will be related to the curl of the field, for the magnetic field:
```{math}
\oint_{\ell}  {\bf B} \cdot\,\mathrm{d} {\bf \ell} = \iint_A \left(\nabla \times {\bf B}\right)\cdot\mathrm{d}{\bf A}
```
Also we can think about the current $I$ in terms of a current density ${\bf J}$ through some conductor with surface area $A$, meaning that:
```{math}
I = \iint_A {\bf J}\cdot\mathrm{d}{\bf A}
```
which all put together gives:
```{math}
\iint_A \left( \nabla \times {\bf B} - \mu_0 {\bf J} - \mu_0\epsilon_0\frac{\partial {\bf E}}{\partial t}\right)\cdot\mathrm{d}{\bf A} = 0
```
in order for this expression to be true for <em> any </em> bounding area $A$ considered, the expression within the integrand must equal zero, meaning that:
```{math}
:label: curlB
\nabla \times {\bf B} = \mu_0 {\bf J} + \mu_0\epsilon_0\frac{\partial {\bf E}}{\partial t}
```


## Faraday's Law in Differential Form
Finally looking at Faraday's law again:
```{math}
\mathcal{E} = -\frac{\partial}{\partial t}\iint_A {\bf B}\cdot \mathrm{d} {\bf A} = -\iint_A \frac{\partial {\bf B}}{\partial t}\cdot \mathrm{d} {\bf A}
```
The EMF $\mathcal{E}$ can be thought of as a potential difference induced by the changing magnetic flux - in a circuit this potential difference pushes charges, 
causing a current to flow.  We can write $\mathcal{E}$ as a contour integral, summing up each of the infinitesimal electric field segments 
$\mathrm{d} {\bf \ell}$ in the circuit:
```{math}
\mathcal{E} = -\int_{{\bf r}_1}^{{\bf r}_2} {\bf E} \cdot \mathrm{d}{\bf \ell} = \oint_c {\bf E} \cdot \mathrm{d}{\bf \ell}
```
where the final sign on the integral is given by the convention for clockwise conventional current.  {numref}`MagnetInACoil` shows that a positive 
change in $\Phi_B$ eventually produces current in a negative direction.  

We can rewrite this using Stoke's theorem:
```{math}
\oint_\ell {\bf E} \cdot \mathrm{d} \ell= \iint_A \left(\nabla \times {\bf E}\right)\cdot \mathrm{d} {\bf A} \nonumber
```
and so this can all be written as:
```{math}
\iint_A \left(\nabla \times {\bf E} + \frac{\partial {\bf B}}{\partial t}\right)\cdot \mathrm{d} {\bf A} = 0
```
in order for this expression to be true for <em> any </em> bounding volume $A$ considered, the expression within the integrand must equal zero, meaning that:
```{math}
:label: curlE
\nabla \times {\bf E} = - \frac{\partial {\bf B}}{\partial t} 
```


## Maxwell's Equations in Vacuum
We can collect together Equations {eq}`divE`, {eq}`divB`, {eq}`curlB` and {eq}`curlE` and present as Maxwell's equations:
```{math}
:label: MaxwellsEqns
\nabla\cdot {\bf E} &= \frac{\rho}{\epsilon_0}    \\
\nabla \cdot {\bf B} &= 0   \\
\nabla \times {\bf E} &= -\frac{\partial {\bf B}}{\partial t}   \\
\nabla \times {\bf B} &= \mu_0 {\bf J} + \mu_0\epsilon_0\frac{\partial {\bf E}}{\partial t} 
```
These are <b>local</b> equations, they can be solved at points in space ${\bf r}$, rather than the integral form of each which are <b>global</b> equations - this 
is because they require us to think in terms of the bounding surfaces $\bf A$.  Another thing to notice is that the second / third of Maxwell's equations 
are <em>homogeneous</em>, they are sourced only by the ${\bf E},\,{\bf B}$ fields, whereas the first / fourth equations are <em>inhomogeneous</em>, being 
sourced by additional scalar/vector fields $\rho,\,{\bf J}$.  


## Maxwell's Equations in Matter*
Recall that all the Maxwell equations in {eq}`MaxwellsEqns` are only valid in vacuum, within matter however electromagnetic fields are better described in terms of the
${\bf E} \rightarrow {\bf D}$ and ${\bf B} \rightarrow {\bf H}$ fields, which we use to rewrite Maxwell's equations in matter as:
```{math}
:label: MaxwellsEqnsMatter
\nabla\cdot {\bf D} &= \rho_{free}   \\
\nabla \cdot {\bf H} &= 0   \\
\nabla \times {\bf E} &= -\frac{\partial {\bf B}}{\partial t} \\
\nabla \times {\bf H} &=  {\bf J}_{free} + \frac{\partial {\bf D}}{\partial t} 
```
where $\rho_{free}$ and ${\bf J}_{free}$ represent charges that move within matter.  

### Boundary Conditions at an Interface*
Since real systems are rarely uniform all the way to infinity, it's worth asking how ${\bf E},\,{\bf D},\,{\bf B},\,{\bf H}$ behave when we cross a 
boundary between two different media (or between a medium and vacuum). We can find these <b>boundary conditions</b> by shrinking Gauss's-law 
pillboxes and Ampère/Faraday loops down until they hug the interface.
```{figure} ../figures/BoundaryConditionsInterface.png
---
name: BoundaryConditionsInterface
---
<b>Left</b> — a pillbox shrunk flat across the interface, used to find the normal-component jump conditions on $\bf D,\,B$. <b>Right</b> — a loop 
shrunk flat the same way, used to find the tangential-component conditions on $\bf E,\,H$.
```

**Normal components.** Take a thin pillbox straddling the interface, with its flat faces parallel to the surface and its height shrunk to zero. 
Only the flat faces contribute to the flux integral, so Gauss's law $\oint {\bf D}\cdot\mathrm{d}{\bf A} = Q_{free,enc}$ gives:
```{math}
:label: BoundaryDnormal
D_{2\perp} - D_{1\perp} = \sigma_{free}
```
i.e. the normal component of $\bf D$ jumps by exactly the free surface charge density $\sigma_{free}$ on the interface. Since $\nabla\cdot{\bf B}=0$ 
always (Equation {eq}`divB`), the same pillbox argument applied to $\bf B$ finds no equivalent source term:
```{math}
:label: BoundaryBnormal
B_{2\perp} = B_{1\perp}
```
— the normal component of $\bf B$ is always continuous.

**Tangential components.** Now take a thin rectangular loop straddling the interface, with its long sides parallel to the surface and its short 
sides shrunk to zero. Faraday's law $\oint {\bf E}\cdot\mathrm{d}{\bf \ell} = -\mathrm{d}\Phi_B/\mathrm{d}t$ has its right-hand side vanish as the 
loop's enclosed area shrinks to zero, leaving:
```{math}
:label: BoundaryEtangential
E_{2\parallel} = E_{1\parallel}
```
— the tangential component of $\bf E$ is always continuous. Applying the same shrinking-loop argument to Ampère's law $\oint {\bf H}\cdot 
\mathrm{d}{\bf \ell} = I_{free,enc}$, the displacement-current term vanishes with the area but a free <em>surface</em> current density $K_{free}$ 
can still contribute to $I_{enc}$ even in the limit:
```{math}
:label: BoundaryHtangential
H_{2\parallel} - H_{1\parallel} = K_{free}
```

**A familiar special case.** Inside a conductor in electrostatic equilibrium we already found ${\bf E}=0$ (recall the Conductors section from the 
first chapter). Equation {eq}`BoundaryEtangential` then tells us the tangential field just outside the conductor's surface must vanish too — the 
electric field at a conductor's surface is always purely normal to it, exactly as the field lines were drawn in that earlier figure.


## Magnetic Monopoles*
If magnetic monopoles were found to exist, then we could add the additional terms to Maxwell's equations that would need to be present:
```{math}
:label: MaxwellsEqnsBMonopole
\nabla\cdot {\bf E} &= \frac{1}{\epsilon_0}\,\rho_E  \\
\nabla \cdot {\bf B} &= \mu_0 \,\rho_B  \\
\nabla \times {\bf E} &= - {\bf J}_B -\frac{\partial {\bf B}}{\partial t}  \\
\nabla \times {\bf B} &= \mu_0 {\bf J}_E + \mu_0\epsilon_0\frac{\partial {\bf E}}{\partial t}
```
where $\rho_B$ is the monopole charge density and $\bf J_B$ is the monopole current density, which are the magnetic counterparts to the familiar electric field 
$\rho_E,\, {\bf J_E}$.  We notice the increase degree of symmetry between the equations here now - all the equations are now inhomogeneous.

Additionally if there are $Q_B = \iiint \rho_B\,\mathrm{d}V$ which could move under magnetic (and therefore also electric) fields, we would have to amend the expression 
for the Lorentz force law in Equation {eq}`LorentzForce` :
```{math}
{\bf F} = Q_E\left( {\bf E} + {\bf v} \times {\bf B} \right) + Q_B\left( {\bf B} - \frac{1}{c^2}{\bf v} \times {\bf E} \right)
```
where $Q_B$ is a magnetic charge. No current evidence of these in nature, but symmetry breaking of GUT theories suggest they <em>should have existed</em> and ideas like 
cosmic inflation are proposed to explain the non-observation just as a vast dilution within our observable universe.  The observed quantisation of electric charge, into 
chunks no smaller than $\pm e$ can be explained by the presence of a <em>single</em> magnetic monopole in our universe, as Dirac proposed in 1931.  A good paper on magnetic 
monopoles is [here](https://doi.org/10.1080/00107514.2012.685693), Dirac's paper can be found [here](https://doi.org/10.1098/rspa.1931.0130) and for more on 
cosmic inflation, check out any good lecture course on, such as these from [DMTP](http://www.damtp.cam.ac.uk/user/tong/cosmo/cosmo.pdf).

## Solving Maxwell's Equations

We now have Maxwell's equations in hand - the rest of this chapter looks at what they predict in a few important cases: propagation in vacuum (electromagnetic 
waves), the polarisation states those waves can take, and propagation inside a conductor.

### Electromagnetic Waves
Using Maxwell's equations, we can see that there are two scalar equations and two vector equations, in the form of coupled ODEs.  Lets rewrite these in terms of 
one field and then try to solve.  Recall the Lagrange identity for $\nabla$ with a vector ${\bf A}$: 
```{math}
\nabla \times \left(\nabla \times {\bf A}\right) = \nabla (\nabla \cdot {\bf A}) - \nabla^2 {\bf A} 
```
If we take the curl of Equation {eq}`curlE`:
```{math}
\nabla \times \left(\nabla \times {\bf E}\right) = \nabla (\nabla \cdot {\bf E}) - \nabla^2 {\bf E} = 
\nabla \times \left(  -\frac{\partial {\bf B}}{\partial t}\right)  = -\frac{\partial}{\partial t}\left(\nabla \times {\bf B} \right)
```
where we have used the fact that the order of mixed partial derivatives doesn't matter for any well behaved function in the last step.  This allows us to 
substitute in Equation {eq}`curlB` and so decouple the ${\bf B}$ field:
```{math}
\nabla (\nabla \cdot {\bf E}) - \nabla^2 {\bf E} = -\mu_0\frac{\partial\, {\bf J}}{\partial t} - \mu_0\epsilon_0 \frac{\partial^2\, {\bf E}}{\partial t^2}
```
If we then assume vacuum conditions, with no charges $\rho = 0$ or currents ${\bf J} = (0,0,0)$ present, then $\nabla \cdot {\bf E} = 0$ and this equation becomes
```{math}
:label: EMwaveeqn
\nabla^2 {\bf E} = \mu_0\epsilon_0 \frac{\partial^2\, {\bf E}}{\partial t^2} 
```
which is a wave equation!  Recall the general 3D wave equation for a disturbance $\psi$ travelling at speed $v$:
```{math}
:label: GeneralWaveEqn3D
\nabla^2 \psi = \frac{1}{v^2}\frac{\partial^2 \psi}{\partial t^2}
```
Comparing Equation {eq}`EMwaveeqn` with this general form, we can associate: 
```{math}
:label: SpeedOfLight
c = \frac{1}{\sqrt{\mu_0\epsilon_0}} 
```
and we can also find wave solutions for $\bf B$, with the same constant wave speed $c$.  Einstein was led (in part) to his celebrated Special Theory of Relativity by 
noticing that the speed of light $c$ is related to two vacuum parameters that are thought to be constant.

If we solve for $\bf E,\ B$ from Equation {eq}`EMwaveeqn`, these produce:
```{math}
{\bf E} &= {\bf E_0}\,\exp(i({\bf k}\cdot {\bf x} - \omega t))\\
{\bf B} &= {\bf B_0}\,\exp(i({\bf k}\cdot {\bf x} - \omega t))
```
where $\bf E_0,\, B_0$ are the polarization vectors of the electric and magnetic field, {numref}`EMPlaneWaves` shows some different choices of $\bf E_0,\, B_0$ for plane 
polarised and circularly polarised waves.
```{figure} ../figures/EMWaves1.png
---
name: EMPlaneWaves
---
<b> Left Pane </b> - Depiction of electric and magnetic plane waves, 
<b> Right Pane </b> - Depiction of electric and magnetic circularly polarised waves.
```

### Polarisation of Waves
Plugging in wave solutions into Maxwell's equations in vacuum:
```{math}
:label: kEBperp
\nabla \cdot {\bf E} &= \,0 \Longrightarrow {\bf k} \cdot {\bf E}_0 = 0 \\
\nabla \cdot {\bf B} &= \,0 \Longrightarrow {\bf k} \cdot {\bf B}_0 = 0 \\
\nabla \times {\bf E} &= \,-\frac{\partial {\bf B}}{\partial t} \Longrightarrow {\bf k} \times {\bf E}_0 = \omega\, {\bf B}_0 
```
These first two equations means $\bf k \perp E$ and $\bf k \perp  B$ and the third that $\bf B \perp (k,\, E)$ implying $\bf E \perp B$.  

Therefore once we pick a direction of oscillation for $\bf E$, then $\bf B$ is also set (and vice-versa).  Choosing to orientate along the $z$ axis, Equation {eq}`kEBperp` 
implies in general:
```{math}
{\bf k} = \begin{bmatrix}
 0 \\
 0 \\
 k_z
\end{bmatrix} 
\Longrightarrow {\bf E}_0 = 
\begin{bmatrix}
 E_x \\
 E_y \\
 0
\end{bmatrix}
```
For plane polarised solutions, we must pick one of $E_x,\,E_y$ to be zero, such that the oscillations are only in <em>one</em> dimension and clearly the wave propagates 
in a perpendicular $z$ dimension.  So lets pick $E_y = 0$, which results in:
```{math}
:label: PlaneWaveSolns
{\bf E}_0 = 
\begin{bmatrix}
 E_x \\
 0 \\
 0 
\end{bmatrix}
\Longrightarrow {\bf B}_0 = \frac{1}{\omega}({\bf k}\times {\bf E})= 
\begin{bmatrix}
 0 \\
 E_x \,k_z/\omega\\
 0
\end{bmatrix}  = 
\begin{bmatrix}
 0 \\
 B_y \\
 0
\end{bmatrix} 
```

### Drude Model
In addition to solving Maxwell's for single electric charges, magnetic dipoles or in vacuum, we can also find other simple solutions.  Within a conductor, 
with an electric field ${\bf E}$ present, we can think about Ohm's law 
```{math}
V = I\,R
```
where $V$ is the voltage applied over a conductor, $I$ is the current flowing through a conductor and $R$ is the electrical resistance.  Each of these is potentially 
a variable - the resistance of a conductor can change depending on the length or cross-sectional area of the material.  A better way to think about conductors and 
resistances is through the resistivity $\rho$:
```{math}
\rho = R\frac{A}{\ell}
``` 
where $R$ is the electrical resistance, $\ell$  is the length of the conductor and $A$ is the cross-sectional area of the conductor, as depicted in {numref}`resistivity`.  
```{figure} ../figures/Resistivity_geometry.png
---
name: resistivity
---
A schematic of the geometry of some resistive material between some electrical contacts on both ends.
```

Thus we can rewrite Ohm's law as:
```{math}
V = \rho\,\frac{\ell\,I}{A} \Rightarrow \frac{I}{A} = \frac{1}{\rho}\frac{V}{\ell}
```
or terms of fields this is written:
```{math}
{\bf J} = \sigma\, {\bf E}
```
where $\sigma$ is the conductivity of the material, $\rho = 1 / \sigma$ and $\bf J$ is the current density. This is often known as the basis of the <b>Drude Model</b> of 
conductors.  

Substituting this model into Maxwell's equations, we can now source $\bf J$ with this relation, if we choose to ignore free charges again $\rho = 0$ and by solving for $\bf E$:
```{math}
\nabla^2 {\bf E} = \mu_0 \sigma \frac{\partial {\bf E}}{\partial t} + \mu_0\epsilon_0 \frac{\partial^2 {\bf E}}{\partial t^2}
```
Which should look familiar as a damped harmonic oscillator from the Waves section.  Using the travelling wave solution ansatz, we find a dispersion relation of the form: 

```{math}
k^2 = \mu_0\epsilon_0\omega^2 + i \mu_0\sigma\omega
```
which is now in general complex! 

We can rewrite this in the form of a relative permittivity $\epsilon_r(\omega)$.  Then we will take $k^2 = \omega^2 / c^2 = \omega^2 \,\mu_0 \,\epsilon(\omega)$ with
$\epsilon = \epsilon_0\,\epsilon_r$ and so:
```{math}
\epsilon_r(\omega) = \frac{\epsilon(\omega)}{\epsilon_0} = \underbrace{1}_{vacuum\, part} + \underbrace{i \frac{\sigma}{\epsilon_0\omega}}_{dispersion\,part} 
```
If we calculate the energy of waves travelling through this media, the dispersion part corresponds to the energy losses of the electromagnetic field.

Maxwell's equations can also be rewritten in terms of a scalar and vector potential $\phi,\,{\bf A}$ - a different, and often more powerful, way to view the same physics.

## Electromagnetic Scalar and Vector Potentials (non-examinable)

There is a different way to view these equations of electromagnetism, using the rules of vector calculus. Lets begin simply by expressing the 
electric field ${\bf E}$ in terms of a potential:
```{math}
:label: electricpotential1
{\bf E} = -\nabla \phi
```
where $\phi = \phi(x,\,y,\,z)$ is the scalar electric potential.  Gauss's law $\nabla\cdot {\bf E} = \rho/\epsilon_0$ means this now forms a Poisson equation:
```{math}
\nabla^2\phi = -\frac{\rho}{\epsilon_0}
```
However the issue with Equation {eq}`electricpotential1` is that it lacks any time dependence, which to solve Faraday's law 
$\nabla \times {\bf E} = -\partial {\bf B}/\partial t$ can cause issues:
```{math}
\nabla \times {\bf E} = -\nabla \times \nabla \phi = 0 
```
where this result stems simply from vector calculus identities.  Therefore in order to solve problems with time dependence, we must add a vector potential ${\bf A}$:
```{math}
{\bf E} = -\nabla \phi - \frac{\partial {\bf A}}{\partial t}
```
Substituting this into Faraday's law now results in:
```{math}
\nabla \times {\bf E} = -\nabla \times \nabla \phi - \nabla \times \frac{\partial {\bf A}}{\partial t} = 
0 - \frac{\partial}{\partial t}\left(\nabla \times {\bf A}\right) = - \frac{\partial {\bf B}}{\partial t}
```
which neatly suggests that:
```{math}
{\bf B} = \nabla \times {\bf A}
```
which again through vector calculus identities satisfies $\nabla \cdot {\bf B} = 0$.  If we re-examine Gauss's and Ampère's laws in light of these additions we find:
```{math}
\nabla \cdot {\bf E} &= \,-\frac{\partial}{\partial t}\left( \nabla \cdot {\bf A}\right) - \nabla^2\phi = \frac{\rho}{\epsilon_0}\\
\nabla \times {\bf B} &=\, \nabla \times \left( \nabla \times {\bf A} \right) = \mu_0 {\bf J} + \mu_0 \epsilon_0 \frac{\partial {\bf E}}{\partial t} \\ 
&= \,\mu_0 {\bf J} - \mu_0 \epsilon_0 \frac{\partial}{\partial t} \nabla \phi - \mu_0 \epsilon_0 \frac{\partial^2 {\bf A}}{\partial t^2}
```
which we can rearrange, collect together terms and use vector identities to find a modified wave equation:
```{math}
\frac{1}{c^2}\frac{\partial^2 {\bf A}}{\partial t^2} = 
\nabla^2 {\bf A} - \nabla \left(\nabla \cdot {\bf A} + \frac{1}{c^2}\frac{\partial \phi}{\partial t} \right) + \mu_0 {\bf J}
```
These two sets of equations are non-trivial to solve for $\phi$ and ${\bf A}$. There are however a number of symmetries in this system of equations, 
one is that we can shift the parameters $\phi,\,{\bf A}$ by functions of space and time and see what equations these should satisfy:
```{math}
{\bf A} &\rightarrow\, {\bf A} + \alpha({\bf x},\,t) \\
\phi &\rightarrow\, \phi + f({\bf x},\,t)
```
where $f$ is a scalar shift and $\alpha$ is a vector shift.  If these shifts are to be symmetries of the electromagnetic equations, 
then they should NOT change the electric and magnetic fields overall, which means that:
```{math}
{\bf E} &\rightarrow -\frac{\partial}{\partial t}\left( {\bf A} + \alpha\right) - \nabla(\phi + f) = {\bf E} - \frac{\partial \alpha}{\partial t} - \nabla f \\
{\bf B} &\rightarrow \nabla \times \left( {\bf A} + \alpha\right) = \nabla \times {\bf A} + \nabla \times \alpha = {\bf B} + \nabla \times \alpha 
```
and hence for unchanged fields, we must simultaneously satisfy:
```{math}
\nabla \times \alpha &=\, 0 \\
\frac{\partial \alpha}{\partial t} + \nabla f &=\, 0
```
Given that we can write a vector field with vanishing curl as a gradient of a scalar, 
```{math}
\alpha = \nabla \lambda
```
this means our second condition has the form
```{math}
\nabla f = -\frac{\partial \alpha}{\partial t} = -\nabla \left(\frac{\partial \lambda}{\partial t} \right)
```
which we can rewrite our initial transformations in terms of 
```{math}
{\bf A} &\rightarrow\, {\bf A} + \nabla \lambda\\
\phi &\rightarrow\, \phi - \frac{\partial \lambda}{\partial t}
```
Despite these transformations leaving ${\bf E},\,{\bf B}$ unchanged, the equations for Gauss's and Ampère's laws are not invariant, since $\nabla \cdot {\bf A}$ 
is still unconstrained.  Thus we can use different choices of $\phi$ and ${\bf A}$ here to simplify solving these.  These different choices are known as 
<b>Gauge Choices</b>.

Two choices are particularly common. The <b>Lorenz gauge</b> imposes:
```{math}
\nabla \cdot {\bf A} + \frac{1}{c^2}\frac{\partial \phi}{\partial t} = 0
```
which is exactly the combination needed to turn the modified wave equation above (and its scalar counterpart) into two clean, decoupled wave 
equations — one for $\bf A$, one for $\phi$ — each sourced only by ${\bf J}$ or $\rho$ respectively. The <b>Coulomb gauge</b>, $\nabla\cdot{\bf A}=0$, 
is often more convenient in problems with no time dependence, since it reduces Gauss's law back to the familiar Poisson equation for $\phi$ alone.

Writing electromagnetism this way opens the door to genuinely quantum effects with no classical analogue - the clearest example is the 
Aharonov-Bohm (AB) effect, in which the potentials $\phi,\,{\bf A}$ produce a measurable physical effect (a phase shift in a charged particle's 
wavefunction) even in a region where ${\bf E}$ and ${\bf B}$ are both exactly zero.  For more information on the AB effect, check out 
[these DAMTP notes](https://www.damtp.cam.ac.uk/user/tong/qhe/qhe.pdf).



