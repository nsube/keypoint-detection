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
