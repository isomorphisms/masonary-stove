# A variational result for adding a baffle

A stationary baffle changes the admissible velocity fields by imposing a new no-slip boundary. In a restricted viscous-flow model, this gives a definite comparison theorem: at fixed throughflow, adding solid cannot lower the minimum viscous dissipation. This chapter proves that statement and specifies why it cannot by itself predict the performance of a hot reacting stove.

The constitutive starting point is the Newtonian strain stress derived in [fluid geometry](fluid-geometry.md), with the geometric stress formulation recorded in [Gilbert and Vanneste](sources/gilbert-vanneste-momentum-stress.md). The comparison below is an independent variational derivation. It is neither a measured stove result nor a computed velocity field around a particular plate.

## The comparison problem

Take one periodic cell of a duct, of axial length $\mathsf{length}$. The solid boundary is stationary and imposes no slip. Assume constant positive viscosity, constant density, no reaction, and negligible inertia: the steady Stokes limit. Any conservative gravity contribution has been absorbed into pressure. The fluid region and its periodic repetition have at least one open through-path.

Write total pressure as a periodic part minus $\mathsf{driving\ gradient}\,z$. Velocity and the periodic pressure repeat after one cell; total pressure drops by

$$
\mathsf{pressure\ drop}
=\mathsf{driving\ gradient}\,\mathsf{length}.
$$

The equations on the fluid region are

$$
-\operatorname{div}(2\mathsf{viscosity}\,\mathsf{strain}(\mathsf{velocity}))
+\nabla\mathsf{periodic\ pressure}
=\mathsf{driving\ gradient}\,\mathbf e_z,
\qquad
\operatorname{div}\mathsf{velocity}=0,
$$

where $\mathsf{strain}(\mathsf{velocity})$ is the symmetric velocity gradient, equivalently half the Lie derivative of the Euclidean metric. Incompressibility makes its trace zero.

The volume flow is the integral of axial velocity over a cross-section. It is the same across every cut when all gas portions of the cut are included. This follows from divergence-free motion and zero flow through solid walls. Consequently,

$$
\int_{\mathsf{gas}}\mathsf{velocity}_z\,dV
=\mathsf{length}\,\mathsf{volume\ flow}.
$$

Assume a regular enough domain for traces, integration by parts and zero extension, and a nonempty class of periodic $H^1$ velocity fields with the prescribed flow. Stationary walls remove unconstrained rigid motions; the usual coercivity condition is needed for the weak Stokes problem. A completely blocked duct is treated separately below.

## Dissipation and the minimizing field

Define the symmetric bilinear form

$$
\mathsf{pairing}(\mathbf v,\mathbf w)
=\int_{\mathsf{gas}}
2\mathsf{viscosity}\,
\mathsf{strain}(\mathbf v):\mathsf{strain}(\mathbf w)\,dV,
$$

and the dissipation rate

$$
\mathsf{dissipation}[\mathbf v]
=\mathsf{pairing}(\mathbf v,\mathbf v).
$$

This has units of power. Test the Stokes equation against a periodic, divergence-free field $\mathbf w$ that vanishes on the solid walls. Integration by parts cancels the periodic face terms and the wall terms; the periodic pressure contributes nothing. The result is

$$
\mathsf{pairing}(\mathsf{velocity},\mathbf w)
=\mathsf{pressure\ drop}\,\mathsf{volume\ flow}[\mathbf w].
\tag{1}
$$

Taking $\mathbf w=\mathsf{velocity}$ proves the mechanical energy balance

$$
\mathsf{dissipation}[\mathsf{velocity}]
=\mathsf{pressure\ drop}\,\mathsf{volume\ flow}.
\tag{2}
$$

Now compare the solution with another admissible field carrying the same flow. Write that field as $\mathsf{velocity}+\mathsf{difference}$. The difference has zero volume flow, so (1) makes their cross-term vanish. Expanding the quadratic form gives

$$
\begin{aligned}
\mathsf{dissipation}[\mathsf{velocity}+\mathsf{difference}]
&=\mathsf{dissipation}[\mathsf{velocity}]
 +2\mathsf{pairing}(\mathsf{velocity},\mathsf{difference})
 +\mathsf{dissipation}[\mathsf{difference}]\\
&=\mathsf{dissipation}[\mathsf{velocity}]
 +\mathsf{dissipation}[\mathsf{difference}]\\
&\geq\mathsf{dissipation}[\mathsf{velocity}].
\end{aligned}
\tag{3}
$$

Thus the Stokes solution minimizes dissipation over the specified fixed-flow class. Equivalently one can minimize half this functional; that convention makes the constraint multiplier equal to the physical pressure drop. Equation (3) establishes the comparison without relying on a multiplier convention.

## What adding solid does

Insert a stationary baffle inside the original cell, keeping the periodic cuts, fluid properties and the remaining walls unchanged. Impose zero velocity on the new solid surface. Extend any admissible velocity in the reduced gas region by zero throughout the added solid.

Its zero trace at the new surface makes the extension an admissible $H^1$ field in the original domain. It remains divergence-free in the weak sense and carries the same flow. The extension contributes no additional strain energy inside the solid. The baffle's admissible fields therefore form a subset of those available before insertion. Minimizing over a smaller set gives

$$
\boxed{
\mathsf{minimum\ dissipation}_{\mathsf{with\ baffle}}
\geq
\mathsf{minimum\ dissipation}_{\mathsf{without\ baffle}}
\quad\text{at the same volume flow.}
}
\tag{4}
$$

Because this Stokes problem is linear, the minimizing velocity scales with the prescribed flow, and dissipation scales with its square. Define the hydraulic resistance by

$$
\mathsf{minimum\ dissipation}
=\mathsf{resistance}\,\mathsf{volume\ flow}^{2}.
$$

Combining this definition with (2) yields

$$
\mathsf{pressure\ drop}
=\mathsf{resistance}\,\mathsf{volume\ flow}.
$$

Hence the added baffle cannot increase flow at a fixed positive pressure drop in this model. Equality is possible in a degenerate comparison; the proof claims a non-strict inequality. If the baffle blocks every through-path, no nonzero fixed-flow field is admissible. Its minimum at nonzero flow is infinite, rather than the dissipation of a finite-resistance solution.

## Relation to the firebox question

The theorem isolates a mechanical cost of inserting a no-slip surface. A stationary baffle supplies no power. Its possible benefits arise elsewhere: changing reactant contact, residence distributions, heat exchange, or the resulting buoyancy. The [transport calculation](transport-and-discretization.md) provides an exact example of how deformation can improve molecular mixing; the [reacting-flow problem](reacting-flow.md) retains the thermal and chemical changes that can alter the available driving pressure.

A hot stove generally has inertia, variable density and viscosity, heat release, open reservoirs, and changing fuel conditions. Adding a baffle can change those quantities. The nesting argument above does not prove a resistance or performance ordering for that coupled problem. It gives a verified limiting comparison and makes explicit which extra effects would have to justify an improvement.
