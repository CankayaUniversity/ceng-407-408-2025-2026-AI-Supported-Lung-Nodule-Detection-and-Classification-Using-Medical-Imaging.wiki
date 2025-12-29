Implementation

1. Dataset: LIDC-IDRI
This project utilizes the Lung Image Database Consortium and Image Database Resource Initiative (LIDC-IDRI) dataset, widely recognized as the standard benchmark for pulmonary nodule analysis.

Dataset Composition
Volume: 1,018 patient studies containing thoracic CT scans and XML annotations.
Annotations: Markings provided by four experienced thoracic radiologists, including nodule contours and malignancy scores.

Data Selection Criteria
To ensure high-quality training data for the binary classification task:
Nodule Size: Only nodules > 3 mm are included, as they are radiologically significant
Malignancy Scores: Radiologists assign a score from 1 to 5.
Benign: Scores 1 and 2.
Malignant: Scores 4 and 5.
Excluded: Nodules with a score of 3 (Indeterminate) are excluded to prevent label noise and improve model accuracy.


2. Preprocessing Pipeline

We implemented a standardized 7-step preprocessing pipeline to prepare raw DICOM data for the deep learning models.

1.Load DICOM Images: Raw CT slices are loaded to construct the full 3D lung volume.
2.Parse Annotations: XML files are parsed to extract nodule center coordinates (x, y, z) and malignancy labels.
3.HU Normalization: Intensity values are clipped to a clinical lung window of [-1000, 400] HU and scaled to the [0, 1] range.
4.Slice Selection: The specific axial slice containing the nodule center is identified. For the 2.5D approach, adjacent slices (typically 5 to 9) are stacked as channels.
5.Crop Nodule: A fixed-size patch (e.g., 64x64 or 128x128) centered on the nodule is cropped to isolate the Region of Interest (ROI).
6.Data Augmentation: Stochastic transformations such as Flip, Rotation, Zoom, and Gaussian Noise are applied during training to prevent overfitting
7.Save: Processed patches are saved in .png or .npy format for efficient loading.


3. Deep Learning Workflow

The system follows a sequential pipeline consisting of segmentation, post-processing, and classification.

Stage 1: Segmentation

Model: SegResNet (MONAI implementation).

Input: Preprocessed full-slice images.

Output: A binary mask delineating the tumor boundaries.

Purpose: To automatically localize the nodule without manual intervention.


Stage 2: Post-Processing & ROI Extraction

Operation: The binary mask is applied to the original image via element-wise multiplication.


Result: Background noise is eliminated, resulting in a clean Region of Interest (ROI) containing only the tumor tissue.


Stage 3: Classification

Model: DenseNet121 (adapted for 2.5D input).

Input: The focused ROI images.

Output: Probability score for Benign vs. Malignant.


Explainability: Integrated Grad-CAM generates heatmaps to visualize the decision-making process.


4. Algorithms & Technologies
The following technologies and strategies were selected to optimize the pipeline:

### Key Algorithms & Technologies

| Component | Technology / Algorithm | Description |
| :--- | :--- | :--- |
| **Framework** | **MONAI** | [cite_start]An end-to-end ecosystem for medical AI, handling everything from I/O to deployment. |
| **Preprocessing** | `monai.transforms` | [cite_start]Handles HU normalization, resampling (1mm³), and slice stacking. |
| **Segmentation Model** | **SegResNet** / UNet | [cite_start]Proven architectures for medical image segmentation. |
| **Classification Model** | **DenseNet121** | [cite_start]Chosen for its efficiency and strong feature propagation. |
| **Training Strategy** | **CacheDataset** | [cite_start]Caches data in memory to accelerate training epochs. |
| **Optimization** | **Mixed Precision** | [cite_start]Reduces memory usage and speeds up computation on GPUs. |
| **Evaluation Metrics** | Dice, IoU, ROC-AUC | [cite_start]Standard metrics for assessing segmentation and classification performance. |

