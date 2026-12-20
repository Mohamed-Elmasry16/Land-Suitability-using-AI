# Land Suitability Using AI

Geospatial land suitability analysis and visualization using raster data, `rasterio`, and `numpy`.

![Domain](https://img.shields.io/badge/Domain-Geospatial%20AI-2E7D32?style=flat-square) ![Libraries](https://img.shields.io/badge/Libraries-rasterio%20+%20numpy-3776AB?style=flat-square) ![Format](https://img.shields.io/badge/Format-Jupyter%20Notebook-F37626?style=flat-square)

---

## Overview

A geospatial analysis project evaluating land suitability from multi-layer raster datasets. Built in Python using **`rasterio`** and **`numpy`** to process spatial bands, score candidate regions, and visualize suitability maps.

## Architecture

```mermaid
flowchart LR
    R[Raster Datasets] --> IO[rasterio Ingestion]
    IO --> NP[numpy Spatial Scoring]
    NP --> VIZ[Suitability Visualization]
```

## Key Capabilities

- **Raster data ingestion and processing** using `rasterio`.
- **Array-based spatial scoring** powered by `numpy`.
- **Geospatial visualization** highlighting land suitability patterns.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Geospatial** | rasterio |
| **Computation** | Python, numpy |
| **Visualization** | Jupyter Notebook |
## Repository structure

```text
lands.ipynb                 Analysis notebook
integrated_land_use.tif     Raster data
land_use_visualization.png   Visualization
```

## Quickstart

```bash
git clone https://github.com/Mohamed-Elmasry16/Land-Suitability-using-AI.git
cd Land-Suitability-using-AI
python -m venv .venv
source .venv/bin/activate
pip install rasterio numpy matplotlib jupyter
jupyter notebook lands.ipynb
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. The notebook references additional raster inputs, including `_agri1.tif`. Supply those files or update the input paths before running the relevant cells.
