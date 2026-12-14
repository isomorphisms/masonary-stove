# Masonry stoves, combustion and heat recovery

A growing comparative study of wood-fired heating: how to burn fuel cleanly, where to transfer the resulting heat, what to store it in, and how the different architectures behave over a firing cycle.

The [firebox drawing index](drawings/README.md) opens the editable models, dimensioned plans and measured architectural drawings. The [engineering reading guide](flow-and-combustion-books.md) pairs each drawing question with a book chapter or experiment.

The collection covers 102 distinct source records. [SOURCES.md](SOURCES.md) lists each source, the material examined and a link to its notes. The analytical models have limited scope. No complete design has been independently tested here.

**Browse the [YouTube video summaries](sources/video-coverage.md).** Each entry links to its source note and states how much of the video has been reviewed.

**For the mathematics, start with [fluid geometry](fluid-geometry.md), then [reacting flow](reacting-flow.md), [material transport](transport-and-discretization.md), and the [baffle comparison theorem](baffle-dissipation.md).** These contain derivations and solved examples as well as references.

## The central distinction: burning, recovering, and delivering heat

The sources repeatedly separate three functions that a conventional stove combines in one enclosure:

1. Release chemical energy in a combustion region. Temperature, oxygen, mixing and residence time matter.
2. Transfer thermal energy from the hot gases into a useful receiving body without compromising combustion or exhaust.
3. Deliver heat to a room or another load, either immediately or from storage.

Elpel's refractory masonry fireplace integrates these functions into a massive structure. Suburban Biology's rocket mass heater gives the functions distinct regions: a hot insulated core, a metal surface and an earthen storage bench. Greenhill Forge goes further in separating an insulated metal firebox from downstream exchange equipment. Murray-Smith stresses that storing heat does not create more energy.

This is the main common ground. It does not mean the designs are equivalent, or that the best combustion chamber is necessarily the best room heater.

See [combustion](combustion.md), [heat recovery](heat-recovery.md) and [thermal mass](thermal-mass.md).

## What differs between the systems

| Architecture | Strength or objective described in the sources | Main unresolved comparison |
|---|---|---|
| Elpel's masonry fireplace | Integrated refractory passages and long-duration release from brick and stone | Cold-start draft, size, charging time, verified total efficiency |
| Suburban Biology's rocket mass heater | Hot insulated core, earlier metal-surface heat and delayed earthen-bench heat | Draft across the complete path, long-term material behavior, actual emissions and fuel-to-room balance |
| Radical Gastronomy's barrel-less design | Thermal storage without the conventional barrel | Exact Walker design, materials and heat-delivery profile not yet recovered |
| Greenhill's insulated stove and radiator | Reduce firebox heat loss; separate adjustable heat exchange and use the output for different loads | Whether the prototype improves measured combustion and total useful efficiency, while maintaining safe draft |
| stoveadvice's reclaimed iron core | Avoid fabricating a new firebox; combine a used appliance with a masonry chamber | Unverified proposed alterations, material compatibility, seals, clearances and listing implications |
| Double M's retrofit | Combine insulation, flue heat recovery and storage | No comparable quantitative validation of the individual interventions |
| Greenhill's boiler | Deliver some heat directly and some through water to a floor | Heat balance, distribution, failure protection and complete installation validation |

The differences concern heat-delivery timing, fabrication, temperature-rated materials, maintenance and the load being heated. A slowly warmed room is not the same engineering problem as a brief workshop visit, sustained house heating or heating a tank of water. See [cast iron](cast-iron.md), [materials](materials.md), [earthen materials](earthen.md) and [water heating](water.md).

## Baffles and airflow

Elpel's exhaust passages and Greenhill's separate radiator are primarily heat exchangers; Greenhill's internal firebox baffle and secondary-air supply are intended to support more complete combustion. The stoveadvice proposal to remove an original stove baffle is therefore not merely another version of the same heat-exchange geometry.

A hot combustion region and a cooler downstream region can be beneficial in their respective roles, but they remain connected through the pressure and temperature conditions of the gas path. Extra bends, longer paths and greater cooling do not automatically improve a system. The available draft must overcome flow resistance, including during cold startup; deposit formation and cleaning access matter. The present sources establish neither a universal minimum exhaust temperature nor an optimal baffle count.

[Winiarski's rocket-stove principles](sources/winiarski-rocket-principles.md) and the [Aprovecho handbook](sources/aprovecho-cookstove-principles.md) explicitly distinguish preserving combustion temperature from downstream heat delivery. Their flow-area heuristic provides a counterpoint to a contracting pyramidal firebox: a contraction can accelerate local flow without increasing total draft. The insulated riser and taper address different mechanisms; no reviewed source ranks these firebox geometries experimentally.

See [baffles](baffles.md), [airflow](airflow.md) and [safety](safety.md).

## Differential geometry and actual analytical results

The mathematical treatment distinguishes mass flux through a surface, circulation around a material loop, deformation of parcels, and diffusion of concentration differences. [Fluid geometry](fluid-geometry.md) derives their different geometric objects and evolution laws, including viscous stress, baroclinic vorticity production, Kelvin circulation, and ideal-fluid configuration-space dynamics. A bent duct has curved boundaries within flat physical space; the configuration-space metric and the material deformation metric have separate roles.

Four explicit results make those distinctions testable:

- **Rigid rotation:** an exact velocity and pressure field has nonzero vorticity and circulation, zero axial throughput, and zero strain. With isotropic diffusion and compatible rotationally invariant boundaries, rotation does not accelerate homogenization.
- **Round riser:** a declared laminar duct reduction gives the axial velocity profile and verifies that pressure-and-buoyancy work equals viscous dissipation.
- **Shear and diffusion:** pulling transport into material coordinates produces the inverse Cauchy–Green tensor in the diffusion operator. An exact sinusoidal solution derives enhanced decay from shear; its amplitude remains unchanged if molecular diffusion is removed.
- **Added baffle:** a variational proof establishes that inserting stationary no-slip solid cannot lower minimum dissipation at fixed throughflow in a periodic Stokes duct. It does not rank reacting stoves whose heat release and buoyancy also change.

[Reacting flow](reacting-flow.md) supplies the species and energy coupling, thermal-expansion constraint, fuel interface and pressure-driven air boundaries. [Compatible discretization](transport-and-discretization.md) derives a discrete diffusion-energy identity and identifies the additional requirements for computing the coupled problem. The geometry chapters use selected primary passages recorded in their source notes; the elementary handbook formulas remain useful reductions.

No numerical solution of a complete turbulent, reacting stove has been produced. The analytical examples establish mechanisms and verification cases; a particular flow prediction requires the actual gas domain, operating data, constitutive and reaction models, and a converged calculation. [Testing](testing.md) separates those claims from physical performance evidence.

## Engineering basis for the comparisons

The reviewed [DOE fluid-flow sections](sources/doe-fluid-flow.md) and [ASHRAE chimney chapter](sources/ashrae-chimney-systems.md) connect the builders' explanations to conservation, buoyancy and pressure losses. Local acceleration through a narrowing does not establish increased mass flow through the stove. Changing a baffle or exchanger changes resistance and gas temperature as well as the intended mixing or heat transfer. Cold startup requires separate attention from established hot flow.

[DOE heat transfer](sources/doe-heat-transfer.md) also clarifies the receiving load. Heat reaching a pot, heat retained in masonry, and radiation reaching an outdoor work position are different useful outputs. More energy stored after an occupied period does not necessarily improve heating during that period. The existing bench and immediate-radiation sources can be compared on those terms without assuming a measured outdoor performance result.

[Engineering references](engineering-references.md) maps these questions to White and Xue, Çengel and Cimbala, Lienhard and Lienhard, and Turns and Haworth. The review covers selected technical sections of Lienhard and Lienhard and publisher material for the other three books. The separately read handbooks and stove reports support the current physical synthesis. The linked Greenhill video remains a partial-caption review; no complete audiovisual critique is claimed.

[Firespeaking’s five-run heater](sources/firespeaking-5ro-planning.md) can be read in both section and plan to see how the bypass changes the exhaust path. [Senf’s tests on five masonry heaters](sources/senf-masonry-heater-air-tests.md) show how inlet position and leakage affect the air drawn through a real installation. [Schumack’s heater model](sources/schumack-rocket-mass-model.md) ties riser and barrel clearances to the available draft and the heat left for the downstream bench.

## What mass actually does

Thermal storage changes when heat becomes available. To first order, stored sensible energy is proportional to mass, specific heat and temperature rise. Real heaters have nonuniform temperatures and finite heat-transfer rates. The resulting surface temperatures and cooling curve determine useful delivery.

Elpel reports prolonged heat release from his masonry fireplace; stoveadvice emphasizes the slow response of a cold high-mass heater. Suburban Biology illustrates the distinction between rapid metal-surface heating and delayed release. These observations are consistent with the underlying storage principle, but do not provide interchangeable time constants.

The [Wisners' builder's guide](sources/wisner-rmh-guide.md) adds an explicit use for horizontal mass: direct-contact heating of seated occupants, alongside quicker radiation from a metal bell. An outdoor heater can combine immediate radiation with thermal storage without requiring a bench; heated seating is merely one possible use. Reclaimed mineral material can be considered for the storage body, subject to suitability, drainage, structural support, durable gas containment and safe seating temperatures. No outdoor performance or safe site-specific construction is established.

The distinction between insulation and mass is critical. An insulating layer preserves the hot reaction zone; a storage body must receive energy and release it usefully. Ordinary earth or brick is not automatically a refractory, insulation, structural or gas-containment material. Material roles and actual temperature exposure must be considered separately.

See [thermal mass](thermal-mass.md), [earthen](earthen.md) and [materials](materials.md).

## What is quantitatively supported

The worked numerical comparison in this collection uses Greenhill's published test of two water heaters:

| Experimental setup | Mean heat delivered to water | Fraction of stated input energy delivered to water |
|---|---:|---:|
| Conventional woodstove | 4.10 kW | 32.9% |
| Rocket stove | 7.29 kW | 30.15% |

The rocket arrangement heated the water faster without delivering a larger fraction of the stated input energy to it. The denominator includes estimated fuel-preparation energy and does not consistently represent consumed wood; useful heat delivered elsewhere is excluded. The author's rocket-stove calculation also repeats an incorrect decimal, which is corrected separately using the stated numerator and denominator.

This result is not a ranking of rocket and conventional stoves as space heaters. It illustrates why instantaneous power, fraction of fuel energy recovered, and heat delivered to a particular sink must be distinguished.

The later coil tests and boiler experiments extend the comparison, but some numerical results are only in figures, and the later coil transcript and written test page disagree about fuel mass. The efficiency assertions in Elpel's account, Suburban Biology's title and Greenhill's design goals are not equivalent to measured system efficiencies. See [efficiency](efficiency.md) for source conditions, arithmetic, discrepancies and measurement requirements.

The added [eighteen-stove laboratory report](sources/aprovecho-cookstove-tests.md) separates cooking time, fuel consumption, total emissions and kitchen exposure. Its controlled fuel and limited usable particulate repetitions constrain interpretation; its individual result charts have not been checked here. [OMNI's historical review](sources/omni-woodstove-design-factors.md) adds gas-path and baffle analysis while explicitly acknowledging sparse design evidence. These sources broaden the comparison without establishing an overall ranking of the heater families. The [DOE heat-transfer note](sources/doe-heat-transfer.md) also records a confirmed printed exponent error and a separate recalculation.

## Michigan projects intended for field use

[Sa' Nima' Collaborative](sources/umich-sanima-guatemala.md), a University of Michigan BLUElab team, works with CasaSito and families in San Cristóbal Verapaz, Guatemala on ventilated wood stoves. The [team's project page](sources/umich-sanima-current-projects.md) reports twelve stoves built and in use. These accounts establish reported implementation; the reviewed pages do not supply quantified fuel savings or emissions results.

[BLUElab India's 2015 report](sources/umich-india-stoves-2015.md) provides a more detailed design-iteration record from Dolatpura, India. It records simultaneous geometry changes, an unsupported inference from colorless exhaust, and a final prototype not tested by the visiting team. Its [2016 follow-up](sources/umich-india-stoves-2016.md) mentions measurements without publishing the values. The same distinction between observations and demonstrated performance therefore applies to institutional reports and independent builders.

[Field projects](field-projects.md) keeps the countries and evidence boundaries explicit and includes Woven Wind's earlier Guatemala turbine work. These sources identify BLUElab; a particular ME450 course affiliation has not been established. [Testing](testing.md) sets out what would support claims about flow, combustion, useful output and sustained field use.

## Open questions

The collection has not resolved:

- Comparative emissions and complete fuel-to-useful-heat energy balances, including the cooldown period.
- How draft, heat exchange and combustion interact across a full firing cycle.
- A coupled flow solution for specified internal geometry and operating conditions, beyond the analytical reductions now supplied.
- Long-term integrity, maintenance, thermal cycling and the behavior of specific earthen and refractory materials.
- Trade-offs among immediate heating, stored heating and heat delivered through water.
- Full access to the Elpel book and DVD, complete video transcripts and visual evidence, and unextracted experimental figures.
- Full-text review of the four engineering textbooks, prototype-specific coefficients, and public design and measurement records for the Michigan stove projects.
- Applicable installation requirements, appliance ratings, and safety validation, especially for altered stoves and solid-fuel water systems.

The source notes distinguish measured results, author explanations, proposed designs, anecdotes and inaccessible material. This is a research collation, not a validated construction specification. See [safety](safety.md) and [fuels](fuels.md).

## Documents

| Topic | Comparison |
|---|---|
| [Engineering references](engineering-references.md) | Textbook reading routes, open handbooks, and the questions each can address |
| [Fluid geometry](fluid-geometry.md) | Differential forms, geometric momentum, vorticity, Euler–Poincaré reduction and exact rotation |
| [Reacting flow](reacting-flow.md) | Coupled equations, low-Mach expansion, air and fuel boundaries, and exact duct flow |
| [Material transport and discretization](transport-and-discretization.md) | Deformation metric, solved shear mixing, compatible operators and discrete dissipation |
| [Baffle dissipation](baffle-dissipation.md) | Variational proof of the mechanical cost of adding stationary no-slip solid |
| [Field projects](field-projects.md) | Michigan's Guatemala and India work, reported implementation, and missing measurements |
| [Testing](testing.md) | Comparable conditions, uncertainty, observations and performance claims |
| [Baffles](baffles.md) | Firebox residence time versus downstream heat exchange |
| [Airflow](airflow.md) | Air supply, entrainment, buoyancy, chimney pressure and flow resistance |
| [Earthen materials](earthen.md) | Storage, insulation and distinct material roles |
| [Cast iron](cast-iron.md) | Reclaimed cores, fabricated steel, repairs and thermal movement |
| [Combustion](combustion.md) | Burning volatiles, air staging and insulation |
| [Thermal mass](thermal-mass.md) | Heat capacity, charging and timing |
| [Heat recovery](heat-recovery.md) | Gas-to-room, gas-to-mass and gas-to-water exchange |
| [Efficiency](efficiency.md) | Definitions, measurements, calculations and conflicting figures |
| [Materials](materials.md) | Refractories, insulation, facing, metal and containment |
| [Fuels](fuels.md) | Moisture, ignition, fuel form and feeding |
| [Water](water.md) | Experimental exchangers, boilers and hydronic loads |
| [Safety](safety.md) | Hazards and unresolved validation |

[SOURCES.md](SOURCES.md) is the readable bibliography; [sources/index.tsv](sources/index.tsv) is the authoritative source registry. [Video summary coverage](sources/video-coverage.md) links to the individual video notes and records review limits. The [Greenhill playlist inventory](playlists/greenhill-forge-woodstoves-etc.tsv) retains all 22 entries in playlist order.

[AGENTS.md](AGENTS.md) establishes the repeatable process: add and review sources, write individual summaries, revise topic comparisons, check evidence and links, and only then revise this README. Future sources may change these conclusions; preserve disagreements and explain revisions.
