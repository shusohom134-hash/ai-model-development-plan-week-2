# AI Model Development and Implementation Plan (Week 2)

Project: Early Leaf-Disease Classification & Severity Grading for Smallholder Crops
Name: Sohom Dutta (BTECH/CSE-AIML/25/072)
College: MCKV Institute of Engineering (MAKAUT)

### About This Submission
This repository holds my Week 2 internship deliverable, which is a technical blueprint for building an offline-ready leaf disease detection and severity grading model designed to run on budget Android phones.

Most existing crop disease models work well on clean lab photos like PlantVillage, but they tend to struggle once farmers take pictures outdoors with messy soil backgrounds, shadows, or unsteady hands. In this plan, I laid out a practical workflow to bridge that gap without making the model too heavy for mobile hardware.

### What's Covered in the Report
- Model Choice: I compared ResNet-50, MobileNetV3-Large, and ConvNeXt-Tiny. While MobileNetV3-Large serves as a fast baseline, ConvNeXt-Tiny is selected as the main model with two output heads—one to classify 14 crop-disease categories and another to grade infection severity from 0 (healthy) to 3 (severe). Grad-CAM overlays are included so users can verify the model is actually focusing on the leaf spots.
- Dataset & Augmentation Plan: Combines around 68,000 images from PlantVillage, PlantDoc (real-world field photos), and supplementary leaf disease datasets. Before splitting, perceptual hashing (pHash) removes duplicate images so there is no data leakage, followed by Albumentations transforms (shadow simulation, mild blur, and CutMix) that mimic field conditions without distorting leaf color cues.
- Training & Target Benchmarks: Uses a two-stage transfer learning setup in PyTorch (frozen head warm-up first, then full fine-tuning with cosine annealing and Focal Loss). The target benchmarks are at least 0.93 macro F1-score, severity MAE under 0.25, and single-image inference under 55 ms after INT8 quantization.
- 33-Hour Work Roadmap: Breaks the build down into 6 manageable steps covering data cleanup, baseline training, ConvNeXt fine-tuning, error analysis, and TFLite/ONNX edge packaging.

### File Included
- Week2_AI_Model_Development_and_Implementation_Plan.docx — Complete planning document with model comparison tables, training hyperparameters, 33-hour timeline, and testing checks.
