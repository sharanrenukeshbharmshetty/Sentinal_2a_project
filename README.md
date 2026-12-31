# 🌾 DeepCrop AI: Sentinel-2A Satellite Crop Classification Platform

[![Code & Config Syntax Checks](https://github.com/sharanrenukeshbharmshetty/Sentinal_2a_project/actions/workflows/ci.yml/badge.svg)](https://github.com/sharanrenukeshbharmshetty/Sentinal_2a_project/actions/workflows/ci.yml)

> **A Multi-Sensor Ensemble Machine Learning Framework for High-Precision Crop Identification with Heuristic Input Validation.**
---
## 📌 Overview
**DeepCrop AI** is a full-stack, research-grade artificial intelligence platform designed to automate crop type identification and agricultural land monitoring using multispectral satellite data (specifically tailored to European Space Agency **Sentinel-2A** observations).
Traditional remote-sensing models often depend on resource-heavy deep learning architectures and blindly process any submitted imagery, leading to high false-positive rates on non-satellite inputs. **DeepCrop AI** solves this through a robust two-stage architecture:
1. **Pre-Classification Gatekeeper:** A hybrid validation mechanism (rule-based heuristic filters + binary ML classifier) that verifies image authenticity and filters out corrupted or non-satellite inputs.
2. **Spectral & Spatial Feature Pipeline:** Extraction of mathematical vegetation indices (NDVI, ExG), GLCM texture metrics, and color histograms, compressed via PCA into a high-signal feature space.
3. **Ensemble ML Classification:** A soft-voting ensemble combining **Random Forest** and **AdaBoost** to identify target crops (**Rice, Wheat, Maize, Cotton**) with high reliability and low latency.
---
## ✨ Key Highlights
- **🎯 High Classification Accuracy:** Achieves ~95.8% weighted accuracy across primary crop categories.
- **🛡️ Heuristic Input Gatekeeper:** Mathematical variance and spectral alignment checks reject invalid uploads (100% rejection rate on solid/non-satellite spoofs).
- **⚡ Lightweight Inference:** Sub-200ms prediction latency on standard CPU environments without requiring dedicated GPU infrastructure.
- **🌱 Explainable Agro-Intelligence:** Computes chlorophyll density (pseudo-NDVI), structural density, confidence intervals, and seasonal crop insights.
- **🖥️ Full-Stack Web Dashboard:** Features an interactive geospatial analysis interface with real-time probability charts, coordinate lookups, and visual diagnostics.
---
## ⚙️ How It Works

```mermaid
flowchart LR
    A[Upload image] --> B{Rule-based checks}
    B -- fail --> X[Rejected with a reason]
    B -- pass --> C{ML validator}
    C -- fail --> X
    C -- pass --> D[Extract features]
    D --> E[Scale + PCA]
    E --> F[Random Forest + AdaBoost<br/>soft voting]
    F --> G[Crop, confidence and growing info]
```

1. **Upload:** The user uploads a PNG, JPG, TIF or BMP image (up to 16 MB) on the Flask `/upload` page, or sends it to `POST /api/predict`.
2. **Rule-based checks:** The image is tested for size, color variance, saturation, sharpness, edge density, entropy, brightness and greenness. Images that fail, such as blank images or text screenshots, are rejected with a reason.
3. **ML validator:** A separate Random Forest model estimates whether the image looks like satellite imagery.
4. **Feature extraction:** The image is resized to 32×32. Color histograms, vegetation indices (pseudo-NDVI and ExG, calculated from RGB), edge, texture and 4×4 grid features are extracted, then scaled and reduced to 120 components with PCA.
5. **Classification:** Random Forest and AdaBoost each predict **Rice, Wheat, Maize or Cotton**. A soft-voting model averages their probabilities to give the final answer.
6. **Result:** The page shows the predicted crop, the confidence of each model, and details such as season, soil, weather and management tips.

> **Note:** The models are trained on 12,000 generated images that simulate 15 satellite sensors, not on real field data. The coordinate and global scan features in the React dashboard return simulated demo data.

---
## 🏗️ Architecture & Methodology

1. **Data Acquisition & Validation:** Accepts uploaded imagery and applies rule-based heuristic filters plus a trained binary validator (`train_satellite_validator.py`) before running crop classification.
2. **Feature Engineering (`feature_utils.py`, `ndvi_processor.py`):** Extracts spectral vegetation indices (NDVI, ExG), GLCM texture features, and color histograms.
3. **Ensemble Inference (`model_train.py`, `app.py`):** Combines Random Forest and AdaBoost predictions stored under `crop-classification-project/models/`.

---

## 📁 Project Structure

```text
crop-classification-project/
├── app.py                  # Flask backend API & inference server
├── feature_utils.py        # Spectral & texture feature extraction
├── ndvi_processor.py       # Vegetation index computation
├── model_train.py          # Ensemble model training pipeline
├── requirements.txt        # Python dependencies
├── models/                 # Serialized models & metrics JSON
├── templates/ & static/    # HTML templates and JS/CSS assets
└── frontend/               # React + TypeScript + Vite dashboard
```

---

## 🚀 Running Locally

1. Install the Python dependencies:
   ```bash
   cd crop-classification-project
   pip install -r requirements.txt
   ```
2. Train the models. This is needed once, because the trained `.pkl` files are not stored in the repository:
   ```bash
   python model_train.py
   python train_satellite_validator.py
   ```
3. Start the Flask backend, then open http://localhost:5000:
   ```bash
   python app.py
   ```
4. (Optional) Create sample images to upload. They are saved in `test_images/`:
   ```bash
   python generate_test_images.py
   ```
5. (Optional) Start the React dashboard:
   ```bash
   cd crop-classification-project/frontend
   npm install
   npm run dev
   ```

---

## 🛠️ Tech Stack

- **Backend & ML:** Flask, Scikit-Learn, NumPy, OpenCV, Pillow, Flask-CORS, Requests
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Framer Motion, Recharts, Mapbox GL
- **CI Checks:** GitHub Actions (`.github/workflows/ci.yml`) — Python syntax, JS syntax, and model metadata JSON validation
