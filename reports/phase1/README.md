# Phase 1 Report Status

## Report Status and Required Revision

The legacy Phase 1 PDF included in the repository archive contains internally inconsistent cohort counts and stage-group totals. Therefore, it should not be treated as the authoritative numerical report.

The previous PDF must be regenerated after executing the revised `notebooks/phase1.ipynb` from top to bottom.

**Do not carry forward numerical claims from the legacy report without independently verifying them against the revised notebook outputs.**

## Current Patient-Level Dataset

The current patient-level snapshot contains **936 unique patients**, distributed as follows:

- Early stage (I/II): 690 patients.
- Advanced stage (III/IV): 221 patients.
- No usable binary stage group: 25 patients.

These categories account for all 936 patients.

## Raw Clinical Data

The available raw clinical source contains:

- 5,506 clinical records.
- 1,084 unique clinical patient identifiers.

Repeated clinical records are explicitly aggregated at the patient level during data processing.

## Molecular Data Availability

The original molecular expression matrix, `multiomics.csv`, is absent from the repository archive because of its large size.

Consequently, the original molecular-to-clinical patient join cannot be independently reconstructed from the archived source data alone.

The revised Phase 1 workflow uses explicit patient-level aggregation and the prespecified RNA-seq feature, `A1BG_RNA`.

The available patient-level snapshot preserves the selected molecular feature and supports downstream analyses, but its availability does not establish that the complete raw molecular extraction and joining pipeline can be rerun.

## Required Verification Before Finalizing the Report

After executing the revised Phase 1 notebook, verify every reported numerical result against the newly generated outputs, particularly:

- Total number of raw clinical records.
- Number of unique clinical patient identifiers.
- Number of unique patients in the final patient-level dataset.
- Clinical and molecular patient overlap.
- Number of patients retained and excluded at each processing step.
- Early, Advanced, and missing stage-group counts.
- Missingness counts and percentages for all analyzed variables.
- Age range and descriptive statistics.
- Outlier counts and the criteria used to identify outliers.
- Patient-level aggregation and molecular feature extraction results.

All tables, figures, percentages, and numerical statements in the regenerated PDF must agree with the revised notebook outputs.

## Cohort Consistency

The current patient-level snapshot contains 936 unique patients, whereas the Phase 2 complete-case cohort contains 911 patients (690 Early and 221 Advanced).

The difference of 25 patients corresponds to those without a usable binary stage group in the current snapshot. These patients are excluded from analyses requiring a valid stage classification.

For downstream cohort definitions and corrected numerical results, also consult the repository README and the Phase 3 report.

**The revised notebook outputs and verified patient-level dataset should be treated as the authoritative basis for the regenerated Phase 1 report, not the legacy PDF.**