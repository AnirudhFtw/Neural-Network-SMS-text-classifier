# 📱 SMS Text Classification (Spam Detection)

This project builds an **SMS text classification model** that detects whether a message is **spam or ham (non-spam)** using **deep learning** with TensorFlow/Keras.

---

## 📖 Overview

The model is trained on a dataset of SMS messages to automatically identify spam. It uses **text preprocessing, tokenization, sequence padding**, and a **neural network** with an embedding layer for text representation.

To enhance performance, the dataset is **balanced** by generating synthetic spam messages through **WordNet-based synonym replacement**.

---

## ⚙️ Features

- 🧹 Text preprocessing and cleaning  
- 🧠 Deep learning model using Keras (Embedding + Dense + Dropout layers)  
- 🔁 Synthetic spam generation for dataset balancing  
- 📊 Model training and evaluation  
- 📈 Visualizations using Matplotlib  

---

## 🧩 Tech Stack

- **Language:** Python  
- **Libraries:**  
  - pandas, numpy, matplotlib  
  - nltk (for synonym-based data augmentation)  
  - scikit-learn  
  - tensorflow / keras  

---

## 📂 Dataset

The dataset is fetched directly from FreeCodeCamp:

- **Training data:**  
  `https://cdn.freecodecamp.org/project-data/sms/train-data.tsv`
- **Validation data:**  
  `https://cdn.freecodecamp.org/project-data/sms/valid-data.tsv`

Each file contains two columns:
