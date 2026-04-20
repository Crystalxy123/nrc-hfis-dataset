# NRC HFIS Structured Dataset (1998–2010)

A structured, machine-readable dataset of human factors (HF) events at U.S. commercial nuclear power plants, parsed from the NRC Human Factors Information System (HFIS) annual PDF reports.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Overview

| Attribute | Value |
|-----------|-------|
| Plants (units) | 104 (69 PWR, 35 BWR) |
| Years | 1998–2010 |
| Source PDFs | 1,339 |
| Total records | 58,935 |
| HF categories | 14 |
| HF subcategories | 99 |
| Report types | IR, ER, LER |

---

## Repository Structure

```
├── hfis_dataset.csv          # Full structured dataset (58,935 records)
├── hfis_dataset.xlsx         # Same data in Excel format
├── stats_summary.xlsx        # Summary statistics by plant/year/category
├── parse_errors.log          # Parsing quality log (46 warnings, 0 failures)
├── figures/
│   ├── fig1_annual_records.png      # Annual HF event counts, 1998–2010
│   ├── fig2_hf_category.png         # Records by HF category
│   ├── fig3_top15_subcategory.png   # Top 15 subcategories
│   ├── fig4_pwr_bwr_trend.png       # PWR vs. BWR annual trend
│   ├── fig5_report_type.png         # Distribution by report type
│   └── fig6_top20_plants.png        # Top 20 plants by record count
└── code/
    ├── parse_hfis.py                # PDF parsing pipeline
    ├── postprocess.py               # Post-processing & normalization
    ├── label_with_attribution.py    # Department/work-type attribution
    └── analysis.py                  # Descriptive analysis & figures
```

---

## Dataset Schema

Each row represents one HF event record with 18 fields:

| Field | Description |
|-------|-------------|
| `plant` | Plant unit name |
| `reactor_type` | PWR or BWR |
| `docket` | NRC docket number (e.g., `50-313`) |
| `year` | Report year (1998–2010) |
| `hf_category` | Top-level HF category (14 categories) |
| `hf_code` | Numeric subcategory code |
| `hf_desc_full` | Full subcategory description (restored from NRC mapping) |
| `hf_desc` | Original truncated description from PDF |
| `dept_code` | Responsible department code |
| `dept_desc` | Responsible department description |
| `work_type_code` | Work type code |
| `work_type_desc` | Work type description |
| `report_type` | Report type: IR, ER, or LER |
| `report_id` | Associated NRC report ID |
| `category_count` | Event count for this record |
| `category_pct` | Percentage of plant's total HF events |
| `total_hits` | Plant total HF events that year |
| `national_avg_2x` | Flag: exceeds 2× national average |

---

## HF Category Taxonomy

The 14 top-level categories follow the NRC HFIS taxonomy:

1. Work Factors
2. Management and Supervision
3. Corrective Action Program
4. Communications
5. Human-System Interface and Environment
6. Training
7. Procedures
8. Work Control
9. Individual Performance
10. Organizational Factors
11. Equipment
12. Oversight
13. Work Planning
14. Other

---

## Key Findings

- **Work Factors** is the dominant category (1.19M total event count across all years).
- **Awareness or attention LTA** is the most frequent subcategory (326K occurrences).
- Record counts peaked in **1998** and declined through the mid-2000s before stabilizing.
- PWR plants account for **63.8%** of records, proportional to their share of operating units.

---

## Data Quality

Of 1,339 PDFs processed:
- **1,293 (96.6%)** parsed with exact record count match
- **46 (3.4%)** produced warnings (partial extraction, primarily year-2000 reports)
- **0** complete failures

See `parse_errors.log` for details on affected files.

---

## Reproducing the Dataset

Requirements: Python 3.8+, `pdfplumber`, `pdfminer.six`, `pandas`, `openpyxl`

```bash
pip install pdfplumber pdfminer.six pandas openpyxl matplotlib
```

Run in order:
```bash
python code/parse_hfis.py        # Parse PDFs → raw CSV
python code/postprocess.py       # Clean & normalize
python code/label_with_attribution.py  # Add attribution fields
python code/analysis.py          # Generate figures
```

Source PDFs are available from the [NRC HFIS website](https://www.nrc.gov/reading-rm/doc-collections/nuregs/staff/sr1624/).

---

## Citation

If you use this dataset, please cite:

<!-- > [Author]. *A Structured Dataset of Human Factors Events at U.S. Nuclear Power Plants: NRC HFIS 1998–2010*. [Conference/Journal], [Year]. DOI: [to be assigned] -->

---

## License

Dataset and code are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material for any purpose, provided appropriate credit is given.

---

## Contact

Xingyu Xiao— [xxy23@mails.tsinghua.edu.cn]
