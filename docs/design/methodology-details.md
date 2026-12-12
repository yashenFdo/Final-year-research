# Methodology Details (Technical Design)

> **Status:** Working draft for team discussion. This document makes the methodology in [Section 4](../proposal/04-methodology.md) concrete enough to implement. Items marked **[Decision]** need team or supervisor agreement before work starts. Dataset IDs refer to the Google Earth Engine (GEE) catalogue and should be checked when first used. Citation numbers such as [11] refer to the [proposal references](../proposal/07-references.md).

---

## 1. Research Questions

The framework is evaluated against these questions, so the thesis reports results and not only maps.

| ID | Question | How it is answered |
|---|---|---|
| **RQ1** | Which ML algorithm (RF, GB, XGBoost) gives the most reliable flood and landslide susceptibility for the Central Province under **spatial** cross-validation? | §5, §8 |
| **RQ2** | Does a drainage-connectivity compound index identify Cyclone Ditwah impact locations better than simple averaging or maximum of the two susceptibility maps? | §6, §8.3 |
| **RQ3** | Does adding a rainfall-responsive update improve the identification of affected areas during an extreme event compared with the static compound map? | §7, §8.3 |
| **RQ4** | How many residential buildings, and which Grama Niladhari (GN) divisions, fall into high compound-hazard exposure under normal and extreme rainfall? | §9 |

---

## 2. Study Area and Spatial Setup

| Item | Choice |
|---|---|
| Study area | Central Province: Kandy, Matale, Nuwara Eliya districts |
| **Pilot area** | **Kandy district first.** Build and validate the full pipeline there, then extend to Matale and Nuwara Eliya |
| Coordinate system | SLD99 / Sri Lanka Grid 1999 (**EPSG:5235**) for analysis; WGS84 (EPSG:4326) in GEE |
| Resolution | **30 m** for all model rasters |
| Reporting units | Grama Niladhari (GN) divisions and DS divisions (admin boundaries from Survey Department / HDX) |

---

## 3. Data Sources

### 3.1 Conditioning factors

| Factor | Source | GEE ID / origin | Used in |
|---|---|---|---|
| Elevation | Copernicus DEM GLO-30 (better than SRTM/ASTER in steep terrain) | `COPERNICUS/DEM/GLO30` | Flood, Landslide |
| Slope, aspect, plan & profile curvature | Derived from DEM | — | Landslide (slope also Flood) |
| TWI (Topographic Wetness Index) | Derived from DEM | — | Flood, Landslide |
| SPI (Stream Power Index) | Derived from DEM | — | Landslide |
| **HAND** (Height Above Nearest Drainage) | MERIT Hydro `hnd` band, or derived from DEM | `MERIT/Hydro/v1_0_1` | **Flood (key predictor)** |
| Drainage density, distance to stream | Derived stream network (flow accumulation threshold) | — | Flood, Landslide |
| Distance to road | OpenStreetMap roads | OSM extract (Geofabrik) | Landslide |
| Land cover | ESA WorldCover 10 m (2021); Dynamic World for change | `ESA/WorldCover/v200`, `GOOGLE/DYNAMICWORLD/V1` | Flood, Landslide |
| NDVI | Sentinel-2 median composite (dry-season) | `COPERNICUS/S2_SR_HARMONIZED` | Landslide |
| Lithology / geology | GSMB 1:100,000 geology maps (digitise if needed) | GSMB | Landslide |
| Soil properties (clay, sand, depth) | SoilGrids 250 m | `projects/soilgrids-isric/...` | Landslide, Flood |
| Long-term mean annual rainfall | CHIRPS climatology 2001–2024 | `UCSB-CHG/CHIRPS/DAILY` | Flood, Landslide (static only) |

### 3.2 Rainfall (dynamic component)

| Product | Resolution | GEE ID | Role |
|---|---|---|---|
| CHIRPS Daily | ~5.5 km, daily, ~1 month latency | `UCSB-CHG/CHIRPS/DAILY` | Climatology, percentile thresholds, historical events |
| GPM IMERG V07 | ~11 km, 30-min, near-real-time | `NASA/GPM_L3/IMERG_V07` | Antecedent and current rainfall for the dynamic update |
| Local gauges (if obtainable) | Point | Department of Meteorology / NBRO | Bias-checking satellite rainfall |

### 3.3 Exposure

| Data | Source | Notes |
|---|---|---|
| Building footprints | **Google Open Buildings v3** (`GOOGLE/Research/open-buildings/v3/polygons`) **+ OSM buildings** | Merge; OSM alone is incomplete in rural Matale / Nuwara Eliya |
| Population | WorldPop 100 m | Optional: people exposed, not only buildings |
| Admin units | GN / DS division boundaries | For aggregation and reporting |

### 3.4 Hazard inventories (training and validation)

| Inventory | Source | Notes |
|---|---|---|
| Landslides | **NBRO landslide inventory** (request early; highest priority) | Need point/polygon **with dates** |
| Landslides (supplement) | Sentinel-2 change detection (NDVI drop + bare-soil + slope mask), visual check in Google Earth | Cloud cover in monsoon limits this; use post-event clear scenes |
| Floods | **Sentinel-1 SAR** change detection (`COPERNICUS/S1_GRD`), DMC flood records, news/UN reports | See §4.2 for limitations |
| Event test set | **Cyclone Ditwah (late Nov 2025)** flood and landslide locations | Held out from training (see §8.3) |
| Reference maps | NBRO Landslide Hazard Zonation maps (1:10,000) | Agreement check, not ground truth |

---

## 4. Pre-processing and Inventory Building

### 4.1 Raster stack

1. Export all factors from GEE at 30 m in EPSG:5235, clipped to the province with a 2 km buffer (to avoid edge effects in flow routing).
2. Hydrologically condition the DEM (fill/breach depressions) with WhiteboxTools or pysheds.
3. Derive D8 flow direction, flow accumulation, stream network (threshold to be tuned against OSM waterways), then slope, curvature, TWI, SPI, distance-to-stream, drainage density.
4. Check multicollinearity: drop or merge factors with |Pearson r| > 0.7 or VIF > 10.
5. Store the final stack as one multi-band GeoTIFF per district plus a `factors.yaml` describing each band.

### 4.2 Sentinel-1 flood mapping

- **Method:** pre-event vs post-event VV (and VH) backscatter, ratio/difference image, **Otsu** threshold (or fixed −3 dB change), following the approach in [23].
- **Masks:** permanent water (JRC Global Surface Water, `JRC/GSW1_4/GlobalSurfaceWater`), slope > 5°, **HAND > 15 m**, and SAR layover/shadow areas.
- **Known limitation (state openly in thesis):** Central Province floods are often short-lived and confined to narrow valleys; Sentinel-1's 6–12-day revisit and steep-terrain geometry will miss many of them. Valley-floor floods (e.g., Mahaweli lowlands, Ditwah) are the realistic target.

### 4.3 Sentinel-2 landslide mapping (supplement)

- Pre/post-event cloud-masked composites; flag pixels with NDVI drop > 0.3 **and** slope > 15° **and** new bare soil.
- Remove false positives (agriculture, construction) by visual inspection in Google Earth / Sentinel-2 true colour.

### 4.4 Training samples

| Item | Landslide model | Flood model |
|---|---|---|
| Positive samples | Landslide points/polygon centroids (pre-2025 events) | Flood pixels from S1 + DMC records (pre-2025) |
| Negative samples | Random points with slope > 5°, ≥ 500 m from any landslide | Random points with HAND > 20 m or never inundated, ≥ 500 m from flood pixels |
| Ratio | 1 : 1 (test 1 : 2 sensitivity) | 1 : 1 |
| Thinning | Keep one sample per 30 m cell; thin clustered points | Same |

---

## 5. Single-Hazard Susceptibility Models

- **Algorithms:** Random Forest, Gradient Boosting, XGBoost. Logistic Regression as a simple baseline.
- **Tuning:** randomised search inside the training folds only.
- **Validation:** **spatial block cross-validation** (e.g., 5 km × 5 km blocks, 5 folds via `GroupKFold`). Random splits overstate AUC because neighbouring cells are near-duplicates. Report both, and say why the spatial one is the honest number.
- **Output:** probability maps `S_L` (landslide) and `S_F` (flood) in [0, 1].
- **Explainability:** SHAP values per model. Report global factor importance and dependence plots (e.g., how slope and HAND drive predictions). This also checks that the model learned physically sensible relationships.
- **Classification for maps:** five classes (very low … very high) by natural breaks, plus the success-rate curve.
- **Note on rainfall:** only **long-term mean annual rainfall** enters these static models. Event rainfall is used only in §7, so it is not counted twice.

---

## 6. Compound-Hazard Integration

The aim is to rank higher the places where landslide material and runoff from steep slopes can reach flood-prone valleys.

### 6.1 Upstream landslide load

Using the D8 flow direction from §4.1:

```
U(x) = weighted_flow_accumulation(weights = S_L) / flow_accumulation
```

`U(x)` is the mean landslide susceptibility of the area that drains into cell `x`. It is high for valley cells fed by unstable slopes. Restrict the upstream search to a maximum flow distance (e.g., 2 km, tested 1–5 km) so that distant headwaters don't dominate. Implement with `pysheds` (`accumulation(..., weights=...)`) or WhiteboxTools.

### 6.2 Compound Hazard Index (CHI)

```
S_F*(x) = min(1, S_F(x) · (1 + α · U(x)))        # flood susceptibility boosted by upstream landslide load
CHI(x)  = 1 − (1 − S_L(x)) · (1 − S_F*(x))       # probabilistic union of the two hazards
```

- `α` is the connectivity weight. Test α ∈ {0, 0.25, 0.5, 1.0}. **α = 0 is the "no connectivity" ablation.**
- In addition, produce a **3 × 3 hazard-interaction matrix** (Low/Med/High landslide × Low/Med/High flood) so that cells high in *both* hazards are visible as a separate class.

### 6.3 Baselines (needed to answer RQ2)

| Method | Formula |
|---|---|
| Mean | `(S_L + S_F) / 2` |
| Maximum | `max(S_L, S_F)` |
| Union, no connectivity | CHI with α = 0 |
| **Proposed** | CHI with best α |

All four are evaluated on the same Ditwah hold-out set (§8.3).

---

## 7. Dynamic Rainfall Update

**[Decision] Design A (recommended for the 6-month scope): threshold-based update, LHASA-style [11], [14].**

1. **Rainfall climatology:** from CHIRPS 2001–2024, compute per-pixel percentiles of 1-day rainfall and 7-day antecedent rainfall.
2. **Rainfall state** for a given date, from IMERG (or CHIRPS for past events):

   | Level | Rule |
   |---|---|
   | R0 Normal | 7-day antecedent < 90th percentile **and** 1-day < 90th percentile |
   | R1 Elevated | either exceeds the 90th percentile |
   | R2 Extreme | 7-day antecedent > 95th percentile **and** 1-day > 95th percentile, or 1-day ≥ NBRO red-warning rainfall |

   Cross-check against NBRO's published landslide early-warning rainfall levels (confirm current values with NBRO) and against [22].
3. **Dynamic class:** static CHI class shifted by the rainfall state:

   | Static CHI class | R0 | R1 | R2 |
   |---|---|---|---|
   | Low | Low | Low | Medium |
   | Medium | Medium | High | High |
   | High | High | High | Very High |

4. **Output:** a function `dynamic_hazard(date)` that returns the map for any date, plus a GEE script that produces the current map from the latest IMERG data.

**Design B (stretch goal):** space-time ML. Train a model on dated events with antecedent rainfall features (1-, 3-, 7-, 30-day totals) as in [12], [13]. Only possible if the NBRO inventory has reliable event dates.

---

## 8. Validation

### 8.1 Model-level metrics (static models)

AUC-ROC, precision, recall, F1, Cohen's kappa, all under spatial block CV. Also the success-rate and prediction-rate curves.

### 8.2 Agreement with NBRO

Cross-tabulate the landslide susceptibility classes against NBRO Landslide Hazard Zonation classes where available. Report the percentage agreement and where they differ most. This is a consistency check, not ground truth.

### 8.3 Event hold-out test: Cyclone Ditwah (answers RQ2, RQ3)

- **No Ditwah events are used in training.** Models are trained on pre-2025 events only (temporal hold-out).
- For each map (mean, max, CHI α = 0, CHI best α, static vs dynamic):
  - % of Ditwah landslide / flood locations that fall in the High + Very High classes
  - % of the study area those classes cover
  - **Relative density** = (% of events) / (% of area). Higher is better.
- RQ2 is answered if CHI beats the baselines; RQ3 is answered if the dynamic map for the Ditwah dates beats the static map.

### 8.4 Uncertainty

Run 20 bootstrap model fits and map the standard deviation of predicted probability. Flag GN divisions where the hazard class is uncertain.

---

## 9. Residential Exposure

1. **Building layer:** merge Google Open Buildings (confidence ≥ 0.75) with OSM buildings; remove duplicates where footprints overlap > 50%.
2. **Residential filter:** keep OSM-tagged residential buildings and untagged buildings outside OSM/WorldCover commercial, industrial and institutional areas. State this as an assumption.
3. **Assign hazard:** sample the static and dynamic CHI class at each building footprint (maximum value within the footprint).
4. **Aggregate per GN division:** number and % of buildings in each class, and people exposed (WorldPop).
5. **Optional vulnerability proxy** (to justify the word *risk*): small footprint area as a proxy for low-cost housing, plus population density. If this isn't added, the output is called **"residential exposure to compound hazard"** rather than "risk".

**Final products:** building-level hazard class, GN-level exposure table, and maps for normal (R0) and extreme (R2) rainfall.

---

## 10. Tools and Repository Layout

| Purpose | Tools |
|---|---|
| Data access and export | Google Earth Engine Python API, `geemap` |
| Raster / vector processing | `rasterio`, `geopandas`, `xarray`, `rioxarray`, WhiteboxTools, `pysheds` |
| Machine learning | `scikit-learn`, `xgboost`, `shap` |
| Visualisation | QGIS, `matplotlib`, `folium` / `geemap` |
| Optional output | GEE App or Streamlit page showing the dynamic map by date |

Proposed repo structure:

```
Final-year-research/
├── docs/
│   ├── proposal/          # original proposal, sections 01–07
│   ├── design/            # technical design documents
│   └── reviews/           # dated review notes
├── data/                  # (git-ignored) raw and processed data
│   ├── raw/
│   ├── interim/
│   └── processed/
├── gee/                   # Earth Engine scripts (JS or Python)
├── notebooks/             # exploration and figures
├── src/
│   ├── preprocessing/     # stack building, terrain derivatives
│   ├── inventory/         # S1 flood and S2 landslide mapping
│   ├── models/            # susceptibility training and CV
│   ├── compound/          # connectivity and CHI
│   ├── dynamic/           # rainfall percentiles and update
│   └── exposure/          # buildings and GN aggregation
├── outputs/               # maps and tables (large files git-ignored)
├── requirements.txt
└── README.md
```

---

## 11. Revised Timeline (Kandy pilot first)

| Month | Work |
|---|---|
| **1** | Request NBRO inventory and DMC records (week 1). GEE setup, data export for Kandy, literature finalisation |
| **2** | Raster stack and terrain derivatives; S1 flood and S2 landslide inventory building; sample generation |
| **3** | Single-hazard models for Kandy with spatial CV and SHAP; algorithm comparison (RQ1) |
| **4** | Compound index and baselines; rainfall climatology and dynamic update; Ditwah hold-out test (RQ2, RQ3) |
| **5** | Extend to Matale and Nuwara Eliya; exposure analysis and GN aggregation (RQ4); uncertainty |
| **6** | Final maps, thesis write-up, presentation. Write-up runs alongside from month 3 |

**Fallback if time is short:** finish all phases for Kandy only and report the province-wide extension as future work.

---

## 12. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| NBRO inventory unavailable or delayed | High: no reliable landslide training data | Request in week 1 through the supervisor; fall back on S2 mapping plus published inventories |
| Too few S1-detected floods | Medium | Add DMC records and news-based locations; restrict flood model to major valleys |
| Cloud cover blocks S2 landslide mapping | Medium | Use post-monsoon clear scenes; use S1 coherence loss as a supplement |
| Satellite rainfall underestimates orographic rain | Medium | Use percentiles (relative) rather than absolute mm; bias-check against gauges if available |
| Compute / storage limits | Low | Do heavy work in GEE; export only 30 m district stacks |
| Scope too large | High | Kandy-first pilot (§11) |

---

[Design index](README.md) · [Docs index](../README.md) · [Proposal review →](../reviews/2026-12-12-proposal-review-yashen.md)
