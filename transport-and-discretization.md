# Material deformation, scalar mixing, and compatible discretization

A baffle changes which parcels of gas meet, how their interfaces stretch, and how long they remain near one another. A drawn vortex does not determine any of these quantities. To calculate them, first follow the parcels, then examine diffusion across the interfaces that the motion produces. This chapter derives that calculation for a passive scalar, solves an explicit shear example, and identifies the discrete balances a stove calculation would need to preserve.

The example below is a mathematically solved transport problem. A stove still requires a velocity field obtained from its geometry, boundary conditions, heat release, and momentum balance. No such numerical stove solution is claimed here.

The form and stress definitions are derived in [fluid geometry](fluid-geometry.md); [reacting flow](reacting-flow.md) gives the variable-density, energy, species, and boundary equations required for the stove.

## Following a patch of gas

Begin with a smooth prescribed velocity field in a region of Euclidean space. Assume constant density, incompressibility, and constant positive molecular diffusivity. The concentration is carried by the fluid without affecting its motion. There is no reaction or scalar source. Its equation is

$$
\partial_t\mathsf{concentration}
+\mathsf{velocity}\cdot\nabla\mathsf{concentration}
=\mathsf{diffusivity}\,\Delta\mathsf{concentration},
\qquad \nabla\cdot\mathsf{velocity}=0.
\tag{1}
$$

These assumptions isolate transport. Temperature and reacting species in a firebox generally require a coupled model. A passive marker remains useful for identifying where material from an air inlet travels, provided its diffusivity and interpretation are stated.

Give each parcel its initial position as a label. The flow map sends that label to the parcel's position at time t:

$$
\frac{d}{dt}\mathsf{flow}_t(\mathsf{label})
=\mathsf{velocity}(t,\mathsf{flow}_t(\mathsf{label})),
\qquad \mathsf{flow}_0(\mathsf{label})=\mathsf{label}.
\tag{2}
$$

The label remains fixed while its parcel moves. Differentiating the map with respect to its labels gives the deformation gradient. For the matrix calculations, abbreviate this derivative by F and the induced metric matrix by C. A small initial separation becomes F times that separation to first order. Consequently,

$$
F=D_{\mathsf{label}}\mathsf{flow}_t,
\qquad
|F\,\mathsf{separation}|^2
=\mathsf{separation}^{\mathsf T}C\,\mathsf{separation},
\qquad C=F^{\mathsf T}F.
\tag{3}
$$

The tensor C is the right Cauchy–Green tensor: it records lengths after deformation while the vectors are still described using initial labels. Equivalently, it represents the Euclidean metric pulled back to the material coordinates. One such pullback is still a flat metric wherever the flow map is a diffeomorphism. Neither bending a duct nor changing coordinates creates intrinsic curvature of the physical space.

The determinant of F records the volume change. Differentiating (2) gives

$$
\partial_tF=\left[(D\mathsf{velocity})\circ\mathsf{flow}_t\right]F,
\qquad
\partial_t\mathsf{volume\ factor}
=\mathsf{volume\ factor}\,
(\nabla\cdot\mathsf{velocity})\circ\mathsf{flow}_t,
\qquad \mathsf{volume\ factor}=\det F.
\tag{4}
$$

Thus the volume factor is one for the incompressible flow, since initially F is the identity. For an open stove domain, parcels can leave through the exhaust. The map can be followed until their exit, or on a larger region containing their trajectories; it is not automatically a self-map of the stove interior for all time.

## Deriving diffusion in material coordinates

Define materialConcentration as concentration composed with the flow map: its arguments are time and a parcel label. The chain rule converts its time derivative into the left side of (1):

$$
\partial_t\mathsf{material\ concentration}
=\left(
\partial_t\mathsf{concentration}
+\mathsf{velocity}\cdot\nabla\mathsf{concentration}
\right)\circ\mathsf{flow}_t.
\tag{5}
$$

The spatial gradient transforms differently from a separation vector. Differentiating the material concentration with respect to its labels gives

$$
\nabla_{\mathsf{label}}\mathsf{material\ concentration}
=F^{\mathsf T}
(\nabla_{\mathsf{space}}\mathsf{concentration})
\circ\mathsf{flow}_t,
\qquad
(\nabla_{\mathsf{space}}\mathsf{concentration})
\circ\mathsf{flow}_t
=F^{-\mathsf T}
\nabla_{\mathsf{label}}\mathsf{material\ concentration}.
\tag{6}
$$

This inverse transpose is essential. A concentration gradient measures change across a displacement; stretching that displacement changes the gradient required to represent the same concentration difference.

To transform the Laplacian, transform a flux divergence. The change-of-variables formula and the divergence theorem give, for a smooth flux vector field,

$$
(\nabla_{\mathsf{space}}\cdot\mathsf{flux})
\circ\mathsf{flow}_t
=\frac{1}{\mathsf{volume\ factor}}
\nabla_{\mathsf{label}}\cdot
\left[
\mathsf{volume\ factor}\,F^{-1}
(\mathsf{flux}\circ\mathsf{flow}_t)
\right].
\tag{7}
$$

One way to obtain (7) is to integrate over an arbitrary material region: the transformed face flux and transformed volume integral must describe the same total flow through its boundary. The physical diffusive flux is minus diffusivity times the concentration gradient, and the scalar equation uses minus that flux's divergence. Substituting (6) and setting the volume factor to one therefore gives

$$
\boxed{
\partial_t\mathsf{material\ concentration}
=\mathsf{diffusivity}\,
\nabla_{\mathsf{label}}\cdot
\left(
C^{-1}\nabla_{\mathsf{label}}\mathsf{material\ concentration}
\right).
}
\tag{8}
$$

The explicit advection term has disappeared because the coordinates move with the fluid. The deformation remains in C⁻¹. Isotropic diffusion in physical space therefore becomes directional, time-dependent diffusion in material coordinates. This coordinate transformation also appears in Karrasch and Keller, §3.2, equation (6), with a general diffusion tensor [1].

Equation (8) is exact under the stated assumptions. Replacing its evolving operator by a time average is a further step. In general, applying the diffusion operators in different temporal orders changes the result; an exponential of their integral need not equal the true evolution. Karrasch and Keller discuss their averaging approximation separately in §3.3 [1].

For compressible transport, the volume factors in (7) remain. Density weights, diffusion laws, and reaction sources must then be derived from the corresponding conservative species equation. Dropping them by analogy with (8) would change the model.

## Strain, rotation, and concentration variance

For a closed domain with tangential velocity and zero normal diffusive flux, or a periodic domain, integration of (1) preserves the mean concentration. Multiplying by concentration minus that mean and integrating by parts gives

$$
\frac{d}{dt}\frac12\int
(\mathsf{concentration}-\mathsf{mean})^2\,dV
=-\mathsf{diffusivity}\int
|\nabla\mathsf{concentration}|^2\,dV.
\tag{9}
$$

The incompressible advection contribution integrates to zero. Without diffusion, this variance remains unchanged even if the concentration pattern becomes finely interleaved. With diffusion, the gradients generated by the motion determine its rate of decay. In material coordinates the right side becomes

$$
-\mathsf{diffusivity}\int
(\nabla_{\mathsf{label}}\mathsf{material\ concentration})^{\mathsf T}
C^{-1}\nabla_{\mathsf{label}}\mathsf{material\ concentration}
\,dV_{\mathsf{label}}.
\tag{10}
$$

For a stove, inlets, outlets, and reactions add terms to this budget. In particular, a falling variance inside the chamber could result from unmixed material leaving it. A mixing assessment must retain the boundary contributions.

The local distinction between deformation and rotation can be obtained directly. Set diffusivity to zero temporarily, and follow the concentration gradient along a parcel. Differentiating the scalar equation gives

$$
\frac{D}{Dt}\nabla\mathsf{concentration}
=-(D\mathsf{velocity})^{\mathsf T}
\nabla\mathsf{concentration}.
\tag{11}
$$

Decompose the velocity gradient into its symmetric strain tensor and its antisymmetric part. The latter rotates vectors but contributes nothing to their squared lengths. Hence

$$
\mathsf{strain}
=\tfrac12\left(
D\mathsf{velocity}+(D\mathsf{velocity})^{\mathsf T}
\right),
\qquad
\frac{D}{Dt}\frac12|\nabla\mathsf{concentration}|^2
=-(\nabla\mathsf{concentration})^{\mathsf T}
\mathsf{strain}\,\nabla\mathsf{concentration}.
\tag{12}
$$

Compression in the gradient direction steepens the concentration profile. Its effect depends on the gradient's orientation, not solely on the size of the velocity gradient.

Rigid rotation supplies a useful example. Set velocity equal to angular rate times (−y, x), with constant angular rate. The deformation gradient is a rotation matrix, C is the identity, and the strain tensor is zero. Vorticity is nevertheless twice the angular rate. In material coordinates, diffusion is exactly the ordinary heat equation: the rotation adds no strain-induced enhancement of diffusion.

This does not imply that every rotating flow mixes poorly. Differential rotation and unsteady vortices can deform material strongly. It means that rotation alone does not establish mixing. Haller and Beron-Vera's material-vortex construction likewise evaluates finite-time deformation rather than identifying transport from an instantaneous rotating pattern [2].

## An exact shear solution

Take a planar velocity whose horizontal speed increases linearly with height:

$$
\mathsf{velocity}(x,y)
=(\mathsf{shear\ rate}\,y,0).
\tag{13}
$$

The shear rate is constant, with units of inverse time. This velocity itself solves steady incompressible Navier–Stokes on the plane with constant viscosity, constant pressure, and no body force. Its divergence is zero; its advective acceleration is zero because velocity has no y-component and no x-dependence; its Laplacian is zero because it is linear in y. Thus every term in the steady momentum equation vanishes. This statement does not impose finite-channel wall conditions or finite total kinetic energy.

Use the whole plane as the scalar domain, and begin with a sinusoidal concentration variation across the horizontal direction:

$$
\mathsf{concentration}(0,x,y)
=\mathsf{mean}
+\mathsf{initial\ amplitude}\,
\cos(\mathsf{wave\ number}\,x),
\tag{14}
$$

The wave number is nonzero. A parcel initially labelled by coordinates (a,b) follows (a + shear rate × t × b,b), so

$$
F=
\begin{pmatrix}1&\mathsf{shear\ rate}\,t\\0&1\end{pmatrix},
\qquad
C^{-1}=
\begin{pmatrix}
1+\mathsf{shear\ rate}^2t^2&-\mathsf{shear\ rate}\,t\\
-\mathsf{shear\ rate}\,t&1
\end{pmatrix}.
\tag{15}
$$

Seek the material concentration as mean plus amplitude(t) times cos(wave number × a). It has no b-dependence. Since the entries of (15) are spatially constant, equation (8) reduces exactly to

$$
\frac{d\mathsf{amplitude}}{dt}
=-\mathsf{diffusivity}\,\mathsf{wave\ number}^2
(1+\mathsf{shear\ rate}^2t^2)\,\mathsf{amplitude}.
\tag{16}
$$

Integrating this scalar equation and returning to physical coordinates gives

$$
\boxed{
\begin{aligned}
\mathsf{concentration}(t,x,y)
={}&\mathsf{mean}+\mathsf{initial\ amplitude}\,
\exp\!\left[
-\mathsf{diffusivity}\,\mathsf{wave\ number}^2
\left(t+\frac{\mathsf{shear\ rate}^2t^3}{3}\right)
\right]\\
&\times\cos\!\left[
\mathsf{wave\ number}\,
(x-\mathsf{shear\ rate}\,t\,y)
\right].
\end{aligned}
}
\tag{17}
$$

The cubic term has been derived from deformation. It is not an assumed turbulent diffusivity.

A direct substitution verifies the result. The phase is wave number times (x − shear rate × t × y). It has zero material derivative: its explicit time derivative cancels horizontal advection. Its spatial wavevector is wave number times (1, −shear rate × t), whose squared length is wave number² times (1 + shear rate² × t²). Applying the Laplacian therefore multiplies the oscillatory part by the negative of this squared length, precisely the factor in (16) before diffusivity is applied. At t = 0, equation (17) gives (14).

With zero shear rate, the amplitude decays at the ordinary diffusion rate: exp(−diffusivity × wave number² × t). With zero diffusivity, its amplitude remains unchanged while the stripes tilt and narrow. When the magnitude of shear rate × t is large, diffusion acts across increasingly short distances, and the cubic contribution dominates. The approximate amplitude-decay time then scales as

$$
\left(
\mathsf{diffusivity}\,\mathsf{wave\ number}^2
\mathsf{shear\ rate}^2
\right)^{-1/3},
$$

with the numerical factor determined by the chosen decay threshold.

For this sinusoid, the spatial-mean variance is amplitude(t)²/2. Its whole-plane integral is infinite, so it would be incorrect to describe this as a finite total variance on the plane. The velocity is also unbounded as |y| increases. The solution is an analytic benchmark and a local model of shear; it is not a complete boundary-value problem for a finite firebox. Generic solid-wall scalar conditions are not satisfied by (17).

The orientation of the initial scalar matters. If the initial concentration depends only on y, this horizontal shear does not tilt its contours; the same cubic enhancement does not follow. A baffle must therefore be evaluated together with the air and fuel distributions it encounters. Strong shear at an irrelevant location does not ensure that the reactants meet.

## A compatible numerical representation

A numerical stove model needs to retain the distinctions just derived: material transport, molecular diffusion, and artificial numerical spreading must be separately identifiable. Geometry can help enforce the balances, but the discrete metric and constitutive choices remain part of the calculation.

Orient each mesh face and store its integrated mass flux. The cell–face incidence matrix records which faces enter or leave each cell. Multiplying this matrix by the face-flux vector gives each cell's net outward flux. Consequently,

$$
\frac{d}{dt}\mathsf{cell\ mass}
=-\mathsf{cell\ face\ incidence}\,\mathsf{mass\ flux}
+\mathsf{mass\ source},
\tag{18}
$$

Here cell mass, mass flux, and mass source are vectors containing the cell masses, oriented mass flow rates, and specified cell mass sources. Each internal face appears with opposite signs in its neighbouring cells; internal transfers cancel when (18) is summed. Boundary faces remain as inlet or outlet terms. Thermal expansion requires the appropriate variable-density balance, rather than imposing zero volume divergence throughout the stove.

The same incidence construction connects vertices to edges and edges to faces. Consecutive incidence matrices multiply to zero because a boundary has no boundary. Circulation on edges and flux through faces are different quantities; metric-dependent discrete Hodge operators relate the relevant representations. Their coefficients must represent the chosen geometry, density, and material properties.

FEEC gives a stronger compatibility requirement: projection to the finite element spaces should commute with the exterior derivative and remain bounded under mesh refinement. Arnold, Falk, and Winther use these properties to establish stability for the mixed Hodge Laplacian [3]. This is a criterion to satisfy in a selected discretization, rather than a convergence theorem for the entire reacting stove model.

A small algebraic example shows how dissipation can be checked. Let scalar values contain the discrete concentrations. Choose a fixed symmetric positive-definite mass matrix, a discrete gradient matrix, and a symmetric positive-semidefinite diffusion matrix. For a closed diffusion problem, use

$$
\mathsf{mass\ matrix}\,
\frac{d\mathsf{scalar\ values}}{dt}
=-\mathsf{gradient}^{\mathsf T}
\mathsf{diffusion\ matrix}\,
\mathsf{gradient}\,\mathsf{scalar\ values}.
\tag{19}
$$

Multiplying by the transpose of scalar values proves

$$
\begin{aligned}
\frac{d}{dt}\frac12
\mathsf{scalar\ values}^{\mathsf T}
\mathsf{mass\ matrix}\,\mathsf{scalar\ values}
={}&-(\mathsf{gradient}\,\mathsf{scalar\ values})^{\mathsf T}\\
&\quad\mathsf{diffusion\ matrix}\,
(\mathsf{gradient}\,\mathsf{scalar\ values})\leq0.
\end{aligned}
\tag{20}
$$

If the gradient matrix annihilates constant vectors, the same equation preserves the corresponding discrete total scalar mass. These are exact properties of this semidiscrete algebraic model. They do not establish positivity of every concentration, accuracy of the flux approximation, or stability of an arbitrary time integrator. Each additional property needs its own argument. A changing density also changes the mass weighting and requires a new balance.

For advection, use a conservative face transport and account for its numerical dissipation when reporting mixing. An algorithm that blurs concentration interfaces can imitate the effect being measured. For the coupled system, boundary ports must carry mass, species, momentum, and energy consistently. Viscous dissipation transfers kinetic energy into internal energy; gas–solid heat exchange transfers energy between subsystems; exhaust and exterior boundaries carry energy away.

Pavlov and collaborators provide a concrete geometric discretization with a discrete circulation theorem for ideal incompressible flow [4]. That invariant is useful for a corresponding verification problem. A burning stove requires the actual viscous, baroclinic, reaction, and boundary contributions to its budgets.

Before a calculated baffle improvement becomes a stove result, the model must solve the specified geometry and operating conditions, reproduce appropriate analytic benchmarks such as (17), converge under spatial and temporal refinement, close its budgets, and agree with relevant measurements within stated uncertainty. The exact transport calculation here supplies one such benchmark and a precise explanation of the mechanism it tests.

## Sources

1. Daniel Karrasch and Johannes Keller, *A Geometric Heat-Flow Theory of Lagrangian Coherent Structures*, **Journal of Nonlinear Science 30** (2020), 1849–1888. [Source note](sources/karrasch-keller-geometric-heat-flow.md), §§3.1–3.3.
2. George Haller and Francisco J. Beron-Vera, *Coherent Lagrangian vortices: the black holes of turbulence*, **Journal of Fluid Mechanics 731** (2013), R4. [Source note](sources/haller-beron-vera-material-vortices.md), §§1–3.
3. Douglas N. Arnold, Richard S. Falk, and Ragnar Winther, *Finite element exterior calculus, homological techniques, and applications*, **Acta Numerica 15** (2006), 1–155. [Source note](sources/arnold-falk-winther-feec.md), §5.4 and §7.6.
4. Dmitry Pavlov and collaborators, *Structure-preserving discretization of incompressible fluids*, **Physica D 240** (2011), 443–458. [Source note](sources/pavlov-structure-preserving-fluids.md), v2, §4.3. Manuscript and journal pagination differ.
