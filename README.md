# 📧 Phishing Email Classification with BERT & Active Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/16K4rt980kp1wqcox9AebG8TRy-ruXFjM)
[![Presentation](https://img.shields.io/badge/PowerPoint-View%20Slides-D24726?logo=microsoft-powerpoint&logoColor=white)](https://1drv.ms/p/c/59989ea123753204/IQCGRe6or4O1TpboPwncK33UARpHiD5Kt0yfYTfHXKERoBg?e=We9GdS)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![BERT](https://img.shields.io/badge/Model-BERT-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/transformers/)

An NLP project that detects phishing emails using **BERT** and **PyTorch**. To continuously improve accuracy over time, the pipeline incorporates **Active Learning** to identify and retrain on uncertain predictions, alongside comparative benchmarking against traditional baseline models.

---

## ✨ Key Features

- **Deep Learning Classification:** Leverages a BERT-based architecture built with PyTorch to classify emails as legitimate or phishing.
- **Active Learning Loop:** Dynamically queries uncertain email samples to update and refine the model, improving robustness on edge cases.
- **Dual Preprocessing Pipelines:**
  - **BERT Pipeline:** Uses BERT tokenization and preprocessing tailored for transformer-based modeling.
  - **Baseline Pipeline:** Uses **NLTK** for text preprocessing across traditional comparison models.
- **Model Benchmarking:** Evaluates and compares the BERT model's performance against alternative classifiers to measure overall effectiveness.

---

## 🛠️ Tech Stack

- **Deep Learning & NLP:** PyTorch, BERT, NLTK
- **Workflow:** Active Learning
- **Environment:** Google Colab

---

## 🔗 Project Resources

| Resource | Link |
| :--- | :--- |
| **Interactive Notebook** | [Open in Google Colab](https://colab.research.google.com/drive/16K4rt980kp1wqcox9AebG8TRy-ruXFjM) |
| **Project Presentation** | [View PowerPoint Slides](https://1drv.ms/p/c/59989ea123753204/IQCGRe6or4O1TpboPwncK33UARpHiD5Kt0yfYTfHXKERoBg?e=We9GdS) |

---

## 🚀 Getting Started

1. Click the **Open in Google Colab** badge above to launch the notebook.
2. Run the cells sequentially to load the dataset, execute the BERT/NLTK preprocessing pipelines, and train the models.
3. Review the active learning updates and model comparison results directly in the notebook outputs.
