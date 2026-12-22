# Data Directory

The repository is designed as a **reproducible analysis package**, not a complete mirror of all original raw data downloads. Large raw source files are intentionally excluded from Git version control and repository archives to keep the project portable and manageable. Therefore, the `data/` directory is deliberately partial.

## Files Included in the Repository

The following files are included in the data package:

- `clinical.tsv`: Clinical source records used for patient-level clinical processing.
- `tcga_brca_clinical_core_aligned.csv`: Aligned clinical data derived from the source records.
- `tcga_brca_survival_final.csv`: Processed survival data used in the analysis.
- `../processed/phase1_patient_level.csv`: Derived patient-level multimodal dataset used as input for Phases 2 and 3. It contains clinical variables and the selected RNA-seq feature, `A1BG_RNA`.

## Required Source Datasets

The following original source files are required for a complete reconstruction of the raw-data processing pipeline:

- `clinical.tsv`
- `follow_up.tsv`
- `multiomics.csv`
- `tcga_brca_clinical_core_aligned.csv`
- `tcga_brca_survival_final.csv`

Place the required files in this directory (`data/`) before running the corresponding raw-data processing steps.

## Intentionally Omitted Large Source Files

- `multiomics.csv`: The original large molecular expression matrix is excluded from the repository because of its size.
- Other large raw downloads may also be excluded from Git and repository archives.

The absence of `multiomics.csv` is intentional and must not be interpreted as evidence that the project used clinical data alone. The included patient-level snapshot preserves the selected molecular feature, `A1BG_RNA`, extracted from the original RNA-seq data.

## Reproducibility Boundary

The availability of the required data depends on the analysis phase:

- **Phase 2 and Phase 3:** Can be executed using `../processed/phase1_patient_level.csv`. The original `multiomics.csv` file is not required for these downstream analyses.
- **Full Phase 1 reconstruction:** Requires restoring the original `multiomics.csv` file, together with the necessary clinical and follow-up source files. The molecular matrix must contain the selected feature (`A1BG_RNA`) and the corresponding TCGA identifiers.
- **Complete raw-data reproducibility:** Requires access to the exact source files and versions used to construct the patient-level dataset.

The Phase 1 notebook identifies the appropriate molecular identifier column by checking actual TCGA barcode matches and reads only the required identifier and selected feature columns to reduce memory usage.

## Data Sources

The project uses TCGA-BRCA data obtained through the Genomic Data Commons (GDC) Data Portal and cBioPortal.

The Kaggle dataset used as a source mirror is available at:

https://www.kaggle.com/datasets/habibaelkerabysqu/tcga-brca-multiomics/data

Before final submission, record the exact source URL, dataset release/version, and download date for each original dataset used.

## Version Control

Raw and heavy data files are intentionally excluded from Git version control through `.gitignore`.

Do not commit large raw molecular matrices or other excluded source files. The repository should retain the notebooks, scripts, documentation, and compact derived datasets necessary to understand and reproduce the downstream analyses.