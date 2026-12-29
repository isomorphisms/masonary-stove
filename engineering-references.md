# Engineering references for firebox questions

The collection now includes fluid mechanics, heat transfer, combustion, chimney design, and measured stove comparisons. They serve different purposes: a textbook supplies methods, a design report describes a particular implementation, and a test establishes results under stated conditions. The source notes record which material was actually inspected.

## Geometric derivations and exact results

The mathematical development now goes beyond bulk continuity and pressure-loss estimates. The following chapters contain original derivations, explicit assumptions and solved reductions:

| Chapter | Mathematical work | Scope |
|---|---|---|
| [Fluid geometry](fluid-geometry.md) | Mass and momentum forms; Lie transport; baroclinic vorticity; Kelvin circulation; Arnold and compressible Euler–Poincaré reduction | Includes an exact rotating-cylinder solution, not a solved reacting stove |
| [Reacting flow](reacting-flow.md) | Species and energy coupling; low-Mach divergence; pressure-driven boundaries; round-duct velocity and dissipation | Full governing system plus a declared laminar duct reduction |
| [Material transport and discretization](transport-and-discretization.md) | Pullback metric; transformed diffusion; exact shear solution; compatible operators and a discrete dissipation identity | Passive-scalar solution and numerical consistency criteria |
| [Baffle dissipation](baffle-dissipation.md) | Minimum-dissipation proof and domain-restriction comparison | Exact resistance ordering for a periodic Stokes problem |

The geometric foundations are [Arnold](sources/arnold-geometric-hydrodynamics.md), [Holm–Marsden–Ratiu](sources/holm-marsden-ratiu-euler-poincare.md) and [Gilbert–Vanneste](sources/gilbert-vanneste-momentum-stress.md). [Karrasch–Keller](sources/karrasch-keller-geometric-heat-flow.md) and [Haller–Beron-Vera](sources/haller-beron-vera-material-vortices.md) support the material-transport viewpoint. [Arnold–Falk–Winther](sources/arnold-falk-winther-feec.md) and [Pavlov and colleagues](sources/pavlov-structure-preserving-fluids.md) supply distinct compatible-discretization frameworks. The reacting-flow references are recorded separately in [SOURCES.md](SOURCES.md).

Geometry organizes the equations, their invariants and their numerical representation. It does not remove the need for gas-domain dimensions, constitutive laws, initial and boundary data, or a demonstrated solution.

## Textbooks and handbooks

| Reference | Useful starting sections | Access and review |
|---|---|---|
| [White and Xue, Fluid Mechanics, 9th edition](sources/white-xue-fluid-mechanics.md) | Chapters 2–6: pressure, control volumes, flow equations, similarity, and viscous duct flow; Appendix E: measurement uncertainty | Commercial textbook; publisher contents reviewed |
| [Çengel and Cimbala, Fluid Mechanics: Fundamentals and Applications, 5th edition](sources/cengel-cimbala-fluid-mechanics.md) | Chapters 3–8: pressure, flow description, Bernoulli/energy, momentum, similarity, internal flow | Commercial textbook; publisher contents reviewed; edition details refer to the linked Indian release |
| [Lienhard and Lienhard, A Heat Transfer Textbook, 6th edition](sources/lienhard-heat-transfer.md) | Chapters 2–3: resistance and exchangers; 5: heating over time; 7–8: convection; 10: radiation | Free author-provided PDF with selected sections reviewed in chapters 1, 4, 5, 6, 8 and 10 |
| [Turns and Haworth, An Introduction to Combustion, 4th edition](sources/turns-haworth-combustion.md) | Chapters 2, 4, 6–7: energy, kinetics, reacting flows; 14–15: solids and emissions | Commercial textbook; publisher contents reviewed |
| [DOE Fluid Flow](sources/doe-fluid-flow.md) | Printed module pp. 9–11: continuity; 22–25: Bernoulli and its restrictions; 31–36: losses; 37–39: natural circulation | Free official PDF; selected technical sections read |
| [DOE Heat Transfer](sources/doe-heat-transfer.md) | Printed module pp. 6–9: conduction; 18–20: convection; 26–29: radiation | Free official PDF; selected technical sections read |
| [ASHRAE, Chimney, Vent, and Fireplace Systems](sources/ashrae-chimney-systems.md) | Draft principles, startup, theoretical draft, flow losses, and gas velocity | Official online chapter; selected technical sections read |

White and Çengel are alternative general fluid-mechanics routes. Their listing here does not mean that a chimney calculation has been verified against both books. The Turns chapter map identifies further reading. The selected Lienhard sections now support the [workshop heat-delivery model](outdoor-heat-delivery.md).

## Apply the references to specific questions

| Question | Analysis required | Where the comparison lives |
|---|---|---|
| Does a taper or narrower passage improve flow? | Distinguish local speed from total mass flow; account for driving pressure, density, and losses | [Airflow](airflow.md) |
| Does another baffle improve combustion? | Identify hot reaction regions, mixing, pressure loss, cooling, and measured emissions | [Baffles](baffles.md), [combustion](combustion.md) |
| Does a taller or hotter chimney draw more? | Evaluate buoyancy and resistance over the actual path, including cold startup | [Airflow](airflow.md) |
| Does a heavier stove deliver more useful heat? | Separate stored energy, transfer rate, surface temperature, and the occupied interval | [Thermal mass](thermal-mass.md), [cast iron](cast-iron.md) |
| Does the heater warm an outdoor work area? | Define the receiving area, its view of the surface and the occupied interval | [Outdoor heat delivery](outdoor-heat-delivery.md) |
| Can steel or cast iron tolerate the local exposure? | Identify the actual metal temperature, hot spots and cycle history, then distinguish time-dependent oxidation from deformation or cracking | [Cast iron and steel](cast-iron.md), [materials](materials.md) |
| Does a clearer exhaust mean higher efficiency? | Measure pollutants and useful energy independently | [Efficiency](efficiency.md), [testing](testing.md) |

## Bridge between textbook methods and stove experiments

[Aprovecho's design principles](sources/aprovecho-cookstove-principles.md) discuss insulated combustion, fuel feeding, airflow, and passage sizing for cookstoves. Their constant-area guidance is a starting heuristic whose application must be checked. It is not a conservation law or an established optimum for every heater.

[OMNI's woodstove report](sources/omni-woodstove-design-factors.md) examines baffles and gas pathways while stating the limits of its historical database. [The eighteen-stove comparison](sources/aprovecho-cookstove-tests.md) separates cooking time, fuel consumption, emissions, and kitchen exposure. It also reports measurement failures; those limits belong beside its conclusions.

[Pundle and colleagues](sources/pundle-rocket-cookstove.md) couple gas-flow simulations with measured pot tests for selected geometries. [Schumack](sources/schumack-rocket-mass-model.md) couples draft, flow loss and transient storage in a mass-heater model. Use the first for a bounded cookstove geometry comparison and the second to formulate tests across the full exhaust path of a space heater.

[Michigan field projects](field-projects.md) add fabrication, local materials, user feedback, and reported deployment. Institutional affiliation does not substitute for geometry, measurements, or an appropriate comparison. For any future source, record the actual edition or prototype, the passages inspected, and what remains unverified before changing the topic conclusions.
