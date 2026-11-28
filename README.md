# ForestWatch Intelligence
### Satellite-Based Forest Disturbance Screening and Multi-Sensor Geospatial Analysis

![Remote Sensing](https://img.shields.io/badge/Remote_Sensing-Sentinel--2-green)
![Google Earth Engine](https://img.shields.io/badge/Platform-Google_Earth_Engine-orange)
![Python](https://img.shields.io/badge/Language-Python-blue)
![Geospatial Analysis](https://img.shields.io/badge/Analysis-Multi--Sensor_GIS-brightgreen)
![Radar Monitoring](https://img.shields.io/badge/Radar-RADD-blueviolet)
![Forest Monitoring](https://img.shields.io/badge/Focus-Forest_Disturbance-success)

**Study Area:** Kayapó Indigenous Territory, Pará, Brazil  
**Monitoring Year:** 2026

---
[![DOI](https://zenodo.org/badge/github/1475847874.svg)](https://doi.org/10.5281/zenodo.24634685)

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Study Area](#2-study-area)
3. [Project Objectives](#3-project-objectives)
4. [Datasets](#4-datasets)
5. [Methodology](#5-methodology)
6. [Project Workflow](#6-project-workflow)
7. [Key Results](#7-key-results)
8. [Project Outputs](#8-project-outputs)
9. [Tools and Technologies](#9-tools-and-technologies)
10. [Repository Structure](#10-repository-structure)
11. [Reproducibility](#11-reproducibility)
12. [Limitations](#12-limitations)
13. [Responsible Data Use](#13-responsible-data-use)
14. [Author](#14-author)

---

## 1. Project Overview

ForestWatch Intelligence is a satellite-based forest disturbance screening project developed to examine potential forest disturbance signals around Kayapó Indigenous Territory in the Brazilian Amazon.

The project integrates optical observations from Sentinel-2 with radar-based RADD disturbance alerts to compare independent satellite monitoring signals and assess their spatial distribution across territorial monitoring zones.

The workflow combines vegetation and burn-related spectral indicators, radar disturbance information, spatial analysis, and multi-sensor comparison within a Google Earth Engine and Python-based geospatial environment.

Rather than treating individual satellite detections as confirmed deforestation, the project focuses on identifying and comparing potential disturbance signals to support further monitoring and investigation.

## 2. Study Area

**Kayapó Indigenous Territory, Pará, Brazil**

The study focuses on the Kayapó Indigenous Territory in the Brazilian Amazon, a region of significant ecological and environmental importance.

The project uses a study boundary with a calculated area of approximately **32,812.14 km²**. This represents the boundary used in this analysis and should not be interpreted as an independently verified official territorial area.

## 3. Project Objectives

- Identify potential forest disturbance signals using multi-temporal Sentinel-2 imagery.
- Integrate optical observations with independent RADD radar-based alerts.
- Compare agreement and disagreement between optical and radar detection systems.
- Quantify disturbance-related signals across internal and external monitoring zones.
- Examine spatial patterns of potential territorial pressure.
- Develop an explainable and reproducible geospatial monitoring workflow.

## 4. Datasets

| Dataset | Application |
|---|---|
| Sentinel-2 | Optical satellite observations |
| RADD | Radar-based forest disturbance alerts |
| Study area boundary | Territorial analysis and spatial clipping |
| SRTM | Supporting elevation information where applicable |

### Sentinel-2 Processing

Two monitoring periods were used:

- Period 1: 1 January – 1 July 2026
- Period 2: 1 July – 20 November 2026

Sentinel-2 imagery was processed using the Scene Classification Layer (SCL) for cloud and shadow masking.

### RADD Alerts

The latest available 2026 RADD snapshot used in the analysis extends through 19 November 2026. Alerts were incorporated as an independent radar-based disturbance indicator.

Dataset references and access information are documented separately in `DATA_SOURCES.md`.

## 5. Methodology

### 5.1 Optical Disturbance Screening

Sentinel-2 imagery was processed for the two monitoring periods. The Normalized Difference Vegetation Index (NDVI) and Normalized Burn Ratio (NBR) were calculated to examine changes in vegetation and spectral conditions.

Potential disturbance candidates were identified where both NDVI and NBR declined by more than 0.10.

These candidates represent spectral change signals and require further verification.

### 5.2 Radar-Based Disturbance Detection

RADD alerts were incorporated to provide an independent radar-based perspective on potential forest disturbance.

The radar alert layer was processed and aligned with the optical screening data for spatial comparison.

### 5.3 Multi-Sensor Spatial Comparison

The Sentinel-2 candidate layer and RADD alert layer were aligned on a common 10 m grid using EPSG:32722.

The comparison identified three categories:

- Optical-only detections
- RADD-only detections
- Agreement between both monitoring systems

Area calculations were performed using pixel-based spatial analysis.

### 5.4 Territorial Pressure Analysis

Three monitoring zones were examined:

- Internal 0–5 km zone
- External 0–5 km zone
- External 5–10 km zone

Optical and radar disturbance signals were summarized by zone. Signal density was also calculated to support comparison across zones with different areas.

### 5.5 Monitoring Priority Screening

A spatial prioritization approach was developed using a weighted combination of RADD alerts, multi-sensor agreement, optical candidates, and proximity.

The resulting scores represent relative screening priorities rather than probabilities of deforestation or verified disturbance locations. Individual priority cells and their locations are excluded from the public repository.

## 6. Project Workflow

The analytical workflow follows these stages:

1. Define the study area and monitoring zones.
2. Retrieve and process Sentinel-2 imagery.
3. Apply cloud and shadow masking.
4. Calculate NDVI and NBR.
5. Identify potential optical disturbance candidates.
6. Incorporate RADD radar alerts.
7. Align datasets on a common spatial grid.
8. Compare optical and radar detection patterns.
9. Calculate territorial pressure statistics.
10. Generate aggregate outputs, maps, and technical documentation.

## 7. Key Results

### 7.1 Multi-Sensor Detection Summary

| Indicator | Area (km²) |
|---|---:|
| Sentinel-2 candidates | 1,737.922 |
| RADD alerts | 125.772 |
| Agreement | 17.277 |
| Sentinel-2 only | 1,720.645 |
| RADD only | 108.495 |

The spatial comparison produced a Jaccard overlap of approximately **0.94%**.

The low overlap indicates substantial disagreement between the two monitoring systems. This does not automatically indicate processing error: optical and radar sensors respond differently to surface conditions and disturbance characteristics.

### 7.2 Territorial Pressure Summary

| Monitoring Zone | Optical Area (km²) | RADD Area (km²) |
|---|---:|---:|
| Internal 0–5 km | 240.679 | 18.019 |
| External 0–5 km | 1,146.504 | 26.878 |
| External 5–10 km | 1,219.676 | 29.992 |

These figures summarize the distribution of screening signals across the defined monitoring zones. They should not be interpreted as independently verified forest loss.

## 8. Project Outputs

The repository includes selected outputs from the analysis:

**Maps**
- Territorial study area map
- Multi-sensor agreement map
- Disturbance density visualization

**Aggregate Results**
- Multi-sensor agreement summary
- Territorial pressure summary
- Overall results summary for 2026

**Technical Documentation**
- Public technical report in PDF format
- Dataset references and access information

## 9. Tools and Technologies

| Technology | Application |
|---|---|
| Google Earth Engine | Satellite data processing |
| Python | Analytical workflow |
| Sentinel-2 | Optical remote sensing |
| RADD | Radar-based disturbance monitoring |
| NDVI | Vegetation condition analysis |
| NBR | Spectral change analysis |
| GeoPandas | Vector geospatial analysis |
| Rasterio | Raster processing |
| NumPy | Numerical operations |
| Pandas | Tabular data analysis |
| Matplotlib | Data visualization |

## 10. Project Outputs

### Maps
## Visual Results

### 1. Territorial Study Area Map

![Territorial Study Area Map](maps/ForestWatch_Territorial_Study_Area_Map.png)

### 2. Multi-Sensor Agreement Map

![Multi-Sensor Agreement Map](maps/ForestWatch_MultiSensor_Agreement_Map.png)

### 3. Disturbance Density Map

![Disturbance Density Map](maps/ForestWatch_Disturbance_Density.png)

### Results
- [Multi-Sensor Agreement (CSV)](results/ForestWatch_MultiSensor_Agreement_2026.csv)
- [Territorial Pressure Summary (CSV)](results/ForestWatch_Territorial_Pressure_Summary.csv)
- [2026 Results Summary (CSV)](results/ForestWatch_Results_Summary_2026.csv)

### Technical Report
- [Download Technical Report (PDF)](reports/ForestWatch_Technical_Report_Public.pdf)

### Notebook
- [View Google Earth Engine and Python Workflow](ForestWatch_Intelligence.ipynb)

## 11. Reproducibility

The primary analytical workflow is provided as a Jupyter Notebook designed for Google Colab and Google Earth Engine.

To reproduce the workflow:

1. Open the notebook in Google Colab.
2. Install the required Python packages.
3. Authenticate and initialize Google Earth Engine.
4. Configure access to the required datasets and study boundary.
5. Execute the workflow cells in sequence.

Access to Google Earth Engine and the required source datasets is necessary. Dataset availability, permissions, and processing dates may affect reproduction of the results.

## 12. Limitations

- The analysis represents a monitoring snapshot rather than a complete 2026 calendar-year assessment.
- Sentinel-2 observations extend through 20 November 2026.
- RADD alerts extend through 19 November 2026.
- Optical candidates are based on spectral changes and may include non-deforestation signals.
- Radar and optical systems have different detection mechanisms and sensitivities.
- Low spatial agreement should be interpreted in the context of sensor differences.
- No independent field-based or community-based validation was conducted.
- The monitoring priority scores represent relative screening priorities, not probabilities or confirmed disturbance.

## 13. Responsible Data Use

This project concerns an Indigenous territory and involves potentially sensitive environmental monitoring information.

The public repository therefore provides selected aggregate statistics and generalized visual outputs rather than detailed detection locations, individual monitoring-priority cells, or sensitive spatial layers.

The outputs are intended for research, methodological demonstration, and responsible forest monitoring. They should not be used to identify sensitive community locations or make claims of confirmed deforestation without independent verification and appropriate consultation.

## 14. Author

**Qureshi Kinza**


---

*ForestWatch Intelligence — Satellite-based geospatial screening for responsible forest monitoring.*
