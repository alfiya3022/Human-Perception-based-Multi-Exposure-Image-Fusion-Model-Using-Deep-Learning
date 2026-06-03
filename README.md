# Human Perception Based Multi-Exposure Image Fusion Model Using Deep Learning

## Overview

This repository presents a Human Perception Based Deep Learning Framework for Multi-Exposure Image Fusion (MEF). The proposed approach combines perceptual image quality measures with a ConvLSTM-based deep learning architecture to generate high-quality fused images that preserve details in both underexposed and overexposed regions.

The framework utilizes human visual perception features such as Contrast, Saturation, Well-Exposedness, and Entropy to generate adaptive weight maps and guide the image fusion process.

This work was developed as a Final Year Engineering Project in Electronics and Telecommunication Engineering.

---

## Key Features

- Human Perception Guided Image Fusion
- Adaptive Weight Map Generation
- ConvLSTM-Based Deep Learning Architecture
- Preservation of Shadow and Highlight Details
- Enhanced Contrast and Exposure Balance
- Reduced Fusion Artifacts
- Comparison with State-of-the-Art Fusion Methods

---

## Proposed Framework

### Stage 1: Human Perception Based Weight Generation

The proposed framework computes the following perceptual quality measures:

- Contrast Measure
- Saturation Measure
- Well-Exposedness Measure
- Entropy Measure

These measures are combined to generate perceptual scores and adaptive weight maps, which are then used to create high-quality fused images.

### Human Perception Framework

![Human Perception Framework](Human%20Perception.png)

---

### Stage 2: ConvLSTM-Based Fusion Network

The generated weight maps are concatenated with input exposure images and passed through a ConvLSTM-based fusion network.

The network learns:

- Spatial Features
- Exposure Relationships
- Perceptual Information

to generate the final fused image.

### ConvLSTM Fusion Network

![ConvLSTM Fusion Network](ConvLSTM.png)

---

## Methodology

```text
Input Exposure Images
        ↓
Perceptual Feature Extraction
        ↓
Adaptive Weight Generation
        ↓
Ground Truth Fusion
        ↓
ConvLSTM Training
        ↓
Deep Learning-Based Fusion
        ↓
Final Fused Image
```

---

## Dataset

The model was trained and evaluated on multi-exposure image datasets comprising indoor and outdoor scenes under varying illumination conditions.

### Data Augmentation Techniques

- Rotation
- Translation
- Cropping
- Brightness Variation
- Contrast Adjustment

Dataset Statistics:

- Original Images: 50
- Augmented Images: 500
- Total Images: 550

---

## Experimental Evaluation

The proposed method was evaluated against several state-of-the-art image fusion techniques, including:

- DeepFuse
- U2Fusion
- TransMEF
- Mertens Exposure Fusion
- HP-MEF

### Evaluation Metrics

- Entropy
- Contrast
- Saturation
- Local Contrast
- Local Entropy
- Image Quality Assessment (IQA)

---

## Results

The proposed framework demonstrates:

- Better Shadow Recovery
- Improved Highlight Preservation
- Enhanced Exposure Balance
- Natural Color Reproduction
- Improved Perceptual Quality

Detailed comparison results are available in:

- Report.pdf
- Results.pdf

---

## Repository Contents

```text
├── README.md
├── Paper.pdf
├── Report.pdf
├── Results.pdf
├── Human Perception.png
└── ConvLSTM.png
```

---

## Research Paper

**Human Perception-Based Deep Learning Model for Weight-Map Guided Multi-Exposure Image Fusion**

Authors:

- Dr. Ashish V. Vanmali
- Kavish D. Rathod
- Prapti A. Raut
- Alfiya Y. Shaikh

Status: Ongoing Research Work

---

## Applications

- Computational Photography
- HDR Imaging
- Medical Imaging
- Surveillance Systems
- Remote Sensing
- Computer Vision

---

## Note

The complete source code is not publicly available due to ongoing research publication and patent development. This repository contains project documentation, methodology, architecture diagrams, and experimental results.

---

## Contact

**Alfiya Shaikh**

- LinkedIn: https://www.linkedin.com/in/alfiya-shaikh-65662828a
- GitHub: https://github.com/alfiya3022
- Email: alfiya43shaikh@gmail.com




---
⭐ If you find this project interesting, consider starring the repository.
