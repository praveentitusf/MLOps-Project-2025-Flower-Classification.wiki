# Deployment Guide

## ☁️ Deployment Architecture

FastAPI Backend (Inference)
↑
Docker Container
↑
Deployed on Google Cloud Run
↓
Streamlit Frontend → Sends requests → Shows predictions


---

## ⚙️ FastAPI Backend

Path:


Provides:
- `/predict` endpoint  
- Accepts image file or base64  
- Returns class name + confidence  

---

## 🎨 Streamlit Frontend

Path:


Features:
- Upload an image  
- Sends request to FastAPI  
- Displays prediction + confidence  

---

## 🐳 Docker

Directory:

dockerfiles/
backend.dockerfile
frontend.dockerfile
preprocess.dockerfile
train.dockerfile


### Build:
```bash
docker build -f dockerfiles/backend.dockerfile -t flower-backend .
