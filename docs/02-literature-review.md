# 2. Literature Review

## 2.1 Machine Learning for Flood and Landslide Susceptibility Mapping

Machine learning (ML) and Geographic Information Systems (GIS) have become widely used for identifying areas that are susceptible to natural hazards. These methods can analyze several environmental factors such as elevation, slope, rainfall, land use, geology, drainage density, and distance to rivers. In Sri Lanka, several studies have shown that machine-learning techniques can successfully support flood and landslide susceptibility mapping.

Perera [3] applied several machine-learning and ensemble techniques, including Random Forest, AdaBoost, XGBoost and Gradient Boosting, to identify landslide-susceptible areas in Rathnapura District. Similarly, Bandara et al. [4] developed an ensemble machine-learning approach for landslide susceptibility modelling and demonstrated that the method could be applied across different geographical areas. Liyanage et al. [5] used Random Forest together with GIS-based terrain and geological factors to predict landslide susceptibility in Kalutara District. These studies demonstrate the usefulness of ML for identifying landslide-prone locations, although they mainly focus on one hazard at a time.

Research has also been conducted in Kandy. Potuhera and Weerasinghe [6] improved an existing landslide hazard zonation map in the Kandy Municipal Council area by including settlement-related factors such as building density and distance to roads. Their study showed that adding human-settlement information can improve hazard classification. This is particularly relevant to the proposed research because residential exposure is an important part of understanding actual disaster risk rather than only identifying unstable terrain.

Flood susceptibility has also been studied using machine learning. Kurugama et al. [7] compared boosting-based machine-learning methods for flood susceptibility mapping in Rathnapura District. Their research demonstrated that GIS-based environmental factors combined with ML can effectively identify flood-prone areas. However, these Sri Lankan studies generally consider floods and landslides independently and produce mainly static susceptibility maps.

## 2.2 Compound Flood-Landslide Hazard Mapping

Floods and landslides are closely related in mountainous regions because both can be triggered by the same heavy rainfall event. In areas such as the Central Province of Sri Lanka, heavy rainfall may increase river levels in valleys while simultaneously saturating soil on surrounding slopes. Therefore, analysing these hazards separately may not fully represent the risk faced by residential communities.

Recent international studies have started to address this problem through multi-hazard approaches. Thapa et al. [8] used Random Forest and Google Earth Engine to assess both flood and landslide susceptibility in Nepal. Their work also identified areas where the two hazards interact, providing an important example of combined hazard mapping.

Einali et al. [9] compared Artificial Neural Networks, Random Forest, Support Vector Machines and fuzzy-logic methods for multi-hazard susceptibility mapping. Their study demonstrated different methods for combining several natural hazards within one framework. Mundayatt and Sreevalsan-Nair [10] proposed a spatially adaptive flood-landslide susceptibility method using ensemble learning and feature-selection techniques. Their approach improved the integration of flood and landslide susceptibility across different regions.

These studies are important for the proposed research because they show that flood and landslide information can be integrated instead of being represented as two completely independent maps. However, the reviewed multi-hazard studies were carried out outside Sri Lanka and did not combine dynamic rainfall information with building-level residential exposure. Therefore, there is an opportunity to adapt these approaches to the environmental and settlement conditions of the Central Province.

## 2.3 Dynamic Rainfall-Based Hazard Assessment

One major limitation of traditional susceptibility maps is that they generally show long-term hazard conditions. They indicate locations that are more likely to experience hazards but do not necessarily show how risk changes during a particular rainfall event. This is especially important for rainfall-triggered landslides and floods because hazard levels can change rapidly as rainfall continues.

Kirschbaum and Stanley [11] developed the Landslide Hazard Assessment for Situational Awareness (LHASA) approach, which combines static landslide susceptibility with near-real-time satellite rainfall. This demonstrated how rainfall observations can be used to provide changing hazard information rather than one fixed susceptibility value. Yang et al. [12] used a Gradient Boosting Decision Tree together with Google Earth Engine, rainfall information and radar data to produce dynamic landslide hazard maps.

Nocentini et al. [13] further showed that Random Forest models combined with rainfall variables can support space-time landslide forecasting. Segoni et al. [14] integrated rainfall thresholds with existing susceptibility maps to create hazard levels that change according to rainfall conditions. In Sri Lanka, Kalubowila et al. [22] also investigated rainfall threshold ranges associated with landslide occurrence, showing the importance of antecedent and event rainfall for local landslide assessment. Such approaches are particularly useful for the proposed research because they provide methods for updating hazard classifications as rainfall accumulates.

For the Central Province, incorporating rainfall-responsive information is important because the same location may have moderate risk during normal weather but become highly dangerous during prolonged or intense rainfall. Therefore, the proposed study intends to extend traditional static susceptibility mapping by incorporating antecedent or near-real-time rainfall information into the compound-risk assessment.

## 2.4 Satellite and Open Geospatial Data for Hazard Mapping

The availability of free satellite imagery and open geospatial datasets has made disaster-risk research more practical, especially when detailed field data are limited. Sentinel-1 and Sentinel-2 imagery can provide useful information for identifying flood and landslide events and creating hazard inventories.

Monopoli et al. [15] used Sentinel-2 imagery and change-detection techniques for landslide mapping. Nasios [16] combined Sentinel-1 radar and Sentinel-2 optical imagery with advanced machine-learning methods for landslide detection. Notti et al. [17] used Sentinel-2 images and Google Earth Engine to semi-automatically map shallow landslides using vegetation change and terrain information.

These studies show that freely available satellite data can help identify previous hazard events and can support the creation of training and validation datasets. This is useful for the proposed study because collecting a complete field-based inventory across Kandy, Matale and Nuwara Eliya would require considerable time and resources.

Flood mapping also benefits from machine learning and satellite observations. Demissie et al. [18] compared several algorithms, including Logistic Regression, Random Forest, SVM, KNN, AdaBoost and XGBoost, and demonstrated the usefulness of ensemble learning for flood susceptibility mapping. Ghaleb et al. [19] similarly used an ensemble approach together with satellite-verified flood records, showing the value of combining remote sensing with machine learning in data-scarce locations.

## 2.5 Residential Exposure and Building-Level Risk

Hazard maps alone do not fully represent disaster risk. A location may have high flood or landslide susceptibility, but the consequences depend greatly on whether people, buildings and infrastructure are located within that area. Therefore, residential exposure needs to be considered together with the physical hazard.

OpenStreetMap (OSM) provides a low-cost source of building footprints, roads and settlement information. Cerri et al. [20] investigated the usefulness of OSM building information for flood-vulnerability modelling and found that incorporating building data improved model performance. Bhuyan [21] also demonstrated that artificial intelligence and open-source data can be used to identify and classify built-up areas for hazard-exposure assessment.

These studies support the use of OSM building footprints as a residential exposure layer in the proposed research. Combining building locations with flood and landslide susceptibility can help move from a general hazard map toward a more useful residential risk map, showing which communities and building clusters are in areas of greater compound risk.

## 2.6 Overall Research Gap

The reviewed literature provides strong methods for individual parts of the proposed framework. Sri Lankan studies have successfully applied machine learning for flood and landslide susceptibility mapping [3]–[7]. International studies demonstrate how flood and landslide hazards can be integrated [8]–[10]. Dynamic rainfall-based methods show that hazard levels can be updated according to changing rainfall conditions [11]–[14], [22], while satellite imagery can support hazard inventory development [15]–[19]. OpenStreetMap and other open data sources can also support residential exposure assessment [20], [21].

However, based on the studies reviewed for this proposal, these elements are generally investigated separately. There is still a need for a framework for Sri Lanka's Central Province that combines flood susceptibility, landslide susceptibility, rainfall-responsive updating, and residential building exposure in a single system. The proposed research therefore aims to integrate these components using GIS, machine learning, and freely available geospatial data to develop a dynamic compound-risk map for residential areas in Kandy, Matale, and Nuwara Eliya districts.

### Summary of the gap

| Component | Covered by | Gap in Central Province context |
|---|---|---|
| ML single-hazard susceptibility (Sri Lanka) | [3]–[7] | Floods and landslides modelled separately; static maps |
| Compound flood-landslide mapping | [8]–[10] | Studies outside Sri Lanka; no rainfall dynamics or building exposure |
| Dynamic rainfall-based hazard | [11]–[14], [22] | Mostly landslide-only; not combined with flood or exposure |
| Satellite-based hazard inventories | [15]–[19] | Not yet applied to build a Central Province inventory |
| Residential exposure (OSM) | [20], [21] | Not combined with compound, rainfall-responsive hazard |

---

[← Introduction](01-introduction.md) · [Index](README.md) · [Next: Objectives →](03-objectives.md)
