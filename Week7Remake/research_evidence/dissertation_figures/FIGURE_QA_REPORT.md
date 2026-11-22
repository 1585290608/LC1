# Dissertation figure quality and evidence checks

Review date 21 November 2026. The active data baseline is local Git commit `27c48e4` plus the versioned architecture audit. The original selection contained 12 figure designs. The Critical 0/1/2 supplement below adds three figures. Eleven are original renderings from saved tables and one is a byte-identical SVG copy of the architecture audit drawing.

## Inventory scope

| Location | Image and figure files |
| --- | ---: |
| Initial Draft in Git | 32 |
| Week7Remake in Git before this audit | 61 |
| Archived Stage 7 working copy | 45 |
| Archived Stage 7 frozen package | 45 |
| Private research Image and MDT trees | 69 |
| Published-format local research outputs | 15 |
| Local research build source artwork | 79 |
| Located legacy source-map originals in Downloads | 6 |
| **Total inventoried file paths** | **352** |

The inventory has **144 distinct SHA-256 values** and **208 redundant paths** in 73 exact-duplicate groups. The count includes historical figures, plot exports in different formats, diagrams and screenshots in the research scope. Whole reports, slide and page previews, dependency assets and unopened backup ZIPs are out of scope. Absolute private-machine paths are represented by root aliases. `ResearchArchive` is the separate DeepSeek engineering research tree. `ResearchOutputs` and `ArchivedResearchBuild` are the ChatGPT research archive's outputs and local build source folders. `Stage7Archive` refers to the archived complete Stage 7 package. `Downloads` identifies legacy figure files in the migration source map. `LIBRARY_SELECTION` index rows are additional to the original count.

No stand-alone graphics were found in the Minimum Evidence Sprint or in the inspected native Stage 8 directories. Figure 10 summarises saved component benchmark decisions directly from JSON. It does not create or select native measurement traces. The inventory flags 199 original paths with unconfirmed exact plotting inputs or missing provenance, including duplicate legacy copies. A linked companion report does not by itself identify the chart's exact input series. The 31 rights-sensitive or untraced assets marked `DO_NOT_REPUBLISH` were not copied.

## Checks

| Check | Result |
| --- | --- |
| Output formats | **PASS**. 11 embedded-font vector PDFs and 11 PNGs at 2,760 × 1,740 px and 300 dpi. The audit SVG is XML-valid and byte-identical to the versioned original. |
| Reproduction | **PASS**. Two fresh renders produced the same SHA-256 for all 23 selected files in the same Windows environment. Each copied file agrees with the replay hash listed in the index. |
| Layout | **PASS**. Checked the figure set with reduced-size proofs and moved the dispatch and cost legends away from the plotted values. The PDF artwork is scalable and small panels should use full A4 text width. |
| Load figures 02–04 | **PASS**. 12 monthly rows and 8,760 hours per case. Modelled Low, Central and High sum to 682,535.156465, 763,901.095464 and 871,656.369552 kWh respectively. The 15 end uses sum to the Central monthly and annual totals. Month lengths are accounted for in kWh/day. |
| Resource figure 05 | **PASS**. Both frozen series have contiguous indices 1–8,760 and finite values in [0, 1] p.u. Hourly means are 0.126102779 for PV and 0.429182015 for wind. Both profiles express modelled availability before dispatch. |
| Dispatch and outage figures 06–07 | **PASS**. The saved Original winter active-energy ledger reconciles over 168 rows. Critical and total ENS are in kWh, fuel is in L and Critical EA is the fraction of Critical energy served expressed in percent. Tier ENS and EA were recalculated for all six case/window combinations within 10⁻⁷ in the displayed units. |
| Cost and grid figures 08 and A02 | **PASS**. Nine Central points meet the saved annual service screen at 250 kW import and ≤10⁻⁶ kWh annual requested-service shortfall. The grid sensitivity plots seven saved limits per case. The cash proxy and deterministic mean islanded ENS retain their separate definitions. |
| Heating figures 09 and A01 | **PASS**. At the plotted 15.5°C balance point, total annual electricity and heating are conserved within 10⁻⁷ kWh against Original Central. Heating is 72,768 kWh/year and its timing is synthetic. The week plot uses the first 168 saved demand hours. |
| Validation figure 10 | **PASS for faithful transcription**. The DG-only tank state and P2/W2 event/state remain inconclusive. B1/B2 end SOC is derived. B3 had an accepted reserve event while its fixed hourly requirement failed. The D1 saved status records NO-GO, zero native runs and no integrated MOF. |
| Historical preservation | **PASS**. Research graphics were read without changes. Stage 7 rerun was 143/143 and Initial Draft 53/53. Public/full baseline hashes passed 142/142 and 166/166, the private package 367/367, Stage 7 outputs 16/16 in both copies, and Stage 8 historical evidence 324/324. See the independent preservation report for scope. |

All regenerated plots share a British English style, fixed 2025 LST where applicable, explicit electrical/energy units, and a consistent palette for technology, load categories and cases. The architecture shows a functional model and energy flow. Figure 10 describes the scope of reported validation, including unresolved physical states. Neither graphic implies commissioning, uninterrupted service or grid-forming proof.

## Reproduction

Run from the Week7Remake directory using the existing Python 3.12 environment with Matplotlib. Use a fresh temporary directory. The script opens destination files exclusively.

```powershell
$env:PYTHONDONTWRITEBYTECODE = '1'
$figureReplay = Join-Path ([IO.Path]::GetTempPath()) ("LC1-figure-replay-" + [guid]::NewGuid().ToString("N"))
python -B -m research_evidence.dissertation_figures.build_figure_library --output-dir $figureReplay
```

The script reads frozen CSV/JSON and the new architecture SVG. It does not run a simulation. Use the index to compare the SHA-256 for the PNG, PDF and SVG results. Rendering by a different Matplotlib or font build may change file bytes while preserving the numerical input.

[Inventory](FIGURE_INDEX.csv) · [Captions](FIGURE_CAPTIONS.md) · [Figure choices](FIGURE_SELECTION.md) · [Architecture preservation and tests](../islanded_architecture_gate/PRESERVATION_AND_TEST_REPORT.md)

## Critical 0/1/2 figure supplement

Figures 03a, A03 and A04 are the original 3,600 × 2,100 PNGs at 300 dpi supplied in the local LC1 Critical 0/1/2 image package. The ZIP SHA-256 is `c0e055290e0106541b670609ba5c7e9deeaf2c3cca1f34b4961f26ac6b1e6926`. The three SHA-256 values in the figure index match their ZIP entries. The supplied CSV (SHA-256 `c7c2b78b9197aba62afd26279f87a358996b660ee75bfcf82aa3af535a9d73d4`) and package readme are preserved byte for byte. The original library above retains its own reproduction workflow. These three PNGs are raster originals and were verified directly against the CSV by checking the chart geometry against calibrated axis ticks. [Index](FIGURE_INDEX.csv) · [Supporting CSV](02_Load_Modelling/data/LC1_monthly_critical012_breakdown.csv) · [Package readme](02_Load_Modelling/data/README.txt)

| Check | Result |
| --- | --- |
| Calendar and totals | **PASS**. The 8,760 saved hourly LST load rows independently reproduce the 12 frozen monthly totals. The supplied CSV matches monthly Central total and EV charging within 0.000364 kWh, below half of the 0.001 kWh reporting precision. The rounded monthly CSV totals sum to 763,901.094 kWh. The authoritative annual total remains 763,901.095464 kWh. |
| Critical split | **PASS**. Each month exactly matches 600 kWh/day for command and communications, 240 kWh/day for dedicated cooling and refrigeration, and 72 kWh/day for security, each multiplied by the month length. Together they reproduce 912 kWh/day and 332,880 kWh/year of existing Critical demand. |
| Remaining end uses and shares | **PASS**. Other Auxiliary reconciles within 10⁻¹¹ kWh and the five groups sum to the supplied monthly total within 10⁻¹¹ kWh. Shares match group energy divided by monthly total and sum to 100% at floating-point precision. |
| PNG geometries | **PASS**. All 120 cumulative bar boundaries and 36 line markers agree with the CSV to within one image pixel against the tick calibration. The maximum discrepancies are 0.73 px for the absolute-energy bars, 0.57 px for the shares and 0.61 px for the lines. |
| Figure limitations | The line PNG lacks an explicit vertical-axis unit. The caption states kWh per calendar month. The legend overlays part of the Auxiliary area in the bar charts. The dataset remains available for exact values. |

Critical 0/1/2 are presentation groups of the original Critical tier. The study still uses the original Critical, Auxiliary and EV dispatch tiers. [Frozen monthly source](../temperature_driven_load_calibration/monthly_baseline.csv) · [Saved hourly Central loads](../../week7/outputs/central_load_8760.csv)

## Corrected monthly electricity figures | 22 November 2026

The corrected ZIP has SHA-256 `eb1f9e1ff07dd1bc55678e7e2b9f782464e67d8e1b3c5e3994405c5fc25b2f1c`. All 13 entries covered by the supplied manifest matched. The six figure files and three data files are preserved byte for byte. The ZIP, the package generator, its validation report and its console output remain with the source package. The checks below were performed independently from the six source figures, the three CSVs and the preserved repository data. [Figure index](FIGURE_INDEX.csv) · [Frozen monthly baseline](../temperature_driven_load_calibration/monthly_baseline.csv) · [Packaged reporting source](02_Load_Modelling/data/LC1_monthly_energy_2025_source.csv)

| Check | Result |
| --- | --- |
| Calendar and hourly cross-check | **PASS**. The Low, Central and High hourly records each contain 8,760 consecutive 2025 LST intervals. Their monthly totals match the respective frozen monthly totals, including the 28-day February. |
| Heatmap | **60/60 PASS**. All 12 months × 5 groups are finite and non-negative. Each month is independently normalised by its day count. January Critical is 912 kWh/day, January electric heating is 288 kWh/day and non-critical cooling is 48 kWh/day in June, July and August. The maximum per-cell difference against the frozen data is 0.000012134 kWh/day. The largest difference in monthly energy back-calculated from the daily cells is 0.000364010 kWh. |
| Stacked energy | **PASS**. All five groups reconcile and the maximum difference for any of the 12 monthly totals is 0.000364 kWh. The frozen Central annual demand is 763,901.095464 kWh, while the sum of the rounded reporting-table months is 763,901.094 kWh. The 0.001464 kWh difference is due to 0.001 kWh/month reporting precision. |
| Demand scenarios | **36/36 PASS**. The Low, Central and High reporting-source points differ from the frozen monthly daily means by at most 0.000016101 kWh/day. The Central reference is 2,092.879714 kWh/day from the frozen data and 2,092.879710 kWh/day from the packaged source, both 2,092.88 kWh/day at figure precision. |
| PNG and PDF content | **PASS**. At 300 dpi, the 48 non-zero stack boundaries and 36 scenario markers in each format agree with their inputs within 2 pixels after calibrating the axes. The Central annual-mean line was checked separately. All 60 heatmap colours agree with the CSV in both formats, and the 60 PDF cell labels match the CSV rounded to whole kWh/day. The heatmap colour bar is in kWh/day. All 12 PDF stack labels match at 0.1 MWh/month precision. |
| Format and selection | **PASS with format note**. The two non-heatmap PDFs use vector artwork. The heatmap PDF has vector text and axes with embedded raster colour fields for the cells and colour bar. The PNGs preserve the original 300 dpi exports. Figure 03b replaces the detailed Figure 03 in the main-text selection. Figure 03 stays available for detail. S03 overlaps that figure and S04 overlaps Figure 04, so both are supporting options. |

These figures use saved modelled electricity demand. Other Auxiliary excludes electric heating and non-critical cooling, which are shown separately. EV charging refers to the saved annual scheduled load. [Heatmap CSV](02_Load_Modelling/data/LC1_monthly_end_use_heatmap_kWh_per_day.csv) · [Stacked CSV](02_Load_Modelling/data/LC1_monthly_end_use_stacked_MWh.csv)
