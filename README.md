# Road Damage Detection using YOLOv8

This project uses YOLOv8n to detect and locate road damage in images from the RDD2022 dataset. The model identifies four types of damage:

- D00 – Longitudinal cracks
- D10 – Transverse cracks
- D20 – Alligator cracks
- D40 – Potholes

## Project workflow

The work is organised into four notebooks:

1. `01_dataset_audit_eda.ipynb` – explores the dataset and checks the annotations.
2. `02_model_training.ipynb` – prepares the four-class dataset and trains YOLOv8n.
3. `03_model_evaluation.ipynb` – evaluates the trained model on the held-out test set.
4. `04_bootstrap_analysis.ipynb` – estimates confidence intervals using image-level bootstrap sampling.

## Dataset and preprocessing

The project uses RDD2022. The dataset is not included in this repository and must be downloaded separately.

The original annotations contain five class IDs. For this project, the `Other Corruption` class (ID 3) was removed, and the pothole class (original ID 4) was remapped to ID 3. One zero-width bounding box was also excluded during preprocessing. The original dataset files were left unchanged.

The final class mapping is:

| Final ID | Class |
| ---: | --- |
| 0 | D00 – Longitudinal cracks |
| 1 | D10 – Transverse cracks |
| 2 | D20 – Alligator cracks |
| 3 | D40 – Potholes |

The existing train, validation and test partitions were retained.

## Model and training

- Model: YOLOv8n, initialized with pretrained weights
- Image size: 512 × 512
- Training platform: Kaggle notebook with an NVIDIA Tesla T4 GPU
- Training data: RDD2022 training split
- Validation data: RDD2022 validation split

## Test results

The model was evaluated on 5,758 test images containing 8,088 ground-truth annotations.

| Metric | Result |
| --- | ---: |
| mAP@50 | 41.88% |
| mAP@50:95 | 19.78% |
| Precision | 49.24% |
| Recall | 44.71% |
| F1-score | 46.86% |

Precision, recall and F1 were calculated using a confidence threshold of 0.19, selected on the validation set by maximising macro F1. That threshold was then applied to the test set. The mAP metrics use confidence-ranked detections.

The bootstrap analysis used 1,000 image-level resamples and percentile-based 95% confidence intervals. The strongest class by mAP@50 was D20 (Alligator cracks), while D40 (Potholes) was the weakest.

## Repository structure

```text
road-damage-detection-yolov8/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_dataset_audit_eda.ipynb
│   ├── 02_model_training.ipynb
│   ├── 03_model_evaluation.ipynb
│   └── 04_bootstrap_analysis.ipynb
│
├── configs/
│   └── road_damage_4class.yaml
│
├── reports/
│   ├── figures/
│   └── results/
│
└── models/
    └── README.md
```

## Running the notebooks

1. Download the RDD2022 dataset and arrange it in the folder structure expected by the notebooks.
2. Install the required Python packages.
3. Run the notebooks in order, starting with the dataset audit.
4. Use the trained `best.pt` checkpoint from Notebook 02 for evaluation and bootstrap analysis.

The training and evaluation notebooks were run on Kaggle. Update dataset and artifact paths if you run them in a different environment.

## Notes

This is an experimental project. The model performs better on some damage categories than others, and pothole detection remains a limitation. The reported test metrics should be considered a baseline rather than evidence that the model is ready for use in road-maintenance operations.
