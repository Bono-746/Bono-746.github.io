
---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<style>

/* =========================================
   GENERAL RESEARCH PAGE
========================================= */

.research-container {
  width: 100%;
  margin: 0 auto;
  font-family: inherit;
}

.research-intro {
  font-size: 0.95em;
  line-height: 1.8;
  margin-bottom: 25px;
}

.research-section {
  margin: 40px 0 50px;
}

.research-heading {
  font-size: 1.4em;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid #28756b;
}

.research-subtitle {
  font-size: 0.88em;
  line-height: 1.7;
  margin-bottom: 20px;
  color: #777;
}


/* =========================================
   RESEARCH INTERESTS
========================================= */

.research-interests {
  background: #f0f7f5;
  color: #234a43;
  border-left: 4px solid #28756b;
  padding: 18px 20px;
  border-radius: 6px;
  margin: 20px 0 35px;
  line-height: 1.9;
  font-size: 0.88em;
}


/* =========================================
   RESEARCH PROJECT CARDS
========================================= */

.research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  align-items: start;
}

.research-card {
  border: 1px solid #dfe5e3;
  border-radius: 12px;
  overflow: hidden;
  background: #ffffff;
  color: #263238;
  box-shadow: 0 3px 12px rgba(0,0,0,0.06);
  transition: transform 0.25s ease,
              box-shadow 0.25s ease;
}

.research-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 22px rgba(0,0,0,0.12);
}

.research-card-visual {
  position: relative;
  height: 210px;
  overflow: hidden;
  background: linear-gradient(135deg, #173f39, #559b83);
  display: flex;
  align-items: center;
  justify-content: center;
}

.research-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  margin: 0;
}

.research-card:hover .research-image {
  transform: scale(1.035);
  transition: transform 0.4s ease;
}

.research-placeholder {
  font-size: 3.5em;
  color: #ffffff;
}

.research-card-content {
  padding: 18px;
}

.research-card-title {
  font-size: 1.05em;
  font-weight: 700;
  line-height: 1.5;
  margin: 10px 0;
  color: #244c45;
}

.research-location {
  font-size: 0.70em;
  font-weight: 600;
  color: #60716d;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.research-description {
  font-size: 0.83em;
  line-height: 1.7;
  color: #465450;
}


/* =========================================
   RESEARCH STATUS
========================================= */

.research-status {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 2;
  background: rgba(255,255,255,0.95);
  color: #285d52;
  font-size: 0.62em;
  font-weight: 700;
  padding: 5px 11px;
  border-radius: 20px;
  letter-spacing: 0.5px;
}

.status-ongoing {
  background: #fff3d4;
  color: #886315;
}


/* =========================================
   RESEARCH METHOD TAGS
========================================= */

.research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 15px 0;
}

.research-tag {
  font-size: 0.68em;
  background: #e9f3f0;
  color: #285d52;
  padding: 5px 10px;
  border-radius: 20px;
}


/* =========================================
   EXPANDABLE PROJECT DETAILS
========================================= */

.research-card details {
  margin-top: 15px;
  border-top: 1px solid #e4e9e7;
  padding-top: 12px;
}

.research-card summary {
  font-size: 0.8em;
  font-weight: 600;
  color: #28756b;
  cursor: pointer;
}

.research-card details p {
  margin: 12px 0 0;
  font-size: 0.8em;
  line-height: 1.7;
}

.research-card details ul {
  padding-left: 18px;
  margin-top: 10px;
  font-size: 0.78em;
  line-height: 1.8;
}


/* =========================================
   INTERACTIVE IMAGE COMPARISON
========================================= */

.comparison-container {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-radius: 10px;
  background: #e8efed;
  user-select: none;
  border: 1px solid #dfe5e3;
}

.comparison-container img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
  margin: 0;
}

.comparison-overlay {
  position: absolute;
  inset: 0;
  clip-path: inset(0 50% 0 0);
}

.comparison-line {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 3px;
  background: white;
  pointer-events: none;
}

.comparison-handle {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  background: white;
  color: #285d52;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
  pointer-events: none;
  font-size: 1.4em;
}

.comparison-slider {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: ew-resize;
  margin: 0;
}

.comparison-container:focus-within {
  outline: 3px solid #28756b;
  outline-offset: 3px;
}

.comparison-label {
  position: absolute;
  top: 12px;
  background: rgba(0,0,0,0.65);
  color: white;
  padding: 6px 12px;
  border-radius: 5px;
  font-size: 0.7em;
  pointer-events: none;
}

.comparison-left {
  left: 12px;
}

.comparison-right {
  right: 12px;
}

.comparison-instruction {
  text-align: center;
  font-size: 0.78em;
  color: #28756b;
  margin-top: 12px;
}

.figure-caption {
  font-size: 0.78em;
  color: #777;
  line-height: 1.6;
  margin-top: 12px;
  text-align: center;
}


/* =========================================
   RESEARCH WORKFLOW
========================================= */

.workflow-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin-top: 20px;
}

.workflow-step {
  background: #f1f7f5;
  color: #244c45;
  border: 1px solid #dce8e4;
  border-radius: 10px;
  padding: 20px 10px;
  text-align: center;
  transition: transform 0.25s ease;
}

.workflow-step:hover {
  transform: translateY(-4px);
}

.workflow-icon {
  font-size: 2em;
  margin-bottom: 8px;
}

.workflow-number {
  color: #629287;
  font-size: 0.65em;
  font-weight: 700;
  letter-spacing: 1px;
  margin-bottom: 8px;
}

.workflow-title {
  font-size: 0.78em;
  font-weight: 700;
  margin-bottom: 8px;
}

.workflow-text {
  font-size: 0.68em;
  line-height: 1.6;
  color: #52635f;
}


/* =========================================
   INTERACTIVE RESEARCH MAP
========================================= */

#research-map {
  width: 100%;
  height: 400px;
  border-radius: 10px;
  border: 1px solid #dfe5e3;
  z-index: 1;
  background: #e8efed;
}

.map-legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  font-size: 0.75em;
  margin-top: 15px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 7px;
}

.legend-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  display: inline-block;
}


/* =========================================
   RESEARCH TOOLS
========================================= */

.tools-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
}

.tool-card {
  border: 1px solid #dce8e4;
  background: #f7faf9;
  border-radius: 10px;
  text-align: center;
  padding: 18px 10px;
  color: #244c45;
  transition: transform 0.2s ease;
}

.tool-card:hover {
  transform: translateY(-4px);
}

.tool-icon {
  font-size: 1.8em;
  margin-bottom: 8px;
}

.tool-title {
  font-size: 0.78em;
  font-weight: 700;
}

.tool-description {
  font-size: 0.65em;
  color: #52635f;
  margin-top: 5px;
}


/* =========================================
   MOBILE RESPONSIVENESS
========================================= */

@media (max-width: 700px) {

  .research-grid {
    grid-template-columns: 1fr;
  }

  .workflow-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .tools-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .research-card-visual {
    height: 200px;
  }

  #research-map {
    height: 320px;
  }

  .comparison-label {
    font-size: 0.6em;
    padding: 4px 8px;
  }

}

</style>


<div class="research-container">


<!-- =====================================
     RESEARCH INTRODUCTION
====================================== -->

<div class="research-intro">

My research focuses on understanding environmental processes and landscape dynamics through Earth observation, geospatial analysis, and environmental modelling. I am particularly interested in integrating satellite observations, field information, and data-driven approaches to address environmental challenges across different geographical scales.

</div>


<!-- =====================================
     RESEARCH INTERESTS
====================================== -->

<div class="research-interests">

<strong>Research interests:</strong>
Earth Observation, Remote Sensing, GIS,
Agricultural Monitoring, Vegetation Dynamics,
Hydrology, Land Use and Land Cover Change,
Disaster Risk, Environmental Modelling,
Machine Learning

</div>


<!-- =====================================
     FEATURED RESEARCH
====================================== -->

<section class="research-section">

<h2 class="research-heading">Featured Research</h2>

<p class="research-subtitle">
Selected research projects spanning agricultural monitoring,
Earth observation, environmental modelling and disaster risk.
</p>

<div class="research-grid">


<!-- PROJECT 1: CROP TYPE MAPPING -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">🛰️</div>

<img class="research-image"
src="{{ '/images/research/crop_mapping.jpg' | relative_url }}"
alt="Satellite-based crop-type mapping in Mali"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status">MASTER'S RESEARCH</span>

</div>

<div class="research-card-content">

<div class="research-location">
Mali, West Africa
</div>

<h3 class="research-card-title">
Satellite-Based Crop Type Mapping
</h3>

<p class="research-description">
Mapping crop types in smallholder agricultural
systems using multi-temporal optical and radar
satellite observations.
</p>

<div class="research-tags">

<span class="research-tag">Sentinel-1</span>
<span class="research-tag">Sentinel-2</span>
<span class="research-tag">Random Forest</span>
<span class="research-tag">Google Earth Engine</span>

</div>

<details>

<summary>Explore research</summary>

<p>
This research investigates the integration of optical
and synthetic aperture radar observations for crop-type
mapping in heterogeneous smallholder agricultural
landscapes in the cotton belt of Mali.
</p>

<ul>
<li>Multi-temporal satellite data analysis</li>
<li>Optical and radar data integration</li>
<li>Seasonal crop discrimination</li>
<li>Machine learning classification</li>
<li>Classification accuracy assessment</li>
</ul>

</details>

</div>
</article>


<!-- PROJECT 2: ALPHAEARTH -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">🌐</div>

<img class="research-image"
src="{{ '/images/research/alphaearth.jpg' | relative_url }}"
alt="AlphaEarth satellite embeddings"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status status-ongoing">
ONGOING RESEARCH
</span>

</div>

<div class="research-card-content">

<div class="research-location">
Mali, West Africa
</div>

<h3 class="research-card-title">
Satellite Embeddings for Agricultural Mapping
</h3>

<p class="research-description">
Exploring satellite-based feature embeddings for
crop-type classification and agricultural monitoring.
</p>

<div class="research-tags">

<span class="research-tag">AlphaEarth</span>
<span class="research-tag">Satellite Embeddings</span>
<span class="research-tag">Machine Learning</span>
<span class="research-tag">Google Earth Engine</span>

</div>

<details>

<summary>Explore research</summary>

<p>
This ongoing research explores the application of
AlphaEarth satellite embeddings to agricultural
classification and investigates their potential
relative to conventional satellite-derived features.
</p>

<ul>
<li>64-dimensional satellite embeddings</li>
<li>Feature representation</li>
<li>Crop-type classification</li>
<li>Comparative model evaluation</li>
<li>Classification uncertainty</li>
</ul>

</details>

</div>
</article>


<!-- PROJECT 3: LAND COVER VALIDATION -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">🗺️</div>

<img class="research-image"
src="{{ '/images/research/landcover.jpg' | relative_url }}"
alt="High-resolution land-cover product evaluation"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status">RESEARCH INTERNSHIP</span>

</div>

<div class="research-card-content">

<div class="research-location">
VITO Remote Sensing, Belgium
</div>

<h3 class="research-card-title">
Land Cover Product Evaluation and Validation
</h3>

<p class="research-description">
Evaluation of high-resolution land-cover products
to assess their quality and suitability for
environmental applications.
</p>

<div class="research-tags">

<span class="research-tag">Land Cover</span>
<span class="research-tag">Validation</span>
<span class="research-tag">Earth Observation</span>
<span class="research-tag">GIS</span>

</div>

<details>

<summary>Explore research</summary>

<p>
Research internship experience at VITO Remote
Sensing focusing on the evaluation and validation
of high-resolution land-cover products.
</p>

</details>

</div>
</article>


<!-- PROJECT 4: FLOOD SUSCEPTIBILITY -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">🌊</div>

<img class="research-image"
src="{{ '/images/research/flood.jpg' | relative_url }}"
alt="Flood susceptibility mapping in Bangladesh"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status">RESEARCH EXPERIENCE</span>

</div>

<div class="research-card-content">

<div class="research-location">
Bangladesh
</div>

<h3 class="research-card-title">
Flood Susceptibility and Disaster Risk
</h3>

<p class="research-description">
Understanding spatial patterns of flood
susceptibility and environmental hazards
through geospatial techniques.
</p>

<div class="research-tags">

<span class="research-tag">GIS</span>
<span class="research-tag">Hydrology</span>
<span class="research-tag">Flood Mapping</span>
<span class="research-tag">Disaster Risk</span>

</div>

<details>

<summary>Explore research</summary>

<p>
Research experience investigating flood
susceptibility and the spatial distribution
of environmental hazards in riverine
landscapes of Bangladesh.
</p>

</details>

</div>
</article>


<!-- PROJECT 5: DROUGHT RISK -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">☀️</div>

<img class="research-image"
src="{{ '/images/research/drought.jpg' | relative_url }}"
alt="Agricultural drought and drought risk assessment"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status">RESEARCH EXPERIENCE</span>

</div>

<div class="research-card-content">

<div class="research-location">
Lower Teesta Basin, Bangladesh
</div>

<h3 class="research-card-title">
Drought Risk and Agricultural Vulnerability
</h3>

<p class="research-description">
Exploring agricultural drought risk and
the relationship between environmental
conditions and human vulnerability.
</p>

<div class="research-tags">

<span class="research-tag">Drought</span>
<span class="research-tag">Agriculture</span>
<span class="research-tag">Risk Assessment</span>
<span class="research-tag">Vulnerability</span>

</div>

<details>

<summary>Explore research</summary>

<p>
Investigation of drought-related challenges
and the differences between perceived and
assessed drought risks in the Lower Teesta
Basin of Bangladesh.
</p>

</details>

</div>
</article>


<!-- PROJECT 6: CROP YIELD -->

<article class="research-card">

<div class="research-card-visual">

<div class="research-placeholder">🌾</div>

<img class="research-image"
src="{{ '/images/research/rice_yield.jpg' | relative_url }}"
alt="Agricultural yield modelling"
loading="lazy"
onerror="this.style.display='none'">

<span class="research-status">RESEARCH EXPERIENCE</span>

</div>

<div class="research-card-content">

<div class="research-location">
Bangladesh
</div>

<h3 class="research-card-title">
Agricultural Yield Modelling
</h3>

<p class="research-description">
Investigating crop productivity and environmental
influences on agricultural production using
data-driven approaches.
</p>

<div class="research-tags">

<span class="research-tag">Crop Yield</span>
<span class="research-tag">Random Forest</span>
<span class="research-tag">Agricultural Modelling</span>

</div>

<details>

<summary>Explore research</summary>

<p>
Research on agricultural productivity,
including the application of machine learning
to rice-yield modelling and the investigation
of environmental influences on crop production.
</p>

</details>

</div>
</article>

</div>

</section>


<!-- =====================================
     INTERACTIVE SATELLITE COMPARISON
====================================== -->

<section class="research-section"
id="comparisonSection"
hidden>

<h2 class="research-heading">
Interactive Research Visualization
</h2>

<p class="research-subtitle">
Explore the relationship between satellite observations
and classified agricultural landscapes by moving
the slider below.
</p>

<div class="comparison-container">

<img
id="classifiedImage"
src="{{ '/images/research/classified_map.jpg' | relative_url }}"
alt="Classified crop-type map">

<div class="comparison-overlay"
id="comparisonOverlay">

<img
id="satelliteImage"
src="{{ '/images/research/sentinel2.jpg' | relative_url }}"
alt="Sentinel-2 satellite imagery">

</div>

<div class="comparison-line"
id="comparisonLine"></div>

<div class="comparison-handle"
id="comparisonHandle">↔</div>

<input type="range"
min="0"
max="100"
value="50"
class="comparison-slider"
id="comparisonSlider"
aria-label="Compare satellite imagery and crop classification">

<span class="comparison-label comparison-left">
Sentinel-2
</span>

<span class="comparison-label comparison-right">
Crop Classification
</span>

</div>

<div class="comparison-instruction">
← Drag the slider to compare the two layers →
</div>

<p class="figure-caption">
Satellite imagery and corresponding crop-type
classification for the same agricultural study area.
</p>

</section>


<!-- =====================================
     RESEARCH METHODOLOGY
====================================== -->

<section class="research-section">

<h2 class="research-heading">
Research Approach
</h2>

<p class="research-subtitle">
Integrating satellite observations, geospatial
techniques and data-driven modelling to investigate
environmental processes.
</p>

<div class="workflow-grid">

<div class="workflow-step">

<div class="workflow-number">STEP 01</div>

<div class="workflow-icon">🛰️</div>

<div class="workflow-title">
Data Acquisition
</div>

<div class="workflow-text">
Satellite observations, field measurements
and reference datasets
</div>

</div>


<div class="workflow-step">

<div class="workflow-number">STEP 02</div>

<div class="workflow-icon">⚙️</div>

<div class="workflow-title">
Data Processing
</div>

<div class="workflow-text">
Preprocessing, feature extraction
and data integration
</div>

</div>


<div class="workflow-step">

<div class="workflow-number">STEP 03</div>

<div class="workflow-icon">📊</div>

<div class="workflow-title">
Modelling
</div>

<div class="workflow-text">
Machine learning, spatial analysis
and environmental modelling
</div>

</div>


<div class="workflow-step">

<div class="workflow-number">STEP 04</div>

<div class="workflow-icon">🗺️</div>

<div class="workflow-title">
Evaluation
</div>

<div class="workflow-text">
Validation, interpretation,
mapping and visualization
</div>

</div>

</div>

</section>


<!-- =====================================
     GEOGRAPHICAL RESEARCH FOOTPRINT
====================================== -->

<section class="research-section">

<h2 class="research-heading">
Geographical Research Footprint
</h2>

<p class="research-subtitle">
Explore geographical locations associated with
my research, academic experience and international
collaboration.
</p>

<div id="research-map"
role="region"
aria-label="Interactive map of research locations">
</div>

<div class="map-legend">

<div class="legend-item">
<span class="legend-dot"
style="background:#28756b;"></span>
Research Study Area
</div>

<div class="legend-item">
<span class="legend-dot"
style="background:#3978b8;"></span>
Research Institution
</div>

<div class="legend-item">
<span class="legend-dot"
style="background:#d79535;"></span>
Academic Institution
</div>

</div>

<p class="figure-caption">
Click on individual markers to explore research
and academic activities. Locations are approximate.
</p>

</section>


<!-- =====================================
     RESEARCH TOOLS AND TECHNOLOGIES
====================================== -->

<section class="research-section">

<h2 class="research-heading">
Research Tools and Technologies
</h2>

<div class="tools-grid">


<div class="tool-card">

<div class="tool-icon">🌍</div>

<div class="tool-title">
Google Earth Engine
</div>

<div class="tool-description">
Satellite data processing
</div>

</div>


<div class="tool-card">

<div class="tool-icon">🐍</div>

<div class="tool-title">
Python
</div>

<div class="tool-description">
Data analysis and modelling
</div>

</div>


<div class="tool-card">

<div class="tool-icon">🗺️</div>

<div class="tool-title">
ArcGIS Pro
</div>

<div class="tool-description">
Geospatial analysis
</div>

</div>


<div class="tool-card">

<div class="tool-icon">📍</div>

<div class="tool-title">
QGIS
</div>

<div class="tool-description">
Spatial analysis and mapping
</div>

</div>


<div class="tool-card">

<div class="tool-icon">🛰️</div>

<div class="tool-title">
Satellite Remote Sensing
</div>

<div class="tool-description">
Optical and radar observations
</div>

</div>


<div class="tool-card">

<div class="tool-icon">📈</div>

<div class="tool-title">
Machine Learning
</div>

<div class="tool-description">
Classification and prediction
</div>

</div>


</div>

</section>

</div>


<!-- =====================================
     LEAFLET LIBRARY
====================================== -->

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>


<!-- =====================================
     JAVASCRIPT
====================================== -->

<script>

(function () {


  /* IMAGE COMPARISON */

  const slider = document.getElementById(
    "comparisonSlider"
  );

  const overlay = document.getElementById(
    "comparisonOverlay"
  );

  const line = document.getElementById(
    "comparisonLine"
  );

  const handle = document.getElementById(
    "comparisonHandle"
  );

  const comparisonSection = document.getElementById(
    "comparisonSection"
  );

  const satelliteImage = document.getElementById(
    "satelliteImage"
  );

  const classifiedImage = document.getElementById(
    "classifiedImage"
  );


  /* Only show the comparison when both images exist */

  function checkComparisonImages() {

    if (
      satelliteImage &&
      classifiedImage &&
      comparisonSection &&
      satelliteImage.complete &&
      classifiedImage.complete &&
      satelliteImage.naturalWidth > 0 &&
      classifiedImage.naturalWidth > 0
    ) {

      comparisonSection.hidden = false;

    }

  }

  if (satelliteImage && classifiedImage) {

    satelliteImage.addEventListener(
      "load",
      checkComparisonImages
    );

    classifiedImage.addEventListener(
      "load",
      checkComparisonImages
    );

    checkComparisonImages();

  }


  /* Slider movement */

  if (slider && overlay && line && handle) {

    slider.addEventListener("input", function () {

      const value = Number(this.value);

      overlay.style.clipPath =
        "inset(0 " + (100 - value) + "% 0 0)";

      line.style.left = value + "%";

      handle.style.left = value + "%";

    });

  }


  /* INTERACTIVE RESEARCH MAP */

  if (
    typeof L !== "undefined" &&
    document.getElementById("research-map")
  ) {

    const researchMap = L.map(
      "research-map",
      {
        scrollWheelZoom: false,
        minZoom: 2,
        worldCopyJump: true
      }
    ).setView([30, 20], 2);


    /* Base maps */

    const streetMap = L.tileLayer(

      "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",

      {
        maxZoom: 19,

        attribution:
          '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
      }

    ).addTo(researchMap);


    const satelliteMap = L.tileLayer(

      "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}",

      {
        maxZoom: 18,

        attribution:
          "Tiles &copy; Esri and imagery contributors"
      }

    );


    /* Map layer control */

    L.control.layers(

      {
        "Street Map": streetMap,
        "Satellite Imagery": satelliteMap
      },

      {},

      {
        position: "topright"
      }

    ).addTo(researchMap);


    /* Research locations */

    const researchLocations = [

      {
        coordinates: [12.49, -6.79],

        title: "Dioïla, Mali",

        description:
          "Satellite-based crop-type mapping and ongoing research using AlphaEarth embeddings.",

        color: "#28756b"
      },

      {
        coordinates: [25.75, 89.25],

        title: "Northern Bangladesh",

        description:
          "Flood susceptibility, drought risk, agricultural vulnerability and environmental research.",

        color: "#28756b"
      },

      {
        coordinates: [51.19, 5.12],

        title: "VITO Remote Sensing, Belgium",

        description:
          "Research internship focusing on land-cover product evaluation and validation.",

        color: "#3978b8"
      },

      {
        coordinates: [55.70, 13.19],

        title: "Lund University, Sweden",

        description:
          "Erasmus Mundus Master's programme in Geo-Information Science and Earth Observation for Environmental Modelling and Management.",

        color: "#d79535"
      },

      {
        coordinates: [50.67, 4.62],

        title: "UCLouvain, Belgium",

        description:
          "Academic experience in Earth observation, environmental modelling and geospatial science.",

        color: "#d79535"
      }

    ];


    /* Add markers */

    const markerGroup = L.featureGroup();

    researchLocations.forEach(function (location) {

      L.circleMarker(

        location.coordinates,

        {
          radius: 8,
          color: "#ffffff",
          weight: 2,
          fillColor: location.color,
          fillOpacity: 0.95
        }

      )

      .bindPopup(

        "<strong>" +
        location.title +
        "</strong><br><br>" +
        location.description

      )

      .bindTooltip(location.title)

      .addTo(markerGroup);

    });


    markerGroup.addTo(researchMap);


    /* Automatically fit all research locations */

    researchMap.fitBounds(

      markerGroup.getBounds(),

      {
        padding: [30, 30],
        maxZoom: 5
      }

    );


    /* Map scale */

    L.control.scale(

      {
        imperial: false,
        metric: true
      }

    ).addTo(researchMap);


    /* Correct map dimensions after loading */

    window.addEventListener("load", function () {

      researchMap.invalidateSize();

    });

  }

})();

</script>
