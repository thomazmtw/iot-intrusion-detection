# Real-Time IoT Intrusion Detection and Anomaly Analysis

Machine learning on RT-IoT2022 network traffic. DSA main project, Team 2.

## Team and contributions
| Member | Stage | Notebook | Script |
|---|---|---|---|
| Sreejith J | EDA and cleaning | `notebooks/01_eda_cleaning.ipynb` | `src/data_ingestion.py` |
| Aiswarya Lekshmi | Feature selection | `notebooks/02_feature_selection.ipynb` | `src/feature_selection.py` |
| Thomas Mathew | Modelling | `notebooks/03_model_training.ipynb` | `src/model_training.py` |
| Arya | SHAP and dashboard | `notebooks/04_explainability_dashboard.ipynb` | `src/dashboard.py` |

## Setup
1. `pip install -r requirements.txt`
2. Download RT-IoT2022 (UCI ML Repository, ID 942, CC BY 4.0) and save it as `data/raw/RT_IOT2022.csv`
3. Run notebooks 01 to 04 in order
4. `streamlit run src/dashboard.py`

`data/` and `models/` are not tracked by Git.

Dataset creators: B. S. Sharmila and Rohini Nagapadma.
