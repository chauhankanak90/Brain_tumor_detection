# 🧠 Brain Tumor Detection using Deep Learning

An end-to-end Deep Learning project that classifies brain MRI scans into different categories (Glioma, Meningioma, Pituitary tumor, or No Tumor). This repository features a robust Convolutional Neural Network (CNN) architecture trained on MRI data, served through an intuitive, interactive **Streamlit web application** for real-time predictions.

---

## 📊 Dataset

Due to GitHub's file size constraints, the raw training and testing images are not included directly in this repository. You can download the complete dataset from the official source here:

👉 **[Download the Brain Tumor MRI Dataset on Kaggle](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)**

### 📁 Required Directory Structure
To run the scripts and the Streamlit application successfully on your local machine, download the dataset, extract it, and place the folders inside your project root directory exactly like this:

```text
├── Testing/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
├── Training/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
├── app.py
├── brain.py
├── braintumar_detection.ipynb
├── model.h5
├── requirements.txt
└── README.md