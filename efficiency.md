# Energy, efficiency, power and evidence

## Definitions used for comparisons

- Combustion efficiency: chemical energy released by combustion divided by the specified available fuel energy.
- Heat recovery: heat delivered to a named sink divided by the appropriate input energy, with boundaries stated.
- Useful system efficiency: useful energy delivered within a stated period divided by the stated fuel/system energy input.
- Power: energy per time. Peak power, mean firing power and mean heat delivered over a day are different.
- Thermal storage: energy retained and delivered later; avoid counting it twice as both stored and delivered energy.

Fuel heating values need a consistent higher/lower heating value convention and moisture basis. Unburned fuel and residual appliance heat must be handled explicitly.

## Source claims and evidence

[Elpel](sources/elpel-overview.md) describes high heat recovery and multi-day warmth; no independent test for his heater is included. [Suburban Biology](sources/suburban-full-build.md) distinguishes combustion from useful delivery and illustrates storage; the title's superlative is not a measured world ranking. [Murray-Smith](sources/murray-smith-rocket.md) explains storage without extra energy. [Greenhill insulated stove](sources/greenhill-pfWMZuctbXM.md) aims for better combustion, but its target is not a verified efficiency result. [Double M](sources/double-m-heat-recovery.md) reports interventions, not an energy balance.

## Worked comparison from Greenhill's published test

Source: [Wood-Fired Water Heater Test Results](sources/greenhill-water-test-1.md).

| Quantity | Conventional woodstove | Rocket stove |
|---|---:|---:|
| Water volume | 106 L | 106 L |
| Water temperature change | 52.78 C | 54.34 C |
| Duration | 95 min | 55 min |
| Energy into water (reported) | 23.36 MJ | 24.06 MJ |
| Input energy (author's stated denominator) | 70.98 MJ | 79.83 MJ |
| Calculated water-side recovery | 32.9% | 30.1% |
| Calculated mean water-side power | 4.10 kW | 7.29 kW |

    water heat = water mass × specific heat × temperature rise
    recovery fraction = water heat / stated input energy
    mean water power = water heat / elapsed time

The rocket result's printed decimal repeats the conventional ratio. The unrounded printed inputs, 24,064.87 kJ and 79,827.69 kJ, give 0.30146 (30.15%). The rocket setup delivered about 1.78 times the mean water-side power, with a smaller water-side fraction of stated input. Both results pertain to the experimental water load.

The denominator includes the author's estimate of gasoline used cutting fuel; some wood remained in the conventional test. Using a loaded-fuel denominator is not the same as using net consumed fuel. Neither room heat nor residual energy is included in the numerator.

## Later water-heating figures

| Evidence | What the figures support | Limits |
|---|---|---|
| [External coil tests](sources/greenhill-water-test-3.md) | Graphite reached 100°F in 64 minutes versus 83 for sand, 137 for the insulated coil and 152 for plain, using the reported endpoints. | Varying initial conditions and no replicate uncertainty. The figures' percentages describe water recovery. |
| [Insulated stove with internal coil](sources/greenhill-water-test-4.md) | The written barrel table gives 106 L from 59°F to 100°F in 22 minutes, about 7.66 kW mean water-side output. | A caption gives a different endpoint. Conflicting loaded weights and unknown fuel consumed by the endpoint leave the reported 31%+ unresolved. |
| [Mixed water-jacket boiler](sources/greenhill-boiler-test.md) | The table gives 106 L from 52°F to 100°F in 30 minutes, about 6.57 kW using the Fahrenheit readings. | The rounded Celsius readings produce about 6.66 kW. The boiler's water-side figure excludes direct room heat. |

Some cross-test charts compare time to 100°F from different starting temperatures. A later chart instead labels its times with a 59–100°F window. Keep each stated interval with its own figure and check comparable energy, fuel and time boundaries before interpreting a ranking.

## What would make evidence stronger

The added [eighteen-stove study](sources/aprovecho-cookstove-tests.md) measures fuel use, cooking time, emissions and kitchen exposure separately, with explicit limits on its particulate repetitions and transfer to field use. [Michigan's field reports](field-projects.md) supply fabrication and reported use, but not the missing quantitative results. Neither a reported deployment count nor a clear-looking exhaust establishes an efficiency percentage. See [testing](testing.md) for comparable boundaries and records.

Use a defined fuel batch with measured moisture, consistent input/output boundaries, calibrated sensors, emissions measurements and repeated full cycles including cooldown. Compare like endpoints, report unburned fuel and measurement uncertainty, and distinguish a numerical result from a promotional claim. No overall efficiency ranking for the heater families follows from the present collection.
