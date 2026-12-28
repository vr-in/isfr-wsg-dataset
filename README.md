# ISFR Wood Specific Gravity (WSG) Reference Dataset

A cleaned, standardized, machine-readable CSV of **879 Wood Specific Gravity (WSG)** records derived from the **India State of Forest Report (ISFR / Forest Survey of India)**, curated to support accessible, transparent carbon forestry MRV across South Asia (India, Nepal, Bhutan).

## Why This Dataset Exists
Official forestry reports often publish wood density values inside PDFs or inconsistent tables with mixed formatting (en-dashes, ranges, and botanical authorities). This repository provides a ready-to-use UTF-8 CSV for developers, NGOs, and researchers building open-source biomass and carbon accounting tools.

## Files Included
* `WSG_ISFR.csv` — 879 cleaned records with standardized botanical binomials and numeric WSG values.

## Column Overview
| Column | Description |
| :--- | :--- |
| `Species` | Original species name (with botanical authorities) preserved for audit provenance |
| `binomial` | Standardized *Genus species* lookup key |
| `WSG` (higher value) | Standardized numeric wood specific gravity (g/cm³) |
| `Mature or Juvenile` | Wood sample maturity metadata (where reported) |
| `Forest groups` | Associated forest group classification |
| `Sources` | Original upstream citation recorded in ISFR |

## How It Is Used in SylvaMRV
In the **SylvaMRV** reference hierarchy, `ISFR_INDIA` is given priority **200** (highest regional priority for South Asia), falling back to global datasets such as GWDD v.2 when a species is not present locally.

## Upcoming Additions
* Structured **ISFR Volumetric Equations** (`equation_form`, `dbh_unit`, `coeff_a/b/c`, `region`)

## License & Citation
This curated dataset compilation is shared under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**. Please attribute both this repository and the original upstream source.

### How to Cite
> VR International LLP / SylvaMRV. (2026). *ISFR Wood Specific Gravity (WSG) Reference Dataset (v1.0.0)*. GitHub. https://github.com/vr-international/isfr-wsg-dataset
DOI: 10.5281/zenodo.25726095
### Upstream Source Attribution
* **Forest Survey of India (FSI):** India State of Forest Report (ISFR).
