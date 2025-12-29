
### System Design Overview

The LungXAI project offers an end-to-end, explainable deep learning pipeline for assessing
malignancy risks of lung nodules. The system is designed to process raw DICOM files and
provide clinically meaningful predictions along with visual explanations.

The project's core architecture is built on a **2.5D Hybrid Architecture**, which balances
computational efficiency with 3D spatial coupling. The entire development process, from
data preprocessing to result presentation, was carried out using the **MONAI (Medical Open
Network for AI)** ecosystem.

---

### Architecture: Why 2.5D?

Traditional 2D convolutional neural networks (CNNs) are volumetrically limited, while full
3D CNNs require very high computational resources. The 2.5D approach used in this project
allows the model to capture local 3D spatial context by combining several consecutive CT
slices.

- **Efficiency:**  
  Requires less GPU capacity and shorter training time compared to full 3D models.

- **Performance:**  
  Studies have shown that 2.5D models exhibit comparable or superior diagnostic performance
  compared to full 3D models.

---

### System Pipeline

The system consists of four main stages:

1. **Data Loading and Preprocessing**
2. **Segmentation**
3. **Classification**
4. **Explainability (XAI)**

*(The "Tumor Segmentation and Classification Processing Pipeline Flowchart" is presented
here.)*

---

### Data Loading and Preprocessing

This stage adapts raw medical imaging data to a format suitable for model input.

- **DICOM/NIfTI Loading:**  
  Raw data is loaded and reconstructed into 3D lung volumes.

- **HU Normalization:**  
  Image intensities are normalized in Hounsfield Unit (HU) range **[-1000, 400]** and scaled
  to **[0, 1]**.

- **Resampling:**  
  Voxel sizes are converted to isotropic **1 mm³** resolution.

- **Slice Selection and Stacking:**  
  2.5D stacks are created by combining nodule slices with adjacent slices.

- **Cropping:**  
  Processing is performed on **64×64** or **128×128** regions focused on the relevant
  region of interest (ROI).

---

### Segmentation (Tumor Detection)

The purpose of this module is to isolate the tumor region from the lung image.

- **Model:**  
  SegResNet (or UNet) architecture is used.

- **Output:**  
  The model generates a binary mask that defines the tumor region.

- **Post-Processing:**  
  The generated mask is multiplied element-wise with the original image to obtain an ROI
  containing tumor tissue while suppressing background structures.

---

### Classification (Malignancy Assessment)

This module uses the ROI outputs from the segmentation stage to predict malignancy.

- **Model:**  
  DenseNet121 adapted for 2.5D input channels.

- **Input:**  
  Preprocessed and cropped nodule patches.

- **Output:**  
  Binary classification result: **Benign** or **Malignant**.

---

### Explainability (XAI)

Model decisions are visualized to ensure clinical confidence and to address the "black box"
problem associated with deep learning systems.

- **Techniques:**  
  - Grad-CAM  
  - Integrated Gradients

- **Output:**  
  Heatmaps highlighting the regions where the model focuses during decision-making. These
  visualizations provide radiologists with insight into the model’s prediction rationale.
