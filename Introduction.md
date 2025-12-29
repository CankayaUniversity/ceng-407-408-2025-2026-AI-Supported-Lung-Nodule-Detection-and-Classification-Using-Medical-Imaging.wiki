## Introduction

### Lung Cancer and Early Detection

Lung cancer remains the most frequently diagnosed malignancy and the leading cause of cancer related death worldwide. According to the World Health Organization, it accounts for nearly 1.8 million deaths in 2020 approximately one in five cancer fatalities[1]. Early detection through low dose computed tomography (LDCT) has significantly improved survival, as even small pulmonary nodules (<30 mm) can be detected in asymptomatic stages. Yet, radiologists face immense challenges: reviewing hundreds of CT slices per patient, differentiating between benign and malignant nodules with subtle appearance variations, and maintaining consistency across serial follow up scans. 

---

### Limitations of Manual Interpretation

Manual reading introduces subjective bias and inter observer variability, with reported discrepancies exceeding 20 % between readers in malignancy assessment tasks. Consequently, computer aided diagnosis (CAD) systems have been extensively researched to provide quantitative, reproducible, and explainable support for radiologists. Early diagnosis of lung cancer is critically important, as 5 year survival rates are significantly lower compared to other common cancers like breast and prostate cancer [3].

---

### Deep Learning-Based Analysis of CT Images 

Early deep learning approaches applied 2D convolutional neural networks (CNNs) directly to individual CT slices, leveraging architectures such as VGG, ResNet, and DenseNet. These methods achieved strong per slice performance but lacked volumetric awareness, failing to account for spatial continuity across slices. In contrast, 3D CNNs capture full contextual information by convolving over volumetric data, yet they demand substantial computational resources and large annotated datasets. 

---

### 2.5D Approaches in Lung Nodule Analysis

To balance these tradeoffs, researchers introduced 2.5D architectures, a hybrid approach in which a stack of consecutive CT slices (typically 3 to 11) is treated as input channels to a 2D network. This configuration captures local 3D context while maintaining the computational efficiency of 2D convolutions. Studies demonstrated that 2.5D models yield comparable or superior performance to 3D CNNs, particularly for small datasets and limited hardware environments. For instance, a 2.5D DenseNet model showed superior overall performance and discrimination compared to a 3D DenseNet and a size based logistic model when differentiating invasive pulmonary adenocarcinomas, achieving a diagnostic performance comparable to that of thoracic radiologists [2]. The 2.5D DenseNet, in this study, also demonstrated significantly higher specificity (88.2%) at equally high sensitivities (90%) [2]. 

---

### Challenges and Frameworks in Medical Imaging AI

Despite remarkable algorithmic progress, medical imaging imposes domain constraints not present in natural image AI, including variability in voxel spacing and anisotropic resolution, the requirement for intensity normalization in Hounsfield Units, specialized DICOM and NIfTI data structures, and strict ethical, regulatory, and explainability obligations. These constraints necessitate specialized AI frameworks that combine medical data handling, standardized preprocessing, reproducibility, and deployment readiness. Furthermore, while CNN models have been effective in feature extraction, studies suggest that they may sometimes be insufficient in this process, leading to the development of hybrid models utilizing attention blocks to overcome these limitations [3]. 

---

### Motivation for Framework Selection

Over the past five years, several frameworks such as MONAI, nnU-Net, and TorchIO have emerged. Among these, MONAI provides the most comprehensive ecosystem, covering the entire AI lifecycle from dataset preparation to model training, explainability visualization, and clinical deployment. Given these characteristics, this study exclusively employs MONAI to develop an explainable 2.5D deep learning framework for lung nodule malignancy classification. This choice ensures an end-to-end, standardized, and clinically translatable workflow that integrates seamlessly with medical data formats and radiology environments. 