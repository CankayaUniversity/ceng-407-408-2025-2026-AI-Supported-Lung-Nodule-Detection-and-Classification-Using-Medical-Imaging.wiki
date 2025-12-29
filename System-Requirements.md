## System Requirements

This project relies on specific hardware and software configurations to efficiently
process medical images and train deep learning models for lung nodule analysis.

---

### Hardware Requirements

Due to the use of 2.5D/3D convolutional neural networks (CNNs) and large volumetric
medical imaging datasets, the following hardware components are recommended.

#### GPU

- **Requirement:** CUDA-enabled NVIDIA GPU
- **Recommendation:** High-performance NVIDIA GPU (e.g., RTX series)

**Reason:**  
Training 2.5D models requires significant GPU memory, although less than full 3D CNNs.

**Optimization:**  
The system employs **Mixed Precision Training**, which benefits from NVIDIA Tensor Cores
to accelerate training and reduce memory consumption.

---

#### System Memory (RAM)

- **Requirement:** 16 GB RAM or higher

**Reason:**  
The use of MONAI’s `CacheDataset` strategy loads preprocessed data into memory to
significantly accelerate training and validation.

---

#### Storage

- **Recommendation:** Solid State Drive (SSD)

**Reason:**  
Fast I/O performance is essential for efficiently loading and preprocessing large
collections of DICOM and NIfTI files.

---

### Software Requirements

The complete development pipeline is implemented within the Python ecosystem, with
MONAI serving as the primary medical AI framework.

- **Programming Language:** Python 3.8 or higher
- **Deep Learning Framework:** PyTorch (backend for MONAI)
- **Core Library:** MONAI (Medical Open Network for AI)

#### MONAI Modules Used

- `monai.transforms`
- `monai.networks`
- `monai.metrics`
- `monai.visualize`

---

### Data Formats

The system supports standard medical imaging formats:

- **DICOM** (Digital Imaging and Communications in Medicine)
- **NIfTI** (Neuroimaging Informatics Technology Initiative)

These formats ensure compatibility with clinical workflows and medical imaging tools.

---

### Visualization and Deployment Tools

To satisfy the requirement of clinical applicability, the system integrates with
widely used medical image visualization platforms.

#### 3D Slicer

- **Description:** Open-source software for medical image analysis
- **Usage:**  
  Integrated via **MONAI Label** to visualize AI-generated segmentation masks and
  heatmaps directly on patient scans.

---

#### OHIF Viewer

- **Description:** Web-based medical image viewer
- **Usage:**  
  Simulates a hospital PACS environment where radiologists can review malignancy
  probability scores produced by the AI model.

---

### Dataset Access

- **Dataset:** LIDC-IDRI
- **Source:** The Cancer Imaging Archive (TCIA)

**Access Conditions:**  
The dataset is publicly available but requires acceptance of the TCIA data usage
license prior to download.
