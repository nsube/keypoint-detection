# Keypoint Detection with a Fine-Tuned ResNet-50

Team project, University of New Haven, December 2025. Team: Kalam Uddin, Nischal Subedi, Ronik Karki. Instructor: Muhammad Aminul Islam.

## What we did

We built a custom dataset of 200+ images, annotated with keypoints in CVAT and exported in COCO format, and fine-tuned a SimpleBaseline model with a ResNet-50 backbone for keypoint detection.

## Results

- PCK@5% rose from 2.9% (baseline) to 83.9% after fine-tuning.
- Horizontal-flip test-time augmentation made results worse, by about 13%: the objects in the dataset are asymmetric, so flipped predictions disagreed with the originals.

## Stack

Python, PyTorch, SimpleBaseline (ResNet-50), CVAT, COCO format annotations.

## Status

Code and the project report are being prepared for upload to this repo.

## Files

- `KeyPointDetection.ipynb`: the full notebook, from loading the COCO annotations to fine-tuning and prediction plots.
- `Keypoint_Detection_Project_Report.pdf`: the team project report (Uddin, Subedi, Karki, December 2025).

Headline results (PCK@5% 2.86% untrained, 83.93% after fine-tuning; horizontal flip test-time augmentation reduced PCK to 70.71%) are as reported in the team project report. The notebook shows a separate training run, which reached a best validation PCK of 88.57% at epoch 20 of 20.
