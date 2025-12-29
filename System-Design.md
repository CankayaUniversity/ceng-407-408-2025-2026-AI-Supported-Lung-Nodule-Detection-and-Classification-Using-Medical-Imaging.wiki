System Design
Overview
The LungXai project offers an end-to-end, explainable deep learning pipeline for malignancy risks of lung nodules. The system is designed to process raw DICOM files to provide clinically meaningful predictions and visual descriptions.

The project's core architecture is built on a 2.5D Hybrid Architecture that balances programming system with 3D spatial coupling. The entire development process, from data preprocessing to presentation, was carried out using the MONAI (Medical Open Network for AI) ecosystem.

Architecture: Why 2.5D?
Traditional 2D CNNs are volumetrically deficient in remoteness, while full 3D CNNs require very high programming power. The 2.5D approach used in this project allows for local 3D coupling capture in the model by combining several consecutive CT slices.

Efficiency: Requires less GPU capacity and has a shorter training time compared to 3D models.

Performance: Studies have shown that 2.5D models exhibit comparable or superior diagnostic performance compared to full 3D models.

System Pipeline
The system basically consists of four main stages: Data Loading and Preprocessing, Segmentation, Classification, and Explainability (XAI).

(The "Tumor Segmentation and Classification Processing Pipeline Flowchart" image from your document is shown here)

1. Data Loading and Preprocessing
This is the stage of adapting raw treatment rates to the model.

DICOM/NIfTI Loading: Raw data is loaded and 3D lung volumes are created.

HU Normalization: Image images are normalized in Hounsfield Unit (HU) performance in the range [-1000, 400] and divided into 0-1 chunks.

Resampling: Voxel sizes are converted to isotropic 1 mm³.

Slice Selection and Stacking: 2.5D stacks are created by combining sections of nodules and adjacent sections.

Cropting: Processing is performed at 64x64 or 128x128 intervals focused on the relevant region (ROI).

2. Segmentation (Tumor Detection)
The purpose of this module is to isolate cells from the lung image.

Model: SegResNet (or UNet) architecture is used.

Option: The model generates a binary mask that defines the tumor region.

Post-Processing: The generated mask is multiplied by the original image (element-based multiplication) to obtain an ROI containing only tumor tissue and background noise.

3. Classification (Malignancy Assessment)
This module uses the ROI ratios from the segmentation stage to predict malignancy (good/poor ability).

Model: DenseNet121 (adapted for 2.5D input channels).

Input: Pre-processed and fragmented nodule patches (patches).

Output: Benign or Malignant signs.

4. Explainability (XAI)
Modeling decisions are visualized to ensure clinical confidence and overcome the "black box" problem.

Techniques: Grad-CAM, Integrated Gradients.

Output: Heat maps are generated showing the regions where the model focuses on decision-making. These maps provide radiologists with the decision ranges of their models.