# Case Study 5 / WP3 Data Sources

## Satellite

- **Satellite imagery**: Used to extract features predicting historical incidents and classify land use.
- **Pre-made foundation model for satellite data**: May be useful for analysis.

## Geography and Land Use

- **Topography**:
    - opentopo
    - **LIDAR (Environment Agency)**:   High-resolution 50 cm data to improve   topographic accuracy.
    [Environment Agency LIDAR dataset](https://environment.data.gov.uk/dataset/13787b9a-26a4-4775-8523-806d13af58fc)
- **DEFRA Crop Map**: To classify land use and understand farming patterns.
  [DEFRA crop map dataset](https://environment.data.gov.uk/dataset/a27312b5-d6c9-4710-ad5e-382d727c1b05)
- **CLAD data**: Land use data (coverage patchy)

## Water Quality & Hydrology

- **WIMS**: Water quality data archive (e.g., phosphates).
- **Radar data**: From BADC website (rainfall / hydrological modeling).
- **Rainfall / Temperature / Humidity / Raingauge data**: Contact Francis for sources.
- **Water flows through pipework (watersheds)**: Includes field runoff, road runoff, wetlands filtering.

## Weather & Geological

- Environment Agency:
  -Rainfall API,
    - LIDAR, water quality
- Topographic

## Citizen Science Data

- Tabular format with no labelled pollution incidents.
- Columns of interest:
    - Total dissolved solids
    - Turbidity
    - Phosphate
    - Temperature (normalised)
- Devon hedgebank dataset: Not detailed in notes, likely environmental features

## Processed / Task-Specific Data

- **Phillip's data**: Processed dataset to detect irregularities and significant attributes.
    - Course granularity
    - Contains many `-1` or `NAN` values
    - 3-dimensional format
    - [Example plots](https://raw.githubusercontent.com/TheMody/UK_riverbank/refs/heads/main/newer_figures/ukriver_10.svg)

## Contacts for Data & QA

- Tai Hayword: Land use classification
- Geoff: Data availability (run by Nicola for QA)

## Miscellaneous
