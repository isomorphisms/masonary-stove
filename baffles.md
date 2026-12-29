# Baffles and exhaust paths

A baffle can improve combustion, transfer heat downstream, or do both. These functions are not interchangeable.

## What the sources say

| Source | Location and purpose | Evidence |
|---|---|---|
| [Elpel overview](sources/elpel-overview.md), [DVD page](sources/elpel-fireplace-dvd.md) | Refractory exhaust passages redirect gas to heat the masonry; the original layout divides flow into horizontal branches. | Builder's description and publisher captions, no comparative instrumented trial. |
| [Greenhill first stove](sources/greenhill-al_UNeEeaQw.md) | Internal baffle retains products of the initial burn in the hot firebox; secondary air is admitted there. | Fabrication and combustion explanation in transcript excerpt. |
| [Greenhill radiator](sources/greenhill-as1jIeabK-U.md) | A separate metal heat exchanger changes the gas route through adjustable partitions; an inspection door is provided. | Prototype report, no verified complete performance data. |
| [Suburban Biology](sources/suburban-full-build.md) | Riser, descending passage and buried exhaust duct form successive heat-delivery regions. | Author's explanation and partial build transcript. |
| [stoveadvice](sources/stoveadvice-iron-core.md) | Proposes removing an existing firebox baffle and relying on the surrounding masonry chamber for downstream heat exchange. | Proposal, not a tested conversion. |
| [Penn State](sources/psu-efficient-stove.md) | A firebox baffle increases time in the hot region to support more complete combustion. | Engineering extension excerpt. |
| [Greenhill boiler](sources/greenhill-hoZTJnfipiE.md) | Describes baffling as one possible modern combustion feature in a water-jacketed appliance. | Introductory explanation, not a complete design. |
| [OMNI design-factor report](sources/omni-woodstove-design-factors.md) | Examines baffling, recirculation, gas routing and secondary combustion. | Historical review with a sparse database; explicitly lacks test data for its discussed multiple-baffle arrangement. |
| [DOE fluid flow](sources/doe-fluid-flow.md), [ASHRAE chimneys](sources/ashrae-chimney-systems.md) | Relate passage resistance and buoyancy to resulting flow. | Engineering methods; no prototype-specific coefficients or result established. |
| [Pundle et al.](sources/pundle-rocket-cookstove.md) | A riser baffle changes mixing and air distribution. A cone deck at the riser exit changes the flow under a pot. | Baffle simulations on a model calibrated and checked against a prototype. Three cone decks also tested. |
| [Schumack](sources/schumack-rocket-mass-model.md) | The transition from a riser into a descending passage can dominate flow losses when sufficiently restricted. | Numerical sensitivity study of a rocket mass heater. |

## Compare mechanisms

[Winiarski's tenth principle](sources/winiarski-rocket-principles.md) and the [Aprovecho handbook, ch. 3](sources/aprovecho-cookstove-principles.md) frame the exchanger as a draft/heat-transfer compromise. A baffle is not automatically useful just because it increases residence time: its placement, mixing, temperature and pressure loss determine its role.

The internal firebox baffle in Greenhill's first build concerns the conditions for chemical reaction; Elpel's refractory flue and Greenhill's external radiator primarily concern exchange of energy already released. A longer hot path may help burn volatiles, while a long cool path can instead create deposits and impede draft. Simply counting bends conflates these goals.

Elpel explicitly recognizes the cold-start limitation of a long exhaust path. The radiator's adjustable route addresses a related problem in another way, but the recovered material does not establish operating limits. The stoveadvice proposal is especially important as a contrast: it removes a component that Greenhill and Penn State assign a combustion function. The new downstream chamber is not evidence that this function has been preserved.

A baffle changes resistance, temperature distribution and mixing together. A longer drawn route does not establish how long combustible gases remain in a sufficiently hot, oxygenated region. [OMNI](sources/omni-woodstove-design-factors.md) discusses extra resistance and possible startup/loading bypasses with limited supporting evidence.

The [Pundle study](sources/pundle-rocket-cookstove.md) shows why the place of an obstruction matters. Both the riser baffle and the top cone deck reduced airflow in simulations. The modeled baffle with secondary air increased mixing and sent more heat into the stove walls, lowering pot efficiency. Three tested cone decks show that restricting flow at the pot end can increase pot efficiency in that appliance. This gives a concrete comparison of where the heat goes. The study did not measure baffle effects on emissions or test the same modifications on a space heater.

## What the geometric analysis establishes

The [formulation of fluid motion](fluid-geometry.md) gives a baffle a precise role: it changes the gas domain and the velocity, stress, thermal and species conditions on its boundary. A recirculating region must emerge from that boundary-value problem. A hand-drawn arrow does not determine its mass exchange with the rest of the chamber.

The [baffle dissipation proof](baffle-dissipation.md) gives an exact comparison in a constant-property, periodic Stokes duct. At fixed throughflow, adding a stationary no-slip baffle restricts the admissible velocity fields, so minimum viscous dissipation cannot decrease. The proof also establishes nonincrease of conductance at a fixed pressure drop. This is a limiting theorem, not an ordering of combustion performance in a hot inertial flow.

The [material-coordinate transport derivation](transport-and-discretization.md) gives the complementary mechanism: deformation changes the diffusion operator through the inverse Cauchy–Green tensor. Its exact shear solution develops a cubic-in-time contribution to scalar decay. Rigid rotation has no such strain effect. [Haller and Beron-Vera](sources/haller-beron-vera-material-vortices.md) further distinguish material coherence from an instantaneous rotating pattern; coherent retention is not automatically rapid exchange with incoming air.

Together these results identify what must be compared: pressure work, material exchange, diffusion, thermal history and reaction before exit. The [reacting-flow equations](reacting-flow.md) retain the couplings. No optimal baffle location follows without solving or measuring the actual configuration.

## Questions for comparison

For a geometry that can be examined directly, compare the [short-riser DSR2 and the straight Batch Box Rocket cores](drawings/batchrocket/README.md). In the DSR2 a second chamber sits over the firebox. The [Pundle cookstove study](sources/pundle-rocket-cookstove.md) poses a different question: how does a central obstruction inside the riser change the mixing of secondary air with combustion gases? Figures 6 and 7 report the simulation. Figure 5 compares whole-stove airflow with measurements.

[Caubel and colleagues, Figs. 1–3](sources/caubel-secondary-air-experiment.md) physically varied the secondary jets in a laboratory cookstove. A section locates the holes, a manifold controls the air supply, and downstream instruments measure the result. At the same 20 m/s jet speed, a higher air volume increased measured particulate emissions in the reported comparison. The [reading guide](flow-and-combustion-books.md) also points to an experiment that examined preheating.

- Which parts of each path remain hot enough to support combustion, and which are deliberately cooler?
- What is the heat-transfer area, gas resistance and effect on draft during startup and the main burn?
- How does the system permit inspection, cleaning and maintenance?
- What evidence supports the claimed gains independently of fuel, chimney and operator changes?

No source here establishes a universally safe path length or baffle count. Do not use these descriptions as construction dimensions. See [airflow](airflow.md), [combustion](combustion.md), [heat recovery](heat-recovery.md) and [safety](safety.md).
