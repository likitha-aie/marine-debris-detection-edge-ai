# Experimental Results

## Evaluation Setup

All three configurations were evaluated on the held-out SeaClear test split (**1,229 images**) across five generalized debris classes (**Plastic**, **Metal**, **Rope**, **Net**, **Rubber**) after **50 training epochs** with **batch size 8**.

No actual WaterNet CNN and no adversarial GAN training were performed; Configuration 2 is **Physics-Based Image Enhancement** (`LAB WB + CLAHE + Gamma`), and Configuration 3 is **GAN-Inspired Deterministic Enhancement** (`CLAHE + HSV + Sharpening`).

---

## Quantitative Segmentation Results (Report Table II)

All metrics reported in `SCMDD_RoBo.pdf` Table II are listed below:

| Configuration | mAP@50 | mAP@50:95 | Precision | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Baseline (YOLOv8n)** | 0.764 | 0.550 | 0.832 | 0.674 | 0.740* |
| **2. Physics-Based Image Enhancement + YOLOv8n** | **0.946** | **0.721** | **0.945** | **0.909** | **0.927** |
| **3. GAN-Inspired Deterministic Enhancement + YOLOv8n** | 0.912 | 0.685 | 0.907 | 0.859 | 0.882 |

*\*Note: Report Table II prints `0.74` for Baseline F1-score, whereas Section VI-B2 text states `0.740`. Also note that computing the harmonic mean directly from aggregate Precision and Recall ($2 \times 0.832 \times 0.674 / (0.832 + 0.674)$) gives `0.7447`, suggesting reported F1 may derive from Ultralytics F1-curve peak or per-class averaging.*

---

## Unavailable Metrics (Clearly Marked)

The following metric breakdowns are **not present** in the research report or presentation and are **not invented**:

| Missing Breakdown | Availability |
| :--- | :--- |
| Per-class `mAP@50`, `mAP@50:95`, `Precision`, `Recall`, `F1-score` (`Plastic`, `Metal`, `Rope`, `Net`, `Rubber`) | **Not available in report** |
| Quantitative segmentation metrics on tank environments (`Clear_Water`, `Salt_Water`, `Salt_Blue_Water`) | **Not available in report** |
| Per-environment FPS / latency / CPU utilization breakdown | **Not available in report** |

---

## Relative Gains Over Baseline (Derived from Report Table II)

### Physics-Based Image Enhancement vs. Baseline
- **mAP@50:** $0.764 \rightarrow 0.946$ (**+0.182**, **+23.82%** relative)
- **mAP@50:95:** $0.550 \rightarrow 0.721$ (**+0.171**, **+31.09%** relative)
- **Precision:** $0.832 \rightarrow 0.945$ (**+0.113**, **+13.58%** relative)
- **Recall:** $0.674 \rightarrow 0.909$ (**+0.235**, **+34.87%** relative)
- **F1-score:** $0.740 \rightarrow 0.927$ (**+0.187**, **+25.27%** relative)

### GAN-Inspired Deterministic Enhancement vs. Baseline
- **mAP@50:** $0.764 \rightarrow 0.912$ (**+0.148**, **+19.37%** relative)
- **mAP@50:95:** $0.550 \rightarrow 0.685$ (**+0.135**, **+24.55%** relative)
- **Precision:** $0.832 \rightarrow 0.907$ (**+0.075**, **+9.01%** relative)
- **Recall:** $0.674 \rightarrow 0.859$ (**+0.185**, **+27.45%** relative)
- **F1-score:** $0.740 \rightarrow 0.882$ (**+0.142**, **+19.19%** relative)

---

## Qualitative & Analytical Findings (From Research Report)

1. **Baseline YOLOv8n:**  
   Achieved stable convergence and relatively high precision (0.832), indicating low false-positive rates on clear scenes, but suffered from lower recall (0.674) and mask-boundary misalignment under low contrast and colour distortion.
2. **Physics-Based Image Enhancement (`LAB WB + CLAHE + Gamma`):**  
   Delivered the highest accuracy across every reported metric. Correcting wavelength-dependent colour bias and local luminance contrast before backbone feature extraction substantially reduced missed detections (Recall +34.87% relative) and improved pixel-level boundary fidelity (`mAP@50:95 = 0.721`).
3. **GAN-Inspired Deterministic Enhancement (`CLAHE + HSV + Sharpening`):**  
   Improved detection confidence and mask sharpness over the baseline (`mAP@50 = 0.912`, `mAP@50:95 = 0.685`). However, under heavy turbidity, sharpening amplified background textures and introduced minor false positives, making it slightly less robust than physics-based correction.

---

## Missing Artifacts Needed for Full Reproducibility

- Raw training logs (`results.csv`) and hyperparameter dumps (`args.yaml`) in `experiments/`
- Confusion matrices (Report Figs. 5–7), PR curves (Report Figs. 8–10), F1-confidence curves (Report Figs. 11–13), and qualitative mask comparisons (Report Figs. 2–4) in `assets/results/`
- Per-class and per-water-condition quantitative benchmarks
