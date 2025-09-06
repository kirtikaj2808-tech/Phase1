# Phase 1 — LLM Foundations

This repository contains all notebooks, scripts, and resources for **Phase 1** of the LLM Foundations course.  
It is designed to help you set up a working Python environment for LLM experimentation using PyTorch, Hugging Face Transformers, and related libraries.

---

## 🗂 Repository Structure


- **README.md** – this file  
- **.gitignore** – ignores virtual environments, cache files, notebook checkpoints, etc.  
- **requirements.txt** – Python packages used in this phase  
- **notebooks/** – contains Jupyter notebooks for exercises and setup  

---

## ⚙️ Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/kirtikaj2808-tech/Phase1
cd phase1-llm-foundations
2. Create and activate Python environment

Using conda:

conda create -n llm39 python=3.10 -y
conda activate llm39


Or using venv:

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

3. Upgrade pip
python -m pip install --upgrade pip setuptools wheel

4. Install required packages

⚠️ Note: Install PyTorch following your OS & CUDA version from the official page: PyTorch Get Started

Then install other packages:

pip install transformers datasets scikit-learn pandas matplotlib jupyterlab

5. Launch JupyterLab
jupyter lab


Navigate to notebooks/

Open or create a notebook following the naming convention DD-MM-YYYY-what.ipynb

6. Test environment

Add this to a new notebook cell:

import sys, torch, transformers, pandas
print("Python:", sys.version)
print("Torch:", torch.__version__)
print("Transformers:", transformers.__version__)
print("Pandas:", pandas.__version__)


If no errors → setup successful ✅

📝 Usage

Each notebook corresponds to a deliverable.

Save notebooks frequently; commit and push changes to GitHub.

Use requirements.txt to reproduce environment:

pip install -r requirements.txt

💡 Tips

Use Google Colab or Kaggle notebooks for free GPU if your local machine has no CUDA support.

Keep the virtual environment isolated per project to avoid dependency conflicts.

📌 Contact / Reference

Phase 1 learning materials: LLM Foundations course

GitHub: https://github.com/yourusername/phase1-llm-foundations
