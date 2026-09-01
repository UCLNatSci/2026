# Energy in an Electromagnetic Field

We've now met electric and magnetic fields individually, seen how they interact through Maxwell's equations, and derived the electromagnetic wave 
solutions that follow from them.  One question we haven't yet answered directly: where, physically, is the energy in all of this actually stored - 
in the charges themselves, or in the fields that surround them?  We already have some of the pieces we need from the discussion of potential energy 
back in electrostatics; here we generalise that idea into a complete picture of energy in the electromagnetic field, how it flows, and how both 
connect back to Maxwell's equations themselves.

## Electric Potential and Potential Energy

### Work and Potential Energy
We can see that if we have charges that are free to move in space and some are at rest, the presence of a moving 
charge or uniform electric field will cause a force to act on these free charges to move, pick up kinetic energy 
and have non-zero momentum.  Therefore an electric field carries <b>Electric Potential Energy</b>.  The work done 
$\mathrm{d} W$ on a charge $Q$ in the presence of an electric field ${\bf E}$ moving a distance $\mathrm{d} {\bf r}$ in the 
field would be given by:
```{math}
\mathrm{d} W = Q\,{\bf E}\,\cdot \mathrm{d} {\bf r}
```
and therefore the change in electric potential energy $\mathrm{d} U$ is found to be:
```{math}
:label: elecpotenergy
\mathrm{d} U = - Q\,{\bf E}\,\cdot \mathrm{d} {\bf r} \Rightarrow U = -\int_{\mathcal{C}} Q\,{\bf E}\,\cdot \mathrm{d} {\bf r}
```
For a point charge $Q$, centered on the origin, producing an electric field, then a charge moving in from $r \rightarrow \infty$ 
up to a distance $r_0$, the potential energy is:
```{math}
U = -\,\frac{Q\,Q_s}{4\pi\,\epsilon_0}\int_{\infty}^{r_0} \frac{{\bf e_r}}{r^2}\,\cdot \mathrm{d} {\bf r} = 
\frac{Q\,Q_s}{4\pi\,\epsilon_0}\frac{1}{r_0}
```

### Electric Potential
This gives rise to the idea of <b> Electric Potential </b> $\phi$,
```{math}
:label: EFieldpotential
\phi({\bf r}) = -\int_c {\bf E} \cdot \mathrm{d} {\bf r}
```
Here $\phi$ is the amount of energy per unit charge given to $Q$ when moving on some path $C$ through an electric field from a point with 
zero potential to position $\bf r$.  As the Helmholtz decomposition theorem in Equation {eq}`HelmholtzDecomp` shows, $\bf E$ would
in general have divergence and curl components, however if $\bf E$ is curl free, then we can write:
```{math}
:label: Efieldgradpotential
{\bf E} = -\nabla \phi 
```
We can also see that $\phi$ is related to the potential energy $U$, 
```{math}
U = Q\,\phi
``` 
For a point charge $Q_S$ producing an electric field, the electrical potential is given by:
```{math}
\phi = -\frac{Q_S}{4\pi\,\epsilon_0}\int_{\infty}^{r_0}\frac{{\bf e_r}}{r^2}\cdot\mathrm{d}{\bf r} 
= -\frac{Q_S}{4\pi\,\epsilon_0}\int_{\infty}^{r}\frac{\mathrm{d}r}{r^2} = \frac{Q_S}{4\pi\,\epsilon_0}\frac{1}{r_0}
```
The term <b>Potential Difference</b> is given to the difference between the electric potentials $\Delta \phi$ between 
two points $({\bf r_1,\, r_2} )$ in an electrostatic system:
```{math}
\Delta \phi = {\phi}_2 - {\phi}_1 &= -\int_{\infty}^{r_2} {\bf E} \cdot \mathrm{d} {\bf r} - 
\left (- \int_{\infty}^{r_1} {\bf E} \cdot \mathrm{d} {\bf r}\right) 
= \int_{r_2}^{\infty} {\bf E} \cdot \mathrm{d} {\bf r}+ \int_{\infty}^{r_1} {\bf E} \cdot \mathrm{d} {\bf r}\\ 
&= \int_{r_2}^{r_1} {\bf E} \cdot \mathrm{d} {\bf r}= -\int_{r_1}^{r_2} {\bf E} \cdot \mathrm{d} {\bf r}
```

### Potential Energy of a Charge Distribution
Suppose we have a system of two charges, how does $U$ change?  $Q_1$ and $Q_2$ will each produce an 
electrostatic field which a test charge $Q$ coming in from $r \rightarrow \infty$ will feel and therefore $U$ has the form:
```{math}
U = \frac{Q}{4 \pi\,\epsilon_0}\left(\frac{Q_1}{r_1} + \frac{Q_2}{r_2}\right)
```
where $r_1,\, r_2$ are the distances between the charges $Q_1,\, Q_2$ and the test charge.  We can generalise this for $N$ point charges 
$Q_1, \,Q_2, \, \dots,\, Q_N$:
```{math}
U = \frac{Q}{4 \pi\,\epsilon_0}\left(\frac{Q_1}{r_1} + \frac{Q_2}{r_2} + \dots + \frac{Q_N}{r_N}\right) = 
\frac{Q}{4 \pi\,\epsilon_0}\,\sum_{i=1}^N \frac{Q_i}{r_i}
```
We should notice however that this is the potential energy that is a result of a charge $Q$ being introduced into the system, 
but clearly if there are two or more charges already in the system, they too possess electric potential energies because there are 
also pairs of charges mutually interacting:
```{math}
U = \frac{1}{4\pi\,\epsilon_0}\frac{Q_1\,Q_2}{|r_1-r_2|}
```
We can also think about this in terms of potentials, e.g. $\phi({\bf r_1})$ is as a result of charge $Q_1({\bf r_1})$, therefore here:
```{math} 
U = \frac{1}{2}\bigg[Q_2\,{\phi}_1(r_2) + Q_1\,{\phi}_2(r_1)\bigg] 
```
where the $1/2$ factor is to avoid the over counting of the interaction field $Q_1 \rightarrow Q_2$ and $Q_2 \rightarrow Q_1$.  These 
expressions can be generalised for $N$ point charges:
```{math}
:label: intrinsicelecpotenergy
U &= \,\frac{1}{2}\sum_{i=1}^N Q_i\,{\phi}({\bf r}_i)  \\ 
&=  \,\frac{1}{2}\left(\frac{1}{4\pi\,\epsilon_0}\right)\sum_{i=1}^N Q_i\, \sum_{j=1}^{N(j \neq i)} \frac{Q_j}{|r_i-r_j|}
```

## Energy Density in the Electric Field
Recall the intrinsic electrostatic potential energy $U_E$ from a system of charges from Equation {eq}`intrinsicelecpotenergy`, we can 
modify this to consider a continuous charge density $\rho({\bf r})$:
```{math}
U_E = \frac{1}{2}\sum_{i=1}^N Q_i\,{V_E}({\bf r}_i) \rightarrow U_E  = \frac{1}{2}\iiint \rho({\bf r}) \,V_E({\bf r}) \, \mathrm{d} V 
```
Given Equation {eq}`divE`, we can rewrite this using Gauss's law in differential form:
```{math}
U_E  = \frac{1}{2}\,\epsilon_0\,\iiint V_E\,(\nabla\cdot {\bf E})\, \, \mathrm{d} V 
```
For some vector field ${\bf A}$ and scalar field $B$, we find the following vector identity applies:
```{math}
\nabla\cdot \left( {\bf A}\,B\right) = {\bf A}\,\cdot(\nabla\, B) + B\,\nabla\cdot {\bf A} \Longrightarrow B\,\nabla\cdot {\bf A} = 
\nabla\cdot \left( {\bf A}\,B\right) - {\bf A}\,\cdot(\nabla\, B)
``` 
and therefore the potential energy result becomes:
```{math}
U_E  = \frac{1}{2}\,\epsilon_0\,\left[\iiint \nabla\cdot (V_E\,{\bf E}) \, \mathrm{d} V - \iiint {\bf E}\cdot (\nabla\,V_E) \, \mathrm{d} V\right]
```
Using the divergence theorem on the first term and applying the definition of $V_E$ from Equation {eq}`Efieldgradpotential`, this reduces to:
```{math}
U_E &=\frac{1}{2}\,\epsilon_0\,\left[\iint V_E\,{\bf E} \cdot \mathrm{d} {\bf A} - \iiint {\bf E}\cdot (-{\bf E}) \, \mathrm{d} V\right] \\
&=\frac{1}{2}\,\epsilon_0\,\left[-\iint V_E\,(\nabla V_E) \cdot \mathrm{d} {\bf A} - \iiint {\bf E}\cdot (-{\bf E}) \, \mathrm{d} V\right] \\
&=\frac{1}{2}\,\epsilon_0\,\left[\iiint E^2 \, \mathrm{d} V -\,\iint V_E\,(\nabla V_E) \cdot \mathrm{d} {\bf A} \right]
```
If we integrate over all space, then since $V_E(r) \rightarrow 0$ for $r \rightarrow \infty$ by definition, the second term here goes to zero.  
Then we can define the energy density $u_E$ through:
```{math}
U_E = \iiint u_E\,\mathrm{d} V= \iiint \frac{1}{2}\,\epsilon_0\,E^2 \, \mathrm{d} V \Longrightarrow u_E = \frac{1}{2}\,\epsilon_0\,E^2 
```

**Connection to the parallel-plate capacitor.** For the capacitor from the previous chapter, the field between the plates is uniform, 
$E = \sigma/\epsilon_0 = V_E/d$, filling a volume $A\,d$. The total stored energy is then just the energy density times this volume:
```{math}
U_E = u_E\,(A\,d) = \frac{1}{2}\,\epsilon_0\,\left(\frac{V_E}{d}\right)^2 (A\,d) = \frac{1}{2}\left(\frac{\epsilon_0\,A}{d}\right)V_E^2 = \frac{1}{2}\,C\,V_E^2
```
using the capacitance $C = \epsilon_0 A/d$ found previously — so the two ways of counting the energy (stored in the field, or stored in the 
charge configuration on the plates) agree exactly.

## Energy Density in the Magnetic Field
Consider a long solenoid (uniform magnetic field inside), of length $ \ell $, cross-sectional area $ A $, with $ N $ turns, carrying a current $ I $.
```{figure} ../figures/SolenoidEnergyDensity.png
---
name: SolenoidEnergyDensity
---
A long solenoid of length $\ell$, cross-sectional area $A$, and $N$ turns, carrying current $I$ and producing a uniform interior field $\bf B$.
```

From Ampère's law,
```{math}
B = \mu_0 \frac{N}{\ell} I,
```

Assuming the magnetic field is uniform over the cross-section of the solenoid, the magnetic flux through a single turn is
```{math}
\Phi = BA = \left(\mu_0 \frac{N}{\ell} I\right)A.
```

If the current $ I $ changes slowly with time, the magnetic flux $ \Phi $ also changes, inducing an emf around the windings.  
By Faraday's law,
```{math}
\mathcal{E} = -N\frac{\mathrm{d}\Phi}{\mathrm{d}t}.
```

Substituting $ \Phi = \mu_0 \frac{N}{\ell} I A $,
```{math}
\mathcal{E}
= -N\frac{\mathrm{d}}{\mathrm{d}t}\left(\mu_0 \frac{N}{\ell} I A\right)
= -N(\mu_0 N A/\ell)\frac{\mathrm{d}I}{\mathrm{d}t} = -\mu_0 \frac{N^2 A}{\ell}\frac{\mathrm{d}I}{\mathrm{d}t}.
```

To increase the current, the power supply must do work against this induced (back) emf.  
The instantaneous power delivered is
```{math}
P = I(-\mathcal{E})
= I\left(\mu_0 \frac{N^2 A}{\ell}\frac{\mathrm{d}I}{\mathrm{d}t}\right).
```

The total energy supplied in increasing the current from $ 0 $ to $ I $ is
```{math}
U = \int_0^t P\,\mathrm{d}t
= \mu_0 \frac{N^2 A}{\ell}\int_0^I I\,\mathrm{d}I
= \mu_0 \frac{N^2 A}{\ell}\left(\frac{I^2}{2}\right).
```

Hence,
```{math}
U = \frac{1}{2}\mu_0 \frac{N^2 A}{\ell} I^2.
```

Recall the self-inductance $L$ from the previous chapter (Equation {eq}`SelfInductanceDef`) — for this solenoid, $L = \mu_0 N^2 A/\ell$, exactly 
the coefficient appearing above. The energy result can therefore be written compactly, and quite generally, as:
```{math}
U = \frac{1}{2}\,L\,I^2
```
which is the magnetic-field analogue of the capacitor result $U_E = \tfrac{1}{2}\,C\,V_E^2$ found above — in each case, the energy is stored in the 
field itself, but it is often more convenient to talk about it in terms of the circuit element ($L$ or $C$) that produces that field.

From
```{math}
B = \mu_0 \frac{N}{\ell} I,
```
we have
```{math}
I = \frac{B\ell}{\mu_0 N}.
```

Substituting into the expression for $ U $,
```{math}
U
= \frac{1}{2}\mu_0 \frac{N^2 A}{\ell}
\left(\frac{B^2\ell^2}{\mu_0^2 N^2}\right)
= \frac{1}{2}\frac{A\ell}{\mu_0}B^2.
```

Since $ A\ell = V $ is the volume inside the solenoid,
```{math}
U = V\frac{B^2}{2\mu_0}.
```

The total magnetic energy is related to the energy density $ u_B $ by
```{math}
U = \int u_B\,\mathrm{d}V.
```

For a uniform magnetic field inside the solenoid,
```{math}
u_B = \frac{U}{V} = \frac{B^2}{2\mu_0}.
```

This magnetic energy is the work required to "pump up" the current against the induced emf created by the changing magnetic flux.

We can also see that the form of the Equation {eq}`curlB` in vacuum reveals that the units of the ${\bf B}$ field are related to the ${\bf E}$ field by:
```{math}
:label: BfromE
\frac{[B]}{[\textrm{Length}]} = \epsilon_0\,\mu_0\,\frac{[E]}{[\textrm{Time}]} \Rightarrow [B] = [E]\,[\textrm{Speed}]\,\epsilon_0\,\mu_0 
```
Equation {eq}`SpeedOfLight` says $c = 1/\sqrt{\epsilon_0\,\mu_0}$, hence using $c$ as the wave speed, $u_B$ has the form:
```{math}
u_B = \frac{1}{2}\,\epsilon_0\,c^2\,B^2 = \frac{1}{2\,\mu_0}\,B^2
```
 
## Energy Flux and the Poynting Vector
The total intrinsic energy density of electromagnetic fields is given by:
```{math}
u = u_E + u_B = \frac{1}{2}\left(\epsilon_0\,E^2 + \frac{1}{\mu_0}\,B^2 \right)
```
Equations for $u$ also appear within Maxwell's equations, take Equations {eq}`curlB` and {eq}`curlE`:
```{math}
:label: Spart1
\frac{1}{\mu_0}{\bf E} \cdot \nabla \times {\bf B} =\left({\bf J} + \epsilon_0\frac{\partial {\bf E}}{\partial t} \right)\cdot {\bf E} = 
{\bf J} \cdot {\bf E} + \frac{\partial}{\partial t}\left( \frac{1}{2}\epsilon_0 E^2 \right)
```
```{math}
:label: Spart2
\frac{1}{\mu_0}{\bf B} \cdot \nabla \times {\bf E} =-\frac{1}{\mu_0}\left(\frac{\partial {\bf B}}{\partial t}\right)\cdot {\bf B} = 
-\frac{\partial}{\partial t}\left( \frac{1}{2\,\mu_0}B^2 \right)
```
Tidying up these expressions (subtracting Equation {eq}`Spart2` from Equation {eq}`Spart1`) we find:
```{math}
\frac{1}{\mu_0}{\bf E} \cdot \nabla \times {\bf B} - \frac{1}{\mu_0}{\bf B} \cdot \nabla \times {\bf E} = {\bf J} \cdot {\bf E} + \frac{\partial u}{\partial t}
```
Finally through $ \nabla \cdot ({\bf A} \times {\bf B}) = (\nabla \times {\bf A}) \cdot {\bf B} - {\bf A} \cdot (\nabla \times {\bf B})$, we rewrite as:
```{math}
\frac{\partial u}{\partial t} = -\nabla \cdot {\bf S} - {\bf J} \cdot {\bf E}
```
where we identify the vector ${\bf S}$ as the <b>Poynting Vector</b>:
```{math}
{\bf S} = \frac{1}{\mu_0}{\bf E} \times {\bf B}
```
which indicates the flow of electromagnetic energy within a system - recall we talked about the flow of wave energy in the waves section with 
a vector of this form.  

The form of this equation draws similarity with the <b> Continuity Equation:</b>
```{math}
\frac{\partial \rho}{\partial t} = -\nabla \cdot {\bf F} - \sigma
```
where $\rho$ is the density of quantity $X$ being investigated, ${\bf F}$ is the flux of $X$ and $\sigma$ is the rate at which $X$ is 
generated per unit volume per unit time.  Thus we can see that the Poynting vector ${\bf S}$ is the electromagnetic energy flux and 
${\bf J}\cdot {\bf E}$ relates to the energy given to free charges with current density ${\bf J}$ - the field's energy isn't conserved on its 
own, it is continually exchanged with the matter carrying that current.

## Electromagnetic Plane Waves
Recall the plane wave solutions from Equation {eq}`PlaneWaveSolns`:
```{math}
{\bf E} &=\begin{bmatrix}
 E_0 \\
 0 \\
 0 
\end{bmatrix}\,\exp(i(k_z z - \omega t)) \\
{\bf B} &= \begin{bmatrix}
 0 \\
 B_0 \\
 0
\end{bmatrix} \,\exp(i(k_z z  - \omega t)) 
```
These are complex phasors - the physical fields are their real parts, $ {\bf E} = E_0\,\cos(k_z z - \omega t)\,\hat{\bf x}$ and 
$ {\bf B} = B_0\,\cos(k_z z - \omega t)\,\hat{\bf y}$.  Since the Poynting vector ${\bf S} = \frac{1}{\mu_0}{\bf E}\times{\bf B}$ is *bilinear* in 
the fields, we must take these real parts *before* forming the product - multiplying the complex exponentials directly would throw away the 
time-averaged flux entirely.  Using the real fields:
```{math}
{\bf S} = \frac{1}{\mu_0}{\bf E}\times{\bf B} = \frac{E_0\,B_0}{\mu_0}\,\cos^2(k_z z - \omega t)\,\hat{\bf z}
```
and using $\cos^2\theta = \frac{1}{2}\left(1 + \cos(2\theta)\right)$:
```{math}
{\bf S} = \frac{E_0\,B_0}{2\,\mu_0}\Big[1 + \cos\big(2(k_z z - \omega t)\big)\Big]\,\hat{\bf z}
```
which suggests for wave oscillations in the $({\bf x},\,{\bf y})$ planes, the wave energy is transmitted in the ${\bf z}$ direction, 
as we see in {numref}`EMPlaneWaves` (we knew this from the Waves chapter).  Two features are worth pulling out separately here:
- There is a constant, non-zero <em>average</em> flux $\langle {\bf S}\rangle = \frac{E_0 B_0}{2\mu_0}\,\hat{\bf z}$ - this is the net rate the 
  wave transports energy, and we will re-derive it independently (and check it agrees) in the next section.
- On top of that average, there is an <em>oscillating</em> part at twice the frequency and half the wavelength of ${\bf E}$ and ${\bf B}$ 
  themselves: interestingly the energy flux speed is still $v_S = c = v_{E,\,B}$, but the wavelength $\lambda_S = \frac{1}{2}\lambda_{E,\,B}$ and 
  frequency $f_S = 2\,f_{E,\,B}$ are changed.


## Characteristic Impedance*
Another way to view these results is through Equation {eq}`kEBperp`, 
```{math}
{\bf S} = \,\frac{1}{\mu_0}{\bf E}\times {\bf B} = \frac{1}{\mu_0}{\bf E}\times \left(\frac{1}{\omega} {\bf k} \times {\bf E}\right) 
= \frac{1}{\omega\,\mu_0} \bigg[ \left({\bf E}\cdot {\bf E}\right){\bf k} - \left({\bf E} \cdot {\bf k} \right){\bf E} \bigg]
```
where we have used the triple vector product expression, and given Equation {eq}`kEBperp` shows that $\bf E,\, k$ are perpendicular:
```{math}
{\bf S} = \frac{1}{\omega\,\mu_0}|{\bf E}|^2\,\,{\bf k} = \frac{k_z}{\omega\,\mu_0}|{\bf E}|^2\,\,\hat{{\bf z}}
```
Given that $\omega / k_z = c$ here, this means we can write the expression as:
```{math}
{\bf S} = \frac{1}{c\,\mu_0}\,|{\bf E}|^2\,\,\hat{{\bf z}}
```
For a plane wave this will be a time varying expression, however recall in the Waves section we discussed time averaging waves when finding 
their power. For the plane wave propagating along the $z$ axis in {eq}`PlaneWaveSolns`:
```{math}
{\bf E} = \textrm{Re}\Big[{\bf E_0}\,\exp(i({\bf k \cdot x} - \omega t))\Big] = {\bf E_0}\,\cos(k_z x - \omega t)
```
therefore we find that:
```{math}
S_{\langle T \rangle} &= \frac{1}{\eta}{E_0}^2\left(\frac{1}{T}\int_0^T\,\cos^2(k_z x - \omega t)\,\mathrm{d}t\right) \\
&= \frac{{E_0}^2}{2\,\eta\,T}\left(\int_0^T\,\left(\cos(2(k_z x - \omega t))+1\right)\,\mathrm{d}t\right)\\ 
&= \frac{{E_0}^2}{2\,\eta\,T}\left[\frac{1}{2\omega}\sin(2(k_z x - \omega t))+t\right]_0^T\\
&= \frac{1}{2 \eta}\,{E_0}^2
```
where $\eta$ is the characteristic impedance of the transmission medium, which has units of electrical resistance $\Omega$. In a vacuum, this takes the value 
$\eta \simeq 377\, \Omega$, but in matter its value will vary according to $\epsilon(\omega),\,\mu(\omega)$, as mentioned previously.  This matches 
exactly the average flux $\langle {\bf S}\rangle = E_0 B_0/(2\mu_0)$ found directly from the fields above, since in vacuum $B_0 = E_0/c$ and 
$\eta = \mu_0 c$: $E_0 B_0/(2\mu_0) = E_0^2/(2\mu_0 c) = E_0^2/(2\eta)$, as it must.

## Radiation Pressure*
The Poynting vector tells us how energy flows in an electromagnetic wave — but a wave doing work on the charges it encounters (recall the 
${\bf J}\cdot{\bf E}$ term from the energy-conservation argument above) is also exerting a force on them, in just the right direction to push them 
along the direction of propagation. Averaged over a cycle, this amounts to a genuine <b>radiation pressure</b>.
```{figure} ../figures/RadiationPressure.png
---
name: RadiationPressure
---
An absorbing surface (left) receives momentum at a rate $\langle S\rangle/c$; a perfectly reflecting surface (right) receives twice that, since the 
field's momentum is reversed rather than absorbed.
```

For a surface that fully absorbs an incident wave, momentum (like energy) is delivered at a rate set by $\langle S\rangle /c$, so the pressure 
exerted is:
```{math}
P_{rad} = \frac{\langle S \rangle}{c}
```
For a surface that instead perfectly <em>reflects</em> the wave, the field's momentum is reversed rather than absorbed — exactly as in an elastic 
collision, this doubles the momentum transfer:
```{math}
P_{rad} = \frac{2\,\langle S \rangle}{c}
```
Radiation pressure from sunlight is tiny (order $\mu\textrm{Pa}$ at Earth's orbit) but not negligible over large areas or long times — it is a real 
engineering constraint on solar sails, and can dominate the orbital perturbations of small enough dust grains and satellites.
