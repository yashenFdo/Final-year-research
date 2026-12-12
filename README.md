# Hydro-Geomorphic Hazard Assessment Using SAR, Optical and Terrain Data in Central Province, Sri Lanka

**Final-year research project, Research Group No. 19**
Department of ICT, Faculty of Technological Studies, University of Vavuniya, Sri Lanka (2026)

An AI-based **dynamic residential risk-mapping framework** for the Central Province of Sri Lanka (Kandy, Matale and Nuwara Eliya districts). The framework combines flood and landslide susceptibility, updates risk levels with rainfall conditions, and overlays the results with residential building data to classify residential areas into **high, medium and low compound-risk** categories.

## Research Team

| Name | Registration No. |
|---|---|
| Yashen Fernando | 2021/ICTS/153 |
| N. Sanjeevan | 2021/ICTS/101 |
| Hirusha Shenali | 2021/ICTS/106 |

## Supervisors

| Role | Name | Designation | Qualifications |
|---|---|---|---|
| Supervisor | Dr. N. Lojenaa | Senior Lecturer and Researcher | B.Sc. (Hons) (Jaffna), M.Sc. (Peradeniya), Ph.D |
| Co-Supervisor | Ms. T. Amrithaa | Lecturer (Probationary) | B.Sc. (Hons) in ICT (UoJ) |
| Co-Supervisory Support | Ms. U. Darshani | Demonstrator | BICT (Hons) (UoJ) |

## Documentation

All documents are in [`docs/`](docs/README.md):

| Folder | Contents |
|---|---|
| [`docs/proposal/`](docs/proposal/README.md) | The submitted research proposal: [Introduction](docs/proposal/01-introduction.md), [Literature Review](docs/proposal/02-literature-review.md), [Objectives](docs/proposal/03-objectives.md), [Methodology](docs/proposal/04-methodology.md), [Expected Outcomes](docs/proposal/05-expected-outcomes.md), [Work Plan](docs/proposal/06-work-plan.md), [References](docs/proposal/07-references.md) |
| [`docs/design/`](docs/design/README.md) | Technical design for implementation: [Methodology Details](docs/design/methodology-details.md) *(working draft)* |
| [`docs/reviews/`](docs/reviews/README.md) | Review notes: [Proposal review, Yashen Fernando, 2026-12-12](docs/reviews/2026-12-12-proposal-review-yashen.md) |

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

### Geospatial and data processing

| Tool | Purpose |
|---|---|
| Google Earth Engine | Access and process satellite imagery, rainfall and terrain data |
| QGIS | GIS analysis, map preparation and visual checks |
| Python (geospatial libraries) | Raster and vector processing, terrain derivatives |

### Machine learning

| Tool | Purpose |
|---|---|
| Python (scikit-learn, XGBoost) | Susceptibility models: Random Forest, Gradient Boosting, XGBoost |

### Writing and review

| Tool | Purpose |
|---|---|
| Claude (Opus 5.5) | Content review and grammar checking |
| Grammarly | Grammar and spelling checking |
