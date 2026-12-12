# 4. Proposed Methodology

## Overall workflow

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

*Figure 1. Overall workflow of the proposed methodology.*

## 4.1 Data Collection and Pre-processing

The study will use mainly open-source geospatial data for the Central Province of Sri Lanka.

| Data | Source | Use |
|---|---|---|
| **Elevation / Terrain** | Digital Elevation Model (DEM) from USGS, such as SRTM or ASTER GDEM | Derive slope, aspect, curvature and drainage networks |
| **Rainfall** | Satellite and near-real-time rainfall data via Google Earth Engine | Analyse antecedent rainfall and rainfall during hazard events |
| **Land Use / Land Cover and Road / Settlement Network** | OpenStreetMap | Land-use information, roads, settlements and related spatial features |
| **Optical and SAR Imagery** | Sentinel-1 and Sentinel-2 via Google Earth Engine | Identify and supplement historical flood and landslide inventories using change detection |

Sentinel-1 based flood monitoring on Google Earth Engine has also been demonstrated in previous research [23]. These data sources provide the main inputs required for hazard modelling and spatial analysis.

### 4.1.1 Pre-processing Method

Before modelling, all datasets will be prepared in a common GIS environment:

1. Clip all datasets to the Central Province study area.
2. Convert to the same coordinate reference system.
3. Resample to a common spatial resolution.
4. Derive terrain variables such as slope, aspect and drainage density from the DEM.
5. Calculate distance-to-river, distance-to-road and other spatial variables.
6. Clean and prepare rainfall data and historical flood and landslide records for machine-learning analysis.

## 4.2 Single-Hazard Susceptibility Modeling

Separate machine-learning models will be developed for landslide and flood susceptibility.

| Model | Conditioning factors |
|---|---|
| **Landslide** | Slope, land use, drainage density, distance from streams and roads, rainfall |
| **Flood** | Elevation, distance from rivers and streams, drainage density, land use, rainfall |

Algorithms such as **Random Forest**, **Gradient Boosting**, and **XGBoost** will be tested and compared to identify the best-performing model. Historical landslide and flood records will be used for training and validation.

## 4.3 Compound-Risk Integration

The landslide and flood susceptibility maps will be combined to create a compound-risk map. Instead of simply averaging the two maps, their spatial relationship will be considered. Areas where landslide-prone slopes are connected through drainage pathways to flood-prone areas will be given greater importance.

## 4.4 Dynamic Rainfall Update

Antecedent and current rainfall information will be used to update the compound-risk level. This allows the risk classification of an area to change during prolonged or intense rainfall rather than remaining fixed.

## 4.5 Residential Exposure and Risk Classification

The compound-risk map will be overlaid with OpenStreetMap building footprints and settlement information to identify exposed residential areas. The final residential risk will be classified into **high**, **medium**, and **low** risk categories.

## 4.6 Validation

The developed flood and landslide models will be validated using available historical hazard records, recent event data, and NBRO hazard information. Model performance will be evaluated using suitable measures such as **AUC/ROC**, **precision**, and **recall**.

---

[← Objectives](03-objectives.md) · [Index](README.md) · [Next: Expected Outcomes →](05-expected-outcomes.md)
