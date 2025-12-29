### Dataset: LIDC-IDRI

This project utilizes the **Lung Image Database Consortium and Image Database Resource
Initiative (LIDC-IDRI)** dataset, which is widely recognized as the standard benchmark
for pulmonary nodule analysis.

#### Dataset Composition

- **Volume:**  
  1,018 patient studies containing thoracic CT scans and XML annotations.

- **Annotations:**  
  Markings provided by four experienced thoracic radiologists, including nodule contours
  and malignancy scores.

---

### Data Selection Criteria

To ensure high-quality training data for the binary classification task, the following
selection criteria are applied:

- **Nodule Size:**  
  Only nodules larger than **3 mm** are included, as they are radiologically significant.

- **Malignancy Scores:**  
  Radiologists assign a malignancy score ranging from **1 to 5**:
  - **Benign:** Scores **1** and **2**
  - **Malignant:** Scores **4** and **5**
  - **Excluded:** Score **3** (Indeterminate) is excluded to reduce label noise and improve
    model accuracy.

---

### Preprocessing Pipeline

A standardized **7-step preprocessing pipeline** is implemented to prepare raw DICOM data
for deep learning models.

1. **Load DICOM Images:**  
   Raw CT slices are loaded to construct the full 3D lung volume.

2. **Parse Annotations:**  
   XML files are parsed to extract nodule center coordinates *(x, y, z)* and malignancy
   labels.

3. **HU Normalization:**  
   Intensity values are clipped to a clinical lung window of **[-1000, 400] HU** and scaled
   to the **[0, 1]** range.

4. **Slice Selection:**  
   The axial slice containing the nodule center is identified. For the 2.5D approach,
   adjacent slices (typically **5–9**) are stacked as channels.

5. **Crop Nodule:**  
   A fixed-size patch (**64×64** or **128×128**) centered on the nodule is cropped to isolate
   the Region of Interest (ROI).

6. **Data Augmentation:**  
   Stochastic transformations such as **Flip, Rotation, Zoom, and Gaussian Noise** are
   applied during training to prevent overfitting.

7. **Save Processed Data:**  
   Processed patches are saved in **.png** or **.npy** format for efficient loading.

---

### Deep Learning Workflow

The system follows a sequential pipeline consisting of **segmentation, post-processing,
and classification**.

---

#### Stage 1: Segmentation

- **Model:**  
  SegResNet (MONAI implementation)

- **Input:**  
  Preprocessed full-slice images

- **Output:**  
  Binary mask delineating tumor boundaries

- **Purpose:**  
  Automatically localize lung nodules without manual intervention

---

#### Stage 2: Post-Processing and ROI Extraction

- **Operation:**  
  The binary segmentation mask is applied to the original image via element-wise
  multiplication.

- **Result:**  
  Background noise is eliminated, producing a clean ROI containing only tumor tissue.

---

#### Stage 3: Classification

- **Model:**  
  DenseNet121 adapted for **2.5D input**

- **Input:**  
  ROI images extracted from the segmentation stage

- **Output:**  
  Probability score for **Benign vs. Malignant**

- **Explainability:**  
  Integrated **Grad-CAM** generates heatmaps to visualize the decision-making process.

---

### Key Algorithms and Technologies

| Component | Technology / Algorithm | Description |
| :--- | :--- | :--- |
| **Framework** | **MONAI** | [cite_start]An end-to-end ecosystem for medical AI, handling everything from I/O to deployment. |
| **Preprocessing** | `monai.transforms` | [cite_start]Handles HU normalization, resampling (1mm³), and slice stacking. |
| **Segmentation Model** | **SegResNet** / UNet | [cite_start]Proven architectures for medical image segmentation. |
| **Classification Model** | **DenseNet121** | [cite_start]Chosen for its efficiency and strong feature propagation. |
| **Training Strategy** | **CacheDataset** | [cite_start]Caches data in memory to accelerate training epochs. |
| **Optimization** | **Mixed Precision** | [cite_start]Reduces memory usage and speeds up computation on GPUs. |
| **Evaluation Metrics** | Dice, IoU, ROC-AUC | [cite_start]Standard metrics for assessing segmentation and classification performance. |

