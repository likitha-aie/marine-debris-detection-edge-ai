# Limitations & Future Scope

## Current Limitations

1. **Laboratory Tank Simulation vs. Live Ocean Deployment:**  
   All Raspberry Pi 5 camera experiments were carried out in a controlled experimental water tank. Live marine deployments introduce additional challenges including uncontrolled solar illumination, water currents, camera motion blur, depth-varying pressure/waterproofing requirements, and biofouling.

2. **Domain Shift Under Saline & Colour-Distorted Water:**  
   Models trained on the SeaClear dataset experienced confidence reductions when tested on tank-simulated salt and blue-dyed water, reflecting distribution mismatch ($P_{\text{train}}(X) \neq P_{\text{deploy}}(X)$) in background texture, lighting geometry, and novel object appearances.

3. **Noise Amplification in High Turbidity:**  
   While **GAN-Inspired Deterministic Enhancement** (`CLAHE + HSV + Sharpening`, Configuration 3) improved edge clarity in moderate scenes, it amplified suspended-particle textures in turbid water and produced minor false-positive detections.

4. **CPU-Only Inference Throughput:**  
   Running YOLOv8n-seg directly on the Raspberry Pi 5 ARM Cortex-A76 CPU achieved **6.5–7.5 FPS** (0.13–0.16 s latency). This supports slow inspection or periodic sampling but limits high-speed autonomous tracking without model quantization or runtime acceleration.

5. **Unresolved Report Discrepancies & Unavailable Metrics:**  
   - **CPU Utilization:** Table IV lists 65%, 70%, and 72%, while Section VII-D3 states ~63% average (**Requires verification**).
   - **Input Resolution:** PPTX Slide 7 states `1920 × 1080`, whereas PDF Section IV-A says "close to native resolution" without specifying dimensions (**Not verified**).
   - **Excluded Categories:** 18 of 40 original SeaClear subclasses are mapped in Table I; the remaining 22 category names are not itemized (**Not verified**).
   - **Missing Breakdowns:** Per-class metrics and per-water-tank quantitative mAP/F1/FPS breakdowns are **Not available in report**.

6. **Missing Codebase & Hyperparameter Provenance:**  
   Original Python training/inference scripts, exact OpenCV preprocessing parameters (CLAHE `clipLimit` / `tileGridSize`, gamma $\gamma$, HSV multipliers, sharpening kernel matrix $K$), and Ultralytics training hyperparameters (optimizer, learning rate, scheduler, `imgsz`, augmentations) are **Not verified** and not yet archived in this repository.

---

## Future Scope

1. **Edge Inference Acceleration:**  
   Export the trained YOLOv8n-seg weights to **ONNX Runtime**, **NCNN**, or **FP16/INT8 quantized formats** (or integrate an edge NPU/accelerator) to increase throughput beyond 6.5–7.5 FPS on Raspberry Pi 5.

2. **Environment-Aware Domain Adaptation:**  
   Fine-tune on synthetic optical augmentations and multi-turbidity tank imagery to narrow the domain gap across clear, saline, and heavily attenuated water profiles.

3. **Adaptive Enhancement Switching:**  
   Use lightweight water-quality estimation (e.g., colour cast or contrast metrics) to dynamically enable or tune `LAB WB + CLAHE + Gamma` parameters only when turbidity warrants it, saving CPU cycles in clear water.

4. **Real-World Underwater Housing & ROV Field Trials:**  
   Package the Raspberry Pi 5 and USB camera into a pressure-rated waterproof enclosure and validate end-to-end segmentation during shallow-water ROV field missions.

5. **Full Reproducibility Release:**  
   Archive the preprocessing modules, training configs, evaluation scripts, and per-class/per-environment benchmarks in `src/` and `experiments/`.
