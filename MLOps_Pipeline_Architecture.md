# MLOps Pipeline Architecture

## 🌐 End-to-End Pipeline

Data → DVC Tracking → Preprocessing → Training (ResNet18 + Lightning)
→ W&B Logging → Model Registry → Docker Build
→ FastAPI Backend → Streamlit Frontend → Cloud Deployment


---

## 🔧 Core MLOps Components

### **1. DVC (Data Version Control)**
- Tracks raw images, labels, metadata  
- Ensures full experiment reproducibility  
- Stores large data files outside Git  

### **2. W&B Experiment Tracking**
Logs:
- Training / validation loss  
- Accuracy  
- Steps and epochs  
- Hyperparameters  
- Checkpoints  

### **3. PyTorch Lightning Training**
- Modular training loops  
- Automatic checkpointing  
- Clean trainer abstraction  

### **4. Deployment Workflow**
- Docker builds separate containers for backend, frontend, preprocess, training  
- FastAPI runs inference  
- Streamlit provides UI  
- Deployed on Google Cloud Run  
