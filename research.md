---
layout: single
title: "Research"
permalink: /research/
author_profile: true
classes: wide
---

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<style>

/* =========================================
   WIDE PAGE LAYOUT
========================================= */

@media screen and (min-width: 1024px) {

  #main {
    max-width: 1600px !important;
    width: 95% !important;
    margin-left: auto !important;
    margin-right: auto !important;
  }

  .page {
    width: calc(100% - 270px) !important;
    max-width: none !important;
    padding-right: 20px !important;
    box-sizing: border-box;
  }

  .page__inner-wrap,
  .page__content {
    width: 100% !important;
    max-width: none !important;
  }

}


/* =========================================
   GENERAL RESEARCH PAGE
========================================= */

.research-intro {
  font-size: 1.02em;
  line-height: 1.75;
  margin-bottom: 20px;
}

.research-interests {
  font-size: 0.94em;
  line-height: 1.8;
  padding: 16px 18px;
  background: #f0f7f6;
  color: #344c4d;
  border-left: 4px solid #287f78;
  border-radius: 6px;
  margin-bottom: 35px;
}

.research-section {
  margin: 40px 0 50px;
}

.research-heading {
  margin-bottom: 10px;
}

.research-subtitle {
  font-size: 0.91em;
  line-height: 1.7;
  color: #687578;
  margin-bottom: 24px;
}


/* =========================================
   INTERACTIVE RESEARCH FILTERS
========================================= */

.research-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 20px 0 26px;
}

.research-filter {
  background: #ffffff;
  color: #287f78;
  border: 1px solid #b9d5d2;
  padding: 8px 15px;
  border-radius: 20px;
  font-size: 0.76em;
  cursor: pointer;
  transition: all 0.2s ease;
}

.research-filter:hover,
.research-filter.active {
  background: #287f78;
  color: #ffffff;
  border-color: #287f78;
}


/* =========================================
   RESEARCH CARDS
========================================= */

.research-card {
  border: 1px solid #dde5e5;
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 28px;
  background: #ffffff;
  color: #263638;
  box-shadow: 0 3px 12px rgba(0,0,0,0.04);
  transition: box-shadow 0.25s ease;
  scroll-margin-top: 90px;
}

.research-card:hover {
  box-shadow: 0 6px 20px rgba(0,0,0,0.09);
}

.research-card-header {
  padding: 24px;
  background: linear-gradient(
    135deg,
    #edf7f5,
    #f7fafb
  );
  border-bottom: 1px solid #e3eceb;
}

.research-card-body {
  padding: 24px;
}

.research-icon {
  font-size: 1.9em;
  margin-bottom: 8px;
}

.research-category {
  color: #287f78;
  font-size: 0.67em;
  font-weight: 700;
  letter-spacing: 1.3px;
  text-transform: uppercase;
}

.research-location {
  font-size: 0.76em;
  color: #637779;
  margin-top: 6px;
}

.research-card h3 {
  color: #233d40;
  font-size: 1.16em;
  margin: 12px 0;
  line-height: 1.4;
}

.research-card p {
  font-size: 0.91em;
  line-height: 1.7;
}

.research-card li {
  font-size: 0.87em;
  line-height: 1.7;
}


/* =========================================
   RESEARCH METHOD TAGS
========================================= */

.research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin: 15px 0;
}

.research-tag {
  padding: 5px 11px;
  border-radius: 15px;
  background: #e8f3f1;
  color: #286960;
  font-size: 0.69em;
  font-weight: 500;
}


/* =========================================
   EXPANDABLE RESEARCH DESCRIPTIONS
========================================= */

.research-details {
  border: none;
  margin: 15px 0;
}

.research-details summary {
  font-size: 0.85em;
  color: #287f78;
  font-weight: 600;
  cursor: pointer;
  padding: 10px 0;
}

.research-details-content {
  border-left: 3px solid #a2cbc5;
  padding: 5px 0 5px 17px;
  margin-top: 10px;
}


/* =========================================
   RESEARCH FIGURES AND OUTPUTS
========================================= */

.output-heading {
  color: #344e50;
  font-size: 1em;
  margin: 26px 0 14px;
}

.output-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  margin: 18px 0 28px;
}

.output-figure {
  margin: 0;
  min-width: 0;
  padding: 12px;
  border: 1px solid #e1e8e8;
  border-radius: 9px;
  background: #ffffff;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}

.output-figure a {
  display: block;
  width: 100%;
}

.output-figure img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 5px;
  cursor: zoom-in;
  transition: transform 0.2s ease;
}

.output-figure img:hover {
  transform: scale(1.015);
}

.output-figure figcaption {
  font-size: 0.78em;
  line-height: 1.5;
  text-align: center;
  color: #617173;
  margin-top: 12px;
  padding: 5px;
}

.output-wide {
  grid-column: 1 / -1;
}

.figure-number {
  font-weight: 600;
  color: #287f78;
}

.figure-hint {
  font-size: 0.75em;
  color: #718184;
  text-align: center;
  margin: 8px 0 18px;
}


/* =========================================
   INTERNSHIP METHODOLOGY FIGURE
========================================= */

.internship-methodology {
  width: 100%;
  max-width: 650px;
  margin: 0 auto;
  padding: 16px;
  background: #ffffff;
  box-sizing: border-box;
  justify-self: center;
}

.internship-methodology img {
  display: block;
  width: auto;
  max-width: 100%;
  height: auto;
  max-height: 450px;
  object-fit: contain;
  margin: 0 auto;
  cursor: zoom-in;
}


/* =========================================
   EMI CONDUCTIVITY MAP
========================================= */

.emi-figure {
  width: 100%;
  max-width: 550px;
  margin: 0 auto;
  padding: 16px;
  justify-self: center;
  box-sizing: border-box;
}

.emi-figure img {
  display: block;
  width: auto;
  max-width: 100%;
  height: auto;
  max-height: 450px;
  object-fit: contain;
  margin: 0 auto;
  cursor: zoom-in;
}


/* =========================================
   INDIVIDUAL RESEARCH CONTRIBUTION
========================================= */

.contribution-note {
  padding: 14px 16px;
  background: #edf6f3;
  color: #345b54;
  border-left: 3px solid #287f78;
  border-radius: 5px;
  font-size: 0.85em;
  line-height: 1.7;
  margin: 18px 0;
}


/* =========================================
   FULL-SCREEN IMAGE VIEWER
========================================= */

.research-lightbox {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 99999;
  background: rgba(12, 20, 23, 0.96);
  padding: 50px 20px 30px;
  box-sizing: border-box;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}

.research-lightbox.active {
  display: flex;
}

.research-lightbox img {
  max-width: 92vw;
  max-height: 75vh;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 5px;
  background: #ffffff;
}

.lightbox-close {
  position: absolute;
  top: 12px;
  right: 25px;
  color: #ffffff;
  font-size: 36px;
  background: transparent;
  border: none;
  cursor: pointer;
}

.lightbox-caption {
  color: #ffffff;
  font-size: 0.85em;
  text-align: center;
  margin-top: 15px;
  max-width: 85vw;
}

.lightbox-navigation {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-top: 15px;
}

.lightbox-nav-button {
  background: rgba(255,255,255,0.13);
  color: #ffffff;
  border: 1px solid rgba(255,255,255,0.4);
  padding: 8px 18px;
  border-radius: 6px;
  cursor: pointer;
}

.lightbox-counter {
  color: #ffffff;
  font-size: 0.8em;
}


/* =========================================
   ONGOING RESEARCH
========================================= */

.research-status {
  display: inline-block;
  background: #fff3d8;
  color: #916219;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.72em;
  font-weight: 600;
  margin-top: 10px;
}

.research-note {
  padding: 14px 16px;
  background: #f3f7f8;
  border-left: 3px solid #7ba7ad;
  color: #56696e;
  font-size: 0.8em;
  line-height: 1.7;
  border-radius: 5px;
  margin-top: 18px;
}


/* =========================================
   GENERAL RESEARCH APPROACH
========================================= */

.methodology-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 15px;
}

.methodology-step {
  position: relative;
  text-align: center;
  padding: 22px 14px;
  background: #f1f7f6;
  color: #344e50;
  border: 1px solid #dde9e7;
  border-radius: 9px;
}

.step-number {
  font-size: 0.62em;
  color: #287f78;
  letter-spacing: 1.5px;
  font-weight: 700;
}

.step-icon {
  font-size: 1.9em;
  margin: 12px 0;
}

.step-title {
  font-size: 0.85em;
  font-weight: 700;
  margin-bottom: 8px;
}

.step-description {
  font-size: 0.75em;
  line-height: 1.6;
  color: #647779;
}


/* =========================================
   INTERACTIVE RESEARCH MAP
========================================= */

#research-map {
  width: 100%;
  height: 520px;
  border: 1px solid #d8e3e3;
  border-radius: 10px;
  background: #eaf1f3;
  z-index: 1;
}

.map-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 15px 0;
}

.map-filter {
  border: 1px solid #c9dcd9;
  background: #ffffff;
  color: #356e67;
  padding: 7px 13px;
  border-radius: 20px;
  font-size: 0.75em;
  cursor: pointer;
}

.map-filter.active,
.map-filter:hover {
  background: #287f78;
  color: #ffffff;
}

.map-legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
  padding: 16px 0 8px;
}

.map-legend-item {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 0.75em;
}

.legend-circle {
  display: inline-block;
  width: 11px;
  height: 11px;
  border-radius: 50%;
}

.map-note {
  font-size: 0.73em;
  line-height: 1.6;
  text-align: center;
  color: #6a797b;
  margin-top: 10px;
}

.map-popup {
  min-width: 160px;
  max-width: 240px;
}

.map-popup strong {
  color: #276f67;
  font-size: 1.05em;
}

.map-popup p {
  font-size: 0.88em;
  margin: 7px 0;
}


/* =========================================
   RESEARCH TOOLS
========================================= */

.research-tools-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 15px;
}

.research-tool {
  text-align: center;
  padding: 22px 12px;
  background: #f8fafb;
  color: #344e50;
  border: 1px solid #e0e9e9;
  border-radius: 9px;
  transition: transform 0.2s ease;
}

.research-tool:hover {
  transform: translateY(-4px);
}

.tool-icon {
  font-size: 1.8em;
  margin-bottom: 10px;
}

.tool-title {
  font-size: 0.85em;
  font-weight: 700;
}

.tool-description {
  font-size: 0.75em;
  color: #647779;
  margin-top: 6px;
}


/* =========================================
   MOBILE RESPONSIVE DESIGN
========================================= */

@media (max-width: 900px) {

  .methodology-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

}

@media (max-width: 650px) {

  .research-card-header,
  .research-card-body {
    padding: 17px;
  }

  .output-gallery {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .research-tools-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .methodology-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  #research-map {
    height: 360px;
  }

  .internship-methodology,
  .emi-figure {
    padding: 8px;
    max-width: 100%;
  }

  .internship-methodology img,
  .emi-figure img {
    max-height: 350px;
  }

  .lightbox-navigation {
    gap: 8px;
  }

  .lightbox-nav-button {
    padding: 8px 10px;
  }

}

</style>


<!-- =========================================
     RESEARCH INTRODUCTION
========================================= -->

<div class="research-intro">

My research focuses on understanding environmental processes and landscape dynamics through Earth observation, geospatial analysis, and environmental modelling. I am particularly interested in integrating satellite observations, field information, and data-driven approaches to address environmental challenges across different geographical scales.

</div>

<div class="research-interests">

<strong>Research interests:</strong>
Earth Observation, Remote Sensing, GIS, Agricultural Monitoring, Vegetation Dynamics, Hydrology, Soil Spatial Variability, Environmental Geophysics, Land Use and Land Cover Change, Climate Change, Disaster Risk, Environmental Monitoring, Environmental Modelling, Machine Learning.

</div>


<!-- =========================================
     FEATURED RESEARCH
========================================= -->

<section class="research-section">

<h2 class="research-heading">Featured Research</h2>

<p class="research-subtitle">
Selected research projects spanning agricultural monitoring,
Earth observation, environmental modelling, soil characterization
and disaster risk. Explore research methodologies,
scientific figures and spatial outputs.
</p>

<div class="research-filters">

<button type="button" class="research-filter active"
data-filter="all" aria-pressed="true">
All Research
</button>

<button type="button" class="research-filter"
data-filter="remote-sensing" aria-pressed="false">
Remote Sensing
</button>

<button type="button" class="research-filter"
data-filter="agriculture" aria-pressed="false">
Agriculture
</button>

<button type="button" class="research-filter"
data-filter="hydrology" aria-pressed="false">
Hydrology
</button>

<button type="button" class="research-filter"
data-filter="soil" aria-pressed="false">
Soil &amp; Geophysics
</button>

<button type="button" class="research-filter"
data-filter="disaster" aria-pressed="false">
Disaster Risk
</button>

<button type="button" class="research-filter"
data-filter="machine-learning" aria-pressed="false">
Machine Learning
</button>

</div>


<!-- =========================================
     PROJECT 1: MASTER'S RESEARCH
========================================= -->

<article class="research-card"
id="crop-mapping"
data-category="remote-sensing agriculture machine-learning">

<div class="research-card-header">

<div class="research-icon">🛰️</div>

<div class="research-category">
Master's Research
</div>

<div class="research-location">
Dioïla, Mali, West Africa
</div>

<h3>Satellite-Based Crop Type Mapping</h3>

<p>
Mapping crop types in smallholder agricultural systems using
multi-temporal optical and radar satellite observations.
</p>

<div class="research-tags">

<span class="research-tag">Sentinel-1</span>
<span class="research-tag">Sentinel-2</span>
<span class="research-tag">Random Forest</span>
<span class="research-tag">Google Earth Engine</span>
<span class="research-tag">Agricultural Monitoring</span>

</div>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
This research investigates the integration of optical and
synthetic aperture radar observations for crop-type mapping
in heterogeneous smallholder agricultural landscapes in the
cotton belt of Mali.
</p>

<ul>
<li>Multi-temporal satellite data analysis</li>
<li>Optical and radar data integration</li>
<li>Seasonal crop discrimination</li>
<li>Machine learning classification</li>
<li>Classification accuracy assessment</li>
<li>Satellite predictor importance analysis</li>
</ul>

</div>

</details>

<h4 class="output-heading">
Study Area and Research Workflow
</h4>

<div class="output-gallery">

<figure class="output-figure">

<a href="/images/study_Area_Map.jpg"
class="research-image-link">

<img
src="/images/study_Area_Map.jpg"
alt="Study area of crop mapping research in Mali"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 1.</span>
Study area and geographical context of the research.
</figcaption>

</figure>

<figure class="output-figure">

<a href="/images/workflow.jpg"
class="research-image-link">

<img
src="/images/workflow.jpg"
alt="Satellite-based crop classification workflow"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 2.</span>
Research methodology and satellite data processing workflow.
</figcaption>

</figure>

</div>

<h4 class="output-heading">
Crop Classification and Research Outputs
</h4>

<div class="output-gallery">

<figure class="output-figure output-wide">

<a href="/images/Crop_Classification_Map.jpg"
class="research-image-link">

<img
src="/images/Crop_Classification_Map.jpg"
alt="Satellite-based crop classification map of Mali"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 3.</span>
Satellite-based crop-type classification results
in the smallholder agricultural landscape of Mali.
</figcaption>

</figure>

<figure class="output-figure">

<a href="/images/Feature_Importance_Graph_1.png"
class="research-image-link">

<img
src="/images/Feature_Importance_Graph_1.png"
alt="Feature importance analysis graph one"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 4.</span>
Feature importance analysis of satellite-derived predictors.
</figcaption>

</figure>

<figure class="output-figure">

<a href="/images/Feature_Importance_Graph_2.png"
class="research-image-link">

<img
src="/images/Feature_Importance_Graph_2.png"
alt="Feature importance analysis graph two"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 5.</span>
Additional analysis of predictor importance
for crop-type classification.
</figcaption>

</figure>

</div>

<p class="figure-hint">
Click any figure to enlarge it and browse the research outputs.
</p>

</div>

</article>


<!-- =========================================
     PROJECT 2: ALPHAEARTH
========================================= -->

<article class="research-card"
id="alphaearth"
data-category="remote-sensing agriculture machine-learning">

<div class="research-card-header">

<div class="research-icon">🌐</div>

<div class="research-category">
Ongoing Research
</div>

<div class="research-location">
Mali, West Africa
</div>

<h3>Satellite Embeddings for Agricultural Mapping</h3>

<p>
Exploring satellite-based feature embeddings for
crop-type classification and agricultural monitoring.
</p>

<div class="research-tags">

<span class="research-tag">AlphaEarth</span>
<span class="research-tag">Satellite Embeddings</span>
<span class="research-tag">Machine Learning</span>
<span class="research-tag">Google Earth Engine</span>

</div>

<span class="research-status">
Research in Progress
</span>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
This ongoing research explores the application of
AlphaEarth satellite embeddings to agricultural classification
and investigates their potential relative to conventional
satellite-derived features.
</p>

<ul>
<li>64-dimensional satellite embeddings</li>
<li>Satellite feature representation</li>
<li>Crop-type classification</li>
<li>Comparative model evaluation</li>
<li>Repeated model validation</li>
<li>Classification uncertainty</li>
</ul>

</div>

</details>

<div class="research-note">

This research is currently in progress.
Research figures, classification outputs and comparative
performance assessments will be added following completion
of the analysis.

</div>

</div>

</article>


<!-- =========================================
     PROJECT 3: VITO INTERNSHIP
========================================= -->

<article class="research-card"
id="vito-research"
data-category="remote-sensing agriculture">

<div class="research-card-header">

<div class="research-icon">🗺️</div>

<div class="research-category">
Research Internship
</div>

<div class="research-location">
VITO Remote Sensing, Belgium
</div>

<h3>Land Cover Product Evaluation and Validation</h3>

<p>
Evaluation of high-resolution land-cover products and
satellite-derived agricultural information to assess
their quality and suitability for environmental applications.
</p>

<div class="research-tags">

<span class="research-tag">Land Cover</span>
<span class="research-tag">Product Validation</span>
<span class="research-tag">Earth Observation</span>
<span class="research-tag">NDVI</span>
<span class="research-tag">GIS</span>

</div>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
Research internship experience at VITO Remote Sensing
focusing on the evaluation and validation of high-resolution
land-cover products and agricultural information.
The analysis combines statistical assessment,
spatial investigation and satellite-derived vegetation
time series.
</p>

<ul>
<li>Land-cover product evaluation</li>
<li>Statistical analysis of harvest-date information</li>
<li>Spatial distribution of agricultural outliers</li>
<li>NDVI time-series analysis</li>
<li>Satellite-based validation</li>
</ul>

</div>

</details>


<!-- INTERNSHIP METHODOLOGY -->

<h4 class="output-heading">
Internship Methodology
</h4>

<div class="output-gallery">

<figure class="output-figure output-wide internship-methodology">

<a href="/images/Internship_methodology.png"
class="research-image-link">

<img
src="/images/Internship_methodology.png"
alt="VITO internship research methodology flowchart"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 6.</span>
Methodological framework of the research internship,
including statistical assessment, spatial analysis
and satellite-based validation of agricultural
harvest-date information.
</figcaption>

</figure>

</div>

<p class="figure-hint">
Click the methodology flowchart to enlarge it.
</p>


<!-- INTERNSHIP RESEARCH OUTPUTS -->

<h4 class="output-heading">
Research Outputs
</h4>

<div class="output-gallery">

<figure class="output-figure">

<a href="/images/statistical_analysis.png"
class="research-image-link">

<img
src="/images/statistical_analysis.png"
alt="Statistical analysis of agricultural harvest dates"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 7.</span>
Statistical and agronomic assessment of wheat
harvest-date distributions in Belgium and Sweden.
</figcaption>

</figure>

<figure class="output-figure">

<a href="/images/spatial_distribution.png"
class="research-image-link">

<img
src="/images/spatial_distribution.png"
alt="Spatial distribution of agricultural outliers"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 8.</span>
Spatial distribution of wheat harvest-date outliers.
</figcaption>

</figure>

<figure class="output-figure output-wide">

<a href="/images/NDVI.png"
class="research-image-link">

<img
src="/images/NDVI.png"
alt="NDVI time series analysis and validation"
loading="lazy">

</a>

<figcaption>
<span class="figure-number">Figure 9.</span>
NDVI time-series assessment of wheat
harvest-date outliers.
</figcaption>

</figure>

</div>

<p class="figure-hint">
Click any figure to explore the full-resolution research output.
</p>

</div>

</article>


<!-- =========================================
     PROJECT 4: EMI CONDUCTIVITY MAPPING
========================================= -->

<article class="research-card"
id="emi-research"
data-category="soil">

<div class="research-card-header">

<div class="research-icon">📡</div>

<div class="research-category">
Academic Course Project · Team-Based
</div>

<div class="research-location">
Smart Technology for Environmental Modelling
</div>

<h3>Soil Electrical Conductivity Mapping Using EMI</h3>

<p>
Investigation of spatial variability in soil electrical
conductivity using electromagnetic induction measurements
and geostatistical interpolation.
</p>

<div class="research-tags">

<span class="research-tag">Electromagnetic Induction</span>
<span class="research-tag">Geostatistics</span>
<span class="research-tag">Kriging</span>
<span class="research-tag">GIS</span>
<span class="research-tag">Soil Characterization</span>
<span class="research-tag">Environmental Monitoring</span>

</div>

</div>

<div class="research-card-body">

<div class="contribution-note">

<strong>My contribution:</strong>
As a member of a team-based academic course project,
I was specifically responsible for the EMI component,
including conductivity analysis, kriging-based spatial
interpolation and preparation of the conductivity map.

</div>

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
This work was undertaken as part of the Smart Technology
for Environmental Modelling course. My individual work
focused on analysing electromagnetic induction (EMI)
measurements to investigate spatial variability in
soil electrical conductivity.
</p>

<h4>Methodology</h4>

<ul>
<li>Analysis of EMI conductivity measurements</li>
<li>Geostatistical interpolation using kriging</li>
<li>Generation of a continuous conductivity surface</li>
<li>Spatial visualization and interpretation</li>
</ul>

<h4>Key Findings</h4>

<p>
The kriged EMI conductivity map demonstrates a clear
north–south gradient, with higher conductivity values
in the northern part of the study area and progressively
lower values toward the south.
</p>

<p>
The observed spatial pattern may reflect variations
in soil texture, moisture content or salinity.
Higher predicted conductivity may correspond to
finer-textured or wetter soils, whereas lower conductivity
may indicate coarser or drier soils.
</p>

<p>
These interpretations remain hypotheses that would
require additional soil measurements for confirmation.
The smooth interpolated surface reflects the
regional-scale variability captured by the kriging model.
</p>

</div>

</details>

<h4 class="output-heading">
EMI Conductivity Map
</h4>

<div class="output-gallery">

<figure class="output-figure output-wide emi-figure">

<a href="/images/Conductivity_Map.png"
class="research-image-link">

<img
src="/images/Conductivity_Map.png"
alt="Soil conductivity map derived from EMI measurements using kriging interpolation"
loading="lazy">

</a>

<figcaption>

<span class="figure-number">Figure 10.</span>

Spatial distribution of soil electrical conductivity
derived from EMI measurements using kriging interpolation,
prepared as my contribution to the team-based course project.

</figcaption>

</figure>

</div>

<p class="figure-hint">
Click the conductivity map to enlarge it.
</p>

</div>

</article>


<!-- =========================================
     PROJECT 5: FLOOD SUSCEPTIBILITY
========================================= -->

<article class="research-card"
id="flood-research"
data-category="hydrology disaster">

<div class="research-card-header">

<div class="research-icon">🌊</div>

<div class="research-category">
Research Experience
</div>

<div class="research-location">
Bangladesh
</div>

<h3>Flood Susceptibility and Disaster Risk</h3>

<p>
Understanding spatial patterns of flood susceptibility
and environmental hazards through geospatial techniques.
</p>

<div class="research-tags">

<span class="research-tag">GIS</span>
<span class="research-tag">Hydrology</span>
<span class="research-tag">Flood Mapping</span>
<span class="research-tag">Disaster Risk</span>

</div>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
Research experience investigating flood susceptibility
and the spatial distribution of environmental hazards
in riverine landscapes of Bangladesh.
</p>

<ul>
<li>Spatial assessment of flood susceptibility</li>
<li>Environmental and hydrological factors</li>
<li>Geospatial hazard mapping</li>
<li>Disaster risk assessment</li>
</ul>

</div>

</details>

</div>

</article>


<!-- =========================================
     PROJECT 6: DROUGHT RESEARCH
========================================= -->

<article class="research-card"
id="drought-research"
data-category="agriculture hydrology disaster">

<div class="research-card-header">

<div class="research-icon">☀️</div>

<div class="research-category">
Research Experience
</div>

<div class="research-location">
Lower Teesta Basin, Bangladesh
</div>

<h3>Drought Risk and Agricultural Vulnerability</h3>

<p>
Exploring agricultural drought risk and the relationship
between environmental conditions and human vulnerability.
</p>

<div class="research-tags">

<span class="research-tag">Drought</span>
<span class="research-tag">Agriculture</span>
<span class="research-tag">Risk Assessment</span>
<span class="research-tag">Vulnerability</span>

</div>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
Investigation of drought-related challenges and
the differences between perceived and assessed drought
risks in the Lower Teesta Basin of Bangladesh.
</p>

<ul>
<li>Agricultural drought assessment</li>
<li>Environmental vulnerability</li>
<li>Perceived and assessed drought risks</li>
<li>Human dimensions of environmental hazards</li>
</ul>

</div>

</details>

</div>

</article>


<!-- =========================================
     PROJECT 7: YIELD MODELLING
========================================= -->

<article class="research-card"
id="yield-research"
data-category="agriculture machine-learning">

<div class="research-card-header">

<div class="research-icon">🌾</div>

<div class="research-category">
Research Experience
</div>

<div class="research-location">
Bangladesh
</div>

<h3>Agricultural Yield Modelling</h3>

<p>
Investigating crop productivity and environmental
influences on agricultural production using
data-driven approaches.
</p>

<div class="research-tags">

<span class="research-tag">Crop Yield</span>
<span class="research-tag">Random Forest</span>
<span class="research-tag">Agricultural Modelling</span>
<span class="research-tag">Machine Learning</span>

</div>

</div>

<div class="research-card-body">

<details class="research-details">

<summary>Explore research</summary>

<div class="research-details-content">

<p>
Research on agricultural productivity, including
the application of machine learning to rice-yield
modelling and the investigation of environmental
influences on crop production.
</p>

<ul>
<li>Agricultural productivity assessment</li>
<li>Machine learning-based yield modelling</li>
<li>Environmental predictor analysis</li>
<li>Climate and crop productivity relationships</li>
</ul>

</div>

</details>

</div>

</article>

</section>


<!-- =========================================
     GENERAL RESEARCH APPROACH
========================================= -->

<section class="research-section">

<h2 class="research-heading">
Research Approach
</h2>

<p class="research-subtitle">
Integrating satellite observations, field measurements,
geospatial techniques and data-driven modelling to
investigate environmental processes.
</p>

<div class="methodology-grid">

<div class="methodology-step">

<div class="step-number">STEP 01</div>

<div class="step-icon">🛰️</div>

<div class="step-title">
Data Acquisition
</div>

<div class="step-description">
Satellite observations, field measurements
and reference datasets
</div>

</div>

<div class="methodology-step">

<div class="step-number">STEP 02</div>

<div class="step-icon">⚙️</div>

<div class="step-title">
Data Processing
</div>

<div class="step-description">
Preprocessing, feature extraction
and data integration
</div>

</div>

<div class="methodology-step">

<div class="step-number">STEP 03</div>

<div class="step-icon">📊</div>

<div class="step-title">
Modelling
</div>

<div class="step-description">
Machine learning, spatial analysis
and environmental modelling
</div>

</div>

<div class="methodology-step">

<div class="step-number">STEP 04</div>

<div class="step-icon">🗺️</div>

<div class="step-title">
Evaluation
</div>

<div class="step-description">
Validation, interpretation,
mapping and visualization
</div>

</div>

</div>

</section>


<!-- =========================================
     INTERACTIVE GEOGRAPHICAL RESEARCH MAP
========================================= -->

<section class="research-section">

<h2 class="research-heading">
Geographical Research Footprint
</h2>

<p class="research-subtitle">
Explore geographical locations associated with my research,
academic experience and international collaboration.
Select a category or click individual map markers
to learn more about each location.
</p>

<div class="map-filters">

<button type="button"
class="map-filter active"
data-map-filter="all"
aria-pressed="true">
All Locations
</button>

<button type="button"
class="map-filter"
data-map-filter="research"
aria-pressed="false">
Study Areas
</button>

<button type="button"
class="map-filter"
data-map-filter="institution"
aria-pressed="false">
Research Institutions
</button>

<button type="button"
class="map-filter"
data-map-filter="academic"
aria-pressed="false">
Universities
</button>

</div>

<div id="research-map"
aria-label="Interactive geographical research footprint">
</div>

<div class="map-legend">

<div class="map-legend-item">

<span class="legend-circle"
style="background:#d97732;"></span>

Research Study Area

</div>

<div class="map-legend-item">

<span class="legend-circle"
style="background:#287f78;"></span>

Research Institution

</div>

<div class="map-legend-item">

<span class="legend-circle"
style="background:#487ab5;"></span>

Academic Institution

</div>

</div>

<p class="map-note">

Zoom, pan and select individual markers to explore
research and academic activities.
Use the layer control to switch between satellite
imagery and street maps.
Locations are approximate.

</p>

</section>


<!-- =========================================
     RESEARCH TOOLS AND TECHNOLOGIES
========================================= -->

<section class="research-section">

<h2 class="research-heading">
Research Tools and Technologies
</h2>

<p class="research-subtitle">

Tools and computational approaches used for
Earth observation, spatial analysis, field-based
environmental monitoring and environmental modelling.

</p>

<div class="research-tools-grid">

<div class="research-tool">

<div class="tool-icon">🌍</div>

<div class="tool-title">
Google Earth Engine
</div>

<div class="tool-description">
Satellite data processing
</div>

</div>

<div class="research-tool">

<div class="tool-icon">🐍</div>

<div class="tool-title">
Python
</div>

<div class="tool-description">
Data analysis and modelling
</div>

</div>

<div class="research-tool">

<div class="tool-icon">🗺️</div>

<div class="tool-title">
ArcGIS Pro
</div>

<div class="tool-description">
Geospatial analysis
</div>

</div>

<div class="research-tool">

<div class="tool-icon">📍</div>

<div class="tool-title">
QGIS
</div>

<div class="tool-description">
Spatial analysis and mapping
</div>

</div>

<div class="research-tool">

<div class="tool-icon">🛰️</div>

<div class="tool-title">
Satellite Remote Sensing
</div>

<div class="tool-description">
Optical and radar observations
</div>

</div>

<div class="research-tool">

<div class="tool-icon">📈</div>

<div class="tool-title">
Machine Learning
</div>

<div class="tool-description">
Classification and prediction
</div>

</div>

<div class="research-tool">

<div class="tool-icon">📡</div>

<div class="tool-title">
Electromagnetic Induction
</div>

<div class="tool-description">
Soil electrical conductivity analysis
</div>

</div>

<div class="research-tool">

<div class="tool-icon">📊</div>

<div class="tool-title">
Geostatistics
</div>

<div class="tool-description">
Kriging and spatial interpolation
</div>

</div>

<div class="research-tool">

<div class="tool-icon">🌱</div>

<div class="tool-title">
Environmental Monitoring
</div>

<div class="tool-description">
Field and satellite-based assessment
</div>

</div>

</div>

</section>


<!-- =========================================
     FULL-SCREEN RESEARCH FIGURE VIEWER
========================================= -->

<div id="research-lightbox"
class="research-lightbox"
role="dialog"
aria-modal="true"
aria-label="Research figure viewer"
aria-hidden="true">

<button type="button"
class="lightbox-close"
id="lightbox-close"
aria-label="Close image viewer">

&times;

</button>

<img id="lightbox-image"
alt="Enlarged research figure">

<div id="lightbox-caption"
class="lightbox-caption">
</div>

<div class="lightbox-navigation">

<button type="button"
id="previous-image"
class="lightbox-nav-button">

← Previous

</button>

<span id="lightbox-counter"
class="lightbox-counter">
</span>

<button type="button"
id="next-image"
class="lightbox-nav-button">

Next →

</button>

</div>

</div>


<!-- =========================================
     LEAFLET LIBRARY
========================================= -->

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>


<!-- =========================================
     JAVASCRIPT
========================================= -->

<script>

function initializeResearchPage() {

  /* =======================================
     RESEARCH CATEGORY FILTERS
  ======================================= */

  const filterButtons =
    document.querySelectorAll(".research-filter");

  const researchCards =
    document.querySelectorAll(".research-card");

  filterButtons.forEach(function (button) {

    button.addEventListener("click", function () {

      filterButtons.forEach(function (btn) {
        btn.classList.remove("active");
        btn.setAttribute("aria-pressed", "false");
      });

      button.classList.add("active");
      button.setAttribute("aria-pressed", "true");

      const selectedCategory =
        button.getAttribute("data-filter");

      researchCards.forEach(function (card) {

        const categories =
          (card.getAttribute("data-category") || "")
          .split(" ");

        if (
          selectedCategory === "all" ||
          categories.includes(selectedCategory)
        ) {

          card.style.display = "";

        } else {

          card.style.display = "none";

        }

      });

    });

  });


  /* =======================================
     INTERACTIVE IMAGE VIEWER
  ======================================= */

  const lightbox =
    document.getElementById("research-lightbox");

  const lightboxImage =
    document.getElementById("lightbox-image");

  const lightboxCaption =
    document.getElementById("lightbox-caption");

  const lightboxCounter =
    document.getElementById("lightbox-counter");

  const imageLinks =
    Array.from(
      document.querySelectorAll(".research-image-link")
    );

  const closeButton =
    document.getElementById("lightbox-close");

  let currentImage = 0;
  let previousFocus = null;
  let previousOverflow = "";

  function showImage(index) {

    if (!imageLinks.length) return;

    currentImage =
      (index + imageLinks.length) % imageLinks.length;

    const selectedLink =
      imageLinks[currentImage];

    const figure =
      selectedLink.closest("figure");

    const image =
      selectedLink.querySelector("img");

    const caption =
      figure.querySelector("figcaption");

    lightboxImage.src =
      selectedLink.getAttribute("href");

    lightboxImage.alt =
      image ? image.alt : "Research figure";

    lightboxCaption.textContent =
      caption ? caption.textContent.trim() : "";

    lightboxCounter.textContent =
      (currentImage + 1) + " / " + imageLinks.length;

  }

  function openLightbox(index) {

    previousFocus = document.activeElement;
    previousOverflow = document.body.style.overflow;

    showImage(index);

    lightbox.classList.add("active");

    lightbox.setAttribute("aria-hidden", "false");

    document.body.style.overflow = "hidden";

    closeButton.focus();

  }

  function closeLightbox() {

    lightbox.classList.remove("active");

    lightbox.setAttribute("aria-hidden", "true");

    document.body.style.overflow = previousOverflow;

    if (previousFocus) {
      previousFocus.focus();
    }

  }

  imageLinks.forEach(function (link, index) {

    link.addEventListener("click", function (event) {

      event.preventDefault();

      openLightbox(index);

    });

  });

  closeButton.addEventListener(
    "click",
    closeLightbox
  );

  document.getElementById("previous-image")
    .addEventListener("click", function () {

      showImage(currentImage - 1);

    });

  document.getElementById("next-image")
    .addEventListener("click", function () {

      showImage(currentImage + 1);

    });

  lightbox.addEventListener("click", function (event) {

    if (event.target === lightbox) {

      closeLightbox();

    }

  });

  document.addEventListener("keydown", function (event) {

    if (!lightbox.classList.contains("active")) {
      return;
    }

    if (event.key === "Escape") {

      closeLightbox();

    }

    if (event.key === "ArrowRight") {

      event.preventDefault();
      showImage(currentImage + 1);

    }

    if (event.key === "ArrowLeft") {

      event.preventDefault();
      showImage(currentImage - 1);

    }

    if (event.key === "Tab") {

      const focusable =
        lightbox.querySelectorAll("button");

      const first = focusable[0];
      const last = focusable[focusable.length - 1];

      if (
        event.shiftKey &&
        document.activeElement === first
      ) {

        event.preventDefault();
        last.focus();

      } else if (
        !event.shiftKey &&
        document.activeElement === last
      ) {

        event.preventDefault();
        first.focus();

      }

    }

  });


  /* =======================================
     INTERACTIVE LEAFLET MAP
  ======================================= */

  if (typeof L === "undefined") {

    document.getElementById("research-map").textContent =
      "The interactive map could not load. Please refresh the page.";

    return;

  }

  const researchMap = L.map("research-map", {

    scrollWheelZoom: false,

    worldCopyJump: true,

    minZoom: 2

  }).setView([30, 30], 2);


  /* STREET BASE MAP */

  const streetMap = L.tileLayer(

    "https://tile.openstreetmap.org/{z}/{x}/{y}.png",

    {

      maxZoom: 19,

      attribution:
        '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'

    }

  );

  streetMap.addTo(researchMap);


  /* SATELLITE BASE MAP */

  const satelliteMap = L.tileLayer(

    "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",

    {

      maxZoom: 18,

      attribution:
        "Tiles &copy; Esri, Maxar, Earthstar Geographics and other imagery contributors"

    }

  );


  /* MAP LAYER SWITCHER */

  const baseMaps = {

    "Street Map": streetMap,

    "Satellite Imagery": satelliteMap

  };

  L.control.layers(baseMaps, null, {

    position: "topright"

  }).addTo(researchMap);


  /* SCALE BAR */

  L.control.scale({

    imperial: false,

    position: "bottomleft"

  }).addTo(researchMap);


  /* RESEARCH LOCATIONS */

  const locations = [

    {

      name: "Dioïla, Mali",

      coordinates: [12.49, -6.79],

      category: "research",

      color: "#d97732",

      title: "Satellite-Based Crop Type Mapping",

      description:
        "Multi-temporal Sentinel-1 and Sentinel-2 crop classification in smallholder agricultural systems.",

      link: "#crop-mapping"

    },

    {

      name: "Lower Teesta Basin, Bangladesh",

      coordinates: [25.72, 89.38],

      category: "research",

      color: "#d97732",

      title: "Flood and Drought Risk Research",

      description:
        "Research on flood susceptibility, agricultural drought and environmental vulnerability.",

      link: "#drought-research"

    },

    {

      name: "Bangladesh",

      coordinates: [24.10, 90.20],

      category: "research",

      color: "#d97732",

      title: "Agricultural Yield Modelling",

      description:
        "Agricultural productivity assessment and data-driven crop yield modelling.",

      link: "#yield-research"

    },

    {

      name: "VITO Remote Sensing, Belgium",

      coordinates: [51.19, 5.11],

      category: "institution",

      color: "#287f78",

      title: "Research Internship",

      description:
        "Land-cover product evaluation, agricultural monitoring and satellite-based validation.",

      link: "#vito-research"

    },

    {

      name: "Lund University, Sweden",

      coordinates: [55.705, 13.193],

      category: "academic",

      color: "#487ab5",

      title: "Erasmus Mundus Master's Programme",

      description:
        "Geo-Information Science and Earth Observation for Environmental Modelling and Management."

    },

    {

      name: "UCLouvain, Belgium",

      coordinates: [50.669, 4.615],

      category: "academic",

      color: "#487ab5",

      title: "Erasmus Mundus Master's Programme",

      description:
        "Academic experience in geospatial science, Earth observation and environmental monitoring."

    }

  ];


  /* CREATE MAP MARKERS */

  const markerGroup = L.featureGroup()
    .addTo(researchMap);

  const markers = [];

  locations.forEach(function (location) {

    const marker = L.circleMarker(

      location.coordinates,

      {

        radius: 8,

        fillColor: location.color,

        color: "#ffffff",

        weight: 2,

        opacity: 1,

        fillOpacity: 0.95

      }

    );

    let popupContent =

      '<div class="map-popup">' +

      '<strong>' + location.name + '</strong>' +

      '<p><b>' + location.title + '</b></p>' +

      '<p>' + location.description + '</p>';

    if (location.link) {

      popupContent +=

        '<a href="' + location.link + '">' +

        'Explore research</a>';

    }

    popupContent += '</div>';

    marker.bindPopup(popupContent);

    marker.bindTooltip(location.name, {

      direction: "top",

      offset: [0, -8]

    });

    marker.on("mouseover", function () {

      marker.setRadius(11);

    });

    marker.on("mouseout", function () {

      marker.setRadius(8);

    });

    markerGroup.addLayer(marker);

    markers.push({

      marker: marker,

      category: location.category

    });

  });


  /* AUTOMATIC MAP EXTENT */

  if (markerGroup.getLayers().length > 0) {

    researchMap.fitBounds(

      markerGroup.getBounds(),

      {

        padding: [35, 35],

        maxZoom: 5

      }

    );

  }


  /* MAP CATEGORY FILTERS */

  const mapFilterButtons =
    document.querySelectorAll(".map-filter");

  mapFilterButtons.forEach(function (button) {

    button.addEventListener("click", function () {

      mapFilterButtons.forEach(function (btn) {

        btn.classList.remove("active");
        btn.setAttribute("aria-pressed", "false");

      });

      button.classList.add("active");
      button.setAttribute("aria-pressed", "true");

      const selectedCategory =
        button.getAttribute("data-map-filter");

      markerGroup.clearLayers();

      markers.forEach(function (item) {

        if (

          selectedCategory === "all" ||

          item.category === selectedCategory

        ) {

          markerGroup.addLayer(item.marker);

        }

      });

      if (markerGroup.getLayers().length > 0) {

        researchMap.fitBounds(

          markerGroup.getBounds(),

          {

            padding: [40, 40],

            maxZoom: 5

          }

        );

      }

    });

  });


  /* NAVIGATE FROM MAP TO RESEARCH CARD */

  researchMap.on("popupopen", function (event) {

    const popupElement =
      event.popup.getElement();

    if (!popupElement) return;

    const researchLink =
      popupElement.querySelector('a[href^="#"]');

    if (!researchLink) return;

    researchLink.onclick = function (e) {

      e.preventDefault();

      const target = document.querySelector(

        researchLink.getAttribute("href")

      );

      if (!target) return;

      researchCards.forEach(function (card) {

        card.style.display = "";

      });

      filterButtons.forEach(function (button) {

        const isAll =
          button.getAttribute("data-filter") === "all";

        button.classList.toggle("active", isAll);

        button.setAttribute(
          "aria-pressed",
          String(isAll)
        );

      });

      const details =
        target.querySelector(".research-details");

      if (details) {
        details.open = true;
      }

      researchMap.closePopup();

      target.scrollIntoView({

        behavior: "smooth",

        block: "start"

      });

    };

  });


  /* MAP RESIZE CORRECTION */

  window.addEventListener("resize", function () {

    researchMap.invalidateSize();

  });

  setTimeout(function () {

    researchMap.invalidateSize();

  }, 300);

}


/* =========================================
   INITIALIZE PAGE
========================================= */

if (document.readyState === "loading") {

  document.addEventListener(
    "DOMContentLoaded",
    initializeResearchPage
  );

} else {

  initializeResearchPage();

}

</script>
