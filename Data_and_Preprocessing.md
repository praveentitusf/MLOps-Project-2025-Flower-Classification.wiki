# Data & Preprocessing

## 📚 Dataset: Oxford 102 Flowers

The dataset includes:
- **102 unique flower categories**
- **8,189 images**
- Real-world variations in lighting, scale, orientation

---

## 📦 DVC-Tracked Data Artifacts

- `raw_images.dvc`
- `labels.csv.dvc`
- `flower_labels.csv.dvc`

DVC ensures dataset versions are always reproducible.

---

## 🔧 Preprocessing Pipeline

Located in:  

### Steps:
- Load raw images  
- Resize to **224×224**  
- Normalize (ImageNet mean/std)  
- Apply light augmentations:
  - random crop  
  - horizontal flip  
  - color jitter  
- Encode labels  
- Split into train/val/test  

### Default Split
- 70% training  
- 15% validation  
- 15% testing  

