# Pothole Detector — Faster R-CNN (ResNet-50 FPN)

A pothole detection pipeline implemented in PyTorch using Faster R-CNN (ResNet-50 FPN).  
This repository contains code, notebooks, and instructions to reproduce training, run inference, and evaluate the model.

---

## >>Demo (Colab)
Run the demo in Google Colab (no setup required):

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1UAEchXFr7N_W04sl-17nQd-wuSz6HAZV?usp=sharing)

---

## 📂 Repo Structure
pothole-detector/
├── models/ # Folder for trained model weights (download from Google Drive)
├── notebooks/ # Colab / Jupyter notebooks (training, inference, demo)
├── src/ # Python scripts: dataset, model definition, training, inference
├── scripts/ # Helper scripts (e.g., download model from Drive)
├── examples/ # Sample images for testing inference
├── README.md # This file
├── USAGE.md # Instructions on how to use the repo
├── MODEL_CARD.md # Information about the model, limitations, and intended use
├── REQUIREMENTS.txt # Python dependencies
└── .gitignore # Files/folders to ignore in Git
