# Follow-Through Planner

The Follow-Through Planner shows, for every county and census tract of the 50 states and the District of Columbia, the positive stool tests expected if colorectal cancer screening reached 80%, beside the colonoscopists and established liver stiffness measurement (LSM) practices within 25 miles. It covers 83,282 census tracts in 3,143 counties. Version 1.0, built December 18, 2026.

The planner is a static site. `index.html` reads the files below with `fetch` by relative path and draws its maps itself, with no external script, stylesheet or font, and no cookies. To run it locally, serve this folder with any static web server, for example `python3 -m http.server 8000`, and open http://localhost:8000.

Every view has its own address, kept in query parameters:

| Address | View |
|---|---|
| `./` | United States |
| `?state=OH` | A state, by postal abbreviation |
| `?county=39049` | A county, by five-digit FIPS code |
| `?view=about` | About and methods |
| `&map=lsm` | Map coloring: `per-colonoscopist`, `lsm`, `burden-share`, `supply`, `tract-group` or `screening` |

## Files

- `data/counties.json`: one record per county (3,143).
- `data/tracts_XX.json`: one record per census tract, one file per state (51 files), where XX is the postal abbreviation; the largest is `data/tracts_CA.json`.
- `data/summary.json`: the national numbers of the first view.
- `geo/counties.json` and `geo/tracts_XX.json`: map boundaries as TopoJSON, from the Census Bureau cartographic boundary files (2022 counties; 2020 census tracts, with the 2022 tracts in Connecticut, whose county equivalents are planning regions). Each file is projected with a composite Albers equal-area projection for the United States, simplified, and keyed by FIPS code (counties) or GEOID (tracts).

Each data file is one JSON array with one record per line.

## County records

| Key | Meaning |
|---|---|
| c | County FIPS code (five digits) |
| st | State postal abbreviation |
| n | County name |
| u | NCHS 2023 urban-rural class: 1 large central metropolitan, 2 large fringe metropolitan, 3 medium metropolitan, 4 small metropolitan, 5 micropolitan, 6 noncore |
| t | Census tracts in the planner |
| p | Residents of those tracts (ACS 2020 to 2024) |
| a | Adults aged 45 to 74 years in those tracts |
| hs | Share of residents in high-burden tracts, percent, rounded down to one decimal |
| hg | Group of that share: 1 under 25% (lowest-burden counties), 2 25% to 49%, 3 50% to 74%, 4 75% or more (highest-burden counties); high-burden counties are groups 3 and 4 |
| ad | Gastroenterologist supply: 1 absent or declining (workforce-constrained counties), 0 stable or growing |
| s | Adults aged 45 to 74 years to screen to reach 80% |
| e | Expected positive tests |
| f25 | Expected follow-up colonoscopies within 25 miles |
| c25 | Medicare colonoscopists within 25 miles |
| l25 | Established LSM practices within 25 miles |
| ld | Expected follow-up colonoscopies per colonoscopist within 25 miles (null with no colonoscopist within 25 miles) |
| mc | Miles to the nearest county with a Medicare colonoscopist (0 when the county has one) |
| ml | Miles to the nearest county with an established LSM practice (0 when the county has one) |
| x | Expected positive tests in census tracts of the county that have a screening estimate but no readiness value; counted in f25 but not listed among the tracts (null when 0.5 or fewer) |

## Tract records

| Key | Meaning |
|---|---|
| g | Census tract GEOID (2020 tracts, eleven digits) |
| c | County FIPS code |
| p | Residents |
| a | Adults aged 45 to 74 years |
| nu | Adults aged 45 to 75 years not up to date with colorectal cancer screening, percent |
| b | Burden index |
| hb | High-burden tract: 1 when the burden index is above the national mean |
| lr | High liver risk: 1 or 0 (null in Kentucky and Pennsylvania) |
| r | Digital readiness group: "lower" or "higher" for the high-burden tracts of workforce-constrained counties, null for every other tract |
| s | Adults aged 45 to 74 years to screen to reach 80% |
| e | Expected positive tests |

## Summary record

| Key | Meaning |
|---|---|
| built | Build date |
| lower.positives | Expected positive tests in lower-readiness tracts, rounded to hundreds; lower.range gives the range across program inputs (positivity 5.0% to 14.6%) |
| lower.no_colonoscopist_tracts, lower.no_colonoscopist_positives, lower.no_colonoscopist_share | Lower-readiness tracts with no Medicare colonoscopist within 25 miles, their expected positive tests, and the share of the total in percent |
| per_colonoscopist.noncore, per_colonoscopist.large_central | Median, first quartile and third quartile of expected follow-up colonoscopies per colonoscopist within 25 miles over lower-readiness tracts, weighted by adults aged 45 to 74 years, in noncore and in large central metropolitan counties |
| liver | Residents, in millions, of tracts with both high burden and high liver risk, and the percentages of them with no established LSM practice and with no Medicare colonoscopist within 25 miles |
| unlisted_counties | Counties on the map without planner data, because none of their census tracts has both a burden index and a readiness value (FIPS code, name, state) |

## Definitions

- Burden index: the average of the z scores of five PLACES 2025 tract measures, namely adults aged 45 to 75 years not up to date with colorectal cancer screening, obesity, diagnosed diabetes, current smoking, and no leisure-time physical activity. High-burden tracts have an index above the national mean, and low-burden tracts an index at or below it. In Kentucky and Pennsylvania, PLACES 2025 reports only the screening measure, so the index there rests on screening alone.
- High-burden and low-burden counties: counties with at least half of residents in high-burden tracts are high-burden counties, and all others are low-burden counties.
- Gastroenterologist supply: counties with no nonfederal gastroenterologist in 2024, or a declining number of gastroenterologists per 100,000 residents from 2010 to 2024 (Area Health Resources Files), have absent or declining supply (workforce-constrained counties); all other counties have stable or growing supply. Gastroenterologist counts are not included.
- Lower-readiness and higher-readiness tracts: the high-burden tracts of workforce-constrained counties, split at the national median of a digital readiness index of six American Community Survey shares (households without an internet subscription or a computer, and residents in poverty, with a disability, aged 65 years or older, or without a high school diploma). Tracts above the median have lower readiness.
- High liver risk: an average diabetes and obesity z score above 0.
- Adults to screen to reach 80%: adults aged 45 to 74 years times the gap between the share up to date with screening and 80%, the target of a national campaign; tracts at or above 80% add none.
- Expected positive tests: adults to screen times 7.4%, the share of positive results in a first round of mailed fecal immunochemical tests. Each positive test calls for a follow-up colonoscopy. Counts are one-time totals for one round in which every adult to screen completes the test, not yearly volumes.
- Within 25 miles: in the county, or in a county whose 2024 Census Gazetteer internal point lies within 25 miles of the county's internal point, so every tract of a county shares the county's capacity.
- Expected follow-up colonoscopies within 25 miles: the expected positive tests of every tract with a PLACES screening estimate in the counties within 25 miles, including the few tracts without a readiness value, which the tract files leave out.
- Medicare colonoscopists: clinicians of any specialty with a reported 2024 Medicare fee-for-service service for any of eight colonoscopy codes (45378, 45380, 45381, 45384, 45385, 45388, G0105, G0121).
- Established LSM practices: clinicians with a reported 2024 Medicare fee-for-service service for transient elastography (91200), ultrasound elastography (76981), or magnetic resonance elastography (76391). Ultrasound elastography can also be billed for organs other than the liver, so this count can only overstate LSM capacity.
- Reported services: the Centers for Medicare & Medicaid Services withholds rows with fewer than 11 beneficiaries per clinician, code, and site from its public file (suppression). Because of this, and because the file leaves out Medicare Advantage and other payers, clinician counts are lower bounds of capacity.

## Sources

- Centers for Disease Control and Prevention. PLACES: local data for better health, census tract data, 2025 release. https://data.cdc.gov/d/cwsq-ngmh
- US Census Bureau. American Community Survey 2020 to 2024 5-year estimates. https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/
- Centers for Medicare & Medicaid Services. Medicare Physician & Other Practitioners, by Provider and Service, 2024. https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service
- Health Resources and Services Administration. Area Health Resources Files, 2010 to 2024. https://data.hrsa.gov/topics/health-workforce/ahrf
- National Center for Health Statistics. 2023 NCHS urban-rural classification scheme for counties. https://www.cdc.gov/nchs/data-analysis-tools/urban-rural.html
- US Census Bureau. 2024 Gazetteer files. https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/
- US Census Bureau. Cartographic boundary files, 2020 and 2022. https://www2.census.gov/geo/tiger/GENZ2020/shp/ and https://www2.census.gov/geo/tiger/GENZ2022/shp/
- Positivity of a first round of mailed fecal immunochemical tests in health centers. https://doi.org/10.1016/j.pmedr.2023.102211

## Citation

Follow-Through Planner, version 1.0. Built December 18, 2026. Address of this site. Accessed on the date of use.

All values are area-level estimates.
