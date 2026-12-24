# OCT and OCTA-Based Alzheimer's Disease Detection Using 2D and 3D Deep Learning Models

This repository contains the implementation of a multi-modal deep learning framework for detecting Alzheimer's Disease (AD) using Optical Coherence Tomography (OCT) and OCT Angiography (OCTA) data. The project explores both 2D and 3D deep learning approaches to analyze retinal scans for early, non-invasive diagnosis of Alzheimer's Disease.

**Authors:** Gonca Kaplan, Sude Dilay Tunc, Busra Sahin  
**Affiliation:** Artificial Intelligence and Data Engineering, Computer and Informatics, ITU  
**Course:** YZV302E Deep Learning Term Project  
**Paper:** [Alzheimer-OCT Dataset and Detection of Alzheimer's Disease using Deep Learning](https://doi.org/10.1109/SIU71813.2026.11636401), IEEE SIU 2026  
**Dataset:** [Alzheimer-OCT (AOCT) on Aperta](https://doi.org/10.48623/aperta.287592)

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset Description](#dataset-description)
3. [Data Preparation](#data-preparation)
4. [Model Architectures](#model-architectures)
5. [Training Strategy](#training-strategy)
6. [Evaluation Metrics](#evaluation-metrics)
7. [Ethical Considerations](#ethical-considerations)
8. [Repository Structure](#repository-structure)
9. [Outcomes](#outcomes)
10. [References](#references)

---

## Project Overview

Alzheimer's Disease is a neurodegenerative disorder that also manifests in retinal changes. This project aims to develop a reliable deep learning framework that classifies subjects into Alzheimer's patients and healthy controls using retinal OCT/OCTA imaging. We employ a dual-approach methodology:

- **2D Analysis:** Using center slices extracted from OCT volumes
- **3D Analysis:** Using full OCT volumes converted into point clouds

The goal is to determine whether 3D analysis provides a significant diagnostic advantage over standard 2D analysis and to demonstrate the effectiveness of transfer learning from general retinal diseases to AD-specific classification.

---

## Dataset Description

### 1. OCTA-500 Dataset
- **Source:** Publicly available large-scale retinal dataset
- **Size:** 500 OCTA images
- **Classes:** Normal, CSC, CNV, AMD, DR, RVO, and Others
- **Purpose:** Pretraining 2D models to learn general retinal structures
- **Note:** Does not contain Alzheimer's class, but provides diverse retinal features

### 2. Antalya Alzheimer Dataset
- **Source:** Clinical collection from Antalya Training and Research Hospital (2023–2025)
- **Size:** 31 participants (25 AD patients, 6 healthy controls)
- **Content:** OCT volumes, demographic data
- **Ethical Compliance:** KVKK regulations, informed consent obtained, data anonymized

---

## Data Preparation

### 2D Data Preparation
For 2D models, we extract the center slice from each OCT volume. This provides a representative 2D cross-section of the retinal structure.

**Example of a Clean 2D B-scan (Center Slice):**  
<img src="assets/2dbscansampleclean.jpg" alt="Clean 2D B-scan" width="50%" />

### 3D Data Preparation
For 3D models, we convert the entire OCT volume into a point cloud representation, preserving spatial relationships between retinal layers. Xml files are extracted and converted to get the points of each 9 layers. Before training they will be downsampled and augmented(rigid transforms). The layer information will be given to the model as embedding.

**3D Point Cloud Representation of OCT Volume:**  
![3D Point Cloud](assets/3dpointcloudsample.png)

### Data Quality Challenges
Real clinical data often contains noise and artifacts. Below is an example of a poor-quality scan, illustrating the challenges in data collection, we had to eliminate them:

**Challenging Real-World Example (Poor Quality Scan):**  
<img src="assets/bad_bscan.jpg" alt="Bad Quality B-scan" width="50%" />

### Data Extraction & Anonymization
Clinical data was extracted from the Optavue application and subsequently anonymized to protect patient privacy. All personal identifiers were removed and replaced with unique codes. Detailed steps are documented [here](data_processing_anonymization.md).

---

## Model Architectures

### 2D Models (for center slice analysis)
1. **ResNet-50:** Standard CNN baseline for medical image classification
2. **Custom CNN:** Simplified convolutional network designed for retinal layer feature extraction
3. **Vision Transformer (ViT):** Captures long-range dependencies in retinal structures
4. **RetFound:** Foundation model pretrained on retinal images, fine-tuned for AD detection

### 3D Models (for point cloud analysis)
1. **PointNet++:** Processes unordered 3D point sets to capture geometric relationships within retinal layers

---

## Training Strategy

Given the limited size of the clinical dataset, we employ a two-stage transfer learning approach:

1. **Pretraining:** 2D and 3D models are pretrained on the OCTA-500 dataset (3 retinal disease classes)
2. **Fine-tuning:** Models are fine-tuned on the Antalya Alzheimer Dataset (AD vs. Healthy)

This strategy helps the models learn general retinal features before specializing in Alzheimer's-related changes.

---

## Evaluation Metrics

Models are evaluated using:
- Accuracy, Precision, Recall, F1-score
- Area Under the Curve (AUC)
- Confusion matrices for misclassification analysis
- 5-fold cross-validation for statistical reliability
- Optimizer comparison (SGD, Adam, Adabelief)

All models are compared with the same 5-fold cross-validation protocol, so 2D and 3D results can be compared (see [Outcomes](#outcomes)).

---

## Ethical Considerations

- All patient data is anonymized in compliance with KVKK regulations
- Informed consent was obtained during data collection
- Each patient is assigned a unique identifier to preserve privacy
- Data is used solely for research purposes

---

## Repository Structure

| Path | Contents |
|---|---|
| `antalya_data_preproc.ipynb` | Data cleaning, duplicate removal and exclusion of low-quality scans |
| `augmentation.ipynb` | 2D augmentation experiments on B-scans |
| `antalya2D/Resnet50/` | ResNet-50 fine-tuning with augmentation and test-time augmentation (TTA) |
| `antalya2D/CustomCnn/` | Custom CNN baseline and a regularised variant |
| `antalya2D/Vitlarge/` | ViT-Large: frozen, partially unfrozen, and gradient accumulation with SAM |
| `antalya2D/Retfound/` | RetFound foundation model, frozen and fine-tuned |
| `antalya2D/Ensemble4.ipynb` | Ensemble of the four 2D models |
| `resnet_modal/` | ResNet runs with 4-fold and 5-fold cross-validation |
| `3D_antalya/` | PointNet++ on layer point clouds: preprocessing, OCTA-500 pretraining, fine-tuning ([details](3D_antalya/README.md)) |
| `data_processing_anonymization.md` | Data extraction and anonymisation steps |
| `assets/` | Figures used in this README |

---

## Outcomes

Mean scores over the 5 cross-validation folds, as saved in the notebook outputs (AD vs. healthy control). Notebooks without saved outputs (Custom CNN, the ensemble, ViT-Large v3) are not listed.

| Model | Input | Accuracy | F1 | AUC | Notebook |
|---|---|---|---|---|---|
| ResNet-50 + augmentation + TTA | 2D center B-scan | 0.79 | 0.71 | **0.80** | `antalya2D/Resnet50/resnet50_aug3_v2.ipynb` |
| RetFound, fine-tuned | 2D center B-scan | – | 0.71 | 0.63 | `antalya2D/Retfound/no_overfit_newaug3_...ipynb` |
| RetFound, frozen | 2D center B-scan | – | 0.65 | 0.58 | `antalya2D/Retfound/retfound_frozen.ipynb` |
| ViT-Large | 2D center B-scan | – | 0.61 | 0.54 | `antalya2D/Vitlarge/vitlarge.ipynb` |
| ViT-Large, partially unfrozen | 2D center B-scan | – | 0.53 | 0.52 | `antalya2D/Vitlarge/vitlargev2_partialunfreeze.ipynb` |
| PointNet++ (layer embedding, OCTA-500 pretraining) | 3D layer point cloud | – | – | 0.77 | `3D_antalya/antalya3Dbest.ipynb` |

- With only 31 participants, fold-to-fold variance is large (for example, frozen RetFound AUC 0.58 ± 0.23), so differences of a few points are not significant.
- The CNN (ResNet-50) and the 3D PointNet++ reach similar AUC (0.80 and 0.77). The large transformer models (ViT-Large, RetFound) do not transfer well to this small dataset.

---

## References

- B. Şahin et al., "Alzheimer-OCT Dataset and Detection of Alzheimer's Disease using Deep Learning," *2026 34th Signal Processing and Communications Applications Conference (SIU)*, İstanbul, 2026. doi: [10.1109/SIU71813.2026.11636401](https://doi.org/10.1109/SIU71813.2026.11636401)
- "Layer-Embedded 3D PointNet++ for Retinal Disease Classification from OCT Point Clouds," *2026 11th International Conference on Computer Science and Engineering (UBMK)*, 2026. doi: [10.1109/UBMK71847.2026.11745271](https://doi.org/10.1109/UBMK71847.2026.11745271)
- Alzheimer-OCT (AOCT) Dataset, Aperta (TÜBİTAK ULAKBİM), 2026. doi: [10.48623/aperta.287592](https://doi.org/10.48623/aperta.287592)
- OCTA-500: M. Li et al., "OCTA-500: A retinal dataset for optical coherence tomography angiography study," *Medical Image Analysis*, 2024.
