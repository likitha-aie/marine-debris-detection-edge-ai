# Dataset Documentation

## Source Dataset: SeaClear Marine Debris Dataset

The project uses the publicly available **SeaClear Marine Debris Detection and Segmentation Dataset**, captured by remotely operated vehicles (ROVs) in natural underwater environments across multiple locations:
- **Croatia:** Bistrina, Jakljan, Lokrum, Slano
- **France:** Marseille

The imagery exhibits realistic underwater challenges including varying illumination, turbidity, colour attenuation, and motion-related obstructions.

## Dataset Filtering & Splits

| Stage / Split | Count | Notes |
| :--- | :---: | :--- |
| **Original Dataset** | 8,610 images | 40 original instance-level categories |
| **Selected Debris Subclasses** | 18 subclasses | Explicitly mapped into target classes in Report Table I |
| **Excluded / Unmapped Categories** | 22 categories | Non-debris target classes (marine animals, plants, ROV artifacts) or excluded classes; exact names **Not verified** |
| **Filtered Dataset** | 6,143 images | Retained after filtering and subclass selection |
| **Training Split** | 4,422 images | ~72.0% of filtered dataset |
| **Validation Split** | 492 images | ~8.0% of filtered dataset |
| **Testing Split** | 1,229 images | ~20.0% of filtered dataset |

*(Note: Original dataset files are excluded from this repository via `.gitignore`.)*

## Class Consolidation Funnel (40 → 18 → 5)

The consolidation process operates in three steps:

1. **40 Original Categories:** The raw SeaClear dataset defines 40 instance-level categories covering marine debris items alongside non-target categories—described in Report Section III-A as *"marine animals" (fish, starfish, sea urchins, sponges, and shells)*, *"underwater plants"*, and *"artifacts associated with ROVs."*
2. **Selection of 18 Debris Subclasses:** Report Table I identifies **18** specific debris subclasses selected for training and evaluation. Non-debris target labels were excluded, while marine animals and underwater plants remain visible in background scenes to preserve natural underwater realism. The remaining **22** original category names are not itemized in Report Table I and are **not invented** here (status: **Not verified**).
3. **Consolidation into 5 Generalized Material Classes:** To address severe instance scarcity across fine-grained debris subclasses, the 18 selected subclasses were grouped by material composition and visual resemblance into five generalized target classes.

### Original-to-Final Class Mapping (Verified from Report Table I)

| Final Generalized Class | Selected Original Subclasses Included (18 Total) | Subclass Count |
| :--- | :--- | :---: |
| **1. Plastic** | `tarp plastic`, `container plastic`, `bottle plastic`, `pipe plastic`, `cup plastic`, `bag plastic`, `sanitaries plastic`, `snack wrapper plastic`, `lid plastic` | 9 |
| **2. Metal** | `can metal`, `container middle size metal`, `wreckage metal`, `cable metal` | 4 |
| **3. Rope** | `rope fiber`, `rope plastic` | 2 |
| **4. Net** | `net plastic` | 1 |
| **5. Rubber** | `boot rubber`, `tire rubber` | 2 |

## Input Resolution Discrepancy (PPTX vs. PDF)

| Source | Stated Resolution Information | Status |
| :--- | :--- | :--- |
| **Presentation (`Marine Debris Detection using YOLO Segmentation.pptx`, Slide 7)** | States *"all images are provided at a resolution of 1920 × 1080."* | Unconfirmed by PDF report |
| **Research Report (`SCMDD_RoBo.pdf`, Section IV-A)** | States only that input images *"were maintained close to their native resolution"* and *"excessive resizing was avoided"*, without confirming `1920 × 1080` or reporting YOLO `imgsz`. | **Not verified** |
| **Edge Acquisition (`SCMDD_RoBo.pdf`, Section VII-A2)** | Specifies `640 × 480` capture resolution for the 1/4" CMOS USB camera on Raspberry Pi 5. | Verified for edge camera only |

Because the PDF report does not confirm uniform `1920 × 1080` dimensions across all dataset images or specify the training `imgsz`, the training/dataset image resolution is marked **Not verified** and it is **not assumed** that all dataset images were `1920 × 1080`.

## Annotation & Preprocessing Integrity

- Ground-truth **instance segmentation polygon/mask annotations** were preserved identically across all three experimental configurations.
- For **Physics-Based Image Enhancement** and **GAN-Inspired Deterministic Enhancement**, preprocessing modified RGB pixel values only, leaving mask coordinates and class labels unchanged.
