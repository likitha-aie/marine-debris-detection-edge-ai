# Preprocessing Source Directory (`src/preprocessing/`)

**Status:** Missing original source files (not fabricated).

## Expected Original Files
- **Class Mapping / Dataset Filtering Script:** Script used to filter the 8,610 original SeaClear images (40 categories) down to 6,143 images across 18 selected debris subclasses, exclude the remaining 22 categories, consolidate into 5 generalized classes (`Plastic`, `Metal`, `Rope`, `Net`, `Rubber`), and export the 4,422 / 492 / 1,229 train/val/test split.
- **Physics-Based Image Enhancement Script (Config 2 — not WaterNet):** Deterministic implementation of LAB colour-space white balancing (`WB`), `CLAHE` on the luminance channel, and gamma correction. *(Exact `WB` parameters, CLAHE `clipLimit` / `tileGridSize`, and `gamma` value: **Not verified**.)*
- **GAN-Inspired Deterministic Enhancement Script (Config 3 — not an actual GAN):** Deterministic implementation of `CLAHE`, HSV colour-space augmentation, and sharpening convolution kernel (`K`). *(Exact CLAHE parameters, HSV scaling factors, and kernel `K` matrix: **Not verified**.)*
