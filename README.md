# Kidney function after treatment of primary aldosteronism – extraction data and analysis code (version 3.1)

Data and code supporting the systematic review and meta-analysis "Kidney Function After Targeted Treatment of Primary Aldosteronism: Hyperfiltration Unmasking, Kidney Outcomes and Aldosterone Synthase Inhibition" (under review). PROSPERO CRD420261579920.

Authors: Tobias Carling, Fabio R. Faucz, Constantine A. Stratakis, Fady Hannah-Shmouni.

## Files
- `data/extraction.csv` – extracted data with the source location of every value
- `data/cohort_map.csv` – one-report-per-cohort map
- `data/screening_log.csv` – 3,260 records with screening decision and reason
- `data/results.json` – all pooled estimates
- `data/grade_sof.csv` – GRADE summary of findings
- `data/rob_robins_i.csv` – ROBINS-I risk-of-bias judgements
- `data/prisma_counts.json` – PRISMA 2020 flow counts
- `code/pa-kidney-sr_code_v3.1.zip` – Python search, screening, analysis, figure and audit code, with the extraction input (`extraction/extraction_input.py`) and full-text availability index needed to re-run the analysis

To reproduce `results.json`: unzip the code archive and run `python3 code/run_analysis.py` from its root (Python 3.12, numpy 2.5, scipy); figures: `python3 code/08_figures.py`.

## Changes in version 3.1 (December 2026)
- Update search on 2 December 2026 (PubMed, Europe PMC and ClinicalTrials.gov; `code/16_search_rerun_2026-12-02.py`): 7 records, 4 duplicates, 3 screened and assessed in full text; 2 excluded, 1 included (Hishida 2026, Eur J Endocrinol, doi 10.1093/ejendo/lvag236; narrative synthesis). Embase, Web of Science, CENTRAL and WHO ICTRP were not re-run.
- New descriptive results key `hyperK_MRA_AE_or_coded_descriptive`: hyperkalaemia with MRAs 0–6.8% across six studies (Hishida 2026 coded hyperkalaemia within 1 year: 28/542, 22/354, 22/358, 18/263 by post-MRA renin group; groups overlap and are not summed).
- PRISMA counts updated (`prisma_counts.json`: 3260 screened, 149 sought, 143 assessed, 53 excluded, 91 included); screening log, cohort map and ROBINS-I table each gain the new records; PRISMA figure updated.
- No pooled estimate, GRADE rating, or figure 2–4 value changed; re-running reproduces every version 3 result exactly (78 of 79 results keys unchanged; one new key).

## Changes in version 3 (December 2026)
- No change to searches, eligibility, extraction data, or any prespecified analysis; re-running reproduces every version 2.1 result exactly.
- Added a post hoc sensitivity analysis (results key `long_MRA_posthoc_excl_Sconfienza2026`): long-term MRA pool without Sconfienza 2026 (median follow-up 12 months, IQR 4–29): −10.3 (−12.8 to −7.9) mL/min per 1.73 m², k=7.
- Added descriptive (not pooled) data on persistence of post-adrenalectomy hyperkalaemia (`hyperK_ADX_persistence_descriptive`, 25/623) and hyperkalaemia reported as an adverse event with MRAs (`hyperK_MRA_AE_descriptive`, 0–3.8%).
- Figure 4 labels corrected ("Unmasked CKD"); PRISMA figure text wrapping fixed; GRADE outcome label "Incident CKD" renamed "Unmasked CKD" (no rating changed).
- Added the extraction input and availability index to the code archive so the analysis can be re-run directly.

No individual participant data were used.

## Licence
Data: CC BY 4.0. Code: MIT.
