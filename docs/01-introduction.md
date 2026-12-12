# 1. Introduction

Floods and landslides are among the most serious natural hazards affecting Sri Lanka, especially the Central Province, which includes Kandy, Matale and Nuwara Eliya districts. The region is highly vulnerable because of its steep slopes, heavy monsoon rainfall, river networks, and settlements located close to hillsides and valleys. Recent extreme weather events, including Cyclone Ditwah in 2025, caused severe flooding and landslides across the Central Province, damaging houses, roads, bridges and other infrastructure, and affecting many communities [1], [2]. These events clearly show the need for better methods to identify areas exposed to multiple hazards.

Floods and landslides can also occur during the same rainfall event. Heavy rainfall can saturate steep slopes and trigger landslides while simultaneously increasing river and stream levels and causing floods in lower areas. Therefore, some residential areas may be exposed to both hazards at the same time. However, existing hazard assessments in Sri Lanka generally study floods and landslides separately and mainly provide static susceptibility maps that do not change according to current rainfall conditions.

Previous studies have successfully applied machine learning and GIS techniques for flood and landslide susceptibility mapping in Sri Lanka and other countries [3]–[14]. Satellite imagery, rainfall data, elevation data, and OpenStreetMap information can also provide useful and low-cost data for hazard and residential exposure analysis [15]–[21]. However, these approaches are usually applied separately, and there is still a need for an integrated system that combines flood risk, landslide risk, changing rainfall conditions, and residential exposure for the Central Province.

Therefore, this research proposes an AI-based dynamic residential risk-mapping framework for the Central Province of Sri Lanka. The framework will combine flood and landslide susceptibility, update risk levels based on rainfall conditions, and overlay the results with residential building data. Freely available geospatial data such as satellite imagery, elevation, rainfall, land-use information, and OpenStreetMap building footprints will be used. The final output will classify residential areas into high, medium, and low compound-risk categories, supporting disaster preparedness, early-warning prioritization, and safer settlement planning.

---

[← Index](README.md) · [Next: Literature Review →](02-literature-review.md)
