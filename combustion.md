# Combustion

Wood heating involves moisture evaporation, thermal decomposition of fuel, combustion of released gases, and oxidation of char. These phases overlap. Chemical energy released is distinct from useful heat delivered.

## Compare the sources

- [Winiarski](sources/winiarski-rocket-principles.md) identifies thermal insulation, metered fuel and air through the coals as complementary measures; the [Aprovecho handbook](sources/aprovecho-cookstove-principles.md) distinguishes intermittent feeding from batch firing.
- [Murray-Smith](sources/murray-smith-rocket.md) emphasizes enclosing the hot reaction and retaining volatile fuel gases rather than letting them escape. Historical and numerical claims remain unverified.
- [Elpel](sources/elpel-overview.md) describes a vigorous firing period followed by slow discharge of heat from masonry, contrasting it with prolonged smoldering.
- [Greenhill first build](sources/greenhill-al_UNeEeaQw.md) combines air staging, an internal baffle and preheated secondary air. [Rocket modifications](sources/greenhill-yi_7CBsXkoo.md) pursue improved mixing and higher temperature. [Insulated stove](sources/greenhill-pfWMZuctbXM.md) attempts to preserve combustion temperature while delivering heat elsewhere.
- [Suburban Biology](sources/suburban-full-build.md) assigns high-temperature combustion to an insulated rocket core; [Radical Gastronomy](sources/radical-no-barrel.md) also identifies high-temperature burning as central.
- [Double M Innovations](sources/double-m-heat-recovery.md) reports reducing and insulating the combustion region in an existing stove.
- [Penn State](sources/psu-efficient-stove.md) describes secondary-air, baffle and catalytic approaches; [EPA](sources/epa-practices.md) emphasizes suitable dry fuel and avoiding smoldering.
- [Greenhill fire-starting test](sources/greenhill-9QdCqXs7Kng.md) compares ignition arrangements using comparable fuel masses. A cleaner-looking startup in the accessible excerpt is not an emissions measurement.
- [Aprovecho design principles](sources/aprovecho-cookstove-principles.md) examines insulation, controlled feeding and air supply; [OMNI](sources/omni-woodstove-design-factors.md) explains why naming a chamber secondary does not establish that further oxidation occurs there.
- [Turns and Haworth](sources/turns-haworth-combustion.md) provides a textbook reading route through chemical kinetics, reacting flows, solid fuels and emissions. Only publisher contents were examined; no numerical threshold is adopted from the unread text.
- [Pundle et al.](sources/pundle-rocket-cookstove.md) model secondary air following the riser wall in one configuration. With a baffle it mixes farther into the gas stream. The models suggest a possible particulate benefit, which the reported baffle comparison did not measure.

## A coupled mathematical statement

[Reacting flow through a firebox and riser](reacting-flow.md) supplies the mass, momentum, species and energy equations, including fuel injection and pressure-driven air openings. [PeleLM](sources/pele-lm-low-mach-model.md) and the pinned [NIST mathematical guide](sources/nist-fds-mathematical-model-2013.md) provide the low-Mach and enthalpy conventions; [Cantera](sources/cantera-mixture-diffusion.md) supplies the reviewed mixture-diffusion convention.

Air is a mixture represented by its species fractions. Preheating changes its incoming enthalpy and density; at fixed composition it does not change its oxygen mass fraction. Its effect on reaction depends on both heat transfer and the resulting mass flow and species distribution. It is neither a universal chemical prerequisite nor a sufficient condition for burnout.

The derivation distinguishes formation-inclusive enthalpy from sensible enthalpy and proves how the chemical heating term moves between those conventions. It also derives the nonzero velocity divergence caused by heating and composition change. Setting that divergence to zero throughout a heated reacting chamber would impose an additional approximation.

The [exact shear example](transport-and-discretization.md) solves passive transport, not flame chemistry. A wood-gas prediction still needs a declared reaction mechanism, thermodynamic properties and fuel-release data; the existing theory does not supply a validated emissions result.

## Mechanism and limits

Temperature, oxygen supply, mixing and time in the reactive zone interact. Insulation and a firebox baffle may help sustain conditions for oxidation, while inappropriate air supply can quench combustion or leave fuel gases unburned. A downstream heat exchanger has a different job. A bright flame, high local temperature or clear-looking chimney exhaust is not proof that CO and particulate emissions are acceptably low.

Greenhill's design goal of 85–90% combustion efficiency is not a result. The claimed temperatures in the videos concern particular experimental locations, not a verified combustion energy balance. Use [efficiency](efficiency.md) for quantitative comparisons, [airflow](airflow.md) for flow and [fuels](fuels.md) for feedstock.

The same scrutiny applies to [Michigan's 2015 India report](sources/umich-india-stoves-2015.md), which infers complete combustion from colorless exhaust. Appearance does not establish the concentrations of unburned gases or particles. The [Aprovecho test report](sources/aprovecho-cookstove-tests.md) treats pollutant measurements as separate outcomes. See [testing](testing.md) for the distinction between a visible observation, a proposed explanation, and a demonstrated result.
