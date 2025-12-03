# Project Overview

## 📝 Project Description

This project implements a robust and reproducible deep learning pipeline for **classifying 102 flower species** from the **Oxford 102 Flower Dataset**.  
It uses modern MLOps tools to ensure reliability, modularity, reproducibility, and cloud-ready deployment.

---

## 🎯 Objective

Build an end-to-end, production-focused ML system that:

- Processes raw images  
- Trains a ResNet18 classifier using PyTorch Lightning  
- Tracks experiments with DVC + W&B  
- Deploys the model via FastAPI  
- Serves predictions through a Streamlit frontend  
- Ensures reproducible workflows with Git + DVC + Docker  

---

## 🧰 Tools & Frameworks

| Component | Tool |
|----------|------|
| Training Framework | PyTorch Lightning |
| Experiment Tracking | Weights & Biases |
| Data Versioning | DVC |
| Deployment API | FastAPI |
| UI Frontend | Streamlit |
| Containerization | Docker |
| Workflow Reproducibility | Git, GitHub |
| Config Handling | YAML configs in `configs/` |

---

## 🌸 Dataset Summary

- **Name:** Oxford 102 Flower Dataset  
- **Images:** 8,189  
- **Classes:** 102  
- **Variations:** Lighting, pose, background  

Raw images are used directly, while preprocessing is handled before training.
