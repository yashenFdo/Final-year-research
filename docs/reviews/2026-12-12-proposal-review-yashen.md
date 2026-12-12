# Proposal Review: Yashen Fernando

**Reviewer:** Yashen Fernando (2021/ICTS/153)
**Date:** 12 December 2026
**Reviewed:** Research Proposal, Group 19 ([Sections 1–7](../proposal/README.md))
**Purpose:** Points to discuss as a team and with our supervisors before implementation starts. The concrete technical answers to these points are in [methodology-details.md](../design/methodology-details.md).

---

## Overall assessment

The proposal is solid for a final-year project. The problem is real and local, Cyclone Ditwah gives us a recent event to test against, all the data is free, and the literature review shows a genuine gap: no Sri Lankan work combines floods, landslides, rainfall and buildings in one framework.

My main concern is that the parts that make our work **new** (Sections 4.3 compound integration and 4.4 dynamic rainfall update) are described least clearly. If we leave them vague, an examiner will ask "how exactly?" and the project risks becoming "Random Forest in Google Earth Engine, plus a map". The points below are about fixing that.

---

## Issues to fix

### 1. Title and content don't match
The title says *"Hydro-Geomorphic Hazard Assessment Using SAR, Optical and Terrain Data"*. The body is about *"AI-based dynamic residential risk mapping"*. SAR and optical imagery are only used to build event inventories.
**Suggestion:** either retitle (e.g., *"Dynamic Compound Flood–Landslide Exposure Mapping for Residential Areas in Central Province, Sri Lanka Using Machine Learning and Open Geospatial Data"*) or give SAR a bigger role, for example SAR-derived flood frequency as a flood-model factor.

### 2. We say "risk" but don't measure vulnerability
Risk = hazard × exposure × vulnerability. We have hazard and exposure only.
**Suggestion:** call the output *"residential exposure to compound hazard"*, or add a simple vulnerability proxy (building footprint size, population density from WorldPop).

### 3. Compound integration (4.3) has no method
"Areas connected through drainage pathways will be given greater importance" is an idea, not a method. We also have no baseline to show our method is better.
**Suggestion:** use flow routing from the DEM to compute an *upstream landslide load* for every valley cell, combine it with flood susceptibility in a Compound Hazard Index, and compare against mean, maximum and no-connectivity baselines. (Details: [§6](../design/methodology-details.md#6-compound-hazard-integration).)

### 4. Dynamic rainfall update (4.4) is undefined
We don't say how rainfall changes the class, or which rainfall product we use. Rainfall also appears in the static models (4.2) *and* in the dynamic update (4.4), so it is counted twice.
**Suggestion:** a threshold-based update like LHASA, using CHIRPS percentiles and GPM IMERG for current rainfall. Static models use only long-term mean rainfall. ML with dated events stays as a stretch goal. (Details: [§7](../design/methodology-details.md#7-dynamic-rainfall-update).)

### 5. The hazard inventory is our biggest risk
- Sentinel-2 is mostly blocked by cloud during the monsoon, and many landslides are only a few pixels across.
- Central Province floods are often short and confined to narrow valleys. Sentinel-1's 6–12-day revisit and terrain blind spots (layover/shadow) will miss many of them.

**Suggestion:** ask the supervisor to help us request the **NBRO landslide inventory and DMC flood records in week 1**. Whether we get them decides what is feasible. State the Sentinel-1 limitation openly in the thesis.

### 6. Validation is too thin
- Random train/test splits inflate AUC because nearby cells are almost identical. We need **spatial block cross-validation**.
- We haven't said how negative (no-event) samples are chosen.
- There is no plan to validate the *dynamic* part.

**Suggestion:** train on events before 2025 and use **Cyclone Ditwah as a held-out test event**. Compare static vs dynamic and compound vs baselines on it. (Details: [§8](../design/methodology-details.md#8-validation).)

### 7. Better data choices exist
| Current | Better option | Why |
|---|---|---|
| SRTM / ASTER DEM | Copernicus GLO-30 | More accurate in steep terrain |
| OSM land use | ESA WorldCover / Dynamic World | OSM land use is patchy in Sri Lanka |
| OSM buildings only | OSM + Google Open Buildings | OSM coverage is uneven in rural Matale / Nuwara Eliya |
| — | HAND, TWI, SPI, NDVI, geology, soil | Strong predictors we didn't list; NBRO's own maps use geology |

We also list curvature in 4.1 but never use it in 4.2.

### 8. No research questions
Without testable questions the thesis only delivers maps.
**Suggestion:** add RQ1–RQ4 (algorithm comparison, compound vs baselines, dynamic vs static, residential exposure by GN division). See [§1](../design/methodology-details.md#1-research-questions).

### 9. Scope is tight for 6 months
Two models, compound integration, rainfall update and exposure across three districts. Data collection is the riskiest step but has only 2 months.
**Suggestion:** build the full pipeline for **Kandy district first**, then extend to Matale and Nuwara Eliya. If time runs out, Kandy-only is still a complete thesis.

### 10. References need a check
- Several references are from 2026 and one is an arXiv preprint. Each of us should confirm that our cited papers actually say what we cite them for.
- [22] is about **Matara** district, not the Central Province. That's fine, but we should say so.
- We should add NBRO's own landslide hazard zonation work as Sri Lankan background.

---

## New ideas to strengthen the project

1. **Cyclone Ditwah case study chapter.** Run the full framework for the Ditwah dates and show how the map changes from normal rainfall to extreme rainfall. This is the most convincing result we could show examiners.
2. **Explainable AI (SHAP).** Show *why* the models predict high hazard: which factors matter and how. It adds an AI contribution beyond "we trained XGBoost", and checks that the model behaves physically sensibly.
3. **Uncertainty map.** Bootstrap the models and map where predictions disagree. Decision-makers should know where the map is less reliable.
4. **GN-division exposure table.** Report the number of residential buildings and people in high compound hazard per Grama Niladhari division. This is the unit local officers actually use.
5. **Simple interactive viewer.** A Google Earth Engine App or Streamlit page where you pick a date and see the dynamic map. Good for the final demo and for any later publication.
6. **Hazard-interaction matrix.** Besides the single index, show a 3 × 3 map (landslide class × flood class). The "high-both" cells are the clearest visual for our compound-hazard argument.
7. **Future work (not in scope):** InSAR (Sentinel-1) to detect slow-moving slopes; extending to Sabaragamuwa and Uva provinces; a short-range rainfall forecast instead of observed rainfall.

---

## Proposed next steps

| # | Action | Owner | When |
|---|---|---|---|
| 1 | Discuss this review and [methodology-details.md](../design/methodology-details.md) with the team | All | This week |
| 2 | Agree the title and "risk" vs "exposure" wording with the supervisors | All | Next supervisor meeting |
| 3 | Request NBRO inventory and DMC flood records (via supervisor) | TBD | Week 1 |
| 4 | Set up GEE accounts and the repo structure in [§10](../design/methodology-details.md#10-tools-and-repository-layout) | TBD | Week 1 |
| 5 | Verify each reference | Split by section | Week 2 |

---

[← Methodology Details](../design/methodology-details.md) · [Reviews index](README.md) · [Docs index](../README.md)
