# Case Study 5 / WP3 Data Sources

## Satellite & Land Use Data

- **Satellite imagery**: Used to extract features predicting historical incidents and classify land use.
- **Pre-made foundation model for satellite data**: May be useful for analysis.
- **LIDAR (Environment Agency)**: High-resolution 50 cm data to improve topographic accuracy.
  [Environment Agency LIDAR dataset](https://environment.data.gov.uk/dataset/13787b9a-26a4-4775-8523-806d13af58fc)
- **Sentinel Sensors**:
    - Sentinel-1: Radar (SAR) — all-weather, day/night imaging.
    - Sentinel-2: Optical multispectral — vegetation, agriculture, land use.
    - Sentinel-3: Ocean and land monitoring — altimetry, sea surface temperature.
    - Sentinel-5P: Atmospheric monitoring.
    - Sentinel-6: Sea level measurements.
- **Copernicus Data Access**:
    - [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/) — official API for Sentinel-1, 2, 3, 5P.
        - API Docs: [OData API](https://documentation.dataspace.copernicus.eu/APIs/OData.html)
        - Python tools: `sentinelsat`, `cdse`
    - [CREODIAS](https://creodias.eu/) — cloud platform for bulk data access and processing.
    - [Earth Search (Element84)](https://earth-search.aws.element84.com/v0) — Sentinel-2 on AWS, STAC API.
    - Pre-defined catalogues:
        - [Copernicus Dataset Catalogue](https://land.copernicus.eu/en/dataset-catalog)
        - [Copernicus Data Collections](https://dataspace.copernicus.eu/explore-data/data-collections)
    - Data on demand:
        - [Climate Data Store](https://cds.climate.copernicus.eu/)
        - [Google Earth Engine Datasets](https://developers.google.com/earth-engine/datasets)

## Water Quality & Hydrology

- **WIMS**: Water quality archive (e.g., phosphates).
- **Radar & Meteorological Data**:
    - [Nimrod Radar Data](https://data.ceda.ac.uk/badc/ukmo-nimrod)
    - [MIDAS Data](https://data.ceda.ac.uk/badc/ukmo-midas)
    - MET Office Weather DataHub: [API link](https://www.metoffice.gov.uk/services/data/met-office-weather-datahub)
        - Site-specific, limited to 360 API calls/day.
        - Provides rainfall and weather data.
- **Flood Monitoring API**: [UK Environment Agency](https://www.api.gov.uk/ea/flood-monitoring/#flood-monitoring)
- **Hydrology Explorer**: River flows and catchment data [Link](https://environment.data.gov.uk/hydrology/explore)
- Rainfall / Temperature / Humidity / Raingauge data: Contact Francis.

## Citizen Science Data

- Tabular format with no labelled pollution incidents.
- Columns of interest:
    - Total dissolved solids
    - Turbidity
    - Phosphate
    - Temperature (normalised)
- Processed shape: `(596, 100, 25)` — dimensions: `(site/river, time, features)`

## Processed / Task-Specific Data

- **Phillip's data**: Task-specific dataset for outlier detection.
    - Course granularity
    - Contains many `-1` or `NAN` values
    - 3-dimensional format
    - [Example plots](https://raw.githubusercontent.com/TheMody/UK_riverbank/refs/heads/main/newer_figures/ukriver_10.svg)

## Government / Official Datasets

- **DEFRA Crop Map**: To classify land use and understand farming patterns.
  [DEFRA crop map dataset](https://environment.data.gov.uk/dataset/a27312b5-d6c9-4710-ad5e-382d727c1b05)
- **CLAD data**: Land use data (coverage patchy)
- Marine data: To complement watershed studies
- Devon hedgebank dataset

## GIS / Remote Sensing Tools

- [SNAP Desktop](https://step.esa.int/main/download/snap-download/) — ESA satellite processing tool.
- [Digimap](https://digimap.edina.ac.uk/) — UK mapping and spatial data service.
- DEM.zip — topographic data for the study area (use in QGIS: Raster → Miscellaneous → Build Virtual Raster).
- Use the term **watershed** for catchment delineation.
- Course notes for terrain processing: [Exeter SharePoint PDF](https://universityofexeteruk.sharepoint.com/:b:/r/sites/CWS_EU-ENFORCE/Shared%20Documents/ENFORCE/ECM3158%20Water%20Resources%20Coursework%202020_QGIS_tips.pdf?csf=1&web=1&e=A0h4TM)

## Contacts for Data & QA

- Tai Hayword: Land use classification
- Geoff: Data availability (run by Nicola for QA)
- Environment Agency: Rainfall API, LIDAR, water quality
