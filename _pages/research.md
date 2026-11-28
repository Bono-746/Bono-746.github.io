
---
title: "Research"
permalink: /research/
author_profile: true
---

<style>
.page__content p:not([align="center"]) {
  text-align: justify;
}

/* Research section separation */
.research-divider {
  margin: 55px 0 35px;
  border: 0;
  border-top: 2px solid #e5e7eb;
}

/* Responsive two-column research gallery */
.research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  align-items: start;
  margin: 25px 0 35px;
}

.research-panel {
  min-width: 0;
}

.research-panel h3 {
  font-size: 1.05em;
  margin: 0 0 12px;
  line-height: 1.4;
}

.research-panel p {
  margin: 0 0 14px;
}

/* Research figures */
.research-figure {
  margin: 12px 0 22px;
  text-align: center;
}

.research-figure a {
  display: block;
}

.research-figure img {
  display: block;
  width: 100%;
  height: auto;
  margin: 0 auto;
  border-radius: 8px;
  cursor: zoom-in;
}

.research-figure figcaption {
  font-size: 0.82em;
  color: #666;
  font-style: italic;
  text-align: center;
  line-height: 1.5;
  margin-top: 10px;
}

/* Full-width NDVI section */
.research-full {
  margin: 25px 0 35px;
}

/* Responsive mobile layout */
@media (max-width: 700px) {
  .research-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
}
</style>

## Master's Thesis

### Crop Type Mapping Using Sentinel-1 and Sentinel-2 in the Smallholder Cropping System of the Cotton Belt in Mali

My master's thesis focused on crop type mapping in the heterogeneous smallholder agricultural landscape of Dioila, Mali. The study investigated the potential of multi-temporal Sentinel-1 Synthetic Aperture Radar (SAR) and Sentinel-2 optical observations for distinguishing major crop types across different stages of the growing season.

The research evaluated Sentinel-1 and Sentinel-2 individually and in combination to understand how sensor type and temporal information influence crop classification performance. Machine-learning-based classification was used together with spectral, vegetation, radar, and temporal features.

## Research Objectives

1. Assess the effectiveness of Sentinel-1 and Sentinel-2 observations for crop type classification in heterogeneous smallholder agricultural landscapes.
2. Investigate how classification performance changes across different stages of the growing season.
3. Evaluate whether combining SAR and optical observations improves crop discrimination.
4. Identify important spectral, radar, temporal, and vegetation-related features for distinguishing crop types.

## Study Area

The study was conducted in Dioila, located within the cotton-growing region of Mali, West Africa. The region is characterized by heterogeneous smallholder agricultural systems with relatively small and diverse agricultural parcels.

### Study Area Map

<figure class="research-figure">
  <a href="{{ '/images/study_Area_Map.jpg' | relative_url }}"
     target="_blank" rel="noopener noreferrer">
    <img src="{{ '/images/study_Area_Map.jpg' | relative_url }}"
         alt="Study area of the research in Dioila, Mali"
         loading="lazy">
  </a>
  <figcaption>
    Study area and reference data distribution in Dioila, Mali.
  </figcaption>
</figure>

## Research Workflow

The research workflow included reference-data preparation, Sentinel-1 and Sentinel-2 preprocessing, feature extraction, temporal dataset construction, machine-learning classification, accuracy assessment, and analysis of feature importance.

<figure class="research-figure">
  <a href="{{ '/images/workflow.jpg' | relative_url }}"
     target="_blank" rel="noopener noreferrer">
    <img src="{{ '/images/workflow.jpg' | relative_url }}"
         alt="Research workflow for crop type mapping"
         loading="lazy">
  </a>
  <figcaption>
    Overall research workflow for multi-temporal and multi-sensor crop type classification.
  </figcaption>
</figure>

## Satellite Data and Methods

### Sentinel-1

Multi-temporal Sentinel-1 SAR observations were used to capture structural and moisture-related information throughout the cropping season. VV and VH backscatter information and derived radar features were incorporated into the classification experiments.

### Sentinel-2

Multi-temporal Sentinel-2 optical imagery provided spectral and vegetation information. Spectral bands and vegetation indices, including NDVI, NDRE, NDMI, and EVI, were used to characterize crop development.

### Multi-Sensor Fusion

Sentinel-1 and Sentinel-2 observations were combined to investigate whether complementary radar and optical information could improve crop classification, particularly when information from an individual sensor was limited.

### Machine Learning

A Random Forest (RF) classifier was applied to distinguish crop and non-crop land-cover classes using the multi-temporal satellite features. Classification performance was evaluated using independent reference data and standard accuracy metrics.

## Key Findings

Classification performance generally improved as additional observations from the growing season became available.

Sentinel-2 optical observations provided stronger crop discrimination than Sentinel-1 SAR observations when used independently, while combining optical and radar information produced the strongest overall classification performance.

The results also demonstrated the importance of temporal information, showing that observations acquired during later stages of crop development can provide valuable information for distinguishing crop types in heterogeneous smallholder farming systems.

Cross-temporal sensor fusion further demonstrated that earlier optical observations can provide complementary information when concurrent Sentinel-2 imagery is unavailable.

## Research Outputs

<div class="research-grid">

  <section class="research-panel">
    <h3>Crop Classification Map</h3>

    <figure class="research-figure">
      <a href="{{ '/images/Crop_Classification_Map.jpg' | relative_url }}"
         target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/Crop_Classification_Map.jpg' | relative_url }}"
             alt="Crop classification map"
             loading="lazy">
      </a>
      <figcaption>
        Crop type classification map derived from satellite observations and machine-learning classification.
      </figcaption>
    </figure>
  </section>

  <section class="research-panel">
    <h3>Feature Importance</h3>

    <figure class="research-figure">
      <a href="{{ '/images/Feature_Importance_Graph_1.png' | relative_url }}"
         target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/Feature_Importance_Graph_1.png' | relative_url }}"
             alt="Feature importance analysis, graph one"
             loading="lazy">
      </a>
    </figure>

    <figure class="research-figure">
      <a href="{{ '/images/Feature_Importance_Graph_2.png' | relative_url }}"
         target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/Feature_Importance_Graph_2.png' | relative_url }}"
             alt="Feature importance analysis, graph two"
             loading="lazy">
      </a>
      <figcaption>
        Feature importance of the highest-performing fused Sentinel-1 and Sentinel-2 classification at the harvesting stage.
      </figcaption>
    </figure>
  </section>

</div>

<hr class="research-divider">

## Research Internship

### VITO – Flemish Institute for Technological Research, Belgium

**Project:** Assessing Main-Season Crop Phenology in HRL Cropland Products

**Research period:** 2025–2026

During my internship at VITO Remote Sensing, I evaluated the consistency of crop emergence and harvest-date information in European High Resolution Layer (HRL) Cropland products. My work combined statistical analysis, spatial mapping, and satellite-based NDVI validation.

<div class="research-grid">

  <section class="research-panel">
    <h3>01 | Statistical Analysis</h3>

    <p>
      I evaluated wheat harvest-date distributions using statistical and agronomic thresholds to identify potentially unrealistic observations.
    </p>

    <figure class="research-figure">
      <a href="{{ '/images/statistical_analysis.png' | relative_url }}"
         target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/statistical_analysis.png' | relative_url }}"
             alt="Statistical analysis of wheat harvest dates"
             loading="lazy">
      </a>
      <figcaption>
        Statistical and agronomic evaluation of wheat harvest-date distributions in Belgium and Sweden (2018).
      </figcaption>
    </figure>
  </section>

  <section class="research-panel">
    <h3>02 | Spatial Distribution</h3>

    <p>
      Spatial analysis was used to investigate the geographic distribution of detected wheat harvest-date outliers, including their concentration near agricultural field boundaries.
    </p>

    <figure class="research-figure">
      <a href="{{ '/images/spatial_distribution.png' | relative_url }}"
         target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/spatial_distribution.png' | relative_url }}"
             alt="Spatial distribution of wheat harvest outliers"
             loading="lazy">
      </a>
      <figcaption>
        Spatial distribution of upper and lower wheat harvest-date outliers in Belgium and Sweden (2018).
      </figcaption>
    </figure>
  </section>

</div>

<div class="research-full">

  <h3>03 | NDVI-Based Validation</h3>

  <p>
    Satellite-derived NDVI time series were used to assess whether selected harvest-date outliers corresponded to observed vegetation decline.
  </p>

  <figure class="research-figure">
    <a href="{{ '/images/NDVI.png' | relative_url }}"
       target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/NDVI.png' | relative_url }}"
           alt="NDVI validation of wheat harvest dates"
           loading="lazy">
    </a>
    <figcaption>
      NDVI-based assessment of upper and lower wheat harvest-date outliers in Belgium (2019).
    </figcaption>
  </figure>

</div>

**Key finding:** Statistical outliers do not necessarily represent incorrect crop phenology observations. Combining agronomic knowledge, spatial analysis, and NDVI time series provides a more reliable basis for evaluating crop seasonality products.

<hr class="research-divider">

## Future Research Interests

My future research interests include:

- Agricultural Earth Observation
- Crop Type Mapping and Crop Yield Estimation
- Multi-Sensor Remote Sensing
- Satellite Time-Series Analysis
- GeoAI and Deep Learning
- Environmental Modelling
- Climate and Environmental Monitoring
- Food Security
- Climate-Resilient Agriculture
