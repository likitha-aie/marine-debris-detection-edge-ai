# Robust Embedded Marine Debris Segmentation with Environmental Distortion Analysis Using YOLOv8n

[![Model](https://img.shields.io/badge/Model-YOLOv8n--seg-blue)](#system--model-architecture)
[![Dataset](https://img.shields.io/badge/Dataset-SeaClear%20(5--Class%20Subset)-teal)](#dataset-description)
[![Edge Hardware](https://img.shields.io/badge/Edge-Raspberry%20Pi%205%20(8GB)-red)](#raspberry-pi-5-deployment)
[![Status](https://img.shields.io/badge/Repository%20Status-Documentation%20%26%20Architecture-yellow)](#repository-status)

> **Authors:** Yeddula Likitha Reddy, Chintakunta Sai Jagruth, Baby Sree Gangarapu, Hindupur Raghavender Vardhan  
> **Project Type:** Undergraduate Research Project (Group 6)

---

## Repository Status

This repository currently hosts the structured **research documentation, experimental analysis, system architecture diagrams, and exported visual assets** (figures, evaluation plots, and hardware setup photo) derived from the undergraduate project report and presentation.  
Original training scripts, preprocessing Python modules, Jupyter notebooks, training logs, and model weights are **not yet committed** and are explicitly tracked in the `src/`, `notebooks/`, and `experiments/` directory checklists.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset Description](#dataset-description)
- [System & Model Architecture](#system--model-architecture)
- [Three Experimental Configurations](#three-experimental-configurations)
- [Training Methodology](#training-methodology)
- [Quantitative Results](#quantitative-results)
- [Raspberry Pi 5 Deployment](#raspberry-pi-5-deployment)
- [Environmental Simulation](#environmental-simulation)
- [Screenshots and Result Visualizations](#screenshots-and-result-visualizations)
- [Research Contributions](#research-contributions)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [Repository Structure](#repository-structure)
- [Documentation Index](#documentation-index)
- [References](#references)

---

## Project Overview

This project investigates **underwater marine debris detection and instance segmentation** under degraded optical conditions using a lightweight pipeline suitable for resource-constrained embedded hardware. Using the **SeaClear Marine Debris Dataset** consolidated from 40 original categories through 18 selected debris subclasses into five generalized material-based classes, three configurations are evaluated with an identical **YOLOv8n Segmentation** backbone:

1. **Baseline:** Raw underwater images without preprocessing.
2. **Physics-Based Image Enhancement:** Deterministic LAB colour-space white balancing, CLAHE on the luminance channel, and gamma correction.
3. **GAN-Inspired Deterministic Enhancement:** Deterministic CLAHE, HSV colour-space augmentation, and sharpening convolution.

> **Important Scope & Methodology Clarifications:**  
> - **No actual WaterNet CNN** was implemented or trained (despite the report abstract referring to a "WaterNet-assisted model" and the slides mentioning "WaterNet enhancement"). Configuration 2 implements **Physics-Based Image Enhancement** (`LAB white balancing + CLAHE + gamma correction`).  
> - **No actual GAN or adversarial training** was performed. Configuration 3 implements **GAN-Inspired Deterministic Enhancement** (`CLAHE + HSV augmentation + sharpening convolution`).  
> - **No live open-ocean deployment** was performed; edge deployment testing was conducted in a **controlled laboratory water tank**.

---

## Problem Statement

Underwater optical imaging suffers from **wavelength-dependent light absorption** (red wavelengths attenuate rapidly, producing blue–green colour casts), **forward and backward scattering** from suspended particulates, **low contrast**, and **haze artifacts**. These distortions obscure object boundaries and degrade vision-based marine debris segmentation—particularly for irregular, deformable waste such as plastic bags, ropes, and nets.

While deeper CNNs and multi-stage detectors achieve strong accuracy on GPU servers, they introduce prohibitive memory and latency overhead for low-cost, GPU-less embedded platforms. There is a clear need to evaluate whether **lightweight deterministic image enhancement** paired with a **compact instance segmentation architecture (YOLOv8n-seg)** improves segmentation robustness without sacrificing real-time feasibility on edge hardware.

---

## Objectives

1. Consolidate the 40-class SeaClear Marine Debris Dataset into five generalized material-based target classes (via 18 selected debris subclasses) to mitigate class scarcity and support robust segmentation learning.
2. Design and compare three controlled experimental configurations sharing an identical **YOLOv8n Segmentation** architecture and training protocol.
3. Evaluate how **Physics-Based Image Enhancement** and **GAN-Inspired Deterministic Enhancement** affect detection and mask segmentation quality.
4. Deploy the pipeline on a **Raspberry Pi 5 (8 GB RAM)** without external GPU acceleration and measure FPS, inference latency, and CPU utilization.
5. Analyze qualitative robustness under controlled optical distortion simulations (**clear water**, **salt water**, and **salt + blue water**).

---

## Dataset Description

The project uses the **SeaClear Marine Debris Dataset**, collected by remotely operated vehicles (ROVs) across marine sites including Bistrina, Jakljan, Lokrum, and Slano (Croatia) and Marseille (France).

| Dataset Metric | Value | Notes |
| :--- | :---: | :--- |
| Original labelled images | 8,610 | Across 40 original instance-level categories |
| Selected debris subclasses | 18 | Explicitly mapped in Report Table I |
| Excluded / unmapped categories | 22 | Non-debris classes (marine animals, underwater plants, ROV artifacts) or omitted classes; individual names **Not verified** |
| Filtered images used in study | 6,143 | Retained after filtering and class mapping |
| Training split | 4,422 | ~72.0% of filtered dataset |
| Validation split | 492 | ~8.0% of filtered dataset |
| Testing split | 1,229 | ~20.0% of filtered dataset |
| Generalized target classes | 5 | Material-based consolidation (`Plastic`, `Metal`, `Rope`, `Net`, `Rubber`) |
| Dataset image resolution | **Not verified** | Discrepancy between PPTX (`1920 × 1080`) and PDF ("close to native resolution"); do not assume all images are `1920 × 1080` |

### Class Consolidation Mapping (40 → 18 → 5)

1. **40 Original Categories:** The raw SeaClear dataset contains 40 instance-level categories, including debris items as well as non-target classes (marine animals such as fish, starfish, sea urchins, sponges, and shells; underwater plants; and ROV-associated artifacts).
2. **18 Selected Debris Subclasses:** Report Table I selects 18 debris subclasses while excluding non-debris target labels (marine animals and plants remain in background scenes for visual realism). The exact names of the 22 excluded/unmapped categories are not enumerated in the report and are **not invented** here.
3. **5 Generalized Material Classes:** The 18 selected subclasses are consolidated into five material-based classes:

| Final Generalized Class | Selected SeaClear Subclasses Mapped (18 Total) | Subclass Count |
| :--- | :--- | :---: |
| **1. Plastic** | `tarp plastic`, `container plastic`, `bottle plastic`, `pipe plastic`, `cup plastic`, `bag plastic`, `sanitaries plastic`, `snack wrapper plastic`, `lid plastic` | 9 |
| **2. Metal** | `can metal`, `container middle size metal`, `wreckage metal`, `cable metal` | 4 |
| **3. Rope** | `rope fiber`, `rope plastic` | 2 |
| **4. Net** | `net plastic` | 1 |
| **5. Rubber** | `boot rubber`, `tire rubber` | 2 |

> See [docs/dataset.md](docs/dataset.md) for full dataset curation notes and resolution discrepancy details.

---

## System & Model Architecture

**YOLOv8n Segmentation** (Ultralytics) is used as the common single-stage instance segmentation architecture across all three configurations (~3.2 million parameters, 8.7 GFLOPs as reported in the project manuscript). It jointly predicts bounding boxes, class probabilities, and pixel-level instance masks via a Backbone–Neck–Segmentation Head design trained with a composite loss:

$$L = \lambda_1 L_{\text{box}} + \lambda_2 L_{\text{cls}} + \lambda_3 L_{\text{mask}}$$

*(Loss weights $\lambda_1, \lambda_2, \lambda_3$: **Not verified** from source files.)*

Instance segmentation is preferred over bounding-box detection because marine debris frequently exhibits irregular, torn, or entangled shapes where pixel-level boundaries are essential for downstream robotic grasping and debris removal.

### Mermaid Diagram 1: Overall System Architecture

```mermaid
flowchart LR
    A["Input Image / USB Camera Frame (640x480)"] --> B{"Preprocessing Mode Selector"}
    B -->|"Config 1: Baseline"| C["Raw Image Pass-Through"]
    B -->|"Config 2: Physics-Based Image Enhancement"| D["LAB White Balance -> CLAHE (L) -> Gamma Correction"]
    B -->|"Config 3: GAN-Inspired Deterministic Enhancement"| E["CLAHE -> HSV Augmentation -> Sharpening Convolution"]
    C --> F["YOLOv8n Segmentation Backbone"]
    D --> F
    E --> F
    F --> G["Multi-Scale Feature Neck"]
    G --> H["Segmentation Head (Boxes, Classes, Instance Masks)"]
    H --> I["5-Class Debris Output (Plastic, Metal, Rope, Net, Rubber)"]
```

---

## Three Experimental Configurations

All three configurations use the exact same YOLOv8n Segmentation architecture and training settings; only the deterministic preprocessing stage differs. No learned WaterNet CNN and no adversarial GAN training were performed in any configuration.

### Mermaid Diagram 2: Three Experimental Pipelines

```mermaid
flowchart TD
    IN["SeaClear Input Image I"]

    subgraph CFG1["Configuration 1: Baseline"]
        B1["No Enhancement: P(I) = I"] --> Y1["YOLOv8n Segmentation"] --> O1["Baseline Predictions"]
    end

    subgraph CFG2["Configuration 2: Physics-Based Image Enhancement"]
        P1["LAB Colour-Space White Balancing"] --> P2["CLAHE on Luminance Channel"] --> P3["Gamma Correction"] --> Y2["YOLOv8n Segmentation"] --> O2["Physics-Enhanced Predictions"]
    end

    subgraph CFG3["Configuration 3: GAN-Inspired Deterministic Enhancement"]
        G1["CLAHE Contrast Enhancement"] --> G2["HSV Colour-Space Augmentation"] --> G3["Sharpening Convolution Kernel"] --> Y3["YOLOv8n Segmentation"] --> O3["GAN-Inspired Deterministic Predictions"]
    end

    IN --> B1
    IN --> P1
    IN --> G1
```

---

## Training Methodology

| Parameter / Constant | Status / Value |
| :--- | :--- |
| **Model Architecture** | YOLOv8n Segmentation (identical across all 3 configurations) |
| **Epochs** | 50 |
| **Batch Size** | 8 |
| **Preprocessing Protocol** | Applied to training images prior to training and identically at inference; ground-truth masks unchanged |
| **Optimizer, Learning Rate & Scheduler** | **Not verified** (report states "default optimization settings" only) |
| **Training Input Resolution (`imgsz`)** | **Not verified** (PPTX states `1920 × 1080`; PDF states "close to native resolution") |
| **Ultralytics Augmentation Flags** | **Not verified** |
| **Physics-Based Constants** (`WB` params, CLAHE `clipLimit`/`tileGridSize`, `gamma`) | **Not verified** |
| **GAN-Inspired Deterministic Enhancement Constants** (CLAHE params, `HSV` scaling factors, kernel `K` weights) | **Not verified** |

---

## Quantitative Results

### Segmentation Performance Comparison (All Available Report Table II Metrics)

| Configuration | mAP@50 | mAP@50:95 | Precision | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (YOLOv8n)** | 0.764 | 0.550 | 0.832 | 0.674 | 0.740* |
| **Physics-Based Image Enhancement + YOLOv8n** | **0.946** | **0.721** | **0.945** | **0.909** | **0.927** |
| **GAN-Inspired Deterministic Enhancement + YOLOv8n** | 0.912 | 0.685 | 0.907 | 0.859 | 0.882 |

*\*Formatting note: Report Table II prints `0.74` for Baseline F1-score, while Section VI-B2 of the same report prints `0.740`.*

### Unavailable Metrics (Not Provided in Report)

| Metric Breakdown | Status |
| :--- | :--- |
| Per-class `mAP@50`, `mAP@50:95`, `Precision`, `Recall`, `F1-score` (`Plastic`, `Metal`, `Rope`, `Net`, `Rubber`) | **Not available in report** |
| Per-environment tank accuracy (`Clear_Water`, `Salt_Water`, `Salt_Blue_Water`) | **Not available in report** |
| Per-environment FPS / latency / CPU breakdown | **Not available in report** |

**Key Takeaways:**
- **Physics-Based Image Enhancement** achieved the strongest overall performance, improving **mAP@50 by +0.182 (+23.82% relative)**, **mAP@50:95 by +0.171 (+31.09% relative)**, **Recall by +0.235 (+34.87% relative)**, and **F1-score by +0.187 (+25.27% relative)** over the baseline.
- **GAN-Inspired Deterministic Enhancement** also improved over baseline (**mAP@50: 0.912**, **mAP@50:95: 0.685**, **F1-score: 0.882**), though sharpening can amplify background texture noise under heavy turbidity.

---

## Raspberry Pi 5 Deployment

### Target Hardware Specifications

| Component | Verified Specification |
| :--- | :--- |
| **Edge Computer** | Raspberry Pi 5 |
| **CPU** | Quad-core ARM Cortex-A76 (2.4 GHz) |
| **Memory** | 8 GB LPDDR4X RAM |
| **Camera** | 1/4" CMOS USB camera (`640 × 480` acquisition) |
| **Storage** | 32 GB SanDisk microSD card |
| **Power Supply** | Regulated 5 V / 3 A adapter (100–240 V input) |

### Embedded Inference Benchmark

| Configuration | FPS | Inference Latency (s) | CPU Usage (Table IV) | CPU Usage Discrepancy Flag |
| :--- | :---: | :---: | :---: | :--- |
| **Baseline (YOLOv8n)** | **7.5** | **0.13** | 65% | **Requires verification** (Section VII-D3 prose reports ~63% average) |
| **Physics-Based Image Enhancement (YOLOv8n)** | 6.8 | 0.15 | 70% | **Requires verification** (Section VII-D3 prose reports ~63% average) |
| **GAN-Inspired Deterministic Enhancement (YOLOv8n)** | 6.5 | 0.16 | 72% | **Requires verification** (Section VII-D3 prose reports ~63% average) |

> **CPU Utilization Inconsistency Flag:** Report Table IV lists CPU utilization as **65%**, **70%**, and **72%** across the three configurations, whereas Section VII-D3 of the same report states that average CPU utilization remained constant at **approximately 63%**. Both figures are preserved without choosing one until verified against raw Raspberry Pi runtime logs.

Memory consumption remained below **2.2 GB** (out of 8 GB RAM) with no thermal throttling observed during 120-second trials.

### Mermaid Diagram 3: Edge Deployment Architecture

```mermaid
flowchart LR
    CAM["USB Camera (640x480)"] -->|"USB 3.0"| CAP["Raspberry Pi 5 Frame Acquisition (5s Interval / Stream)"]
    CAP --> PRE["Optional Deterministic Enhancement (Physics-Based or GAN-Inspired Deterministic)"]
    PRE --> INF["YOLOv8n-seg Inference (Quad-Core ARM Cortex-A76, 8GB RAM)"]
    INF --> OVL["Overlay Bounding Boxes, Masks & Confidence"]
    OVL --> STO["32GB microSD Storage (/Clear_Water, /Salt_Water, /Salt_Blue_Water)"]
    INF -.-> MON["System Telemetry (FPS, Latency, CPU%, RAM < 2.2GB)"]
```

---

## Environmental Simulation

> **Important Scope Note:** Edge deployment testing was performed in a **controlled laboratory water tank**, not in live open-ocean ROV field trials.

To evaluate visual domain shift under controlled optical distortions, three water conditions were simulated:

1. **Clear Water:** Freshwater reference with minimal turbidity and low optical distortion.
2. **Salt Water:** Sea salt dissolved in freshwater to increase refractive index and introduce moderate light attenuation.
3. **Salt + Blue Water:** Saline water mixed with blue dye to simulate suspended particulate scattering and wavelength-dependent red-channel absorption.

Frames were captured automatically at **5-second intervals for 120 seconds** (~24 frames per condition per trial) and saved with timestamps under `/Clear_Water/`, `/Salt_Water/`, and `/Salt_Blue_Water/`.

---

## Screenshots and Result Visualizations

The genuine figures, Ultralytics evaluation plots, and Raspberry Pi hardware setup photo below were exported directly from `SCMDD_RoBo.pdf` and `Marine Debris Detection using YOLO Segmentation.pptx`. No artificial screenshots, redrawn plots, or synthetic data were created.

### Dataset Samples (`assets/dataset/`)

| SeaClear Underwater Samples (Report Fig. 1) |
| :---: |
| ![SeaClear Underwater Samples](assets/dataset/seaclear_underwater_samples.jpg) |

*(Note: Side-by-side raw vs. enhanced preprocessing image pairs and raster architecture diagrams are not present in the PDF or PPTX; Mermaid diagrams are provided in the architecture sections above, and `assets/architecture/` contains no fabricated images.)*

### Qualitative Segmentation Outputs (`assets/results/`)

| Baseline (YOLOv8n) | Physics-Based Image Enhancement | GAN-Inspired Deterministic Enhancement |
| :---: | :---: | :---: |
| ![Baseline Predictions](assets/results/baseline_segmentation_predictions.jpg) | ![Physics-Enhanced Predictions](assets/results/physics_enhanced_segmentation_predictions.jpg) | ![GAN-Inspired Predictions](assets/results/gan_inspired_segmentation_predictions.jpg) |

### Confusion Matrices (`assets/results/`)

| Configuration | Raw Counts (Report Figs. 5–7) | Normalized (Presentation Slides 13, 16, 19) |
| :--- | :---: | :---: |
| **Baseline** | ![Baseline Confusion Matrix](assets/results/baseline_confusion_matrix.png) | ![Baseline Normalized Confusion Matrix](assets/results/baseline_confusion_matrix_normalized.png) |
| **Physics-Based Image Enhancement** | ![Physics-Enhanced Confusion Matrix](assets/results/physics_enhanced_confusion_matrix.png) | ![Physics-Enhanced Normalized Confusion Matrix](assets/results/physics_enhanced_confusion_matrix_normalized.png) |
| **GAN-Inspired Deterministic Enhancement** | ![GAN-Inspired Confusion Matrix](assets/results/gan_inspired_confusion_matrix.jpg) | ![GAN-Inspired Normalized Confusion Matrix](assets/results/gan_inspired_confusion_matrix_normalized.png) |

### Precision–Recall & F1–Confidence Curves (`assets/results/`)

| Configuration | PR Curve — Report (Figs. 8–10) | Box PR Curve — Presentation (Slides 12, 15, 18) | F1–Confidence Curve — Report (Figs. 11–13) |
| :--- | :---: | :---: | :---: |
| **Baseline** | ![Baseline PR Curve](assets/results/baseline_pr_curve.png) | ![Baseline Box PR Curve](assets/results/baseline_box_pr_curve.png) | ![Baseline F1 Curve](assets/results/baseline_f1_curve.png) |
| **Physics-Based Image Enhancement** | ![Physics-Enhanced PR Curve](assets/results/physics_enhanced_pr_curve.png) | ![Physics-Enhanced Box PR Curve](assets/results/physics_enhanced_box_pr_curve.png) | ![Physics-Enhanced F1 Curve](assets/results/physics_enhanced_f1_curve.png) |
| **GAN-Inspired Deterministic Enhancement** | ![GAN-Inspired PR Curve](assets/results/gan_inspired_pr_curve.jpg) | ![GAN-Inspired Box PR Curve](assets/results/gan_inspired_box_pr_curve.png) | ![GAN-Inspired F1 Curve](assets/results/gan_inspired_f1_curve.jpg) |

> **Plot Provenance Note:** Baseline plots display classes `plastic`, `metal`, `rope`, `net`, `rubber`, whereas the exported Physics-Based and GAN-Inspired plots from the report/slides display `plastic`, `metal`, `rubber`, `fishing_net`, `glass`. Additionally, Report Figs. 8–10 show `mAP@0.5` values of `0.736`, `0.935`, and `0.891`, while Presentation Slides 12, 15, and 18 show `0.764`, `0.946`, and `0.916` (compared with `0.764`, `0.946`, and `0.912` in Report Table II). All plots are preserved unmodified as exported from the source documents.

### Edge Deployment Hardware Setup (`assets/deployment/`)

| Raspberry Pi 5, USB Camera & Water Tank Setup (Report Fig. 14) |
| :---: |
| ![Raspberry Pi 5 Tank Setup](assets/deployment/raspberry_pi_tank_setup.jpg) |

*(Individual live-inference overlay screenshots for `Clear_Water`, `Salt_Water`, and `Salt_Blue_Water` are not included in the source PDF or PPTX and are not fabricated.)*

---

## Research Contributions

- Consolidated the 40-class SeaClear Marine Debris Dataset through 18 selected debris subclasses into five practical material categories (**Plastic**, **Metal**, **Rope**, **Net**, **Rubber**) to reduce class sparsity.
- Conducted a controlled ablation across **Baseline**, **Physics-Based Image Enhancement**, and **GAN-Inspired Deterministic Enhancement** pipelines using an identical YOLOv8n Segmentation backbone.
- Demonstrated substantial segmentation gains (**0.946 mAP@50**, **0.721 mAP@50:95**, **0.927 F1-score**) with lightweight deterministic preprocessing (`LAB WB + CLAHE + Gamma`).
- Validated CPU-only embedded inference on a **Raspberry Pi 5 (6.5–7.5 FPS)** alongside controlled water-tank distortion tests (**Clear**, **Salt**, **Salt + Blue** water).

---

## Limitations

- **Controlled Tank vs. Open Ocean:** Edge tests were conducted in a laboratory tank rather than live ocean deployments with dynamic currents, biofouling, or natural depth gradients.
- **Domain Shift:** Confidence reductions were observed under saline and blue-dyed water due to distribution mismatch between SeaClear training scenes and simulated tank lighting.
- **Noise Amplification in High Turbidity:** Deterministic sharpening (Configuration 3) can accentuate suspended-particle textures, causing minor false positives.
- **CPU Frame Rate Ceiling:** 6.5–7.5 FPS on Raspberry Pi 5 CPU is sufficient for slow-moving inspection but constrains high-speed autonomous tracking without NPU/ONNX/NCNN optimization.
- **Incomplete Provenance & Discrepancies:** Original training/preprocessing code, exact hyperparameters/constants, per-class metrics, per-environment quantitative metrics, and resolution/CPU utilization reconciliations are not yet verified.

---

## Future Scope

- Export YOLOv8n-seg models to **ONNX Runtime**, **NCNN**, or **OpenVINO** (or pair with an edge AI accelerator) to increase embedded throughput on Raspberry Pi 5.
- Collect and fine-tune on **water-tank and multi-turbidity domain-adapted samples** to reduce domain shift.
- Benchmark lightweight real-time **learned underwater restoration networks** against deterministic preprocessing on ARM CPUs.
- Conduct field validation inside waterproof housings during **live shallow-water ROV/AUV trials**.

---

## Repository Structure

```text
marine-debris-detection-edge-ai/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   ├── project_overview.md
│   ├── problem_statement.md
│   ├── dataset.md
│   ├── methodology.md
│   ├── model_architecture.md
│   ├── experimental_results.md
│   ├── edge_deployment.md
│   └── limitations.md
├── src/
│   ├── preprocessing/
│   ├── segmentation/
│   ├── evaluation/
│   └── deployment/
├── notebooks/
├── assets/
│   ├── architecture/
│   ├── dataset/
│   ├── results/
│   └── deployment/
└── experiments/
```

---

## Documentation Index

- [Project Overview](docs/project_overview.md)
- [Problem Statement](docs/problem_statement.md)
- [Dataset & Class Mapping](docs/dataset.md)
- [Methodology & Enhancement Pipelines](docs/methodology.md)
- [Model Architecture](docs/model_architecture.md)
- [Experimental Results](docs/experimental_results.md)
- [Edge Deployment & Environmental Simulation](docs/edge_deployment.md)
- [Limitations & Future Scope](docs/limitations.md)

---

## References

1. Ultralytics, *YOLOv8 Segmentation Documentation & Implementation*, https://github.com/ultralytics/ultralytics
2. SeaClear Marine Debris Dataset (ROV underwater scenes from Croatia and France, 40 instance-level categories, 8,610 labelled images).
3. C. Li, S. Anwar, and F. Porikli, "WaterNet: An Adaptive Fusion Network for Underwater Image Enhancement," *Proc. IEEE Winter Conference on Applications of Computer Vision (WACV)*, 2020. *(Cited as conceptual background in the report; **not implemented** in this project.)*
4. J. Li, D. Skinner, R. Eustice, and M. Johnson-Roberson, "WaterGAN: Unsupervised Generative Network to Enable Real-Time Color Correction of Monocular Underwater Images," *IEEE Robotics and Automation Letters*, vol. 3, no. 1, pp. 387–394, 2018. *(Cited as conceptual background in the report; **no GAN was trained** in this project.)*
5. S. Ren, K. He, R. Girshick, and J. Sun, "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks," *IEEE Trans. Pattern Analysis and Machine Intelligence*, vol. 39, no. 6, pp. 1137–1149, 2017.
6. K. He, G. Gkioxari, P. Dollár, and R. Girshick, "Mask R-CNN," *Proc. IEEE International Conference on Computer Vision (ICCV)*, 2017.
7. O. Ronneberger, P. Fischer, and T. Brox, "U-Net: Convolutional Networks for Biomedical Image Segmentation," *Proc. MICCAI*, 2015.
