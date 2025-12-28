# 3D PointNet++ for Alzheimer's Detection on Antalya Dataset

This repository contains the implementation and training pipeline for a **3D PointNet++** model designed to classify Optical Coherence Tomography (OCT) data from the Antalya Dataset. The model discriminates between Alzheimer's Disease (AD) patients and Control (CN) subjects using 3D point cloud representations of retinal layers.

## Project Overview

The core objective of this project is to leverage 3D geometric deep learning to analyze retinal thickness and structural changes associated with Alzheimer's. The pipeline involves converting segmented OCT layers into 3D point clouds, initializing the model with weights transfer-learned from the OCTA500 dataset, and fine-tuning using advanced regularization techniques.

![3D Point Cloud Sample](assets/3dpointcloudsample.png)
*Figure 1: Sample visualization of a retinal point cloud used in this study.*

## Data Preprocessing

The raw data undergoes a rigorous cleaning and transformation process before training, as detailed in `antalya_data_preproc.ipynb`.

### 1. Data Cleaning
We perform strict quality control to ensure model robustness.
* **Duplicate Removal:** Duplicate entries based on patient ID are removed.
* **Quality Filtering:** A total of **8 low-quality scans** were identified and eliminated from the dataset to prevent noise injection.
    * *Excluded IDs:* `D6196_OS`, `K12563_OS`, `K14106_OD`, `K14106_OS`, `O13009_OD`, `O13009_OS`, `D11893_OD`, `D11893_OS`.

### 2. Point Cloud Conversion
* **Rigid Transforms:** When converting the volumetric data to point clouds, rigid transformations were applied to standardize the orientation and alignment of the retinal surfaces.
* **Sampling:** The point clouds are resampled to a fixed size of **1024 points** per sample during training.
* **Feature Engineering:** anatomical layer IDs are embedded as features alongside the spatial (XYZ) coordinates.
* 
![3D Downsampled Point Cloud](assets/3ddownsampled.png)
*Figure 1: Sample visualization of a retinal point cloud downsampled to 1024 points.*
## Model Architecture

We utilize a **PointNet++** architecture (SSG - Single Scale Grouping) optimized for small-scale point clouds.

* **Input:** $N=1024$ points with features (XYZ coords + Layer Embeddings).
* **Set Abstraction Levels:**
    1.  **SA1:** Downsamples to 512 points (Radius: 0.2).
    2.  **SA2:** Downsamples to 128 points (Radius: 0.4).
    3.  **SA3 (Global):** Global pooling to a single feature vector.
* **Classification Head:** A multi-layer perceptron (MLP) with Batch Normalization and Dropout ($p=0.5$).

## Training Strategy

To overcome the limited size of the Antalya dataset, we employed a **Transfer Learning** strategy using the larger OCTA500 dataset.

### Weight Initialization via Linear Mode Connectivity
To obtain the most robust initialization weights, the model was first trained on the OCTA500 dataset using 5-fold cross-validation. We experimented with three weight saving strategies:
1.  Saving weights from the best performing fold (Fold 4).
2.  Training on all data (no validation/test split).
3.  **Linear Mode Connectivity (LMC):** Averaging the weights of all 5 folds.

**Result:** Extensive experiments demonstrated that weights obtained via **Linear Mode Connectivity** yielded the best fine-tuning performance on the Antalya dataset.

### Hyperparameters & Optimization
* **Optimizer:** `AdaBelief` (Learning Rate: 0.00015, Weight Decay: 0.05).
* **Loss Function:** `Focal Loss` ($\gamma=2.0$, $\alpha=1.0$) with label smoothing (0.15) to handle class imbalance.
* **Scheduler:** `ReduceLROnPlateau` monitoring the Test Time Augmentation (TTA) AUC.

### Advanced Regularization
* **Point MixUp:** Interpolates between point clouds and labels (using a Beta distribution) during training to enforce linear behavior in-between training examples.
* **Augmentation:**
    * **Random Jitter:** Gaussian noise added to point coordinates.
    * **Cutout (Drop Chunk):** Randomly drops 15% of the spatial chunk of the macula to force the model to learn global features.

## Evaluation

The model evaluation is performed using **5-fold Cross-Validation**.

### Test Time Augmentation (TTA)
To ensure reliable predictions, we utilize an offline TTA approach:
1.  Multiple augmented views of test samples are passed through the model.
2.  Predictions are aggregated using **Soft Voting** (averaging probabilities) grouped by the base Patient ID.
3.  Final metrics (Accuracy, Precision, Recall, F1, AUC) are calculated on these aggregated predictions.

## Results

Through rigorous 5-fold cross-validation, the model achieved a **Mean AUC of 0.77**. 

Given the constraints of the dataset—specifically the limited sample size and the presence of noise artifacts—this performance is considered highly promising. It demonstrates that the proposed pipeline, utilizing Linear Mode Connectivity and rigorous preprocessing, effectively extracts diagnostic features from 3D retinal point clouds despite data challenges.

## File Structure

* `antalya_data_preproc.ipynb`: Handles data cleaning, duplicate removal, and exclusion of bad scans.
* `antalya3Dbest.ipynb`: Contains the PointNet++ model definition, the custom `PointCloudDataset` class, and the training loop with AdaBelief, Focal Loss, and MixUp.
