
# PaDiM Experimental Results - Study A

## Contents

- anomaly_heatmaps/
  - Normal and anomalous comparison.
  - Individual heatmaps for all test images.
- evaluation_graphs/
  - Image AUROC robustness graph.
  - Pixel AUROC robustness graph.
  - Inference latency graph.
- robustness_visualisations/
  - Heatmap response under four imaging perturbations.
- tables/
  - Baseline results.
  - Robustness results.
  - Consolidated results.
  - Per-image anomaly scores.
- experiment_summary.txt
  - Experimental summary and metrics.

## Dataset

MVTec AD - Bottle category.

## Model

PaDiM-style anomaly detection using frozen,
ImageNet-pretrained ResNet-18 features.

## Key Metrics

Image AUROC: 0.9976
Pixel AUROC: 0.9821
CPU latency: 118.72 ms/image

All metrics are from the recorded experimental run.
