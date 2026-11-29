# Reacting flow through a firebox and riser

This is a mathematical formulation and an exactly solved reduction. It does not claim a closed-form solution of a turbulent burning stove. Its purpose is to make the proposed mechanisms answerable: which pressure field drives the secondary air, which flow carries it into fuel-rich gas, which heat losses can arrest reaction, and what geometry changes in those equations.

The underlying form, stress, and circulation derivations are in [fluid geometry](fluid-geometry.md). [Material transport](transport-and-discretization.md) supplies the deformation and diffusion calculation.

## The gas region and the transported quantities

Let the gas region be the actual three-dimensional space left after removing the fuel, baffles, riser walls and other solids. Regard it as an oriented Riemannian manifold with boundary, using the ordinary Euclidean metric inherited from physical space. Curving a duct changes its boundary and convenient coordinates; it does not give the surrounding physical space intrinsic curvature.

The unknowns are density, velocity, temperature, mechanical pressure and the mass fractions of the chosen chemical species. They depend on position and time. Temperature is absolute. Species mass fractions are nonnegative and sum to one. The mixture velocity is the mass-averaged velocity, so molecular diffusion transports individual species relative to that velocity without transporting additional total mass.

Write `volume` for the Euclidean volume form. The mass contained in a small oriented region is represented by the three-form

$$
\mathrm{mass}=\mathrm{density}\,\mathrm{volume}.
$$

If the gas interior contains no evaporating particles or other distributed mass sources, conservation is

$$
(\partial_t+\mathcal L_{\mathbf{velocity}})\mathrm{mass}=0.
$$

Here the Lie derivative describes change caused by transporting a geometric quantity along the velocity. In coordinates the same equation is

$$
\partial_t\mathrm{density}
+\nabla\!\cdot(\mathrm{density}\,\mathbf{velocity})=0.
\tag{1}
$$

Fuel entering across a boundary is compatible with (1). Treating pyrolysis as an interior source instead requires matching mass, species, momentum and energy source terms; it cannot be inserted into only one equation.

For species indexed by s, let diffusive mass fluxₛ be its diffusive mass flux and productionₛ its chemical mass-production rate per volume. Its geometric conservation law is

$$
(\partial_t+\mathcal L_{\mathbf{velocity}})
(\mathrm{density}\,\mathrm{mass\ fraction}_s\,\mathrm{volume})
=-d(\iota_{\mathbf{diffusive\ mass\ flux}_s}\mathrm{volume})
+\mathrm{production}_s\,\mathrm{volume}.
\tag{2}
$$

The contraction ι turns a flux vector into the two-form integrated across a surface; d then measures its net outward flux. Thus (2) says exactly that transported species can also diffuse through the moving parcel's boundary and be consumed or produced chemically. Consistency requires Σₛ diffusive mass fluxₛ = 0 and Σₛ productionₛ = 0; elemental balances impose further constraints on the reaction mechanism.

A simple mixture-averaged closure first computes provisional diffusion fluxes, then corrects their sum:

$$
\begin{aligned}
\mathbf{provisional\ flux}_s
 &=-\mathrm{density}\,
 \frac{\mathrm{molar\ mass}_s}{\mathrm{molar\ mass}_{mixture}}
 \mathrm{diffusivity}_s\,\nabla\mathrm{mole\ fraction}_s,\\
\mathbf{diffusive\ mass\ flux}_s
 &=\mathbf{provisional\ flux}_s
 -\mathrm{mass\ fraction}_s\sum_j\mathbf{provisional\ flux}_j.
\end{aligned}
\tag{3}
$$

Summing the second line proves the required zero total flux. This is a declared approximation; multicomponent diffusion and thermal diffusion can replace it when needed. Cantera's documented mixture-averaged formulation explicitly includes this correction [S3].

A reaction mechanism closes productionₛ through net molar reaction rates:

$$
\mathrm{production}_s
=\mathrm{molar\ mass}_s\sum_r
\mathrm{net\ stoichiometry}_{s,r}\,
\mathrm{reaction\ rate}_r
(\mathrm{temperature},\{\mathrm{concentration}_j\}),
\qquad
\mathrm{concentration}_j
=\frac{\mathrm{density}\,\mathrm{mass\ fraction}_j}
{\mathrm{molar\ mass}_j}.
$$

The rates, thermodynamic properties and species list must describe the same mechanism. A chosen surrogate for wood volatiles is a modeling decision; the geometry cannot determine that chemistry by itself.

## Momentum and the geometrical meaning of vorticity

The fully compressible momentum equation is

$$
\begin{aligned}
\partial_t(\mathrm{density}\,\mathbf{velocity})
+\nabla\!\cdot
(\mathrm{density}\,\mathbf{velocity}\otimes\mathbf{velocity})
={}&-\nabla\mathrm{pressure}
+\nabla\!\cdot\mathsf{stress}
+\mathrm{density}\,\mathbf{gravity}.
\end{aligned}
\tag{4}
$$

For a Newtonian gas, with shear viscosity and bulk viscosity,

$$
\mathsf{stress}
=2\,\mathrm{viscosity}\,\operatorname{dev}
\left[\tfrac12\left(\nabla\mathbf{velocity}
+(\nabla\mathbf{velocity})^{\mathsf T}\right)\right]
+\mathrm{bulk\ viscosity}
(\nabla\!\cdot\mathbf{velocity})\mathsf I.
\tag{5}
$$

The operation dev removes the trace. Nonnegative viscosities make the local viscous dissipation nonnegative. Setting bulk viscosity to zero is an additional constitutive approximation. Replacing the stress divergence by viscosity times the velocity Laplacian also needs restrictions, including attention to variable viscosity and nonzero divergence.

The metric converts velocity into the one-form velocity♭: integrating it along a curve measures circulation. Define the vorticity two-form by vorticity = d velocity♭. For a smooth compressible solution, write gravity as minus the gradient of gravity potential. Equation (4) becomes

$$
\begin{aligned}
(\partial_t+\mathcal L_{\mathbf{velocity}})
\mathbf{velocity}^{\flat}
={}&d\left(\tfrac12|\mathbf{velocity}|^2
-\mathrm{gravity\ potential}\right)
-\frac{d\mathrm{pressure}}{\mathrm{density}}\\
&+\left(\frac{\nabla\!\cdot\mathsf{stress}}
{\mathrm{density}}\right)^{\flat}.
\end{aligned}
\tag{6}
$$

Apply d and use d² = 0. Since d commutes with the Lie derivative,

$$
(\partial_t+\mathcal L_{\mathbf{velocity}})\mathrm{vorticity}
=\frac{d\mathrm{density}\wedge d\mathrm{pressure}}
{\mathrm{density}^2}
+d\left[
\left(\frac{\nabla\!\cdot\mathsf{stress}}
{\mathrm{density}}\right)^{\flat}\right].
\tag{7}
$$

The wedge term is the baroclinic source: misaligned pressure and density gradients generate vorticity. Wall stresses supply another mechanism. These are explanations for rotational motion that can be tested against a computed field. A sketched loop supplies neither term.

Nor does nonzero vorticity by itself establish useful species mixing. A fully developed axial pipe flow has vorticity because adjacent cylindrical layers move at different speeds, while its velocity has no radial component to carry secondary air across those layers. Diffusion and three-dimensional transport still need to be evaluated.

## Energy: choose one chemical convention

Define each species' enthalpy as its reference formation enthalpy plus its sensible enthalpy:

$$
\begin{aligned}
\mathrm{enthalpy}_s(\mathrm{temperature})
 &=\mathrm{formation\ enthalpy}_s
 +\mathrm{sensible\ enthalpy}_s(\mathrm{temperature}),\\
\mathrm{sensible\ enthalpy}_s(\mathrm{temperature})
 &=\int_{\mathrm{reference\ temperature}}^{\mathrm{temperature}}
 \mathrm{heat\ capacity}_s(\mathrm{temperature}')
 \,d\mathrm{temperature}'.
\end{aligned}
$$

Mixture enthalpy is the mass-fraction-weighted sum. Use the standard barycentric mixture model, neglecting kinetic energy carried by molecular diffusion relative to the mass-averaged motion and other higher-order diffusion-work corrections. With formation enthalpy included, its compressible thermal enthalpy equation is

$$
\begin{aligned}
\mathrm{density}\frac{D\mathrm{enthalpy}}{Dt}
={}&\frac{D\mathrm{pressure}}{Dt}
+\mathsf{stress}:\nabla\mathbf{velocity}
+\mathrm{external\ heating}\\
&-\nabla\!\cdot\left(
\mathbf{conductive\ flux}+\mathbf{radiative\ flux}
+\sum_s\mathrm{enthalpy}_s\mathbf{diffusive\ mass\ flux}_s
\right),
\end{aligned}
\tag{8}
$$

where D/Dt = ∂ₜ + velocity·∇ and conductive flux = −conductivity ∇temperature. No separate chemical heating term is added to (8): changes in species formation enthalpy already account for chemical energy.

Equivalently, subtract formation enthalpy times each species equation. The result is

$$
\begin{aligned}
\mathrm{density}\frac{D\mathrm{sensible\ enthalpy}}{Dt}
={}&\frac{D\mathrm{pressure}}{Dt}
+\mathsf{stress}:\nabla\mathbf{velocity}
+\mathrm{external\ heating}+\mathrm{chemical\ heating}\\
&-\nabla\!\cdot\left(
\mathbf{conductive\ flux}+\mathbf{radiative\ flux}
+\sum_s\mathrm{sensible\ enthalpy}_s\mathbf{diffusive\ mass\ flux}_s
\right),\\
\mathrm{chemical\ heating}
={}&-\sum_s\mathrm{formation\ enthalpy}_s\,
\mathrm{production}_s.
\end{aligned}
\tag{9}
$$

Equations (8) and (9) are the same balance under different definitions. Combining the explicit chemical source of (9) with formation-inclusive enthalpy in (8) would count chemical heat twice. PeleLM documents the formation-inclusive convention [S2]; the cited FDS guide uses a sensible-enthalpy convention [S1].

For reference, define total energy as formation-inclusive internal energy plus one-half the squared speed, excluding gravitational potential energy. Define heat flux as the entire parenthesis in (8). Adding the kinetic-energy balance gives the compressible conservative equation

$$
\begin{aligned}
\partial_t(\mathrm{density}\,\mathrm{total\ energy})
+\nabla\!\cdot\left[
(\mathrm{density}\,\mathrm{total\ energy}+\mathrm{pressure})
\mathbf{velocity}\right]
={}&\nabla\!\cdot(\mathsf{stress}\cdot\mathbf{velocity})
-\nabla\!\cdot\mathbf{heat\ flux}\\
&+\mathrm{density}\,\mathbf{gravity}\!\cdot\mathbf{velocity}
+\mathrm{external\ heating}.
\end{aligned}
$$

Full compressibility retains acoustic propagation through the pressure–density–energy coupling. Radiation still needs its own transport model or an explicitly prescribed flux; merely writing radiativeflux is not a solution for it.

## The low-Mach reduction retains thermal expansion

A low-Mach model removes fast acoustic propagation while allowing substantial density change caused by heating and composition. It is not the constant-density incompressible model. The PeleLM mathematical documentation makes this distinction and derives the associated divergence constraint [S2].

For a stove small compared with the atmospheric pressure scale height, take a spatially uniform thermodynamic pressure in the equation of state:

$$
\mathrm{pressure}_{thermo}(t)
=\mathrm{density}\,
\mathrm{gas\ constant}_{mixture}\,
\mathrm{temperature},
\qquad
\mathrm{gas\ constant}_{mixture}
=\mathrm{gas\ constant}_{universal}
\sum_s\frac{\mathrm{mass\ fraction}_s}{\mathrm{molar\ mass}_s}.
\tag{10}
$$

Mechanical pressure variations remain in momentum even though their relative contribution to the thermodynamic pressure is neglected. If exterior pressure is hydrostatic, subtract it from mechanical pressure and call the remainder draft pressure. Then momentum reads

$$
\mathrm{density}\frac{D\mathbf{velocity}}{Dt}
=-\nabla\mathrm{draft\ pressure}
+\nabla\!\cdot\mathsf{stress}
+(\mathrm{density}-\mathrm{density}_{exterior})\mathbf{gravity}.
\tag{11}
$$

The gas can therefore accelerate upward when its density is lower than the exterior density. A taller model that retains background stratification needs a correspondingly stratified pressure treatment; the cited FDS formulation allows that [S1]. The spatially uniform choice (10) is a particular declared reduction.

Differentiate the logarithm of (10) along the moving gas. Continuity gives D log density/Dt = −div velocity, and therefore

$$
\boxed{
\nabla\!\cdot\mathbf{velocity}
=\frac{D\log\mathrm{temperature}}{Dt}
+\frac{D\log\mathrm{gas\ constant}_{mixture}}{Dt}
-\frac{d\log\mathrm{pressure}_{thermo}}{dt}.
}
\tag{12}
$$

This derivation does not assume weak heating. A parcel can expand because it becomes hotter or its molecular composition changes. For fixed composition and fixed thermodynamic pressure, its divergence is simply its fractional heating rate. It is zero only under additional conditions.

The leading low-Mach energy equation replaces the pressure material derivative in (8) or (9) by the thermodynamic-pressure derivative and normally omits viscous heating, a higher-order effect in that scaling. Chemistry, conduction, radiation and diffusive enthalpy transport remain. Energy and species equations determine the right side of (12); the mechanical-pressure solve enforces it.

A pressure correction consequently projects velocity onto a field with this specified divergence, rather than onto a divergence-free field. With a provisional velocity and a time increment, the elementary correction has the form

$$
\begin{aligned}
\mathbf{velocity}_{new}
 &=\mathbf{velocity}_{provisional}
 -\frac{\mathrm{time\ increment}}{\mathrm{density}}
 \nabla\mathrm{pressure\ correction},\\
\nabla\!\cdot\left(
\frac{\mathrm{time\ increment}}{\mathrm{density}}
\nabla\mathrm{pressure\ correction}\right)
 &=\nabla\!\cdot\mathbf{velocity}_{provisional}
 -\mathrm{required\ divergence}.
\end{aligned}
\tag{13}
$$

This is a variable-coefficient elliptic problem. Equation (13) states its structure, not a complete time integrator. Consistent transport of species and enthalpy matters: the NIST appendix specifically investigates energy errors caused by inconsistent numerical mixing [S1].

Integrating the divergence constraint also imposes a global compatibility condition: total boundary volume flux equals the integral of required divergence. In a sealed rigid domain, heating cannot produce arbitrary positive divergence with zero boundary flux; thermodynamic pressure must rise consistently. An atmosphere-connected stove can instead exchange gas while remaining near ambient thermodynamic pressure.

When using (7) with the hydrostatic subtraction, retain the mechanical background-pressure contribution or its equivalent buoyancy term from (11). Substituting only the spatially constant pressure from (10) into (7) would incorrectly erase a source of vorticity.

## Boundary conditions that describe air admission

At stationary inert solid walls, impose no slip and no penetration: velocity = 0. At a chemically inert impermeable wall, each diffusive species flux has zero normal component. Thermal conditions must be specified separately; no slip does not mean insulation.

For a conducting liner or steel wall, solve solid heat conduction and join gas and solid temperatures and energy fluxes at the interface, including radiative absorption or emission. A prescribed wall temperature or an insulated wall is a simpler alternative with a different physical meaning. Air preheating is then either a prescribed inlet enthalpy in a reduced experiment or a consequence of solving heat transfer through the actual admission duct.

Preheating changes the incoming enthalpy and density; at fixed composition it does not change the oxygen mass fraction. With pressure-driven admission it can also change mass flow. Its effect on gas burnout follows from the coupled temperature and reaction fields, rather than from assuming that hotter incoming air independently guarantees a hotter reacting mixture.

At a fuel boundary releasing prescribed pyrolysis gas, its outward normal points from gas into solid. Positive mass injection therefore satisfies

$$
-\mathrm{density}\,\mathbf{velocity}\!\cdot\mathbf{normal}
=\mathrm{fuel\ mass\ flux}>0.
$$

Species and enthalpy fluxes must accompany that injection. This surface cannot simultaneously receive an impermeable no-penetration condition. Modeling char reactions or a receding porous fuel bed adds corresponding interface laws.

For natural-draft primary and secondary openings, the external reservoir supplies pressure, temperature and composition. It does not supply an independently known velocity. The amount of incoming air follows from the coupled pressure field and resistance of the passage. A particularly direct formulation includes the air duct and an exterior plenum, with the reservoir condition on a sufficiently remote boundary.

If the domain is truncated at an opening, use compatible pressure or traction data and prescribe reservoir temperature and composition for portions where flow enters. Outflow needs an appropriate outgoing condition; possible reversal cannot be handled by assigning incoming composition everywhere regardless of velocity. At a blower-driven opening one may instead prescribe measured mass flow and its thermal and chemical state. Imposing both arbitrary inlet velocity and arbitrary inlet pressure generally overdetermines the flow.

Reference pressures at openings of different heights must include the exterior hydrostatic difference. Assigning the same absolute pressure at both heights removes or alters part of the stack effect. Wind or a chimney beyond the modeled domain must enter through additional boundary data or an explicitly coupled model.

For a transient calculation, initial temperature, composition and density must satisfy the chosen equation of state, and initial velocity must satisfy the corresponding divergence and boundary constraints. A cold start and a developed burn are different initial states. Declaring a steady problem discards that distinction and requires separate justification that the sought state is meaningful for the intended operating interval.

## An exact round-riser reduction

Consider a vertical circular duct of radius `radius` and length `length`. Assume steady, laminar, fully developed flow; uniform internal density and viscosity; prescribed uniform gas temperature and composition; no reaction; and negligible viscous heating in the low-Mach energy balance. The gas is already hot on entry. Entrance, exit and bend losses are omitted. These assumptions describe a mathematical subproblem, not an entire burning riser.

Let height increase upward, and let radial distance measure distance from the centreline. Velocity has only an axial component, upward velocity(radial distance). Subtract the hydrostatic pressure of uniform exterior gas, and define

$$
\mathrm{driving\ gradient}
=-\frac{d\mathrm{draft\ pressure}}{d\mathrm{height}}
+(\mathrm{density}_{exterior}-\mathrm{density}_{inside})
\mathrm{gravity\ magnitude}.
\tag{14}
$$

Take this gradient to be constant. The axial momentum equation is

$$
\frac{\mathrm{viscosity}}{\mathrm{radial\ distance}}
\frac{d}{d\mathrm{radial\ distance}}
\left(\mathrm{radial\ distance}
\frac{d\mathrm{upward\ velocity}}{d\mathrm{radial\ distance}}\right)
=-\mathrm{driving\ gradient}.
\tag{15}
$$

Integrating once produces a possible logarithmic term. Regularity at the centreline eliminates it. Integrating again and imposing no slip at the wall gives

$$
\boxed{
\mathrm{upward\ velocity}(\mathrm{radial\ distance})
=\frac{\mathrm{driving\ gradient}}{4\,\mathrm{viscosity}}
\left(\mathrm{radius}^2-\mathrm{radial\ distance}^2\right).
}
\tag{16}
$$

Integrating (16) over the cross-section yields

$$
\mathrm{volume\ flow}
=\frac{\pi\,\mathrm{driving\ gradient}\,\mathrm{radius}^4}
{8\,\mathrm{viscosity}},
\qquad
\mathrm{mean\ velocity}
=\frac{\mathrm{driving\ gradient}\,\mathrm{radius}^2}
{8\,\mathrm{viscosity}}.
\tag{17}
$$

This is an exact solution of the declared reduction. It distinguishes pressure-driven from flow-controlled reasoning: at fixed driving gradient, halving the radius divides flow by sixteen; maintaining fixed flow instead requires sixteen times the gradient. An unspecified phrase such as “the narrower passage speeds the gas up” misses which quantity is held fixed.

The sign and limiting cases are useful. Zero density difference and zero imposed draft-pressure gradient give zero flow. Reversing the driving gradient reverses the solution. With equal draft pressure at both ends, a lighter inside gas gives positive upward flow. In this fully developed limit, both buoyant driving pressure and viscous resistance grow with length, so length alone cancels from the resulting volume flow. Entrance losses and temperature changes destroy that cancellation.

There is also an exact mechanical-energy check. Dissipation per unit duct length is

$$
\begin{aligned}
\mathrm{dissipation\ per\ length}
&=2\pi\int_0^{\mathrm{radius}}
\mathrm{viscosity}
\left(\frac{d\mathrm{upward\ velocity}}
{d\mathrm{radial\ distance}}\right)^2
\mathrm{radial\ distance}\,d\mathrm{radial\ distance}\\
&=\frac{\pi\,\mathrm{driving\ gradient}^2\,
\mathrm{radius}^4}{8\,\mathrm{viscosity}}
=\mathrm{driving\ gradient}\,\mathrm{volume\ flow}.
\end{aligned}
\tag{18}
$$

Available pressure-and-buoyancy work exactly equals viscous dissipation. The calculation verifies the sign, radius scaling and coefficient without claiming a turbulent-friction correlation or predicting this stove's flow rate.

## Geometric numerical methods and the remaining problem

The differential-form formulation suggests a compatible discretization: integrated fluxes on faces, conserved masses in cells, and incidence operators that retain the identity d² = 0. Discrete metric operators supply lengths, areas and constitutive information. The connection to finite-element exterior calculus, including the Arnold–Falk–Winther 2006 source, is developed in [the companion transport chapter](transport-and-discretization.md). That framework does not by itself prove convergence of an arbitrary reacting turbulent stove solver.

The whole boundary-value problem remains coupled. Reaction rates require a mechanism, radiative flux requires optical information, fuel release requires boundary data or a solid model, and turbulent unresolved transport requires resolution or an explicit closure. Geometry enters through the domain and its boundaries. Solving those equations for an actual configuration would yield velocity, composition and temperature fields from which mixing and burnout can be assessed. None of those fields can be supplied by drawing a vortex into the riser.

## Primary references

- [S1] McGrattan et al., *Fire Dynamics Simulator Technical Reference Guide, Volume 1: Mathematical Model*, NIST SP 1018, sixth edition, FDS 6.0.1, 26 November 2013. [source note](sources/nist-fds-mathematical-model-2013.md)
- [S2] PeleLM project, *The PeleLM Model*, documentation labeled 2018.10, sections “The low Mach number flow equations” and “Data centering, A–D–R, and the projections.” [source note](sources/pele-lm-low-mach-model.md)
- [S3] Cantera 3.1, *Governing Equations for One-dimensional Flow*, “Diffusive Fluxes.” [source note](sources/cantera-mixture-diffusion.md)

Equations and benchmark derivations above are an independently presented synthesis with explicit assumptions. The references establish source formulations and methodological connections; they are not validation of a particular stove geometry.
