# Burbank & Pasadena Aerial Existing-Conditions Coverage Report

- **Generated:** 2026-12-08T00:42:34Z
- **Primary Aerial Imagery:** `LARIAC6_2020_Winter_WebMercator_RGB` (`2020-02`)
- **Land-Cover Prior:** `LARIAC7_LANDCOVER_2023_FOUR_INCH` (`2023-02`)
- **Google Imagery Features:** `0` (strictly prohibited)

## Burbank

- **Road segments:** 2,713 / 2,713 reviewed (100.0%) | Mean visible pavement: 70.8% | Mean tree canopy over road: 16.2%
- **Intersections:** 1,357 / 1,357 reviewed (100.0%) | Divided intersections merged: 62

| Category | Total | confirmed_present | confirmed_absent | probable | obstructed | insufficient_imagery | conflicting |
|---|---:|---:|---:|---:|---:|---:|---:|
| Road segments — curbs | 2,713 | 2,228 | 0 | 480 | 5 | 0 | 0 |
| Road segments — markings | 2,713 | 1,155 | 1,177 | 0 | 381 | 0 | 0 |
| Road segments — sidewalks | 2,713 | 2,443 | 115 | 0 | 128 | 27 | 0 |
| Intersections — crosswalks | 1,357 | 653 | 386 | 4 | 183 | 0 | 131 |
| Intersections — stop bars | 1,357 | 447 | 423 | 0 | 487 | 0 | 0 |
| Markings features | 5,077 | 3,880 | 0 | 993 | 0 | 0 | 204 |
| Driveway openings | 11,679 | 3,343 | 0 | 8,336 | 0 | 0 | 0 |
| Curb ramps | 4,048 | 1,159 | 2,081 | 482 | 326 | 0 | 0 |
| Back of sidewalk | 6,532 | 5,663 | 0 | 0 | 869 | 0 | 0 |

- **Curb geometry primitives:** 11,896 (`{'curb_face': 7490, 'curb_return': 4048, 'island': 138, 'median': 220}`, verification: `{'auto_pass': 8129, 'flagged': 3767}`)
- **Pavement markings breakdown:** `{'stop_bar': 567, 'crosswalk': 1429, 'lane_line': 1164, 'bike_lane': 1305, 'dashed_yellow': 375, 'double_yellow': 157, 'curb_paint': 76, 'bus_lane': 4}`

### Open Gaps & Unverified Scope
- 381 road segments have >45% tree/shadow/vehicle occlusion blocking aerial marking verification (state=obstructed)
- 131 intersections have crosswalk conflict between agency GIS and LARIAC6 2020 aerial (state=conflicting)
- 3767 curb primitives have RMS > 1.0 ft and remain flagged low_confidence for visual/field review
- 1410 confirmed/probable crosswalks lack confirmed receiving curb ramps on one or both ends
- All features are imagery_derived (LARIAC6 Winter 2020 + LARIAC7 2023 prior), NOT survey grade; field verification required before construction

## Pasadena

- **Road segments:** 4,148 / 4,148 reviewed (100.0%) | Mean visible pavement: 61.8% | Mean tree canopy over road: 30.1%
- **Intersections:** 2,253 / 2,254 reviewed (99.96%) | Divided intersections merged: 31

| Category | Total | confirmed_present | confirmed_absent | probable | obstructed | insufficient_imagery | conflicting |
|---|---:|---:|---:|---:|---:|---:|---:|
| Road segments — curbs | 4,148 | 3,306 | 0 | 775 | 61 | 6 | 0 |
| Road segments — markings | 4,148 | 2,183 | 1,259 | 0 | 706 | 0 | 0 |
| Road segments — sidewalks | 4,148 | 3,333 | 74 | 0 | 619 | 122 | 0 |
| Intersections — crosswalks | 2,254 | 1,055 | 319 | 19 | 581 | 1 | 279 |
| Intersections — stop bars | 2,254 | 940 | 315 | 0 | 998 | 1 | 0 |
| Markings features | 8,823 | 6,989 | 0 | 1,341 | 0 | 0 | 493 |
| Driveway openings | 9,296 | 3,448 | 0 | 5,848 | 0 | 0 | 0 |
| Curb ramps | 4,842 | 1,142 | 2,525 | 496 | 679 | 0 | 0 |
| Back of sidewalk | 9,332 | 6,565 | 0 | 0 | 2,767 | 0 | 0 |

- **Curb geometry primitives:** 17,588 (`{'curb_face': 10432, 'curb_return': 4842, 'median': 1280, 'island': 1034}`, verification: `{'flagged': 5748, 'auto_pass': 11840}`)
- **Pavement markings breakdown:** `{'stop_bar': 1217, 'dashed_yellow': 840, 'lane_line': 2399, 'crosswalk': 2471, 'double_yellow': 161, 'bike_lane': 1522, 'curb_paint': 212, 'bus_lane': 1}`

### Open Gaps & Unverified Scope
- 706 road segments have >45% tree/shadow/vehicle occlusion blocking aerial marking verification (state=obstructed)
- 279 intersections have crosswalk conflict between agency GIS and LARIAC6 2020 aerial (state=conflicting)
- 5748 curb primitives have RMS > 1.0 ft and remain flagged low_confidence for visual/field review
- 2430 confirmed/probable crosswalks lack confirmed receiving curb ramps on one or both ends
- 55 segments lack Mapillary street-level imagery in their cell (KartaView API returned HTTP 400 Restricted Access)
- All features are imagery_derived (LARIAC6 Winter 2020 + LARIAC7 2023 prior), NOT survey grade; field verification required before construction

## Quality Control & Residual Summary (All 12 Checks Counted)

- **Total QC flags:** 16,621
- **Residuals:** `{"count": 29484, "median_rms_ft": 0.679, "mean_rms_ft": 1.097, "p75_rms_ft": 1.219, "p90_rms_ft": 2.075, "p95_rms_ft": 2.742, "max_rms_ft": 201.686, "pct_le_0_5ft": 32.1, "pct_gt_1_0ft": 31.9, "count_gt_1_0ft": 9397, "by_feature_class": {"curb_face": {"count": 17922, "median_rms_ft": 0.839, "mean_rms_ft": 1.25, "p75_rms_ft": 1.502, "p90_rms_ft": 2.345, "p95_rms_ft": 2.959, "max_rms_ft": 201.686, "pct_le_0_5ft": 23.9, "pct_gt_1_0ft": 41.6, "count_gt_1_0ft": 7449}, "curb_return": {"count": 8890, "median_rms_ft": 0.494, "mean_rms_ft": 0.862, "p75_rms_ft": 0.679, "p90_rms_ft": 1.296, "p95_rms_ft": 2.015, "max_rms_ft": 32.097, "pct_le_0_5ft": 51.6, "pct_gt_1_0ft": 14.0, "count_gt_1_0ft": 1247}, "island": {"count": 1172, "median_rms_ft": 0.759, "mean_rms_ft": 0.859, "p75_rms_ft": 1.02, "p90_rms_ft": 1.514, "p95_rms_ft": 1.94, "max_rms_ft": 3.268, "pct_le_0_5ft": 23.7, "pct_gt_1_0ft": 26.2, "count_gt_1_0ft": 307}, "median": {"count": 1500, "median_rms_ft": 0.729, "mean_rms_ft": 0.859, "p75_rms_ft": 1.028, "p90_rms_ft": 1.526, "p95_rms_ft": 1.972, "max_rms_ft": 3.252, "pct_le_0_5ft": 21.3, "pct_gt_1_0ft": 26.3, "count_gt_1_0ft": 394}}, "by_jurisdiction": {"burbank": {"count": 11896, "median_rms_ft": 0.664, "mean_rms_ft": 1.028, "p75_rms_ft": 1.206, "p90_rms_ft": 2.046, "p95_rms_ft": 2.617, "max_rms_ft": 49.105, "pct_le_0_5ft": 32.8, "pct_gt_1_0ft": 31.3, "count_gt_1_0ft": 3719}, "pasadena": {"count": 17588, "median_rms_ft": 0.692, "mean_rms_ft": 1.144, "p75_rms_ft": 1.226, "p90_rms_ft": 2.097, "p95_rms_ft": 2.856, "max_rms_ft": 201.686, "pct_le_0_5ft": 31.6, "pct_gt_1_0ft": 32.3, "count_gt_1_0ft": 5678}}}`
- **Check counts:** `{"offset_from_observed_edge": 9397, "vertex_count_per_run": 0, "radius_and_tangency": 5359, "artificial_breaks": 188, "overlaps": 0, "gaps": 232, "self_intersections": 0, "corner_geometry_at_intersection": 402, "missing_medians_and_islands": 91, "missing_driveway_openings": 549, "shadow_gutter_sidewalk_confusion": 227, "georeferencing_shift_between_dates": 176}`
- **Relation flags:** `{"crosswalk_missing_receiving_ramp": 2987, "stop_bar_uncontrolled_approach": 0, "parcel_covers_travel_lane": 824, "marking_source_conflict": 697}`
