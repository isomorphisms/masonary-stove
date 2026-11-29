# Thermodynamics, Heat Transfer, and Fluid Flow: Heat Transfer

- Creator: US Department of Energy
- Source: https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1012-92_VOL2.pdf
- Format: fundamentals handbook; DOE-HDBK-1012/2-92; volume 2
- Publication: June 1992
- Access: free official PDF; approved for public release
- Review scope: selected-sections
- Topics: heat-recovery, materials, cast-iron, earthen, efficiency

## Contents and claims

Reviewed explanatory text on conduction and thermal resistance, convection, and radiation: printed module pages 6–9, 18–20, and 26–29. Conduction depends on material properties, dimensions, and temperature differences. Convection depends on fluid properties and the flow situation, so one heat-transfer coefficient cannot be carried unchanged between different geometries and operating conditions. Radiation depends on absolute temperature, surface emissivity, and the spatial relationship between exchanging surfaces.

For a firebox, these sections identify separate paths through walls, into moving air, and toward nearby surfaces. This is a framework for examining useful heat delivery, not a measurement of any stove. A hot exhaust or wall temperature alone does not specify all the required quantities.

## Evidence and limits

Explanatory text was reviewed; most diagrams and examples were not independently checked. The handbook is archived operator-training material, not an installation standard. Material choices, coefficients, geometry, and operating temperatures need separate verification before a calculation for a particular heater.

## Confirmed numerical error in the radiation example

Rendered printed pp. 27–28 were checked separately. Page 28 prints a Stefan–Boltzmann coefficient of 0.174 Btu/(h·ft²·°R⁴), omitting the small power-of-ten factor, and a result of 4.29 × 10¹⁴ Btu/h. Preserve these as the source's values, not usable results.

Using the [NIST constant](nist-radiation-constant.md), converted to approximately 1.712295405 × 10⁻⁹ Btu/(h·ft²·°R⁴), and retaining the example's rounded inputs:

    radiation power = 0.31 × radiation constant × 225 ft²
                      × [(2460 °R)⁴ − (1060 °R)⁴]
                    ≈ 4.22 × 10⁶ Btu/h

Restoring only a 10⁻⁸ multiplier to the printed 0.174 instead gives approximately 4.29 × 10⁶ Btu/h. These are separate recalculations; they do not validate the assumed configuration factor or describe a stove in this collection.

## Download

[Original DOE PDF](../books/doe-heat-transfer.pdf). The title page carries Distribution Statement A permitting unlimited distribution. The file is the complete, unmodified volume.

SHA-256 `1261936f3985477e85c694f27dd8ffd56ca95130e44f3f1bbc64d30de540e2b2`
