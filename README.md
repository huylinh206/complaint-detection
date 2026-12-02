# Complaint Detection (Cross-Domain)

## 1. Setup
\`\`\`bash
python -m venv venv
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
\`\`\`

## 2. Repository Structure
- `data/`: `raw/` and `processed/` (`train.csv`, `dev.csv`, `test.csv`)
- `notebooks/`: EDA, preprocessing, and model experiments
- `src/`: `preprocess.py`, `evaluate.py`, and `models/` (`lr`, `svm`, `bilstm`, `phobert`)
- `predictions/`: Model predictions (`id, y_true, y_pred, y_score`) & `cross_domain/`
- `results/`: Metric tables, confusion matrices, learning curves
- `docs/`: Model summary sheets, report, contribution table

## 3. How to Reproduce
- [To be updated once pipelines are finalized]

## 4. Data Link
- [Add Google Drive / dataset link here]

## 5. Owners
| Task / Component | Owner |
| :--- | :--- |
| Repo, TF-IDF, Logistic Regression, Business Problem | Member A |
| SVM / Traditional ML | Member B |
| Deep Learning / Pretrained Models | Member C / D |
| Dataset & EDA | Member E |

## 6. Branching & Naming Rules
- **Branches:** `main` (stable code only), `dev` (integration), `feat/<member>-<task>` (feature branches, e.g., `feat/a-tfidf-lr`).
- **Naming:** Use `snake_case` for Python scripts and CSV files (`lr_test.csv`, `lr_domain_<name>.csv`).
- **Commits:** Use clear prefixes (`feat:`, `fix:`, `docs:`, `chore:`).
