System Requirements
This project relies on specific hardware and software configurations to handle medical image processing and deep learning model training efficiently.

1. Hardware Requirements
Since the project utilizes 3D/2.5D Convolutional Neural Networks (CNNs) and large volumetric datasets, a CUDA-enabled GPU is essential.

GPU: High-performance NVIDIA GPU is recommended.


Reason: Training 2.5D models requires significant VRAM, although less than full 3D models.



Optimization: The system uses Mixed Precision training, which benefits from NVIDIA Tensor Cores.

RAM: 16 GB or higher.


Reason: The CacheDataset strategy loads transformed data into memory to accelerate training speed.

Storage: SSD recommended.


Reason: Fast I/O is crucial for loading thousands of DICOM/NIfTI files during the preprocessing stage.

2. Software Prerequisites
The entire pipeline is built on the Python ecosystem, leveraging the MONAI framework for medical AI.


Programming Language: Python 3.8+ 


Deep Learning Framework: PyTorch (Backend for MONAI) 

Core Library: MONAI (Medical Open Network for AI)


Modules used: monai.transforms, monai.networks, monai.metrics, monai.visualize.


Data Formats: Support for DICOM and NIfTI standards.

3. Visualization & Deployment Tools
To fulfill the requirement of being a "clinically deployable" system, the project integrates with standard medical viewers.

3D Slicer: An open-source software for medical image analysis.


Usage: Used via MONAI Label to view AI-generated segmentation masks and heatmaps directly on patient scans.

OHIF Viewer: A web-based medical image viewer.


Usage: Simulates a hospital PACS environment where radiologists can review the AI's malignancy probability scores.

4. Dataset Access
LIDC-IDRI: Publicly available via The Cancer Imaging Archive (TCIA). Access requires acceptance of the data usage license.