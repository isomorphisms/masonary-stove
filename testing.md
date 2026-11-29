# Measurements and comparisons

The engineering question should determine the measurement. A changed flame, a higher local temperature, less visible smoke, and faster water heating describe different outcomes. None alone establishes overall efficiency.

## Match the evidence to the claim

| Claim | Evidence needed for that claim | Common ambiguity |
|---|---|---|
| Better draft or more flow | Pressure at named locations and flow estimates with their method, density, temperature, and uncertainty | Faster gas through one restriction can coexist with lower total throughput |
| More complete combustion | Defined fuel input and measurements of unburned products, including relevant gases, particles, and residual fuel | Flame appearance or exhaust color does not measure the missing chemical energy |
| Better heat delivery | Energy reaching a defined receiving body or area over a stated interval | Hotter exhaust may represent heat escaping the intended target |
| Better fuel economy | Repeated equivalent tasks, net fuel consumed, fuel moisture, and consistent energy conventions | Faster completion and lower fuel consumption are different outcomes |
| Reduced indoor exposure | Pollutant concentration at specified locations with ventilation and sampling conditions | Moving exhaust outside can reduce exposure without reducing total emissions |
| Successful field use | Installation records, user feedback, continued use, repairs, and relevant performance records | A prototype, a construction visit, and sustained operation are different results |

The pressure/flow distinction follows [DOE fluid mechanics](sources/doe-fluid-flow.md) and [ASHRAE](sources/ashrae-chimney-systems.md). The heat-delivery distinction follows [DOE heat transfer](sources/doe-heat-transfer.md). The [Aprovecho comparison](sources/aprovecho-cookstove-tests.md) provides an actual example of measuring task performance, total emissions, and kitchen exposure separately.

## What the available studies actually support

The eighteen-stove study used controlled cooking tasks and deliberately tended fuel. It disclosed that two of three emissions-hood repetitions lacked usable particulate data. Those results cannot be presented as three valid particulate repetitions or assumed to describe household operation.

[OMNI](sources/omni-woodstove-design-factors.md) warns that operating and measurement differences complicate geometric comparisons. [Michigan's India report](sources/umich-india-stoves-2015.md) changes several features together and leaves its last prototype untested by the visiting team. Neither justifies assigning an observed outcome to a single baffle, diameter, or outlet position.

## Mathematical verification and a physical prediction

The [geometric derivations](fluid-geometry.md), [round-duct solution](reacting-flow.md), [shear solution](transport-and-discretization.md) and [baffle comparison theorem](baffle-dissipation.md) make different claims from a stove experiment. Their calculations check the governing identities, stated boundary assumptions, limiting cases and mechanical or scalar budgets.

| Result | What establishes it | Present status |
|---|---|---|
| Exact reduced flow or transport solution | Defined domain and data; substitution into the equations; boundary and integral checks | Rotation, round duct and shear calculations supplied |
| Variational comparison | Declared admissible space and proof of the inequality | Stationary-baffle result supplied for periodic Stokes flow |
| Numerical flow for a particular stove | Implemented geometry and closures; converged spatial and temporal resolution; mass, species, momentum and energy budgets | Not performed |
| Credible physical performance prediction | Agreement with appropriate measurements and uncertainty in inputs and models | Not established by the analytical examples |

A conservative calculation can still mix species through numerical diffusion. Check that contribution before interpreting a blurred concentration field as physical mixing. The [transport chapter](transport-and-discretization.md) provides a compatible diffusion-energy identity while keeping its limits separate from a full reacting-flow solver.

## Record for a future comparison

Record the exact geometry and materials, inlet settings, fuel species and moisture basis, loaded and residual fuel, ignition method, ambient temperature and wind, and the receiving load. State sensor locations, calibration, timing, units, uncertainty, and missing samples. Distinguish cold start, steady burning, refueling, and cooldown; a steady-flow calculation does not establish startup behavior.

When the aim is to identify one feature's effect, hold the other important conditions comparable and document departures. Repeat measurements sufficiently to show variation, and retain unfavorable outcomes. Separate direct observations from the proposed mechanism and from calculations using assumed inputs.

This document specifies evidence questions. No new physical test, emissions measurement, or prototype acceptance has been performed for this addition. The analytical flow examples are distinct from the separately scoped [Greenhill water-heating comparison](efficiency.md).
