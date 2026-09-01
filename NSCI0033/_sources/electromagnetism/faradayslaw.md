# Faraday's Law
Our discussion of both the Biot-Savart and Ampère's laws tells us that moving charges (currents) produce magnetic fields.  Since these currents 
are pushed by potential difference - driven by electric fields, these result in a magnetic field.  The next question is can we start with a magnetic 
field and finish with an electric field - Faraday's law tells us yes!  

Rather than guessing the answer from a proportionality argument, lets ground this in something concrete: a conductor physically moving through a 
magnetic field, where we already know how to find the force on a charge - the Lorentz force.

Consider a straight conducting rod of length $L$ moving with speed $v$ through a uniform magnetic field ${\bf B}$, with ${\bf v} \perp {\bf B}$.

A charge in the rod experiences a magnetic force
```{math}
F = qvB.
```

Charge separation continues until an electric field ${\bf E}$ builds up such that
```{math}
qE = qvB \quad \Rightarrow \quad E = vB.
```

The potential difference across the rod is
```{math}
\Delta V = \int {\bf E}\cdot \mathrm{d}{\bf \ell} = EL = vBL.
```

Hence the motional emf is
```{math}
\mathcal{E} = BLv.
```

Now place the moving rod into a rectangular circuit so that the area enclosed by the loop changes with time.
```{figure} ../figures/MotionalEMFRod.png
---
name: MotionalEMFRod
---
<b>Left</b> — the isolated rod: the magnetic force separates charge until the internal field $E=vB$ balances it. <b>Right</b> — the same rod
closing a rectangular circuit, sweeping out area $A(t)=Lx(t)$ as it moves.
```

If the rod moves a distance $x(t)$,
```{math}
A(t) = Lx(t).
```

For a uniform magnetic field perpendicular to the loop,
```{math}
\Phi_B(t) = BA(t) = BLx(t).
```

Differentiating,
```{math}
\frac{\mathrm{d}\Phi_B}{\mathrm{d}t} = BL\frac{\mathrm{d}x}{\mathrm{d}t} = BLv.
```

This is exactly the motional emf we found directly from the Lorentz force - so whether we think about the force on individual charges in the moving 
rod, or about the changing flux through the loop, we get the same answer.  This equivalence is the content of <b>Faraday's Law</b>:
```{math}
:label: FaradaysLaw
\mathcal{E}  = -\frac{\partial \Phi_B}{\partial t} = - \frac{\partial}{\partial t} \iint_A {\bf B}\cdot\mathrm{d}{\bf A}
```

So far we motivated this through a genuinely moving rod, where the electric field driving the charges is really just the magnetic force in disguise.  
But Faraday's law as written in Equation {eq}`FaradaysLaw` doesn't care *why* the flux is changing - only that it is.  This raises a real conceptual puzzle.

A charge $q$ moving with velocity ${\bf v}$ in electromagnetic fields experiences the Lorentz force
```{math}
{\bf F} = q\left({\bf E} + {\bf v} \times {\bf B}\right).
```
In a purely magnetic field (${\bf E} = 0$), this force is always perpendicular to the velocity, so a *static* magnetic field alone can never do work 
on a charge, nor set a charge in motion from rest.  This raises an important question - **how can a magnetic field alone produce a voltage in a 
stationary circuit?**

Consider a magnet moving past a stationary conducting loop.

- In the **rest frame of the magnet**, the magnetic field is static, but charges in the conductor are moving (carried along with the loop), so they 
  feel a genuine magnetic force $q({\bf v} \times {\bf B})$.
- In the **rest frame of the conductor**, however, the charges start out at rest - yet a current is still induced.  There is no charge velocity for 
  the magnetic force to act on, so something else must be pushing the charges around the loop.
```{figure} ../figures/TwoFrameArgument.png
---
name: TwoFrameArgument
---
The same relative motion, viewed in each frame: in the magnet's frame the induced current comes from a genuine $q\mathbf{v}\times\mathbf{B}$ force
on the loop's moving charges; in the loop's frame the same current comes from an induced $\mathbf{E}$ field circulating around the (stationary) loop.
```

In this second frame, the effect of the moving magnet is described as an **induced electric field** circulating around the loop.  This is the deeper 
content of Faraday's law:

> A changing magnetic flux can be viewed as producing an effective electric field that drives charges around a closed path - even when nothing in the 
> circuit is physically moving.

This is why Equation {eq}`FaradaysLaw` is written in terms of the flux $\Phi_B$ through the loop, rather than as a statement purely about moving 
conductors: it captures both an emf due to a **time-varying magnetic field**, and an emf due to **motion of a conductor through a magnetic field**, on 
exactly the same footing.

If we have a coil of wire with $N$ turns, each turn links the same changing flux $\Phi_B$, and since the turns are connected in series their emfs add:
```{math}
\mathcal{E} = -N\,\frac{\partial \Phi_B}{\partial t}
```

## Lenz's Law
The minus sign in Equation {eq}`FaradaysLaw` is not just a bookkeeping convention - it expresses a physical law in its own right, known as 
<b>Lenz's Law</b>:

> The direction of any induced current is always such as to oppose the change in flux that produced it.

This is required by conservation of energy.  If the induced current instead *reinforced* the change in flux, the growing flux would induce an even 
larger current, which would change the flux even faster, which would induce a still larger current, and so on - a runaway process that would generate 
energy from nothing.  Since this is clearly impossible, the induced current must always act to oppose the change that drives it.

**Finding the direction of an induced current.**  In practice, Lenz's law can be applied as a short procedure:
1. Identify whether the flux $\Phi_B$ through the loop is increasing or decreasing, and the direction it currently points.
2. The induced current must create a magnetic field that opposes *this change* - a field pointing opposite to ${\bf B}$ inside the loop if $\Phi_B$ 
   is increasing, or a field reinforcing ${\bf B}$ if $\Phi_B$ is decreasing.
3. Use the right hand rule (curl the fingers of the right hand in the direction of current flow; the thumb then gives the direction of the field it 
   creates, exactly as in Ampère's law) to read off the current direction from the field direction found in step 2.

As an example, if we push a permanent magnet's north pole into a coil of wire, as shown in {numref}`MagnetInACoil`, the flux through the coil 
*increases* in the direction of the magnet's field.  By step 2, the induced current must create a field that opposes this increase - one pointing 
back out of the coil, towards the approaching magnet.  By step 3 (the right hand rule), this fixes the direction of the induced current: the coil 
behaves, momentarily, like a magnet with its north pole facing the approaching magnet, and so it repels it.  Withdrawing the magnet reverses the 
argument: the flux now *decreases*, so the induced current reverses direction to try to maintain it, and the coil's effective north pole now faces to 
attract the departing magnet instead.  Both cases are shown in {numref}`MagnetInACoil`.

```{figure} ../figures/MagnetInACoil1.png
---
name: MagnetInACoil
---
Direction of induced EMF from a moving magnetic into a coil, <b> Left</b> - North pole moving into coil, <b> Right </b> - North pole moving out of coil.
```

### Eddy Currents
Lenz's law is not limited to neat loops of wire - *any* conductor sitting in a changing magnetic flux develops circulating currents induced within its 
bulk, called <b>eddy currents</b>.  These currents swirl in closed loops inside the body of the conductor, oriented (by Lenz's law) so as to oppose 
the change in flux, and since real conductors have non-zero resistance, eddy currents dissipate energy as heat - even though there is no neat 
circuit for them to flow around.

This is sometimes a nuisance and sometimes directly useful:
- <b>Magnetic braking</b>: a conducting plate or wheel moving through a non-uniform magnetic field develops eddy currents that oppose its own motion, 
  producing a retarding force with no physical contact - used in some train and rollercoaster braking systems.
- <b>Induction heating</b>: a rapidly oscillating magnetic field induces eddy currents directly within a conductive object, heating it resistively - 
  the basis of induction cooktops and industrial induction furnaces.
- <b>Metal detection</b>: a coil driven with an alternating current produces a changing flux; a nearby metal object develops eddy currents that in 
  turn produce their own secondary field, detected as a change in the coil's own impedance.
- Conversely, transformer cores and the laminations in motors and generators are deliberately built from thin, electrically-insulated sheets rather 
  than one solid block of iron, specifically to suppress eddy currents and the energy they would otherwise waste as heat.

## Electric Generators
Just as a changing flux can be produced by moving a magnet past a stationary coil, we can instead rotate a coil within a fixed magnetic field - this 
is the operating principle of an <b>electric generator</b> (or alternator), and it is also the natural source of the alternating voltage we assume 
below when discussing transformers.

Consider a rectangular coil of $N$ turns and area $A$, rotating with constant angular velocity $\omega$ about an axis perpendicular to a uniform 
magnetic field ${\bf B}$.  If $\theta(t) = \omega t$ is the angle between the coil's area normal $\hat{\bf n}$ and ${\bf B}$, the flux through the 
coil is:
```{figure} ../figures/ElectricGenerator.png
---
name: ElectricGenerator
---
A coil of area $A$ rotating at angular velocity $\omega$ in a uniform field $\bf B$; the angle $\theta=\omega t$ between the normal $\hat n$ and
$\bf B$ sets the instantaneous flux through the coil.
```
```{math}
\Phi_B(t) = N\,B\,A\,\cos(\omega t)
```
Applying Faraday's law:
```{math}
:label: GeneratorEMF
\mathcal{E} = -\frac{\mathrm{d} \Phi_B}{\mathrm{d}t} = N\,B\,A\,\omega\,\sin(\omega t)
```
So a coil rotating at constant angular speed in a uniform field produces a sinusoidally alternating emf of amplitude $\mathcal{E}_0 = N\,B\,A\,\omega$ 
- exactly the form $V_p(t) = V_0\cos(\omega t)$ (up to a choice of phase, depending where we start counting $t$ from) that we assume for the primary 
voltage of a transformer below.  This is why the electricity grid supplies alternating current: it is, quite directly, a rotating coil (or 
equivalently a rotating magnet past a stationary coil) turned by some mechanical source - a steam or gas turbine, a hydroelectric turbine, or a wind 
turbine.

Practical generators typically rotate a magnet inside a fixed set of coils, rather than rotating the coil itself, since this avoids needing sliding 
electrical contacts (brushes) to extract high currents from a spinning part - but the physics, and Equation {eq}`GeneratorEMF`, are identical either 
way, by exactly the same change-of-frame argument we made earlier for the moving magnet.

## Inductance
Before we look at transformers — which rely on two <em>coupled</em> coils — it's worth pausing on what Faraday's law says about a single coil, 
and then about a pair of coils more generally.

### Self-Inductance
Consider a single coil of wire — a solenoid, say — carrying a current $I$. That current produces its own magnetic flux $\Phi_B$ threading the 
coil's own turns. Provided the coil sits in a linear medium (no ferromagnetic saturation), $\Phi_B \propto I$, so the ratio is a fixed property of 
the coil's geometry alone — its <b>self-inductance</b>:
```{math}
:label: SelfInductanceDef
L \equiv \frac{N\,\Phi_B}{I}
```
If $I$ changes, Faraday's law tells us this induces a "back-emf" opposing the change (consistent with Lenz's law above):
```{math}
:label: SelfInductanceEmf
\mathcal{E} = -N\,\frac{\mathrm{d}\Phi_B}{\mathrm{d}t} = -L\,\frac{\mathrm{d}I}{\mathrm{d}t}
```
This is exactly the physics behind the energy cost of "pumping up" a current in a coil, which we return to in the Energy chapter.

### Mutual Inductance
Now suppose we have <em>two</em> coils, arranged so that a current $I_1$ in coil 1 produces some flux $\Phi_{21}$ that also threads coil 2 (as it 
does for the two windings of a transformer, sharing an iron core). By exactly the same logic as above, we define the <b>mutual inductance</b>:
```{math}
:label: MutualInductanceDef
M \equiv \frac{N_2\,\Phi_{21}}{I_1}, \qquad \mathcal{E}_2 = -M\,\frac{\mathrm{d}I_1}{\mathrm{d}t}
```
i.e. a changing current in coil 1 induces an emf in coil 2, with $M$ again a purely geometric quantity depending on how the two coils are arranged 
relative to one another.
```{figure} ../figures/MutualInductanceCoils.png
---
name: MutualInductanceCoils
---
Two coils sharing a common flux path: coil 1's own flux $\Phi_B$ gives its self-inductance $L_1$, while the fraction $\Phi_{21}$ that also threads 
coil 2 defines the mutual inductance $M$ between them.
```

## Electrical Transformers
We can apply Faraday's law to investigate the flow of magnetic fields and EMF's in a transformer, as depicted in {numref}`Transformer`, where an initial 
voltage $V_p$ - of exactly the sinusoidal form produced by a generator, Equation {eq}`GeneratorEMF` - typically pushes an initially large current $I_p$ in the primary circuit and through the primary coil.
```{figure} ../figures/Transformer.png
---
name: Transformer
--- 
Flow of magnetic flux in a transformer - we denote the left hand coil the Primary and right hand coil the Secondary, each carries a current $I_{p,s}$ and EMF $V_{p,s}$.
```
The alternating voltage in the primary circuit, say:
```{math} 
V_p(t) = V_0\cos(\omega \,t)
``` 
with some ohmic resistance $R_p$, which pushes 
a current 
```{math} I_p = \frac{V_p}{R_p} = \frac{V_0}{R_p}\cos(\omega\,t) 
``` 
through the primary coil.  The total input energy in the primary coil therefore is: 
```{math} 
P_{in} = V_p\,I_p = \frac{{V_0}^2}{R_p}\cos^2(\omega\,t)
``` 
and this is related to the output energy $P_{out} = V_s\,I_s$, with $P_{in} = P_{out}$.  By Ampère's law, we can see the time varying current creates a 
time varying magnetic field $\Phi_B(t)$ in the primary coil.  Then by Faraday's law, the changing flux is related to the induced EMF $\mathcal{E}$ in each coil as:
```{math}
V_p &=\, -N_p\,\frac{\mathrm{d}\Phi_B(t)}{\mathrm{d} t}\\
V_s &=\, -N_s\,\frac{\mathrm{d}\Phi_B(t)}{\mathrm{d} t}
```
Since the magnetic flux moves through the iron core (and ignoring any losses), then we can combine the equations to find:
```{math}
-\frac{\mathrm{d} \Phi_B(t)}{\mathrm{d} t} = \frac{V_p}{N_p} = \frac{V_s}{N_s} \Longrightarrow \frac{V_p}{V_s} = \frac{N_p}{N_s} = a
```
where $a$ is the so called turns ratio.  Combining with the energy conservation condition $V_p\,I_p = V_s\,I_s$, we find different situations based on ratios of $N_p,\,N_s$:
```{math}
N_p < N_s &\Rightarrow\, a < 1\,\, \textrm{step up}\\
N_p > N_s &\Rightarrow\, a > 1\,\, \textrm{step down}
```

### Self and Mutual Inductance of the Transformer
Since (ignoring losses) all of the flux produced by the primary coil also threads the secondary, we can relate the mutual inductance $M$ directly 
to the primary's self-inductance $L_p = N_p\Phi_B/I_p$:
```{math}
M = \frac{N_s\,\Phi_B}{I_p} = \frac{N_s}{N_p}\,L_p
```
Running the same argument the other way round (a current in the secondary inducing an emf in the primary) gives $M = (N_p/N_s)\,L_s$ as well; 
setting these equal recovers $L_p/L_s = (N_p/N_s)^2$ — consistent with the turns-ratio result above — and combining the two expressions for $M$ 
gives a strikingly simple result for an ideally-coupled transformer like ours, where every field line from one coil threads the other:
```{math}
M^2 = L_p\,L_s
```
More generally, for two coils that are not perfectly linked (some flux "leaks" and misses the other coil), one defines a <b>coupling coefficient</b> 
$k = M/\sqrt{L_p\,L_s} \leq 1$, with $k=1$ recovering the ideal transformer above.
