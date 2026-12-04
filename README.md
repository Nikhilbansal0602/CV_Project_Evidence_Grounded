# Evidence-Grounded Chest X-Ray Report Generation

Research notebooks for training and running chest X-ray report generation models, with candidate sentence-to-region associations for inspecting generated findings. The workflows use Kaggle, IU X-Ray data, and a MediVLM-based implementation.

## Repository contents

| Notebook | Purpose |
| --- | --- |
| [grounded-test-report-generation.ipynb](grounded-test-report-generation.ipynb) | Training workflow: prepare IU data, provide or train a medical detector, train a text refiner and report model, then generate and evaluate reports. Requires a separate implementation archive. |
| [new-version.ipynb](new-version.ipynb) | Resume the proposed evidence-gated model from the saved Version 3 experiment. Includes selective checkpoint recovery, evaluation, training curves, and an evidence gallery. Embeds its compatible implementation. |
| [report-generation.ipynb](report-generation.ipynb) | Inference-only workflow for generating a report from new chest X-ray images using a compatible proposed-model checkpoint. Embeds its compatible implementation; no retraining is required. |

## Getting started

1. Download the notebook for your task and import it into Kaggle.
2. Enable a GPU accelerator and Internet access for package and pretrained-model downloads.
3. Attach the inputs described below, then edit the first settings cell to match your own Kaggle input paths. Several paths refer to the original author's datasets and must be adjusted for another account.
4. Run the notebook's sections in order. Each notebook installs its runtime and checks the inputs it needs.
5. Preserve the generated outputs before ending the session. Temporary environments and feature caches under `/tmp` must be rebuilt in a later session.

### Generate a report from an image

Use `report-generation.ipynb`. Attach your chest X-ray image dataset and the compatible proposed-model `best.pt` from the completed 40-epoch experiment. Configure `IMAGE_PATHS` and, if automatic discovery cannot identify the checkpoint, `CHECKPOINT_INPUT`. Two views must belong to the same study.

The notebook validates the checkpoint, runs image-only inference, and prepares a downloadable archive containing `report.txt`, raw predictions and associations, a portable review page, and candidate-gallery images. The archive excludes the model checkpoint. Separate training datasets are not needed for this workflow.

### Resume the proposed model

Use `new-version.ipynb` with the saved `version3data` experiment and IU X-Ray inputs. Update the recovery source path, keep `RECOVERY_DIR` empty, and run the selective recovery section. This notebook targets the original interrupted run: it keeps the completed baseline read-only and resumes only the proposed model from its saved state.

Keep the original configuration, split, batch settings, source snapshot, and GPU layout required by its integrity checks. Do not use this recovery notebook as a generic fresh-training recipe.

### Run the training workflow

Use `grounded-test-report-generation.ipynb`. Attach `MediVLM_Implementation.zip` (or the corresponding expanded source) and IU X-Ray reports, projections, and images. Provide a compatible trained detector or the detector-training annotations and images required by the active cells. The notebook includes ChestX-Det-specific paths as well as earlier MS-CXR guidance; review these settings against the inputs you actually have.

The workflow prepares manifests, sets up the detector and ClinicalBERT/BioT5 refiner, trains the report model, and runs generation and evaluation. This notebook's separate implementation archive is not included in this repository.

## Model and evaluation notes

The proposed recovery notebook describes an evidence gate over region features, a GPT-2 report decoder, weak sentence-region alignment, and an auxiliary concept head. It compares the proposed model with a baseline using saved experiment outputs. Detector and refiner components are frozen during main report-model training.

The IU CSV workflow uses a seeded 70/10/20 study split, with patient grouping when identifiers are available. It does not claim to reproduce an unpublished paper split. Validation selects checkpoints; test reference reports are used for evaluation rather than image-only generation.

## Required external assets

The three notebooks are included here. Model checkpoints, training datasets, the initial notebook's separate source archive, and generated run artifacts are not separate repository files. Use compatible checkpoints and obtain dataset access through the relevant providers. The notebooks contain setup instructions for their dependencies.

## Limitations

This is a research project, not a clinical diagnostic tool. Generated reports can be inaccurate. Candidate region links, detector scores, similarities, and gates do not establish verified clinical evidence. Weak concept F1 and link coverage are not substitutes for validated clinical accuracy or localization measurements.

The inference notebook explicitly notes an earlier zero weak finding-F1 issue; inference alone does not resolve it. The notebooks have not been rerun as part of this repository cleanup, and this README does not claim new training or evaluation results.
