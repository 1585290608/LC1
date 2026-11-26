# Week 8 follow-up evidence

25 November 2026. The calculations use the hypothetical 120-person camp and the fixed 2025 local solar time (LST) input year. Equipment sizes, vehicle schedules and fuel deliveries are research assumptions.

## Daily vehicle travel and charging

The Central schedule comprises four light utility EVs, two medium logistics EVs and one mobile emergency support EV. Distance is summed across vehicles with a scheduled mission. Electrical demand is the sum of the saved hourly AC charging loads.

| Day | Light utility (km) | Medium logistics (km) | Emergency support (km) | Fleet total (km) | Charging (kWh AC) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Monday | 230 | 185 | 0 | 415 | 193.21 |
| Tuesday | 230 | 95 | 0 | 325 | 129.62 |
| Wednesday | 230 | 90 | 0 | 320 | 126.09 |
| Thursday | 230 | 185 | 0 | 415 | 193.21 |
| Friday | 230 | 185 | 0 | 415 | 193.21 |
| Saturday | 0 | 0 | 0 | 0 | 0.00 |
| Sunday | 0 | 0 | 20 | 20 | 7.61 |

Across the 365 days, the seven vehicles are scheduled to travel **99,640 km** and request **43,958.70 kWh AC**, or **272.99 km and 120.43 kWh AC per day**. The 720 kWh sum of the provisional vehicle battery ratings describes installed energy capacity. The largest hourly average scheduled charging load is 62.89 kW. [Daily series](fleet_daily_2025.csv) · [Fleet configuration](../../week7/config/fleet.csv) · [Hourly Central load](../../week7/outputs/central_load_8760.csv) · [EV method](../../Dissertation/Methodology.md#25-vehicle-demand-charge-limits-and-mission-feedback)

## Two 20% screening criteria

- **Outage criterion.** Increase every hour of Critical demand by 20% while leaving the other demand tiers at their Central basis and using dynamic EV charging. Pass when Critical energy not supplied (ENS) is at most 10⁻⁷ kWh on all four tested starts. The 24 h and 72 h metrics use the corresponding prefixes of the 168 h traces. All six options passed the shorter windows. C, D, E and F passed at 168 h. [Start-specific results](outage_cases.csv)
- **Annual resource criterion.** Sum the potential wind and solar generation for 8,760 hours before dispatch curtailment and downstream losses, and divide by the **763.901 MWh** of scheduled Central annual electricity demand. The underlying generation profiles incorporate their existing conversion assumptions. A ratio of 120% requires **916.681 MWh** of wind and solar resource potential. E and F passed. Hourly annual delivery and annual demand served were outside the scope of this calculation. [Calculation basis](basis.json) · [Renewable profiles and screening module](../../week7/nextstage/screen.py)

| Option | PV / wind (kW) | BESS nominal energy (kWh DC) | Gross wind and solar (MWh) | Gross / annual demand | Worst 168 h Critical ENS (kWh) | Both criteria |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| A | 50 / 50 | 300 | 243.21 | 31.84% | 1,182.03 | FAIL |
| B | 75 / 75 | 450 | 364.82 | 47.76% | 274.25 | FAIL |
| C | 100 / 100 | 450 | 486.43 | 63.68% | 0.00 | FAIL |
| D | 100 / 100 | 600 | 486.43 | 63.68% | 0.00 | FAIL |
| E | 150 / 200 | 600 | 917.63 | 120.12% | 0.00 | PASS |
| F | 100 / 225 | 600 | 956.38 | 125.20% | 0.00 | PASS |

All six scenarios use the same 100 kW diesel generator, a 90 kW battery power conversion system (PCS), 70% initial battery state of charge (SOC) and 2,000 L of opening diesel with no resupply. Four outages begin at 00:00 LST on 1 January, 1 April, 1 July and 1 October 2025. The vertical axis of the figure is the **largest cumulative 168 h Critical supply shortfall** across these starts. The dashed line marks the 120% annual resource threshold. The figure shows Python screening results. [Figure](../../Image/2026-11-25_Wednesday_Option_Screen/LC1_candidate_3D_explained.png) · [Option summary](candidate_screen.csv)

In the saved diesel-unavailable sensitivity, the worst 168 h Critical ENS for options C, E and F was 1,778.28, 813.83 and 722.02 kWh, respectively. These three cases each had a Critical shortfall on at least one sampled start. [Diesel-unavailable results](no_dg_outage_cases.csv)

## Initial battery charge and fuel sensitivity

A separate comparison used the reference plant (50 kW PV, 50 kW wind, 300 kWh battery, 90 kW PCS and 100 kW diesel generator), unscaled Central demand and 2,000 L opening fuel. Raising initial SOC from 70% to 90% raises stored DC energy from 210 to 270 kWh. In the four saved 168 h windows, Critical ENS was unchanged to 0.01 kWh for January, April and July, and decreased from 622.06 to 619.44 kWh in October. All eight windows consumed the available 2,000 L. These results apply to the tested dispatch and dates. [SOC comparison](seasonal_soc_results.csv) · [Archived 70% SOC reference table](../../week7/nextstage/outputs/mission_readiness_feedback_matrix.csv)

For a battery-only calculation with a 10% final SOC floor and 89.44% discharge efficiency, the 300 kWh system can deliver 160.99 kWh AC from 70% SOC or 214.66 kWh AC from 90% SOC. At a constant 41 kW Critical load this gives about 3.93 h or 5.24 h. The January fuel sensitivity separately recorded 259.58 kWh Critical ENS without resupply, 146.16 kWh with a synthetic 500 L delivery at hour 96 and 208.62 kWh with the same delivery at hour 120. The Critical-only row changes the requested load boundary. The delivery volumes and times have no site logistics evidence. [Battery-only calculation](battery_only_runtime.csv) · [Fuel and priority sensitivities](fuel_and_priority_cases.csv)

## Publication checks

The source manifests passed 8/8 option-screen checks and 7/7 initial-SOC checks. The published aggregate source files are byte-for-byte copies. The daily fleet series was derived from the versioned schedule and hourly load and checked against the existing per-vehicle fixture. Annual resource ratios, worst Critical ENS across the four option starts and the seasonal initial-SOC results were reconciled with their source data. The public baseline passed 142/142 checks, all three EV fixture digests matched, and the Week7Remake and Initial Draft regressions passed 143/143 and 53/53, respectively. [Published file digests](SHA256SUMS.csv)

The figures and tables support discussion of candidate designs. Native MDT execution and a full annual dispatch simulation were outside this review update. The strict integrated D1 benchmark remains **NO-GO / NOT RUN**. [D1 gate record](../../week8/t17_dg_bess_native_v1/D1_GATE_STATUS.json)
