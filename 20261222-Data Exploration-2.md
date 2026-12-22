# Data Exploration

**Project:** Land Prices and University Campuses in Japan\
**Last Updated:** 22 December 2026\
**Status:** Preliminary Data Exploration and Literature Review — Ongoing

## 1. Overview

This document records the progress of data exploration for a research project examining university campuses and their surrounding in Japan.

The current stage focuses on understanding dataset characteristics, data distributions, coverage, potential limitations, and opportunities for integrating different datasets.

The findings presented here are preliminary and should not be interpreted as final research conclusions.

## 2. Datasets Explored

### 2.1 National Land Price Data

- Coverage: 1983–2026
- Geographical scope: Japan
- Main variables: Land prices, land-use categories, survey locations, and prefectural differences.
- Status: Preliminary exploration completed.

### 2.2 University Campus Data

- Coverage: 195 campuses across all 47 prefectures.
- Main variables: Campus locations and characteristics of surrounding areas.
- Status: Preliminary exploration completed. Campus counts require further validation.

## 3. Preliminary Exploration Findings

### 3.1 National Land Price Data

**Overall Distribution**

- Land prices are strongly right-skewed.
- On a logarithmic scale, the distribution is approximately bell-shaped, suggesting a roughly log-normal distribution.
- The mode is approximately 70,000–80,000 JPY/m².
- Values range from approximately 1,000 to over 10 million JPY/m².
- The histogram contains approximately 25,000 observations.

**Geographical Distribution**

- Tokyo has the highest concentration of land prices.
- Secondary high-price concentrations appear around Osaka–Kyoto, Nagoya, Fukuoka, and Sapporo.
- Most national survey points fall between 10,000 and 100,000 JPY/m².

**Differences by Land Use**

| Land Use                    | Median Price (JPY/m², 2026) |
| --------------------------- | --------------------------: |
| Residential + Shop + Office |                     590,000 |
| Shop + Office               |                     500,000 |
| Residential + Office        |                     340,000 |
| Office                      |                     160,000 |
| Residential + Shop          |                     110,000 |
| Shop                        |                      85,000 |
| Office + Warehouse          |                      85,000 |
| Residential                 |                      73,000 |
| Warehouse                   |                      68,000 |
| Factory                     |                      36,000 |

Mixed commercial and office properties have the highest median prices, approximately 15 times those of factory land. Residential land is approximately twice as expensive as factory land.

**Historical Trends (1983–2026)**

- National median land prices increased from approximately 90,000 JPY/m² in 1983 to 225,000 JPY/m² in 1991.
- Prices subsequently declined for 24 years, reaching approximately 70,000 JPY/m² in 2015.
- In 2026, the median recovered slightly to approximately 83,000 JPY/m².
- Current prices remain approximately 63% below the 1991 peak.

**Question:** The reason behind the sharp increase around 1991 has not yet been investigated. Inflation and monetary or financial conditions are initial hypotheses that require further verification.

**Mean and Median**

- Mean land prices peaked at approximately 740,000 JPY/m² in 1991 and reached approximately 300,000 JPY/m² in 2026.
- The mean-to-median ratio increased from approximately 1.7 in 1983 to 3.6 in 2026.
- A mini-peak around 2008 appears in the mean series but not in the median series.

This suggests increasing right-skewness, with high-value properties increasingly influencing the overall average.

**Survey Sample Composition**

- The balanced sample consists of locations observed consistently across all 44 years.
- Its historical peak is approximately 180,000 JPY/m², compared with 225,000 JPY/m² in the national sample.
- Its 2026 median is approximately 75,000 JPY/m², compared with 83,000 JPY/m² nationally.
- The sharp 2015–2016 increase in the national median does not appear in the balanced sample.

This suggests that changes in survey sample composition may explain part of the observed increase.

**Land Use and Prefectural Differences**

- Mixed commercial and office land increased approximately 4–6 times during the bubble period before declining by 80–85%.
- Residential land increased approximately 2 times, while industrial land increased approximately 3 times.
- Tokyo's 2026 median is approximately 560,000 JPY/m², around 2.5 times Kanagawa.
- Tokyo recovered approximately 75% of its 1991 peak, while Osaka recovered approximately 35%.
- Okinawa and Fukuoka have shown relatively strong growth since the mid-2010s.

### 3.2 University Campus Data

**Campus Distribution**

- 195 campuses across 47 prefectures.
- Tokyo: 24 campuses.
- Kanagawa: 14 campuses.
- Hokkaido: 12 campuses.
- Fukuoka: 9 campuses.
- Median: 3 campuses per prefecture.
- 29 prefectures have three or fewer campuses.

**Data Validation Issue:** Several prefectures have identical campus counts, forming multiple groups with the same number. It is not yet clear whether this reflects the actual distribution or a data-related issue. Further checking is required.

**Land Prices by Urban Tier**

| Urban Tier             | Median Price (JPY/m²) |
| ---------------------- | --------------------: |
| Tokyo 23 Wards         |             1,400,000 |
| Designated Cities      |               175,000 |
| Regional / Other Areas |                59,000 |

The median land price in Tokyo's 23 wards is approximately 24 times that of regional areas.

**Spearman Correlation Analysis**

- Land prices, population, business establishments, and retail shops are strongly positively correlated.
- Residential and commercial land prices have a correlation of approximately 0.92.
- Distance to the nearest station is negatively correlated with most urban indicators (approximately −0.5 to −0.65).
- Station ridership is positively correlated with land prices (approximately 0.62).
- Total student enrolment has very weak correlations with the surrounding urban variables (|ρ| ≤ 0.17).
- Residential land prices increase alongside the number of shops within 500 metres (ρ ≈ 0.57).

These findings suggest a dominant urban-intensity gradient around campuses.

**Shop Density and Land Prices**

- Residential land prices generally increase with the number of shops within 500 metres.
- Land prices can vary up to 25 times at the same shop count.
- Campuses near busier stations tend to have higher land prices at similar levels of commercial activity.

**Preliminary Campus Typology**

A K-means analysis (k = 4) identified preliminary campus-area groups:

- Cluster 1 — Metro Cores: Large populations and high land prices.
- Cluster 4 — Mid-Sized Places: Moderate populations and mid-range land prices.
- Clusters 2 and 3 — Small Towns: Smaller populations and lower land prices.

Additional variables are needed to distinguish the two small-town clusters.

**Population Projections and Land Prices**

- Approximately 80% of campus areas are projected to experience population decline by 2050.
- Residential land prices increased between 2016 and 2026 in most campus areas.
- Some areas show increasing land prices despite projected population decline.
- Several unusual cases show land-price increases of approximately 1.5–1.9 times despite projected population decline.

These cases warrant further investigation.

## 4. Literature Review Progress

Three related papers have been read:

- Kotula et al. (2018)
- Cai et al. (2022)
- Sprumont et al. (2014)

**Initial Findings**

- University relocation can influence travel distances and commuting times.
- Accessibility and distance are important factors affecting commuting patterns and transport-mode choices among students and university staff.
- University presence may generate long-term impacts on human capital, economic activities, and innovation.

**Potential Implications**

University relocation should be accompanied by improvements in public transportation, pedestrian infrastructure, and cycling facilities to avoid increasing car dependency.

The literature review remains ongoing.

## 5. Research Progress Log

### Done

- Completed preliminary exploration of national land price and university campus datasets.
- Examined data distributions and generated initial visualisations.
- Explored historical land-price trends, land-use differences, and prefectural variations.
- Examined campus distribution across prefectures.
- Conducted preliminary correlation analysis.
- Conducted an initial campus typology analysis.
- Read three related academic papers.

### Doing

- Exploring socio-economic characteristics surrounding campuses, including inflow and outflow data.
- Continuing the literature review.
- Exploring additional datasets and identifying potential variables for integration.
- Revisiting the research topic in relation to game theory.

### To Do

- Continue literature review to identify research gaps and relevant theoretical developments.
- Explore the characteristics and coverage of all available datasets.
- Identify datasets that can potentially be integrated.
- Validate the campus counts across prefectures.
- Investigate the historical land-price increase around 1991.
- Complete the initial exploration of available datasets during the year-end and New Year holiday.
- Conduct a deeper literature review.

### Errors and Issues

- No major technical errors identified so far.
- Campus counts across prefectures require further validation.
- The explanation for the 1991 land-price peak remains unresolved.
- Game theory study has temporarily been postponed and is planned to resume on 9 January.

## 6. Data Limitations

- Current findings are preliminary and descriptive.
- Correlation does not establish causality.
- Changes in survey sample composition may affect historical land-price comparisons.
- Campus counts require validation.
- Socio-economic inflow and outflow data are still being processed.
- The initial campus typology requires further examination.
- Population projections and land-price changes require additional investigation.

## 7. Next Steps

The immediate priority is to complete the initial exploration of the remaining datasets and understand their characteristics, coverage, and potential limitations.

In parallel, the literature review will continue to identify theoretical foundations and research gaps, particularly concerning university location, accessibility, regional socio-economic conditions, and game theory.

##

---

*This report is a working record of the research and data-exploration process. It will be updated as additional datasets are explored and the literature review progresses.*
