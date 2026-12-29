# Git guide: one repo, four contributors

## A. Team lead, once
1. On GitHub create an empty repo `iot-intrusion-detection` (no README).
2. Settings > Collaborators > add the other three. They must accept the invite.
3. Unzip the starter folder, open a terminal inside it:
```bash
git init -b main
git add .
git commit -m "Initial project structure setup"
git remote add origin https://github.com/<LEAD_USERNAME>/iot-intrusion-detection.git
git push -u origin main
```

## B. Every member, once (on your own laptop)
Use the email registered on YOUR GitHub account, or the commit will not count for you.
```bash
git clone https://github.com/<LEAD_USERNAME>/iot-intrusion-detection.git
cd iot-intrusion-detection
git config user.name  "Your Name"
git config user.email "your-github-email@example.com"
pip install -r requirements.txt
```
Put `RT_IOT2022.csv` in `data/raw/`.

Member 4 only: after pulling stage 3, run `python src/model_training.py` once before your notebook, because the model file is not stored in Git.

## C. Each member's turn, strictly in order 1 > 2 > 3 > 4
Start only after the previous pull request is merged.

1. `git checkout main && git pull`
2. `git checkout -b <your-branch>`
3. Copy your notebook into `notebooks/`, then Run All. This creates your script in `src/` and your results in `reports/`.
4. `git status` (no file from `data/` or `models/` should appear)
5. Add, commit, push (commands below).
6. On GitHub: Compare & pull request > another member reviews > **Create a merge commit**.

### Member 1: branch `eda-cleaning`
```bash
git add notebooks/01_eda_cleaning.ipynb src/data_ingestion.py reports/01_*
git commit -m "Add EDA and data cleaning pipeline"
git push -u origin eda-cleaning
```
### Member 2: branch `feature-selection`
```bash
git add notebooks/02_feature_selection.ipynb src/feature_selection.py reports/02_* reports/selected_features.json
git commit -m "Add feature selection stage"
git push -u origin feature-selection
```
### Member 3: branch `modeling`
```bash
git add notebooks/03_model_training.ipynb src/model_training.py reports/03_*
git commit -m "Add imbalanced multi-class model training and evaluation"
git push -u origin modeling
```
### Member 4: branch `xai-dashboard`
```bash
git add notebooks/04_explainability_dashboard.ipynb src/dashboard.py reports/04_*
git commit -m "Add SHAP explainability and SOC dashboard"
git push -u origin xai-dashboard
```

## Check contributions
Repo > Insights > Contributors (counts commits merged into main), or `git shortlog -sne main`.

## Tips
- Make a few real commits as you go (for example after changing a chart or adding your own observations).
- Edit only your own files, so there are no merge conflicts.
- Be ready to explain your own stage in the viva.
