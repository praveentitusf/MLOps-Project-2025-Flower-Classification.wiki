Deploy backend:

gcloud run deploy flower-backend --source .


Deploy frontend:

gcloud run deploy flower-frontend --source .


---

# 📄 **7. Project_Structure_Explained.md**

```markdown
# Project Structure Explained



mlopspj/
├── .dvc/ # DVC cache & metadata
├── .dvcignore # DVC ignore rules
├── .gitignore # Git ignore rules
├── .python-version # Python version pin (3.12)
├── backend_requirements.txt # Backend dependencies
├── frontend_requirements.txt # Frontend dependencies
├── preprocess_requirements.txt # Preprocessing dependencies
├── train_requirements.txt # Training dependencies
├── pyproject.toml # Project configuration
├── LICENSE # License info
├── README.md # Main README
├── PROJECT_DESCRIPTION.md # Detailed description
│
├── configs/ # YAML configs
│
├── data/ # DVC-tracked data folder
│ ├── raw_images.dvc
│ ├── labels.csv.dvc
│ └── flower_labels.csv.dvc
│
├── dockerfiles/ # Dockerfiles for each module
│
└── src/
└── flowerclassif/
├── backend.py # FastAPI backend
├── frontend.py # Streamlit frontend
├── preprocess.py # Preprocessing script
└── train.py # Training code (Lightning)