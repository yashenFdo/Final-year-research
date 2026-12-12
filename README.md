# Hydro-Geomorphic Hazard Assessment Using SAR, Optical and Terrain Data in Central Province, Sri Lanka

**Final-year research project, Research Group No. 19**
Department of ICT, Faculty of Technological Studies, University of Vavuniya, Sri Lanka (2026)

An AI-based **dynamic residential risk-mapping framework** for the Central Province of Sri Lanka (Kandy, Matale and Nuwara Eliya districts). The framework combines flood and landslide susceptibility, updates risk levels with rainfall conditions, and overlays the results with residential building data to classify residential areas into **high, medium and low compound-risk** categories.

## Team

| Role | Name | Registration No. |
|---|---|---|
| Investigator | Yashen Fernando | 2021/ICTS/153 |
| Investigator | N. Sanjeevan | 2021/ICTS/101 |
| Investigator | Hirusha Shenali | 2021/ICTS/106 |
| Supervisor | Dr. N. Lojenaa | — |
| Co-Supervisor | Ms. T. Amrithaa | — |

## Research proposal

The full proposal is in [`docs/`](docs/README.md):

1. [Introduction](docs/01-introduction.md)
2. [Literature Review](docs/02-literature-review.md)
3. [Objectives](docs/03-objectives.md)
4. [Proposed Methodology](docs/04-methodology.md)
5. [Expected Outcomes and Benefits](docs/05-expected-outcomes.md)
6. [Work Plan](docs/06-work-plan.md)
7. [References](docs/07-references.md)

Design and review notes (working drafts):

8. [Methodology Details](docs/08-methodology-details.md): technical design for implementation
9. [Review: Yashen Fernando](docs/09-review-yashen.md): review of the proposal and new ideas

## Pipeline at a glance

```mermaid
flowchart TD
    P1[Phase 1: Data Collection] --> PP[Pre-processing and Feature Preparation]
    PP --> P2A[Phase 2A: Landslide Susceptibility Model]
    PP --> P2B[Phase 2B: Flood Susceptibility Model]
    P2A --> P3[Phase 3: Compound-Risk Integration]
    P2B --> P3
    P3 --> P4[Phase 4: Dynamic Rainfall Update]
    P4 --> P5[Phase 5: Residential Exposure Overlay and Risk Classification]
    P4 --> P6[Phase 6: Validation and Final Risk Map]
```

## Data sources (all open)

- **Terrain:** SRTM / ASTER GDEM (USGS)
- **Rainfall:** satellite and near-real-time rainfall via Google Earth Engine
- **Land use, roads, settlements, building footprints:** OpenStreetMap
- **Optical and SAR imagery:** Sentinel-1 and Sentinel-2 via Google Earth Engine
- **Validation:** historical hazard records, recent event data, NBRO hazard information

## Tools

Google Earth Engine, QGIS, Python machine learning (Random Forest, Gradient Boosting, XGBoost).
