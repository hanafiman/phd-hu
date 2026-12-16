# Preliminary Analysis: Spatial & Economic Profile of Japanese National University Campuses

**Dataset:** `campuses.csv`\
**Retrieval Date:** `2026-12-09`\
**Scope:** 195 Campuses | 85 National Universities | 47 Prefectures

---

## 1. Dataset Overview & Structure

The `campuses.csv` dataset integrates geospatial, demographic, public transit, surrounding land price, commercial/amenity density, and student enrollment metrics for national university campuses across Japan.

* **Dimensions:** 195 rows (campuses) × 216 columns.
* **Institutional & Geographic Coverage:** 85 unique universities (`univ_id` / `univ_name`) spanning all 47 prefectures (`univ_prefecture`).
  * **Headquarters Campuses (`is_hq_campus = True`):** 81 campuses
  * **Branch / Non-HQ Campuses (`is_hq_campus = False`):** 114 campuses
* **Primary Data Sources (`source_code`):**
  * `SRC_P29_2023`: 180 campuses (2023 MLIT P29-23 dataset, reflecting the consolidation of Tokyo Medical and Dental University and Tokyo Institute of Technology into Institute of Science Tokyo / 東京科学大学)
  * `SRC_PORTRAITS`: 8 campuses
  * `MANUAL:...`: 7 campuses
* **Data Completeness:** Core institutional, geospatial, OpenStreetMap (OSM), Economic Census (EC21), and municipal demographic fields are largely complete. Missing values (`NaN`) occur primarily in specialized secondary fields:
  * `campus_address_precise`: 194 missing
  * `area_ratio_osm_to_official`: 163 missing
  * `official_land_m2`: 160 missing
  * `lp_com_ratio_2026_2016_2km`: 48 missing
  * `osm_polygon_area_ha`: 33 missing (populated for 162 campuses)

---

## 2. Student Enrollment Summary

Total student headcount across all 195 campuses is **586,153.5** (fractional values reflect multi-campus unit allocations where `students_share_uncertain > 0`). Out of 195 campuses, **182** report active enrollment (`students_total > 0`), while **13** report `0.0`.

| Metric | Total Students (`students_total`) | Undergraduate (`students_ug`) | Master's (`students_master`) | Doctoral (`students_doctor`) | Professional (`students_professional`) | Female (`students_female`) | Year-1 Undergrad (`students_ug_year1`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Sum** | 586,153.5 | 430,890.0 | 93,340.9 | 53,276.6 | 8,646.0 | 214,705.2 | 99,336.0 |
| **Mean** | 3,005.9 | 2,209.7 | 478.7 | 273.2 | 44.3 | 1,101.1 | 509.4 |
| **Median** | 1,745.2 | 1,275.0 | 187.0 | 94.0 | 0.0 | 671.5 | 281.0 |
| **Std. Dev.** | 3,569.0 | 2,439.6 | 796.0 | 588.7 | 108.5 | 1,164.3 | 603.4 |
| **Min** | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| **Max** | 19,566.0 | 11,640.0 | 5,225.0 | 5,022.0 | 867.0 | 6,149.0 | 3,231.0 |

### Top 5 Campuses by Total Enrollment

1. **Kyoto University — Yoshida Campus (`京都大学 — 吉田キャンパス`):** 19,566.0 students
2. **The University of Tokyo — Hongo Campus (`東京大学 — 本郷キャンパス`):** 17,426.0 students
3. **Hokkaido University — Sapporo Campus (`北海道大学 — 札幌キャンパス`):** 17,220.0 students
4. **University of Tsukuba — Tsukuba Campus (`筑波大学 — 筑波キャンパス`):** 16,174.0 students
5. **Kyushu University — Ito Campus (`九州大学 — 伊都キャンパス`):** 13,885.0 students

---

## 3. Distribution by University Category & Urban Tier

### 3.1 University Type (`univ_type_derived`)

| University Category | Universities | Campuses | Total Students | Median Students / Campus |
| :--- | ---: | ---: | ---: | ---: |
| **Comprehensive (with Medical School)** (`総合（医学系あり）`) | 39 | 114 | 426,231.6 | 2,049.0 |
| **Comprehensive (without Medical School)** (`複合（医学系なし）`) | 15 | 24 | 79,273.0 | 2,797.0 |
| **Science & Engineering (Specialized)** (`単科・理工系`) | 9 | 14 | 36,797.0 | 2,336.0 |
| **Teacher Education** (`単科・教員養成系`) | 11 | 17 | 29,314.0 | 1,253.0 |
| **Humanities, Arts, Agriculture & Marine** (`単科・文科/芸術/農水産系`) | 4 | 7 | 7,830.0 | 852.0 |
| **Graduate-Only & Single-Faculty Medical** (`大学院大学 / 単科・医科系`) | 7 | 19 | 6,707.9 | 115.0 |

### 3.2 Urban Hierarchy Comparison (Median Values)

| Urban Tier | Campuses | Station Distance | Nearest Res. Land Price (2026) | OSM Shops (500 m) | OSM Polygon Area |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Tokyo 23 Special Wards** | 15 | 421.0 m | ¥1,131,750 / m² | 47.0 | 8.4 ha |
| **Ordinance-Designated Cities** | 49 | 735.0 m | ¥208,000 / m² | 12.0 | 16.8 ha |
| **Regional & Other Cities** | 131 | 1,264.0 m | ¥55,950 / m² | 4.0 | 19.5 ha |

---

## 4. Deep Dive: University Metrics by Prefecture

The table below aggregates campus-level metrics for all **85 universities** across all **47 prefectures** (each university in the dataset operates within a single prefecture).

* **Campuses:** Number of campuses operated by the university.
* **Students:** Sum of `students_total` across the university's campuses.
* **Avg Dist. Station (m):** Mean distance to the nearest railway station (`st_nearest_dist_m`).
* **Avg Ridership 2024:** Mean 2024 daily ridership at the nearest station (`st_nearest_ridership_2024`).
* **Avg Bus Stops (500m):** Mean number of bus stops within 500 m (`bus_n_stops_500m`).
* **Avg Res. Land Price 2026:** Mean nearest residential land price in JPY/m² (`lp_res_nearest_price_2026`).
* **Avg OSM Shops / Rest. (500m):** Mean OpenStreetMap shop (`osm_shop_all_500m`) and restaurant (`osm_restaurant_500m`) counts within 500 m.

| Prefecture | University | Campuses | Students | Avg Dist. Station (m) | Avg Ridership 2024 | Avg Bus Stops (500m) | Avg Res. Land Price 2026 | Avg OSM Shops (500m) | Avg OSM Rest. (500m) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Aichi** | 名古屋大学 | 3 | 16,032.0 | 332.0 | 29,990.0 | 4.33 | 289,667 | 11.00 | 14.00 |
| **Aichi** | 名古屋工業大学 | 1 | 5,816.0 | 758.0 | 69,071.0 | 4.00 | 323,000 | 11.00 | 18.00 |
| **Aichi** | 愛知教育大学 | 1 | 3,954.0 | 3,848.0 | 3,345.0 | 2.00 | 109,000 | 0.00 | 0.00 |
| **Aichi** | 豊橋技術科学大学 | 1 | 2,223.0 | 3,180.0 | 657.0 | 2.00 | 54,500 | 0.00 | 0.00 |
| **Akita** | 秋田大学 | 2 | 5,197.0 | 1,768.5 | 20,098.0 | 6.50 | 53,300 | 28.00 | 11.50 |
| **Aomori** | 弘前大学 | 2 | 7,106.0 | 617.5 | 112.0 | 9.50 | 47,950 | 19.00 | 8.50 |
| **Chiba** | 千葉大学 | 4 | 14,004.0 | 758.0 | 88,904.5 | 11.50 | 232,000 | 17.50 | 7.50 |
| **Ehime** | 愛媛大学 | 3 | 9,500.0 | 701.7 | 1,077.0 | 3.33 | 102,633 | 3.67 | 2.33 |
| **Fukui** | 福井大学 | 3 | 5,116.0 | 834.3 | 3,982.0 | 11.67 | 68,300 | 13.33 | 8.33 |
| **Fukuoka** | 九州大学 | 5 | 19,005.0 | 1,455.6 | 18,270.2 | 8.80 | 207,600 | 6.00 | 7.60 |
| **Fukuoka** | 九州工業大学 | 3 | 5,955.0 | 1,776.0 | 6,518.0 | 5.67 | 79,033 | 2.33 | 0.00 |
| **Fukuoka** | 福岡教育大学 | 1 | 2,673.0 | 576.0 | 4,518.0 | 5.00 | 30,700 | 0.00 | 0.00 |
| **Fukushima** | 福島大学 | 1 | 4,608.0 | 300.0 | 0.0 | 1.00 | 31,400 | 1.00 | 0.00 |
| **Gifu** | 岐阜大学 | 1 | 7,405.0 | 6,151.0 | 36.0 | 3.00 | 59,100 | 1.00 | 0.00 |
| **Gunma** | 群馬大学 | 4 | 6,525.9 | 1,579.8 | 3,361.8 | 10.50 | 51,500 | 15.25 | 3.50 |
| **Hiroshima** | 広島大学 | 3 | 15,716.0 | 1,756.0 | 2,621.7 | 16.33 | 236,600 | 10.00 | 6.33 |
| **Hokkaido** | 北海道大学 | 2 | 17,950.0 | 821.0 | 86,147.0 | 7.00 | 191,650 | 31.00 | 16.50 |
| **Hokkaido** | 北海道教育大学 | 5 | 5,253.0 | 1,699.8 | 3,713.6 | 4.20 | 31,040 | 5.00 | 2.40 |
| **Hokkaido** | 北見工業大学 | 1 | 2,130.0 | 945.0 | 0.0 | 5.00 | 19,500 | 1.00 | 1.00 |
| **Hokkaido** | 室蘭工業大学 | 1 | 3,342.0 | 2,252.0 | 0.0 | 5.00 | 32,800 | 14.00 | 8.00 |
| **Hokkaido** | 小樽商科大学 | 1 | 2,334.0 | 1,348.0 | 18,074.0 | 2.00 | 33,500 | 0.00 | 0.00 |
| **Hokkaido** | 帯広畜産大学 | 1 | 1,387.0 | 5,450.0 | 1,516.0 | 2.00 | 35,600 | 1.00 | 0.00 |
| **Hokkaido** | 旭川医科大学 | 1 | 983.0 | 1,305.0 | 0.0 | 6.00 | 25,200 | 2.00 | 0.00 |
| **Hyogo** | 兵庫教育大学 | 2 | 1,500.0 | 3,361.5 | 1,405.0 | 3.50 | 108,500 | 26.50 | 11.50 |
| **Hyogo** | 神戸大学 | 5 | 16,355.0 | 735.2 | 22,974.4 | 7.80 | 208,000 | 13.20 | 10.20 |
| **Ibaraki** | 筑波大学 | 2 | 16,857.0 | 1,621.0 | 57,098.0 | 12.00 | 761,400 | 23.00 | 16.50 |
| **Ibaraki** | 筑波技術大学 | 1 | 327.0 | 2,551.0 | 35,590.0 | 5.00 | 92,800 | 11.00 | 4.00 |
| **Ibaraki** | 茨城大学 | 4 | 8,087.9 | 3,226.3 | 3,691.5 | 4.00 | 36,525 | 1.75 | 2.75 |
| **Ishikawa** | 北陸先端科学技術大学院大学 | 1 | 1,132.0 | 2,982.0 | 865.0 | 4.00 | 13,200 | 1.00 | 3.00 |
| **Ishikawa** | 金沢大学 | 2 | 10,982.0 | 4,485.5 | 1,382.0 | 13.50 | 72,250 | 3.50 | 1.50 |
| **Iwate** | 岩手大学 | 2 | 5,503.0 | 983.5 | 7.5 | 3.00 | 51,950 | 2.00 | 1.50 |
| **Kagawa** | 香川大学 | 4 | 6,532.0 | 924.5 | 1,611.3 | 3.00 | 102,450 | 1.75 | 0.75 |
| **Kagoshima** | 鹿児島大学 | 3 | 10,266.0 | 778.0 | 1,875.0 | 11.67 | 186,333 | 25.67 | 5.33 |
| **Kagoshima** | 鹿屋体育大学 | 1 | 852.0 | 20,621.0 | 0.0 | 1.00 | 21,700 | 1.00 | 1.00 |
| **Kanagawa** | 横浜国立大学 | 1 | 9,774.0 | 683.0 | 34,672.0 | 8.00 | 203,000 | 1.00 | 0.00 |
| **Kanagawa** | 総合研究大学院大学 | 13 | 592.0 | 1,930.5 | 18,872.3 | 6.38 | 453,900 | 19.23 | 13.92 |
| **Kochi** | 高知大学 | 3 | 5,547.9 | 1,423.0 | 309.7 | 6.67 | 48,833 | 1.67 | 1.33 |
| **Kumamoto** | 熊本大学 | 2 | 9,957.0 | 891.5 | 911.0 | 14.00 | 104,650 | 5.50 | 7.00 |
| **Kyoto** | 京都大学 | 2 | 22,666.0 | 1,322.0 | 25,580.0 | 11.00 | 236,000 | 11.00 | 19.00 |
| **Kyoto** | 京都工芸繊維大学 | 3 | 4,071.0 | 1,148.3 | 12,497.3 | 4.33 | 204,333 | 9.33 | 2.00 |
| **Kyoto** | 京都教育大学 | 1 | 1,509.0 | 442.0 | 6,314.0 | 10.00 | 171,000 | 53.00 | 11.00 |
| **Mie** | 三重大学 | 1 | 7,326.0 | 854.0 | 8,040.0 | 6.00 | 36,100 | 19.00 | 12.00 |
| **Miyagi** | 宮城教育大学 | 1 | 1,554.0 | 572.0 | 4,994.0 | 1.00 | 37,100 | 1.00 | 1.00 |
| **Miyagi** | 東北大学 | 5 | 18,329.0 | 670.2 | 5,737.2 | 4.80 | 207,860 | 30.00 | 14.20 |
| **Miyazaki** | 宮崎大学 | 2 | 5,407.0 | 2,199.5 | 1,016.0 | 2.00 | 34,250 | 0.00 | 0.00 |
| **Nagano** | 信州大学 | 5 | 11,143.8 | 1,846.4 | 14,587.6 | 10.00 | 61,640 | 15.20 | 6.00 |
| **Nagasaki** | 長崎大学 | 3 | 9,313.0 | 391.7 | 1,933.3 | 13.33 | 163,167 | 11.00 | 2.67 |
| **Nara** | 奈良先端科学技術大学院大学 | 1 | 1,236.0 | 1,405.0 | 5,955.0 | 3.00 | 147,000 | 1.00 | 2.00 |
| **Nara** | 奈良女子大学 | 1 | 2,775.0 | 485.0 | 56,935.0 | 5.00 | 172,000 | 123.00 | 52.00 |
| **Nara** | 奈良教育大学 | 1 | 1,241.0 | 1,377.0 | 1,732.0 | 5.00 | 103,000 | 39.00 | 9.00 |
| **Niigata** | 上越教育大学 | 1 | 1,099.0 | 1,638.0 | 756.0 | 5.00 | 28,700 | 0.00 | 0.00 |
| **Niigata** | 新潟大学 | 2 | 12,299.0 | 1,049.0 | 4,984.0 | 8.00 | 105,500 | 16.50 | 12.00 |
| **Niigata** | 長岡技術科学大学 | 1 | 2,271.0 | 3,093.0 | 0.0 | 3.00 | 14,600 | 0.00 | 0.00 |
| **Oita** | 大分大学 | 3 | 5,620.0 | 1,356.0 | 1,589.3 | 7.00 | 69,633 | 3.33 | 0.67 |
| **Okayama** | 岡山大学 | 2 | 13,518.0 | 703.5 | 1,497.5 | 9.00 | 152,000 | 24.50 | 11.00 |
| **Okinawa** | 琉球大学 | 2 | 7,895.0 | 3,531.5 | 4,806.0 | 2.00 | 123,500 | 15.50 | 2.50 |
| **Osaka** | 大阪大学 | 3 | 23,462.0 | 415.3 | 21,043.7 | 4.67 | 227,667 | 12.67 | 6.67 |
| **Osaka** | 大阪教育大学 | 2 | 4,312.0 | 396.0 | 20,037.0 | 4.50 | 351,250 | 19.50 | 13.50 |
| **Saga** | 佐賀大学 | 3 | 6,706.0 | 2,078.7 | 9,245.3 | 5.00 | 61,767 | 4.00 | 2.00 |
| **Saitama** | 埼玉大学 | 1 | 8,545.0 | 2,123.0 | 38,218.0 | 8.00 | 145,000 | 7.00 | 4.00 |
| **Shiga** | 滋賀医科大学 | 1 | 1,127.0 | 2,655.0 | 34,858.0 | 15.00 | 126,000 | 0.00 | 0.00 |
| **Shiga** | 滋賀大学 | 2 | 3,853.0 | 1,819.0 | 11,696.5 | 5.00 | 56,050 | 11.00 | 2.50 |
| **Shimane** | 島根大学 | 2 | 6,243.0 | 2,033.0 | 6,054.0 | 5.00 | 74,000 | 12.50 | 7.00 |
| **Shizuoka** | 浜松医科大学 | 1 | 1,212.0 | 1,774.0 | 1,801.0 | 4.00 | 86,700 | 13.00 | 0.00 |
| **Shizuoka** | 静岡大学 | 2 | 10,160.0 | 2,242.0 | 9,298.5 | 3.50 | 102,900 | 17.50 | 7.50 |
| **Tochigi** | 宇都宮大学 | 2 | 5,176.0 | 817.0 | 2,225.5 | 7.00 | 79,200 | 6.00 | 4.50 |
| **Tokushima** | 徳島大学 | 3 | 7,562.0 | 684.0 | 4,258.7 | 19.33 | 126,267 | 13.00 | 4.33 |
| **Tokushima** | 鳴門教育大学 | 1 | 947.0 | 2,672.0 | 1,234.0 | 3.00 | 18,600 | 0.00 | 0.00 |
| **Tokyo** | お茶の水女子大学 | 1 | 2,892.0 | 418.0 | 78,606.0 | 10.00 | 1,370,000 | 26.00 | 14.00 |
| **Tokyo** | 一橋大学 | 2 | 6,189.0 | 402.5 | 69,626.0 | 10.50 | 2,336,500 | 117.00 | 86.50 |
| **Tokyo** | 政策研究大学院大学 | 1 | 426.0 | 289.0 | 39,194.0 | 16.00 | 2,150,000 | 104.00 | 125.00 |
| **Tokyo** | 東京外国語大学 | 1 | 4,268.0 | 577.0 | 12,915.0 | 11.00 | 326,000 | 4.00 | 4.00 |
| **Tokyo** | 東京大学 | 4 | 29,399.0 | 713.8 | 28,418.8 | 6.75 | 1,131,750 | 47.00 | 32.75 |
| **Tokyo** | 東京学芸大学 | 1 | 5,272.0 | 1,215.0 | 313,511.0 | 13.00 | 335,000 | 2.00 | 6.00 |
| **Tokyo** | 東京海洋大学 | 2 | 2,690.0 | 408.5 | 32,793.5 | 7.00 | 1,346,500 | 15.50 | 8.00 |
| **Tokyo** | 東京科学大学 | 5 | 0.0 | 383.0 | 110,546.6 | 9.40 | 1,141,600 | 104.20 | 60.60 |
| **Tokyo** | 東京藝術大学 | 4 | 3,257.0 | 831.8 | 369,610.3 | 16.00 | 706,000 | 72.00 | 48.75 |
| **Tokyo** | 東京農工大学 | 2 | 6,040.0 | 680.5 | 42,225.0 | 11.50 | 373,500 | 14.00 | 5.50 |
| **Tokyo** | 電気通信大学 | 1 | 4,949.0 | 631.0 | 118,575.0 | 23.00 | 516,000 | 39.00 | 27.00 |
| **Tottori** | 鳥取大学 | 2 | 6,258.0 | 689.5 | 1,755.0 | 8.50 | 55,950 | 3.50 | 4.00 |
| **Toyama** | 富山大学 | 3 | 9,435.0 | 1,419.0 | 1,465.0 | 2.67 | 41,633 | 2.67 | 2.00 |
| **Wakayama** | 和歌山大学 | 1 | 4,425.0 | 1,171.0 | 9,480.0 | 4.00 | 71,100 | 5.00 | 9.00 |
| **Yamagata** | 山形大学 | 4 | 8,699.0 | 1,250.0 | 5,464.5 | 7.50 | 52,400 | 22.50 | 6.50 |
| **Yamaguchi** | 山口大学 | 3 | 10,068.0 | 1,264.0 | 1,504.0 | 4.33 | 37,533 | 6.00 | 1.67 |
| **Yamanashi** | 山梨大学 | 2 | 4,829.0 | 1,164.0 | 14,423.5 | 6.00 | 51,200 | 26.00 | 4.00 |

---

Because spatial densities, ridership, and land prices exhibit right-skewed distributions across urban and rural regions, **Spearman rank correlation ($\rho$)** was computed across all $N = 195$ campuses against nearest residential land price (`lp_res_nearest_price_2026`).

| Category | Variable (`column_name`) | Spearman $\rho$ vs. Residential Land Price | Interpretation |
| :--- | :--- | ---: | :--- |
| **Demographics & Economy** | 3×3 km Mesh Population (`mesh_pop2020_3x3km`) | **+0.846** | Very strong positive correlation |
| **Demographics & Economy** | Total Employment within 1 km (`ec21_emp_all_1km`) | **+0.764** | Strong positive correlation |
| **Demographics & Economy** | 1 km Mesh Population (`mesh_pop2020_1km`) | **+0.730** | Strong positive correlation |
| **Demographics & Economy** | Total Business Establishments within 1 km (`ec21_est_all_1km`) | **+0.710** | Strong positive correlation |
| **Demographics & Economy** | Other Universities within 2 km (`other_univ_n_2000m`) | **+0.664** | Strong academic clustering effect |
| **Transit Accessibility** | Total Station Ridership within 1,000 m (`st_ridership_sum_1000m_2024`) | **+0.705** | Strong positive correlation |
| **Transit Accessibility** | Nearest Station Ridership 2024 (`st_nearest_ridership_2024`) | **+0.623** | Moderate-to-strong positive |
| **Transit Accessibility** | Station Count within 1,000 m (`st_n_stations_1000m`) | **+0.585** | Moderate-to-strong positive |
| **Transit Accessibility** | Distance to Nearest Station (`st_nearest_dist_m`) | **-0.567** | Moderate-to-strong negative |
| **Transit Accessibility** | Bus Stops within 500 m (`bus_n_stops_500m`) | **+0.429** | Moderate positive correlation |
| **Nearby Amenities (1 km)** | All OSM Shops within 1,000 m (`osm_shop_all_1000m`) | **+0.676** | Strong positive correlation |
| **Nearby Amenities (1 km)** | OSM Cafes within 1,000 m (`osm_cafe_1000m`) | **+0.673** | Strong positive correlation |
| **Nearby Amenities (1 km)** | OSM Restaurants within 1,000 m (`osm_restaurant_1000m`) | **+0.664** | Strong positive correlation |
| **Nearby Amenities (500 m)** | OSM Restaurants within 500 m (`osm_restaurant_500m`) | **+0.588** | Moderate-to-strong positive |
| **Nearby Amenities (500 m)** | OSM Convenience Stores within 500 m (`osm_convenience_500m`) | **+0.582** | Moderate-to-strong positive |
| **Nearby Amenities (500 m)** | All OSM Shops within 500 m (`osm_shop_all_500m`) | **+0.572** | Moderate-to-strong positive |
| **Nearby Amenities (500 m)** | OSM Cafes within 500 m (`osm_cafe_500m`) | **+0.537** | Moderate positive correlation |
| **Nearby Amenities (500 m)** | OSM Medical Facilities within 500 m (`osm_medical_500m`) | **+0.514** | Moderate positive correlation |
| **Nearby Amenities (500 m)** | OSM Bars & Pubs within 500 m (`osm_bar_pub_500m`) | **+0.509** | Moderate positive correlation |
| **Institutional Scale** | Total Student Enrollment (`students_total`) | **+0.078** | Negligible correlation |

---

## 6. Key Findings & Takeaways

1. **Urban Agglomeration Drives Land Value:** Surrounding population density (`mesh_pop2020_3x3km`, $\rho = 0.846$) and local employment (`ec21_emp_all_1km`, $\rho = 0.764$) are the strongest predictors of surrounding residential land prices.
2. **1,000 m Catchment Outperforms 500 m Buffers:** Across retail, food service, and station ridership variables, 1 km buffers consistently exhibit higher Spearman correlations ($\rho \approx 0.66\text{–}0.71$) than 500 m buffers ($\rho \approx 0.54\text{–}0.59$), capturing typical student walking and cycling catchment zones.
3. **Enrollment Size Is Decoupled from Urban Land Prices:** Total student enrollment shows near-zero correlation with residential land prices ($\rho = 0.078$) and station distance ($\rho = -0.012$), reflecting Japan's dual footprint of dense inner-city campuses (e.g., Tokyo, Kyoto) alongside large-scale suburban/regional campuses (e.g., Tsukuba, Hiroshima, Kyushu Ito).
4. **Rail vs. Bus Dependency:** While 52.8% of campuses sit within 1 km of a railway station (median distance 943 m), regional campuses rely heavily on bus networks (median 6 bus stops within 500 m).

---

## 7. Reproducible R Script (`tidyverse`)

```r
library(tidyverse)
library(scales)

df <- read_csv("campuses.csv", show_col_types = FALSE)

pref_en_map <- c(
  "北海道" = "Hokkaido",   "青森県" = "Aomori",    "岩手県" = "Iwate",     "宮城県" = "Miyagi",
  "秋田県" = "Akita",      "山形県" = "Yamagata",  "福島県" = "Fukushima", "茨城県" = "Ibaraki",
  "栃木県" = "Tochigi",    "群馬県" = "Gunma",     "埼玉県" = "Saitama",   "千葉県" = "Chiba",
  "東京都" = "Tokyo",      "神奈川県" = "Kanagawa",  "新潟県" = "Niigata",   "富山県" = "Toyama",
  "石川県" = "Ishikawa",   "福井県" = "Fukui",     "山梨県" = "Yamanashi", "長野県" = "Nagano",
  "岐阜県" = "Gifu",       "静岡県" = "Shizuoka",  "愛知県" = "Aichi",     "三重県" = "Mie",
  "滋賀県" = "Shiga",      "京都府" = "Kyoto",     "大阪府" = "Osaka",     "兵庫県" = "Hyogo",
  "奈良県" = "Nara",       "和歌山県" = "Wakayama",  "鳥取県" = "Tottori",   "島根県" = "Shimane",
  "岡山県" = "Okayama",    "広島県" = "Hiroshima", "山口県" = "Yamaguchi", "徳島県" = "Tokushima",
  "香川県" = "Kagawa",     "愛媛県" = "Ehime",     "高知県" = "Kochi",     "福岡県" = "Fukuoka",
  "佐賀県" = "Saga",       "長崎県" = "Nagasaki",  "熊本県" = "Kumamoto",  "大分県" = "Oita",
  "宮崎県" = "Miyazaki",   "鹿児島県" = "Kagoshima", "沖縄県" = "Okinawa"
)

df <- df %>% mutate(pref_en = recode(univ_prefecture, !!!pref_en_map))

# University x Prefecture Summary
univ_pref <- df %>%
  group_by(pref_en, univ_name) %>%
  summarise(
    n_campuses = n(),
    students_total = sum(students_total, na.rm = TRUE),
    dist_station_mean_m = mean(st_nearest_dist_m, na.rm = TRUE),
    ridership_2024_mean = mean(st_nearest_ridership_2024, na.rm = TRUE),
    bus_500m_mean = mean(bus_n_stops_500m, na.rm = TRUE),
    lp_res_nearest_mean = mean(lp_res_nearest_price_2026, na.rm = TRUE),
    osm_shop_500m_mean = mean(osm_shop_all_500m, na.rm = TRUE),
    osm_rest_500m_mean = mean(osm_restaurant_500m, na.rm = TRUE),
    .groups = "drop"
  )

# Spearman Correlation vs. Nearest Residential Land Price (2026)
corr_cols <- c(
  "lp_res_nearest_price_2026", "lp_com_nearest_price_2026",
  "st_nearest_dist_m", "st_nearest_ridership_2024", "st_n_stations_1000m",
  "st_ridership_sum_1000m_2024", "bus_n_stops_500m",
  "mesh_pop2020_1km", "mesh_pop2020_3x3km", "other_univ_n_2000m",
  "ec21_est_all_1km", "ec21_emp_all_1km",
  "osm_shop_all_500m", "osm_restaurant_500m", "osm_cafe_500m", "osm_convenience_500m",
  "osm_shop_all_1000m", "osm_restaurant_1000m", "osm_cafe_1000m", "students_total"
)

spearman_mat <- cor(df[corr_cols], use = "pairwise.complete.obs", method = "spearman")
print(round(sort(spearman_mat[, "lp_res_nearest_price_2026"], decreasing = TRUE), 3))
```
