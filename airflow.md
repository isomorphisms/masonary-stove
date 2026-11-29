# Airflow, combustion air and draft

## Three distinct flows

1. Combustion air supplies oxygen and mixes with fuel gases.
2. Buoyancy and chimney pressure drive exhaust through the combustion and heat-exchange regions.
3. Room-air circulation distributes useful heat outside the gas-tight appliance.

An airwash or secondary-air inlet is not the same as a chimney damper. A radiator transferring heat to room air does not thereby supply combustion air.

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

## Physical interpretation (synthesis, not a claim of any one author)

Chimney draft arises from density differences integrated over height. Flow is determined by the available pressure difference against losses through the system; elbows, restrictions, deposits, entrance losses, wind and building pressure can matter. A hot riser does not guarantee that the whole exhaust system maintains negative pressure. A fast jet entrains surrounding fluid, but a single Bernoulli slogan is not a general calculation of a turbulent, heated chimney.

More air is not automatically better: too little oxygen/mixing may leave unburned gases; excess air can carry heat away and cool combustion. Faster gas flow can raise local convective heat transfer yet also increase the mass of exhaust and the energy it carries away. The relevant quantity is not merely gas speed but the combined reaction and heat-exchange system.

## Pyramidal firebox versus rocket riser (unverified comparison)

Two studies put numbers on different parts of this question. [Agenbroad, §6.1](sources/agenbroad-natural-convection.md) applies a separate loss coefficient and local velocity pressure to each restriction in a naturally drafted cookstove. [Senf, pp. 6–7 and 20](sources/senf-masonry-heater-air-tests.md) measured how much air full-sized masonry heaters actually drew, including retests with the same heater converted between overfire and underfire entry. Leakage around one heater meant that measuring its supply opening alone missed part of the incoming air.

For a drawing to follow alongside the equations, [Poelito pp. 7, 31–33 and 42](drawings/poelito/README.md) show the rising passage, the turn under the lid and the two lower exhaust pickups with their dimensions. In [Firespeaking's five-run heater, sheets 6–7](sources/firespeaking-5ro-planning.md), opening a bypass provides a second route to the chimney. A pressure balance must use the route open at the time of firing.

A broad-base pyramid leading into a chimney is a converging passage, not inherently a rocket stove. For steady flow, local mass conservation gives mass flow = density × flow area × mean velocity. A smaller area can increase local velocity at a given mass flow and density, but cannot establish a higher mass flow. A gradual transition may reduce separation losses relative to an abrupt contraction; a throat can also add resistance. The sign and magnitude of the net change remain unknown without geometry, firing rate and pressure measurements.

By contrast, an insulated hot riser changes the buoyancy term in the pressure balance. In the simple chimney approximation, driving pressure ≈ gravitational acceleration × height × (outside density − hot gas density). In a rocket heater with a descending leg, integrate density over the entire connected path rather than counting only riser height. A pyramid, a box with a tapered roof and an insulated riser are therefore distinct hypotheses, not a ranked set of measured designs. Winiarski's flow-area heuristic is a useful contrast; neither [source](sources/winiarski-rocket-principles.md) nor the [handbook](sources/aprovecho-cookstove-principles.md) compares these shapes experimentally.

## Open measurements

Record pressure relative to the room, air and exhaust flow, oxygen/CO and temperature at named locations and phases of the firing cycle. None of the reviewed notes establishes a complete measured draft envelope for any custom system. See [baffles](baffles.md), [efficiency](efficiency.md), [combustion](combustion.md) and [safety](safety.md).
