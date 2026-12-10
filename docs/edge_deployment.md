# Edge Deployment & Environmental Simulation

> **Deployment Scope:** Edge execution and environmental distortion trials were conducted in a **controlled laboratory water tank**, not in live open-ocean deployments.

---

## Raspberry Pi 5 Hardware Setup

| Component | Verified Specification |
| :--- | :--- |
| **Compute Platform** | Raspberry Pi 5 |
| **Processor** | Quad-core ARM Cortex-A76 @ 2.4 GHz (CPU-only, no external GPU/NPU) |
| **Memory** | 8 GB LPDDR4X RAM |
| **Camera Module** | 1/4" CMOS USB camera (USB 3.0 interface) |
| **Acquisition Resolution** | 640 × 480 pixels |
| **Storage** | 32 GB SanDisk microSD card (OS, model weights, image logs) |
| **Power Supply** | Regulated 5 V / 3 A adapter (100–240 V AC input) |

---

## Embedded Inference Performance (Report Table IV & Discrepancy Flag)

| Configuration | Throughput (FPS) | Inference Latency (s) | CPU Utilization (Table IV) | CPU Utilization (Section VII-D3) |
| :--- | :---: | :---: | :---: | :--- |
| **1. Baseline (YOLOv8n)** | **7.5** | **0.13** | 65% | Reported as ~63% average (**Requires verification**) |
| **2. Physics-Based Image Enhancement (YOLOv8n)** | 6.8 | 0.15 | 70% | Reported as ~63% average (**Requires verification**) |
| **3. GAN-Inspired Deterministic Enhancement (YOLOv8n)** | 6.5 | 0.16 | 72% | Reported as ~63% average (**Requires verification**) |

### Flagged CPU Utilization Inconsistency
- **Report Table IV (Page 10)** reports per-configuration CPU usage of **65%**, **70%**, and **72%**.
- **Report Section VII-D3 (Page 11)** states that CPU utilization *"on average, remained constant at about 63%."*
- **Status:** Flagged for verification against raw Raspberry Pi system profiling logs; neither figure is discarded or arbitrarily chosen.

### System Resource Observations
- **Memory Usage:** Remained below **2.2 GB** out of 8 GB available RAM during continuous inference, with zero memory overflows.
- **Thermal Stability:** No thermal throttling or processing stalls were observed during 120-second continuous trials.
- **Latency Overhead of Preprocessing:** Adding **Physics-Based Image Enhancement** (`LAB WB + CLAHE + Gamma`) added ~0.02 s per frame (7.5 → 6.8 FPS) while providing the highest offline accuracy (`0.946 mAP@50`).

---

## Environmental Distortion Simulation

To systematically test visual domain shift ($P_{\text{train}}(X) \neq P_{\text{deploy}}(X)$), three controlled water-tank environments were constructed:

| Condition | Simulation Method | Optical Effects Simulated |
| :--- | :--- | :--- |
| **1. Clear Water** | Freshwater reference | Low turbidity, minimal scattering, high light penetration |
| **2. Salt Water** | Sea salt dissolved in freshwater | Increased refractive index and moderate light attenuation |
| **3. Salt + Blue Water** | Saline water + blue dye | Elevated scattering, high turbidity, and strong red-channel spectral attenuation |

### Automated Capture & Logging Protocol
- **Sampling Interval:** Automated capture every **5 seconds** over a **120-second** window (~24 frames per condition per trial).
- **Real-Time Overlay:** Bounding boxes, instance masks, and confidence scores rendered per frame for qualitative evaluation.
- **Directory Organization:** Timestamped image outputs stored under:
  - `/Clear_Water/`
  - `/Salt_Water/`
  - `/Salt_Blue_Water/`

### Qualitative Findings Across Water Conditions
- **Clear Water:** Consistent frame rate and stable segmentation confidence.
- **Salt Water & Salt + Blue Water:** Minor confidence drops and slight frame-rate reductions due to scattering-induced visual complexity and domain shift between SeaClear ocean scenes and tank lighting, while system execution remained stable. *(Per-condition quantitative FPS/mAP tables are **Not available in report**.)*
