# Robust ViT-Based Automatic Modulation Recognition (AMR)

This project implements an adversarially robust Vision Transformer (ViT) framework for Automatic Modulation Recognition in practical wireless communication systems.

## Overview

Traditional CNN-based AMR systems struggle with:
- Low robustness against adversarial attacks
- Poor temporal correlation learning
- Limited real-world generalization

This project proposes a lightweight ViT-based AMR architecture with noise-adaptive adversarial training for secure wireless signal classification.

## Key Features

- Vision Transformer (ViT) based AMR
- Dual-domain feature extraction
- Time + Frequency domain learning
- Adaptive positional embeddings
- Noise-adaptive adversarial training
- Real-world wireless dataset evaluation
- Optimized for Apple M1 CPU architecture

## Results

- Achieved up to **94.17% accuracy**
- Improved robustness against PGD attacks
- Reduced computational cost by 46%
- Uses 85% fewer parameters than CNN baselines

## Technologies Used

- Python
- PyTorch
- NumPy
- Vision Transformer (ViT)
- Adversarial Training
- Signal Processing

## Project Structure

- `original_vit.ipynb` → Base ViT implementation
- `ethical_work_our_implemetation_vit.ipynb` → Improved robust implementation
- `REPORT_cns_project.pdf` → Detailed report
- `PPT_cns_project.pdf` → Project presentation

## Authors
- Prahlad Kumar Prajapat  
- Sandeep Meena
Department of Computer Science and Engineering  
MNIT Jaipur

## Reference

Inspired by the IEEE S&P 2025 research on adversarially robust ViT-based AMR systems.
