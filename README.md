# GraniTR-2: Cross-Camera Granite Texture Dataset

## Overview

GraniTR-2 is a computer vision dataset designed for fine-grained granite tile classification under real-world camera variability. It is an extension of the **GraniTR dataset**, introduced in the following IEEE Access publication:

G. E. Bartos, S. Ünaldı and N. Yalçın,  
**“GraniTR: A Novel Dataset and Transfer Learning Approach for Multi-Class Granite Tile Classification,”**  
IEEE Access, 2026.  
DOI: 10.1109/ACCESS.2026.3705540  

Paper: https://ieeexplore.ieee.org/document/3705540

---

## GraniTR Dataset (v1)

The original GraniTR dataset contains 934 images across six granite classes collected at the Granitaş Granite Factory in Bilecik, Türkiye.

### Classes:
- Aksaray Yaylak  
- Ankara Fume  
- Balaban Green  
- Crema Imperial  
- Giresun Mink  
- Hisar Gray  

### Imaging Conditions:
Images were captured under varying indoor and outdoor conditions using multiple devices:

- Canon DSLR camera  
- Samsung Galaxy A50  
- Huawei Mate 20 Pro  

This variability introduces differences in resolution, aspect ratio, lighting, and color, making the dataset suitable for robust deep learning research.

👉 Original dataset: https://github.com/bartosgaye/graniteDataset

---

## Motivation for GraniTR-2

While GraniTR (v1) focuses on multi-device variability in mixed capture conditions, GraniTR-2 is designed specifically to study **cross-camera domain shift under controlled class consistency**.

This enables research in:

- Domain adaptation  
- Cross-device generalization  
- Robust texture recognition  
- Real-world deployment scenarios  

---

## Dataset Description (GraniTR-2)

GraniTR-2 contains images of the same six granite classes captured using two smartphone devices:

- Samsung Galaxy A50  
- Samsung Galaxy S24 Ultra  

This introduces a modern sensor shift scenario including:

- Differences in image signal processing (ISP)  
- Color tone and white balance variations  
- Sharpness and HDR processing differences  
- Resolution and compression artifacts  

---

## Preprocessing Pipeline

The dataset was processed using the following steps:

- Border cropping to remove irrelevant regions  
- Controlled downsampling for consistency  
- Patch-based image extraction  
- Structured dataset organization for reproducibility  

---

## Research Applications

GraniTR-2 is suitable for:

- Fine-grained material classification  
- Cross-camera domain adaptation  
- Robust texture recognition  
- CNN and Vision Transformer benchmarking  
- Lightweight model evaluation  
- Real-world industrial AI applications  

---

## Relationship to GraniTR (v1)

GraniTR-2 is an extension of:

https://github.com/bartosgaye/graniteDataset

While GraniTR (v1) focuses on general multi-device variability, GraniTR-2 introduces a **controlled cross-camera benchmark** for studying domain shift more explicitly.

---

## Accessing the Dataset

GraniTR-2 is distributed under a controlled access policy to ensure responsible academic and research use. To request access, users are encouraged to review the foundational research associated with the original GraniTR dataset:

### Related Publications (GraniTR v1)

- **Impact of Image Augmentation on Deep Learning-Based Classification of Granite Tiles**  
  G. E. Bartos, S. Ünaldı and N. Yalçın  
  2024 9th International Conference on Computer Science and Engineering (UBMK), Antalya, Türkiye, 2024  
  DOI: 10.1109/UBMK63289.2024.10773433  

- **Explaining Deep Learning Decisions for Granite Tile Classification Using Feature Visualization**  
  G. E. Bartos, S. Ünaldı, and N. Yalçın  
  2025 IEEE 18th International Symposium on Computational Intelligence and Informatics (CINTI), Budapest, Hungary  

- **GraniTR: A Novel Dataset and Transfer Learning Approach for Multi-Class Granite Tile Classification**  
  G. E. Bartos, S. Ünaldı and N. Yalçın  
  IEEE Access, 2026  
  DOI: 10.1109/ACCESS.2026.3705540  

---

### Dataset Access Request

After reviewing the above publications, you may request access to the GraniTR-2 dataset by contacting:

**Assistant Prof. Dr. Sibel Ünaldı**  
Email: sibel.unaldi@bilecik.edu.tr  
