# Predicting camptothecin sensitivity from baseline gene expression

BIOL 5340 group project by Ghada Abdo, Basma Ahmed, and Sukanya Samaddar.

We compare cancer-type-only ridge regression with ridge regression using cancer type and baseline gene expression. The primary outcome is camptothecin viability AUC on 116 held-out cancer cell lines. The project also explores training-set expression structure and cancer-type-adjusted gene associations.

## Repository contents

- `Camptothecin_Response_Project_Team_Integrated.ipynb` contains the analysis and saved outputs.
- `README.md` describes the inputs and how to run the notebook.
- `ai_usage.md` documents AI assistance, verification and responsible use.
- `reproducibility.json` records software versions, model settings, seeds and source-file hashes from the verification run.
- `training_ids.csv` and `split_ids.csv` record the shared partition.
- `results/` contains selected outputs from the verification run.
- `environment.yml` specifies the analysis package versions for local setup.

## Run in Colab

1. Open the integrated notebook in Google Colab and start a Python runtime.
2. Run the first input cell. If prompted, upload the team’s `Camptothecin_ML_Data_Complete.zip`. The notebook expects a matched `camptothecin_response.csv` and `ccle_expression_rpkm.csv.xz` inside that archive. If those files already exist in the runtime directory, it reads them directly.
3. Run the remaining cells in order. The notebook installs umap-learn and uses pandas, NumPy, SciPy, scikit-learn, statsmodels, seaborn, Matplotlib, and Plotly. See reproducibility.json for the versions used in the verification run.
4. Find the compact output archive `camptothecin_results.zip` in Colab’s Files panel. It includes the duplicate-symbol audit, figures, model comparisons, and gene-association results. Compare the regenerated split and primary metrics with the saved outputs. Small numerical differences can occur across software environments.

## Data provenance

- [CCLE Broad 2019 expression](https://www.cbioportal.org/study/summary?id=ccle_broad_2019), RNA-seq expression in RPKM.
- [GDSC2 fitted dose response, Release 8.5](https://cog.sanger.ac.uk/cancerrxgene/GDSC_release8.5/GDSC2_fitted_dose_response_27Oct23.xlsx), camptothecin records.

The team’s pre-matched input archive is supplied separately. The public source links identify the upstream data releases. The notebook checks matched cell-line IDs and records input checksums in reproducibility.json. The raw files and large cleaned expression matrix are distributed separately from these repository materials.

## Main verification targets

- 579 matched cell lines, 463 training lines and 116 held-out test lines.
- Held-out MAE of 0.0770 for type-only ridge and 0.0696 for expression ridge.
- Paired reduction of 0.0074 with 95% bootstrap interval 0.0002–0.0149.
