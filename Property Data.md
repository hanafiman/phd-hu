# Japanese Land Price Dataset (2026)

## Overview

This repository contains a geospatial dataset of land price assessment points in Japan, provided in GeoJSON format.

The dataset, named `L01-26.geojson`, contains geographical coordinates and attribute information describing land prices, land use, building characteristics, accessibility, and urban planning conditions.

It is intended to support research and analysis in:

- Urban Economics
- Land and Real Estate Economics
- Geographic Information Systems (GIS)
- Urban and Regional Planning
- Spatial Econometrics
- Hedonic Land Price Analysis
- Land Use and Transportation Studies

The dataset can be used to investigate the spatial distribution of land prices and examine how accessibility, land use, physical characteristics, and planning regulations are associated with land values.

## Dataset Information

| Item | Description |
|---|---|
| Dataset name | L01-26 |
| File format | GeoJSON |
| Number of observations | 25,565 |
| Number of attributes | 148 |
| Geometry type | Point |
| Geographic coverage | Japan |
| Assessment year | 2026 |
| Main price variable | L01_008 |
| Coordinate representation | Longitude, Latitude |
| File size | Approximately 80.1 MiB |

Each feature represents one land price assessment location with its corresponding geographic coordinates and attribute information.

## Repository Structure

```text
repository/
│
├── data/
│   └── L01-26.geojson
│
├── scripts/
│   └── analysis_land_price.R
│
├── outputs/
│   ├── land_price_map.png
│   ├── price_distribution.png
│   └── historical_price_trend.png
│
└── README.md
```

## Data Description

The GeoJSON file contains 148 attributes, identified by the naming convention `L01_001` to `L01_148`.

The attributes can be organized into the following thematic groups.

### 1. Location and Identification

| Variable | Description |
|---|---|
| L01_001–L01_006 | Geographic and assessment identification codes |
| L01_007 | Assessment year |
| L01_024 | Assessment location name |
| L01_025 | Address |
| L01_026 | Detailed location address |

These variables identify individual assessment points and their geographical locations.

### 2. Land Price Information

| Variable | Description |
|---|---|
| L01_008 | Main land price value |
| L01_009 | Additional numerical price-related indicator |

`L01_008` is the primary variable for land price analysis. Its values are numeric.

The expected analytical interpretation is land price per square meter (JPY/m²), subject to confirmation against the original official data dictionary.

### 3. Land Use and Property Characteristics

| Variable | Description |
|---|---|
| L01_027 | Land area |
| L01_028 | Main land use classification |
| L01_029 | Detailed land use classification |
| L01_030 | Land use code |
| L01_031 | Building structure |
| L01_035 | Land shape |
| L01_036–L01_037 | Land dimensional indicators |
| L01_038 | Number of floors above ground |
| L01_039 | Number of basement floors |

Examples of land use classifications include:

| Japanese | English |
|---|---|
| 住宅 | Residential |
| 店舗 | Commercial / Retail |
| 事務所 | Office |
| 工場 | Factory |
| 倉庫 | Warehouse |

Examples of building structure codes include:

| Code | Description |
|---|---|
| W | Wooden structure |
| S | Steel structure |
| RC | Reinforced Concrete |
| SRC | Steel Reinforced Concrete |
| LS | Light Steel |
| B | Block construction |

### 4. Accessibility and Road Conditions

| Variable | Description |
|---|---|
| L01_040 | Road classification |
| L01_041 | Road direction |
| L01_042 | Road width |
| L01_043–L01_046 | Additional road-related characteristics |
| L01_047 | Description of surrounding land use |
| L01_048 | Nearest station or transport facility name |
| L01_049 | Additional station-related classification |
| L01_050 | Distance to the nearest station |

These variables can be used to investigate the relationship between transportation accessibility and land prices.

### 5. Urban Planning and Zoning Regulations

| Variable | Description |
|---|---|
| L01_051 | Land use zoning classification |
| L01_052 | Additional zoning information |
| L01_053 | Urbanization area classification |
| L01_054–L01_056 | Additional planning-related attributes |
| L01_057 | Building Coverage Ratio (BCR) |
| L01_058 | Floor Area Ratio (FAR) |
| L01_059–L01_060 | Additional planning-related attributes |

These variables are relevant for understanding how land development regulations may be associated with land values.

### 6. Historical Land Price Information

| Variable | Description |
|---|---|
| L01_061 | Historical assessment-related indicator |
| L01_062–L01_105 | Historical numerical land price values |

The dataset contains 44 historical numerical fields, potentially representing annual land price observations from 1983 to 2026.

The exact year-to-column mapping and the meaning of the historical indicator should be verified against the original data dictionary before conducting longitudinal analysis.

These variables may support:

- Long-term land price trend analysis.
- Historical price comparisons.
- Identification of periods of price appreciation and depreciation.
- Analysis of regional land price development.

### 7. Historical Attribute Information

| Variable | Description |
|---|---|
| L01_106–L01_148 | Historical attribute-related codes |

These fields contain coded information associated with changes in assessment point attributes.

Their individual meanings and digit positions require the official attribute documentation for accurate interpretation.

## Potential Research Applications

This dataset provides opportunities for several types of empirical research.

### 1. Spatial Distribution of Land Prices

Mapping land price assessment points across Japan to identify geographical differences in land values.

### 2. Land Use and Land Price Relationships

Comparing land prices across residential, commercial, industrial, and other land use categories.

### 3. Transportation Accessibility

Examining the relationship between distance to the nearest railway station and land prices.

### 4. Urban Planning Regulations

Investigating the relationship between BCR, FAR, zoning classifications, and land prices.

### 5. Historical Land Price Trends

Analyzing long-term changes in land prices using historical assessment records.

### 6. Hedonic Land Price Model

Estimating the association between land prices and property characteristics, accessibility, land use, and urban planning regulations.

### 7. Spatial Econometric Analysis

Investigating spatial dependence and geographical clustering in land prices using methods such as:

- Global Moran's I
- Local Indicators of Spatial Association (LISA)
- Spatial Lag Model (SAR)
- Spatial Error Model (SEM)
- Geographically Weighted Regression (GWR)

## Getting Started with R

The dataset can be imported and analyzed using R and RStudio.

### Requirements

Install the following R packages:

```r
install.packages(c(
  "sf",
  "dplyr",
  "ggplot2",
  "tidyr",
  "viridis",
  "scales"
))
```

### Import the GeoJSON File

```r
library(sf)
library(dplyr)
library(ggplot2)
library(viridis)
library(scales)

# Import dataset
land <- st_read(
  "data/L01-26.geojson"
)

# Inspect dataset
print(land)

# Check dimensions
dim(land)

# View attribute names
names(land)

# Inspect coordinate reference system
st_crs(land)
```

### Create a Land Price Map

```r
# Create land price map

land_map <- ggplot() +
  geom_sf(
    data = land,
    aes(color = L01_008),
    size = 0.5,
    alpha = 0.7
  ) +
  scale_color_viridis_c(
    trans = "log10",
    option = "plasma"
  ) +
  labs(
    title = "Land Price Distribution in Japan (2026)",
    color = "Land Price (JPY/m2)"
  ) +
  theme_minimal()

print(land_map)
```

### Basic Descriptive Statistics

```r
# Land price summary

land %>%
  st_drop_geometry() %>%
  summarise(
    observations = n(),
    mean_price = mean(L01_008, na.rm = TRUE),
    median_price = median(L01_008, na.rm = TRUE),
    minimum_price = min(L01_008, na.rm = TRUE),
    maximum_price = max(L01_008, na.rm = TRUE)
  )
```

## Data Limitations and Considerations

Several considerations should be taken into account before conducting empirical analysis.

1. **Variable definitions:** The GeoJSON file contains coded attribute names. An official data dictionary is necessary to establish the exact meaning of all 148 variables.

2. **Price interpretation:** The unit and definition of the main price variable should be verified against the original source documentation.

3. **Historical consistency:** Historical assessment points may have different attributes or locations over time. Longitudinal analysis should account for changes in assessment point characteristics.

4. **Missing values:** Some attributes contain missing or special-coded values. These should be identified and treated appropriately before statistical analysis.

5. **Spatial dependence:** Land prices are geographically related. Spatial autocorrelation should be considered when developing regression models.

6. **Assessment versus transaction prices:** Official land price assessments should not automatically be interpreted as actual property transaction prices.

7. **Coordinate reference system:** The coordinate reference system should be confirmed using the original dataset documentation before performing distance, area, or spatial regression calculations.

## Data Source and Attribution

The dataset structure and contents are documented from the supplied `L01-26.geojson` file.

The naming convention and dataset format suggest a connection to Japan's National Land Numerical Information (国土数値情報) and official land price assessment data.

Official data portal:

https://nlftp.mlit.go.jp/ksj/

Please verify the original dataset identifier, source version, licensing conditions, and attribution requirements before redistribution or publication.

## License

The license for the original dataset has not been independently verified in this repository.

Users should check the original data provider's terms of use before redistributing the dataset or incorporating it into commercial products.

## Acknowledgements

This repository is intended to support research and academic exploration of Japanese land markets, urban spatial structure, land use, and real estate economics.

Contributions, corrections, and methodological improvements are welcome.

---

**Keywords:** Japan, Land Price, Land Value, GeoJSON, GIS, Spatial Analysis, Urban Economics, Land Use, Hedonic Pricing, Spatial Econometrics, R, RStudio.
