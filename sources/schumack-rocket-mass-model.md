# A computational model for a rocket mass heater

- Creator: Mark Schumack, Mechanical Engineering, University of Detroit Mercy
- Source: https://doi.org/10.1016/j.applthermaleng.2015.10.035
- Publication: *Applied Thermal Engineering* 93 (January 2016), pp. 763–778
- Format: journal article
- Review scope: publisher abstract and §§2–4 through the [author-posted article text](https://www.researchgate.net/publication/284013903_A_computational_model_for_a_rocket_mass_heater). Equations and plots were examined through extracted text and captions, without computational replication.

## Model and results

The modeled heater combines an insulated J-tube, an exposed steel barrel around the riser, a horizontal duct through cob and an exit chimney. The model treats gas flow as steady over each step of a transient conduction calculation. It uses one-dimensional compressible flow, wall-friction and fitting losses, plus axial and radial heat conduction in a cylindrical approximation to the cob. Combustion heat is a prescribed point source. It treats the J-tube as adiabatic and omits heat conduction from the bench to the ground.

For the study geometry, making the modeled riser-to-barrel passage more restrictive reduced mass flow. Shortening the chimney and removing its insulation together also reduced predicted mass flow. That case confounds height and insulation. The paper explicitly questions whether its prescribed firepower would still be attainable with that diminished flow.

In §3.2, doubling modeled duct and cob length increased the paper's gas-side heat-recovery estimate from approximately 38% to 51%. Equation 37 computes the apparent recovery using the gas temperature change from just after the heat input to the chimney exit. A five-hour reference simulation also predicts the mean outer cob surface peaking around 21 °C at about 10 hours, roughly 6 °C above room temperature (Fig. 11). Both are results of the model with its assumed geometry and thermal boundaries. The figures are not measured fuel-to-room efficiencies, surface temperatures or safe design ranges.

## Verification limits

The paper checks numerical convergence and compares against an analytical solution for a simplified vertical chimney. It calls for comparison against measurements on an actual heater. The supplied-firepower model cannot determine the minimum air supply for sustained combustion, which depends on the fire and flow together. It therefore cannot validate a damper setting, maximum duct length, minimum passage size or resistance to startup spillage.
