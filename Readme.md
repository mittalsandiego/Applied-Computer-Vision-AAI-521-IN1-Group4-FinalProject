
## 1. Project Overview

### 1.1 Team Information

**Team Number:** 3
**Team Members:**

* Vinay Mittal
* Rahul S. Pawar
* Ramabhadran Sampath


**Team Leader / Representative:** Vinay Mittal
**Team GitHub Repository:** *https://github.com/mittalsandiego/Applied-Computer-Vision-AAI-521-IN1-Group4-FinalProject*


### 1.2 Project Title

*Image Segmentation on Satellite imagery*

### 1.3 Project Description and Objectives

This project focuses on the semantic segmentation of high-resolution aerial imagery using state-of-the-art deep learning techniques. The objective is to assign pixel-level semantic class labels to urban scenes captured via aerial photogrammetry. The project aims to develop, train, and evaluate segmentation models capable of distinguishing six key urban classes: buildings, impervious surfaces, low vegetation, trees, cars, and clutter/background.

Applications of this work span urban planning, infrastructure management, disaster response, land-use analysis, and remote sensing research.

---

## 2. Dataset Description

### 2.1 Dataset Source

**Dataset Name:** Semantic Segmentation of Aerial Imagery
**Source:** International Society for Photogrammetry and Remote Sensing (ISPRS) 2D Semantic Labeling Contest (Vaihingen and Potsdam sites).
**Link:** [https://www.kaggle.com/datasets/humansintheloop/semantic-segmentation-of-aerial-imagery](https://www.kaggle.com/datasets/humansintheloop/semantic-segmentation-of-aerial-imagery)

The dataset comprises orthorectified aerial images captured using multispectral cameras mounted on manned aircraft. Imagery includes IRRG (infrared-red-green) and RGB channels, with optional DSM layers.

### 2.2 Number of Images

* **Total:** 424 images
* **Vaihingen:** 187 images
* **Potsdam:** 237 images

The official split includes training, validation, and test sets. Kaggle’s downloadable version primarily includes training and validation images with annotated ground-truth masks.

### 2.3 Image Specifications

* **Formats:** Lossless TIFF images
* **Resolution:**

  * Potsdam: 5 cm per pixel
  * Vaihingen: Approximately 9 cm per pixel
* **Dimensions:**

  * Vaihingen: Approximately 512×512 to 2492×2090 pixels
  * Potsdam: Typically 6000×6000 pixels
* **Channels:** RGB or IRRG depending on site

### 2.4 Dataset Size

* **Compressed Archive:** ~18.5 GB
* **Uncompressed:** >30 GB

Dataset folders are structured by site, with separate directories for images and ground-truth masks.

### 2.5 Semantic Classes

Six urban land-cover classes are included:

1. Impervious surfaces
2. Buildings
3. Low vegetation
4. Trees
5. Cars
6. Clutter/background

Masks are grayscale TIFFs where pixel values represent class IDs.

---

## 3. Data Quality and Measurement

The imagery was captured using multispectral aerial cameras during clear-weather photogrammetry missions (circa 2010–2011). Orthorectification and geometric corrections were applied using GPS/IMU and ground-control data to produce true orthophotos with accurate spatial alignment.

Digital Surface Models (DSMs) were generated using dense image matching. Imagery tiles were cropped from larger flight strips to standardized dimensions. No post-processing enhancements were applied.

---

## 4. Known Data Issues

Although high-quality, the dataset includes several inherent challenges:

* **Boundary uncertainty:** Minor ambiguities in class boundaries; addressed by eroded ground truth masks and boundary-aware loss functions.
* **Class imbalance:** Rare classes (e.g., cars) require weighted loss functions or oversampling.
* **Shadows and occlusions:** Affect vegetation classification accuracy.
* **Partial objects on tile edges:** Due to fixed tile cropping.

These issues reflect realistic conditions in aerial remote-sensing tasks and are well-documented in ISPRS benchmarks.

---

## 5. Use in Research and Applications

The dataset is widely cited in computer vision and remote sensing literature, with over 500 publications leveraging it for benchmarking. It has been used in:

* Deep learning research (U-Net, DeepLab, Pyramid Networks, attention models)
* Urban reconstruction and GIS workflows
* Domain adaptation and cross-city generalization studies
* Competitions (ISPRS Semantic Labeling Contest)
* Open-source frameworks (MMSegmentation, SVL)

Its popularity stems from its diversity, multimodal data, and high annotation quality.

---

## 6. Feature Extraction and Modeling Plan

The project will follow a deep-learning-centric pipeline:

### 6.1 Input Processing

* Load RGB/IRRG tiles
* Normalize pixel intensities
* Apply data augmentation (rotations, flips, crops)
* Patch-based training for large images (e.g., 512×512 patches)

### 6.2 Encoder Architecture

* Pre-trained backbones (ResNet-50, EfficientNet)
* Early layers capture edges and textures
* Deeper layers capture semantic context
* Multi-scale feature fusion via Feature Pyramid Network (FPN)

### 6.3 Context Enhancement

* Optional DSM integration for height-based differentiation
* Atrous convolutions or pyramid pooling for global context

### 6.4 Decoder and Output

* U-Net-style skip connections
* Progressive upsampling
* Pixel-wise softmax outputs for six classes
* Loss functions: cross-entropy, focal, Dice, boundary-aware losses
* Evaluation metrics: mean IoU, overall accuracy, boundary-excluded metrics

Expected performance aligns with benchmark results (~75–80% mIoU).

---

## 7. Team Responsibilities

### 7.1 Rahul Pawar

* Meeting coordination
* Contribution to technical report
* Support in coding and model integration

### 7.2 Vinay Mittal

* Team leadership and communication
* Coding, integration, and debugging
* Model development and experimentation
* Documentation and final review

### 7.3 Ramabhadran Sampath

* Presentation and slide development
* Final project video creation
* Support in dataset preparation and preprocessing

---

## 8. Project Challenges and Roadblocks

* Large dataset size requiring high-performance storage and GPU compute
* Training inefficiencies with extremely high-resolution images
* Balancing model accuracy across imbalanced classes
* Managing boundary ambiguity and annotation noise
* Integrating multimodal data (RGB + DSM) efficiently

---

## 9. How to Use This Repository

1. Clone the repository:

   ```
   git clone https://github.com/mittalsandiego/Applied-Computer-Vision-AAI-521-IN1-Group4-FinalProject
   ```
2. Install dependencies:

   ```
   pip install -r requirements.txt
   ```
3. Download and extract the dataset from Kaggle.
4. Update dataset paths in the configuration file.
5. Run the training pipeline:

   ```
   python train.py
   ```
6. Evaluate the model:

   ```
   python evaluate.py
   ```

---

## 10. References

* ISPRS WG III/4 2D Semantic Labeling Contest
* Aerial image segmentation literature (2014–2025)
* Kaggle dataset documentation
* MMSegmentation and related frameworks

