# Inputs & Sources — Hyderabad Passive Cooling

## 1. Envelope Materials
| Assembly | Layer (Outside to Inside) | Thickness (m) | Conductivity $k$ (W/m·K) | Density $\rho$ (kg/m³) | Specific Heat $c_p$ (J/kg·K) | Source, Table & Page |
|---|---|---|---|---|---|---|
| **RCC Roof (Baseline A)** | Outer cement mortar / screed | 0.020 | 0.719 | 1648 | 920 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |
| **RCC Roof (Baseline A)** | Reinforced cement concrete (RCC) | 0.150 | 1.580 | 2288 | 880 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |
| **RCC Roof (Baseline A)** | Interior cement plaster | 0.012 | 0.721 | 1762 | 840 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |
| **Metal Roof (Baseline B)** | Corrugated galvanized steel / iron sheet | 0.00045 *(Standard local practice)* | 45.28 | 7824 | 500 | ASHRAE 2005 Handbook of Fundamentals |
| **Exterior Wall** | Exterior cement plaster | 0.015 | 0.721 | 1762 | 840 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |
| **Exterior Wall** | Burnt clay brick masonry | 0.230 | 0.980 | 1920 | 800 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |
| **Exterior Wall** | Interior cement plaster | 0.012 | 0.721 | 1762 | 840 | Eco-Niwas Samhita (ENS) 2024, Table 46, p. 63 |

## 2. Roof Surface Optical Properties
| Case | Solar Reflectance | Solar Absorptance | Thermal Emittance | Dust / Aging Note | Source |
|---|---|---|---|---|---|
| **C0: Bare RCC Roof** | 0.20 | 0.80 | 0.90 | Untreated conventional roof baseline; policy states regular roofs reflect ~20% of sunlight. | Telangana Cool Roof Policy 2023–2028 (MA&UD); ASHRAE HOF |
| **C0: Bare Corrugated GI / Metal Sheet** | 0.35 | 0.65 | 0.28 | Unpainted metallic steel has low thermal emittance (< 0.30); outdoor oxidation lowers reflectance from shiny GI (~0.60) to ~0.25–0.40. | BlueScope Steel Technical Bulletin (ASTM C1371 / E1980); ASHRAE HOF |
| **C1: Fresh Cool-Roof Paint** | 0.78 | 0.22 | 0.85 | Day-1 white acrylic reflective coating exceeding policy minimums (SR ≥ 0.70, TE ≥ 0.75); ~3–5 year recoating cycle (~₹300/m²). | Telangana Cool Roof Policy 2023–2028 (MA&UD); BEE ENS 2024, Annexure 8 |
| **C2: Dust-Aged Cool-Roof Paint** | 0.50 *(sweep: 0.40–0.60)* | 0.50 *(sweep: 0.60–0.40)* | 0.85 | Urban dust and black carbon degrade reflectance by ~0.15–0.30 over 1–3 dry seasons without washing; emittance stays largely stable. | Sleiman et al. (2014), *Solar Energy Materials & Solar Cells* 122 (LBNL); LBNL Heat Island Group |

## 3. Passive Retrofit Benchmarks
| Parameter | Baseline Value | Low–High Range | Justification / Source |
|---|---|---|---|
| **Raised Ventilated Shade Roof — Air-Gap Height** | 0.80 m | 0.40 – 1.50 m | Open-sided parasol/double roofs with air gaps ≥ 0.4 m maintain near-ambient airflow under the canopy and decouple shade heat capacity from the slab. Source: Agrawal et al. (2024, IIT Roorkee); García-Solórzano et al. (2020). |
| **Raised Ventilated Shade Roof — Solar Transmittance** | 0.00 *(opaque sheet/mat)* | 0.00 – 0.20 *(opaque to 80–90% agro-shade net)* | Solar transmittance controls parasol heat-gain reduction; modeled via EnergyPlus `Shading:Building:Detailed`. Source: Agrawal et al. (2024, IIT Roorkee). |
| **Daytime Closed-Window Infiltration** | 0.75 ACH | 0.50 – 1.00 ACH | Windows stay closed during peak Hyderabad afternoon heat ($T_{\text{out}} > T_{\text{in}}$) to block convective heat gain `[Assumption]`. |
| **Night-Flush Cross-Ventilation (21:00–06:00, $T_{\text{out}} < T_{\text{in}}$)** | 5.0 ACH | 3.0 – 8.0 ACH | Natural night purge through operable windows aligned with BEE ENS 2024 (`WFR_op ≥ 16.66%`); modeled via `ZoneVentilation:DesignFlowRate`. Source: BEE ENS 2024, Annexure 7 & Table 8. |

## 4. Overheating & Comfort Standard
| Metric | Equation / Cutoff | Valid Range & Edge Cases | Source |
|---|---|---|---|
| **IMAC-NV (Primary)** | $T_{\text{neutral}} = 0.54 \times T_{\text{rm}} + 12.83$ (°C); 90% upper limit = $T_{\text{neutral}} + 2.38$ °C; 80% upper limit = $T_{\text{neutral}} + 4.10$ °C (on Zone Operative Temperature) | Valid for 30-day outdoor running mean $T_{\text{rm}} \in [12.5, 31.0]$ °C. When Hyderabad May $T_{\text{rm}} > 31.0$ °C, cap $T_{\text{rm}}$ at 31.0 °C (capped 90% upper limit = 31.95 °C) and pair with `DH > 35 °C`. | Manu et al. (2016), *Building and Environment* 98, pp. 55–70; NBC 2016 |
| **IMAC-R (Reference Cross-Check)** | Yearlong Indian residential field study showing >80% neutrality across 16.3–35.0 °C (~2.1 °C warmer than commercial IMAC-NV) | Valid for $T_{\text{rm}} \in [5.5, 33.0]$ °C across five Indian climate zones. | Rawal et al. (2022), *Building and Environment* 219, 109187 |
| **Severe Heat-Stress (`DH > 35 °C`) & Sleep-Window Mean (22:00–06:00)** | $\text{DH}_{35} = \sum \max(0, T_{\text{op}} - 35.0)$ over all 336 hours; plus mean $T_{\text{op}}$ from 22:00 to 06:00 | No upper $T_{\text{rm}}$ ceiling; isolates daytime spikes (GI metal) and nighttime radiant heat lag (RCC). | Study-defined metrics `[Assumption]` |

## 5. Control Room, Glazing & Simulation Setup
| Category | Parameter | Baseline Value | Basis / Source |
|---|---|---|---|
| **Room Geometry** | Interior dimensions | 4.0 m × 3.5 m × 3.0 m high (14.0 m² floor, 42.0 m³ volume) | Standard Hyderabad top-floor bedroom `[Assumption]` |
| **Boundary Conditions** | Surface exposure | Roof, South wall, West wall = Exterior (sun + wind); North wall, East wall, Floor = Adiabatic | Corner top-floor room capturing peak South/West afternoon sun `[Assumption]` |
| **Adiabatic Thermal Mass** | Floor slab & interior partitions | Floor: 0.010 m tile + 0.020 m mortar + 0.150 m RCC; Interior walls: 0.012 m plaster + 0.115 m half-brick + 0.012 m plaster | Uses Table 1 Indian material properties `[Assumption]` |
| **Window & Shading** | Glazing, size & overhang | One 1.2 m × 1.2 m (1.44 m²) single-clear window on South wall with 0.45 m overhang (`chajja`); $U = 5.8$ W/m²·K, $\text{SHGC} = 0.81$ | Standard Indian single-glazed window (BEE ENS / ASHRAE) |
| **Internal Heat Gains** | Occupants, light & fan | 2 people (19:00–07:00, 90 W/person) & 1 person (07:00–19:00, 100 W/person); 15 W LED (18:30–23:00); 45 W ceiling fan (12:00–07:00); zero AC | Non-AC residential profile `[Assumption]` |
| **Simulation Engine** | Solver, weather & RunPeriod | EnergyPlus 26.2.0, `ConductionTransferFunction`, 6 timesteps/hr, Hyderabad TMYx 2011–2025 EPW, hottest 14-day May window | Standard EnergyPlus settings (exact May dates logged from EPW script) |

## 6. Locked Research Question & 10-Case Matrix
> **Research Question:** During Hyderabad's hottest 14-day May heatwave, how severely do unconditioned top-floor residential rooms (150 mm RCC concrete vs. 0.45 mm corrugated GI metal sheet) overheat, and can a low-cost raised ventilated shade roof combined with night-flush ventilation outperform fresh and dust-aged cool-roof coatings?

| Case ID | Scenario | EnergyPlus Parameter Configuration (Tested on Both RCC & GI Metal Baselines) |
|---|---|---|
| **C0** | Bare Baseline | Bare RCC (SR = 0.20, SA = 0.80, TE = 0.90) or Bare GI Metal (SR = 0.35, SA = 0.65, TE = 0.28); infiltration = 0.75 ACH |
| **C1** | Fresh Cool-Roof Paint | Day-1 white acrylic cool-roof coating (SR = 0.78, SA = 0.22, TE = 0.85); infiltration = 0.75 ACH |
| **C2** | Dust-Aged Cool-Roof Paint | Dust-soiled coating after 1–3 dry seasons (SR = 0.50, SA = 0.50, TE = 0.85; sweep SR = 0.40, 0.60); infiltration = 0.75 ACH |
| **C3** | Raised Ventilated Shade Roof | Bare roof + detached opaque canopy raised 0.80 m above roof (`Shading:Building:Detailed`, transmittance = 0.00); infiltration = 0.75 ACH |
| **C4** | Shade Roof + Night-Flush Ventilation | Same 0.80 m shade roof + 5.0 ACH overnight cross-ventilation (21:00–06:00 when $T_{\text{out}} < T_{\text{in}}$ via `ZoneVentilation:DesignFlowRate`) |

## 7. Primary References
- **Table 1:** BEE Eco-Niwas Samhita (ENS) 2024 (Table 46, p. 63); IS 1661 (Cement Plaster); IS 1077 (Burnt Clay Bricks); NBC 2016; CPWD Specifications; ASHRAE 2005 Handbook of Fundamentals.
- **Table 2:** [Telangana Cool Roof Policy 2023–2028](https://www.scribd.com/document/735056089/Cool-Roof-Policy); [BEE ENS 2024 Annexure 8](https://beeindia.gov.in/WriteReadData/L45218/0405504518282114.pdf); [Sleiman et al. (2014), LBNL](https://energyanalysis.lbl.gov/publications/soiling-building-envelope-surfaces-0); [LBNL Heat Island Group](https://heatisland.lbl.gov/coolscience/cool-roofs); [BlueScope Steel Technical Bulletin](https://dashboard.bluescope.co.za/_media/resource/6149b45ab7c70-baa458053cf860a30ce52b4f3742f022f68414bf.pdf); [IIIT-H / ASCI / NRDC (2018)](https://iiphg.edu.in/images/pdfs/NRDC/cool-roofs-2018.pdf).
- **Table 3:** [Agrawal et al. (2024, IIT Roorkee)](https://www.researchgate.net/publication/383068680_Thermal_performance_of_shaded_roofs_investigating_the_impact_of_material_properties_and_efficacy_of_building_performance_simulation); [BEE ENS 2024 Annexure 7 & Table 8](https://beeindia.gov.in/WriteReadData/L45218/0405504518282114.pdf).
- **Table 4:** [Manu et al. (2016) — IMAC](https://indiacoolingcoalition.org/wp-content/uploads/2020/12/1-s2.0-S0360132315302171-main.pdf); [Rawal et al. (2022) — IMAC-R](https://www.researchgate.net/publication/360729996_Adaptive_thermal_comfort_model_based_on_field_studies_in_five_climate_zones_across_India); [TERI / NBC 2016 Thermal Comfort Reference](https://www.teriin.org/sites/default/files/2021-11/Thermal-Comfort-Prescription.pdf).
