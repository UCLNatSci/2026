# Magnetism

## Lorentz Force
We discussed in Equation {eq}`EFieldCharge` the definition of electric fields based on the Coulombic force, giving us the relation between the force $\bf F$ acting on a charge $q$ 
sitting in an electric field $\bf E$:
```{math}
{\bf F} = q{\bf E}
```
A natural question now is what is the analogous expression for charges in a magnetic field $\bf B$?

To find an answer to this, lets think about current flowing in a wire and the resulting magnetic field:
```{math}
\begin{matrix}
\textrm{Current} & \rightarrow & \textrm{Charge velocity} & \rightarrow & \textrm{Magnetic field at a distance} \,{\bf B(r)} & \rightarrow & \textrm{Biot-Savart Law} \\
I &  & {\bf v} = v\,\hat{\bf z} & & {\bf r} = r\,\hat{{\bf r}}& & {\bf B} \propto {\bf v} \times {\bf r} \propto  v\,r\,\hat{{\bf \theta}}
\end{matrix}
```
There is a force acting on the charges (due to a potential difference), which pushes the charges in the cylindrical $\hat{\bf z}$ direction, this produces a perpendicular (radial) 
magnetic field $\bf B(r)$, which by the Biot-Savart law is in the $\hat{\theta}$ direction.  Therefore it should not come as a great surprise that the effect on a charge $q$ moving 
with velocity ${\bf v}$ in a magnetic field ${\bf B}$ is a force that also acts in a perpendicular direction to both the field and the velocity $F \propto {\bf v} \times {\bf B}$, 
thus the magnetic force follows:
```{math}
{\bf F}_B = q\,\left({\bf v}\times {\bf B} \right)
```
We can write the total force acting on a charge $Q$ moving with a velocity ${\bf v}$ in an electric field ${\bf E}$ and a magnetic field ${\bf B}$:
```{math}
:label: LorentzForce
{\bf F} = {\bf F}_E + {\bf F}_B = q\left({\bf E} + {\bf v} \times {\bf B} \right)
```

```{figure} ../figures/LorentzForce.png
---
name: LorentzForce
---
A graphical depiction of the Lorentz force on a point charge $+q$, the $\bf E,\, B$ fields are depicted, alongside the momentary velocity $\bf v$ and each of the individual 
components of the force and the overall force.  
```

This is known as the <b>Lorentz</b> force and shows a few differences between the electric ${\bf E}$ and magnetic ${\bf B}$ fields acting on a charge $q$:
- The force ${\bf F}_E$ due to the electric field acting on $q$ is simply proportional and in the same direction of the the field ${\bf E}$.

- The force ${\bf F}_B$ due to the magnetic field acting on $q$ is proportional to the magnitude of the magnetic field and charge velocity, 
but moves in a perpendicular direction to both, due to the cross product ${\bf v}\times{\bf B}$.

- The magnetic force $|{\bf F}_B| = q|{\bf v}||{\bf B}|\sin(\theta)$, which means that if $|{\bf v}| = 0$, there is no force due to the magnetic field.  Therefore 
we see that if there is no charge velocity, the magnetic field has no effect on charges, it is only because moving charges produce a magnetic field that an external 
field may then interact with it.  Additionally this means if the magnetic field ${\bf B}$ is directed parallel to the charge velocity ${\bf v}$ i.e. $\theta = 0$, 
then the magnetic field has no effect on charges.  Likewise we see a maximum force felt with $\theta = \pi/2$, i.e. perpendicular charge velocity to magnetic field.

## Circular Motion in a Uniform Magnetic Field
A particularly important consequence of the Lorentz force follows directly from the bullet points above: since ${\bf F}_B = q{\bf v}\times{\bf B}$ 
is always perpendicular to $\bf v$, it can never change the <em>speed</em> of a charge, only its <em>direction</em>. For a charge $q$ (mass $m$) 
moving with speed $v$ perpendicular to a uniform field $\bf B$, the magnetic force therefore acts purely as a centripetal force, producing uniform 
circular motion:
```{math}
q\,v\,B = \frac{m\,v^2}{r} \quad \Rightarrow \quad r = \frac{m\,v}{q\,B}
```
This radius is often called the <b>cyclotron radius</b> (or gyroradius). The period of the resulting circular motion is:
```{math}
:label: CyclotronPeriod
T = \frac{2\pi r}{v} = \frac{2\pi m}{q B}
```
Notice that $T$ (and so the <b>cyclotron frequency</b> $\omega_c = qB/m$) does not depend on the speed $v$ at all — faster particles simply move on 
larger circles, taking the same time to go around. This is the operating principle of the <b>cyclotron</b>, a particle accelerator that repeatedly 
kicks charges to higher speeds while they stay resonant with a fixed-frequency alternating field, and of the <b>mass spectrometer</b>, which infers 
an unknown mass-to-charge ratio $m/q$ from a measured orbit radius $r$ at known $v,\,B$.

If we now also allow a uniform electric field ${\bf E}$, perpendicular to both $\bf v$ and $\bf B$, we can arrange for the electric and magnetic 
forces to exactly cancel:
```{math}
q\,E = q\,v\,B \quad \Rightarrow \quad v = \frac{E}{B}
```
— exactly the same balance we will meet again when we derive the motional emf in the next chapter. Only charges moving at this precise speed pass 
through undeflected; this is the basis of a <b>velocity selector</b>, often used to prepare a beam of known speed before it enters a mass 
spectrometer or cyclotron.
```{figure} ../figures/CyclotronVelocitySelector.png
---
name: CyclotronVelocitySelector
---
<b>Left</b> — a charge moving perpendicular to a uniform $\bf B$ (into the page) traces a circle of radius $r=mv/qB$. <b>Right</b> — a velocity 
selector: crossed uniform $\bf E$ and $\bf B$ fields, with only charges at $v=E/B$ passing through undeflected.
```

## Current as Moving Charge
Before we can go further — finding either the force on a current-carrying wire, or the field a current produces — it helps to translate "current" into the language 
of moving charges. If we take a conducting wire and pass an electric field ${\bf E}$ through it, free charges will begin to move setting up a current $I$. 
These moving charges will follow:
```{math} 
:label: driftvelocity
I = n\,A\,v\,q
```
where $n$ is the number density of free charges, $A$ is the conductor cross sectional area, $v = |{\bf v}|$ is the charge drift velocity and $q$ is the 
magnitude of the charge on each charge carrier.  If we take the combination of $I\,\mathrm{d} {\bf \ell}$ then:
```{math}
:label: IdlvdQ
I\,\mathrm{\bf d} \ell = n\,A\,\mathrm{d} \ell\,q\,|{\bf v}|\,\hat{\bf z} = \mathrm{d} N\,q\,{\bf v}  = \mathrm{d} Q\,{\bf v}
```
where $N$ is the number of free charges in the conductor and we have moved the vector dependence from the direction of the length element 
$\mathrm{\bf d} \ell$ to the drift velocity $\bf v$.  This suggests we have a <em>current momentum</em> $Q\,{\bf v}$ in the wire — a quantity we will put to 
immediate use both for the force on a current-carrying wire (Laplace Force, below) and for the field it produces (Biot-Savart Law).

## The Hall Effect
Equation {eq}`driftvelocity` tells us that the charge carriers in a current-carrying conductor have some drift velocity $\bf v$ — and moving 
charges in a magnetic field feel a Lorentz force. Consider a flat conducting slab of width $w$ and thickness $t$, carrying a current $I$ along its 
length, placed in a uniform field $\bf B$ perpendicular to the slab's flat face. The charge carriers drifting along the slab feel a sideways force 
$q{\bf v}\times{\bf B}$, and are pushed towards one edge of the slab.
```{figure} ../figures/HallEffect.png
---
name: HallEffect
---
The Hall effect: a current-carrying slab in a perpendicular field $\bf B$ develops a transverse charge separation, and so a transverse Hall field 
$E_H$ and voltage $V_H$, once the magnetic and electric forces on the carriers balance.
```

Charge builds up on that edge (and a deficit on the other) until the resulting transverse electric field ${\bf E}_H$ — the <b>Hall field</b> — 
exerts an equal and opposite force, restoring equilibrium:
```{math}
q\,E_H = q\,v\,B \quad \Rightarrow \quad E_H = v\,B
```
This produces a measurable transverse potential difference across the width of the slab, the <b>Hall voltage</b>:
```{math}
V_H = E_H\,w = v\,B\,w
```
Using Equation {eq}`driftvelocity` with $A = w\,t$ to eliminate the (usually unknown) drift velocity $v$ in favour of the measured current $I$:
```{math}
:label: HallVoltage
V_H = \frac{I\,B}{n\,q\,t}
```
The <b>Hall effect</b> is a genuinely useful diagnostic: since $I$, $B$ and $t$ are all directly measurable, a measured $V_H$ gives the charge 
carrier density $n$ directly — and the <em>sign</em> of $V_H$ reveals the sign of the charge carriers themselves. This is how we know, for 
example, that current in some semiconductors is effectively carried by positive charge carriers (holes) rather than electrons.

## Laplace Force
If we put a wire carrying a current $I$, which has electrons moving with a drift velocity $v$, in a magnetic field $\bf B$, then by Ampère's law the current's magnetic 
field $\bf B$ should interact, producing some reaction force $\bf F$ on the wire.  From Equation {eq}`IdlvdQ`, we find:
```{math}
:label: IdlvdQ2
\int_0^{Q_{tot}}{\bf v}\,\mathrm{d}Q = \int_0^{\bf L} I\,\mathrm{\bf d}\ell \Rightarrow Q_{tot}\,{\bf v} = I\,{\bf L}
```
therefore using the Lorentz force law, the force on a wire of length $L = |\bf L|$ within a magnetic field $\bf B$ will follow:
```{math}
{\bf F} = Q\,{\bf v} \times {\bf B} = I\,{\bf L} \times {\bf B}
```
which we depict in {numref}`FisBIL`, showing a straight wire meeting a uniform magnetic field at an angle $\alpha$. This is sometimes known under the name of 
the <b>Laplace Force</b> or colloquially as <em>F is BIL</em>.
```{figure} ../figures/FisBIL.png
---
name: FisBIL
---
Right-hand rule for the force $\bf F$ on a wire carrying a current $I$ in a uniform magnetic field $\bf B$, with the wire meeting the field at an angle $\alpha$ 
(the vector $L$ is aligned with the direction of conventional current).
```
Likewise if we wish to calculate the force on wire that is not straight, we can use the expression from Equation {eq}`IdlvdQ2`:
```{math}
{\bf F} = \left(\int_0^{Q_{tot}}{\bf v}\,\mathrm{d}Q\right) \times {\bf B} = \left(\int_0^{\bf L} I\,\mathrm{\bf d} \ell\right) \times {\bf B}
```
where we consider the line segments $\mathrm{\bf d} \ell$ over the length of the wire and then integrate up.

## Biot-Savart Law
Experimentally we observe that a currents flowing in wires produce magnetic fields, as seen in {numref}`BfieldCurrent`.  As the iron filings pattern shows,  larger currents 
(here from more current carrying wire) produce stronger magnetic fields, so lets posit $B \propto I$.

```{figure} ../figures/WireFillings.jpg
---
name: BfieldCurrent
---
Observed magnetic field from a current carrying wire.
```

We can see that such a system displays cylindrical symmetry, as there is rotational invariance around the current, aligned on the $z$ axis. The magnetic 
fields direction appears to follow the right handed screw rule, as shown in {numref}`RHScrewRule`.
```{figure} ../figures/CurrentBField.jpg
---
name: RHScrewRule
---
Circular magnetic field from a current carrying wire follows the right hand screw rule
```
How can we understand the fields created by moving currents in the wire? Lets revisit charges in a line, 
which we will approximate as a line of charge.  We considered the electrostatics of a finite line of charge in {numref}`finitelineofcharge`, 
which we can modify in {numref}`finitelineofcurrent` with a current $I$.  Lets split up the wire into length elements $\mathrm{d} {\bf \ell}$, 
each of which we can imagine contributes to the magnetic field at a given point $r$ away from the wire.
```{figure} ../figures/FiniteLineOfCurrent.png
---
name: finitelineofcurrent
---
Examining the fields around a finite line of current $I$, broken up into length elements $\mathrm{\bf d}\ell = \mathrm{d} \ell\,\hat{\bf z}$ 
which are aligned along the $z$ axis.
```
Lets revisit Equation {eq}`EFieldWire` replacing static charges $\mathrm{d} Q$ with moving charges $\mathrm{d} Q\,{\bf v}$ (Equation {eq}`IdlvdQ`) and call this the ${\bf B}$ field:
```{math}
\mathrm{d} E = \frac{1}{4\pi\,\epsilon_0}\frac{\mathrm{d} Q \,|{\bf R}|}{|{\bf r}|^3} 
\longrightarrow \mathrm{d} B = \frac{\mu_0}{4\pi}\,\frac{\mathrm{d} Q\,|{\bf v}|\,|{\bf R}|}{|{\bf r}|^3}
```
Note also that we replaced the electric field constant $\epsilon_0$ with a magnetic field constant $\mu_0$.  {numref}`finitelineofcurrent` shows $R = r\sin(\theta)$, hence:
```{math}
\mathrm{d} B = \frac{\mu_0}{4\pi}\,\frac{\mathrm{d} Q\,|{\bf v}|\,|{\bf r}|\,\sin(\theta)}{|{\bf r}|^3}
```
and therefore given the definition of the cross product, we can convert this into a vector equation:
```{math}
\Rightarrow\mathrm{d} {\bf B} = \frac{\mu_0}{4\pi}\,\frac{\mathrm{d} Q\,{\bf v}\times {\bf r}}{|{\bf r}|^3} = 
\frac{\mu_0}{4\pi}\,\frac{I\,\mathrm{\bf d}\ell\,\times {\bf r}}{\,|{\bf r}|^3} = 
\frac{\mu_0}{4\pi}\,\frac{I\,\mathrm{\bf d}\ell\,\times \hat{{\bf r}}}{|{\bf r}|^2}
``` 
Thus the observed magnetic field from a wire carrying current $I$ at a distance ${\bf r}$ is given by the <b>Biot-Savart Law:</b>
```{math}
:label: BSLAw
{\bf B}({\bf r}) = \frac{\mu_0}{4\pi}\int_C \frac{I \, \mathrm{\bf d}\ell\times\hat{{\bf r}}}{|{\bf r}|^2} 
```
which is depicted in {numref}`BiotSavart`.  We see that the cylindrical symmetry is made explicit, for a wire carrying a current $I$ in the 
$z$ direction, we would measure (at a radial distance $r$ away from the wire) a magnetic field ${\bf B}$ moving in the ${\bf \theta}$ direction - 
following the right hand screw rule.  We see that each element $\mathrm{d} \ell$ along the current carrying wire contributes to the total magnetic field 
${\bf B}$ at every point $r$ through the line integral, not just the current element in the $z$ plane with the magnetic field $B_\theta$. 
```{figure} ../figures/Biot-Savart.png
---
name: BiotSavart
---
Direction of magnetic field element $\mathrm{d} {\bf B}$ produced from a wire element $\mathrm{d} {\bf \ell}$ 
carrying current $I$ at a distance ${\bf r}$ from the wire element.
```
The <em>magnetic field constant</em> $\mu_0$, also known as the <b>vacuum permeability </b> here is used in the definition of the SI current unit, the Ampère ($A$) which is defined to be:
```{math}
\mu_0 = 4\pi\times 10^{-7}\,N\,A^{-2}
```
For an infinite wire, we can use Equation {eq}`InfiniteChargeLineEField` and take $\lambda \rightarrow \lambda\,|{\bf v}| = I$:
```{math}
:label: InfiniteWireBField
{\bf B} = \frac{\mu_0\,I}{2\pi\,r}\,\hat{{\bf \theta}} 
```

## Gauss's Law for Magnetism
Now that we have got electric fields under control, we should turn our head to magnetic fields.  There are clearly some relationships between the two, as well 
discovering currents, fields and magnets all may interact.  Lets consider a bar magnet, as shown in {numref}`BarMagnetBField`, the field lines show the 
circulation of magnetic field lines from the North pole and into the South pole.  A simple way we can observe this is with iron filings or a compass, to trace 
out the field lines.  
```{figure} ../figures/BarMagnetBFields.png
---
name: BarMagnetBField
---
<b> Left Panel</b>, magnetic field lines around a bar magnet, 
<b> Right Panel</b>, pattern of iron filings indicating the magnetic field.
```
We can move from this qualitative understanding of magnetic fields to a mathematical one, using the tools we developed in Chapters 2 and 3.  Lets try and understand how 
Gauss's law works for magnetic fields:
```{math}
\Phi_B = \iint_A {\bf B} \cdot \mathrm{d} {\bf A}
```
We can see effect of doing this in {numref}`GaussLawBField`, we see that all the field lines that enter a surface also exit, meaning that the net flux is zero.  Additionally 
if we try to contain all the magnetic field lines within a surface, none of them exit and therefore the flux is zero.  Thus we find for magnetic fields:
```{math}
:label: GaussLawMagnetismEqn
\iint_A {\bf B} \cdot \mathrm{d} {\bf A} = 0 
```
```{figure} ../figures/GaussLAwMagnetism.png
---
name: GaussLawBField
---
Investigating the magnetic flux through surfaces $S_A,\, S_B$ around a bar magnet.
```
We can also interpret this through analogy to Gauss's law for electric fields:  
```{math}
\iint_A {\bf B} \cdot \mathrm{d} {\bf A} \propto \sum_i Q_{magnetic}
```
Where the $Q_{magnetic}$ would, from the direction of the field lines, represent an isolated north pole $N$.  However around a bar magnet, we see there are 
only magnetic dipoles, with north and south poles, hence the sum of the all the magnetic "charges" is found to be zero.  Gauss's law for magnetism on its 
own is not a very useful way to understand magnetic systems.  However we can find the magnetic flux through <em> open surfaces </em> to be useful, as we will see later.

### Like and Opposite Poles
We can see that the addition of different magnetic poles can produce magnetic flux, as {numref}`LikeOppositePoles` shows.  Drawing a surface between the poles 
in the middle of the diagram shows that if the net flux is zero, we have the presence of like poles.  If however there is a net flux out of (or in to) a 
surface, then there is a net presence of a north (or south pole) in or near the surface.  
```{figure} ../figures/BarMagnetBFields2.png
---
name: LikeOppositePoles
---
Field lines around bar magnets with like poles (left panel) and opposite poles (right panel) nearby.
```
Clearly the lowest energy configuration for a system with at least two different orientations of bar magnets is for opposite poles to be neighbouring.  These types of 
systems have been long studied, most notably the <b> Ising Model.</b>  We can consider long chains (in 1D) or lattices (in 2D or higher dimensions) of magnets as 
depicted in {numref}`IsingModel`.  The energy configuration of these systems can be studied using the tools of statistical mechanics.  
```{figure} ../figures/IsingModel.png
---
name: IsingModel
---
Ising models in 1D (left panel) and 2D (right panel)
```

## Ampère's Law
Going back to the magnetic field due to an infinite wire in Equation {eq}`InfiniteWireBField`:
```{math}
B_\phi = \frac{\mu_0\,I}{2\pi\,R}
```
and recall that this expression (and its electric field counterpart in {numref}`finitelineofcharge`) is derived by considering some bounding 
surface around the line of charge.  We found the boundary surface area from the circumference of the cylinder's cross sectional area and multiplying by the 
cylinder length - but in essence we found a <b> bounding contour </b> for moving charges.  If we rearrange our expression for the magnetic field:

```{math}
B_\phi\,(2\pi\,R) = \mu_0\,I \Longleftrightarrow B \times (\text{boundary around I}) = \mu_0\,I_\text{{enclosed by boundary}}
```

We can consider breaking up this boundary (containing the current $I$) into elements $\mathrm{d} {\bf \ell}$ and then through a contour integral find the LHS here, 
this would work therefore for <em> any </em> closed boundary would do, as depicted in {numref}`AmpereLawBoundary`.

```{figure} ../figures/AmperesLaw.png
---
name: AmpereLawBoundary
---
Depiction of Ampère's  circuital law, 
<b> Left Pane </b>  - Applying Ampère's law on a boundary outside or inside a cylindrical conductor carrying current $I$.  
<b> Right Pane </b> - Current $I$ enclosed by some boundary in segments $\mathrm{d} {\bf \ell}$.
```

Thus our expression for <b>Ampère's Law</b> is given by:
```{math}
:label: AmperesLaw
\oint_\ell  {\bf B} \cdot\,\mathrm{d} {\bf \ell} = \mu_0 I_{enclosed} 
```

## Displacement Current
Lets consider a simple circuit with a capacitor, as seen in {numref}`DisplacementCurrent`, we could take an Ampère's law path from the current 
flowing in to or out of the capacitor to a path cutting through the capacitor.  

```{figure} ../figures/DisplacementCurrent.png
---
name: DisplacementCurrent
---
Applying Ampère's law to a capacitor with no direct current between the plates.
```
This is problematic because there is no current flowing through the capacitor, yet the exact path taken when calculating Ampère's law should not 
change the outcome of the expression!  What we do see however is an electric field flowing within the capacity, this results in a current flowing at 
the other end of the capacitor, so we would expect some form of magnetic field contribution. To resolve this, consider the rate of flow of charge 
$I = \partial Q/\partial t$ in to or out of the capacitor, from Gauss's law we know that:
```{math}
Q = \epsilon_0 \iint {\bf E} \cdot \mathrm{d} {\bf A} \Longrightarrow I_{capacitor} = \frac{\partial Q}{\partial t} = 
\frac{ \partial}{\partial t}\left( \epsilon_0 \iint {\bf E} \cdot \mathrm{d} {\bf A}\right) = \epsilon_0 \iint \frac{ \partial {\bf E}}{\partial t} \cdot \mathrm{d} {\bf A} 
```
where we have made use of mixed partial derivatives commuting.  Note that we drop the term $\iint {\bf E}\cdot \mathrm{d} \left(\frac{\partial {\bf A}}{\partial t}\right)$ 
from the product rule, since the surface $A$ is constant in time.  So our final expression for Ampère's law may be written:
```{math}
:label: AmperesLawDisplacement
\oint_\ell  {\bf B} \cdot\,\mathrm{d} {\bf \ell} = \mu_0 I + \mu_0\epsilon_0 \iint\frac{\partial {\bf E}}{\partial t}\cdot \mathrm{d} {\bf A}
```
where we have added an additional <b>Displacement Current</b> $I_D$:
```{math}
I_D = \epsilon_0\iint\frac{\partial {\bf E}}{\partial t}\cdot \mathrm{d} {\bf A}
```

## Solving Magnetic Systems

We now have two general-purpose tools for finding the magnetic field of a current distribution — Ampère's law, and the Biot-Savart law. As with electrostatics, the trick is recognising which symmetry (if any) a system has, since that dictates which tool is actually tractable. We'll use Ampère's law for a symmetric case (a thick wire), fall back on Biot-Savart for a case with no useful symmetry (a finite wire), then build up coils, solenoids, and the force between wires from there.

### The Tools

Our first tool is **Ampère's law**, Equation {eq}`AmperesLaw`. Exactly as with Gauss's law in electrostatics, this is only straightforward to use when the current distribution has enough symmetry to make $\oint {\bf B}\cdot \mathrm{d}{\bf \ell}$ trivial to evaluate around a well-chosen bounding contour.

Our second tool is the **Biot-Savart law**, Equation {eq}`BSLAw`. This works for *any* current distribution, symmetric or not, but generally means doing the integral directly — it is the magnetic analogue of superposition.

### Magnetic Field from a Wire
Now lets consider a thick wire, modelled as a cylinder of current $I$ with cross sectional radius $R$, as depicted in {numref}`AmpereLawBoundary`, we see 
akin to solving Gauss's law,  that there are two regimes of interest:
- <b>REGION I: $r \geq R$ </b>

Applying Ampère's law, we find the $I_{enclosed} = I$ here and therefore:
```{math}
\oint {\bf B} \cdot \mathrm{d} {\bf \ell} = B_\phi\,(2\pi\,R) = \mu_0\,I \Rightarrow {\bf B} = \frac{\mu_0\,I}{2\pi\,R}\,{\mathbf{e_ \phi}}
```
    
- <b>REGION II: $r < R$ </b>

In order to find the $I_{enclosed}$ we can see from Equation {eq}`driftvelocity` that for a conductor $I \propto A$ and 
therefore we can calculate the uniform current density $\rho = I / A$.  Therefore here:

```{math}
\oint {\bf B} \cdot \mathrm{d} {\bf \ell} = B_\phi\,(2\pi\,r) = \mu_0\,I\left(\frac{\,\pi\,r^2}{\pi\,R^2}\right) \Rightarrow {\bf B} = 
\frac{\mu_0\,I\,r}{2\pi\,R^2}\,{\mathbf{e_ \phi}}
```

We see that at the boundary of the wire, $r = R$, these two magnetic field expressions agree.  Therefore the magnetic field is given by the 
piecewise function:
```{math}
{\bf B} = \begin{cases} 
      \mu_0 \,I\, r / 2 \pi\, R^2 \,\mathbf{e_\phi} & r < R \\
      \mu_0 \,I / 2 \pi\, r \,\mathbf{e_\phi} & r \geq R 
   \end{cases}
```
and we see a depiction of this in {numref}`BfieldWire`.  Note that once again the fields expression coincide at the boundary $r = R$.
```{figure} ../figures/magneticfieldwire.png
---
name: BfieldWire
---
Magnetic field around a thick wire, with cross sectional radius $R$, note the agreement of the fields at the boundary.
```

### Magnetic Field around a Finite Wire
Solving the Biot-Savart law for different situations can look tricky, however for a finite wire we can think about the system in terms of angles, 
as depicted in {numref}`BSLawAngles`.
```{figure} ../figures/BSLawWire.png
---
name: BSLawAngles
---
<b>Left Pane</b> - Geometry of a current carrying wire and solving for Biot-Savart law to calculate magnetic field at $P$, 
<b>Right Pane</b> - Converting system of wire elements into angles at $P$.
```
In this system we can think about the length element of the current, $ \mathrm{\bf d}  \ell = \mathrm{d} \ell\,\hat{\bf z}$
```{math}
\mathrm{\bf d}\ell \times \hat{{\bf r}} = \mathrm{d} \ell \,|\hat{\bf z}|\,|\hat{{\bf r}}|\, \sin(\theta)\,\hat{{\bf \theta}} = \cos(\alpha)\,\mathrm{d} \ell\, \hat{{\bf \theta}}
```
Applying Biot-Savart law here:
```{math}
{\bf B} = \frac{\mu_0}{4\pi}\int_{\mathcal{C}}\frac{I\,\mathrm{\bf d}\ell \,\times \hat{{\bf r}}}{r^2} = 
\frac{\mu_0\,I}{4\pi}\int_{\mathcal{C}}\frac{\cos(\alpha)}{r^2} \,\mathrm{d} \ell\,\hat{\theta}
```
Given $\ell = R \tan(\alpha) \Rightarrow \mathrm{d} \ell = R\,\sec^2(\alpha)\,\mathrm{d}\alpha$ and given $R = r\, \cos(\alpha) \Rightarrow r = R / \cos(\alpha)$:
```{math}
:label: FiniteWireBField
{\bf B} &=\, \frac{\mu_0\,I}{4\pi}\int_{\alpha_1}^{\alpha_2} \frac{\cos(\alpha)\,\cos^2(\alpha)}{R^2}\,R\,\sec^2(\alpha)\, \mathrm{d} \alpha\,\hat{ \theta} \\ 
&= \,\frac{\mu_0\,I}{4\pi\,R}\int_{\alpha_1}^{\alpha_2} \cos(\alpha)\,\mathrm{d} \alpha\,\hat{ \theta} \\
&=\, \frac{\mu_0\,I}{4\pi\,R}\Big[ \sin(\alpha_2) - \sin(\alpha_1)\Big]\,\hat{ \theta}
```
Notice that if we take $\alpha_2 \rightarrow \pi/2,\, \alpha_1 \rightarrow -\pi/2$:
```{math}
{\bf B} = \frac{\mu_0\,I}{2\pi\,R}\,\hat{\theta}
```
then we find the infinite wire result from Equation {eq}`InfiniteWireBField`.

### Magnetic Fields in Coils*

In order to make sense of solenoids and other systems with coils of wire, we need to first break down the system of a single circular coil of wire, 
as shown in {numref}`BFieldCoilofWire`.
```{figure} ../figures/CoilofCurrent1.png
---
name: BFieldCoilofWire
---
<b> Main Pane </b> - A circular coil of current carrying wire, sitting in the $(x,\,y)$ plane, centered on the origin.  
<b> Bottom Pane </b> - At point $P$ there is a pair-wise cancellation of the magnetic field components in the $(x,\,y )$ plane, leaving only those in the $z$ direction.
```
In order to find the magnetic field at point $P$, we can use the Biot-Savart law.  Given that the coil sits in the $(x,\, y)$ plane here and we are 
interested in the magnetic field at a point on the $z$ axis, the vectors $\mathrm{d} {\bf \ell}$ and ${\mathbf{e_ r}}$ are perpendicular, therefore we have:

```{math}
\mathrm{d} {\bf B} = \frac{\mu_0}{4\pi} \frac{I\,\mathrm{d} \ell}{r^2}\,{\mathbf{e_ z}} = \frac{\mu_0}{4\pi} \frac{I\,\mathrm{d} \ell}{z^2 + R^2}\,{\mathbf{e_ z}}
```

A further symmetry we can exploit is there since the direction of the current changes, the direction of $\mathrm{d} {\bf \ell}'$ is opposite to that of 
$\mathrm{d} {\bf \ell}''$.  We find that there will a pair-wise cancellation of some of the magnetic field components therefore around the coil, as 
shown in {numref}`BFieldCoilofWire`.  This means that the components of ${\bf B}$ that are <em> perpendicular </em> to the $z$ axis will cancel i.e. ${\bf B} \sin(\phi)$ 
and only the net <em> parallel </em> components, i.e. ${\bf B} \cos(\phi)$ will be non-zero.  Therefore the expression we need to find is:

```{math}
{\bf B} = \int_{\mathcal{C}} \frac{\mu_0}{4\pi} \frac{I\,\cos(\phi)\,\mathrm{d} \ell}{z^2 + R^2}\,{\mathbf{e_ z}} 
```

Given that $\cos(\phi) = R/\sqrt{z^2 + R^2}$, we can simplify:
```{math}
{\bf B} = \frac{\mu_0\,I\,R}{4\pi\,(z^2 + R^2)^{3/2}}\,\int_{\mathcal{C}}\mathrm{d} \ell\,{\mathbf{e_ z}} 
```
Recall that we are integrating around the current loop, not over the $z$ axis, so we have moved all the constant terms outside the integral, now 
integrating the segment elements $\mathrm{d} \ell$ round the loop produces the circumference $2\pi\,R$:

```{math}
{\bf B} = \frac{\mu_0\,I\,R}{4\pi\,(z^2 + R^2)^{3/2}} \,(2\pi\,R)\,{\mathbf{e_ z}} = \frac{\mu_0\,I\,R^2}{2(z^2 + R^2)^{3/2}} \,{\mathbf{e_ z}}
```

At the centre of the loop, $z = 0$ and therefore:

```{math}
{\bf B} = \frac{\mu_0\,I}{2R} \,{\mathbf{e_ z}}
```

If we wanted to find the magnetic field at <em> all </em> points in space, the simplification of the cross product in the Biot-Savart law would not be true and the 
calculation would be fairly complicated!  However given we know a fair amount about how magnetic fields behave, we can think about the system qualitatively, as shown 
in {numref}`BFieldCoilofWireFull`.  
```{figure} ../figures/FullBFieldCoilWire.png
---
name: BFieldCoilofWireFull
---
Full magnetic field are a coil of current carrying wire, the straight line through the middle of the coil represents the field calculated along the $z$ axis.
```

### Magnetic Dipole Moment and Torque*
Looking back at the on-axis field we just found for a single circular loop, in the far-field limit $z \gg R$ this simplifies (dropping $R^2$ next 
to $z^2$) to:
```{math}
{\bf B} \approx \frac{\mu_0\,I\,R^2}{2\,z^3}\,{\mathbf{e_ z}} = \frac{\mu_0}{4\pi}\frac{2m}{z^3}\,{\mathbf{e_ z}}
```
where we define the <b>magnetic dipole moment</b> of the loop:
```{math}
:label: MagDipoleMoment
{\bf m} = I\,A\,\hat{{\bf n}}
```
with $A = \pi R^2$ the loop area and $\hat{\bf n}$ the normal direction set by the right hand rule from the direction of current flow. This is 
exactly the magnetic analogue of the electric dipole field found in the previous chapter (Equation {eq}`DipoleField`), with 
$1/4\pi\epsilon_0 \leftrightarrow \mu_0/4\pi$ and $p \leftrightarrow m$ — indeed a current loop behaves, from far away, exactly like a tiny bar 
magnet with moment $\bf m$.

If instead this current loop sits in an external uniform field $\bf B$, we can find the torque it feels. Take a rectangular loop of sides $a$ and 
$b$ (area $A = ab$), free to rotate about an axis through its centre, with its normal $\hat{\bf n}$ making an angle $\theta$ with $\bf B$. The two 
sides of length $a$ perpendicular to the rotation axis each carry a Laplace force of magnitude $F = I\,a\,B$; these two forces are equal, 
opposite, and offset by a perpendicular distance $b\sin\theta$, forming a couple:
```{math}
\tau = F\,(b\sin\theta) = I\,a\,b\,B\sin\theta = I\,A\,B\sin\theta = m\,B\sin\theta
```
which we can write in vector form (with a similar right-hand-rule argument to fix the direction) as:
```{math}
:label: MagDipoleTorque
{\boldsymbol\tau} = {\bf m}\times{\bf B}
```
and an associated potential energy $U = -{\bf m}\cdot{\bf B}$, exactly paralleling the electric dipole result from the previous chapter.
```{figure} ../figures/MagneticDipoleTorque.png
---
name: MagneticDipoleTorque
---
<b>Left</b> — a current loop's far field looks exactly like that of a point dipole $\bf m=IA\,\hat n$. <b>Right</b> — in an external field $\bf B$, 
the Laplace forces on the loop's two sides perpendicular to the rotation axis form a couple, giving $\tau = mB\sin\theta$.
```

### Magnetic Field in Solenoids*
Through superposition of coils, we can find the magnetic field around a solenoid, as shown in {numref}`BFieldSolenoid`.  The (almost) 
uniform magnetic field inside a solenoid follows:
```{math}
B = \frac{\mu_0\,N\,I}{L}
```
where $N$ is the number of turns on the solenoid and $L$ is the length of the coil.  Likewise it is possible to find the magnetic field 
from a solenoid shaped like a torus, as depicted in {numref}`BFieldSolenoid`:
```{math}
B = \frac{\mu_0\,N\,I}{2\pi\,R}
``` 
where $R$ is the torus radius. 
```{figure} ../figures/BFieldSolenoid.png
---
name: BFieldSolenoid
---
<b> Left Pane </b>-  The magnetic field around a current carrying solenoid.  
<b> Right Pane </b> - The magnetic field around a current carrying toroidal solenoid.  
The magnetic field loops over each turn along the solenoid.

```

### Ampère's Force Law*
Given current carrying wires can produce magnetic fields, neighbouring current carrying wires can therefore feel mutual magnetic fields.  We find that this 
combination of currents and fields causes a force, as depicted in {numref}`AmpereForceLaw`.  
```{figure} ../figures/AmpereForceLaw.png
---
name: AmpereForceLaw
---
Depiction of magnetic forces, 
<b> Left Pane </b> - parallel wires magnetic fields and force $F_{12}$ - there will also be an equal and opposite $F_{21}$ due to the field from $I_2$ 
that we have not depicted here.  
<b> Right Pane </b> - face on magnetic fields of each wire, showing opposing magnetic field directions and hence a mutual attractive force.
```

The neighbouring wires magnetic fields are in opposite directions and therefore the force is attractive.  We can motivate the form of the force on wire 2 $F_{12}$, 
due to wire 1's current $I_1$ by thinking about the effect of currents and magnetic fields:
Using this expression for the forces on charges, we find that a current element in wire 2, $I_2\,\mathrm{\bf d} \ell_2 = \mathrm{d} Q_1 \,{\bf v}_1$ 
would feel a force due to a moving charge element in wire 1, $I_1\,\mathrm{\bf d} \ell_1$ producing a magnetic field, according to:
```{math}
:label: AmpereForceLawEqn
{\bf F}_{12} = \frac{\mu_0\,I_1\,I_2}{4\pi}\int_{\ell_1}\int_{\ell_2}\frac{\mathrm{\bf d} \ell_1\times \left(\mathrm{d} {\bf \ell}_2\times \hat{{\bf r}}\right)}{|{\bf r}|^2} 
```
For the case of an infinite parallel current carrying wires, separated by a distance $d$, the force on wire 2 due to current in wire 1 is given by:
```{math}
{\bf B}_1 = \frac{\mu_0\,I_1}{2\pi\,d}\,\hat{{\bf \theta}} \Longrightarrow 
{\bf F}_{12} = Q_2\,{\bf v}_2\times {\bf B}_1 = \frac{\mu_0\,I_1}{2\pi\,d}\,I_2\,\hat{{\bf z}}\times \hat{\theta} = -\frac{\mu_0\,I_1\,I_2}{2\pi\,d}\,\hat{{\bf r}}
```
where as we see the force is attractive between the two wires carrying currents in the same direction.  Obviously if the currents are reversed then a 
repulsive force would be detected between the wires.  If the wires are not parallel, then the cross products in Equation {eq}`AmpereForceLawEqn` 
would take care of the necessary resolving of components.

### Magnetism in Matter - the $\bf H$ Field*
We might rightly now ask what is the magnetostatic equivalent of the ${\bf D}$ field from electrostatics, describing how magnetic fields permeate through matter. 
We call this the ${\bf H}$ field and it may be defined as:
```{math}
{\bf H} = \frac{1}{\mu_0}{\bf B} - {\bf M}
``` 
where ${\bf H}$ is also known as the Magnetic field strength (sometimes Magnetic field intensity), ${\bf B}$ is the magnetic flux density 
(sometimes just called the magnetic field) and ${\bf M}$ is the magnetisation vector.  We can see the effects of each vector in a bar magnet in 
{numref}`BHMFields`.
```{figure} ../figures/BHMFields.png
---
name: BHMFields
---
Depiction of different magnetic fields within a bar magnet.
```
 
In different materials, it is sometimes possible to relate ${\bf M}$ linearly to other fields:
```{math}
{\bf B} = \mu_0\,({\bf H} + {\bf M}) = \mu\,{\bf H} = \mu_0\,(1 + \chi_M)\,{\bf H}
```
where $\mu$ is the relative permeability and $\chi_M$ is the magnetic susceptibility.
