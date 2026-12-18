# Real-Time Pothole Detection with YOLOv12

Detecting potholes in road images and classifying them by severity (**major**, **medium**, **minor**) with the lightweight **YOLOv12n** model from Ultralytics.

This repository contains **my original experiment** for the paper **"Real-Time Pothole Detection Across Diverse Road Conditions Using Attention-Enhanced YOLOv12"**, published at the 2025 20th International Conference on Emerging Technologies (IEEE ICET 2025).

> **Note:** this notebook is my early version of the work. After it, the co-authors refined the experiments further, so the published paper's results and setup differ from the numbers shown here. **The paper's results are the final ones.**

📄 Paper on IEEE Xplore: https://ieeexplore.ieee.org/document/11321439 · DOI: [10.1109/ICET66147.2025.11321439](https://doi.org/10.1109/ICET66147.2025.11321439)

## Overview

| | |
|---|---|
| **Task** | Object detection and 3-class severity classification |
| **Model** | YOLOv12n (≈2.57 M parameters, 6.5 GFLOPs). It combines attention with CNN layers. |
| **Framework** | Ultralytics (PyTorch), trained on a Kaggle GPU |
| **Data** | 717 annotated images (1,887 bounding boxes) for training and validation, plus a separate set of unlabelled test images |

## Pipeline

1. **Data.** Downloaded from Kaggle: the [Annotated Potholes with Severity Levels](https://www.kaggle.com/datasets/idanbaru/annotated-potholes-with-severity-levels) dataset and a separate [test image set](https://www.kaggle.com/datasets/fahrettinuuraltun/potholetestimages).
2. **Label conversion.** PASCAL VOC XML annotations converted to YOLO format with `pylabel`. Conversion checked visually with `supervision`.
3. **Exploration.** Image size statistics and class distribution analysis.
4. **Split.** Multi-label stratified split (80 / 10 / 10) with `iterative-stratification`, so each class is represented proportionally in train, val and test.
5. **Training.** YOLOv12n, 30 epochs, batch size 16, 640×640 input.
6. **Evaluation.** Precision, recall, mAP, confusion matrix and F1–confidence curves, then inference on the unseen test images.

## Results (validation set: 73 images, 208 boxes)

| Metric | Value |
|---|---|
| Precision | 0.535 |
| Recall | 0.485 |
| mAP@50 | 0.515 |
| mAP@50–95 | 0.318 |
| Inference speed | ≈3.3 ms per image (Kaggle GPU, 640 px) |

<p align="center">
  <img src="results/training_curves.png" width="80%" alt="Training and validation losses and metrics">
</p>

<p align="center">
  <img src="results/confusion_matrix_normalized.png" width="45%" alt="Normalized confusion matrix">
  <img src="results/f1_curve.png" width="45%" alt="F1-confidence curve">
</p>

**Takeaways.** The light "n" model trains in minutes and runs in real time. Its accuracy is held back by a small, imbalanced dataset, and the medium class is the weakest. Next steps include more data and augmentation for the under-represented class, per-class confidence thresholds, larger input sizes for small potholes, and testing on edge hardware.

## Limitations of this version

- Small, imbalanced dataset (717 images), so the per-class results vary a lot.
- The class-name mapping (major / medium / minor) has not been re-verified against the original annotations in this version, so treat per-class labels with care.
- No edge-device benchmarking in this notebook.

## Run it

The notebook is written for **Kaggle** (GPU runtime) and also works in Google Colab with Kaggle API credentials.

```bash
pip install -r requirements.txt
```

Open `pothole_detection_yolov12.ipynb` and run all cells. The dataset is downloaded through the Kaggle API.

> Some large image outputs (the sample grid and test predictions) were cleared to keep the notebook small. Re-run the notebook to regenerate them.

## Citation

```bibtex
@inproceedings{altun2025pothole,
  author    = {Altun, Fahrettin Ugur and Darakhshan, Aiman and Chen, Boxuan and Gohar, Ali and Ali, Raja Hashim and Syed, Umme Rabab},
  title     = {Real-Time Pothole Detection Across Diverse Road Conditions Using Attention-Enhanced {YOLOv12}},
  booktitle = {2025 20th International Conference on Emerging Technologies (ICET)},
  publisher = {IEEE},
  year      = {2025},
  doi       = {10.1109/ICET66147.2025.11321439}
}
```

## Author

**Fahrettin Uğur Altun**, M.Sc. Software Engineering (University of Europe for Applied Sciences, Potsdam), first author of the paper. [GitHub](https://github.com/NCTG37) · [LinkedIn](https://www.linkedin.com/in/fahrettin-u%C4%9Fur-altun-b652841b7)
