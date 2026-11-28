# Data Sources and Documentation

This document describes the satellite datasets and supporting geospatial data used in the ForestWatch Intelligence project.

## 1. Sentinel-2 Multispectral Instrument (MSI)

**Provider:** European Space Agency (ESA) / Copernicus Programme  
**Access Platform:** Google Earth Engine

**Dataset:** `COPERNICUS/S2_SR_HARMONIZED`

**Application:**
- Optical satellite observations for forest disturbance screening.
- NDVI and NBR calculation.
- Multi-temporal vegetation change analysis.
- Cloud and shadow masking using the Scene Classification Layer (SCL).

**Monitoring Periods:**
- 1 January – 1 July 2026
- 1 July – 20 November 2026

**Dataset access:**  
https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED

## 2. RADD Forest Disturbance Alerts

**Provider:** Wageningen University & Research / Global Forest Watch data platform  
**Access Platform:** Google Earth Engine

**Application:**
- Independent radar-based forest disturbance information.
- Comparison with Sentinel-2 optical disturbance candidates.
- Multi-sensor spatial agreement and disagreement analysis.

**Monitoring Coverage:** Latest available 2026 snapshot used in this analysis, extending through 19 November 2026.

**Dataset access:**  
https://www.globalforestwatch.org/

*Note: Consult the dataset documentation for the exact RADD product version, alert-class interpretation, and licensing conditions.*

## 3. SRTM Digital Elevation Data

**Provider:** NASA / USGS  
**Access Platform:** Google Earth Engine

**Dataset:** `USGS/SRTMGL1_003`

**Application:**
- Supporting elevation information where applicable.
- Terrain-related geospatial analysis.

**Dataset access:**  
https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003

## 4. Study Area Boundary

**Location:** Kayapó Indigenous Territory, Pará, Brazil.

**Application:**
- Defines the spatial extent of the analysis.
- Supports territorial clipping and monitoring-zone delineation.

The boundary is used as an analytical input. The original boundary dataset is not redistributed in this public repository.

## 5. Derived Indicators and Analytical Products

The project uses the following derived indicators:

| Indicator | Purpose |
|---|---|
| NDVI | Vegetation condition assessment |
| NBR | Spectral change and burn-related screening |
| Optical disturbance candidates | Potential disturbance screening |
| RADD alerts | Radar-based disturbance signals |
| Multi-sensor agreement | Comparison of independent detection systems |
| Disturbance density | Spatial comparison across monitoring zones |

## 6. Data Processing and Access

Satellite datasets were accessed and processed through Google Earth Engine using Python and the Earth Engine API.

The project notebook documents the main processing workflow and analytical procedures.

Users wishing to reproduce the analysis must have access to Google Earth Engine and the relevant source datasets.

## 7. Data Limitations and Responsible Use

- Satellite detections represent screening signals and are not independently confirmed deforestation.
- Optical and radar datasets have different observation characteristics and detection sensitivities.
- Monitoring dates reflect the available imagery and alert snapshots used in this project.
- The original territorial boundary and detailed monitoring-priority locations are not distributed in this repository.
- Dataset providers' terms of use and licensing conditions should be followed.

---

**Project:** ForestWatch Intelligence  
**Study Area:** Kayapó Indigenous Territory, Pará, Brazil  
**Monitoring Year:** 2026  
**Author:** Qureshi Kinza
