# Stat-Project-TCG — TCGA-BRCA (Path B)

Reproducible statistics project using patient-level clinical data and one prespecified molecular feature, `A1BG_RNA`, from RNA-seq data. The analysis unit is one unique patient. The project implements three phases of statistical analysis using the TCGA-BRCA cohort.

## Setup

1. Clone the repository.
2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv

   # Windows
   .venv\Scripts\activate

   # macOS/Linux
   source .venv/bin/activate

   pip install -r requirements.txt
   ```

3. Place the required source data files in `data/` as described in [`data/README.md`](data/README.md).
4. Launch Jupyter from the repository root:

   ```bash
   jupyter notebook
   ```

5. Run the notebooks in the following order, restarting the kernel when necessary:

   - `notebooks/phase1.ipynb`
   - `notebooks/phase2.ipynb`
   - `notebooks/phase3.ipynb`

## Repository Workflow

- **Phase 1 — Data preparation and patient-level integration:** Processes clinical and molecular data, maps TCGA sample/case barcodes to unique patient identifiers, aggregates repeated records and molecular samples, and constructs the patient-level dataset.
- **Phase 2 — Statistical analysis:** Performs the prescribed statistical analyses, including an IID Bernoulli model-based simulation.
- **Phase 3 — Further statistical analysis:** Uses the prepared patient-level dataset to perform additional statistical analyses and generate the corresponding tables and figures.

Phase 1 produces the patient-level dataset at:

`processed/phase1_patient_level.csv`

Phases 2 and 3 use this dataset as their input.

Exported tables are saved under `reports/phase2/` and `reports/phase3/`, while figures are saved under `figures/phase1/`, `figures/phase2/`, and the corresponding Phase 3 figure directory.

## Data Availability and Intentional Limitation

The repository's `data/` directory is intentionally partial because the original molecular expression matrix, `multiomics.csv`, is very large and excluded from Git.

The available data package contains the clinical source data and aligned clinical derivatives. A compact patient-level dataset, `processed/phase1_patient_level.csv`, is also included to preserve the selected RNA-seq feature and support the execution of Phases 2 and 3 without requiring the full molecular matrix.

**Important reproducibility distinction:**

- Phases 2 and 3 can use the available patient-level snapshot.
- Full execution of Phase 1, including raw molecular extraction and the molecular-to-clinical join, requires restoring the original `data/multiomics.csv`.
- The availability of the patient-level snapshot does not imply that the complete raw-data processing pipeline can be independently reproduced from the repository alone.

Refer to [`data/README.md`](data/README.md) for data requirements and details.

## Reproducibility and Data Processing Notes

- All file paths are repository-relative; no machine-specific absolute paths (such as `E:\...`) are used.
- The analysis uses one prespecified molecular feature, `A1BG_RNA`, consistently across all phases.
- Phase 1 identifies the molecular identifier column by counting actual TCGA barcode matches rather than relying on column names containing `id`.
- If no candidate identifier column contains valid TCGA barcodes, the notebook stops and displays sample values from candidate columns for troubleshooting.
- TCGA sample and case barcodes are mapped to the 12-character patient barcode.
- Repeated clinical records and molecular samples are explicitly aggregated at the patient level before statistical inference.
- Phase 2's binomial exercise uses an IID Bernoulli model-based simulation rather than partitioning a single shuffled finite cohort.
- Bootstrap resampling is performed at the patient level.
- Intermediate patient-level outputs are stored in `processed/`, which is excluded from Git where appropriate.

## Statistical Conventions

- **Unit of analysis:** One row represents one unique patient.
- **Molecular feature:** `A1BG_RNA`, selected in advance from RNA-seq data.
- **Stage classification:** Early (Stages I/II) and Advanced (Stages III/IV).
- **Missing stage values:** Blank values and explicit placeholders (e.g., `--`, `-`, `Unknown`, `Not Reported`) are treated as missing.
- **Stage conflicts:** A patient receives a binary stage classification only if all valid recorded stages agree on the Early/Advanced group. If valid records span both groups, `stage_group` remains missing, and the conflict is documented in `processed/phase1_stage_conflicts.csv`. No arbitrary majority-vote resolution is applied.
- **Statistical interpretation:** TCGA-BRCA is an observational and selected cohort, not a simple random sample from the general population. Consequently, population-level generalizations should account for potential selection bias and limitations in external validity.

## Validation and Execution Requirements

Run all notebooks from top to bottom after restarting the kernel.

The notebooks include explicit checks to prevent downstream analysis from proceeding when required upstream variables or datasets are missing.

In particular:

- The molecular-to-clinical patient join must produce a non-zero cohort.
- The molecular identifier mapping must be verified before proceeding to Phase 2.
- Descriptive-statistics and join cells raise explicit errors when required upstream variables are unavailable.
- Phases 2 and 3 require the patient-level dataset generated by Phase 1 or the provided snapshot.

## Final Submission Requirements

Before final submission:

1. Verify that the source data correspond to the intended TCGA-BRCA release.
2. Record the exact source URL, release/version, and download date.
3. Regenerate or verify numerical outputs using the available patient-level data or the complete raw data, as appropriate.
4. Ensure that all numerical claims in the final report agree with the regenerated notebook outputs.
5. Clearly distinguish results obtained from the provided patient-level snapshot from results obtained by rerunning the complete raw molecular extraction pipeline.