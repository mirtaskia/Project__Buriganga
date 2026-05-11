<p align="center">
  <img src="./ChatGPT%20Image%20May%2011%2C%202026%2C%2012_06_38%20AM.png" alt="Abstract river map artwork for the Buriganga GIS project" width="100%">
</p>

<h1 align="center">Buriganga River Pollution &amp; Priority Zone GIS</h1>

<p align="center">
  A QGIS mapping project for visualizing pollution pressure, riverbank risk, community exposure, and priority intervention zones along the Buriganga River corridor from Sadarghat to Babubazar Bridge.
</p>

<p align="center">
  <img alt="QGIS" src="https://img.shields.io/badge/QGIS-3.40.8%20Bratislava-589632?style=for-the-badge&logo=qgis&logoColor=white">
  <img alt="CRS" src="https://img.shields.io/badge/Main%20CRS-EPSG%3A4326-0E7490?style=for-the-badge">
  <img alt="Extra Layers CRS" src="https://img.shields.io/badge/Extra%20Layers-EPSG%3A32646-F97316?style=for-the-badge">
  <img alt="Focus Area" src="https://img.shields.io/badge/Focus-Sadarghat%20to%20Babubazar-111827?style=for-the-badge">
</p>

## Snapshots

This repository packages the working QGIS project, vector layers, exported map layouts, and presentation files for a river-environment assessment. The analysis connects visible pollution sources, sample water-quality indicators, drainage/service gaps, riverbank condition, and nearby community exposure into a final priority-zone map.

| Project piece | What it contains |
| --- | --- |
| `Buriganga_project.qgz` | Main QGIS project, saved with QGIS `3.40.8-Bratislava`; project CRS is `EPSG:4326`. |
| `Buriganga_Project_Data.gpkg` | GeoPackage with study area, OSM-derived buildings, roads/highways, ferry terminals, waterway, public transport, and base context layers. |
| `Buriganga/` | Core shapefiles: study area, pollution sources, survey points, riverbank risk, buildings, roads, ferry terminals. |
| `Buriganga_Extra_3_Map_Layers_Shapefile_EPSG32646/` | Final analysis package in `EPSG:32646`: riverbank risk, service gap, and final priority zone layers. |
| `Buriganga_Unimportant/` | Intermediate and supporting layers for BOD, COD, turbidity, community exposure, service support, and river network work. |
| `*.png`, `*.pptx`, `*.docx` | Exported maps and presentation deliverables. |

## Map Gallery

| Priority zoning | Pollution source inventory |
| --- | --- |
| <img src="./Final_Priority_Zone_Map.png" alt="Final priority zone map" width="420"> | <img src="./Sadarghat_Pollution_Source_Map_1.png" alt="Sadarghat pollution source map" width="420"> |
| Community exposure | Drainage network |
| <img src="./Community_Exposure_1_Map.png" alt="Community exposure map" width="420"> | <img src="./Drain_Network_Map.png" alt="Drain network map" width="420"> |
| COD interpolation | Turbidity pattern |
| <img src="./COD_Interpolation_Map.png" alt="COD interpolation map" width="420"> | <img src="./Buriganga_Turbidity_Map.png" alt="Buriganga turbidity map" width="420"> |

## Workflow

```mermaid
flowchart LR
    A["Define study corridor<br/>Sadarghat to Babubazar"] --> B["Load base context<br/>OSM, roads, buildings, ferry, waterway"]
    B --> C["Collect and digitize evidence<br/>survey points, pollution sources, BOD, COD, turbidity"]
    C --> D["Classify pressure<br/>source severity, water condition, visible discharge"]
    D --> E["Assess exposure and risk<br/>community use, bank condition, service gaps"]
    E --> F["Build analysis layers<br/>risk class, gap class, priority score"]
    F --> G["Export map layouts<br/>pollution, exposure, water quality, priority zones"]
    G --> H["Present decision output<br/>final intervention priority map"]
```

## Analysis Logic

The project is organized around a practical field-to-map workflow:

1. **Base mapping**: Establish the study area, river corridor, buildings, roads, ferry terminals, and OpenStreetMap basemap context.
2. **Pollution evidence**: Map visible pollution sources such as drains, discharge points, waste piles, floating waste, dark water, and market/terminal activity.
3. **Water-quality layers**: Prepare and export BOD, COD, and turbidity maps to show spatial pressure patterns.
4. **Exposure and service context**: Add community exposure and service support/gap layers to understand who or what is affected.
5. **Risk scoring**: Combine pollution score, riverbank condition, community exposure, and service gap indicators.
6. **Priority zoning**: Classify intervention areas into `High`, `Medium`, and `Low` priority zones for action planning.

## Data Inventory

| Layer or dataset | Count | Geometry | Notes |
| --- | ---: | --- | --- |
| `Study_area.shp` | 1 | Polygon | Study boundary for the Sadarghat-Babubazar corridor. |
| `Buriganga_Survey_Sample_Points_Pollution.shp` | 24 | Point | Field/sample observations with longitude, latitude, category, subtype, and remarks. |
| `Pollution_Sources_Sample.shp` | 11 | Point | Pollution source type, waste type, smell, water color, visible discharge, severity, photo, and date fields. |
| `Riverbank_Risk_Sample.shp` | 7 | Polyline | Bank condition, human activity, erosion signs, protection, and risk level. |
| `Buriganga_Project_Data_building_polygon.shp` | 1,309 | Polygon | Building footprint context. |
| `Buriganga_Project_Data_gpkg_Roads.shp` | 527 | Polyline | Road/highway context. |
| `amenity_ferry_terminal_point` | 7 | Point | Ferry terminal context from the GeoPackage. |
| `Final_Priority_Zone_Map_Layer.shp` | 6 | Polygon | Priority layer with `poll_scr`, `bank_scr`, `comm_scr`, `final_scr`, and `prio_cls`. |
| `Service_Gap_Map_Layer.shp` | 6 | Point | Service gap layer with `gap_lvl`, `gap_cls`, and recommendation fields. |
| `Riverbank_Risk_Map_Layer.shp` | 7 | Polyline | Classified riverbank risk layer with `risk_lvl` and `risk_cls`. |

## Open The Project

1. Install QGIS `3.40` or newer.
2. Open `Buriganga_project.qgz` from this repository root.
3. Keep the folder structure unchanged so relative layer paths continue to resolve.
4. If QGIS asks for missing sources, relink to the local shapefiles in `Buriganga/`, `Buriganga_Unimportant/`, and the included `Buriganga_Project_Data.gpkg`.
5. For the extra packaged analysis layers, use:
   - `Riverbank_Risk_Map_Layer`: categorize by `risk_cls`
   - `Service_Gap_Map_Layer`: categorize by `gap_cls`
   - `Final_Priority_Zone_Map_Layer`: categorize by `prio_cls`

## Recommended Map Styling

| Theme | Suggested styling |
| --- | --- |
| Final priority zones | `High` in deep red, `Medium` in orange, `Low` in green. |
| Pollution sources | Distinct point colors by `source_type` or `waste_type`; keep labels short. |
| Riverbank risk | Categorized line width/color by `risk_cls`. |
| Service gaps | Point symbols by `gap_cls`; use callouts only for high-need locations. |
| Water-quality maps | Sequential color ramp for BOD/COD/turbidity intensity. |

## Project Notes

- The main project CRS is `EPSG:4326`; the extra three-layer shapefile package is documented as `EPSG:32646 - WGS 84 / UTM zone 46N`.
- The QGIS project includes an `OSM Standard` XYZ basemap, so that layer needs an internet connection.
- Some legacy layer references point outside this folder, such as `../QGIS_PROJECT_WORK/...`; local shapefile equivalents are included in this repository for the core workflow.
- This is approximate class-project data. Verify priority zones, pollution observations, and service recommendations with field checks or QField before operational use.
- OpenStreetMap-derived context layers should retain OpenStreetMap attribution: `© OpenStreetMap contributors`.

## Deliverables

| File | Purpose |
| --- | --- |
| `Project_Buriganga_Presentation.pptx` | Final presentation deck. |
| `QGIS_Project_Presentation_Prem.docx` | Document version of the project presentation. |
| `Final_Priority_Zone_Map.png` | Main decision-support map output. |
| `BOD_Map_1.png`, `Buriganga_BOD_Map.png` | BOD map outputs. |
| `COD_Interpolation_Map.png` | COD interpolation map output. |
| `Buriganga_Turbidity_Map.png` | Turbidity map output. |
| `Sadarghat_Pollution_Source_Map_1.png`, `Sadarghat_Pollution_Type_Map.png` | Pollution source/type map outputs. |
| `Community_Exposure_1_Map.png` | Community exposure map output. |
| `Drain_Network_Map.png` | Drain network map output. |

