# Problem Statement

## Environmental Context

Anthropogenic marine debris—including plastics, discarded fishing gear (ropes and nets), metals, and rubber—accumulates across coastal and seafloor ecosystems, threatening marine biodiversity through entanglement and ingestion, damaging habitats, and degrading into microplastics. Autonomous and remotely operated underwater monitoring systems require reliable computer vision pipelines to detect and segment debris for environmental mapping and targeted removal.

## Underwater Optical Challenges

Unlike terrestrial imaging, underwater visual perception is severely degraded by physical light propagation effects:

1. **Wavelength-Dependent Light Absorption:** Light intensity decays exponentially with propagation distance $d$ according to the Beer–Lambert law:
   $$I(d) = I_0 e^{-\beta d}$$
   Longer wavelengths (red) attenuate significantly faster than shorter wavelengths (blue and green), producing strong blue–green colour casts and loss of chromatic contrast.
2. **Forward and Backward Scattering:** Suspended organic and inorganic particles scatter light along the camera path:
   $$I_{\text{observed}} = I_{\text{direct}} + I_{\text{scattered}}$$
   This reduces local contrast, blurs object contours, and introduces veil/haze artifacts.
3. **Irregular Debris Morphology:** Marine litter often appears torn, folded, partially buried, or entangled. Bounding-box detection alone lacks the pixel-level contour precision needed for robotic grasping or accurate area estimation.

## Embedded Deployment Gap

High-capacity detectors and two-stage instance segmentation models (e.g., Mask R-CNN) or multi-module deep image restoration networks (e.g., learned WaterNet or full GANs) rely on dedicated GPUs and large memory budgets. Low-cost underwater monitoring platforms and small autonomous vehicles instead require:

- **Low parameter and FLOP footprint** compatible with ARM CPUs (e.g., Raspberry Pi 5).
- **Pixel-level instance segmentation** rather than coarse bounding boxes.
- **Resilience to optical degradation** without adding heavy learned restoration networks ahead of the detector.

This project addresses that gap by evaluating whether lightweight **deterministic preprocessing** coupled with **YOLOv8n Segmentation** delivers both high segmentation accuracy and stable embedded execution under simulated underwater distortions.
