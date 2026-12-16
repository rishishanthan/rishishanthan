# Hey, I'm Rishi Shanthan 👋

**Data Scientist at DeepData | Data platforms & GenAI systems on GCP and Snowflake | From-scratch deep learning across CV, NLP and biometrics | Published co-author | Kaggle dataset author**

I'm a data and AI engineer with **2.5+ years** of hands-on experience across AI/ML internships, software engineering, nonprofit data science and, today, building data platforms and GenAI systems at **DeepData Inc.** I like owning the whole path — from a data contract and an Airflow DAG to a monitored Snowflake table, a RAG agent with measured retrieval quality, or a diffusion model written from scratch.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rishishanthan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rishishanthan)
[![Kaggle](https://img.shields.io/badge/Kaggle-rishishanthan-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://kaggle.com/rishishanthan)
[![Email](https://img.shields.io/badge/Email-rishishanthan@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rishishanthan@gmail.com)
[![HuggingFace](https://img.shields.io/badge/🤗_Live_App-Blackberry_Lime_Classifier-FFD21E?style=for-the-badge)](https://huggingface.co/spaces/brs13/blackberry-lime-classifier)

---

### 🛠️ What I'm working on now

**Data Scientist · DeepData Inc. (remote, Sep 2026 – present)**
- Architecting an internal **reference data platform + GenAI accelerator** on **GCP and Snowflake**: data contracts for 10 e-commerce source entities across 23 Bronze/Silver tables and views
- **Airflow on Cloud Composer** pipelines landing in GCS; consolidating per-table loads into one Snowflake session cut daily DAG runtime by **80%+** (8–15 min → 1–1.5 min)
- **11 Snowflake Dynamic Tables** for the Silver layer (dedupe, typing, lineage) reconciling 68,166 Bronze keys with zero rejected rows
- **88 Monte Carlo monitors** (freshness, volume, schema drift, field quality) across every table and DAG
- A **hybrid-retrieval RAG agent** (ChromaDB + BM25 with Reciprocal Rank Fusion, page-level citations): 100% hit rate@4 and zero false refusals on a 15-question golden set, traced with Arize Phoenix — connected to AI clients via **MCP**

<details>
<summary><b>💼 Earlier experience</b> (click to expand)</summary>

- **Data Scientist (Volunteer) · Community Dreams Foundation** (Oct 2025 – Sep 2026) — OpenHACCP NLP pipeline turning recipe text into structured HACCP food-safety plans (regex + rapidfuzz extractors, OpenAI fallback with versioned YAML prompts, ≥80% required-slot fill on a 10-product gold set); Virtual Energy Grid ETL into Supabase/Postgres and SARIMAX CO₂ forecasting
- **Associate Software Engineer · Quest Technologies** (Aug – Nov 2023) — ServiceNow e-learning system in JavaScript: late-penalty Business Rules, scheduled Zoom REST API meeting creation, attendance from Zoom exports
- **AI and Deep Learning Intern · TechieNest** (May 2022 – Jul 2023) — Python ML apps (breast-cancer classifier at 95% accuracy, NLP chatbot backend) served through Flask REST APIs
- **Research Assistant · IIT Bhubaneswar** (Aug 2021 – May 2023) — MATLAB/LAMMPS pipeline for Cu-Zr nanoglass molecular dynamics (B.Tech thesis)
</details>

---

### 🔧 Tech Stack

**Languages:** `Python` `SQL` `JavaScript` `R` `MATLAB` `C`  
**Data Engineering:** `Snowflake` `Apache Airflow` `Cloud Composer` `Google Cloud Storage` `PostgreSQL/Supabase` `Monte Carlo` · data contracts · medallion architecture · ETL/ELT  
**GenAI & LLMs:** RAG · `ChromaDB` · BM25 + RRF · `MCP` · `OpenAI API` · prompt engineering · retrieval evaluation · `OpenTelemetry` · `Arize Phoenix`  
**DL / ML:** `PyTorch` `TensorFlow` `scikit-learn` `XGBoost` · CNNs · LSTMs/GRUs · Transformers · Diffusion (DDIM) · Autoencoders  
**Computer Vision:** `OpenCV` · YOLO · face embeddings · biometrics (PAD) · medical imaging  
**Cloud & Tools:** `GCP` `AWS` `Docker` `Git` `Linux` `Flask` `Hugging Face`

---

### 🚀 Featured Projects

> Highlights below — [all 24 repos are listed further down](#-all-repositories)

| | Project | What I Built | Key Result |
|:--:|---|---|---|
| 🔐 | [**Face PAD (Anti-Spoofing)**](https://github.com/rishishanthan/face-pad-msu-mfsd) | Video-level face presentation-attack detection on MSU-MFSD (MobileNetV2): subject-disjoint splits, frame-to-video score aggregation, dev-split thresholds (EER, min-ACER, APCER-constrained) | ACER 0.029, Acc 98.1% |
| 🎨 | [**DDIM Inpainting**](https://github.com/rishishanthan/ddim-mnist-inpainting) | From-scratch UNet with self-attention, v-prediction, cosine schedule, EMA and deterministic DDIM sampling with data consistency | 14.41 dB PSNR on the masked region |
| 🏥 | [**Hospital Length of Stay**](https://github.com/rishishanthan/Hospital-Length-of-Stay-Prediction) | Four DL architectures (MLP, LSTM, attention, Word2Vec) predicting COVID-19 inpatient length of stay on 508 patients | Self-attention best, R² 0.52 |
| 🍇 | [**Blackberry-Lime Classifier**](https://github.com/rishishanthan/blackberry-lime-visual-classifier) | Original 6K-image dataset (published on Kaggle) + two-stage ResNet-18 classifier → [**Live App**](https://huggingface.co/spaces/brs13/blackberry-lime-classifier) | 100% / 99% accuracy |
| 🧠 | [**Transformer Sentiment Classifier**](https://github.com/rishishanthan/transformer-from-scratch-seq) | Hand-written embeddings and sinusoidal positional encoding on a 4-layer PyTorch Transformer encoder (8 heads), trained from random initialization on Yelp Polarity | 79% test accuracy |
| 📈 | [**LSTM Stock + VaR**](https://github.com/rishishanthan/lstm-stock-forecasting-with-var) | Next-day forecasting with Value-at-Risk quantification on Dropbox stock | MAPE 1.51%, R² 0.908 |
| 🧮 | [**From-Scratch MLP**](https://github.com/rishishanthan/handwritten-digits-and-faces-mlp) | Hand-coded forward pass, backpropagation and L2 regularization — no autograd. MNIST + CelebA faces | 95% / 85% test |
| 📷 | [**Camera Calibration**](https://github.com/rishishanthan/camera-geometry-calibration) | DLT + SVD camera calibration from scratch — intrinsic & extrinsic decomposition | Pure NumPy |

---

### 📄 Publication

**"Cardiovascular Disease Prediction using ML"** — *IJSREM, Vol. 07, Issue 08, Aug 2023*  
Co-authored · Cleveland Heart Disease DB · LogReg vs Random Forest · Flask web app  
[📎 View Paper](https://ijsrem.com/download/cardiovascular-disease-prediction-using-ml/)

---

### 📂 All Repositories

<details>
<summary><b>🧠 Deep Learning & Generative Models</b> (click to expand)</summary>

- [ddim-mnist-inpainting](https://github.com/rishishanthan/ddim-mnist-inpainting) — DDIM diffusion with a from-scratch UNet, v-prediction, EMA
- [transformer-from-scratch-seq](https://github.com/rishishanthan/transformer-from-scratch-seq) — Transformer encoder classifier on Yelp Polarity (hand-written embeddings and positional encoding, PyTorch encoder layers)
- [lstm-sentiment-analysis](https://github.com/rishishanthan/lstm-sentiment-analysis) — Baseline LSTM vs frozen-GloVe BiGRU on IMDB 50K (81.8%)
- [anomaly-detection-autoencoders](https://github.com/rishishanthan/anomaly-detection-autoencoders) — Dense autoencoder on NAB CloudWatch data
- [lstm-stock-forecasting-with-var](https://github.com/rishishanthan/lstm-stock-forecasting-with-var) — LSTM + Value-at-Risk on stock data
- [covid-mlp](https://github.com/rishishanthan/covid-mlp) — MLP on CDC COVID data (87.58%)
</details>

<details>
<summary><b>🏥 Healthcare AI</b> (click to expand)</summary>

- [Hospital-Length-of-Stay-Prediction](https://github.com/rishishanthan/Hospital-Length-of-Stay-Prediction) — MLP / LSTM / attention / Word2Vec models for COVID-19 inpatient length of stay
- [octmnist-retinal-disease-cnn](https://github.com/rishishanthan/octmnist-retinal-disease-cnn) — Retinal OCT disease CNN (91.3%)
- [predictive-health-assessment](https://github.com/rishishanthan/predictive-health-assessment) — K-Means health-risk stratification (R, 100K records)
</details>

<details>
<summary><b>👁️ Computer Vision & Biometrics</b> (click to expand)</summary>

- [face-pad-msu-mfsd](https://github.com/rishishanthan/face-pad-msu-mfsd) — Video-level face anti-spoofing (PAD)
- [faces-can-lie-identity-analysis](https://github.com/rishishanthan/faces-can-lie-identity-analysis) — Face embeddings + cosine-similarity identity analysis
- [traffic-object-detection-yolov3](https://github.com/rishishanthan/traffic-object-detection-yolov3) — Real-time YOLOv3 detection on traffic video
- [camera-geometry-calibration](https://github.com/rishishanthan/camera-geometry-calibration) — DLT camera calibration from scratch
- [rgb-channel-alignment](https://github.com/rishishanthan/rgb-channel-alignment) — ORB + RANSAC homography alignment
- [blackberry-lime-visual-classifier](https://github.com/rishishanthan/blackberry-lime-visual-classifier) — Original dataset + deployed app
- [vgg16-vs-resnet18-64x64](https://github.com/rishishanthan/vgg16-vs-resnet18-64x64) — From-scratch VGG vs ResNet
- [cnn-multiclass-28x28](https://github.com/rishishanthan/cnn-multiclass-28x28) — 36-class CNN, 3-optimizer comparison
</details>

<details>
<summary><b>📊 Classical ML (From Scratch)</b> (click to expand)</summary>

- [mnist-logreg-svm](https://github.com/rishishanthan/mnist-logreg-svm) — Hand-coded LogReg + Softmax + SVM sweep (98.32%)
- [lda-qda-ridge-regression](https://github.com/rishishanthan/lda-qda-ridge-regression) — LDA/QDA/Ridge from scratch
- [handwritten-digits-and-faces-mlp](https://github.com/rishishanthan/handwritten-digits-and-faces-mlp) — MLP with manual backprop
- [kmeans-farthest-first-init](https://github.com/rishishanthan/kmeans-farthest-first-init) — Farthest-first K-Means (3.4× speedup)
- [adult-census-income-prediction](https://github.com/rishishanthan/adult-census-income-prediction) — NB/DT/RF/XGBoost pipeline
</details>

<details>
<summary><b>🔬 Research & Numerical Methods</b> (click to expand)</summary>

- [nanoglass-md-preprocessor](https://github.com/rishishanthan/nanoglass-md-preprocessor) — MATLAB + LAMMPS for Cu-Zr nanoglass MD (B.Tech thesis)
- [Mini-Projects](https://github.com/rishishanthan/Mini-Projects) — Gauss-Newton, Monte Carlo/LHS, Newton-Raphson, ARIMA, time series
</details>

---

### 🎓 Education

**M.S., Engineering Science (Data Science)** — University at Buffalo (SUNY), 2024–2025  
**B.Tech, Minerals, Metallurgical and Materials Engineering** — IIT Bhubaneswar, 2019–2023

---

📫 Open to Data Scientist, ML Engineer, AI Engineer and Data Engineer roles — remote or anywhere in the US.

*Building data systems and models that see, think, and act intelligently.*
