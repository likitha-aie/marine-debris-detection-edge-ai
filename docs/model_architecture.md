# Model Architecture

## YOLOv8n Segmentation

All three experimental configurations employ **YOLOv8n Segmentation** (`yolov8n-seg` from Ultralytics), the nano-scale single-stage instance segmentation variant selected for low memory footprint and real-time CPU viability on embedded ARM hardware.

| Architectural Property | Reported Specification |
| :--- | :--- |
| **Model Family** | Ultralytics YOLOv8 Segmentation (Nano) |
| **Parameters ($N_p$)** | ~3.2 million |
| **Computational Complexity** | 8.7 GFLOPs |
| **Output Predictions** | Bounding boxes, class probabilities (5 classes), pixel-level instance masks |
| **Input Dimensions ($H \times W$)** | **Not verified** for training (PPTX states `1920 × 1080`; PDF states "close to native resolution"); `640 × 480` for Raspberry Pi USB camera |

## Structural Formulation

For an input image $I \in \mathbb{R}^{H \times W \times 3}$ (or preprocessed image $I' = P(I)$), the network operates in three stages:

1. **Backbone Network — $B(\cdot)$:**  
   Extracts hierarchical multi-scale spatial and semantic feature representations through convolutional layers and residual bottleneck blocks:
   $$F = B(I')$$

2. **Neck Module — $N(\cdot)$:**  
   Performs multi-scale feature pyramid aggregation to fuse fine spatial details (critical for thin ropes and nets) with higher-level semantic context:
   $$F_{\text{agg}} = N(F)$$

3. **Segmentation Head — $H(\cdot)$:**  
   Jointly predicts bounding-box coordinates, class probabilities across the 5 marine debris categories, and instance segmentation masks:
   $$\hat{Y} = H(F_{\text{agg}})$$

```mermaid
flowchart LR
    IN["Preprocessed Image I' (H x W x 3)"] --> BB["Backbone B(.)"]
    BB --> NK["Multi-Scale Feature Neck N(.)"]
    NK --> HD["Segmentation Head H(.)"]
    HD --> BOX["Bounding Boxes"]
    HD --> CLS["5-Class Probabilities"]
    HD --> MSK["Pixel-Level Instance Masks"]
```

## Multi-Task Loss Function

During training, YOLOv8n Segmentation optimizes a composite objective combining box localization, classification, and mask segmentation errors:

$$L = \lambda_1 L_{\text{box}} + \lambda_2 L_{\text{cls}} + \lambda_3 L_{\text{mask}}$$

where:
- $L_{\text{box}}$ penalizes bounding-box regression error,
- $L_{\text{cls}}$ penalizes debris class prediction error,
- $L_{\text{mask}}$ evaluates pixel-level instance mask alignment.

*(Note: Exact loss weights $\lambda_1, \lambda_2, \lambda_3$ are **Not verified** from source training configs.)*

## Design Rationale for Embedded Deployment

### Why Instance Segmentation Instead of Bounding-Box Detection?
Marine debris items—such as torn plastic sheets, entangled nets, and coiled ropes—exhibit irregular, non-rectangular geometries. Pixel-level masks provide exact object boundaries needed for robotic grasping and debris area estimation while suppressing background seabed pixels.

### Why Preprocessing Rather Than Deeper Backbones?
Computational cost scales approximately with parameter count and FLOPs ($C \propto N_p \times \text{FLOPs}$). Increasing model size (e.g., to YOLOv8m/l or Mask R-CNN) or running a learned restoration CNN/GAN ahead of the detector would exceed the real-time latency budget on a Raspberry Pi 5 CPU without GPU acceleration. Enhancing input visibility through lightweight deterministic preprocessing preserves the compact YOLOv8n-seg footprint while improving feature separability in $B(I')$.
