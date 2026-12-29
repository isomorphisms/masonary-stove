# Airflow, combustion air and draft

## Three distinct flows

1. Combustion air supplies oxygen and mixes with fuel gases.
2. Buoyancy and chimney pressure drive exhaust through the combustion and heat-exchange regions.
3. Room-air circulation distributes useful heat outside the gas-tight appliance.

An airwash or secondary-air inlet is not the same as a chimney damper. A radiator transferring heat to room air does not thereby supply combustion air.

## Geometric theory and solved comparisons

[Fluid geometry](fluid-geometry.md) derives mass transport, momentum flux, strain, vorticity production, and material circulation. Its exact rotating-cylinder solution has nonzero circulation and zero axial mass flow. This proves why rotational speed cannot be substituted for throughflow.

[Reacting flow](reacting-flow.md) retains thermal expansion and species transport and specifies pressure-driven openings. Its exact round-duct reduction derives the velocity field and the equality between driving work and viscous dissipation. At a fixed driving pressure gradient, reducing the radius decreases the flow in that model; at fixed flow it requires a larger gradient.

[Material transport](transport-and-discretization.md) solves a shear-and-diffusion problem using the flow map and its deformation metric. It distinguishes local vorticity from material stretching and from actual diffusion. These are analytical results for stated idealizations. A numerical solution for a complete stove geometry has not yet been produced.

## Sources compared

| Source | Mechanism discussed |
|---|---|
| [Winiarski](sources/winiarski-rocket-principles.md), [Aprovecho handbook, ch. 2–3](sources/aprovecho-cookstove-principles.md) | Insulated riser, controlled air supply, fuel-bed airflow and approximately equal passage areas as a starting point. |
| [Murray-Smith](sources/murray-smith-rocket.md) | Explains buoyant upward flow using the Argand-lamp analogy; discusses volatile gases in the enclosed hot region. |
| [Suburban Biology](sources/suburban-full-build.md) | Attributes circulation through the rocket heater to the hot insulated riser, cooler descending gas around it and the connected exhaust system. |
| [Elpel](sources/elpel-overview.md) | Advocates hot batch combustion and recognizes that an excessive exhaust path can impair cold startup. |
| [Greenhill original stove](sources/greenhill-al_UNeEeaQw.md) | Distinguishes lower ignition air, airwash and preheated secondary air. |
| [Greenhill bellows](sources/greenhill-fNLjG3oAdUM.md) | Demonstrates a forced jet entraining surrounding air; not a direct model of chimney draft. |
| [Greenhill rocket modifications](sources/greenhill-yi_7CBsXkoo.md) | Reports a hotter combustion region after adding secondary air; quantitative emissions not established. |
| [Greenhill insulated stove](sources/greenhill-pfWMZuctbXM.md), [coil comparison](sources/greenhill-eWg8jWfIEEU.md) | Distinguishes fast rocket exhaust from slower flow through a conventional-style insulated firebox; argues that the latter is easier to match to a compact exchanger. |
| [Penn State](sources/psu-efficient-stove.md), [EPA FAQ](sources/epa-creosote.md) | Discuss clean burning, adequate air and the risks associated with restricted flow and cool flues. |
| [DOE fluid flow](sources/doe-fluid-flow.md), [ASHRAE chimneys](sources/ashrae-chimney-systems.md) | Conservation, driving pressure and losses; distinguish actual mass flow from local gas speed and qualify steady-operation calculations. |
| [Michigan India field report](sources/umich-india-stoves-2015.md) | Changes chimney diameter, outlet height, chamber size and pot seals together; the reported result does not isolate one variable. |
| [Gilbert and Vanneste](sources/gilbert-vanneste-momentum-stress.md) | Geometric momentum and stress fluxes; strain rather than rigid rotation produces Newtonian deformation stress. |
| [NIST FDS equations](sources/nist-fds-mathematical-model-2013.md), [PeleLM](sources/pele-lm-low-mach-model.md) | Low-Mach reacting flow permits thermal expansion; pressure and energy must be coupled consistently. |
| [Pundle cookstove study](sources/pundle-rocket-cookstove.md) | Baseline cookstove air mass flow varied relatively little over about 2–5 kW. The model attributes it to offsetting changes in speed and density. |
| [Schumack rocket mass model](sources/schumack-rocket-mass-model.md) | Models the full route through the riser, descending passage, duct and chimney. Constricted transitions and a change to a shorter, uninsulated chimney reduce predicted mass flow. |

## Physical interpretation (synthesis, not a claim of any one author)

Chimney draft arises from density differences integrated over height. Flow is determined by the available pressure difference against losses through the system; elbows, restrictions, deposits, entrance losses, wind and building pressure can matter. A hot riser does not guarantee that the whole exhaust system maintains negative pressure. A fast jet entrains surrounding fluid, but a single Bernoulli slogan is not a general calculation of a turbulent, heated chimney.

More air is not automatically better: too little oxygen/mixing may leave unburned gases; excess air can carry heat away and cool combustion. Faster gas flow can raise local convective heat transfer yet also increase the mass of exhaust and the energy it carries away. The relevant quantity is not merely gas speed but the combined reaction and heat-exchange system.

## Relationships for checking an explanation

The following are engineering applications of [DOE's continuity and loss discussion](sources/doe-fluid-flow.md) and [ASHRAE's draft framework](sources/ashrae-chimney-systems.md), expressed with descriptive names. They are not fitted models of the video builds.

For a steady passage segment with no side inflow or mass exchange, and approximately uniform density across each section:

    mass flow rate = local gas density × passage area × mean velocity through the section

Here the mean is the cross-section average of the velocity component perpendicular to it, with direction retained for reverse flow. Swirling speed is not extra throughput.

Heating changes density. Equal passage areas can carry the same mass flow at different gas speeds. At fixed mass flow and density, narrowing a passage raises its local speed. In a stove the altered resistance also changes the resulting mass flow. The [Pundle prototype](sources/pundle-rocket-cookstove.md) illustrates that distinction: nearly flat measured air mass flow over the tested power range can coexist with increasing modeled bulk gas velocity.

For a vertical chimney approximated by mean densities:

    buoyant pressure ≈ gravitational acceleration × vertical height
                       × (ambient-air density − mean flue-gas density)

For an individual duct segment or fitting, with compatible local velocity and density:

    wall-friction pressure loss ≈ Darcy friction factor × (length / hydraulic diameter)
                                  × gas density × mean gas speed² / 2
    fitting pressure loss ≈ loss coefficient × gas density × mean gas speed² / 2

Actual coefficients depend on the flow and geometry. Account for the whole path and its changing temperature; a riser and descending leg need their separate density contributions. Wind and inlet/outlet pressures also enter. Cold startup is a different condition from an established hot flow. These relationships alone select neither a chimney diameter nor a baffle arrangement.

For the loss estimates, use the bulk through-flow speed associated with the coefficient, not the speed of internal swirl. A bellows jet also has an external energy input that a passive chimney does not. See [engineering references](engineering-references.md) and [testing](testing.md).

## Pyramidal firebox versus rocket riser (unverified comparison)

Two studies put numbers on different parts of this question. [Agenbroad, §6.1](sources/agenbroad-natural-convection.md) applies a separate loss coefficient and local velocity pressure to each restriction in a naturally drafted cookstove. [Senf, pp. 6–7 and 20](sources/senf-masonry-heater-air-tests.md) measured how much air full-sized masonry heaters actually drew, including retests with the same heater converted between overfire and underfire entry. Leakage around one heater meant that measuring its supply opening alone missed part of the incoming air.

For a drawing to follow alongside the equations, [Poelito pp. 7, 31–33 and 42](drawings/poelito/README.md) show the rising passage, the turn under the lid and the two lower exhaust pickups with their dimensions. In [Firespeaking's five-run heater, sheets 6–7](sources/firespeaking-5ro-planning.md), opening a bypass provides a second route to the chimney. A pressure balance must use the route open at the time of firing.

A broad-base pyramid leading into a chimney is a converging passage, not inherently a rocket stove. For steady flow, local mass conservation gives mass flow = density × flow area × mean velocity. A smaller area can increase local velocity at a given mass flow and density, but cannot establish a higher mass flow. A gradual transition may reduce separation losses relative to an abrupt contraction; a throat can also add resistance. The sign and magnitude of the net change remain unknown without geometry, firing rate and pressure measurements.

An insulated hot riser changes the buoyancy contribution described above. In a rocket heater with a descending leg, assess the entire connected path rather than counting only the riser's height. A pyramid, a box with a tapered roof and an insulated riser remain distinct hypotheses, not a ranked set of measured designs. [Winiarski](sources/winiarski-rocket-principles.md) and the [Aprovecho handbook](sources/aprovecho-cookstove-principles.md) supply a flow-area heuristic; neither compares these shapes experimentally. Constant area is not a conservation law for heated gases.

The [Pundle cone-deck tests](sources/pundle-rocket-cookstove.md) examined a shape under a pot after the riser. They show that equal area has limits as an optimization rule for that heat sink. The tests leave the draft effect of an upstream firebox taper unresolved. [Schumack's study](sources/schumack-rocket-mass-model.md) gives a second boundary: a steady-flow solution with prescribed firepower can estimate losses, and actual firepower may fall when reduced airflow can no longer sustain the imposed burn.

## Open measurements

Record pressure relative to the room, air and exhaust flow, oxygen/CO and temperature at named locations and phases of the firing cycle. None of the reviewed notes establishes a complete measured draft envelope for any custom system. See [baffles](baffles.md), [efficiency](efficiency.md), [combustion](combustion.md) and [safety](safety.md).
