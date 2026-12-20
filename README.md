 # Passive Cooling of Top-Floor Rooms in Hyderabad

Building-physics simulation study comparing how severely unconditioned top-floor residential rooms overheat in Hyderabad under bare **Reinforced Cement Concrete (RCC)** versus **corrugated galvanized iron (GI) metal-sheet** roofs—and testing whether a low-cost **raised ventilated shade roof + night-flush ventilation** outperforms **fresh and dust-aged cool-roof paint** during peak May heatwaves.

## Research Question
> During Hyderabad's hottest 14-day May heatwave, how severely do non-AC top-floor rooms (150 mm RCC vs. 0.45 mm corrugated GI metal sheet) overheat, and can a cheap ventilated shade roof combined with night-flush ventilation outperform fresh and dust-aged cool-roof coatings?

## 10-Case Simulation Matrix
Both roof baselines (**A: 150 mm RCC slab**, **B: 0.45 mm corrugated GI metal sheet**) are evaluated across five scenarios on an identical `4.0 m × 3.5 m × 3.0 m` Hyderabad top-floor bedroom:

| Case ID | Scenario | Key EnergyPlus Modification |
|---|---|---|
| **C0** | Bare Baseline | Bare RCC (`SR = 0.20, TE = 0.90`) or Bare GI (`SR = 0.35, TE = 0.28`); daytime infiltration `0.75 ACH` |
| **C1** | Fresh Cool-Roof Paint | Reflective acrylic coating (`SR = 0.78, TE = 0.85`), exceeding Telangana Cool Roof Policy minimums |
| **C2** | Dust-Aged Cool-Roof Paint | Soiled reflectance `SR = 0.50` (sensitivity sweep `0.40–0.60`), `TE = 0.85` |
| **C3** | Raised Ventilated Shade Roof | Detached opaque canopy (`0.80 m` air gap, solar transmittance `0.00`) via `Shading:Building:Detailed` |
| **C4** | Shade Roof + Night-Flush Ventilation | Same `0.80 m` shade roof + `5.0 ACH` overnight cross-ventilation (`21:00–06:00` when `T_out < T_in`) |

## Evaluation Metrics
All indoor metrics use **Zone Operative Temperature (`T_op`)** to capture both air temperature and radiant heat from the hot ceiling:
1. **Peak Indoor Operative Temperature (°C)** across the 14-day window.
2. **IMAC-NV Adaptive Discomfort Hours** above the 90% and 80% acceptability upper limits (Manu et al., 2016; NBC 2016), with `T_rm` capped at `31.0 °C` when extreme May heat exceeds model bounds (cross-checked against IMAC-R, Rawal et al., 2022).
3. **Severe Heat-Stress Degree-Hours (`DH > 35 °C`)**: $\sum \max(0, T_{\text{op}} - 35)$ over 336 hours.
4. **Nighttime Sleep-Window Mean Temperature (`22:00–06:00`)** to isolate thermal-mass heat lag in RCC vs. metal roofs.

## Hypotheses
* **H1:** Bare metal-sheet rooms reach higher daytime peak `T_op`, while bare RCC rooms stay warmer during the `22:00–06:00` sleep window.
* **H2:** Urban dust aging (`SR 0.78 → 0.50`) erases a substantial share of cool-roof discomfort savings.
* **H3:** On RCC roofs, raised shade + night-flush (`C4`) beats dust-aged cool-roof paint (`C2`) on both daytime peak and nighttime sleep temperatures.
* **H4:** On thin metal-sheet roofs, night-flush ventilation adds minimal extra gain over shading alone (`C3` vs. `C4`) due to low thermal mass.

## Repository Structure
```text
hyd-passive-cooling/
├── README.md                    # Research scope, 10-case matrix & hypotheses
├── docs/
│   └── inputs_and_sources.md    # Locked physical parameters, units & citations
├── weather/
│   └── *.epw                    # Hyderabad TMYx (2011–2025) weather file
├── idf/                         # Programmatically generated EnergyPlus 26.2.0 models
├── notebooks/                   # Google Colab simulation & plotting notebooks
└── results/                     # Summary CSV tables and paper figures
