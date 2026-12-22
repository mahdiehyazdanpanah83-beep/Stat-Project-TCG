# Phase 2 Report

## Report Status

`phase2_report.pdf` is the current Phase 2 report generated from the executed `notebooks/phase2.ipynb`.

The notebook was run successfully from top to bottom using `processed/phase1_patient_level.csv`.

The Phase 2 report must be regenerated from the revised notebook outputs to ensure that all reported numerical results, tables, figures, and statistical interpretations are consistent with the latest analysis.

## Analysis Cohort

The stage/expression complete-case cohort consists of **911 unique patients**, distributed as follows:

- Early stage (I/II): 690 patients.
- Advanced stage (III/IV): 221 patients.

The high-expression event is defined strictly as an expression value **above the median** calculated within this complete-case cohort.

The binomial parameter is estimated from the same complete-case cohort and is calculated from the observed data rather than being hard-coded.

## Statistical Analysis and Reporting Requirements

The revised report should follow these conventions:

- Use a single contingency table as the common basis for calculating all event probabilities, applying Bayes' identity, and evaluating association measures.
- Clearly define the events and conditional probabilities used in the analysis.
- Verify the consistency of marginal, joint, and conditional probabilities.
- Present the Binomial section explicitly as an **IID Bernoulli model-based simulation**, not as a random partition or resampling of a single shuffled finite cohort.
- Interpret normality assessments with attention to the assumptions, scope, and limitations of the tests and graphical diagnostics.
- Interpret bivariate statistical results in the context of their underlying assumptions and limitations.
- Distinguish statistical association from causation.
- Ensure that all numerical results and interpretations agree with the revised notebook outputs.

## Data Availability and Reproducibility

The original `multiomics.csv` molecular expression matrix is intentionally omitted from the repository archive because of its large size.

Phase 2 uses the compact patient-level multimodal snapshot:

`processed/phase1_patient_level.csv`

This dataset preserves the selected RNA-seq feature and the required clinical variables. Consequently, **Phase 2 does not require the original raw `multiomics.csv` matrix** and can be reproduced using the included patient-level snapshot.

The reported cohort size and numerical results refer to the dataset used in the successful notebook execution. They should be reverified whenever the underlying patient-level dataset or analysis code changes.