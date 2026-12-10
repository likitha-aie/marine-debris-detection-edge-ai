# Project Overview

## Title

**Robust Embedded Marine Debris Segmentation with Environmental Distortion Analysis Using YOLOv8n**

## Summary

This project develops and evaluates a lightweight, embedded-ready **instance segmentation pipeline** for underwater marine debris detection using **YOLOv8n Segmentation** deployed on a **Raspberry Pi 5 (8 GB RAM)**. Rather than increasing neural network depth or parameter count—which creates prohibitive latency on CPU-only edge devices—the framework pairs a compact segmentation backbone with **deterministic, environment-aware image enhancement** prior to inference.

No actual WaterNet CNN and no adversarial GAN training were performed; both enhancement configurations use deterministic OpenCV-style image processing pipelines.

## Key Components

| Component | Details |
| :--- | :--- |
| **Core Model** | YOLOv8n Segmentation (Ultralytics; ~3.2M parameters, 8.7 GFLOPs) |
| **Dataset** | SeaClear Marine Debris Dataset (8,610 images across 40 categories → 18 selected debris subclasses across 6,143 images → 5 generalized material classes) |
| **Generalized Classes** | Plastic, Metal, Rope, Net, Rubber |
| **Experimental Configurations** | (1) Baseline (no enhancement), (2) Physics-Based Image Enhancement (`LAB WB + CLAHE + Gamma`), (3) GAN-Inspired Deterministic Enhancement (`CLAHE + HSV + Sharpening`) |
| **Training Protocol** | 50 epochs, batch size 8, identical architecture and hyperparameters across configurations (additional hyperparameters **Not verified**) |
| **Edge Platform** | Raspberry Pi 5 (Quad-core ARM Cortex-A76 @ 2.4 GHz, 8 GB LPDDR4X RAM, 32 GB microSD, 640×480 USB camera) |
| **Environmental Validation** | Controlled laboratory water-tank trials under Clear water, Salt water, and Salt + blue water (not live ocean deployment) |

## Research Contributions

1. **Embedded Segmentation Pipeline:** Demonstrates real-time CPU-only marine debris instance segmentation on a Raspberry Pi 5 without external GPU acceleration (6.5–7.5 FPS).
2. **Material-Based Class Consolidation:** Maps 18 selected debris subclasses from the 40-class SeaClear dataset into 5 generalized material classes to reduce class imbalance and improve convergence.
3. **Controlled Preprocessing Ablation:** Isolates the impact of **Physics-Based Image Enhancement** (`LAB WB + CLAHE + Gamma`) versus **GAN-Inspired Deterministic Enhancement** (`CLAHE + HSV + Sharpening`) on an identical YOLOv8n-seg backbone.
4. **Controlled Environmental Distortion Testing:** Evaluates embedded system stability and visual domain-shift behavior across clear, saline, and blue-tinted turbid water tank simulations.
