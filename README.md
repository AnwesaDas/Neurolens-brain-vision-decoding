# 🧠 NeuroLens — Brain Encoding and Decoding of Visual Stimuli

An MSc dissertation project that builds deep learning models to **encode visual stimuli into predicted brain activity** and **decode/reconstruct images from neural signals** using fMRI neuroimaging data.

---

## 🎯 Project Overview

NeuroLens explores the intersection of computer vision and computational neuroscience. The project builds two complementary models:

- **Encoding Model** — Given a visual stimulus (image), predict the brain's fMRI response
- **Decoding Model** — Given a brain's fMRI signal, reconstruct what image the person was viewing

This work has applications in **brain-computer interfaces**, **neurological disorder diagnosis**, and **understanding how the human visual system processes information**.

> **Academic Context:** MSc Data Science Dissertation — University of Manchester (2024–2025)

---

## 🏗️ System Architecture

```
ENCODING PIPELINE
─────────────────
Visual Stimulus (Image)
        ↓
Pretrained CNN / ViT Feature Extractor
(ResNet / Vision Transformer)
        ↓
Transfer Learning — Visual Feature Vectors
        ↓
Ridge Regression per Voxel
        ↓
Predicted fMRI Brain Activity

DECODING PIPELINE
─────────────────
fMRI Brain Signal (voxels)
        ↓
Dimensionality Reduction (PCA)
        ↓
CNN / Transformer Decoder
        ↓
Reconstructed Visual Stimulus
```

---

## ✨ Key Features

- **Full preprocessing pipeline** for high-dimensional neuroimaging data (fMRI)
- **Motion correction, spatial normalisation, temporal filtering** — standard fMRI preprocessing
- **PCA-based dimensionality reduction** — reduces 100,000+ voxel space to tractable dimensions
- **Region of Interest (ROI) analysis** — focused on visual cortex regions V1, V2, V4, LOC
- **Transfer learning** — pretrained CNN models (ResNet50, VGG16) as visual feature extractors
- **Vision Transformer (ViT)** — captures global image context for improved encoding
- **Ridge regression encoding** — per-voxel regression with L2 regularisation
- **Systematic experimentation** — multiple architectures, ROIs, and regression methods compared
- **Cross-validation** — k-fold evaluation on limited fMRI dataset

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Deep Learning | PyTorch |
| Pretrained Models | torchvision (ResNet50, VGG16, ViT) |
| fMRI Processing | NumPy, SciPy, NiBabel |
| Machine Learning | Scikit-learn (Ridge Regression, PCA, Cross-validation) |
| Visualisation | Matplotlib, Seaborn |
| Data Handling | Pandas, NumPy |
| Language | Python 3.10+ |

---

## 🧪 Methodology

### 1. Data Preprocessing

Raw fMRI data undergoes a rigorous preprocessing pipeline:

| Step | Description |
|---|---|
| **Motion Correction** | Aligns brain volumes to reference — removes subject movement artefacts |
| **Spatial Normalisation** | Warps individual brain to MNI standard space for cross-subject analysis |
| **Temporal Filtering** | High-pass filter removes scanner drift; low-pass removes high-frequency noise |
| **Z-score Normalisation** | Standardises each voxel signal to zero mean, unit variance |
| **ROI Extraction** | Selects visual cortex regions (V1, V2, V4, LOC) to reduce dimensionality |

### 2. Visual Feature Extraction

- Used **pretrained CNN models** (ResNet50, VGG16) from ImageNet as fixed feature extractors
- Extracted intermediate layer activations — rich visual representations without training from scratch
- Also implemented **Vision Transformer (ViT)** — divides images into patches, applies self-attention
- Compared CNN vs ViT representations for predicting brain activity

### 3. Encoding Model

- **Input:** Visual feature vectors from CNN/ViT
- **Target:** fMRI voxel responses for each stimulus image
- **Model:** Ridge Regression — one regression per voxel
- **Regularisation:** L2 penalty prevents overfitting on limited fMRI data
- **Evaluation:** Pearson correlation between predicted and actual fMRI responses

### 4. Decoding Model

- **Input:** fMRI brain signals (preprocessed, PCA-compressed)
- **Target:** Reconstruct the original visual stimulus
- **Approach 1:** Feature decoding — predict CNN features from brain signals, retrieve matching image
- **Approach 2:** Direct reconstruction using learned decoder network
- **Evaluation:** Structural similarity (SSIM), perceptual similarity metrics

### 5. Dimensionality Reduction

- Raw fMRI: **100,000+ voxels** per timepoint
- Applied **PCA** to reduce to 200–500 principal components
- Retains maximum variance while removing noise dimensions
- Critical for making regression tractable on small neuroimaging datasets

---

## 📊 Experimental Setup

| Parameter | Value |
|---|---|
| Feature Extractors | ResNet50, VGG16, ViT-B/16 |
| Regression Methods | Ridge, Lasso, Elastic Net |
| Brain ROIs | V1, V2, V4, LOC, Whole-brain |
| PCA Components | 100, 200, 500 |
| Validation | k-fold cross-validation |
| Evaluation Metric | Pearson correlation (encoding), SSIM (decoding) |

---

## 🧠 Neuroscience Background

| Term | Explanation |
|---|---|
| **fMRI** | Functional MRI — measures brain activity via blood oxygenation (BOLD signal) |
| **BOLD Signal** | Blood Oxygen Level Dependent — indirect proxy for neural firing |
| **Voxel** | 3D equivalent of a pixel — smallest unit in a brain scan |
| **V1/V2/V4** | Visual cortex regions — process edges, shapes, colour, and complex objects |
| **LOC** | Lateral Occipital Complex — processes objects and shapes |
| **Encoding** | Image → Brain: predicting neural response to a stimulus |
| **Decoding** | Brain → Image: reconstructing what was seen from neural signals |

---

## 💡 Key Design Decisions

- **Transfer learning over training from scratch** — fMRI datasets are small (hundreds of trials). Pretrained CNN features provide rich visual representations without overfitting.
- **Ridge over OLS regression** — more voxels (features) than trials (samples) makes ordinary least squares ill-conditioned. Ridge regularisation is the standard solution in neural encoding literature.
- **Unique goods per document** — voxel-wise regression rather than a single global model captures the heterogeneous response profiles of different brain regions.
- **ViT alongside CNN** — CNNs capture local features; ViTs capture global context via self-attention. Comparing both reveals how different visual representations align with brain activity.

---

## 🔮 Future Work

- [ ] Integrate diffusion models for higher-quality image reconstruction
- [ ] Apply contrastive learning (CLIP-style) for improved brain-image alignment
- [ ] Extend to video stimuli and temporal brain dynamics
- [ ] Explore multi-subject generalisation using cross-subject transfer learning
- [ ] Deploy as interactive demo — input brain scan, see reconstructed image

---

## 📚 References

This work builds on established computational neuroscience literature including neural encoding/decoding benchmarks and standard fMRI preprocessing protocols.

---

## 👩‍💻 Author

**Anwesa Das** — MLOps & AI Engineer  
MSc Data Science, University of Manchester (2025)  
[GitHub](https://github.com/AnwesaDas) | [LinkedIn](https://linkedin.com/in/anwesa-das)

---

## 📄 License

MIT License
