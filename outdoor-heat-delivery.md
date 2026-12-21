# Immediate and stored heat for an outdoor workshop

Thermal mass is an objective. The comparison asks how much warmth it can deliver during a work session or after the source shuts off. Seating is optional and would introduce a separate contact-heating load. The calculations compare heat delivery after energy has reached a metal face or a storage body. A combustion chamber needs its own heat-retaining insulation, refractory materials and safety evaluation. These examples supply neither a firebox design nor a validated installation. See [thermal mass](thermal-mass.md), [combustion](combustion.md), and [safety](safety.md).

## Inputs and comparison boundary

Each case starts cold, with a 0.60 × 0.60 m vertical face and uniform initial temperature equal to the outdoor air. Heat enters uniformly through the rear for two hours, then stops. The baseline input is 0.50 kW at that boundary, or 1.00 kWh per case. This is delivered thermal input. Fuel consumption, combustion losses, gas-side transfer and the balance between immediate and stored heat in one appliance are outside the modeled boundary. The front loses heat by convection and radiation, and the four edges are adiabatic in this comparison. At 150 mm depth the edges alone total 0.36 m², the same area as the front. Exposed edges or a freely exposed rear would change the results materially.

| Idealized material | Density, kg/m³ | Specific heat, J/(kg·K) | Conductivity, W/(m·K) | Diffusivity, mm²/s | Emissivity |
|---|---:|---:|---:|---:|---:|
| Steel face, 3 mm | 7,850 | 500 | 45 | 11.5 | 0.80 |
| Solid brick equivalent, 60, 150 or 300 mm | 1,800 | 800 | 0.80 | 0.56 | 0.90 |
| Dry rammed earth, 150 mm | 2,000 | 760 | 0.55 | 0.36 | 0.90 |
| Damp-earth sensitivity, 150 mm | 2,060 | 860 | 0.90 | 0.51 | 0.90 |

The steel values and all emissivities are illustrative. The brick inputs round the density and conductivity in the [clay-brick technical note](sources/clay-brick-thermal-properties.md). The heat capacity is a chosen value, with the source's unit discrepancy documented there. [Jiang et al.](sources/jiang-rammed-earth.md) provide the dry earth case. The damp case adds 3% water by dry mass at unchanged volume. Sensible heat capacity mixes 760 J/(kg·K) for the dry solids with about 4,180 J/(kg·K) for liquid water. The conductivity change to 0.90 W/(m·K) is a sensitivity input. [Ruus et al.](sources/ruus-rammed-earth.md) report moisture-dependent heat capacity in a different compressed earth mix. The damp numerical case holds water content fixed and treats all water as liquid even when the calculated temperature starts below freezing. It isolates property changes. The phase-change energy scales below address what that case omits.

The baseline air and effective radiative surroundings are −5°C. Air and radiative surroundings vary together to −15°C and +2°C in the temperature cases. Actual clear-sky radiation can cool a face below the air temperature. Front convection coefficients of 4, 7 and 11 W/(m²·K) represent still air, roughly 2 m/s along the plate and roughly 5 m/s along the plate, respectively. The 20 W/(m²·K) case tests stronger exposed convection without assigning it a wind speed. Using 0.024 W/(m·K) for air conductivity, 1.4 × 10⁻⁵ m²/s for kinematic viscosity, and Prandtl number 0.71 gives roughly 7 and 11 W/(m²·K) for the wind cases from the laminar plate-average relation. Natural convection gives a few W/(m²·K) at moderate temperature differences. These are scale estimates. Local gusts, flow direction and obstructions can move the effective coefficient. See [Lienhard](sources/lienhard-heat-transfer.md) and [DOE](sources/doe-heat-transfer.md).

The baseline has zero ground coupling. Two sensitivity cases couple the rear temperature to a −10°C ground reservoir at 0.3 or 3 W/K total. At a 40 K difference the magnitude of the transfer is 12 or 120 W. Heat flows into the cooler side, so ground can be a source during a colder start. These are imposed effective links including contact area, contact resistance and the local path to cold ground. A small area of wet, well-coupled support can have more conductance than weak, dry contact. The fixed-temperature reservoir omits soil warmup, water movement and actual footing geometry.

## Capacity and charging time

Capacity is mass times specific heat times mean temperature rise. With 100 kg, 840 J/(kg·K) and a 30 K rise, it is 0.700 kWh. The threshold used below is a **30 K rise in average body temperature**, which can occur while the front is barely warm. The loss-free lower bound is the corresponding capacity divided by input power. The actual modeled times assume the input continues until the threshold, even where the threshold occurs after the two-hour cutoff used for the cooling examples.

| Case at −5°C, still air, no ground link | Mass, kg | Capacity for +30 K, kWh | 0.50 kW loss-free lower bound, h | Modeled time to +30 K, h | Stored at 2 h, kWh |
|---|---:|---:|---:|---:|---:|
| 3 mm steel | 8.5 | 0.035 | 0.071 | 0.08 | 0.150 |
| 60 mm brick | 38.9 | 0.259 | 0.52 | 0.53 | 0.807 |
| 150 mm brick | 97.2 | 0.648 | 1.30 | 1.30 | 0.986 |
| 300 mm brick | 194.4 | 1.296 | 2.59 | 2.59 | 1.000 |
| 150 mm dry earth | 108.0 | 0.684 | 1.37 | 1.37 | 0.995 |
| 150 mm damp earth, properties only | 111.2 | 0.797 | 1.59 | 1.60 | 0.990 |

For 150 mm brick, 0.25, 0.50 and 1.00 kW give 2.67, 1.30 and 0.65 h to the average-temperature threshold. The two-hour stored energies are 0.493, 0.986 and 1.972 kWh, respectively. The 1.00 kW example drives the back of the brick to about 240°C at shutoff while its front is near 13°C. This illustrates the thermal gradient that the imposed rear flux can produce. Fixed properties, uniform input, and benign material behavior at that back temperature would all need verification. The stronger ground link increases the baseline 150 mm brick time to 2.08 h, with only 0.629 kWh stored at two hours and 0.361 kWh lost to ground during charging. The weaker link gives 1.36 h, 0.936 kWh stored and 0.050 kWh lost to ground during charging.

## Curves after the two-hour input

Front-face temperatures in °C. For rear-heated storage, the surface can keep warming for hours after input stops as heat diffuses outward.

| Case | At shutoff | +1 h | +2 h | +4 h | +8 h |
|---|---:|---:|---:|---:|---:|
| Steel, still air | 122.6 | 4.6 | −4.1 | −5.0 | −5.0 |
| Steel, ~5 m/s | 79.1 | −4.1 | −5.0 | −5.0 | −5.0 |
| 60 mm brick | 57.1 | 50.2 | 36.0 | 18.0 | 2.5 |
| 150 mm brick | 3.9 | 14.1 | 18.0 | 16.5 | 10.4 |
| 300 mm brick | −4.9 | −4.5 | −3.2 | 0.1 | 3.1 |
| 150 mm dry earth | −1.3 | 5.8 | 11.3 | 13.5 | 9.9 |
| 150 mm damp earth, properties only | 1.6 | 10.2 | 14.4 | 14.3 | 9.7 |
| 150 mm brick, ~2 m/s | 3.2 | 12.1 | 15.0 | 12.9 | 6.9 |
| 150 mm brick, ~5 m/s | 2.3 | 9.9 | 11.9 | 9.5 | 4.0 |
| 150 mm brick, higher exposed convection | 0.9 | 6.5 | 7.5 | 5.0 | 0.6 |
| 150 mm brick, −15°C | −5.9 | 4.5 | 8.5 | 7.2 | 1.1 |
| 150 mm brick, +2°C | 10.9 | 20.9 | 24.6 | 23.1 | 16.9 |
| 150 mm brick, weak cold-ground link | 3.6 | 13.2 | 16.5 | 14.3 | 7.7 |
| 150 mm brick, strong cold-ground link | 1.4 | 7.3 | 7.8 | 3.7 | −2.1 |

All unspecified conditions use the baseline. After 24 hours, the baseline 60, 150 and 300 mm brick cases retain about 0.001, 0.128 and 0.547 kWh, respectively. The 300 mm face is only 1°C then in −5°C air. Even a large retained inventory can deliver little power to the work position.

## Heat reaching the work position

Use a fixed 0.50 × 0.50 m equivalent clothing target parallel to and centered on the face, with 0.90 thermal infrared absorptance as a model assumption. The view factors **from the target to the face** are 0.1525, 0.0960, 0.0468 and 0.0273 at 0.75, 1, 1.5 and 2 m. These are geometric inputs, with no implication about safe clearances. The target metric measures additional absorbed radiation compared to a face of the same emissivity at air temperature. When the modeled surroundings also equal air temperature, a target at 1 m absorbs about 6% of the face's net radiation. At 2 m the same target absorbs about 28% as much as at 1 m. A vehicle, a different body angle or a change in height changes the direct view. The calculation excludes the wearer's own radiative and convective losses, clothing response, activity, wind exposure, warm-air plumes, solar gain and contact heat. Use the result to compare power at positions during particular intervals. See [Lienhard](sources/lienhard-heat-transfer.md).

| Case, target at 1 m | After 30 min of input, W | At shutoff, W | +2 h, W | +4 h, W | First 2 h, Wh | Next 4 h, Wh |
|---|---:|---:|---:|---:|---:|---:|
| Steel, still air | 15.0 | 19.0 | 0.07 | <0.01 | 31.74 | 4.98 |
| Steel, ~5 m/s | 9.12 | 10.0 | <0.01 | <0.01 | 17.79 | 1.70 |
| 60 mm brick | 0.98 | 7.41 | 4.37 | 2.22 | 6.44 | 19.01 |
| 150 mm brick | <0.01 | 0.80 | 2.22 | 2.06 | 0.41 | 7.76 |
| 300 mm brick | <0.01 | <0.01 | 0.16 | 0.45 | <0.01 | 0.72 |
| 150 mm dry earth | <0.01 | 0.32 | 1.51 | 1.74 | 0.14 | 5.28 |
| 150 mm damp earth, properties only | <0.01 | 0.58 | 1.83 | 1.82 | 0.29 | 6.41 |
| 150 mm brick, ~5 m/s | <0.01 | 0.65 | 1.58 | 1.34 | 0.34 | 5.51 |
| 150 mm brick, strong cold-ground link | <0.01 | 0.56 | 1.17 | 0.78 | 0.30 | 4.00 |

For 150 mm brick in still air, the front peaks at approximately 18.2°C and 2.24 W to the target about 2.4 h after shutoff. The sample stored 0.986 kWh at shutoff. In the four hours that followed, the target absorbed about 0.008 kWh above background. A hypothetical 0.25 kW into steel and 0.25 kW into 150 mm brick for two hours gives about 14.0 Wh during input and 6.45 Wh in the next four hours at the same total energy input, if each face has the modeled view and the faces exchange negligible heat with each other. Real placement changes the view and mutual exchange. A parallel immediate heat path can cover the start of a session while a shallower storage path delivers more within the same evening under these assumptions.

| Still-air case | First 2 h, Wh at 1 m | First 2 h, Wh at 2 m | Next 4 h, Wh at 1 m | Next 4 h, Wh at 2 m |
|---|---:|---:|---:|---:|
| Steel | 31.74 | 9.02 | 4.98 | 1.41 |
| 60 mm brick | 6.44 | 1.83 | 19.01 | 5.41 |
| 150 mm brick | 0.41 | 0.12 | 7.76 | 2.21 |

These totals assume the worker stays in the specified position for the entire interval. A work session moving between a fender, the underside of a car and a bench requires integrating over the time at each station. The direct contribution is zero when the face is fully hidden, with other surfaces or air potentially providing separate heat.

### Distinguish a cold support from the unheated control

In the 3 W/K ground-link case, the face with the same input geometry and zero heating cools below the air temperature. Over the four hours after the reference shutoff time, the heated case gives 4.00 Wh more than a fixed air-temperature face and 4.20 Wh more than the same unheated slab. An effective radiative environment cooler than the air can also cool the unheated face below air temperature. Use the fixed face to describe the signed radiation difference at a work position. Use the unheated control with the same initial and boundary conditions to estimate the effect of applying the pulse. Keep signed storage relative to the initial slab temperature for energy closure.

### Exposed edges and return visits

As an edge-loss sensitivity, give each cell's sides an effective 8.5 W/(m²·K) film to air at −5°C, while keeping the front, rear and input as in the baseline. The model assigns the local cell temperature to its share of the four sides, with side area equal to the front perimeter times the cell width. The film approximates convection and radiation together. This comparison omits lateral gradients, views from the sides to the worker and air currents around the corners. The repeated case applies a two-hour pulse every 24 h for five days, then compares the four hours after the first and fifth pulses at 1 m.

| Brick depth | First pulse, insulated sides, Wh | Fifth pulse, insulated sides, Wh | First pulse, exposed-edge estimate, Wh | Fifth pulse, exposed-edge estimate, Wh |
|---|---:|---:|---:|---:|
| 60 mm | 19.01 | 19.04 | 13.05 | 13.05 |
| 150 mm | 7.76 | 9.26 | 4.81 | 4.84 |
| 300 mm | 0.72 | 4.33 | 0.41 | 0.45 |

In this schedule, the thickest slab benefits most from retained heat when side losses are small. With the assumed edge loss, it starts the fifth pulse with 0.023 kWh retained versus 1.033 kWh with insulated sides. Log the side and back temperatures and the temperature at the start of the next session before assigning a value to carryover.

## Moisture, reclamation and the largest uncertainties

- **Input to each path and depth to the radiating face.** Measure the power reaching each body and the depth of the heated region. The scale for heat penetration is √(diffusivity × time), about 63 mm in the model brick and 51 mm in dry earth after two hours. It is a diffusion length, without a sharp boundary. Doubling the conduction distance multiplies the characteristic diffusion time by four. Rubble joints and air gaps can change effective conductivity and where heat arrives.
- **Ground contact, weather and water.** Cold connected ground competes for heat during and after input. In 100 kg dry mineral material, 3 kg water adds about 0.105 kWh of sensible capacity for a 30 K liquid-water temperature rise. Melting 3 kg of ice takes about 0.278 kWh. Vaporizing 1 kg of water at 100°C takes about 0.627 kWh in latent heat alone. Evaporation also occurs below boiling. Airborne vapor can carry away the energy, while water that stays in the body can release fusion heat on refreezing near 0°C. The calculations omit rain, evaporation, moisture movement, changing contact and heave. See [OpenStax](sources/openstax-phase-change.md) and [earthen materials](earthen.md).
- **Face temperature, view and wind at the person.** Power changes with the fourth power of absolute surface temperature and with the view factor. Moving from 1 to 2 m cuts the modeled contribution by about 72%. A breeze both reduces the heat available at the face and can increase heat loss from the worker. Keeping the same view while changing air speed at the heater isolates just the first effect.
- **Reclaimed materials.** Known, clean, sound solid fired-clay brick is a candidate for the storage body. A characterized, cured mineral earth mix is another candidate. Compare sample densities and temperature response, and record voids, wetting, cracks and provenance. Saturated soil, organic topsoil, unknown contaminated fill and fire-facing reclaimed concrete need separate screening. High-temperature moisture transport can contribute to concrete spalling. Thermal capacity by itself gives no qualification for refractory service, a structural or gas-tight enclosure, or safe skin contact. See [earthen materials](earthen.md), [materials](materials.md), and [NIST on concrete spalling](sources/nist-concrete-spalling.md).

## Low-cost measurements before choosing a geometry

1. **Log a heat pulse.** Use a metered electric heat source in a controlled, low-temperature material test. Record electrical Wh, heater-on time and cold-start conditions. Electrical Wh include losses from the input apparatus. Estimate those losses in a separate calibration or record energy into the specimen as unknown. Use rated contact probes for the heated and exposed faces, an interior point and the base interface. Cross-check IR readings against a contact probe, especially on shiny metal. Log every 1–5 min through heating and for at least eight hours afterward. Take a next-morning reading for thicker samples.
2. **Weigh and observe.** Record the candidate coupon dimensions and mass. Reweigh after drying and after a damp exposure using the same balance. Log the air and ground-contact temperatures, local wind speed and sky conditions. Compare paired runs with and without input under matched conditions, then repeat with dry versus damp coupons or weaker versus stronger base coupling. Record the actual edge and rear boundary conditions. These readings can bound which heat path dominates even if the individual coefficients remain uncertain.
3. **Measure at the work position.** Mark the actual distances, heights and orientations, including positions behind a vehicle. A calibrated radiant heat-flux sensor gives a direct reading. For a low-cost relative comparison, use identical dark plates with contact probes, one viewing the source and one shielded, under matched airflow, and swap positions to check bias. Keep this as a relative signal unless the absorptance and convective response are calibrated. Log air temperature and wind at the plates. Compare separate work windows using the same input and work positions. Record the repeat-run spread and any offsets seen with no heating. Evaluate seating separately if it is ever added.

## Reproducing the calculation

Use the transient conduction equation through the depth, with diffusivity equal to conductivity divided by volumetric heat capacity. A check on lumping gives a Biot number of about 1.6 for 150 mm brick, using its full depth and a combined front-film coefficient of about 8.5 W/(m²·K). This is above the usual 0.1 threshold for treating a body as isothermal. For the thin steel it is below 0.001 even with a combined coefficient of 15 W/(m²·K). The front radiation uses absolute temperatures and the [CODATA Stefan–Boltzmann constant](sources/nist-radiation-constant.md).

    face radiation [W] = area × emissivity × sigma × (face_K^4 − surroundings_K^4)
    face convection [W] = area × coefficient × (face_C − air_C)
    rear ground loss [W] = ground conductance × (rear_surface_C − ground_C)
    target radiation difference [W] = emissivity × sigma × (face_K^4 − reference_face_K^4)
                                      × target area × view factor × absorptance
    stored energy [J] = sum of cell heat capacities × their respective temperature rises above initial

The model uses 60 equal, cell-centered control volumes for each masonry or earthen body and one for steel. Each cell has heat capacity density × specific heat × face area × cell width. Use face area × conductivity / cell width for interior conductance and twice that for the boundary half-cells. At each time step solve the front boundary's nonlinear balance between half-cell conduction and the sum of convection and radiation. Solve the rear boundary's linear balance between half-cell conduction into the slab and input minus ground loss. The temperature derivative in each cell is net inward heat flow divided by its heat capacity. In the exposed-edge sensitivity, subtract the cell's side loss in that balance. Integrate with a variable-step implicit backward-differentiation method, restarting with zero input and the cutoff temperature profile exactly at two hours. Calculate target energy by integrating its signed radiation difference. For repeated pulses, carry over the temperature profile at 24 hours when starting the next pulse.

Check energy closure by subtracting the change in stored energy and the time integrals of signed radiative, convective, ground and any side losses from the input energy. An independent recalculation with relative tolerance 2 × 10⁻⁹ and absolute tolerance 2 × 10⁻⁸ found closure within 10⁻⁸ J in the sampled cases. Doubling the number of masonry or earthen cells from 60 to 120 changed sampled face temperatures by less than 0.01°C and stored energy at shutoff by less than 0.05 Wh in the original cases. Treat these as internal checks on numerical consistency. A measured input history, temperature profile and work-position flux are required to validate the boundary conditions.

For the geometry, integrate distance² / [π × (distance² + horizontal separation² + vertical separation²)²] over the two facing squares and divide by target area. This is the parallel-plane form of [Lienhard's finite-surface view-factor integral](sources/lienhard-heat-transfer.md). The result supports comparing unobstructed radiant delivery on a common basis. Measured work-position heat flux and the temperature profile are needed to test whether a real heater behaves similarly.
