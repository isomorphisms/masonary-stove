# Firebox metallurgy: metal, refractory and service-temperature selection

Proposed research addition to `research/engineering-fluid-flow-guatemala` at `416982ea8df660342f3c59d98bd1e2f357e61fbe`. Related drawing branch: `5fb88c635f3ec494634c7798c03be9e516769747` (PR #3). This is a material-screening study, not an approved appliance or a construction specification. No thickness, allowable stress, clearances, fuel loading, liner attachment or flue design is qualified here.

## 1. Compare service conditions, not melting temperatures

The material selection must use the temperature of the *solid*, including through-thickness gradients, local hot spots, cold starts, cooldowns, wet-weather exposure and time at temperature. Gas temperature is a boundary condition, not metal temperature. The steel can lose strength, creep, oxidize and warp far below its melting point. Ash/alkali deposits, oxygen-starved pockets, combustion gases, condensation, corrosion under refractory and rain can change the ranking. Catalog oxidation temperatures are not structural allowables or a guarantee of life in wood combustion.

Representative material families: hot-rolled low-carbon structural steel (A36/S235-like), pearlitic gray iron EN-GJL-250, ordinary ferritic nodular iron and Si-Mo exhaust-manifold iron, austenitic 310S and 253 MA (S30815), and a composite of a refractory hot face plus a cooler steel shell. Gray iron's graphite flakes interrupt the metal matrix, acting as crack initiators in tension while helping conduct heat; spheroidal graphite in ductile iron reduces stress concentration but generally lowers conductivity. Ductile iron is not equivalent to steel weldability. Cast iron can be useful as a casting, not necessarily as fabricated plate stock.

## 2. Strength and service life

### Short-duration properties (MPa)

| Metal temperature | Mild steel: example effective stress at 0.5% strain | EN-GJL-250 gray iron: 0.2% proof / UTS | 310S: 0.2% proof / UTS | 253 MA seamless tube: min. 0.2% proof / min. UTS |
|---:|---:|---:|---:|---:|
| Room temperature | 250 | 244 / 284 | 207 / 517 (specified minimum) | — |
| 500°C | 153 | 182 / 228 | 175 / 475 | 150 / 400 |
| 600°C | 88 | 133 / 158 | 155 / 420 | 140 / 340 |
| 700°C | 43 | 48 / 53 | 130 / 315 | — |
| 800°C | 23 | — | 110 / 215 | — |
| 900°C | 15 | — | — / 135 | — |

Steel example: assumed nominal ambient yield of 250 MPa multiplied by the Hong Kong structural-steel code Table 12.2a reduction factor at 0.5% strain (not a measured A36 curve or a continuous-operation allowable). At 600°C the same table gives 0.47 at 2% strain, or 118 MPa; the strain criterion changes the result. For cold-formed sections the separate Table 12.2b gives 0.30 at 600°C. These are fire-situation approximations, not a stove design code. Gray iron values are Pevec et al.'s fitted median monotonic tensile results for one pearlitic brake-disc material, Table 3; modulus changes from 104 GPa at RT to 77 at 600°C and 48 at 700°C. It fractures at low strain at RT (0.75% reported). Do not generalize the curve to unknown salvage. 310S ambient values are NAS minimums (30 and 75 ksi converted); hot values are representative annealed flat-product data, not guaranteed minima. 253 MA values apply to Alleima seamless tube; plate must be procured to its own specification. Thus columns compare different definitions, products and statistical bases; do not rank by a single number. See [steel fire design](sources/hk-steel-fire.md), [gray iron experiments](sources/pevec-gray-fatigue.md), [310S data](sources/nas-310s.md), [253 MA data](sources/alleima-253ma.md).

### Ductile iron: separate test temperatures (UTS, MPa)

| Temperature | Ferritic ductile | Si-Mo grade A (0.8–1.0% Mo) |
|---:|---:|---:|
| 22°C | 565 | 601 |
| 427°C | 386 | 414 |
| 538°C | 248 | 293 |
| 649°C | 90 | 123 |
| 704°C | 61 | 83 |

SAE J2515 (2017 stabilized edition), Table 2, exhaust-manifold materials; grade A uses approximately 4% Si, not ordinary ASTM A536 65-45-12. At 704°C the ordinary ferritic material retains about 11% of ambient UTS and Si-Mo A about 14%. Ordinary commercial 65-45-12 Dura-Bar has minimum RT tensile/yield strengths of 448/310 MPa and 12% elongation, not the 565 MPa tested ferritic grade above. No elevated curve for that exact bar is implied. See [SAE](sources/sae-j2515.md), [65-45-12](sources/durabar-654512.md).

### Creep, corrosion and cyclic life

| Metal temperature | 310S: stress for 1% creep strain at 10,000 h (MPa) | 253 MA tube: same criterion (MPa) |
|---:|---:|---:|
| 600°C | 85 | 117 |
| 700°C | 35 | 46 |
| 800°C | 10 | 20 |
| 850°C | 5 | 14 |

At 800°C a 310S short-time proof stress of 110 MPa coexists with a 10 MPa 10,000 h creep-strain stress. Neither is an allowable. The different product forms and representative data are not interchangeable, but explain why baffles may sag even though the metal never approaches melting. A 10,000 h test criterion is not 10,000 h predicted service life; cyclic histories, stress redistribution, welds, scale loss and safety margins require separate treatment.

- Mild steel: oxide scales form and can detach during heating/cooling, continually exposing fresh metal. Rust and condensate attack also matter between runs. No universal oxidation onset or mm/year value: alloy, time, atmosphere and scale adherence matter. High-temperature carbon-steel studies show strongly temperature-dependent scale growth and changes in scale morphology; the [Q275 study](sources/q275-oxidation.md) is not an A36 wood-ash exposure test.
- Gray iron: good heat spreading and comparatively low elastic modulus can reduce thermally driven stress; brittle tension behavior and flake tips promote cracks. In the specific Pevec brake-disc material, fatigue lives averaged about half the room-temperature values at 500°C and about one tenth at 700°C. The test imposed controlled mechanical strain, not wood firing. This is evidence of degradation, not a forecast of firing cycles. The [ASM gray-iron selection abstract](sources/asm-gray-selection.md) emphasizes material and solidification dependence; full handbook heat-resistant data were not accessible.
- Ductile iron: nodules improve toughness at ambient temperature, but hot strength still declines sharply. Si-Mo grades improve high-temperature performance; the SAE data do not establish fatigue life or scale rates in this heater. Oxidation and internal oxidation/growth can occur in graphitic irons; special heat-resistant grades must be separately identified. A cold ductile-iron pipe rating is not a hot gas rating.
- Stainless: chromium-rich protective oxide slows oxidation. Outokumpu identifies 310S as a candidate to approximately 1050°C and 253 MA to 1100–1150°C depending on conditions; NAS lists 1030°C intermittent and 1200°C continuous for its 310S in oxidizing gas. These differing supplier limits must not be averaged. Reactive-element additions in 253 MA improve cyclic scale adhesion; high expansion, creep and weld distortion still matter. Sulfur-bearing/reducing gases, ash deposits and carburization can defeat nominal air ratings. Ferritic heat-resistant grades (e.g. 1.4713/1.4724) have lower expansion and may be worth separate research for sulfur-containing gases, but their creep behavior and welding differ. See [Outokumpu](sources/outokumpu-therma.md), [NAS](sources/nas-310s.md), [Alleima](sources/alleima-253ma.md).
- Refractory-lined steel: protects the steel only if the installed lining actually limits its metal temperature and survives wear, moisture, thermal movement, anchors, seams and penetrations. Liner spallation or gaps produce local hot spots. Dense abrasion-resistant refractory and insulating refractory serve different roles; the latter can be mechanically weak. Expansion mismatch, dry-out requirements, mortar compatibility and water ingress are system problems. A refractory classification temperature is not an installed hot-face rating or a strength guarantee.

## 3. Quantitative heat-transfer and expansion screening

Representative properties, not equivalent-temperature specifications. Values for gray/ductile are MatWeb compilations for Dura-Bar grades; stainless flat product data from Outokumpu Table 14; steel is a simplified elevated-temperature code value. Specific heat varies with temperature. A castable's own data must replace generic assumptions.

| Material | Conductivity (W/m K) | Mean expansion (µm/m K) | Specific heat (J/kg K) |
|---|---:|---:|---:|
| Structural steel | 45 (simplified) | 14 (simplified) | 600 (simplified elevated) |
| G2 gray iron | 53.3 (listed) | 10.0 (21–500°C) | 506 (listed) |
| 65-45-12 ductile iron | 32.3 (listed) | 13.5 (21–500°C) | 460–602 (22–699°C) |
| 310S | 15 at 20°C; 19 at 500°C | 18.8 (20–600°C) | 472 at 20°C |
| 253 MA | 15 at 20°C; 21 at 500°C | 18.5 (20–600°C) | 500 at 20°C |
| Morgan K23 insulating brick | 0.13 at 260°C; 0.17 at 540°C | max. reversible expansion 0.7% (supplier test) | not supplied in reviewed table |
| Morgan Insalcor medium-density brick | 0.80 at 540°C | max. reversible expansion 1.2% | not supplied |

See [gray bar properties](sources/matweb-g2.md), [ductile bar properties](sources/matweb-654512.md), [refractory data](sources/morgan-k-ifb.md). K23 is listed at 513 kg/m³ with cold crushing strength 1 MPa and classification temperature 1315°C (2025 sheet). Retail K-23 names alone do not guarantee this same product; verify exact manufacturer and SKU. The denser Insalcor is 1314 kg/m³, 6.9 MPa cold crushing strength and ~4.7 times the conductivity at 540°C. Neither cold crushing strength nor classification temperature determines abrasion, chemical or load capacity in a working firebox.

### Expansion and restraint

Free expansion of a one-metre member from 20 to 500°C, using the preceding mean coefficients (stainless 20–600°C coefficients approximated over the shorter interval):

| Steel | G2 gray | 65-45-12 | 310S | 253 MA |
|---:|---:|---:|---:|---:|
| 6.72 mm | 4.80 mm | 6.48 mm | 9.02 mm | 8.88 mm |

The 310S member would expand ~2.3 mm more per metre than the mild-steel member at the same temperature change. A refractory has its own expansion and permanent shrinkage; its actual temperature field differs from the shell. Free expansion produces no stress in an unconstrained uniform-temperature member. Fully restrained one-dimensional *elastic* stress magnitude would be E × alpha × temperature rise. For a 100 K gradient/restraint example using ambient E=200 GPa and alpha=14e-6/K, steel gives 280 MPa, already above the assumed 250 MPa ambient yield. Gray iron using E=104 GPa and alpha=10e-6/K gives 104 MPa; 310S using E=196 GPa and alpha=18.8e-6/K gives 368 MPa. These are linear-elastic indicators, not actual stresses: yielding, creep, temperature-dependent E, geometry, multiaxial constraint and graphite cracking alter them. Expansion accommodation, avoiding sharp stress raisers, appropriate supports and inspection matter more than thickness alone.

### Conduction versus combustion temperature

For steady planar one-dimensional conduction with constant conductivity, area-normalized resistance R = thickness/conductivity. At 6 mm, R is 0.000133 m² K/W for steel at k=45, 0.000113 for gray iron at k=53.3, 0.000186 for ductile at k=32.3, 0.000316 for 310S at k=19. A hypothetical 25 mm insulating layer with k=0.17 adds 0.147 m² K/W, about 1100 times the steel conduction resistance. A 25 mm dense-ish layer with k=0.8 adds 0.0313 m² K/W, still ~234 times the steel resistance. These thicknesses illustrate sensitivity, not recommendations.

For a deliberately simplified resistance network: gas 900°C, surrounding air 20°C; fixed effective hot/cold film coefficients 40 and 20 W/m² K (assumed, lumping radiation for illustration), steel 6 mm, insulating layer 25 mm at k=0.20. Bare shell heat flux = 880/(1/40 + 0.006/45 + 1/20) = 11.7 kW/m² and estimated exterior surface = 606°C. With the layer: flux = 880/(1/40 + 0.025/0.20 + 0.006/45 + 1/20) = 4.40 kW/m² and estimated shell surface = 240°C. The two cases show why maintaining a hot gas region while keeping the metal cooler is possible. These are not operating predictions: gas-side radiation depends nonlinearly on temperatures and view factors, conductivity varies, geometry is three-dimensional, lining heat storage and contact resistances matter, and gas temperature will change when heat extraction changes. A shell at 240°C is still dangerously hot to touch.

At a given surface temperature and emissivity, radiation is independent of the underlying alloy: q_rad = emissivity × Stefan–Boltzmann constant × (surface absolute temperature^4 − surroundings absolute temperature^4). For emissivity 0.8, surface 200°C, surroundings 20°C, net radiation to a large isothermal surrounding is ~1.94 kW/m². Actual useful outdoor radiation depends on view factors, wind and occupancy; polished stainless and oxidized steel may have very different emissivities. Higher conductivity is good for spreading heat in a radiator but may be undesirable in a combustion riser.

Energy storage: Q = mass × integral of specific heat over temperature. For a comparison at a 30 K rise, 100 kg of metal at assumed mean c=500 J/kg K stores 0.417 kWh; 100 kg of mineral mass at assumed c=840 stores 0.700 kWh. The refractory insulation's job is to impede heat flow, not maximize stored energy. Use material-specific measured c(T), moisture and temperature fields for a bench or storage body. See [DOE heat transfer](sources/doe-heat-transfer.md) and [thermal mass](thermal-mass.md).

## 4. Material by zone, with drawing evidence

| Zone | Candidates to compare | Limiting mechanisms and evidence required |
|---|---|---|
| Combustion chamber and floor | Dense temperature/chemistry-rated refractory hot face with a cooler fabricated steel containment/support shell; manufactured cast iron grate/door only where rated | abrasion, embers, impacts, thermal shock, ash chemistry, through-liner hot spots, seal durability |
| Riser / hottest secondary-combustion region | Insulating refractory or qualified hot-face plus backup refractory. High-temperature alloy only as a separately supported test candidate | loss of gas temperature, creep, scaling, oxidation, thermal expansion, cracking of refractory joints. Not ordinary exposed steel by default |
| Hot baffle / port / secondary-air element | Refractory where feasible; compare replaceable rated 310S or 253 MA where metal geometry is needed | creep and sag, oxidation on both faces, pressure loss as shape changes, differential movement, support and cleaning |
| Downstream exchange baffles | Mild steel if measured temperatures and corrosion exposure justify it; rated castings or stainless where needed | thermal gradients, deposits, condensation, draft penalty, replaceability, loss of section |
| Exterior shell / immediate radiator | Fabricated mild steel if metal temperature, stresses and exposure support it; reclaimed intact rated cast iron appliance as a separate unmodified candidate | hot surfaces, welds and gas containment, outdoor corrosion, distortion, supports, listing; never infer shell temperature from gas alone |
| Storage mass / seat | Appropriate dry mineral/masonry mass downstream, structurally separate from hot-face liner and gas containment | heat capacity, moisture/steam, freeze-thaw, temperature gradients, differential expansion, surface temperature and drainage; no ordinary soil relied upon as a flue seal |

Existing drawing comparison, all pinned to PR #3 (not present in PR #1 yet):

- [Poelito drawing guide](https://github.com/isomorphisms/masonary-stove/blob/5fb88c635f3ec494634c7798c03be9e516769747/drawings/poelito/README.md): printed pp. 31–33 give the burner and pickup geometry, p. 42 distinguishes cast riser from metal option on the smallest model, and specifies a 3–5 cm cover gap for that design. A change of liner thickness must preserve the gas passage and expansion envelope; it changes the heat boundary and flow area. The gap is not transferable as a rule.
- [RS3 workshop note](https://github.com/isomorphisms/masonary-stove/blob/5fb88c635f3ec494634c7798c03be9e516769747/sources/stellenbosch-rs3.md): sheet 1 identifies 100 × 100 × 2 mm mild-steel square tube for two shaft components; no hot metal temperatures or life data reported there. If a 100 mm outside square tube with 2 mm walls were instead 6 mm walls, ideal internal area would change from 96²=9216 mm² to 88²=7744 mm² (−16.0%), neglecting corner radii. A liner would further change the passage if installed inside it. This demonstrates the geometry consequence, not a permitted substitution. For equal width and elastic modulus, plate bending stiffness scales approximately with thickness cubed: 6 versus 2 mm gives 27× initial stiffness. At 0.2 mm loss per face (purely hypothetical), remaining thickness is 1.6 versus 5.6 mm: 20% versus 6.7% section loss. Creep and buckling still need assessment; no corrosion allowance or required thickness is inferred.
- [Plancha comparison](https://github.com/isomorphisms/masonary-stove/blob/5fb88c635f3ec494634c7798c03be9e516769747/sources/gomez-heleria-plancha-baffle.md): three dimensioned elbow geometries and a curved U-baffle near the chimney entrance. Existing note records modeled 9.5–12.5 kW firing and a plate-temperature comparison, not baffle metal-temperature histories or durability. Extract baffle dimensions and support constraints before any creep/deflection comparison.
- [Batch Box Rocket models](https://github.com/isomorphisms/masonary-stove/blob/5fb88c635f3ec494634c7798c03be9e516769747/drawings/batchrocket/README.md): brick and cast cores, several risers and port shapes; compare hot-face refractory, joints and shell separately. No solver result or physical validation is supplied by CAD alone.

Drawing review here used the repository's indexed, pinned drawing notes; the CAD solids were not independently remeasured and PDFs were not re-examined. The examples do not establish equivalence of draft, emissions or efficiency. See [reacting flow](reacting-flow.md) for coupled energy balances and [baffle dissipation](baffle-dissipation.md) for a restricted fixed-flow result.

## 5. Shielded metal arc welding (SMAW)

| Base stock | Fabrication with stick | Repair issues |
|---|---|---|
| Known low-carbon steel | Best beginner material. Cut, fit and weld; E6013 on clean stock for practice, E7018 low-hydrogen on suitable joints with appropriate storage, polarity and procedure. E6011 is another electrode family for penetration practice. | Steel is forgiving relative to cast iron, not immune to fatigue/HAZ defects. Remove degraded metal, identify material, assess crack cause, thickness and leak integrity. |
| Gray iron | Custom foundry casting or machined continuous-cast stock; not attractive for welding an entire box. | High carbon dilution, brittle carbides/martensite in heat-affected zone, shrinkage cracking and porosity. ENi-CI nickel electrodes often used for machinable repair deposits; ENiFe-CI nickel-iron where compatible. |
| Ductile iron | Manufactured casting/machined stock; welding can locally destroy the properties for which nodular iron was chosen. | Ni-Fe electrodes often appropriate; weld/HAZ properties and heat treatment require qualification. Cannot assume restored original elongation. |
| 310S | Weldable austenitic alloy; grade-compatible E310-family consumable is a candidate, subject to manufacturer and service-specific procedure. Not a general mild-steel electrode. | High expansion and low conductivity cause distortion; hot cracking, weld metal creep and long-term embrittlement can matter. |
| 253 MA | Supplier explicitly permits SMAW and recommends EN ISO 3581-A E Z 23 10 N R 12; TIG preferred by supplier. | Matching weld behavior, interpass/heat input control and atmosphere matter. Availability and specialty filler cost must be quoted. |
| Refractory-lined steel | Fabricate steel shell using known stock; refractory installation is a distinct materials operation. | Liner must be inspected/replaced independently; remove damaged material to examine hidden shell, welds and anchors. |

TWI lists typical MMA preheat of 300°C for ferritic flake iron, 300–330°C for pearlitic flake iron, RT–150°C for ferritic nodular and 200–330°C for pearlitic nodular iron. These ranges are *examples from its matrix-specific guidance*, not a repair recipe for a reclaimed stove. Local heating of a constrained casting can itself crack it. Specialist procedures may choose different heat input, whole-piece heating, sequencing, postheat, slow cooling or low-heat techniques depending on grade, size, geometry and defect. AWS D11.2 (Guide for Welding Iron Castings) is a further reference named by TWI; full text not reviewed. The [TWI weldability article](sources/twi-cast-iron.md) and [consumable selection](sources/twi-cast-consumables.md) distinguish nickel and nickel-iron repair roles. [Miller's electrode guide](sources/miller-stick-electrodes.md) addresses clean steel, penetration and electrode compatibility. [Alleima](sources/alleima-253ma.md) provides alloy-specific limits for its product, not a general welding qualification.

### Known new stock versus reclaimed parts

Buy identified low-carbon plate/angle for new welded assemblies; retain material receipts and certificates if the part has a safety function. Buy identified heat-resistant material for any deliberately hot metal component; heat-resistant ferritic stainless, austenitic stainless, gray iron and ductile iron are not interchangeable. A new cast-iron geometry is primarily a foundry process (pattern, mold, cast, machine, inspect), not simply a welded assembly. Even available rectangular cast bar is generally thick machining stock, not economical sheet.

An unknown reclaimed casting is a separate inspection problem: find manufacturer/model and casting markings, original rating, intended fuel, history of overfiring, cracks, wall loss, warped surfaces and failed joints. A magnet/spark or fracture appearance alone is not positive alloy identification, and handheld XRF generally does not determine carbon reliably; where necessary use suitable chemistry, hardness and microstructure tests. Use an appropriate professional crack inspection technique and assess defect extent and service function. A gas-tight repair requires a qualified process, inspection and appropriate leak/integrity and thermal-cycle verification; a visually acceptable nickel bead proves none of those. Replacing a damaged rated component or retiring the appliance may be cheaper and safer than repair. Do not alter an existing stove's baffle, flue or enclosure and assume its original listing remains applicable. No repair of a fire-containing part is proposed for a beginner.

### Low-cost beginner practice, independent of heater construction

Use clean, uncoated, known mild-steel offcuts from a steel service center or fabrication shop: 1/8–1/4 in (3–6 mm) plate, angle, flat bar and coupons. Offcuts from known jobs are often economical; request permission and price, not assumed free access. Practice arc starts, straight beads, restarts, T/lap and butt joints on coupons; section, inspect and destructively compare non-service coupons. Learn to distinguish fusion, slag inclusions, undercut, cracks and porosity; a pretty bead is not qualification. 3/32 in E6013 and appropriately stored 3/32 or 1/8 in E7018 are cheap practice consumables; match actual machine and manufacturer instructions. Use proper PPE, ventilation/fume extraction, fire prevention, dry electrical setup and avoid unknown coatings, galvanized steel, painted/plated stock, closed containers and combustible residues. Stainless fumes can contain Cr(VI); nickel electrodes bring nickel exposure. Do not use stainless or cast iron as the first practice material; use training coupons only, not critical combustion containment, load-bearing or pressure parts. A later supervised sacrificial known-grade casting coupon is distinct from an appliance repair.

## 6. Costs: observed retail references and scenario arithmetic

USD retail snapshots retrieved for comparison; tax, delivery, local availability and quote terms not verified. Prices can change. No shopping recommendation or supplier contract is implied. Use stock dimensions, usable area, mass, cutting and preparation rather than raw price per pound alone.

| Stock or consumable | Observed price and quantity | Comparison |
|---|---:|---|
| A36 plate 1/4 in, 12 × 12 in | $25.84 | ~10.2 lb, $2.53/lb |
| A36 plate 1/4 in, 24 × 48 in | $172.57 | 8 ft², ~$21.57/ft² |
| 310 sheet (listed 310, not a guaranteed 310S cert), 0.06 in, 12 × 12 in | $342.06 | ~2.42 lb, specialty retail premium |
| Same 310, 24 × 48 in | $1157.51 | 8 ft², $144.69/ft²; 0.06-in stock is NOT an equivalent mechanical substitute for 1/4-in steel |
| Gray iron Class 40, 1.5-in square × 12 in | $48.00 | 7.2 lb, $6.67/lb; stock machining allowance, not sheet |
| Ductile 65-45-12 rectangular plate/bar, 253 MA plate | quote required | no confirmed like-for-like small quantity price; use dimensioned supplier requests |
| K-23 insulating brick, 9 × 4.5 × 2.5 in | $5.69 each | face area 40.5 in², ~$20.23/ft² ignoring joints/waste; verify manufacturer and rating |
| E6013 / E7018, 2 lb retail pack | $12.99 | $6.50/lb; larger E7018 pack observed $34.99/10 lb |
| ENi-CI cast iron electrode | $28/lb | supplier listing, quantity terms to verify |
| ENiFe-CI Ni-55 electrode | $30.99–37.99/lb | about 5–6× the 2-lb mild steel pack unit cost |

Price evidence: [A36](sources/retail-a36.md), [310](sources/retail-310.md), [gray bar](sources/retail-gray-bar.md), [firebrick](sources/retail-k23.md), [mild-steel rods](sources/retail-steel-rods.md), [Ni-CI](sources/retail-ni99.md), [NiFe-CI](sources/retail-ni55.md). [Ductile plate listing](sources/retail-ductile.md) requires a quote and does not confirm comparable cut dimensions. [Stock-form availability](sources/industrial-tube-cast-stock.md) includes rectangular gray/ductile products with cleanup allowance. Quotes for 253 MA plate and matching rods remain missing. Retail 310 price is a small-quantity premium, not a stainless mill price.

An area-only comparison for a hypothetical 8 ft² panel inventory (not heater dimensions): 8 ft² of the listed A36 plate = $173; 29 nominal brick faces cover 8 ft² on paper (ceiling of 1152/40.5), costing $165.01, giving ~$338 before cuts, dense hot-face, mortar, anchors, delivery and waste. The specialty 310 sheet inventory alone is $1,158. Actual liner internal area and steel external area differ, bricks need layout/cutting, and this is not an installed bill of materials. Example mild-steel consumables budget: two 2-lb packs ($26) plus an assumed $15–40 for cutting/grinding = $41–66; the corresponding small material-only basket is $214–239 bare or $379–404 with insulating bricks. No tools/PPE, flue, labor, dense refractory, joints, shop overhead or inspection included.

Fabrication labor sensitivity (assumed rates, not local quotes): 4–8 billed hours × $60–120/h = $240–960, in addition to material and consumables. Include drawing preparation, setup, fit-up, cut/bend, weld, distortion rework and inspection; liner work adds independent labor and dry-out. New castings require foundry quotations for pattern/tooling, minimum pour/order, finishing, machining and inspection. Reclaimed appliance purchase cost alone omits transport, disassembly, replacement parts and examination; a repair using 1 lb nickel filler plus assumed 2–5 skilled hours at $60–120/h is $148–638 before crack preparation, temperature control, machining and tests. Repair could exceed the price of an intact replacement; no used-appliance or foundry price was verified. Ask for actual quotes rather than asserting a cost ratio or fabricated lifetime payback. Life-cycle model: installed cost + replacements + inspection + downtime + disposal (discount if comparing over long periods); lifetimes not yet known.

## 7. Qualification gates and next investigation

1. Select a published geometry and identify every hot face, external shell, joint, baffle support and gas seal; record drawing revision, dimensions and boundary conditions. Extract component temperatures separately from gas temperatures. Compare liner/no liner only after maintaining flow geometry or documenting its change.
2. Obtain material and refractory datasheets for the actual lots, hot-strength/creep and thermal expansion data, weld consumable data, hot-face chemistry/abrasion/thermal shock guidance, and local fabrication/foundry quotes. Use thermal/structural analysis with temperature-dependent properties, contact, supports, creep/buckling, corrosion allowance, and cyclic stresses. Do not extrapolate brake or manifold life to wood-fired use.
3. On non-service coupons, characterize dimensional changes, mass changes (separate oxide spall collected from remaining metal), remaining thickness, crack initiation and joint condition under defined controlled exposure; test relevant atmospheres and realistic temperature cycling with competent supervision. For an appliance, require separate professionally reviewed gas integrity, flue draft/CO, fire clearances, weather and thermal safety evaluation, including liner-failure conditions, before firing or relying on it for occupied-space heat. Outdoor does not eliminate fire or CO risk, particularly under roofs or near openings.
4. Keep records of grade, geometry, weld process/qualification, time-temperature histories, atmosphere, number and duration of cycles, surface loss, deflection, cracks, uncertainty and cost. Compare matched test conditions and retain failures; no universal safe steel thickness, lifespan, maximum operating temperature or firing schedule is established.

**Current conclusion:** use low-carbon steel to learn SMAW on coupons and investigate a lined mild-steel shell as the economically plausible fabricated architecture. Compare refractory risers and hot-face baffles before paying for exotic plate. Cast iron is attractive for known, suitably rated cast parts or intact appliances, not as the default sheet-like fabrication route. Heat-resistant stainless may be justified for small, replaceable hot parts after the service-temperature and creep problem is defined.
