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

The [NBS instrumented room studies](sources/nbs-wood-appliance-fire-tests.md) measured the stove, flue, walls and floor at distinct locations. A test of internal temperature alone leaves nearby combustible exposure unanswered. [ASTM E2817](sources/astm-e2817.md) distinguishes particulate mass per dry fuel mass, per combustion hour and per full heating-cycle hour. Comparing an intermittent masonry heater against a continuously fired stove requires matching the denominator and accounting for firing intervals.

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

Use one record per run or specimen and retain the underlying time series, photos and observations.

| Group | Record |
|---|---|
| Identity and comparison | Run ID, configuration revision, drawing or photo references, comparison run and single intended change. Record geometry, material product or specimen IDs and any departures. |
| Fuel and receiving load | Fuel species, batch, initial and residual masses, measured moisture with dry or wet basis, appliance controls and their positions, and the identity and initial condition of the heat receiver. |
| Surroundings and phases | Ambient temperature, wind and relevant building pressures or exhaust conditions. Timestamp cold start, sustained burn, reload, low fire or burnout, and cooldown. |
| Temperature and flow | Map every sensor to a location and measured quantity. Distinguish gas, metal, refractory, mass surface, adjacent combustible, and occupied-air readings. For pressure record both reference points and sign convention. |
| Additional evidence | Distinguish flue CO, ambient CO and particulate results. Record inspection observations, including any leakage, soot, cracking, scaling, warping or blockage, with location and pre- and post-run condition. |
| Data quality | Record method, units, calibration or checks, precision, timebase, missing readings, deviations and the reason for any aborted run. Keep raw data and calculations traceable to their inputs. |

This document specifies evidence questions. No new physical test, emissions measurement, or prototype acceptance has been performed for this addition. The analytical flow examples are distinct from the separately scoped [Greenhill water-heating comparison](efficiency.md).

When the aim is to identify one feature's effect, keep other important conditions comparable and document departures. Report the number of repetitions and variability. Retain unfavorable outcomes and distinguish measurements from mechanisms and calculations. State whether a value is measured, estimated, below the detection limit, or missing.

The [Greenhill water-heating analysis](efficiency.md) reconstructs a published experiment. The [outdoor workshop comparison](outdoor-heat-delivery.md) is a numerical example with proposed depth temperatures, wind, moisture and work-position radiation measurements. This record has no new physical test results. Site firing and occupied-space operation require the separate [installation review](safety.md).
