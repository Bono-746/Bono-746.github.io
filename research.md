---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

<style>
/* GENERAL */
.research-intro {
  font-size: 1.05em;
  color: #555;
  line-height: 1.6;
  margin-bottom: 25px;
}

.research-section {
  margin: 35px 0 50px;
}

.research-heading {
  margin-bottom: 8px;
}

.research-subtitle {
  color: #666;
  font-size: 0.95em;
  line-height: 1.6;
  margin: 12px 0 20px;
}

/* METHOD TAGS */
.research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 16px 0 25px;
}

.research-tag {
  display: inline-block;
  background: #eaf1f8;
  color: #244b75;
  border-radius: 20px;
  padding: 6px 12px;
  font-size: 0.78em;
  font-weight: 500;
}

/* TWO-COLUMN IMAGE GALLERY */
.research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  align-items: start;
  margin: 20px 0 30px;
}

.research-card {
  min-width: 0;
  margin: 0;
  overflow: hidden;
}

.research-card h4 {
  margin: 0 0 12px;
  font-size: 0.98em;
}

.research-card a {
  display: block;
  line-height: 0;
}

.research-card img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  cursor: zoom-in;
  transition: transform 0.2s ease;
}

.research-card img:hover {
  transform: scale(1.015);
}

.research-card figcaption {
  font-size: 0.8em;
  color: #666;
  text-align: center;
  line-height: 1.45;
  margin-top: 10px;
}

/* FEATURE IMPORTANCE */
.research-stack {
  display: grid;
  gap: 12px;
}

.research-stack .research-card {
  margin: 0;
}

/* FULL-WIDTH NDVI */
.research-wide {
  margin: 25px 0 30px;
}

.research-wide a {
  display: block;
  line-height: 0;
}

.research-wide img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  cursor: zoom-in;
}

.research-wide figcaption {
  font-size: 0.82em;
  color: #666;
  text-align: center;
  line-height: 1.5;
  margin-top: 10px;
}

/* KEY FINDINGS */
.research-finding {
  border-left: 3px solid #244b75;
  padding: 8px 0 8px 15px;
  margin: 22px 0;
  font-size: 0.92em;
  line-height: 1.6;
}

/* COLLAPSIBLE DETAILS */
.research-details {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 13px 16px;
  margin: 20px 0;
  font-size: 0.9em;
}

.research-details summary {
  cursor: pointer;
  font-weight: 600;
  color: #244b75;
}

.research-details p {
  margin: 12px 0 4px;
}

/* SECTION DIVIDER */
.research-divider {
  border: 0;
  border-top: 1px solid #ddd;
  margin: 45px 0;
}

/* COMMA-SEPARATED RESEARCH INTERESTS */
.research-interests {
  color: #444;
  font-size: 0.95em;
  line-height: 1.8;
  margin-top: 12px;
}

/* MOBILE */
@media (max-width: 700px) {
  .research-grid {
    grid-template-columns: 1fr;
    gap: 22px;
  }
}
</style>

<p class="research-intro">
My research combines Earth observation, remote sensing,
GIS, and machine learning to investigate agricultural
systems and environmental change.
</p>

<hr class="research-divider">

<div class="research-section">

<h2 class="research-heading">01 / Master's Thesis</h2>

<h3>Crop Type Mapping in Smallholder Agricultural Systems of Mali</h3>

<p class="research-subtitle">
Exploring how Sentinel-1 radar and Sentinel-2 optical
observations can improve crop type mapping across the
growing season in Dioila, Mali.
</p>

<div class="research-tags">
<span class="research-tag">Sentinel-1 SAR</span>
<span class="research-tag">Sentinel-2</span>
<span class="research-tag">Random Forest</span>
<span class="research-tag">Multi-Sensor Fusion</span>
<span class="research-tag">Crop Mapping</span>
<span class="research-tag">Mali</span>
</div>

<h3>Study Area &amp; Research Workflow</h3>

<div class="research-grid">

<figure class="research-card">
<a href="{{ '/images/study_Area_Map.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/study_Area_Map.jpg' | relative_url }}" alt="Study area map in Dioila, Mali" loading="lazy">
</a>
<figcaption>Study area and reference data distribution</figcaption>
</figure>

<figure class="research-card">
<a href="{{ '/images/workflow.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/workflow.jpg' | relative_url }}" alt="Multi-sensor crop classification workflow" loading="lazy">
</a>
<figcaption>Multi-temporal satellite classification workflow</figcaption>
</figure>

</div>

<h3>Research Outputs</h3>

<div class="research-grid">

<figure class="research-card">
<h4>Crop Classification Map</h4>
<a href="{{ '/images/Crop_Classification_Map.jpg' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/Crop_Classification_Map.jpg' | relative_url }}" alt="Crop classification in Dioila" loading="lazy">
</a>
<figcaption>
Crop classification using Sentinel-1 and Sentinel-2
</figcaption>
</figure>

<div class="research-card">
<h4>Feature Importance</h4>

<div class="research-stack">

<figure class="research-card">
<a href="{{ '/images/Feature_Importance_Graph_1.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/Feature_Importance_Graph_1.png' | relative_url }}" alt="Feature importance graph one" loading="lazy">
</a>
</figure>

<figure class="research-card">
<a href="{{ '/images/Feature_Importance_Graph_2.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/Feature_Importance_Graph_2.png' | relative_url }}" alt="Feature importance graph two" loading="lazy">
</a>
</figure>

</div>

<p style="font-size:0.8em;color:#666;text-align:center;">
Satellite-derived predictors contributing to crop discrimination
</p>
</div>

</div>

<div class="research-finding">
<strong>Key finding:</strong> Combining Sentinel-1 and Sentinel-2
observations produced the strongest overall classification
performance, with temporal information improving crop discrimination.
</div>

<details class="research-details">
<summary>Explore research methods and additional findings</summary>

<p>
The study evaluated Sentinel-1 and Sentinel-2 observations individually
and in combination across different stages of the growing season.
A Random Forest classifier was applied using spectral, vegetation,
radar, and temporal features.
</p>

<p>
Sentinel-2 performed better than Sentinel-1 when used individually,
while multi-sensor fusion improved overall crop discrimination.
Later-season observations provided valuable information for
distinguishing crop types.
</p>

<p>
Cross-temporal fusion also demonstrated how earlier optical
observations can provide complementary information when
concurrent optical data are unavailable.
</p>

</details>

</div>

<hr class="research-divider">

<div class="research-section">

<h2 class="research-heading">02 / Research Internship</h2>

<h3>VITO Remote Sensing | Belgium</h3>

<p class="research-subtitle">
Assessing Main-Season Crop Phenology in European
HRL Cropland Products (2025–2026).
</p>

<div class="research-tags">
<span class="research-tag">Copernicus HRL</span>
<span class="research-tag">Crop Phenology</span>
<span class="research-tag">Python</span>
<span class="research-tag">QGIS</span>
<span class="research-tag">NDVI</span>
<span class="research-tag">Validation</span>
</div>

<h3>From Outlier Detection to Satellite Validation</h3>

<p style="font-size:0.9em;color:#666;">
Statistical detection → Spatial patterns → NDVI validation
</p>

<div class="research-grid">

<figure class="research-card">
<h4>01 | Statistical Analysis</h4>
<a href="{{ '/images/statistical_analysis.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/statistical_analysis.png' | relative_url }}" alt="Wheat harvest-date statistical analysis" loading="lazy">
</a>
<figcaption>
Statistical and agronomic wheat harvest-date distributions
in Belgium and Sweden (2018)
</figcaption>
</figure>

<figure class="research-card">
<h4>02 | Spatial Distribution</h4>
<a href="{{ '/images/spatial_distribution.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/spatial_distribution.png' | relative_url }}" alt="Spatial distribution of wheat harvest outliers" loading="lazy">
</a>
<figcaption>
Spatial patterns of upper and lower wheat
harvest-date outliers (2018)
</figcaption>
</figure>

</div>

<h3>03 | NDVI-Based Validation</h3>

<figure class="research-wide">
<a href="{{ '/images/NDVI.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
<img src="{{ '/images/NDVI.png' | relative_url }}" alt="NDVI-based wheat harvest-date validation" loading="lazy">
</a>
<figcaption>
NDVI time-series assessment of wheat harvest-date
outliers in Belgium (2019)
</figcaption>
</figure>

<div class="research-finding">
<strong>Key finding:</strong> Statistical outliers do not always
represent agronomic anomalies. Spatial analysis and NDVI
time series provide additional evidence for evaluating
crop phenology products.
</div>

<details class="research-details">
<summary>Explore internship methodology and findings</summary>

<p>
I evaluated crop emergence and harvest-date information in
European HRL Cropland products using statistical outlier detection,
agronomic thresholds, spatial analysis, and satellite-derived NDVI
time series.
</p>

<p>
The analysis covered seven European countries for 2018 and 2019,
focusing on wheat, barley, maize, and potato where applicable.
</p>

<p>
Spatial outliers frequently occurred in structured patterns,
including near field boundaries. NDVI time series were used
to assess whether selected harvest-date outliers aligned with
vegetation decline.
</p>

</details>

</div>

<hr class="research-divider">

<h2>Research Interests</h2>

<p class="research-interests">
Earth Observation and Remote Sensing, GIS and GeoAI,
Agricultural Monitoring and Food Security,
Vegetation and Land Cover Dynamics,
Hydrology and Water Resources,
Climate Change and Environmental Modelling,
Natural Hazards and Disaster Risk,
Satellite Time-Series Analysis.
</p>
