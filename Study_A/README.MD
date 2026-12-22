# Study A – Industrial Anomaly Detection using PaDiM

## Overview

This study focuses on automated industrial defect detection using **Patch Distribution Modeling (PaDiM)**, a deep learning-based anomaly detection approach.

The objective is to identify defective industrial products by learning the visual characteristics of normal products and detecting deviations from their learned patterns.

Unlike traditional supervised classification, PaDiM follows a normal-only training approach, meaning it learns from defect-free samples without requiring labelled examples of every possible defect.

This study forms the industrial quality inspection component of **INDUSAFE AI**, an intelligent industrial monitoring framework being developed by Team Vajra.

## Research Objectives

- Detect anomalies in industrial products.
- Distinguish normal and defective products.
- Localise defective regions using pixel-level anomaly heatmaps.
- Evaluate model robustness under different image conditions.
- Measure detection performance and computational efficiency.

## Dataset

**MVTec Anomaly Detection (MVTec AD) – Bottle Category**

The experiment uses the official Bottle category split.

| Dataset | Number of Images |
|---|---:|
| Normal training images | 209 |
| Official test images | 83 |

The training dataset contains only normal product images, while the test dataset includes both normal and defective samples.

## Methodology

The implementation follows the PaDiM approach using a pretrained ResNet-18 feature extractor.

### 1. Feature Extraction
- ImageNet-pretrained ResNet-18.
- Frozen feature extraction layers.
- Multi-level feature maps from layers 1, 2 and 3.
- Feature dimensionality reduction to 100 channels.

### 2. Normal Distribution Modelling
PaDiM learns the distribution of normal image features at each spatial location by estimating:
- Mean vectors.
- Covariance matrices.

### 3. Anomaly Detection
Mahalanobis distance measures how far the extracted features of a test image deviate from the learned normal distribution.

Higher distances indicate potentially anomalous regions.

### 4. Output Generation
The system produces:
- Image-level anomaly scores.
- Pixel-level anomaly heatmaps.
- Visual localisation of potential defects.

## Experimental Results

| Evaluation Metric | Result |
|---|---:|
| Image-level AUROC | 0.9976 |
| Pixel-level AUROC | 0.9821 |
| Average CPU inference latency | 118.72 ms/image |

### Robustness Evaluation

The model was evaluated under controlled image degradation conditions.

| Condition | Image AUROC | Pixel AUROC |
|---|---:|---:|
| Clean baseline | 0.9976 | 0.9821 |
| Brightness ×0.6 | 0.9833 | 0.9569 |
| Gaussian blur | 0.9968 | 0.9823 |
| Gaussian noise | 0.9968 | 0.9789 |
| Resolution ×0.5 | 0.9976 | 0.9823 |

**Key Finding:** Brightness reduction produced the largest measured decline in anomaly detection performance among the tested conditions.

## Technologies Used

- Python
- PyTorch
- Torchvision
- ResNet-18
- PaDiM
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn
- Google Colab

## Repository Contents

```text
Study_A/
│
├── A_105_PaDiM_MvTechAD_2A1.ipynb
└── README.MD
```

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required dependencies mentioned in the notebook.
3. Download or mount the MVTec AD dataset.
4. Execute the notebook cells sequentially.
5. Observe the anomaly scores, heatmaps and evaluation results.

## Limitations

- Current experiments focus only on the MVTec AD Bottle category.
- Results are based on a single experimental run.
- Broader cross-category generalisation remains future work.
- Additional anomaly detection approaches such as PatchCore and EfficientAD have not been implemented in this study.

## Future Scope

As part of the larger INDUSAFE AI framework, this module will be extended through:

- Evaluation across multiple industrial product categories.
- Comparison with PatchCore and EfficientAD.
- Improved robustness under real-world imaging conditions.
- Integration with the PPE Detection module.
- Development of a unified Agentic AI-based industrial monitoring and decision-support system.

## Contribution

**Priyanshu Pratik – Team Lead**

Responsible for PaDiM-based industrial anomaly detection implementation, experimental evaluation, presentation preparation, overall project management and roadmap supervision.

---

**INDUSAFE AI | TEAM VAJRA**

*Towards Intelligent Industrial Monitoring, Safer Workplaces and Smarter Manufacturing.*
