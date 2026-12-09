# Hi, I'm Semyon

### Machine Learning · Data Science · Computer Vision · NLP

I build machine learning solutions for tabular data, images, and text, from data collection and exploratory analysis to model training, evaluation, and inference APIs. My work combines predictive modeling, natural language processing, practical data pipelines, and clear explanations of model behavior.

### What I do

- **Data analysis:** clean and validate datasets, explore distributions and relationships, engineer features, and communicate findings through visualizations.
- **Machine learning:** build regression and classification models with scikit-learn and CatBoost, compare baselines, and tune hyperparameters.
- **Computer vision:** prepare image datasets, train compact CNNs, and apply transfer learning and fine-tuning with PyTorch and TensorFlow/Keras.
- **Embedded vision:** work on face detection and recognition for STM32H7-based hardware.
- **Natural language processing:** preprocess and tokenize text, train Word2Vec embeddings, and build text classifiers with Dense and bidirectional GRU networks.
- **Model evaluation:** use group-aware and temporal splits, check for data leakage, analyze errors by segment, and explain predictions with SHAP.
- **Data pipelines & APIs:** collect and combine web data, automate dataset updates, work with SQL, and serve model predictions through FastAPI.

### Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square" alt="SQL" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black" alt="CatBoost" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

**Visualization & interpretation:** Matplotlib, Seaborn, SHAP  
**Data collection:** Requests, Beautiful Soup, Playwright

**Text processing:** Word2Vec, word embeddings, text classification, BiGRU

### Research

Alongside applied projects, I conduct research in machine learning, focusing on approximation theory and regression with limited data. I investigate how sampling strategies and coverage of the feature space affect prediction quality, including errors in sparsely represented regions. My work connects mathematical foundations with reproducible experiments on real datasets.

### Selected projects

**UrbanLens — real estate analytics** · Private repository  
A system that combines property listings, official housing project data, and infrastructure features. Includes CatBoost price estimation, SHAP explanations, comparable-property analysis, automated data updates, and a FastAPI backend.

**Face Detection & Recognition — STM32H7**  
An embedded computer vision project for face detection and recognition on an STM32H7 board, bringing computer vision to microcontroller-based hardware.

**[Text Orientation Detection](https://github.com/imnoname/Avito-cv-test)**  
A compact PyTorch CNN that estimates whether a text crop is rotated by 180°. Includes TextOCR data preparation, synthetic training pairs, probability calibration, and a command-line training and inference workflow.

**[Applied Machine Learning](https://github.com/imnoname/intelligent-data-analysis-ml)**  
Regression, multiclass classification, and image classification experiments. Covers feature engineering, classical and neural model comparisons, patient-level validation, MobileNetV2 transfer learning, and error analysis.

**[Russian News Classification & Word Embeddings](https://github.com/imnoname/intelligent-data-analysis-ml/blob/main/lr4/lr4_variant6_russian_news_classification.ipynb)**  
An NLP pipeline for classifying Russian news into 11 topics. Includes text preprocessing, Word2Vec training with skip-gram and negative sampling, and a comparison of a Dense classifier on averaged embeddings with a bidirectional GRU. A separate experiment evaluates the effect of adding a literary corpus to Word2Vec training. Models are trained on GPU with TensorFlow/Keras and evaluated using macro-F1 and per-class metrics.

---

I focus on reproducible experiments, reliable evaluation, and models that can be used beyond a notebook.
