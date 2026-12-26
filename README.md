# Follow-Through Planner

## Overview

Interactive map of the follow-up of mailed stool tests (fecal immunochemical tests, FIT) in the United States. For every county and census tract, the map shows how many tests would be positive if colorectal cancer screening reached 80%, and how many colonoscopists and clinicians performing liver stiffness measurement (LSM) practice within 25 miles.

Definitions and methods are on the About page (`?view=about`). All values are public area-level estimates.

## Running locally

The site is static and has no dependencies. Serve the folder and open http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Files

| File | Contents |
|---|---|
| `index.html` | Page, styles and code |
| `data/counties.json` | 3,143 counties |
| `data/tracts_XX.json` | 83,282 census tracts, one file per state (51 files; largest: `data/tracts_CA.json`) |
| `data/summary.json` | National numbers of the first view |
| `geo/counties.json`, `geo/tracts_XX.json` | Boundaries (TopoJSON, Albers projection), keyed by FIPS code or GEOID |

## Links to a view

| Address | View |
|---|---|
| `?state=OH` | State, by postal abbreviation |
| `?county=39049` | County, by FIPS code |
| `&map=lsm` | Map coloring: `per-colonoscopist`, `lsm`, `risk-share`, `density`, `tract-group` or `screening` |

## Data fields

### Counties

| Field | Description |
|---|---|
| c, st, n | FIPS code, state, county name |
| u | NCHS 2023 urban-rural class, 1 (large central metropolitan) to 6 (noncore) |
| t, p, a | Census tracts, residents, adults aged 45 to 74 years |
| hs, hg | Residents in high-risk tracts (%), and group: 1 under 25%, 2 25% to 49%, 3 50% to 74%, 4 75% or more |
| bb | Below the benchmark: 1 with fewer than 3 gastroenterologists per 100,000 residents in 2024, 0 otherwise |
| s | Adults to screen to reach 80% |
| e, f25 | Expected positive stool tests in the county, and within 25 miles |
| c25, l25 | Medicare colonoscopists and clinicians performing LSM within 25 miles |
| ld | f25 per colonoscopist (null with no colonoscopist within 25 miles) |
| mc, ml | Miles to the nearest county with a colonoscopist, and with a clinician performing LSM |
| x | Expected positive stool tests in tracts without a readiness value (null when 0.5 or fewer) |

### Census tracts

| Field | Description |
|---|---|
| g, c | Tract GEOID (2020), county FIPS code |
| p, a | Residents, adults aged 45 to 74 years |
| nu | Adults aged 45 to 75 years not up to date with colorectal cancer screening (%) |
| b, hr | Risk-factor index, and 1 if above the national mean |
| lr | 1 if digital readiness is lower than the national median, 0 otherwise |
| s, e | Adults to screen to reach 80%, expected positive stool tests |

### Summary

| Field | Description |
|---|---|
| positives_million | Expected positive stool tests (millions), with the range for a positivity of 5.0% to 14.6% |
| per_colonoscopist | Expected follow-up colonoscopies per colonoscopist (median and quartiles), counties below the benchmark and all others |
| below | Residents of counties below the benchmark (millions, Census estimate for 2024), and percentages without a clinician performing LSM or a colonoscopist within 25 miles |
| lower | Residents (millions, and % of all residents) of high-risk tracts with lower digital readiness in counties below the benchmark |
| unlisted_counties | Counties without data |

## Sources

- CDC PLACES, census tract data, 2025 release. https://data.cdc.gov/d/cwsq-ngmh
- American Community Survey 5-year estimates, 2020 to 2024. https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/
- Medicare Physician & Other Practitioners, by Provider and Service, 2024. https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service
- HRSA Area Health Resources Files, 2024. https://data.hrsa.gov/topics/health-workforce/ahrf
- NCHS urban-rural classification scheme for counties, 2023. https://www.cdc.gov/nchs/data-analysis-tools/urban-rural.html
- Census Gazetteer files, 2024. https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/
- Census cartographic boundary files, 2020 and 2022. https://www2.census.gov/geo/tiger/GENZ2020/shp/ and https://www2.census.gov/geo/tiger/GENZ2022/shp/
- Positivity of a first round of mailed FIT. https://doi.org/10.1016/j.pmedr.2023.102211

Version 1.0, December 25, 2026.
