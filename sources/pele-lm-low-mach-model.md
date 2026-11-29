# PeleLM — low-Mach reacting flow

Title: The PeleLM Model.

Author: PeleLM development team.

Exact version inspected: official documentation labeled 2018.10. This records the displayed documentation version, not a newly tested software release.

Verified URL: https://amrex-combustion.github.io/PeleLM/manual/html/Model.html

Read sections: “The low Mach number flow equations”; “Data centering, A–D–R, and the projections.”

The formulation separates thermodynamic pressure from the perturbational pressure driving motion. Its ideal-gas constraint produces generally nonzero velocity divergence through heating and changes in composition. Mixture enthalpy includes species formation enthalpies, so the total enthalpy balance has no separately added chemical heating source. Species diffusion must sum to zero in the mass-averaged frame. The projection step enforces a thermodynamic divergence constraint through a variable-density elliptic operator. The firebox derivation uses mass production per volume; any molar production data requires species molar-mass conversion. Reading this formulation does not validate any specific firebox solution.
