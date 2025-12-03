# Model Training (ResNet18 + Lightning)

## 🤖 Model Architecture

We use **ResNet18**, a residual convolutional neural network known for its efficiency and strong performance on image classification tasks.

---

## ⚡ Why PyTorch Lightning?

- Cleaner training loops  
- Built-in validation/testing hooks  
- Automatic checkpointing  
- GPU/CPU device management  
- Easy experiment reproducibility  

---

## 📊 Metrics Tracked with W&B

- Training Loss  
- Validation Loss  
- Accuracy per epoch  
- Checkpoint versions  
- Hyperparameters used  

---

## 🧠 Training Script

Located at:


Lightning manages:
- `training_step`  
- `validation_step`  
- `configure_optimizers`  
- saving best model checkpoints  
