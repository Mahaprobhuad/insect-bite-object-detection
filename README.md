# Insect-Bite Object Detection

PyTorch Faster R-CNN dataset and detection-model scaffolding for insect-bite image annotations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Mahaprobhuad/insect-bite-object-detection/blob/main/insect-bite-object-detection.ipynb)

## Contents

- `insect-bite-object-detection.ipynb` - the project notebook.

## Run

Open the notebook in Google Colab and run the cells from top to bottom. Install the listed packages if prompted. A GPU is needed only where noted below.

## Requirements

PyTorch, torchvision, Pillow

## Data and setup

Provide a compatible Roboflow-format export locally, including an images directory and annotation JSON. No dataset is bundled.

## Notes

The public copy has saved cell outputs removed. Notebook source and code are retained. The public copy clears saved outputs, removes an embedded dataset-access key, and fixes the dataset class to inherit from torch.utils.data.Dataset.

## Source

Original Colab filename: `biteme.ipynb`.
