# Edge Deployment Source Directory (`src/deployment/`)

**Status:** Missing original source files (not fabricated).

## Expected Original Files
- **Raspberry Pi 5 Live Capture & Inference Script:** Script interfacing with the 1/4" CMOS USB camera at `640x480`, applying optional preprocessing (Baseline / Physics-Based Image Enhancement / GAN-Inspired Deterministic Enhancement), running YOLOv8n-seg inference, overlaying masks/boxes/confidence scores, and capturing timestamped images every 5 seconds over 120 seconds into `/Clear_Water/`, `/Salt_Water/`, and `/Salt_Blue_Water/`.
- **System Resource Profiler / Benchmark Script:** Script measuring FPS, per-frame latency (`s`), CPU utilization (`%` — needed to reconcile Table IV `65%/70%/72%` vs. Section VII-D3 `~63%`), memory usage (`< 2.2 GB`), and temperature stability on Raspberry Pi 5.
