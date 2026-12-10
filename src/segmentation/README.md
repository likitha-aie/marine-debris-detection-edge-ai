# Segmentation Source Directory (`src/segmentation/`)

**Status:** Missing original source files (not fabricated).

## Expected Original Files
- **Dataset YAML Config:** Ultralytics dataset configuration (`data.yaml`) defining the 5 generalized classes (`Plastic`, `Metal`, `Rope`, `Net`, `Rubber`) and train/val/test paths.
- **YOLOv8n-seg Training Script / CLI Wrapper:** Training script or command configuration used across all three configurations (`epochs=50`, `batch=8`, base `yolov8n-seg` architecture). *(Exact optimizer, learning rate, scheduler, `imgsz`, and augmentation settings: **Not verified**.)*
- **Inference Script:** Batch/image inference script used for generating predictions on the 1,229-image test split.
