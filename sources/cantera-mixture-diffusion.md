# Cantera — consistent mixture diffusion

Title: Governing Equations for One-dimensional Flow.

Author: Cantera development team.

Exact version inspected: Cantera 3.1.0 documentation, versioned 3.1 URL.

Verified URL: https://www.cantera.org/3.1/reference/onedim/governing-equations.html

Read sections: “Axisymmetric Stagnation Flow”; “Diffusive Fluxes”; inlet-boundary description.

The mixture-averaged diffusion formulation first computes species fluxes from mole-fraction gradients, then subtracts each species' mass fraction times the summed provisional flux. This correction enforces zero summed diffusive mass flux, which uncorrected mixture-averaged fluxes need not satisfy. The page separately describes multicomponent diffusion and an optional Soret contribution. It distinguishes species molar-production rates from the mass-production rates obtained by multiplying by molar mass. Its reduced flame model supplies a reference for transport conventions; neither that one-dimensional geometry nor its boundary conditions constitute a solution for a stove and riser.
