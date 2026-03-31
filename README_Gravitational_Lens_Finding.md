# 🔭 Gravitational Lens Finding

## 📌 Overview
This project focuses on **detecting strong gravitational lenses** in large-scale astronomical surveys such as HSC-SSP. Strong lenses are rare astrophysical phenomena where a massive foreground object bends light from a background source, producing arcs or Einstein rings.

In wide-field surveys, the number of **non-lensed objects vastly outweighs true lenses**, leading to a major challenge:  
➡️ **high false positive rates in automated lens searches**

This project aims to address this using **deep learning-based lens finding algorithms** designed for real-world astronomical data.

---

## 🎯 Objectives
- Develop effective **lens detection models** for survey data  
- Handle **extreme class imbalance** in astronomical datasets  
- Evaluate models at **low false positive rate (FPR) regimes**  
- Analyze:
  - Detected lens candidates  
  - Common **false positives (contaminants)**  

---

## 🧠 Problem Statement
In datasets like HSC-SSP:
- The dataset is **extremely skewed**, with non-lensed objects vastly outnumbering true gravitational lenses  
- Standard metrics like accuracy become misleading  
- Practical usefulness depends on:
  - **Low False Positive Rate (FPR)**  
  - High **True Positive Rate (TPR)** at strict thresholds  

👉 The core challenge:  
**Design models that remain reliable under extreme imbalance and stringent operating conditions**

---

## 🏗️ Methodology

### Data Representation
- Multi-band astronomical images (e.g., **g, r, i filters**)  
- Input shape: `(3, 64, 64)`  
- Each band captures complementary physical information:
  - Blue bands → background arc features  
  - Red bands → foreground lens galaxy  

---

### Handling Class Imbalance
- Weighted sampling during training  
- Loss re-weighting (e.g., weighted binary cross-entropy)  
- Emphasis on:
  - Low-FPR performance  
  - Proper score calibration  

---

### Model Design
- Deep CNN-based architectures (e.g., EfficientNet, ResNet)  
- Transfer learning from pretrained models  
- Custom classification heads for binary prediction  

---

### Data Augmentation
Physically motivated augmentations:
- Rotations and flips (orientation invariance)  
- Mild affine transformations  
- Controlled noise injection  

Care is taken to preserve global morphology and avoid distortions that could remove lensing features.

---

### Training Strategy
- Freeze–unfreeze transfer learning  
- Adaptive optimizers (e.g., AdamW)  
- Learning rate scheduling  
- Mixed precision training for efficiency  

---

## 📊 Evaluation
Performance is evaluated using:
- **AUC (Area Under ROC Curve)**  
- **TPR at fixed FPR (e.g., 1%)**  
- Threshold and calibration analysis  

These metrics better reflect real-world performance than standard accuracy.

---

## 🔬 Project Scope

### Model Development
- Train models to convergence  
- Improve sensitivity at low FPR  
- Explore architectural and training improvements  

### Survey Application
- Apply trained models to wide-field survey data  
- Generate ranked **lens candidate lists**  

### Analysis
- Study characteristics of:
  - True lens candidates  
  - False positives (e.g., ring galaxies, spirals)  
- Understand model limitations and biases  

---

## 🌌 Scientific Relevance
Accurate identification of strong gravitational lenses contributes to:
- Understanding **dark matter distribution**  
- Constraining cosmological parameters (e.g., Hubble constant)  
- Discovering rare and scientifically valuable systems  

---

## 👤 Author
**Ananay Shiv**  
IIT Kharagpur  

---

## 📚 References
- Stein et al. (2022) — Self-supervised lens finding  
- Jacobs et al. (2019) — CNN-based lens detection  
- Lanusse et al. (2018) — DeepLens framework  
- Tan & Le (2019) — EfficientNet  

---

## 📝 License
This project is licensed under the MIT License.
