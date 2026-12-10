# Methodology & Experimental Configurations

## Controlled Experimental Design

To isolate the effect of underwater image enhancement on instance segmentation, all three experimental configurations share the exact same **YOLOv8n Segmentation** architecture, dataset splits (4,422 train / 492 val / 1,229 test), loss formulation, and training protocol. Only the **deterministic preprocessing operator** $P(\cdot)$ varies:

$$\hat{Y} = S(P(I))$$

where $I$ is the input underwater image and $S(\cdot)$ is the YOLOv8n Segmentation network.

```mermaid
flowchart TD
    I["Input Image I"]
    I --> C1["Config 1: P(I) = I (No Enhancement)"]
    I --> C2["Config 2: Physics-Based Image Enhancement (LAB WB -> CLAHE -> Gamma)"]
    I --> C3["Config 3: GAN-Inspired Deterministic Enhancement (CLAHE -> HSV -> Sharpening)"]
    C1 --> Y["Identical YOLOv8n-seg Training & Inference"]
    C2 --> Y
    C3 --> Y
```

---

## Non-Implementation Notice (WaterNet & GANs)

- **No actual WaterNet CNN was implemented or trained.** Although the report abstract mentions a "WaterNet-assisted model" and the slides refer to "WaterNet enhancement," Configuration 2 actually implements **Physics-Based Image Enhancement** (deterministic `LAB` white balancing, `CLAHE` on luminance, and gamma correction).
- **No actual GAN or adversarial training was performed.** Configuration 3 implements **GAN-Inspired Deterministic Enhancement** (`CLAHE`, `HSV` colour augmentation, and sharpening convolution) without any generator, discriminator, or adversarial objective.

---

## Configuration 1: Baseline YOLOv8n Segmentation

- **Preprocessing:** None ($P(I) = I$).
- **Objective:** Establish baseline segmentation accuracy and embedded runtime characteristics directly on raw SeaClear underwater images affected by light absorption, colour cast, and scattering.

---

## Configuration 2: Physics-Based Image Enhancement + YOLOv8n Segmentation

A **deterministic three-stage Physics-Based Image Enhancement pipeline** is applied prior to YOLOv8n segmentation:

$$I' = \Gamma(\text{CLAHE}(\text{WB}(I)))$$

1. **LAB Colour-Space White Balancing — $\text{WB}(\cdot)$:**  
   Converts the image to CIELAB colour space and balances chromatic channels (`a`, `b`) to compensate for wavelength-dependent red-channel attenuation and blue–green colour dominance.
2. **CLAHE on Luminance — $\text{CLAHE}(\cdot)$:**  
   Applies Contrast Limited Adaptive Histogram Equalization to the luminance (`L`) channel to restore local contrast under haze and turbidity without over-amplifying uniform noise.
3. **Gamma Correction — $\Gamma(\cdot)$:**  
   Applies nonlinear intensity mapping to adjust global brightness in low-light underwater regions:
   $$I_{\text{out}} = I_{\text{in}}^{1/\gamma}$$

**Preprocessing Constants:** White-balancing method details, CLAHE `clipLimit`, CLAHE `tileGridSize`, and gamma $\gamma$ value are **Not verified** (absent from the report and pending source code verification).

---

## Configuration 3: GAN-Inspired Deterministic Enhancement + YOLOv8n Segmentation

A **deterministic perceptual/contrast enhancement pipeline** (**GAN-Inspired Deterministic Enhancement**) is applied prior to segmentation:

$$I' = K * S(\text{CLAHE}(I))$$

1. **CLAHE:** Enhances local luminance contrast to separate debris from low-contrast seabed backgrounds.
2. **HSV-Based Colour Augmentation — $S(\cdot)$:** Adjusts saturation and brightness in HSV space to improve visual vibrancy under washed-out underwater lighting.
3. **Sharpening Convolution — $K$:** Convolves the image with a sharpening kernel to accentuate edge structures and debris contours.

**Rationale for Deterministic Pipeline:** A full Generative Adversarial Network (GAN) was not used because adversarial generators impose prohibitive latency and memory overhead for real-time execution on Raspberry Pi 5.

**Preprocessing Constants:** CLAHE `clipLimit` / `tileGridSize`, HSV saturation/brightness scaling factors, and sharpening kernel $K$ weights are **Not verified** (absent from the report and pending source code verification).

---

## Training Protocol & Hyperparameter Verification Status

| Parameter | Value / Verification Status |
| :--- | :--- |
| **Model** | YOLOv8n Segmentation (Ultralytics, identical across all 3 configurations) |
| **Epochs** | 50 |
| **Batch Size** | 8 |
| **Optimization Settings** | Report states "default optimization settings" (identical across configurations) |
| **Optimizer Name** | **Not verified** |
| **Initial / Final Learning Rate & Scheduler** | **Not verified** |
| **Momentum / Weight Decay** | **Not verified** |
| **Training Input Resolution (`imgsz`)** | **Not verified** (PPTX claims `1920 × 1080`; PDF states "close to native resolution") |
| **Built-in YOLO Data Augmentations** | **Not verified** |
| **Loss Weights ($\lambda_1, \lambda_2, \lambda_3$)** | **Not verified** |
| **Preprocessing Timing** | Applied to training images prior to training; identical pipeline applied at inference |
| **Annotation Handling** | Ground-truth segmentation masks remain unmodified across configurations |
