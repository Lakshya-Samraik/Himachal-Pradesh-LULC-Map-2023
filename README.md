# Himachal Pradesh Land Use / Land Cover (LULC) Map — 2023

![Himachal Pradesh LULC 2023 Map](Maps/Himachal_Pradesh_LULC_2023.png)

## Overview
This repository contains a cartographic Land Use / Land Cover (LULC) visualization of **Himachal Pradesh, India**, for the year **2023**. The map illustrates the spatial distribution of major ecological, agricultural, urban, and cryospheric zones across the state's diverse Himalayan topography—ranging from the fertile Shivalik foothills and river valleys in the southwest to the high-altitude alpine rangelands, bare rock, and snow-covered peaks in the north and east.

The layout and spatial processing were completed in **ArcGIS Pro**.

---

## Data Source & Classification
* **Dataset:** Esri 10-Meter Land Use / Land Cover (Sentinel-2 derived) — 2023 Annual Composite
* **Administrative Boundary:** State boundary of Himachal Pradesh, India
* **Land Cover Classes (9 Classes):**
  * **Water:** Major rivers (Sutlej, Beas, Ravi, Chenab), reservoirs (such as Gobind Sagar and Pong Dam), and high-altitude glacial lakes.
  * **Trees:** Dense temperate, subtropical, and sub-alpine forest cover predominantly across the central and lower Himalayan belts.
  * **Flooded Vegetation:** Riparian wetlands and seasonally inundated zones along riverbanks and reservoir margins.
  * **Crops:** Agricultural lands concentrated in the Kangra, Mandi, Kullu, and Sirmaur valleys as well as the southwestern plains.
  * **Built Area:** Urban centers, towns, and major road networks (including Shimla, Dharamshala, Mandi, Solan, and Baddi).
  * **Bare Ground:** Exposed rock faces, scree slopes, and barren cold-desert terrain (prominent in Lahaul and Spiti and Kinnaur).
  * **Snow/Ice:** Permanent glaciers and seasonal snowpack across the Pir Panjal, Dhauladhar, and Great Himalayan ranges.
  * **Clouds:** Residual atmospheric cloud cover present in the annual composite.
  * **Rangeland:** Alpine meadows (*bugyals*), scrubland, and open grazing terrain covering large expanses of the trans-Himalayan region.

---

## Spatial Reference & Cartographic Details
All spatial data was projected and mapped using a standard metric coordinate system suited for the region:

* **Projected Coordinate System:** WGS 1984 UTM Zone 44N
* **Geographic Coordinate System:** GCS WGS 1984
* **Datum:** WGS 1984
* **Projection:** Transverse Mercator (Central Meridian: `81.0000° E`, Scale Factor: `0.9996`, False Easting: `500,000.0 m`)
* **Map Units:** Meters
* **Scale Bar:** 0 – 50 Kilometers

---

## Methodology (ArcGIS Pro Workflow)
1. **Data Acquisition:** Sourced the 2023 10m Sentinel-2 LULC tiles covering Himachal Pradesh from the ArcGIS Living Atlas / Esri Land Cover portal.
2. **Mosaic & Clip:** Merged adjacent raster tiles and clipped the output strictly to the Himachal Pradesh administrative boundary.
3. **Reprojection:** Transformed the raster dataset into `WGS 1984 UTM Zone 44N` to preserve accurate area and distance measurements across the state.
4. **Symbology & Layout:** Applied standard LULC color palettes for visual clarity and designed a print-ready map layout featuring a north arrow, metric scale bar, clean legend, and full spatial reference metadata.

---

## Repository Contents
* `Maps/Himachal-Pradesh-LULC-Map.pdf` — High-resolution vector/raster PDF of the final map layout.
* `Maps/Himachal_Pradesh_LULC_2023.png` — Raster image preview displayed in this documentation.

---

## License
Map layout created for educational and portfolio purposes. Underlying 10m LULC data courtesy of Impact Observatory, Microsoft, and Esri.
