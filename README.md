<h1 align="center">Rishi Shanthan Bhagavatham</h1>

<p align="center">
  <b>Machine Learning Engineer</b> &nbsp;·&nbsp; Data Scientist at DeepData Inc. &nbsp;·&nbsp; Buffalo, NY
</p>

<p align="center">
  I build and train models from scratch, and the data platforms and GenAI systems they run on.
</p>

<p align="center">
  <a href="https://linkedin.com/in/rishishanthan"><img src="https://img.shields.io/badge/LinkedIn-rishishanthan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://kaggle.com/rishishanthan"><img src="https://img.shields.io/badge/Kaggle-rishishanthan-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"></a>
  <a href="mailto:rishishanthan@gmail.com"><img src="https://img.shields.io/badge/Email-rishishanthan%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://huggingface.co/spaces/brs13/blackberry-lime-classifier"><img src="https://img.shields.io/badge/Live%20demo-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Live demo on Hugging Face"></a>
</p>

---

### About

I'm a machine learning engineer with **2.5+ years** of experience across an AI internship, software engineering, nonprofit data science and, today, production data and GenAI work at **DeepData Inc.**

- **Model building:** diffusion models, attention and CNNs written and trained from scratch in PyTorch, and a neural network with backpropagation written by hand in NumPy.
- **ML systems:** orchestrated pipelines on GCP and Snowflake, monitored end to end, and a RAG agent traced to find where its latency really comes from.
- **Evaluation first:** golden-set benchmarks, leak-free splits and honest thresholds, so results hold up.
- **Coursework depth:** deep learning, computer vision and machine learning at the University at Buffalo, including GANs and reinforcement learning.

**Open to** ML Engineer, AI Engineer, Data Scientist and AI infrastructure roles, remote or anywhere in the US.

---

### Experience

| Role | Organization | Dates |
|---|---|---|
| **Data Scientist** | DeepData Inc. (remote) | Sep 2026 – present |
| **Data Scientist** (volunteer) | Community Dreams Foundation (remote) | Oct 2025 – Sep 2026 |
| **Associate Software Engineer** | Quest Technologies, Hyderabad | Aug 2023 – Nov 2023 |
| **AI and Deep Learning Intern** | TechieNest (remote) | May 2022 – Jul 2023 |
| **Undergraduate Research Assistant** | IIT Bhubaneswar | Aug 2021 – May 2023 |

<details>
<summary><b>What I'm building at DeepData</b></summary>
<br>

- A reference **data platform and GenAI accelerator** on GCP and Snowflake: data contracts for 10 e-commerce source entities across 23 Bronze/Silver tables and views.
- **Airflow on Cloud Composer** pipelines landing in GCS. Consolidating per-table loads into one Snowflake session cut daily DAG runtime by **over 80%** (8–15 min to 1–1.5 min).
- **11 Snowflake Dynamic Tables** for the Silver layer, reconciling 68,166 Bronze keys with zero rejected rows, and **88 Monte Carlo monitors** across every table and DAG.
- A **hybrid-retrieval RAG agent** (ChromaDB + BM25 with Reciprocal Rank Fusion, page-level citations): 100% hit rate@4 and zero false refusals on a 15-question golden set. Arize Phoenix traces showed LLM generation, not retrieval, drove latency. Connected to AI clients through **MCP**.

</details>

<details>
<summary><b>Earlier work</b></summary>
<br>

- **Community Dreams Foundation:** an NLP pipeline that turns recipe text into structured HACCP food-safety plans (regex and rapidfuzz extractors with an OpenAI fallback on versioned YAML prompts; at least 80% required-slot fill on a 10-product gold set), plus Virtual Energy Grid ETL into Supabase/Postgres and SARIMAX CO₂ forecasting.
- **Quest Technologies:** a ServiceNow e-learning system in JavaScript with late-penalty Business Rules and Zoom REST API class scheduling.
- **TechieNest:** Python ML apps (a 95%-accuracy breast-cancer classifier and an NLP chatbot backend) served through Flask REST APIs.
- **IIT Bhubaneswar:** a MATLAB/LAMMPS pipeline for Cu-Zr nanoglass molecular dynamics (B.Tech thesis).

</details>

---

### Selected work

| Project | What it shows | Result |
|---|---|---|
| [**Face Presentation Attack Detection**](https://github.com/rishishanthan/face-pad-msu-mfsd) | Video-level anti-spoofing on MSU-MFSD with MobileNetV2 trained from scratch, subject-disjoint splits and thresholds chosen on the dev split | ACER 0.029, accuracy 98.1% |
| [**DDIM Inpainting**](https://github.com/rishishanthan/ddim-mnist-inpainting) | Time-conditioned UNet with self-attention, v-prediction, cosine schedule and EMA, all from scratch; DDIM sampling in 100 instead of 400 steps | 14.41 dB masked-region PSNR |
| [**Hospital Length of Stay**](https://github.com/rishishanthan/Hospital-Length-of-Stay-Prediction) | MLP, LSTM, self-attention and Word2Vec models for COVID-19 inpatients (508 patients, 58 clinical features) | Self-attention best, R² 0.52 |
| [**Blackberry-Lime Classifier**](https://github.com/rishishanthan/blackberry-lime-visual-classifier) | My own 6,000-image dataset (published on Kaggle) and a two-stage ResNet-18 classifier, served as a [live app](https://huggingface.co/spaces/brs13/blackberry-lime-classifier) | 100% / 99% accuracy |
| [**Neural Network from Scratch**](https://github.com/rishishanthan/handwritten-digits-and-faces-mlp) | Forward pass, backpropagation and L2 regularization written by hand in NumPy, no autograd; MNIST and CelebA | 95% / 85% test accuracy |
| [**Transformer Sentiment Classifier**](https://github.com/rishishanthan/transformer-from-scratch-seq) | Hand-written embeddings and sinusoidal positional encoding on a 4-layer PyTorch Transformer encoder, trained from random initialization on Yelp Polarity | 79% test accuracy |
| [**LSTM Stock Forecasting + VaR**](https://github.com/rishishanthan/lstm-stock-forecasting-with-var) | Next-day close forecasting for Dropbox stock with a compact LSTM and a 1-day 95% Value-at-Risk estimate | MAPE 1.51%, R² 0.908 |
| [**Camera Calibration**](https://github.com/rishishanthan/camera-geometry-calibration) | Direct Linear Transform and SVD written in NumPy to recover intrinsic and extrinsic camera parameters | From-scratch DLT |

---

### Toolbox

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)

**Machine learning** &nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**GenAI** &nbsp;
![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-ChromaDB%20%2B%20BM25-2E7D32?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-555555?style=flat-square)
![Arize Phoenix](https://img.shields.io/badge/Tracing-OpenTelemetry%20%2B%20Phoenix-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)

**Data and cloud** &nbsp;
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

**Engineering** &nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

---

### Publication and data

- **"Cardiovascular Disease Prediction using ML"**, co-author, *IJSREM*, Vol. 7, Issue 8, Aug 2023. Logistic regression and random forest on the Cleveland Heart Disease data, with a Flask web app. [Read the paper](https://ijsrem.com/download/cardiovascular-disease-prediction-using-ml/)
- **Lime and Blackberry Image Classification Dataset**: about 6,000 images I collected and labeled, published on [Kaggle](https://www.kaggle.com/datasets/rishishanthan/lime-and-blackberry-image-classification-dataset).

---

### All repositories

<details>
<summary><b>Deep learning and generative models</b></summary>
<br>

- [ddim-mnist-inpainting](https://github.com/rishishanthan/ddim-mnist-inpainting): DDIM diffusion with a from-scratch UNet, v-prediction and EMA
- [transformer-from-scratch-seq](https://github.com/rishishanthan/transformer-from-scratch-seq): Transformer encoder classifier on Yelp Polarity (hand-written embeddings and positional encoding, PyTorch encoder layers)
- [lstm-sentiment-analysis](https://github.com/rishishanthan/lstm-sentiment-analysis): baseline LSTM vs. frozen-GloVe BiGRU on IMDB 50K (81.8%)
- [anomaly-detection-autoencoders](https://github.com/rishishanthan/anomaly-detection-autoencoders): dense autoencoder for anomaly flagging on NAB CloudWatch CPU data
- [lstm-stock-forecasting-with-var](https://github.com/rishishanthan/lstm-stock-forecasting-with-var): compact LSTM with Value-at-Risk on Dropbox stock
- [covid-mlp](https://github.com/rishishanthan/covid-mlp): MLP on CDC COVID-19 death-count data (87.58%)

</details>

<details>
<summary><b>Healthcare AI</b></summary>
<br>

- [Hospital-Length-of-Stay-Prediction](https://github.com/rishishanthan/Hospital-Length-of-Stay-Prediction): MLP, LSTM, attention and Word2Vec models for COVID-19 inpatient length of stay
- [octmnist-retinal-disease-cnn](https://github.com/rishishanthan/octmnist-retinal-disease-cnn): retinal OCT CNNs (92.9% validation, 75.9% on the balanced test set)
- [predictive-health-assessment](https://github.com/rishishanthan/predictive-health-assessment): k-means health-risk stratification in R (100K records)

</details>

<details>
<summary><b>Computer vision and biometrics</b></summary>
<br>

- [face-pad-msu-mfsd](https://github.com/rishishanthan/face-pad-msu-mfsd): video-level face anti-spoofing (presentation attack detection)
- [faces-can-lie-identity-analysis](https://github.com/rishishanthan/faces-can-lie-identity-analysis): face embeddings and cosine-similarity identity analysis
- [traffic-object-detection-yolov3](https://github.com/rishishanthan/traffic-object-detection-yolov3): YOLOv3 detection on traffic video with OpenCV DNN
- [camera-geometry-calibration](https://github.com/rishishanthan/camera-geometry-calibration): DLT camera calibration in NumPy, with OpenCV corner detection
- [rgb-channel-alignment](https://github.com/rishishanthan/rgb-channel-alignment): ORB features and RANSAC homography alignment
- [blackberry-lime-visual-classifier](https://github.com/rishishanthan/blackberry-lime-visual-classifier): original dataset and deployed app
- [vgg16-vs-resnet18-64x64](https://github.com/rishishanthan/vgg16-vs-resnet18-64x64): VGG-style CNN vs. compact ResNet, both from scratch (85.5% vs. 76.8%)
- [cnn-multiclass-28x28](https://github.com/rishishanthan/cnn-multiclass-28x28): 36-class CNN with an Adam, SGD and AdamW comparison

</details>

<details>
<summary><b>Classical ML from scratch</b></summary>
<br>

- [mnist-logreg-svm](https://github.com/rishishanthan/mnist-logreg-svm): hand-coded logistic and softmax regression, plus an SVM sweep (98.32%)
- [lda-qda-ridge-regression](https://github.com/rishishanthan/lda-qda-ridge-regression): LDA, QDA and ridge regression from scratch
- [handwritten-digits-and-faces-mlp](https://github.com/rishishanthan/handwritten-digits-and-faces-mlp): MLP with manual backpropagation
- [kmeans-farthest-first-init](https://github.com/rishishanthan/kmeans-farthest-first-init): farthest-first k-means initialization (3.4× fewer iterations)
- [adult-census-income-prediction](https://github.com/rishishanthan/adult-census-income-prediction): Naive Bayes, decision tree, random forest and XGBoost pipeline

</details>

<details>
<summary><b>Research and numerical methods</b></summary>
<br>

- [nanoglass-md-preprocessor](https://github.com/rishishanthan/nanoglass-md-preprocessor): MATLAB and LAMMPS for Cu-Zr nanoglass molecular dynamics (B.Tech thesis)
- [Mini-Projects](https://github.com/rishishanthan/Mini-Projects): Gauss-Newton, Monte Carlo and Latin hypercube sampling, Newton-Raphson, ARIMA and time series

</details>

---

### Education

**M.S., Engineering Science (Data Science)**, University at Buffalo (SUNY), 2024–2025<br>
Coursework in machine learning, computer vision and deep learning, including GANs and reinforcement learning.

**B.Tech, Minerals, Metallurgical and Materials Engineering**, IIT Bhubaneswar, 2019–2023

**Databricks Academy**: Get Started Days (Data Engineering + Generative AI), course completed January 2026
