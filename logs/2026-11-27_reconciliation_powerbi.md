# 2026-11-27: Reconciliation finished, README, Power BI

## Done
- Checked type-conversion of: `number_heated_rooms`, `number_habitable_rooms`, `extension_count` and `potential_energy_efficiency` all cast to INT64 with 0 failures (added to `04_type_conversion.sql`)
    - Explored as a possible explanation for extra null vs pipeline. Most likely comes from pre-sale EPC selection tie-break (see reconciliation.md, second Deliberate difference)
- Rebuilt `dim_certificate` and `fact_sales` (as tables don't pick up upstream changes like the staging/intermediate views) after the tie-break and heated-rooms changes
  - `fact_sales` counts unchanged
  - `dim_certificate`: 98,926 rows (98,925 certificates + UNKNOWN)
    - One more than yesterday because the new tie-break changed which certificate some tied sales link to
- Finished `reconciliation.md`: added column-level table (expired certificates and built form NULLs match exactly, heated rooms and floor height NULLs ±1 (within number of ties), tenure +174 ('Unknown' to NULL fix))
- Updated `staging_rules.md` 
    - heated rooms 0 → NULL
    - build year range 1500–2025 
    - "or rooms missing" in the large-floor-area exclusion
- Updated `decisions.md`
    - floor-area tie-break
    - corrected the UPRN lookup note
- README brought up to date: warehouse layers, reconciliation summary with units, design decisions 1–7, reproduction steps, "How this was built"
- Checked the public repo: no postcodes, local paths or key material
- Power BI: connected to BigQuery and loaded `fact_sales`, `dim_certificate`, `dim_date`
- Renamed the seed file to `construction_age_band_map.csv` to match the table name and dbt convention
- Power BI model (saved as .pbip with data cache gitignored)
    - Relationships: `fact_sales` → `dim_certificate` (certificate_number) and `fact_sales` → `dim_date` (deed_date → date), both many-to-one, single direction
    - `dim_date` marked as the date table (Auto date/time turned off)
    - Sort-by columns: month_name by month, day_name by ISO weekday, construction_age_band by its sort order
    - Summarize by: None for non-additive numeric columns (years, months, sort orders, build year)
    - First measures: Number of sales (`COUNTROWS`), Median price (`MEDIAN`), Median £/m² (`MEDIANX` over sales with a certificate, `RELATED` floor area, `DIVIDE`)
    - Checks: 135,557 sales; 114,424 with a certificate; Cherwell flats (category A) £3,125/m² against the dashboard's ~£3,100
- Committed the PBIP files after confirming no cached data

## Decisions
- Column-level reconciliation judged complete: remaining ±1 differences are explained by the 333 tied sales, where the pipeline chose arbitrarily
- Added a "How this was built" section noting AI assistance (tutor, reviewer, documentation drafts)
- Saved Power BI as PBIP/TMDL rather than .pbix, so the model and DAX measures are version-controlled and readable on GitHub
- Measures are kept general (e.g. no category A filter inside Median £/m²); filters are applied in visuals

## Problems and surprises
- External README review: clarified that `fact_sales` holds all 135,557 sales (114,424 with a certificate, 21,133 linked to UNKNOWN), and labelled units in the reconciliation chain.


## Learned
- Marts built as tables must be rebuilt when upstream logic changes (views update automatically)
- A tie-break is a design choice that can change results, not just a technicality
- DAX basics: `COUNTROWS`, `MEDIAN`, `MEDIANX`, `RELATED`, `DIVIDE`
- PBIP/TMDL saves a Power BI model as text files for version control

## Next
- `powerbi/notes.md` (measures and checks) and a Model view screenshot for the README
- Update README status: warehouse and Power BI model complete
- Pipeline repo history clean-up
- Optional: title-case district names in `fact_sales`