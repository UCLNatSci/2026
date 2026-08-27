# Systems of ODEs, Coupled Oscillators and Normal Modes

## Motivation

Recall the simple undamped oscillator, satisfying the second order differential equation

$$\ddot{x} + \omega^2 x = 0,$$

with general solution $x(t) = A\cos(\omega t) + B\sin(\omega t)$.

Now suppose that instead of a single mass, we have several masses connected together, for example by springs, so that the motion of each mass depends on the positions of the others. This gives us not one differential equation but a **system** of coupled differential equations. In this chapter we see that diagonalisation is exactly the tool we need to solve such systems: the eigenvectors of the coupled system correspond to special patterns of motion called **normal modes**, in which every mass oscillates at the same frequency.

## First-Order Linear Systems $\dot{x} = Ax$

We first consider the general theory for a first-order system of $n$ coupled linear ODEs, which we can write in matrix form as

$$\dot{x}(t) = Ax(t),$$

where $x(t) = \begin{pmatrix}x_1(t)\\\vdots\\x_n(t)\end{pmatrix}$ and $A$ is a constant $(n\times n)$ matrix.

```{admonition} Solving $\dot{x}=Ax$ by Diagonalisation

Suppose $A$ has eigenvalues $\lambda_1,\ldots,\lambda_n$ with corresponding eigenvectors $v_1,\ldots,v_n$. Try a solution of the form

$$x(t) = v e^{\lambda t}$$

for some constant vector $v$ and scalar $\lambda$. Substituting into $\dot{x}=Ax$:

$$\lambda v e^{\lambda t} = Av e^{\lambda t} \quad\Longrightarrow\quad Av = \lambda v.$$

So $x(t) = ve^{\lambda t}$ is a solution exactly when $v$ is an eigenvector of $A$ with eigenvalue $\lambda$. The general solution is a linear combination of these:

$$x(t) = c_1v_1e^{\lambda_1t} + \cdots + c_nv_ne^{\lambda_nt},$$

where the constants $c_i$ are fixed by the initial condition $x(0)$, using $\begin{pmatrix}c_1\\\vdots\\c_n\end{pmatrix} = X^{-1}x(0)$ where $X$ is the matrix of eigenvectors.
```

```{admonition} Example
:class: tip

A single oscillator $\ddot{x}+\omega^2x=0$ can be written as a first-order system. Let $y_1=x$ and $y_2=\dot{x}$, so that

$$\dot{y}_1 = y_2, \qquad \dot{y}_2 = -\omega^2y_1,$$

or in matrix form $\dot{y}=Ay$ with

$$A = \begin{pmatrix}0&1\\-\omega^2&0\end{pmatrix}.$$

**Solution**

The characteristic equation is $\lambda^2+\omega^2=0$, giving complex eigenvalues $\lambda = \pm i\omega$. For $\lambda=i\omega$, solving $(A-i\omega I)v=0$ gives $v=\begin{pmatrix}1\\i\omega\end{pmatrix}$, and for $\lambda=-i\omega$ we get $v = \begin{pmatrix}1\\-i\omega\end{pmatrix}$.

The general solution is therefore

$$y(t) = c_1\begin{pmatrix}1\\i\omega\end{pmatrix}e^{i\omega t} + c_2\begin{pmatrix}1\\-i\omega\end{pmatrix}e^{-i\omega t}.$$

Matching $y(0) = \begin{pmatrix}x_0\\v_0\end{pmatrix}$ gives $c_1 = \frac{1}{2}\left(x_0 - \frac{iv_0}{\omega}\right)$ and $c_2=\frac{1}{2}\left(x_0+\frac{iv_0}{\omega}\right)$. Taking the first component $y_1(t)=x(t)$ and simplifying (the imaginary parts cancel, as they must since $x(t)$ is real):

$$x(t) = x_0\cos(\omega t) + \frac{v_0}{\omega}\sin(\omega t),$$

recovering the familiar simple harmonic motion solution.
```

This example previews the key idea of the chapter: complex eigenvalues $\pm i\omega$ correspond to oscillation at (angular) frequency $\omega$. We now apply this directly to systems of *coupled* oscillators.

## Coupled Oscillators and Normal Modes

Consider $n$ masses, connected to each other (and possibly to fixed walls) by springs. To find the equations of motion, we apply Hooke's law to *each spring in turn*, then Newton's second law to *each mass in turn*. Because every mass is attached to at least one spring shared with a neighbour, the resulting equations are coupled together - the motion of one mass appears in the equation of motion for another.

```{admonition} Hooke's Law: Sign Convention

For a spring of natural length $\ell_0$ and spring constant $k$, connecting two points a distance $\ell$ apart, the spring exerts a restoring force of magnitude $k(\ell-\ell_0)$ directed so as to return the spring to its natural length: it pulls inward if stretched ($\ell>\ell_0$) and pushes outward if compressed ($\ell<\ell_0$).

When we measure everything relative to the *equilibrium* configuration (where every spring is already at its natural length), the quantity $(\ell-\ell_0)$ - the **extension** of the spring - is simply the *difference in displacement* of the two ends of the spring, with a sign depending on which end we are considering.
```

For a general such system, if $M$ is the (diagonal) mass matrix and $K$ is the matrix built from the spring constants (found below by assembling Hooke's law for every spring), Newton's second law for the whole system takes the matrix form

$$M\ddot{x} = -Kx.$$

If all the masses are equal to $m$, this simplifies to

$$\ddot{x} = -Ax, \qquad A = \frac{1}{m}K.$$

```{admonition} Definition: Normal Modes

Look for a solution in which *every* mass oscillates at the same frequency $\omega$ and passes through equilibrium at the same time:

$$x(t) = v\cos(\omega t - \varphi)$$

for some constant vector $v$ and phase $\varphi$. Substituting into $\ddot{x}=-Ax$, and using $\ddot{x}(t) = -\omega^2v\cos(\omega t-\varphi)$:

$$-\omega^2v\cos(\omega t-\varphi) = -Av\cos(\omega t-\varphi).$$

Since this must hold for *all* $t$, we can divide through by $\cos(\omega t - \varphi)$ (except at isolated instants where it is zero, but by continuity the equation must still hold there too), leaving

$$Av = \omega^2v.$$

So $v$ must be an eigenvector of $A$, and the allowed frequencies $\omega$ satisfy $\omega^2=\lambda$ for an eigenvalue $\lambda$ of $A$. Each such pair $(\omega, v)$ is called a **normal mode**: a pattern of motion in which the relative displacements of the masses (given by $v$) stay fixed, while the whole pattern oscillates at the single frequency $\omega$.
```

Because $A$ is real and symmetric here (a consequence of Newton's third law - the force each mass exerts on its neighbour is equal and opposite), its eigenvalues are guaranteed to be real, and in fact non-negative, so that $\omega=\sqrt{\lambda}$ is always a genuine (real) frequency.

The general solution is the superposition of all the normal modes:

$$x(t) = \sum_{i=1}^n v_i\left(A_i\cos(\omega_it) + B_i\sin(\omega_it)\right),$$

where $\omega_i = \sqrt{\lambda_i}$, and the $2n$ constants $A_i, B_i$ are fixed by the $2n$ initial conditions $x(0)$ and $\dot{x}(0)$.

## Worked Example: Two Coupled Oscillators (a 2D System)

Consider two equal masses $m$, connected to two fixed walls and to each other by three identical springs of spring constant $k$, as shown in {numref}`two_mass_chain`. Let $x_1,x_2$ denote the displacement of each mass from its own equilibrium position (positive to the right).

```{figure} ../Figures/two_mass_chain.png
---
name: two_mass_chain
width: 550px
---
Two masses $m$ connected to fixed walls and to each other by three springs of spring constant $k$. The dashed lines mark the equilibrium position of each mass, and $x_1,x_2$ are measured from these lines.
```

**Deriving the equation of motion for mass 1.** Mass 1 is attached to two springs: the left-hand spring (connecting it to the wall) and the middle spring (connecting it to mass 2).

- *Left-hand spring:* one end is fixed to the wall, the other is attached to mass 1. If mass 1 moves right by $x_1$, this spring stretches by exactly $x_1$ (there is nothing else attached to the wall end). By Hooke's law it pulls mass 1 back to the left with force $-kx_1$.
- *Middle spring:* connects mass 1 to mass 2. Its extension is the *difference* in displacement of its two ends, $(x_2-x_1)$: if mass 2 moves further right than mass 1, the spring stretches by $(x_2-x_1)$ and pulls mass 1 to the *right* (towards mass 2) with force $+k(x_2-x_1)$.

Adding these contributions and applying Newton's second law to mass 1:

$$m\ddot{x}_1 = \underbrace{-kx_1}_{\text{left spring}} + \underbrace{k(x_2-x_1)}_{\text{middle spring}} = -2kx_1+kx_2.$$

**Deriving the equation of motion for mass 2.** By Newton's third law, the middle spring pulls mass 2 with the *exact opposite* force to the one it exerts on mass 1, namely $-k(x_2-x_1)$ (if it pulls mass 1 right, it pulls mass 2 left, by the same amount). The right-hand spring behaves just like the left-hand one did for mass 1, but for mass 2's displacement: it exerts a restoring force $-kx_2$.

$$m\ddot{x}_2 = \underbrace{-k(x_2-x_1)}_{\text{middle spring}} + \underbrace{(-kx_2)}_{\text{right spring}} = kx_1-2kx_2.$$

**Assembling the matrix form.** Collecting the two equations of motion,

$$m\ddot{x}_1 = -2kx_1+kx_2, \qquad m\ddot{x}_2 = kx_1-2kx_2,$$

and dividing through by $m$, we can write $\ddot{x} = -Ax$ with

$$A = \frac{k}{m}\begin{pmatrix}2&-1\\-1&2\end{pmatrix}.$$

```{admonition} Example
:class: tip

Find the normal modes of the two-mass system above.

**Solution**

We need the eigenvalues and eigenvectors of $A = \dfrac{k}{m}\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$. The characteristic equation $\det(A-\lambda I)=0$ is

$$\left(\frac{2k}{m}-\lambda\right)^2 - \left(\frac{k}{m}\right)^2 = 0.$$

This is a difference of two squares, $u^2-v^2=(u-v)(u+v)$ with $u=\frac{2k}{m}-\lambda$ and $v=\frac{k}{m}$:

$$\left(\frac{2k}{m}-\lambda-\frac{k}{m}\right)\left(\frac{2k}{m}-\lambda+\frac{k}{m}\right) = 0 \quad\Longrightarrow\quad \left(\frac{k}{m}-\lambda\right)\left(\frac{3k}{m}-\lambda\right) = 0,$$

giving eigenvalues $\lambda_1=\dfrac{k}{m}$ and $\lambda_2=\dfrac{3k}{m}$, and so the two normal mode frequencies are

$$\omega_1 = \sqrt{\frac{k}{m}}, \qquad \omega_2 = \sqrt{\frac{3k}{m}}.$$

*Eigenvector for $\lambda_1=k/m$:* we solve $(A-\lambda_1I)v=0$, i.e.

$$\frac{k}{m}\begin{pmatrix}2-1&-1\\-1&2-1\end{pmatrix}\begin{pmatrix}v_1\\v_2\end{pmatrix} = \begin{pmatrix}0\\0\end{pmatrix} \quad\Longrightarrow\quad \frac{k}{m}\begin{pmatrix}1&-1\\-1&1\end{pmatrix}\begin{pmatrix}v_1\\v_2\end{pmatrix} = \begin{pmatrix}0\\0\end{pmatrix},$$

so $v_1=v_2$, giving the eigenvector $v_1 = \begin{pmatrix}1\\1\end{pmatrix}$.

*Eigenvector for $\lambda_2=3k/m$:* we solve $(A-\lambda_2I)v=0$, i.e.

$$\frac{k}{m}\begin{pmatrix}2-3&-1\\-1&2-3\end{pmatrix}\begin{pmatrix}v_1\\v_2\end{pmatrix} = \begin{pmatrix}0\\0\end{pmatrix} \quad\Longrightarrow\quad \frac{k}{m}\begin{pmatrix}-1&-1\\-1&-1\end{pmatrix}\begin{pmatrix}v_1\\v_2\end{pmatrix} = \begin{pmatrix}0\\0\end{pmatrix},$$

so $v_1=-v_2$, giving the eigenvector $v_2 = \begin{pmatrix}1\\-1\end{pmatrix}$.
```

These two normal modes are shown in {numref}`two_mass_modes`.

```{figure} ../Figures/two_mass_modes.png
---
name: two_mass_modes
width: 550px
---
The two normal modes of the two-mass system. In Mode 1 the masses move together, so the middle spring is never stretched (hence the lower frequency, equal to that of a single mass on one spring). In Mode 2 the masses move apart symmetrically, stretching the middle spring twice as much as the outer springs for a given displacement, which raises the frequency.
```

The general solution is the superposition of both modes:

$$x(t) = \begin{pmatrix}1\\1\end{pmatrix}\left(A_1\cos(\omega_1t)+B_1\sin(\omega_1t)\right) + \begin{pmatrix}1\\-1\end{pmatrix}\left(A_2\cos(\omega_2t)+B_2\sin(\omega_2t)\right).$$

```{admonition} Example: An Initial Value Problem
:class: tip

Suppose the masses start at rest, with the first mass displaced: $x_1(0)=1,\, x_2(0)=0,\, \dot{x}_1(0)=\dot{x}_2(0)=0$.

**Solution**

Since the initial velocities are zero, we need only the cosine terms: $x(t) = A_1v_1\cos(\omega_1t)+A_2v_2\cos(\omega_2t)$. At $t=0$:

$$A_1\begin{pmatrix}1\\1\end{pmatrix} + A_2\begin{pmatrix}1\\-1\end{pmatrix} = \begin{pmatrix}1\\0\end{pmatrix} \quad\Longrightarrow\quad A_1=A_2=\frac{1}{2}.$$

So

$$x_1(t) = \frac{1}{2}\left(\cos(\omega_1t)+\cos(\omega_2t)\right), \qquad x_2(t) = \frac{1}{2}\left(\cos(\omega_1t)-\cos(\omega_2t)\right).$$

Since $\omega_1\neq\omega_2$, this describes a **beat pattern**: energy is passed back and forth between the two masses over time, even though neither normal mode alone does this - it is the *superposition* of the two modes, oscillating at slightly different frequencies, that produces the slow exchange of energy.
```

## Worked Example: Three Coupled Oscillators (a 3D System)

Now consider three equal masses $m$, connected to two fixed walls and to each other by four identical springs of spring constant $k$, as shown in {numref}`three_mass_chain`.

```{figure} ../Figures/three_mass_chain.png
---
name: three_mass_chain
width: 650px
---
Three masses $m$ connected to fixed walls and to each other by four springs of spring constant $k$.
```

We repeat the same procedure as before, spring by spring:

- Mass 1 feels the left wall spring ($-kx_1$) and the spring to mass 2 ($+k(x_2-x_1)$).
- Mass 2 feels the reaction from the spring to mass 1 ($-k(x_2-x_1)$) and the spring to mass 3 ($+k(x_3-x_2)$).
- Mass 3 feels the reaction from the spring to mass 2 ($-k(x_3-x_2)$) and the right wall spring ($-kx_3$).

This gives

$$m\ddot{x}_1 = -2kx_1+kx_2, \qquad m\ddot{x}_2 = kx_1-2kx_2+kx_3, \qquad m\ddot{x}_3 = kx_2-2kx_3,$$

so $\ddot{x}=-Ax$ with the tridiagonal matrix

$$A = \frac{k}{m}\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}.$$

Notice the pattern: each row simply records which springs act on that mass, and the matrix is symmetric because every spring's pull on one mass is matched by an equal and opposite pull on its neighbour.

```{admonition} Example
:class: tip

Find the normal modes of the three-mass system above.

**Solution**

Write $\mu = \lambda m/k$ for convenience, so we need $\det(A-\lambda I)=0$, i.e.

$$\det\begin{pmatrix}2-\mu&-1&0\\-1&2-\mu&-1\\0&-1&2-\mu\end{pmatrix}=0.$$

Expanding along the first row:

$$(2-\mu)\Big[(2-\mu)^2-1\Big] - (-1)\Big[-(2-\mu)-0\Big] = (2-\mu)\Big[(2-\mu)^2-1\Big] - (2-\mu).$$

Factoring out $(2-\mu)$:

$$(2-\mu)\Big[(2-\mu)^2-1-1\Big] = (2-\mu)\Big[(2-\mu)^2-2\Big] = 0.$$

So either $\mu=2$, or $(2-\mu)^2=2 \Rightarrow \mu = 2\mp\sqrt2$. This gives three eigenvalues:

$$\lambda_1 = \left(2-\sqrt{2}\right)\frac{k}{m}, \qquad \lambda_2 = \frac{2k}{m}, \qquad \lambda_3 = \left(2+\sqrt{2}\right)\frac{k}{m}.$$

*Eigenvector for $\lambda_2=2k/m$ (easiest first, since $\mu=2$):* solving $(A-\lambda_2I)v=0$ gives $\begin{pmatrix}0&-1&0\\-1&0&-1\\0&-1&0\end{pmatrix}v=0$, so $v_2=0$ and $v_1=-v_3$, giving $v_2 = \begin{pmatrix}-1\\0\\1\end{pmatrix}$ (or equivalently $\begin{pmatrix}1\\0\\-1\end{pmatrix}$).

*Eigenvectors for $\lambda_{1,3}=(2\mp\sqrt2)k/m$:* here $2-\mu=\pm\sqrt2$, and solving $(A-\lambda I)v=0$ (using the first row, $(2-\mu)v_1-v_2=0$, so $v_2=(2-\mu)v_1=\pm\sqrt2\,v_1$, and by symmetry $v_3=v_1$) gives

$$v_1 = \begin{pmatrix}1\\\sqrt{2}\\1\end{pmatrix} \quad (\text{for } \lambda_1), \qquad\qquad v_3 = \begin{pmatrix}1\\-\sqrt{2}\\1\end{pmatrix} \quad (\text{for } \lambda_3).$$
```

We can interpret these normal modes physically, as shown in {numref}`three_mass_modes`:

```{figure} ../Figures/three_mass_modes.png
---
name: three_mass_modes
width: 600px
---
The three normal modes of the three-mass system, with arrow lengths proportional to the size of each mass's displacement in that mode.
```

- **Mode 1** (lowest frequency): all three masses move in the *same* direction, with the middle mass moving furthest ($1:\sqrt2:1$) - the whole chain sways together.
- **Mode 2** (middle frequency): the outer masses move in *opposite* directions while the middle mass does not move at all.
- **Mode 3** (highest frequency): neighbouring masses always move in *opposite* directions, giving the most "rippled" pattern.

Notice the general pattern: the more the eigenvector alternates in sign between neighbouring masses, the higher the corresponding frequency - each sign change means a spring is being stretched more, storing more energy for the same size of displacement.

## Solutions

```{solution} q_two_mass_different

1\. Dividing the first equation by $m$ and the second by $2m$:

$$\ddot{x}_1 = -\frac{k}{m}(x_1-x_2), \qquad \ddot{x}_2 = -\frac{k}{2m}(x_2-x_1) = \frac{k}{2m}(x_1-x_2).$$

So $\ddot{x}=-Ax$ with

$$A = \begin{pmatrix}\dfrac{k}{m} & -\dfrac{k}{m}\\[4pt] -\dfrac{k}{2m} & \dfrac{k}{2m}\end{pmatrix}.$$

2\. The characteristic equation is

$$\left(\frac{k}{m}-\lambda\right)\left(\frac{k}{2m}-\lambda\right) - \frac{k}{m}\cdot\frac{k}{2m} = 0 \;\Longrightarrow\; \lambda^2 - \frac{3k}{2m}\lambda = 0 \;\Longrightarrow\; \lambda\left(\lambda - \frac{3k}{2m}\right)=0,$$

so $\lambda_1=0$ and $\lambda_2 = \dfrac{3k}{2m}$, giving frequencies $\omega_1=0$ and $\omega_2=\sqrt{3k/2m}$.

For $\lambda_1=0$: solving $Av=0$ gives $v_1=\begin{pmatrix}1\\1\end{pmatrix}$.

For $\lambda_2=3k/2m$: solving $(A-\lambda_2I)v=0$ gives $v_2=\begin{pmatrix}2\\-1\end{pmatrix}$.

3\. Mode 1 ($\omega_1=0$) is not an oscillation at all: it corresponds to both masses drifting together at constant velocity, with the spring at its natural length throughout. This makes sense, since nothing here anchors the pair of masses in space. Mode 2 is the genuine oscillation: the two masses move in opposite directions (in the ratio $2:-1$, so that the heavier mass $2m$ moves proportionally less, keeping the centre of mass fixed), stretching and compressing the spring between them.
```

```{solution} q_three_mass_ic

The general solution is $x(t) = \sum_i c_iv_i\cos(\omega_it)$ (cosine only, since all initial velocities are zero), so we need

$$c_1\begin{pmatrix}1\\\sqrt2\\1\end{pmatrix} + c_2\begin{pmatrix}-1\\0\\1\end{pmatrix} + c_3\begin{pmatrix}1\\-\sqrt2\\1\end{pmatrix} = \begin{pmatrix}1\\0\\-1\end{pmatrix}.$$

The middle row gives $\sqrt2\,c_1 - \sqrt2\,c_3 = 0$, so $c_1=c_3$. Substituting into the first and third rows:

$$c_1 - c_2 + c_1 = 1, \qquad c_1+c_2+c_1=-1,$$

Adding these two equations gives $4c_1 = 0$, so $c_1=c_3=0$ - confirming that modes 1 and 3 are *not* excited. Subtracting them gives $-2c_2=2$, so $c_2=-1$.

The motion is therefore purely mode 2:

$$x(t) = -\begin{pmatrix}-1\\0\\1\end{pmatrix}\cos(\omega_2t) = \begin{pmatrix}1\\0\\-1\end{pmatrix}\cos(\omega_2t),$$

so $x_1(t) = \cos(\omega_2t)$ with $\omega_2=\sqrt{2k/m}$. This makes physical sense: the symmetric, opposite-facing initial displacement (with the middle mass undisturbed) exactly matches the shape of mode 2, so no other mode is needed.
```
