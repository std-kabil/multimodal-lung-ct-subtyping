# CM-DAC: Multimodal Lung Cancer Subtyping from CT

PyTorch experiments comparing 3D CT baselines with clinical and multimodal fusion models for three histological subtypes. The implementation is inspired by *Clinical Prior Guided Cross-Modal Hierarchical Fusion for Histological Subtyping of Lung Cancer in CT Scans* (CM-DAC); it is not a clinical decision system.

## Models

- `resnet3d`: CT-only baseline
- `clinical_mlp`: clinical-feature baseline
- `simple_fusion`: concatenated CT and clinical embeddings
- `cmhf`: clinical-guided cross-modal fusion
- `contrastive`: CMHF with text-label prototype alignment

## Setup

```bash
conda env create -f environment.yml
conda activate cmdac-medimg
# Or: python -m pip install -r requirements.txt
```

## Data

Download the data and review its terms on the [TCIA Lung-PET-CT-Dx collection page](https://www.cancerimagingarchive.net/collection/lung-pet-ct-dx/). The dataset, scans, and patient-level records are not included here. Place the local files under `data/raw/lung_pet_ct_dx/`:

```text
data/raw/lung_pet_ct_dx/
  images/Lung-PET-CT-Dx/
  images/metadata.csv
  annotations/Annotation/
  clinical/statistics-clinical-20201221.xlsx
```

For a custom dataset, provide `data/raw/labels.csv` with `case_id,image_path,label`; optional `clinical.csv` and `boxes.csv` may be supplied as described in `configs/data.yaml`.

## Run

Convert the TCIA manifest and prepare the input volumes and split files:

```bash
python -m src.datasets.convert_lung_pet_ct_dx
python -m src.datasets.prepare_data --config configs/data.yaml
```

Train and evaluate a model:

```bash
python -m src.training.train --config configs/cmhf.yaml
python -m src.evaluation.evaluate --config configs/eval.yaml
```

Evaluation uses the latest run by default. To evaluate a specific run, pass its directory with `--run-dir`. The other model configs use the same commands. Keep derived files under `outputs/` local because they can contain patient-level information.

## Recorded results

The table and chart below summarize the saved held-out test metrics for one project run on 355 cases. The test split contains 54 cases across the three classes in a 38/10/6 distribution. These are aggregate results from the included metric files; there are no uncertainty intervals or independent reproduction, and the small, imbalanced test set does not establish clinical utility.

| Model | Accuracy | Macro F1 | Macro AUC |
| --- | ---: | ---: | ---: |
| CMHF | 0.8148 | 0.7740 | 0.8876 |
| Contrastive | 0.7593 | 0.4613 | 0.7784 |
| Clinical MLP | 0.7407 | 0.6203 | 0.8673 |
| 3D ResNet | 0.7407 | 0.4339 | 0.6568 |
| Simple fusion | 0.7222 | 0.6310 | 0.7899 |

![Aggregate held-out test-set model comparison](outputs/figures/results_comparison_bar_chart.png)

## Repository map

- `configs/`: preprocessing, model, and evaluation settings
- `src/datasets/`: manifest conversion, preprocessing, split creation, and QC
- `src/models/`: model implementations
- `src/training/`: training loop and losses
- `src/evaluation/`: metrics and plots
- `outputs/`: aggregate tables, metrics, and plots from the recorded run; no scans or subject-level predictions are included
