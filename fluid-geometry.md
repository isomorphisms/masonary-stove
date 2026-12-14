# Differential geometry of flow through a stove

A swirl is a statement about the motion of material. Throughput is a statement about material crossing a surface. Mixing concerns how initially separated substances are brought into contact and how their concentration differences disappear. These questions require different geometric objects. This note derives those objects and their evolution, then solves a rotating-flow example in which circulation can be arbitrarily large while axial throughput and stretching remain zero.

The derivations below are worked from the stated conservation laws and constitutive assumptions. They are not a solution for an unspecified firebox. A particular stove still requires its gas domain, wall conditions, air openings, exhaust conditions, temperature and species equations, and initial state.

The primary references are [Arnold on ideal-fluid geometry](sources/arnold-geometric-hydrodynamics.md), [Holm, Marsden and Ratiu on reduction with advected fields](sources/holm-marsden-ratiu-euler-poincare.md), and [Gilbert and Vanneste on geometric momentum flux and stress](sources/gilbert-vanneste-momentum-stress.md). Their source notes identify the sections actually examined.

## The space occupied by the gas

Take the gas region to be an oriented domain in ordinary three-dimensional Euclidean space, with a boundary divided into solid walls, air inlets, fuel interfaces and exhaust openings. Use smooth interior fields; interpret the calculations away from sharp edges and interfaces, or use an appropriately regularized boundary.

A curved pipe wall does not make the gas occupy an intrinsically curved ambient space. The Euclidean metric still has zero Riemann curvature. Cylindrical or other fitted coordinates introduce connection coefficients because their coordinate directions vary. Those coefficients are not evidence of nonzero intrinsic curvature. The wall's shape matters through the domain and the boundary conditions.

Call the metric $g$ and its oriented volume form $\mathrm{vol}$. The metric measures lengths and angles; the volume form is the object integrated to measure oriented volume. The velocity is a vector field assigning a material velocity to each point. Its metric-dual one-form takes a tangent vector and returns its inner product with that velocity:

$$
\mathsf{velocity}^{\flat}(\mathsf{direction})
=g(\mathsf{velocity},\mathsf{direction}).
$$

The superscript ♭ means “use the metric to turn a vector into a covector.” Its inverse is ♯. This distinction matters: displacement directions are vectors, whereas circulation integrates a one-form along a curve.

The objects needed here are:

| Object | Definition | Integral or physical role |
|---|---|---|
| Mass three-form | $\mathsf{mass}=\mathsf{density}\,\mathrm{vol}$ | Integrates over a region to give its gas mass. |
| Mass-flux two-form | $\mathsf{flux}=\iota_{\mathsf{velocity}}\mathsf{mass}$ | Integrates over an oriented surface to give signed mass per unit time crossing it. |
| Velocity one-form | $\mathsf{velocity}^{\flat}$ | Integrates around a loop to give circulation. |
| Vorticity two-form | $\mathsf{vorticity}=d\mathsf{velocity}^{\flat}$ | Integrates over a spanning surface to give boundary circulation. |
| Rate-of-strain tensor | $\mathsf{strain}=\tfrac12\mathcal L_{\mathsf{velocity}}g$ | Measures the instantaneous deformation of material lengths and angles. |

The contraction $\iota_{\mathsf{velocity}}$ inserts the velocity into the first slot of a differential form. Exterior differentiation $d$ raises form degree by one. The wedge ∧ combines forms antisymmetrically. In three dimensions, the metric's Hodge star also gives $\mathsf{flux}=\mathsf{density}\,\star\mathsf{velocity}^{\flat}$.

For a surface with chosen unit normal, restricting the flux form to that surface gives density times the normal velocity times area. Tangential motion contributes no crossing. Consequently the size of a circulating velocity component cannot be added to the through-flow speed when calculating mass throughput.

## Following a parcel, and following a form

Let $\mathsf{flow}_t$ carry each initial material point to its later position. It satisfies

$$
\partial_t\mathsf{flow}_t(\mathsf{particle})
=\mathsf{velocity}_t\!\left(\mathsf{flow}_t(\mathsf{particle})\right).
$$

For an open stove, this map is considered on material subsets and time intervals before they leave the gas domain. It is generally not a diffeomorphism from the entire fixed stove interior onto itself: fresh material enters and old material leaves.

Pullback expresses a later geometric quantity in the coordinates of the original material. Differentiating a pulled-back, time-dependent form gives

$$
\frac{d}{dt}\left(\mathsf{flow}_t^*\mathsf{form}_t\right)
=\mathsf{flow}_t^*
\left[(\partial_t+\mathcal L_{\mathsf{velocity}})\mathsf{form}_t\right].
$$

The Lie derivative $\mathcal L_{\mathsf{velocity}}$ follows both the field and the small line, area or volume elements on which that field acts. Applying the ordinary scalar material derivative separately to the components of a one-form would omit the deformation of its measuring directions.

An instantaneous streamline freezes the velocity field at one time and follows its directions through space. A particle path follows the time-dependent velocity as the parcel moves. These curves coincide for a steady field, but generally differ during ignition, changing fuel release, or a fluctuating flow. A recirculating streamline in one snapshot therefore does not by itself establish how long a parcel stays in the hot region. The flow map is the appropriate object for that residence question.

For a scalar, Lie differentiation reduces to differentiation along the velocity. For a form, Cartan's identity supplies a coordinate-free calculation:

$$
\mathcal L_{\mathsf{velocity}}
=d\,\iota_{\mathsf{velocity}}+\iota_{\mathsf{velocity}}d.
$$

Mass conservation in the gas interior is therefore

$$
(\partial_t+\mathcal L_{\mathsf{velocity}})\mathsf{mass}=0.
$$

Because the exterior derivative of a three-form vanishes in a three-dimensional domain, Cartan's identity turns this into the fixed-region conservation law

$$
\partial_t\mathsf{mass}+d\mathsf{flux}=0,
\qquad
\frac{d}{dt}\int_{\mathsf{region}}\mathsf{mass}
=-\int_{\partial\mathsf{region}}\mathsf{flux}.
$$

The boundary orientation is outward. Inlet contributions are negative; outlet contributions are positive. Expanding the same equation relative to the fixed volume form gives

$$
\partial_t\mathsf{density}
+\operatorname{div}(\mathsf{density}\,\mathsf{velocity})=0.
$$

Mass preservation does not imply volume preservation. Expansion can lower the density of a moving parcel while its mass stays constant. Small Mach number by itself does not authorize setting the divergence of heated gas velocity to zero.

These equations describe the total gas mixture away from interfaces that exchange mass with it. Gas-phase chemical reactions redistribute species while conserving total mixture mass. Gas released from solid fuel enters through an interface, or through an explicitly modeled source. For a moving interface, the crossing velocity is relative to that interface. One cannot apply source-free continuity across fuel injection and quietly discard the supplied mass.

## Momentum, deformation and viscous stress

Use pressure as a scalar field and gravitational potential as energy per unit mass; near a stove the latter is gravitational acceleration times height. Suppose the gas obeys a compressible Newtonian constitutive law. The shear viscosity and bulk viscosity may depend on temperature and composition.

Separate the trace-free strain from local volume expansion:

$$
\mathsf{deviatoric\ strain}
=\mathsf{strain}
-\frac13(\operatorname{div}\mathsf{velocity})g,
$$

$$
\mathsf{viscous\ stress}
=2\mathsf{shear\ viscosity}\,\mathsf{deviatoric\ strain}
+\mathsf{bulk\ viscosity}
  (\operatorname{div}\mathsf{velocity})g.
$$

Here viscous stress is a covariant two-tensor, excluding the pressure contribution. Its divergence is a one-form: in any compatible coordinate system its components are $\nabla^j\mathsf{viscous\ stress}_{ij}$. Define the viscous acceleration one-form by dividing that divergence by density.

The momentum equation is

$$
\partial_t\mathsf{velocity}^{\flat}
+(\nabla_{\mathsf{velocity}}\mathsf{velocity})^{\flat}
=-\frac{d\mathsf{pressure}}{\mathsf{density}}
-d\mathsf{gravity\ potential}
+\mathsf{viscous\ acceleration}.
$$

The connection $\nabla$ is the metric-compatible Euclidean connection, including its coordinate terms when the coordinates bend. This equation is Newton's law per unit gas mass. Further volume forces or momentum transferred by injected material require additional terms.

The strain definition is more than notation. If two nearby parcels have a separation vector, the rate of change of its squared length equals twice strain evaluated on that separation. An antisymmetric local rotation changes orientation without changing length. Newtonian deformation stress depends on the symmetric strain, not on vorticity alone. With nonnegative shear and bulk viscosities, the local conversion of mechanical energy into internal energy is

$$
\mathsf{viscous\ stress}:\mathsf{strain}
=2\mathsf{shear\ viscosity}\,
       |\mathsf{deviatoric\ strain}|^2
+\mathsf{bulk\ viscosity}\,
       (\operatorname{div}\mathsf{velocity})^2
\ \geq\ 0.
$$

The colon contracts both tensor slots using the metric. In a thermodynamically closed treatment this is heating, not disappearance of total energy.

A constant-viscosity Cartesian formula can be recovered as a check: the stress divergence is shear viscosity times the vector Laplacian of velocity, plus bulk viscosity plus one-third shear viscosity times the gradient of velocity divergence. If the coefficients vary, they must remain inside the divergence. If density varies, dividing the result by density also matters. Replacing all this with a constant kinematic viscosity times a Laplacian is an additional approximation.

There is also a surface-conservation version of momentum. Momentum density is the covector-valued three-form $\mathsf{velocity}^{\flat}\otimes\mathsf{mass}$. A momentum-flux surface element must report both a surface crossing and a direction of momentum; it is therefore a covector-valued two-form, rather than an ordinary two-form.

Let $\star_2$ apply the Hodge star to the second covector slot of a covariant two-tensor. Then the total outward momentum flux, including pressure and viscous traction, is

$$
\mathsf{momentum\ flux}
=\mathsf{velocity}^{\flat}\otimes\mathsf{flux}
+\mathsf{pressure}\,\star_2g
-\star_2\mathsf{viscous\ stress}.
$$

With the covariant exterior derivative $d^\nabla$,

$$
\partial_t(\mathsf{velocity}^{\flat}\otimes\mathsf{mass})
+d^\nabla\mathsf{momentum\ flux}
=-d\mathsf{gravity\ potential}\otimes\mathsf{mass}.
$$

In a fixed Cartesian frame, $d^\nabla$ differentiates the form-valued components in the ordinary way. In curved coordinates it also accounts for changes in the covector basis. The minus sign before viscous stress follows from moving the divergence of total Cauchy stress, $-\mathsf{pressure}\,g+\mathsf{viscous\ stress}$, to the flux side of the balance. This provides a sign check independent of a streamline sketch.

## Vorticity creation and Kelvin circulation

Define kinetic energy per unit mass by $\mathsf{kinetic\ energy}=\tfrac12g(\mathsf{velocity},\mathsf{velocity})$. The relation between Lie transport and covariant acceleration is

$$
\mathcal L_{\mathsf{velocity}}\mathsf{velocity}^{\flat}
=(\nabla_{\mathsf{velocity}}\mathsf{velocity})^{\flat}
+d\mathsf{kinetic\ energy}.
$$

For example, in Cartesian coordinates the extra term has components $\mathsf{velocity}_j\,\partial_i\mathsf{velocity}_j$, which are exactly the derivatives of half the squared speed. Substituting into the momentum equation gives

$$
(\partial_t+\mathcal L_{\mathsf{velocity}})
       \mathsf{velocity}^{\flat}
=d(\mathsf{kinetic\ energy}-\mathsf{gravity\ potential})
-\frac{d\mathsf{pressure}}{\mathsf{density}}
+\mathsf{viscous\ acceleration}.
$$

Exterior differentiation commutes with Lie differentiation. Also $d^2=0$, so the exact kinetic-energy and gravity terms drop out of the vorticity equation. The pressure term requires care:

$$
-d\!\left(\frac{1}{\mathsf{density}}d\mathsf{pressure}\right)
=-\!d(\mathsf{density}^{-1})\wedge d\mathsf{pressure}
=\frac{d\mathsf{density}\wedge d\mathsf{pressure}}
       {\mathsf{density}^2}.
$$

Consequently

$$
(\partial_t+\mathcal L_{\mathsf{velocity}})
       \mathsf{vorticity}
=\frac{d\mathsf{density}\wedge d\mathsf{pressure}}
       {\mathsf{density}^2}
+d\mathsf{viscous\ acceleration}.
$$

The first term is baroclinic vorticity production. With the stated orientation, its vector counterpart is the density gradient crossed with the pressure gradient, divided by squared density. Reversing the order reverses the sign. The term vanishes where the gradients are parallel, even when both gradients are large. A hot region is not automatically a vorticity source.

The viscous term includes all spatial dependence already present in viscous acceleration. It is not generally a constant coefficient times the vorticity Laplacian. Solid-wall stresses and boundary conditions also matter to the evolution; the bulk equation does not license omitting them.

Now carry a closed material loop with the flow, remaining inside the gas domain. Its circulation is

$$
\mathsf{circulation}(t)
=\oint_{\mathsf{flow}_t(\mathsf{initial\ loop})}
       \mathsf{velocity}^{\flat}.
$$

The loop must move with the parcels. A fixed inspection circle or a fixed curve drawn on a section has a different time derivative and does not directly satisfy this material-loop law.

Differentiate by pulling the integral back to the initial loop. Integrals of exact differentials around a closed loop vanish, leaving

$$
\frac{d}{dt}\mathsf{circulation}
=-\oint_{\mathsf{material\ loop}}
       \frac{d\mathsf{pressure}}{\mathsf{density}}
+\oint_{\mathsf{material\ loop}}
       \mathsf{viscous\ acceleration}.
$$

If pressure is a function only of density, then $d\mathsf{pressure}/\mathsf{density}$ has a scalar primitive. In an inviscid flow with conservative body force, the right side is then zero. This is the barotropic Kelvin conservation statement; compressibility alone does not destroy it. A heated reacting mixture need not satisfy the barotropic assumption.

Where the loop bounds a surface within the gas, Stokes' theorem turns its circulation into the integral of vorticity over that surface. This is vorticity flux, with units of circulation. It is not mass flux. The latter integrates $\iota_{\mathsf{velocity}}\mathsf{mass}$ and has units of mass per time.

Vortex stretching also follows from the form equation. Define the vorticity-per-mass vector by inserting it into the mass form to obtain the vorticity form. If both forms are Lie-advected without sources, that vector is Lie-advected too:

$$
(\partial_t+\mathcal L_{\mathsf{velocity}})
       \mathsf{vorticity\ per\ mass}=0.
$$

For a vector field, the Lie derivative is the vector-field bracket. Expanding it says that the ordinary material derivative of vorticity per mass equals its directional derivative of velocity. That is the usual stretching term, recovered because a transported vector is stretched with its material line.

## The configuration-space geometry, and its limits here

For this section only, assume constant density, no viscosity, no openings, and an impermeable boundary. The allowed particle maps preserve the volume form and map the domain to itself. Their tangent velocities are divergence-free and tangent to the boundary. This is the setting for the volume-preserving diffeomorphism group used in ideal-fluid geometry.

Give a particle-map velocity the squared norm obtained by integrating its physical squared speed over the fluid. Relabelling material by a volume-preserving map leaves this integral unchanged. In the convention where Eulerian velocity is $\dot{\mathsf{flow}}\circ\mathsf{flow}^{-1}$, this is a right-invariant, weak $L^2$ metric.

The kinetic action is

$$
\mathsf{action}
=\int \frac12
       \int_{\mathsf{domain}}
       g(\mathsf{velocity},\mathsf{velocity})\,\mathrm{vol}\,dt.
$$

An allowed displacement field is tangent to the boundary, divergence-free, and zero at the endpoint times. Varying the particle path produces

$$
\delta\mathsf{velocity}
=\partial_t\mathsf{displacement}
+[\mathsf{velocity},\mathsf{displacement}].
$$

Here the bracket is the ordinary bracket of vector fields. Integration by parts in the action makes its first variation pair the displacement against acceleration, up to a gradient. Gradients are orthogonal to all divergence-free boundary-tangent displacements: the divergence theorem removes the volume term and the boundary normal term. Thus stationarity requires acceleration to be a gradient, whose negative is pressure divided by constant density.

Equivalently, the orthogonal projection of acceleration onto divergence-free boundary-tangent fields is zero. This derives incompressible Euler as the geodesic equation. It does not solve that geodesic equation for arbitrary data. The infinite-dimensional function-space regularity and existence questions remain separate.

For an ideal compressible fluid, volume-preserving maps are too restrictive. A particle map carries the mass three-form and specific entropy as additional fields. At fixed spatial position their induced variations are

$$
\delta\mathsf{mass}
=-\mathcal L_{\mathsf{displacement}}\mathsf{mass},
\qquad
\delta\mathsf{entropy}
=-\mathcal L_{\mathsf{displacement}}\mathsf{entropy}.
$$

The action now includes internal and gravitational energy:

$$
\mathsf{action}
=\int\!\int_{\mathsf{domain}}
\left[
  \mathsf{kinetic\ energy}
  -\mathsf{internal\ energy}(\mathsf{density},\mathsf{entropy})
  -\mathsf{gravity\ potential}
\right]\mathsf{mass}\,dt.
$$

This is the Euler–Poincaré reduction with advected quantities: displacement moves the material fields, and the dependence of energy on those fields contributes to momentum evolution. Its reduced momentum is $\mathsf{velocity}^{\flat}\otimes\mathsf{mass}$. Varying density at fixed specific entropy gives the thermodynamic pressure

$$
\mathsf{pressure}
=\mathsf{density}^2
  \,\partial_{\mathsf{density}}\mathsf{internal\ energy},
\qquad
\mathsf{temperature}
=\partial_{\mathsf{entropy}}\mathsf{internal\ energy}.
$$

Define specific enthalpy as internal energy plus pressure divided by density. Integrating the constrained variations by parts, with vanishing temporal endpoint variations and no boundary terms, gives the explicit reduced equation

$$
\begin{aligned}
(\partial_t+\mathcal L_{\mathsf{velocity}})
   (\mathsf{velocity}^{\flat}\otimes\mathsf{mass})
={}&
\big[
d(\mathsf{kinetic\ energy}-\mathsf{gravity\ potential}
  -\mathsf{enthalpy})
\\
&\quad+\mathsf{temperature}\,d\mathsf{entropy}
\big]\otimes\mathsf{mass}.
\end{aligned}
$$

Mass advection makes the left side equal to the transported velocity one-form tensored with mass. On the right, the fixed-composition thermodynamic identity
$d\mathsf{enthalpy}=\mathsf{temperature}\,d\mathsf{entropy}+d\mathsf{pressure}/\mathsf{density}$
reduces the thermodynamic terms to the pressure force already derived. Thus the transported material fields generate an explicit force contribution. This is not merely a free geodesic of the preceding volume-preserving metric. For a mixture whose composition changes, additional material fields and thermodynamic composition terms must be retained.

In a stove, viscosity, heat transfer, molecular diffusion, reactions and open boundaries prevent the preceding ideal action from being the complete model. The gas may still be described geometrically; the missing terms must actually be supplied. An incompressible, boundary-preserving geodesic is not an admissible substitute for the gas entering, expanding, reacting and leaving.

There is also a topological distinction worth retaining. In an annular cylinder with radius $r>r_{\mathrm{inner}}>0$, the globally defined one-form $d\theta$ is closed but not exact. The field $\mathsf{velocity}^{\flat}=\mathsf{circulation\ constant}\,d\theta$ has zero vorticity inside the annulus but nonzero circulation $2\pi\,\mathsf{circulation\ constant}$ around its hole. A spanning disk crosses the excluded core, so Stokes' theorem on a gas-domain disk does not apply. Recovering velocity from vorticity, divergence and wall-normal conditions can require these circulation periods. A drawn rotational appearance and a local vorticity measurement do not determine each other.

## Exact solution: rotation without axial flow or deformation

Consider a circular cylinder filled with constant-density incompressible fluid. Radius, polar angle and vertical height are denoted by $r,\theta,z$. Let angular rate be constant. In cylindrical coordinates the metric and volume form are

$$
g=dr^2+r^2d\theta^2+dz^2,
\qquad
\mathrm{vol}=r\,dr\wedge d\theta\wedge dz.
$$

Take

$$
\mathsf{velocity}=\mathsf{angular\ rate}\,\partial_\theta,
\qquad
\mathsf{pressure}
=\mathsf{reference\ pressure}
+\frac12\mathsf{density}\,\mathsf{angular\ rate}^2r^2
-\mathsf{density}\,\mathsf{gravity\ acceleration}\,z.
$$

The physical azimuthal speed is angular rate times radius. The cylindrical basis vector $\partial_\theta$ has length $r$, so its coefficient is an angular rate, not a linear speed. The field is smooth at the axis: in Cartesian coordinates it is angular rate times $(-y\,\partial_x+x\,\partial_y)$.

This is a stationary Euler solution with impermeable slip boundaries. It is also a Newtonian-fluid solution if the entire containing boundary co-rotates with the fluid, so that no-slip is satisfied. It is not a steady solution with nonrotating no-slip walls.

Direct verification requires three checks. Divergence is zero. Covariant acceleration is $-\mathsf{angular\ rate}^2r\,\partial_r$. The negative radial pressure gradient divided by density supplies precisely that inward acceleration, while its vertical part balances gravity. Finally rotation preserves the Euclidean metric, so strain and viscous stress both vanish.

The metric-dual velocity and its exterior derivative are

$$
\mathsf{velocity}^{\flat}
=\mathsf{angular\ rate}\,r^2d\theta,
\qquad
\mathsf{vorticity}
=2\mathsf{angular\ rate}\,r\,dr\wedge d\theta.
$$

The corresponding vorticity vector is twice angular rate in the axial direction. Around a horizontal material circle of radius $r$,

$$
\mathsf{circulation}=2\pi\,\mathsf{angular\ rate}\,r^2.
$$

But contracting velocity into the mass form gives

$$
\mathsf{flux}
=-\mathsf{density}\,\mathsf{angular\ rate}\,
      r\,dr\wedge dz.
$$

On a horizontal cross-section, the pullback of $dz$ is zero. Therefore the mass throughput through every such cross-section is exactly zero, however large angular rate becomes. Axial vorticity is not upward gas transport.

The particle map is explicit:

$$
\mathsf{flow}_t(r,\theta,z)
=(r,\theta+\mathsf{angular\ rate}\,t,z).
$$

It preserves every distance. Choose an initially nonuniform passive concentration

$$
\mathsf{concentration}_0
=\mathsf{mean}
+\mathsf{amplitude}\,\frac{r}{R}\cos\theta,
$$

where $R$ is cylinder radius. This profile is smooth at the axis, since $r\cos\theta=x$. Without molecular diffusion, the exact transported solution is

$$
\mathsf{concentration}(r,\theta,z,t)
=\mathsf{mean}
+\mathsf{amplitude}\,\frac{r}{R}
       \cos(\theta-\mathsf{angular\ rate}\,t).
$$

Substitution gives $\partial_t\mathsf{concentration}+
\mathcal L_{\mathsf{velocity}}\mathsf{concentration}=0$. The concentration pattern rotates intact. Its gradient magnitude remains $|\mathsf{amplitude}|/R$; it develops neither thinner filaments nor enlarged interfaces.

Its fine-grained concentration variance is also unchanged. Variance conservation alone would not prove an absence of stirring: any incompressible pure advection preserves that variance, even while stretching a pattern into fine structures. The stronger fact here is that the flow is an isometry and does not stretch the pattern at all.

If constant isotropic molecular diffusivity is added in the same circular geometry with rotationally invariant scalar boundary conditions, passing to the rotating frame removes the advective term. The Laplacian commutes with rotations, so the transformed concentration obeys the same diffusion equation as a stationary fluid. For compatible no-flux boundaries, rotation does not increase its variance-decay rate. The decay law is

$$
\frac{d}{dt}\frac12
\int_{\mathsf{domain}}
(\mathsf{concentration}-\mathsf{mean})^2\,\mathrm{vol}
=-\mathsf{diffusivity}
\int_{\mathsf{domain}}
|d\mathsf{concentration}|^2\,\mathrm{vol}.
$$

This diffusion statement concerns admissible scalar data and boundary conditions for that separate problem; the illustrative linear initial profile above was used for the no-diffusion solution.

The example establishes an exact separation between circulation, throughput, deformation and homogenization. It does not establish that swirl is useless. A nonuniform rotational flow can shear and stretch material, and suitable three-dimensional motion can improve contact between air and fuel gases. Those effects require its actual velocity and scalar fields.

## What must be evaluated for a baffle or riser

For a candidate geometry, the mass-flux form measures whether air actually crosses the intended opening. The velocity one-form and vorticity two-form distinguish circulation from throughput. The Lie derivative of the metric shows where material stretches. Species transport determines whether air and combustible gases acquire adequate contact; temperature and reaction rates determine whether that contact produces burnout before exit.

The chamber's shape enters by setting the gas domain and wall conditions. Those conditions change the pressure solution, separation, viscous stress, and scalar transport. They do not prescribe a swirl merely because an arrow was placed behind a plate.

An actual solution must satisfy the coupled equations and boundary data. Its output should distinguish mass flow through named sections, material or tracer residence distributions, concentration fields, temperature fields, and quantities derived from them. The cylinder above is a solved mathematical comparison. No three-dimensional turbulent, reacting stove flow has been solved by this note.

Continue with the [coupled reacting-flow equations](reacting-flow.md), the [material-coordinate diffusion solution](transport-and-discretization.md), and the [baffle dissipation comparison](baffle-dissipation.md).
